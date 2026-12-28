# LISP + VXLAN Fabric (3 leaves, SD-Access style)

> Build a three-leaf fabric with two stretched VLANs, an anycast gateway on every leaf, routing between the subnets and a host-mobility test: LISP is the control plane, VXLAN the data plane.

**Level:** beginner to intermediate · **Prerequisites:** [LISP L2 extension](../lisp-l2-lab/) (the L2 instance pieces are reused here); optional: the [LISP concepts page](../../docs/03-lisp-concepts.md) · **Lab size:** 9 nodes: 2 x CSR1000v (core, ms-mr), 3 x Catalyst 9000v-UADP (leaf-1, leaf-2, leaf-3), 4 x Ubuntu (ep-1 to ep-4). Each Cat9000v needs about 18 GB RAM (3 leaves = ~54 GB) and 10+ minutes to boot; CSR1000v about 4 GB.

## What you will learn

- Why a VXLAN fabric needs exactly **one** control plane, and why here it is LISP and not BGP EVPN.
- The difference between an **L2 instance** (MAC EIDs, one per VLAN) and an **L3 instance** (IP /32 EIDs, one per VRF).
- How **dynamic-EID** detects hosts and registers them as /32s.
- How an **anycast gateway** (same IP and same MAC on every leaf) lets a host move without noticing.
- How the map-server, map-notify and SMR handle **host mobility**.

### LISP terms used on this page

| Term | Meaning in this lab |
|------|---------------------|
| **EID** (Endpoint Identifier) | The identity of a host. In L2 instances 8100/8200 it is the host's MAC; in L3 instance 4099 it is the host's IP as a /32. |
| **RLOC** (Routing Locator) | Where the host lives: the Loopback0 of its leaf (10.0.0.11 / .12 / .13). |
| **ITR / ETR / xTR** | ITR encapsulates toward a remote RLOC, ETR decapsulates and registers local EIDs. Each leaf does both, so it is an **xTR** (in SD-Access words: a fabric edge). |
| **MS / MR** | Map-server stores EID-to-RLOC registrations; map-resolver answers lookups. Both on `ms-mr` (10.0.0.2). |
| **instance-id** | The fabric-wide name of a segment. 4099 = VRF CORP (L3 VNI 4099); 8100 = VLAN 100 (L2 VNI 8100); 8200 = VLAN 200 (L2 VNI 8200). |

**Do we need EVPN? No.** A VXLAN fabric needs exactly one control plane to tell each leaf where an endpoint lives. Here that is LISP: leaves register MAC and IP EIDs with the MS/MR and look them up on demand. BGP EVPN is the *alternative* control plane for the same job (leaves advertise every endpoint to every other leaf over BGP). Running both would be two control planes for one data plane. SD-Access offers either: LISP (classic) or BGP EVPN; this lab uses LISP.

## Files

| File | What it is |
|------|-----------|
| [`lisp_vxlan_fabric_underlay.yaml`](lisp_vxlan_fabric_underlay.yaml) | **Start here.** Underlay only; build the overlay from this guide. |
| [`lisp_vxlan_fabric_full.yaml`](lisp_vxlan_fabric_full.yaml) | Everything preconfigured. Reference to compare against. |
| [`lisp-vxlan-fabric-lab.pdf`](lisp-vxlan-fabric-lab.pdf) | Printable version of this guide. |

## Topology

### Physical (underlay: OSPF 1 area 0, PIM-SM RP 10.0.0.1, jumbo MTU)

```text
                    +-----------------------+   10.1.0.0/31    +-----------------------+
                    |         core          | Gi1 .0 -- .1 Gi1 |         ms-mr         |
                    | CSR1000v Lo0 10.0.0.1 |                  | CSR1000v Lo0 10.0.0.2 |
                    |       (PIM RP)        |                  |  map-server/resolver  |
                    +-----------------------+                  +-----------------------+
             Gi2 10.1.0.2/31   | Gi3 10.1.0.4/31   \ Gi4 10.1.0.6/31
                  /            |                    \
        Gi1/0/1 .3      Gi1/0/1 .5               Gi1/0/1 .7
   +---------------+   +---------------+        +---------------+
   |    leaf-1     |   |    leaf-2     |        |    leaf-3     |
   | Lo0 10.0.0.11 |   | Lo0 10.0.0.12 |        | Lo0 10.0.0.13 |
   +---------------+   +---------------+        +---------------+
     Gi1/0/2 |          Gi1/0/2 |   | Gi1/0/3           | Gi1/0/3
       ep-1               ep-2       ep-4                ep-3
   VLAN 100           VLAN 100     VLAN 200            VLAN 200
   .100.10/24         .100.20/24   .200.40/24          .200.30/24

   Every leaf: Gi1/0/2 = VLAN 100, Gi1/0/3 = VLAN 200
```

| Node | Platform | Interface | Address | Role |
|------|----------|-----------|---------|------|
| core | CSR1000v | Lo0 / Gi1 / Gi2 / Gi3 / Gi4 | 10.0.0.1 / 10.1.0.0, .2, .4, .6 /31 | underlay core, PIM RP |
| ms-mr | CSR1000v | Lo0 / Gi1 | 10.0.0.2 / 10.1.0.1/31 | LISP map-server + map-resolver |
| leaf-1 | Cat9000v-UADP | Lo0 / Gi1/0/1 | 10.0.0.11 / 10.1.0.3/31 | fabric edge (xTR) |
| leaf-2 | Cat9000v-UADP | Lo0 / Gi1/0/1 | 10.0.0.12 / 10.1.0.5/31 | fabric edge (xTR) |
| leaf-3 | Cat9000v-UADP | Lo0 / Gi1/0/1 | 10.0.0.13 / 10.1.0.7/31 | fabric edge (xTR) |
| all leaves | | Gi1/0/2 / Gi1/0/3 | access VLAN 100 / access VLAN 200 | client ports |
| ep-1 / ep-2 | ubuntu | leaf-1 / leaf-2 Gi1/0/2 | 192.168.100.10 / .20 /24 | VLAN 100, gw .1 |
| ep-4 / ep-3 | ubuntu | leaf-2 / leaf-3 Gi1/0/3 | 192.168.200.40 / .30 /24 | VLAN 200, gw .1 |

### Logical (overlay)

```text
  VRF CORP = LISP instance-id 4099 = L3 VNI 4099              MS/MR 10.0.0.2
                                                              site FABRIC:
  [ L3 VNI 4099: routing between .100.0/24 and .200.0/24,     4099 /24s +
    host /32 EIDs ]                                           8100/8200 any-mac
        |                    |                    |
   leaf-1 (xTR)         leaf-2 (xTR)         leaf-3 (xTR)
   RLOC 10.0.0.11       RLOC 10.0.0.12       RLOC 10.0.0.13
   SVI Vlan100 .100.1   SVI Vlan100 .100.1   SVI Vlan100 .100.1
   SVI Vlan200 .200.1   SVI Vlan200 .200.1   SVI Vlan200 .200.1
        |                    |                    |
  [ L2 VNI 8100 = VLAN 100 (BUM 239.1.1.100) ]
  [ L2 VNI 8200 = VLAN 200 (BUM 239.1.1.200) ]
       ep-1             ep-2   ep-4              ep-3

  Same subnet      = bridged in its L2 VNI.
  Different subnet = routed by the local anycast gateway into L3 VNI 4099.
```

| Overlay object | LISP instance-id = VNI | Where | Purpose |
|----------------|------------------------|-------|---------|
| VRF CORP | 4099 (L3) | all leaves | routing between subnets; host /32 EIDs registered via dynamic-EID |
| VLAN 100 192.168.100.0/24 | 8100 (L2) | all leaves | subnet stretched across the fabric; MAC EIDs |
| VLAN 200 192.168.200.0/24 | 8200 (L2) | all leaves | subnet stretched across the fabric; MAC EIDs |
| BUM / ARP flooding | 239.1.1.100 / 239.1.1.200 | leaves per L2 VNI | broadcast-underlay over PIM-SM |
| Anycast gateway | SVI Vlan100 + Vlan200 | all leaves | same IP + MAC everywhere: a client keeps IP and gateway when it moves |

Anycast gateway for both subnets on every leaf: **192.168.100.1 / 0000.0c9f.0100** and **192.168.200.1 / 0000.0c9f.0200**.

## Before you start

**Preconfigured in the underlay YAML:** hostnames, loopbacks (RLOCs), /31 links, OSPF 1 area 0, PIM sparse-mode with static RP 10.0.0.1, jumbo MTU (CSR `mtu 9000`, Cat9k `system mtu 9100`, `ip ospf mtu-ignore`), VLAN 100/200 on every leaf with the client ports (Gi1/0/2 = VLAN 100, Gi1/0/3 = VLAN 200), endpoint IPs and default gateways (cloud-init).

**Not preconfigured:** VRF, SVIs, everything under `router lisp`.

## Step by step

### Task 0 - Import and start

Import `lisp_vxlan_fabric_underlay.yaml`, **Start lab**. Wait for the Cat9000v leaves (10+ minutes). Endpoint login `cisco` / `cisco`.

### Task 1 - Verify the underlay and take a baseline

```text
leaf-1# show ip ospf neighbor                 ! core FULL
leaf-1# ping 10.0.0.13 source Loopback0       ! RLOC to RLOC
leaf-1# ping 10.0.0.2  source Loopback0       ! MS/MR reachable
leaf-1# show ip pim neighbor                  ! core
ep-1$  ping -c2 192.168.100.20                ! FAILS: no L2 VNI yet
ep-1$  ping -c2 192.168.200.30                ! FAILS: no gateway / L3 VNI yet
ep-2$  ping -c2 192.168.200.40                ! FAILS: same leaf, but no gateway yet
```

All three pings must fail now. Each one will start working because of a specific piece you add.

### Task 2 - MS/MR (ms-mr)

One site holds every EID space: the L3 VNI subnets (accept the /32 host registrations) and both L2 VNIs (`any-mac` may appear in only one site). Map-server/map-resolver must be enabled for **both** services: IPv4 for the L3 VNI, ethernet for the L2 VNIs.

Paste on **ms-mr**:

```text
router lisp
 site FABRIC
  authentication-key lisp-key
  eid-record instance-id 4099 192.168.100.0/24 accept-more-specifics
  eid-record instance-id 4099 192.168.200.0/24 accept-more-specifics
  eid-record instance-id 8100 any-mac
  eid-record instance-id 8200 any-mac
  exit-site
 service ipv4
  map-server
  map-resolver
  exit-service-ipv4
 service ethernet
  map-server
  map-resolver
  exit-service-ethernet
 exit-router-lisp
```

| Line | Why |
|------|-----|
| `site FABRIC` / `authentication-key lisp-key` | The map-server accepts registrations only from ETRs that present this key. |
| `eid-record instance-id 4099 ... accept-more-specifics` | Which IP prefixes may register in the L3 instance. The leaves register host /32s inside each /24, so "more specifics" must be accepted. |
| `eid-record instance-id 8100 any-mac` (and 8200) | Each L2 instance (one per VLAN) accepts any MAC address. |
| `service ipv4` / `service ethernet` + `map-server` / `map-resolver` | Turns the MS/MR roles on per address family: IPv4 for L3, ethernet for L2. |

### Task 3 - All three leaves (identical config)

Because every leaf carries both subnets, the overlay is the same on leaf-1, leaf-2 and leaf-3. Order inside the block: VRF, locator-set (RLOC = Lo0), global `service ipv4` with `encapsulation vxlan` (so the L3 VNI also uses VXLAN) and `service ethernet`, the L3 instance 4099 with one dynamic-EID per subnet, the L2 instances 8100 and 8200, then the two anycast gateway SVIs. The SVI IP **and MAC** must be identical on every leaf: that is what lets a client move without noticing.

Paste on **leaf-1, leaf-2 and leaf-3**:

```text
vrf definition CORP
 address-family ipv4
 exit-address-family
router lisp
 locator-table default
 locator-set RLOC
  IPv4-interface Loopback0 priority 10 weight 100
  exit-locator-set
 service ipv4
  encapsulation vxlan
  itr map-resolver 10.0.0.2
  itr
  etr map-server 10.0.0.2 key lisp-key
  etr
  exit-service-ipv4
 service ethernet
  itr map-resolver 10.0.0.2
  itr
  etr map-server 10.0.0.2 key lisp-key
  etr
  exit-service-ethernet
 instance-id 4099
  remote-rloc-probe on-route-change
  dynamic-eid EID_VLAN100
   database-mapping 192.168.100.0/24 locator-set RLOC
   exit-dynamic-eid
  dynamic-eid EID_VLAN200
   database-mapping 192.168.200.0/24 locator-set RLOC
   exit-dynamic-eid
  service ipv4
   eid-table vrf CORP
   map-cache 0.0.0.0/0 map-request
   exit-service-ipv4
  exit-instance-id
 instance-id 8100
  service ethernet
   eid-table vlan 100
   broadcast-underlay 239.1.1.100
   flood arp-nd
   flood unknown-unicast
   database-mapping mac locator-set RLOC
   exit-service-ethernet
  exit-instance-id
 instance-id 8200
  service ethernet
   eid-table vlan 200
   broadcast-underlay 239.1.1.200
   flood arp-nd
   flood unknown-unicast
   database-mapping mac locator-set RLOC
   exit-service-ethernet
  exit-instance-id
 exit-router-lisp
interface Vlan100
 description anycast gateway VLAN 100
 mac-address 0000.0c9f.0100
 vrf forwarding CORP
 ip address 192.168.100.1 255.255.255.0
 no ip redirects
 ip route-cache same-interface
 no lisp mobility liveness test
 lisp mobility EID_VLAN100
 no shutdown
interface Vlan200
 description anycast gateway VLAN 200
 mac-address 0000.0c9f.0200
 vrf forwarding CORP
 ip address 192.168.200.1 255.255.255.0
 no ip redirects
 ip route-cache same-interface
 no lisp mobility liveness test
 lisp mobility EID_VLAN200
 no shutdown
```

What each part does (explanations taken from the Track 3 command table, which uses the same leaf config):

| Line | Why |
|------|-----|
| `vrf definition CORP` | The routed overlay lives in its own VRF, separate from the underlay. |
| `locator-table default` | RLOCs (the underlay loopbacks) live in the global routing table. |
| `locator-set RLOC` / `IPv4-interface Loopback0` | This leaf's RLOC: the outer VXLAN source/destination address. |
| `encapsulation vxlan` | VXLAN data plane (SD-Access) instead of classic LISP UDP 4341. Set under `service ipv4` so the L3 VNI also uses VXLAN. |
| `itr map-resolver` / `etr map-server ... key` | Where the leaf asks for mappings (ITR) and where it registers its EIDs (ETR). Needed under both `service ipv4` and `service ethernet`. |
| `instance-id 4099` + `eid-table vrf CORP` | L3 instance = L3 VNI 4099, bound to VRF CORP. |
| `dynamic-eid EID_VLANx` / `database-mapping` | Hosts detected in that subnet are registered as /32 EIDs with this leaf's RLOC. |
| `map-cache 0.0.0.0/0 map-request` | Any unknown destination in the VRF triggers a map-request. |
| `instance-id 8100` / `eid-table vlan 100` | L2 instance = L2 VNI 8100, bound to VLAN 100 (8200 for VLAN 200). |
| `broadcast-underlay 239.1.1.100` | BUM traffic goes into this underlay multicast group: needs the PIM underlay. |
| `flood arp-nd` / `flood unknown-unicast` | ARP and unknown unicast are flooded through that group. |
| `database-mapping mac locator-set RLOC` | Register locally learnt MACs with the map-server. |
| `interface VlanX` + `mac-address 0000.0c9f.0x00` | Anycast gateway: same IP and same MAC on every leaf, so a host can move. |
| `lisp mobility EID_VLANx` | Ties the SVI subnet to the dynamic-EID: this is how hosts are detected. |
| `no ip redirects` / `ip route-cache same-interface` | Traffic may hairpin on the same SVI without ICMP redirects. |

## Verification / Tests

### Test scenarios

| Test | From / to | Expected path | Proves |
|------|-----------|---------------|--------|
| A - stretched VLAN 100 | ep-1 -> ep-2 | ARP flooded on 239.1.1.100, then VXLAN VNI 8100 leaf-1 -> leaf-2 | L2 VNI, MAC EIDs, BUM |
| B - stretched VLAN 200 | ep-4 -> ep-3 | ARP flooded on 239.1.1.200, then VXLAN VNI 8200 leaf-2 -> leaf-3 | second L2 VNI |
| C - routed, local | ep-2 -> ep-4 (both leaf-2) | Vlan100 -> Vlan200 on leaf-2, never leaves the switch | anycast GW routes locally |
| D - routed, remote | ep-1 -> ep-3 | leaf-1 anycast GW -> map-request 192.168.200.30 -> VXLAN VNI 4099 -> leaf-3 | L3 VNI, host /32 EIDs |
| E - anycast gateway | every ep pings its .1 | answered by its own leaf; same GW MAC in every ARP table | distributed first hop |
| F - on the wire | capture core Gi2 during A and D | UDP 4789: VNI 8100 for A, VNI 4099 for D; LISP control on 4342 | VXLAN vs LISP split |

### Test G - host mobility (move ep-3 from leaf-3 to leaf-1)

ep-3 keeps 192.168.200.30 and gateway 192.168.200.1; only its location (RLOC) changes.

1. Start a continuous ping from ep-1 to ep-3.
2. In CML delete the link **ep-3 - leaf-3 Gi1/0/3** and create **ep-3 - leaf-1 Gi1/0/3** (already access VLAN 200; every leaf has the same port map). If CML will not re-link a running node, stop ep-3 first, re-link, start it.
3. After the move, ping the gateway from ep-3 so leaf-1 detects it immediately.

```text
ep-1$  ping 192.168.200.30                                         ! keep running during the move
ep-3$  ping -c3 192.168.200.1                                      ! after re-link: triggers detection on leaf-1

ms-mr#  show lisp instance-id 4099 ipv4 server 192.168.200.30/32   ! before 10.0.0.13 -> after 10.0.0.11
ms-mr#  show lisp instance-id 8200 ethernet server                 ! ep-3 MAC now from 10.0.0.11
leaf-1# show lisp instance-id 4099 ipv4 database                   ! ep-3 /32 now local
leaf-3# show lisp instance-id 4099 ipv4 database                   ! ep-3 gone (or ageing out)
leaf-2# show lisp instance-id 4099 ipv4 map-cache                  ! entry for .30 refreshed via SMR
```

**Expected:** a few lost pings during the re-cable, then the ping resumes with ep-3 reached through leaf-1. The MS/MR sends a **map-notify** to the old leaf; remote leaves with a stale map-cache entry are corrected by **SMR** (solicit map-request) on their next packet. No IP change, no DHCP, no gateway change on the client: that is the point of the anycast gateway.

### Verification commands

```text
ms-mr#  show lisp instance-id 8100 ethernet server     ! ep-1 MAC @10.0.0.11, ep-2 MAC @10.0.0.12
ms-mr#  show lisp instance-id 4099 ipv4 server         ! .100.10/32, .100.20/32, .200.40/32, .200.30/32
leaf-1# show lisp session                              ! 10.0.0.2 Up
leaf-1# show lisp instance-id 4099 ipv4 database       ! 192.168.100.10/32 (dynamic-EID)
leaf-1# show lisp instance-id 4099 ipv4 map-cache      ! 192.168.200.30/32 -> 10.0.0.13 after test D
leaf-1# show lisp instance-id 8100 ethernet map-cache  ! ep-2 MAC -> 10.0.0.12 after test A
leaf-1# show ip route vrf CORP                         ! LISP routes / Null0 for remote EIDs
core#   show ip mroute 239.1.1.100                     ! (S,G) from 10.0.0.11 and 10.0.0.12
```

### Expected behaviour and notes

- The first pings of test A can show **(DUP!)** replies for a few seconds: with `flood unknown-unicast` a frame is flooded and, once the map-reply arrives, also unicast, while PIM switches from the RP tree to the source tree. Remove `flood unknown-unicast` to trade the duplicates for one or two lost first pings.
- Expect 40-80 ms RTT: Cat9000v forwards in software.

## Troubleshooting

| Symptom | Check |
|---------|-------|
| `show lisp session` Down | map-server/map-resolver under `service ipv4` AND `service ethernet` on ms-mr; `ping 10.0.0.2 source Lo0` |
| Same-subnet test fails | L2 VNI: `ethernet server` on ms-mr, `show ip mroute 239.1.1.100` on core needs (S,G) |
| Routed test fails | L3 VNI: dynamic-EID detected? (`show lisp instance-id 4099 ipv4 database`), `ipv4 server` on ms-mr has the /32s, `map-cache 0.0.0.0/0 map-request` present |
| ep cannot ping its gateway | SVI up (needs an active port in the VLAN), `vrf forwarding CORP` before the IP address |
| Mobility: old RLOC stays | ep-3 silent after the move: ping its gateway; `clear lisp instance-id 4099 ipv4 map-cache` on the remote leaf |
| Line missing after boot | `show run \| section lisp`: the startup parser skips lines it rejects; re-enter and check with `?` |

### Platform notes

CSR1000v for core and MS/MR, Cat9000v-UADP for the leaves: IOL cannot run this (`ioll2-xe` cannot source Loopback0 multicast for BUM flooding, `iol-xe` has no L2 LISP xTR commands). The L2 VNI pieces (MS/MR, `service ethernet`, `broadcast-underlay`, `flood`) were proven in the previous two-leaf lab. **The L3 VNI, dynamic-EID, anycast gateway and mobility follow the SD-Access edge configuration and have not yet been run on these images.**

## Check yourself

1. ep-1 pings ep-2 (same subnet) and ep-3 (other subnet). Which instance-id carries each flow?
<details><summary>Answer</summary>

ep-1 -> ep-2 is bridged in L2 instance 8100 (VLAN 100). ep-1 -> ep-3 is routed by leaf-1's anycast gateway into L3 instance 4099 (VRF CORP).
</details>

2. Why does the MS/MR use `accept-more-specifics` on the 4099 eid-records?
<details><summary>Answer</summary>

The leaves register each host as a /32 inside the /24. Without `accept-more-specifics` the map-server would only accept the exact /24.
</details>

3. Why must the SVI MAC address be configured by hand, and be the same on every leaf?
<details><summary>Answer</summary>

It is an anycast gateway. If a host moves to another leaf, its ARP entry for .1 must still be valid. Same IP and same MAC everywhere means the host does not notice the move.
</details>

4. ep-3 moves from leaf-3 to leaf-1. How does leaf-2, which still has the old entry in its map-cache, learn the new location?
<details><summary>Answer</summary>

The MS/MR sends a map-notify to the old leaf. When leaf-2 next sends traffic to the old location, it is corrected by SMR (solicit map-request) and asks the map-resolver again.
</details>

5. Do you need BGP EVPN in this fabric?
<details><summary>Answer</summary>

No. One VXLAN fabric needs one control plane. LISP already tells each leaf where every endpoint lives. BGP EVPN is the alternative, not an addition.
</details>

## Next

Continue with [Track 3 - LISP fabric + border](../track3-lisp-border/): build the control plane and fabric yourself from a plain underlay, then connect the fabric to a WAN router with a border (proxy-ETR / proxy-ITR and eBGP in VRF CORP).

# Track 3 - LISP Fabric + Border, built from the underlay (SD-Access style)

> Starting from a plain routed underlay, build the LISP control plane, the LISP/VXLAN fabric and a border with proxy-ETR / proxy-ITR and eBGP in VRF CORP, so fabric hosts can reach the "internet" behind a WAN router.

**Level:** intermediate · **Prerequisites:** [LISP + VXLAN fabric lab](../lisp-vxlan-fabric-lab/) (the fabric part of this track is the same configuration) and basic eBGP · **Lab size:** 8 nodes: 2 x CSR1000v (core, wan), 3 x Catalyst 9000v-UADP (border-cp, leaf-1, leaf-2), 3 x Ubuntu (ep-1, ep-2, ep-3). As in the previous labs, plan about 18 GB RAM per Cat9000v and 4 GB per CSR1000v.

## What you will learn

- The order to build a LISP fabric in: underlay check, control plane, edges, border.
- What a **border** does in SD-Access: **proxy-ETR** (way out) and **proxy-ITR** (way back in).
- Why a leaf without `use-petr` drops internet traffic (a **negative map-reply**).
- How a collocated border/control plane turns registrations into routes (`route-export site-registrations`) and then into BGP (`redistribute lisp` + `aggregate-address ... summary-only`).
- What "the BGP in SD-Access" really is: eBGP per VRF at the border handoff.

### LISP terms used on this page

| Term | Meaning in this lab |
|------|---------------------|
| **EID** | A host identity: MAC address in L2 instances 8100/8200, IP /32 in L3 instance 4099. |
| **RLOC** | A fabric node's Loopback0: leaf-1 10.0.0.11, leaf-2 10.0.0.12, border-cp 10.0.0.2. |
| **ITR / ETR / xTR** | ITR encapsulates toward a remote RLOC; ETR decapsulates and registers its EIDs. The leaves do both (xTR, "fabric edge"). |
| **MS / MR** | Map-server (stores who-is-where, EID to RLOC) and map-resolver (answers the questions). Both on border-cp. |
| **PETR** (proxy-ETR) | Accepts VXLAN from edges for destinations that are **not** EIDs (the internet) and decapsulates it. |
| **PITR** (proxy-ITR) | Encapsulates traffic arriving from outside toward fabric EIDs. |
| **PxTR** | A node that is both PETR and PITR: here border-cp. |
| **instance-id** | 4099 = VRF CORP (L3 VNI 4099); 8100 = VLAN 100; 8200 = VLAN 200. |
| **Negative map-reply** | The map-resolver's answer "this is not an EID in the fabric". |

## Files

| File | Preconfigured | You build |
|------|---------------|-----------|
| [`t3_lisp_border_underlay.yaml`](t3_lisp_border_underlay.yaml) **(start here)** | OSPF + PIM underlay, VLANs + access ports, wan router (the "internet") | control plane, fabric, border (tasks 2-6) |
| [`t3_lisp_border_full.yaml`](t3_lisp_border_full.yaml) | everything | nothing: reference to compare against |
| [`track3-lisp-border.pdf`](track3-lisp-border.pdf) | | Printable version of this guide |

## Topology

### Physical (underlay: OSPF 1 area 0, PIM-SM RP 10.0.0.1, jumbo MTU)

```text
                  +-----------------------+  Gi1 10.1.0.0/31 - Gi1/0/1 .1  +---------------------------+
                  |         core          |--------------------------------|         border-cp         |
                  | CSR1000v Lo0 10.0.0.1 |                                | Cat9000v-UADP Lo0 10.0.0.2|
                  |       (PIM RP)        |                                |     MS/MR + border        |
                  +-----------------------+                                +---------------------------+
   core Gi2 10.1.0.2 /           \ core Gi3 10.1.0.4                              | Gi1/0/2 172.16.1.0/31
          Gi1/0/1 .3/             \ Gi1/0/1 .5                                    | (VRF CORP)
     +---------------+       +---------------+                                    | Gi1 .1
     |    leaf-1     |       |    leaf-2     |                           +-------------------+
     | Lo0 10.0.0.11 |       | Lo0 10.0.0.12 |                           |        wan        |
     +---------------+       +---------------+                           | CSR1000v AS 65100 |
       Gi1/0/2 |           Gi1/0/2 |    | Gi1/0/3                        | 203.0.113.1       |
             ep-1               ep-2     ep-3                            | 8.8.8.8           |
         VLAN 100           VLAN 100     VLAN 200                        +-------------------+
     192.168.100.10     192.168.100.20   192.168.200.30

   Every leaf: Gi1/0/2 = VLAN 100, Gi1/0/3 = VLAN 200 (anycast gateway .1 for both subnets on both leaves)
```

Roles shown above are the target design. In the underlay file border-cp and the leaves have no LISP, no VRF and no SVIs yet.

| Node | Platform | Addresses | Role |
|------|----------|-----------|------|
| core | CSR1000v | Lo0 10.0.0.1, Gi1 10.1.0.0, Gi2 .2, Gi3 .4 (/31) | underlay, PIM RP |
| border-cp | Cat9000v | Lo0 10.0.0.2, Gi1/0/1 10.1.0.1, Gi1/0/2 172.16.1.0/31 (VRF CORP) | MS/MR + border, BGP AS 65001 |
| leaf-1 / leaf-2 | Cat9000v | Lo0 10.0.0.11 / .12, Gi1/0/1 10.1.0.3 / .5 | fabric edges, anycast GW .1 |
| wan | CSR1000v | Gi1 172.16.1.1, Lo0 203.0.113.1, Lo1 8.8.8.8 | "internet", BGP AS 65100 (preconfigured) |
| ep-1 / ep-2 / ep-3 | ubuntu | 192.168.100.10 / .100.20 / .200.30 | leaf-1 V100 / leaf-2 V100 / leaf-2 V200 |

### Logical design (end state): how a packet from ep-1 reaches 8.8.8.8 and comes back

```text
   +----------- LISP/VXLAN fabric - VRF CORP = instance 4099 -----------+
   |                                                                    |
   |  +--------------------+  (2) VXLAN 4099   +---------------------+  |  (3) native IP   +----------------+
   |  |   leaf-1 (edge)    | ----------------> |      border-cp      | -|---------------> |  wan AS 65100  |
   |  | dynamic-EID ep-1   |                   | MS/MR: site FABRIC  |  |                 | 8.8.8.8        |
   |  | .100.10/32         | <---------------- | proxy-ETR/proxy-ITR |<-|---------------- | 203.0.113.1    |
   |  | use-petr 10.0.0.2  |  (5) VXLAN 4099   | route-export regs   |  |  (4) eBGP: /24s +----------------+
   |  +--------------------+                   +---------------------+  |
   +--------------------------------------------------------------------+
```

1. ep-1 -> 8.8.8.8: leaf-1 map-cache 0.0.0.0/0 -> map-request -> **negative map-reply** (not an EID) -> send to PETR 10.0.0.2.
2. leaf-1 encapsulates in VXLAN VNI 4099 to the border RLOC 10.0.0.2 (`use-petr`).
3. border (proxy-ETR) decapsulates, looks up 8.8.8.8 in VRF CORP (BGP from wan), forwards natively on Gi1/0/2.
4. wan returns to 192.168.100.0/24, learnt from the border (aggregate of the registered /32s, `redistribute lisp`).
5. border (proxy-ITR) finds 192.168.100.10/32 in its site registrations -> VXLAN 4099 to leaf-1 RLOC 10.0.0.11.

The fabric alone is an island: a leaf asks the MR about 8.8.8.8, gets a negative map-reply ("not an EID"), and drops the packet. `use-petr` turns that negative answer into "send it to the border". In the other direction, the border must know every host /32 and where it lives: collocated with the map-server it simply reads its own registration table.

## Before you start

Import `t3_lisp_border_underlay.yaml` and start all nodes. Wait for the Cat9000v nodes to finish booting. The wan router is fully preconfigured (BGP AS 65100, neighbor 172.16.1.0, networks 203.0.113.1/32 and 8.8.8.8/32): you never touch it.

## Step by step

### Task 1 - Check the underlay before anything else

LISP needs only two things from the underlay: every RLOC (Lo0) reachable from every other, and multicast for the L2 flooding. Prove both now, so later problems are not underlay problems.

```text
core#   show ip ospf neighbor                              ! 3 x FULL (border-cp, leaf-1, leaf-2)
leaf-1# show ip route ospf                                 ! 10.0.0.1, .2, .12 /32
leaf-1# ping 10.0.0.12 source Loopback0                    ! RLOC to RLOC
leaf-1# ping 10.0.0.2 source Loopback0                     ! RLOC to the future MS/MR
leaf-1# ping 10.0.0.12 source Loopback0 size 1600 df-bit   ! room for +50 B VXLAN header
core#   show ip pim neighbor                               ! 3 neighbors
leaf-1# show ip pim rp mapping                             ! RP 10.0.0.1 (static)
ep-1$   ping -c2 192.168.100.20                            ! FAILS: no fabric yet (VLAN is per leaf)
```

### Task 2 - Control plane: MS/MR on border-cp

The map-server stores who-is-where (EID to RLOC), the map-resolver answers the questions. Same node, both roles, both address families.

Paste on **border-cp**:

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
| `site FABRIC` / `authentication-key` | The map-server accepts registrations only from ETRs that present this key. |
| `eid-record instance-id 4099 ... accept-more-specifics` | Which EID prefixes may register: the leaves register host /32s inside each /24. |
| `eid-record instance-id 8100 any-mac` | The L2 instances (one per VLAN) accept any MAC address. |
| `service ipv4\|ethernet` / `map-server` `map-resolver` | Turns the MS/MR roles on, per address family (IPv4 for L3, ethernet for L2). |

### Task 3 - Fabric edges: leaf-1 and leaf-2 (identical config)

VRF, LISP RLOC + ITR/ETR, L3 instance 4099, one L2 instance per VLAN, and the anycast gateway SVIs. The only per-leaf value is Lo0, already in the underlay.

Paste on **leaf-1 and leaf-2**:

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

What each fabric command does:

| Command | Why |
|---------|-----|
| `locator-table default` | RLOCs (the underlay loopbacks) live in the global routing table. |
| `locator-set RLOC` / `IPv4-interface Loopback0` | This leaf's RLOC: the outer VXLAN source/destination address. |
| `encapsulation vxlan` | VXLAN data plane (SD-Access) instead of classic LISP UDP 4341. |
| `itr map-resolver` / `etr map-server ... key` | Where the leaf asks for mappings (ITR) and where it registers its EIDs (ETR). |
| `instance-id 4099` + `eid-table vrf CORP` | L3 instance = L3 VNI 4099, bound to VRF CORP. |
| `dynamic-eid EID_VLANx` / `database-mapping` | Hosts detected in that subnet are registered as /32 EIDs with this leaf's RLOC. |
| `map-cache 0.0.0.0/0 map-request` | Any unknown destination in the VRF triggers a map-request. |
| `instance-id 8100` / `eid-table vlan 100` | L2 instance = L2 VNI 8100, bound to VLAN 100 (8200 for VLAN 200). |
| `broadcast-underlay 239.1.1.100` | BUM traffic goes into this underlay multicast group: needs the PIM underlay. |
| `flood arp-nd` / `flood unknown-unicast` | ARP and unknown unicast are flooded through that group. |
| `database-mapping mac locator-set RLOC` | Register locally learnt MACs with the map-server. |
| `interface VlanX`: `mac-address 0000.0c9f.0x00` | Anycast gateway: same IP and same MAC on every leaf, so a host can move. |
| `lisp mobility EID_VLANx` | Ties the SVI subnet to the dynamic-EID: this is how hosts are detected. |
| `no ip redirects` / `ip route-cache same-interface` | Traffic may hairpin on the same SVI without ICMP redirects. |

### Task 4 - Verify the fabric (internet must still fail)

```text
ep-1$ ping -c2 192.168.100.1                            ! own gateway: makes the leaf detect and register ep-1
ep-1$ ping -c2 192.168.100.20                           ! OK (L2 VNI 8100, same subnet across leaves)
ep-1$ ping -c2 192.168.200.30                           ! OK (L3 VNI 4099, routed across leaves)
ep-1$ ping -c2 8.8.8.8                                  ! FAILS: no border yet
border-cp# show lisp site                               ! FABRIC: registrations Up
border-cp# show lisp instance-id 4099 ipv4 server       ! /32 of every endpoint + RLOC
border-cp# show lisp instance-id 8100 ethernet server   ! MACs of ep-1, ep-2
leaf-1#    show lisp instance-id 4099 ipv4 database     ! local dynamic-EID /32s
leaf-1#    show lisp instance-id 4099 ipv4 map-cache    ! remote /32s; 8.8.8.8 -> negative, Drop
leaf-1#    show ip mroute 239.1.1.100                   ! (*,G) toward RP: L2 flood tree
```

The failing ping to 8.8.8.8 is expected. Look at leaf-1's map-cache: the entry covering 8.8.8.8 is negative with action **Drop**. That is the "island" problem the border solves.

### Task 5 - Border on border-cp

Added on top of the MS/MR config from task 2: the VRF and handoff interface, the border part of `router lisp`, and BGP in the VRF. Before this task: `wan# show ip bgp summary` shows neighbor 172.16.1.0 Idle/Active.

Paste on **border-cp**:

```text
vrf definition CORP
 rd 1:4099
 address-family ipv4
 exit-address-family
interface GigabitEthernet1/0/2
 description to wan Gi1 (VRF-lite handoff, VRF CORP)
 no switchport
 vrf forwarding CORP
 ip address 172.16.1.0 255.255.255.254
 no shutdown
router lisp
 locator-table default
 locator-set RLOC
  IPv4-interface Loopback0 priority 10 weight 100
  exit-locator-set
 service ipv4
  encapsulation vxlan
  itr map-resolver 10.0.0.2
  proxy-etr
  proxy-itr 10.0.0.2
  exit-service-ipv4
 instance-id 4099
  remote-rloc-probe on-route-change
  service ipv4
   eid-table vrf CORP
   route-export site-registrations
   distance site-registrations 250
   map-cache site-registration
   exit-service-ipv4
  exit-instance-id
 exit-router-lisp
router bgp 65001
 bgp router-id 10.0.0.2
 bgp log-neighbor-changes
 address-family ipv4 vrf CORP
  aggregate-address 192.168.100.0 255.255.255.0 summary-only
  aggregate-address 192.168.200.0 255.255.255.0 summary-only
  redistribute lisp metric 10
  neighbor 172.16.1.1 remote-as 65100
  neighbor 172.16.1.1 description wan
  neighbor 172.16.1.1 activate
 exit-address-family
```

### Task 6 - Edges: use the border for unknown destinations

Paste on **leaf-1 and leaf-2**:

```text
router lisp
 service ipv4
  use-petr 10.0.0.2
  exit-service-ipv4
 exit-router-lisp
```

What each border command does:

| Command | Why |
|---------|-----|
| `vrf definition CORP` / `rd 1:4099` (border-cp) | The border must hold the same VRF as the edges; the RD is needed only because BGP runs in this VRF. |
| `Gi1/0/2 vrf forwarding CORP` | VRF-lite handoff: the outside world is reached from inside the VRF (one sub-interface/VLAN per VRF in real designs). |
| `locator-set RLOC` | The border is a fabric node too: its Lo0 is the RLOC that edges tunnel to. |
| `proxy-etr` | Accept VXLAN from edges for destinations that are not EIDs (the internet) and decapsulate it. |
| `proxy-itr 10.0.0.2` | Encapsulate traffic arriving from outside toward fabric EIDs, with 10.0.0.2 as the outer source. |
| `itr map-resolver 10.0.0.2` | Where the proxy-ITR resolves EIDs (itself, collocated). |
| `instance-id 4099` / `eid-table vrf CORP` | Binds the border VRF to the fabric L3 VNI. |
| `route-export site-registrations` | Every registered /32 (from the map-server site) is installed in the VRF RIB as a LISP route. |
| `distance site-registrations 250` | Those routes get AD 250 so they never beat a real routing protocol. |
| `map-cache site-registration` | Use the local site registrations as the map-cache: no map-request needed on the collocated border. |
| `router bgp 65001 ... vrf CORP` | eBGP per VRF to the outside: this is "the BGP in SD-Access" (border handoff). |
| `redistribute lisp metric 10` | Puts the exported /32 LISP routes into BGP. |
| `aggregate-address ... summary-only` | Advertise only the /24s outside, hide the host routes. |
| `use-petr 10.0.0.2` (edges) | Where an edge sends traffic whose destination got a negative map-reply (not in the fabric). |

## Verification / Tests

| Test | Action | Expected |
|------|--------|----------|
| A - BGP handoff | wan `show ip bgp` | 192.168.100.0/24 and 192.168.200.0/24 from 172.16.1.0 (only the /24s) |
| B - exported routes | border-cp `show ip route vrf CORP lisp` | /32 of every endpoint, AD 250 |
| C - outbound | ep-1 ping 8.8.8.8 and 203.0.113.1 | works |
| D - negative map-cache | leaf-1 `show lisp instance-id 4099 ipv4 map-cache` | a negative prefix covering 8.8.8.8, action forward-native, sent to the PETR |
| E - every subnet | ep-3 ping 8.8.8.8 | works (from VLAN 200 on leaf-2) |
| F - mobility + border | ep-3 ping 8.8.8.8 running; move ep-3 from leaf-2 Gi1/0/3 to leaf-1 Gi1/0/3 (free VLAN 200 port) | border /32 for .200.30 moves to RLOC 10.0.0.11; ping resumes, wan sees no change |
| G - capture | core Gi1 during C | VXLAN VNI 4099 between 10.0.0.11 and 10.0.0.2; native IP on Gi1/0/2 |

```text
border-cp# show lisp instance-id 4099 ipv4 server      ! registrations (/32s from both leaves)
border-cp# show ip route vrf CORP                      ! l = LISP /32s (AD 250), B = wan
border-cp# show ip bgp vpnv4 vrf CORP                  ! aggregates + wan prefixes
border-cp# show lisp instance-id 4099 ipv4             ! Proxy-ITR / Proxy-ETR: enabled
leaf-1#    show lisp instance-id 4099 ipv4             ! Proxy-ETR (PETR) 10.0.0.2
leaf-1#    show lisp instance-id 4099 ipv4 database    ! local dynamic-EID /32s
leaf-1#    show lisp instance-id 4099 ipv4 map-cache   ! negative entries -> PETR
```

## Troubleshooting

| Symptom | Check |
|---------|-------|
| wan has no 192.168 routes | border `show ip route vrf CORP lisp` empty: route-export missing, or no registrations yet (ping the gateway from the eps) |
| ep -> 8.8.8.8 drops at leaf | leaf map-cache shows Drop not forward-native: `use-petr` missing; `show lisp instance-id 4099 ipv4` lists the PETR |
| Reaches wan, no reply | wan `show ip bgp`: aggregates present? border can `ping vrf CORP 192.168.100.10`? |
| ep cannot ping its own gateway | task 3: SVI up? `show vlan brief` port in VLAN? The SVI is in VRF CORP: `ping vrf CORP 192.168.100.10` |
| No registrations on border-cp | key mismatch (`show lisp site`), `etr map-server 10.0.0.2` missing, Lo0 not reachable (task 1) |
| Same subnet across leaves fails | L2 instance 8100/8200, `broadcast-underlay` group, `show ip mroute 239.1.1.100`, PIM on every link |
| BGP down | VRF RD set, Gi1/0/2 `vrf forwarding CORP` entered before the IP address, `ping vrf CORP 172.16.1.1` |

> **Status (from the PDF):** the fabric part (tasks 2-3) is the configuration already run in the LISP fabric lab. The border commands (`proxy-etr`, `proxy-itr`, `route-export site-registrations`, `map-cache site-registration`, `use-petr`, `redistribute lisp`) follow the SD-Access collocated border/control-plane template and **have not been run on the Cat9000v image**. Keyword placement can differ between IOS-XE releases: if a line is rejected, check it with `?`.

## Check yourself

1. Before Task 6, what does leaf-1 do with a packet from ep-1 to 8.8.8.8, and why?
<details><summary>Answer</summary>

It sends a map-request, gets a negative map-reply (8.8.8.8 is not an EID), and drops the packet. Without `use-petr` there is nowhere to send non-fabric traffic.
</details>

2. Which border role carries traffic out of the fabric, and which one brings the replies back in?
<details><summary>Answer</summary>

Out: proxy-ETR (it decapsulates VXLAN from the edges and forwards natively). Back in: proxy-ITR (it encapsulates outside traffic toward the leaf RLOC).
</details>

3. The map-server has every /32 registered. What makes those /32s appear in the VRF routing table, and then in BGP?
<details><summary>Answer</summary>

`route-export site-registrations` installs them in VRF CORP as LISP routes (AD 250). `redistribute lisp metric 10` puts them into BGP, and `aggregate-address ... summary-only` sends only the /24s to wan.
</details>

4. Why does `distance site-registrations 250` use such a high value?
<details><summary>Answer</summary>

So the exported LISP routes never beat a real routing protocol.
</details>

5. ep-3 moves from leaf-2 to leaf-1 during a ping to 8.8.8.8. What changes on the border, and what changes on wan?
<details><summary>Answer</summary>

On the border, the /32 for 192.168.200.30 moves to RLOC 10.0.0.11. wan sees no change: it only has the /24 aggregate.
</details>

## Next

Time to break things: start the troubleshooting series with [Track 3.1 - LISP troubleshooting (simple)](../track3.1-lisp-ts-simple/). It uses exactly this topology.

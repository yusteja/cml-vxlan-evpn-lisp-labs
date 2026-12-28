# Track 2 - VXLAN BGP EVPN Fabric

> After this lab you can build a spine-leaf VXLAN fabric with a BGP EVPN control plane: L2 stretch, routing between subnets with symmetric IRB, a distributed anycast gateway, ARP suppression, and external routes through a border leaf.

**Level:** Beginner to intermediate · **Prerequisites:** [Track 1 - VXLAN Flood-and-Learn](../track1-vxlan-flood-learn/) (VTEP, VNI, NVE); basic BGP · **Lab size:** 11 nodes: 5 x Nexus 9000v (spine-1, spine-2, leaf-1, leaf-2, leaf-3) + 1 x CSR1000v (ext-rtr) + 4 x Ubuntu hosts (h1-h4)

The fabric: OSPF underlay, iBGP EVPN with the spines as route reflectors, two L2VNIs, one L3VNI (symmetric IRB), distributed anycast gateway, ARP suppression, and a border leaf that exchanges routes with an external router (type-5).

## What you will learn

- **BGP route reflectors** on the spines for the `l2vpn evpn` address family
- **EVPN route types** 2 (MAC/IP), 3 (IMET, the flood list) and 5 (IP prefix)
- **L2VNI** (bridging) vs **L3VNI** (routing between leaves, symmetric IRB)
- **Distributed anycast gateway**: same gateway IP and MAC on every leaf
- **ARP suppression** (`suppress-arp`)
- **Ingress replication via BGP** (no multicast in the underlay)
- A **border leaf** that turns external routes into type-5 routes
- **Host mobility** and the MAC mobility sequence number

### If you know LISP: same job, different tool

| Same job | LISP fabric | BGP EVPN (this lab) |
|---|---|---|
| Where is host X? | leaf registers with the MS, others ask the MR (pull) | leaf advertises type-2 to the RRs, every leaf receives it (push) |
| Central component | map-server / map-resolver | BGP route reflectors (spines) |
| BUM / flood list | broadcast-underlay (multicast) | type-3 IMET routes + ingress replication (or multicast) |
| L2 segment | instance-id 8100 + eid-table vlan 100 | vlan 100 vn-segment 10100 + member vni 10100 |
| VRF | instance-id 4099 + eid-table vrf CORP | vrf context TENANT-A vni 50001 |
| Tunnel interface | auto LISP0.x / L2LISP0.x | interface nve1 |
| Host move | map-notify + SMR | MAC mobility sequence number in type-2 |
| External routes | proxy-ETR / use-petr | type-5 IP prefix routes from the border leaf |

## Files

| File | What it contains | When to use it |
|---|---|---|
| `t2_bgp_evpn_underlay.yaml` | **Start here.** Underlay only: hostnames, OSPF, loopbacks, links, VLANs and host ports, TCAM carving, the whole ext-rtr | Import this and build the fabric yourself (Tasks 0-4) |
| `t2_bgp_evpn_full.yaml` | Everything preconfigured | Reference, or to jump straight to the tests. Also the "healthy" baseline for Tracks 4 and 5 |

Full printable guide: [track2-bgp-evpn.pdf](track2-bgp-evpn.pdf)

## Topology

Physical topology: Nexus 9000v spine-leaf, underlay OSPF area 0 (no multicast), MTU 9216. Every spine connects to every leaf.

```text
              +------------------+            +------------------+
              |     spine-1      |            |     spine-2      |
              |   Nexus 9000v    |            |   Nexus 9000v    |
              | Lo0 10.0.0.1 RR  |            | Lo0 10.0.0.2 RR  |
              +------------------+            +------------------+
                 E1/1 E1/2 E1/3                  E1/1 E1/2 E1/3
                   |    |    |                     |    |    |
                   |    |    +---- to leaf-3 E1/1  |    |    +---- to leaf-3 E1/2
                   |    +--------- to leaf-2 E1/1  |    +--------- to leaf-2 E1/2
                   +-------------- to leaf-1 E1/1  +-------------- to leaf-1 E1/2

         (full mesh: every leaf has E1/1 to spine-1 and E1/2 to spine-2)

        +----------------+  +----------------+  +--------------------+
        |     leaf-1     |  |     leaf-2     |  |  leaf-3 (BORDER)   |
        | Lo0 10.0.0.11  |  | Lo0 10.0.0.12  |  | Lo0 10.0.0.13      |
        | Lo1 10.0.1.11  |  | Lo1 10.0.1.12  |  | Lo1 10.0.1.13      |
        |   VTEP = Lo1   |  |   VTEP = Lo1   |  |   VTEP = Lo1       |
        +----------------+  +----------------+  +--------------------+
          E1/3 |   | E1/4     E1/3 |   | E1/4     E1/3 | 172.16.0.0/31
               |   |               |   |               |
        +-------+ +-------+ +-------+ +-------+   Gi1 | .1
        |  h1   | |  h4   | |  h2   | |  h3   |  +---------------+
        |V100   | |V200   | |V100   | |V200   |  |    ext-rtr    |
        |.100.10| |.200.40| |.100.20| |.200.30|  |CSR1000v 65100 |
        +-------+ +-------+ +-------+ +-------+  |Lo0 203.0.113.1|
                                                 +---------------+

leaf-1/2: E1/3 = VLAN 100, E1/4 = VLAN 200,
          E1/5 / E1/6 = spare VLAN 100 / 200 ports for the mobility test
```

### Underlay link addressing

The rule from the guide: spine-s E1/l = 10.1.s.(2l-2)/31 <-> leaf-l E1/s = 10.1.s.(2l-1)/31. Worked out:

| Spine side | Leaf side |
|---|---|
| spine-1 E1/1 10.1.1.0/31 | leaf-1 E1/1 10.1.1.1/31 |
| spine-1 E1/2 10.1.1.2/31 | leaf-2 E1/1 10.1.1.3/31 |
| spine-1 E1/3 10.1.1.4/31 | leaf-3 E1/1 10.1.1.5/31 |
| spine-2 E1/1 10.1.2.0/31 | leaf-1 E1/2 10.1.2.1/31 |
| spine-2 E1/2 10.1.2.2/31 | leaf-2 E1/2 10.1.2.3/31 |
| spine-2 E1/3 10.1.2.4/31 | leaf-3 E1/2 10.1.2.5/31 |

### Addressing (preconfigured)

| Node | Loopbacks | Links | Role |
|---|---|---|---|
| spine-1 / spine-2 | Lo0 10.0.0.1 / 10.0.0.2 | E1/1-3 to leaf-1..3 | underlay + BGP route reflector |
| leaf-1 | Lo0 10.0.0.11, Lo1 10.0.1.11 | E1/1 10.1.1.1, E1/2 10.1.2.1 | VTEP, hosts h1 (V100), h4 (V200) |
| leaf-2 | Lo0 10.0.0.12, Lo1 10.0.1.12 | E1/1 10.1.1.3, E1/2 10.1.2.3 | VTEP, hosts h2 (V100), h3 (V200) |
| leaf-3 | Lo0 10.0.0.13, Lo1 10.0.1.13 | E1/1 10.1.1.5, E1/2 10.1.2.5 | border leaf, E1/3 to ext-rtr |
| ext-rtr | Lo0 203.0.113.1 | Gi1 172.16.0.1/31 | "Internet", BGP AS 65100 (fully preconfigured) |
| h1 / h2 | | leaf-1 / leaf-2 E1/3 | 192.168.100.10 / .20, gw .1 |
| h4 / h3 | | leaf-1 / leaf-2 E1/4 | 192.168.200.40 / .30, gw .1 |

**Preconfigured:** hostnames, OSPF underlay, loopbacks, /31 links MTU 9216, VLANs and host ports on leaf-1/2, TCAM carving for ARP suppression, the whole ext-rtr.

**Not preconfigured (you add it):** every EVPN/VXLAN feature, BGP, VRF, SVIs, NVE.

### Logical design

BGP EVPN control plane, VXLAN data plane, symmetric IRB.

```text
                 +--------------------------------------------+
                 |     spine-1 / spine-2: route reflectors    |
                 | iBGP AS 65000, l2vpn evpn                  |
                 | no VTEP, no VLANs, no VRF                  |
                 +--------------------------------------------+

 +- VRF TENANT-A = L3VNI 50001 (VLAN 3001 / SVI Vlan3001, no IP) ---------+
 |                                                                         |
 |  ===== L3VNI 50001: routed traffic between leaves (symmetric IRB), ==== |
 |  =====              type-5 prefixes from the border                ==== |
 |        |                     |                        |                 |
 |  +-------------+      +-------------+        +-----------------+        |
 |  |   leaf-1    |      |   leaf-2    |        | leaf-3 BORDER   |        |
 |  | VTEP .1.11  |      | VTEP .1.12  |        | VTEP 10.0.1.13  |        |
 |  | Vlan100 .1  |      | Vlan100 .1  |        | eBGP to ext-rtr |        |
 |  | Vlan200 .1  |      | Vlan200 .1  |        | in VRF          |        |
 |  | (anycast)   |      | (anycast)   |        +-----------------+        |
 |  +-------------+      +-------------+                 |                 |
 |        |                     |                 +---------------+        |
 |  ===== L2VNI 10100 = VLAN 100 (IR via type-3) = | ext-rtr 65100 |        |
 |  ===== L2VNI 10200 = VLAN 200 (IR via type-3) = | 203.0.113.1/32|        |
 |                                                 +---------------+        |
 +-------------------------------------------------------------------------+
```

- Same subnet = bridged in the L2VNI.
- Different subnet = routed by the local anycast gateway, then L3VNI 50001 to the egress leaf.
- Anycast gateway: same IP **and** same MAC 0000.2222.3333 on leaf-1 and leaf-2. ARP for remote hosts is answered locally (`suppress-arp`).

| Object | Value | Where |
|---|---|---|
| BGP | iBGP AS 65000, l2vpn evpn, update-source loopback0 | spines = RR, leaves = clients |
| VRF TENANT-A | L3VNI 50001, VLAN 3001, rd auto, RT auto (65000:50001) | all leaves |
| VLAN 100 / 200 | L2VNI 10100 / 10200, RT auto (65000:10100 / 65000:10200) | leaf-1, leaf-2 |
| Anycast gateway | 192.168.100.1 / 192.168.200.1, MAC 0000.2222.3333 | leaf-1, leaf-2 |
| BUM | ingress-replication protocol bgp (type-3) | leaf-1, leaf-2 |
| External | eBGP leaf-3 VRF TENANT-A <-> ext-rtr AS 65100 | leaf-3 |

| EVPN route type | Carries | You will see it in |
|---|---|---|
| Type 2 - MAC/IP | host MAC (+ IP): "h1 is behind VTEP 10.0.1.11", with L2VNI and L3VNI labels | tests A-D, mobility |
| Type 3 - IMET | "I am a VTEP for VNI 10100": builds the ingress-replication flood list | `show nve peers`, BUM |
| Type 5 - IP prefix | a subnet / external prefix in a VRF, with the L3VNI | 192.168.x.0/24 from leaves, 203.0.113.1 from border |

## Before you start

- Import `t2_bgp_evpn_underlay.yaml` into CML and start it.
- Resources: 5 x Nexus 9000v (about 8-10 GB each) + CSR1000v (4 GB). Each N9Kv takes several minutes to boot.
- **TCAM reload (do not skip):** the TCAM carving for `suppress-arp` is already in the config, but it only becomes active after a reload. Do this once on leaf-1 and leaf-2 (Task 0 below).

## Step by step

### Task 0 - Import, start, TCAM reload

On leaf-1 and leaf-2:

```text
leaf-1# show hardware access-list tcam region | include arp-ether   ! size 0 = not yet active
leaf-1# copy running-config startup-config
leaf-1# reload
```

Why: Nexus 9000v needs the TCAM carving for `suppress-arp` to be active, and that only happens after a reload. Without it, `suppress-arp` is rejected later.

### Task 1 - Verify the underlay

```text
leaf-1# show ip ospf neighbors                      ! spine-1 and spine-2 FULL
leaf-1# show ip route 10.0.1.12                     ! two equal paths (ECMP via both spines)
leaf-1# ping 10.0.1.13 source-interface loopback1   ! VTEP to VTEP
h1$     ping -c2 192.168.100.20                     ! FAILS: no overlay yet
```

### Task 2 - Spines: BGP route reflectors

The spines never see a VXLAN header they have to process: they route the underlay and reflect EVPN routes. `nv overlay evpn` is needed only to enable the l2vpn evpn address family. `send-community extended` is mandatory: route targets and the router MAC travel as extended communities.

On spine-1 (on spine-2 use the same config with `router-id 10.0.0.2`):

```text
nv overlay evpn
feature bgp
router bgp 65000
  router-id 10.0.0.1
  log-neighbor-changes
  address-family l2vpn evpn
  neighbor 10.0.0.11
    remote-as 65000
    description leaf-1
    update-source loopback0
    address-family l2vpn evpn
      send-community
      send-community extended
      route-reflector-client
  neighbor 10.0.0.12
    remote-as 65000
    description leaf-2
    update-source loopback0
    address-family l2vpn evpn
      send-community
      send-community extended
      route-reflector-client
  neighbor 10.0.0.13
    remote-as 65000
    description leaf-3
    update-source loopback0
    address-family l2vpn evpn
      send-community
      send-community extended
      route-reflector-client
```

| Line | Why |
|---|---|
| `nv overlay evpn` | enables the l2vpn evpn address family (the spine is not a VTEP) |
| `update-source loopback0` | BGP runs between loopback0 addresses |
| `send-community extended` | mandatory: route targets and the router MAC travel as extended communities |
| `route-reflector-client` | the spine reflects each leaf's EVPN routes to the other leaves (iBGP does not do this by default) |

Verify (once the leaves are configured too):

```text
spine-1# show bgp l2vpn evpn summary    ! 3 leaves Established, prefixes received
```

### Task 3 - leaf-1 and leaf-2 (identical except router-id)

Order matters on NX-OS: features, anycast MAC, VLAN-to-VNI, VRF with its L3VNI, the L3VNI SVI, the gateway SVIs, NVE, BGP, then the per-L2VNI EVPN settings.

On leaf-1 (on leaf-2 use the same config with `router-id 10.0.0.12`):

```text
nv overlay evpn
feature bgp
feature interface-vlan
feature vn-segment-vlan-based
feature nv overlay
feature fabric forwarding
fabric forwarding anycast-gateway-mac 0000.2222.3333
vlan 100
  vn-segment 10100
vlan 200
  vn-segment 10200
vlan 3001
  name L3VNI-TENANT-A
  vn-segment 50001
vrf context TENANT-A
  vni 50001
  rd auto
  address-family ipv4 unicast
    route-target both auto
    route-target both auto evpn
interface Vlan3001
  description L3VNI for VRF TENANT-A (no IP: transit for routed VXLAN)
  no shutdown
  mtu 9216
  vrf member TENANT-A
  no ip redirects
  ip forward
route-map RM-CONNECTED permit 10
  match tag 12345
interface Vlan100
  description anycast gateway VLAN 100
  no shutdown
  vrf member TENANT-A
  no ip redirects
  ip address 192.168.100.1/24 tag 12345
  fabric forwarding mode anycast-gateway
interface Vlan200
  description anycast gateway VLAN 200
  no shutdown
  vrf member TENANT-A
  no ip redirects
  ip address 192.168.200.1/24 tag 12345
  fabric forwarding mode anycast-gateway
interface nve1
  description VTEP
  no shutdown
  host-reachability protocol bgp
  source-interface loopback1
  member vni 10100
    suppress-arp
    ingress-replication protocol bgp
  member vni 10200
    suppress-arp
    ingress-replication protocol bgp
  member vni 50001 associate-vrf
router bgp 65000
  router-id 10.0.0.11
  log-neighbor-changes
  address-family l2vpn evpn
  neighbor 10.0.0.1
    remote-as 65000
    description spine-1 (route reflector)
    update-source loopback0
    address-family l2vpn evpn
      send-community
      send-community extended
  neighbor 10.0.0.2
    remote-as 65000
    description spine-2 (route reflector)
    update-source loopback0
    address-family l2vpn evpn
      send-community
      send-community extended
  vrf TENANT-A
    address-family ipv4 unicast
      redistribute direct route-map RM-CONNECTED
evpn
  vni 10100 l2
    rd auto
    route-target import auto
    route-target export auto
  vni 10200 l2
    rd auto
    route-target import auto
    route-target export auto
```

| Block | Why |
|---|---|
| `fabric forwarding anycast-gateway-mac` | one gateway MAC for the whole fabric: hosts keep a valid ARP entry when they move |
| `vlan 3001` / `vn-segment 50001` + `vrf context ... vni 50001` | the L3VNI: routed packets between leaves carry VNI 50001 |
| `interface Vlan3001 ... ip forward` | SVI for the L3VNI, no IP: it only gives the VRF a routing interface into the fabric |
| `route-target both auto evpn` | import/export VRF routes into EVPN with RT 65000:50001 |
| `fabric forwarding mode anycast-gateway` | this SVI uses the anycast MAC and is the distributed gateway |
| `ip address ... tag 12345` + route-map | marks the subnets so `redistribute direct` advertises them as type-5 (silent hosts, external) |
| `host-reachability protocol bgp` | learn remote hosts from BGP EVPN, not from flooding (turns off flood-and-learn) |
| `suppress-arp` | leaf answers ARP for known remote hosts from its EVPN table instead of flooding |
| `ingress-replication protocol bgp` | flood list built from type-3 routes: no multicast in the underlay |
| `member vni 50001 associate-vrf` | puts the L3VNI on the VTEP |
| (no `advertise l2vpn evpn`) | removed since NX-OS 9.2(1): VRF routes go into EVPN automatically once the VRF has `vni 50001` + `route-target ... evpn` |
| `evpn` / `vni 10100 l2` / `rd auto` / `route-target auto` | per-L2VNI RD and RT for the type-2/3 routes (RT 65000:10100) |

Verify:

```text
leaf-1# show nve peers     ! 10.0.1.12, 10.0.1.13 Up, LearnType CP
leaf-1# show nve vni       ! 10100/10200 L2, 50001 L3, Mode CP
```

"CP" means **control plane**: compare with "DP" in Track 1.

### Task 4 - Border leaf-3

The border has no hosts, so no L2VNI and no SVI gateway: only the VRF, the L3VNI and an eBGP session in the VRF. Routes from ext-rtr are re-advertised into EVPN as **type-5**; the fabric subnets (type-5 from leaf-1/2) and host /32s go out to ext-rtr.

On leaf-3:

```text
nv overlay evpn
feature bgp
feature interface-vlan
feature vn-segment-vlan-based
feature nv overlay
vlan 3001
  name L3VNI-TENANT-A
  vn-segment 50001
vrf context TENANT-A
  vni 50001
  rd auto
  address-family ipv4 unicast
    route-target both auto
    route-target both auto evpn
interface Vlan3001
  description L3VNI for VRF TENANT-A (no IP: transit for routed VXLAN)
  no shutdown
  mtu 9216
  vrf member TENANT-A
  no ip redirects
  ip forward
interface Ethernet1/3
  vrf member TENANT-A
  ip address 172.16.0.0/31
  no shutdown
interface nve1
  description VTEP (border leaf: L3VNI only)
  no shutdown
  host-reachability protocol bgp
  source-interface loopback1
  member vni 50001 associate-vrf
router bgp 65000
  router-id 10.0.0.13
  log-neighbor-changes
  address-family l2vpn evpn
  neighbor 10.0.0.1
    remote-as 65000
    description spine-1 (route reflector)
    update-source loopback0
    address-family l2vpn evpn
      send-community
      send-community extended
  neighbor 10.0.0.2
    remote-as 65000
    description spine-2 (route reflector)
    update-source loopback0
    address-family l2vpn evpn
      send-community
      send-community extended
  vrf TENANT-A
    address-family ipv4 unicast
    neighbor 172.16.0.1
      remote-as 65100
      description ext-rtr
      address-family ipv4 unicast
```

| Line | Why |
|---|---|
| no `vlan 100/200`, no gateway SVIs | the border has no hosts, so it needs no L2VNI |
| `interface Ethernet1/3` / `vrf member TENANT-A` | the link to ext-rtr lives inside the tenant VRF |
| `member vni 50001 associate-vrf` (only) | the border VTEP carries only the L3VNI |
| `vrf TENANT-A` / `neighbor 172.16.0.1 remote-as 65100` | eBGP in the VRF: external routes come in here and are re-advertised into EVPN as type-5 |

Verify:

```text
leaf-3# show bgp ipv4 unicast vrf TENANT-A   ! 203.0.113.1 from ext-rtr, fabric /24s and /32s
ext-rtr# show ip bgp                         ! 192.168.100.0/24, 192.168.200.0/24 via 172.16.0.0
```

## Tests / Verification

| Test | From / to | Proves |
|---|---|---|
| A - L2 stretch | h1 -> h2 (VLAN 100) | L2VNI 10100, type-2 + type-3 |
| B - L2 stretch | h4 -> h3 (VLAN 200) | L2VNI 10200 |
| C - routed local | h1 -> h4 (both on leaf-1) | anycast GW routes locally, never leaves the leaf |
| D - routed remote | h1 -> h3 | symmetric IRB: VLAN 100 -> L3VNI 50001 -> VLAN 200 on leaf-2 |
| E - external | h1 -> 203.0.113.1 | type-5 from border, eBGP in the VRF |
| F - ARP suppression | h1 arping 192.168.100.20 | leaf-1 answers from its suppression cache (no flood) |
| G - mobility | move h1 to leaf-2 E1/5 | MAC mobility sequence increments, h1 keeps IP + gateway |
| H - on the wire | capture spine-1 E1/1 | VNI 10100 for A, VNI 50001 for D/E, BGP on TCP 179 |

### Test G - host mobility

1. Run a continuous `ping 192.168.200.30` on h1.
2. In CML move h1's link from leaf-1 E1/3 to leaf-2 **E1/5** (spare VLAN 100 port; stop h1 first if CML refuses).
3. Then on h1 run `ping -c3 192.168.100.1` so leaf-2 learns it.

```text
spine-1# show bgp l2vpn evpn 192.168.100.10   ! next hop 10.0.1.11 -> 10.0.1.12
                                              ! 'MAC Mobility Sequence:01' after the move
leaf-1#  show l2route evpn mac all            ! h1 MAC now remote (BGP)
leaf-2#  show l2route evpn mac-ip all         ! h1 now local
```

### Verification commands

```text
spine-1# show bgp l2vpn evpn summary            ! 3 leaves Established, prefixes received
leaf-1#  show nve peers                         ! 10.0.1.12, 10.0.1.13 Up, LearnType CP
leaf-1#  show nve vni                           ! 10100/10200 L2, 50001 L3, Mode CP
leaf-1#  show bgp l2vpn evpn                    ! [2]: MAC/IP, [3]: IMET, [5]: prefix
leaf-1#  show bgp l2vpn evpn route-type 2
leaf-1#  show l2route evpn mac all              ! local vs BGP-learned MACs
leaf-1#  show ip arp suppression-cache detail   ! L = local, R = remote
leaf-1#  show ip route vrf TENANT-A             ! remote /32s via 10.0.1.12, segid 50001
leaf-3#  show bgp ipv4 unicast vrf TENANT-A     ! 203.0.113.1 from ext-rtr, fabric /24s and /32s
ext-rtr# show ip bgp                            ! 192.168.100.0/24, 192.168.200.0/24 via 172.16.0.0
```

## Troubleshooting

| Symptom | Check |
|---|---|
| BGP Idle/Active | loopback0 reachable? `update-source loopback0` on both sides, `nv overlay evpn` on the spine |
| BGP up, no EVPN routes on leaves | spine missing `route-reflector-client` or `send-community extended` |
| No nve peers | type-3 routes missing (`ingress-replication protocol bgp`), VTEP loopback1 not in OSPF |
| Same subnet OK, routed fails | L3VNI: `vni 50001` in the VRF, Vlan3001 up, `member vni 50001 associate-vrf` |
| suppress-arp rejected | TCAM carving not active yet: save and reload (Task 0) |
| Gateway ping fails | SVI needs `feature interface-vlan` and an up port in the VLAN |

> **Status:** NX-OS syntax follows the Nexus 9000 VXLAN configuration guide. This lab has not been booted on your CML image yet: if a line is rejected at boot, it is skipped silently, so check with `show run nv overlay` and `show run bgp`.

## Check yourself

1. Why must the spines have `send-community extended` toward every leaf?

<details><summary>Answer</summary>

Route targets and the router MAC travel as extended communities. Without them the leaves receive EVPN routes they cannot import. The troubleshooting table lists this as a cause of "BGP up, no EVPN routes on leaves".

</details>

2. h1 (VLAN 100, leaf-1) pings h3 (VLAN 200, leaf-2). Which VNI does the packet carry across the fabric, and why?

<details><summary>Answer</summary>

VNI 50001, the L3VNI. Different subnet traffic is routed by the local anycast gateway on leaf-1, then sent over L3VNI 50001 to the egress leaf, which routes it into VLAN 200. This is symmetric IRB (test D).

</details>

3. What do EVPN route types 2, 3 and 5 each carry?

<details><summary>Answer</summary>

Type 2 (MAC/IP): a host MAC (+ IP) and the VTEP it is behind, with L2VNI and L3VNI labels. Type 3 (IMET): "I am a VTEP for this VNI", which builds the ingress-replication flood list. Type 5 (IP prefix): a subnet or external prefix in a VRF, with the L3VNI.

</details>

4. Why do both leaves use the same anycast gateway MAC 0000.2222.3333?

<details><summary>Answer</summary>

So there is one gateway MAC for the whole fabric. When a host moves to another leaf, its ARP entry for the gateway is still valid and routing keeps working immediately.

</details>

5. Why does the border leaf-3 have no VLAN 100/200 and no gateway SVIs?

<details><summary>Answer</summary>

It has no hosts, so it needs no L2VNI and no SVI gateway. It only needs the VRF, the L3VNI and the eBGP session to ext-rtr inside the VRF.

</details>

## Next

Continue with [Track 4 - EVPN Fabric Fault Hunt](../track4-evpn-troubleshooting/): this same fabric with five planted faults to find and fix.

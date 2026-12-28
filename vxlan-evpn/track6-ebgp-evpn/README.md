# Track 6 - eBGP Underlay + eBGP EVPN Overlay

> Build the Track 2 fabric again, but with no OSPF and no route reflectors: eBGP builds the underlay and eBGP carries EVPN.

**Level:** Intermediate · **Prerequisites:** [Track 2 - BGP EVPN](../track2-bgp-evpn/) · **Lab size:** 5 x Nexus 9000v (8-10 GB RAM each) + 1 x CSR1000v (ext-rtr) + 4 Ubuntu hosts

The data plane (VXLAN, L2VNIs, L3VNI, anycast gateway) is the same as Track 2. Only the control plane changes. With it come four details that break a fabric if you miss them. This lab teaches those four details.

## What you will learn

- How to build an **eBGP underlay**: one BGP session per physical /31 link, carrying only the loopbacks.
- How to build an **eBGP EVPN overlay**: a second BGP session between loopbacks (Lo0 to Lo0).
- The four eBGP-specific settings, and what breaks without each one:
  1. `ebgp-multihop 2` (the overlay session runs between loopbacks)
  2. `retain route-target all` (the spines must keep EVPN routes)
  3. `set ip next-hop unchanged` (the next hop must stay the VTEP)
  4. Manual route targets (auto RT is different on every leaf)
- Why BGP needs `maximum-paths` for ECMP, while OSPF does it on its own.

Track 2 vs Track 6 at a glance:

| Topic | Track 2 (iBGP, OSPF underlay) | Track 6 (eBGP everywhere) |
|---|---|---|
| Underlay | OSPF area 0 | eBGP ipv4 unicast on every /31 link |
| Overlay | iBGP AS 65000, spines = route reflectors | eBGP, spines = plain eBGP peers (no RR) |
| Spine keeps EVPN routes | automatic for an RR | needs `retain route-target all` |
| Next hop (VTEP) | iBGP never changes it | eBGP rewrites it: needs `set ip next-hop unchanged` |
| Overlay session | iBGP loopbacks, any TTL | eBGP loopbacks: `ebgp-multihop 2` |
| Route target | auto = 65000:VNI, same on every leaf | auto = **own ASN**:VNI, differs per leaf: use manual RTs (or rewrite) |
| ECMP | OSPF equal cost | BGP `maximum-paths` (default 1) |
| Loop prevention | RR originator-ID / cluster-list | AS path (matters if leaves share an AS, see the design variant below) |

## Files

| File | What it is |
|---|---|
| `t6_ebgp_evpn_base.yaml` | **Start here (option A).** Hostnames, loopbacks, /31 link IPs (MTU 9216), VLANs + host ports, TCAM carving, full ext-rtr. **No routing protocol at all.** |
| `t6_ebgp_evpn_underlay.yaml` | **Start here (option B).** Base + the eBGP underlay (Tasks 2-3) already done. **No EVPN, no VXLAN.** |
| `t6_ebgp_evpn_full.yaml` | Everything from this lesson preconfigured (reference). |
| [`track6-ebgp-evpn.pdf`](track6-ebgp-evpn.pdf) | The original lab guide (printable). |

**Which file should I use?**

- **Option A - build everything:** import `t6_ebgp_evpn_base.yaml` and do Task 0 to Task 7.
- **Option B - skip to the overlay:** import `t6_ebgp_evpn_underlay.yaml`. Do Task 0 (TCAM reload), run the Task 4 checks, and when they pass continue with Task 5.

## Topology

Same cabling and addressing as Track 2. New: one AS per leaf, and both spines share AS 65000.

```text
        +--------------------+                 +--------------------+
        | spine-1   AS 65000 |                 | spine-2   AS 65000 |
        | Lo0 10.0.0.1       |                 | Lo0 10.0.0.2       |
        +--------------------+                 +--------------------+
              E1/1 E1/2 E1/3                         E1/1 E1/2 E1/3
              (every spine has one /31 link to every leaf, see the table)

 +--------------------+  +--------------------+  +--------------------------+
 | leaf-1   AS 65001  |  | leaf-2   AS 65002  |  | leaf-3  AS 65003 BORDER  |
 | Lo0 10.0.0.11      |  | Lo0 10.0.0.12      |  | Lo0 10.0.0.13            |
 | Lo1 10.0.1.11 VTEP |  | Lo1 10.0.1.12 VTEP |  | Lo1 10.0.1.13 VTEP       |
 +--------------------+  +--------------------+  +--------------------------+
    E1/3       E1/4         E1/3       E1/4          E1/3 172.16.0.0/31
     |          |            |          |              |
    h1         h4           h2         h3            Gi1 172.16.0.1/31
 VLAN 100   VLAN 200     VLAN 100   VLAN 200       ext-rtr (CSR1000v)
 .100.10    .200.40      .100.20    .200.30        AS 65100, Lo0 203.0.113.1
```

**AS plan and addressing (preconfigured)**

| Node | AS | Loopbacks | Links |
|---|---|---|---|
| spine-1 / spine-2 | 65000 (shared) | Lo0 10.0.0.1 / 10.0.0.2 | E1/1-3 to leaf-1..3: 10.1.s.0 / .2 / .4 |
| leaf-1 | 65001 | Lo0 10.0.0.11, Lo1 10.0.1.11 (VTEP) | E1/1 10.1.1.1, E1/2 10.1.2.1; h1 E1/3 (V100), h4 E1/4 (V200) |
| leaf-2 | 65002 | Lo0 10.0.0.12, Lo1 10.0.1.12 (VTEP) | E1/1 10.1.1.3, E1/2 10.1.2.3; h2 E1/3 (V100), h3 E1/4 (V200) |
| leaf-3 border | 65003 | Lo0 10.0.0.13, Lo1 10.0.1.13 (VTEP) | E1/1 10.1.1.5, E1/2 10.1.2.5; E1/3 172.16.0.0/31 to ext-rtr |
| ext-rtr | 65100 | Lo0 203.0.113.1 | Gi1 172.16.0.1/31, peers with 65003 (preconfigured) |

**Link rule:** spine-s E1/l = 10.1.s.(2l-2)/31 <-> leaf-l E1/s = 10.1.s.(2l-1)/31. Example: spine-2 E1/3 10.1.2.4 <-> leaf-3 E1/2 10.1.2.5.

| Spine side | Leaf side |
|---|---|
| spine-1 E1/1 10.1.1.0 | leaf-1 E1/1 10.1.1.1 |
| spine-1 E1/2 10.1.1.2 | leaf-2 E1/1 10.1.1.3 |
| spine-1 E1/3 10.1.1.4 | leaf-3 E1/1 10.1.1.5 |
| spine-2 E1/1 10.1.2.0 | leaf-1 E1/2 10.1.2.1 |
| spine-2 E1/2 10.1.2.2 | leaf-2 E1/2 10.1.2.3 |
| spine-2 E1/3 10.1.2.4 | leaf-3 E1/2 10.1.2.5 |

**Why the spines share one AS:** leaf-1 learns leaf-2's loopback via spine-1 *and* spine-2 with the same AS path (65000 65002). So `maximum-paths` gives ECMP without `bestpath as-path multipath-relax`. Also, a route can never go leaf - spine - leaf - spine: the second spine sees its own AS 65000 in the path and drops it.

**BGP sessions per leaf: 2 underlay + 2 overlay**

```text
   spine-1 AS 65000                          spine-2 AS 65000
   Lo0 10.0.0.1                              Lo0 10.0.0.2
        \  .                                    .  /
         \   .  EVPN (Lo0 <-> Lo0)       EVPN .   /
 10.1.1.0 \    .                            .    / 10.1.2.0
 10.1.1.1  \     .                        .     /  10.1.2.1
            \      .                    .      /
              leaf-1 AS 65001  Lo0 10.0.0.11 / VTEP 10.0.1.11

   solid  = underlay: eBGP ipv4 unicast, link IP to link IP, TTL 1. Carries the loopbacks.
   dotted = overlay:  eBGP l2vpn evpn, Lo0 to Lo0, update-source loopback0 + ebgp-multihop 2.
                      Carries type-2/3/5.
```

Why two separate sessions? Each layer can be checked alone. And with 2+ links per spine, the EVPN session survives a link failure.

## Before you start

### Task 0 - Import, start, TCAM reload

Import your chosen YAML into CML and start it.

`suppress-arp` (Task 6) needs TCAM space for ARP, and a new TCAM carving only takes effect after a reload. Do this once on the **leaf switches only** (leaf-1, leaf-2, leaf-3). The spines never run VXLAN, so they need nothing.

Paste this as is on each leaf. `reload` asks a yes/no question: answer `y`.

```text
configure terminal
hardware access-list tcam region racl 512
hardware access-list tcam region arp-ether 256 double-wide
end
copy run start
reload
```

After the reload, check that arp-ether shows size 256 (0 means not active):

```text
show hardware access-list tcam region | include arp-ether
```

Notes:

- `racl 512` shrinks the routed-ACL region to free space. The 9000v has a fixed TCAM, so a region must shrink before another can grow.
- If NX-OS rejects the arp-ether line, check that the racl line went in first.
- leaf-3 has no L2VNI and does not use `suppress-arp`, so on leaf-3 this step is harmless but optional.
- The base YAML already carries these two lines for leaf-1 and leaf-2. If `show run | include tcam` shows them, just save and reload.

## Step by step

For every config block: log in to the device named above the block, type `configure terminal`, then paste.

### Task 1 - Check the links

There is no routing protocol yet, so only directly connected addresses answer.

```text
leaf-1# show ip interface brief                   ! E1/1 10.1.1.1, E1/2 10.1.2.1, lo0, lo1 up
leaf-1# ping 10.1.1.0                             ! spine-1 link: works
leaf-1# ping 10.0.1.12 source-interface loopback1  ! FAILS: nobody advertises loopbacks yet
```

### Task 2 - Spines: eBGP underlay

One neighbor per link. `remote-as` = the leaf's own AS. The spine advertises its Lo0 (needed later for the overlay sessions).

**spine-1:**

```text
feature bgp
router bgp 65000
  router-id 10.0.0.1
  log-neighbor-changes
  address-family ipv4 unicast
    network 10.0.0.1/32
  neighbor 10.1.1.1
    remote-as 65001
    description leaf-1 underlay
    address-family ipv4 unicast
  neighbor 10.1.1.3
    remote-as 65002
    description leaf-2 underlay
    address-family ipv4 unicast
  neighbor 10.1.1.5
    remote-as 65003
    description leaf-3 underlay
    address-family ipv4 unicast
```

<details><summary>spine-2 (same idea with 10.0.0.2 and the 10.1.2.x leaf addresses)</summary>

```text
feature bgp
router bgp 65000
  router-id 10.0.0.2
  log-neighbor-changes
  address-family ipv4 unicast
    network 10.0.0.2/32
  neighbor 10.1.2.1
    remote-as 65001
    description leaf-1 underlay
    address-family ipv4 unicast
  neighbor 10.1.2.3
    remote-as 65002
    description leaf-2 underlay
    address-family ipv4 unicast
  neighbor 10.1.2.5
    remote-as 65003
    description leaf-3 underlay
    address-family ipv4 unicast
```

</details>

### Task 3 - Leaves: eBGP underlay

Each leaf advertises Lo0 (for BGP overlay peering) and Lo1 (the VTEP).

**leaf-1:**

```text
feature bgp
router bgp 65001
  router-id 10.0.0.11
  log-neighbor-changes
  address-family ipv4 unicast
    network 10.0.0.11/32
    network 10.0.1.11/32
    maximum-paths 4
  neighbor 10.1.1.0
    remote-as 65000
    description spine-1 underlay
    address-family ipv4 unicast
  neighbor 10.1.2.0
    remote-as 65000
    description spine-2 underlay
    address-family ipv4 unicast
```

<details><summary>leaf-2 (AS 65002, 10.0.0.12 / 10.0.1.12, neighbors 10.1.1.2 / 10.1.2.2)</summary>

```text
feature bgp
router bgp 65002
  router-id 10.0.0.12
  log-neighbor-changes
  address-family ipv4 unicast
    network 10.0.0.12/32
    network 10.0.1.12/32
    maximum-paths 4
  neighbor 10.1.1.2
    remote-as 65000
    description spine-1 underlay
    address-family ipv4 unicast
  neighbor 10.1.2.2
    remote-as 65000
    description spine-2 underlay
    address-family ipv4 unicast
```

</details>

<details><summary>leaf-3 (AS 65003, 10.0.0.13 / 10.0.1.13, neighbors 10.1.1.4 / 10.1.2.4)</summary>

```text
feature bgp
router bgp 65003
  router-id 10.0.0.13
  log-neighbor-changes
  address-family ipv4 unicast
    network 10.0.0.13/32
    network 10.0.1.13/32
    maximum-paths 4
  neighbor 10.1.1.4
    remote-as 65000
    description spine-1 underlay
    address-family ipv4 unicast
  neighbor 10.1.2.4
    remote-as 65000
    description spine-2 underlay
    address-family ipv4 unicast
```

</details>

| Line | Why |
|---|---|
| `neighbor 10.1.1.0` + `remote-as 65000` | Peer on the link address. It is directly connected, so plain eBGP with TTL 1 works and the session follows the physical link. |
| `network 10.0.0.11/32` + `10.0.1.11/32` | The only routes the underlay must carry: every loopback. Nothing in BGP is advertised unless you say so. |
| `maximum-paths 4` | BGP installs ONE best path by default. Without it, leaf-1 sends all VXLAN traffic over one spine (still works, half the bandwidth). |
| no route-map on the neighbors | NX-OS sends and accepts eBGP routes without a policy. IOS-XR would not (RFC 8212): it needs a `route-policy` in and out. |

### Task 4 - Verify the underlay

```text
leaf-1# show bgp ipv4 unicast summary             ! 10.1.1.0 + 10.1.2.0, State/PfxRcd = a number
leaf-1# show bgp ipv4 unicast 10.0.1.12          ! two paths, AS path 65000 65002, both 'multipath'
leaf-1# show ip route 10.0.1.12                  ! ubest 2: via 10.1.1.0 and 10.1.2.0, [20/0] = eBGP
leaf-1# ping 10.0.1.12 source-interface loopback1
leaf-1# ping 10.0.1.13 source-interface loopback1 packet-size 8972 df-bit count 3  ! jumbo
leaf-1# ping 10.0.0.1 source-interface loopback0 ! spine Lo0: needed for the overlay session
h1$     ping -c2 192.168.100.20                  ! still FAILS: no overlay yet
```

> **Starting from `t6_ebgp_evpn_underlay.yaml`?** Tasks 2 and 3 are already in it. Do Task 0 (TCAM reload), run the Task 4 checks above, and when they pass continue here with Task 5.

### Task 5 - Spines: eBGP EVPN overlay

The spines still have no VTEP, no VLAN and no VRF. They only pass EVPN routes between leaves.

**spine-1 and spine-2 (the block is identical on both):**

```text
nv overlay evpn
route-map RM-NH-UNCHANGED permit 10
  set ip next-hop unchanged
router bgp 65000
  address-family l2vpn evpn
    retain route-target all
  neighbor 10.0.0.11
    remote-as 65001
    description leaf-1 overlay (EVPN)
    update-source loopback0
    ebgp-multihop 2
    address-family l2vpn evpn
      send-community
      send-community extended
      route-map RM-NH-UNCHANGED out
  neighbor 10.0.0.12
    remote-as 65002
    description leaf-2 overlay (EVPN)
    update-source loopback0
    ebgp-multihop 2
    address-family l2vpn evpn
      send-community
      send-community extended
      route-map RM-NH-UNCHANGED out
  neighbor 10.0.0.13
    remote-as 65003
    description leaf-3 overlay (EVPN)
    update-source loopback0
    ebgp-multihop 2
    address-family l2vpn evpn
      send-community
      send-community extended
      route-map RM-NH-UNCHANGED out
```

| Line | Why (and what breaks without it) |
|---|---|
| `nv overlay evpn` | Enables the l2vpn evpn address family. No NVE interface is created on a spine. |
| `update-source loopback0` | The overlay session runs Lo0 to Lo0, independent of any single link. |
| `ebgp-multihop 2` | eBGP expects a directly connected peer (TTL 1). Lo0 is one routed hop away. Without it the session never comes up. |
| `retain route-target all` | An eBGP speaker drops EVPN routes whose RT matches no local VNI/VRF. A spine has none, so it would drop **everything** and pass nothing on. (An iBGP RR keeps them automatically.) |
| `set ip next-hop unchanged` (route-map out) | eBGP sets the next hop to itself. The next hop of an EVPN route IS the VTEP. Without this, leaves try to send VXLAN to the spine's Lo0, which is not a VTEP, and traffic is dropped. |
| `send-community` + `extended` | Route targets, router MAC and encapsulation are extended communities. Without them nothing is imported. |

### Task 6 - leaf-1 and leaf-2: VXLAN + eBGP EVPN

The VXLAN part is Track 2 unchanged. The differences: the BGP AS and neighbors, `ebgp-multihop 2`, and **manual route targets**.

**leaf-1** (for **leaf-2**, paste the same block but change `router bgp 65001` to `router bgp 65002`):

```text
nv overlay evpn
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
    route-target import 65000:50001 evpn
    route-target export 65000:50001 evpn
interface Vlan3001
  description L3VNI for VRF TENANT-A (no IP)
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
router bgp 65001
  address-family l2vpn evpn
  neighbor 10.0.0.1
    remote-as 65000
    description spine-1 overlay (EVPN)
    update-source loopback0
    ebgp-multihop 2
    address-family l2vpn evpn
      send-community
      send-community extended
  neighbor 10.0.0.2
    remote-as 65000
    description spine-2 overlay (EVPN)
    update-source loopback0
    ebgp-multihop 2
    address-family l2vpn evpn
      send-community
      send-community extended
  vrf TENANT-A
    address-family ipv4 unicast
      redistribute direct route-map RM-CONNECTED
evpn
  vni 10100 l2
    rd auto
    route-target import 65000:10100
    route-target export 65000:10100
  vni 10200 l2
    rd auto
    route-target import 65000:10200
    route-target export 65000:10200
```

**Why manual route targets?**

| | leaf-1 (AS 65001) | leaf-2 (AS 65002) | Result |
|---|---|---|---|
| `route-target ... auto` | exports/imports 65001:10100 | exports/imports 65002:10100 | neither imports the other's routes: VLAN 100 is split in two |
| manual (this lab) | 65000:10100 | 65000:10100 | match |

Auto RT = *local ASN*:VNI. With iBGP all leaves share the ASN, so auto just works. With eBGP each leaf has its own ASN. Two fixes:

1. Manual RTs everywhere (used here: readable, the same on every leaf).
2. Keep `auto` and add `rewrite-evpn-rt-asn` under each leaf's EVPN neighbor. The leaf rewrites the ASN in received RTs to its own before importing. With this option every leaf must use auto.

The same applies to the L3VNI: `route-target import/export 65000:50001 evpn` in the VRF.

### Task 7 - Border leaf-3

Same idea as Track 2: VRF, L3VNI and an eBGP session in the VRF, but in AS 65003. ext-rtr is preconfigured with `neighbor 172.16.0.0 remote-as 65003`.

**leaf-3:**

```text
nv overlay evpn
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
    route-target import 65000:50001 evpn
    route-target export 65000:50001 evpn
interface Vlan3001
  description L3VNI for VRF TENANT-A (no IP)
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
router bgp 65003
  address-family l2vpn evpn
  neighbor 10.0.0.1
    remote-as 65000
    description spine-1 overlay (EVPN)
    update-source loopback0
    ebgp-multihop 2
    address-family l2vpn evpn
      send-community
      send-community extended
  neighbor 10.0.0.2
    remote-as 65000
    description spine-2 overlay (EVPN)
    update-source loopback0
    ebgp-multihop 2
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

## Tests / Verification

| Test | From / to | Proves |
|---|---|---|
| A - L2 stretch | h1 -> h2 (VLAN 100) | L2VNI 10100, manual RT matches on both leaves |
| B - L2 stretch | h4 -> h3 (VLAN 200) | L2VNI 10200 |
| C - routed remote | h1 -> h3 | L3VNI 50001, RT 65000:50001 |
| D - external | h1 -> 203.0.113.1 | type-5 from leaf-3 via the spines, next hop still 10.0.1.13 |
| E - ECMP | leaf-1 `show ip route 10.0.1.12` | two eBGP paths installed |
| F - link failure | shut leaf-1 E1/1 during a ping h1 -> h3 | traffic recovers via spine-2 (see the note: both sessions to spine-1 drop) |

**Test F note:** leaf-1's path to spine-1's Lo0 was only via E1/1 (spine-2 never re-advertises spine-1's Lo0: same AS 65000). So with E1/1 down the leaf-1 - spine-1 overlay session also drops after the hold timer, and EVPN routes keep flowing via spine-2. Traffic should recover once the underlay converges. This is the eBGP version of "one link = one spine".

```text
leaf-1#  show bgp l2vpn evpn summary              ! 10.0.0.1 + 10.0.0.2 Established (AS 65000)
spine-1# show bgp l2vpn evpn summary              ! 3 leaves, PfxRcd > 0
spine-1# show bgp l2vpn evpn                      ! routes present = retain route-target all works
spine-1# show bgp l2vpn evpn 192.168.100.20       ! next hop 10.0.1.12, path 65002
leaf-1#  show bgp l2vpn evpn 192.168.100.20       ! NH 10.0.1.12 (NOT 10.0.0.x), path 65000 65002
                                                  ! RT:65000:10100 RT:65000:50001
leaf-1#  show nve peers                           ! 10.0.1.12 + 10.0.1.13 Up, LearnType CP
leaf-1#  show l2route evpn mac all                ! h2/h3 MACs via BGP from 10.0.1.12
leaf-1#  show ip route vrf TENANT-A               ! /32s via 10.0.1.12 segid 50001
                                                  ! 203.0.113.1 via 10.0.1.13
ext-rtr# show ip bgp                              ! 192.168.100.0/24 path 65003 65000 6500x
```

Read the AS path to see who originated a route: the last ASN is the leaf, and 65000 in the middle is the spine layer. On ext-rtr you see the whole fabric as AS-path hops. This is why some designs strip private ASNs at the border (`remove-private-as`).

## Troubleshooting

| Symptom | Check |
|---|---|
| Underlay BGP Idle | link IPs and remote-as on both ends, `feature bgp`, interfaces up |
| Overlay BGP stuck Idle/Active, underlay fine | Lo0 reachable (`ping ... source-interface loopback0`)? `ebgp-multihop 2` and `update-source loopback0` on BOTH ends |
| Overlay up, spine shows 0 EVPN routes | spine missing `retain route-target all` |
| Leaves see routes but next hop is 10.0.0.x | spine missing `route-map ... out` with `set ip next-hop unchanged` on that neighbor |
| Routes present, MAC not imported | RT mismatch: `show bgp l2vpn evpn <ip>` shows the RT the sender used; compare with `show run evpn` |
| Only one path to other VTEPs | `maximum-paths` missing under `address-family ipv4 unicast` |
| spine rejects `address-family l2vpn evpn` | add `nv overlay evpn` (and if still refused, `feature nv overlay`) |

### Design variant (theory): all leaves in one AS

Some designs put every leaf in the same AS (for example 65001). Then two eBGP loop-prevention checks bite:

| Where | What happens | Fix |
|---|---|---|
| leaf-2 receives leaf-1's routes | AS path 65000 65001 contains its own AS: dropped | leaves: `allowas-in` under the neighbor's address families |
| spine sends to leaf-2 | NX-OS does not even advertise a route to a peer whose AS is already in the path | spines: `disable-peer-as-check` under the neighbor's l2vpn evpn (and ipv4) address family |

One AS per leaf avoids both knobs, so it is the more common choice. One AS per *vPC pair* or per rack is also used. The RT discussion is the same either way.

> **Status:** NX-OS syntax follows the Nexus 9000 VXLAN BGP EVPN guide (eBGP underlay chapter). Not booted on the CML image yet. A rejected line is skipped silently at boot, so check with `show run bgp` and `show run nv overlay`. `rewrite-evpn-rt-asn` is mentioned, not configured.

## Check yourself

1. The leaf-to-spine EVPN session is configured, the underlay is up, and `ping 10.0.0.1 source-interface loopback0` works, but the session never comes up. Which line is most likely missing?

<details><summary>Answer</summary>

`ebgp-multihop 2`. eBGP expects a directly connected peer (TTL 1). Lo0 is one routed hop away, so without multihop the session never comes up. It must be on BOTH ends.

</details>

2. The EVPN sessions on a spine are Established, but `show bgp l2vpn evpn` on that spine is empty. Why?

<details><summary>Answer</summary>

The spine is missing `retain route-target all`. An eBGP speaker drops EVPN routes whose RT matches no local VNI/VRF. A spine has none, so it drops everything and passes nothing on.

</details>

3. On leaf-1, h2's route shows next hop 10.0.0.1 instead of 10.0.1.12. What is wrong and what is the effect?

<details><summary>Answer</summary>

The spine rewrote the next hop to its own Lo0 (normal eBGP behaviour) because `route-map RM-NH-UNCHANGED out` with `set ip next-hop unchanged` is missing. leaf-1 then sends VXLAN to the spine, which is not a VTEP, and traffic is dropped.

</details>

4. Why does this lab use manual route targets (65000:VNI) instead of `route-target auto`?

<details><summary>Answer</summary>

Auto RT = local ASN:VNI. Every leaf has its own ASN, so leaf-1 would use 65001:10100 and leaf-2 65002:10100. Neither imports the other's routes and VLAN 100 is split in two. The alternative is auto on all leaves plus `rewrite-evpn-rt-asn`.

</details>

5. Everything works, but `show ip route 10.0.1.12` on leaf-1 shows only one path. What is missing?

<details><summary>Answer</summary>

`maximum-paths 4` under `address-family ipv4 unicast`. BGP installs one best path by default. Traffic still works, but over one spine only (half the bandwidth).

</details>

## Next

Go to [Track 6.1 - eBGP EVPN Fault Hunt](../track6.1-ebgp-evpn-ts/): the same fabric with five planted eBGP-specific faults.

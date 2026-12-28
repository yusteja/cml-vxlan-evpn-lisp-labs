# Track 7 - vPC + Anycast VTEP

> Dual-home a server to two leaves: vPC makes the pair look like one switch to the server, and anycast VTEP makes it look like one VTEP to the fabric.

**Level:** Intermediate · **Prerequisites:** [Track 2 - BGP EVPN](../track2-bgp-evpn/) and [Track 6 - eBGP EVPN](../track6-ebgp-evpn/) · **Lab size:** 5 x Nexus 9000v (8-10 GB RAM each) + 4 Ubuntu hosts

Real servers connect to **two** leaves. vPC makes leaf-1 and leaf-2 look like one switch to the server (one LACP partner). **Anycast VTEP** makes them look like one VTEP to the rest of the fabric (one shared address, the VIP).

The lab starts with only the OSPF underlay running. You build the overlay yourself: spine route reflectors, a standalone VTEP (leaf-3), then the vPC pair with anycast VTEP.

## What you will learn

- What each vPC piece does: domain, peer-link, peer-keepalive, role priority.
- How to bond a Linux server (LACP) to two Nexus switches with a vPC.
- How an anycast VTEP works: a shared VIP on loopback1, used as the next hop for MAC routes.
- Why `advertise-pip` and `advertise virtual-rmac` are needed on a vPC pair.
- Why a backup underlay over the peer-link (`system nve infra-vlans` + Vlan3900) protects a leaf that loses its uplinks.
- What an orphan port is.

| Piece | Solves | Without it |
|---|---|---|
| vPC domain + peer-link + keepalive | two switches act as one LACP partner for srv1 | srv1 can only bond to one switch (or STP blocks a link) |
| VIP 10.0.1.100 (lo1 secondary, same on both) | one VTEP address for srv1's MAC: remote leaves ECMP to either peer | srv1's MAC flaps between two VTEPs (10.0.1.11 / .12) |
| `advertise-pip` | type-5 (prefix) routes use each peer's own address (PIP) | a prefix only one peer has is sent to the VIP: may land on the peer without it |
| `advertise virtual-rmac` | a shared router MAC for the VIP, own RMAC for the PIP | routed traffic to the VIP may carry the wrong router MAC |
| backup SVI Vlan3900 + `system nve infra-vlans` | a leaf that loses both uplinks still reaches the underlay via its peer | that leaf black-holes the traffic srv1 hashes to it |
| orphan port (h-orph) | a single-homed host on one peer | (not a feature: a design fact to understand) |

## Files

| File | What it is |
|---|---|
| `t7_vpc_underlay.yaml` | **Start here.** Underlay only: hostnames, loopbacks, /31 links with OSPF area 0 (MTU 9216), VLANs 100/200 + host ports, mgmt0 keepalive IPs, TCAM lines, srv1 bond. **No BGP, no EVPN, no VXLAN, no vPC on any switch:** you build the whole overlay (Tasks 2-6). |
| `t7_vpc_full.yaml` | Everything from this lesson preconfigured (reference). |
| [`track7-vpc-anycast-vtep.pdf`](track7-vpc-anycast-vtep.pdf) | The original lab guide (printable). |

## Topology

```text
          +----------------------+            +----------------------+
          | spine-1   (BGP RR)   |            | spine-2   (BGP RR)   |
          | Lo0 10.0.0.1         |            | Lo0 10.0.0.2         |
          +----------------------+            +----------------------+
            (every spine has one /31 link to every leaf, OSPF area 0)

 +-------------------+  Po10 = E1/5-6   +-------------------+   +-------------------+
 | leaf-1            |===peer-link======| leaf-2            |   | leaf-3            |
 | Lo0 10.0.0.11     |                  | Lo0 10.0.0.12     |   | Lo0 10.0.0.13     |
 | Lo1 10.0.1.11     |- - mgmt0 - - - - | Lo1 10.0.1.12     |   | Lo1 10.0.1.13     |
 | + VIP 10.0.1.100  |  keepalive .1/.2 | + VIP 10.0.1.100  |   | standalone VTEP   |
 +-------------------+                  +-------------------+   +-------------------+
    E1/4       E1/3                        E1/3                    E1/3       E1/4
     |           \                          /                       |          |
   h-orph         ens2 ---- srv1 ---- ens3                         h3         h4
 VLAN 200 (orphan)   bond0 LACP = vPC 20                       VLAN 100   VLAN 200
 192.168.200.40      192.168.100.10 (VLAN 100)                 .100.30    .200.30
```

srv1 sees ONE LACP partner (the vPC system). Remote leaves see ONE VTEP for srv1: the VIP 10.0.1.100.

**Addressing**

| Node | Addresses | Notes |
|---|---|---|
| spine-1 / spine-2 | Lo0 10.0.0.1 / .2 | OSPF (preconfigured) + iBGP RR (Task 2) |
| leaf-1 | Lo0 10.0.0.11, Lo1 10.0.1.11 + VIP 10.0.1.100, mgmt0 192.168.255.1/24 | vPC role priority 10 (primary) |
| leaf-2 | Lo0 10.0.0.12, Lo1 10.0.1.12 + VIP 10.0.1.100, mgmt0 192.168.255.2/24 | vPC role priority 20 (secondary) |
| leaf-1 / leaf-2 | Po10 = E1/5-6 (peer-link), Vlan3900 10.2.0.0 / .1 /31 | backup underlay over the peer-link |
| leaf-3 | Lo0 10.0.0.13, Lo1 10.0.1.13 | standalone VTEP (Task 3) |
| srv1 | bond0 192.168.100.10 (ens2 -> leaf-1 E1/3, ens3 -> leaf-2 E1/3) | LACP 802.3ad = vPC 20, VLAN 100 |
| h-orph | 192.168.200.40 on leaf-1 E1/4 | orphan: single-homed, VLAN 200 |
| h3 / h4 | 192.168.100.30 / 192.168.200.30 on leaf-3 E1/3 / E1/4 | remote hosts |

**Spine-leaf links** (as Track 2): spine-s E1/l = 10.1.s.(2l-2)/31 <-> leaf-l E1/s = 10.1.s.(2l-1)/31. Example: spine-1 E1/1 10.1.1.0 <-> leaf-1 E1/1 10.1.1.1.

## Before you start

### Task 0 - Import, start, TCAM reload

Import `t7_vpc_underlay.yaml` and start it. `suppress-arp` needs the TCAM carving active, which needs a reload.

On the **leaf switches only** (leaf-1, leaf-2, leaf-3), paste this as is. `reload` asks a yes/no question: answer `y`.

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

## Step by step

For every config block: log in to the device named above the block, type `configure terminal`, then paste.

### Task 1 - Check the underlay

```text
leaf-1#  show ip ospf neighbors                    ! spine-1 + spine-2 FULL
leaf-1#  show ip route ospf                       ! every Lo0 and Lo1, 2 paths each
leaf-1#  ping 10.0.1.13 source-interface loopback1  ! underlay to leaf-3
leaf-1#  ping 192.168.255.2 vrf management          ! keepalive path to leaf-2 works
srv1$    cat /proc/net/bonding/bond0                ! bond exists, 802.3ad, no LACP partner yet
h3$      ping -c2 192.168.100.1                     ! FAILS: no gateway yet (Task 3)
```

If srv1 has no bond0, build it by hand on **srv1** (same as the boot script):

```text
sudo modprobe bonding
sudo ip link add bond0 type bond mode 802.3ad lacp_rate fast miimon 100
for i in ens2 ens3; do sudo ip link set $i down; sudo ip link set $i master bond0; done
sudo ip link set bond0 up; sudo ip addr add 192.168.100.10/24 dev bond0
sudo ip route replace default via 192.168.100.1
```

### Task 2 - Spines: iBGP EVPN route reflectors

The spines get no VTEP, VLAN or VRF: they only reflect EVPN routes. leaf-1 and leaf-2 are listed now; their sessions come up in Task 6 when they get BGP.

**spine-1** (for **spine-2**, paste the same block with `router-id 10.0.0.2`):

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

```text
spine-1# show bgp l2vpn evpn summary   ! leaf-3 up after Task 3, leaf-1/2 Idle until Task 6
```

### Task 3 - leaf-3: standalone VTEP

A normal Track 2 leaf: VLAN-to-VNI, VRF TENANT-A with L3VNI 50001, anycast gateway, NVE and iBGP to both RRs. No vPC pieces. (All leaves are in AS 65000 here, so `route-target auto` is fine, unlike Track 6.)

**leaf-3:**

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

```text
leaf-3# show bgp l2vpn evpn summary     ! 10.0.0.1 + 10.0.0.2 Established
leaf-3# show nve vni                    ! 10100, 10200 Up (L2), 50001 Up (L3)
h3$     ping -c2 192.168.100.1          ! leaf-3 gateway answers
h4$     ping -c2 192.168.100.30         ! h4 -> h3 routed on leaf-3
```

### Task 4 - vPC domain, keepalive, peer-link (leaf-1 and leaf-2)

Configure the keepalive first: the peer-link will not form a vPC adjacency until the peers hear each other on the keepalive.

**leaf-1:**

```text
feature lacp
feature vpc
vpc domain 10
  role priority 10
  peer-keepalive destination 192.168.255.2 source 192.168.255.1 vrf management
  delay restore 150
  peer-gateway
  ip arp synchronize
interface port-channel10
  description vPC peer-link to leaf-2
  switchport
  switchport mode trunk
  spanning-tree port type network
  vpc peer-link
interface Ethernet1/5
  description peer-link member to leaf-2 E1/5
  switchport
  switchport mode trunk
  channel-group 10 mode active
  no shutdown
interface Ethernet1/6
  description peer-link member to leaf-2 E1/6
  switchport
  switchport mode trunk
  channel-group 10 mode active
  no shutdown
```

<details><summary>leaf-2 (role priority 20, keepalive destination 192.168.255.1 source 192.168.255.2)</summary>

```text
feature lacp
feature vpc
vpc domain 10
  role priority 20
  peer-keepalive destination 192.168.255.1 source 192.168.255.2 vrf management
  delay restore 150
  peer-gateway
  ip arp synchronize
interface port-channel10
  description vPC peer-link to leaf-1
  switchport
  switchport mode trunk
  spanning-tree port type network
  vpc peer-link
interface Ethernet1/5
  description peer-link member to leaf-1 E1/5
  switchport
  switchport mode trunk
  channel-group 10 mode active
  no shutdown
interface Ethernet1/6
  description peer-link member to leaf-1 E1/6
  switchport
  switchport mode trunk
  channel-group 10 mode active
  no shutdown
```

</details>

| Line | Why |
|---|---|
| `vpc domain 10` | Same domain ID on both peers. It also derives the vPC system MAC that srv1 sees as its LACP partner. |
| `role priority` | Lower wins = primary. Decides who suspends its vPC ports if the peer-link fails (the secondary). |
| `peer-keepalive ... vrf management` | Heartbeat on a separate path (mgmt0). Tells "peer dead" apart from "peer-link dead" (avoids dual-active). |
| `vpc peer-link` on Po10 | Carries control traffic (MAC/ARP sync, consistency checks) and data only when needed: orphans, failures, BUM. |
| `peer-gateway` | A peer also routes frames sent to the other peer's own MAC (some hosts and appliances do this). |
| `ip arp synchronize` | ARP table copied to the peer: faster convergence after a peer reload. |
| `delay restore 150` | After a reload, keep vPC ports down 150 s so routing and EVPN converge first. |

```text
leaf-1# show vpc brief                ! peer adjacency formed ok, peer-link up, keepalive alive
leaf-1# show vpc peer-keepalive        ! status: peer is alive
leaf-1# show vpc role                  ! primary (leaf-1) / secondary (leaf-2)
leaf-1# show port-channel summary      ! Po10 (SU), E1/5 E1/6 (P)
```

### Task 5 - vPC 20 to srv1

Same on both peers (only the description differs). The port-channel number does not have to match, the `vpc 20` number does.

**leaf-1:**

```text
interface port-channel20
  description vPC 20 to srv1 bond0
  switchport
  switchport mode access
  switchport access vlan 100
  spanning-tree port type edge
  vpc 20
interface Ethernet1/3
  description srv1 ens2 (vPC 20 member)
  switchport
  switchport mode access
  switchport access vlan 100
  channel-group 20 mode active
  no shutdown
```

<details><summary>leaf-2</summary>

```text
interface port-channel20
  description vPC 20 to srv1 bond0
  switchport
  switchport mode access
  switchport access vlan 100
  spanning-tree port type edge
  vpc 20
interface Ethernet1/3
  description srv1 ens3 (vPC 20 member)
  switchport
  switchport mode access
  switchport access vlan 100
  channel-group 20 mode active
  no shutdown
```

</details>

```text
leaf-1# show vpc 20                           ! status up, consistency success
leaf-1# show vpc consistency-parameters vpc 20 ! local and peer values identical
srv1$   cat /proc/net/bonding/bond0           ! both slaves up, SAME Aggregator ID,
                                              ! Partner Mac = the vPC system MAC
srv1$   ping -c2 192.168.100.1                ! still FAILS: no gateway SVI on leaf-1/2 yet
```

### Task 6 - Anycast VTEP + VXLAN EVPN (leaf-1 and leaf-2)

The EVPN part is Track 2. New: the VIP as secondary address on loopback1, the backup underlay SVI, `advertise virtual-rmac` and `advertise-pip`. The VIP is identical on both peers.

**leaf-1:**

```text
nv overlay evpn
feature bgp
feature interface-vlan
feature vn-segment-vlan-based
feature nv overlay
interface loopback1
  ip address 10.0.1.100/32 secondary
vlan 3900
  name VPC-INFRA-BACKUP
system nve infra-vlans 3900
interface Vlan3900
  description backup underlay to leaf-2 over the peer-link
  no shutdown
  mtu 9216
  no ip redirects
  ip address 10.2.0.0/31
  ip ospf network point-to-point
  ip router ospf UNDERLAY area 0.0.0.0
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
  description VTEP (vPC pair: anycast VIP 10.0.1.100)
  no shutdown
  host-reachability protocol bgp
  advertise virtual-rmac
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
    advertise-pip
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

**leaf-2:** paste the same block with three changes:

| leaf-1 line | leaf-2 line |
|---|---|
| `description backup underlay to leaf-2 over the peer-link` (under Vlan3900) | `description backup underlay to leaf-1 over the peer-link` |
| `ip address 10.2.0.0/31` (under Vlan3900) | `ip address 10.2.0.1/31` |
| `router-id 10.0.0.11` | `router-id 10.0.0.12` |

Do **not** change `ip address 10.0.1.100/32 secondary`: the VIP must be the same on both peers.

| Line | Why |
|---|---|
| `ip address 10.0.1.100/32 secondary` (lo1) | The VIP. NVE sources from lo1: MAC routes for srv1 (and every MAC on the pair) carry next hop 10.0.1.100. Must be identical on both peers (vPC consistency check). |
| `system nve infra-vlans 3900` + Vlan3900 | Backup underlay over the peer-link in OSPF. If leaf-2 loses both uplinks, it still reaches the fabric through leaf-1. |
| `advertise virtual-rmac` | Type-2 routes with the VIP carry a virtual router MAC derived from the VIP, the same on both peers. |
| `advertise-pip` | Type-5 routes go out with each peer's own PIP (10.0.1.11 / .12) and own RMAC. A route only one peer has is then sent to that peer, not to the VIP. |
| everything else | Identical to Track 2 leaves (VLAN-VNI, VRF, anycast gateway, NVE, BGP to the RRs). |

## Tests / Verification

```text
leaf-1# show nve interface nve1 detail      ! Primary IP 10.0.1.11, Secondary IP 10.0.1.100,
                                            ! advertise-pip / virtual RMAC enabled
leaf-1# show vpc consistency-parameters global  ! NVE / VNI rows: local = peer
leaf-1# show ip ospf neighbors              ! spines + leaf-2 over Vlan3900
leaf-1# show mac address-table vlan 100     ! srv1 MAC on Po20 (same on leaf-2: synced)
leaf-2# show mac address-table vlan 200     ! h-orph via vPC Peer-Link (orphan of leaf-1)
leaf-3# show nve peers                      ! 10.0.1.100 (MACs) + 10.0.1.11 / .12 (type-5 PIPs)
leaf-3# show bgp l2vpn evpn 192.168.100.10  ! 2 routes (leaf-1 + leaf-2 RDs), NH 10.0.1.100
leaf-3# show bgp l2vpn evpn route-type 5    ! 192.168.100.0/24 via 10.0.1.11 and via 10.0.1.12
leaf-3# show ip route 10.0.1.100            ! ECMP via both spines, both leaves behind it
```

| Test | How | Expect |
|---|---|---|
| A - L2 to the pair | h3 -> srv1 (VLAN 100) | works; leaf-3 encapsulates to 10.0.1.100, either peer delivers |
| B - routed | h4 -> srv1, srv1 -> h4 | works via L3VNI 50001 |
| C - orphan | h4 -> h-orph | works; check leaf-2 MAC table: some traffic may land on leaf-2 and cross the peer-link |
| D - member link fails | `ping -i 0.2` h3 -> srv1, shut leaf-1 E1/3 | a few drops at most; LACP removes the link, leaf-1 forwards via the peer-link |
| E - peer fails | stop the leaf-1 node during the ping | recovers after convergence: leaf-2 alone answers for the VIP |
| F - uplinks fail | shut leaf-2 E1/1 and E1/2 | leaf-2 `show ip route 10.0.1.13` via Vlan3900; srv1 keeps reaching h3 |
| G - peer-link fails | shut Po10 on leaf-1 | leaf-2 (secondary) suspends vPC 20; srv1 continues on leaf-1 only. `show vpc` on both |

Restore each failure before the next test (`no shutdown`, start the node, wait for `show vpc` to show everything up).

## Troubleshooting

| Symptom | Check |
|---|---|
| peer adjacency not formed | `show vpc peer-keepalive` (IPs, vrf management, mgmt0 cabled), same domain ID, Po10 up with `vpc peer-link` |
| vPC 20 down / suspended | `show vpc consistency-parameters vpc 20`: LACP mode, access VLAN, speed must match on both peers |
| srv1 uses one NIC only | `/proc/net/bonding/bond0`: different Aggregator IDs = the two leaves do not look like one partner |
| remote leaves see 10.0.1.11/.12 for srv1's MAC | VIP missing or different on one peer: `show nve interface nve1 detail` |
| type-5 next hop = 10.0.1.100 | `advertise-pip` missing under `address-family l2vpn evpn` |
| traffic lost when a leaf loses its uplinks | Vlan3900 in OSPF? `show ip ospf neighbors` must list the peer over Vlan3900 |

> **Status:** syntax follows the Nexus 9000 VXLAN BGP EVPN guide (vPC chapter). Not booted on the CML image yet. vPC on Nexus 9000v works for labs but has data-plane limitations: the failure tests (D-G) may converge more slowly or differently than real hardware. `system nve infra-vlans` may be rejected on some releases: check `show run | include infra`. The srv1 bond depends on the Ubuntu image; use the manual commands in Task 1 if needed.

## Check yourself

1. Po10 is up on both leaves, but `show vpc brief` says the peer adjacency is not formed. What do you check first?

<details><summary>Answer</summary>

The peer-keepalive: `show vpc peer-keepalive`. The peer-link will not form a vPC adjacency until the peers hear each other on the keepalive (mgmt0, vrf management). Also check the same domain ID on both peers.

</details>

2. Why do leaf-1 and leaf-2 both carry `ip address 10.0.1.100/32 secondary` on loopback1?

<details><summary>Answer</summary>

It is the VIP. MAC routes for srv1 carry next hop 10.0.1.100, so remote leaves see ONE VTEP for srv1 and can ECMP to either peer. Without a shared VIP, srv1's MAC would flap between two VTEPs (10.0.1.11 / .12). It must be identical on both peers.

</details>

3. On leaf-3, the type-5 route for 192.168.100.0/24 from leaf-1 has next hop 10.0.1.100. What is missing on leaf-1, and why does it matter?

<details><summary>Answer</summary>

`advertise-pip` under `address-family l2vpn evpn`. With it, type-5 routes use each peer's own PIP. Without it, a prefix that only one peer has is sent to the VIP and may land on the peer that does not have it.

</details>

4. If the peer-link fails, which leaf suspends its vPC ports, and why that one?

<details><summary>Answer</summary>

leaf-2, the secondary. `role priority` decides the role: lower wins = primary (leaf-1 has 10, leaf-2 has 20). The secondary suspends its vPC ports, so srv1 continues on leaf-1 only (Test G).

</details>

5. What is h-orph, and why may some of its traffic cross the peer-link?

<details><summary>Answer</summary>

An orphan port: a single-homed host on one peer (leaf-1 E1/4). Traffic for it can land on leaf-2 (for example traffic sent to the VIP), and leaf-2 must send it over the peer-link to leaf-1. On leaf-2, `show mac address-table vlan 200` shows h-orph via the vPC peer-link.

</details>

## Next

Go to [Track 7.1 - vPC Fault Hunt](../track7.1-vpc-ts/): the same fabric with four planted vPC faults.

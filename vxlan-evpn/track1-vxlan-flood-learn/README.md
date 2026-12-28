# Track 1 - VXLAN Flood-and-Learn

> After this lab you can build a VXLAN overlay with no control plane on Nexus 9000v, stretch two VLANs across an IP fabric, and explain how VTEPs learn MAC addresses from the data plane.

**Level:** Beginner (first VXLAN lab) · **Prerequisites:** basic VLANs, OSPF and IP routing; nothing earlier in this repo · **Lab size:** 7 nodes: 3 x Nexus 9000v (spine-1, leaf-1, leaf-2) + 4 x Ubuntu hosts (h1-h4)

This is the "before" picture. Everything the later labs add (BGP EVPN, LISP, ARP suppression, anycast gateway) exists to fix the problems you will see here.

## What you will learn

- What a **VTEP** is, and why it uses a loopback (Lo1) as its source address
- What a **VNI** is, and how a VLAN is mapped to a VNI (`vn-segment`)
- The **NVE interface** (`interface nve1`): one per switch, it carries all VNIs
- How **BUM traffic** (broadcast, unknown unicast, multicast) is carried over **underlay multicast** (PIM sparse-mode)
- **MAC learning from the data plane**: exactly like a normal switch, but across an IP network
- The **head-end (ingress) replication** alternative, with no multicast at all (Task 4)
- Why flood-and-learn gives you L2 only: no routing between subnets

## Files

| File | What it contains | When to use it |
|---|---|---|
| `t1_vxlan_flood_learn_underlay.yaml` | **Start here.** Underlay only: hostnames, OSPF, PIM, loopbacks, links, VLANs, host ports, host IPs | Import this and build the overlay yourself (Tasks 0-4) |
| `t1_vxlan_flood_learn_full.yaml` | Same lab with the VXLAN overlay (multicast BUM) already configured | Reference, or to jump straight to the tests |
| `t1_vxlan_flood_learn_static_ir_full.yaml` | Full lab using static ingress replication instead of multicast (spine runs OSPF only, no multicast). Also has test SVIs on the leaves for switch-to-switch pings | Reference for Task 4, or the fallback if multicast BUM does not work on your N9Kv image |

Full printable guide: [track1-vxlan-flood-learn.pdf](track1-vxlan-flood-learn.pdf)

## Topology

Physical topology: Nexus 9000v, underlay OSPF + PIM-SM (RP 10.0.0.1 on spine-1), MTU 9216.

```text
                         +----------------------+
                         |       spine-1        |
                         |     Nexus 9000v      |
                         | Lo0 10.0.0.1 (PIM RP)|
                         +----------------------+
              E1/1 10.1.1.0/31 /          \ E1/2 10.1.1.2/31
                              /            \
              E1/1 10.1.1.1  /              \  E1/1 10.1.1.3
         +----------------------+      +----------------------+
         |        leaf-1        |      |        leaf-2        |
         | Lo0 10.0.0.11        |      | Lo0 10.0.0.12        |
         | Lo1 10.0.1.11 (VTEP) |      | Lo1 10.0.1.12 (VTEP) |
         +----------------------+      +----------------------+
            E1/3 |      | E1/4            E1/3 |      | E1/4
                 |      |                      |      |
         +---------+  +---------+      +---------+  +---------+
         |   h1    |  |   h3    |      |   h2    |  |   h4    |
         | VLAN100 |  | VLAN200 |      | VLAN100 |  | VLAN200 |
         | .100.10 |  | .200.30 |      | .100.20 |  | .200.40 |
         +---------+  +---------+      +---------+  +---------+

Both leaves: E1/3 = access VLAN 100, E1/4 = access VLAN 200
```

### Addressing (preconfigured)

| Node | Interface | Address | Role |
|---|---|---|---|
| spine-1 | Lo0 / E1/1 / E1/2 | 10.0.0.1 / 10.1.1.0/31 / 10.1.1.2/31 | underlay only, PIM RP. Knows nothing about VXLAN |
| leaf-1 | Lo0 / Lo1 / E1/1 | 10.0.0.11 / 10.0.1.11 / 10.1.1.1/31 | VTEP (source = Lo1) |
| leaf-2 | Lo0 / Lo1 / E1/1 | 10.0.0.12 / 10.0.1.12 / 10.1.1.3/31 | VTEP (source = Lo1) |
| h1 / h3 | leaf-1 E1/3 / E1/4 | 192.168.100.10 / 192.168.200.30 | VLAN 100 / VLAN 200 |
| h2 / h4 | leaf-2 E1/3 / E1/4 | 192.168.100.20 / 192.168.200.40 | VLAN 100 / VLAN 200 |

**Preconfigured in the underlay YAML:** hostnames, `feature ospf`/`pim`, loopbacks, /31 links with MTU 9216, OSPF UNDERLAY area 0, PIM sparse-mode on links and loopbacks with static RP 10.0.0.1, VLAN 100/200 and the host access ports, host IPs (cloud-init).

**Not preconfigured (you add it):** `feature nv overlay`, the VLAN-to-VNI mapping, `interface nve1`.

### Logical design

Two L2 VNIs. BUM traffic goes to a multicast group. Remote MACs are learned from the data plane.

```text
   leaf-1  VTEP 10.0.1.11                      leaf-2  VTEP 10.0.1.12
   interface nve1 (no control plane)           interface nve1 (no control plane)
          |                                            |
   ======================================================================
     VNI 10100 = VLAN 100      BUM -> 239.1.1.100
   ======================================================================
     VNI 10200 = VLAN 200      BUM -> 239.1.1.200
   ======================================================================
```

| VLAN | VNI | BUM group | Hosts |
|---|---|---|---|
| 100 | 10100 | 239.1.1.100 | h1 (leaf-1), h2 (leaf-2) |
| 200 | 10200 | 239.1.1.200 | h3 (leaf-1), h4 (leaf-2) |

How learning works, step by step:

1. h1 ARPs for h2. leaf-1 encapsulates the broadcast in VXLAN and sends it to 239.1.1.100, so every VTEP in VNI 10100 gets it.
2. leaf-2 learns that h1's MAC is behind VTEP 10.0.1.11 (from the outer source IP). h2 replies by unicast VXLAN.
3. leaf-1 learns h2's MAC behind 10.0.1.12. No BGP, no LISP, no map-server: the data plane IS the learning.

h1 to h3 (different subnet) never works: flood-and-learn here is pure L2, there is no gateway.

## Before you start

- Import `t1_vxlan_flood_learn_underlay.yaml` into CML and start all nodes.
- Each Nexus 9000v needs about **8-10 GB RAM** and **5-10 minutes** to boot. Wait for the `login:` prompt.
- Switch login: admin / no password set by CML, or the CML default credentials.
- Host login: cisco / cisco.

## Step by step

### Task 0 - Import and start

Import `t1_vxlan_flood_learn_underlay.yaml` and start the lab. Wait until all three switches show the `login:` prompt.

### Task 1 - Verify the underlay

Before building any overlay, prove the underlay works. VXLAN rides on top of it: if VTEP-to-VTEP IP reachability is broken, nothing else will work.

```text
leaf-1# show ip ospf neighbors                      ! spine-1 FULL
leaf-1# ping 10.0.1.12 source-interface loopback1   ! VTEP to VTEP
leaf-1# show ip pim neighbor                        ! spine-1
leaf-1# show ip pim rp                              ! RP 10.0.0.1
h1$     ping -c2 192.168.100.20                     ! FAILS: VLAN 100 is local to each leaf
```

The last ping failing is expected. Right now VLAN 100 on leaf-1 and VLAN 100 on leaf-2 are two separate islands.

### Task 2 - VXLAN overlay on both leaves (identical config)

You need two features, the VLAN-to-VNI mapping, and the NVE interface.

- `source-interface loopback1` sets the VTEP IP (the outer source of every VXLAN packet).
- `mcast-group` tells the VTEP where to send BUM traffic for that VNI **and** makes it join that group (PIM join toward the RP), so it receives the BUM traffic of the other VTEPs.
- There is no `host-reachability protocol bgp`: without it NX-OS runs flood-and-learn.

On leaf-1 **and** leaf-2 (same config on both):

```text
feature nv overlay
feature vn-segment-vlan-based
vlan 100
  vn-segment 10100
vlan 200
  vn-segment 10200
interface nve1
  description VTEP - flood and learn (no control plane)
  no shutdown
  source-interface loopback1
  member vni 10100
    mcast-group 239.1.1.100
  member vni 10200
    mcast-group 239.1.1.200
```

| Command | Why |
|---|---|
| `feature nv overlay` | enables VXLAN (the NVE interface) |
| `feature vn-segment-vlan-based` | allows `vn-segment` under a VLAN |
| `vlan 100` / `vn-segment 10100` | binds VLAN 100 to VNI 10100: frames in VLAN 100 leaving the fabric get VNI 10100 |
| `interface nve1` | the VTEP. One per switch, carries all VNIs |
| `source-interface loopback1` | VTEP address; must be reachable (OSPF) from every other VTEP |
| `member vni 10100` | activates the VNI on this VTEP |
| `mcast-group 239.1.1.100` | BUM destination for this VNI + join it; all VTEPs of a VNI must use the same group |

Verify:

```text
leaf-1# show nve interface nve1 detail
leaf-1# show nve vni                     ! 10100 Up, Mode DP, mcast 239.1.1.100
leaf-1# show nve peers                   ! LearnType DP
leaf-1# show mac address-table vlan 100
leaf-1# show ip mroute 239.1.1.100
```

"Mode DP" and "LearnType DP" mean **data plane**: the VTEP learns from traffic, not from a protocol.

### Task 3 - Run the tests

Now run tests A to G in [Tests / Verification](#tests--verification) below. Do test A **before** sending any host traffic. Then come back for Task 4.

### Task 4 - Replace multicast with static ingress replication

Same lab, no multicast: the VTEP makes one unicast copy of every BUM frame per configured peer (head-end replication). On leaf-1 point to 10.0.1.12, on leaf-2 point to 10.0.1.11.

On leaf-1:

```text
interface nve1
  member vni 10100
    no mcast-group 239.1.1.100
    ingress-replication protocol static
      peer-ip 10.0.1.12
  member vni 10200
    no mcast-group 239.1.1.200
    ingress-replication protocol static
      peer-ip 10.0.1.12
```

On leaf-2 (same, but the peer is leaf-1's VTEP):

```text
interface nve1
  member vni 10100
    no mcast-group 239.1.1.100
    ingress-replication protocol static
      peer-ip 10.0.1.11
  member vni 10200
    no mcast-group 239.1.1.200
    ingress-replication protocol static
      peer-ip 10.0.1.11
```

| Command | Why |
|---|---|
| `no mcast-group ...` | stop using underlay multicast for BUM in this VNI |
| `ingress-replication protocol static` | the VTEP itself copies each BUM frame, one unicast copy per peer |
| `peer-ip 10.0.1.x` | the static flood list: the other VTEP(s) in this VNI |

Repeat tests B and G: ARP now goes as unicast VXLAN to 10.0.1.12, and `show ip mroute` on the spine stays empty.

Think about scale: with 50 leaves every leaf needs 49 `peer-ip` lines, and one BUM frame becomes 49 copies. That static peer list is exactly what BGP EVPN route type 3 builds automatically in Track 2.

## Tests / Verification

| Test | Action | Expected |
|---|---|---|
| A | `show nve peers` on leaf-1 BEFORE any host traffic | **empty**: peers are discovered from traffic, not configured |
| B | h1 ping 192.168.100.20 | works; now `show nve peers` shows 10.0.1.12 (learnt: DP) |
| C | leaf-1 `show mac address-table vlan 100` | h2 MAC on `nve1(10.0.1.12)`: a MAC behind an IP address |
| D | h3 ping 192.168.200.40 | works in VNI 10200 |
| E | h1 ping 192.168.200.30 | **fails**: no gateway, no routing. Flood-and-learn gives you L2 only |
| F | spine-1 `show ip mroute 239.1.1.100` | (\*,G) and (10.0.1.11/32, G), (10.0.1.12/32, G): the VTEPs are multicast sources |
| G | capture spine-1 E1/1 during B | ARP to 239.1.1.100 (UDP 4789, VNI 10100), echo request/reply as unicast VTEP-to-VTEP |

Useful show commands:

```text
leaf-1# show nve interface nve1 detail
leaf-1# show nve vni                     ! 10100 Up, Mode DP, mcast 239.1.1.100
leaf-1# show nve peers                   ! LearnType DP
leaf-1# show mac address-table vlan 100
leaf-1# show ip mroute 239.1.1.100
```

### What you should take away

| Flood-and-learn limitation | Who fixes it |
|---|---|
| Every new MAC is discovered by flooding | EVPN type 2 / LISP registration: MACs are advertised or looked up |
| ARP is always flooded to all VTEPs | ARP suppression (EVPN) / control-plane ARP (LISP) |
| No routing, or a central gateway (hair-pinning) | distributed anycast gateway + L3VNI |
| Peers / flood lists are static or need multicast | EVPN type 3 (IMET) builds the flood list |
| MAC move = wait for ageing or traffic | EVPN MAC mobility sequence numbers / LISP map-notify + SMR |

## Troubleshooting

| Symptom | Check |
|---|---|
| nve1 down | `feature nv overlay`, loopback1 up with an IP, `no shutdown` on nve1 |
| No peers after ping | spine `show ip mroute`: no (S,G) means PIM issue (RP, `ip pim sparse-mode` on lo1 and links). Fall back to Task 4 to isolate |
| Ping works only one way | both leaves use the same group per VNI? MTU 9216 on all underlay links? |
| Line missing after boot | the boot parser skips rejected lines: `show run interface nve1`, re-enter, check with `?` |

> **Platform note:** Nexus 9000v forwards in software and its multicast underlay support depends on the image release. If BUM traffic does not cross the fabric with multicast but unicast VTEP-to-VTEP works, do Task 4: ingress replication is the reliable fallback on N9Kv. These configs follow the NX-OS VXLAN configuration guide and have not yet been run on your CML image.

## Check yourself

1. Why is `show nve peers` empty before any host sends traffic?

<details><summary>Answer</summary>

In flood-and-learn there is no control plane. Peers are discovered from traffic, not configured. Only after h1 pings h2 does leaf-1 see VXLAN packets from 10.0.1.12 and list it as a peer (LearnType DP).

</details>

2. What does `mcast-group 239.1.1.100` do, apart from telling the VTEP where to send BUM traffic?

<details><summary>Answer</summary>

It also makes the VTEP join that group (PIM join toward the RP), so it receives the BUM traffic of the other VTEPs. All VTEPs of a VNI must use the same group.

</details>

3. Why does h1 ping 192.168.200.30 (h3) fail even after the overlay works?

<details><summary>Answer</summary>

h3 is in a different subnet. Flood-and-learn here is pure L2: there is no gateway and no routing. Later labs fix this with a distributed anycast gateway and an L3VNI.

</details>

4. In Task 4, how does leaf-1 know where to send a copy of a broadcast frame, and why does this not scale?

<details><summary>Answer</summary>

It uses the static `peer-ip` list under `ingress-replication protocol static`. With 50 leaves, every leaf needs 49 `peer-ip` lines and one BUM frame becomes 49 copies. BGP EVPN route type 3 builds this list automatically (Track 2).

</details>

5. On leaf-1, where does h2's MAC point in `show mac address-table vlan 100`?

<details><summary>Answer</summary>

To `nve1(10.0.1.12)`: a MAC address behind an IP address (leaf-2's VTEP). leaf-1 learned it from the outer source IP of the VXLAN packet.

</details>

## Next

Continue with [Track 2 - VXLAN BGP EVPN Fabric](../track2-bgp-evpn/): the same ideas, but with a control plane that fixes every limitation in the table above.

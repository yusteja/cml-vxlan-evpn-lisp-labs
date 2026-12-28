# Track 7.1 - vPC Fault Hunt

> Find and fix four planted faults on the vPC pair (leaf-1 and leaf-2) of the Track 7 fabric.

**Level:** Intermediate (troubleshooting) · **Prerequisites:** [Track 7 - vPC + Anycast VTEP](../track7-vpc-anycast-vtep/) · **Lab size:** 5 x Nexus 9000v (8-10 GB RAM each) + 4 Ubuntu hosts

## How this lab works

- The lab boots with **four faults** hidden in the configuration of leaf-1 and leaf-2.
- One is a P1 outage. Two only show in part or during maintenance. One is a design-review finding.
- Work like a real operator: read the ticket, reproduce it, investigate, find the root cause, fix it, prove the fix.

**Rules**

1. No YAML diffing. Do not open the answer key until you have a root cause.
2. Write down the **one command that proves each cause** before you change anything.
3. Leaves need one save + reload for the TCAM carving (Track 7 Task 0). Paste this on each leaf, and answer `y` when `reload` asks:

```text
configure terminal
hardware access-list tcam region racl 512
hardware access-list tcam region arp-ether 256 double-wide
end
copy run start
reload
```

**Method for a vPC pair, in this order:**

| Layer | Check |
|---|---|
| Keepalive | `show vpc peer-keepalive`: alive? |
| Domain / peer-link | `show vpc brief`: peer adjacency formed, peer-link up, role |
| Consistency | `show vpc consistency-parameters global` and `... vpc 20`: local = peer |
| Member ports | `show port-channel summary` on both peers, and the host's bond view |
| Backup underlay | `show ip ospf neighbors`: peer over Vlan3900 |
| VTEP | `show nve interface nve1 detail` (primary, secondary/VIP, advertise-pip), remote `show nve peers` |

## Files

| File | What it is |
|---|---|
| `t71_vpc_broken.yaml` | **Start here.** The Track 7 fabric with 4 planted faults. |
| `t71_vpc_fixed.yaml` | Reference, same as Track 7 full. |
| [`track7.1-vpc-ts.pdf`](track7.1-vpc-ts.pdf) | The original ticket sheet + answer key (printable). |

## Topology

Same topology and addressing as [Track 7](../track7-vpc-anycast-vtep/#topology). The 4 faults are hidden in the configuration, not in the cabling.

```text
          +----------------------+            +----------------------+
          | spine-1   (BGP RR)   |            | spine-2   (BGP RR)   |
          | Lo0 10.0.0.1         |            | Lo0 10.0.0.2         |
          +----------------------+            +----------------------+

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

 Backup underlay: Vlan3900 10.2.0.0/31 (leaf-1) - .1 (leaf-2) over Po10
 Keepalive: mgmt0 192.168.255.1 (leaf-1) <-> 192.168.255.2 (leaf-2), vrf management
```

## Tickets

### T1 - P1 - srv1 completely down after leaf-2 was rebuilt

leaf-2 was replaced and configured from the standard template. Since then srv1 cannot reach anything, not even its gateway. Both leaves are up, the peer-link cables were checked twice, and `show port-channel summary` shows Po10 up on both.

**Reproduce:** `srv1$ ping -c2 192.168.100.1` (fails), `leaf-1# show vpc brief`

| Device | Command | Look at |
|---|---|---|
| leaf-1 + leaf-2 | `show vpc brief` | peer status, keepalive status, vPC 20 status |
| leaf-1 + leaf-2 | `show vpc peer-keepalive` | destination / source IPs, status |
| leaf-2 | `ping 192.168.255.1 vrf management` | does the keepalive path work at all? |
| leaf-2 | `show running-config vpc` | compare with leaf-1 |
| srv1 | `cat /proc/net/bonding/bond0` | LACP partner? |

### T2 - P3 - srv1 only uses one NIC

After T1 is fixed srv1 works, but the server team says its bond runs on one link only: "the second NIC has no LACP partner, or a different one". Nobody touched the server.

**Reproduce:** `srv1$ cat /proc/net/bonding/bond0`, `leaf-1# show vpc 20`

| Device | Command | Look at |
|---|---|---|
| leaf-1 + leaf-2 | `show vpc 20` | status, consistency, reason |
| leaf-1 | `show vpc consistency-parameters vpc 20` | which row differs between local and peer? |
| leaf-1 + leaf-2 | `show port-channel summary` | Po20 flags and member flags |
| srv1 | `cat /proc/net/bonding/bond0` | Aggregator ID and partner MAC per slave |
| leaf-2 | `show running-config interface ethernet1/3` | compare with leaf-1 |

### T3 - P3 - leaf-2 uplink maintenance broke part of srv1's traffic

During a planned fiber swap both uplinks of leaf-2 (E1/1, E1/2) were shut. The design says traffic should continue through the peer. Instead some of srv1's flows to rack 3 stopped until the uplinks came back. Outside the window everything works.

**Reproduce:** `leaf-2# show ip ospf neighbors`. Test: shut leaf-2 E1/1-2, then srv1 -> h3 and srv1 -> h4 pings (and `leaf-2# show ip route 10.0.1.13`).

| Device | Command | Look at |
|---|---|---|
| leaf-1 + leaf-2 | `show ip ospf neighbors` | is there a neighbor over Vlan3900? |
| leaf-2 | `show ip ospf interface brief` | which interfaces run OSPF? |
| leaf-2 | `show running-config interface vlan 3900` | compare with leaf-1 |
| leaf-2 (uplinks shut) | `show ip route 10.0.1.13` | how would leaf-2 reach leaf-3 now? |
| leaf-2 (uplinks shut) | `show nve peers` | |

Remember to `no shutdown` leaf-2 E1/1 and E1/2 again after the test.

### T4 - P4 - leaf-3 does not see leaf-1 as a peer

Design review: on leaf-3 `show nve peers` lists 10.0.1.100 and 10.0.1.12, but not 10.0.1.11. The reviewer expects both PIPs. No user complaints.

**Reproduce:** `leaf-3# show nve peers`, `leaf-3# show bgp l2vpn evpn route-type 5`

| Device | Command | Look at |
|---|---|---|
| leaf-3 | `show nve peers` | which addresses? |
| leaf-3 | `show bgp l2vpn evpn route-type 5` | next hop of 192.168.100.0/24 from each vPC peer (look at the RDs) |
| leaf-1 + leaf-2 | `show nve interface nve1 detail` | advertise-pip state |
| leaf-1 + leaf-2 | `show running-config bgp` | compare address-family l2vpn evpn |

**Interactions:** T1 hides T2 (with no vPC adjacency, vPC 20 is down on both peers anyway): fix T1 first. T3 and T4 can be investigated at any time.

## Hints

Read only when stuck.

<details><summary>Hint for T1</summary>

The peer-link is only half of a vPC. What else must the two peers see before they agree to form the domain?

</details>

<details><summary>Hint for T2</summary>

Type-1 consistency parameters must match exactly on both peers or the secondary suspends the vPC. One of them is about how the port joins the port-channel.

</details>

<details><summary>Hint for T3</summary>

A leaf with no uplinks needs another way into the underlay. The VLAN and SVI exist on both peers. Does the routing protocol know about it?

</details>

<details><summary>Hint for T4</summary>

Who decides whether a type-5 route uses the VIP or the PIP? Compare the two peers.

</details>

## Answer key

Stop here if you have not finished. Each fix is paste-ready: log in to the named device and paste the block.

<details><summary>Answer T1 (spoiler)</summary>

**Device:** leaf-2

**Root cause:** `peer-keepalive destination 192.168.255.11` (should be 192.168.255.1).

**Why this symptom:** The keepalive is the tie-breaker between "peer dead" and "peer-link dead". On a fresh boot the peers will not form the vPC adjacency until they hear each other on it, so the domain never comes up even though Po10 is up. With no adjacency, vPC 20 stays down on both peers: srv1's bond has no LACP partner at all.

**Fix (leaf-2):**

```text
configure terminal
vpc domain 10
  peer-keepalive destination 192.168.255.1 source 192.168.255.2 vrf management
end
```

**Prove it (broken vs fixed):**

| Device | Command | Broken shows | Fixed shows |
|---|---|---|---|
| leaf-2 | `show vpc brief` | peer adjacency not formed, keepalive not operational / suspended | peer adjacency formed ok, keepalive alive |
| leaf-2 | `show vpc peer-keepalive` | destination **192.168.255.11**, peer not reachable | destination 192.168.255.1, peer is alive |
| leaf-2 | `ping 192.168.255.1 vrf management` | works (the path is fine, the config is not) | works |
| leaf-1/2 | `show vpc 20` | down (not formed) | up, consistency success |
| srv1 | `ping -c2 192.168.100.1` | fails | works |

</details>

<details><summary>Answer T2 (spoiler)</summary>

**Device:** leaf-2

**Root cause:** `interface Ethernet1/3 / channel-group 20 mode on` (static) while leaf-1 uses `mode active` (LACP).

**Why this symptom:** The port-channel mode is a type-1 consistency parameter. With a mismatch the vPC secondary (leaf-2, role priority 20) suspends its side of vPC 20. srv1 keeps working over leaf-1 only. Even without the vPC check, a static member never sends LACP, so srv1 would not aggregate that link.

**Fix (leaf-2):**

```text
configure terminal
interface Ethernet1/3
  no channel-group
  channel-group 20 mode active
end
```

Re-check with `show vpc consistency-parameters vpc 20`.

**Prove it (broken vs fixed):**

| Device | Command | Broken shows | Fixed shows |
|---|---|---|---|
| leaf-1 | `show vpc consistency-parameters vpc 20` | mode row: active (local) vs **on** (peer), type 1 | identical |
| leaf-2 | `show vpc 20` | suspended / consistency failed (type-1) | up, success |
| leaf-2 | `show port-channel summary` | Po20 down or member suspended | Po20 (SU), E1/3 (P) |
| srv1 | `cat /proc/net/bonding/bond0` | ens3 not in the active aggregator / no partner | both slaves, same Aggregator ID |

</details>

<details><summary>Answer T3 (spoiler)</summary>

**Device:** leaf-2

**Root cause:** Vlan3900 has its IP address but no `ip router ospf UNDERLAY area 0.0.0.0`.

**Why this symptom:** The backup underlay exists on paper only: no OSPF adjacency over the peer-link. With both uplinks down leaf-2 has no route to any VTEP, but its vPC leg stays up. srv1 keeps hashing some flows to leaf-2, which cannot encapsulate them anywhere. Which flows depends on srv1's hash (layer3+4), hence "some".

**Fix (leaf-2):**

```text
configure terminal
interface Vlan3900
  ip router ospf UNDERLAY area 0.0.0.0
end
```

**Prove it (broken vs fixed):**

| Device | Command | Broken shows | Fixed shows |
|---|---|---|---|
| leaf-1 | `show ip ospf neighbors` | spines only | spines + 10.2.0.1 over Vlan3900 |
| leaf-2 | `show ip ospf interface brief` | no Vlan3900 | Vlan3900 P2P |
| leaf-2 (uplinks shut) | `show ip route 10.0.1.13` | no route | via 10.2.0.0, Vlan3900 |
| srv1 (leaf-2 uplinks shut) | `ping 192.168.100.30` / `192.168.200.30` | one or both may fail (hash) | both work |

</details>

<details><summary>Answer T4 (spoiler)</summary>

**Device:** leaf-1

**Root cause:** `advertise-pip` is missing under `router bgp 65000 / address-family l2vpn evpn`.

**Why this symptom:** Without it leaf-1 advertises its type-5 routes with the VIP 10.0.1.100, so leaf-3 never needs a tunnel to 10.0.1.11. Today both peers have the same subnets, so nothing breaks. It breaks the day a prefix exists on leaf-1 only (an external route, a static route): leaf-3 sends to the VIP, the hash picks leaf-2, and leaf-2 has no route.

**Fix (leaf-1):**

```text
configure terminal
router bgp 65000
  address-family l2vpn evpn
    advertise-pip
end
```

**Prove it (broken vs fixed):**

| Device | Command | Broken shows | Fixed shows |
|---|---|---|---|
| leaf-3 | `show nve peers` | 10.0.1.100, 10.0.1.12 (no .11) | 10.0.1.100, 10.0.1.11, 10.0.1.12 |
| leaf-3 | `show bgp l2vpn evpn route-type 5` | leaf-1 RD: next hop **10.0.1.100**; leaf-2 RD: 10.0.1.12 | leaf-1 RD: 10.0.1.11; leaf-2 RD: 10.0.1.12 |
| leaf-1 | `show nve interface nve1 detail` | advertise-pip disabled (wording varies) | enabled |
| leaf-1 | `show running-config bgp` | no advertise-pip | advertise-pip under l2vpn evpn |

</details>

## Lessons

| Fault | General rule |
|---|---|
| T1 | Po10 up is not vPC up. Check the keepalive first: without it a fresh pair never forms the domain. |
| T2 | Type-1 parameters (LACP mode, speed, access/trunk mode, ...) must match: the secondary suspends on mismatch. Read the consistency table. |
| T3 | A backup path you never tested is not a backup. Verify the OSPF adjacency over Vlan3900, or test by shutting the uplinks. |
| T4 | `advertise-pip` belongs on both peers. A type-5 route with the VIP works until a prefix exists on one peer only. |

> **Status:** not booted on CML yet. "Broken shows" is the expected behaviour from the NX-OS vPC + VXLAN design. Exact wording and some states (T1 adjacency, T2 suspend reason, T3 hash) may differ on 10.6(3) and on the 9000v data plane.

## Next

Go to the [LISP section](../../lisp/) to continue with LISP labs.

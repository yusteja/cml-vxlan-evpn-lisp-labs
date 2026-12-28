# Track 4 - EVPN Fabric Fault Hunt

> After this lab you can troubleshoot a VXLAN BGP EVPN fabric bottom-up: find a root cause with show commands, fix it, and prove the fix with before/after output.

**Level:** Intermediate · **Prerequisites:** [Track 2 - VXLAN BGP EVPN Fabric](../track2-bgp-evpn/) (you need to know what "healthy" looks like) · **Lab size:** 11 nodes, same as Track 2: 5 x Nexus 9000v + 1 x CSR1000v (ext-rtr) + 4 x Ubuntu hosts

The Track 2 fabric, fully configured, with **five faults planted**. Each fault comes as a ticket with the symptom a user or the monitoring would report.

## How this lab works

1. Import `t4_evpn_broken.yaml` into CML and start it. This is the lab you troubleshoot.
2. `t4_evpn_fixed.yaml` is the reference. It is identical to the Track 2 full lab.
3. Do the same TCAM reload as Track 2 (Task 0) on leaf-1 and leaf-2:

```text
leaf-1# show hardware access-list tcam region | include arp-ether   ! size 0 = not yet active
leaf-1# copy running-config startup-config
leaf-1# reload
```

**Rules:**

- Do not diff the YAML files and do not read the answer key until you have a root cause.
- One ticket at a time.
- Before you change anything, write down the command whose output proves the cause.
- After the fix, re-run the test from the ticket.
- Do Track 2 first: you need to know what "healthy" looks like.

### Method: work bottom-up

| Layer | Healthy looks like | Commands |
|---|---|---|
| 1 Underlay | all OSPF neighbors FULL, every Lo0 and Lo1 reachable, 2 ECMP paths | `show ip ospf neighbors`, `show ip route 10.0.1.1x`, `ping ... source-interface loopback1` |
| 2 BGP | every leaf Established to both RRs, prefixes received > 0 | `show bgp l2vpn evpn summary` |
| 3 VTEP | nve1 Up, peers 10.0.1.11/12/13 Up, VNIs Up with the right VRF | `show nve peers`, `show nve vni` |
| 4 EVPN routes | type-2 for every host, type-3 per leaf per VNI, type-5 for subnets + 203.0.113.1 | `show bgp l2vpn evpn`, `... route-type 2/3/5` |
| 5 Tables | MAC, ARP suppression, VRF routes with VXLAN next hops | `show l2route evpn mac all`, `show ip arp suppression-cache detail`, `show ip route vrf TENANT-A` |
| 6 Host | gateway reachable, correct gateway MAC | `ip neigh`, `ping`, `tcpdump` |

## Files

| File | What it contains | When to use it |
|---|---|---|
| `t4_evpn_broken.yaml` | **Start here.** The Track 2 fabric with 5 planted faults | Import and troubleshoot |
| `t4_evpn_fixed.yaml` | The healthy reference (identical to the Track 2 full lab) | Only after you have solved the tickets, or to compare "healthy" output |

Full printable guide: [track4-evpn-troubleshooting.pdf](track4-evpn-troubleshooting.pdf)

## Topology

Same topology as Track 2. The 5 faults are hidden in the configuration, not in the cabling.

```text
              +------------------+            +------------------+
              |     spine-1      |            |     spine-2      |
              | Lo0 10.0.0.1 RR  |            | Lo0 10.0.0.2 RR  |
              +------------------+            +------------------+
                 E1/1 E1/2 E1/3                  E1/1 E1/2 E1/3
                   |    |    +---- to leaf-3 E1/1  |    |    +---- to leaf-3 E1/2
                   |    +--------- to leaf-2 E1/1  |    +--------- to leaf-2 E1/2
                   +-------------- to leaf-1 E1/1  +-------------- to leaf-1 E1/2

        +----------------+  +----------------+  +--------------------+
        |     leaf-1     |  |     leaf-2     |  |  leaf-3 (BORDER)   |
        | Lo0 10.0.0.11  |  | Lo0 10.0.0.12  |  | Lo0 10.0.0.13      |
        | Lo1 10.0.1.11  |  | Lo1 10.0.1.12  |  | Lo1 10.0.1.13      |
        +----------------+  +----------------+  +--------------------+
          E1/3 |   | E1/4     E1/3 |   | E1/4     E1/3 | 172.16.0.0/31
        +-------+ +-------+ +-------+ +-------+   Gi1 | .1
        |  h1   | |  h4   | |  h2   | |  h3   |  +---------------+
        |V100   | |V200   | |V100   | |V200   |  |    ext-rtr    |
        |.100.10| |.200.40| |.100.20| |.200.30|  |CSR1000v 65100 |
        +-------+ +-------+ +-------+ +-------+  |Lo0 203.0.113.1|
                                                 +---------------+

leaf-1/2: E1/3 = VLAN 100, E1/4 = VLAN 200, E1/5 / E1/6 = spare VLAN 100 / 200 ports
Links: spine-s E1/l = 10.1.s.(2l-2)/31 <-> leaf-l E1/s = 10.1.s.(2l-1)/31
       (e.g. spine-2 E1/3 10.1.2.4 - leaf-3 E1/2 10.1.2.5)
```

| Node | Key addresses |
|---|---|
| spine-1 / spine-2 | Lo0 10.0.0.1 / 10.0.0.2 (BGP route reflectors, AS 65000) |
| leaf-1 / leaf-2 / leaf-3 | Lo0 10.0.0.11 / .12 / .13, VTEP Lo1 10.0.1.11 / .12 / .13 |
| ext-rtr | Gi1 172.16.0.1/31, Lo0 203.0.113.1, AS 65100 |
| h1 / h2 (VLAN 100) | 192.168.100.10 / .20, gateway .1 |
| h4 / h3 (VLAN 200) | 192.168.200.40 / .30, gateway .1 |
| VNIs | L2VNI 10100 (VLAN 100), L2VNI 10200 (VLAN 200), L3VNI 50001 (VRF TENANT-A) |
| Anycast gateway MAC | 0000.2222.3333 |

## Tickets

### T1 - P2 - Internet unreachable for all users

Users in VRF TENANT-A cannot reach the internet test address 203.0.113.1. Traffic between users inside the fabric is reported as fine. The network team says "the BGP session to the provider is up".

**Reproduce:** h2 or h3 ping 203.0.113.1 (not h1: T3 also affects leaf-1)

| Device | Command | Look at |
|---|---|---|
| leaf-2 | `show ip route vrf TENANT-A 203.0.113.1` | is there a route? via which next hop, with encap VXLAN? |
| leaf-2 | `show bgp l2vpn evpn 203.0.113.1` | does the type-5 arrive? is the path valid / best? which next hop? |
| leaf-2 | `show nve peers` | which VTEPs are listed? which one do you expect for the internet? |
| leaf-3 | `show bgp vrf TENANT-A ipv4 unicast summary` | is the eBGP session to ext-rtr up? prefixes received? |
| spine-1 | `show ip route 10.0.1.13` | can the fabric reach leaf-3's VTEP address? |
| leaf-3 | `show ip ospf interface brief` | which interfaces are in OSPF? |

### T2 - P3 - VLAN 200 broken between two racks

h4 (leaf-1, VLAN 200) cannot reach h3 (leaf-2, VLAN 200). The server team ran tcpdump on h3 and says "we SEE the pings from h4 arriving and h3 answers them". VLAN 100 between the same two leaves works.

**Reproduce:** h4 ping 192.168.200.30, `tcpdump -ni ens2 icmp` on h3

| Device | Command | Look at |
|---|---|---|
| leaf-1 + leaf-2 | `show bgp l2vpn evpn vni-id 10200` | which routes does each leaf hold for VNI 10200? from which VTEPs? |
| leaf-1 + leaf-2 | `show l2route evpn mac all` | topology 200: which remote MACs are installed, with which next hop? |
| leaf-1 + leaf-2 | `show nve vni ingress-replication` | who is in the flood list for 10200? |
| leaf-2 | `show bgp l2vpn evpn route-type 3` | is leaf-1's [3] route for 10200 there? which RT does it carry? |
| leaf-1 + leaf-2 | `show run \| section evpn` | compare the RD/RT lines for vni 10200 |

### T3 - P2 - Routing from rack 1 broken

Hosts on leaf-1 can reach hosts in their own subnet anywhere in the fabric, and can reach the other subnet if it is on leaf-1. They cannot reach the other subnet on other leaves. Hosts on leaf-2 are fine.

**Reproduce:** h1 ping 192.168.200.30 (fails), h1 ping 192.168.200.40 (works), h2 ping 192.168.200.30 (works)

| Device | Command | Look at |
|---|---|---|
| leaf-1 + leaf-2 | `show nve vni` | compare: which VNIs, which type (L2 / L3), which VRF? |
| leaf-1 | `show run vrf TENANT-A` | compare with leaf-2 |
| spine-1 | `show bgp l2vpn evpn 192.168.100.10` | labels, RTs and Router MAC on leaf-1's host route vs leaf-2's |
| leaf-1 | `show ip route vrf TENANT-A 192.168.200.30` | a /32 via VXLAN, or only the local /24? |
| leaf-2 | `show ip route vrf TENANT-A 192.168.100.10` | does leaf-2 have a host route to leaf-1's host? |

### T4 - P4 - Monitoring alert, no user impact

The monitoring system reports "leaf-1: lost uplink redundancy" since the last change window. Nobody complains, everything still works.

**Reproduce:** `show ip ospf neighbors` on leaf-1, `show ip route 10.0.1.12` on leaf-1

| Device | Command | Look at |
|---|---|---|
| leaf-1 | `show ip ospf neighbors` | how many neighbors, which state? |
| spine-2 | `show ip ospf neighbors` | same from the other side |
| leaf-1 | `show ip route 10.0.1.12` | how many paths (ubest)? |
| leaf-1 + spine-2 | `show interface ethernet1/x \| include MTU` | compare both ends of the leaf-1 - spine-2 link |
| leaf-1 | `show bgp l2vpn evpn summary` | are both BGP sessions still up? why? |

### T5 - P3 - Moved server loses routing for a while

The server team re-cabled h1 from leaf-1 E1/3 to leaf-2 E1/5 (same VLAN 100). After the move h1 could reach h2 (same subnet) immediately, but could not reach anything in 192.168.200.0/24 for up to a minute. They also noticed that on h1 the gateway MAC is different from the one on h2.

**Reproduce:** `ip neigh show 192.168.100.1` on h1 and h2; then do the move while pinging 192.168.200.30

| Device | Command | Look at |
|---|---|---|
| h1 + h2 | `ip neigh show 192.168.100.1` | which MAC does each host use for its gateway? |
| leaf-1 + leaf-2 | `show run \| include anycast-gateway-mac` | compare |
| leaf-1 + leaf-2 | `show mac address-table vlan 100` | find the gateway MAC entry (G flag) on each leaf |

> Some tickets interact: with T1 open, nobody reaches the internet; with T3 open, leaf-1 cannot route to other leaves. Use the tests that isolate one fault (each ticket lists one).

## Hints

Read only when stuck.

<details><summary>Hint for T1</summary>

Is the provider route in the VRF on leaf-2? Look at its next hop and whether that next hop is reachable. `show nve peers` on leaf-1 and leaf-2: how many peers do you expect?

</details>

<details><summary>Hint for T2</summary>

One-way traffic in EVPN is almost always an import problem. Compare `show bgp l2vpn evpn vni-id 10200` on leaf-1 and leaf-2, and look at which route targets each leaf imports (`show bgp l2vpn evpn route-type 3` RTs vs `show run | section evpn`).

</details>

<details><summary>Hint for T3</summary>

Same-leaf routing works, so the SVIs are fine. Inter-leaf routing uses the L3VNI. `show nve vni` on leaf-1 vs leaf-2, `show vrf TENANT-A detail`, `show ip route vrf TENANT-A 192.168.200.30`.

</details>

<details><summary>Hint for T4</summary>

One OSPF neighbor missing. What state is it stuck in? EXSTART/EXCHANGE has one classic cause. Compare both ends of the link.

</details>

<details><summary>Hint for T5</summary>

An anycast gateway only works if it is the same on every leaf: IP **and** MAC. `show run | include anycast-gateway-mac` everywhere.

</details>

## Answer key

Stop here if you have not finished. Each entry: device, root cause, why the symptom looks the way it does, the fix, and how to prove it.

<details><summary>Answer T1 (spoiler)</summary>

**Device:** leaf-3

**Cause:** loopback1 (VTEP source 10.0.1.13) is not advertised in OSPF.

**Why this symptom:** BGP runs between loopback0 addresses, so all sessions are up and the type-5 route for 203.0.113.1 arrives, but its next hop 10.0.1.13 is not in the RIB: the route is not installed, and leaf-3 is missing in `show nve peers`. Classic "control plane up, data plane down".

**Fix**, on leaf-3:

```text
interface loopback1
  ip router ospf UNDERLAY area 0.0.0.0
```

**Prove it** (run before and after the fix):

| Device | Command | Broken shows | Fixed shows |
|---|---|---|---|
| leaf-3 | `show ip ospf interface brief` | Lo0 + uplinks, **no loopback1** | loopback1 listed in area 0 |
| spine-1 | `show ip route 10.0.1.13` | route not found | 10.0.1.13/32 via OSPF |
| leaf-2 | `show bgp l2vpn evpn 203.0.113.1` | path present but **not valid / not best**: next hop 10.0.1.13 unreachable | path is valid, is best path, next hop 10.0.1.13 |
| leaf-2 | `show ip route vrf TENANT-A 203.0.113.1` | route not found | via 10.0.1.13%default ... segid: 50001 encap: VXLAN |
| leaf-2 | `show nve peers` | 10.0.1.11 only | 10.0.1.11 **and 10.0.1.13** |
| leaf-3 | `show bgp vrf TENANT-A ipv4 unicast summary` | 172.16.0.1 Established (the trap: BGP is fine) | same |
| h2 | `ping 203.0.113.1` | fails | works |

</details>

<details><summary>Answer T2 (spoiler)</summary>

**Device:** leaf-2

**Cause:** L2VNI 10200 imports RT 65000:10299 instead of auto (65000:10200).

**Why this symptom:** leaf-2 ignores leaf-1's type-2 (h4 MAC) and type-3 (leaf-1 not in the flood list for 10200). h4 -> h3 works because leaf-1 imports correctly (and answers ARP for h3 from its suppression cache); h3 -> h4 is unknown unicast on leaf-2 with no flood peer: the reply dies. That is the one-way symptom.

**Fix**, on leaf-2:

```text
evpn
  vni 10200 l2
    no route-target import 65000:10299
    route-target import auto
```

**Prove it** (run before and after the fix):

| Device | Command | Broken shows | Fixed shows |
|---|---|---|---|
| leaf-2 | `show run \| section evpn` | vni 10200 l2: route-target import **65000:10299** | route-target import auto |
| leaf-2 | `show bgp l2vpn evpn vni-id 10200` | only local routes (h3, [3] 10.0.1.12) | also h4 MAC / MAC+IP and [3] from 10.0.1.11 |
| leaf-2 | `show nve vni ingress-replication` | 10200: **no remote VTEP** in the list | 10200: 10.0.1.11 |
| leaf-2 | `show l2route evpn mac all` | topology 200: no h4 MAC from BGP | h4 MAC, Prod BGP, next hop 10.0.1.11 |
| leaf-2 | `show mac address-table vlan 200` | no nve1(10.0.1.11) entry | h4 MAC on nve1(10.0.1.11) |
| leaf-1 | `show l2route evpn mac all` | topology 200: h3 MAC via 10.0.1.12 (leaf-1 is healthy: one-way) | same |
| h4 | `ping 192.168.200.30` | fails (h3 sees the request, the reply dies on leaf-2) | works |

</details>

<details><summary>Answer T3 (spoiler)</summary>

**Device:** leaf-1

**Cause:** `vni 50001` missing under `vrf context TENANT-A`.

**Why this symptom:** Without it the VRF has no L3VNI: no router MAC / L3VNI in leaf-1's type-2 routes, remote /32s not installed with a VXLAN next hop, and the line `member vni 50001 associate-vrf` may have been rejected at boot. `show nve vni` on leaf-1 shows no 50001.

**Fix**, on leaf-1:

```text
vrf context TENANT-A
  vni 50001
interface nve1
  member vni 50001 associate-vrf
```

**Prove it** (run before and after the fix):

| Device | Command | Broken shows | Fixed shows |
|---|---|---|---|
| leaf-1 | `show run vrf TENANT-A` | vrf context TENANT-A **without vni 50001** | vni 50001 present |
| leaf-1 | `show nve vni` | 10100, 10200 only: **no 50001 L3** | 50001 Up CP L3 [TENANT-A] |
| leaf-1 | `show run interface nve1` | member vni 50001 associate-vrf may be missing (rejected at boot) | present |
| spine-1 | `show bgp l2vpn evpn 192.168.100.10` | Received label 10100 only, RT 65000:10100 only, **no Router MAC** | label 10100 50001, RT 65000:50001, Router MAC |
| leaf-2 | `show ip route vrf TENANT-A 192.168.100.10` | no /32 from leaf-1 (only the local /24) | /32 via 10.0.1.11 segid 50001 encap VXLAN |
| leaf-1 | `show ip route vrf TENANT-A 192.168.200.30` | no /32 via VXLAN | /32 via 10.0.1.12 segid 50001 encap VXLAN |
| h1 | `ping 192.168.200.30` | fails (ping .200.40 on the same leaf works) | works |

</details>

<details><summary>Answer T4 (spoiler)</summary>

**Device:** spine-2

**Cause:** Ethernet1/1 (to leaf-1) has MTU 1500, leaf-1 E1/2 has 9216.

**Why this symptom:** OSPF compares the interface MTU in the DBD packets: neighbors stay in EXSTART/EXCHANGE. Traffic survives through spine-1 (ECMP lost). Never "fix" this with `mtu-ignore` in a VXLAN fabric: the 50-byte VXLAN overhead needs the jumbo MTU end to end.

**Fix**, on spine-2:

```text
interface Ethernet1/1
  mtu 9216
```

**Prove it** (run before and after the fix):

| Device | Command | Broken shows | Fixed shows |
|---|---|---|---|
| leaf-1 | `show ip ospf neighbors` | spine-1 FULL, spine-2 stuck in **EXSTART/EXCHANGE** (or missing) | both FULL |
| spine-2 | `show interface ethernet1/1 \| include MTU` | **MTU 1500** | MTU 9216 |
| leaf-1 | `show interface ethernet1/2 \| include MTU` | MTU 9216 | MTU 9216 |
| leaf-1 | `show ip route 10.0.1.12` | ubest 1: via spine-1 only | ubest 2: ECMP via both spines |
| leaf-1 | `show bgp l2vpn evpn summary` | both RRs Established: spine-2's Lo0 is still reachable via spine-1 and another leaf (the trap) | same |
| any host | `ping` | works (no user impact) | works |

</details>

<details><summary>Answer T5 (spoiler)</summary>

**Device:** leaf-1

**Cause:** `fabric forwarding anycast-gateway-mac 0000.2222.3334` (leaf-2 has 0000.2222.3333).

**Why this symptom:** h1 learned the gateway as ...3334 on leaf-1. On leaf-2 that MAC is nobody's gateway, so routed traffic is dropped until h1's ARP entry for .1 expires and it re-ARPs. Same subnet works because that is bridged to h2's real MAC.

**Fix**, on leaf-1:

```text
fabric forwarding anycast-gateway-mac 0000.2222.3333
```

Then on h1, flush the old gateway entry:

```text
ip neigh flush all
```

**Prove it** (run before and after the fix):

| Device | Command | Broken shows | Fixed shows |
|---|---|---|---|
| leaf-1 + leaf-2 | `show run \| include anycast-gateway-mac` | leaf-1 **0000.2222.3334**, leaf-2 0000.2222.3333 | both 0000.2222.3333 |
| leaf-1 | `show mac address-table vlan 100` | gateway entry (G) 0000.2222.3334 | gateway entry (G) 0000.2222.3333 |
| h1 + h2 | `ip neigh show 192.168.100.1` | h1: 00:00:22:22:33:34, h2: 00:00:22:22:33:33 | both 00:00:22:22:33:33 (flush on h1: `ip neigh flush all`) |
| h1 | move to leaf-2 E1/5, `ping 192.168.200.30` | fails until h1 re-ARPs for .1 | works right after the move |

</details>

## Lessons

| Fault | General rule |
|---|---|
| T1 | BGP up proves nothing about the data plane: check the next hop of the route and `show nve peers`. |
| T2 | One-way traffic in EVPN = one side does not import. Check RT import on the receiving side of the broken direction. |
| T3 | Bridging works, routing between leaves fails = L3VNI. `show nve vni` must list the L3 VNI with its VRF. |
| T4 | OSPF stuck in EXSTART = MTU. Fabric MTU must be consistent and jumbo on every underlay link. |
| T5 | Anycast gateway = same IP and same MAC everywhere. A mismatch only shows when a host moves. |

## Next

Continue with [Track 5 - EVPN Fault Hunt 2 (harder)](../track5-evpn-troubleshooting-2/): five new faults, and two of them break the rules you just learned.

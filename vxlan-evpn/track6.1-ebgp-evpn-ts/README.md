# Track 6.1 - eBGP EVPN Fault Hunt

> Find and fix five planted faults in the Track 6 fabric (eBGP underlay + eBGP EVPN), all specific to running EVPN over eBGP.

**Level:** Intermediate (troubleshooting) · **Prerequisites:** [Track 6 - eBGP EVPN](../track6-ebgp-evpn/) · **Lab size:** 5 x Nexus 9000v (8-10 GB RAM each) + 1 x CSR1000v (ext-rtr) + 4 Ubuntu hosts

## How this lab works

- The lab boots with **five faults** hidden in the configuration.
- Two tickets have user impact. Two have none until something else fails. One is a capacity issue.
- Work like a real operator: read the ticket, reproduce it, investigate, find the root cause, fix it, prove the fix.

**Rules**

1. No YAML diffing. Do not open the answer key until you have a root cause.
2. For each ticket, write down the **one command whose output proves the cause** before you change anything.
3. Run the "Prove it" table (in the answer key) before and after the fix.
4. leaf-1 and leaf-2 need one save + reload for the TCAM carving (Track 6 Task 0). Paste this on each, and answer `y` when `reload` asks:

```text
configure terminal
hardware access-list tcam region racl 512
hardware access-list tcam region arp-ether 256 double-wide
end
copy run start
reload
```

**Method:** the same layers as Track 4/5, with eBGP-specific checks per layer:

| Layer | Check |
|---|---|
| Underlay BGP | `show bgp ipv4 unicast summary`, `show ip route <VTEP>` (how many paths?) |
| Overlay BGP | `show bgp l2vpn evpn summary` on leaves AND spines |
| Spine table | `show bgp l2vpn evpn` on each spine: does the spine keep routes? |
| Next hop | on the **receiving** leaf: is the next hop a VTEP (10.0.1.x) or a spine (10.0.0.x)? |
| Route target | RTs on the route vs `show run evpn` / VRF imports on the receiver |
| Tables / host | `show l2route evpn mac all`, `show ip route vrf TENANT-A`, ping |

## Files

| File | What it is |
|---|---|
| `t61_ebgp_evpn_broken.yaml` | **Start here.** The Track 6 fabric with 5 planted faults. |
| `t61_ebgp_evpn_fixed.yaml` | Reference, same as Track 6 full. |
| [`track6.1-ebgp-evpn-ts.pdf`](track6.1-ebgp-evpn-ts.pdf) | The original ticket sheet + answer key (printable). |

## Topology

Same topology and addressing as [Track 6](../track6-ebgp-evpn/#topology). The 5 faults are hidden in the configuration, not in the cabling.

```text
        +--------------------+                 +--------------------+
        | spine-1   AS 65000 |                 | spine-2   AS 65000 |
        | Lo0 10.0.0.1       |                 | Lo0 10.0.0.2       |
        +--------------------+                 +--------------------+
              (every spine has one /31 link to every leaf)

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

 Links: spine-s E1/l = 10.1.s.(2l-2)/31 <-> leaf-l E1/s = 10.1.s.(2l-1)/31
```

## Tickets

### T1 - P2 - VLAN 200 broken between racks since leaf-2 was rebuilt

leaf-2 was rebuilt from a template last night. Servers in VLAN 200 on rack 1 cannot reach VLAN 200 servers on rack 2. VLAN 100 between racks works, and routing from VLAN 100 on rack 1 to VLAN 200 on rack 2 works too. "All BGP sessions are up, NVE peers are up."

**Reproduce:** first let h3 talk: `h3 ping -c2 192.168.200.1` (a silent h3 is never learned by leaf-2, so it has no route anywhere). Then: `h4 ping 192.168.200.30` (fails), `h1 ping 192.168.100.20` (works), `h1 ping 192.168.200.30` (works).

| Device | Command | Look at |
|---|---|---|
| leaf-1 | `show l2route evpn mac all` | topology 200: is h3's MAC there? topology 100: is h2's? |
| leaf-1 | `show l2route evpn imet all` | which remote VTEPs are in the flood list for VNI 10200? |
| spine-1 | `show bgp l2vpn evpn 192.168.200.30` | which route targets does h3's route carry? |
| spine-1 | `show bgp l2vpn evpn 192.168.100.20` | compare: which RTs does h2's route carry? |
| leaf-1 | `show ip route vrf TENANT-A 192.168.200.30` | why does routing still work? |
| leaf-2 | `show running-config \| section ^evpn` | compare with leaf-1 |

### T2 - P2 - No internet from anywhere in the fabric

Nobody reaches 203.0.113.1. The provider (ext-rtr) receives both fabric subnets. leaf-1 has a route to 203.0.113.1 with next hop 10.0.1.13, which is the border's VTEP, so the fabric team says "the fabric side is correct, it must be the provider".

**Reproduce:** `h1 ping 203.0.113.1` (fails), `ext-rtr# ping 192.168.100.10 source 203.0.113.1` (fails).

| Device | Command | Look at |
|---|---|---|
| leaf-1 | `show bgp l2vpn evpn 203.0.113.1` | next hop of the type-5 route? |
| leaf-3 | `show bgp l2vpn evpn 192.168.100.10` | next hop of h1's route as leaf-3 sees it |
| leaf-3 | `show ip route vrf TENANT-A 192.168.100.10` | where does leaf-3 send the replies? |
| leaf-3 | `show nve peers` | which peer addresses? are they VTEPs? |
| spine-1 + spine-2 | `show running-config bgp` | compare the three overlay neighbors |

### T3 - P4 - leaf-2 has only one EVPN session

Monitoring: spine-2 shows the overlay neighbor 10.0.0.12 not Established. The underlay sessions on leaf-2 are all up, and `ping 10.0.0.2 source-interface loopback0` from leaf-2 works. No user impact.

**Reproduce:** `spine-2# show bgp l2vpn evpn summary`

| Device | Command | Look at |
|---|---|---|
| spine-2 + leaf-2 | `show bgp l2vpn evpn summary` | state of the leaf-2 - spine-2 session |
| leaf-2 | `show bgp ipv4 unicast summary` | underlay sessions? |
| leaf-2 | `show bgp l2vpn evpn neighbors 10.0.0.2` | "hops away" line, last error |
| leaf-2 | `show bgp l2vpn evpn neighbors 10.0.0.1` | compare with the working session |
| leaf-2 | `show running-config bgp` | compare the two overlay neighbors |

### T4 - P4 - leaf-1 uses only half its uplinks

Capacity report: leaf-1 sends all VXLAN traffic to leaf-2 and leaf-3 over a single spine. Both underlay sessions on leaf-1 are Established and both spines advertise the loopbacks. leaf-2 and leaf-3 spread their traffic over both spines.

**Reproduce:** `leaf-1# show ip route 10.0.1.12`, then the same on leaf-2 for 10.0.1.11.

| Device | Command | Look at |
|---|---|---|
| leaf-1 | `show ip route 10.0.1.12` | how many paths (ubest)? |
| leaf-1 | `show bgp ipv4 unicast 10.0.1.12` | how many paths received? which are marked best / multipath? |
| leaf-2 | `show ip route 10.0.1.11` | what does a healthy leaf show? |
| leaf-1 + leaf-2 | `show running-config bgp` | compare address-family ipv4 unicast |

### T5 - P3 - Failover test failed

Before a spine-1 software upgrade, the team stopped spine-1 in a maintenance window. The whole fabric stopped forwarding between leaves, although every BGP session to spine-2 stayed Established. spine-1 was started again and the window was cancelled.

**Reproduce:** compare `spine-1#` and `spine-2# show bgp l2vpn evpn`. Failover test (after T3 is fixed): stop spine-1, h1 ping h2.

| Device | Command | Look at |
|---|---|---|
| spine-1 + spine-2 | `show bgp l2vpn evpn summary` | sessions and prefixes received |
| spine-1 + spine-2 | `show bgp l2vpn evpn` | how many routes in each table? |
| leaf-1 | `show bgp l2vpn evpn 192.168.100.20` | how many paths, learned from which spine? |
| spine-1 + spine-2 | `show running-config bgp` | compare address-family l2vpn evpn |

**Interactions:** T3 and T5 meet on spine-2. With T3 open, leaf-2 has no session to spine-2 at all, so the T5 failover test also cuts leaf-2 off for a second reason. Fix T3 before you run the failover test. The spine table checks for T5 work at any time. T1 and T2 are independent of the rest.

## Hints

Read only when stuck.

<details><summary>Hint for T1</summary>

Bridging broken, routing fine, one VLAN only. Compare the route targets h3's route carries with what leaf-1 imports for VNI 10200. What does `auto` expand to on a switch in AS 65002?

</details>

<details><summary>Hint for T2</summary>

From leaf-1 the routes look right. Look from leaf-3: where does it think h1 lives? What does eBGP do to the next hop by default?

</details>

<details><summary>Hint for T3</summary>

Underlay up and Lo0 ping works, so it is not reachability. What TTL does an eBGP session use by default, and how far away is a loopback?

</details>

<details><summary>Hint for T4</summary>

BGP installs one best path unless told otherwise. Two received paths are not two installed paths.

</details>

<details><summary>Hint for T5</summary>

A spine has no VRF and no VNI. Which EVPN routes would it import on its own? spine-1 works only because of one line.

</details>

## Answer key

Stop here if you have not finished. Each fix is paste-ready: log in to the named device and paste the block.

<details><summary>Answer T1 (spoiler)</summary>

**Device:** leaf-2

**Root cause:** `evpn / vni 10200 l2 / route-target import auto / export auto` instead of 65000:10200.

**Why this symptom:** On leaf-2 (AS 65002) auto means **65002:10200**. leaf-1 imports 65000:10200, so neither side imports the other's type-2 or type-3 routes for VNI 10200: no MAC, and no flood-list entry for ARP. VLAN 100 still has manual RTs, so it works and the NVE peer stays up. Routing works because h3's MAC+IP route also carries the L3 RT 65000:50001: leaf-1 imports the /32 into VRF TENANT-A and routes via the L3VNI. This is the classic eBGP auto-RT trap. If h3 never sent a packet, leaf-2 never learned it and there is no route at all (not even on the spines): with the flood list broken, nothing makes a silent h3 answer, and even h1 -> h3 fails until h3 talks.

**Fix (leaf-2):**

```text
configure terminal
evpn
  vni 10200 l2
    route-target import 65000:10200
    route-target export 65000:10200
    no route-target import auto
    no route-target export auto
end
```

Alternative design: auto on ALL leaves + `rewrite-evpn-rt-asn` under each EVPN neighbor.

**Prove it (broken vs fixed):**

| Device | Command | Broken shows | Fixed shows |
|---|---|---|---|
| spine-1 | `show bgp l2vpn evpn 192.168.200.30` | RT:**65002:10200** RT:65000:50001 | RT:65000:10200 RT:65000:50001 |
| leaf-1 | `show l2route evpn mac all` | topology 200: no h3 MAC; topology 100: h2 present | both present via 10.0.1.12 |
| leaf-1 | `show l2route evpn imet all` | VNI 10200: no 10.0.1.12 | 10.0.1.12 for 10100 and 10200 |
| leaf-1 | `show nve peers` | 10.0.1.12 Up (the trap) | 10.0.1.12 Up |
| leaf-1 | `show ip route vrf TENANT-A 192.168.200.30` | /32 via 10.0.1.12 segid 50001 (why routing works) | same |
| h4 | `ping 192.168.200.30` | fails | works |

</details>

<details><summary>Answer T2 (spoiler)</summary>

**Device:** spine-1 + spine-2

**Root cause:** The overlay neighbor 10.0.0.13 (leaf-3) has no `route-map RM-NH-UNCHANGED out` on either spine.

**Why this symptom:** Toward leaf-1 and leaf-2 the spines keep the next hop, so leaf-1 correctly sends traffic to 10.0.1.13 and it reaches ext-rtr. Toward leaf-3, eBGP rewrites the next hop to the spine's Lo0 (10.0.0.1 / 10.0.0.2). leaf-3 encapsulates the replies to a spine. The spine is not a VTEP and drops them. One-way traffic: the fault is on the return path.

**Fix (paste on spine-1, then the same on spine-2):**

```text
configure terminal
router bgp 65000
  neighbor 10.0.0.13
    address-family l2vpn evpn
      route-map RM-NH-UNCHANGED out
end
```

Then, on each spine, from exec mode:

```text
clear bgp l2vpn evpn 10.0.0.13 soft out
```

**Prove it (broken vs fixed):**

| Device | Command | Broken shows | Fixed shows |
|---|---|---|---|
| leaf-1 | `show bgp l2vpn evpn 203.0.113.1` | next hop 10.0.1.13 (looks fine) | next hop 10.0.1.13 |
| leaf-3 | `show bgp l2vpn evpn 192.168.100.10` | next hop **10.0.0.1 / 10.0.0.2** | next hop 10.0.1.11 |
| leaf-3 | `show ip route vrf TENANT-A 192.168.100.10` | via 10.0.0.1 (a spine Lo0) | via 10.0.1.11 segid 50001 |
| leaf-3 | `show nve peers` | spine addresses, or no peers (varies) | 10.0.1.11, 10.0.1.12 Up |
| ext-rtr | `ping 192.168.100.10 source 203.0.113.1` | fails | works |
| h1 | `ping 203.0.113.1` | fails | works |

</details>

<details><summary>Answer T3 (spoiler)</summary>

**Device:** leaf-2

**Root cause:** Neighbor 10.0.0.2 (spine-2 overlay) has no `ebgp-multihop 2`. spine-2 has it, leaf-2 does not.

**Why this symptom:** Without multihop, eBGP treats the peer as directly connected (TTL 1, connected check). 10.0.0.2 is a loopback behind a link, so leaf-2 refuses the session. Both sides of a multihop eBGP session need the setting. The session to spine-1 is configured correctly, so all routes still arrive: no impact until spine-1 fails.

**Fix (leaf-2):**

```text
configure terminal
router bgp 65002
  neighbor 10.0.0.2
    ebgp-multihop 2
end
```

**Prove it (broken vs fixed):**

| Device | Command | Broken shows | Fixed shows |
|---|---|---|---|
| spine-2 | `show bgp l2vpn evpn summary` | 10.0.0.12 Idle / Active | 10.0.0.12 Established, PfxRcd > 0 |
| leaf-2 | `show bgp ipv4 unicast summary` | both underlay sessions Established (the trap) | same |
| leaf-2 | `show bgp l2vpn evpn neighbors 10.0.0.2` | not Established; peer "1 hop away" (wording varies) | Established, up to 2 hops away |
| leaf-2 | `ping 10.0.0.2 source-interface loopback0` | works | works |
| leaf-2 | `show running-config bgp` | no ebgp-multihop under 10.0.0.2 | ebgp-multihop 2 under both |

</details>

<details><summary>Answer T4 (spoiler)</summary>

**Device:** leaf-1

**Root cause:** `maximum-paths 4` is missing under `router bgp 65001 / address-family ipv4 unicast`.

**Why this symptom:** leaf-1 receives every loopback from both spines with equal AS paths, but BGP installs only the best one. VXLAN still works (one path is enough), so nobody notices until a capacity report. With OSPF in Track 2, ECMP was automatic. With BGP it is opt-in.

**Fix (leaf-1):**

```text
configure terminal
router bgp 65001
  address-family ipv4 unicast
    maximum-paths 4
end
```

**Prove it (broken vs fixed):**

| Device | Command | Broken shows | Fixed shows |
|---|---|---|---|
| leaf-1 | `show ip route 10.0.1.12` | ubest **1** | ubest 2: via 10.1.1.0 and 10.1.2.0 |
| leaf-1 | `show bgp ipv4 unicast 10.0.1.12` | 2 paths received, 1 best, none multipath | 2 paths, best + multipath |
| leaf-2 | `show ip route 10.0.1.11` | ubest 2 (other leaves fine) | ubest 2 |
| leaf-1 | `show running-config bgp` | no maximum-paths | maximum-paths 4 |

</details>

<details><summary>Answer T5 (spoiler)</summary>

**Device:** spine-2

**Root cause:** `retain route-target all` is missing under `router bgp 65000 / address-family l2vpn evpn`.

**Why this symptom:** An eBGP EVPN speaker keeps only routes whose RT matches a local VNI or VRF. spine-2 has none, so it drops every EVPN route it receives and advertises nothing. The leaves still get everything from spine-1, so the fault is invisible until spine-1 goes away. The sessions stay Established because the routes are dropped after they are received.

**Fix (spine-2):**

```text
configure terminal
router bgp 65000
  address-family l2vpn evpn
    retain route-target all
end
```

Then ask the leaves to resend (exec mode on spine-2):

```text
clear bgp l2vpn evpn * soft in
```

**Prove it (broken vs fixed):**

| Device | Command | Broken shows | Fixed shows |
|---|---|---|---|
| spine-2 | `show bgp l2vpn evpn` | **empty** (or only a header) | type-2/3/5 routes from all leaves |
| spine-1 | `show bgp l2vpn evpn` | full table (comparison) | full table |
| leaf-1 | `show bgp l2vpn evpn 192.168.100.20` | 1 path, from spine-1 only | 2 paths, from both spines |
| spine-2 | `show bgp l2vpn evpn summary` | leaves Established (the trap) | Established, PfxRcd > 0 |
| h1 (spine-1 stopped) | `ping 192.168.100.20` | fails | works after BGP converges |

</details>

## Lessons

| Fault | General rule |
|---|---|
| T1 | With eBGP, `auto` RT = local ASN:VNI and differs on every leaf. Use manual RTs, or auto + `rewrite-evpn-rt-asn` on all leaves. |
| T2 | One-way failure: check the next hop on the **return** path. A 10.0.0.x next hop on an EVPN route means a spine rewrote it. |
| T3 | eBGP between loopbacks needs `ebgp-multihop` on both ends. Lo0 ping working does not prove the session can form. |
| T4 | BGP ECMP is opt-in: `maximum-paths`. Check paths installed, not only paths received. |
| T5 | A spine without `retain route-target all` stays Established and passes nothing. Check every spine's table, not just one. |

> **Status:** not booted on CML yet. The "Broken shows" column is the expected behaviour from the NX-OS eBGP EVPN design. Exact wording, timers and some states (for example T2's `show nve peers`) may differ on 10.6(3).

## Next

Go to [Track 7 - vPC + Anycast VTEP](../track7-vpc-anycast-vtep/): dual-home a server to two leaves.

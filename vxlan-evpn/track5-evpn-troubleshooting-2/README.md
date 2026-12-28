# Track 5 - EVPN Fault Hunt 2 (harder)

> After this lab you can find EVPN faults that hide behind "everything looks up": wrong VLAN-to-VNI maps, policy mistakes, matching-but-wrong MTUs, router-id clashes and OSPF network-type mismatches.

**Level:** Intermediate to advanced · **Prerequisites:** [Track 2 - VXLAN BGP EVPN Fabric](../track2-bgp-evpn/) and [Track 4 - EVPN Fabric Fault Hunt](../track4-evpn-troubleshooting/) · **Lab size:** 11 nodes, same as Track 2: 5 x Nexus 9000v + 1 x CSR1000v (ext-rtr) + 4 x Ubuntu hosts

The Track 2 fabric plus one intended change, with **five new faults**. Harder than Track 4: two tickets have no user impact, one is intermittent, and two faults deliberately break rules of thumb ("MTU problems show as EXSTART", "a duplicate router-id keeps sessions up").

## How this lab works

1. Import `t5_evpn_broken.yaml` into CML and start it. This is the lab you troubleshoot.
2. `t5_evpn_fixed.yaml` is the reference.
3. Same TCAM note as Track 2: leaf-1 and leaf-2 boot with the carving. If `show hardware access-list tcam region | include arp-ether` shows size 0, save and reload them as in Track 2 Task 0.

**Rules:**

- No YAML diffing, no answer key before you have a root cause.
- For each ticket write down the one command whose output proves the cause before you change anything.
- Then run the "Prove it" table before and after the fix.

### The intended change: CHG-2041

This is part of the design, **not** a fault (but read T2 carefully). leaf-3 sends only subnets to ext-rtr, no host /32s. The intended config is:

```text
ip prefix-list PL-TO-EXT seq 10 permit 192.168.0.0/16 le 24
route-map RM-TO-EXT permit 10
  match ip address prefix-list PL-TO-EXT
router bgp 65000
  vrf TENANT-A
    neighbor 172.16.0.1
      address-family ipv4 unicast
        route-map RM-TO-EXT out
```

| Line | Why |
|---|---|
| `permit 192.168.0.0/16 le 24` | match any prefix inside 192.168.0.0/16 with a length up to /24: the /24 subnets match, host /32s do not |
| `route-map RM-TO-EXT permit 10` | only routes matching the prefix-list are permitted; everything else hits the implicit deny |
| `route-map RM-TO-EXT out` | apply the filter to what leaf-3 advertises to ext-rtr |

### Method

Same bottom-up layers as Track 4 (underlay, BGP, VTEP, EVPN routes, tables, host). New this time: also check **policy** (route-maps, prefix-lists) and **what the link really is** (MTU and OSPF network type on both ends), not just whether it is up.

## Files

| File | What it contains | When to use it |
|---|---|---|
| `t5_evpn_broken.yaml` | **Start here.** Track 2 fabric + CHG-2041 + 5 planted faults | Import and troubleshoot |
| `t5_evpn_fixed.yaml` | The healthy reference (including CHG-2041 done right) | Only after you have solved the tickets |

Full printable guide: [track5-evpn-troubleshooting-2.pdf](track5-evpn-troubleshooting-2.pdf)

## Topology

Same topology as Track 2. The 5 faults are hidden in the configuration.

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

## Tickets

### T1 - P2 - Same VLAN broken between racks, routing is fine

After a maintenance window on leaf-2, servers in VLAN 100 on rack 1 cannot reach servers in VLAN 100 on rack 2. VLAN 200 has the same problem. Strangely, traffic between *different* VLANs across the two racks works. The network team: "NVE peers are up, BGP is fine, every route is there."

**Reproduce:** h1 ping 192.168.100.20 (fails), h4 ping 192.168.200.30 (fails), h1 ping 192.168.200.30 (works)

| Device | Command | Look at |
|---|---|---|
| leaf-1 + leaf-2 | `show nve vni` | which VNI does each VLAN map to (the [BD] column)? compare both leaves |
| leaf-1 | `show l2route evpn mac all` | which MACs sit in topology 100 / 200, from which VTEP? whose MACs are they? |
| leaf-1 | `show ip arp suppression-cache detail` | which IPs are in VLAN 100? do they all belong to 192.168.100.0/24? |
| spine-1 | `show bgp l2vpn evpn 192.168.100.20` | which L2 label and L2 RT does h2's route carry? |
| leaf-1 | `show ip route vrf TENANT-A 192.168.200.30` | why does routing still work? |
| leaf-2 | `show running-config \| section ^vlan` | compare with leaf-1 |

### T2 - P2 - VLAN 200 has no internet since CHG-2041

CHG-2041 added an export filter on leaf-3 so only subnets (no host /32s) are sent to the provider. Since then VLAN 200 users cannot reach 203.0.113.1. VLAN 100 users are fine. The change owner says: "the prefix-list covers all of 192.168, I checked".

**Reproduce:** h4 ping 203.0.113.1 (fails), h1 ping 203.0.113.1 (works)

| Device | Command | Look at |
|---|---|---|
| ext-rtr | `show ip bgp` | which fabric prefixes does the provider get? |
| leaf-3 | `show bgp vrf TENANT-A ipv4 unicast neighbors 172.16.0.1 advertised-routes` | what does leaf-3 send? |
| leaf-3 | `show ip route vrf TENANT-A 192.168.200.0/24` | does leaf-3 itself know the subnet? |
| leaf-3 | `show route-map RM-TO-EXT` | which prefix-list, and how many matches? |
| leaf-3 | `show ip prefix-list PL-TO-EXT` | do the math: which address range does it cover? |
| ext-rtr | `ping 192.168.200.40 source 203.0.113.1` | can the provider reach VLAN 200? |

### T3 - P3 - Nightly jumbo check fails on one path

The nightly check pings every VTEP from both spines with 8972-byte DF pings. spine-1 to 10.0.1.12 fails, everything else passes. All OSPF neighbors are FULL, so on-call closed it: "cannot be MTU, OSPF would be stuck in EXSTART". The app team reports large transfers to rack 2 sometimes stall.

**Reproduce:** `spine-1# ping 10.0.1.12 packet-size 8972 df-bit count 3`, then the same from spine-2

| Device | Command | Look at |
|---|---|---|
| spine-1 + spine-2 | `ping 10.0.1.12 packet-size 8972 df-bit count 3` | which spine fails? |
| spine-1 | `ping 10.0.1.11 packet-size 8972 df-bit count 3` | is it all of spine-1 or one link? |
| spine-1 + leaf-2 | `show ip ospf neighbors` | FULL? (and why does that not rule out MTU?) |
| spine-1 + leaf-2 | `show interface ethernet1/x \| include MTU` | both ends of the spine-1 - leaf-2 link |
| spine-1 | `show interface ethernet1/1 \| include MTU` | compare with a link that passes |

Why 8972? 8972 bytes of ICMP data + 8 bytes ICMP header + 20 bytes IP header = 9000 bytes, so the DF ping only passes if every link on the path carries jumbo frames.

### T4 - P4 - spine-1 lost a BGP neighbor

Monitoring: on spine-1 the BGP neighbor 10.0.0.13 has been down since leaf-3 was rebuilt. Lo0-to-Lo0 ping works, the neighbor config on spine-1 is identical to spine-2's, and there the session is up. No user impact.

**Reproduce:** `show bgp l2vpn evpn summary` on spine-1, spine-2 and leaf-3

| Device | Command | Look at |
|---|---|---|
| spine-1 | `show bgp l2vpn evpn summary` | state of 10.0.0.13? |
| leaf-3 | `show bgp l2vpn evpn summary` | look at the first lines: "BGP router identifier ..." |
| spine-1 | `show bgp l2vpn evpn neighbors 10.0.0.13` | last error / last reset reason |
| spine-1 | `show logging logfile \| include BGP` | notifications for 10.0.0.13 |
| leaf-3 | `ping 10.0.0.1 source 10.0.0.13` | transport is fine? |

### T5 - P4 - leaf-3 lost ECMP, all neighbors FULL

Capacity report: leaf-3 sends all fabric traffic through spine-1. `show ip ospf neighbors` on leaf-3 shows both spines FULL, and both links are up/up with the correct IPs.

**Reproduce:** `leaf-3# show ip route 10.0.1.11`

| Device | Command | Look at |
|---|---|---|
| leaf-3 | `show ip route 10.0.1.11` | how many paths (ubest)? |
| leaf-3 + spine-2 | `show ip ospf neighbors` | state AND role column of the leaf-3 - spine-2 neighborship |
| leaf-3 + spine-2 | `show ip ospf interface brief` | interface type / state on both ends of that link |
| spine-2 | `show ip route 10.0.1.13` | direct over E1/3, or a detour? |
| spine-2 | `show run interface ethernet1/3` | compare with spine-2 E1/1 and E1/2 |

> **Interactions:** T4 and T5 are both on leaf-3. With both open, leaf-3's only BGP session (to spine-2) runs over an underlay detour through another leaf. T1 hides T3 for bridged traffic between leaf-1 and leaf-2: use routed tests or the spine ping for T3.

## Hints

Read only when stuck.

<details><summary>Hint for T1</summary>

Bridging uses the L2VNI, routing between leaves uses the L3VNI. If only bridging is broken, look at how each leaf maps VLAN to VNI. The VNI is the fabric-wide name; the VLAN number is only local to a switch.

</details>

<details><summary>Hint for T2</summary>

Convert the prefix-list to an address range. A /17 is not a /16.

</details>

<details><summary>Hint for T3</summary>

OSPF only checks that both ends **agree** on the MTU (the DBD exchange). What if both ends agree on the wrong value?

</details>

<details><summary>Hint for T4</summary>

A duplicate router-id between two leaves behind a route reflector keeps every session up. This time a session refuses to come up. Who has the same ID as whom, and which check runs on the OPEN message?

</details>

<details><summary>Hint for T5</summary>

FULL only means the databases are synchronised. SPF must also agree on what the link is. Compare the network type on both ends.

</details>

## Answer key

Stop here if you have not finished. Each entry: device, root cause, why the symptom looks the way it does, the fix, and the proof table.

<details><summary>Answer T1 (spoiler)</summary>

**Device:** leaf-2

**Cause:** VLAN to VNI mapping is swapped: `vlan 100` / `vn-segment 10200` and `vlan 200` / `vn-segment 10100`.

**Why this symptom:** The VNI is what the fabric sees. leaf-1 VLAN 100 (VNI 10100) is bridged into leaf-2 VLAN 200, so h1's ARP for .100.20 lands in VLAN 200 on leaf-2 and nobody answers. Routing still works: symmetric IRB uses the L3VNI 50001 and the /32 from the MAC+IP route, never the L2VNI. Clue on leaf-1: h3's MAC and IP (192.168.200.30) show up in VLAN 100.

**Fix**, on leaf-2:

```text
vlan 100
  no vn-segment
vlan 200
  no vn-segment
vlan 100
  vn-segment 10100
vlan 200
  vn-segment 10200
```

If NX-OS refuses: remove `member vni` under nve1 first, remap, add it back.

> **Practical tip:** NX-OS will not change a VLAN's vn-segment while it is still mapped to another one. In practice this fix needed `no vn-segment` on **both** VLANs first, then the correct `vn-segment` lines. If you try `vlan 100` / `vn-segment 10100` directly, it fails because VNI 10100 is still in use by VLAN 200.

**Prove it** (run before and after the fix):

| Device | Command | Broken shows | Fixed shows |
|---|---|---|---|
| leaf-2 | `show nve vni` | 10100 L2 **[200]**, 10200 L2 **[100]** | 10100 L2 [100], 10200 L2 [200] |
| leaf-1 | `show l2route evpn mac all` | topology 100: **h3's MAC** via 10.0.1.12; topology 200: h2's MAC | topology 100: h2's MAC; topology 200: h3's MAC |
| leaf-1 | `show ip arp suppression-cache detail` | VLAN 100 holds **192.168.200.30** (wrong subnet) | VLAN 100 holds 192.168.100.20 |
| spine-1 | `show bgp l2vpn evpn 192.168.100.20` | label **10200** 50001, RT 65000:10200 | label 10100 50001, RT 65000:10100 |
| leaf-1 | `show ip route vrf TENANT-A 192.168.200.30` | /32 via 10.0.1.12 segid 50001 (why routing works) | same |
| h1 | `ping 192.168.100.20` | fails | works |

</details>

<details><summary>Answer T2 (spoiler)</summary>

**Device:** leaf-3

**Cause:** `ip prefix-list PL-TO-EXT seq 10 permit 192.168.0.0/17 le 24`: a /17 only covers 192.168.0.0 - 192.168.127.255.

**Why this symptom:** 192.168.100.0/24 is inside, 192.168.200.0/24 is not, so it is never advertised. Outbound packets from VLAN 200 still reach ext-rtr (leaf-3 has the route to 203.0.113.1), but ext-rtr has no route back: the reply is dropped there. The fabric is healthy; only the policy is wrong.

**Fix**, on leaf-3 (configuration mode):

```text
no ip prefix-list PL-TO-EXT seq 10
ip prefix-list PL-TO-EXT seq 10 permit 192.168.0.0/16 le 24
```

Then, on leaf-3 in exec mode (re-send the updates with the new policy):

```text
clear ip bgp vrf TENANT-A 172.16.0.1 soft out
```

**Prove it** (run before and after the fix):

| Device | Command | Broken shows | Fixed shows |
|---|---|---|---|
| leaf-3 | `show ip prefix-list PL-TO-EXT` | permit 192.168.0.0/**17** le 24 | permit 192.168.0.0/16 le 24 |
| leaf-3 | `show bgp vrf TENANT-A ipv4 unicast neighbors 172.16.0.1 advertised-routes` | 192.168.100.0/24 only | 192.168.100.0/24 and 192.168.200.0/24 (no /32s) |
| leaf-3 | `show ip route vrf TENANT-A 192.168.200.0/24` | present (fabric is fine) | present |
| ext-rtr | `show ip bgp` | 192.168.100.0/24 only | both /24s |
| ext-rtr | `ping 192.168.200.40 source 203.0.113.1` | fails (no route) | works |
| h4 | `ping 203.0.113.1` | fails | works |

</details>

<details><summary>Answer T3 (spoiler)</summary>

**Device:** spine-1 + leaf-2

**Cause:** The spine-1 E1/2 - leaf-2 E1/1 link has MTU 1500 on **both** ends.

**Why this symptom:** OSPF only detects a *mismatch*, so the neighbors are FULL. Every VXLAN packet whose inner frame is larger than about 1450 bytes is dropped on this link. ECMP spreads flows over both spines, so only the flows hashed onto spine-1 to or from leaf-2 break: "sometimes stalls".

**Fix**, on spine-1:

```text
interface Ethernet1/2
  mtu 9216
```

On leaf-2:

```text
interface Ethernet1/1
  mtu 9216
```

**Prove it** (run before and after the fix):

| Device | Command | Broken shows | Fixed shows |
|---|---|---|---|
| spine-1 | `ping 10.0.1.12 packet-size 8972 df-bit count 3` | fails | works |
| spine-2 | `ping 10.0.1.12 packet-size 8972 df-bit count 3` | works | works |
| spine-1 | `show interface ethernet1/2 \| include MTU` | **MTU 1500** | MTU 9216 |
| leaf-2 | `show interface ethernet1/1 \| include MTU` | **MTU 1500** | MTU 9216 |
| spine-1 + leaf-2 | `show ip ospf neighbors` | FULL (the trap: MTUs match) | FULL |
| h1 | `ping -M do -s 1472 192.168.200.30` (repeat a few times) | may fail, depending on the ECMP hash | always works |

</details>

<details><summary>Answer T4 (spoiler)</summary>

**Device:** leaf-3

**Cause:** BGP `router-id 10.0.0.1`, the same as spine-1.

**Why this symptom:** The OPEN message carries the BGP identifier. spine-1 receives its own ID from a peer and rejects the session (bad BGP identifier). spine-2 (10.0.0.2) sees a different ID and accepts. Compare the case where two *leaves* share an ID: they never peer directly, so the sessions stay up and routes are dropped silently by the originator-ID check.

**Fix**, on leaf-3:

```text
router bgp 65000
  router-id 10.0.0.13
```

**Prove it** (run before and after the fix):

| Device | Command | Broken shows | Fixed shows |
|---|---|---|---|
| leaf-3 | `show bgp l2vpn evpn summary` | BGP router identifier **10.0.0.1**; 10.0.0.1 not Established, 10.0.0.2 Established | identifier 10.0.0.13; both Established |
| spine-1 | `show bgp l2vpn evpn summary` | 10.0.0.13 Idle / Active | 10.0.0.13 Established, PfxRcd > 0 |
| spine-1 | `show bgp l2vpn evpn neighbors 10.0.0.13` | last error: OPEN error / bad BGP identifier (wording varies) | session Established |
| spine-1 | `show logging logfile \| include BGP` | notification for 10.0.0.13 (bad identifier) | ADJCHANGE ... Up |
| leaf-3 | `ping 10.0.0.1 source 10.0.0.13` | works (transport is fine) | works |

</details>

<details><summary>Answer T5 (spoiler)</summary>

**Device:** spine-2

**Cause:** E1/3 (to leaf-3) has no `ip ospf network point-to-point`: broadcast on spine-2, point-to-point on leaf-3.

**Why this symptom:** Hellos match, so the adjacency goes FULL. But spine-2 describes the link as a transit network (DR) and leaf-3 as a point-to-point link: the SPF two-way check fails and no route uses the link. leaf-3 reaches everything through spine-1 only; spine-2 reaches leaf-3 via a detour through another leaf.

**Fix**, on spine-2:

```text
interface Ethernet1/3
  ip ospf network point-to-point
```

**Prove it** (run before and after the fix):

| Device | Command | Broken shows | Fixed shows |
|---|---|---|---|
| leaf-3 | `show ip route 10.0.1.11` | ubest 1: via spine-1 only | ubest 2: via both spines |
| spine-2 | `show ip ospf neighbors` | leaf-3 FULL with a **DR/BDR role** (a role on a /31 p2p link is the clue) | FULL, no role ( - ) |
| spine-2 + leaf-3 | `show ip ospf interface brief` | spine-2 E1/3 **DR/BDR (broadcast)**, leaf-3 E1/2 P2P | both P2P |
| spine-2 | `show ip route 10.0.1.13` | detour via leaf-1 / leaf-2 (higher metric) | via 10.1.2.5 (direct) |
| spine-2 | `show run interface ethernet1/3` | no `ip ospf network point-to-point` | line present |

</details>

## Lessons

| Fault | General rule |
|---|---|
| T1 | Bridging broken + routing fine = L2VNI problem. The VNI is the global identity; check VLAN-to-VNI on every leaf (`show nve vni` [BD] column). |
| T2 | A healthy fabric with a wrong policy looks like a fabric problem. Check advertised-routes and do the prefix math. |
| T3 | Matching MTUs can still be wrong MTUs. Only an end-to-end DF ping at full size proves the underlay MTU. |
| T4 | A duplicate router-id between *direct peers* kills the session; between leaves behind an RR it silently drops routes. |
| T5 | FULL is not the same as used. OSPF network type must match on both ends; a DR/BDR role on a p2p link is the giveaway. |

## Next

Continue with [Track 6 - eBGP Underlay + eBGP EVPN Overlay](../track6-ebgp-evpn/).

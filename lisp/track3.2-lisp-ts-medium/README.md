# Track 3.2 - LISP troubleshooting (medium)

> Four tickets, five changed lines: partial symptoms (one VLAN, one host, one packet size) and ticket text that is true but misleading.

**Level:** intermediate · **Prerequisites:** [Track 3 - LISP fabric + border](../track3-lisp-border/) and [Track 3.1](../track3.1-lisp-ts-simple/) · **Lab size:** same as Track 3: 8 nodes (2 x CSR1000v, 3 x Catalyst 9000v-UADP, 3 x Ubuntu)

## How this lab works

- Import [`t32_lisp_ts_broken.yaml`](t32_lisp_ts_broken.yaml) and start all nodes. It is the finished Track 3 lab with **five changed lines** behind four tickets.
- [`t32_lisp_ts_fixed.yaml`](t32_lisp_ts_fixed.yaml) is the reference: the same as the Track 3 full lab.
- **Rules.** Do not trust the ticket text, trust outputs. T4's host test needs T1 fixed (or use the leaf-to-leaf DF ping). Write down the proving command before each fix.

You need three skills here: the **L2 vs L3 instance split**, the **registration-to-BGP chain** on the border, and the **underlay**.

**Method. Separate the planes:**

| Plane | What to look at |
|-------|-----------------|
| **L2** | instance 8100/8200, MAC registrations, multicast flood group |
| **L3** | instance 4099, /32 registrations, map-cache |
| **Border** | registrations to RIB (`route-export`) to BGP (`redistribute` + `aggregate`) |
| **Underlay** | reachability, PIM, MTU end to end |

Quick reminder: every host has **two** kinds of EID (Endpoint Identifier): its MAC in an L2 instance (8100 = VLAN 100, 8200 = VLAN 200) and its IP /32 in L3 instance 4099 (VRF CORP). The **RLOC** (Routing Locator) is the Loopback0 of the leaf it sits behind. The map-server/map-resolver on border-cp stores and answers those mappings.

## Files

| File | What it is |
|------|-----------|
| [`t32_lisp_ts_broken.yaml`](t32_lisp_ts_broken.yaml) | **Start here.** Track 3 lab with planted faults. |
| [`t32_lisp_ts_fixed.yaml`](t32_lisp_ts_fixed.yaml) | Reference (= Track 3 full). |
| [`track3.2-lisp-ts-medium.pdf`](track3.2-lisp-ts-medium.pdf) | Printable version, including the answer key. |

## Topology

Same topology, addressing and design as [Track 3](../track3-lisp-border/): border-cp is MS/MR and border, the leaves use `use-petr 10.0.0.2`. Underlay: OSPF 1 area 0, PIM-SM RP 10.0.0.1, jumbo MTU.

```text
                 core (CSR1000v, Lo0 10.0.0.1, PIM RP) ---Gi1 / Gi1/0/1--- border-cp (Cat9000v, Lo0 10.0.0.2, MS/MR + border)
                 Gi2 /                   \ Gi3                                    | Gi1/0/2 172.16.1.0/31 (VRF CORP)
   leaf-1 (Lo0 10.0.0.11)        leaf-2 (Lo0 10.0.0.12)                          wan (CSR1000v AS 65100, 203.0.113.1, 8.8.8.8)
     Gi1/0/2 |                  Gi1/0/2 |      | Gi1/0/3
   ep-1 VLAN 100              ep-2 VLAN 100   ep-3 VLAN 200
   192.168.100.10             192.168.100.20  192.168.200.30

   Every leaf: Gi1/0/2 = VLAN 100, Gi1/0/3 = VLAN 200 (anycast gateway .1 for both subnets on both leaves)
```

## Tickets

### T1 - P2 - VLAN 100 broken between racks, routing fine

ep-1 and ep-2 (both VLAN 100, different racks) cannot ping each other. ep-1 to ep-3 (routed) works. The multicast team checked: both leaves have joined 239.1.1.100 and 239.1.1.200, PIM is fine. They are right.

Reproduce: `ep-1$ ping 192.168.100.20` (fails), `ep-1$ ping 192.168.200.30` (works after T2)

| Device | Command | Look at |
|--------|---------|---------|
| border-cp | `show lisp instance-id 8100 ethernet server` | which MACs, from which RLOC? whose MACs are they? |
| leaf-2 | `show lisp instance-id 8100 ethernet database` | which local MACs does leaf-2 put in 8100? |
| leaf-2 | `show mac address-table vlan 100` | ep-2's MAC: here, and in which instance does it register? |
| core | `show ip mroute 239.1.1.100` | both leaves in the tree? (yes: the trap) |
| leaf-1 + leaf-2 | `show running-config \| section instance-id 8` | which VLAN is behind each L2 instance? |

### T2 - P2 - ep-3 unreachable, "but it is registered"

ep-3 can ping its own gateway. Nobody outside leaf-2 can reach it. The leaf team shows ep-3's MAC address registered on the map-server: "it IS in LISP".

Reproduce: `ep-3$ ping 192.168.200.1` (works), `ep-1$ ping 192.168.200.30` (fails)

| Device | Command | Look at |
|--------|---------|---------|
| border-cp | `show lisp instance-id 8200 ethernet server` | ep-3's MAC registered? |
| border-cp | `show lisp instance-id 4099 ipv4 server` | ep-3's /32 registered? |
| leaf-2 | `show lisp instance-id 4099 ipv4 database` | is 192.168.200.30/32 detected? |
| leaf-1 | `show lisp instance-id 4099 ipv4 map-cache` | what does leaf-1 learn for 192.168.200.30? |
| leaf-2 | `show running-config \| section dynamic-eid` | which prefixes does leaf-2 watch? |

### T3 - P1 - Internet down for everyone

Every host lost 8.8.8.8 and 203.0.113.1. The provider says the BGP session is up but they receive no prefixes from us. border-cp itself can ping 8.8.8.8 in VRF CORP.

Reproduce: `ep-1$ ping 8.8.8.8` (fails), `wan# show ip bgp summary`

| Device | Command | Look at |
|--------|---------|---------|
| wan | `show ip bgp` | any 192.168 prefix? |
| border-cp | `show lisp instance-id 4099 ipv4 server` | are the /32s registered? |
| border-cp | `show ip route vrf CORP lisp` | are they in the VRF routing table? |
| border-cp | `show ip bgp vpnv4 vrf CORP` | components and aggregates? |
| border-cp | `show running-config \| section instance-id 4099` | compare with the design ([Track 3](../track3-lisp-border/)) |

### T4 - P3 - Large transfers to rack 1 stall

Small pings work everywhere. Copying large files to ep-1 hangs. Network team: "all OSPF neighbors are FULL, so it is not MTU".

Reproduce: `leaf-2# ping 10.0.0.11 source Loopback0 size 1600 df-bit`

| Device | Command | Look at |
|--------|---------|---------|
| leaf-2 | `ping 10.0.0.11 source Loopback0 size 1600 df-bit` | to leaf-1 |
| leaf-2 | `ping 10.0.0.2 source Loopback0 size 1600 df-bit` | to border-cp: different path, same size |
| core | `show interfaces \| include line protocol\|MTU` | MTU of every core interface |
| core | `show ip ospf neighbor` | FULL everywhere? |
| core | `show running-config interface GigabitEthernet2` | why would OSPF not complain? |

## Hints

<details><summary>Hint for T1</summary>

An L2 instance-id is the fabric-wide name of a VLAN, exactly like an L2VNI in [Track 5](../../vxlan-evpn/track5-evpn-troubleshooting-2/) T1. Which VLAN sits behind 8100 on each leaf?
</details>

<details><summary>Hint for T2</summary>

Every host has two registrations: its MAC (L2 instance) and its IP (instance 4099). Which one is missing, and which address range is leaf-2 watching in VLAN 200?
</details>

<details><summary>Hint for T3</summary>

Follow the chain: registration, then route-export into the VRF table, then `redistribute lisp` into BGP, then the aggregate. Where does it stop?
</details>

<details><summary>Hint for T4</summary>

OSPF can only complain about an MTU mismatch if it is allowed to. Read the OSPF lines of the core interfaces.
</details>

**Interactions:** T2 also takes away ep-3's internet, and after fixing T3 the 192.168.200.0/24 aggregate appears only once T2 is fixed (no component). T1 blocks the ep-2 to ep-1 host test for T4: use the leaf DF pings or test after T1.

## Answer key

Stop here if you have not finished. Each entry: device, root cause, why the symptom looks the way it does, the fix, and the proof table.

<details><summary>Answer T1 (spoiler)</summary>

**Device:** leaf-2

**Cause:** The L2 instances are swapped: `instance-id 8100` / `eid-table vlan 200` and `instance-id 8200` / `eid-table vlan 100`.

**Why this symptom:** ep-1's ARP for .100.20 is flooded in instance 8100 (group 239.1.1.100). On leaf-2, 8100 is VLAN 200, so the ARP lands next to ep-3 and nobody answers. ep-2's MAC is registered in 8200. Multicast is fine because both leaves join both groups. Routing uses instance 4099 and does not care.

**Fix** (leaf-2). A VLAN can be bound to only one instance, so unbind both first (as with `vn-segment` on NX-OS), then bind them the right way round. The PDF describes these steps; here they are as one paste-ready block:

```text
router lisp
 instance-id 8100
  service ethernet
   no eid-table vlan 200
   exit-service-ethernet
  exit-instance-id
 instance-id 8200
  service ethernet
   no eid-table vlan 100
   exit-service-ethernet
  exit-instance-id
 instance-id 8100
  service ethernet
   eid-table vlan 100
   exit-service-ethernet
  exit-instance-id
 instance-id 8200
  service ethernet
   eid-table vlan 200
   exit-service-ethernet
  exit-instance-id
 exit-router-lisp
```

Afterwards run `show running-config | section instance-id 8` and compare both L2 instances with the Track 3 leaf config (8100 = VLAN 100 with 239.1.1.100, 8200 = VLAN 200 with 239.1.1.200).

**Prove it** (run before and after the fix):

| Device | Command | Broken shows | Fixed shows |
|--------|---------|--------------|-------------|
| leaf-2 | `show running-config \| section instance-id 8` | 8100 **vlan 200**, 8200 **vlan 100** | 8100 vlan 100, 8200 vlan 200 |
| border-cp | `show lisp instance-id 8100 ethernet server` | ep-1's MAC + **ep-3's MAC** | ep-1's MAC + ep-2's MAC |
| core | `show ip mroute 239.1.1.100` | both leaves (the trap) | both leaves |
| ep-1 | `ping 192.168.100.20` | fails | works |

</details>

<details><summary>Answer T2 (spoiler)</summary>

**Device:** leaf-2

**Cause:** dynamic-EID `EID_VLAN200` watches 192.168.200.128/25 instead of 192.168.200.0/24.

**Why this symptom:** ep-3 (.30) is outside .128-.255, so leaf-2 never detects it as an IPv4 EID and never registers its /32. Its MAC is still registered (L2 instance 8200), which is what the leaf team saw. Remote leaves get a negative reply for .200.30; the PETR path ends at the border with no route.

**Fix** (paste on leaf-2, in configuration mode):

```text
router lisp
 instance-id 4099
  dynamic-eid EID_VLAN200
   no database-mapping 192.168.200.128/25 locator-set RLOC
   database-mapping 192.168.200.0/24 locator-set RLOC
```

**Prove it** (run before and after the fix):

| Device | Command | Broken shows | Fixed shows |
|--------|---------|--------------|-------------|
| border-cp | `show lisp instance-id 8200 ethernet server` | ep-3's MAC present (the trap) | present |
| border-cp | `show lisp instance-id 4099 ipv4 server` | no 192.168.200.30 | 192.168.200.30/32 via 10.0.0.12 |
| leaf-2 | `show lisp instance-id 4099 ipv4 database` | 192.168.200.128/25 range, no .30 | 192.168.200.30/32 |
| leaf-1 | `show lisp instance-id 4099 ipv4 map-cache` | negative for .200.30 | /32 -> 10.0.0.12 |
| ep-1 | `ping 192.168.200.30` | fails | works |

</details>

<details><summary>Answer T3 (spoiler)</summary>

**Device:** border-cp

**Cause:** `instance-id 4099` on border-cp has no `route-export site-registrations`.

**Why this symptom:** The map-server has every /32, but they never become routes in VRF CORP. `redistribute lisp` finds nothing, and an aggregate needs at least one component, so BGP sends nothing to wan. Outbound packets still reach 8.8.8.8 through the PETR; the reply has no route on wan. border-cp's own ping works because it is sourced from 172.16.1.0.

**Fix** (paste on border-cp, in configuration mode):

```text
router lisp
 instance-id 4099
  service ipv4
   route-export site-registrations
```

**Prove it** (run before and after the fix):

| Device | Command | Broken shows | Fixed shows |
|--------|---------|--------------|-------------|
| border-cp | `show lisp instance-id 4099 ipv4 server` | all /32s (the trap) | all /32s |
| border-cp | `show ip route vrf CORP lisp` | empty | /32s, AD 250 |
| border-cp | `show ip bgp vpnv4 vrf CORP` | only wan prefixes | + /32s (suppressed) + aggregates |
| wan | `show ip bgp` | no 192.168 prefix | 192.168.100.0/24 and 192.168.200.0/24 |
| ep-1 | `ping 8.8.8.8` | fails | works |

</details>

<details><summary>Answer T4 (spoiler)</summary>

**Device:** core

**Cause:** core Gi2 (to leaf-1) has `mtu 1500`; every other underlay link uses 9000.

**Why this symptom:** VXLAN adds 50 bytes, so inner packets above 1450 bytes to or from leaf-1 cannot cross this link. OSPF would normally refuse the adjacency (EXSTART), but every underlay interface has `ip ospf mtu-ignore`, so OSPF is FULL. Small pings fit, large transfers stall.

**Fix** (paste on core, in configuration mode):

```text
interface GigabitEthernet2
 mtu 9000
```

**Prove it** (run before and after the fix):

| Device | Command | Broken shows | Fixed shows |
|--------|---------|--------------|-------------|
| core | `show interfaces GigabitEthernet2 \| include MTU` | **MTU 1500** | MTU 9000 |
| leaf-2 | `ping 10.0.0.11 source Loopback0 size 1600 df-bit` | fails | works |
| leaf-2 | `ping 10.0.0.2 source Loopback0 size 1600 df-bit` | works | works |
| core | `show ip ospf neighbor` | all FULL (the trap) | all FULL |
| ep-2 | `ping -M do -s 1472 192.168.100.10` (after T1) | fails | works |

</details>

> **Status (from the PDF):** not yet run on CML. The original fix blocks showed approximate IOS-XE prompt names (they are removed here so you can paste), and some "broken shows" cells describe what to look for rather than exact output text. If a fix line is rejected, check it with `?`.

## Lessons

| Ticket | General rule |
|--------|--------------|
| T1 | The instance-id, not the VLAN number, is the fabric-wide identity of a segment. Same lesson as the L2VNI in EVPN. |
| T2 | A host registers twice (MAC and IP). A MAC registration proves nothing about routing. |
| T3 | On a collocated border: registrations become routes only through route-export. No component, no aggregate. |
| T4 | `ip ospf mtu-ignore` hides MTU mismatches. Only a full-size DF ping between RLOCs proves the underlay. |

## Next

Continue with [Track 3.3 - LISP troubleshooting (hard)](../track3.3-lisp-ts-hard/): one ticket with two root causes, tickets with no user impact, and ticket text with wrong conclusions.

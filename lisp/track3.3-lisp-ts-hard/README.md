# Track 3.3 - LISP troubleshooting (hard)

> Four tickets, five changed lines, and harder rules: one ticket has two root causes, two tickets have no user impact, one can only be fully verified after another is fixed, and the ticket texts contain wrong conclusions.

**Level:** intermediate to advanced · **Prerequisites:** [Track 3 - LISP fabric + border](../track3-lisp-border/), [Track 3.1](../track3.1-lisp-ts-simple/) and [Track 3.2](../track3.2-lisp-ts-medium/) · **Lab size:** same as Track 3: 8 nodes (2 x CSR1000v, 3 x Catalyst 9000v-UADP, 3 x Ubuntu)

## How this lab works

- Import [`t33_lisp_ts_broken.yaml`](t33_lisp_ts_broken.yaml) and start all nodes. It is the finished Track 3 lab with **five changed lines** behind four tickets.
- [`t33_lisp_ts_fixed.yaml`](t33_lisp_ts_fixed.yaml) is the reference: the same as the Track 3 full lab.
- **Rules.**
  - A ticket is closed only when its symptom is gone **AND** every proving command is clean.
  - After each fix, re-test everything: a fix can uncover the next fault.
  - **No YAML diffing.** Find the faults with show commands only.

**Method. Think in "who does what":**

| Job | Who does it |
|-----|-------------|
| Unicast inside the fabric | relies on the **map-server** (MAC and IP registrations) |
| ARP and unknown unicast | ride the **underlay multicast group** (`broadcast-underlay`, PIM) |
| Traffic leaving the fabric | uses the **PETR** (proxy-ETR) on the border |
| Traffic coming back in | uses the **PITR** (proxy-ITR) on the border |
| What the provider sees | is **BGP policy** on the border |

And every address family (IPv4 and ethernet) registers **on its own**.

Quick reminder: an **EID** is a host identity (MAC in instances 8100/8200, IP /32 in instance 4099), an **RLOC** is the Loopback0 of the leaf it sits behind, and border-cp is map-server/map-resolver plus border (PETR + PITR, together called a PxTR).

## Files

| File | What it is |
|------|-----------|
| [`t33_lisp_ts_broken.yaml`](t33_lisp_ts_broken.yaml) | **Start here.** Track 3 lab with planted faults. |
| [`t33_lisp_ts_fixed.yaml`](t33_lisp_ts_fixed.yaml) | Reference (= Track 3 full). Do not diff it against the broken file; use it only after you are done. |
| [`track3.3-lisp-ts-hard.pdf`](track3.3-lisp-ts-hard.pdf) | Printable version, including the answer key. |

## Topology

Same topology, addressing and design as [Track 3](../track3-lisp-border/): border-cp is MS/MR and border, the leaves use `use-petr 10.0.0.2`. Underlay: OSPF 1 area 0, PIM-SM RP 10.0.0.1, jumbo MTU.

```text
                 core (CSR1000v, Lo0 10.0.0.1, PIM RP) ---Gi1 / Gi1/0/1--- border-cp (Cat9000v, Lo0 10.0.0.2, MS/MR + border)
    Gi2 10.1.0.2 /                   \ Gi3 10.1.0.4                               | Gi1/0/2 172.16.1.0/31 (VRF CORP)
   leaf-1 (Lo0 10.0.0.11)        leaf-2 (Lo0 10.0.0.12)                          wan (CSR1000v AS 65100, 203.0.113.1, 8.8.8.8)
     Gi1/0/2 |                  Gi1/0/2 |      | Gi1/0/3
   ep-1 VLAN 100              ep-2 VLAN 100   ep-3 VLAN 200
   192.168.100.10             192.168.100.20  192.168.200.30

   Every leaf: Gi1/0/2 = VLAN 100, Gi1/0/3 = VLAN 200 (anycast gateway .1 for both subnets on both leaves)
```

## Tickets

### T1 - P2 - VLAN 100 still broken between racks

ep-1 and ep-2 (VLAN 100, different racks) cannot ping each other; routed traffic works. Yesterday someone checked LISP: both MACs are registered on the map-server. On-call suspects an IOS bug and wants to reload the leaves.

Reproduce: `ep-1$ ping 192.168.100.20` (fails), `ep-1$ ping 192.168.200.30` (works)

| Device | Command | Look at |
|--------|---------|---------|
| core | `show ip pim neighbor` | how many neighbors? which is missing? |
| core | `show ip mroute 239.1.1.100` | incoming and outgoing interfaces: both leaves? |
| leaf-1 + leaf-2 | `show ip mroute \| include 239.1.1` | which groups does each leaf use? |
| leaf-1 + leaf-2 | `show running-config \| section instance-id 8100` | compare the broadcast-underlay group |
| border-cp | `show lisp instance-id 8100 ethernet server` | both MACs registered (yes: why is that not enough?) |

### T2 - P1 - Internet down, the provider sees our pings

Every host lost the internet after border-cp was "cleaned up". The provider has our routes, and a capture on wan shows echo requests from 192.168.100.10 arriving and echo replies leaving toward border-cp. BGP is up.

Reproduce: `ep-1$ ping 8.8.8.8` (fails), `wan# show ip bgp`

| Device | Command | Look at |
|--------|---------|---------|
| wan | `show ip bgp` | routes to 192.168 present? |
| border-cp | `show ip route vrf CORP 192.168.100.10` | does the border know the host? |
| border-cp | `show lisp instance-id 4099 ipv4` | Proxy-ETR and Proxy-ITR: both enabled? |
| border-cp | `show lisp instance-id 4099 ipv4 map-cache` | anything learnt for the return direction? |
| border-cp | `show running-config \| section router lisp` | compare with the design |

### T3 - P4 - Provider complaint: host routes

The provider's change board writes: "you advertise /32 host routes out of 192.168.100.0/24; the contract allows only /24s". 192.168.200.0/24 is fine. No user impact.

Reproduce: `wan# show ip bgp`

| Device | Command | Look at |
|--------|---------|---------|
| wan | `show ip bgp` | which 192.168 prefixes, which lengths? |
| border-cp | `show ip bgp vpnv4 vrf CORP` | which /32s are marked s (suppressed)? |
| border-cp | `show running-config \| section router bgp` | compare the two aggregate lines |

### T4 - P4 - Map-server logs authentication failures from leaf-1

Monitoring shows map-register authentication failures from 10.0.0.11. Everybody on leaf-1 works (once T1 is fixed). The engineer compared the key in leaf-1's `service ipv4` with the site key: identical, so they closed it as a false alarm.

Reproduce: `border-cp# show lisp site detail`

| Device | Command | Look at |
|--------|---------|---------|
| border-cp | `show lisp site detail` | authentication failure counters: which instance / prefix? |
| border-cp | `show lisp instance-id 4099 ipv4 server` | ep-1's /32 registered? |
| border-cp | `show lisp instance-id 8100 ethernet server` | ep-1's MAC registered? |
| leaf-2 | `show lisp instance-id 8100 ethernet map-cache` | what does leaf-2 get for ep-1's MAC? |
| leaf-1 | `show running-config \| section router lisp` | how many `etr map-server` lines are there? |

## Hints

<details><summary>Hint for T1</summary>

Unicast MACs are resolved through the map-server, but ARP is a broadcast: it rides the underlay multicast group. Check the tree hop by hop AND check that both leaves use the same group. There are two causes; after the first fix, ping again.
</details>

<details><summary>Hint for T2</summary>

Outbound and return traffic use two different border roles. Which one encapsulates traffic arriving from outside into the fabric?
</details>

<details><summary>Hint for T3</summary>

An aggregate on its own only adds the summary. Something else hides the more-specifics.
</details>

<details><summary>Hint for T4</summary>

A leaf registers per address family. There is more than one `etr map-server` line, and the engineer only checked one of them.
</details>

**Interactions:** T1: fixing either cause alone does not restore the ping. T2 and T3 are both on border-cp; T3 is visible on wan even while T2 is open. T4 has no symptom because the fabric silently falls back to flooding for ep-1's MAC, and flooding only works once T1 is fixed.

## Answer key

Stop here if you have not finished. Each entry: device, root cause, why the symptom looks the way it does, the fix, and the proof table.

<details><summary>Answer T1 (spoiler)</summary>

**Devices:** core + leaf-1

**Cause (two causes):**

- (a) core Gi3 (to leaf-2) has no `ip pim sparse-mode`;
- (b) leaf-1 instance 8100 uses `broadcast-underlay 239.1.1.110` instead of 239.1.1.100.

**Why this symptom:** (a) leaf-2 has no PIM neighbor, so it can neither join a group nor have its floods pulled to the RP: no BUM traffic reaches or leaves leaf-2. (b) leaf-1 floods VLAN 100 into a group that nobody else joined, and listens on a group nobody sends to. ARP never crosses, so unicast never starts, even though both MACs are registered. VLAN 200 flooding is also broken by (a), but there is no VLAN 200 host on leaf-1 to notice.

**Fix (a)** (paste on core, in configuration mode):

```text
interface GigabitEthernet3
 ip pim sparse-mode
```

**Fix (b)** (paste on leaf-1, in configuration mode):

```text
router lisp
 instance-id 8100
  service ethernet
   broadcast-underlay 239.1.1.100
```

**Prove it** (run before and after the fix):

| Device | Command | Broken shows | Fixed shows |
|--------|---------|--------------|-------------|
| core | `show ip pim neighbor` | 2 neighbors (**no 10.1.0.5**) | 3 neighbors |
| core | `show ip mroute 239.1.1.100` | Gi3 missing | Gi2 and Gi3 in the tree |
| leaf-1 | `show running-config \| section instance-id 8100` | broadcast-underlay **239.1.1.110** | 239.1.1.100 |
| core | `show ip mroute 239.1.1.110` | exists: only leaf-1 uses it | no entry |
| border-cp | `show lisp instance-id 8100 ethernet server` | both MACs (the trap) | both MACs |
| ep-1 | `ping 192.168.100.20` | fails (also after only one fix) | works |

</details>

<details><summary>Answer T2 (spoiler)</summary>

**Device:** border-cp

**Cause:** border-cp has no `proxy-itr 10.0.0.2`.

**Why this symptom:** `proxy-etr` still works, so leaf to internet traffic leaves the fabric (the provider really sees the echo requests). The reply arrives on Gi1/0/2 as plain IP. The border has the route (route-export), but it is not allowed to act as an ITR for outside traffic, so it cannot encapsulate the reply toward leaf-1.

**Fix** (paste on border-cp, in configuration mode):

```text
router lisp
 service ipv4
  proxy-itr 10.0.0.2
```

**Prove it** (run before and after the fix):

| Device | Command | Broken shows | Fixed shows |
|--------|---------|--------------|-------------|
| border-cp | `show lisp instance-id 4099 ipv4` | Proxy-ITR **disabled**, Proxy-ETR enabled | both enabled |
| border-cp | `show ip route vrf CORP 192.168.100.10` | present (the trap) | present |
| wan | `show ip bgp` | our prefixes present (the trap) | present |
| core | capture on Gi1 during ep-1 ping 8.8.8.8 | VXLAN leaf-1 -> border only | VXLAN in both directions |
| ep-1 | `ping 8.8.8.8` | fails | works |

</details>

<details><summary>Answer T3 (spoiler)</summary>

**Device:** border-cp

**Cause:** `aggregate-address 192.168.100.0 255.255.255.0` without `summary-only`.

**Why this symptom:** The aggregate is sent, but the components (the redistributed /32s) are not suppressed, so wan gets the /24 plus every host route. Besides the contract, every host move or timeout becomes a BGP update toward the provider.

**Fix** (paste on border-cp, in configuration mode):

```text
router bgp 65001
 address-family ipv4 vrf CORP
  aggregate-address 192.168.100.0 255.255.255.0 summary-only
```

**Prove it** (run before and after the fix):

| Device | Command | Broken shows | Fixed shows |
|--------|---------|--------------|-------------|
| wan | `show ip bgp` | 192.168.100.0/24 + **.10/32 + .20/32** | 192.168.100.0/24 only |
| border-cp | `show ip bgp vpnv4 vrf CORP` | /32s without s flag | /32s marked s (suppressed) |

</details>

<details><summary>Answer T4 (spoiler)</summary>

**Device:** leaf-1

**Cause:** The `service ethernet` section of leaf-1 has `etr map-server 10.0.0.2 key lisp-key2`.

**Why this symptom:** IPv4 registrations (`service ipv4`) use the right key, so ep-1's /32 is registered and routing works. MAC registrations fail authentication. Remote leaves get a negative reply for ep-1's MAC and fall back to unknown-unicast flooding: same-VLAN traffic still works, but as flood-and-learn. The design degrades silently; only the counters show it.

**Fix** (paste on leaf-1, in configuration mode). The last line is only needed if both `etr map-server` lines remain after the first one:

```text
router lisp
 service ethernet
  etr map-server 10.0.0.2 key lisp-key
  no etr map-server 10.0.0.2 key lisp-key2
```

**Prove it** (run before and after the fix):

| Device | Command | Broken shows | Fixed shows |
|--------|---------|--------------|-------------|
| border-cp | `show lisp site detail` | authentication failures increasing | counter stable |
| border-cp | `show lisp instance-id 4099 ipv4 server` | 192.168.100.10/32 (the trap) | present |
| border-cp | `show lisp instance-id 8100 ethernet server` | **no ep-1 MAC** | ep-1's MAC via 10.0.0.11 |
| leaf-2 | `show lisp instance-id 8100 ethernet map-cache` | negative for ep-1's MAC | ep-1's MAC -> 10.0.0.11 |
| ep-2 | `ping 192.168.100.10` | works (by flooding) | works |

</details>

> **Status (from the PDF):** not yet run on CML. The original fix blocks showed approximate IOS-XE prompt names (they are removed here so you can paste), and some "broken shows" cells describe what to look for rather than exact output text. If a fix line is rejected, check it with `?`.

## Lessons

| Ticket | General rule |
|--------|--------------|
| T1 | Registered MACs are not enough: ARP needs the multicast tree. Two faults can produce one symptom; re-test after every fix. |
| T2 | PETR = way out, PITR = way back in. "The provider sees our packets" proves only the outbound half. |
| T3 | `aggregate-address` alone adds; `summary-only` suppresses. Always check what the peer actually receives. |
| T4 | Each address family registers separately. A fabric can quietly fall back to flooding: check the counters, not only the pings. |

## Next

You have finished the LISP series. Go back to the [learning path](../../README.md) to pick another track or revisit the EVPN labs and compare: the same problems (VLAN-to-segment mapping, flooding, border routing, MTU) appear in both control planes.

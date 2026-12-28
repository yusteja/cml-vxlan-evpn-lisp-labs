# Track 3.1 - LISP troubleshooting (simple)

> Three tickets, one fault each, each on one device: practise the basic LISP show commands and learn what a healthy output looks like.

**Level:** intermediate (first LISP troubleshooting lab) · **Prerequisites:** [Track 3 - LISP fabric + border](../track3-lisp-border/) · **Lab size:** same as Track 3: 8 nodes (2 x CSR1000v, 3 x Catalyst 9000v-UADP, 3 x Ubuntu)

## How this lab works

- Import [`t31_lisp_ts_broken.yaml`](t31_lisp_ts_broken.yaml) and start all nodes. It is the finished Track 3 lab with **three planted faults**.
- [`t31_lisp_ts_fixed.yaml`](t31_lisp_ts_fixed.yaml) is the reference: the same as the Track 3 full lab.
- **Rules.** Work the tickets in order (T3 compares ep-1 with ep-2, which needs T1 fixed). For each ticket, write down the **one command whose output proves the cause** before you change anything.

**Method.** Three questions solve most LISP problems:

1. Is the host **detected** by its leaf? (`... database`)
2. Is it **registered** on the map-server? (`show lisp site`, `... server`)
3. Does the remote leaf **resolve** it? (`... map-cache`)
4. For traffic leaving the fabric: does the leaf know a **PETR** (proxy-ETR)?

Quick reminder of the words: an **EID** is a host identity (MAC in instances 8100/8200, IP /32 in instance 4099), an **RLOC** is the Loopback0 of the leaf that host sits behind, the **map-server / map-resolver** (MS/MR) on border-cp stores and answers EID-to-RLOC mappings, and the **PETR** is the border that takes traffic for non-fabric destinations.

## Files

| File | What it is |
|------|-----------|
| [`t31_lisp_ts_broken.yaml`](t31_lisp_ts_broken.yaml) | **Start here.** Track 3 lab with three faults. |
| [`t31_lisp_ts_fixed.yaml`](t31_lisp_ts_fixed.yaml) | Reference (= Track 3 full). |
| [`track3.1-lisp-ts-simple.pdf`](track3.1-lisp-ts-simple.pdf) | Printable version, including the answer key. |

## Topology

Same topology, addressing and design as [Track 3](../track3-lisp-border/): border-cp is MS/MR and border, the leaves use `use-petr 10.0.0.2`.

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

### T1 - P2 - ep-2 is isolated

Since a patching job in rack 2, ep-2 cannot reach anything, not even its own default gateway 192.168.100.1. ep-1 in rack 1 is fine. The cabling team checked: the link on leaf-2 Gi1/0/2 is up.

Reproduce: `ep-2$ ping 192.168.100.1` (fails), `ep-1$ ping 192.168.100.1` (works)

| Device | Command | Look at |
|--------|---------|---------|
| leaf-2 | `show interfaces status` | Gi1/0/2: connected? which VLAN? |
| leaf-2 | `show vlan brief` | which VLAN lists Gi1/0/2? |
| leaf-2 | `show mac address-table interface Gi1/0/2` | ep-2's MAC: in which VLAN? |
| border-cp | `show lisp instance-id 8200 ethernet server` | is a VLAN 100 host's MAC registered in the VLAN 200 instance? |
| leaf-1 + leaf-2 | `show running-config interface Gi1/0/2` | compare the two leaves |

### T2 - P2 - ep-3 works only on its own leaf

ep-3 (VLAN 200, rack 2) can ping its gateway, but rack 1 cannot reach it and it has no internet. The leaf team shows that leaf-2 lists ep-3 in its LISP database: "LISP is fine on our side".

Reproduce: `ep-3$ ping 192.168.200.1` (works), `ep-1$ ping 192.168.200.30` (fails)

| Device | Command | Look at |
|--------|---------|---------|
| leaf-2 | `show lisp instance-id 4099 ipv4 database` | is 192.168.200.30/32 detected locally? |
| border-cp | `show lisp site` | which EID prefixes does site FABRIC accept? which are registered? |
| border-cp | `show lisp instance-id 4099 ipv4 server` | is there a /32 for ep-3? |
| leaf-1 | `show lisp instance-id 4099 ipv4 map-cache` | what does leaf-1 get for 192.168.200.30? |
| border-cp | `show running-config \| section site FABRIC` | compare the eid-records with the two subnets |

### T3 - P3 - ep-1 has no internet

ep-1 cannot reach 8.8.8.8 or 203.0.113.1. ep-2 can (once T1 is fixed). The border team: "BGP to the provider is up and the provider has our /24".

Reproduce: `ep-1$ ping 8.8.8.8` (fails), `ep-2$ ping 8.8.8.8` (works after T1)

| Device | Command | Look at |
|--------|---------|---------|
| leaf-1 + leaf-2 | `show lisp instance-id 4099 ipv4` | is a Proxy-ETR (PETR) listed? compare |
| leaf-1 | `show lisp instance-id 4099 ipv4 map-cache` | the negative entry that covers 8.8.8.8: which action? |
| wan | `show ip bgp` | does the provider have 192.168.100.0/24? |
| leaf-1 + leaf-2 | `show running-config \| section router lisp` | compare the `service ipv4` part |

## Hints

<details><summary>Hint for T1</summary>

The link is up, so look at Layer 2: which VLAN is the port really in, and what gateway lives in that VLAN?
</details>

<details><summary>Hint for T2</summary>

A leaf can detect a host, but the map-server only stores registrations that match one of its eid-records.
</details>

<details><summary>Hint for T3</summary>

A negative map-reply means "not in the fabric". What does a leaf do with that answer if it has no PETR configured?
</details>

**Interactions:** T1 and T2 are independent. T3's comparison host ep-2 only works after T1.

## Answer key

Stop here if you have not finished. Each entry: device, root cause, why the symptom looks the way it does, the fix, and the proof table.

<details><summary>Answer T1 (spoiler)</summary>

**Device:** leaf-2

**Cause:** Gi1/0/2 is in `switchport access vlan 200` instead of VLAN 100.

**Why this symptom:** ep-2 (192.168.100.20) sits in VLAN 200, where the gateway is 192.168.200.1. Its ARP for 192.168.100.1 is never answered. leaf-2 even registers ep-2's MAC, but in instance 8200 (VLAN 200), and never as an IPv4 EID (the VLAN 200 dynamic-EID only watches 192.168.200.0/24).

**Fix** (paste on leaf-2, in configuration mode):

```text
interface GigabitEthernet1/0/2
 switchport access vlan 100
```

**Prove it** (run before and after the fix):

| Device | Command | Broken shows | Fixed shows |
|--------|---------|--------------|-------------|
| leaf-2 | `show vlan brief` | Gi1/0/2 in **VLAN 200** | Gi1/0/2 in VLAN 100 |
| leaf-2 | `show mac address-table interface Gi1/0/2` | ep-2's MAC in VLAN 200 | ep-2's MAC in VLAN 100 |
| border-cp | `show lisp instance-id 8100 ethernet server` | no MAC from leaf-2 | ep-2's MAC via 10.0.0.12 |
| border-cp | `show lisp instance-id 4099 ipv4 server` | no 192.168.100.20/32 | 192.168.100.20/32 via 10.0.0.12 |
| ep-2 | `ping 192.168.100.1` | fails | works |

</details>

<details><summary>Answer T2 (spoiler)</summary>

**Device:** border-cp

**Cause:** site FABRIC has no `eid-record instance-id 4099 192.168.200.0/24 accept-more-specifics`.

**Why this symptom:** leaf-2 detects ep-3 and sends a map-register, and the map-server drops it: no EID record matches. Every map-request for 192.168.200.30 gets a negative reply, so ep-1's traffic goes to the PETR, and the border has no route either (nothing to route-export). Local traffic on leaf-2 never needs the map-server, so it works.

**Fix** (paste on border-cp, in configuration mode):

```text
router lisp
 site FABRIC
  eid-record instance-id 4099 192.168.200.0/24 accept-more-specifics
```

**Prove it** (run before and after the fix):

| Device | Command | Broken shows | Fixed shows |
|--------|---------|--------------|-------------|
| leaf-2 | `show lisp instance-id 4099 ipv4 database` | 192.168.200.30/32 present (the trap) | present |
| border-cp | `show lisp site` | only the 192.168.100.0/24 records | both /24 records, ep-3 registered |
| border-cp | `show lisp instance-id 4099 ipv4 server` | no 192.168.200.30 | 192.168.200.30/32 via 10.0.0.12 |
| leaf-1 | `show lisp instance-id 4099 ipv4 map-cache` | negative entry for ep-3's range | 192.168.200.30/32 -> 10.0.0.12 |
| ep-1 | `ping 192.168.200.30` | fails | works |

</details>

<details><summary>Answer T3 (spoiler)</summary>

**Device:** leaf-1

**Cause:** leaf-1 has no `use-petr 10.0.0.2`.

**Why this symptom:** For 8.8.8.8 the map-resolver answers with a negative map-reply. With a PETR configured, the leaf turns that into "encapsulate to 10.0.0.2". Without one, the action is drop. The border and BGP are healthy, so leaf-2's hosts work.

**Fix** (paste on leaf-1, in configuration mode):

```text
router lisp
 service ipv4
  use-petr 10.0.0.2
```

**Prove it** (run before and after the fix):

| Device | Command | Broken shows | Fixed shows |
|--------|---------|--------------|-------------|
| leaf-1 | `show lisp instance-id 4099 ipv4` | no PETR line | Proxy-ETR (PETR) 10.0.0.2 |
| leaf-1 | `show lisp instance-id 4099 ipv4 map-cache` | negative entry, action **drop** | negative entry, forward to the PETR |
| wan | `show ip bgp` | 192.168.100.0/24 present (the trap) | present |
| ep-1 | `ping 8.8.8.8` | fails | works |

</details>

> **Status (from the PDF):** not yet run on CML. The original fix blocks showed approximate IOS-XE prompt names (they are removed here so you can paste), and some "broken shows" cells describe what to look for rather than exact output text. If a fix line is rejected, check it with `?`.

## Lessons

| Ticket | General rule |
|--------|--------------|
| T1 | Check the access port first: up/up says nothing about the VLAN. |
| T2 | Detected on the leaf is not the same as registered on the map-server. The MS only accepts prefixes it has an eid-record for. |
| T3 | Negative map-reply + no PETR = drop. `use-petr` is what lets traffic leave the fabric. |

## Next

Continue with [Track 3.2 - LISP troubleshooting (medium)](../track3.2-lisp-ts-medium/): partial symptoms and ticket text that is true but misleading.

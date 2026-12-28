# LISP L2 Extension (CSR1000v + Catalyst 9000v)

> Stretch one VLAN (192.168.100.0/24) across a routed core so two hosts on different switches can ping each other, with LISP as the control plane and VXLAN as the data plane.

**Level:** beginner (first LISP lab) · **Prerequisites:** basic VLANs, OSPF and PIM; optional: [Track 1 - VXLAN flood and learn](../../vxlan-evpn/track1-vxlan-flood-learn/) and the [LISP concepts page](../../docs/03-lisp-concepts.md) · **Lab size:** 6 nodes: 2 x CSR1000v (core, ms-mr), 2 x Catalyst 9000v-UADP (xtr-1, xtr-2), 2 x Ubuntu (endpoint-1, endpoint-2). Each Cat9000v needs about 18 GB RAM, each CSR1000v about 4 GB.

## What you will learn

- The basic LISP words: **EID**, **RLOC**, **xTR**, **map-server / map-resolver**, **instance-id**.
- How a map-server site accepts MAC registrations (`eid-record ... any-mac`).
- How an xTR binds a VLAN to a LISP L2 instance (`eid-table vlan 100`) and registers local MACs.
- Why ARP needs underlay multicast in this design (`broadcast-underlay`, `flood arp-nd`).
- How to read the LISP show commands: `ethernet database`, `ethernet map-cache`, `ethernet server`.

### LISP terms used on this page

| Term | Meaning in this lab |
|------|---------------------|
| **EID** (Endpoint Identifier) | The address of a host. Here it is the host's **MAC address** (an L2 instance). |
| **RLOC** (Routing Locator) | The address of the switch the host sits behind. Here: Loopback0 of each xTR (10.0.0.11, 10.0.0.12). The core only ever routes RLOCs. |
| **ITR / ETR / xTR** | ITR = Ingress Tunnel Router: encapsulates traffic toward a remote RLOC. ETR = Egress Tunnel Router: decapsulates traffic and registers its local EIDs. A box that does both is an **xTR** (xtr-1, xtr-2). |
| **MS / MR** (Map-Server / Map-Resolver) | The "phone book". The ETRs register "MAC X lives at RLOC Y" with the map-server; the ITRs ask the map-resolver "where is MAC X?". Here both roles run on `ms-mr` (10.0.0.2). |
| **instance-id** | A number that names one segment across the whole LISP domain. Here instance-id **8100** = VLAN 100 = VXLAN VNI 8100. |

## Files

| File | What it is |
|------|-----------|
| [`lisp_l2_csr_cat9k_underlay.yaml`](lisp_l2_csr_cat9k_underlay.yaml) | **Start here.** Underlay already configured (OSPF, PIM, VLAN 100, MTU, endpoint IPs). You add the LISP config. |
| [`lisp_l2_csr_cat9k_full.yaml`](lisp_l2_csr_cat9k_full.yaml) | Same lab with everything already applied. Use it to compare. |
| [`lisp-l2-lab.pdf`](lisp-l2-lab.pdf) | Printable version of this guide. |

## Topology

```text
                 Underlay: OSPF 1 area 0 + PIM-SM (RP 10.0.0.1)

        +-----------------------+   10.1.0.0/31    +-----------------------+
        |         core          | Gi1 .0 -- .1 Gi1 |         ms-mr         |
        | CSR1000v Lo0 10.0.0.1 |                  | CSR1000v Lo0 10.0.0.2 |
        |       (PIM RP)        |                  |  map-server/resolver  |
        +-----------------------+                  +-----------------------+
          Gi2 .2 /           \ Gi3 .4
    10.1.0.2/31 /             \ 10.1.0.4/31
     Gi1/0/1 .3/               \ Gi1/0/1 .5
   +-------------------+     +-------------------+
   |       xtr-1       |     |       xtr-2       |
   | Cat9000v          |     | Cat9000v          |
   | Lo0 10.0.0.11     |     | Lo0 10.0.0.12     |
   +-------------------+     +-------------------+
     Gi1/0/2 | VLAN 100        Gi1/0/2 | VLAN 100
   +-------------------+     +-------------------+
   |    endpoint-1     |     |    endpoint-2     |
   | 192.168.100.10/24 |     | 192.168.100.20/24 |
   +-------------------+     +-------------------+

   LISP L2 overlay: instance-id 8100 = VXLAN VNI 8100, RLOC 10.0.0.11 <-> 10.0.0.12
```

| Node | Type | Interface | Address | Role |
|------|------|-----------|---------|------|
| core | CSR1000v | Lo0 / Gi1 / Gi2 / Gi3 | 10.0.0.1/32 / 10.1.0.0 / .2 / .4 /31 | underlay core, PIM RP |
| ms-mr | CSR1000v | Lo0 / Gi1 | 10.0.0.2/32 / 10.1.0.1/31 | LISP map-server + map-resolver |
| xtr-1 | Cat9000v-UADP | Lo0 / Gi1/0/1 / Gi1/0/2 | 10.0.0.11/32 / 10.1.0.3/31 / VLAN 100 access | site-1 xTR, RLOC = Lo0 |
| xtr-2 | Cat9000v-UADP | Lo0 / Gi1/0/1 / Gi1/0/2 | 10.0.0.12/32 / 10.1.0.5/31 / VLAN 100 access | site-2 xTR, RLOC = Lo0 |
| endpoint-1 | ubuntu | ens2 | 192.168.100.10/24 (no gateway) | test host site 1 |
| endpoint-2 | ubuntu | ens2 | 192.168.100.20/24 (no gateway) | test host site 2 |

## Before you start

**Already preconfigured in the underlay YAML (do not re-enter):** hostnames, loopbacks, /31 routed links, OSPF 1 area 0 everywhere, PIM sparse-mode on all underlay interfaces with static RP 10.0.0.1 (this carries the overlay's broadcast/ARP via group 239.1.1.1), VLAN 100 with access ports to the endpoints on xtr-1/xtr-2 (Cat9000v with `ip routing` and a `no switchport` uplink), underlay MTU raised for the 50-byte VXLAN overhead (CSR `mtu 9000`, Cat9k `system mtu 9100`, `ip ospf mtu-ignore`), and the endpoint IPs via cloud-init.

**Why these platforms?** The IOL images could not run this lab end to end in CML. `ioll2-xe` has the L2 LISP commands but cannot source Loopback0 multicast to the RP (ARP flooding fails), and `iol-xe` has no L2 LISP xTR commands at all (no `eid-table`). So the lab uses CSR1000v for the core and MS/MR, and Catalyst 9000v-UADP for the xTRs.

## Step by step

### Step 0 - Import and start

In CML: **Import** `lisp_l2_csr_cat9k_underlay.yaml`, then **Start lab**. Wait until all nodes are BOOTED. Cat9000v takes the longest (10+ minutes). Endpoint login: `cisco` / `cisco`.

### Step 1 - Prove the underlay BEFORE touching LISP

LISP rides on top of the underlay. If RLOCs cannot reach each other, nothing above will work. Check first:

```text
xtr-1# show ip ospf neighbor                  ! core FULL
xtr-1# ping 10.0.0.12 source 10.0.0.11        ! RLOC to RLOC
xtr-1# ping 10.0.0.2  source 10.0.0.11        ! reach the MS/MR
xtr-1# show ip pim neighbor                   ! core
xtr-1# show ip pim rp mapping                 ! RP 10.0.0.1

endpoint-1$ ping -c2 192.168.100.20           ! MUST FAIL (no overlay yet)
```

The failing ping is your baseline: both hosts are in 192.168.100.0/24, but the routed core cannot carry L2.

### Step 2 - What you will add, in this order

| # | Where | Config piece | Why it is needed |
|---|-------|--------------|------------------|
| 1 | ms-mr | ONE site `SITE-L2` + `eid-record instance-id 8100 any-mac`; map-server/map-resolver under `service ethernet` | Accepts MAC registrations from both xTRs, answers map-requests |
| 2 | xtr-1, xtr-2 | `locator-set RLOC` (Loopback0) | The RLOC: the tunnel endpoint the core routes |
| 3 | xtr-1, xtr-2 | `service ethernet`: `itr map-resolver` / `etr map-server` + key | Register local MACs, resolve remote MACs |
| 4 | xtr-1, xtr-2 | `instance-id 8100`: `eid-table vlan 100` + `database-mapping mac` | Binds VLAN 100 to the overlay and makes MACs EIDs |
| 5 | xtr-1, xtr-2 | `broadcast-underlay 239.1.1.1` + `flood arp-nd` + `flood unknown-unicast` | Floods ARP/broadcast and unknown unicast over underlay multicast; without it the first ping never resolves |

### Step 2a - Map-server / map-resolver

Paste on **ms-mr**:

```text
router lisp
 site SITE-L2
  authentication-key lisp-key
  eid-record instance-id 8100 any-mac
  exit-site
 service ethernet
  map-server
  map-resolver
  exit-service-ethernet
 exit-router-lisp
```

| Line | Why |
|------|-----|
| `site SITE-L2` | A site is a group of EIDs the map-server will accept registrations for. |
| `authentication-key lisp-key` | The map-server only accepts registrations from ETRs that present this key. Must match the xTRs. |
| `eid-record instance-id 8100 any-mac` | Accept any MAC address in instance 8100 (VLAN 100). |
| `service ethernet` / `map-server` / `map-resolver` | Turns on both roles for **MAC** EIDs. |

**Why one site?** The wildcard `any-mac` for instance-id 8100 can belong to only one site. Both xTRs register into SITE-L2 with the same key. The MS/MR still records which RLOC each MAC came from, so map-replies point to the correct xTR.

**Why under `service ethernet`?** `ipv4 map-server` only serves IPv4 EIDs. With it alone the xTR LISP session stays down.

### Step 2b - The two xTRs

Paste on **xtr-1 and xtr-2** (identical config):

```text
router lisp
 locator-table default
 locator-set RLOC
  IPv4-interface Loopback0 priority 10 weight 100
  exit-locator-set
 service ethernet
  itr map-resolver 10.0.0.2
  itr
  etr map-server 10.0.0.2 key lisp-key
  etr
  exit-service-ethernet
 instance-id 8100
  service ethernet
   eid-table vlan 100
   broadcast-underlay 239.1.1.1
   flood arp-nd
   flood unknown-unicast
   database-mapping mac locator-set RLOC
   exit-service-ethernet
  exit-instance-id
 exit-router-lisp
```

| Line | Why |
|------|-----|
| `locator-table default` | RLOCs (the underlay loopbacks) live in the global routing table. |
| `locator-set RLOC` / `IPv4-interface Loopback0 ...` | This xTR's RLOC: the outer source/destination address of the tunnel. |
| `itr map-resolver 10.0.0.2` + `itr` | Act as ITR and ask ms-mr where remote MACs live. |
| `etr map-server 10.0.0.2 key lisp-key` + `etr` | Act as ETR and register local MACs with ms-mr, using the site key. |
| `instance-id 8100` / `eid-table vlan 100` | L2 instance 8100 is bound to VLAN 100. |
| `broadcast-underlay 239.1.1.1` | Broadcast and other flooded traffic goes into this underlay multicast group (needs the PIM underlay). |
| `flood arp-nd` | ARP is flooded through that group. Without it the first ping never resolves. |
| `flood unknown-unicast` | Frames to a not-yet-known MAC are flooded through the same group. |
| `database-mapping mac locator-set RLOC` | Register locally learnt MACs as EIDs with this RLOC. |

> Platform note from the PDF: the LISP syntax is IOS-XE / SD-Access style. If a line is rejected, check `show run | section lisp` after boot and check the line with `?`.

## Verification / Tests

### Step 3 - Verify

```text
endpoint-1$ ping -c3 192.168.100.20                  ! now succeeds (same L2 segment)
endpoint-1$ ip neigh                                 ! endpoint-2 MAC learned via ARP

xtr-1# show lisp service ethernet summary
xtr-1# show lisp instance-id 8100 ethernet database  ! endpoint-1 MAC (local)
xtr-1# show lisp instance-id 8100 ethernet map-cache ! endpoint-2 MAC -> RLOC 10.0.0.12
xtr-1# show ip mroute 239.1.1.1                      ! (*,G) and (S,G) present
ms-mr# show lisp instance-id 8100 ethernet server    ! both MACs, from .11 and .12
ms-mr# show lisp instance-id 8100 ethernet server detail
```

### Expected result

- Both xTRs register into SITE-L2 on the MS/MR.
- Each xTR holds the remote MAC in its map-cache against the far RLOC.
- The ping crosses the core VXLAN-encapsulated (UDP 4789). An L2 instance defaults to **encapsulation vxlan**: LISP = control plane, VXLAN = data plane.
- The core only routes 10.0.0.11 <-> 10.0.0.12 and never sees the host MACs.

## Troubleshooting

| Symptom | Check |
|---------|-------|
| `show lisp session` Down | MS/MR missing map-server/map-resolver under `service ethernet`; xTR cannot reach 10.0.0.2 from Lo0 |
| ARP fails, static ARP works | No (10.0.0.11, 239.1.1.1) on core: check `flood arp-nd` applied, PIM on Lo0, `show ip pim tunnel` (encap to RP) |
| Server table empty | xTR `ethernet database` empty (no MAC learned) or key mismatch; `debug lisp control-plane map-server-registration` on ms-mr |
| Empty ethernet database | No host MAC learned: Gi1/0/2 up in VLAN 100, generate traffic from the endpoint first |
| Encapsulation mismatch | `show lisp instance-id 8100 ethernet` shows different encapsulation on the xTRs: set `encapsulation vxlan` under `service ethernet` on BOTH |

## Check yourself

1. What is the EID and what is the RLOC for endpoint-1 in this lab?
<details><summary>Answer</summary>

The EID is endpoint-1's MAC address (instance-id 8100). The RLOC is xtr-1's Loopback0, 10.0.0.11.
</details>

2. Why does the map-server need `map-server` / `map-resolver` under `service ethernet` and not only under IPv4?
<details><summary>Answer</summary>

The EIDs in this lab are MAC addresses. `ipv4 map-server` only serves IPv4 EIDs; with it alone the xTR LISP session stays down.
</details>

3. Why can't you create two sites, one per xTR, both with `eid-record instance-id 8100 any-mac`?
<details><summary>Answer</summary>

The wildcard `any-mac` for an instance-id can belong to only one site. Both xTRs register into the same site; the MS/MR still remembers which RLOC each MAC came from.
</details>

4. MACs are registered on the map-server, but the first ping never works. Which part of the config is the first suspect?
<details><summary>Answer</summary>

The flooding part: `broadcast-underlay 239.1.1.1` and `flood arp-nd` (plus PIM in the underlay). ARP is a broadcast, so it must be flooded over the multicast group before any unicast can start.
</details>

5. What does the core router see when endpoint-1 pings endpoint-2?
<details><summary>Answer</summary>

Only VXLAN (UDP 4789) packets between 10.0.0.11 and 10.0.0.12. It never sees the host MACs.
</details>

## Next

Continue with the [LISP + VXLAN fabric lab](../lisp-vxlan-fabric-lab/): three leaves, two VLANs, routing between them and an anycast gateway.

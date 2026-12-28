# CML VXLAN / BGP EVPN / LISP Labs

Hands-on labs for learning data center fabrics in **Cisco Modeling Labs (CML)**, from your first VXLAN tunnel to vPC anycast VTEPs and an SD-Access style LISP fabric.

Every lab is a ready-to-import CML topology (`.yaml`) plus a guide (`README.md` on GitHub and a printable `.pdf`).
Most labs start from an **underlay-only** file: the routing between switches is done, and you build the overlay yourself, step by step.
A **full** file with everything configured is always there as a reference.

## Who this is for

You know basic routing and switching (VLANs, OSPF, BGP neighbors) and want to learn:

- what VXLAN is and why data centers use it
- how BGP EVPN replaces flooding with a control plane
- how to build, verify and **troubleshoot** an EVPN fabric on Nexus 9000v
- how LISP does the same job (the SD-Access way) on Catalyst 9000v

New to the topic? Read the short concept pages first:

1. [VXLAN concepts](docs/01-vxlan-concepts.md) - underlay, overlay, VTEP, VNI, flood-and-learn vs EVPN
2. [EVPN route types](docs/02-evpn-route-types.md) - type 2, 3 and 5 explained with this lab's addresses
3. [LISP concepts](docs/03-lisp-concepts.md) - EID, RLOC, map-server, xTR, proxy-ETR
4. [CML setup](docs/cml-setup.md) - images, RAM, how to import, common gotchas

## Learning path

### Part 1 - VXLAN and BGP EVPN (Nexus 9000v)

| # | Lab | What you build | Type |
|---|-----|----------------|------|
| 1 | [Track 1 - VXLAN flood and learn](vxlan-evpn/track1-vxlan-flood-learn/) | Your first VXLAN tunnel with no control plane: VLAN-to-VNI, NVE, BUM over multicast, then ingress replication | Build |
| 2 | [Track 2 - iBGP EVPN](vxlan-evpn/track2-bgp-evpn/) | Spine-leaf fabric: OSPF underlay, iBGP EVPN with route reflectors, L2VNI, L3VNI, anycast gateway, border leaf | Build |
| 3 | [Track 4 - EVPN troubleshooting](vxlan-evpn/track4-evpn-troubleshooting/) | Five planted faults in the Track 2 fabric, one ticket each | Troubleshoot |
| 4 | [Track 5 - EVPN troubleshooting 2](vxlan-evpn/track5-evpn-troubleshooting-2/) | Five harder faults: no-impact tickets, an intermittent one, rules from Track 4 that no longer hold | Troubleshoot |
| 5 | [Track 6 - eBGP EVPN](vxlan-evpn/track6-ebgp-evpn/) | Same fabric with eBGP everywhere: no OSPF, no route reflectors | Build |
| 6 | [Track 6.1 - eBGP EVPN troubleshooting](vxlan-evpn/track6.1-ebgp-evpn-ts/) | The classic eBGP EVPN mistakes (next hop, retain RT, multihop, RT auto) | Troubleshoot |
| 7 | [Track 7 - vPC + anycast VTEP](vxlan-evpn/track7-vpc-anycast-vtep/) | Dual-homed server on a vPC pair sharing one VTEP address | Build |
| 8 | [Track 7.1 - vPC troubleshooting](vxlan-evpn/track7.1-vpc-ts/) | Keepalive, LACP, backup underlay and advertise-pip faults | Troubleshoot |

### Part 2 - LISP (CSR1000v + Catalyst 9000v)

| # | Lab | What you build | Type |
|---|-----|----------------|------|
| 1 | [LISP L2 extension](lisp/lisp-l2-lab/) | Stretch one VLAN between two sites with LISP + VXLAN | Build |
| 2 | [LISP + VXLAN fabric](lisp/lisp-vxlan-fabric-lab/) | 3-leaf SD-Access style fabric: LISP control plane, VXLAN data plane, anycast gateway, host mobility | Build |
| 3 | [Track 3 - LISP fabric + border](lisp/track3-lisp-border/) | Control plane, fabric and border (proxy-ETR / proxy-ITR, VRF to WAN) from the underlay | Build |
| 4 | [Track 3.1 - LISP troubleshooting (simple)](lisp/track3.1-lisp-ts-simple/) | Three tickets, one fault each: learn what healthy LISP output looks like | Troubleshoot |
| 5 | [Track 3.2 - LISP troubleshooting (medium)](lisp/track3.2-lisp-ts-medium/) | Four tickets with partial symptoms (one VLAN, one host, one packet size) | Troubleshoot |
| 6 | [Track 3.3 - LISP troubleshooting (hard)](lisp/track3.3-lisp-ts-hard/) | Four tickets, misleading ticket text, one ticket with two root causes | Troubleshoot |

The track numbers match the file names and the PDFs, so they are not perfectly sequential (Track 3 is the LISP border lab). Follow the order in the tables above.

## How to use a lab

1. Open the lab folder and read its `README.md` (or the PDF).
2. In CML: **Import** the start file (usually `*_underlay.yaml` or `*_broken.yaml`) and start all nodes.
3. Wait until the Nexus / Catalyst nodes finish booting (5-10 minutes).
4. Follow the tasks. Paste the config blocks as they are: they are written without prompts so you can copy them directly.
5. After each task, run the verify commands before moving on.
6. Stuck? Import the `*_full.yaml` or `*_fixed.yaml` file and compare `show running-config`.

## Repository layout

```text
.
├── README.md                 <- you are here (learning path)
├── docs/                     <- concept pages and CML setup
├── vxlan-evpn/               <- Part 1: Nexus 9000v labs
│   └── trackN-.../
│       ├── README.md         <- the lesson
│       ├── *_underlay.yaml   <- start here (build labs)
│       ├── *_broken.yaml     <- start here (troubleshooting labs)
│       ├── *_full.yaml / *_fixed.yaml  <- reference
│       └── *.pdf             <- printable version of the lesson
└── lisp/                     <- Part 2: LISP labs (same structure)
```

## Status

All configurations follow the Cisco configuration guides for NX-OS 9000 VXLAN BGP EVPN and IOS-XE LISP / SD-Access.
The virtual platforms (Nexus 9000v, Catalyst 9000v) have data-plane limits compared with real hardware: each lab notes where behaviour may differ.
Not every lab has been booted on every CML release; if a command is rejected on your image, the lab README says what to check.

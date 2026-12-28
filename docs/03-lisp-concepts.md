# LISP concepts

LISP (Locator/ID Separation Protocol) is the control plane of Cisco SD-Access. It solves the same problem as BGP EVPN (where is this host?), but in a different way.
Read this before the [LISP labs](../lisp/).

## The core idea: separate *who* from *where*

In a normal network an IP address says both who a host is and where it is. LISP splits these:

| Term | Meaning | In the labs |
|------|---------|-------------|
| **EID** (Endpoint ID) | the host's address: who it is. Can be a MAC (L2) or an IP (L3) | 192.168.100.10, or a host MAC |
| **RLOC** (Routing Locator) | the address of the fabric switch the host sits behind: where it is | leaf / xTR loopback0 (10.0.0.11) |
| **Instance-ID** | the LISP equivalent of a VNI / VRF ID: keeps segments apart | for example 8100 for an L2 segment |

The underlay only needs to know the RLOCs (switch loopbacks). EIDs live in a **mapping database**.

## The roles

```text
                    +------------------+
                    |   MS / MR        |   map-server: leaves REGISTER their EIDs here
                    |  (control plane) |   map-resolver: leaves ASK here "where is EID x?"
                    +------------------+
                     ^ register   ^ map-request / map-reply
                     |            |
   ep-1 --- [ xTR leaf-1 ] ====== VXLAN data plane ====== [ xTR leaf-2 ] --- ep-2
            RLOC 10.0.0.11                                RLOC 10.0.0.12
```

| Role | What it does |
|------|--------------|
| **ETR** (egress tunnel router) | registers local EIDs with the map-server, decapsulates traffic arriving for them |
| **ITR** (ingress tunnel router) | asks the map-resolver where a destination EID is, caches the answer, encapsulates traffic |
| **xTR** | a switch that is both ITR and ETR. Every fabric leaf is an xTR |
| **MS / MR** | map-server + map-resolver: the mapping database. In SD-Access this is the **control plane node** |
| **PETR** (proxy ETR) | where traffic goes when the destination is **not** in the fabric (internet, WAN). Usually the border |
| **PITR** (proxy ITR) | lets traffic from outside **enter** the fabric. Usually the border |
| **PxTR** | a device doing both PETR and PITR, which is the border role |

## Pull vs push: LISP vs BGP EVPN

| | BGP EVPN | LISP |
|---|---|---|
| Model | **push**: every leaf receives every route it imports | **pull**: a leaf asks only when it has traffic for a destination |
| Where state lives | every leaf holds all hosts of its VNIs | the MS/MR holds everything, leaves cache what they use |
| First packet to a new destination | forwarded immediately | the leaf sends a map-request first (or uses the PETR meanwhile) |
| Typical product | Nexus data center fabrics, ACI uses VXLAN too | Cisco SD-Access (campus), Catalyst 9000 |

Pull scales well in a campus with many endpoints that each talk to only a few destinations. That is one reason SD-Access chose LISP.

## Do you need multicast with LISP?

Not for normal unicast traffic: a leaf resolves the destination through the MS/MR and sends unicast VXLAN.
Multicast in the underlay is only needed if you want **L2 flooding** (broadcast, unknown unicast, some ARP cases, silent hosts in an L2 segment). The LISP labs run PIM in the underlay so this works; their READMEs say where it is used.

## The data plane

SD-Access uses **VXLAN** as the data plane (LISP the control plane, VXLAN the encapsulation). You will still see `encapsulation vxlan` in the `router lisp` config. The packet format is the same as in [VXLAN concepts](01-vxlan-concepts.md).

## Next

- Start with [LISP L2 extension](../lisp/lisp-l2-lab/)

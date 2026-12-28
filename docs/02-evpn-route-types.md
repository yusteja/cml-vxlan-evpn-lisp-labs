# EVPN route types

BGP EVPN carries several kinds of routes. For a VXLAN fabric you need to understand three of them well: **type 2, type 3 and type 5**.
The examples use the addresses of [Track 2](../vxlan-evpn/track2-bgp-evpn/).

## Summary

| Type | Name | Carries | Answers the question | Needed for |
|------|------|---------|----------------------|------------|
| 1 | Ethernet auto-discovery | ESI multihoming info | "which VTEPs share this multihomed link?" | EVPN multihoming (not in these labs; vPC is used instead) |
| **2** | MAC/IP advertisement | one host: MAC, optionally its IP | "behind which VTEP is this host?" | bridging and routing to known hosts |
| **3** | Inclusive multicast (IMET) | one VTEP + one L2VNI | "which VTEPs want BUM traffic for this VNI?" | ARP, broadcast, unknown unicast |
| 4 | Ethernet segment | ESI designated forwarder election | "who forwards BUM on a multihomed link?" | EVPN multihoming |
| **5** | IP prefix | a prefix of any length, no MAC | "which VTEP can reach this subnet?" | subnets, default route, external routes |

## Type 2 - MAC/IP

```text
[2]:[0]:[0]:[48]:[5254.0012.3456]:[0]:[0.0.0.0]/216              <- MAC only
[2]:[0]:[0]:[48]:[5254.0012.3456]:[32]:[192.168.100.10]/272      <- MAC + IP
     next hop 10.0.1.11 (VTEP of leaf-1)
```

- Created when a leaf learns a host on a local port.
- The **MAC-only** route is used for bridging (carries the L2VNI route target).
- The **MAC+IP** route also carries the L3VNI route target and the router MAC, so remote leaves install a /32 host route in the VRF. That is how routing to a host works.
- No type 2 means remote leaves do not know the host. A **silent host** (one that never sends anything) never gets a type 2.

## Type 3 - IMET

```text
[3]:[0]:[32]:[10.0.1.12]/88     next hop 10.0.1.12     (one per VTEP per L2VNI)
```

- Each leaf says "I have VNI 10100, send me its BUM traffic".
- With `ingress-replication protocol bgp`, every leaf builds its **flood list** from these routes.
- No type 3 from a peer means ARP and broadcast do not reach that peer, so silent hosts behind it stay unknown. Track 6.1 shows this.
- Check with `show l2route evpn imet all` and `show nve peers`.

## Type 5 - IP prefix

```text
[5]:[0]:[0]:[24]:[192.168.100.0]/224     next hop 10.0.1.11
[5]:[0]:[0]:[0]:[0.0.0.0]/224            next hop border leaf (default route)
```

- Taken from the **routing table**, not from a host port: `redistribute direct` of the gateway subnets, external BGP routes on a border leaf, statics.
- It can be any length, **including a /32** (for example a loopback or a static host route).
- Rule of thumb: a host the leaf learned itself becomes a type 2; anything from the routing table becomes a type 5.
- Gateway subnets are usually redistributed with a route-map that matches a tag (for example `tag 12345` on the SVI). NX-OS requires a route-map on every `redistribute`.

## Route targets and RDs, in one paragraph

The **RD** (route distinguisher) makes a route unique in BGP, so two leaves advertising the same prefix do not overwrite each other. `rd auto` builds it from router-id:number.
The **RT** (route target) decides who **imports** the route: a leaf imports a route only if one of its RTs matches.
`route-target import/export auto` builds the RT as `ASN:VNI`. That is fine with iBGP (one ASN), but with eBGP every leaf has a different ASN, so auto RTs no longer match. That is why Track 6 uses manual RTs (or `rewrite-evpn-rt-asn`).

## Useful show commands

```text
show bgp l2vpn evpn summary              ! sessions up, prefixes received
show bgp l2vpn evpn route-type 2         ! hosts
show bgp l2vpn evpn route-type 3         ! VTEPs per VNI (flood list)
show bgp l2vpn evpn route-type 5         ! prefixes
show bgp l2vpn evpn 192.168.100.10       ! one host: RD, RTs, next hop, router MAC
show bgp evi 10100                       ! RD and RTs used for one L2VNI
show l2route evpn mac all                ! MACs EVPN installed
show l2route evpn imet all               ! the flood list
show nve peers                           ! VTEPs this leaf has a tunnel to
```

## Next

- [LISP concepts](03-lisp-concepts.md)
- Practice: [Track 2](../vxlan-evpn/track2-bgp-evpn/), then [Track 4](../vxlan-evpn/track4-evpn-troubleshooting/)

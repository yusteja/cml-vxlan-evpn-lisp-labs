# Part 1 - VXLAN and BGP EVPN on Nexus 9000v

Do the labs in this order. Each one builds on the previous.

| Order | Lab | You learn |
|-------|-----|-----------|
| 1 | [Track 1 - VXLAN flood and learn](track1-vxlan-flood-learn/) | VTEP, VNI, NVE, BUM over multicast, data-plane MAC learning, ingress replication |
| 2 | [Track 2 - iBGP EVPN](track2-bgp-evpn/) | BGP EVPN control plane, route reflectors, ARP suppression, L3VNI, anycast gateway, border leaf |
| 3 | [Track 4 - EVPN troubleshooting](track4-evpn-troubleshooting/) | Reading EVPN outputs to find faults |
| 4 | [Track 5 - EVPN troubleshooting 2](track5-evpn-troubleshooting-2/) | Harder, less obvious faults |
| 5 | [Track 6 - eBGP EVPN](track6-ebgp-evpn/) | eBGP underlay and overlay: retain route-target, next-hop unchanged, multihop, manual RTs |
| 6 | [Track 6.1 - eBGP EVPN troubleshooting](track6.1-ebgp-evpn-ts/) | The typical eBGP EVPN mistakes |
| 7 | [Track 7 - vPC + anycast VTEP](track7-vpc-anycast-vtep/) | vPC, shared VIP, advertise-pip, virtual RMAC, backup underlay |
| 8 | [Track 7.1 - vPC troubleshooting](track7.1-vpc-ts/) | vPC and anycast VTEP faults |

New to VXLAN? Read [VXLAN concepts](../docs/01-vxlan-concepts.md) and [EVPN route types](../docs/02-evpn-route-types.md) first.
When you finish, continue with [Part 2 - LISP](../lisp/).

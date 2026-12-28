# Part 2 - LISP on CSR1000v and Catalyst 9000v

LISP is the control plane of Cisco SD-Access. These labs go from a single stretched VLAN to a full fabric with a border.

| Order | Lab | You learn |
|-------|-----|-----------|
| 1 | [LISP L2 extension](lisp-l2-lab/) | EID, RLOC, MS/MR, xTR, instance-id: one VLAN across two sites |
| 2 | [LISP + VXLAN fabric](lisp-vxlan-fabric-lab/) | A 3-leaf SD-Access style fabric: L2 + L3 EIDs, anycast gateway on every leaf, host mobility |
| 3 | [Track 3 - LISP fabric + border](track3-lisp-border/) | Control plane, fabric and border from the underlay: proxy-ETR / proxy-ITR, VRF to a WAN router |
| 4 | [Track 3.1 - troubleshooting (simple)](track3.1-lisp-ts-simple/) | Healthy vs broken LISP outputs |
| 5 | [Track 3.2 - troubleshooting (medium)](track3.2-lisp-ts-medium/) | L2 vs L3 instances, registration to BGP on the border |
| 6 | [Track 3.3 - troubleshooting (hard)](track3.3-lisp-ts-hard/) | Misleading tickets, multiple root causes |

New to LISP? Read [LISP concepts](../docs/03-lisp-concepts.md) first.

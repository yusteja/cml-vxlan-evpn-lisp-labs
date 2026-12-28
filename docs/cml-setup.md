# CML setup

## Images used

| Image (CML node definition) | Used for | Labs |
|-----------------------------|----------|------|
| Nexus 9000v (`nxosv9000`) | spines and leaves | all VXLAN / EVPN tracks |
| CSR1000v (`csr1000v`) | external router; LISP core and MS/MR | Tracks 2, 4, 5, 6, 6.1; all LISP labs |
| Catalyst 9000v UADP (`cat9000v-uadp`) | LISP xTRs / fabric leaves and border | all LISP labs |
| Ubuntu (`ubuntu`) | hosts / endpoints | all labs |

IOL images were tried for the LISP L2 fabric and did not work, so the LISP labs use CSR1000v and Catalyst 9000v.

## Lab sizes

| Lab | Nodes | Approx. RAM |
|-----|-------|-------------|
| Track 1 | 3 x Nexus 9000v, 4 x Ubuntu | ~30 GB |
| Tracks 2, 4, 5, 6, 6.1 | 5 x Nexus 9000v, 1 x CSR1000v, 4 x Ubuntu | ~50 GB |
| Tracks 7, 7.1 | 5 x Nexus 9000v, 4 x Ubuntu | ~50 GB |
| LISP L2 | 2 x CSR1000v, 2 x Catalyst 9000v, 2 x Ubuntu | ~45 GB |
| LISP fabric, Track 3, 3.1-3.3 | 2 x CSR1000v, 3 x Catalyst 9000v, 3-4 x Ubuntu | ~60 GB |

Nexus 9000v needs about 8-10 GB per node, Catalyst 9000v about 16-18 GB. If your server is small, start nodes one by one.

## Importing a lab

1. CML dashboard -> **Import** -> choose the `.yaml` file.
2. Open the lab -> **Start Lab**.
3. Nexus 9000v and Catalyst 9000v take 5-10 minutes to boot. Wait until the console shows a login prompt.
4. Log in with the default credentials of your CML node images. The Ubuntu hosts use **cisco / cisco**.

## Gotchas

**TCAM carving on Nexus 9000v (EVPN tracks).** `suppress-arp` needs TCAM space for ARP, and a new TCAM layout only works after a reload. The tracks that need it have a Task 0 with this paste-ready block (leaf switches only):

```text
configure terminal
hardware access-list tcam region racl 512
hardware access-list tcam region arp-ether 256 double-wide
end
copy run start
reload
```

`reload` asks for confirmation: answer `y`. Check afterwards with `show hardware access-list tcam region | include arp-ether` (size 256).

**Silent hosts.** EVPN learns a host only when it sends something. If a ping to a host fails, first let that host ping its own gateway, then test again.

**Ubuntu interface names.** The hosts use `ens2` (and `ens3` for the dual-homed server in Track 7). The IP is set by cloud-init at boot.

**Data-plane limits.** Nexus 9000v and Catalyst 9000v are software models. Control-plane outputs match real hardware; failover timings and some data-plane features may differ. Each lab README notes this where it matters.

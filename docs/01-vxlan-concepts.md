# VXLAN concepts

A 10-minute read before [Track 1](../vxlan-evpn/track1-vxlan-flood-learn/).

## The problem VXLAN solves

Classic data centers stretched VLANs across many switches with Spanning Tree. That causes three problems:

| Problem | Why it hurts |
|---------|--------------|
| Spanning Tree blocks links | half your bandwidth sits idle, and a loop can take down the whole L2 domain |
| Only 4094 VLANs | not enough for multi-tenant clouds |
| L2 must follow the cabling | moving a VM to another rack means stretching the VLAN to that rack |

VXLAN keeps the network between switches **routed** (no Spanning Tree, all links active with ECMP) and carries the L2 frames **inside UDP packets** over that routed network.
A host in VLAN 100 on leaf-1 and a host in VLAN 100 on leaf-2 believe they are on the same switch, but leaf-1 and leaf-2 only talk IP to each other.

## Underlay and overlay

```text
            OVERLAY  (what the hosts see)
   h1 192.168.100.10  ======= VLAN 100 / VNI 10100 =======  h2 192.168.100.20
          |                                                       |
       leaf-1  --------------- VXLAN tunnel ------------------  leaf-2
     VTEP 10.0.1.11                                          VTEP 10.0.1.12
          \                                                     /
           \_____________ spine-1 ______ spine-2 ______________/
            UNDERLAY  (plain routed IP: OSPF or eBGP, jumbo MTU)
```

- **Underlay**: the physical routed network between switches. Its only job is to make every switch loopback reachable. In these labs it is OSPF (Tracks 1, 2, 7) or eBGP (Track 6).
- **Overlay**: the virtual L2/L3 networks for the hosts, carried in VXLAN tunnels on top of the underlay.

Every lab starts with the underlay already working, so you can focus on the overlay.

## The words you will see everywhere

| Term | Meaning | In the labs |
|------|---------|-------------|
| **VTEP** | VXLAN Tunnel End Point: the switch that encapsulates and decapsulates | every leaf |
| **NVE** | Network Virtualization Edge: the NX-OS interface that *is* the VTEP | `interface nve1` |
| **VTEP address** | the source IP of the tunnel, usually a loopback | `loopback1` (10.0.1.x) |
| **VNI** | VXLAN Network Identifier, 24 bits (16 million values). Replaces the VLAN ID on the wire | `vlan 100` -> `vn-segment 10100` |
| **L2VNI** | a VNI for one bridged segment (one VLAN) | 10100, 10200 |
| **L3VNI** | a VNI for routing between subnets inside a VRF (symmetric IRB) | 50001 for VRF TENANT-A |
| **BUM** | Broadcast, Unknown unicast, Multicast: traffic that must go to every VTEP of a VNI | ARP requests |
| **Anycast gateway** | the same gateway IP and MAC on every leaf, so a host's gateway is always its local leaf | 192.168.100.1, MAC 0000.2222.3333 |

## What a VXLAN packet looks like

```text
| outer Ethernet | outer IP          | outer UDP      | VXLAN header | original Ethernet frame   |
|                | src 10.0.1.11     | dst port 4789  | VNI 10100    | h1 MAC -> h2 MAC, IP, ... |
|                | dst 10.0.1.12     |                |              |                           |
                   <---------------- 50 bytes added ---------------->
```

The 50 extra bytes are why every underlay link uses **MTU 9216**. With a 1500-byte underlay, full-size host packets would not fit.

## Flood-and-learn vs BGP EVPN

The big difference between Track 1 and Track 2 is **how a VTEP finds out where a MAC address lives**.

| | Flood-and-learn (Track 1) | BGP EVPN (Track 2 onwards) |
|---|---|---|
| How remote MACs are learned | from received data packets, like a normal switch | BGP advertises them (route type 2) |
| How BUM traffic reaches other VTEPs | underlay multicast group, or a static list of peers | ingress replication to peers learned from BGP (route type 3), or multicast |
| ARP | flooded to every VTEP | can be answered locally (`suppress-arp`) |
| Routing between subnets | not part of VXLAN itself | built in: L3VNI, anycast gateway, route type 5 |
| Scale | small | large |

Flood-and-learn shows you the problem, and EVPN is the fix. That is why Track 1 comes first.

## How routing works in EVPN (symmetric IRB)

When h1 (VLAN 100) talks to h4 (VLAN 200) on another leaf:

1. h1 sends to its gateway 192.168.100.1, which is the **local** leaf (anycast gateway).
2. The leaf routes the packet in VRF TENANT-A and finds h4's /32 (learned by BGP EVPN).
3. It encapsulates with the **L3VNI** (50001), not the VLAN's VNI, and sends it to the remote VTEP.
4. The remote leaf decapsulates, routes in the same VRF, and delivers into VLAN 200.

Both leaves route, which is why it is called *symmetric*. You build this in Track 2.

## Next

- [EVPN route types](02-evpn-route-types.md)
- Start the labs: [Track 1](../vxlan-evpn/track1-vxlan-flood-learn/)

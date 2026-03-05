<div align="center">

# Router-on-a-Stick Across Four Switches with DHCP Relay

![Lab](https://img.shields.io/badge/Lab-Cisco%20Packet%20Tracer-0A66C2)
![Level](https://img.shields.io/badge/Level-CCNA-1f6feb)
![Topic](https://img.shields.io/badge/Topic-ROUTER--ON--A--STICK-2ea44f)

</div>

---

## Overview

The same four VLANs stretch across four switches in a row. One router at the end routes between them and relays DHCP requests to a server in another network.

| Item | Detail |
|---|---|
| **Lab date** | 6 March 2026 |
| **VLANs** | 10, 20, 30 and 40 on all four switches |
| **Gateway** | Router0, Fa0/0.10 to Fa0/0.40 |
| **DHCP and web server** | 200.100.100.2 |
| **Clients** | 16 PCs |

## Topology

<p align="center">
  <img src="topology.png" alt="Topology" width="900">
</p>

## Key Configuration

```cisco
interface FastEthernet0/0.10
 encapsulation dot1Q 10
 ip address 192.168.1.1 255.255.255.0
 ip helper-address 200.100.100.2
!
interface FastEthernet0/0.20
 encapsulation dot1Q 20
 ip address 192.168.2.1 255.255.255.0
 ip helper-address 200.100.100.2
```

## Verification

### Subinterfaces and DHCP relay

Every subinterface has a VLAN tag, a gateway address and a helper address.

![Subinterfaces and DHCP relay](01-subinterfaces-and-dhcp-relay.png)

### VLAN table first switch

The VLAN table of the first switch.

![VLAN table first switch](02-vlan-table-first-switch.png)

### VLAN table second switch

The second switch.

![VLAN table second switch](03-vlan-table-second-switch.png)

### VLAN table third switch

The third switch.

![VLAN table third switch](04-vlan-table-third-switch.png)

### VLAN table fourth switch

The fourth switch: the same four VLANs.

![VLAN table fourth switch](05-vlan-table-fourth-switch.png)

### Ping between VLANs

TTL 128 inside VLAN 10, TTL 127 to the other VLANs.

![Ping between VLANs](06-ping-between-vlans.png)

### Ping server

Ping to the server and to VLAN 40.

![Ping server](07-ping-server.png)

### Web page

The web page on the server.

![Web page](08-web-page.png)

## Key Takeaways

- DHCP discover is a broadcast and stops at the router. `ip helper-address` turns it into a unicast to the server.
- A VLAN must exist on every switch along the trunk path.
- All traffic between VLANs crosses one router link, which is the limit of this design.

## Files

| File | Description |
|---|---|
| `Router-on-a-Stick-Four-Switches-with-DHCP-Relay.pkt` | Packet Tracer lab file |
| `topology.png` | Network diagram |
| `01-subinterfaces-and-dhcp-relay.png` to `08-web-page.png` | Verification screenshots |

*Lab completed on 6 March 2026. Uploaded to GitHub in December 2026.*

---

<div align="center">

**Maaz Khan** · CCNA-Certified Network & NOC Engineer

[Portfolio](https://maazkhan7.github.io) · [More labs](https://github.com/Maazkhan7?tab=repositories)

</div>

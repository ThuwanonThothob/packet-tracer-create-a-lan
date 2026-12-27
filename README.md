# Packet Tracer Lab: Create a LAN

Set up the LAN for a new branch office: power on and cable the devices, configure IPv4 addressing (DHCP for PCs, a static address for the printer), verify local and remote connectivity, and use `ipconfig` and `tracert` to inspect the network.

**Tools:** Cisco Packet Tracer · **Topics:** LAN cabling, DHCP vs. static addressing, default gateway, DNS, `ping`, `ipconfig`, `tracert`

---

## Scenario

A new branch office is opening. The network devices are already set up, but they must be connected, the end devices must be configured with IPv4 addressing, and local and remote connectivity must be verified.

## Addressing table

| Device | Interface | IPv4 address | Subnet mask |
|---|---|---|---|
| Admin PC | NIC | DHCP | N/A |
| Manager PC | NIC | DHCP | N/A |
| Printer | NIC | `192.168.1.100` | `255.255.255.0` |
| www.cisco.pt | NIC | `209.165.200.225` | N/A |

## Connections

All links use copper straight-through cables.

| Device | Port | Connected to | Port |
|---|---|---|---|
| Office Router | G0/0 | ISP1 (Internet cloud) | G0/0 |
| Office Router | G0/1 | Switch | G0/1 |
| Admin PC | F0 | Switch | F0/1 |
| Manager PC | F0 | Switch | F0/2 |
| Printer | F0 | Switch | F0/24 |

![Topology](screenshots/01-topology.png)

---

## Step-by-step guide

### Part 1: Connect network devices and hosts

1. **Power on** the end devices and the Office Router: select each device, open the **Physical** tab, and click the power switch until the green light appears. (The switch has no power button.)
2. **Connect the devices** according to the connections table. For the Office Router to Internet link, select the router port, then click the Internet cloud and choose the ISP1 device and port from the menu.
3. Wait for all link lights to turn green (use *Fast Forward Time* if needed).

### Part 2: Configure IPv4 addressing

1. **Admin PC and Manager PC:** Desktop → **IP Configuration** → **DHCP**. The Office Router runs the DHCP server for the branch LAN.
2. **Printer:** Config tab → **FastEthernet0** → enter `192.168.1.100` / `255.255.255.0`. Printers and servers are given static addresses so other devices can always reach them at the same IP.

| Question | Answer |
|---|---|
| Why do the PCs have different IP addresses but the same mask and gateway? | Each host needs a unique address to be identified. The mask and gateway describe the shared network and its exit router, so they are identical for hosts on the same LAN |
| Which default gateway would the printer use, if configured? | The router's LAN-side interface address, the same default gateway that the PCs received via DHCP (visible in `ipconfig`) |

### Part 3: Verify configuration and connectivity

1. Confirm both PCs received addresses on `192.168.1.0/24`, with a default gateway and DNS server.
2. From each PC's Command Prompt: `ping 192.168.1.100` (the printer).
3. In the Web Browser, open `209.165.200.225`, then `www.cisco.pt`.

| Question | Answer |
|---|---|
| If the IP address works but the URL does not, what is the likely cause? | A **DNS** problem. Name resolution is failing, while basic connectivity is fine |

![Connectivity test](screenshots/02-connectivity.png)

### Part 4: Networking commands

- `ipconfig` shows the IPv4 address, subnet mask, and default gateway.
- `ipconfig /all` adds extra details such as the **MAC (physical) address**, whether DHCP is enabled, the DHCP server address, and the DNS server.
- `tracert www.cisco.pt` uses ICMP to list each router along the path. Each hop is identified by the IP address of the router interface that replied.

![tracert output](screenshots/03-tracert.png)

---

## Verification

The Packet Tracer assessment checks:

| Item | Requirement |
|---|---|
| Power | Admin PC, Manager PC, Printer, and Office Router powered on |
| Links | Router G0/0 ↔ ISP1 G0/0, Router G0/1 ↔ Switch G0/1, Admin PC ↔ F0/1, Manager PC ↔ F0/2, Printer ↔ F0/24 |
| DHCP | DHCP enabled on Admin PC and Manager PC |
| Printer | IP `192.168.1.100`, mask `255.255.255.0` |

## Troubleshooting

| Problem | Fix |
|---|---|
| Red triangles on the router's links | The Office Router is not powered on. Open its Physical tab and switch it on |
| `DHCP request failed` on a PC | The router is off or the link is not green yet. Power on the router, wait, then retry |
| Printer link marked incorrect | The cable is on the wrong switch port. It must connect to **F0/24** |
| Printer IP/mask marked incorrect | Enter them under Config → **FastEthernet0**, not the global settings |
| Can ping the IP but not the URL | DNS issue. Check the DNS server setting received from DHCP |

## What I learned

- A LAN needs correct power, cabling, and addressing before anything works, and the checker verifies each piece
- Why end hosts use DHCP while printers and servers get static addresses
- Hosts on the same network share the subnet mask and default gateway but need unique IP addresses
- A failure by URL but not by IP points to DNS
- `ipconfig /all` for MAC and DHCP details, and `tracert` to see routers between a host and a remote server

## Reflection

The biggest facilities challenge in setting up a new office network is physical planning: cable runs, power outlets, a suitable space for network equipment with cooling and security, and getting the ISP connection delivered to the building on time.

## Files

```
.
├── README.md
├── create-a-lan.pka    # Packet Tracer activity file
└── screenshots/
    ├── 01-topology.png
    ├── 02-connectivity.png
    └── 03-tracert.png
```

## Source

Based on the Cisco Networking Academy Packet Tracer activity *Create a LAN*.

# LAN Scenario 06 – NAT (Network Address Translation) Using a Server

## 🎯 Objective

To simulate access from a private LAN to an external network (internet) using **NAT Overload (PAT)** on a Cisco Router, with a **Server** representing the outside world.

---

## 🧱 Devices Used

- 1× Router
- 1× Switch
- 2× PCs
- 1× Server (simulates internet)
- Copper Straight-through cables

---

## 🧠 Network Topology


📸 Network Diagram:  
![topology](./topology.png)

---

## 🌐 IP Addressing Plan

| Device    | Interface      | IP Address     | Role               |
|-----------|----------------|----------------|--------------------|
| PC0       | —              | 192.168.1.10   | Client (manual/DHCP) |
| PC1       | —              | 192.168.1.11   | Client (manual/DHCP) |
| Router    | G0/0           | 192.168.1.1    | Inside (LAN)       |
| Router    | G0/1           | 200.0.0.1      | Outside (Internet) |
| Server    | —              | 200.0.0.2      | Simulated Internet |

---

## ⚙️ Router Configuration

```bash
enable
configure terminal

interface g0/0
 ip address 192.168.1.1 255.255.255.0
 ip nat inside
 no shutdown
exit

interface g0/1
 ip address 200.0.0.1 255.255.255.0
 ip nat outside
 no shutdown
exit

access-list 1 permit 192.168.1.0 0.0.0.255

ip nat inside source list 1 interface g0/1 overload

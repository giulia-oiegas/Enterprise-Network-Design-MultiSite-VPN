# Enterprise-Network-Design-MultiSite-VPN
  A complete simulation of a dual-site enterprise network featuring Site-to-Site VPN, VLAN segmentation, Server Services (DNS, DHCP, Mail), and High-Density WiFi.

---
**Project Overview** 
  This project simulates a scalable corporate network infrastructure connecting two branches (Bucharest HQ and Cluj Branch) via a secure Site-to-Site IPsec VPN. The design supports over 500 users and includes fully configured server services and wireless connectivity.

**Key Features:**

 - *Multi-Site Connectivity*: Secure WAN connection using **IPsec VPN tunneling**.

 - *Network Segmentation*: Implementation of VLANs (HR, IT, Management, WiFi) with **Router-on-a-Stick Inter-VLAN** routing.

 - *Server Infrastructure*: Redundant configuration for **DNS, Web, Email (SMTP/POP3), and DHCP** with Relay Agents.

 - *Scalability*: Designed with **VLSM** (Variable Length Subnet Masking) to support ~500 hosts.

 - *Wireless LAN*: High-capacity WiFi implementation separated by location using **WPA2 security**.

---

**Tools Used:**

 - Cisco Packet Tracer (Simulation & Configuration)

 - Microsoft Visio (Topology Design & Documentation)

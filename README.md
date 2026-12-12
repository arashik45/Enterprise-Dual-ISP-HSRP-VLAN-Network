Enterprise Dual-ISP Network Design with HSRP & VLAN Segmentation

<img width="1409" height="650" alt="image" src="https://github.com/user-attachments/assets/8e51c307-c46d-4ec1-b11b-4df7621b47ff" />

📘 Project Overview

This project demonstrates a high-availability, segmented enterprise network architecture built in Cisco Packet Tracer. It integrates Dual-ISP WAN redundancy using HSRP (Hot Standby Router Protocol), Layer 3 Multilayer Switching for fast Inter-VLAN routing, DHCP automation, and Wireless LAN (WLAN) connectivity for wired and wireless corporate endpoints.

Key Architectural Highlights:

• Gateway & ISP Redundancy: Dual Edge Routers (Edge-Router1 & Edge-Router2) configured with HSRP to ensure automatic failover if the primary ISP or router goes down.
• Core & Access Layer Design: A Layer 3 Core Switch (SW1) handling Inter-VLAN routing and a Layer 2 Access Switch (SW2) managing end-user port access.
• Network Segmentation: Isolated broadcast domains using dedicated VLANs for Wired Users, Wireless Clients, Printers/Servers, and Network Management.
• Internet Connectivity: Configured PAT (NAT Overload) on both edge routers for external internet access.

🌐 Network Topology


Topology Components:

• WAN / Edge Layer: ISP-Router1, ISP-Router2, Edge-Router1 (HSRP Active), Edge-Router2 (HSRP Standby)
• Core Layer: Core-Switch (SW1) – Cisco 3560-24PS Multilayer Switch
• Access Layer: Access-Switch (SW2) – Cisco 2960-24TT Switch
• Wireless Infrastructure: 3 Wireless Access Points (AP 1, AP 2, AP 3) serving multiple wireless laptops
• Wired Endpoints: 4 Workstations (PC1 – PC4) and 2 Network Printers (Printer-P1, Printer-P2)

📝 VLAN & IP Addressing Scheme


VLAN ID	VLAN Name	Subnet	Subnet Mask	Default Gateway (SVI)	Assigned Devices
10
	WIRED_DATA	192.168.10.0/24	255.255.255.0	192.168.10.1	PC1, PC2, PC3, PC4
20
	WIRELESS_LAN	192.168.20.0/24	255.255.255.0	192.168.20.1	AP 1, AP 2, AP 3 & Wireless Laptops
30
	PRINTERS	192.168.30.0/24	255.255.255.0	192.168.30.1	Printer-P1, Printer-P2
99
	MANAGEMENT_HSRP	192.168.99.0/24	255.255.255.0	192.168.99.254 (VIP)	Core/Edge Uplinks & Management

(Note: Update the exact subnet octets above if you modified the IP ranges inside your .pkt file.)

🔧 Core Technologies Implemented

1. VLANs & 802.1Q Trunking: Segmented network traffic across SW1 and SW2 with allowed VLAN pruning on trunk links.
2. Inter-VLAN Routing (SVI): Enabled ip routing on Core-Switch (SW1) to route traffic between wired PCs, wireless laptops, and shared network printers.
3. HSRP (Hot Standby Router Protocol):
	• Edge-Router1 configured as Active Router (Priority 110, Preempt enabled).
	• Edge-Router2 configured as Standby Router (Priority 100).
	• Virtual Gateway IP (192.168.99.254) configured as the next-hop default route for SW1.
4. DHCP Services: Dynamic IP assignment configured for end-user VLANs with static IP reservations for Printer-P1 and Printer-P2.
5. NAT / PAT: Access Control Lists (ACLs) paired with NAT Overload on Edge-Router1 and Edge-Router2 to translate internal private IPs to public ISP interfaces.

✅ Verification & Testing Commands

To validate network functionality and failover behavior in Cisco Packet Tracer, the following CLI commands were used:
ios
! Verify VLAN database and port assignments
show vlan brief

! Verify 802.1Q trunk links between SW1 and SW2
show interfaces trunk

! Verify HSRP Active/Standby roles and Virtual IP status
show standby brief

! Verify Inter-VLAN routing table on Core-Switch (SW1)
show ip route

! Verify NAT/PAT translations during external ping tests
show ip nat translations
Use code with caution.

⚡ How to Run This Project

1. Clone or download this repository as a .zip file.
2. Open Enterprise_HSRP_VLAN_Network.pkt using Cisco Packet Tracer (v8.0 or higher).
3. Wait ~30 seconds for STP (Spanning Tree Protocol) and HSRP states to converge (all link lights green).
4. Test Inter-VLAN communication by pinging from PC1 to Printer-P1 or wireless laptops.
5. Test HSRP Failover by shutting down the WAN interface on Edge-Router1 and observing uninterrupted connectivity via Edge-Router2.

👨‍💻 Author

Ashikur Rahman
Aspiring Network Engineer | CCNA Candidate

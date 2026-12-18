# Project Scope & Business Requirements: Apex Apparel (Pvt) Ltd

## 1. Project Overview

- **Client:** Apex Apparel (Pvt) Ltd
- **Prepared By:** Tharindu Madhuranga
- **Date:** December 2026
- **Objective:** Design, simulate, and document a secure, scalable enterprise network connecting the Colombo Headquarters (HQ) and the Kandy Branch Office.

---

## 2. Site & User Breakdown

### A. Headquarters (HQ) - Colombo

Total Users: **50 Employees** + **2 Local Servers**

| Department             | User Count | Special Devices           | Primary Access Needs                     |
| :--------------------- | :--------- | :------------------------ | :--------------------------------------- |
| **Admin / HR**         | 10         | 1 Network Printer         | Internet, Local File Server              |
| **Finance**            | 10         | 1 Network Printer         | Internet, ERP Server (Restricted Access) |
| **IT & Servers**       | 5          | 2 Servers (File, ERP/Web) | Full Network Management (SSH), Internet  |
| **Sales & Operations** | 25         | 2 Wireless Access Points  | Internet, File Server, ERP Server        |

### B. Branch Office - Kandy

Total Users: **20 Employees**

| Department       | User Count | Special Devices         | Primary Access Needs                  |
| :--------------- | :--------- | :---------------------- | :------------------------------------ |
| **Branch Sales** | 15         | 1 Wireless Access Point | Internet, HQ File Server & ERP Server |
| **Branch Admin** | 5          | 1 Network Printer       | Internet, HQ File Server              |

---

## 3. Technical & Business Requirements

1. **Network Segmentation (VLANs):** Each department must be isolated in its own VLAN to reduce broadcast traffic and improve security.
2. **Site-to-Site Connectivity (WAN & VPN):** Secure communication between the Kandy Branch and Colombo HQ so branch users can access the central File Server and ERP Server.
3. **Dynamic IP Assignment (DHCP):** All end-user PCs, laptops, and wireless devices must receive IP addresses automatically. Static IPs are reserved for servers, printers, routers, and switches.
4. **Wireless Access (Wi-Fi):** Separate SSIDs for Staff (Office Wi-Fi) and Visitors (Guest Wi-Fi with internet-only access).
5. **Security & Management:**
   - Remote device management must be restricted to the IT department using SSH (no Telnet).
   - Strong encrypted passwords on all network devices.
   - Basic NAT/PAT for internet connectivity.

---

## 4. Hardware Bill of Materials (BOM) Estimate

| Site       | Device Type        | Recommended Model (Packet Tracer) | Quantity | Purpose                                    |
| :--------- | :----------------- | :-------------------------------- | :------- | :----------------------------------------- |
| **HQ**     | Core Router        | Cisco 2911                        | 1        | Inter-VLAN Routing, NAT, DHCP, WAN/VPN     |
| **HQ**     | Core/Access Switch | Cisco 2960-24TT (or 3560)         | 2        | Connecting end devices, printers & servers |
| **HQ**     | Wireless AP        | AccessPoint-PT                    | 2        | Office & Guest Wi-Fi coverage              |
| **HQ**     | Servers            | Server-PT                         | 2        | 1 File Server, 1 ERP/Web Server            |
| **Branch** | Branch Router      | Cisco 2911                        | 1        | Routing, DHCP, NAT, VPN endpoint           |
| **Branch** | Access Switch      | Cisco 2960-24TT                   | 1        | Connecting branch PCs & printer            |
| **Branch** | Wireless AP        | AccessPoint-PT                    | 1        | Branch Wi-Fi coverage                      |
| **WAN**    | ISP Simulation     | Cloud-PT / ISP Router             | 1        | Simulating ISP connection between sites    |

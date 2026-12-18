# Apex Apparel (Pvt) Ltd - Enterprise HQ & Branch Network Design

A simulated multi-site enterprise network connecting the **Colombo Headquarters (HQ)** and the **Kandy Branch Office**, designed, implemented, and documented using **Cisco Packet Tracer**, **Draw.io**, and **Microsoft Excel**.

---

## Network Topology

![Logical Topology](02_Diagrams/Logical_Topology.png)

---

## Project Overview

- **Client Scenario:** Apex Apparel (Pvt) Ltd (50 users at HQ, 20 users at Branch, plus centralized servers)
- **Sites:**
  - **Colombo HQ:** `10.10.0.0/16` (VLANs 10, 20, 30, 40, 50, 99, 999)
  - **Kandy Branch:** `10.20.0.0/16` (VLANs 110, 120, 150, 999)
  - **WAN Link:** `192.168.100.0/30` (Point-to-Point Serial link)

---

## Technologies & Features Implemented

- **VLAN Segmentation & Trunking (802.1Q):** Isolated departmental traffic (Admin/HR, Finance, IT/Servers, Sales/Ops, Guest Wi-Fi) and secured unused switch ports in a parking/blackhole VLAN (`VLAN 999`) in `shutdown` state.
- **Inter-VLAN Routing (Router-on-a-Stick):** Configured sub-interfaces on Cisco 2911 routers (`HQ-R1` and `BR-R1`) as default gateways for each VLAN.
- **DHCP & Static IP Exclusions:** Automated IP addressing for end-user PCs and wireless devices while reserving static IPs for gateways, switches, printers, and servers.
- **WAN Routing:** Static routing between Colombo HQ and Kandy Branch across a `/30` WAN link.
- **Centralized Server Services:**
  - `HQ-FILE-SRV01` (`10.10.30.10`): FTP File Server
  - `HQ-ERP-SRV02` (`10.10.30.11`): Internal HTTP ERP Portal

---

## Repository Structure

- `01_Project_Scope/` - Business requirements and hardware BOM
- `02_Diagrams/` - Draw.io source file and exported logical topology PNG
- `03_Documentation/` - VLSM IP addressing plan, static IP assignments, and device inventory (Excel)
- `04_Packet_Tracer_Simulations/` - Cisco Packet Tracer lab file (`Apex_Apparel_v1.0.pkt`)
- `05_Device_Configurations/` - Running-config backups (`.txt`) for all routers and switches
- `06_Testing_and_Verification/` - Screenshots and test results (VLANs, trunks, routing, ping, HTTP, FTP)

---

## Verification Summary

- Verified `802.1Q` trunking and VLAN assignments across HQ and Branch switches.
- Confirmed end-to-end connectivity from Kandy Branch PCs to Colombo HQ servers via ICMP (`ping`).
- Tested internal **ERP Web Portal** access (`http://10.10.30.11`) and **FTP File Server** login (`10.10.30.10`).
- Full screenshots are available in [`06_Testing_and_Verification//Test_Result_and_Screenshorts.md`](06_Testing_and_Verification/Test_Result_and_Screenshorts.md).

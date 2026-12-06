# Final Project Part 1: Network Review Notes
 
**Source files:** `Final_Project_Part_1.pkt` (Packet Tracer 9.0.1) and `Final_Project_Subnet_Table.xlsx`
**Review date:** December 6, 2026
 
**Method:** The .pkt file was decoded and each device's running config, startup config, VLAN database, cabling and PC IP settings were read directly. Packet Tracer does not save live output, so the routes and ping results below are what the saved configuration produces. The commands in Section 7 confirm them in Packet Tracer.
 
---
 
## 1. Addressing Plan (from the Subnet Table)
 
**Address block:** `172.16.0.0/16`
 
### Main Campus
 
| VLAN ID | VLAN Name | Hosts Needed | Network | Subnet Mask | Usable Hosts | Default Gateway |
|---|---|---|---|---|---|---|
| 2 | clinic | 600 | 172.16.0.0/22 | 255.255.252.0 | 1022 | 172.16.0.1 |
| 3 | guest | 600 | 172.16.4.0/22 | 255.255.252.0 | 1022 | 172.16.4.1 |
| 4 | building | 400 | 172.16.8.0/23 | 255.255.254.0 | 510 | 172.16.8.1 |
| 5 | backbone | 150 | 172.16.10.0/24 | 255.255.255.0 | 254 | 172.16.10.1 |
| 6 | psych | 150 | 172.16.11.0/24 | 255.255.255.0 | 254 | 172.16.11.1 |
| 7 | counseling | 150 | 172.16.12.0/24 | 255.255.255.0 | 254 | 172.16.12.1 |
| 8 | prod | 150 | 172.16.13.0/24 | 255.255.255.0 | 254 | 172.16.13.1 |
| 9 | dev | 150 | 172.16.14.0/24 | 255.255.255.0 | 254 | 172.16.14.1 |
| 10 | health | 150 | 172.16.15.0/24 | 255.255.255.0 | 254 | 172.16.15.1 |
 
Main campus uses **172.16.0.0 – 172.16.15.255**, which summarizes to **172.16.0.0/20**. Each subnet is the smallest size that fits its host count (600 → /22, 400 → /23, 150 → /24).
 
### South Campus (planned, not yet built)
 
| VLAN ID | VLAN Name | Hosts Needed | Network | Subnet Mask | Default Gateway |
|---|---|---|---|---|---|
| 2 | clinic | 150 | 172.16.0.0/24 | 255.255.255.0 | 172.16.0.1 |
| 3 | guest | 150 | 172.16.1.0/24 | 255.255.255.0 | 172.16.1.1 |
| 4 | building | 150 | 172.16.2.0/24 | 255.255.255.0 | 172.16.2.1 |
 
### North Campus (planned, not yet built)
 
| VLAN ID | VLAN Name | Hosts Needed | Network | Subnet Mask | Default Gateway |
|---|---|---|---|---|---|
| 2 | clinic | 150 | 172.16.0.0/24 | 255.255.255.0 | 172.16.0.1 |
| 3 | guest | 150 | 172.16.1.0/24 | 255.255.255.0 | 172.16.1.1 |
| 4 | building | 150 | 172.16.2.0/24 | 255.255.255.0 | 172.16.2.1 |
 
---
 
## 2. Device Inventory
 
| Device | Model | Hostname in Config | Role | Config Saved |
|---|---|---|---|---|
| Main Border | Cisco 2911 | Main-Border | Edge router, router-on-a-stick for VLAN 5 | Yes |
| ISP | Cisco 2911 | *Router* (default) | Upstream provider | No (not configured) |
| Main Core | Catalyst 2960-24TT | Main-Core | Layer 2 core, trunks to distribution and border | Yes |
| Main West Distribution | Catalyst 3560-24PS | Main-West-Distribution | Layer 3, gateway for VLAN 7 | Yes |
| Main Central Distribution | Catalyst 3560-24PS | Main-Central-Distribution | Layer 3, gateway for VLANs 2, 3, 4, 8, 9, 10 | Yes |
| Main East Distribution | Catalyst 3560-24PS | Main-East-Distribution | Layer 3, gateway for VLAN 6 | Yes |
| Main West Edge | Catalyst 2960-24TT | Main-West-Edge | Access switch | Yes |
| Main Central Edge | Catalyst 2960-24TT | Main-Central-Edge | Access switch | Yes |
| Main Data Center Edge | Catalyst 2960-24TT | Main-Data-Center-Edge | Access switch | Yes |
| Main East Edge | Catalyst 2960-24TT | Main-East-Edge | Access switch | Yes |
| 14 × PC-PT | PC | — | End hosts (static IP) | n/a |
 
### Cabling
 
| From | Port | To | Port | Mode |
|---|---|---|---|---|
| Main Border | Gi0/1 | Main Core | Gi0/1 | Trunk (VLAN 5) / subinterface Gi0/1.5 |
| Main Core | Fa0/2 | West Distribution | Fa0/1 | Trunk 2–5 |
| Main Core | Fa0/3 | Central Distribution | Fa0/1 | Trunk 2–5 |
| Main Core | Fa0/4 | East Distribution | Fa0/1 | Trunk 2–5 |
| West Distribution | Fa0/2 | West Edge | Fa0/2 | Trunk 2–4, 7 |
| Central Distribution | Fa0/2 | Central Edge | Fa0/2 | Trunk 2–4 |
| Central Distribution | Fa0/3 | Data Center Edge | Fa0/2 | Trunk 8–10 |
| East Distribution | Fa0/2 | East Edge | Fa0/2 | Trunk 2–4, 6 on distribution side; **edge side not configured** |
| Main Border | Gi0/0 | — | — | **Not cabled, shut down** |
| ISP | — | — | — | **Not cabled** |
 
---
 
## 3. Plan vs. Configuration Check (Main Campus)
 
Every Main campus row in the subnet table matches the Packet Tracer configuration.
 
| VLAN | Planned Gateway | Configured On | Configured IP | Match |
|---|---|---|---|---|
| 2 clinic | 172.16.0.1/22 | Central Distribution, Vlan2 | 172.16.0.1 255.255.252.0 | Yes |
| 3 guest | 172.16.4.1/22 | Central Distribution, Vlan3 | 172.16.4.1 255.255.252.0 | Yes |
| 4 building | 172.16.8.1/23 | Central Distribution, Vlan4 | 172.16.8.1 255.255.254.0 | Yes |
| 5 backbone | 172.16.10.1/24 | Main-Border, Gi0/1.5 | 172.16.10.1 255.255.255.0 | Yes |
| 6 psych | 172.16.11.1/24 | East Distribution, Vlan6 | 172.16.11.1 255.255.255.0 | Yes |
| 7 counseling | 172.16.12.1/24 | West Distribution, Vlan7 | 172.16.12.1 255.255.255.0 | Yes |
| 8 prod | 172.16.13.1/24 | Central Distribution, Vlan8 | 172.16.13.1 255.255.255.0 | Yes |
| 9 dev | 172.16.14.1/24 | Central Distribution, Vlan9 | 172.16.14.1 255.255.255.0 | Yes |
| 10 health | 172.16.15.1/24 | Central Distribution, Vlan10 | 172.16.15.1 255.255.255.0 | Yes |
 
**Other backbone (VLAN 5) addresses:** West Distribution .5, Central Distribution .10, East Distribution .15.
 
### PC Assignments
 
| PC | Switch / Port | VLAN | IP / Mask | Gateway | Correct |
|---|---|---|---|---|---|
| Counseling West | West Edge Fa0/3 | 7 | 172.16.12.10 /24 | 172.16.12.1 | Yes |
| Clinic West | West Edge Fa0/4 | 2 | 172.16.0.10 /22 | 172.16.0.1 | Yes |
| Guest West | West Edge Fa0/5 | 3 | 172.16.4.10 /22 | 172.16.4.1 | Yes |
| Building West | West Edge Fa0/6 | 4 | 172.16.8.10 /23 | 172.16.8.1 | Yes |
| Clinic Central | Central Edge Fa0/3 | 2 | 172.16.0.20 /22 | 172.16.0.1 | Yes |
| Building Central | Central Edge Fa0/4 | 4 | 172.16.8.20 /23 | 172.16.8.1 | Yes |
| Guest Central | Central Edge Fa0/5 | 3 | 172.16.4.20 /22 | 172.16.4.1 | Yes |
| Production Central | Data Center Edge Fa0/3 | 8 | 172.16.13.20 /24 | 172.16.13.1 | Yes |
| Health Central | Data Center Edge Fa0/4 | 10 | 172.16.15.20 /24 | 172.16.15.1 | Yes |
| Dev Central | Data Center Edge Fa0/5 | 9 | 172.16.14.20 /24 | 172.16.14.1 | Yes |
| Psych East | East Edge Fa0/3 | 6 | 172.16.11.30 /24 | 172.16.11.1 | Yes |
| Guest East | East Edge Fa0/4 | 3 | 172.16.4.30 /22 | 172.16.4.1 | Yes |
| Bulding East *(typo in name)* | East Edge Fa0/5 | 4 | 172.16.8.30 /23 | 172.16.8.1 | Yes |
| Clinic East | East Edge Fa0/6 | 2 | 172.16.0.30 /22 | 172.16.0.1 | Yes |
 
PC numbering follows a pattern: West hosts use .10, Central .20 and East .30.
 
---
 
## 4. What's Working
 
### VLANs and Trunks
- Every switch has the same VLAN IDs and names (clinic, guest, building, Backbone, psych, counseling, prod, dev, health).
- Allowed-VLAN lists match on both ends of every trunk except East Edge (see Section 5).
- VLANs 2–4 travel at Layer 2 from the West and East edges, through their distribution switches and the core, to Central Distribution, where their gateways are. Every switch along that path has VLANs 2–4 in its database and allows them on the trunk.
- The topology is a tree with no redundant links, so spanning tree will not block any port.
 
### Router-on-a-Stick
- Main-Border Gi0/1 is up. Subinterface Gi0/1.5 uses `encapsulation dot1Q 5` with address 172.16.10.1/24.
- Main Core Gi0/1 is a trunk that allows only VLAN 5.
 
### OSPF
- Process 1, all networks in **area 0**, with **MD5 authentication** (`area 0 authentication message-digest`) on all four Layer 3 devices.
- `ip ospf message-digest-key 1 md5 AidanOSPF` is on every OSPF interface, so the keys match and neighbors can form.
- Expected neighbors on VLAN 5: each device sees the other three.
- Expected DR/BDR, based on the highest interface IP becoming the router ID:
 
| Device | Expected Router ID | Expected Role on VLAN 5 |
|---|---|---|
| Main Central Distribution | 172.16.15.1 | DR |
| Main West Distribution | 172.16.12.1 | BDR |
| Main East Distribution | 172.16.11.1 | DROTHER |
| Main Border | 172.16.10.1 | DROTHER |
 
### Expected Routing Tables
 
**Main-Border** (`show ip route`):
```
Gateway of last resort is not set
 
     172.16.0.0/16 is variably subnetted
O       172.16.0.0/22   via 172.16.10.10, GigabitEthernet0/1.5   (clinic)
O       172.16.4.0/22   via 172.16.10.10, GigabitEthernet0/1.5   (guest)
O       172.16.8.0/23   via 172.16.10.10, GigabitEthernet0/1.5   (building)
C       172.16.10.0/24  is directly connected, GigabitEthernet0/1.5
L       172.16.10.1/32  is directly connected, GigabitEthernet0/1.5
O       172.16.11.0/24  via 172.16.10.15, GigabitEthernet0/1.5   (psych)
O       172.16.12.0/24  via 172.16.10.5,  GigabitEthernet0/1.5   (counseling)
O       172.16.13.0/24  via 172.16.10.10, GigabitEthernet0/1.5   (prod)
O       172.16.14.0/24  via 172.16.10.10, GigabitEthernet0/1.5   (dev)
O       172.16.15.0/24  via 172.16.10.10, GigabitEthernet0/1.5   (health)
```
 
**Distribution switches:**
 
| Subnet | West Dist | Central Dist | East Dist |
|---|---|---|---|
| 172.16.0.0/22 clinic | O via .10 | C Vlan2 | O via .10 |
| 172.16.4.0/22 guest | O via .10 | C Vlan3 | O via .10 |
| 172.16.8.0/23 building | O via .10 | C Vlan4 | O via .10 |
| 172.16.10.0/24 backbone | C Vlan5 | C Vlan5 | C Vlan5 |
| 172.16.11.0/24 psych | O via .15 | O via .15 | C Vlan6 |
| 172.16.12.0/24 counseling | C Vlan7 | O via .5 | O via .5 |
| 172.16.13–15.0/24 prod/dev/health | O via .10 | C Vlan8–10 | O via .10 |
| Default route | none | none | none |
 
### Expected Ping Results
 
| Test | Expected |
|---|---|
| Any PC → its own default gateway | Success |
| PC → PC in the same VLAN across buildings (for example Clinic West → Clinic East) | Success (Layer 2 through the core) |
| PC → PC in a different VLAN (for example Clinic West → Psych East, Guest East → Health Central) | Success (routed by OSPF) |
| Any Layer 3 device → 172.16.10.1 / .5 / .10 / .15 | Success |
| Any PC → Main-Border 172.16.10.1 | Success |
| Anything → an address outside 172.16.0.0 (ISP / internet) | Fails (no default route, no ISP link) |
 
### Saved Configurations
`copy running-config startup-config` was run on Main-Border, Main-Core, all three distribution switches and all four edge switches. The only differences between running and startup configs are the order of the SVI `mac-address` lines, which doesn't matter.
 
---
 
## 5. What's Not Working or Not Finished
 
| # | Issue | Impact | Fix |
|---|---|---|---|
| 1 | **ISP router not configured.** Hostname is still `Router`, every interface is shut down with no IP address, and the config was never saved. | No upstream connection | Set the hostname, IP the link to Main-Border, `no shutdown`, `copy run start` |
| 2 | **No cable between Main-Border and ISP.** Main-Border Gi0/0 is shut down with no IP. | No outside connectivity | Cable Gi0/0 to ISP, add a /30 link address, `no shutdown` |
| 3 | **No default route anywhere.** No static default on Border and no `default-information originate`. | "Gateway of last resort is not set" on every router; pings to outside addresses fail | `ip route 0.0.0.0 0.0.0.0 <ISP-IP>` on Border, then `default-information originate` under `router ospf 1` |
| 4 | **No NAT** on Main-Border | Private 172.16.x.x can't reach outside networks (if the project requires it) | `ip nat inside` on Gi0/1.5, `ip nat outside` on Gi0/0, ACL plus `ip nat inside source list … overload` |
| 5 | **East Edge Fa0/2 not set as a trunk.** It only trunks because DTP negotiates with the distribution side, and it allows all VLANs from the edge side. | Works for now, but fragile and inconsistent with the other edges | `interface fa0/2` → `switchport mode trunk` → `switchport trunk allowed vlan 2-4,6` |
| 6 | **No device hardening.** VTY has `login` with no password (Telnet is refused), and there's no enable secret, console password, SSH, banner or `service password-encryption`. The OSPF key appears in plain text. | Security and grading points | `enable secret`, `line con 0` / `line vty 0 4` passwords or `login local`, SSH, `banner motd`, `service password-encryption` |
| 7 | **Unused switch ports are active and sitting in VLAN 1** | Security | `interface range` → `shutdown`, move them to an unused VLAN |
| 8 | **No guest isolation.** No ACLs, so Guest (VLAN 3) can reach Clinic, Health, Prod and the other VLANs. | Security (may belong to a later part of the project) | ACL on Vlan3 in Central Distribution |
 
---
 
## 6. Cleanup and Design Notes
 
- **Single gateway for VLANs 2, 3 and 4.** Clinic, guest and building span West, Central and East, but their only gateway is on Central Distribution. If Central fails, those PCs in West and East lose their gateway. Note this in the write-up if it's intentional; HSRP would provide redundancy.
- **`ip default-gateway 172.16.10.1` on the distribution switches does nothing.** It's ignored while `ip routing` is enabled. Remove it, or replace it with a default route learned through OSPF.
- **OSPF `network` lines that match no interface.** West and East Distribution have lines for 172.16.0.0/22, 172.16.4.0/22 and 172.16.8.0/23, but neither switch has an interface in those subnets. They're harmless but misleading.
- **Leftover trunk line on an access port.** West Edge Fa0/3 is an access port but still has `switchport trunk allowed vlan 2-4,7`.
- **Passive interfaces.** Add `passive-interface` for the PC-facing VLAN interfaces (Vlan2–4 and 6–10) so OSPF hellos aren't sent toward the PCs.
- **Native VLAN** is still VLAN 1 on all trunks. Consider moving it to an unused VLAN.
- **Uplink speed.** Main Core is a 2960 connected to the distribution switches over FastEthernet (100 Mbps) instead of Gigabit.
- **Typo:** the PC "Bulding East" should be "Building East".
 
---
 
## 7. Verification Commands
 
**On the Layer 3 devices** (Main-Border, West, Central and East Distribution):
```
show ip ospf neighbor            ! expect 3 neighbors (FULL with DR/BDR, 2WAY between DROTHERs)
show ip route                    ! compare with Section 4
show ip ospf interface brief     ! confirm the OSPF interfaces and area 0
show ip interface brief          ! SVIs and subinterface up/up
```
 
**On the switches:**
```
show interfaces trunk            ! check Main-East-Edge Fa0/2 especially
show vlan brief                  ! confirm the access port assignments
```
 
**From the PCs (Command Prompt):**
```
ping 172.16.0.1                  ! own gateway (change for each VLAN)
ping 172.16.11.30                ! Clinic West → Psych East (inter-VLAN)
ping 172.16.15.20                ! Guest East → Health Central
tracert 172.16.12.10             ! from an East PC → shows the path through Central/West Distribution
```
 

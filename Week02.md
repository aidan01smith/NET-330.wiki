# Lab 2-1: Subnet Design and VLAN Configuration
 
---
 
| Prompt | Mode | How you get there |
|---|---|---|
| `Switch>` | User EXEC | Default on login. A few `show` commands and `ping`. |
| `Switch#` | Privileged EXEC | `enable` — all show commands, save, reload. Still can't change config. |
| `Switch(config)#` | Global config | `configure terminal` — changes affecting the whole switch. |
| `Switch(config-vlan)#` | VLAN config | `vlan 100` |
| `Switch(config-if)#` | Interface config | `interface fa0/1` |
| `Switch(config-if-range)#` | Interface range config | `interface range fa0/4-12` |
| `Switch(config-line)#` | Line config | `line console 0` |
 

 
- `exit` — up exactly one level
- `end` or `Ctrl+Z` — straight back to privileged EXEC from anywhere in config
- `disable` — privileged EXEC back down to user EXEC
**The `do` shortcut.** Show commands only run from privileged EXEC, so checking your work normally means leaving config mode and climbing back in. Prefixing with `do` runs it without moving:
 
```
Switch(config-if-range)# do show vlan brief
```
 
---
 
## Addressing design
 
| VLAN | Name | Hosts | Network | Netmask | Router |
|---|---|---|---|---|---|
| 1 | Management | 250 | 10.9.14.0/24 | 255.255.255.0 | 10.9.14.1 |
| 100 | FacStaff | 200 | 10.9.15.0/24 | 255.255.255.0 | 10.9.15.1 |
| 110 | Student | 450 | 10.9.12.0/23 | 255.255.254.0 | 10.9.12.1 |
| 130 | StuLab1 | 35 | 10.9.16.128/26 | 255.255.255.192 | 10.9.16.129 |
| 140 | StuLab2 | 65 | 10.9.16.0/25 | 255.255.255.128 | 10.9.16.1 |
| 200 | StuWireless | 1024 | 10.9.0.0/21 | 255.255.248.0 | 10.9.0.1 |
| 210 | FSWireless | 650 | 10.9.8.0/22 | 255.255.252.0 | 10.9.8.1 |
 
 
---
 
## Creating VLANs
 
A VLAN must exist in the switch's database before ports can be assigned to it.
 
```
Switch> enable
Switch# configure terminal
Switch(config)# vlan 100
Switch(config-vlan)# name FacStaff
Switch(config-vlan)# exit
Switch(config)# vlan 110
Switch(config-vlan)# name Student
Switch(config-vlan)# end
Switch# show vlan brief
```
 
---
 
## Access and trunk ports
 
Every switch port is one or the other. An access port carries a single VLAN and connects to an end device, which has no idea VLANs exist. A trunk port carries many VLANs between switches, tagging each frame with its VLAN ID.
 
### Access ports
 
```
Switch(config)# interface range fastEthernet 0/4-12
Switch(config-if-range)# switchport mode access
Switch(config-if-range)# switchport access vlan 100
```
 
`switchport mode access` pins the port so it can never negotiate itself into a trunk. `switchport access vlan` says which VLAN it belongs to. Two separate jobs.
 
### Trunk ports
 
```
Switch(config)# interface fastEthernet 0/1
Switch(config-if)# switchport trunk encapsulation dot1q     ! multilayer switches only
Switch(config-if)# switchport mode trunk
Switch(config-if)# switchport trunk allowed vlan 100,110,130,140
```
 
`switchport trunk allowed vlan` **replaces** the list every time it runs. Running it twice leaves only the second set. Use `switchport trunk allowed vlan add 140` to append.

 
---
 
## Configuring interfaces in ranges
 
Nine FacStaff ports, eight Student, four lab, across four switches. One at a time would be roughly 80 trips into interface mode.
 
```
Switch(config)# interface range fastEthernet 0/4-12      
Switch(config-if-range)# switchport mode access
Switch(config-if-range)# switchport access vlan 100
Switch(config-if-range)# exit
 
Switch(config)# interface range fastEthernet 0/13-20    
Switch(config-if-range)# switchport mode access
Switch(config-if-range)# switchport access vlan 110
```
 
 
```
Switch(config)# interface range fa0/4-12, fa0/21-24
```
 
---
 
## Routing between VLANs
 
The core switches are multilayer, so they route without a separate router. East-Core is the gateway for everything.
 
```
East-Core(config)# ip routing
East-Core(config)# interface vlan 100
East-Core(config-if)# ip address 10.9.15.1 255.255.255.0
East-Core(config-if)# no shutdown
East-Core(config-if)# exit
East-Core(config)# interface vlan 110
East-Core(config-if)# ip address 10.9.12.1 255.255.254.0
East-Core(config-if)# no shutdown
```
 
---
 
```
Switch# copy running-config startup-config
```
 
---
 
## Command reference
 
| Command | What it does |
|---|---|
| `enable` | User EXEC to privileged EXEC |
| `configure terminal` | Privileged EXEC to global config |
| `exit` / `end` | Up one level / straight back to privileged EXEC |
| `do <command>` | Run a show command without leaving config mode |
| `vlan 100` | Create or edit a VLAN in the database |
| `name FacStaff` | Label the VLAN you're in |
| `interface range fa0/4-12` | Configure many ports at once |
| `switchport mode access` | Pin a port as an access port |
| `switchport access vlan 100` | Put the port in a VLAN |
| `switchport trunk encapsulation dot1q` | Set tagging protocol (multilayer only) |
| `switchport mode trunk` | Pin a port as a trunk |
| `switchport trunk allowed vlan ...` | Limit which VLANs cross (replaces the list) |
| `ip routing` | Enable routing on a multilayer switch |
| `interface vlan 100` | Enter the VLAN's virtual interface |
| `ip address <addr> <mask>` | Set the gateway address for that VLAN |
| `no shutdown` | Bring the interface up |
| `show vlan brief` | VLANs that exist and their ports |
| `show interfaces trunk` | Trunks that formed and VLANs allowed |
| `show ip interface brief` | Every interface's address and state |
| `copy running-config startup-config` | Save config so it survives a reload |
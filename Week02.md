# Lab 2-1: Subnet Design and VLAN Configuration
 
**NET-330, Module 2 — Tech Journal**
Assigned network: `10.9.0.0/16` | 7 VLANs | 4 switches
 
This lab went from a paper subnet design to a working switched network with inter-VLAN routing. The addressing math was the easy half. The half that cost me time was IOS itself: knowing which configuration mode I was in, and why a command that's valid one level down gets rejected one level up.
 
---
 
## Knowing which mode you're in
 
Nothing on a Cisco switch tells you where you are except the prompt. The hostname never changes; everything in the parentheses after it does, and that suffix is the only indicator of what commands will be accepted.
 
| Prompt | Mode | How you get there |
|---|---|---|
| `Switch>` | User EXEC | Default on login. A few `show` commands and `ping`. |
| `Switch#` | Privileged EXEC | `enable` — all show commands, save, reload. Still can't change config. |
| `Switch(config)#` | Global config | `configure terminal` — changes affecting the whole switch. |
| `Switch(config-vlan)#` | VLAN config | `vlan 100` |
| `Switch(config-if)#` | Interface config | `interface fa0/1` |
| `Switch(config-if-range)#` | Interface range config | `interface range fa0/4-12` |
| `Switch(config-line)#` | Line config | `line console 0` |
 
Climbing back out:
 
- `exit` — up exactly one level
- `end` or `Ctrl+Z` — straight back to privileged EXEC from anywhere in config
- `disable` — privileged EXEC back down to user EXEC
**The `do` shortcut.** Show commands only run from privileged EXEC, so checking your work normally means leaving config mode and climbing back in. Prefixing with `do` runs it without moving:
 
```
Switch(config-if-range)# do show vlan brief
```
 
**Reading errors.** If IOS answers with `% Invalid input detected` and a caret pointing at the start of your command, it usually isn't a typo — it means that command doesn't exist at the level you're standing on. Check the prompt before you check the spelling.
 
---
 
## Addressing design
 
Seven VLANs out of `10.9.0.0/16`. For each, take the host count, find the smallest prefix where 2^n − 2 covers it, then allocate largest block first starting at 10.9.0.0 so every subnet lands on a legal boundary with no wasted gaps. Router address is the first usable address in each subnet.
 
| VLAN | Name | Hosts | Network | Netmask | Router |
|---|---|---|---|---|---|
| 1 | Management | 250 | 10.9.14.0/24 | 255.255.255.0 | 10.9.14.1 |
| 100 | FacStaff | 200 | 10.9.15.0/24 | 255.255.255.0 | 10.9.15.1 |
| 110 | Student | 450 | 10.9.12.0/23 | 255.255.254.0 | 10.9.12.1 |
| 130 | StuLab1 | 35 | 10.9.16.128/26 | 255.255.255.192 | 10.9.16.129 |
| 140 | StuLab2 | 65 | 10.9.16.0/25 | 255.255.255.128 | 10.9.16.1 |
| 200 | StuWireless | 1024 | 10.9.0.0/21 | 255.255.248.0 | 10.9.0.1 |
| 210 | FSWireless | 650 | 10.9.8.0/22 | 255.255.252.0 | 10.9.8.1 |
 
Two rows need a larger block than they appear to, both from forgetting the two reserved addresses:
 
- **StuWireless (1024)** does not fit a /22 — a /22 holds 1024 addresses but only 1022 usable. It needs a /21.
- **StuLab2 (65)** does not fit a /26, which gives 62 usable. It needs a /25.
Allocation order matters too. A /21 can only begin on a multiple of 8 in the third octet, so StuWireless had to take 10.9.0.0 before anything smaller was placed. Handing out /24s first would have left no aligned space for it. Everything used ends at 10.9.16.191.
 
---
 
## Creating VLANs
 
A VLAN must exist in the switch's database before ports can be assigned to it. Two commands, and the second is only a label for humans.
 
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
 
Typing `vlan 100` when it already exists just moves you into it to edit — no error, nothing wiped. To remove one: `no vlan 100` from global config.
 
Per the lab: VLANs 100 and 110 on every switch, 130 only on East-Edge-02, 140 only on West-Edge-02. Core switches need all four to carry them across trunks. VLAN 1 already exists and can't be deleted.
 
> **Gotcha:** Packet Tracer will let `switchport access vlan 130` succeed on a switch with no VLAN 130 defined. The port looks configured and the link light is green, but traffic goes nowhere. If the VLAN isn't listed in `show vlan brief`, nothing assigned to it works.
 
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
 
> **Gotcha:** On the 3560 core switches, `switchport mode trunk` is rejected until encapsulation is set, because they support more than one trunking protocol and won't guess. The 2960 edge switches only speak 802.1Q, so the command doesn't exist there and throws an invalid-input error. Same goal, different command list, depending on hardware.
 
`switchport trunk allowed vlan` **replaces** the list every time it runs. Running it twice leaves only the second set. Use `switchport trunk allowed vlan add 140` to append.
 
Cabling: switch-to-switch is cross-over (edge-to-core and the Gi0/1 link between cores). Straight-through for switch-to-PC. `show interfaces trunk` lists every working trunk and its allowed VLANs — empty output means the trunk never formed.
 
---
 
## Configuring interfaces in ranges
 
Nine FacStaff ports, eight Student, four lab, across four switches. One at a time would be roughly 80 trips into interface mode.
 
```
Switch(config)# interface range fastEthernet 0/4-12      ! nine ports, VLAN 100
Switch(config-if-range)# switchport mode access
Switch(config-if-range)# switchport access vlan 100
Switch(config-if-range)# exit
 
Switch(config)# interface range fastEthernet 0/13-20     ! eight ports, VLAN 110
Switch(config-if-range)# switchport mode access
Switch(config-if-range)# switchport access vlan 110
```
 
Non-contiguous ports can be stitched together with commas:
 
```
Switch(config)# interface range fa0/4-12, fa0/21-24
```
 
Packet Tracer accepts both `fa0/4-12` and `fa0/4 - 12`. It's stricter about the comma form, which wants a space after the comma. If a range is rejected, adding spaces around the separators usually fixes it.
 
The prompt reads `(config-if-range)` rather than `(config-if)` — a useful reminder that anything typed next lands on every port in the set, including a mistake.
 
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
 
`interface vlan 100` puts you in `(config-if)` — the same prompt as a physical port, even though no physical port is involved. The mask must come from the design table, not a reflexive 255.255.255.0: VLAN 110 is a /23, so it takes 255.255.254.0. A wrong mask here breaks routing in ways that look like a cabling problem.
 
Only East-Core gets these addresses. West-Core keeps the same VLAN database and trunks but no SVIs; its devices reach the gateway across the Gi0/1 trunk. Two switches holding the same gateway address would be an address conflict, not redundancy.
 
> **Gotcha:** An SVI stays down/down until the VLAN exists in the database **and** at least one active port is in it — an access port with a live device, or a trunk carrying that VLAN. My VLAN 130 interface sat down/down and I went looking for a typo in the IP. The real cause was that no Lab1 PC was plugged in yet. `show ip interface brief` shows the state of every SVI in one screen.
 
---
 
## Verification, in order
 
Each stage has a result that should **fail** as well as one that should succeed. The failures confirm the VLANs are actually isolating traffic.
 
| Stage | Should work | Should still fail |
|---|---|---|
| After access ports | Same VLAN, same switch | Different VLAN; different switch |
| After trunking to core | Same VLAN, different switches | Different VLANs |
| After `ip routing` + SVIs | Different VLANs within East | West to East |
| After East-West trunk (Gi0/1) | Everything | — |
 
When a stage misbehaved, this order found it nearly every time:
 
1. `show vlan brief` — does the VLAN exist, and which ports are in it
2. `show interfaces trunk` — did the trunk form, does it carry the VLAN
3. `show ip interface brief` — SVI state
4. The PC's own IP, mask, and gateway
More of my failures were a wrong gateway typed into a PC than anything wrong on a switch.
 
Last step every time, since config changes live only in RAM:
 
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
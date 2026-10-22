> wow this one was a doozie :) so much so that it took me 4 weeks to do this whoops

# Tech Journal – Week 4
---

## VLAN / Addressing Plan

| VLAN Name | VLAN # | Network | Default Gateway |
|---|---|---|---|
| West Clinic | 100 | 192.168.10.0/24 | 192.168.10.1 |
| West Admin | 110 | 192.168.11.0/24 | 192.168.11.1 |
| Central Clinic | 200 | 192.168.20.0/24 | 192.168.20.1 |
| Central Admin | 210 | 192.168.21.0/24 | 192.168.21.1 |
| East Clinic | 300 | 192.168.30.0/24 | 192.168.30.1 |
| East Admin | 310 | 192.168.31.0/24 | 192.168.31.1 |
| Backbone (future) | 50 | 192.168.50.0/24 | — |

## Cabling (same pattern in each hospital)

| From | Port | To | Port |
|---|---|---|---|
| MLS | Gi1/0/1 | North-Wing switch | Gi0/1 |
| MLS | Gi1/0/2 | South-Wing switch | Gi0/1 |
| North-Wing switch | Fa0/1 | Clinic PC | — |
| South-Wing switch | Fa0/13 | Admin PC | — |

Edge switch port layout: Fa0/1–12 = Clinic VLAN, Fa0/13–24 = Admin VLAN.

---

## New Cisco Commands Learned

| Command | Purpose |
|---|---|
| `enable` | Enter privileged EXEC mode |
| `configure terminal` / `conf t` | Enter global configuration mode |
| `hostname <name>` | Set the device name |
| `ip routing` | Turn on Layer 3 routing on an MLS |
| `vlan <id>` | Create a VLAN |
| `name <name>` | Name a VLAN (inside VLAN config) |
| `interface vlan <id>` | Create/enter a VLAN interface (SVI) |
| `ip address <ip> <mask>` | Assign an IP address to an interface |
| `no shutdown` | Enable an interface |
| `interface range <type> x - y` | Configure several interfaces at once |
| `switchport mode access` | Make a port an access port |
| `switchport access vlan <id>` | Assign an access port to a VLAN |
| `switchport mode trunk` | Make a port a trunk port |
| `switchport trunk encapsulation dot1q` | Set trunk tagging to 802.1Q (only on switches that support ISL too) |
| `ip route <net> <mask> <next-hop>` | Add a static route |
| `copy running-config startup-config` / `copy run start` | Save the configuration |
| `show run` / `do show run` | Show the running config (`do` runs it from config mode) |
| `show vlan brief` | List VLANs and their assigned ports |
| `show interfaces trunk` | Show trunk ports, encapsulation, and allowed VLANs |
| `show ip interface brief` | Show interface IPs and up/down status |
| `show ip route` | Show the routing table |
| `no <command>` | Remove a configuration line |
| `?` | List valid commands/options at the current prompt |

---

## Device Configurations

> Packet Tracer setup: the 3650 needs an **AC-POWER-SUPPLY** dragged into its slot on the Physical tab before it will boot.

### Hospital West

**West-MLS**
```
enable
configure terminal
hostname West-MLS
ip routing

vlan 100
 name West-Clinic
vlan 110
 name West-Admin
vlan 50
 name Backbone
exit

interface vlan 100
 ip address 192.168.10.1 255.255.255.0
 no shutdown
interface vlan 110
 ip address 192.168.11.1 255.255.255.0
 no shutdown
exit

interface gigabitEthernet 1/0/1
 switchport mode trunk
 no shutdown
exit
interface gigabitEthernet 1/0/2
 switchport mode trunk
 no shutdown
exit

end
copy running-config startup-config
```

**North-West-Wing-SW / South-West-Wing-SW** (identical except hostname)
```
enable
configure terminal
hostname North-West-Wing-SW
! South switch: hostname South-West-Wing-SW

vlan 100
 name West-Clinic
vlan 110
 name West-Admin
exit

interface range fastEthernet 0/1 - 12
 switchport mode access
 switchport access vlan 100
interface range fastEthernet 0/13 - 24
 switchport mode access
 switchport access vlan 110
exit

interface gigabitEthernet 0/1
 switchport mode trunk
exit

end
copy running-config startup-config
```

### Hospital Central

**Central-MLS**
```
enable
configure terminal
hostname Central-MLS
ip routing

vlan 200
 name Central-Clinic
vlan 210
 name Central-Admin
vlan 50
 name Backbone
exit

interface vlan 200
 ip address 192.168.20.1 255.255.255.0
 no shutdown
interface vlan 210
 ip address 192.168.21.1 255.255.255.0
 no shutdown
exit

interface gigabitEthernet 1/0/1
 switchport mode trunk
 no shutdown
exit
interface gigabitEthernet 1/0/2
 switchport mode trunk
 no shutdown
exit

end
copy running-config startup-config
```

**North-Central-Wing-SW / South-Central-Wing-SW** (identical except hostname)
```
enable
configure terminal
hostname North-Central-Wing-SW
! South switch: hostname South-Central-Wing-SW

vlan 200
 name Central-Clinic
vlan 210
 name Central-Admin
exit

interface range fastEthernet 0/1 - 12
 switchport mode access
 switchport access vlan 200
interface range fastEthernet 0/13 - 24
 switchport mode access
 switchport access vlan 210
exit

interface gigabitEthernet 0/1
 switchport mode trunk
exit

end
copy running-config startup-config
```

### Hospital East

**East-MLS**
```
enable
configure terminal
hostname East-MLS
ip routing

vlan 300
 name East-Clinic
vlan 310
 name East-Admin
vlan 50
 name Backbone
exit

interface vlan 300
 ip address 192.168.30.1 255.255.255.0
 no shutdown
interface vlan 310
 ip address 192.168.31.1 255.255.255.0
 no shutdown
exit

interface gigabitEthernet 1/0/1
 switchport mode trunk
 no shutdown
exit
interface gigabitEthernet 1/0/2
 switchport mode trunk
 no shutdown
exit

end
copy running-config startup-config
```

**North-East-Wing-SW / South-East-Wing-SW** (identical except hostname)
```
enable
configure terminal
hostname North-East-Wing-SW
! South switch: hostname South-East-Wing-SW

vlan 300
 name East-Clinic
vlan 310
 name East-Admin
exit

interface range fastEthernet 0/1 - 12
 switchport mode access
 switchport access vlan 300
interface range fastEthernet 0/13 - 24
 switchport mode access
 switchport access vlan 310
exit

interface gigabitEthernet 0/1
 switchport mode trunk
exit

end
copy running-config startup-config
```

---

## PC Configuration (Desktop → IP Configuration)

| PC | Plugged Into | IP | Mask | Gateway |
|---|---|---|---|---|
| West-Clinic | North-West-Wing Fa0/1 | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 |
| West-Admin | South-West-Wing Fa0/13 | 192.168.11.10 | 255.255.255.0 | 192.168.11.1 |
| Central-Clinic | North-Central-Wing Fa0/1 | 192.168.20.10 | 255.255.255.0 | 192.168.20.1 |
| Central-Admin | South-Central-Wing Fa0/13 | 192.168.21.10 | 255.255.255.0 | 192.168.21.1 |
| East-Clinic | North-East-Wing Fa0/1 | 192.168.30.10 | 255.255.255.0 | 192.168.30.1 |
| East-Admin | South-East-Wing Fa0/13 | 192.168.31.10 | 255.255.255.0 | 192.168.31.1 |

---

## Backbone Link Between Hospitals (VLAN 50)

The three hospitals aren't connected in the base topology, so West can't reach East until a backbone is added.

Cabling: West-MLS Gi1/0/24 ↔ Central-MLS Gi1/0/23, and Central-MLS Gi1/0/24 ↔ East-MLS Gi1/0/24.

**West-MLS**
```
configure terminal
interface gigabitEthernet 1/0/24
 switchport mode access
 switchport access vlan 50
interface vlan 50
 ip address 192.168.50.1 255.255.255.0
 no shutdown
exit
ip route 192.168.20.0 255.255.255.0 192.168.50.2
ip route 192.168.21.0 255.255.255.0 192.168.50.2
ip route 192.168.30.0 255.255.255.0 192.168.50.3
ip route 192.168.31.0 255.255.255.0 192.168.50.3
end
copy running-config startup-config
```

**Central-MLS**
```
configure terminal
interface gigabitEthernet 1/0/23
 switchport mode access
 switchport access vlan 50
interface gigabitEthernet 1/0/24
 switchport mode access
 switchport access vlan 50
interface vlan 50
 ip address 192.168.50.2 255.255.255.0
 no shutdown
exit
ip route 192.168.10.0 255.255.255.0 192.168.50.1
ip route 192.168.11.0 255.255.255.0 192.168.50.1
ip route 192.168.30.0 255.255.255.0 192.168.50.3
ip route 192.168.31.0 255.255.255.0 192.168.50.3
end
copy running-config startup-config
```

**East-MLS**
```
configure terminal
interface gigabitEthernet 1/0/24
 switchport mode access
 switchport access vlan 50
interface vlan 50
 ip address 192.168.50.3 255.255.255.0
 no shutdown
exit
ip route 192.168.10.0 255.255.255.0 192.168.50.1
ip route 192.168.11.0 255.255.255.0 192.168.50.1
ip route 192.168.20.0 255.255.255.0 192.168.50.2
ip route 192.168.21.0 255.255.255.0 192.168.50.2
end
copy running-config startup-config
```

---

## Testing

From the West-Clinic PC Command Prompt:
```
ping 192.168.11.10    ! West-Admin (same hospital, inter-VLAN)
ping 192.168.31.10    ! East-Admin (deliverable – needs the backbone)
```
The first one or two pings can time out while ARP resolves; run the ping again.

Verification commands on the switches:
```
show vlan brief
show interfaces trunk
show ip interface brief
show ip route
```

---

## Troubleshooting / Issues Encountered

**1. `switchport trunk encapsulation dot1 q` – Invalid input**
- Cause: there's no space in the keyword.
- Fix: the keyword is `dot1q` (the number one, not a lowercase L).

**2. "Interface range command failed … Aborting"**
- Cause: Packet Tracer's 3650 wouldn't apply the encapsulation command through `interface range`.
- Fix: configure each trunk port individually (`interface gigabitEthernet 1/0/1`, then `1/0/2`).

> I love packet tracer!

# Technical Journal: Enterprise Network Lab

## 1. What I built

I designed and built a small enterprise network for a community healthcare facility in Packet Tracer. The design followed a simplified hierarchical model with four layers:

- **Border/Distribution Layer:** the Hospital Router (3560 Multilayer Switch)
- **Core Layer:** North-Core, South-Core, and Data-Center-Core (2960 switches)
- **Edge Layer:** North Wing, South Wing, and Counseling Center (2960 switches)
- **Services Layer:** DHCP and DNS servers in the Data Center

The lab pulled VLAN design, subnetting, trunking, inter-VLAN routing, DHCP, DNS, and client testing into one complete enterprise deployment.

## 2. The addressing scheme

The base network was `10.10.0.0/16`. Subnet sizes were chosen from host requirements: 300 hosts got a `/23`, and 150 hosts got a `/24`.

| VLAN | Name | Network | Mask | Host Range | Default Gateway | DHCP Pool Range |
|---|---|---|---|---|---|---|
| 1 | Services | 10.10.1.0 | 255.255.255.0 | 10.10.1.1–254 | 10.10.1.1 | 10.10.1.10-10.10.1.250 |
| 10 | Clinic | 10.10.10.0 | 255.255.254.0 | 10.10.10.1–10.10.11.254 | 10.10.10.1 | 10.10.10.10-10.10.11.250 |
| 20 | Visitor | 10.10.20.0 | 255.255.254.0 | 10.10.20.1–10.10.21.254 | 10.10.20.1 | 10.10.20.10-10.10.21.250 |
| 30 | Office | 10.10.30.0 | 255.255.254.0 | 10.10.30.1–10.10.31.254 | 10.10.30.1 | 10.10.30.10-10.10.31.250 |
| 40 | Counseling | 10.10.40.0 | 255.255.254.0 | 10.10.40.1–10.10.41.254 | 10.10.40.1 | 10.10.40.10-10.10.41.250 |

## 3. Building the network

### The Hospital Router (3560 Multilayer Switch)

The router came first, since everything else routes through it.

I enabled routing with `ip routing`, created VLANs 10, 20, 30, and 40, and configured an SVI for each one. VLAN 1 also needed an SVI with `ip address 10.10.1.1 255.255.255.0`. That one required a manual `no shutdown`, which I noted for future reference since every other SVI came up on its own.

```
interface vlan 1
ip address 10.10.1.1 255.255.255.0
no shutdown

interface vlan 10
ip address 10.10.10.1 255.255.254.0
no shutdown
```

The same pattern covered VLANs 20, 30, and 40. Then I configured the trunk ports to the core switches:

```
interface range FastEthernet0/1-3
switchport trunk encapsulation dot1q
switchport mode trunk
```

### The North-Core Switch

The North-Core switch got the same VLANs and a trunk port on `FastEthernet0/1`. I copied that configuration to South-Core once it worked.

### The North Wing Edge Switch

The edge switch is where access ports get assigned to VLANs:

```
interface range FastEthernet0/2-7
switchport mode access
switchport access vlan 10

interface range FastEthernet0/8-11
switchport mode access
switchport access vlan 20

interface range FastEthernet0/12-17
switchport mode access
switchport access vlan 30
```

Its uplink to the core switch became a trunk on `FastEthernet0/1`.

### The Data-Center-Core Switch

This one only needed VLAN 1. It connects directly to the router, so no trunk was required.

## 4. DHCP

The DHCP server got a static IP of `10.10.1.2` with a mask of `255.255.255.0` and a gateway of `10.10.1.1`. In the Services tab, I turned DHCP on and created four pools: Clinic, Visitor, Office, and Counseling. Each pool included a default gateway, subnet mask, DNS server, starting IP, and maximum user count.

Since DHCP requests don't cross VLAN boundaries on their own, the router needed a relay on each SVI:

```
interface vlan 10
ip helper-address 10.10.1.2

interface vlan 20
ip helper-address 10.10.1.2

interface vlan 30
ip helper-address 10.10.1.2

interface vlan 40
ip helper-address 10.10.1.2
```

Clients set to DHCP then received the correct IP, subnet mask, gateway, and DNS server. I captured a screenshot of the DHCP configuration page as one of the deliverables.

## 5. Client testing

A North PC successfully pinged a South PC, which confirmed cross-VLAN communication was working. I captured a screenshot of the ping.

## 6. DNS

The DNS server got a static IP of `10.10.1.3`. I turned on the DNS service and created two A records: `dns.ten.com` and `dhcp.ten.com`. Then I went back to the DHCP pools and set the DNS server to `10.10.1.3`, so clients would receive the right DNS address automatically.

To verify, I ran `ping dns.ten.com` from a client. The name resolved to the correct IP, and I captured a screenshot of that resolution.

## 7. What I took away from it

- Hierarchical design simplifies troubleshooting, since each layer has a clear job
- DHCP relay is mandatory in routed VLAN environments, since requests don't cross VLAN boundaries
- Proper subnet planning prevents scaling problems down the line
- DNS integration completes enterprise functionality
- Incremental testing prevents major rework, because you find the problem in the layer you just built instead of somewhere downstream

## 8. What I submitted

- Subnet table
- Packet Tracer workspace screenshot
- DHCP assignment screenshot
- Inter-subnet ping screenshot
- DNS resolution screenshot
- Bonus configuration screenshots
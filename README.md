# Network Infrastructure and VLAN Lab

A small office network built in Cisco Packet Tracer, with VLAN segmentation, inter-VLAN routing, DHCP, and an extended ACL that stops the Guest network from reaching internal subnets.

## Objectives

- Segment the network into Administration, IT, and Guest VLANs.
- Route between VLANs using Router-on-a-Stick.
- Assign IP addresses automatically with DHCP.
- Block Guest access to the Administration and IT subnets.
- Verify both allowed and blocked traffic.

## Topology

Devices: 1 Cisco 2911 router, 2 Cisco 2960-24TT switches, 5 PCs.

```text
              Router0 (2911)
                   | G0/0
                   | 802.1Q trunk
                   | G0/2
              Switch1 (2960) G0/1 ===== trunk ===== G0/1 Switch2 (2960)
              /     |     \                             /     \
          Fa0/1   Fa0/2   Fa0/3                     Fa0/1    Fa0/2
            |       |       |                         |        |
         ADMIN1  ADMIN2    IT1                       IT2    GUEST1
```

![Network topology](Screenshots/network-topology.png)

## IP Addressing and VLANs

| VLAN | Name | Network | Gateway | Devices (port) |
|---:|---|---|---|---|
| 10 | ADMINISTRATION | 192.168.10.0/24 | 192.168.10.1 | ADMIN-PC01 (SW1 Fa0/1), ADMIN-PC02 (SW1 Fa0/2) |
| 20 | IT | 192.168.20.0/24 | 192.168.20.1 | IT-PC01 (SW1 Fa0/3), IT-PC02 (SW2 Fa0/1) |
| 30 | GUEST | 192.168.30.0/24 | 192.168.30.1 | GUEST-PC01 (SW2 Fa0/2) |

### DHCP-assigned host addresses

| Device | VLAN | IPv4 address |
|---|---:|---|
| ADMIN-PC01 | 10 | `192.168.10.22` |
| ADMIN-PC02 | 10 | `192.168.10.21` |
| IT-PC01 | 20 | `192.168.20.21` |
| IT-PC02 | 20 | `192.168.20.22` |
| GUEST-PC01 | 30 | `192.168.30.21` |

These are the addresses observed on the PCs after configuring them to obtain their network settings automatically through DHCP.

## Configuration

### VLANs, access ports, and trunks (Switch1)

```cisco
vlan 10
 name ADMINISTRATION
vlan 20
 name IT
vlan 30
 name GUEST

interface range FastEthernet0/1 - 2
 switchport mode access
 switchport access vlan 10

interface FastEthernet0/3
 switchport mode access
 switchport access vlan 20

interface range GigabitEthernet0/1 - 2
 switchport mode trunk
```

Switch2 uses the same VLANs, with Fa0/1 in VLAN 20, Fa0/2 in VLAN 30, and G0/1 as a trunk.

### Router-on-a-Stick

```cisco
interface GigabitEthernet0/0
 no shutdown

interface GigabitEthernet0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0

interface GigabitEthernet0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0

interface GigabitEthernet0/0.30
 encapsulation dot1Q 30
 ip address 192.168.30.1 255.255.255.0
 ip access-group GUEST_RESTRICTIONS in
```

### DHCP

The first 20 addresses of each subnet are excluded from DHCP to keep them available for gateways and devices that may require static IP assignments.

```cisco
ip dhcp excluded-address 192.168.10.1 192.168.10.20
ip dhcp excluded-address 192.168.20.1 192.168.20.20
ip dhcp excluded-address 192.168.30.1 192.168.30.20

ip dhcp pool ADMIN_POOL
 network 192.168.10.0 255.255.255.0
 default-router 192.168.10.1

ip dhcp pool IT_POOL
 network 192.168.20.0 255.255.255.0
 default-router 192.168.20.1

ip dhcp pool GUEST_POOL
 network 192.168.30.0 255.255.255.0
 default-router 192.168.30.1
```

## Security Policy

```cisco
ip access-list extended GUEST_RESTRICTIONS
 permit icmp 192.168.30.0 0.0.0.255 192.168.10.0 0.0.0.255 echo-reply
 permit icmp 192.168.30.0 0.0.0.255 192.168.20.0 0.0.0.255 echo-reply
 deny ip 192.168.30.0 0.0.0.255 192.168.10.0 0.0.0.255
 deny ip 192.168.30.0 0.0.0.255 192.168.20.0 0.0.0.255
 permit ip any any
```

The ACL is applied inbound on G0/0.30, so Guest traffic is filtered as soon as it reaches the router.

- Administration and IT can communicate with each other. Only Guest is restricted.
- ICMP echo replies are permitted, so Administration and IT can ping Guest devices, while pings started by Guest are still blocked.
- The ACL is stateless. Only ping replies are allowed back, so other sessions started from internal networks toward Guest (such as TCP) still fail.

## Testing

| Source | Test | Expected | Result |
|---|---|---|---|
| Each PC | `ipconfig` | Address from its VLAN pool | Successful |
| ADMIN-PC01 | Ping ADMIN-PC02 | Success | Successful |
| ADMIN-PC01 | Ping IT-PC01 | Success | Successful |
| IT-PC01 | Ping IT-PC02 (across switches) | Success | Successful |
| GUEST-PC01 | Ping 192.168.30.1 | Success | Successful |
| GUEST-PC01 | Ping 192.168.10.1 | Blocked | Blocked |
| GUEST-PC01 | Ping ADMIN-PC01 | Blocked | Blocked (ACL match counters confirmed) |
| GUEST-PC01 | Ping IT-PC01 | Blocked | Blocked (ACL match counters confirmed) |
| ADMIN-PC01 | Ping GUEST-PC01 | Success | Successful |
| IT-PC01 | Ping GUEST-PC01 | Success | Successful |

Verification commands: `show vlan brief`, `show interfaces trunk`, `show ip interface brief`, `show ip dhcp binding`, and `show ip access-lists` (match counters confirm which ACL rules were hit).

### Evidence

Trunk carrying VLANs 10, 20, and 30:

![Trunk verification](Screenshots/trunk-verification.png)

ACL match counters increasing as traffic is tested:

![ACL match counters](Screenshots/acl-matches.png)

## Troubleshooting

**DHCP exclusions.** An exclusion range was initially configured across two subnets. It was replaced with a separate range for each VLAN, and an Administration PC then received an address from its pool.

**Guest ACL blocking ping replies.** The first version of the ACL dropped ICMP echo replies, so Administration and IT could not ping Guest devices. The ACL was recreated with specific `echo-reply` permit statements placed above the `deny` rules, because rules are processed top-down and the first match wins. Connectivity tests confirmed the expected behavior.

## Limitations and Next Steps

This lab does not yet include the following hardening:

- Shutting down unused switch ports.
- Port security and DHCP snooping.
- Changing the native VLAN from the default (VLAN 1) and limiting allowed VLANs on trunks.
- Securing router and switch management access (SSH, passwords), including blocking Guest access to the router itself.

## Repository Contents

```text
network-infrastructure-vlan-lab/
├── README.md
├── Packet-Tracer/
│   └── network-infrastructure-vlan-lab.pkt
└── Screenshots/
```

## Skills Demonstrated

Network design and IPv4 addressing, VLANs and 802.1Q trunking, inter-VLAN routing, DHCP, extended ACLs, and connectivity and security testing.

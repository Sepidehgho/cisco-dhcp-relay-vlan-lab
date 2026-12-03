# cisco-dhcp-relay-vlan-lab
Cisco Packet Tracer lab demonstrating DHCP Relay Agent, VLAN segmentation, 802.1Q trunking and Router-on-a-Stick configuration.



# Cisco DHCP Relay Agent & VLAN Configuration Lab

## Project Overview

This project demonstrates a multi-VLAN network with a centralized DHCP server using Cisco Packet Tracer.

A Cisco router acts as a DHCP Relay Agent, forwarding DHCP requests from different VLANs to a DHCP server located in a separate subnet.

## Network Topology

![Network Topology](topology.png)

## Technologies and Concepts

- VLAN Configuration
- Inter-VLAN Routing
- Router-on-a-Stick
- IEEE 802.1Q Trunking
- DHCP Relay Agent
- DHCP IP Address Assignment
- IP Addressing and Subnetting
- Network Troubleshooting

## IP Addressing Table

| Network | Subnet | Default Gateway |
|---|---|---|
| VLAN 10 | 192.168.10.0/24 | 192.168.10.1 |
| VLAN 20 | 192.168.20.0/24 | 192.168.20.1 |
| Server Network | 10.10.10.0/24 | 10.10.10.1 |

**DHCP Server:** 10.10.10.10

## DHCP Relay Configuration

```cisco
interface GigabitEthernet0/0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
 ip helper-address 10.10.10.10

interface GigabitEthernet0/0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
 ip helper-address 10.10.10.10
```

## Project Objectives

- Segment the network into multiple VLANs.
- Configure routing between VLANs.
- Implement centralized DHCP services.
- Forward DHCP requests across different subnets.
- Verify network connectivity and troubleshoot DHCP issues.

## Tools

Cisco Packet Tracer

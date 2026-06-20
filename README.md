# Project 02 – Inter-LAN Routing

## Objective
Configure two separate LANs and enable communication between them using a router.

## Network Topology
![Topology](topology.jpg)

## IP Addressing

### LAN 1
- PC0: 192.168.1.10 /24
- PC1: 192.168.1.11 /24
- Default Gateway: 192.168.1.1

### LAN 2
- PC2: 192.168.2.10 /24
- PC3: 192.168.2.11 /24
- Default Gateway: 192.168.2.1

### Router Interfaces
- GigabitEthernet0/0/0: 192.168.1.1 /24
- GigabitEthernet0/0/1: 192.168.2.1 /24

## Connectivity Test

The devices were tested using ICMP ping commands to verify communication between the two LANs.

![Ping Test](ping-test.jpg)

## Skills Demonstrated
- IP Address Configuration
- Subnetting Fundamentals
- Default Gateway Configuration
- Router Interface Configuration
- Inter-LAN Routing
- Network Connectivity Testing
- Cisco Packet Tracer

## Files Included
- Project-2-Two LAN's.pkt
- topology.jpg
- ping-test.jpg

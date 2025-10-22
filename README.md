# Enterprise Network Simulation: Three-Building Design

## Project Overview
A comprehensive Packet Tracer simulation of a three-building enterprise network with OSPF routing, VLAN segmentation, and security features.

## Network Topology
![Network Topology Diagram](diagrams/network-topology.png)

## Features Implemented
- **Routing:** OSPF with default routing for inter-building communication
- **Switching:** VLAN per floor with multilayer switching
- **Security:** ACLs, Port Security, and PAT
- **Services:** DHCP, DNS, FTP, Web, Email services
- **Redundancy:** Dual multilayer switches per building

## Technical Specifications
- **3 Buildings** with 3 floors each
- **VLAN Segmentation** (VLANs 10-90)
- **OSPF Routing** between buildings
- **Public/Private IP Scheme** (10.0.0.0/8 & 40.0.0.0/8)
- **Security:** Extended ACLs and Port Security

## Files Included
- `enterprise-network-simulation.pkt` - Complete Packet Tracer project
- Network topology diagram

## Skills Demonstrated
- Enterprise network design
- OSPF configuration
- VLAN implementation
- Security policy implementation
- Network services deployment

## How to Use
1. Open the `.pkt` file in Cisco Packet Tracer
2. The network is fully configured and operational
3. Test connectivity between buildings and services
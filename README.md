# Lab-02-Enterprise-Bank
Add Enterprise Bank Lab 02 documentation

# Enterprise Bank Network — Lab 02

## Project Overview

This project is a Cisco Packet Tracer enterprise network laboratory
designed for a 500-employee bank environment.

The purpose of this laboratory is to practice and combine previously
learned networking concepts in a larger enterprise topology.

## Network Architecture

- Layer 3 Core Switch
- Floor 1 Access Switch
- Floor 2 Access Switch
- Router
- Server
- Multiple VLANs
- Inter-VLAN Routing
- RSTP
- Trunk Links
- Access Ports

## VLAN Design

| VLAN | Name | Purpose |
|------|------|---------|
| 10 | Reception | Reception department |
| 20 | Accounting | Accounting department |
| 30 | HR | Human Resources |
| 40 | IT | IT department |
| 50 | Management | Management |
| 60 | Server | Server network |
| 70 | Printer | Network printers |
| 80 | CCTV | CCTV cameras |

## Layer 3 Gateway Design

| VLAN | Network | Default Gateway |
|------|---------|-----------------|
| 10 | 192.168.10.0/24 | 192.168.10.1 |
| 20 | 192.168.20.0/24 | 192.168.20.1 |
| 30 | 192.168.30.0/24 | 192.168.30.1 |
| 40 | 192.168.40.0/24 | 192.168.40.1 |
| 50 | 192.168.50.0/24 | 192.168.50.1 |
| 60 | 192.168.60.0/24 | 192.168.60.1 |
| 70 | 192.168.70.0/24 | 192.168.70.1 |
| 80 | 192.168.80.0/24 | 192.168.80.1 |

## Technologies Used

- VLAN
- Access Port
- Trunk
- RSTP
- Root Bridge
- Layer 3 Switching
- SVI
- Inter-VLAN Routing
- IPv4
- Default Gateway

## Testing

The network was tested using ping.

Tests included:

- PC → Default Gateway
- PC → Same VLAN
- PC → Different VLAN
- PC → Server

All tests were successful.

## Status

Completed

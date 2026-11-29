# Lab 001 – Basic Network Connectivity

## Objective
To build a basic network in GNS3 and test communication between two computers connected through an Ethernet switch.

## Tools Used
- GNS3
- VPCS (Virtual PCs)
- Ethernet switch

## Network Topology
Two virtual PCs connected to an Ethernet switch.

## IP Address Configuration

| Device | IP Address | Subnet Mask |
| PC1 | 192.168.1.10 | 255.255.255.0 |
| PC2 | 192.168.1.20 | 255.255.255.0 |

## Testing
Used the ping command from PC1 to PC2 to test network connectivity.

**Result:** Successful ping replies were received, confirming communication between both devices.

## What I Learned
- How to create a basic network topology in GNS3.
- How to configure static IP addresses using VPCS.
- How an Ethernet switch connects devices on a local network.
- How to use ping to test connectivity.

## Outcome
Successfully created and tested a basic two-device network.

## Next Steps
Build on this lab by introducing DHCP to automatically assign IP addresses to client devices.

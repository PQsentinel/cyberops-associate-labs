# Lab 17 – Introduction to Wireshark

## Overview
This lab focused on using Wireshark to capture and analyse ICMP network traffic in a Mininet topology. The exercises demonstrated how Ethernet frames and IP packets behave when devices communicate within the same LAN and across different LANs through a router.

## Objectives
- Set up and verify a Mininet network topology.
- Capture ICMP traffic using Wireshark.
- Examine Ethernet II and IPv4 headers.
- Compare MAC and IP addresses during same-LAN and cross-LAN communication.

## Lab Environment
- **Host OS:** Linux Mint
- **Network Emulator:** Mininet 2.3.0
- **Packet Analyzer:** Wireshark 4.2.2
- **Terminal Emulator:** XTerm 390
- **Virtual Switch:** Open vSwitch

**Note:** The original Cisco CyberOps topology script was unavailable. Therefore, the topology was manually recreated using Mininet on Linux Mint, with four hosts, two switches, and one router.

## Part 1 – Install and Verify the Mininet Topology

Installed Mininet, Wireshark, and XTerm on Linux Mint and verified that Mininet could create a basic network.

A custom Mininet topology was created with:
- Four hosts (H1, H2, H3, and H4).
- Two switches (S1 and S2).
- One router (R1).
- Two separate IP networks.

### Network Addressing

| Device | IP Address | MAC Address |
|---|---|---|
| H1 | 10.0.0.11/24 | 00:00:00:00:00:11 |
| H2 | 10.0.0.12/24 | 00:00:00:00:00:12 |
| H4 | 172.16.0.40/24 | 00:00:00:00:00:40 |
| R1 (LAN 1) | 10.0.0.1/24 | 2e:4a:40:e5:35:c4 |
| R1 (LAN 2) | 172.16.0.1/24 | da:49:22:5f:e8:ab |

Connectivity between H1 and H2, and between H1 and H4, was successfully verified using ping.

## Part 2 – Capture and Analyse ICMP Data in Wireshark

### Step 1 – Same-LAN Communication

Started a Wireshark capture on H1's `h1-eth0` interface and generated ICMP traffic by pinging H2:

`ping -c 5 10.0.0.12`

Applied the `icmp` display filter and inspected the Ethernet II and IPv4 headers.

**Observations:**
- Source MAC address matched H1: `00:00:00:00:00:11`.
- Destination MAC address matched H2: `00:00:00:00:00:12`.
- Destination IP address was `10.0.0.12`.

This demonstrated direct communication between two devices on the same LAN.

### Step 2 – Cross-LAN Communication

Captured another set of ICMP packets while pinging H4 from H1:

`ping -c 5 172.16.0.40`

**Observations:**
- Source MAC address matched H1: `00:00:00:00:00:11`.
- Destination IP address was H4: `172.16.0.40`.
- Destination MAC address was R1's LAN 1 interface: `2e:4a:40:e5:35:c4`.

This demonstrated that when a host communicates with a device on another network, the Ethernet frame is addressed to the next-hop router, while the IP packet retains the final destination's IP address.

## Key Concepts Learned
- Wireshark captures and analyses network packets.
- ICMP is commonly used for network connectivity testing.
- Ethernet II headers contain source and destination MAC addresses.
- IPv4 headers contain source and destination IP addresses.
- Devices on the same LAN communicate directly using MAC addresses.
- Communication between different LANs requires routing.
- The destination MAC address changes at each routed network hop, while the destination IP remains the same unless network address translation occurs.

## Evidence
Screenshots demonstrating the two packet captures:

## Evidence

### 1. Same-LAN ICMP Capture

![Wireshark same-LAN ICMP capture](evidence/icmp-same-lan-capture.png)

### 2. Cross-LAN ICMP Capture

![Wireshark cross-LAN ICMP capture](evidence/icmp-cross-lan-capture.png)

## Conclusion
This lab provided practical experience with Mininet and Wireshark. By capturing and analysing ICMP traffic, I observed the differences between same-LAN and cross-LAN communication and understood how MAC addressing, IP addressing, and routing work together during packet delivery.

The lab was completed using a manually recreated Mininet topology on Linux Mint because the original Cisco CyberOps topology script was unavailable.

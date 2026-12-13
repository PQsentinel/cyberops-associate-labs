# Lab 19: Using Wireshark to Observe the TCP 3-Way Handshake

## Overview

This lab demonstrates how to capture and analyse TCP traffic using Wireshark and tcpdump. The main focus was observing the TCP three-way handshake between two hosts and understanding how a TCP connection is established.

## Objectives

- Prepare hosts to capture network traffic.
- Capture and analyse TCP packets using Wireshark.
- Identify the TCP three-way handshake.
- View captured packets using tcpdump.
- Understand practical uses of Wireshark in network administration.

## Environment

- Host OS: Linux Mint
- Virtualisation: Mininet
- Packet analyser: Wireshark
- Command-line packet analyser: tcpdump
- Network topology: Custom Mininet topology

### Network Configuration

| Device | IP Address |
|---|---|
| H1 | `10.0.0.11` |
| H4 | `172.16.0.40` |

## Procedure

### Part 1: Prepare Hosts to Capture Traffic

1. Started the Mininet topology.
2. Opened terminals for H1 and H4.
3. Started an HTTP server on H4:

   ```bash
   python3 -m http.server 80 --bind 172.16.0.40
   ```

4. Tested connectivity from H1 using:

   ```bash
   curl http://172.16.0.40
   ```

5. Confirmed that H1 could successfully retrieve the HTTP server response from H4.

### Part 2: Capture and Analyse Packets with Wireshark

1. Started tcpdump on H1 to capture network traffic:

   ```bash
   tcpdump -i h1-eth0 -v -c 50 -w /tmp/capture.pcap
   ```

2. Generated HTTP traffic by making repeated requests from H1.
3. Opened the saved capture in Wireshark:

   ```bash
   wireshark /tmp/capture.pcap &
   ```

4. Applied the Wireshark display filter:

   ```text
   tcp
   ```

5. Identified the three packets involved in the TCP three-way handshake.

### TCP Three-Way Handshake Observations

| Stage | Source Port | Destination Port | Flags | Sequence Number | Acknowledgment Number |
|---|---:|---:|---|---:|---:|
| SYN | 60882 | 80 | SYN | 0 | 0 |
| SYN-ACK | 80 | 60882 | SYN, ACK | 0 | 1 |
| ACK | 60882 | 80 | ACK | 1 | 1 |

**Explanation:**

- **SYN:** H1 initiates a TCP connection with H4.
- **SYN-ACK:** H4 acknowledges H1's request and sends its own SYN.
- **ACK:** H1 acknowledges H4's response, completing the handshake.

The source port `60882` is an ephemeral port, while destination port `80` is the well-known HTTP port.

### Part 3: View Packets Using tcpdump

Read the saved packet capture from the terminal:

```bash
tcpdump -r /tmp/capture.pcap
```

The output displayed captured TCP packets, including:

- SYN packets.
- SYN-ACK packets.
- ACK packets.
- HTTP GET requests.
- HTTP 200 OK responses.
- ARP and other network traffic.

The `-r` option reads packets from an existing capture file.

## Reflection Questions

### 1. What are three useful Wireshark filters for a network administrator?

- `tcp` – Displays TCP traffic.
- `arp` – Displays ARP traffic.
- `icmp` – Displays ICMP traffic, including ping requests and replies.

### 2. What other uses does Wireshark have in a production network?

- Investigating network connectivity problems.
- Troubleshooting slow network connections.
- Identifying suspicious network traffic.
- Analysing communication between devices and network protocols.

## Key Lessons

- TCP uses a three-way handshake to establish a connection.
- SYN, SYN-ACK and ACK represent the three stages of the handshake.
- TCP uses source and destination ports to identify communication endpoints.
- Wireshark provides a graphical way to inspect and analyse network packets.
- tcpdump allows packet capture and command-line inspection of network traffic.

## Evidence

### 1. TCP Three-Way Handshake

![TCP Three-Way Handshake](evidence/tcp-three-way-handshake.png)

[View TCP Three-Way Handshake Screenshot](evidence/tcp-three-way-handshake.png)

### 2. tcpdump Capture

![tcpdump Capture Read](evidence/tcpdump-capture-read.png)

[View tcpdump Capture Screenshot](evidence/tcpdump-capture-read.png)

## Conclusion

This lab provided practical experience in capturing and analysing TCP traffic. I successfully observed the TCP three-way handshake between H1 and H4 using Wireshark and inspected the saved packet capture using tcpdump.

The exercise improved my understanding of TCP connection establishment and the use of packet analysis tools for network troubleshooting and monitoring.

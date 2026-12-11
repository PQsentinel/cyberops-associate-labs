# Lab 18 – Using Wireshark to Examine Ethernet Frames

## Objective

Understand Ethernet II frame structure and use Wireshark to examine Ethernet frames during local and remote network communication.

## Environment

- Operating System: Linux Mint
- Virtual networking: Mininet
- Packet analyser: Wireshark
- Topology: Custom Mininet topology with three hosts, two switches, and one router.

## Network Topology

| Device | Interface / IP Address |
|---|---|
| H1 | `10.0.0.11/24` |
| H2 | `10.0.0.12/24` |
| H3 | `10.0.0.30/24` |
| H4 | `172.16.0.40/24` |
| R1 LAN 1 | `10.0.0.1/24` |
| R1 LAN 2 | `172.16.0.1/24` |

H1, H2, and H3 were connected to the first LAN, while H4 was connected to the second LAN through R1.

## Part 1 – Examine Ethernet II Frames

### Key Concepts

An Ethernet II frame contains:

- Destination MAC address
- Source MAC address
- EtherType field
- Payload
- Frame Check Sequence (FCS)

The Ethernet preamble provides synchronisation, while the Start Frame Delimiter (SFD) identifies the beginning of the frame.

### Questions and Answers

**1. What is significant about the destination address in the first frame?**

It is a broadcast MAC address (`ff:ff:ff:ff:ff:ff`), meaning all devices on the local network can receive the frame.

**2. Why was an ARP broadcast sent before the first ping?**

The host needed to discover the MAC address associated with the default gateway's IP address.

**3. What is the purpose of the preamble?**

It helps receiving devices synchronise with the incoming Ethernet frame.

**4. What is the purpose of the Start Frame Delimiter?**

It marks the beginning of the Ethernet frame.

**5. What portion of a MAC address represents the OUI?**

The first three octets (24 bits).

## Part 2 – Capture and Analyse Ethernet Frames

### Host Configuration

The capture was performed on H3 using interface `h3-eth0`.

| Property | Value |
|---|---|
| Host | H3 |
| Interface | `h3-eth0` |
| IP Address | `10.0.0.30/24` |
| MAC Address | `00:00:00:00:00:30` |
| Default Gateway | `10.0.0.1` |

### 1. Local Network Communication

H3 pinged its default gateway (`10.0.0.1`) while Wireshark captured the traffic.

**Observed Ethernet frame:**

| Field | Value |
|---|---|
| Source MAC | `00:00:00:00:00:30` |
| Destination MAC | `aa:0a:1e:3f:45:da` |
| EtherType | IPv4 (`0x0800`) |
| Source IP | `10.0.0.30` |
| Destination IP | `10.0.0.1` |

The destination MAC belongs to R1's first interface.

**Evidence:**

![ARP and ICMP gateway capture](evidence/arp-icmp-gateway-capture.png)

### 2. Remote Network Communication

H3 pinged H4 (`172.16.0.40`), which is located on a different network.

**Observed Ethernet frame:**

| Field | Value |
|---|---|
| Source MAC | `00:00:00:00:00:30` |
| Destination MAC | `aa:0a:1e:3f:45:da` |
| Source IP | `10.0.0.30` |
| Destination IP | `172.16.0.40` |

Both Echo Requests and Echo Replies were observed.

**Evidence:**

![Cross-LAN Ethernet frame](evidence/cross-lan-ethernet-frame.png)

### Key Observation

Although H4 is the final destination, the Ethernet destination MAC address is R1's MAC address.

This happens because H3 sends the Ethernet frame to its default gateway. R1 then forwards the IP packet toward H4's network.

The destination IP identifies the final destination, while the destination MAC identifies the next hop on the local network.

## Commands Used

```bash
python3 -m py_compile wireshark_topology.py
```

```bash
h3 ip address
```

```bash
h3 ip route
```

```bash
h3 ping -c 5 10.0.0.1
```

```bash
h3 ping -c 5 172.16.0.40
```

```bash
h3 ip neigh flush dev h3-eth0
```

```bash
h3 wireshark &
```

## Conclusion

This lab demonstrated how Ethernet II frames carry data across local networks and how routers forward IP packets between different networks.

Using Wireshark, I examined ARP, ICMP Echo Requests, and Echo Replies. I also confirmed that the Ethernet destination MAC address can identify the router's interface even when the IP destination belongs to a remote host.

The exercise improved my understanding of Ethernet addressing, ARP, default gateways, and packet analysis.

**Status:** Completed

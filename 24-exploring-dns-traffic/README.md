# Lab 24 – Exploring DNS Traffic

## Objective
Capture and analyze DNS traffic using Wireshark, investigate DNS query and response packets, and understand how DNS resolves domain names into IP addresses.

## Environment
- Linux Mint 22.3
- Wireshark 4.2.2
- Terminal
- Active Wi-Fi interface: `wlp2s0`
- DNS resolver: `systemd-resolved`

## Part 1: Capture DNS Traffic

Confirmed that `systemd-resolved` was active and cleared the DNS cache using:

```bash
sudo resolvectl flush-caches
```

Started a Wireshark capture on the active Wi-Fi interface (`wlp2s0`).

Generated DNS traffic by using:

```bash
nslookup
```

Then queried:

```text
www.cisco.com
```

Stopped the capture after the lookup completed.

## Part 2: Explore DNS Query Traffic

Applied the Wireshark display filter:

```text
udp.port == 53
```

Selected the DNS query packet for `www.cisco.com` and examined its Ethernet, IPv4, UDP, and DNS details.

### DNS Query Findings

**Ethernet II**

| Field | Value |
|---|---|
| Source MAC | `b0:35:9f:9f:d1:75` |
| Destination MAC | `9a:5e:50:57:ec:7a` |

**IPv4**

| Field | Value |
|---|---|
| Source IP | `10.165.11.105` |
| Destination IP | `10.165.11.48` |

**UDP**

| Field | Value |
|---|---|
| Source Port | `40577` |
| Destination Port | `53` |
| Default DNS Port | `53` |

**Network Interface Comparison**

Compared the Wireshark source addresses with the output of:

```bash
ip address show wlp2s0
```

Both the MAC address (`b0:35:9f:9f:d1:75`) and IPv4 address (`10.165.11.105`) matched the laptop's Wi-Fi interface.

**DNS Query Details**

- Query Name: `www.cisco.com`
- Query Type: `A`
- Query Class: `IN`
- Recursion Desired (RD): `1` (True)

The Recursion Desired flag indicates that the client requested recursive DNS resolution from the resolver.

### Evidence

![DNS query packet details](evidence/dns-query-packet-details.png)

## Part 3: Explore DNS Response Traffic

Selected the corresponding DNS response packet and examined its Ethernet, IPv4, UDP, and DNS response details.

### DNS Response Findings

**Ethernet II**

| Field | Value |
|---|---|
| Source MAC | `9a:5e:50:57:ec:7a` |
| Destination MAC | `b0:35:9f:9f:d1:75` |

**IPv4**

| Field | Value |
|---|---|
| Source IP | `10.165.11.48` |
| Destination IP | `10.165.11.105` |

**UDP**

| Field | Value |
|---|---|
| Source Port | `53` |
| Destination Port | `40577` |

The response reversed the source and destination addresses and ports from the original DNS query.

### DNS Response Flags

- Recursion Desired (RD): `1`
- Recursion Available (RA): `1`
- Reply Code: `No error`

The Recursion Available flag indicates that the DNS server supports recursive queries.

### DNS Answer Records

The response contained three CNAME records followed by an A record.

| Record Type | Domain / Alias | Result |
|---|---|---|
| CNAME | `www.cisco.com` | `www.cisco.com.akadns.net` |
| CNAME | `www.cisco.com.akadns.net` | `wwwds.cisco.com.edgekey.net` |
| CNAME | `wwwds.cisco.com.edgekey.net` | `e2867.dsca.akamaiedge.net` |
| A | `e2867.dsca.akamaiedge.net` | `2.18.12.107` |

**DNS Response Evidence**

![DNS response CNAME and A records](evidence/dns-response-cname-a-records.png)

### Comparison with nslookup

Used the following command:

```bash
nslookup www.cisco.com
```

The results matched the Wireshark capture, showing the same three CNAME records and IPv4 address `2.18.12.107`.

The nslookup output also returned two IPv6 addresses:

- `2600:1416:3001:296::b33`
- `2600:1416:3001:286::b33`

These additional addresses were returned as IPv6 results.

**Optional Terminal Evidence**

![nslookup Cisco results](evidence/nslookup-cisco-results.png)

## Reflection

### 1. From the Wireshark results, what else can you learn about the network when you remove the filter?

When the Wireshark filter is removed, I can observe other network protocols such as ICMP, ARP, TCP, and UDP. I can also identify communicating devices, their IP and MAC addresses, and other network activities. This provides a broader view of how devices communicate across the network.

### 2. How can an attacker use Wireshark to compromise network security?

An attacker can use Wireshark to capture and analyze network traffic, identify communicating devices and services, inspect unencrypted information such as usernames and passwords, and observe DNS queries. This information can help identify weaknesses and plan further attacks against a network.

## Key Lessons Learned

- DNS translates domain names into IP addresses.
- Wireshark can capture and inspect DNS queries and responses.
- DNS queries commonly use UDP port 53.
- DNS responses can contain CNAME and A records.
- The RD and RA flags indicate recursive query requests and server capability.
- Packet analysis can help security analysts understand network communication and identify potential security weaknesses.

## Lab Status

**Completed**

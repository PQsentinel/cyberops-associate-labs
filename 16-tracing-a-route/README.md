# Lab 16 – Tracing a Route

## Overview
This lab focused on understanding how network traffic travels from a source device to a remote destination. It involved testing network connectivity, examining intermediate routers using traceroute, and comparing command-line results with a web-based traceroute tool.

## Objectives
- Verify network connectivity using `ping`.
- Trace the route to remote servers using `traceroute`.
- Save traceroute results for further analysis.
- Examine geographical routing paths using a web-based traceroute tool.
- Understand network hops, latency, and unresponsive routers.

## Environment
- **Operating System:** Linux Mint
- **Terminal:** Linux Terminal
- **Network:** Internet connection through Glo
- **Tools:** `ping`, `traceroute`, Firefox Web Browser
- **Web-based Tool:** https://gsuite.tools/traceroute

## Part 1 – Verifying Network Connectivity Using Ping

Executed:

```bash
ping -c 4 www.cisco.com
```

### Observations
- The hostname resolved to `2.18.12.107`.
- Four packets were transmitted and received.
- Packet loss was 0%.
- Minimum latency: 44.659 ms.
- Average latency: 96.889 ms.
- Maximum latency: 209.273 ms.

### Result
The remote server responded successfully, confirming basic network connectivity. However, the response times varied between packets.

## Part 2 – Tracing a Route Using Traceroute

### A. Tracing the route to Cisco

Executed:

```bash
traceroute www.cisco.com
```

**Destination IP:** `2.18.12.107`

### Observations
- The first hop was the local gateway (`10.251.116.166`).
- Private IP addresses appeared at hops 3 and 4.
- Hops 6 and 7 identified Glo network infrastructure.
- Hops 8 and 9 identified Akamai infrastructure.
- Several hops returned `* * *`, indicating that no responses were received.

The trace stopped receiving responses after hop 9, although connectivity to Cisco had previously been confirmed using ping.

### B. Tracing the route to AFRINIC

Executed:

```bash
traceroute www.afrinic.net > afrinic-traceroute.txt
```

Viewed the saved output using:

```bash
cat afrinic-traceroute.txt
```

**Destination IP:** `196.192.112.151`

### Observations
- The route passed through the local gateway and Glo network infrastructure.
- Intermediate network infrastructure identified London, United Kingdom.
- Further hops identified Marseille, France, and Johannesburg, South Africa.
- The destination hostname was `lb.mu.afrinic.net`.
- The destination IP responded at hop 18 with `!X`.

The `!X` response indicates that the probe was administratively prohibited.

This demonstrated that network traffic can travel through multiple countries and network providers before reaching its destination.

## Part 3 – Web-Based Traceroute

Used the web-based traceroute tool:

https://gsuite.tools/traceroute

**Target:** `www.cisco.com`

### Observations
- The first responding gateway was `83.136.248.1`, identified as UpCloud infrastructure.
- Private IP addresses appeared at hops 2–4.
- Hop 5 identified Level 3 network infrastructure.
- Hops 6 and 8 identified Cogent network infrastructure.
- Hop 10 responded with `195.219.100.35`.
- Several subsequent hops returned no responses.

The trace did not display a response from the final destination.

The hostname information indicated network infrastructure associated with London.

## Lab Questions

### 1. Review the geographical locations of the responding hops. What did you observe regarding the path?

The terminal traceroute to AFRINIC showed that traffic passed through London, Marseille, and Johannesburg before reaching the destination in Mauritius. The web-based traceroute showed responding network infrastructure associated with London.

This demonstrates that internet traffic can travel through different geographical locations and network providers depending on the source and destination of the connection.

### 2. How is traceroute different when performed from the terminal rather than from an online website?

The main difference is the source of the traceroute. When using the terminal, the trace originates from my local computer and follows the route through my ISP's network. The web-based traceroute originates from the online tool's server, which uses a different network and geographical location.

Consequently, the IP addresses, intermediate routers, geographical locations, and response times differ.

## Technical Concepts Learned

- **Ping:** Tests connectivity between network devices.
- **Traceroute:** Identifies intermediate routers along a network path.
- **Hop:** Represents a routing step between network devices.
- **Latency:** Measures the time taken for a packet to travel and receive a response.
- **Packet Loss:** Occurs when transmitted packets fail to reach their destination or return.
- **Private IP Address:** An address used within private networks.
- **ISP:** An Internet Service Provider that provides internet connectivity.
- **CDN:** A Content Delivery Network that distributes web content through geographically distributed infrastructure.
- **Timeout (`* * *`):** Indicates that a traceroute probe did not receive a response within the timeout period.

## Troubleshooting and Notes

- Some intermediate routers did not respond to traceroute probes.
- Missing responses do not necessarily indicate network failure.
- The Cisco ping test succeeded despite the incomplete traceroute.
- Different traceroute sources can produce different network paths.
- The AFRINIC trace returned an administrative prohibition response (`!X`) at the destination IP.

## Key Lessons Learned

1. Ping and traceroute serve different purposes in network troubleshooting.
2. Traceroute helps identify intermediate routing devices and network paths.
3. Internet traffic can pass through multiple ISPs and international network infrastructures.
4. Some routers are configured not to respond to traceroute probes.
5. The source of a traceroute affects the route observed.
6. Network latency can vary across different hops and destinations.

## Conclusion

This lab provided practical experience with network connectivity testing and route tracing. Using ping and traceroute, I examined how traffic travels through local networks, ISP infrastructure, and international networks.

Comparing terminal-based and web-based traceroute results also demonstrated how different source locations can produce different routing paths.

**Status:** Completed

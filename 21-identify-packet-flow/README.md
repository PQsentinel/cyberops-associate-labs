# Lab 21: Identify Packet Flow

## Overview

This lab focused on identifying packet flow in a network using Cisco Packet Tracer. The activities involved examining DNS requests and responses, observing HTTP traffic, investigating network connectivity, and observing how packet paths changed after network links were removed.

The lab also involved troubleshooting IP configuration problems and using ping and traceroute to investigate connectivity between a PC and a web server.

## Objectives

- Verify connectivity to web servers.
- Observe DNS requests and responses in Simulation mode.
- Examine HTTP packets and identify source and destination addresses.
- Observe packet movement through routers and switches.
- Investigate network behaviour after removing selected network links.
- Use DHCP to configure devices that lacked IPv4 settings.
- Use ping and tracert to test connectivity and examine network routes.

## Tools and Environment

- Cisco Packet Tracer
- Simulation mode and Realtime mode
- PC0, PC1 and Tablet0
- Routers, switches, wireless router and cable modem
- Public DNS server
- `www.cisco.pka` and `www.web.pka`
- Ping and tracert utilities

## Part 1: Verify Connectivity

### Initial Observation

During the initial connectivity test, accessing `www.cisco.pka` resulted in a "Host Name Unresolved" message.

PC0 had no IPv4 address or subnet mask configured, and its default gateway was `0.0.0.0`.

### Troubleshooting and Resolution

I changed PC0's IPv4 configuration from Static to DHCP.

After receiving its network configuration, both `www.cisco.pka` and `www.web.pka` loaded successfully.

### Result

The connectivity problem was resolved by correcting PC0's IP configuration. This demonstrated the importance of checking network configuration when troubleshooting connectivity problems.

## Part 2: Observe DNS and HTTP Packet Flow

### DNS Packet Analysis

I switched Packet Tracer to Simulation mode and configured the event filters to display DNS and HTTP traffic.

After requesting `www.web.pka` from PC0, I followed the DNS request through the network toward the Public DNS server.

The observed DNS request path was:

`PC0 → Wireless Router0 → Cable Modem0 → Router5 → East Router → Switch0 → Switch1 → Public DNS`

The DNS server address observed during the investigation was:

`209.165.202.131`

The DNS response subsequently travelled back toward PC0.

### HTTP Packet Analysis

After DNS resolution, I inspected the HTTP traffic generated when PC0 accessed `www.web.pka`.

Observed packet details:

| Field | Value |
|---|---|
| Source IP | `192.168.1.101` |
| Destination IP | `209.165.202.132` |
| Transport protocol | TCP |
| Destination port | 80 |

The HTTP request travelled through the network toward the web server, and the server generated an HTTP response.

This demonstrated the difference between DNS resolution and HTTP communication. DNS resolves a hostname to an IP address, while HTTP is used to request web content.

## Part 3: Observe the Effect of a Switch-Link Failure

I switched Packet Tracer to Realtime mode and removed the link between Switch0 and Switch1 in the Public Network.

After allowing the network time to adjust, I accessed `www.web.pka` and observed packet movement in Simulation mode.

During one observation, the packet appeared to stop at Switch2. After continuing the simulation and repeating the connectivity test, the packet reached the web server and the website loaded successfully.

### Result

The website remained accessible after the network link was removed. This demonstrated that the packet path could change following a topology change.

## Part 4: Observe the Effect of a Router-Link Failure

I accessed `www.cisco.pka` from PC0 and inspected its DNS and HTTP traffic.

I then switched to Realtime mode and removed the link between Router4 and Router2.

After allowing time for the network to adjust, I tested the website again from Tablet0 and inspected the DNS and HTTP packets.

The packet followed a different route after the topology change, and the website remained accessible.

The alternative route observed passed through Router3.

### Result

The experiment demonstrated how EIGRP dynamically adjusts routing information when a network link becomes unavailable, allowing traffic to use an alternative path.

## Part 5: PC1 Configuration and Traceroute

### Initial Problem

When I attempted to run `tracert www.web.pka` from PC1, the command initially failed to display useful hop information.

On checking PC1's configuration, I found that its IPv4 address and default gateway were missing.

### Corrective Action

I changed PC1's IPv4 configuration from Static to DHCP.

After PC1 received its network configuration, I tested connectivity using:

```text
ping www.web.pka
```

The ping command returned successful replies. I then repeated the traceroute command:

```text
tracert www.web.pka
```

### Traceroute Results

The following IP addresses were recorded:

| Hop | IP address |
|---|---|
| 1 | `192.168.0.1` |
| 2 | `209.165.200.225` |
| 3 | `192.0.2.2` |
| 4 | `192.0.2.18` |
| 5 | `192.0.2.26` |
| 6 | `209.165.202.132` |
| 7 | `209.165.202.132` |

The destination IP address of `www.web.pka` was `209.165.202.132`.

The destination appeared in both the sixth and seventh entries. The original report did not establish the reason for this repeated entry.

### Comparing Traceroute with HTTP Packet Simulation

Traceroute displays the IP addresses of responding network hops. It is useful for investigating the route toward a destination and identifying where responses stop.

HTTP packet simulation provides a visual view of packet movement through network devices. It also allows inspection of source and destination IP addresses, transport-layer ports and protocol information.

Both methods helped investigate connectivity to the web server and understand packet flow through the network.

## Troubleshooting Summary

| Problem | Corrective action | Result |
|---|---|---|
| PC0 could not initially access websites | Changed IPv4 configuration to DHCP | Both websites loaded |
| PC1 traceroute initially failed | Changed IPv4 configuration to DHCP | Ping and traceroute succeeded |
| Network link was removed | Allowed network time to adjust and repeated connectivity tests | Website remained accessible |

## Key Lessons Learned

- DNS resolves hostnames to IP addresses.
- HTTP traffic uses TCP to request and receive web content.
- Correct IP configuration is essential for network communication.
- DHCP can automatically provide network settings to a device.
- Routers forward packets between networks, while switches forward frames within connected networks.
- Removing a network link can change the path taken by traffic.
- Ping tests basic IP reachability, while traceroute provides information about responding network hops.
- Simulation mode helps explain network behaviour by showing packet movement and protocol information.
- EIGRP can dynamically adjust routes following a network topology change.

## Conclusion

This lab provided practical experience in examining packet flow and troubleshooting network connectivity using Cisco Packet Tracer.

I investigated DNS resolution, inspected HTTP requests and responses, corrected missing IP configurations using DHCP, and used ping and traceroute to test connectivity.

I also observed how packet paths changed after selected switch and router links were removed.

The lab strengthened my understanding of DNS, HTTP, IP addressing, packet forwarding and network troubleshooting.

## Evidence

### 1. Successful Website Access

![Website Access](evidence/web-browser-www-web-pka.png)

### 2. DNS Packet Information

![DNS PDU Details](evidence/dns-pdu-details.png)

### 3. Switch-Link Failure Packet Observation

![Switch Link Failure](evidence/switch-link-failure.png)

### 4. Website Access After WAN Link Change

![WAN Link Change](evidence/web-browser-after-wan-link-change.png)

### 5. Network Topology and Alternative Route

![Network Topology](evidence/network-topology-and-router-reroute.png)

### 6. PC1 Ping and Traceroute

![PC1 Ping and Traceroute](evidence/pc1-ping-and-traceroute.png)

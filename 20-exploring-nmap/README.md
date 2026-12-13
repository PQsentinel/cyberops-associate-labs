# Lab 20: Exploring Nmap

## Overview
This lab explored Nmap, a network discovery and security auditing tool. The activities involved examining Nmap documentation, identifying its common options, scanning localhost, discovering active devices on a local network, and examining services running on a network gateway.

## Objectives
- Understand the purpose of Nmap.
- Explore common Nmap commands and options.
- Scan localhost to identify open ports and services.
- Discover active devices on a local network.
- Identify open ports and services on a network gateway.
- Understand how Nmap supports network security and how threat actors may misuse it.

## Environment
- Operating System: Linux Mint 22.3
- Tool: Nmap 7.94SVN
- Network: Personal mobile hotspot
- Network interface: `wlp2s0`

## Part 1: Explore Nmap

Verified the installed Nmap version:

```bash
nmap --version
```

Reviewed the Nmap manual using:

```bash
man nmap
```

### Questions and Answers

**1. What is Nmap used for?**

Nmap is a network exploration and security auditing tool used to discover devices, identify open ports, detect running services, and examine network security.

**2. What is an example of an Nmap command?**

```bash
nmap -A -T4 scanme.nmap.org
```

**3. What does the `-A` switch do?**

Enables OS detection, version detection, script scanning, and traceroute.

**4. What does the `-T4` switch do?**

Sets an aggressive timing template to make scans faster.

## Part 2: Scan Networks

### 1. Scan Localhost

Command:

```bash
nmap -A -T4 localhost
```

The scan identified four open TCP ports:

| Port | Service | Detected software |
|---|---|---|
| 80/tcp | HTTP | nginx 1.24.0 |
| 631/tcp | IPP | CUPS 2.4 |
| 8000/tcp | HTTP-alt | Uvicorn |
| 8080/tcp | HTTP | nginx 1.24.0 |

The scan also reported 996 closed TCP ports.

**Observation:** Nmap identified active services and their software versions, demonstrating how port scanning can help identify services exposed on a system.

### 2. Discover Devices on the Local Network

Retrieved the network configuration using:

```bash
ip address
```

The active wireless interface was `wlp2s0`.

- IPv4 address: `10.251.116.105`
- Network: `10.251.116.0/24`
- Broadcast address: `10.251.116.255`

Performed host discovery using:

```bash
nmap -sn 10.251.116.0/24
```

Two active devices were discovered:

| IP address | Device |
|---|---|
| 10.251.116.105 | Linux Mint laptop |
| 10.251.116.166 | Mobile hotspot gateway |

**Observation:** Nmap discovered two responsive devices within the local hotspot network.

### 3. Scan the Hotspot Gateway

Command:

```bash
nmap -A -T4 10.251.116.166
```

Results:

| Port | State | Service | Version |
|---|---|---|---|
| 53/tcp | Open | DNS | dnsmasq 2.51 |

The host was up, and Nmap reported 999 closed TCP ports.

**Observation:** The scan identified a DNS service running through dnsmasq on the mobile hotspot gateway.

### 4. Remote Server Scan

The Cisco lab specified `scanme.nmap.org` as the remote scanning target.

The domain resolved successfully to `45.33.32.156`, but attempts to reach the server through HTTP and HTTPS timed out. Ping requests also received no replies.

**Result:** The remote scan could not be completed because of connectivity limitations. No remote port or operating-system results were recorded.

## Part 3: Reflection

**1. How can Nmap improve network security?**

Nmap improves network security by scanning networks to identify active devices, open ports, and running services. This helps security analysts discover unnecessary exposed services, identify potential vulnerabilities, and reduce attack surfaces.

**2. How can threat actors misuse Nmap?**

Threat actors can use Nmap for reconnaissance by discovering active devices, open ports, and running services. They can use this information to identify potential weaknesses and plan attacks against vulnerable systems or services.

An open port does not automatically mean a system is vulnerable; further investigation is required.

## Key Lessons
- Nmap is useful for network discovery and security auditing.
- Open ports indicate services listening for network connections.
- Service and version detection provide useful information for security assessments.
- Host discovery helps identify active devices on a network.
- Nmap can support both defensive security assessments and malicious reconnaissance.

## Evidence

### 1. Localhost Scan

![Localhost Scan](evidence/localhost-scan.png)

[View Localhost Scan Screenshot](evidence/localhost-scan.png)

### 2. Hotspot Gateway Scan

![Hotspot Gateway Scan](evidence/hotspot-gateway-scan.png)

[View Hotspot Gateway Scan Screenshot](evidence/hotspot-gateway-scan.png)

### 3. Hotspot Network Discovery

![Hotspot Network Discovery](evidence/hotspot-network-discovery.png)

[View Hotspot Network Discovery Screenshot](evidence/hotspot-network-discovery.png)

## Conclusion

This lab provided practical experience using Nmap for network discovery, port scanning, and service identification. It demonstrated how network scanning can support security monitoring, auditing, and reconnaissance investigations.

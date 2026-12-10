# Lab 13 – Linux Servers

## Overview
This lab introduces Linux server processes, network services, listening ports, and the use of command-line tools to investigate services running on a computer.

## Objectives
- Understand Linux processes and process hierarchy.
- Identify running processes using `ps`.
- Understand network connections and listening ports using `netstat`.
- Associate network services with their corresponding processes.
- Understand Nginx and its role as a web server.
- Understand how Telnet can be used to test TCP services.
- Identify security considerations when investigating network services.

## Commands and Concepts Reviewed

| Command / Tool | Purpose |
|---|---|
| `ps -elf` | Displays detailed information about running processes. |
| `ps -ejH` | Displays processes in a hierarchical tree format. |
| `netstat` | Displays network connections and related information. |
| `netstat -tunap` | Displays TCP/UDP connections, numerical addresses, listening sockets and process information. |
| `grep` | Filters output based on matching text or patterns. |
| `telnet` | Establishes TCP connections to test network services. |

## Key Concepts
- **Process hierarchy:** Shows relationships between parent and child processes.
- **Network ports:** Logical communication endpoints used by network services.
- **Nginx:** A web server that can also function as a reverse proxy and load balancer.
- **TCP:** A reliable, connection-oriented transport protocol.
- **UDP:** A connectionless transport protocol without guaranteed delivery.
- **SSH:** A secure remote administration protocol that commonly uses TCP port 22.
- **Telnet:** An unencrypted protocol that can be useful for testing TCP services.

## Security Relevance
Understanding running processes, listening ports, and network services helps security analysts identify unexpected services, investigate suspicious processes, and associate network activity with the responsible applications.

## Learning Outcome
Developed an understanding of Linux server processes, network connections, service identification, and basic TCP service testing. Also explored how these concepts support SOC investigations.

## Evidence
No screenshots were captured. The lab was completed through a knowledge-based review of the concepts and command usage rather than full practical execution.

## Environment
- Operating System: Linux Mint
- Learning Material: Cisco CyberOps Associate – Linux Servers Lab

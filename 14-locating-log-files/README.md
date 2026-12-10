
# Lab 14 – Locating Log Files

## Overview

This lab focused on locating, reading, and monitoring Linux log files to understand system activity and identify events that may require investigation.

The practical exercises were performed on a Linux Mint system rather than the Cisco CyberOps Workstation.

## Objectives

- Locate common Linux log files.
- Read and inspect log entries.
- Monitor logs for new events.
- Filter logs to identify errors.
- Understand how logs support security monitoring and investigation.

## Environment

- Operating System: Linux Mint
- Shell: Bash
- Logging system: systemd journal
- Log directory: `/var/log/`

## Practical Exercises

### 1. Inspecting the system journal

```bash
journalctl
```

Displayed system journal entries, including service activity and background processes.

### 2. Viewing recent entries

```bash
journalctl -n 20
```

Displayed the 20 most recent journal entries.

### 3. Monitoring live events

```bash
journalctl -f
```

Followed new journal entries as they were generated.

A second terminal was used to generate a test event:

```bash
logger "PQ Lab 14 test event"
```

The event appeared in the live journal.

### 4. Filtering error messages

```bash
journalctl -p err -n 10
```

Displayed recent entries with error priority.

The output included ATA read/write timeout messages, which were noted for further storage-device investigation.

### 5. Locating log files

```bash
ls -lah /var/log/
```

Inspected the available system logs and their file sizes.

Some files identified included:

- `auth.log` – Authentication and authorization-related activity.
- `syslog` – General system activity.
- `kern.log` – Kernel messages.
- `boot.log` – Boot-related information.
- `dmesg` – Kernel ring buffer messages.
- `ufw.log` – Firewall-related activity.
- `dpkg.log` – Package installation and management activity.
- `wtmp` and `btmp` – Login and failed-login records.

### 6. Inspecting authentication logs

```bash
sudo tail -n 15 /var/log/auth.log
```

Reviewed recent authentication-related events, including sudo sessions and scheduled CRON activity.

No suspicious failed-login activity was identified in the 15 entries inspected.

## Key Learning Outcomes

- Linux stores useful system and security information in different log files.
- `journalctl` provides access to the systemd journal.
- `tail -f` and `journalctl -f` support real-time log monitoring.
- Authentication logs can help investigate account and privilege-related activity.
- Error messages can reveal system problems that require further investigation.
- Log analysis is an important skill for SOC monitoring and incident investigation.

## Limitations

- The lab was adapted to Linux Mint rather than the Cisco CyberOps Workstation.
- Some observations were based on the available local system logs.
- Installation of additional diagnostic tools was postponed because of network connectivity problems.
- SSD health checks were not completed.

## Status

Completed – Practical exercises adapted to Linux Mint.

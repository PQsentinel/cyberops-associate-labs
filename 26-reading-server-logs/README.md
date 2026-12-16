# Lab 26 – Reading Server Logs

## Overview

This lab focused on reading, monitoring and understanding Linux log files using common command-line tools. It also introduced Syslog, log rotation and systemd Journald.

**Environment:** Linux Mint 22.3 Cinnamon  
**Tools:** Terminal, `cat`, `more`, `less`, `head`, `tail`, `logger`, `journalctl`

**Note:** This lab was adapted to run on the Linux Mint host instead of the CyberOps Workstation virtual machine.

## Objectives

- Read log files using `cat`, `more`, `less` and `tail`.
- Monitor log files in real time using `tail -f`.
- Understand Syslog and log rotation.
- Understand Linux file permissions for log files.
- Explore Journald using `journalctl`.
- Compare Syslog and Journald.

## Part 1 – Reading Log Files

Practised the following commands using `/var/log/syslog`:

| Command | Purpose |
|---|---|
| `cat` | Displays the entire contents of a file. |
| `more` | Displays file contents one page at a time. |
| `less` | Allows forward and backward navigation. |
| `head` | Displays the first 10 lines by default. |
| `tail` | Displays the last 10 lines by default. |
| `tail -n 20` | Displays the last 20 lines. |

### Active Log Monitoring

Used:

```bash
sudo tail -f /var/log/syslog
```

Generated a test log entry using:

```bash
logger "CyberOps Lab 26 test event"
```

The new entry appeared in the monitoring terminal without reopening the log file.

## Part 2 – Log Files and Syslog

Inspected `/var/log` and identified several system log files, including:

- `/var/log/syslog`
- `/var/log/syslog.1`
- `/var/log/auth.log`
- `/var/log/kern.log`

Observed that the current Syslog file and its rotated version had different sizes.

### File Permissions

Inspected the permissions of `/var/log/syslog`:

```text
-rw-r----- 1 syslog adm
```

This means:
- Owner (`syslog`): read and write.
- Group (`adm`): read only.
- Others: no access.

Used `sudo` to read protected system logs.

### Log Rotation

Log rotation prevents log files from growing indefinitely. Older logs are renamed or compressed, while new entries continue going into the current log file.

### Importance of Time Synchronization

Accurate system time helps security analysts establish incident timelines and correlate events across multiple systems.

## Part 3 – Log Files and Journald

Explored systemd Journald using `journalctl`.

Commands practised:

```bash
journalctl
journalctl -n 10
sudo journalctl --utc -n 10
sudo journalctl -b -n 20
sudo journalctl -k -n 20
sudo journalctl -f
```

### Real-Time Journal Monitoring

Generated a test event:

```bash
logger "CyberOps Lab 26 journal test"
```

Observed the new entry appear while `journalctl -f` was running.

### Syslog vs Journald

| Syslog | Journald |
|---|---|
| Commonly stores logs in plain-text files. | Stores structured records in journal files. |
| Read using tools such as `cat`, `less` and `tail`. | Read using `journalctl`. |
| Widely supported and easy to inspect manually. | Provides powerful filtering and metadata. |
| Large text files can be difficult to search and manage. | Binary storage is less convenient to inspect with ordinary text editors. |

Both systems are useful for troubleshooting and security monitoring.

## SOC Relevance

Log analysis is an important SOC activity. Analysts use system and application logs to investigate authentication failures, identify suspicious activity, monitor system events and reconstruct incident timelines.

Real-time monitoring tools such as `tail -f` and `journalctl -f` help analysts observe new events as they occur.

## Lessons Learned

- Different Linux commands provide different ways to read and navigate log files.
- `tail -f` and `journalctl -f` support real-time monitoring.
- File permissions protect sensitive system logs.
- Log rotation helps manage storage.
- Time synchronization is essential for incident investigation.
- Syslog and Journald provide useful but different approaches to log management.

**Status:** Completed

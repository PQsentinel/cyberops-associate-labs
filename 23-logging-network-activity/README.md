# Lab 23 – Logging Network Activity

## Objective
Generate and investigate FTP network traffic, identify security vulnerabilities in FTP authentication, and view ICMP activity recorded through Syslog.

## Environment
- Cisco Packet Tracer
- PC-A and PC-B
- FTP Server
- Syslog Server
- Router2
- Sniffer1

## Part 1: Create FTP Traffic

Activated Sniffer1 by powering on the device and enabling its sniffer service.

From PC-B, established an FTP connection to the FTP server using its public IP address:

`209.165.200.227`

Authenticated using the provided credentials:
- Username: `cisco`
- Password: `cisco`

Used the `dir` command to inspect the remote directory, then uploaded `clientinfo.txt` using:

```text
put clientinfo.txt
```

Verified that the file appeared in the FTP server's directory before closing the session.

### Evidence

![FTP file upload verification](evidence/ftp-file-upload-verification.png)

## Part 2: Investigate the FTP Traffic

Inspected the FTP packets captured by Sniffer1.

Identified separate packets containing the FTP authentication commands:

- `USER` – transmitted the username.
- `PASS` – transmitted the password.

The captured packet details showed that the credentials were readable in the network traffic.

### Security Observation

FTP transmits authentication information without encryption. An attacker who can capture the traffic may be able to obtain the username and password.

### Evidence

**FTP Username:**

![FTP plaintext username](evidence/ftp-plaintext-username.png)

**FTP Password:**

![FTP plaintext password](evidence/ftp-plaintext-password.png)

## Part 3: View Syslog Messages

Enabled ICMP debugging on Router2 using:

```text
debug ip icmp
```

Generated ICMP traffic by pinging Router2 from PC-B and PC-A using its public IP address:

`209.165.200.226`

Checked the Syslog service on SYSLOG_SERVER and observed the resulting ICMP-related log messages.

### Evidence

![Syslog ICMP messages](evidence/syslog-icmp-messages.png)

## Key Lessons Learned

- FTP authentication can expose usernames and passwords when traffic is not encrypted.
- Packet sniffers help security analysts inspect and investigate network traffic.
- ICMP debugging allows network devices to monitor ICMP activity.
- Syslog provides a centralized way to collect and review network event messages.
- Monitoring and reviewing logs helps security teams investigate network activity.

## Security Recommendations

- Use secure alternatives such as SFTP or FTPS instead of unencrypted FTP.
- Avoid transmitting passwords over unencrypted connections.
- Configure centralized logging on network devices.
- Regularly monitor logs for unusual or suspicious activity.

## Lab Status

**Completed**

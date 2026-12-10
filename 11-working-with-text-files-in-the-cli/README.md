# Lab 11 – Working with Text Files in the CLI

## Overview
This lab focused on working with text files, using command-line editors, understanding Linux configuration files, modifying shell settings, and configuring an Nginx web server.

## Environment
- **Operating System:** Linux Mint
- **Graphical Text Editor:** Xed (used instead of SciTE)
- **Command-Line Editor:** Nano
- **Web Server:** Nginx

*Note: The original lab was designed for the Cisco CyberOps Workstation VM. Linux Mint and Xed were used as alternatives because the original environment was unavailable.*

## Tasks Completed

### 1. Graphical Text Editing
- Checked for SciTE availability.
- Used Xed to create, save, close, and reopen `space.txt`.
- Verified that the file content was preserved.

### 2. Command-Line Text Editing
- Opened and inspected a text file using Nano.
- Observed how long lines continue onto the next visible line.
- Learned about Nano's `$` indicator for lines extending beyond the screen, although it was not observed during this exercise.

### 3. Linux Configuration Files
Inspected:
- `~/.bashrc`
- `/etc/bash.bashrc`
- `/etc`

Compared user-specific shell configuration with system-wide configuration.

### 4. Shell Prompt Customization
- Modified the Bash prompt colour in `~/.bashrc`.
- Changed the colour setting from green to red using Xed.
- Reopened the file with Nano and changed the setting from red to yellow.
- Reloaded the configuration using `source ~/.bashrc`.

### 5. Nginx Configuration
- Installed Nginx on Linux Mint.
- Created a custom web directory at `/usr/share/nginx/html/text_ed_lab/`.
- Created a custom `index.html` page.
- Configured Nginx to listen on port `8080`.
- Validated the configuration using `nginx -t`.
- Reloaded Nginx and accessed the custom page at `http://127.0.0.1:8080`.
- Stopped and restarted the Nginx service to verify its behaviour.

### 6. Configuration File Challenge
- Created `/etc/nginx/custom_configuration.conf`.
- Opened the root-owned file using Xed with administrative privileges.
- Added and saved a custom configuration comment.
- Verified the saved content using `cat`.

## Important Commands

| Command | Purpose |
|---|---|
| `nano filename` | Open a file in Nano |
| `cat filename` | Display file contents |
| `ls -la` | List files, including hidden files |
| `source ~/.bashrc` | Reload Bash configuration |
| `sudo nginx -t` | Test Nginx configuration |
| `sudo systemctl reload nginx` | Reload Nginx |
| `sudo systemctl stop nginx` | Stop Nginx |
| `sudo systemctl start nginx` | Start Nginx |

## Evidence

### 1. Text File in Xed
![Text File in Xed](evidence/space-file.png)

### 2. Terminal Prompt Colour Customization
![Terminal Prompt Colour](evidence/terminal-prompt-colour.png)

### 3. Custom Nginx Webpage
![Custom Nginx Webpage](evidence/nginx-custom-webpage.png)

## Key Takeaways
- Linux uses configuration files to control user and system behaviour.
- Nano and graphical editors provide different ways to edit text files.
- Administrative privileges are required to modify protected system files.
- Nginx configuration must be validated before applying changes.
- Linux services can be managed using `systemctl`.

## Lab Status
**Completed** – Linux Mint adaptation of the original Cisco lab.

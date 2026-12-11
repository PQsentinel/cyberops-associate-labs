# Lab 15 – Navigating the Linux Filesystem and Permission Settings

## Overview
This lab explores the Linux filesystem, file permissions, ownership, symbolic links, hard links, and special file types.

The practical exercises were adapted from the Cisco CyberOps Associate lab and performed on a Linux Mint Cinnamon host instead of the original CyberOps Workstation VM.

## Environment
- Operating System: Linux Mint Cinnamon
- Shell: Linux terminal
- Filesystem: ext4
- Storage: SSD (`/dev/sda`)

## 1. Exploring Filesystems in Linux

### Commands used
```bash
lsblk -f
findmnt /
mount | grep /dev/sda
cd /
ls -l
```

### Observations
- `/dev/sda` represents the system SSD.
- `/dev/sda1` is the EFI partition mounted at `/boot/efi`.
- `/dev/sda2` is the main Linux partition mounted at `/`.
- The root filesystem uses ext4.
- A mount point makes a filesystem accessible through a directory.

## 2. File Permissions

Linux file permissions determine what users can do with files and directories.

### Permission values

| Permission | Meaning | Numeric value |
|---|---|---:|
| `r` | Read | 4 |
| `w` | Write | 2 |
| `x` | Execute | 1 |

Permissions are assigned to three categories:
- Owner
- Group
- Others

### Commands used
```bash
ls -l
ls -ld /mnt
touch permission_test.txt
chmod 754 permission_test.txt
```

### Practical observations

Created a test file and inspected its initial permissions:

```text
-rw-rw-r-- 1 pq pq 0 permission_test.txt
```

The initial permission was `664`.

Changed its permissions using:

```bash
chmod 754 permission_test.txt
```

Verified the result:

```text
-rwxr-xr-- 1 pq pq 0 permission_test.txt
```

The resulting permissions were:
- Owner: `rwx` (7)
- Group: `r-x` (5)
- Others: `r--` (4)

### Directory permissions

Inspected `/mnt`:

```bash
ls -ld /mnt
```

Observed:

```text
drwxr-xr-x 2 root root 4096 Jan 8 2026 /mnt
```

This demonstrated why a normal user cannot create files directly inside `/mnt`: the group and others categories do not have write permission.

### Ownership

Learned that `chown` changes file ownership and group ownership.

Example:

```bash
sudo chown root:root filename
```

Note: The ownership-changing command was studied but not executed on the system.

## 3. Symbolic Links and Other Special File Types

### Linux file types

| Symbol | File type |
|---|---|
| `-` | Regular file |
| `d` | Directory |
| `l` | Symbolic link |
| `c` | Character device |
| `b` | Block device |
| `p` | Named pipe |
| `s` | Socket |

### Symbolic links

Created a practice directory and sample file:

```bash
mkdir -p ~/lab15-practice
cd ~/lab15-practice
echo "Linux filesystem practice" > original.txt
```

Created a symbolic link:

```bash
ln -s original.txt shortcut.txt
```

Inspected the files:

```bash
ls -l
```

Observed that `shortcut.txt` pointed to `original.txt`.

A symbolic link stores a pathname pointing to another file. If its target is removed, the symbolic link becomes broken (dangling).

### Hard links

Created a hard link:

```bash
ln original.txt hardlink.txt
```

Inspected inode numbers:

```bash
ls -li
```

Both `original.txt` and `hardlink.txt` had the same inode number (`10906825`), demonstrating that they referred to the same underlying file data.

Removed the original filename:

```bash
rm original.txt
ls -li
cat hardlink.txt
```

The hard link remained accessible and displayed the original file contents.

The symbolic link remained present but became broken because its target pathname no longer existed.

### Special device files

Inspected device files:

```bash
ls -l /dev/null /dev/zero /dev/tty
```

Observed that all three began with `c`, identifying them as character device files.

| Device | Purpose |
|---|---|
| `/dev/null` | Discards data written to it |
| `/dev/zero` | Produces zero bytes |
| `/dev/tty` | Represents the controlling terminal |

Also learned the distinction between character devices (`c`) and block devices (`b`).

## Key Takeaways

- Linux organizes storage through filesystems, partitions, and mount points.
- File permissions control access for owners, groups, and others.
- `chmod` changes permissions, while `chown` changes ownership.
- Directory execute permission controls traversal.
- Symbolic links point to pathnames, while hard links refer to the same underlying file data.
- Inode numbers help identify files and their hard links.
- Linux represents devices and other system resources through special file types.

## Adaptations and Limitations

- Practical exercises were performed on Linux Mint Cinnamon rather than the Cisco CyberOps Workstation VM.
- The available SSD had only its EFI and root partitions, so the separate second-drive mounting exercise was not performed.
- The `chown` command was studied but not executed.
- No screenshots were captured for this lab.

## Conclusion

This lab provided practical experience navigating the Linux filesystem, interpreting file permissions, understanding ownership, creating and inspecting symbolic and hard links, and identifying special device files.

**Status:** Completed – Practical exercises adapted to Linux Mint.

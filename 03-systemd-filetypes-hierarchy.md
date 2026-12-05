# Lab 03: Systemd Targets, Runlevels, File Types & Filesystem Hierarchy

**Course:** Linux Basics (KodeKloud)  
**Focus:** Cloud Security Engineering & Server Hardening  

---

## 1. Systemd Targets & SysVinit Runlevels

Modern Linux distributions use **`systemd` targets** instead of traditional **SysVinit runlevels** to manage system boot states. For cloud servers (e.g., AWS EC2), maintaining **Runlevel 3 (`multi-user.target`)** is a core security hardening standard because disabling the graphical desktop reduces memory overhead and minimizes the attack surface.

### Runlevel to Systemd Target Mapping

| Legacy Runlevel | Systemd Target | Function & Security Context |
| :--- | :--- | :--- |
| **Runlevel 0** | `poweroff.target` | Shuts down and powers off the system completely. |
| **Runlevel 1** | `rescue.target` | Single-user / rescue mode for emergency troubleshooting and recovery. |
| **Runlevel 2** | `multi-user.target` | Command-line interface (mapped to `multi-user.target` in systemd). |
| **Runlevel 3** | `multi-user.target` | **Standard Cloud Server Mode:** Full multi-user CLI with full networking enabled and no GUI. |
| **Runlevel 4** | `multi-user.target` | Historically user-definable; mapped to `multi-user.target` in modern systemd. |
| **Runlevel 5** | `graphical.target` | Full graphical desktop environment (GUI). Avoid on production cloud servers. |
| **Runlevel 6** | `reboot.target` | Reboots the system. |

### Essential Systemd Target Commands

```bash
# Check the current default boot target
systemctl get-default

# Inspect the underlying symlink for the default target
ls -ltr /etc/systemd/system/default.target

# Permanently switch the default boot target to CLI (takes effect on next reboot)
sudo systemctl set-default multi-user.target

# Immediately switch to CLI mode in the active session without rebooting (temporary)
sudo systemctl isolate multi-user.target
```

---

## 2. Linux File Types

In Linux, **"everything is a file"**—including directories, storage drives, peripherals, and inter-process communication channels. File extensions (such as `.txt` or `.sh`) do not determine a file's actual type; Linux identifies files by their internal headers and mode bits.

### File Type Identifiers (`ls -l`)

When running `ls -l` (or `ls -ld <dir>`), the **first character** of the permission string indicates the file type:

| File Type | Identifier | Example Output | Description |
| :--- | :---: | :--- | :--- |
| **Regular File** | `-` | `-rw-r--r--` | Standard text files, scripts, binaries, images, and configuration files. |
| **Directory** | `d` | `drwxr-xr-x` | Folders containing other files and subdirectories (e.g., `/home/bob`). |
| **Symbolic Link** | `l` | `lrwxrwxrwx` | Soft links / shortcuts pointing to another file or directory. |
| **Character Device** | `c` | `crw-rw-rw-` | Devices that transmit data character-by-character (e.g., terminals, keyboards). |
| **Block Device** | `b` | `brw-rw----` | Storage devices that read/write data in blocks (e.g., `/dev/sda`, EBS volumes). |
| **Socket File** | `s` | `srwxrwxrwx` | Enables bidirectional communication between processes. |
| **Named Pipe** | `p` | `prw-r--r--` | Unidirectional data channel (FIFO) passing output from one process to another. |

### Inspecting True File Types (Security Verification)

```bash
# Identify the true internal type of a file regardless of its filename extension
file <filename>

# Examples
file /home/michael/
file bash-script.sh
file insync1000.sock
```

> **Security Tip:** Attackers frequently disguise malicious scripts or executables with benign extensions like `report.pdf` or `photo.jpg`. Running `file` immediately exposes the true binary or script format.

---

## 3. Linux Filesystem Hierarchy

All files and mounted storage partitions branch out from the single root directory (`/`).

| Directory | Purpose | Security & Operational Significance |
| :--- | :--- | :--- |
| **`/`** | Root Partition | Top-level entry point of the entire Linux filesystem. |
| **`/bin`** | User Binaries | Essential command-line utilities (`ls`, `cp`, `bash`, `cat`). |
| **`/boot`** | Boot Files | Linux kernel (`vmlinuz`), initial RAM disk, and `GRUB2` bootloader files. |
| **`/dev`** | Device Files | Block and character device nodes representing hardware (`/dev/sda`, `/dev/tty`). |
| **`/etc`** | Configuration | System-wide config files (`/etc/passwd`, `/etc/shadow`, `/etc/ssh/sshd_config`). |
| **`/home`** | Home Directories | Personal directories and SSH keys (`~/.ssh`) for standard users. |
| **`/lib`** | Shared Libraries | Core system libraries required by binaries in `/bin` and `/sbin`. |
| **`/media`** | Removable Media | Automatic mount point for USB drives and external media. |
| **`/mnt`** | Temporary Mounts | Standard mount point for manually attaching disks or cloud storage volumes. |
| **`/opt`** | Optional Software | Third-party applications and add-on software packages. |
| **`/tmp`** | Temporary Files | World-writable temporary storage (cleared on reboot); frequently targeted by attackers. |
| **`/usr`** | User Programs | Installed user utilities, applications, libraries, and documentation. |
| **`/var`** | Variable Data | Dynamic data including system and security logs (`/var/log`). |

### Storage, Mounting & Hardware Discovery Commands

```bash
# Display mounted filesystems, partition mappings, and available disk space in human-readable POSIX format
df -hP

# List all block storage devices and partitions
lsblk

# Identify the Ethernet network controller and hardware vendor
lspci | grep -i ethernet
```

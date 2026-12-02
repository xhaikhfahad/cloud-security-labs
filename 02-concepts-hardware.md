# Lab 02: Linux Core Concepts & Hardware Inspection

## Overview
This lab covers Linux kernel architecture, the separation between Kernel Space and User Space, device management via `udev`, and essential command-line utilities for inspecting system hardware and kernel logs.

---

## Key Architecture Concepts

- **Monolithic & Modular Kernel:** Linux uses a monolithic kernel where core OS services (memory, process management, drivers) run together in Kernel Space for high speed, while remaining modular through **Loadable Kernel Modules** that can be added or removed dynamically without rebooting.
- **Kernel Space vs. User Space:**
  - **Kernel Space:** Privileged memory area housing the core kernel, extensions, and device drivers.
  - **User Space:** Restricted area where applications, programming runtimes (Python, Java, C), and Docker containers execute safely isolated from direct hardware access.
- **Hardware Detection Flow:**
  `Physical Device (USB/Disk)` $\rightarrow$ `Kernel Device Driver` $\rightarrow$ `uevents` $\rightarrow$ `udev (User Space)` $\rightarrow$ `/dev/<device_node>` (e.g., `/dev/sda5`).

---

## Hardware & Kernel Command Reference

| Command | Purpose & Usage |
| :--- | :--- |
| `uname` | Displays the basic operating system name (`Linux`). |
| `uname -r` | Displays the exact Linux kernel release version and patch level. |
| `dmesg` | Prints kernel ring buffer messages (boot logs and hardware events). |
| `dmesg \| grep -i usb` | Filters kernel messages case-insensitively (`-i`) for USB-related events. |
| `udevadm info --query=path --name=/dev/sda5` | Queries the internal `/sys` hardware device path for `/dev/sda5`. |
| `udevadm monitor` | Monitors live `KERNEL` and `UDEV` hardware plug/unplug events in real time. |
| `lspci` | Lists all internal PCI buses and motherboard components (network, VGA, SATA). |
| `lsusb` | Lists all connected external USB buses and devices. |
| `lsblk` | Lists block storage devices (`disk`) and their partitions (`part`), sizes, and mount points. |
| `lsblk -d -n \| grep disk \| wc -l` | Counts the exact number of physical `disk` block devices on the system. |
| `lscpu` | Displays CPU architecture (`x86_64`), model name, sockets, cores, and threads. |
| `lsmem` | Lists physical memory blocks and online/offline RAM status. |
| `lsmem --summary` | Displays a concise summary of total online and offline system memory. |
| `free -m` | Displays total, used, free, and `available` RAM and Swap memory in megabytes (`-m`). |
| `sudo lshw` | Extracts complete, detailed hardware inventory (serial numbers, motherboard, BIOS) using root privileges. |
| `sudo lshw -short` | Displays a concise hardware summary table. |

---

## Security Takeaways (Cloud Security Relevance)
- **Privilege Separation (`sudo`):** Hardware inspection tools like `lshw` and restricted `dmesg` logs require `sudo` to prevent unprivileged users from enumerating sensitive hardware serial numbers, UUIDs, and kernel memory addresses.
- **Patch & Vulnerability Auditing:** Checking `uname -r` verifies whether a cloud instance's kernel patch release is up to date against known kernel vulnerabilities.
- **Device & Storage Auditing:** `lsblk` and `udevadm` help verify attached cloud block volumes (e.g., AWS EBS) and detect unauthorized hardware or device events.

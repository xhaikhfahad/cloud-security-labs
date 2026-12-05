# 04 - Linux Package Management & Software Hardening

**Environment:** CentOS Stream 9 (`centos-lab`) & Ubuntu 20.04 (`caleston-lp10`)  
**Focus:** Package Architecture, Dependency Resolution, Integrity Verification & Attack Surface Reduction

---

## 1. Package Manager Comparison (RHEL vs. Debian)

| Layer / Task | Red Hat / CentOS (`rpm` / `yum`) | Debian / Ubuntu (`dpkg` / `apt`) |
| :--- | :--- | :--- |
| **Low-Level Tool** (Local files only; no auto-dependencies) | `rpm` | `dpkg` |
| **High-Level Tool** (Online repos; auto-resolves dependencies) | `yum` / `dnf` | `apt` |
| **Package Extension** | `.rpm` | `.deb` |
| **Repository Config Path** | `/etc/yum.repos.d/*.repo` | `/etc/apt/sources.list` & `sources.list.d/` |

---

## 2. RHEL / CentOS Commands (`rpm` & `yum`)

### Query & Verify Packages (`rpm`)
* **Check installed package & exact version:**
  ```bash
  rpm -q wget
  ```
* **Verify file integrity against package database (Security Audit):**
  ```bash
  rpm -Vf /etc/ssh/sshd_config
  ```
* **Inspect local `.rpm` file before installation:**
  ```bash
  rpm -qp /home/bob/firefox-*.rpm
  ```

### Repository & Dependency Management (`yum`)
* **List enabled software repositories (Audit for untrusted sources):**
  ```bash
  yum repolist
  ```
* **Find which package provides a missing binary/command:**
  ```bash
  yum provides tcpdump
  yum provides scp
  ```
* **Install a package with automatic dependency resolution:**
  ```bash
  sudo yum install -y firefox
  ```
* **Remove unused/insecure packages (Reduce Attack Surface):**
  ```bash
  sudo yum remove httpd
  ```
* **Apply system updates:**
  ```bash
  sudo yum update              # Full system update
  sudo yum update --security   # Security patches only (Production best practice)
  ```

---

## 3. Debian / Ubuntu Commands (`dpkg` & `apt`)

* **Update local repository package index (Always run first):**
  ```bash
  sudo apt update
  ```
* **Install a local `.deb` package while auto-resolving dependencies:**
  ```bash
  sudo apt install -y /root/firefox.deb
  ```
* **Fix broken dependencies or interrupted installations:**
  ```bash
  sudo apt --fix-broken install -y
  sudo dpkg --configure -a
  ```
* **Remove a package vs. Purge (including configuration files):**
  ```bash
  sudo apt remove firefox      # Keeps configuration files
  sudo apt purge firefox       # Removes package + config files completely
  sudo apt autoremove -y       # Cleans up orphaned dependencies
  ```

---

## 4. Key Cloud Security Takeaways
1. **Repository Trust (`gpgcheck=1`):** Always verify that `gpgcheck=1` is enabled in `.repo` files so only cryptographically signed packages are installed.
2. **Minimize Attack Surface:** Audit installed packages and remove unnecessary or insecure tools (e.g., `telnet`, unused web servers) using `yum remove` or `apt purge`.
3. **Production Patching:** Before running bulk updates (`yum update`), take a VM/cloud snapshot and prefer `--security` updates on live workloads.

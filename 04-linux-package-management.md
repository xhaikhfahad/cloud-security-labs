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

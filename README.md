# RHEL 9 Security & System Administration Labs

Hands-on Red Hat Enterprise Linux 9.9 (`Plow`) system administration, networking, and security hardening labs aligned with LFCS objectives and SIEM/log-forwarding infrastructure.

## Lab Environment
* **OS:** Red Hat Enterprise Linux 9.9 (`Plow`)
* **Hypervisor:** Oracle VirtualBox
* **Network Interface:** `enp0s3` (`10.0.2.15/24`)
* **Primary Lab Host:** `splunk-hf01.lab.local`

## Lab Index
| Lab | Topic | Key Tools & Files | Status |
| :--- | :--- | :--- | :--- |
| [Lab 01](./01-hostname-and-local-resolution/README.md) | Persistent Hostname & Local Name Resolution | `hostnamectl`, `/etc/hostname`, `/etc/hosts`, `getent`, `ip` | Completed |
| [Lab 02](./02-service-accounts-and-permissions/README.md) | Service Accounts & File Permissions | `useradd`, `usermod`, `chmod`, `chown`, `/etc/sudoers` | Completed |
| Lab 03 | Log Archiving & Text Filtering | `grep`, `find`, `tar`, `/var/log` | Planned |

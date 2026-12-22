# Lab 02: Linux Service Account Hardening & Scoped Sudo Access

## Objective
Harden a Splunk Universal Forwarder deployment on Red Hat Enterprise Linux (`splunk-hf01`) using least-privilege principles: a non-interactive service account, group-based access control, restricted directory permissions, and scoped `sudo` privileges.

## Tasks Completed

### 1. Service Account Creation (`splunkfwd`)
- Created `splunkfwd` as a system account (`UID < 1000`) with home directory `/opt/splunkforwarder` and non-interactive shell `/sbin/nologin`.
- **Verification:** `01-service-account.png`

### 2. Admin Group & Test User (`splunkadmins` / `analyst1`)
- Created the `splunkadmins` group and added `analyst1` as a supplementary member (`usermod -aG splunkadmins analyst1`).
- **Verification:** `02-admin-group.png` (`id analyst1`, `grep splunkadmins /etc/group`)

### 3. Directory Ownership & Permission Hardening
- Updated recursive ownership of `/opt/splunkforwarder` to `splunkfwd:splunkadmins` (`chown -R`).
- Applied `chmod 750` (`drwxr-x---`) so `splunkfwd` has full control, `splunkadmins` has read/execute access, and all other users are denied access.
- **Verification:** `03-directory-permissions.png` (`ls -ld /opt/splunkforwarder`)

### 4. Scoped `sudo` Privilege Configuration
- Configured a drop-in sudoers rule at `/etc/sudoers.d/splunkadmins` using `visudo` and validated syntax (`visudo -cf`).
- Scoped `%splunkadmins` to only:
  - `/usr/bin/systemctl status SplunkForwarder`
  - `/usr/bin/systemctl restart SplunkForwarder`
- **Verification:** `04-sudoers-scoping.png` (`sudo -l -U analyst1`)

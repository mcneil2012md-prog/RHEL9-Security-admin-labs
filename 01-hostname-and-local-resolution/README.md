# Lab 01: Persistent Hostname & Local Name Resolution (RHEL 9)

## Objective
Configure a persistent Fully Qualified Domain Name (FQDN) and map local hostname resolution in `/etc/hosts` on Red Hat Enterprise Linux 9.9 so SIEM forwarders and internal services maintain consistent host identity without external DNS dependencies.

## Environment Specifications
- **Operating System:** Red Hat Enterprise Linux 9.9 (`Plow`)
- **Virtualization:** Oracle VirtualBox
- **Network Interface:** `enp0s3` (`10.0.2.15/24`)
- **Target Hostname / FQDN:** `splunk-hf01.lab.local` (short alias: `splunk-hf01`)

## Step-by-Step Execution

### 1. Identify Network Interface & IPv4 Address
Inspected active network interfaces to retrieve the VM's IPv4 address:
```bash
ip address
```
Confirmed interface `enp0s3` is assigned `10.0.2.15/24`.

### 2. Set the Persistent Hostname & FQDN
Configured the static hostname using `hostnamectl`, which persists across reboots by writing to `/etc/hostname`:
```bash
sudo hostnamectl set-hostname splunk-hf01.lab.local
```

Verified the change with `hostnamectl` and `/etc/hostname`:
```bash
hostnamectl status
cat /etc/hostname
```

### 3. Configure Local Name Resolution (`/etc/hosts`)
Mapped the local IPv4 address to the FQDN and short alias in `/etc/hosts`:
```bash
echo "10.0.2.15 splunk-hf01.lab.local splunk-hf01" | sudo tee -a /etc/hosts
```

Verified the entry:
```bash
cat /etc/hosts
```

### 4. Verify Hostname & Name Resolution
Tested that both the FQDN and short alias resolve locally via NSS/getent and ICMP:
```bash
getent hosts splunk-hf01.lab.local
getent hosts splunk-hf01
ping -c 2 splunk-hf01.lab.local
```

## Key Takeaways
- `hostnamectl set-hostname` updates the persistent hostname stored in `/etc/hostname` without requiring a manual reboot.
- Adding the IP-to-FQDN mapping in `/etc/hosts` ensures reliable local name resolution for Splunk forwarders and internal lab services when external DNS is unavailable.
- `getent hosts` validates resolution through the system's Name Service Switch (NSS) configuration (`/etc/nsswitch.conf`), confirming `/etc/hosts` is consulted properly.

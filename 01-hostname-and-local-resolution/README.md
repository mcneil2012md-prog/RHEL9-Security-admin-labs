# Lab 01: Persistent Hostname & Local Name Resolution (RHEL 9)

## Objective
Configure a persistent Fully Qualified Domain Name (FQDN) and map local hostname resolution in `/etc/hosts` on Red Hat Enterprise Linux 9.9 so SIEM forwarders and internal services maintain consistent host identity without external DNS dependencies.

## Environment Specifications
* **Operating System:** Red Hat Enterprise Linux 9.9 (`Plow`)
* **Virtualization:** Oracle VirtualBox
* **Network Interface:** `enp0s3` (`10.0.2.15/24`)
* **Target Hostname / FQDN:** `splunk-hf01.lab.local` (short alias: `splunk-hf01`)

---

## Step-by-Step Execution

### 1. Identify Network Interface & IPv4 Address
Inspected active network interfaces to retrieve the VM's IPv4 address:
```bash
ip address

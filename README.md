# OpenVAS Vulnerability Scanner – Home Network Assessment

Deploying **Greenbone Community Edition (OpenVAS)** in a Proxmox VM, running unauthenticated and credentialed scans against my home network, patching what it found, and re-scanning to prove the fix.

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](LICENSE)

**Author:** Ty Iorfino · **Date:** October 2025

![Greenbone](https://img.shields.io/badge/Greenbone-Community_Edition-66c430) ![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white) ![Proxmox](https://img.shields.io/badge/Proxmox-VE_9.0-E57000?logo=proxmox&logoColor=white) ![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04_LTS-E95420?logo=ubuntu&logoColor=white)

---

## Results at a glance

| Scan | Date (UTC) | Max severity | High | Medium | Low |
|---|---|---|---|---|---|
| LAN discovery – `192.168.1.0/24`, unauthenticated | Oct 16 | 9.9 | 4 | 12 | 21 |
| Windows host – credentialed, **before** patching | Oct 17 | 9.8 | **16** | 28 | 11 |
| Windows host – credentialed, after patching | Oct 18 | 10.0 | **3** | 25 | 2 |
| Windows host – credentialed, re-check | Oct 18 | 10.0 | **4** | 26 | 1 |

- **High-severity findings on the Windows host dropped from 16 to 3–4 (about 75 %)** after applying Windows and application updates.
- The maximum score stayed critical. The findings that remain are **end-of-life components** that other applications depend on and can't be updated in place (see [Final observations](#9-final-observations)).

---

## Skills demonstrated
- Deploying a containerized security tool (Docker Compose, 18 services) on a hypervisor
- Network discovery vs. **credentialed (SMB/NTLM) scanning**, and why credentials give deeper results
- Reading CVSS-scored reports, prioritizing High/Critical findings, and verifying remediation
- Troubleshooting Windows Firewall, SMB and WMI connectivity for authenticated scans

## Lab setup

| Component | Details |
|---|---|
| Hypervisor | Proxmox VE 9.0.3 |
| Scanner VM | Ubuntu 24.04.3 LTS · 4 vCPU · ~24 GiB RAM · 60 GB qcow2 disk |
| Network | VirtIO NIC bridged on `vmbr0` to the LAN (`192.168.1.0/24`) |
| Scanner | Greenbone Community Containers (gvmd, ospd-openvas, PostgreSQL, Redis, GSA web UI) |
| Target | Windows 11 workstation on the same LAN |

```mermaid
flowchart LR
  subgraph Proxmox["Proxmox VE (pve-home)"]
    VM["Ubuntu VM<br/>Greenbone containers<br/>GSA :9392"]
  end
  VM -- "Full & Fast scan<br/>(unauthenticated)" --> LAN["Home LAN<br/>192.168.1.0/24"]
  VM -- "Credentialed scan<br/>SMB / NTLM" --> WIN["Windows 11 host"]
```

---

## Deployment steps

### 1. Create the Proxmox VM
I created a VM from the Ubuntu 24.04.3 Desktop ISO and installed it manually (no helper scripts): 4 cores, 24 GiB RAM, 60 GB disk, network bridged on `vmbr0` so it sits on the same subnet as the devices it scans.

<p align="center"><img src="images/01-proxmox-vm-hardware.png" alt="Proxmox VM hardware settings" width="700"></p>

### 2. Install Greenbone Community Edition
I followed the official [Greenbone container guide](https://greenbone.github.io/docs/latest/22.4/container/index.html), which deploys gvmd, the OpenVAS scanner, PostgreSQL, Redis and the Greenbone Security Assistant (GSA) web UI, then started everything:

```bash
docker compose up        # add -d to run in the background, then: docker compose logs -f
```
The first start takes a while because the vulnerability feeds have to download and sync.

<p align="center"><img src="images/02-docker-compose-up.png" alt="docker compose bringing up the Greenbone containers" width="700"></p>

### 3. Open the web UI and check feeds
The container setup publishes GSA on the VM's loopback address, so I opened Firefox inside the VM and went to **http://127.0.0.1:9392**. I used `ip addr show` to confirm the VM's LAN address was on the same subnet as the targets.

Before scanning, check **Administration → Feed Status**. Every feed should say *Current*, because scanning with stale feeds misses recent CVEs.

<p align="center">
  <img src="images/03-ip-addr-show.png" alt="ip addr show output" width="600">
  <img src="images/04-feed-status.png" alt="Greenbone feed status all current" width="600">
</p>

### 4. Create scan targets
Under **Configuration → Targets**:

| Target | Hosts | Purpose |
|---|---|---|
| Local LAN /24 | `192.168.1.0/24` | Discover and scan every device on the network |
| Windows-pc | single host | Deep, authenticated scan of one workstation |

<p align="center"><img src="images/05-scan-targets.png" alt="Two scan targets" width="700"></p>

### 5. Add SMB credentials for the Windows target
Under **Configuration → Credentials** I created a *Username + Password* credential (`WinAuth`) for a dedicated local account, `gvm-scan`, and attached it to the Windows target. With credentials, OpenVAS can log in and check installed software and patch levels instead of only probing open ports.

<p align="center"><img src="images/06-smb-credentials.png" alt="WinAuth SMB credential" width="700"></p>

> A dedicated scan account, rather than my everyday admin account, limits the damage if the credential is ever exposed. It also makes the scanner's activity easy to pick out in the Windows event logs.

### 6. Create and run scan tasks
Under **Scans → Tasks**, both tasks use the *Full and fast* scan config with the default scanner:

- **LAN Discovery**: the whole subnet, unauthenticated
- **Windows Scan**: the single host, using the `WinAuth` credential

I followed progress in the UI and watched the container output in the `docker compose up` terminal for errors.

<p align="center">
  <img src="images/07-task-windows-scan.png" alt="Windows Scan task" width="600">
  <img src="images/08-task-lan-discovery.png" alt="LAN Discovery task" width="600">
</p>

### 7. Review and export the reports
Under **Scans → Reports** I reviewed each finding's CVSS score, affected component and suggested fix, then exported each report as a PDF for my records.

<p align="center">
  <img src="images/09-reports-first-scans.png" alt="First scan results" width="600">
  <img src="images/10-pdf-report.png" alt="Exported PDF report" width="400">
</p>

### 8. Patch and re-scan
I worked through the High-severity findings on the Windows host, applying Windows updates and updating the affected applications. Then I re-ran the credentialed scan. High-severity findings fell from 16 to 3–4 (table at the top).

<p align="center"><img src="images/11-reports-after-patching.png" alt="Reports before and after patching" width="700"></p>

### 9. Final observations
- The remaining High and Critical findings are **end-of-life components** bundled as dependencies of other applications, so they can't be updated on their own.
- Their exposure is reduced because the affected services only listen locally. The real fix is to replace or remove the applications that depend on them, and I'm tracking that as follow-up work.
- Overall, the number of findings dropped in every severity category except Medium, which stayed about the same.

---

## Troubleshooting: getting the credentialed scan to work

**Problem:** the Windows PC didn't answer pings, Nmap or the credentialed scan, because Windows Defender Firewall blocks them by default.

**Fix:** I temporarily enabled these inbound rules in *Windows Defender Firewall with Advanced Security* (scoped to the local subnet), then **turned them off again after scanning**:

| Rule group | Protocol / ports | Why it's needed |
|---|---|---|
| File and Printer Sharing (SMB-In) | TCP 445 | SMB authentication and checks |
| File and Printer Sharing (NB-Session/Name/Datagram) | TCP 139, UDP 137–138 | NetBIOS |
| File and Printer Sharing (LLMNR-UDP-In) | UDP 5355 | Name resolution |
| File and Printer Sharing (Echo Request) | ICMPv4 / ICMPv6 | Ping / host discovery |
| Windows Management Instrumentation | TCP 135 + dynamic | WMI checks |
| Remote Service Management | RPC | Service enumeration |

<p align="center">
  <img src="images/12-firewall-wmi-rules.png" alt="WMI firewall rules" width="700">
  <img src="images/13-firewall-echo-rules.png" alt="Echo request firewall rules" width="700">
  <img src="images/14-firewall-remote-service-mgmt.png" alt="Remote service management rules" width="700">
  <img src="images/15-firewall-file-printer-sharing.png" alt="File and printer sharing rules" width="700">
</p>

Some required services were also stopped, so I started them from an elevated PowerShell:
```powershell
Start-Service -Name LanmanServer    # SMB server
Start-Service -Name Winmgmt         # WMI
Start-Service -Name RemoteRegistry  # registry checks used by credentialed scans
```

To confirm the credential worked before re-running the scan, I tested it from the scanner VM:
```bash
smbclient -L //<windows-ip> -U gvm-scan
nmap -Pn --top-ports 100 <windows-ip>
```
After these changes, ping, Nmap (135/445 open) and the SMB login all worked:

<p align="center">
  <img src="images/18-smbclient-ping-nmap.png" alt="smbclient, ping and nmap succeeding" width="700">
  <img src="images/16-smbclient-shares.png" alt="SMB shares listed" width="500">
  <img src="images/17-nmap-ports-after.png" alt="nmap open ports" width="350">
</p>

> **Hardening note:** Remote Registry, SMB and WMI rules widen the attack surface, so I only enable them during scan windows. For regular scanning, a better option is a scheduled task in Greenbone plus a Group Policy or script that opens these rules only during that window.

---

## Lessons learned
- **Credentialed scans find far more.** The unauthenticated LAN scan saw 4 High findings across the whole network, while the credentialed scan saw 16 on a single PC.
- **Patch, then verify.** The re-scan is what proves the fix. Report numbers before and after.
- **Max severity alone is misleading.** One unpatchable EOL component keeps the score at 10.0 even after a 75 % drop in High findings.
- **Firewalls block scanners by design.** Open only what you need, scope it to the subnet, and close it again afterwards.

## Next steps
- Schedule recurring scans and email alerts in Greenbone
- Scan the Linux and Proxmox hosts with SSH credentials
- Replace or remove the applications that pull in the EOL dependencies

## References
- [Greenbone Community Documentation](https://greenbone.github.io/docs/latest/)
- [Greenbone Community Containers guide](https://greenbone.github.io/docs/latest/22.4/container/index.html)
- [Proxmox VE Documentation](https://pve.proxmox.com/wiki/Main_Page)

---

## License
Text, diagrams and screenshots © 2025 Ty Iorfino, licensed under [CC BY 4.0](LICENSE). You're free to share and adapt this write-up, including commercially, as long as you give credit and link back to this repo.

Product names, logos and UI shown in screenshots belong to their respective owners.

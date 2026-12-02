# Wazuh SIEM Home Lab: Detection and Alert Triage

A single-laptop SIEM lab built to practise SOC analyst work: collecting endpoint telemetry, simulating attacker techniques, and triaging the resulting alerts as true or false positives.

**Author:** <Rakshith G S> | **Date:** December 2026 | **LinkedIn:** <https://www.linkedin.com/in/rakshith-gs-8960242a6>

---

## Goal

Build a working Wazuh deployment, feed it Windows endpoint data (including Sysmon), run safe MITRE ATT&CK simulations on my own machine, and document how each alert was investigated.

## Architecture

```
 Windows 11 host (laptop)                 VMware Workstation Pro (NAT, 192.168.183.0/24)
 ┌──────────────────────────┐             ┌────────────────────────────────────┐
 │ Wazuh agent 4.14.10      │  1514/tcp   │ Ubuntu Server 24.04 LTS VM         │
 │ Sysmon + SwiftOnSecurity │ ──────────► │ Wazuh manager + indexer + dashboard│
 │ config                   │  1515/tcp   │ (all-in-one install)               │
 └──────────────────────────┘ enrollment  │ Static IP 192.168.183.xxx          │
                                          └────────────────────────────────────┘
```

| Component | Detail |
|---|---|
| Host | Intel Core i3-1215U, 8 GB RAM, Windows 11 |
| Hypervisor | VMware Workstation Pro (personal use) |
| Wazuh server VM | Ubuntu Server 24.04 LTS, 2 vCPU, 4 GB RAM, 50 GB disk, 4 GB swap file |
| Network | VMware NAT, fixed IP set with netplan |
| Endpoint | The Windows 11 host itself (agent name `win11`) |
| Telemetry | Windows Security log, Sysmon (Microsoft-Windows-Sysmon/Operational), SCA, FIM |

The Wazuh server also reports to itself as an agent, so Linux events (sudo, SSH, PAM, CIS checks) appear alongside the Windows data.

## Setup summary

1. Created the Ubuntu Server VM in VMware and installed OpenSSH for remote access.
2. Added a swap file and extended the root logical volume to use the full 50 GB disk.
3. Installed Wazuh with the all-in-one installer (`wazuh-install.sh -a`).
4. Deployed the Windows agent from the dashboard and confirmed it showed **Active**.
5. Installed Sysmon with the SwiftOnSecurity configuration and added a `<localfile>` block for the Sysmon event channel in the agent's `ossec.conf`.
6. Set a static IP so the agent connection survives reboots.

## Problems solved along the way

| Problem | Cause | Fix |
|---|---|---|
| VM had no IP address | Adapter was set to Bridged over Wi-Fi, and the NIC was never brought up | Switched to NAT, enabled DHCP in netplan |
| SSH connection refused on port 22 | OpenSSH was not installed because the VM had no network during the Ubuntu install | Installed `openssh-server` after the network worked |
| Wazuh install failed at the dashboard step | "No space left on device": the root volume used only about 23 GB of the 50 GB disk | Extended the logical volume with `lvextend -r`, then reinstalled |
| Install rolled back at the final step | Low memory and hostname mismatch during the internal users update | Raised RAM, fixed the hostname mapping, reinstalled inside `tmux` |
| Agent could not be started | `NET START` was run in the Ubuntu session instead of Windows PowerShell | Learned to keep Linux and Windows commands separate |
| Arm VM would not power on | An Arm Windows VM cannot run on an x86 host | Deleted it and used the host as the endpoint |

## Alert investigations

Six alerts were investigated. Three were caused by normal activity and three by my own simulations.

### False positives (benign activity)

| Rule | Level | Description | MITRE | Evidence | Verdict |
|---|---|---|---|---|---|
| 92205 | 9 | PowerShell process created an executable file in the Windows root folder | n/a | Fired in a burst at about 13:02, when I reinstalled Sysmon from PowerShell. *(Confirm with `targetFilename` and `commandLine`.)* | False positive: Sysmon installer copying its binary |
| 92031 | 3 | Discovery activity executed | T1087 | Command line matched the `whoami` and `net user` commands I ran | Benign: my own commands |
| 92307 | 3 | Evidence of new service creation found in registry | T1543.003 | Written by `services.exe`; ImagePath was `C:\Program Files\McAfee\wps\...\dad\...\mc-dad.exe`, inside the vendor install directory. *(Add signature result: Valid / signer.)* | False positive: antivirus registering its own scheduled-task service |

### True positives (simulated attacks)

| Simulated technique | Rule | Level | Detected as | Notes |
|---|---|---|---|---|
| Create local account (T1136.001) | 60109 | 8 | T1098, Account Manipulation | From the Windows Security log. Wazuh's mapping differs from the technique I simulated. |
| Registry Run key persistence (T1547.001) | 92302 | 6 | T1547.001 | Sysmon Event 13 detection; fired within a minute of the registry write |
| PowerShell discovery and execution (T1087, T1059.001) | 92033 | 3 | T1087, T1059.001 | Discovery spawned via PowerShell; low level because discovery alone is common |

All test artefacts (user account, Run key entry, scheduled task) were deleted after each test.

### Detection gaps


After running simulated attacks (Atomic Red Team on the Windows 11 endpoint, SSH password guessing against the Ubuntu manager), I compared what I executed against what Wazuh actually alerted on. The goal was to find where detection is strong, where it is weak, and what to improve.

**Lab:** Wazuh 4.x on Ubuntu (manager, 192.168.183.xx) · Windows 11 agent `win11` (agent 001, 192.168.183.1) with Sysmon · Test window: Nov 20-25, 2026

### 1. Coverage Matrix

| # | Technique Simulated | MITRE ID | Tactic | Wazuh Rule | Level | Result |
|---|---|---|---|---|---|---|
| 1 | Registry Run Key persistence (`reg.exe` adding `AtomicTest`) | T1547.001 | Persistence, Privilege Escalation | 92302 | 6 | Detected |
| 2 | Account discovery via PowerShell | T1087, T1059.001 | Discovery, Execution | 92033 | 3 | Detected, low severity |
| 3 | Discovery commands (`net user`, etc.) | T1087 | Discovery | 92031 | 3 | Detected, low severity |
| 4 | PowerShell dropping executable in Windows root | n/a | Execution | 92205 | 9 | Detected (fired repeatedly) |
| 5 | User account added/changed | T1098 | Persistence | 60109 | 8 | Detected |
| 6 | SSH password guessing (`fakeuser1-6`) | T1110.001, T1021.004 | Credential Access | (SSH brute-force rules) | 5 | Detected |
| 7 | SSH brute force (threshold reached) | T1110 | Credential Access | (correlation rule) | 10 | Detected |
| 8 | Lateral tool transfer | T1570 | Lateral Movement | TODO: rule ID | 6 | Detected |


### 2. Gaps Identified

**Severity gaps**
- Discovery activity (rules 92031, 92033) fires at level 3, so it is logged but would not stand out in a triage queue. Account discovery followed by persistence is a common attack chain, but nothing links them.
- Registry Run Key persistence only reaches level 6, even though it is a classic persistence method.

**Correlation gaps**
- Each alert fires on its own. Nothing raises severity when discovery (T1087), execution (T1059.001) and persistence (T1547.001) occur on the same host within a short window.
- SSH attempts produced many separate level-5 alerts. Only the final threshold event reached level 10.

**Noise / false-positive gaps**
- Legitimate Microsoft EdgeUpdate loading `taskschd.dll` appears in Sysmon results.
- Rule 92307 (new service creation in registry) matched a McAfee scheduled task, which is a benign vendor service. An unfiltered rule like this buries real alerts.

**Visibility gaps**
- The SSH brute-force alerts came from agent `000` (the manager itself), not from an enrolled endpoint, so remote Linux hosts are not yet covered.
- Detection depends on the Sysmon config. Event types not enabled in the config produce no telemetry.
- TODO: confirm the lateral movement (T1570) alert source and whether file-transfer events from other hosts are visible.

**Response gaps**
- Alerts are only logged. There is no email alert (`rule.mail: false`) and no Active Response, so nothing blocks the attacker IP or isolates the host.

**Not yet tested**
- Credential dumping (T1003), defense evasion (T1562, T1070), and C2/exfiltration have not been simulated, so their coverage is unknown. Absence of alerts here means untested, not safe.

## What I learned

- Reading an alert means checking the process, its parent, the command line and the signature, not just the rule name.
- The same rule can be benign or malicious depending on who ran it and why.
- A SIEM's MITRE mapping reflects how each rule was written, so it can differ from the technique you set out to simulate.
- Most raw events never become alerts, so searching both the archives and alerts indexes matters.
- Configuration assessment (CIS benchmarks) is a separate source of findings: the Windows host scored below 30% and the Ubuntu VM 47% on the first scan.

## Next steps

- Fix a handful of failing Ubuntu CIS checks and re-scan to show the score improving.
- Test SSH brute-force detection against the Ubuntu VM.
- Try a Wazuh active response rule.
- Add a second endpoint once more RAM is available.

## Tools

Wazuh 4.14, Sysmon, Ubuntu Server 24.04, VMware Workstation Pro, Windows 11, MITRE ATT&CK.

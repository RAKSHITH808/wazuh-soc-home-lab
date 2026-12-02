# Wazuh SOC Home Lab | Detection & Alert Triage

![Platform](https://img.shields.io/badge/SIEM-Wazuh-1677B8) ![Endpoint](https://img.shields.io/badge/Endpoint-Windows%2011-555) ![Status](https://img.shields.io/badge/Status-ongoing-orange)

A single-laptop security monitoring lab focused on SOC L1 workflows: endpoint telemetry, alert triage, MITRE ATT&CK mapping and detection coverage assessment.

**Author:** Rakshith G S · **Project period:** October–December 2026 · [LinkedIn](https://www.linkedin.com/in/rakshith-gs-8960242a6)

## Project highlights

- Deployed an all-in-one Wazuh environment on Ubuntu Server using VMware.
- Connected a Windows endpoint and integrated Sysmon telemetry.
- Investigated account changes, registry persistence, PowerShell discovery and SSH authentication alerts.
- Documented installation failures, troubleshooting and unresolved detection gaps.

## Architecture

```mermaid
flowchart LR
    A[Windows 11 host: Wazuh agent + Sysmon] -->|1514 TCP events| B
    A -.->|1515 TCP enrollment| B
    subgraph VM[Ubuntu VM / VMware NAT]
      B[Wazuh manager] --> C[Wazuh indexer]
      C --> D[Wazuh dashboard]
      E[Local Linux logs] --> B
    end
```

| Component | Lab configuration |
|---|---|
| Host | Intel Core i3-1215U, 8 GB RAM, Windows 11 |
| VM | Ubuntu Server 24.04 LTS, 2 vCPU, 4 GB RAM, 50 GB disk, 4 GB swap |
| Network | VMware NAT; static manager IP |
| Agent | Windows agent 4.14.10, `win11` |
| Telemetry | Windows Security, Sysmon, local Linux authentication logs; SCA and FIM configured/reported in lab notes |

The manager's local events use agent ID `000`; the Windows endpoint uses `001`.

## Detection results

| Activity | Rule | Level | Observed result |
|---|---:|---:|---|
| Account change | 60109 | 8 | Alert observed; T1098 mapping |
| Registry Run key | 92302 | 6 | Alert observed; T1547.001 |
| PowerShell discovery | 92033 | 3 | Alert observed; T1087 / T1059.001 |
| SSH password guessing / brute force | Not captured | 5 / 10 | Alerts observed on manager |
| Executable creation by PowerShell | 92205 | 9 | Alert observed; benign explanation pending |
| Discovery commands | 92031 | 3 | Reported benign test activity |
| Service creation | 92307 | 3 | Suspected benign vendor activity; verification pending |
| Lateral tool transfer | Not captured | 6 | T1570 mapping visible; source and test correlation unconfirmed |

### Featured evidence: registry persistence

![Wazuh rule 92302 and MITRE T1547.001](screenshots/investigation/registry-persistence.png)

The alert identifies a registry Run key technique. The lab notes associate it with an authorized test. Rule severity is not the same as business impact.

## Documentation

| Section | Contents |
|---|---|
| [Deployment](docs/deployment.md) | Environment, installation and verification |
| [Troubleshooting](docs/troubleshooting.md) | Errors, fixes and evidence |
| [Alert investigations](investigations/README.md) | Case-by-case triage and evidence |
| [Detection coverage](docs/detection-coverage.md) | Observed results, gaps and roadmap |
| [Configuration example](configuration/sysmon-eventchannel.xml) | Minimal agent collection example |
| [Validation commands](commands/validation.md) | Windows and Linux checks |
| [Evidence index](screenshots/README.md) | Screenshot provenance and limitations |

## Skills demonstrated

SIEM configuration · Windows and Linux monitoring · Sysmon · log analysis · alert triage · MITRE ATT&CK · troubleshooting · technical documentation

## Limitations and next steps

Verify suspected benign alerts, capture missing rule IDs, validate syslog forwarding, review correlation and active response, and add a second endpoint when resources permit. Scheduled task and encoded PowerShell detection remain unverified in the supplied evidence.

## Responsible use

This project documents authorized tests on systems owned or controlled by the author. Screenshots are selected excerpts, not complete forensic records. No credentials or full configuration backups are intended for publication.

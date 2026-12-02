# Alert evidence

These screenshots show Wazuh alert metadata from the lab. They do not independently establish the origin or intent of every event.

## Account change
Rule 60109, level 8, T1098. The exact account action requires the underlying Windows event.

![Account change](../screenshots/investigation/account-change-rule-60109.png)

## Registry persistence
Rule 92302, level 6, T1547.001; Sysmon Event 13 rule group.

![Registry persistence](../screenshots/investigation/registry-persistence-rule-92302.png)

## PowerShell discovery
Rule 92033, level 3, T1087 and T1059.001.

![PowerShell discovery](../screenshots/investigation/powershell-discovery-rule-92033.png)

## SSH authentication
Agent 000 shows level 5 password guessing alerts and a level 10 brute-force alert. Exact rule IDs remain to be verified.

![SSH alerts](../screenshots/investigation/ssh-password-guessing-alerts.png)

## Lateral tool transfer
Level 6, T1570 mapping visible. Rule ID, source and actual transfer remain unconfirmed.

![Lateral tool transfer](../screenshots/investigation/lateral-tool-transfer-mapping.png)

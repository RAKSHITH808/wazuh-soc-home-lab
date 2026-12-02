# Validation commands

[Back to project](../README.md)

These are reference checks, not a verbatim command history. Replace the example manager address with the actual lab address.

## Windows PowerShell

```powershell
Get-Service WazuhSvc
$Manager = '192.168.183.131'
Test-NetConnection $Manager -Port 1514
Test-NetConnection $Manager -Port 1515
Get-WinEvent -LogName 'Microsoft-Windows-Sysmon/Operational' -MaxEvents 5
```

## Ubuntu terminal

```bash
ip -br addr
ip route
df -h
lsblk
free -h
sudo systemctl status wazuh-manager wazuh-indexer wazuh-dashboard
sudo tail -n 20 /var/ossec/logs/alerts/alerts.json
sudo systemctl status rsyslog
sudo rsyslogd -N1
sudo ss -luntp
sudo ls -l /var/log/wazuh-forwarded-alerts.log
```

The final path is the expected custom destination from the lab notes, not a default Wazuh path. A missing file requires further troubleshooting. Avoid publishing raw log output containing identifiers or secrets.

# Project 01.2 – Suspicious PowerShell Execution

## Objective
To monitor PowerShell process execution using Sysmon and Wazuh and understand how process creation events can be investigated.

## Lab Environment
- Windows 11 Endpoint
- Ubuntu Wazuh Server
- Wazuh SIEM
- Sysmon

## Procedure
1. Verified that the Wazuh Agent and Sysmon services were running.
2. Executed a harmless PowerShell test command:
   `powershell.exe -NoProfile -Command "Write-Output 'SOC-LAB-PowerShell-Test'"`
3. Checked the Sysmon Operational event log for Event ID 1 (Process Creation).
4. Reviewed the active Sysmon configuration.
5. Checked the Wazuh Dashboard for the collected event.

## Findings
- Wazuh Agent service was running.
- Sysmon service was running.
- The PowerShell test command executed successfully.
- Event ID 1 was not initially returned by the Sysmon event-log query.
- Further verification of Sysmon logging and Wazuh event collection was required.

## Conclusion
This exercise provided practical experience with PowerShell process execution monitoring and Sysmon configuration checks. It also highlighted the importance of verifying endpoint event collection before investigating events through a SIEM.

## Tools Used
- Sysmon
- Wazuh
- Windows PowerShell
- Windows Event Viewer

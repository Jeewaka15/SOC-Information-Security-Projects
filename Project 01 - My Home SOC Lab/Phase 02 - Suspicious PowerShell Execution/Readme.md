# Project 01.2 – Suspicious PowerShell Execution

## 🎯 Objective

To monitor PowerShell process execution using Sysmon and Wazuh and understand how process creation events can be investigated.

## 🖥️ Lab Environment

- Windows 11 Endpoint
- Ubuntu Wazuh Server
- Wazuh SIEM
- Sysmon

## 🔧 Procedure

1. Verified that the Wazuh Agent and Sysmon services were running.


   ![First Image](https://github.com/Jeewaka15/SOC-Information-Security-Projects/blob/5922ead116e7aafac77add3e32292e679fb7c1e7/Project%2001%20-%20My%20Home%20SOC%20Lab/Phase%2002%20-%20Suspicious%20PowerShell%20Execution/Evidence/1%20-%20Wazuh%20and%20Sysmon%20service%20Running.PNG)
   
---


2. Executed a harmless PowerShell test command:
   `powershell.exe -NoProfile -Command "Write-Output 'SOC-LAB-PowerShell-Test'"`

   
   ![Second Image](https://github.com/Jeewaka15/SOC-Information-Security-Projects/blob/5922ead116e7aafac77add3e32292e679fb7c1e7/Project%2001%20-%20My%20Home%20SOC%20Lab/Phase%2002%20-%20Suspicious%20PowerShell%20Execution/Evidence/2%20-%20PowerShell%20test%20command%20and%20output.PNG)
      
---

 
3. Checked the Sysmon Operational event log for Event ID 1 (Process Creation).

4. Reviewed the active Sysmon configuration.

5. Checked the Wazuh Dashboard for the collected event.

   ![Third Image](https://github.com/Jeewaka15/SOC-Information-Security-Projects/blob/5922ead116e7aafac77add3e32292e679fb7c1e7/Project%2001%20-%20My%20Home%20SOC%20Lab/Phase%2002%20-%20Suspicious%20PowerShell%20Execution/Evidence/3%20-%20Event%20visible%20in%20Wazuh%20Dashboard.PNG)
      
---


   ![Fourth Image](https://github.com/Jeewaka15/SOC-Information-Security-Projects/blob/5922ead116e7aafac77add3e32292e679fb7c1e7/Project%2001%20-%20My%20Home%20SOC%20Lab/Phase%2002%20-%20Suspicious%20PowerShell%20Execution/Evidence/4%20-%20Expanded%20event%20investigation%20details.PNG)
      
---

   
## 🔍 Investigation Process

- Wazuh Agent service was running.
- Sysmon service was running.
- The PowerShell test command executed successfully.
- Event ID 1 was not initially returned by the Sysmon event-log query.
- Further verification of Sysmon logging and Wazuh event collection was required.

## 📝 Conclusion

This exercise provided practical experience with PowerShell process execution monitoring and Sysmon configuration checks. It also highlighted the importance of verifying endpoint event collection before investigating events through a SIEM.

## 🛠️ Tools Used
- Sysmon
- Wazuh
- Windows PowerShell
- Windows Event Viewer

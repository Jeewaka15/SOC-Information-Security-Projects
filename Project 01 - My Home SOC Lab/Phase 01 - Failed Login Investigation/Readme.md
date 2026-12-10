# Project 01.1 – Failed Login Investigation

## 📌 Overview

This project focuses on investigating failed Windows login attempts using Wazuh SIEM and Windows Security Event Logs.

The objective is to identify failed authentication attempts, analyse relevant event information, investigate possible brute-force activity, and determine whether the observed activity is suspicious or legitimate.

## 🎯 Objectives

- Understand Windows Security Event ID 4625.
- Monitor failed login attempts using Wazuh.
- Identify affected user accounts.
- Analyse source IP addresses and logon types.
- Investigate authentication failure patterns.
- Correlate failed and successful login events.
- Check for account lockout events.
- Document investigation findings.

## 🖥️ Lab Environment

| Component | Configuration |
|---|---|
| SIEM | Wazuh |
| Server OS | Ubuntu 24.04 |
| Endpoint OS | Windows 11 |
| Endpoint Agent | WIN11-ENDPOINT |
| Endpoint IP | 10.10.10.4 |
| Server IP | 10.10.10.6 |
| Log Source | Windows Security Event Log |

## 🔧 Configuration

Windows Security event collection was enabled in the Wazuh agent configuration.

Configuration added to `ossec.conf`:

```xml
<localfile>
    <location>Security</location>
    <log_format>eventchannel</log_format>
</localfile>
```

The existing Sysmon event collection configuration was retained.

The Wazuh agent was restarted after updating the configuration.

## 🔍 Investigation Process

### 1. Verify Windows Security Logging

Checked whether the Windows Security event log was enabled.

### 2. Identify Failed Login Events

![First Image](https://github.com/Jeewaka15/SOC-Information-Security-Projects/blob/66c90a47c67596f03df460f7acd443d71077ba10/Project%2001%20-%20My%20Home%20SOC%20Lab/Phase%2001%20-%20Failed%20Login%20Investigation/Evidence/Identifying%20Failed%20Login%20Events.PNG)

Used PowerShell to retrieve Event ID 4625.

```powershell
Get-WinEvent -FilterHashtable @{
    LogName = 'Security'
    Id = 4625
} -MaxEvents 5
```

### 3. Investigate Events in Wazuh

![Second Image](https://github.com/Jeewaka15/SOC-Information-Security-Projects/blob/66c90a47c67596f03df460f7acd443d71077ba10/Project%2001%20-%20My%20Home%20SOC%20Lab/Phase%2001%20-%20Failed%20Login%20Investigation/Evidence/Read%20%20a%20Event.PNG)

Used Wazuh Threat Hunting with the following query:

```text
data.win.system.eventID: "4625"
```

### 4. Analyse Authentication Details

![Third Image](https://github.com/Jeewaka15/SOC-Information-Security-Projects/blob/66c90a47c67596f03df460f7acd443d71077ba10/Project%2001%20-%20My%20Home%20SOC%20Lab/Phase%2001%20-%20Failed%20Login%20Investigation/Evidence/Checking%20TargetUser%20and%20LogonType.PNG)

Investigated the following fields:

- Target username
- Source IP address
- Logon type
- Authentication package
- Failure status
- Process name

### 5. Investigate Failed Login Frequency

Grouped failed login events by target username and examined their timestamps.

### 6. Correlate Successful Logons

![Fourth Image](https://github.com/Jeewaka15/SOC-Information-Security-Projects/blob/66c90a47c67596f03df460f7acd443d71077ba10/Project%2001%20-%20My%20Home%20SOC%20Lab/Phase%2001%20-%20Failed%20Login%20Investigation/Evidence/Successfull%20Logins.PNG)

Investigated Windows Event ID 4624 to identify successful logon activity.

### 7. Check Account Lockout Events

Checked Event ID 4740 for account lockout evidence.

## 📊 Investigation Findings

Based on the collected evidence:

| Investigation Item | Finding |
|---|---|
| Failed login Event ID | 4625 |
| Total observed failures | 8 |
| Administrator failures | 7 |
| fortrex failures | 1 |
| Source IP | ::1 |
| Main process | consent.exe |
| Observed logon types | 2 and 11 |
| Successful SYSTEM logons | Type 5 |
| Account lockout Event ID 4740 | No events found |

## 🧠 Analysis

The seven Administrator failures originated from the local machine using the IPv6 loopback address `::1`.

The events were associated with:

`C:\Windows\System32\consent.exe`

The timestamps showed that the failures occurred within a short period.

Successful SYSTEM logons were also observed through `services.exe`, using Logon Type 5.

No account lockout events (Event ID 4740) were found during the checked 24-hour period.

The collected evidence is consistent with local authentication/UAC activity. No confirmed remote brute-force activity was identified.

## 📝 Conclusion

The investigation demonstrated how Windows failed authentication events can be collected, monitored, and analysed through Wazuh SIEM.

The observed events did not provide sufficient evidence to confirm a brute-force attack.

This project improved practical understanding of Windows Security logs, authentication monitoring, event correlation, and SOC investigation procedures.

## 🛠️ Skills Practiced

- SIEM Monitoring
- Windows Event Log Analysis
- PowerShell
- Authentication Investigation
- Event Correlation
- Security Alert Triage
- Incident Documentation


## ⚠️ Disclaimer

This investigation was performed in my own authorized virtual cybersecurity lab for educational and defensive security purposes.

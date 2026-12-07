# Active Directory Security Monitoring Lab

## Overview

This lab extends my previous Active Directory and Wazuh environments to monitor and investigate security threats within a Windows domain.

Group Policy and Sysmon were used to improve visibility into authentication activity, account changes, and process execution. Security events were collected and analyzed through Wazuh to identify suspicious activity.

The project focuses on testing detection capabilities and investigating three simulated security incidents:
- Password spraying
- Unauthorized privilege escalation
- Suspicious PowerShell execution
  
Each scenario was used to evaluate the available security logs, validate detection rules, and identify evidence of potentially malicious activity.

## Lab Architecture

The lab consists of three virtual machines running in VMware Workstation Pro:

- **Wazuh Server (Ubuntu Server):** Centralized log collection, security monitoring, and event analysis.
- **DC01 (Windows Server 2022):** AD DS and DNS.
- **WIN11-01 (Windows 11 Pro):** Workstation joined to the corp.woof.test domain.


## Environment Configuration

**1. Wazuh Agents**

Wazuh agents were installed on DC01 and WIN11-01. Separate agent groups for domain controllers and workstations allow for centralized management of log collection settings based on their respective roles.

Domain controllers generate additional security events, such as Kerberos authentication failures and modifications to Active Directory objects, that are not generated on workstations. Separating the agents into groups allows different monitoring configurations to be applied without having to configure each endpoint individually.

<img width="1548" height="644" alt="01-adsm-agents" src="https://github.com/user-attachments/assets/771ef3a1-8a63-47cb-87ca-6fdffa083c41" />

WIN11-01 had a different hostname in my previous lab. To update the agent name in Wazuh, I removed the existing agent registration, cleared the authentication key from the `client.keys` file, and registered the agent under the new hostname.

**2. Group Policy**

Separate Group Policy Objects (GPOs) were created for domain controllers and workstations since each system has different logging requirements.

Advanced Audit Policy settings enable logging for successful and failed logons, changes to user accounts and security groups, and process creation. PowerShell logging provides additional visibility into the commands and scripts being executed on each system.

<img width="551" height="1006" alt="02-adsm-group-policy" src="https://github.com/user-attachments/assets/e31bd1d4-6947-4571-a5a4-b8aca880536e" />


During testing, WIN11-01 was receiving the GPO, but several audit settings were not being applied. As a result, process creation events (Event ID 4688) were not being generated. 

To troubleshoot the issue, I reviewed the applied GPOs (gpresult), verified the audit policy settings on both systems (auditpol), and checked the Wazuh agent configuration (ossec.conf). Restarting WIN11-01 resolved the issue, and subsequent testing confirmed that process creation events were being generated and collected in Wazuh.



**3. Log Collection**

Sysmon on WIN11-01 uses the SwiftOnSecurity configuration file to reduce unnecessary logging and capture events that are more useful for security monitoring.

The Wazuh agent groups collect logs from different Windows event channels based on what needs to be monitored on each system:

- Security: Login attempts and changes to user accounts and security groups.
- PowerShell Operational: PowerShell commands and scripts.
- Directory Service: Active Directory service activity on the domain controller.
- Sysmon Operational: Process creation, network connections, and monitored file and registry changes.
- Windows Defender Operational: Antivirus activity and malware detections.
  
<img width="713" height="495" alt="03-agent-config" src="https://github.com/user-attachments/assets/846097c2-b04a-4bcb-be90-52a698c90297" />


Archive indexing was enabled in Wazuh to allow all collected events to be searched and reviewed during investigations, regardless of whether they triggered an alert.


**4. Security Event Validation**

To verify the configuration, I tested successful and failed login attempts, made changes to domain accounts and security groups, and ran several PowerShell commands.

Searching for the corresponding events in Wazuh confirmed that logs from both systems were being collected and indexed.

<img width="1587" height="972" alt="04-search-events" src="https://github.com/user-attachments/assets/2b729900-3d61-46ba-adb4-53a57555ba0b" />


**5. Wazuh Dashboard**

A custom Wazuh dashboard provides a central view of domain security activity, including:

- Successful and failed logons
- Failed logons by user account
- Security group membership changes
- PowerShell activity

The dashboard makes it easier to identify unusual activity that may require further investigation.

<img width="2235" height="923" alt="05-adsm-dashboard" src="https://github.com/user-attachments/assets/a705c0f2-3a93-4b23-9f94-bd2e2210605f" />


## Incident Investigations

### Investigation 1 — Password Spraying

**Incident Summary**

- Incident: Simulated password spraying attack
- Detection Source: Wazuh — Rule 100103
- MITRE ATT&CK: T1110.003 — Password Spraying
- Target: Active Directory domain accounts
- Classification: True Positive

**Scenario**

The simulation involved attempting to log in to multiple domain accounts using the same incorrect password. Rather than trying multiple passwords against a single account, password spraying targets multiple accounts to reduce the chances of triggering account lockouts.

**Detection and Investigation**

Two custom Wazuh rules work together to detect password spraying:

- `100102` — Detects Kerberos pre-authentication failures (Event ID 4771) caused by incorrect passwords (failure code 0x18).
- `100103` — Correlates five authentication failures from the same source IP address across different usernames within 120 seconds.

Reviewing the authentication events in Wazuh confirmed that the failures originated from the same IP address and targeted multiple domain accounts.

**Detection Validation**

To make sure the rule worked as intended, I tested three different scenarios:
- Failed login attempts across five different accounts triggered an alert.
- Repeated failed login attempts against a single account did not trigger a password spraying alert.
- Failed login attempts below the configured threshold did not trigger a password spraying alert.
  
The rule worked as expected in all three scenarios.

**Remediation**

The domain password and account lockout policies were updated to improve protection against password-based attacks.

- Minimum password length: Increased from 7 to 16 characters.
- Account lockout threshold: 10 failed attempts.
- Account lockout duration: 15 minutes.
- Account lockout observation window: 15 minutes.

Testing the updated policies confirmed that account lockout and unlock events (Event IDs 4740 and 4767) were collected in Wazuh.

**Recommendations**

- Implement MFA where supported.
- Monitor authentication failures across multiple accounts.
- Investigate successful logons following suspicious authentication failures.
- Fine-tune detection thresholds and account lockout policies to reduce security risks while minimizing disruptions to legitimate users.

Account lockout policies alone are not enough to prevent password spraying, since attackers can spread out login attempts to remain below the lockout threshold.

# 03 — Active Directory Security Monitoring Lab
Security Auditing, Detection Engineering, Incident Investigation
## Overview

With centralized identity management established at Woof Technologies, additional security monitoring was needed to identify suspicious authentication activity, unauthorized account changes, and potentially malicious process execution.

This project integrates the existing Active Directory infrastructure with Wazuh to establish centralized security auditing and monitoring within the Windows domain.

Group Policy and Sysmon were used to improve visibility into authentication activity, account changes, and process execution. Security events were collected and analyzed through Wazuh to support threat detection and investigation.

A simulated password spraying attack was used to validate custom detection rules, investigate suspicious authentication activity, and evaluate domain authentication controls.

## Lab Architecture

The security monitoring environment consists of three virtual machines running in VMware Workstation Pro:

- **Wazuh Server (Ubuntu Server):** Centralized log collection, security monitoring, and event analysis.
- **DC01 (Windows Server 2022):** AD DS and DNS.
- **WIN11-01 (Windows 11 Pro):** Workstation joined to the corp.woof.test domain.


## Environment Configuration

**1. Wazuh Agents**

Wazuh agents were deployed on DC01 and WIN11-01 and organized into separate agent groups based on their system roles.

Domain controllers and workstations have different monitoring requirements. Domain controllers provide visibility into domain authentication and directory changes, while workstations provide visibility into local authentication, process execution, and endpoint activity.

Separate agent groups allow log collection settings to be managed centrally based on system roles without configuring each system individually.

<img width="1548" height="644" alt="01-adsm-agents" src="https://github.com/user-attachments/assets/771ef3a1-8a63-47cb-87ca-6fdffa083c41" />

After the workstation hostname changed to WIN11-01, I removed the previous Wazuh agent registration, cleared the existing authentication key from client.keys, and registered the agent under its updated hostname.

**2. Group Policy**

Separate Group Policy Objects were created for domain controllers and workstations to standardize security auditing based on their respective monitoring requirements.

Advanced Audit Policy settings were configured to record successful and failed authentication attempts, account management activity, security group changes, and process creation. PowerShell logging provides additional visibility into script execution.

<img width="551" height="1006" alt="02-adsm-group-policy" src="https://github.com/user-attachments/assets/e31bd1d4-6947-4571-a5a4-b8aca880536e" />


WIN11-01 was receiving the assigned GPO, but several audit settings were not being applied. As a result, process creation events (Event ID 4688) were not being generated.

To isolate the issue, I checked the following:
- gpresult — Confirmed that the workstation received the GPO.
- auditpol — Verified the effective audit policy settings.
- ossec.conf — Reviewed the Wazuh agent's event collection configuration.
  
After restarting WIN11-01, process creation events were generated and collected in Wazuh.

This demonstrated the importance of verifying effective audit settings and actual event generation rather than relying solely on successful Group Policy application.


**3. Log Collection**

Sysmon on WIN11-01 uses the SwiftOnSecurity configuration to filter events and prioritize system activity relevant to security monitoring.

Wazuh agent groups were configured to collect logs from different Windows event channels based on the monitoring requirements of each system:

- Security: Login attempts and changes to user accounts and security groups.
- PowerShell Operational: PowerShell commands and scripts.
- Directory Service: Active Directory service activity on the domain controller.
- Sysmon Operational: Process creation, network connections, and monitored file and registry changes.
- Windows Defender Operational: Antivirus activity and malware detections.
  
<img width="713" height="495" alt="03-agent-config" src="https://github.com/user-attachments/assets/846097c2-b04a-4bcb-be90-52a698c90297" />

Archive indexing was enabled in Wazuh to allow collected security events to be searched even when they did not trigger alerts. This provides additional evidence during investigations and helps identify potential detection gaps. However, archive indexing also increases storage requirements.

In production, event collection and retention policies should balance investigative visibility, storage capacity, and organizational security requirements.

**4. Security Event Validation**

To verify the configuration, I tested successful and failed login attempts, made changes to domain accounts and security groups, and ran several PowerShell commands.

Searching for the corresponding events in Wazuh confirmed that logs from both systems were being collected and indexed.

- 4624 — Successful logon.
- 4625 — Failed logon.
- 4688 — Process creation.
- 4728 / 4729 — Global security group membership changes.
- 4732 / 4733 — Local security group membership changes.
- 4756 / 4757 — Universal security group membership changes.
- 4104 — PowerShell script block logging.

<img width="1587" height="972" alt="04-search-events" src="https://github.com/user-attachments/assets/2b729900-3d61-46ba-adb4-53a57555ba0b" />

Validating event generation and collection helps identify monitoring gaps before relying on the collected data for threat detection and incident investigation.

**5. Wazuh Dashboard**

A custom Wazuh dashboard was developed to provide centralized visibility into domain authentication activity, security group changes, and PowerShell execution. These visualizations help security analysts identify unusual authentication patterns, unexpected privilege changes, and PowerShell activity that may require further investigation.

The dashboard includes:
- Successful and failed logons.
- Failed logons by user account.
- Security group membership changes.
- PowerShell activity.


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

A password spraying attack was simulated to evaluate the organization's ability to detect repeated authentication failures across multiple domain accounts. The simulation involved attempting to authenticate against multiple domain accounts using the same incorrect password.

Unlike traditional brute-force attempts targeting a single account, password spraying distributes authentication attempts across multiple accounts to reduce the likelihood of triggering account lockout policies.

**Detection and Investigation**

Two custom Wazuh rules were developed to correlate suspicious authentication activity across multiple domain accounts:

- 100102 — Correlates repeated Kerberos authentication failures associated with incorrect passwords.
- 100103 — Correlates five authentication failures from the same source IP address involving different usernames within 120 seconds.
  
Reviewing the authentication events in Wazuh confirmed that the failures originated from the same IP address and targeted multiple domain accounts.

**Detection Validation**

The detection rule was tested against three authentication scenarios to evaluate its behavior under both expected alert and non-alert conditions.
- Failed login attempts across five different accounts triggered an alert.
- Repeated failed login attempts against a single account did not trigger a password spraying alert.
- Failed login attempts below the configured threshold did not trigger a password spraying alert.
  
The rule produced the expected results in all three test scenarios. Additional testing would be required to evaluate detection behavior when authentication attempts involve repeated usernames across multiple accounts.

**Remediation**

Following the investigation, the domain password and account lockout policies were updated to strengthen authentication controls and limit repeated password attempts.

- Minimum password length: Increased from 7 to 16 characters.
- Account lockout threshold: 10 failed attempts.
- Account lockout duration: 15 minutes.
- Account lockout observation window: 15 minutes.
  
Testing the updated policies confirmed that account lockout and unlock events (Event IDs 4740 and 4767) were collected in Wazuh. These events provide additional visibility into account lockout activity and subsequent account recovery.

**Recommendations**

- Implement MFA where supported.
- Monitor authentication failures across multiple accounts.
- Investigate successful logons following suspicious authentication failures.
- Adjust detection thresholds and account lockout policies to reduce security risks while minimizing disruptions to legitimate users.
  
Account lockout policies alone are not sufficient to prevent password spraying because attackers can distribute login attempts across multiple accounts while remaining below individual account lockout thresholds.

Centralized authentication monitoring and additional authentication controls are needed to address this risk.

## Project Outcomes and Production Considerations

The integration of Active Directory and Wazuh establishes centralized security monitoring for the identity infrastructure of Woof Technologies.

Group Policy, Sysmon, and role-specific log collection provide visibility into authentication activity, account management, security group changes, and process execution.

Testing confirmed that security events could be generated, collected, indexed, and reviewed in Wazuh. The password spraying simulation also demonstrated the importance of correlating authentication activity across multiple accounts rather than evaluating individual failed logons in isolation.

In production, monitoring configurations, log retention policies, and detection rules would need to be adjusted based on normal authentication patterns, system roles, log volume, and organizational security requirements.

The next project builds on the existing infrastructure by establishing structured IT support operations, incident management, and resource access workflows using ServiceNow.


# Project 03 — Windows Security & Active Directory Investigation

## 1. Project Overview

This project demonstrates a hands-on Security Operations Center (SOC) investigation using Active Directory, Windows Security Event Logs, and Wazuh SIEM within an isolated VirtualBox environment.

The objective is to simulate, monitor, investigate, and document Windows authentication and selected Active Directory security activities from the perspective of a Tier 1 SOC Analyst.

Rather than focusing solely on Active Directory administration, this project emphasizes security monitoring, event analysis, SIEM alert validation, evidence collection, and structured investigation documentation.

The project is developed incrementally, with investigation findings and supporting evidence documented as each activity is completed and validated.
## 2. Project Objectives

- Deploy a Windows Server 2022 Active Directory Domain Controller.
- Configure an Active Directory domain and organizational structure.
- Create and manage domain users and security groups.
- Monitor and analyze Windows Security Event Logs.
- Configure and validate Windows authentication auditing.
- Forward Domain Controller security events to Wazuh SIEM.
- Investigate successful and failed authentication attempts.
- Develop the ability to investigate account management and privilege-related events.
- Correlate Windows Security event evidence with SIEM data.
- Document findings using a structured SOC investigation methodology.

These objectives define the project's investigation scope. Additional event investigations will be documented as they are completed and validated.

## 3. Lab Environment

| **Component** | **Configuration** |
| --- | --- |
| Virtualization | Oracle VirtualBox |
| Internal Network | `SOC-LAB-LAN` |
| Network Range | `192.168.56.0/24` |
| Domain | `soclab.test` |
| NetBIOS Domain | `SOCLAB` |
| Domain Controller | `AD-DC01` |
| Domain Controller OS | Windows Server 2022 |
| Domain Controller IP | `192.168.56.20` |
| SIEM Platform | Wazuh |
| Wazuh Manager Hostname | `wazuh-server` |
| Wazuh Server OS | Ubuntu Server 24.04.5 LTS |
| Wazuh Manager IP | `192.168.56.10` |
| Wazuh Agent ID | `004` |

## 4. Lab Architecture

The investigation environment uses an isolated VirtualBox internal network named `SOC-LAB-LAN`.

**Network:** `192.168.56.0/24`

```text
             Isolated VirtualBox Environment
                       SOC-LAB-LAN
                    192.168.56.0/24
                            |
             +--------------+--------------+
             |                             |
      Windows Server 2022             Ubuntu Server
          AD-DC01                      wazuh-server
       192.168.56.20                  192.168.56.10
             |                             |
    Active Directory DS              Wazuh Manager
    Windows Security Logs             Wazuh Dashboard
    Wazuh Agent                       Security Monitoring
             |                             ^
             |                             |
             +---- Security Events --------+
                   Agent forwarding
```

**Event collection flow:**

1. Windows Server generates Security events.
2. The Wazuh Agent collects configured Windows event channels.
3. The agent forwards collected events to the Wazuh Manager.
4. Wazuh processes and presents relevant security events through its dashboard.


## 5. Tools and Technologies

- Windows Server 2022
- Active Directory Domain Services (AD DS)
- Active Directory Users and Computers
- Group Policy Management
- Windows Event Viewer
- Windows PowerShell
- Windows Advanced Audit Policy
- Wazuh SIEM
- Wazuh Agent
- VirtualBox
- MITRE ATT&CK — Reviewed SIEM rule technique metadata and assessed it against event evidence.
- GitHub — Project documentation, investigation reporting, and screenshot evidence management.

## 6. Windows Security Events Under Investigation

| **Event ID** | **Description** |
| ------------ | --------------- |
| 4624 | Successful logon |
| 4625 | Failed logon |
| 4634 | Account logoff |
| 4672 | Special privileges assigned to a new logon |
| 4720 | User account created |
| 4722 | User account enabled |
| 4723 | Attempt to change an account password |
| 4724 | Attempt to reset an account password |
| 4725 | User account disabled |
| 4726 | User account deleted |
| 4728 | Member added to a security-enabled global group |
| 4732 | Member added to a security-enabled local group |
| 4740 | User account locked out |
| 4768 | Kerberos authentication ticket requested (TGT) |
| 4769 | Kerberos service ticket requested (TGS) |
| 4771 | Kerberos pre-authentication failed |
| 4776 | NTLM credential validation attempted |

These events represent the investigation scope. Not every listed event has been generated or validated in this lab. Event coverage will be expanded as additional investigations are completed.

## 7. Investigation Workflow

1. Generate or identify controlled security activity.
2. Collect and examine Windows Security Event Logs.
3. Verify Wazuh agent connectivity and event ingestion.
4. Identify relevant Event IDs, affected accounts, and event types.
5. Examine timestamps, logon types, source addresses, and relevant event fields.
6. Correlate Windows Security events with Wazuh records using identifiers such as Logon IDs.
7. Validate SIEM alerts against the original Windows event evidence.
8. Assess whether the activity is expected, suspicious, or requires further investigation.
9. Document findings, limitations, and recommended follow-up actions.
10. Preserve screenshots as investigation evidence.

## 8. Investigations

### Investigation 01 — Active Directory Deployment and Configuration

- Windows Server 2022 deployment.
- Active Directory Domain Services installation.
- Domain Controller configuration.
- Domain creation: `soclab.test`.
- Domain and DNS validation.

**Status:** Completed.

### Investigation 02 — Active Directory Account and Group Management

- Domain user configuration.
- Organizational Unit configuration.
- Security group configuration.
- Group membership validation.

**Status:** Initial configuration and validation completed.

### Investigation 03 — Windows Authentication Investigation

- Windows Logon audit policy validation.
- Controlled failed workstation unlock.
- Successful workstation unlock.
- Windows Security Event ID 4625 investigation.
- Windows Security Event ID 4624 investigation.
- Wazuh event ingestion validation.
- Windows-to-Wazuh event correlation using Logon IDs.
- SIEM alert interpretation and evidence-based assessment.

**Status:** Initial investigation completed.

## 9. Investigation 03 — Failed and Successful Windows Unlocks

### Objective

Investigate controlled Windows authentication activity on the Active Directory Domain Controller and validate its visibility in Wazuh SIEM.

### A. Failed Authentication — Event ID 4625

A controlled incorrect-password attempt was performed during a workstation unlock on AD-DC01.

| Evidence Field | Observed Value |
|---|---|
| Event ID | 4625 |
| Target Account | SOCLAB\Administrator |
| Logon Type | 7 — Unlock |
| Workstation | AD-DC01 |
| Source Address | 127.0.0.1 |
| Status | 0xc000006d |
| SubStatus | 0xc000006a |
| Windows Event Record ID | 5109 |
| Wazuh Agent ID | 004 |
| Wazuh Rule ID | 60122 |
| Wazuh Alert Level | 5 |

**Findings:**

- Windows recorded the failed workstation authentication.
- Status `0xc000006d` indicated a logon failure.
- SubStatus `0xc000006a` indicated an incorrect password.
- Wazuh generated a level 5 authentication failure alert.
- The activity was consistent with the controlled incorrect-password test.

### B. Successful Authentication — Event ID 4624

A successful workstation unlock was subsequently generated using the correct Administrator credentials.

| Evidence Field | Observed Value |
|---|---|
| Event ID | 4624 |
| Target Account | SOCLAB\Administrator |
| Logon Type | 7 — Unlock |
| Workstation | AD-DC01 |
| Wazuh Agent ID | 004 |
| Matched Logon ID | 0x2611fa |

Two successful unlock-related records were observed in Windows with different Logon IDs.

The Logon ID `0x2611fa` matched the corresponding Wazuh event, validating successful event ingestion from the Domain Controller.

### C. Analyst Assessment

Both activities were consistent with controlled local authentication testing.

The failed and successful events were investigated independently. No assumption was made that they represented a single authentication sequence.

The failed event included MITRE ATT&CK technique T1531 in Wazuh rule metadata. However, the event evidence did not demonstrate account removal.

This demonstrates the importance of validating SIEM rule metadata against actual event evidence before reaching a conclusion.

### D. Investigation Conclusion

The investigation confirmed that Windows Security Event Logs captured both failed and successful workstation unlock activity on the Active Directory Domain Controller.

Wazuh successfully ingested the relevant authentication events from agent `004`.

The investigation demonstrated the ability to:

- Validate Windows authentication auditing and event collection.
- Distinguish successful authentication (Event ID 4624) from failed authentication (Event ID 4625).
- Interpret Windows authentication status and substatus codes.
- Identify Logon Type 7 workstation unlock activity.
- Correlate Windows Security events with Wazuh SIEM records using Logon IDs.
- Evaluate SIEM alert metadata against underlying event evidence.
- Document findings without overstating what the available evidence proves.

## 10. Evidence

Investigation screenshots are stored in the repository's `Screenshots/` directory.

The evidence collection contains 32 screenshots covering the following areas:

### A. Windows Server Deployment and Infrastructure

- Windows Server 2022 ISO verification and installation.
- VirtualBox VM configuration.
- Domain Controller network configuration.
- Active Directory Domain Services installation and promotion.

### B. Active Directory Configuration

- Domain and DNS validation.
- Organizational Unit creation.
- Domain user creation.
- Security group configuration.
- Group membership verification.

### C. Account Management and Security Events

- Domain account creation (Event ID 4720).
- Security group membership changes (Event ID 4728).
- Windows audit policy verification.
- Wazuh account management event ingestion and correlation.

### D. Authentication Investigation Evidence

| **Screenshot** | **Description** |
| --- | --- |
| 25-wazuh-ad-failed-logon-4625a.png | Wazuh failed authentication alert overview — Event ID 4625 |
| 25-wazuh-ad-failed-logon-4625b.png | Wazuh failed authentication event details — status and subStatus codes |
| 26-windows-successful-unlock-4624.png | Windows Security Event Viewer evidence of successful unlock — Event ID 4624 |
| 27-wazuh-successful-unlock-4624.png | Wazuh ingestion and correlation of successful unlock — Event ID 4624 |

The screenshots provide supporting evidence of infrastructure deployment, Active Directory configuration, security event collection, SIEM ingestion, and authentication investigation activities.

Only activities supported by collected evidence are identified as completed investigations.


## 11. SOC Skills Demonstrated

- Windows Security Event Log analysis
- Active Directory security monitoring
- Windows authentication investigation
- SIEM alert analysis and validation
- Wazuh agent and event ingestion verification
- Windows audit policy configuration
- Event field correlation
- MITRE ATT&CK interpretation
- Evidence collection
- Security investigation documentation

## 12. Project Status

**Current Phase:** Active Directory Security Monitoring and Authentication Investigation.

### Completed

- [x] Windows Server deployment
- [x] Active Directory Domain Controller configuration
- [x] Domain creation
- [x] Initial user and group configuration
- [x] Wazuh agent deployment on Domain Controller
- [x] Wazuh agent connectivity validation
- [x] Windows Logon auditing validation
- [x] Failed authentication investigation
- [x] Successful authentication investigation
- [x] Initial SIEM event correlation

### Upcoming

- [ ] Account lockout investigation
- [ ] Account creation and modification event investigation
- [ ] Security group membership change investigation
- [ ] Privilege-related event investigation
- [ ] Suspicious account activity investigation
- [ ] Kerberos authentication investigation
- [ ] Final investigation report

## 13. Project Purpose

This project is part of a hands-on SOC Analyst portfolio focused on developing practical skills in security monitoring, alert triage, Windows endpoint investigation, Active Directory security, and evidence-based incident analysis.

All activity is conducted within a controlled laboratory environment.
- Analyze workstation unlock activity.
- Validate Domain Controller event ingestion.
- Correlate Windows and Wazuh event fields.
- Distinguish alert metadata from observed security activity.

**Assessment:** Expected controlled laboratory activity based on the available evidence.

**Limitation:** Dashboard timezone configuration was not independently verified, and exact cross-system timestamp alignment was not established.

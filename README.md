# Project 03 — Windows Security & Active Directory Investigation

## 1. Project Overview

This project demonstrates a hands-on Security Operations Center (SOC) investigation using Active Directory, Windows Security Event Logs, and Wazuh SIEM within an isolated VirtualBox environment.

The objective is to simulate, monitor, investigate, and document Windows authentication and Active Directory security activity from the perspective of a Tier 1 SOC Analyst.

Rather than focusing solely on Active Directory administration, this project emphasizes security monitoring, event analysis, alert validation, evidence collection, and investigation documentation.

## 2. Project Objectives

- Deploy a Windows Server 2022 Active Directory Domain Controller.
- Configure a domain and Active Directory organizational structure.
- Create and manage domain users and security groups.
- Monitor Windows Security Event Logs.
- Configure and validate Windows authentication auditing.
- Forward Domain Controller security events to Wazuh SIEM.
- Investigate successful and failed authentication attempts.
- Analyze account management and privilege-related events.
- Correlate Windows event evidence with SIEM event data.
- Document findings using a structured SOC investigation methodology.

## 3. Lab Environment

| Component | Configuration |
|---|---|
| Virtualization | Oracle VirtualBox |
| Internal Network | SOC-LAB-LAN |
| Domain | soclab.test |
| NetBIOS Domain | SOCLAB |
| Domain Controller | AD-DC01 |
| Operating System | Windows Server 2022 |
| Domain Controller IP | 192.168.56.20 |
| SIEM | Wazuh |
| Wazuh Manager IP | 192.168.56.10 |
| Wazuh Agent ID | 004 |
| Network Range | 192.168.56.0/24 |

## 4. Lab Architecture

```text
          Isolated VirtualBox Environment
                  SOC-LAB-LAN
               192.168.56.0/24
                       |
          +------------+------------+
          |                         |
 Windows Server 2022          Ubuntu Server
      AD-DC01                  wazuh-server
  192.168.56.20               192.168.56.10
          |                         |
 Active Directory DS          Wazuh Manager
 Windows Security Logs       Wazuh Dashboard
 Wazuh Agent                  Security Monitoring
          |                         |
          +-------------------------+
             Security Event
                Collection
```

The Domain Controller forwards security events through its Wazuh agent to the Wazuh manager for centralized monitoring and investigation.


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
- MITRE ATT&CK
- GitHub

## 6. Windows Security Events Under Investigation

| Event ID | Description |
|---|---|
| 4624 | Successful logon |
| 4625 | Failed logon |
| 4634 | Account logoff |
| 4672 | Special privileges assigned to a new logon |
| 4720 | User account created |
| 4722 | User account enabled |
| 4723 | Password change attempted |
| 4724 | Password reset attempted |
| 4725 | User account disabled |
| 4726 | User account deleted |
| 4728 | Member added to a security-enabled global group |
| 4732 | Member added to a security-enabled local group |
| 4740 | User account locked out |
| 4768 | Kerberos authentication ticket requested |
| 4769 | Kerberos service ticket requested |
| 4771 | Kerberos pre-authentication failed |
| 4776 | Domain controller attempted credential validation |

These events represent the investigation scope. Not every listed event has been generated or validated.

## 7. Investigation Workflow

1. Generate or identify security activity.
2. Collect Windows Security Event Logs.
3. Verify Wazuh agent connectivity and event ingestion.
4. Identify relevant Event IDs and affected accounts.
5. Examine timestamps, logon types, source addresses, and event fields.
6. Validate SIEM alerts against original Windows event evidence.
7. Determine whether activity is expected or suspicious.
8. Document findings, limitations, and recommended actions.
9. Preserve screenshots as investigation evidence.

# SOC Analyst Home Lab — Wazuh SIEM

## Project Overview

Built a virtual Security Operations Center (SOC) home lab using Wazuh SIEM, Ubuntu Server, Windows 11, and Oracle VirtualBox.

The goal of this project was to gain hands-on experience in security monitoring, log analysis, threat detection, and incident investigation.

## Lab Environment

| Component | Technology |
|---|---|
| Virtualization | Oracle VirtualBox |
| SIEM Platform | Wazuh 4.14.10 |
| SIEM Server | Ubuntu Server 24.04 LTS |
| Endpoint | Windows 11 |
| Security Agent | Wazuh Agent |
| Network | VirtualBox NAT Network |
| Remote Administration | SSH / PowerShell |

## Project Implementation

- Installed and configured Ubuntu Server and Wazuh SIEM.
- Created a Windows 11 virtual machine.
- Installed and connected the Wazuh Agent.
- Configured virtual networking between Windows and Ubuntu.
- Collected and analyzed Windows Security Event Logs.
- Investigated authentication events using Wazuh Threat Hunting.
- Used SSH to administer the Ubuntu server remotely.

## Security Investigation

**Scenario:** Simulated Failed Login Attempts

Performed controlled authentication tests on the Windows 11 virtual machine.

**Detection Results:**

- Windows Event ID 4625 — Failed Logon
- Wazuh Rule ID 60122 — Authentication Failure
- Wazuh Alert Level 5
- Two failed login alerts confirmed on November 28, 2026
- Windows Event ID 4624 — Successful Logon
- Wazuh Rule ID 67022 — Local Logon

The investigation confirmed that Wazuh successfully collected, analyzed, and displayed Windows authentication events.

The activity was authorized and performed in a controlled lab environment. No unauthorized access or confirmed brute-force attack was established.

## Investigation Report

A detailed Security Incident Investigation Report documents the testing procedure, alert analysis, findings, and security recommendations.

## Evidence

Supporting evidence includes screenshots of the Windows endpoint, Windows Security Events, Wazuh alerts, and the Threat Hunting dashboard.

## Skills Demonstrated

- SIEM Configuration and Monitoring
- Windows Event Log Analysis
- Security Alert Investigation
- Authentication Monitoring
- Linux Server Administration
- SSH Remote Access
- Virtualization and Network Configuration
- Security Incident Documentation

## Disclaimer

This project was conducted in a controlled educational environment for cybersecurity training and professional development.

---

## Project Overview

This hands-on SOC Analyst Home Lab demonstrates practical cybersecurity skills using Wazuh SIEM, Ubuntu Server 24.04 LTS, Windows 11, and Oracle VirtualBox.

The project includes two phases focused on security monitoring, alert investigation, file integrity monitoring, and custom detection rule development.

### Phase 1 — Windows Security Event Monitoring

**Objective:** Detect and investigate failed Windows login attempts using Wazuh SIEM.

**Key Activities:**
- Built a virtual SOC environment using Ubuntu Server and Windows 11.
- Installed and configured Wazuh SIEM and the Windows Wazuh Agent.
- Monitored Windows Security Event Logs.
- Detected failed login attempts (Event ID 4625).
- Investigated Wazuh alerts and documented the findings.

**Detection Results:**
- Windows Event ID: `4625`
- Wazuh Rule ID: `60122`
- Alert Level: `5`

**Documentation:** SOC Incident Report 001

### Phase 2 — File Integrity Monitoring & Custom Detection Rules

**Objective:** Monitor file changes in real time and create a custom security detection rule.

**Key Activities:**
- Configured real-time File Integrity Monitoring (FIM).
- Monitored the `C:\SOC-FIM-Lab` directory.
- Simulated file creation, modification, and deletion.
- Analyzed FIM alerts in the Wazuh Dashboard.
- Developed and tested a custom detection rule for `Critical-Config.txt`.
- Increased the alert level for the designated file modification to Level 12.

**Detection Results:**

| Activity | Wazuh Rule ID | Alert Level | Result |
|---|---|---|---|
| File Creation | 554 | 5 | Successful |
| File Modification | 550 | 7 | Successful |
| File Deletion | 553 | 7 | Successful |
| Custom Detection Rule | 100105 | 12 | Successful |

**Documentation:** SOC Incident Report 002

### Technical Skills Demonstrated

- Security Information and Event Management (SIEM)
- Wazuh SIEM Configuration
- Windows Event Log Analysis
- Security Monitoring and Alert Investigation
- File Integrity Monitoring (FIM)
- Custom Detection Rule Development
- Linux Administration and Troubleshooting
- Incident Documentation
- Virtualization with Oracle VirtualBox

### Project Documentation

Both incident reports and their supporting evidence are available in the repository:

- `Reports/` — SOC Incident Reports 001 and 002
- `Evidence/Incident-001/` — Windows failed login detection evidence
- `Evidence/Incident-002/` — File Integrity Monitoring and custom rule evidence

### Conclusion

This project demonstrates hands-on experience building and improving a virtual Security Operations Center (SOC) environment.

Both phases were completed in an authorized lab using simulated security events. The exercises demonstrate practical experience in security monitoring, detection engineering, alert analysis, and incident documentation.

**Project Status: Both Phases Successfully Completed.**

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

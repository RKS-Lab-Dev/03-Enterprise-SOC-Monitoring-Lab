# Project 03 — Enterprise SOC Monitoring Lab

## Overview

This project demonstrates the deployment and operation of a small enterprise Security Operations Center (SOC) monitoring environment using Wazuh.

The lab focuses on centralized security monitoring, endpoint visibility, vulnerability detection, configuration assessment, and incident remediation.

## Objectives

- Deploy a centralized Wazuh monitoring platform.
- Integrate Windows endpoints into the SOC.
- Monitor endpoint security events.
- Analyze vulnerability detection results.
- Assess Windows security configurations.
- Document remediation actions and validation results.

## Lab Architecture

The environment consists of:

- WAZUH-SERVER — Ubuntu Server 24.04 and Wazuh 5.0.0.
- DC01 — Windows Server 2025, Active Directory and DNS.
- CLIENT01 — Windows 11 Enterprise Evaluation with Wazuh Agent.

The lab uses isolated VMware virtual networks for internal communication and controlled Internet access.

## Technologies

- Wazuh SIEM/XDR
- Ubuntu Server 24.04
- Windows Server 2025
- Windows 11
- Active Directory
- VMware Workstation
- PowerShell

## Project Structure

- `docs/` — Technical documentation and architecture.
- `reports/incidents/` — Incident reports and remediation records.
- `reports/findings/` — Security findings.
- `scripts/` — PowerShell and administrative scripts.
- `screenshots/` — Selected lab evidence.

## Security and Privacy

This repository is intended for educational and defensive security purposes.

Credentials, enrollment tokens, private keys, and sensitive environment information must never be committed.

## Project Status

The Wazuh platform is deployed and the CLIENT01 endpoint is successfully enrolled and reporting to the manager.

Vulnerability remediation and post-remediation validation are documented in the incident reports.

---
Author: RKS-Lab-Dev

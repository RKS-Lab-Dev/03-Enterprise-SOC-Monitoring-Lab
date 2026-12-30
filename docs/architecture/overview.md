# SOC Lab — Architecture Overview

## 1. Architecture Summary

The environment is a virtualized enterprise SOC lab running on VMware Workstation.

It combines centralized security monitoring with Windows domain infrastructure and endpoint telemetry.

## 2. Infrastructure Components

| System | Operating System | Role |
|---|---|---|
| WAZUH-SERVER | Ubuntu Server 24.04.5 LTS | Wazuh manager, indexer and dashboard |
| DC01 | Windows Server 2025 | Active Directory Domain Services and DNS |
| CLIENT01 | Windows 11 Enterprise Evaluation | Domain-joined endpoint monitored by Wazuh |

## 3. Network Design

The lab uses two VMware virtual networks:

- Host-only network: isolated communication between lab systems.
- NAT network: controlled outbound connectivity for updates and package downloads.

The Windows endpoint uses the host-only network for domain and SOC communication, while NAT provides Internet access when required.

## 4. Monitoring Architecture

Wazuh Agent is installed on CLIENT01.

The agent communicates with the Wazuh server to provide endpoint information and security telemetry.

The Wazuh platform provides:

- Agent enrollment and status monitoring.
- Security event collection.
- Vulnerability detection.
- Security Configuration Assessment (SCA).
- Centralized investigation through the dashboard.

## 5. Administrative Access

PowerShell Remoting (WinRM) is used for authorized remote administration of Windows lab systems.

Administrative credentials and enrollment tokens are managed separately and are not stored in this repository.

## 6. Security Considerations

- Keep the lab isolated from untrusted networks.
- Do not publish credentials, tokens, private keys or sensitive logs.
- Use NAT only when Internet connectivity is required.
- Review Wazuh alerts and endpoint status regularly.
- Validate remediation through subsequent monitoring.

## 7. Architecture Status

The Wazuh platform is operational.

CLIENT01 is enrolled and has been observed in an Active state in the Wazuh dashboard.

Further monitoring and documentation remain part of the project.

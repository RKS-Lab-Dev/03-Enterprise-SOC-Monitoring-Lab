# SOC Analyst Investigation Report

## 1. Executive Summary

This report documents the deployment, monitoring, investigation and remediation activities performed in an isolated enterprise SOC laboratory.

The monitoring platform is based on Wazuh 5.0.0, with Windows endpoint telemetry collected through the Wazuh agent.

The investigation focuses on endpoint visibility, vulnerability detection, security configuration assessment and remediation validation.

## 2. Lab Environment

| Component | Platform | Purpose |
|---|---|---|
| WAZUH-SERVER | Ubuntu Server 24.04.5 LTS | Centralized security monitoring |
| DC01 | Windows Server 2025 | Active Directory and DNS |
| CLIENT01 | Windows 11 Enterprise Evaluation | Monitored endpoint |
| SIEM/XDR | Wazuh 5.0.0 | Event collection and security analysis |
| Hypervisor | VMware Workstation | Virtual lab infrastructure |

## 3. Investigation Objectives

- Verify endpoint enrollment and connectivity.
- Confirm security telemetry collection.
- Review vulnerability detection results.
- Examine Windows security configuration assessment.
- Document a vulnerability remediation case.
- Validate the endpoint status after remediation.

## 4. Monitoring and Detection

The Wazuh dashboard was used to verify agent status and investigate endpoint events.

CLIENT01 was successfully enrolled and displayed an Active status.

Threat Hunting queries were used to filter events by agent name.

Example query:

`wazuh.agent.name: "CLIENT01"`

Evidence to attach:
- Wazuh dashboard overview.
- Agent inventory showing CLIENT01 as Active.
- Threat Hunting results for CLIENT01.

## 5. Vulnerability Analysis

Wazuh Vulnerability Detection identified vulnerability records associated with endpoint software.

The initial Microsoft Edge inventory showed version 152.0.4191.66.

Four CVE identifiers were observed in the initial dashboard results:

- CVE-2026-96202
- CVE-2026-96199
- CVE-2026-96198
- CVE-2026-96187

These identifiers are recorded as observed dashboard data. Their individual technical descriptions and applicability require independent validation.

Evidence to attach:
- Initial vulnerability detection results.
- Package and version information.
- Severity information.
- Post-remediation search results.

## 6. Security Configuration Assessment

The Windows 11 endpoint was evaluated using:

CIS Microsoft Windows 11 Enterprise Benchmark v3.0.0

Recorded assessment results:

| Metric | Result |
|---|---:|
| Passed controls | 129 |
| Failed controls | 344 |
| Total evaluated controls | 473 |
| Reported compliance score | 27.273% |

These results represent the assessment snapshot observed during the lab exercise.

Failed controls should be reviewed individually before any configuration changes are made.

Evidence to attach:
- SCA assessment overview.
- Benchmark identification.
- Passed and failed control results.
- Selected control details.

## 7. Incident Investigation — Microsoft Edge

### 7.1 Initial Condition

Microsoft Edge version 152.0.4191.66 was installed on CLIENT01.

Wazuh reported vulnerability records with High severity.

### 7.2 Investigation

The endpoint initially had only Host-only network connectivity.

This prevented the application updater from accessing the required external update services.

### 7.3 Remediation

A VMware NAT network adapter was added while retaining the Host-only adapter for internal lab communication.

Internet connectivity and DNS resolution were subsequently validated.

Microsoft Edge was successfully updated.

### 7.4 Post-Remediation Validation

The installed version was confirmed as:

159.0.4402.78 (64-bit)

The Wazuh agent service was running and the endpoint remained enrolled.

Subsequent searches for the four previously observed CVE identifiers returned no matching records for CLIENT01.

This result is consistent with remediation, but does not establish that all endpoint vulnerabilities have been resolved.

## 8. Evidence Management

Screenshots should be stored in the corresponding directories:

- `screenshots/wazuh-dashboard/`
- `screenshots/security-events/`
- `screenshots/vulnerability-detection/`
- `screenshots/configuration-assessment/`

All evidence must be genuine and captured from the laboratory environment.

Sensitive credentials, enrollment tokens, personal information and private configuration data must be removed before publication.

## 9. Recommendations

- Continue monitoring endpoint connectivity and agent status.
- Review Wazuh security events regularly.
- Investigate failed CIS controls individually.
- Reassess vulnerability findings after software updates.
- Preserve before-and-after evidence for remediation activities.
- Avoid treating an empty vulnerability search as proof that the entire endpoint is vulnerability-free.

## 10. Conclusion

The laboratory demonstrates a functional centralized SOC monitoring environment using Wazuh.

The Windows endpoint was successfully enrolled, vulnerability information was collected, a Microsoft Edge update issue was investigated and remediated, and subsequent Wazuh results were reviewed.

The project provides practical experience in endpoint monitoring, vulnerability management, security configuration assessment and remediation validation.

---

Report classification: Educational defensive security lab  
Platform: Wazuh 5.0.0  
Project: Enterprise SOC Monitoring Lab

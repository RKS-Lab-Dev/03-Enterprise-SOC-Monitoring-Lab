# CIS-26011 - Built-in Administrator Account Not Renamed

## 1. Finding Summary

- Endpoint: CLIENT01
- Wazuh Agent ID: 001
- Benchmark: CIS Microsoft Windows 11 Enterprise Benchmark v3.0.0
- Check ID: 26011
- Check: Configure 'Accounts: Rename administrator account'
- Result: Failed
- Assessment source: Wazuh Configuration Assessment (SCA)

## 2. Executive Summary

Wazuh reported that CLIENT01 does not meet the CIS requirement to rename the built-in Windows Administrator account.

The effective security policy retains the default account name:
NewAdministratorName = "Administrator".

The built-in account was confirmed to have a SID ending in -500 and to be disabled.

## 3. Evidence Collected

### Evidence A - Effective Security Policy

Command executed on CLIENT01 in an elevated PowerShell session:

    secedit /export /cfg "$env:TEMP\local-policy.cfg"
    Select-String -Path "$env:TEMP\local-policy.cfg" -Pattern "NewAdministratorName"

Observed output:

    NewAdministratorName = "Administrator"

### Evidence B - Built-in Administrator Account

Command executed on CLIENT01:

    Get-LocalUser | Where-Object { $_.SID -like '*-500' } | Select-Object Name, Enabled, SID

Observed result:

- Name: Administrator
- Enabled: False
- SID suffix: -500

### Evidence C - Wazuh Configuration Assessment

Wazuh Inventory showed:

- Agent: CLIENT01
- Agent ID: 001
- Check ID: 26011
- Result: Failed

## 4. Analysis

The effective security policy specifies the default name Administrator for the built-in Administrator account.

The account identified by the SID ending in -500 also retains that name. Its disabled status does not satisfy the separate CIS requirement to rename the account.

The domain GPO reports examined during this investigation did not contain a matching NewAdministratorName setting.

The available evidence supports the conclusion that the account rename requirement is not currently met.

## 5. Recommended Remediation

1. Review the organization's account naming standard.
2. Identify the appropriate policy-management location.
3. Plan the account rename through an approved security policy.
4. Test the change in the isolated lab.
5. Validate administrative access and recovery procedures.
6. Trigger or await a new Wazuh SCA assessment.
7. Verify whether check 26011 changes to Passed.

Do not rename the account solely to improve the dashboard score. Validate operational dependencies first.

## 6. Validation Status

- [x] Wazuh finding observed
- [x] Effective security policy exported
- [x] NewAdministratorName value verified
- [x] Built-in account identified by SID suffix -500
- [x] Account disabled status verified
- [ ] Remediation implemented
- [ ] New Wazuh assessment completed
- [ ] Remediation result verified

## 7. Conclusion

CIS check 26011 is currently failing on CLIENT01 because the built-in Administrator account retains its default name.

The finding is supported by Wazuh Configuration Assessment and local Windows security-policy evidence.

No remediation has been performed as part of this investigation.

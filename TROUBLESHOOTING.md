
# Technical Troubleshooting Case Studies

## Incident 01: Compliance Policy Not Appearing

### Problem

The enrolled Windows 11 device was not displaying
the assigned compliance policy.

### Investigation

Reviewed policy assignments and discovered that the
target security group initially contained no devices.

### Resolution

- Added the Windows 11 endpoint to SG-Intune-Devices.
- Verified group membership.
- Initiated device synchronization.
- Reviewed the compliance report.

### Result

The device received the compliance policy and
reported its security compliance status.

---

## Incident 02: Microsoft Defender Noncompliance

### Problem

The Windows 11 endpoint was marked as noncompliant.

### Root Cause

Microsoft Defender security intelligence was
reported as not up to date.

Six of the seven compliance requirements passed.

### Resolution

Updated Defender security intelligence using PowerShell.

```powershell
Update-MpSignature
```

Verified the signature status.

```powershell
Get-MpComputerStatus | Select-Object `
AntivirusSignatureVersion, `
AntivirusSignatureLastUpdated, `
AntivirusSignatureAge, `
DefenderSignaturesOutOfDate
```

Confirmed that the signature age was zero and
DefenderSignaturesOutOfDate returned False.

Initiated another Intune device synchronization.

### Result

All seven compliance settings passed.

### Skills Demonstrated

- Microsoft Intune troubleshooting
- Security policy investigation
- Microsoft Defender administration
- PowerShell
- Root cause analysis
- Device synchronization
- Technical documentation

## Lessons Learned

- Always verify security group membership.
- Review individual compliance settings.
- Validate endpoint security locally.
- Synchronize devices after remediation.
- Confirm the final result before closing an incident.

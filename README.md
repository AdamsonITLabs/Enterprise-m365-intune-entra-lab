
# Enterprise Microsoft 365, Intune & Entra ID Lab

![Microsoft 365](https://img.shields.io/badge/Microsoft-365-blue)
![Entra ID](https://img.shields.io/badge/Microsoft-Entra_ID-blue)
![Intune](https://img.shields.io/badge/Microsoft-Intune-purple)
![Windows 11](https://img.shields.io/badge/Windows-11-blue)
![PowerShell](https://img.shields.io/badge/PowerShell-Automation-blue)

## Project Overview

This project demonstrates the implementation and administration of a cloud-based enterprise IT environment using Microsoft 365, Microsoft Entra ID and Microsoft Intune.

The environment simulates a corporate organization called Adamson IT Labs, focusing on identity management, endpoint security, device compliance, application deployment and remote administration.

## Lab Environment

| Component | Configuration |
|---|---|
| Organization | Adamson IT Labs |
| Identity Platform | Microsoft Entra ID Premium P1 |
| Endpoint Management | Microsoft Intune |
| Productivity Platform | Microsoft 365 |
| Operating System | Windows 11 |
| Virtualization | Microsoft Hyper-V |
| User Accounts | 9 |
| Groups | 12 |
| Managed Endpoints | 1 |
| Scripting | PowerShell |

## Project Architecture

```mermaid
flowchart TD
    A[Microsoft 365 Tenant] --> B[Microsoft Entra ID]
    A --> C[Microsoft Intune]
    B --> D[Users and Security Groups]
    B --> E[MFA and Conditional Access]
    B --> F[Administrator Roles]
    C --> G[Device Compliance]
    C --> H[Endpoint Security]
    C --> I[Application Deployment]
    C --> J[Windows Update Management]
    G --> K[Windows 11 Managed Endpoint]
    H --> K
    I --> K
    J --> K
    E --> K
```

## Implementation

### 1. Identity and Access Management

- Created enterprise user accounts and security groups.
- Configured Microsoft 365 licensing.
- Configured administrative role assignments.
- Established two emergency access administrator accounts.
- Tested emergency administrator sign-ins.
- Reviewed authentication methods and sign-in logs.

### 2. Multifactor Authentication and Conditional Access

- Configured Microsoft Authenticator.
- Created Conditional Access policies for administrators and users.
- Configured compliant-device access requirements.
- Used the What If tool to evaluate policy behavior.
- Used report-only mode for controlled policy testing.

### 3. Microsoft Intune Device Enrollment

- Configured automatic MDM enrollment.
- Deployed a Windows 11 virtual machine using Hyper-V.
- Joined the endpoint to Microsoft Entra ID.
- Enrolled the device into Microsoft Intune.
- Verified corporate ownership and device synchronization.

### 4. Device Compliance

Created the following compliance policy:

`CP-Windows-11-Security-Baseline`

| Security Requirement | Verified Result |
|---|---|
| Firewall | Compliant |
| Antivirus | Compliant |
| BitLocker | Compliant |
| Microsoft Defender Antimalware | Compliant |
| Secure Boot | Compliant |
| Defender Security Intelligence | Compliant |
| Trusted Platform Module | Compliant |

**Final compliance result: 7 of 7 settings passed.**

### 5. Endpoint Security

Configured enterprise endpoint management policies covering:

- Windows endpoint security.
- BitLocker disk encryption.
- Windows Local Administrator Password Solution (LAPS).
- Local administrator password management.
- Recovery information backup.
- Windows Update rings.

### 6. Application Deployment

Configured Microsoft Intune application assignments for:

- Microsoft Company Portal.
- Microsoft 365 Apps.
- Microsoft Word.
- Microsoft Excel.
- Microsoft Outlook.
- Microsoft PowerPoint.
- Microsoft Teams.
- Microsoft OneNote.

### 7. Remote Device Management

Practiced remote endpoint administration, including:

- Device synchronization.
- Remote restart.
- Hardware inventory review.
- Device action monitoring.
- Recovery information verification.

## Troubleshooting Case Study

### Incident: Windows 11 Device Noncompliance

**Problem**

The managed Windows 11 endpoint was marked as noncompliant after receiving the enterprise compliance policy.

**Root Cause**

Microsoft Defender security intelligence was reported as not up to date.

**Resolution**

Updated Microsoft Defender signatures using PowerShell:

```powershell
Update-MpSignature

Get-MpComputerStatus | Select-Object `
AntivirusSignatureVersion, `
AntivirusSignatureLastUpdated, `
AntivirusSignatureAge, `
DefenderSignaturesOutOfDate
```

Synchronized the device with Microsoft Intune and reviewed the compliance report.

**Result**

All seven security requirements successfully passed compliance evaluation.

## Security Principles

- Zero Trust architecture principles.
- Least privilege access.
- Multifactor authentication.
- Role-based access control.
- Endpoint security.
- Device compliance.
- Emergency access planning.
- Centralized device management.
- Controlled policy deployment.

## Technical Skills Demonstrated

- Microsoft 365 Administration
- Microsoft Entra ID
- Microsoft Intune
- Identity and Access Management
- Conditional Access
- Multifactor Authentication
- Windows 11 Administration
- Endpoint Management
- BitLocker
- Windows LAPS
- Microsoft Defender
- Application Deployment
- PowerShell
- Hyper-V
- Technical Troubleshooting
- Technical Documentation

## Project Status

Core infrastructure and policy configurations completed.

Device enrollment and all seven compliance settings verified. Additional deployment and remote management evidence will be documented in the testing records.

## Author

**Ahmed Adamson**

IT Infrastructure | System Administration | Cloud & Cybersecurity

- [Professional Portfolio](https://adamsonitlabs.github.io/)
- [GitHub](https://github.com/AdamsonITLabs)
- [LinkedIn](https://www.linkedin.com/in/ahmed-adamson-13b497314/)

## Disclaimer

This project was implemented in a personal enterprise simulation lab for professional development and technical demonstration.

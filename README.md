
# Enterprise Microsoft 365, Intune & Entra ID Lab

![Microsoft 365](https://img.shields.io/badge/Microsoft-365-blue)
![Entra ID](https://img.shields.io/badge/Microsoft-Entra_ID-blue)
![Intune](https://img.shields.io/badge/Microsoft-Intune-purple)
![Windows 11](https://img.shields.io/badge/Windows-11-blue)
![PowerShell](https://img.shields.io/badge/PowerShell-Automation-blue)
![Security](https://img.shields.io/badge/Security-Zero_Trust-green)
![Compliance](https://img.shields.io/badge/Compliance-7%2F7_Passed-green)

## Project Overview

This project demonstrates the implementation and administration of a cloud-based enterprise IT environment using Microsoft 365, Microsoft Entra ID and Microsoft Intune.

The environment simulates a corporate organization called Adamson IT Labs, focusing on identity and access management, endpoint security, device compliance, application deployment, remote administration and technical troubleshooting.

## Key Project Achievements

- Created 9 enterprise user accounts and 12 groups.
- Configured two emergency access administrator accounts.
- Configured multifactor authentication and administrative roles.
- Created and evaluated Conditional Access policies.
- Successfully joined a Windows 11 endpoint to Microsoft Entra ID.
- Enrolled a corporate Windows 11 endpoint into Microsoft Intune.
- Achieved 100% compliance across seven configured security requirements.
- Resolved Microsoft Defender noncompliance using PowerShell.
- Configured centralized endpoint security policies.
- Configured enterprise application deployment.
- Configured Windows Update management, BitLocker and Windows LAPS.
- Practiced remote endpoint administration.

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
| Device Ownership | Corporate |
| Scripting | PowerShell |

## Project Architecture

```mermaid
flowchart TD
    A[Adamson IT Labs] --> B[Microsoft 365 Tenant]

    B --> C[Microsoft Entra ID P1]
    B --> D[Microsoft Intune]

    C --> E[Users and Groups]
    C --> F[MFA and Conditional Access]
    C --> G[Administrator Roles]
    C --> H[Emergency Access Accounts]

    D --> I[Device Compliance]
    D --> J[Endpoint Security]
    D --> K[Application Deployment]
    D --> L[Windows Update Management]
    D --> M[BitLocker and Windows LAPS]

    I --> N[Windows 11 Managed Endpoint]
    J --> N
    K --> N
    L --> N
    M --> N
    F --> N

    N --> O[Microsoft Hyper-V]
```

## Project Documentation

| Document | Description |
|---|---|
| [Architecture](ARCHITECTURE.md) | Enterprise cloud architecture and design |
| [Implementation](IMPLEMENTATION.md) | Technical configuration and implementation |
| [Testing](TESTING.md) | Testing and validation results |
| [Troubleshooting](TROUBLESHOOTING.md) | Technical incidents and resolutions |
| [Screenshots](screenshots/) | Implementation and testing evidence |

## 1. Identity and Access Management

- Created enterprise user accounts and security groups.
- Configured Microsoft 365 licensing.
- Configured administrative role assignments.
- Established two emergency access administrator accounts.
- Tested emergency administrator sign-ins.
- Reviewed authentication methods and sign-in logs.
- Applied role-based access control principles.

## 2. Multifactor Authentication

Configured and reviewed authentication methods, including:

- Microsoft Authenticator.
- Push notification authentication.
- Windows Hello passkey.
- Password authentication.
- User authentication records.
- Sign-in monitoring.

## 3. Conditional Access

Configured Conditional Access policies covering:

- Administrator multifactor authentication.
- User multifactor authentication.
- Legacy authentication restrictions.
- Compliant device access requirements.
- Emergency access account exclusions.

Used the What If tool to evaluate policy behavior.

Report-only mode was used for controlled testing without enforcing access restrictions.

## 4. Microsoft Intune Device Enrollment

- Configured automatic MDM enrollment.
- Created a Windows 11 virtual machine using Hyper-V.
- Joined the endpoint to Microsoft Entra ID.
- Enrolled the endpoint into Microsoft Intune.
- Verified corporate device ownership.
- Configured the SG-Intune-Devices security group.
- Verified device synchronization and management.

## 5. Device Compliance

Policy name:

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

### Final Compliance Result

**7 out of 7 security requirements passed.**

## 6. Endpoint Security

Configured enterprise endpoint security policies covering:

- Windows 11 endpoint protection.
- Microsoft Defender Antivirus.
- Windows Firewall.
- BitLocker disk encryption.
- Windows Local Administrator Password Solution.
- Local administrator password rotation.
- Recovery information backup.

### Configured Policies

| Policy | Purpose |
|---|---|
| CFG-Windows-11-Endpoint-Security | Centralized endpoint security |
| SEC-Windows-11-BitLocker | Disk encryption management |
| SEC-Windows-11-LAPS | Local administrator password management |
| CP-Windows-11-Security-Baseline | Device compliance evaluation |

## 7. Enterprise Application Deployment

Configured Microsoft Intune application assignments for:

- Microsoft Company Portal.
- Microsoft 365 Apps.
- Microsoft Word.
- Microsoft Excel.
- Microsoft Outlook.
- Microsoft PowerPoint.
- Microsoft Teams.
- Microsoft OneNote.

Applications were assigned through centralized Intune management.

## 8. Windows Update Management

Configured the following update ring:

`WU-Windows-11-Enterprise`

The policy covers:

- Windows security updates.
- Feature updates.
- Quality updates.
- Microsoft product updates.
- Update deadlines.
- Restart schedules.
- Active hours.

## 9. Remote Device Administration

Remote device management testing covered:

- Device synchronization.
- Remote restart.
- Hardware inventory review.
- Device action monitoring.
- BitLocker recovery information.
- Local administrator password management.

## 10. Technical Troubleshooting

### Incident 01: Compliance Policy Not Appearing

**Problem**

The enrolled Windows 11 endpoint was not displaying its assigned compliance policy.

**Investigation**

Reviewed the policy assignment and discovered that the target security group initially contained no devices.

**Resolution**

- Added the endpoint to SG-Intune-Devices.
- Verified security group membership.
- Initiated device synchronization.
- Reviewed device compliance reports.

**Result**

The endpoint received the compliance policy and reported its security compliance status.

### Incident 02: Microsoft Defender Noncompliance

**Problem**

The Windows 11 endpoint was marked as noncompliant after receiving the enterprise compliance policy.

**Root Cause**

Microsoft Defender security intelligence was reported as not up to date.

Six out of seven security requirements passed.

**Resolution**

Updated Microsoft Defender signatures using PowerShell.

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

Confirmed that the signature age was zero and DefenderSignaturesOutOfDate returned False.

Synchronized the endpoint with Microsoft Intune and reviewed the compliance report.

**Result**

All seven security requirements successfully passed compliance evaluation.

## Security Principles

This project demonstrates the following enterprise security principles:

- Zero Trust architecture principles.
- Least privilege access.
- Role-based access control.
- Multifactor authentication.
- Identity-based security.
- Endpoint protection.
- Device compliance.
- Data encryption.
- Emergency access planning.
- Centralized administration.
- Controlled policy deployment.
- Security monitoring.

## Technical Skills Demonstrated

| Category | Technologies and Skills |
|---|---|
| Cloud Administration | Microsoft 365, Microsoft Entra ID |
| Identity Management | IAM, RBAC, MFA, Conditional Access |
| Endpoint Management | Microsoft Intune, MDM, Windows 11 |
| Endpoint Security | Defender, Firewall, BitLocker, Windows LAPS |
| Application Management | Company Portal, Microsoft 365 Apps |
| Patch Management | Windows Update rings |
| Virtualization | Microsoft Hyper-V |
| Scripting | PowerShell |
| Troubleshooting | Root cause analysis, compliance remediation |
| Documentation | Technical documentation, testing and validation |

## Implementation Evidence

Configuration, implementation and troubleshooting screenshots are available in the following directory:

[View Project Screenshots](screenshots/)

## Lessons Learned

- Verify security group membership before troubleshooting policy deployment.
- Test Conditional Access policies before enforcement.
- Maintain emergency access administrator accounts.
- Review individual device compliance settings.
- Validate endpoint security locally using PowerShell.
- Synchronize devices after remediation.
- Confirm technical results before closing incidents.
- Protect sensitive information when publishing technical documentation.

## Project Status

Core lab implementation and policy configurations completed.

Microsoft Entra ID device join, Intune enrollment and all seven device compliance settings were successfully verified.

Additional application deployment, endpoint security and remote management testing was reported complete. Supporting evidence is maintained in the project documentation.

Conditional Access policies were evaluated in report-only mode.

## Professional Portfolio

Explore my other enterprise IT projects:

- [Enterprise Identity and Infrastructure Lab](https://github.com/AdamsonITLabs/enterprise-identity-lab)
- [Enterprise IT Help Desk Lab](https://github.com/AdamsonITLabs/enterprise-helpdesk-lab)
- [Enterprise ITSM ServiceNow Lab](https://github.com/AdamsonITLabs/enterprise-itsm-servicenow-lab)
- [Enterprise Microsoft 365, Intune and Entra ID Lab](https://github.com/AdamsonITLabs/Enterprise-m365-intune-entra-lab)

## Author

**Ahmed Adamson**

IT Infrastructure | System Administration | Cloud & Cybersecurity

Passionate about enterprise technology, identity management, endpoint security, IT service management and continuous professional development.

- [Professional Portfolio](https://adamsonitlabs.github.io/)
- [GitHub Profile](https://github.com/AdamsonITLabs)
- [LinkedIn Profile](https://www.linkedin.com/in/ahmed-adamson-13b497314/)

## License

This project is available under the [MIT License](LICENSE).

## Disclaimer

This project was implemented in a personal enterprise simulation lab for professional development, hands-on technical training and demonstration purposes.

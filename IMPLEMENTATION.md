
# Enterprise Lab Implementation

## 1. Microsoft 365 Tenant

- Established Adamson IT Labs cloud environment.
- Configured Microsoft Entra ID Premium P1.
- Created 9 user accounts and 12 groups.
- Configured Microsoft 365 licensing.

## 2. Identity and Access Management

- Created departmental security groups.
- Configured administrative roles.
- Registered multifactor authentication methods.
- Created two emergency access administrator accounts.
- Tested administrator sign-ins.
- Reviewed authentication and sign-in logs.

## 3. Conditional Access

Configured policies covering:

- Administrator MFA.
- User MFA.
- Compliant device access.
- Emergency access account exclusions.

Used report-only mode and What If simulations to evaluate policy behavior before enforcement.

## 4. Intune Enrollment

- Configured automatic MDM enrollment.
- Created a Windows 11 Hyper-V virtual machine.
- Joined the device to Microsoft Entra ID.
- Enrolled the device into Microsoft Intune.
- Verified corporate device ownership.
- Configured the SG-Intune-Devices security group.

## 5. Device Compliance

Policy: CP-Windows-11-Security-Baseline

Configured seven security requirements:

- BitLocker encryption
- Secure Boot
- Trusted Platform Module
- Firewall
- Antivirus
- Microsoft Defender Antimalware
- Current Defender security intelligence

All seven settings passed compliance evaluation.

## 6. Endpoint Management

Configured policies for:

- Windows 11 endpoint security
- BitLocker encryption
- Windows LAPS
- Windows Update management

## 7. Application Deployment

Configured Intune application assignments for:

- Microsoft Company Portal
- Microsoft 365 Apps

## 8. Remote Administration

Remote management testing covered device synchronization,
restart, hardware inventory and device action monitoring.

## 9. Implementation Outcome

Established a cloud-managed enterprise simulation environment
with centralized identity, endpoint management and security controls.

Individual deployment results are tracked in the testing documentation.

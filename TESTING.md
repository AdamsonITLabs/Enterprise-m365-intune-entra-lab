
# Testing and Validation

## Test Environment

Organization: Adamson IT Labs

Platform: Microsoft 365, Entra ID and Intune

Endpoint: Windows 11 Hyper-V virtual machine

## Validation Results

| Test | Status |
|---|---|
| User account creation | Passed |
| Emergency administrator sign-in | Passed |
| Conditional Access simulation | Passed |
| Microsoft Entra device join | Passed |
| Intune device enrollment | Passed |
| Corporate device ownership | Passed |
| Device synchronization | Passed |
| Firewall compliance | Passed |
| Antivirus compliance | Passed |
| BitLocker compliance | Passed |
| Secure Boot compliance | Passed |
| TPM compliance | Passed |
| Defender Antimalware compliance | Passed |
| Defender security intelligence | Passed |

## Additional Deployment Validation

The following configurations were implemented as part of the lab:

- Endpoint security configuration profile
- Company Portal deployment
- Microsoft 365 Apps deployment
- Windows Update ring
- BitLocker management policy
- Windows LAPS
- Compliant device Conditional Access
- Remote device management

Final testing was reported complete by the lab administrator.
Individual deployment results should be supported by the
corresponding screenshots.

## Compliance Result

7 of 7 security compliance settings passed.

## Conditional Access Testing

Policies were evaluated using the What If tool.

Report-only mode was used to assess policy behavior
without enforcing access restrictions.

## Implementation Evidence

See the [screenshots directory](screenshots/) for
configuration and testing evidence.

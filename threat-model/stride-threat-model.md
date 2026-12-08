
# STRIDE THREAT MODEL

## 1. Project Overview

Project Name: Legal Scope, Asset Inventory & Threat Model

Objective:
To identify potential security threats in the authorized
lab environment and recommend suitable security controls.

## 2. Scope

The assessment covers only the following authorized assets:

- LAB-01: Local training web application
- LAB-02: Deliberately vulnerable virtual machine

## 3. STRIDE Threat Analysis

| ID | Category | Potential Threat | Risk | Mitigation |
|---|---|---|---|---|
| T01 | Spoofing | Unauthorized identity impersonation | High | Strong authentication and MFA |
| T02 | Tampering | Unauthorized modification of application data | High | Input validation and integrity checks |
| T03 | Repudiation | Users denying performed activities | Medium | Secure audit logging |
| T04 | Information Disclosure | Exposure of confidential information | High | Encryption and access controls |
| T05 | Denial of Service | Application availability disruption | Medium | Rate limiting and monitoring |
| T06 | Elevation of Privilege | Unauthorized privilege escalation | High | Role-based access control |

## 4. Abuse Cases

1. An attacker attempts to impersonate a legitimate user.
2. An attacker attempts to modify application data.
3. A user denies an action performed in the application.
4. An unauthorized person attempts to access confidential data.
5. An attacker attempts to disrupt application availability.
6. A normal user attempts to gain administrator privileges.

## 5. Risk Prioritization

High Risk:
- Spoofing
- Tampering
- Information Disclosure
- Elevation of Privilege

Medium Risk:
- Repudiation
- Denial of Service

These are preliminary assessments of potential threats,
not confirmed vulnerabilities.

## 6. Recommended Security Controls

- Multi-factor authentication.
- Input validation.
- Secure audit logging.
- Data encryption.
- Application monitoring.
- Least-privilege access control.

## 7. Conclusion

The STRIDE methodology helps identify potential security
threats, understand their impact and recommend appropriate
mitigation strategies for the authorized lab environment.



## 8. Detailed Abuse Cases and Risk Analysis

The following scenarios are hypothetical threats for planning purposes. They are not confirmed vulnerabilities.

| ID | STRIDE Category | Abuse Case | Potential Impact | Likelihood | Risk | Priority |
|---|---|---|---|---|---|---|
| T01 | Spoofing | An unauthorized person attempts to impersonate a legitimate application user | Unauthorized access | Medium | High | 1 |
| T02 | Tampering | An attacker attempts to modify application data without permission | Data integrity loss | Medium | High | 2 |
| T03 | Repudiation | A user denies an action because sufficient audit records are unavailable | Reduced accountability | Medium | Medium | 4 |
| T04 | Information Disclosure | An unauthorized user attempts to view confidential training information | Data exposure | Medium | High | 3 |
| T05 | Denial of Service | An attacker attempts to make the application unavailable | Service interruption | Medium | Medium | 5 |
| T06 | Elevation of Privilege | A normal user attempts to obtain administrator-level access | Unauthorized control | Medium | High | 1 |

## 9. Ranked Mitigation Plan

### Priority 1 – Authentication and Privilege Protection

Threats: T01 and T06

Recommended controls:
- Use strong authentication.
- Enable multi-factor authentication where supported.
- Apply role-based access control.
- Follow the principle of least privilege.
- Review account permissions regularly.

### Priority 2 – Data Integrity

Threat: T02

Recommended controls:
- Validate user inputs.
- Restrict unauthorized data modifications.
- Apply appropriate database permissions.
- Maintain data integrity checks.
- Keep secure backups.

### Priority 3 – Confidentiality

Threat: T04

Recommended controls:
- Apply access controls.
- Protect confidential information.
- Use encryption where appropriate.
- Avoid exposing sensitive information in error messages.
- Restrict evidence access.

### Priority 4 – Accountability

Threat: T03

Recommended controls:
- Maintain secure audit logs.
- Record important user activities.
- Protect logs against unauthorized modification.
- Review logs during approved assessments.

### Priority 5 – Availability

Threat: T05

Recommended controls:
- Monitor application availability.
- Apply safe resource limits.
- Maintain recovery procedures.
- Do not perform denial-of-service testing because it is explicitly prohibited by the authorized asset inventory.

## 10. Risk Assessment Limitations

- Risk ratings are preliminary and based on hypothetical scenarios.
- Actual likelihood and impact require further verification.
- No vulnerability is confirmed by this document.
- Denial-of-service testing is excluded from the authorized scope.
- Mitigations must be reviewed against the actual lab configuration.

## 11. Conclusion

The STRIDE model identifies potential threats involving spoofing, tampering, repudiation, information disclosure, denial of service and elevation of privilege.

The ranked mitigation plan helps prioritize security controls before approved testing begins.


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

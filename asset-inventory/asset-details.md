
# Asset Details and Security Boundaries

## 1. Purpose

This document provides additional details about the authorized training assets, their trust boundaries, identities, data classifications and potential attack surfaces.

Only the assets listed in the authorized inventory are included.

## 2. Asset Inventory Details

### LAB-01 – Local Training Web Application

| Property | Details |
|---|---|
| Asset ID | LAB-01 |
| Asset Name | Local training web application |
| Owner | RabTech lab (as listed in inventory) |
| Environment | Isolated localhost |
| Address | http://127.0.0.1:8080 |
| Testing Permission | Yes, subject to written authorization |
| Evidence Classification | Confidential training evidence |

**Potential Attack Surfaces:**
- Web application login and authentication
- Input fields and form submissions
- URL parameters and application routes
- Session management
- Application data handling

These are potential areas for assessment, not confirmed vulnerabilities.

### LAB-02 – Deliberately Vulnerable Virtual Machine

| Property | Details |
|---|---|
| Asset ID | LAB-02 |
| Asset Name | Deliberately vulnerable VM |
| Owner | RabTech lab (as listed in inventory) |
| Environment | Private host-only network |
| Assigned Address | 192.168.56.20 |
| Testing Permission | Yes, subject to written authorization |
| Evidence Classification | Confidential training evidence |

**Potential Attack Surfaces:**
- Network services
- Authentication mechanisms
- Operating system configuration
- File and permission management
- Exposed application services

The VM image, operating system and actual running services are not yet verified.

## 3. Trust Boundaries

| Boundary | Description | Security Consideration |
|---|---|---|
| TB-01 | Tester computer to LAB-01 | Restrict testing to the local training application |
| TB-02 | Tester computer to LAB-02 | Use the approved private Host-only network |
| TB-03 | Lab environment to external networks | No unauthorized outbound traffic |
| TB-04 | Evidence storage boundary | Protect confidential training evidence |

## 4. Identities and Access

The actual user accounts and roles have not yet been provided or verified.

| Identity | Purpose | Verification Status |
|---|---|---|
| Authorized Tester | Performs approved security assessments | Authorization pending |
| Lab Owner / Administrator | Owns and manages training assets | Actual contact details pending |
| Application User | Uses LAB-01 application | Account details unknown |
| VM User | Accesses LAB-02 virtual machine | Account details unknown |

No credentials should be assumed or invented.

## 5. Data Classification

| Data Type | Classification | Protection |
|---|---|---|
| Lab asset information | Internal training information | Controlled access |
| Test screenshots | Confidential training evidence | Secure storage |
| Vulnerability findings | Confidential training evidence | Restricted sharing |
| Credentials, if encountered | Sensitive | Do not publish or expose |

## 6. Scope Restrictions

The following restrictions are taken from the authorized asset inventory:

- No denial-of-service testing.
- No third-party scanning.
- No persistence.
- No unauthorized outbound traffic.
- Testing only against explicitly authorized assets.
- Evidence must remain confidential.

## 7. Outstanding Verification

Before security testing begins, verify:

1. Written authorization from the lab owner.
2. Official LAB-02 virtual machine image.
3. LAB-01 application availability.
4. Actual operating systems and services.
5. Approved user accounts and permissions.
6. Actual data flows and trust boundaries.
7. Approved testing window.

## 8. Conclusion

The two assets have been documented based on the supplied authorized inventory.

Potential attack surfaces and trust boundaries are documented for planning purposes. Actual system configurations and vulnerabilities remain unverified until the authorized lab environment is available.

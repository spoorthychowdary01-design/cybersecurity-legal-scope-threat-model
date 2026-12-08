
# ASSET INVENTORY ANALYSIS

## 1. Project Overview

Project Name: Legal Scope, Asset Inventory & Threat Model

Organization: RabTech Lab

Objective:
To identify and document the authorized assets,
their environments, trust boundaries, identities,
data classifications and potential attack surfaces.

## 2. Authorized Asset Inventory

### Asset LAB-01: Local Training Web Application

- Asset ID: LAB-01
- Asset Name: Local training web app
- Owner: RabTech Lab
- Environment: Isolated localhost
- IP / URL: http://127.0.0.1:8080
- Testing Permission: Yes
- Approved Window: Student-defined approved window
- Evidence Classification: Confidential training evidence

Restrictions:
- No denial-of-service testing.
- No third-party scanning.

### Asset LAB-02: Deliberately Vulnerable VM

- Asset ID: LAB-02
- Asset Name: Deliberately vulnerable VM
- Owner: RabTech Lab
- Environment: Private host-only network
- IP Address: 192.168.56.20
- Testing Permission: Yes
- Approved Window: Student-defined approved window
- Evidence Classification: Confidential training evidence

Restrictions:
- No persistence mechanisms.
- No outbound traffic.

## 3. Trust Boundaries

The following trust boundaries are identified for
the authorized lab environment:

1. Tester Boundary:
   Separates the authorized tester's system from
   the lab environment.

2. Application Boundary:
   Separates the local training web application
   from the tester's system.

3. Virtual Machine Boundary:
   Separates the private host-only VM network
   from other systems.

4. Evidence Boundary:
   Protects collected screenshots, reports and
   confidential training information.

Note: Actual network boundaries must be verified
against the lab configuration.

## 4. Identities and Access

Potential identities in the lab environment:

- Authorized Student Tester
- Lab Owner / Administrator
- Application Test User (if configured)
- Virtual Machine Administrator (if configured)

Access should follow the principle of least privilege.

Actual accounts and permissions must be verified
before testing.

## 5. Data Classification

The supplied inventory specifies the following
evidence classification:

Confidential Training Evidence.

Potential data categories:

- Test account information.
- Application test data.
- Security assessment observations.
- Screenshots and reports.

Actual data stored by each asset is to be verified.

Sensitive information must be protected and
must not be published in the public repository.

## 6. Potential Attack Surfaces

### LAB-01: Local Training Web Application

Potential areas to review:

- Login and authentication interface.
- Application input fields.
- Web application endpoints.
- Access control mechanisms.
- Session management.

### LAB-02: Deliberately Vulnerable VM

Potential areas to review:

- Network-accessible services.
- Authentication mechanisms.
- System configurations.
- User permissions.
- Exposed application services.

These are potential attack surfaces, not
confirmed vulnerabilities.

## 7. Security Restrictions

The following restrictions must be followed:

- No denial-of-service testing.
- No third-party scanning.
- No persistence mechanisms.
- No outbound traffic.
- No testing outside the authorized scope.

## 8. Risk and Security Considerations

- Protect confidential training evidence.
- Restrict access to authorized users.
- Maintain secure documentation.
- Follow the approved testing window.
- Stop testing if unexpected system issues occur.

## 9. Conclusion

The asset inventory provides a clear understanding
of the authorized cybersecurity lab environment.

Documenting assets, trust boundaries, identities,
data classifications and attack surfaces helps
establish a controlled and responsible security
testing process.

All unverified environment details must be confirmed
before conducting security assessments.



## 10. Asset Verification Status

The following table separates information supplied in the authorized inventory from details that still require verification.

| Verification Item | LAB-01 | LAB-02 |
|---|---|---|
| Asset identified | Confirmed | Confirmed |
| Assigned address | 127.0.0.1:8080 | 192.168.56.20 |
| Owner | RabTech Lab (inventory) | RabTech Lab (inventory) |
| Actual service availability | Not verified | Not verified |
| Operating system | Not provided | Not provided |
| Actual user accounts | Not verified | Not verified |
| Authentication configuration | Not verified | Not verified |
| Stored data | Not verified | Not verified |
| Network connectivity | Not verified | Not verified |

### Verification Notes

- LAB-01 is listed as a local training web application.
- LAB-02 is listed as a deliberately vulnerable virtual machine.
- A VirtualBox Host-only network has been configured on the tester's computer.
- The LAB-02 virtual machine has not yet been obtained or installed.
- Actual application services, operating systems, user accounts and permissions must be verified before testing.
- Written authorization and the approved testing window must be confirmed before conducting security assessments.

### Outstanding Information

1. Obtain the official LAB-02 virtual machine image.
2. Confirm the LAB-01 application setup instructions.
3. Identify actual user roles and permissions.
4. Verify the data stored by each asset.
5. Confirm written authorization and testing conditions.

**Verification Status:** Documentation prepared; environment verification pending.

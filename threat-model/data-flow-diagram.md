
# DATA FLOW DIAGRAM

## Authorized Lab Environment

```mermaid
flowchart TD
    A[Authorized Tester]
    B[LAB-01: Local Training Web App]
    C[LAB-02: Vulnerable VM]
    D[Evidence and Reports]

    A -->|Authorized requests| B
    A -->|Authorized testing| C
    B -->|Test observations| D
    C -->|Test observations| D
```

## Explanation

1. The authorized tester accesses approved lab assets.
2. LAB-01 represents the local training web application.
3. LAB-02 represents the vulnerable virtual machine.
4. Testing observations are documented.
5. Evidence is handled according to the Rules of Engagement.

Note: This diagram represents the assessment workflow.
Actual internal data flows must be verified separately.



## 5. Detailed Data Flow Diagram

The following diagram represents the proposed authorized testing workflow. It does not claim to represent verified internal application architecture.

```mermaid
flowchart TD
    A[Authorized Security Tester]

    subgraph TB1["Trust Boundary 1: Tester Environment"]
        B[Testing Computer]
        C[Evidence Collection]
    end

    subgraph TB2["Trust Boundary 2: Isolated Lab Environment"]
        D[LAB-01: Local Web Application<br/>127.0.0.1:8080]
        E[LAB-02: Vulnerable VM<br/>192.168.56.20]
    end

    subgraph TB3["Trust Boundary 3: Evidence Storage"]
        F[Confidential Evidence Repository]
    end

    A -->|Approved test requests| B
    B -->|Authorized local requests| D
    B -->|Authorized private network requests| E
    D -->|Test observations| C
    E -->|Test observations| C
    C -->|Screenshots and findings| F
```

## 6. Data Flow Description

| Flow | Source | Destination | Description |
|---|---|---|---|
| DF-01 | Tester | LAB-01 | Approved local test requests |
| DF-02 | Tester | LAB-02 | Approved private network test requests |
| DF-03 | LAB-01 | Evidence collection | Test observations |
| DF-04 | LAB-02 | Evidence collection | Test observations |
| DF-05 | Evidence collection | Evidence repository | Confidential screenshots and findings |

## 7. Trust Boundary Description

- TB-01: Separates tester activities from the lab environment.
- TB-02: Separates the isolated lab assets from other networks.
- TB-03: Protects collected evidence from unauthorized access.

## 8. Security Considerations

1. Only explicitly authorized lab assets can be tested.
2. No third-party scanning is permitted.
3. No denial-of-service testing is permitted.
4. No persistence is permitted.
5. Unauthorized outbound traffic is prohibited.
6. Evidence must be stored securely and treated as confidential.
7. Actual data flows must be verified after the lab environment is available.

## 9. Verification Status

The diagram represents a proposed workflow.

Actual connectivity, application behavior and internal data flows have not yet been verified because LAB-02 has not been installed and LAB-01 availability remains unconfirmed.

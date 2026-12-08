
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

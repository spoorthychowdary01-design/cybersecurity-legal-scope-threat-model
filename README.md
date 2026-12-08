# cybersecurity-legal-scope-threat-model
Legal Scope, Asset Inventory and STRIDE Threat Model



# Cybersecurity Legal Scope, Asset Inventory & Threat Model

## Project Overview

This project focuses on preparing an authorized cybersecurity lab environment and documenting its security scope, assets, data flows, and potential threats.

The objective is to understand how to identify assets, define security boundaries, analyze possible risks using the STRIDE model, and establish Rules of Engagement (RoE) before performing any security testing.

## Organization

RabTech Academy

## Project Objectives

- Identify and document authorized lab assets.
- Define trust boundaries and attack surfaces.
- Prepare a Data Flow Diagram (DFD).
- Analyze potential threats using the STRIDE framework.
- Document Rules of Engagement.
- Maintain safe and confidential evidence.

## Authorized Lab Assets

| Asset ID | Asset Name | Address |
|---|---|---|
| LAB-01 | Local training web app | 127.0.0.1:8080 |
| LAB-02 | Deliberately vulnerable VM | 192.168.56.20 |

**Note:** Asset availability and configuration must be verified before testing.

## Repository Structure

- `asset-inventory/` – Asset analysis and detailed asset information.
- `threat-model/` – STRIDE threat model and Data Flow Diagram.
- `rules-of-engagement/` – Rules and restrictions for authorized testing.
- `evidence/` – Documentation for securely handling assessment evidence.
- `authorized-lab-assets.csv` – Authorized asset inventory.

## Security Framework

This project uses the STRIDE threat modeling framework:

- Spoofing
- Tampering
- Repudiation
- Information Disclosure
- Denial of Service
- Elevation of Privilege

## Scope Restrictions

- No denial-of-service testing.
- No third-party scanning.
- No persistence mechanisms.
- No unauthorized outbound traffic.
- No testing outside the approved asset scope.

## Authorization Status

Written authorization and the approved testing window are pending confirmation from the lab owner.

**Security testing must not begin until written authorization is obtained.**

## Evidence Classification

Confidential Training Evidence.

All evidence must be stored securely and sanitized before sharing.

## Project Status

Documentation and lab preparation in progress.

## Disclaimer

This repository is intended for authorized cybersecurity education and controlled laboratory activities only.

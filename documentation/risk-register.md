
# Student Portal - Risk Register

## Risk Scoring

Risk Score = Likelihood × Impact

| Score | Risk Level |
|---|---|
| 1–4 | Low |
| 5–9 | Medium |
| 10–16 | High |
| 17–25 | Critical |

## Identified Risks

| ID | Threat | STRIDE | Likelihood | Impact | Score | Level |
|---|---|---|---:|---:|---:|---|
| R01 | Stolen student credentials | Spoofing | 4 | 4 | 16 | High |
| R02 | Unauthorized grade modification | Tampering | 3 | 5 | 15 | High |
| R03 | Missing activity records | Repudiation | 3 | 3 | 9 | Medium |
| R04 | Exposure of private student data | Information Disclosure | 4 | 5 | 20 | Critical |
| R05 | Portal service disruption | Denial of Service | 3 | 4 | 12 | High |
| R06 | Student gains admin privileges | Elevation of Privilege | 3 | 5 | 15 | High |

## Risk Analysis

### R01 - Stolen Credentials
Priority: High

Attackers may use stolen passwords to access student accounts.

Mitigation: Multi-factor authentication, login rate limiting, and suspicious-login alerts.

### R02 - Grade Modification
Priority: High

Unauthorized grade changes could damage academic integrity.

Mitigation: Role-based access control and protected audit logs.

### R03 - Missing Activity Records
Priority: Medium

Insufficient logs may make it difficult to investigate unauthorized actions.

Mitigation: Maintain timestamped and protected audit records.

### R04 - Private Data Exposure
Priority: Critical

Unauthorized disclosure could expose sensitive student information.

Mitigation: Server-side authorization checks, HTTPS, and secure database permissions.

### R05 - Denial of Service
Priority: High

Excessive traffic could make the portal unavailable.

Mitigation: Rate limiting, traffic monitoring, and DDoS protection.

### R06 - Privilege Escalation
Priority: High

A student could obtain unauthorized lecturer or administrator access.

Mitigation: Server-side permission checks and least-privilege access.

## Overall Assessment

The highest-priority risk is R04 (Information Disclosure), with a score of 20/25.

The organization should prioritize protecting student information, securing authentication, and enforcing access controls.

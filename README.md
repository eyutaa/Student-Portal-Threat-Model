
# Student Portal - Cybersecurity Threat Modeling

## Project Overview

This project presents a beginner-friendly cybersecurity threat model and risk assessment for a fictional university Student Portal.

The purpose is to identify security risks, understand possible attacks, evaluate their impact, and recommend defensive security controls.

## Project Objectives

- Identify important system assets and sensitive data.
- Map users, components, data flows, and trust boundaries.
- Identify threats using the STRIDE methodology.
- Evaluate risks based on likelihood and impact.
- Recommend prioritized security improvements.

## System Description

The fictional Student Portal allows:

- Students to access their accounts, grades, and course information.
- Lecturers to upload grades and assignments.
- Administrators to manage users and student records.
- An external email service to deliver password-reset messages.

## Threat Modeling Method

This project uses the STRIDE methodology:

1. Spoofing
2. Tampering
3. Repudiation
4. Information Disclosure
5. Denial of Service
6. Elevation of Privilege

## Risk Assessment

Risks are evaluated using:

Risk Score = Likelihood x Impact

Each factor is scored from 1 to 5.

## Project Deliverables

- Threat model diagram
- System overview
- STRIDE threat analysis
- Risk register
- Prioritized security hardening checklist
- Verification plan

## Scope and Safety

This is a fictional educational scenario.

No real university systems, accounts, or databases are accessed or tested.

## Author

Cybersecurity Learning Project

## Repository Structure

```text
Student-Portal-Threat-Model/
├── README.md
├── diagrams/
│   └── threat-model.md
├── documentation/
│   ├── system-overview.md
│   ├── stride-analysis.md
│   ├── risk-register.md
│   └── hardening-checklist.md
└── evidence/
    └── verification-plan.md
```

## Key Findings

The assessment identified six major security threats.

The highest-rated risk is unauthorized disclosure of student information, with a risk score of 20 out of 25.

The recommended security priorities are:

1. Protect student information.
2. Strengthen authentication.
3. Enforce access permissions.
4. Protect academic records.
5. Improve monitoring and availability.

## Limitations

This is a conceptual threat model based on a fictional university portal. The risks and controls have not been validated against a real production application.


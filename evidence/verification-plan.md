
# Student Portal - Security Verification Plan

## Purpose

This document explains how the proposed security controls can be checked in an authorized test environment.

No real university systems or accounts are tested.

## Verification Activities

| ID | Security Control | Verification Method | Expected Result |
|---|---|---|---|
| V01 | Authentication | Review MFA configuration | MFA is enabled |
| V02 | Authorization | Test with two authorized test accounts | Students cannot view each other's records |
| V03 | Grade protection | Review lecturer and student permissions | Only authorized lecturers can edit grades |
| V04 | HTTPS | Inspect application configuration | Communication uses HTTPS |
| V05 | Audit logging | Review sample audit records | Important actions have timestamps and user IDs |
| V06 | Rate limiting | Review rate-limit configuration | Excessive requests are restricted |
| V07 | Database security | Review database permissions | Only authorized services can access records |
| V08 | Backup and recovery | Review backup and recovery procedures | Recovery procedures are documented |

## Evidence Rules

- Use only fictional data and authorized test environments.
- Do not collect real passwords or personal information.
- Do not expose confidential information in screenshots.
- Record findings accurately.
- Do not claim a control was tested unless evidence supports it.

## Conclusion

The verification plan provides a structured way to confirm whether recommended security controls are properly implemented.

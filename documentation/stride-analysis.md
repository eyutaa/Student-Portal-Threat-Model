
# STRIDE Threat Analysis

## Project: Student Portal

This assessment uses STRIDE to identify possible security threats affecting the fictional Student Portal.

### 1. Spoofing

**Threat:** An attacker uses stolen student credentials to impersonate a legitimate student.

**Affected asset:** Student accounts.

**Defensive controls:**
- Use multi-factor authentication (MFA).
- Apply strong password requirements.
- Implement login rate limiting.
- Notify users about suspicious logins.

### 2. Tampering

**Threat:** An unauthorized user modifies student grades or academic records.

**Affected asset:** Student grades and records.

**Defensive controls:**
- Enforce role-based access control (RBAC).
- Validate all input.
- Restrict database write permissions.
- Maintain audit logs.

### 3. Repudiation

**Threat:** A lecturer denies changing a student's grade because the system has insufficient activity records.

**Affected asset:** Academic records and audit information.

**Defensive controls:**
- Record important user activities.
- Include timestamps and user IDs in audit logs.
- Protect logs against unauthorized modification.
- Monitor suspicious activities.

### 4. Information Disclosure

**Threat:** A student accesses another student's private information due to an authorization weakness.

**Affected asset:** Personal information and grades.

**Defensive controls:**
- Enforce authorization checks on every request.
- Encrypt data in transit using HTTPS.
- Protect sensitive stored information.
- Avoid exposing private information in error messages.

### 5. Denial of Service

**Threat:** An attacker sends excessive requests, making the portal unavailable to legitimate users.

**Affected asset:** Portal availability.

**Defensive controls:**
- Apply rate limiting.
- Use traffic monitoring.
- Configure infrastructure-level DDoS protection.
- Maintain backups and recovery procedures.

### 6. Elevation of Privilege

**Threat:** A student gains lecturer or administrator permissions through an authorization weakness.

**Affected asset:** Administrative functions and academic records.

**Defensive controls:**
- Implement role-based access control.
- Apply least-privilege permissions.
- Verify permissions on the server.
- Review administrator accounts regularly.

## Conclusion

The STRIDE analysis identifies six major categories of threats. Strong authentication, authorization, encryption, logging, monitoring, and availability controls can reduce these risks.

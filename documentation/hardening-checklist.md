
# Student Portal - Security Hardening Checklist

## Priority 1: Critical Risks

### Protect Student Information
- [ ] Enforce authorization checks on every request.
- [ ] Ensure students can only access their own records.
- [ ] Use HTTPS for all application communication.
- [ ] Restrict database access to authorized services.
- [ ] Avoid exposing sensitive information in error messages.

### Verification
- Confirm that one student cannot access another student's records.
- Confirm that HTTP requests are redirected to HTTPS.
- Review database permissions.

## Priority 2: High Risks

### Secure Authentication
- [ ] Require strong passwords.
- [ ] Enable multi-factor authentication.
- [ ] Apply login rate limiting.
- [ ] Notify users about suspicious login activity.

### Protect Academic Records
- [ ] Restrict grade editing to authorized lecturers.
- [ ] Require additional authorization for administrative actions.
- [ ] Record grade changes in audit logs.
- [ ] Review permissions regularly.

### Prevent Privilege Escalation
- [ ] Implement role-based access control.
- [ ] Apply least-privilege permissions.
- [ ] Validate permissions on the server.
- [ ] Protect administrator accounts with MFA.

### Improve Availability
- [ ] Configure rate limiting.
- [ ] Monitor unusual traffic.
- [ ] Maintain regular backups.
- [ ] Prepare a service recovery procedure.

## Priority 3: Medium Risks

### Improve Accountability
- [ ] Record important user activities.
- [ ] Include timestamps and user identifiers.
- [ ] Protect logs from unauthorized changes.
- [ ] Review logs regularly.

## Final Security Review

- [ ] Review all six STRIDE threat categories.
- [ ] Confirm that every critical and high risk has a mitigation.
- [ ] Assign responsibility for each security control.
- [ ] Review security controls periodically.

## Expected Outcome

Following this checklist will help improve confidentiality, integrity, availability, authentication, authorization, and accountability across the Student Portal.

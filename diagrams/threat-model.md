
# Student Portal Threat Model

## Threat Model Diagram

The following diagram illustrates the users, application components, data storage, external dependencies, and trust boundaries of the fictional Student Portal.

![Student Portal Threat Model](threat-model-image.png)

## Diagram Explanation

### Users
- Students
- Lecturers
- Administrators

### Application Components
- Web Application
- Authentication Service
- Student Database

### External Dependency
- Email Service Provider

### Trust Boundaries
1. User devices to the web application.
2. Web application to internal database services.
3. Web application to external email services.

### Data Flows
- Users send requests to the web application.
- Authentication service verifies user identities.
- The application accesses authorized database records.
- The application sends password-reset requests to the email provider.

## Security Considerations

All communication should be protected using HTTPS. Authentication, authorization, database permissions, and audit logging should be properly implemented.

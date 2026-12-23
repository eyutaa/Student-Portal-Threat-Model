
# Student Portal - System Overview

## 1. Introduction

The Student Portal is a fictional university web application designed to help students, lecturers, and administrators manage academic information securely.

## 2. System Users

### Students
- Log in using their accounts.
- View personal information.
- View grades and course information.
- Request password resets.

### Lecturers
- Log in using lecturer accounts.
- Upload student grades.
- Manage course information.

### Administrators
- Create and manage user accounts.
- Manage student and lecturer records.
- Assign roles and permissions.

## 3. Main System Components

1. Web Browser: Users access the portal through a browser.
2. Web Application: Processes user requests.
3. Authentication Service: Verifies user identities.
4. Database: Stores accounts, grades, and personal information.
5. Email Service: Sends password-reset messages.

## 4. Important Data

| Data | Sensitivity |
|---|---|
| Student names | Medium |
| Email addresses | Medium |
| Password hashes | High |
| Student grades | High |
| Personal records | High |
| Administrator credentials | Critical |

## 5. External Dependencies

- Email service provider.
- Internet connection.
- User devices and web browsers.

## 6. Trust Boundaries

### Boundary 1: User Device to Web Application
Users access the portal over the internet. Untrusted requests must be validated.

### Boundary 2: Web Application to Database
Only authorized application services should access sensitive database records.

### Boundary 3: Web Application to Email Provider
The application communicates with an external email service. This connection must be protected.

## 7. Security Objectives

- Confidentiality: Prevent unauthorized access to private information.
- Integrity: Prevent unauthorized changes to grades and records.
- Availability: Keep the portal accessible.
- Authentication: Verify user identities.
- Authorization: Ensure users only access permitted functions.
- Accountability: Maintain useful security logs.

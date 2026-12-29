# Enterprise IAM Lab — Microsoft Entra ID

## Project Overview

A hands-on Identity and Access Management (IAM)
project conducted in an independent Microsoft
Entra ID lab for a fictional organization,
Northstar Financial Services.

The project demonstrates identity administration,
access governance, least privilege, identity
lifecycle management, and technology risk assessment.

## Lab Environment

- Microsoft Azure
- Microsoft Entra ID Free
- 4 fictional employee identities
- 3 departmental security groups
- 1 simulated enterprise application
- System-generated audit and sign-in logs

## Skills Demonstrated

- User provisioning and deprovisioning
- Role-Based Access Control (RBAC)
- Security group management
- Least privilege
- Administrative role assignment
- Enterprise application access management
- Authentication control assessment
- Joiner-Mover-Leaver (JML) lifecycle management
- Privilege creep identification
- Audit evidence collection and validation
- Risk identification and remediation verification

## Practical Implementation

### 1. Identity Provisioning

Created four fictional employee accounts with
department, job title, employment type, employee ID,
hire date, and organizational attributes.

### 2. Security Groups and RBAC

Created Finance, Human Resources, and IT
security groups and assigned employees according
to their business responsibilities.

### 3. Administrative Access

Assigned the Password Administrator role to the
IT Support Analyst instead of granting excessive
Global Administrator privileges.

### 4. Authentication Controls

Verified Security Defaults, performed a password
reset and forced password change, tested employee
authentication, and reviewed sign-in logs.

### 5. Enterprise Application Access

Created a simulated Finance Portal in Microsoft
Entra ID, configured assignment requirements, and
restricted direct assignments to authorized
Finance employees.

### 6. Identity Lifecycle Management

Simulated an employee transfer from Finance to HR.

Identified retained Finance group membership and
a direct application assignment, removed
inappropriate assignments, and verified updated
HR group membership.

Simulated the departure of a privileged IT employee
by disabling the account, revoking sessions,
removing the administrative role, and removing
security group membership.

## Final Access State

| Employee | Department | Group | Finance Portal | Status |
|---|---|---|---|---|
| Emma Wilson | HR | SG-HR | Not assigned | Active |
| Daniel Carter | Finance | SG-Finance | Assigned | Active |
| Sarah Mitchell | HR | SG-HR | Not assigned | Active |
| Alex Morgan | IT | None | Not assigned | Disabled |

## Key Risk and Control Observations

| Observation | Risk | Recommended Action |
|---|---|---|
| Retained access after employee transfer | Unauthorized access | Review and remove previous access |
| Direct application assignments | Access may remain after group removal | Review all access paths |
| Privileged employee departure | Unauthorized administrative activity | Disable account, revoke sessions and remove roles |
| MFA not enforced during initial test | Authentication control not yet verified | Retest after the tenant grace period |

## Audit Evidence

Evidence includes identity records, security group
memberships, administrative role assignments, audit
logs, sign-in logs, enterprise application settings,
and before-and-after remediation screenshots.

## Scope and Limitations

This is an independent training lab using fictional
employee information, not a production environment.

Custom Conditional Access policies were designed
conceptually because of licensing limitations.
MFA enforcement requires follow-up testing.
SAML configuration was explored but end-to-end SSO
was not implemented against a functioning application.

## Author

Mahek Grover

Focus: Identity Governance, IAM, Technology Risk,
IT Audit, and Governance, Risk & Compliance (GRC).

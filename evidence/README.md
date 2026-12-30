# Lab evidence index

These screenshots document a simulated Microsoft Entra ID environment for Northstar Financial Services, a fictional organization. The four employees are synthetic lab identities. Screenshots are point-in-time records, not independent audit assurance.

The public copies use permanent opaque masks over account identifiers, personal contact information, tenant-specific identifiers, IP addresses, application URLs and certificate thumbprints where visible. No control outcomes, dates, fictional employee names or substantive configuration values were intentionally altered. The source screenshots are retained privately. Numbering matches the project access matrix and risk assessment.

## Identity provisioning and audit trail

| Evidence | Observation |
| --- | --- |
| [01 – User provisioning](01_User_Provisioning.png) | Emma appears as a member account. The administrator's identifying information is masked. |
| [02 – User creation audit log](02_User_Creation_Audit_Log.png) | Modified properties for Emma, including enabled state, job attributes and employee hire date. This is the Modified Properties tab, not the Activity tab or a success-status record. |
| [03 – Audit log target](03_Audit_Log_Target.png) | User target for the Emma account; tenant domain and object ID masked. |
| [04 – Modified properties](04_Audit_Log_Modified_Properties.png) | A second view of the same modified-property details as 02. |
| [05 – Employee directory](05_Employee_Directory.png) | Four fictional employees plus the administrator, whose identity is masked. |

## Group-based access and privileged administration

| Evidence | Observation |
| --- | --- |
| [06 – Finance group](06_Finance_Group_Membership.png) | Daniel and Emma are direct members before Emma's transfer. |
| [07 – HR group](07_HR_Group_Membership.png) | Sarah is a direct member before Emma's transfer. |
| [08 – IT group](08_IT_Group_Membership.png) | Alex is a direct member before offboarding. |
| [09 – Security groups](09_Security_Groups_Overview.png) | Three assigned cloud security groups. |
| [10 – Password Administrator assignment](10_Password_Administrator_Assignment.png) | Alex has the direct Directory-scope role assignment. |
| [11 – Privileged role audit record](11_Privileged_Role_Assignment_Audit_Log.png) | Audit activity for adding a member to a role and the target identity. The role assignment itself is shown in 10. |

## Authentication and application access

| Evidence | Observation |
| --- | --- |
| [12 – Security defaults](12_Security_Defaults_Enabled.png) | Security defaults are enabled. This configuration screenshot does not establish MFA for every sign-in. |
| [13 – Sign-in test](13_Employee_Sign_In_Test.png) | Successful interactive sign-in with single-factor authentication. |
| [14 – Security defaults sign-in result](14_Security_Defaults_Sign_In_Result.png) | Security Defaults / MfaRegistration is shown as not applied for the selected sign-in. MFA validation remains open. |
| [15 – Enterprise application](15_Enterprise_Application_Overview.png) | Simulated Northstar Finance Portal created. |
| [16 – Access configuration](16_Application_Access_Configuration.png) | Assignment required, enabled for sign-in, and visible to users. |
| [17 – Finance application assignments](17_Finance_Application_Access_Assignments.png) | Daniel and Emma have direct user-role assignments before the mover remediation. |
| [18 – SAML configuration review](18_SAML_Configuration_Review.png) | SAML settings explored; required Entity ID and Reply URL are not configured. End-to-end SSO was not tested. |

## Joiner–mover–leaver remediation

| Evidence | Observation |
| --- | --- |
| [19 – Mover: pre-remediation group](19_Mover_Pre_Remediation_Group.png) | Emma still belongs to SG-Finance. |
| [20 – Mover: pre-remediation application](20_Mover_Pre_Remediation_Application.png) | Emma still has a direct Finance Portal assignment. |
| [21 – Mover: post-remediation group](21_Mover_Post_Remediation_Group.png) | Emma now belongs to SG-HR; the earlier Finance group is absent. |
| [22 – Mover: post-remediation application](22_Mover_Post_Remediation_Application.png) | No application assignments are shown for Emma. |
| [23 – Leaver: account disabled](23_Leaver_Account_Disabled.png) | Alex's account is disabled; the screenshot predates subsequent group and role removal. |
| [24 – Leaver: sessions revoked](24_Leaver_Sessions_Revoked.png) | A success notification confirms the session-revocation operation. |
| [25 – Leaver: privileged role removal](25_Leaver_Privileged_Role_Removed.png) | A success notification confirms the removal operation, but the table still shows the role. A refreshed role list is required to verify the final assignment state. |
| [26 – Leaver: group removal](26_Leaver_Group_Membership_Removed.png) | Success notification and an empty group membership list. |

## Evidence limitations

The source matrix and report reflect the earlier assessment snapshot. This later review confirms the visible account-disabled and group-removal states for Alex, and the session-revocation notification, but does not prove a blocked sign-in or complete absence of residual access. A fresh Assigned roles screenshot is needed to close the role-removal check. A correctly targeted user-creation Activity-tab screenshot would improve audit trail completeness. The simulated application has no functioning application backend; SAML and actual permitted/denied application sessions remain untested. The sign-in test did not demonstrate MFA.

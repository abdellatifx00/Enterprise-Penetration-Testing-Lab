# Security Findings and Remediation

The December 2026 assessment uses qualitative lab impact ratings rather than numerical CVSS scores. Seven findings were rated in the original report. The following portfolio summary preserves those ratings and focuses on defensive improvements.

| ID | Severity | Finding | Impact | Recommended mitigation | Verification |
| --- | --- | --- | --- | --- | --- |
| F01 | Critical | Tier 1 credentials exposed on a Tier 2 workstation | Administrative tier separation failed. | Rotate affected credentials, end exposed sessions, restrict higher-tier sign-ins. | Review logon auditing and verify denied lower-tier sign-ins. |
| F02 | High | Excessive write access to privileged service executable | Service code integrity and service-account privileges were at risk. | Restrict executable and parent-directory write access; review service identity privileges. | Read back effective permissions and validate expected service operation. |
| F03 | High | OS command injection in portal diagnostics | Application input could reach operating-system commands. | Replace shell-based diagnostics with a constrained API, strictly validate input, apply least privilege. | Retest input handling and service permissions. |
| F04 | High | Weak reporting-service credential and delegated access | Compromised service credentials placed delegated access at risk. | Rotate credentials, use managed service identities where supported, restrict delegation. | Review service principal and delegation configuration. |
| F05 | High | Kerberos pre-authentication disabled | Weak account configuration exposed authentication material and internal data access. | Enable pre-authentication, rotate credentials, review exceptions. | Audit account settings and approved share access. |
| F06 | High | Sensitive information in legacy backup documentation | Internal documentation exposed a usable service identity. | Remove credential hints, rotate credentials, restrict share access, remove unnecessary interactive logon rights. | Test authorized backup functions and denied interactive access. |
| F07 | Informational | Public staff directory supported account identification | Public information reduced uncertainty about directory usernames. | Review business need for public staff information and monitor repeated account-validation attempts. | Review published data and authentication telemetry. |

## Additional observation: insecure file upload

The project participant clarified that insecure file upload provided initial reverse-shell access. The original report documents the attachment interface and a web-origin session but does not independently link the two. This clarification is not a newly rated finding; the original seven-finding severity breakdown is unchanged. Review server-side upload validation, non-executable storage and processing isolation.

## Additional remediation priorities

- Review privileged group membership and protected-object permissions against an approved baseline.
- Validate network segmentation and restrict inter-segment service access to documented business requirements.
- Review server-side attachment validation, storage, and processing isolation.
- Preserve the original evidence securely and record remediation retest results separately.

## Status

These are recommended corrective actions from the assessment. Remediation implementation and retesting are not established by the supplied report.

**Source:** [Enterprise AD Unified Assessment](Enterprise_AD_Assessment_Public.pdf), pp. 8–14 and 92–93.

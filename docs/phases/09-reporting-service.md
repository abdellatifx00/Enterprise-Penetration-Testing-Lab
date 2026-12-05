# Phase 09 — Reporting service and delegated identity

## Objective

Review service authentication and delegation configuration.

## Assessment and observed result

Directory data and graph analysis documented a reporting-service SPN and constrained delegation. Offline testing recovered its password.

## Evidence

E166, E198, E200–E205; pp. 53–57. See the [technical assessment report](../Enterprise_AD_Assessment_Public.pdf) for the published exhibits.

## Verification limits

Credential recovery and delegated access are distinct findings; a registered SPN alone does not establish delegation.

## Security implications and remediation

F04. Rotate the service credential, consider managed service identities and restrict delegation to required targets.

Remediation is recommended; implementation and retesting are not confirmed.

[All phases](README.md) · [Findings](../security-findings.md) · [Assessment summary](../assessment-summary.md)

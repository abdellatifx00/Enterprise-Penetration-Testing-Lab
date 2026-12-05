# Phase 13 — Service test and domain-level impact

## Objective

Evaluate the final evidence of privileged access and service test behavior.

## Assessment and observed result

A domain-controller session and privileged test-account memberships were documented. The service test wrote account-labelled values, and a protected-object description edit was recorded.

## Evidence

E008–E015, E046–E054; pp. 85–91. See the [technical assessment report](../Enterprise_AD_Assessment_Public.pdf) for the published exhibits.

## Verification limits

The project participant reports successful selective DCSync targeting two lab accounts. The reviewed test source used fixed values, so DCSync was not independently verified by the supplied exhibits. Successful-session credential provenance and security descriptor propagation remain unverified.

## Security implications and remediation

Domain impact; F02. Review privileged memberships and protected-object permissions, rotate exposed credentials and verify changes against a trusted baseline.

Remediation is recommended; implementation and retesting are not confirmed.

[All phases](README.md) · [Findings](../security-findings.md) · [Assessment summary](../assessment-summary.md)

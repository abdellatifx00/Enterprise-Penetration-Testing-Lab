# Phase 12 — Tier 1 service integrity

## Objective

Assess the integrity of privileged service executables.

## Assessment and observed result

A Tier 1 host session was recorded. The service configuration identified a privileged logon identity, and executable permissions granted excessive modification rights to Tier 1 administrators.

## Evidence

E156, E167, E191, E192; pp. 80–84. See the [technical assessment report](../Enterprise_AD_Assessment_Public.pdf) for the published exhibits.

## Verification limits

Shell identity, configured service logon and executable ACL are separate observations.

## Security implications and remediation

F02 (High). Restrict executable and parent-directory write access; review service-account privileges and verify effective permissions.

Remediation is recommended; implementation and retesting are not confirmed.

[All phases](README.md) · [Findings](../security-findings.md) · [Assessment summary](../assessment-summary.md)

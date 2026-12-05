# Phase 11 — Tier 1 credentials on a Tier 2 workstation

## Objective

Evaluate credential isolation between administrative tiers.

## Assessment and observed result

A memory artifact analysis contained a higher-tier administrator logon record and NT credential material. A later session identified the Tier 1 host.

## Evidence

E075–E098, E156; pp. 64–79. See the [technical assessment report](../Enterprise_AD_Assessment_Public.pdf) for the published exhibits.

## Verification limits

The failed operation and enabled endpoint protection reading do not establish causation; binary display does not prove encryption.

## Security implications and remediation

F01 (Critical). Rotate affected credentials, terminate exposed sessions and prohibit higher-tier logons on lower-tier systems.

Remediation is recommended; implementation and retesting are not confirmed.

[All phases](README.md) · [Findings](../security-findings.md) · [Assessment summary](../assessment-summary.md)

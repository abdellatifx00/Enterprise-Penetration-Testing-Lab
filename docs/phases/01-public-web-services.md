# Phase 01 — Public web services

## Objective

Evaluate exposed web application functionality and input handling.

## Assessment and observed result

The storefront and staff portal were identified. The diagnostic feature returned the web process identity and hostname, establishing OS command execution. A separate web-origin reverse shell was recorded. The project participant subsequently confirmed that insecure file upload was the initial access vector, distinct from the diagnostic command injection finding.

## Evidence

E176–E189; pp. 16–25. See the [technical assessment report](../Enterprise_AD_Assessment_Public.pdf) for the published exhibits.

## Verification limits

The participant's clarification identifies the initial access vector; the original captures alone do not independently establish the link between the upload and the recorded session.

## Security implications and remediation

F03, F07. Replace shell-based diagnostics with a constrained API; validate input and isolate attachment processing.

Remediation is recommended; implementation and retesting are not confirmed.

[All phases](README.md) · [Findings](../security-findings.md) · [Assessment summary](../assessment-summary.md)

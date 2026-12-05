# Project Status

**Assessment completed — December 2026.** Remediation implementation and retesting are not confirmed.

## Lab deployment

- [x] Design virtual network architecture.
- [x] Deploy pfSense and configure network interfaces.
- [x] Establish Windows Server, Active Directory and client environment.
- [x] Deploy Ubuntu web infrastructure and OWASP Juice Shop.
- [x] Document the logical network topology.

## Phase 1: Web Application Penetration Testing

- [x] Assess exposed web services and application inputs.
- [x] Document demonstrated operating-system command execution.
- [x] Record web-origin reverse-shell access through participant-reported insecure file upload, distinguishing it from the diagnostic command injection finding.
- [x] Document findings, impact and remediation recommendations.

## Phase 2: Internal Network and Active Directory Assessment

- [x] Assess internal service reachability and network boundaries.
- [x] Evaluate directory identity, authentication and service-account configuration.
- [x] Assess delegation and administrative tier isolation.
- [x] Document privileged-service integrity weaknesses.
- [x] Record domain-controller access and privileged test-account membership.
- [x] Record participant-reported selective DCSync outcome.
- [ ] Independently verify Active Directory secret replication (DCSync).
- [ ] Independently verify protected-object security descriptor propagation.

## Final deliverables

- [x] Document all thirteen assessment phases individually ([phase index](docs/phases/README.md)).

- [x] Produce final technical assessment report with evidence and limitations.
- [x] Upload the [publication copy of the report](docs/Enterprise_AD_Assessment_Public.pdf) to the documentation branch.
- [x] Publish a portfolio-oriented assessment summary and rated findings.
- [x] Document remediation priorities and verification checks.
- [ ] Review and sanitize additional screenshots before public release.
- [ ] Implement recommended remediation and document retest results.

## Update policy

Tasks are marked complete only when supported by the project report. Potential risks and unverified claims are distinguished from demonstrated outcomes. The original report is retained separately; the publication copy is linked above.

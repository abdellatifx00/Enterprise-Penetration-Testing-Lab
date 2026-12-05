# Final Assessment Summary

**Engagement:** Enterprise Active Directory Testing Lab  
**Program:** Digital Egypt Pioneers Initiative (DEPI) — Vulnerability Analyst and Penetration Tester  
**Assessment:** December 2026

## Scope and methodology

The assessment was conducted in an isolated VirtualBox lab comprising a Kali assessment network, a web-facing DMZ, and a Windows corporate network. pfSense provided routing between the three segments. The team evaluated web application security, internal network reachability, directory identity and authentication, and administrative tier isolation.

An evidence-led methodology distinguished directly observed results, reported events, and unresolved claims. This portfolio summary omits raw credentials, tokens, payloads, and sensitive evidence.

## Assessment coverage

| Area | Observed result | Evidence references |
| --- | --- | --- |
| Public web services | Diagnostic input demonstrated OS command execution. Insecure file upload was the participant-reported initial access vector; a web-origin reverse shell was recorded. | E181–E189 |
| Network boundaries | Internal service reachability was observed under the tested network conditions. | E073, E113, E143 |
| Identity and authentication | Account exposure, weak authentication settings, and access to internal documents were documented. | E001, E003–E006, E055, E062, E063 |
| Service identities | Weak service credentials and unnecessary interactive access increased risk. | E148, E150–E153, E200–E205 |
| Directory relationships | Directory relationship analysis and workstation access were documented. | E043, E044, E197–E205 |
| Administrative tier isolation | A higher-tier credential was exposed on a lower-tier workstation. | E095, E098, E156 |
| Privileged service integrity | A privileged service executable had excessive write permissions; service execution identity was observed. | E050, E191, E192 |
| Domain impact | A domain-controller session and privileged test-account group memberships were recorded. | E010, E014 |

Evidence identifiers refer to the assessment report; see the [publication copy (PDF)](Enterprise_AD_Assessment_Public.pdf). Selected external cloud authorization exhibits are excluded.

## Findings

See [Security findings and remediation](security-findings.md) for the seven rated findings from the report.

## Verification limits

- The project participant clarified that insecure file upload, rather than the diagnostic command injection, provided the initial reverse shell. The original captures do not independently establish the causal link.
- Network observations establish reachability for tested services, not the exact historical firewall-rule decisions.
- A domain-controller session and privileged group membership are documented, but the credential provenance for the successful session is unverified.
- The project participant reports successful selective DCSync targeting two lab accounts. The service test source in the supplied report used fixed output values; the report therefore does not independently demonstrate replication or secret provenance.
- A protected-object description edit does not establish security descriptor propagation.

## Outcome

The assessment documented significant weaknesses in application input handling, identity hygiene, and administrative tier isolation. The report proposes prioritized remediation and verification checks. These are recommendations, not claims that remediation has already been implemented.

**Source:** [Enterprise AD Unified Assessment, December 2026](Enterprise_AD_Assessment_Public.pdf), pp. 3–15 and 85–93.

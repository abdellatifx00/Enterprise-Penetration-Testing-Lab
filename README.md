# Enterprise Network, Web Application & Active Directory Penetration Testing Lab

**DEPI — Vulnerability Analyst and Penetration Tester | December 2026**

## Overview

An end-to-end security assessment of an isolated enterprise-style environment integrating web applications, network infrastructure, and Active Directory. The project examines how weaknesses across separate security boundaries can combine to affect an organization's security posture.

**Status:** Lab deployment and assessment completed; remediation recommendations documented. See [project status](PROJECT-STATUS.md).

## Lab Architecture

The environment uses Oracle VirtualBox and pfSense to separate three network segments:

| Segment | Subnet | Role |
| --- | --- | --- |
| Penetration Testing LAN | 10.10.20.0/24 | Kali Linux assessment workstation |
| Web LAN / DMZ | 10.10.30.0/24 | Ubuntu, Nginx, OWASP Juice Shop and staff portal |
| Corporate LAN | 10.10.10.0/24 | Active Directory domain controller, member server and administrative workstations |

![Original lab network topology](screenshots/Network_Diagram%20.png)

The diagram represents the logical lab architecture, not independent proof of firewall enforcement.

## Project Objectives

- Design and deploy an integrated, segmented enterprise lab.
- Evaluate web application security and network isolation.
- Assess directory identity, authentication and administrative tier boundaries.
- Document validated weaknesses, observed impact and verification limitations.
- Prioritize remediation and define defensive retesting objectives.

## Assessment Outcomes

| Area | Result |
| --- | --- |
| Web application security | OS command injection was demonstrated in a diagnostic feature. The project participant reports that insecure file upload provided the initial reverse-shell access. |
| Network security | Internal service reachability was documented. |
| Active Directory security | Weak authentication settings, service-account exposure and delegated-access risks were identified. |
| Administrative tiers | Higher-tier credential exposure and excessive privileged-service file permissions were documented. |
| Domain impact | A domain-controller session and privileged test-account memberships were recorded. |

The final report contains **13 assessment phases** and **seven rated findings**: one Critical, five High and one Informational. The project participant reports successful selective DCSync targeting two lab accounts. The supplied report does not independently verify replication or the provenance of the returned values.

## Technology Stack

- **Virtualization:** Oracle VirtualBox
- **Firewall:** pfSense
- **Assessment OS:** Kali Linux
- **Server environment:** Windows Server and Ubuntu Server
- **Web infrastructure:** Nginx, Docker, OWASP Juice Shop and staff portal
- **Identity infrastructure:** Active Directory Domain Services

## Documentation

- [Assessment phases — 13 individual write-ups](docs/phases/README.md)

- **[Full technical assessment report (PDF)](docs/Enterprise_AD_Assessment_Public.pdf)** — 94 pages, including the original lab exhibits with external authorization material excluded.

- [Network architecture and technical documentation](docs/README.md)
- [Final assessment summary](docs/assessment-summary.md)
- [Security findings and remediation](docs/security-findings.md)
- [Network diagrams](diagrams/README.md)
- [Lab setup screenshots](screenshots/README.md)
- [Project status](PROJECT-STATUS.md)

## Disclaimer

This project was conducted in an isolated, authorized educational lab. The public repository focuses on validated observations and defensive recommendations. The accompanying report documents an intentionally vulnerable virtual lab; external cloud authorization material has been excluded from the publication copy.

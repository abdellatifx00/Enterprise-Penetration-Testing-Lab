# Technical Documentation

## Documentation index

- [Assessment phases — 13 individual write-ups](phases/README.md)

- **[Full technical assessment report (PDF)](Enterprise_AD_Assessment_Public.pdf)**

- [Final assessment summary](assessment-summary.md)
- [Security findings and remediation](security-findings.md)
- [Project status](../PROJECT-STATUS.md)
- [Original network topology](../screenshots/Network_Diagram%20.png)

## Network Architecture

The lab uses pfSense to route between three isolated lab network segments.

```mermaid
flowchart TB
    K["Kali Linux — Assessment workstation"]
    FW["pfSense Firewall"]
    WEB["Ubuntu — Nginx, Juice Shop, staff portal"]
    DC["DC01 — Active Directory"]
    MEM["Member server"]
    CLIENT["Support and administrative workstations"]
    K ---|"Pentest LAN"| FW
    FW ---|"Web LAN / DMZ"| WEB
    FW ---|"Corporate LAN"| DC
    DC --- MEM
    DC --- CLIENT
```

## Network Design Rationale

| Segment | Subnet | Gateway | Purpose |
| --- | --- | --- | --- |
| Pentest LAN | 10.10.20.0/24 | 10.10.20.1 | Assessment workstation |
| Web LAN / DMZ | 10.10.30.0/24 | 10.10.30.1 | Web application infrastructure |
| Corporate LAN | 10.10.10.0/24 | 10.10.10.1 | Domain services, member server and administrative workstations |

The corporate directory uses the isolated lab domain org.local. The logical diagram describes intended architecture, not proof of the enforcement of every firewall rule.

## Assessment scope

The final report covers web application security, internal network reachability, directory identity and authentication, and Windows privilege and tier isolation. Observed connectivity is specific to the test position, destination, protocol and time.

The publication copy of the assessment report includes lab exhibits and excludes selected external cloud authorization material. The original unredacted report is retained separately.

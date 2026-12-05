# Network and Assessment Diagrams

## Original network topology

![Lab topology](../screenshots/Network_Diagram%20.png)

## Logical architecture

```mermaid
flowchart TB
  K["Assessment LAN — Kali"]
  F["pfSense"]
  W["DMZ — Web infrastructure"]
  C["Corporate LAN — Windows and Active Directory"]
  K --- F
  F --- W
  F --- C
```

## Assessment coverage

```mermaid
flowchart TD
  A["Web application security"] --> B["Network boundary assessment"]
  B --> C["Identity and authentication review"]
  C --> D["Administrative tier isolation"]
  D --> E["Service integrity and domain impact"]
  E --> F["Findings and remediation"]
```

These diagrams describe scope and assessment coverage, not instructions for exploitation or proof of every intermediate transition.

See the [full technical report](../docs/Enterprise_AD_Assessment_Public.pdf) and [phase documentation](../docs/phases/README.md).

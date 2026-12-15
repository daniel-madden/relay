# RELAY

### Agents change. Expectations shouldn't.

![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)
![Language](https://img.shields.io/badge/Language-TypeScript-3178C6)
![Architecture](https://img.shields.io/badge/Architecture-Browser--Native-555555)
![Status](https://img.shields.io/badge/Status-In_Development-orange)
![Specification](https://img.shields.io/badge/Agentic_Web-MVP_0.3-blue)

RELAY is a lightweight, browser-native behavioral contract tester for the Open Agentic Web.

It transforms observable agent executions into portable, deterministic, independently evaluable behavioral contracts.

> Maximum utility. Minimum machinery.

---

## Overview

An agent network can remain structurally valid while its behavior changes significantly.

Changing a language model, updating instructions, modifying a tool, or upgrading a runtime can introduce unexpected behavior without producing conventional software errors.

**Successful execution does not necessarily imply correct behavior.**

RELAY addresses this distinction by establishing explicit, machine-checkable expectations against observable agent behavior.

## Workflow

```mermaid
flowchart LR
    A[Import] --> B[Execute]
    B --> C[Observe]
    C --> D[Assert]
    D --> E[Compare]
    E --> F[Export]
    F -.-> A
```

| Operation | Responsibility |
| :--- | :--- |
| **Import** | Load compatible agent networks and behavioral contracts. |
| **Execute** | Run networks using the official Open Agentic Web runtime. |
| **Observe** | Capture and normalize supported execution events. |
| **Assert** | Establish deterministic behavioral expectations. |
| **Compare** | Detect behavioral regressions across executions. |
| **Export** | Preserve portable contracts and sanitized evidence. |

## Behavioral Contracts

A behavioral contract defines explicit expectations against observable execution events.

Examples include:

- A particular agent must be invoked.
- A specified tool must not be invoked.
- An operation must precede another operation.
- An execution must remain within a defined invocation limit.
- A prohibited action must not be attempted.

Each supported assertion produces one of three outcomes:

| Result | Meaning |
| :--- | :--- |
| `PASS` | Available evidence satisfies the assertion. |
| `FAIL` | Available evidence contradicts the assertion. |
| `UNKNOWN` | Available evidence is insufficient to establish an outcome. |

Incomplete observation must never be mistaken for evidence of compliance.

Identical contracts evaluated against identical evidence must produce identical results.

## Architecture

```mermaid
flowchart TD
    A[Open Agentic Web Network]
    B[Official Browser Runtime]
    C[Structured Execution Events]
    D[RELAY Normalization Layer]
    E[Deterministic Contract Evaluator]
    F[Behavioral Comparison]
    G[Portable Contract and Evidence]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
```

RELAY is designed as a thin behavioral testing layer over the official Open Agentic Web runtime.

The evaluation core remains independent of language model inference, runtime implementation details, and presentation logic.

## Design Principles

- **Minimalism:** Every component must justify its existence.
- **Determinism:** Identical contracts and evidence must produce identical evaluations.
- **Portability:** Contracts and evidence must remain independently usable.
- **Interoperability:** Adopt established specifications rather than introduce proprietary protocols.
- **Transparency:** Distinguish observed facts from inferred conclusions.
- **Privacy:** Minimize the collection and export of sensitive information.
- **Independence:** No mandatory centralized application service.
- **Reproducibility:** Results must be independently inspectable and repeatable within their declared scope.
- **Efficiency:** Reuse existing infrastructure rather than unnecessarily duplicate it.
- **Accessibility:** Provide a straightforward interface without requiring specialized tooling.

## Technology Stack

| Component | Technology |
| :--- | :--- |
| Language | TypeScript |
| Build system | Vite |
| Interface | Native HTML and CSS |
| Execution | Official Open Agentic Web runtime |
| Evaluation | Deterministic TypeScript |
| Data interchange | JSON |
| Cryptography | Web Crypto API |
| Deployment | Static HTTPS |
| License | Apache 2.0 |

## Engineering Constraints

The initial release deliberately excludes:

- Mandatory user accounts.
- Centralized databases.
- Proprietary communication protocols.
- Custom language models.
- Mandatory application servers.
- Unnecessary UI frameworks.
- External application telemetry.
- General-purpose agent orchestration.
- Automatic replay of external side effects.

Additional infrastructure must be justified by a demonstrated technical requirement.

## Scope and Limitations

RELAY is not a general-purpose agent framework, security firewall, model evaluator, or formal verification system.

It evaluates explicitly defined expectations against available execution evidence.

It does not establish:

- Universal agent correctness.
- Comprehensive system security.
- The absence of unobserved behavior.
- The success of external transactions without supporting evidence.
- Deterministic behavior from probabilistic language models.

Recorded evidence can be independently re-evaluated without repeating external operations.

Live agent executions may remain nondeterministic.

## Development Status

> [!NOTE]
> RELAY is currently under active development. Architectural descriptions and intended capabilities in this document should not be interpreted as claims of completed implementation or verified compliance.

### Roadmap

- [ ] Establish repository foundations.
- [ ] Implement deterministic contract evaluation.
- [ ] Integrate the official browser runtime.
- [ ] Implement execution event normalization.
- [ ] Implement network and contract ingress.
- [ ] Implement behavioral regression detection.
- [ ] Implement portable evidence export.
- [ ] Implement offline evidence evaluation.
- [ ] Establish cross-origin interoperability.
- [ ] Complete adversarial testing.
- [ ] Verify applicable specification conformance.
- [ ] Publish reproducible verification evidence.
- [ ] Deploy public application.
- [ ] Complete competition submission.

Capabilities will be considered implemented only when supported by reproducible verification evidence.

## Open Agentic Web Challenge

RELAY is being developed as an independent submission to the Cognizant Open Agentic Web Challenge.

| Detail | Information |
| :--- | :--- |
| Competition | Open Agentic Web Challenge |
| Sponsor | Cognizant |
| Target specification | Worldwide Agentic Web MVP Profile 0.3 |
| Submission deadline | January 11, 2027 |
| Development model | Open source |
| Submission status | In development |

### Official Resources

- [Competition Overview](https://cognizant-agenticweb.devpost.com/)
- [Official Competition Rules](https://cognizant-agenticweb.devpost.com/rules)
- [Worldwide Agentic Web](https://worldwideagenticweb.org/)
- [Official Agentic Web Repository](https://github.com/cognizant-ai-labs/agentic-web)
- [MVP Technical Specification](https://github.com/cognizant-ai-labs/agentic-web/blob/main/docs/worldwide_agentic_web_mvp_spec.md)
- [Official Development Skill](https://github.com/cognizant-ai-labs/agentic-web/tree/main/skills/agentify-website)
- [Community Implementations](https://github.com/cognizant-ai-labs/agentic-web/blob/main/docs/agentic_websites.md)

RELAY is independently developed and is not officially affiliated with or endorsed by the competition organizers.

## Author

**Daniel P. Madden**

Independent research and development.

[![Website](https://img.shields.io/badge/Website-danielpmadden.com-black)](https://danielpmadden.com/)
[![GitHub](https://img.shields.io/badge/GitHub-daniel--madden-181717?logo=github)](https://github.com/daniel-madden)

## License

Copyright © 2026 Daniel P. Madden.

Licensed under the [Apache License, Version 2.0](LICENSE).

Third-party components remain subject to their respective licenses.

---

**The interface is disposable. The behavioral contract is portable.**

**The agent may be probabilistic. The evaluation need not be.**

**RELAY — Agents change. Expectations shouldn't.**
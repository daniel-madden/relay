RELAY

Agents change. Expectations shouldn’t.

RELAY is a lightweight, browser-native behavioral contract tester for the Open Agentic Web.

It transforms observable agent executions into portable, deterministic, independently evaluable behavioral contracts.

The Problem

An agent network can remain structurally valid while its behavior changes significantly.

Changing a language model, updating instructions, modifying a tool, or upgrading a runtime can introduce unexpected behavior without producing conventional software errors.

Successful execution does not necessarily imply correct behavior.

RELAY addresses this distinction.

The Solution

RELAY provides a minimal, portable workflow for establishing and testing explicit expectations about agent behavior.

Import → Execute → Observe → Assert → Compare → Export

* Import: Load compatible agent networks and existing behavioral contracts.
* Execute: Run agent networks using the official Open Agentic Web runtime.
* Observe: Capture and normalize supported execution events.
* Assert: Establish deterministic, machine-checkable behavioral expectations.
* Compare: Detect behavioral regressions across executions.
* Export: Preserve portable contracts and sanitized evidence for independent evaluation.

RELAY evaluates observable behavior rather than relying on an agent’s interpretation of its own performance.

Design Philosophy

Maximum utility. Minimum machinery.

RELAY is designed around a deliberately constrained set of engineering principles:

* Browser-native execution.
* Deterministic evaluation.
* Portable, open data formats.
* Model-provider independence within supported runtimes.
* Explicit uncertainty handling.
* Privacy-conscious evidence collection.
* Minimal dependencies.
* No mandatory accounts.
* No centralized application backend.
* No proprietary protocols.
* No unnecessary infrastructure.

The objective is not to build another agent ecosystem, but to provide a useful testing instrument for the existing one.

Behavioral Contracts

A behavioral contract defines explicit expectations against observable execution events.

Examples include:

* A particular agent must be invoked.
* A specified tool must not be invoked.
* An operation must occur before another operation.
* An execution must remain within a defined invocation limit.
* A prohibited action must not be attempted.

Each supported assertion produces one of three outcomes:

Result	Meaning
PASS	Available evidence satisfies the assertion.
FAIL	Available evidence contradicts the assertion.
UNKNOWN	Available evidence is insufficient to establish an outcome.

Incomplete observation must never be mistaken for evidence of compliance.

Identical contracts evaluated against identical evidence must produce identical results.

Architecture

RELAY is designed as a thin behavioral testing layer over the official Open Agentic Web runtime.

The intended architecture consists of:

1. Network ingress.
2. Reference runtime integration.
3. Execution event normalization.
4. Deterministic assertion evaluation.
5. Behavioral comparison.
6. Portable contract and evidence export.

The evaluation core remains independent of language model inference and presentation logic.

Technology

* TypeScript
* Vite
* Native HTML, CSS, and browser APIs
* Official Open Agentic Web runtime
* JSON-based behavioral contracts
* Static HTTPS deployment

Rust, additional frameworks, external databases, and server infrastructure are intentionally excluded from the initial implementation unless an independently demonstrated requirement makes them necessary.

Scope and Limitations

RELAY is not a general-purpose agent framework, model evaluator, security firewall, or formal verification system.

It evaluates explicitly defined expectations against available execution evidence. It does not establish universal agent correctness, comprehensive security, or the absence of unobserved behavior.

Recorded evidence can be independently re-evaluated without repeating external operations. Live executions may remain nondeterministic.

Competition

RELAY is being developed as an independent submission to the Cognizant Open Agentic Web Challenge.

* Official competition
* Competition rules
* Open Agentic Web repository
* Worldwide Agentic Web MVP specification
* Official development resources

RELAY is independently developed and is not officially affiliated with or endorsed by the competition organizers.

Development Status

Active development — December 2026.

The product scope and architectural direction have been established. Implementation, interoperability testing, adversarial verification, documentation, and public deployment are in progress.

Capabilities will be considered implemented only when supported by reproducible verification evidence.

Author

Daniel P. Madden

Independent research and development.

* Website
* GitHub

License

Licensed under the Apache License, Version 2.0.

Third-party components remain subject to their respective licenses.

⸻

The agent may be probabilistic. The evaluation need not be.

RELAY — Agents change. Expectations shouldn’t.
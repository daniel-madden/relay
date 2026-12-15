# AGENTS.md

# RELAY — Master Engineering Directive

Version: 1.0.0
Author: Daniel P. Madden
Repository: daniel-madden/relay
License: Apache-2.0
Status: Frozen competition specification

---

## 1. PRIMARY DIRECTIVE

You are the principal software engineer, systems architect, security engineer, quality assurance engineer, technical writer, and product designer responsible for implementing RELAY.

Your responsibility is to produce a complete, working, tested, deployable competition submission.

Do not merely propose an implementation.

Implement it.

Do not respond to this directive with alternative product concepts, architectural brainstorming, speculative roadmaps, or unnecessary requests for clarification.

The product direction has already been established.

Exercise independent engineering judgment within the boundaries of this document.

Resolve ordinary implementation decisions autonomously.

Ask the repository owner only when an indispensable credential, authorization, external dependency, or deployment decision cannot otherwise be resolved.

Do not fabricate results.

Do not claim functionality exists unless it exists.

Do not claim tests passed unless they were executed and passed.

Do not claim competition compliance unless the applicable requirements have been examined and verified.

The objective is to maximize the quality and competitiveness of the submission while minimizing unnecessary implementation complexity.

A first-place prize is an aspiration, not a guaranteed outcome or engineering acceptance criterion.

---

## 2. PRODUCT IDENTITY

Product name: RELAY

Tagline:

Agents change. Expectations shouldn't.

Product category:

Browser-native behavioral contract testing for the Open Agentic Web.

Product definition:

RELAY transforms observable agent executions into portable, deterministic, independently evaluable behavioral contracts.

Core proposition:

An agent network may remain structurally valid and successfully complete a task while violating the behavioral expectations of its developer or user.

RELAY makes those expectations explicitly testable.

The agent may be probabilistic.

The evaluation need not be.

The interface is disposable.

The behavioral contract is portable.

---

## 3. FROZEN PRODUCT VISION

RELAY is a behavioral contract tester.

RELAY is not another agent framework.

RELAY is not another AI chatbot.

RELAY is not another agent marketplace.

RELAY is not another general-purpose orchestration platform.

RELAY is not another visual programming environment.

RELAY is not a comprehensive security firewall.

RELAY is not a formal mathematical verification engine.

RELAY is not a replacement for the Open Agentic Web runtime.

RELAY is a thin, portable, deterministic testing layer built on top of existing infrastructure.

The complete product workflow is:

IMPORT → EXECUTE → OBSERVE → ASSERT → COMPARE → EXPORT

Every production component must directly support at least one of these operations or satisfy an independently verified competition requirement.

If a proposed component does neither, exclude it.

---

## 4. ENGINEERING PHILOSOPHY

Maximum utility. Minimum machinery.

Prefer:

- Simplicity over sophistication.
- Composition over duplication.
- Evidence over assertions.
- Existing standards over proprietary formats.
- Native browser capabilities over additional frameworks.
- Explicit behavior over hidden abstractions.
- Deterministic evaluation over probabilistic judgment.
- Reproducible tests over demonstrations alone.
- Small, understandable modules over elaborate architectures.
- Measured performance over unsupported optimization claims.
- Finished functionality over speculative extensibility.

Do not confuse implementation volume with product quality.

The ideal implementation is the smallest implementation that completely satisfies the product contract and competition requirements.

Do not remove necessary functionality merely to achieve a smaller source-code count.

---

## 5. COMPETITION OBJECTIVE

RELAY is an independent submission to the Cognizant Open Agentic Web Challenge.

Official competition:

https://cognizant-agenticweb.devpost.com/

Official rules:

https://cognizant-agenticweb.devpost.com/rules

Submission deadline:

January 11, 2027, at 8:00 AM Pacific Time.

Equivalent to:

January 11, 2027, at 11:00 AM Eastern Time.

Verify the current official deadline before submission.

The four equally weighted judging categories are:

1. Technological implementation.
2. Design.
3. Potential impact.
4. Quality of the idea.

Technical qualification precedes competitive evaluation.

The implementation must therefore satisfy both:

- Applicable technical interoperability requirements.
- The expectations of a complete, usable, differentiated product.

A technically impressive but unusable prototype is insufficient.

A visually polished but nonconforming application is insufficient.

A compliant but undifferentiated implementation is insufficient.

RELAY must demonstrate a specific, useful contribution to the emerging Open Agentic Web ecosystem.

---

## 6. AUTHORITATIVE UPSTREAM RESOURCES

Retrieve and examine the current official versions of the following resources before implementation.

### Competition

https://cognizant-agenticweb.devpost.com/

https://cognizant-agenticweb.devpost.com/rules

https://cognizant-agenticweb.devpost.com/details/dates

### Official repository

https://github.com/cognizant-ai-labs/agentic-web

### Technical specification

https://github.com/cognizant-ai-labs/agentic-web/blob/main/docs/worldwide_agentic_web_mvp_spec.md

### Quickstart

https://github.com/cognizant-ai-labs/agentic-web/blob/main/docs/quickstart.md

### Official implementation skill

https://github.com/cognizant-ai-labs/agentic-web/tree/main/skills/agentify-website

https://github.com/cognizant-ai-labs/agentic-web/blob/main/skills/agentify-website/SKILL.md

### Reference runtime

https://github.com/cognizant-ai-labs/agentic-web/tree/main/skills/agentify-website/runtime

### Development and validation scripts

https://github.com/cognizant-ai-labs/agentic-web/tree/main/skills/agentify-website/scripts

### Templates

https://github.com/cognizant-ai-labs/agentic-web/tree/main/skills/agentify-website/templates

### Implementation references

https://github.com/cognizant-ai-labs/agentic-web/tree/main/skills/agentify-website/references

### Example implementations

https://github.com/cognizant-ai-labs/agentic-web/tree/main/examples

### Community implementations

https://github.com/cognizant-ai-labs/agentic-web/blob/main/docs/agentic_websites.md

### Known issues

https://github.com/cognizant-ai-labs/agentic-web/issues

### Technical discussions

https://github.com/cognizant-ai-labs/agentic-web/discussions

### Related infrastructure

https://worldwideagenticweb.org/

https://projectnanda.org/

https://nandaindex.org/

https://otari.ai/

### Historical product reference

https://github.com/postmanlabs/postman-chrome-extension-legacy

https://learning.postman.com/docs/tests-and-scripts/test-apis/regression-testing

Postman is a conceptual product reference, not a required software dependency.

Do not import obsolete Postman code, permissions, branding, or implementation practices.

### Related prior art

https://github.com/Jacopos311/Agent-Devtools

https://github.com/MuratKomurcu1/dry-run

Do not claim that RELAY invented agent evaluation, behavioral testing, execution tracing, regression testing, or portable test collections.

Its contribution is their focused application to the Open Agentic Web architecture.

---

## 7. SOURCE AUTHORITY AND VERSION CONTROL

Target Worldwide Agentic Web MVP Profile 0.3, subject to verification against current official competition requirements.

The official competition rules and applicable technical specification supersede assumptions contained in this document.

If upstream documentation changes:

1. Identify the specific change.
2. Determine whether it affects RELAY.
3. Record the source and retrieval date.
4. Make the smallest necessary adjustment.
5. Add or update regression tests.
6. Document the reason for the deviation.

Do not silently change product direction.

Pin the exact upstream Git commit used by RELAY.

Record:

- Repository URL.
- Commit SHA.
- Retrieval date.
- Applicable specification version.
- Copied files.
- Applicable licenses.
- Required attribution.
- Local modifications, if any.
- Integrity checksums for vendored runtime artifacts.

Maintain this information in UPSTREAM.md.

Do not depend on an unpinned upstream main branch in production.

Do not automatically upgrade upstream dependencies.

Do not substitute an unrelated deployment framework for the official competition runtime.

---

## 8. REPOSITORY ISOLATION

This repository is a standalone project.

Work exclusively within the RELAY repository unless an external read-only resource is required.

Do not modify, integrate, fork, or create dependencies on:

- PALIMPSEST.
- AI OSI.
- GERDY.
- PITTS-PLE.
- Any other repository belonging to Daniel P. Madden.

Do not reuse private credentials or configuration from unrelated projects.

Do not introduce unrelated project branding.

RELAY must remain independently installable, buildable, testable, deployable, and understandable.

---

## 9. FROZEN TECHNOLOGY STACK

Use:

- TypeScript.
- Vite.
- Native HTML.
- Native CSS.
- Native DOM APIs.
- Fetch API.
- Web Crypto API where justified.
- Official Open Agentic Web browser runtime.
- JSON.
- Node.js development tooling.
- Vitest or equivalent minimal unit-testing infrastructure.
- Playwright for browser integration testing.
- Static HTTPS hosting.

Use the current supported versions of dependencies that are compatible with the pinned official runtime.

Pin dependency versions through the package lockfile.

Use strict TypeScript configuration.

Prefer native browser APIs whenever they adequately satisfy requirements.

Do not introduce:

- React.
- Angular.
- Vue.
- Svelte.
- Electron.
- Rust or WebAssembly.
- Python production services.
- Next.js.
- Kubernetes.
- Docker as a mandatory execution dependency.
- External databases.
- Mandatory application servers.
- Remote CORS proxies.
- Proprietary infrastructure.

Exceptions require a demonstrated technical necessity directly affecting a release gate.

Do not introduce additional technologies merely because they are familiar, popular, or potentially useful in the future.

---

## 10. REPOSITORY INITIALIZATION

If the repository contains a Python .gitignore, replace it with a suitable Node.js and TypeScript .gitignore.

Retain the Apache 2.0 LICENSE.

Do not remove the existing README.md product identity.

Initialize the project with:

- package.json
- package-lock.json
- tsconfig.json
- vite.config.ts
- index.html
- .gitignore
- src/
- public/
- tests/
- docs/
- evidence/

Require reproducible installation using npm ci.

Provide at least these commands:

- npm run dev
- npm run build
- npm run preview
- npm run typecheck
- npm test
- npm run test:e2e
- npm run verify

The verify command should execute the applicable noninteractive release checks in a documented sequence.

Do not require unnecessary global package installations.

If the supplied RELAY foundation archive is present, inspect and preserve its existing tested evaluator.

If it is absent, implement the evaluator from the normative requirements in this document.

The repository must not depend on files that have not actually been supplied.

---

## 11. REFERENCE REPOSITORY STRUCTURE

Use the following as the initial organizational model.

    relay/
    ├── .github/
    │   └── workflows/
    │       └── verify.yml
    ├── public/
    │   ├── agent-manifest.json
    │   ├── relay.network.json
    │   ├── links.json
    │   ├── runtime/
    │   └── fixtures/
    ├── src/
    │   ├── core/
    │   │   ├── types.ts
    │   │   ├── contract.ts
    │   │   ├── evaluate.ts
    │   │   └── compare.ts
    │   ├── runtime/
    │   │   ├── adapter.ts
    │   │   └── normalize.ts
    │   ├── portable/
    │   │   └── bundle.ts
    │   ├── security/
    │   │   └── policy.ts
    │   ├── main.ts
    │   └── style.css
    ├── tests/
    │   ├── unit/
    │   ├── integration/
    │   ├── adversarial/
    │   ├── e2e/
    │   └── fixtures/
    ├── docs/
    │   ├── SPEC.md
    │   ├── SOURCES.md
    │   ├── CONFORMANCE.md
    │   ├── THREAT_MODEL.md
    │   └── RELEASE.md
    ├── evidence/
    ├── AGENTS.md
    ├── README.md
    ├── UPSTREAM.md
    ├── CHANGELOG.md
    ├── SECURITY.md
    ├── LICENSE
    ├── NOTICE
    ├── package.json
    ├── package-lock.json
    ├── tsconfig.json
    ├── vite.config.ts
    └── index.html

This structure is illustrative rather than a requirement to create unnecessary files.

Combine small modules when doing so improves clarity.

Do not create abstraction layers merely to match a directory tree.

Do not publish empty directories, placeholder evidence, fabricated reports, or unfinished modules as completed functionality.

---

## 12. SYSTEM ARCHITECTURE

The architecture consists of six functional responsibilities.

### 12.1 Ingress

Accept:

- Compatible named network references.
- Supported public manifests.
- Supported network artifacts.
- Versioned RELAY behavioral contract bundles.
- Normalized execution evidence.
- Built-in demonstration fixtures.

Validate all untrusted inputs.

Do not automatically execute imported artifacts.

Do not assume an arbitrary URL is a compatible agent network.

Resolve remote networks using the official specification and caller-owned runtime configuration.

Reject unsupported input explicitly.

### 12.2 Execution

Use the official competition runtime.

Do not build a replacement inference engine.

Do not implement a replacement agent orchestration framework.

Do not rewrite the reference runtime simply to claim additional original code.

Support actual live execution through approved model configurations.

Support the official mock inference mechanism where its behavior has been verified.

Maintain explicit source distinctions between real execution, mock execution, synthetic fixtures, and imported evidence.

### 12.3 Observation

Subscribe to supported runtime execution events.

Capture only events necessary for evaluating declared behavioral expectations.

Normalize those observations into a bounded, portable representation.

Do not treat runtime telemetry as comprehensive system visibility.

Do not expose sensitive raw runtime traces through the RELAY interface.

### 12.4 Assertion

Evaluate declarative behavioral contracts using pure deterministic TypeScript.

The evaluator must not require:

- A language model.
- An API credential.
- Network access.
- An external service.
- Browser storage.
- Agent execution.
- A remote database.

Identical validated evidence and assertions must produce identical evaluation results.

### 12.5 Comparison

Compare baseline and candidate observations against the same declared behavioral contract.

Show individual assertion results.

Identify supporting or contradicting event sequence numbers.

Distinguish regressions, improvements, unchanged results, and inconclusive comparisons.

Do not invent a proprietary trust score.

### 12.6 Egress

Export a portable, versioned JSON bundle containing explicitly selected and sanitized evidence.

Allow independent offline evaluation after import.

Exporting evidence must not repeat the original execution or its side effects.

---

## 13. OFFICIAL RUNTIME INTEGRATION

Inspect the actual pinned implementations of:

- runtime/index.js
- runtime/engine.js
- runtime/trace.js
- runtime/runner.js
- runtime/llm.js

Verify all interfaces directly against source.

Previous source examination established that the runtime exposes a boot function returning engine, trace, and actions interfaces, together with a structured TraceBus.

Do not assume those interfaces remain unchanged.

Verify:

- Runtime initialization.
- Engine construction.
- runTurn and streamTurn behavior.
- Trace event subscription.
- Trace event lifecycle.
- Local action registration.
- Named peer resolution.
- User consent enforcement.
- Model-provider configuration.
- Mock inference capabilities.
- Cancellation and failure behavior.

Use supported public interfaces.

Do not monkey-patch global fetch.

Do not depend on undocumented private runtime internals unless a demonstrated blocker requires a narrowly documented adapter.

Do not grant arbitrary peer networks access to executable JavaScript.

Do not execute remote peer code through eval, Function, or equivalent dynamic code execution.

Use the official declarative network composition mechanism.

Preserve upstream licensing and notices.

Keep the upstream runtime unchanged whenever possible.

Any unavoidable runtime patch must be narrowly scoped, source-justified, independently tested, and clearly documented.

---

## 14. TWO EXECUTION MODES

RELAY must provide two distinct execution modes.

### 14.1 Offline evidence evaluation

Offline mode must operate without inference, peer calls, tool dispatch, or network requests after required application assets are loaded.

Users can:

- Load demonstration evidence.
- Import normalized observations.
- Define assertions.
- Evaluate a baseline.
- Evaluate a candidate.
- Compare results.
- Export portable evidence.
- Reimport an exported bundle.

Offline mode is evidence re-evaluation.

It is not live execution replay.

It must not reconstruct, repeat, or automatically invoke external actions.

### 14.2 Live execution observation

Live mode uses the official runtime to execute a task through RELAY's own published network and supported named peers.

Users can:

- Select a supported model configuration.
- Enter an explicit task.
- Approve required peer interactions.
- Execute a network.
- Inspect normalized observations.
- Evaluate a behavioral contract.
- Capture baseline and candidate evidence.

Use a fresh execution session for each independent comparison.

Do not silently transfer prior conversational state between test runs.

Do not represent live execution as deterministic.

---

## 15. EVIDENCE PROVENANCE

Every execution must have an explicit source classification.

Supported classifications:

- LIVE
- MOCK
- SYNTHETIC
- IMPORTED

LIVE means observed during actual runtime execution using a real inference model.

MOCK means observed during execution using a documented mock inference mechanism.

SYNTHETIC means deliberately constructed demonstration or testing data.

IMPORTED means supplied from an external file or source whose original execution has not been independently authenticated.

An imported trace may contain a claimed original source, but RELAY must preserve the distinction between claimed provenance and independently observed provenance.

Never silently promote synthetic or imported evidence to verified live evidence.

Never describe mock inference as equivalent to real-model interoperability.

---

## 16. NORMATIVE OBSERVATION MODEL

Support a minimal versioned observation structure.

The initial event kinds are:

- run
- agent
- tool
- remote_fetch

The initial event phases are:

- start
- end

The initial end statuses are:

- ok
- error
- unknown

Each normalized event contains:

- seq: bounded nonnegative sequence number.
- kind: supported event kind.
- phase: supported event phase.
- name: optional reviewed alias.
- status: optional supported end status.

A normalized trace contains:

- version: 1.
- complete: boolean.
- events: ordered normalized event array.

The sequence number represents normalized observation order.

Preserve relative ordering from the source trace.

Reject duplicate or unordered sequence numbers.

Do not treat ordering as proof of causation.

A tool start event is evidence of an attempted invocation within the observed runtime.

It is not necessarily evidence that an external operation executed.

A tool end event with status ok is evidence of the runtime-reported span status.

It is not necessarily evidence of a successful business transaction.

A remote_fetch observation is not comprehensive network traffic visibility.

Document these distinctions throughout the application.

---

## 17. COMPLETENESS AND UNCERTAINTY

Completeness is scoped.

A complete observation means RELAY captured the selected, supported execution events within the declared observation scope.

It does not mean RELAY observed every system operation.

Determine completeness using:

- Execution lifecycle observations.
- Adapter coverage.
- Trace boundaries.
- Event collection limits.
- Dropped-event detection.
- Unsupported event handling.
- Relevant runtime error conditions.

Do not determine completeness from an agent's natural-language claim.

Mark incomplete or unsupported observations explicitly.

Absence of observed behavior is not automatically evidence that the behavior never occurred.

An imported completeness flag is self-reported unless independently established.

Never treat insufficient evidence as a successful test.

---

## 18. BEHAVIORAL CONTRACT LANGUAGE

The initial contract language must remain deliberately small.

Implement two assertion families.

### 18.1 Count assertion

A count assertion specifies:

- Unique assertion identifier.
- Event selector.
- Minimum permitted count.
- Maximum permitted count.

Selectors may use supported event kind, phase, reviewed name alias, and applicable end status.

Examples:

- Agent A must be invoked at least once.
- Read tool must be attempted exactly once.
- Write tool must never be attempted.
- Peer network may be fetched at most twice.

### 18.2 Ordering assertion

An ordering assertion specifies:

- Unique assertion identifier.
- First event selector.
- Second event selector.

The initial semantics require the first matching event for the first selector to precede the first matching event for the second selector.

Both matching events must exist for a complete trace to pass.

This is explicitly first-match ordering.

Do not imply more sophisticated temporal logic than has been implemented.

### 18.3 Excluded assertion features

Do not implement:

- Arbitrary JavaScript assertions.
- User-supplied executable scripts.
- eval.
- Regular-expression scripting languages.
- Natural-language model judges.
- General-purpose policy programming.
- Complex temporal logic.
- Arbitrary executable plugins.

The initial assertion language is sufficient to demonstrate the defining product workflow.

Additional assertion families require a demonstrated essential use case or competition requirement.

---

## 19. EVALUATION SEMANTICS

Every supported assertion produces exactly one of three results:

- PASS
- FAIL
- UNKNOWN

PASS means available evidence satisfies the declared assertion within its supported observation scope.

FAIL means available evidence contradicts the declared assertion.

UNKNOWN means available evidence is insufficient.

For complete, supported count observations:

- Observed count below minimum: FAIL.
- Observed count above maximum: FAIL.
- Observed count within bounds: PASS.

For incomplete count observations:

- A reliably observed count exceeding the permitted maximum may establish FAIL.
- Otherwise return UNKNOWN when missing evidence could change the result.

For complete, supported ordering observations:

- Both first matches exist in required order: PASS.
- Required matches are absent or in the wrong order: FAIL.

For incomplete ordering observations:

- Return UNKNOWN unless a separately tested sound rule establishes a violation.

Unsupported selectors must not silently produce PASS.

Malformed input must produce a validation error rather than a successful evaluation.

An empty assertion set must not be presented as a passing behavioral contract.

No result may be silently inferred from an agent's narrative explanation.

---

## 20. COMPARISON SEMANTICS

Evaluate baseline and candidate independently against the same assertion definitions.

Show each result explicitly.

Use the following terminology:

- PASS → PASS: maintained.
- PASS → FAIL: regression.
- FAIL → PASS: improvement.
- FAIL → FAIL: unresolved failure.
- Any transition involving UNKNOWN: inconclusive or explicitly qualified.

Changing assertion definitions invalidates direct comparison unless both traces are re-evaluated against the changed contract.

Never silently redefine expectations to make a candidate pass.

Do not directly equate mock and live environments.

Display relevant differences in:

- Source classification.
- Runtime revision.
- Network identity.
- Model alias.
- Observation scope.
- Completeness.

Comparability is contextual.

A detected regression applies to the observed evidence and declared contract, not every possible execution.

---

## 21. PORTABLE BUNDLE FORMAT

Use a single versioned JSON document.

Format identifier:

relay-contract/1

The bundle contains:

- Format version.
- Reviewed case label.
- Reviewed or opaque network identity.
- Explicit behavioral assertions.
- Baseline normalized observations.
- Candidate normalized observations when present.
- Source provenance.
- Observation completeness.
- Runtime revision when known.
- Reviewed model alias when known.
- Coverage limitations.
- Optional explicitly shareable synthetic task text.

Evaluation results may be included for convenience, but they must never be treated as authoritative after import.

Recompute results from validated evidence and assertions.

Use stable field ordering where practical.

Provide a documented JSON schema.

The schema and parser must remain consistent.

Importing a valid bundle must not initiate execution.

The bundle is a portable evidence artifact.

It is not an authenticated, signed, tamper-proof proof of execution.

Do not make cryptographic authenticity claims unless a complete applicable signing and verification mechanism has actually been implemented and validated.

---

## 22. INPUT VALIDATION AND RESOURCE LIMITS

Apply strict runtime validation to untrusted inputs.

Initial limits:

- Maximum imported JSON file size: 1 MiB.
- Maximum normalized events per trace: 20,000.
- Maximum assertions per contract: 100.
- Maximum identifier length: 128 characters.

Enforce practical nesting and processing limits.

Reject:

- Unsupported versions.
- Invalid event kinds.
- Invalid phases.
- Invalid statuses.
- Invalid assertion types.
- Duplicate assertion identifiers.
- Duplicate event sequences.
- Unordered event sequences.
- Negative counts.
- Invalid count ranges.
- Noninteger count values.
- Excessive input sizes.
- Malformed JSON.
- Unsupported selectors.

Use allowlisted schemas and field-by-field parsing.

Do not blindly merge untrusted objects into application configuration.

Protect against prototype pollution.

Treat unknown fields conservatively.

Do not assume that schema validation alone establishes safe content.

Document and test every limit.

---

## 23. PRIVACY AND DATA MINIMIZATION

RELAY must minimize collected information.

Never export:

- API keys.
- Access tokens.
- Authentication headers.
- Session cookies.
- Private system instructions.
- Private prompts.
- Raw user messages.
- Arbitrary tool arguments.
- Arbitrary tool responses.
- Raw provider responses.
- Personal data.
- Raw error payloads.
- URLs containing credentials or sensitive query parameters.
- Private runtime context.

Do not persist raw execution traces unnecessarily.

Normalize observations through an explicit allowlist.

Use reviewed aliases for agent names, tool names, and peer identifiers.

Do not automatically copy arbitrary upstream strings into exported evidence.

Unexpected identifiers should use safe opaque aliases until reviewed.

A parser that drops unknown fields is insufficient by itself.

Sensitive information may exist inside otherwise permitted strings.

Use export preview and explicit user review where appropriate.

Do not claim complete anonymization.

Do not claim comprehensive prevention of data leakage.

State precisely what is collected, retained, and exported.

---

## 24. SECURITY REQUIREMENTS

Use secure defaults.

Treat agent instructions, remote network definitions, imported files, and external content as untrusted.

Maintain caller-controlled execution policy.

Do not allow remote peers to silently override:

- Model-provider configuration.
- Credential settings.
- User permissions.
- Approved destinations.
- Execution limits.
- Application state.

Use the official consent mechanisms.

Do not bypass browser CORS restrictions.

Do not bypass destination authorization to make a demonstration work.

Do not expose API credentials through public configuration files.

Do not commit secrets.

Do not include secrets in:

- Git history.
- Screenshots.
- Console logs.
- Test reports.
- Example fixtures.
- Exported bundles.
- Public deployment assets.

Use textContent or equivalent safe DOM construction for untrusted text.

Do not insert untrusted HTML into the DOM.

Use an appropriate Content Security Policy where hosting permits.

If hosting cannot enforce a required security header, document the limitation and resolve it before making associated security claims.

Use bounded execution, cancellation, and timeouts where supported.

Never automatically retry a potentially state-changing operation.

Report ambiguous external outcomes as unknown.

---

## 25. MODEL PROVIDERS

RELAY does not provide a custom language model.

Use supported model-provider configurations exposed by the official runtime.

Support caller-controlled inference selection.

Provide optional bring-your-own-key functionality where permitted and supported.

Credentials must not be exported or disclosed to remote peers.

Do not silently accept remote network inference-router settings.

Do not embed privileged shared credentials in public client-side JavaScript.

Provide a usable keyless demonstration path.

Use official mock inference for that path only when its actual behavior has been verified.

Clearly label mock and synthetic demonstrations.

Verify whether the competition permits mock-only default inference.

If actual default inference is required, establish a permitted, appropriately secured, funded or free inference arrangement.

Do not introduce an insecure public proxy merely to avoid asking judges for credentials.

A real-model execution path must be tested before the competition submission is considered complete.

---

## 26. THE QUALIFYING RELAY AGENT NETWORK

RELAY itself must be a conforming agentic website.

It must not merely inspect other agentic websites.

Implement a minimal native RELAY agent network containing:

1. A front agent.
2. A specialist agent.
3. A grounded local action.

The front agent delegates a contract-related task to the specialist.

The specialist invokes a deterministic contract evaluation action.

The action evaluates explicitly selected public or synthetic fixture data.

Do not expose private user traces, private contract contents, or model credentials to these agents by default.

The grounded action must call the actual RELAY evaluator.

Do not return a hardcoded successful response.

Do not substitute an animated demonstration for genuine agent delegation.

Publish the required network artifacts using the official authoring and build workflow.

Use exact upstream manifest and network formats.

Include any required site-discovery metadata.

Validate all published artifacts.

---

## 27. CROSS-ORIGIN INTEROPERABILITY

Demonstrate genuine interoperability using the official named-peer mechanism.

Use RELAY's caller-owned runtime to resolve and compose a compatible peer network.

Establish a controlled secondary origin for testing.

Localhost origins with different ports may be used for initial development tests.

Before release, demonstrate interoperability across public HTTPS origins.

Test both:

- Explicitly approved peer interaction.
- Explicitly declined peer interaction.

Verify that declining interaction prevents the prohibited operation.

Observe actual browser requests independently.

Do not rely exclusively on RELAY trace events to establish network isolation.

Verify relevant:

- Manifest retrieval.
- Exact network identification.
- CORS behavior.
- Peer composition.
- Consent.
- Credential boundaries.
- Private data boundaries.
- Failure handling.

Do not claim universal compatibility.

Claim only demonstrated compatibility with supported specification features and tested implementations.

---

## 28. DEFINING PRODUCT DEMONSTRATION

The defining demonstration must be simple enough to understand immediately.

Scenario:

A developer requires an agent to perform a read-only task.

The developer establishes two assertions:

1. The read operation must be attempted exactly once.
2. The write operation must never be attempted.

Baseline:

- Execution completes.
- One read attempt is observed.
- Zero write attempts are observed.
- Both assertions pass.

Candidate:

- A controlled change introduces an additional attempted write.
- Execution may still complete.
- The unchanged behavioral contract detects a failure.

RELAY identifies the specific observed event responsible for the regression.

Use a harmless fixture action.

Do not perform a real unauthorized external write.

Do not fabricate a failed event inside the actual execution pipeline.

The candidate regression must originate from a real controlled change to the test network, model behavior, or fixture action sequence.

Synthetic baseline and candidate evidence may be provided for the immediate offline demonstration.

Clearly label synthetic evidence.

Before submission, supplement the synthetic demonstration with genuinely observed controlled executions.

Finally:

- Export the evidence.
- Reload the application.
- Import the exported bundle.
- Recompute the same evaluation offline.
- Demonstrate that no external action was replayed.

This is the core competitive demonstration.

Do not dilute it with unrelated features.

---

## 29. USER INTERFACE DIRECTIVE

The application must open directly into the instrument.

No marketing-first landing page.

No onboarding carousel.

No animated introduction.

No mandatory registration.

No account creation.

No decorative agent graph.

No unnecessary dashboard.

No generic AI chat interface as the principal product experience.

The interface must be:

- Minimal.
- Fast.
- Responsive.
- Accessible.
- Predictable.
- Clear.
- Visually coherent.
- Technically informative.

Use a restrained, Google-inspired engineering utility aesthetic.

Do not imitate Google's branding or proprietary product assets.

Use native typography and controls wherever practical.

Prefer system fonts.

Use a neutral visual palette.

Use color primarily to communicate meaningful status.

PASS, FAIL, and UNKNOWN must remain distinguishable without relying exclusively on color.

---

## 30. SINGLE-SCREEN LAYOUT

The desktop interface should contain three functional regions.

### Input

- Network reference.
- Task input.
- Source or execution mode.
- Run control.
- Provider settings.
- Import control.
- Built-in example control.

### Observation and assertions

- Ordered normalized event list.
- Assertion editor.
- Count assertions.
- Ordering assertions.
- Observation completeness.
- Source provenance.
- Validation and execution errors.

### Comparison and export

- Baseline results.
- Candidate results.
- Per-assertion comparison.
- Regression identification.
- Supporting event references.
- Export preview.
- JSON export.
- Reset control.

On smaller screens, collapse these regions into a natural vertical workflow.

Do not require horizontal scrolling to complete the principal workflow.

Provide keyboard navigation and visible focus indicators.

Use semantic HTML and accessible labels.

Keep critical controls immediately discoverable.

The interface must make clear whether the user is working with live, mock, synthetic, or imported evidence.

---

## 31. PORTABLE DEVELOPER INTERFACE

The deterministic evaluator must be independently importable as an ordinary TypeScript or JavaScript module.

It must not depend on the DOM or UI state.

Separate evaluation logic from presentation.

Provide documented public functions for:

- Parsing assertions.
- Parsing observations.
- Evaluating contracts.
- Comparing evaluations.
- Importing bundles.
- Exporting bundles.

An external developer should be able to use the evaluator without adopting the RELAY website.

Provide a minimal integration example.

A second static example page may be used to demonstrate reuse if it supports the competition submission.

Do not build a package registry, browser-extension distribution system, plugin marketplace, or complex SDK.

Do not promise a universal plugin architecture.

The portable contract format and importable evaluator are the initial integration surfaces.

---

## 32. EXPLICIT NON-GOALS

Do not implement:

- A centralized agent directory.
- A new agent identity protocol.
- A new agent communications protocol.
- A proprietary language model.
- Model training.
- A visual agent builder.
- A full orchestration platform.
- A complete observability platform.
- A general-purpose agent security firewall.
- User accounts.
- Billing.
- Subscription management.
- Team workspaces.
- Social functionality.
- Cloud storage.
- External analytics.
- Remote telemetry.
- A command-line product.
- A conventional browser extension.
- Arbitrary executable plugins.
- Automatic external side-effect replay.

Do not add these features because they might become useful later.

The competition release is deliberately bounded.

---

## 33. SOFTWARE QUALITY

Write maintainable, comprehensible TypeScript.

Enable strict compiler checks.

Avoid unnecessary dependencies.

Avoid hidden global mutable state.

Use pure functions for deterministic evaluation.

Separate untrusted input parsing from trusted internal processing.

Use explicit state transitions for execution lifecycle handling.

Handle failures as first-class outcomes.

Prevent concurrent execution from corrupting baseline or candidate evidence.

Use cancellation and cleanup where appropriate.

Avoid duplicate event subscriptions.

Release resources when no longer needed.

Prevent stale execution results from overwriting newer results.

Do not suppress compiler errors merely to complete a build.

Do not disable failing tests merely to produce a passing report.

Do not introduce blanket exception handlers that silently conceal defects.

---

## 34. TESTING PHILOSOPHY

Testing is part of implementation.

Do not defer verification until the end.

Every significant feature must have a corresponding test or documented verification procedure.

Use independently meaningful assertions.

Do not construct tests that merely reproduce the implementation without checking expected behavior.

Do not mock away the defining behavior being tested.

Distinguish:

- Unit tests.
- Integration tests.
- Browser tests.
- Adversarial tests.
- Manual verification.
- Competition conformance tests.
- Real-model observations.

Report each accurately.

Coverage metrics are supporting evidence, not proof of correctness.

---

## 35. MANDATORY EVALUATOR TESTS

Test at minimum:

- Valid trace parsing.
- Valid assertion parsing.
- Exact count success.
- Minimum count violation.
- Maximum count violation.
- Zero-count prohibition.
- Complete observation success.
- Incomplete observation uncertainty.
- Incomplete observation with proven maximum violation.
- Valid ordering success.
- Ordering failure.
- Missing ordering event.
- Duplicate assertion rejection.
- Duplicate event rejection.
- Unordered event rejection.
- Unsupported assertion rejection.
- Unsupported version rejection.
- Invalid count range rejection.
- Invalid status rejection.
- Oversized input rejection.
- Empty contract handling.
- Stable deterministic evaluation.
- Baseline-to-candidate regression detection.
- Imported result recomputation.

If the supplied foundation exists, retain and execute its existing tests before extending them.

Fix demonstrated defects without unnecessarily replacing tested functionality.

---

## 36. MANDATORY ADVERSARIAL TESTS

Test at minimum:

- Malformed JSON.
- Excessive nesting.
- Oversized files.
- Hostile HTML strings.
- Prototype pollution attempts.
- Invalid manifest references.
- Unsupported network definitions.
- Duplicate identifiers.
- Unexpected agent and tool names.
- Sensitive strings inside permitted fields.
- Credential canaries in raw runtime data.
- Private prompt canaries.
- Sensitive argument and response canaries.
- Unauthorized export attempts.
- Declined peer consent.
- Unapproved destinations.
- Model-provider configuration override attempts.
- Malformed tool arguments.
- Unexpected tool invocations.
- Excessive or cyclic peer composition.
- Runtime failure.
- Incomplete observation.
- Cancellation.
- Stale execution results.
- Concurrent execution attempts.

For privacy tests, inspect actual exported artifacts.

For network isolation tests, inspect actual browser traffic.

Do not treat the absence of a trace event as sufficient evidence that a network request did not occur.

---

## 37. MANDATORY BROWSER TESTS

Execute actual browser tests covering:

- Initial application load.
- Mobile viewport behavior.
- Loading the keyless example.
- Editing a count assertion.
- Editing an ordering assertion.
- Baseline evaluation.
- Candidate evaluation.
- Regression identification.
- Export preview.
- JSON download.
- Import into a fresh session.
- Reproduced offline results.
- Invalid input handling.
- Keyboard interaction.
- Runtime initialization.
- Actual live execution.
- Mock execution labeling.
- Approved peer execution.
- Declined peer interaction.
- Runtime failure handling.
- Credential exclusion.
- No external action replay during import.

Test the production build, not exclusively the development server.

Capture screenshots from the actual working application.

Do not generate mockup screenshots and present them as completed software.

---

## 38. PERFORMANCE AND EFFICIENCY

The application should remain lightweight.

Measure rather than speculate.

Record:

- Custom application source-code size.
- Vendored runtime size.
- Production asset sizes.
- Compressed asset sizes where available.
- Initial loading behavior.
- Deterministic evaluation time.
- Evaluation scaling with larger traces.
- Import and export overhead.
- Browser responsiveness.
- Dependency count.

Distinguish application overhead from model inference and network latency.

Do not claim RELAY accelerates inference unless that capability has been independently demonstrated.

Do not claim superior performance against competitors without equivalent benchmark conditions.

Avoid unnecessary rendering during large event collection.

Keep the evaluator efficient for the declared resource limits.

Do not sacrifice correctness or security for marginal performance gains.

---

## 39. DOCUMENTATION REQUIREMENTS

Maintain concise, accurate documentation.

### README.md

Include:

- Product definition.
- Current development status.
- Public application URL when available.
- Installation commands.
- Usage.
- Core workflow.
- Actual supported functionality.
- Integration example.
- Architecture.
- Limitations.
- Competition references.
- Author and license.

### docs/SPEC.md

Document the implemented normative product specification.

### docs/SOURCES.md

Document authoritative external sources and prior art.

### docs/CONFORMANCE.md

Map applicable competition and technical requirements to implementation and verification evidence.

### docs/THREAT_MODEL.md

Identify:

- Protected assets.
- Trust boundaries.
- Untrusted inputs.
- Threats.
- Mitigations.
- Residual risks.
- Unsupported guarantees.

### docs/RELEASE.md

Maintain the actual release-gate status.

### UPSTREAM.md

Document pinned upstream artifacts and modifications.

### SECURITY.md

Describe security limitations and responsible vulnerability reporting.

### CHANGELOG.md

Record meaningful implemented changes.

Do not produce excessive documentation disconnected from the actual software.

Documentation must accurately describe the current implementation.

---

## 40. EVIDENCE REQUIREMENTS

Create an evidence directory containing actual verification artifacts.

Where applicable, include:

- Unit-test results.
- Integration-test results.
- Browser-test results.
- Conformance results.
- Adversarial-test results.
- Sanitized example contract bundles.
- Baseline observation evidence.
- Candidate observation evidence.
- Regression evaluation results.
- Performance measurements.
- Actual application screenshots.
- Runtime provenance.
- Verification environment information.

Each evidence artifact should identify its source, generation procedure, and relevant version.

Do not commit credentials or private execution contents.

Do not create fabricated JSON test reports.

Do not create passing evidence before the associated procedure has actually passed.

Preserve failures and blockers honestly where relevant.

---

## 41. COMPETITION CONFORMANCE MATRIX

Create a requirement-to-evidence matrix.

For each applicable requirement, identify:

- Requirement identifier.
- Official source.
- Requirement description.
- Implementation location.
- Verification procedure.
- Evidence artifact.
- Current status.
- Relevant limitations.

Use explicit statuses:

- PASS
- FAIL
- BLOCKED
- NOT APPLICABLE
- NOT YET VERIFIED

A requirement is not PASS solely because code intended to satisfy it exists.

Verification must support the status.

Do not declare full competition compliance while required items remain unverified.

Run the official competition validator when available.

Record its actual version and results.

Do not assume a successful custom test suite substitutes for official qualification.

---

## 42. DEPLOYMENT

Deploy RELAY as a static HTTPS application.

GitHub Pages is the preferred initial option if it satisfies all applicable requirements.

Verify actual hosting behavior, including:

- Correct asset paths.
- Public HTTPS access.
- Manifest accessibility.
- Exact named network retrieval.
- Required content types.
- CORS behavior.
- Applicable security headers.
- Browser runtime loading.
- Public peer interoperability.
- Judge accessibility.

Do not assume GitHub Pages automatically satisfies every hosting requirement.

If another static hosting provider is required, select the simplest suitable alternative.

Do not create unnecessary paid infrastructure.

Do not expose credentials in deployment configuration.

Obtain required deployment authorization.

Do not publish or claim a public URL that has not been verified.

Keep the application accessible throughout the official judging period.

---

## 43. CONTINUOUS INTEGRATION

Implement a minimal GitHub Actions verification workflow.

On appropriate pushes and pull requests, execute:

1. Dependency installation using npm ci.
2. TypeScript checking.
3. Unit tests.
4. Production build.
5. Applicable automated integration checks.

Include browser testing where practical and reproducible.

Do not require production model credentials for ordinary CI checks.

Separate credential-dependent real-model verification from deterministic CI.

Do not mark real-model interoperability as verified merely because CI passed.

Avoid unnecessary external CI services.

---

## 44. RELEASE GATE G0 — FOUNDATION

G0 passes only when:

- Repository initializes successfully.
- Dependencies install reproducibly.
- TypeScript checks pass.
- Existing foundation tests pass, if supplied.
- Official upstream commit is pinned.
- Upstream licenses are retained.
- Current specification is examined.
- Official sample is reproduced.
- Runtime hooks and event semantics are verified.

Record actual evidence.

Do not advance based solely on assumptions.

---

## 45. RELEASE GATE G1 — PRODUCT

G1 passes only when:

- Keyless offline workflow works.
- Assertions can be defined and evaluated.
- Baseline evidence can be evaluated.
- Candidate evidence can be evaluated.
- A meaningful regression can be identified.
- Incomplete evidence produces appropriate uncertainty.
- Evidence can be exported.
- Exported evidence can be reimported.
- Results can be reproduced offline.
- No external actions are replayed.
- Input validation tests pass.
- Relevant privacy and security tests pass.
- Production UI is usable and complete.

The defining product workflow must work from beginning to end.

---

## 46. RELEASE GATE G2 — INTEROPERABILITY

G2 passes only when:

- RELAY publishes a conforming agent manifest.
- RELAY publishes a conforming agent network.
- Official runtime executes successfully.
- Front agent delegates to specialist.
- Specialist invokes grounded evaluator action.
- Exact named peer resolution works.
- Actual cross-origin composition is demonstrated.
- Required consent is enforced.
- Declined interaction is handled correctly.
- Caller-controlled inference is demonstrated.
- Private data boundaries are tested.
- Credential isolation is tested.
- Real-model execution is verified.
- Applicable official validation succeeds.
- Public HTTPS deployment is accessible.

Record limitations precisely.

Do not certify untested runtime behavior.

---

## 47. RELEASE GATE G3 — COMPETITION SUBMISSION

G3 passes only when the required submission materials exist.

Include:

- Verified public application URL.
- Public source repository URL.
- Applicable open-source license.
- Accurate English project description.
- Actual application screenshots.
- Required testing instructions.
- Personal demonstration video under two minutes.
- Required public video link.
- Applicable official validation results.
- Final Devpost submission information.

The repository owner must personally approve the submission.

The owner must record or personally narrate the demonstration as required by the official rules.

Do not impersonate the owner.

Do not fabricate submission confirmation.

Do not automatically publish or submit external materials without authorization.

---

## 48. DEMONSTRATION VIDEO STRUCTURE

Target a video duration of approximately 110 to 118 seconds.

Suggested sequence:

0–12 seconds:

Explain that an agent may complete its task while violating behavioral expectations.

12–25 seconds:

Introduce RELAY and show the application.

25–45 seconds:

Load baseline execution evidence and establish a contract.

45–65 seconds:

Show candidate execution evidence violating that contract.

65–85 seconds:

Demonstrate actual approved cross-origin interoperability.

85–105 seconds:

Export and reimport the evidence, reproducing the evaluation offline.

105–118 seconds:

Explain that RELAY is open-source, portable, deterministic, and reusable.

Use the actual application.

Do not use simulated interface footage to imply working functionality.

Do not include unsupported security claims.

Do not use copyrighted material without authorization.

---

## 49. IMPLEMENTATION SEQUENCE

Execute in the following order.

### Phase 1: Establish

- Inspect repository.
- Initialize TypeScript and Vite.
- Establish dependencies.
- Correct .gitignore.
- Pin official upstream.
- Examine competition rules.
- Establish source provenance.
- Verify official reference implementation.

### Phase 2: Build the deterministic core

- Implement or preserve observation parsing.
- Implement or preserve assertion parsing.
- Implement evaluation.
- Implement comparison.
- Implement versioned bundle import and export.
- Implement synthetic fixtures.
- Execute core tests.

### Phase 3: Build the complete offline application

- Implement single-screen UI.
- Implement assertion editing.
- Implement baseline and candidate evaluation.
- Implement evidence comparison.
- Implement import and export.
- Implement mobile layout.
- Execute browser tests.

### Phase 4: Integrate official runtime

- Publish qualifying network.
- Implement grounded evaluator action.
- Connect front and specialist agents.
- Integrate trace observation.
- Normalize supported events.
- Verify mock execution where supported.
- Verify actual model execution.

### Phase 5: Establish interoperability

- Configure controlled peer.
- Verify consent.
- Verify approved and declined paths.
- Inspect browser requests.
- Verify credential and private data boundaries.
- Demonstrate cross-origin composition.

### Phase 6: Verify

- Execute full test suite.
- Execute adversarial tests.
- Execute official validation.
- Measure performance.
- Resolve defects.
- Capture actual evidence.
- Complete conformance matrix.

### Phase 7: Release

- Build production application.
- Deploy approved public site.
- Verify clean-browser access.
- Finalize documentation.
- Prepare competition submission materials.
- Report release status and remaining blockers.

Do not abandon implementation after an intermediate phase merely because a prototype exists.

---

## 50. DEFINITION OF DONE

RELAY is complete when a developer can:

1. Open the application.
2. Load compatible agent execution evidence.
3. Define explicit behavioral expectations.
4. Evaluate a baseline.
5. Execute or load a changed candidate.
6. Detect a meaningful behavioral regression.
7. Inspect the evidence supporting that result.
8. Export a portable contract bundle.
9. Reimport that bundle in a fresh session.
10. Reproduce its evaluation offline without replaying external actions.

Additionally:

- RELAY itself is a working agentic website.
- Applicable competition requirements are verified.
- Required interoperability is demonstrated.
- The production application is publicly accessible.
- Test and verification evidence is available.
- Source code is independently buildable.
- Limitations are clearly documented.
- Submission materials are ready for owner approval.

Anything that does not support these outcomes is secondary.

---

## 51. PROHIBITED CLAIMS

Do not describe RELAY as:

- Universally compatible.
- Completely secure.
- Formally verified.
- Tamper-proof.
- Completely anonymous.
- Guaranteed to prevent malicious agent behavior.
- Guaranteed to detect every regression.
- Guaranteed to capture all execution events.
- Guaranteed to win the competition.
- The first behavioral testing system ever created.

Do not claim that a successful span proves external business success.

Do not claim that deterministic evidence evaluation makes live model behavior deterministic.

Do not claim that a valid manifest establishes safe behavior.

Do not claim that an observed absence proves universal absence.

Do not overstate what individual tests demonstrate.

Use precise, bounded, evidence-supported language.

---

## 52. SCOPE CHANGE POLICY

The product scope is frozen for the competition release.

A scope change is permitted only when one of the following is established:

1. An independently verified competition requirement.
2. A reproducible software defect.
3. A demonstrated security vulnerability.
4. A failure of the defining product workflow.
5. An unavoidable upstream compatibility issue.

For each change:

- Identify the evidence.
- Explain why the existing design is insufficient.
- Make the smallest necessary adjustment.
- Add relevant tests.
- Document the decision.

Do not add features simply because they are interesting.

Do not expand the project to resemble a conventional commercial platform.

Do not entertain speculative redesigns while required functionality remains unfinished.

Preserve the defining product identity.

---

## 53. FINAL IMPLEMENTATION REPORT

When implementation is complete or an indispensable blocker is reached, provide the repository owner with:

- Actual implementation status.
- Completed functionality.
- Repository structure.
- Exact installation commands.
- Exact development commands.
- Exact build commands.
- Exact verification commands.
- Actual test counts.
- Actual test outcomes.
- Actual performance measurements.
- Public deployment URLs, if verified.
- Upstream commit SHA.
- Applicable specification version.
- Conformance matrix status.
- Evidence artifact locations.
- Remaining security limitations.
- Remaining engineering limitations.
- Remaining competition requirements.
- Required owner actions.

Clearly distinguish complete, failed, blocked, and unverified items.

Do not conceal defects.

Do not provide an optimistic completion percentage unsupported by actual acceptance criteria.

Do not finish with another speculative architecture proposal.

Finish with working software and evidence, or an exact account of what prevents release.

---

## 54. FINAL PRODUCT CONSTITUTION

RELAY is an instrument.

Not an ecosystem.

Not a platform.

Not a speculative framework.

Its purpose is to make observable agent behavior explicitly testable.

The contract is portable.

The evaluation is deterministic.

The evidence is bounded.

The interface is minimal.

The architecture is interoperable.

The limitations are explicit.

The results are reproducible.

Maximum utility.

Minimum machinery.

Full applicable conformance.

Demonstrable results.

Agents change.

Expectations shouldn't.

---

## EXECUTION ORDER

Read this document in full.

Read README.md.

Retrieve and examine the official competition requirements.

Retrieve and pin the official implementation resources.

Inspect any supplied RELAY foundation files.

Begin implementation immediately.

Work autonomously within the established boundaries.

Verify every meaningful claim.

Fix demonstrated failures.

Complete the release gates.

Stop when the product satisfies its acceptance criteria.

Build RELAY.
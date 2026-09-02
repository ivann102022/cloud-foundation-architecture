# Cloud Foundation Architecture

My architectural model of Cloud Foundation — how I classify the responsibilities that a governed multi-account / multi-subscription / multi-project cloud environment must hold, and how those responsibilities map to and are interpreted across AWS, Azure and GCP without being flattened into false product-to-product equivalence.

**The layers and the reasoning behind their boundaries are my own. They organise established industry concerns and are stress-tested against CSP-native semantics, frameworks and official AWS, Azure and Google Cloud documentation.**

## What this book is

- A conceptual framework of Cloud Foundation as four layers of responsibility (L0–L3) plus a Guardrails plane (G), with Landing Zone treated as composition rather than as a layer.
- Three CSP views stress-testing the framework against AWS, Azure and GCP with their native semantics preserved.
- A composition chapter formalising the principles and the operational test that make classification per binding possible.
- An implementations index bridging the framework to the portfolio repositories where the model is materialised in real code.

## Scope

- **Assumes basic CSP familiarity.** When a native term appears, it appears as a verifiable fact drawn from official CSP documentation.
- **Per-CSP semantics preserved.** Each CSP has its own view; differences between AWS, Azure and GCP are preserved rather than smoothed into product-to-product equivalence.
- **Classification is per responsibility-bearing binding**, not by product name. The same product may materialise in different layers depending on ownership, scope, lifecycle and trigger.

## How the parts fit together

Part 1 has three levels of authority, all inside this repository:

- The **Global Model** (`docs/layer-model.md` + `docs/composition.md`) defines the responsibility taxonomy L0–L4 + G, the classification rules and the composition principles.
- The **CSP Views** (`docs/views/aws-view.md`, `azure-view.md`, `gcp-view.md`) stress-test the model against each provider's real semantics and interpret how each responsibility is understood given that CSP's native primitives. Where a View specialises a Global Model concept for a specific CSP, that specialisation is authoritative for evidence in that CSP.
- The **implementations index** (`docs/implementations.md`) bridges to Part 2 — the portfolio evidence that materialises the model in real code.

Part 2 evidence proceeds from Global Model + relevant CSP View. It may deepen technology, implementation, security, operations, ADRs and trade-offs. If evidence discovers a technical contradiction against the CSP View or the Global Model, that contradiction is escalated upward for revision.

The normal authoring direction is Global Model → CSP View → Evidence; the feedback path Evidence → CSP View → Global Model is legitimate whenever a real technical contradiction is discovered.

## Table of contents

- [`docs/layer-model.md`](docs/layer-model.md) — the model: L0-L4 + G, three axioms, Landing Zone as composition principle.
- [`docs/views/aws-view.md`](docs/views/aws-view.md) — CSP-specific validation and interpretation of the model against AWS.
- [`docs/views/azure-view.md`](docs/views/azure-view.md) — CSP-specific validation and interpretation of the model against Microsoft Azure.
- [`docs/views/gcp-view.md`](docs/views/gcp-view.md) — CSP-specific validation and interpretation of the model against Google Cloud.
- [`docs/composition.md`](docs/composition.md) — how the layers combine without losing classification: six principles, operational test per binding, four-concept identity discipline, Landing Zone as composition, cross-layer orchestration.
- [`docs/implementations.md`](docs/implementations.md) — index of portfolio repositories where the model is materialised.

Each document has an "About" section stating its own scope and voice; none re-derives the model.

## How to read

**First-time reader**:

1. `layer-model.md` — the thesis.
2. One or more of `views/aws-view.md` / `views/azure-view.md` / `views/gcp-view.md` — read the ones relevant to your work.
3. `composition.md` — the rules that let classification survive across compositions.
4. `implementations.md` — where the evidence lives.

**Reader already familiar with the model** (returning after previous exposure):

1. The relevant CSP view directly.
2. `composition.md` if a classification question needs the operational test.
3. `implementations.md` to jump to a specific repository.

## Voice discipline

- **I / My** — for authorial position and stated architectural criterion.
- **The model / Ln / G / Landing Zone** — for internal model vocabulary defined in `layer-model.md`.
- **AWS / Azure / GCP-native terms** — as verifiable facts from official CSP documentation, never as endorsements or claims about intent.
- Never *"I believe AWS / Azure / GCP does X"* — facts about the CSPs are verifiable or not made.

## Framework vs portfolio

The framework is the **architectural thesis**; the implementation repositories are **progressively released evidence** from professional practice, not projects invented to fill the portfolio.

Publication is incremental because existing engineering work must be selected, sanitised and generalised into a reproducible public format before release. Sanitisation may change names, addressing, organisational structure, scale and surrounding context; what is preserved is the architectural problem, the decision logic, the trade-offs and the technical pattern. See [`docs/implementations.md`](docs/implementations.md) for the full status conventions and the current coverage state.

## Who this is for

Written for **senior cloud, platform, security and infrastructure practitioners** interested in the architectural reasoning behind Cloud Foundation: how responsibilities are classified, where their boundaries are drawn, how they compose, and how the model is interpreted across AWS, Azure and GCP.

## License

[Apache License 2.0](LICENSE). Copyright © 2026 Ismael Cruz.

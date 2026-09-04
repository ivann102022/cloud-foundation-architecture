# Implementations — portfolio evidence for the model

## About this document

This document is an **index**, not another chapter. It connects the conceptual framework (layer-model, views, composition) to the portfolio repositories where the model is materialised in real code.

Part 1 defines the architectural model. Part 2 progressively publishes the evidence that materialises it. This document is the living map of that publication.

**Scope of this index**: each repository is authoritative for its own implementation via its own README, ADRs and Terraform code. Coverage across responsibilities and CSPs is deliberately uneven and honestly reported; empty positions stay empty and are not commitments. WIP entries reflect the preparation of existing professional work for public release (see *Portfolio provenance* below), not architectural work being performed to fill the portfolio.

**Voice discipline**: same as the rest of the framework — I / My for authorial position, The model / Ln / G for internal vocabulary, CSP-native terms as verifiable facts.

---

## Portfolio provenance

This portfolio is primarily a **progressive release of evidence from engineering and architectural work already accumulated through professional practice**. It is not a list of projects being invented or undertaken in order to fill the portfolio.

Implementations are released incrementally because existing work must first be selected, sanitised, generalised where required, documented and re-validated against the current version of the model before being adapted into a reproducible public portfolio format. A single published evidence may consolidate patterns and decisions from more than one prior professional experience; the portfolio does not assume a one-to-one mapping between a repository and a specific past project or client.

Sanitisation and generalisation may change names, addressing, organisational structure, scale and surrounding context. What is preserved is the **architectural problem, the decision logic, the trade-offs considered, and the technical pattern being demonstrated** — those are the reasons the evidence is worth publishing.

---

## Evidence contract

Part 2 evidence proceeds from the Global Model and the relevant CSP View (see the repository README for the three-level authority chain that frames this contract). The intent is a clean division of labour, not a checkpoint bureaucracy.

Evidence may deepen: technology, implementation, security, operations, IaC, ADRs, trade-offs, lifecycle, failure modes, provider-specific technical behaviour, testing and remediation patterns.

Evidence may not: redefine what a layer is, reclassify a binding without escalation, or import CSP-native vocabulary (AWS "controls", Microsoft "Application Landing Zone", GCP "landing zone = cloud foundation") as if it replaced the model's taxonomy.

Every evidence repository must declare explicitly which responsibility (L0, L1 capability family, L2, L3, L4 domain or G) it materialises, and against which CSP View section that classification is anchored. The placement and format of this declaration are open — README, an ADR, a dedicated classification statement, or embedded in the four-part repo contract described in the coverage note — but the declaration itself is not optional.

If implementation evidence exposes a genuine contradiction with the CSP View or with the Global Model, that contradiction is escalated back to the CSP View and, where necessary, the Global Model. Evidence does not silently reinterpret classification.

---

## How to read this index

Rows organise the model's responsibilities. Columns present per-CSP evidence, or per-area evidence where the layer is presented as an open family. Cells carry a repository (named or open) and a status.

Repository granularity per responsibility may vary across CSPs by design. A responsibility that is materialised as a single repository in one CSP may be split into two in another, or materialised inside a composed Landing Zone repository elsewhere. The classification of the responsibility is uniform across the model; the repository packaging is not, and does not need to be.

---

## Evidence granularity

The index has two visibly different shapes depending on the layer. This reflects a real difference in how these responsibilities behave across implementations — not an editorial preference.

### L0 / L1 / G — consolidated structural evidence

L0, L1 and G evolve operationally, but their **structural core tends to be comparatively stable across implementations**. They are not static — DNS zones grow, identity federations are added, guardrails accumulate, hierarchies restructure — but these changes typically evolve over a recognisable and relatively stable architectural core.

Part 2 therefore consolidates accumulated experience in these layers into relatively stable evidence bodies. Conceptually, each such evidence body may express two dimensions:

- **Core** — the consolidated structural pattern and the architectural decisions that define it.
- **Operational evolution** — policies, configuration, extensions and refinements that evolve over that core.

This explains the granularity:

- L0 — normally one organisation / administrative-foundation repository per CSP.
- L1 — several repositories, because L1 contains several distinct capability families, but normally one baseline repository per capability × CSP. L1 grows **by capability family**, not by creating a different repository per case or project.
- G — foundational and estate-wide Guardrails typically consolidate into one evidence body per CSP that evolves operationally; architecture-specific Guardrails that bound the permitted envelope around a specific L1 capability, L2 case, L3 pattern or L4 platform may instead be documented alongside the evidence whose architecture they protect. Classification remains G in both cases; each Guardrail has one authoritative specification and other evidence may reference it.

### L2 / L3 / L4 — case-based architectural evidence

Here, variation can change **the architecture itself**, not just its operational state. Different contexts can produce different topologies, different security architectures, different connectivity models, different enablement patterns, different workload platforms and different CSP-native designs.

L2, L3 and L4 therefore admit multiple repositories or materialisations per CSP or area. The architectural differences are themselves part of the evidence and should not be erased by consolidating everything into a single baseline.

---

## Status legend

The statuses describe **publication / evidence preparation state**, not project intent.

- **Materialised** — evidence has completed the portfolio publication contract, has been re-validated against the current version of the model, and has been released publicly. The contract comprises the four-part repo contract (Implementation, ADR, Trade-offs, Adaptation points) together with a semver release, git history and classification validation against the current model. A Materialised entry carries a **public link** to the repository from this index.
- **WIP** — evidence being prepared for public release: selection from prior professional work, sanitisation, generalisation into a reproducible pattern, reorganisation, documentation, re-validation against the current version of the model, and assembly of the four-part repo contract. A WIP entry shows the repository name **without a link**, even if a public repository already exists under that name; the link is added when the entry is promoted to Materialised. **WIP is a publication state**: it describes readiness for release of already-accumulated professional work (see *Portfolio provenance*).

All entries are currently WIP while Part 2 is being re-validated against Part 1. Entries will be promoted individually to Materialised as they complete the contract.

---

## Index by responsibility

### L0 — Organisation & Administrative Foundation

| CSP | Repository | Status |
|---|---|---|
| GCP | `gcp-org-hierarchy` | WIP |
| AWS | `aws-org-hierarchy` | WIP |
| Azure | `azure-org-hierarchy` | WIP |

Each L0 repository also carries G-bootstrap material (foundational guardrails delivered alongside L0 setup for delivery convenience — see the classification-vs-deployment principle in `composition.md`).

### L1 — Shared Security & Operational Baselines

L1 grows **by capability family**. Each family may materialise as an independent baseline repository per CSP, or bundle related capabilities where ownership and lifecycle justify it. The list below is an open representation — not a matrix required to be completed CSP × capability.

**DNS baseline**

| CSP | Repository | Status |
|---|---|---|
| GCP | `gcp-dns-baseline` | WIP |
| AWS | `aws-dns-baseline` | WIP |
| Azure | `azure-dns-baseline` | WIP |

**Observability baseline**

| CSP | Repository | Status |
|---|---|---|
| GCP | `gcp-observability-baseline` | WIP |
| AWS | `aws-observability-baseline` | WIP |
| Azure | `azure-observability-baseline` | WIP |

**Additional L1 capability families** — Identity / Access platform capabilities, Key management, Secrets, Security posture / shared security capabilities. These families follow the same capability-based granularity as DNS and Observability above.

### L2 + L3 — Network & Security Foundation and Enablement

L2 and L3 are represented as an **open evidence family**. Topology, security requirements, connectivity choices, CSP-native capabilities and consumption requirements can materially change the architecture; different contexts therefore legitimately produce structurally different materialisations of the same responsibility. Each entry below defends its own architecture with its own ADRs, trade-offs and adaptation points.

#### Landing Zone compositions

Landing Zones in this model are compositions of L0 + L1 + L2 + L3 + G that receive L4 (see `composition.md`). The repositories below materialise the L2 + L3 pair inside a specific Landing Zone composition; the composition also integrates the applicable L0 (placement), L1 baselines and G (baseline controls) — those responsibilities are not reimplemented inside the L2 + L3 repository.

| CSP | Repository | Landing Zone pattern | Status |
|---|---|---|---|
| GCP | `gcp-lz-fortinet-multiproject` | FortiGate perimeter + Shared VPC + peering, single-region | WIP |
| GCP | `gcp-lz-ncc-bgp-appliance` | FortiGate perimeter + NCC + BGP, multi-region-ready | WIP |
| AWS | `aws-lz-fortinet-tgw-connect` | FortiGate perimeter + TGW Connect for BGP-based routing | WIP |
| Azure | `azure-lz-hub-spoke-fortigate` | Classic hub-spoke via peering + FortiGate perimeter | WIP |
| Azure | `azure-lz-vwan-fortigate` | vWAN Secure Virtual Hub + FortiGate NVA | WIP |
| Azure | `azure-lz-vwan-azfw` | vWAN + native Azure Firewall | WIP |
| … | … | Additional L2/L3 patterns and implementations | WIP |

Multiple entries within the same CSP are not options in a product catalogue. They represent distinct architectural materialisations or evolutions, each defended through its own ADRs, trade-offs and adaptation points.

The `…` row signals that this evidence family is deliberately open-ended: additional materialisations may be added over time.

#### Standalone L3 — Workload Connectivity & Security Enablement

L3 is not limited to Landing Zone compositions. Foundation may also publish standalone L3 evidence for enablement patterns owned by the network+security team. Representative areas include:

- Load-balancing / ingress enablement.
- Exposure patterns.
- Azure Front Door / Application Gateway.
- AWS ALB / NLB patterns.
- GCP load-balancing patterns.
- WAF patterns where Foundation retains ownership.
- Private Link / Private Endpoint / Private Service Connect consumption.
- API Gateway scaffolding.
- Workload-specific egress enforcement.
- Other Foundation-owned consumer enablement patterns.
- …

This list illustrates the open-ended character of L3 evidence.

### L4 — Workload Platforms & Services

L4 lies outside Cloud Foundation but inside the Global Cloud Architecture Model. It is represented here as an open evidence family covering workload platforms and services.

| Area | Evidence | Status |
|---|---|---|
| Kubernetes platforms | `…` | WIP |
| Compute / systems platforms | `…` | WIP |
| Serverless / managed application platforms | `…` | WIP |
| Data & database platforms | `…` | WIP |
| Application platforms | `…` | WIP |
| Enterprise application platforms (SAP / ERP / CRM) | `…` | WIP |
| Storage & backup platforms | `…` | WIP |
| … | Additional workload platform and service evidence | WIP |

L4 is an open evidence family within which additional materialisations may be incorporated over time.

### G — Guardrails

| CSP | Repository | Status |
|---|---|---|
| GCP | `gcp-lz-guardrails` | WIP |
| AWS | `aws-lz-guardrails` | WIP |
| Azure | `azure-lz-guardrails` | WIP |

The G repositories materialise the foundational and estate-wide Guardrails per CSP — those with organisation-wide ownership, single lifecycle and inherited applicability across the estate — at the organisation and folder / OU / MG scopes. G-bootstrap material also lives inside each L0 repository for delivery convenience; the classification remains G. Architecture-specific Guardrails that bound the permitted envelope around a particular L1 capability, L2 case, L3 pattern or L4 platform may instead be documented alongside the evidence whose architecture they protect; the classification is still G. Operational evolution of the estate-wide corpus extends the same per-CSP evidence body rather than producing a new repository per change; each Guardrail has a single authoritative specification, and other evidence may reference it.

### Shared modules (cross-layer)

| CSP | Repository | Status |
|---|---|---|
| GCP | `terraform-gcp-modules` | WIP |
| Azure | `terraform-azure-modules` | WIP |
| AWS | `terraform-aws-modules` | WIP |

Shared module libraries are horizontal — consumable by pinned semver from any layer's repository. They do not impose deployment coupling; they are reusable code, not classification.

---

## Coverage note

The portfolio is deliberately uneven across CSPs. AWS/Azure/GCP parity is not being manufactured. The framework does not need every position to be filled to be defensible: what it needs is that every repository promoted to *Materialised* respects the current version of the model's classification and completes the four-part repo contract (Implementation + ADR + Trade-offs + Adaptation points), together with a semver release, git history and classification re-validation.

The open positions in L2/L3/L4 (marked with `…`) indicate that those evidence families are not closed. They are not future-evidence slots and not exhaustive commitments; they signal that additional materialisations may be incorporated over time without redefining the shape of the index.

---

## Where to go next

- `layer-model.md` — the model that classifies these implementations.
- `views/aws-view.md`, `views/azure-view.md`, `views/gcp-view.md` — CSP-specific validations and interpretations that anchor the classification.
- `composition.md` — the rules for combining responsibilities across layers.
- Each Materialised repository linked from this index is the authoritative source for its own implementation, ADRs, trade-offs and adaptation points.

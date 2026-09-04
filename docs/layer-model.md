# Layer Model

## About this model

This model represents how I currently structure and reason about global cloud architecture. It brings together responsibilities I have worked with across different projects, roles and delivery scopes — responsibilities that were not necessarily organised or named this way at the time. I have also informed and challenged this model against the reference architectures and guidance published by AWS, Microsoft Azure and Google Cloud.

The resulting taxonomy — five layers plus a cross-cutting Guardrails plane, with an explicit Foundation-vs-Global scope boundary — is my organisational lens. The architectural concerns it addresses (organisation hierarchy, baselines, network and security, workload connectivity, governance, workload platforms) are established industry concerns; the way they are organised into L0–L4 + G is my reasoning lens.

This is a security-first architectural lens. Security here means that from the earliest step of the reasoning — the administrative foundation — the concerns that shape a defensible architecture are already present: trust, ownership, inheritance, blast radius, segmentation, communication intent, enforcement and workload isolation.[^1] The layers organise responsibilities so those concerns are reasoned about from the start. The specific placement and blast-radius disciplines that operationalise this posture live in `composition.md` (principles 5 and 6).

## Cloud Governance and the technical-capability lens

Cloud Governance spans a broad concern space across the cloud estate and the organisation around it. In enterprise practice it includes structural and organisational governance, financial governance / FinOps, risk management, regulatory compliance, identity governance, data governance, operational governance, architecture governance and the technical capabilities through which many of these concerns are enforced. Each area has its own methodology, stakeholders, lifecycle and body of practice.

**Against that broader context, this model adopts a technical-capability lens for reasoning about cloud architecture.** It reasons about the technical capabilities through which a cloud estate is established, structured, connected, protected and enabled for consumption. The two spaces intersect strongly: Cloud Governance intent frequently materialises through technical capabilities — a central log aggregator materialises audit-log-retention intent; a shared KMS ring materialises encryption-at-rest intent; a Service Control Policy enforces a region restriction. They are not identical: many technical capabilities exist because architectural or operational necessity requires them independently of any governance decision — DNS resolution, transit connectivity, workforce federation, Shared VPC / vWAN / TGW / peering fabric, cryptographic capabilities, hierarchy structure itself. A single capability may serve both roles simultaneously. Classification is per responsibility-bearing binding (see `composition.md` principle 1).

**G is not Cloud Governance.** G is the specific transversal plane of *enforceable Guardrails* — controls that bound the permitted states, actions, configurations and behaviours around the architectural responsibilities of L0–L4. These Guardrails are one of the technical mechanisms through which Cloud Governance intent can be materialised; they are not Cloud Governance itself. Broader governance responsibilities that remain organisational (executive sponsorship, RACI, portfolio decisions, benefits management, risk-appetite framing, audits) are not annexed into G or into any Layer.

**Positioning against the three CSPs.** AWS, Microsoft Azure and Google Cloud do not articulate Cloud Governance in identical terms. AWS's Cloud Adoption Framework draws a distinction between business-oriented and technical-oriented perspectives that closely aligns with the technical-capability lens adopted here. Azure frames Cloud Governance principally as a continuous process — build team → assess risks → document policies → enforce → monitor — with its own dedicated methodology. Google distributes Cloud Governance concerns across the pillars of its Cloud Architecture Framework and specific product surfaces (FinOps for cost, CloudOps for operations, the Security pillar for compliance and risk), without publishing a directly comparable methodology. Those framings are preserved in the CSP views rather than normalised into any single CSP's structure.

## Scope

Within the technical-capability lens above, the model uses two nested scopes on a single map.

**Global Cloud Architecture Model = L0 · L1 · L2 · L3 · L4 + G.** The full technical picture through which I reason about a cloud estate — from the administrative structure that establishes it, through the shared capabilities, network and security foundation, and consumer-specific enablement it publishes, to the workload platforms and services that ultimately execute or serve the workload.

**Cloud Foundation = L0 · L1 · L2 · L3 + G.** The primary focus of this book: the technical responsibilities through which the cloud estate is established, structured, connected, protected and enabled for workload consumption. Cloud Foundation is the responsibility scope that a governed multi-account / multi-subscription / multi-project environment holds to provide those capabilities to its consumers.

**L4 — Workload Platforms & Services — extends the model into the workload platforms and services that consume Foundation's contracts and capabilities.** L4 stays inside the Global Cloud Architecture Model because architectural continuity across the workload boundary is preserved, and because architectural concerns that begin at L0 — workload identity, encryption, secrets, platform and runtime security, data protection — continue into L4. Keeping L4 in the map preserves the transversal view a security-first lens requires.

```
GLOBAL CLOUD ARCHITECTURE MODEL

┌──────────────────────────────────────────────────────┐
│                                                      │
│   CLOUD FOUNDATION                                   │
│                                                      │
│   L0 · L1 · L2 · L3 + G                              │
│                                                      │
└──────────────────────────┬───────────────────────────┘
                           │ contracts / capabilities
                           ▼
             L4  Workload Platforms & Services
```

These are not two documents nor two architectures — one map with an explicit Cloud Foundation scope boundary inside it.

**Cloud Foundation ≠ Landing Zone.** A Landing Zone is a *composition* of Cloud Foundation responsibilities prepared to receive a specific class of L4 workloads. Cloud Foundation is the underlying responsibility model; a Landing Zone is a product of applying that model.

---

## Axioms

Three axioms govern this model:

1. **Each layer is a responsibility, not a delivery order.** The numbering (0, 1, 2, 3, 4) is an architectural classification, not a deployment pipeline. L1 and L2 are typically parallel consumers of L0; deployment sequence is determined by dependencies, not by layer number.

2. **Placement follows ownership and lifecycle, not product name or physical location.** The same product (WAF, load balancer, KMS) may belong to different layers depending on who operates it and how it evolves. A centrally-operated WAF is Foundation; a workload-managed WAF is not. Classification depends on responsibility, not on technology.

3. **Guardrails are cross-cutting and are classified by the control they impose, not by the layer or scope where the enforcement mechanism attaches.** Guardrails apply to multiple layers by design and evolve continuously (from foundational guardrails at day 1 to refined constraints as the system matures). They are represented as a transversal plane (G), not as a numbered layer. Identity, observability, FinOps and other cross-cutting concerns are transversal without belonging to G; they are classified by responsibility per axiom 2. G is specifically the plane of enforceable Guardrails — controls that bound the permitted state, action, configuration and behaviour space around a Layer's responsibility rather than implementing that responsibility itself; the broader Cloud Governance discipline is addressed in the *Cloud Governance and the technical-capability lens* section above.

---

## Mental model

The model is vertical: administrative foundation at the top, communication and enablement in the middle, workload platforms at the bottom. Guardrails span transversally. Cloud Foundation is the delimited scope within the global map.

The progression L0 → L1 → L2 → L3 → L4 is a sequence of architectural reasoning. When I reason about a cloud architecture the questions arrive in this order: first, on what administrative foundation can the environment exist? Then, what shared capabilities does the Foundation publish? Then, how does the environment communicate and how is it structurally protected? Then, how does a known consumer materialise its consumption? Finally, what workloads live on top? G is transversal because Guardrail intent applies to each of these layers of reasoning. Dependencies determine deployment order, not this reasoning sequence — L1 and L2 typically consume L0 in parallel.

### Estate Management Plane and Workload Plane (Scale A)

The model partitions responsibilities at the scale of the whole cloud estate.

- **L0 = Estate Management Plane.** The administrative structure that organises, segments, delegates and contains the estate: hierarchy (Organization/Tenant/root · Management Group/OU/Folder · Account/Subscription/Project), ownership and lifecycle of those administrative units, inheritance, delegation, administrative attachment points for IAM/RBAC/Policy, vending, administrative blast radius.
- **L1–L4 = Workload Plane.** The estate-scale architectural space in which L1–L4 responsibilities materialise inside the estate: shared Foundation capabilities (L1), network and security foundation (L2), consumer-specific enablement (L3), workload platforms and services (L4). *Workload Plane* describes this architectural space and does not imply workload ownership; ownership, lifecycle and responsibility remain classification signals evaluated per binding. It is broader than "data plane" as used in CSP documentation, and it sits at Scale A — a different scale of analysis from the service-internal management/control/data planes covered under Scale B below.
- **G cuts transversally** across L0–L4. Its principal attachment surface is the Estate Management Plane hierarchy, from which broad inherited Guardrails apply across the estate; other attachment points are legitimate when the responsibility-bearing binding is an enforceable Guardrail.

**The container is dual by design.** An Account, Subscription or Project simultaneously functions as an administrative unit of the Estate Management Plane (placed in the hierarchy, holding inheritance, receiving vending) and as the container within which L1–L4 responsibilities materialise. This dual role is the normal case: classification is per responsibility-bearing binding (see `composition.md` principle 1), not per object.

### Scale B — service-internal management/control/data planes

A CSP service classified within L1–L4 may itself own service-internal management, control or data planes: a Kubernetes control plane, ARM as the Azure resource control plane, service-native admin APIs, CloudTrail's *management events* vs *data events* distinction. This is a different scale of analysis from the estate-scale partition above. Service-internal planes describe how a service's own operations are structured; they do not determine the service's estate-scale classification. A GKE control plane does not place GKE into L0; ARM being Azure's resource control plane does not push every ARM-managed resource into L0.

```mermaid
flowchart TB
    subgraph CF["Cloud Foundation"]
        L0["<b>L0 · Organisation & Administrative Foundation</b><br/>Hierarchy · Identity trust anchor · Cloud environment vending<br/>Administrative segmentation"]
        L1["<b>L1 · Shared Security & Operational Baselines</b><br/>Name resolution · Observability, audit and traceability · Identity and trust · Security services"]
        L2["<b>L2 · Network & Security Foundation</b><br/>Communication architecture · Perimeter · Segmentation<br/>Ingress/egress · Inspection · Private connectivity"]
        L3["<b>L3 · Workload Connectivity & Security Enablement</b><br/>Contracts prepared for workload consumption<br/>Endpoints · Exposure patterns · Egress enforcement"]
    end
    L4["<b>L4 · Workload Platforms & Services</b><br/>Compute · Kubernetes · Serverless · DBaaS · Data platforms<br/>Storage · Backup · Application platforms · Service mesh"]
    G["<b>G · Guardrails</b><br/>Cross-cutting enforceable constraints<br/>Foundational + Evolving"]

    L0 --> L1
    L0 --> L2
    L2 --> L3
    L3 -.contracts / capabilities.-> L4

    G -.enforces.-> L0
    G -.enforces.-> L1
    G -.enforces.-> L2
    G -.enforces.-> L3
    G -.enforces.-> L4

    style CF fill:#f5f9ff,stroke:#333,stroke-width:2px
    style G fill:#f0f0f0,stroke:#666,stroke-dasharray: 5 5
```

**Legend:**

- **Cloud Foundation box**: L0-L3 + G. The primary focus of this book.
- **L4**: sits outside the Cloud Foundation box but inside the Global Architecture Model. It is the architectural continuation into the workload platforms and services that Foundation enables.
- **Solid arrow** (`A → B`): B consumes contracts published by A.
- **L1 and L2 are parallel consumers of L0**, not sequential. Both branch directly from L0.
- **Dashed arrow from L3 to L4**: L4 consumes the contracts and capabilities prepared by L3 (and may consume L1 baselines directly where applicable — not all edges are shown; concrete integrations are addressed in `composition.md`).
- **Dashed arrows from G**: cross-cutting enforcement across all layers, including L4.

---

## Layer definitions

### L0 — Organisation & Administrative Foundation

**Responsibility**: establish the administrative skeleton within which the cloud can exist.

- Container hierarchy (folder / OU / Management Group tree).
- **Trust relationship to the identity source required to establish organisation-scope administration.** L0 anchors the hierarchy to an existing identity tenant (Cloud Identity / Entra tenant / AWS Organizations management account); it does not operate identity capabilities. Break-glass model, workforce SSO, federation and workload identities are classified separately (see the four-concept identity discipline in `composition.md`).
- Cloud environment vending (project / account / subscription vending; billing attachment).
- The first layer of segmentation — administrative, before any network CIDR.

**Lifecycle**: organisation-scoped and structurally long-lived. It changes deliberately as the administrative model evolves — mergers and acquisitions, new business units, new billing models, regulatory boundaries, additional vending paths — rather than at workload cadence. The stability of the administrative structure is what allows workload units below to enter, move, evolve or leave under a comparatively lower-blast-radius envelope; specific operational patterns such as onboarding, quarantine or decommissioning may materialise on top of it depending on the case, but they are not properties L0 must exhibit. Inheritance and blast radius (see `composition.md` principles 5 and 6) make changes near L0 disproportionately consequential, which is what justifies the deliberate cadence.

**Key insight**: segmentation begins here. Administrative boundaries precede network boundaries; the first blast radius is administrative, not network.

**Cloud-native vocabulary** (verifiable facts):

| Element | GCP | AWS | Azure |
|---|---|---|---|
| Container hierarchy | Folders | OUs | Management Groups |
| Environment vending | Project factory (billing attachment) | Account factory (org payer) | Subscription vending (EA / MCA / CSP) |
| Org-scope identity | Cloud Identity + IAM | IAM + Identity Center | Entra ID (tenant-scoped) |

The three vending mechanisms are conceptually siblings but their scaffolding differs enough that each cloud's L0 carries its own patterns. Full treatment in the per-CSP views (`views/aws-view.md`, `views/azure-view.md`, `views/gcp-view.md`).

### L1 — Shared Security & Operational Baselines

**Responsibility**: provide reusable Foundation-operated security and operational capabilities that workload environments consume to be accessed, protected, observed and operated. These capabilities support workload operation; they are not themselves the compute, runtime, data or application platforms through which workload functionality is executed or served.

L1 organises Foundation baselines into four responsibility categories. The examples cited under each are illustrative bindings that typically materialise the category — not fixed product-to-Layer mappings. Any specific binding is classified per axiom 2 and the operational test in `composition.md`; CSP-specific materialisations are treated in the per-CSP Views.

- **Name resolution**: private DNS zones, hybrid resolution between cloud and on-premises, resolver services published as reusable Foundation capabilities.
- **Observability, audit and traceability**: centralised logging, metrics, tracing, and audit collection published as consumable capabilities across the estate.
- **Identity and trust capabilities**: workforce federation and access foundations, reusable workload-identity capabilities, and PKI when provided as a shared Foundation service. Identity itself is not a L1 concern — identity source, cloud authorisation, workload identity and governance constraints are each classified independently by responsibility and scope per the four-concept identity discipline in `composition.md`. This category refers specifically to the reusable federation and workload-identity capabilities Foundation publishes on top of the identity source.
- **Security services**: shared KMS as a workload-consumable encryption capability, secrets management as a Foundation-operated store, and security posture management (CSPM / CNAPP) or vulnerability monitoring when provided as a Foundation baseline.

**Functional boundary — L1 is not "every shared service."** Shared execution or application platforms are not L1 merely because they are shared, reusable, multi-tenant, centrally operated or Foundation-operated. VM / compute platforms, Kubernetes and equivalent container orchestration, service mesh, serverless runtimes, database and data platforms, middleware, and application platforms materialise the runtime, data or application-serving responsibility of a workload — they provide the platforms through which workload functionality is executed or served. That responsibility falls outside the L1 functional domain, and their classification is determined per axiom 2 and the operational test in `composition.md`, not by whether they are centrally operated. Substrate and responsibility are classified independently: a Foundation-operated CSPM implemented on Kubernetes does not make Kubernetes L1 — the responsibility-bearing binding being classified is the CSPM capability, not the substrate it runs on. Equivalently, a Layer 2 firewall running on a VM does not turn the VM into L2.

**Lifecycle**: per-capability, independent versioning. Each baseline evolves on its own cadence.

**L1 qualification test (applied after the domain check).** Classification of any binding starts by identifying the responsibility it materialises and asking whether that responsibility falls within the L1 functional domain described above. If it does not, the binding is not L1 and the three-condition test is not reached. If it does, a capability within this responsibility domain qualifies as L1 only when all three conditions hold:

- **(a) Workload-consumable contract** — the capability publishes a service or contract that other tenants consume.
- **(b) Platform-scope ownership and lifecycle** — owned by Foundation team; lifecycle independent of any specific workload.
- **(c) Reusability across workload domains** — the capability serves multiple potential consumers, not a materialisation for one specific consumer.

Centrality alone does not qualify. Foundation ownership plus reusability does not by itself make a binding L1 when the responsibility materialised lies outside the L1 functional domain. A KMS key or Secrets vault deployed centrally for one specific workload — even inside the L1 functional domain — is not L1 because the qualification test fails on condition (c). That does not determine its classification by itself. The binding must be classified by its own responsibility, ownership, scope, lifecycle and trigger; consumer specificity alone does not make it L3. The three-condition test therefore separates reusable Foundation-published L1 capabilities from consumer-specific materialisations without assigning those materialisations to another layer by default.

**Two consumption models within L1**:

- **Policy-inherited** (identity, some security posture): applied at hierarchy roots, cascades down through inheritance.
- **Service-consumed** (DNS, observability, KMS): lives in a dedicated platform project/account/subscription and is consumed by other tenants as a published service.

A specific workload environment does not necessarily consume every L1 capability. A serverless-heavy PaaS setup may consume observability and identity while bypassing DNS resolution entirely; an IaaS-heavy setup may consume all four. L1 makes capabilities **available**; the workload determines which ones it engages.

**Repositories may split per capability**. Distinct ownership, consumers and release cadence justify independent repos even within the same layer.

### L2 — Network & Security Foundation

**Responsibility**: build the communication architecture that governs how the environment connects and how tenants communicate.

- Network fabric (Shared VPC / TGW / vWAN / classic hub-and-spoke; peering / NCC / BGP).
- Perimeter (firewall / NVA / cloud-native firewall).
- Segmentation between environments and between workload domains.
- Ingress / egress paths (centralised or distributed by architectural decision).
- Inspection points (north-south and east-west, where applicable).
- Hybrid connectivity (VPN, DirectConnect, ExpressRoute, Cloud Interconnect).
- Private connectivity **as capability** (Private Link / PSC / Private Endpoint fabric — the workload-specific consumption belongs to L3).

**Lifecycle**: less frequent than workload changes, more frequent than L0.

**Design principle — security intent precedes network implementation**:

L2 is not "design the network and then secure it". The reasoning sequence is:

```
Security intent  →  Communication policy  →  Network topology  →  Enforcement points
```

The intent (who talks to whom, under what control, from where, with what inspection) is the starting point. The topology (hub-and-spoke, transit, mesh) materialises the intent. The enforcement points instrument the topology. This is not a rigid DAG — CSP capabilities, cost, latency and workload requirements iterate the design back toward security intent — but the starting point of reasoning is intent, not topology.

**My reference posture and adaptation**:

I reason from a security-complete reference posture. I favour centralised egress control, explicit east-west policy and consciously located inspection points. Each implementation removes, replaces or decentralises controls where cost, latency, threat model, cloud-native capabilities or workload requirements justify it. Every reduction is a traceable ADR, not an omission.

**Distinction — controlled egress vs. deep inspection**:

Two things sometimes conflated as "central firewall":

- **Controlled egress**: a governed path to internet, separated from where workloads serve. Whether traffic goes through one hub, per-region hubs, cloud-native egress controls or service-specific endpoints, the objective is the same: egress is explicit and enforceable.
- **Deep inspection at egress**: full L7 firewall (FortiGate / Palo Alto / Azure Firewall) inspecting traffic. This is an ADR-level decision based on threat model and cost. A NAT gateway (Cloud NAT / AWS NAT Gateway / Azure NAT) or cloud-native egress controls satisfy the security objective without deep inspection.

**Security invariants of L2** (objectives that must hold regardless of topology):

- **Controlled ingress**: how traffic enters is explicit, gated and observable.
- **Governed egress**: how traffic leaves is explicit and enforceable, regardless of whether the topology is centralised or distributed.
- **Explicit segmentation boundaries**: environments and workload domains are separated by policy, not by convention.[^2]

**My reference posture defaults** (opinionated preferences, not architectural laws):

- Centralised egress as default topology (I decentralise where the security objective remains enforceable and the trade-off is documented in an ADR).
- Explicit east-west policy over implicit trust between segments.
- Consciously located inspection points based on threat model.

**Adaptation points of L2** (ADR-level): inspection depth (deep inspection vs. NAT-only egress), topology (hub-and-spoke dominant, alternatives such as mesh, cloud WAN and service-centric exist), single-region vs. multi-region, private connectivity strategy, egress model (centralised vs. distributed with cloud-native controls).

### L3 — Workload Connectivity & Security Enablement

**Responsibility**: **Foundation consumption materialisation** — materialise the consumer-specific connectivity, security and administrative contracts through which a specific workload class consumes the Cloud Foundation.

L3 is composite by nature: it draws simultaneously from L1 (identity/access contracts, DNS/observability integrations for the consumer), L2 (connectivity attachments, ingress/egress patterns), G (scope-specific controls), and administrative placement (account/project/subscription assignment). This composite nature is what makes L3 a distinct architectural responsibility rather than a materialisation state of any single other layer.

L3 is the handoff layer. When systems team arrives with concrete workload requirements ("Kubernetes here, exposed like this, with access to storage from on-premises"), L3 materialises the contract:

- Load balancers deployed as scaffolding (framework, without workload-specific rules).
- Private connectivity endpoints published for specific consumption paths (workload X consumes storage via this endpoint).
- API Gateway deployed as available capacity (without endpoint-specific configuration).
- Egress path enforcement defaults applied to the workload's VPC/VNet/network.
- Central WAF (if the operator model is central; a workload-managed WAF is not L3).

**Lifecycle**: emerges when workload requirements become known. Ownership typically remains with the network+security team, but the conversation shifts from "foundation-general" to "consumer-specific contracts".

### L2 vs L3 — the sub-boundary

The frontier between L2 and L3 is subtle. Ownership is often the same (network+security team). What distinguishes them is **purpose and lifecycle**:

| L2 — Network & Security Foundation | L3 — Workload Connectivity & Security Enablement |
|---|---|
| Defines the transit architecture | Determines how a workload consumes it |
| Builds central inspection | Determines whether that workload must traverse it |
| Builds central egress capability | Prepares the egress path enforcement for the workload |
| Defines segmentation | Assigns the workload to its segment/range |
| Provides private connectivity capability | Prepares endpoints for specific consumers |
| Builds ingress foundation | Prepares the exposure point the application will consume |
| Defines hybrid connectivity | Prepares private access to services from on-premises |
| Builds L4 services common to the fabric | Leaves the scaffolding needed for later app-specific configuration |

**Classification rule (three-way ownership test)**:

The L2 / L3 / L4 boundary is not simply "how generic vs. how specific". It is a three-way test that includes ownership:

| Case | Belongs to |
|---|---|
| Generic foundation capability, available for any future consumer | **L2** |
| Consumer-specific materialisation of a connectivity or security contract, owned by Foundation / network-security team | **L3** |
| Consumer-specific configuration or workload runtime, owned by workload / platform / application team | **L4** |

**The ambiguous fourth case**: a capability that could serve multiple consumers but is instantiated specifically because a known consumer requires it. Example — Foundation deploys API Gateway because a Kubernetes workload is coming; the API Gateway could serve other consumers, but the trigger was the known consumer and Foundation continues to own it. Classification: **L3**. The trigger (known consumer requirement) plus continued Foundation ownership plus connectivity/security-contract nature place it in the enablement layer, not in the general capability layer.

**Domain boundary against L1**: L3 classifies consumer-specific materialisations only when the responsibility being materialised belongs to the workload connectivity and security enablement domain. Consumer specificity alone does not make a binding L3, just as Foundation ownership alone does not make a binding L1. A consumer-specific materialisation derived from a L1 capability no longer satisfies condition (c) of the L1 qualification test and must be classified by its own responsibility, ownership, scope, lifecycle and trigger. If those signals do not converge on a single layer, the unit of analysis is composite and must be decomposed per the operational test in `composition.md`.

This test prevents two symmetric errors: "reusable" does not automatically mean L2 (trigger and ownership matter), and "specific to a workload" does not automatically mean L4 (ownership can remain with Foundation).

**Capability vs. consumption illustrated**: L2 provides Private Link fabric as capability available across the environment. L3 prepares specific endpoints for known consumption paths (workload X consumes storage via this endpoint). L4 configures its specific consumption (application code, IAM bindings inside the workload's account). Three distinct responsibilities, potentially involving the same product.

### L4 — Workload Platforms & Services

**Responsibility**: materialise the platforms and services that ultimately execute or serve the workload, consuming the contracts and capabilities prepared by the Foundation.

Concrete elements:

- Compute (VMs, dedicated hosts, bare metal in cloud).
- Container platforms (Kubernetes / OpenShift / GKE / EKS / AKS) and service mesh (Istio, Linkerd, App Mesh).
- Serverless runtimes (Lambda, Cloud Functions, Container Apps, App Service).
- Databases and data platforms (managed relational, NoSQL, BigQuery / Redshift / Synapse, streaming, DBaaS templates).
- Workload storage (application-facing object, block, file — distinct from platform-level KMS/secrets in L1).
- Backup and recovery scoped to workload (as opposed to platform-scoped backup).
- Application platforms and PaaS (API management with app-specific config, event platforms).
- Enterprise application platforms (SAP, ERP, CRM systems and their supporting stacks).
- Application-specific services and integrations.

**Lifecycle**: per-workload cadence, typically the fastest-moving of all layers. Workload deployments come and go; platforms scale, upgrade and evolve independently of Foundation cycles.

**L3 → L4 boundary**: L3 prepares and publishes contracts and capabilities. L4 materialises platforms and services that consume them. Example: L3 exposes a Private Link endpoint for storage consumption; L4 deploys the Kubernetes cluster whose application code reads from that storage through the exposed endpoint. Both are legitimate architectural responsibilities; they are different.

**Ownership**: L4 as an architectural responsibility is independent of team topology. In practice, ownership varies by organisation — workload / platform / systems / data / application teams typically operate different parts of L4. The layer defines a responsibility, not a department.

---

## G — Guardrails (cross-cutting plane)

G is the transversal plane of **enforceable Guardrails** — controls that bound the permitted states, actions, configurations and behaviours around the architectural responsibilities of L0–L4. It is a plane, not a numbered layer, because its scope crosses every layer.

**A Layer defines and materialises its architectural responsibility; G bounds the permitted possibility space around that responsibility.** Equivalently: **G constrains capabilities; it does not own the capabilities it constrains.** This paired formulation is the distinction between G and the layers, and it keeps "baseline" (L1 security or operational baseline capability) semantically separate from "foundational guardrails" (G enforceable constraint) even when both are established at day 1:

- L1 provides a log sink; G forbids workload configurations that would divert, disable or drop the mandated audit path.
- L1 provides KMS; G rules out resource states that would leave regulated data unencrypted or its key material outside CMEK.
- L1 provides identity capabilities; G bars authentication mechanisms Foundation has ruled out at the org level.
- L2 provides the network fabric — topology, routing, segmentation, inspection points, ingress/egress architecture; G prohibits network states that would bypass the authorised architecture, such as workload-created direct Internet paths, public IPs on resources classified as internal, or deletion of mandatory Foundation-owned enforcement infrastructure.
- L4 provides Kubernetes and other workload platforms; G bounds platform states Foundation has ruled out — for example prohibiting public cluster creation at defined scopes, or preventing removal of mandatory Foundation-owned security properties from managed platforms.

Ownership of the capability stays with the layer that provides it; G bounds what may be done to it or around it. **Security inside a Layer does not become G merely because it restricts something** — an internal firewall rule, a routing decision, an admission policy or an IAM restriction may be part of the Layer's own architecture; whether it is also G is decided by the responsibility-bearing binding.

### Qualification — when a control is G

A binding classifies as G when all of the following hold:

- there is an architectural or security property Foundation intends to preserve within a defined scope;
- the control technically bounds a permitted state, action, configuration or behaviour;
- the constraint operates *around* a Layer's responsibility rather than being the internal implementation of that responsibility;
- classification follows the responsibility-bearing binding, not the product or mechanism family (per axiom 2 and `composition.md` principles 2 and 4).

**Diagnostic separator.** A useful practical test for the third condition is the effect of removing the control: deleting a route table typically stops the L2 architecture from functioning, while deleting a Guardrail that forbids workload-created direct Internet routes leaves L2 functioning but re-opens configurations Foundation had bounded out. This is a strong indicator, not a formal necessary condition — some enforcement mechanisms are sufficiently integrated with the Layer they bound that removal can also disturb functioning. Neither preventive, detective nor corrective mechanism is automatically G, and none is automatically excluded; the binding decides.

```
                    ═══════════ G — GUARDRAILS ═══════════
                                       │
        ┌───────────┬──────────────┬───┴──────────┬──────────────┐
        │           │              │              │              │
        ▼           ▼              ▼              ▼              ▼
       L0          L1             L2             L3             L4
   Organisation  Baselines    Network & Sec   Enablement    Workload
                                                            Platforms
```

See the *Cloud Governance and the technical-capability lens* section at the top of this document for the model's position on the broader Cloud Governance context in which G operates.

### Two temporal modes of G

Both cross-cutting:

- **Foundational Guardrails**: applied at day 1 when L0 is established. Allowed regions, encryption defaults, mandatory logging, MFA, root-account protection. These concerns have equivalents in the guardrail capabilities and reference architectures provided by the major CSPs; their exact defaults and implementation semantics differ by provider — see the per-CSP views.
- **Evolving Guardrails**: refined continuously as the system matures. New SCPs for a new OU, tag policies for a new workload class, deny rules discovered during hardening reviews, workload-class constraints emerging when L4 platforms are deployed. The catalogue of controls grows with knowledge of the architecture.

### Discipline — Guardrails apply per scope

Guardrails attach at an explicit scope so their effect is bounded and inheritance is predictable. The principal materialisation family — and the one covering the great majority of estate-wide Guardrails — is hierarchical policy-as-code and authorization constraint attached at organisation / OU / folder / MG / account / project / subscription. Where a responsibility-bearing Guardrail binding legitimately attaches through another mechanism, its scope must remain equally explicit and its classification is unchanged. Application-specific constraints belong in the application's ADR or `tfvars`, so the Guardrails catalogue stays auditable and scope-anchored.

### Cross-cloud vocabulary (verifiable facts)

- **AWS**: SCPs and RCPs (in Organizations) + IAM (in accounts) — two distinct authorisation disciplines that combine to produce effective permission. SCPs establish the maximum permissions available to accounts under Organizations; they do not grant.
- **GCP**: Organisation Policies (hierarchical constraints) + IAM allow / deny / PAB (authorization primitives, classified per binding).
- **Azure**: Azure Policy assignments (inherit from MG down) + RBAC (authorization, classified per binding) + Defender for Cloud initiatives.

The primitives differ; the responsibility (enforceable Guardrails over the architecture) is the same. Detailed treatment in the per-CSP views (`views/aws-view.md`, `views/azure-view.md`, `views/gcp-view.md`).

### Hierarchy is a shared mechanism

L0 (hierarchy structure), L1 (attachment of shared identity capabilities where applicable, per the four-concept discipline), and G (Guardrail attachment) all attach at the same hierarchy scopes (organisation, folder/OU/MG, project/account/subscription). Sharing the attachment mechanism preserves each responsibility's independent classification per axiom 2.

### Cross-layer orchestrators

Enterprise landing zone frameworks (AWS Control Tower, Azure Landing Zone Accelerator / Enterprise-Scale, GCP Cloud Foundation Fabric) commonly materialise L0 setup + G foundational controls + partial L1 baselines in a single automated flow. This is orchestration across layers; each step remains classified by its own responsibility per axiom 2.

---

## Landing Zone — a composition, not a layer

A Landing Zone is **a composition of responsibilities from L0, L1, L2, L3 and G to establish a governed cloud environment capable of receiving L4 workloads**. It spans multiple layers by definition — no single layer can hold a Landing Zone. This is a structural argument, not a stylistic preference.

**Industry usage note**: AWS, Microsoft Azure and Google Cloud all use "Landing Zone" broadly (as a governed multi-account/subscription/project environment ≈ Cloud Foundation). Some CSPs subdivide internally (Microsoft distinguishes Platform Landing Zone vs Application Landing Zone); others use it monolithically (AWS Control Tower; GCP explicitly equates "landing zone = cloud foundation"). This model treats **Landing Zone as composition principle** — cross-cloud-neutral language that does not import any CSP-specific vocabulary. Per-CSP terminology divergence is documented in the CSP views.

```
                    CLOUD FOUNDATION
                            │
             L0 · L1 · L2 · L3 · G
                            │
                    composed for a consumer
                            │
                            ▼
                     LANDING ZONE
                            │
                            ▼
                     L4 WORKLOADS
```

Each layer is engaged with a different consumption model:

- **L0** — the Landing Zone **receives** an administrative boundary (folder / OU / MG assignment) from a pre-existing hierarchy. It does not create L0.
- **L1** — the Landing Zone **consumes** applicable baseline services (DNS zones, log routing, shared identity capabilities) already published by the platform.
- **L2** — the Landing Zone **attaches to** the network fabric and perimeter capabilities already built (spoke connection, transit peering, inspection path assignment).
- **L3** — the Landing Zone **materialises** the consumer-specific contracts (endpoints, exposure patterns, egress enforcement) needed for the L4 workloads it will receive.
- **G** — the Landing Zone **inherits or receives** applicable guardrails from the scope it lives in, plus any scope-specific controls added at delivery.

Not every Landing Zone deploys all these components from scratch. Most consume already-existing capabilities and only materialise what is specific to the workload class they will receive.

When a Landing Zone is handed to the team that will operate L4, it is not a bag of raw resources. It is an environment where systems can deploy without redesigning the foundation's segmentation, connectivity, exposure boundaries or mandatory baseline controls. Foundation defines what is available, what is mandatory and the contracts through which capabilities are consumed; the L4 team decides which optional capabilities it engages.

Detailed treatment of Landing Zone as composition principle in `composition.md`.

---

## Semantics

The numbering `0 → 4` is architectural classification. L1 and L2 are typically parallel consumers of L0; deployment sequence is determined by dependencies. Capabilities within the same layer may live in independent repositories when they have distinct ownership, lifecycle, versioning or reuse. Different clouds may partition layers with different granularity if their architecture justifies it (the mapping between layers and repositories is documented in `implementations.md`). The same product participates in different layers depending on the binding: a load balancer used for firewall convergence is L2; the same product prepared as scaffolding for a workload's ingress is L3; a load balancer created by a Kubernetes controller is L4. Product does not determine layer; the responsibility-bearing binding does.

---

## Where to go next

- `composition.md` — how layers compose, dependency flows, detailed treatment of the L2-L3 boundary with concrete examples, integrations between L1 capabilities and L2, how L4 consumes across multiple layers, and the four-concept identity discipline.
- `views/aws-view.md` — CSP-specific validation and interpretation of the model against AWS, honestly documenting AWS-native semantics and divergences.
- `views/azure-view.md` — CSP-specific validation and interpretation of the model against Microsoft Azure.
- `views/gcp-view.md` — CSP-specific validation and interpretation of the model against Google Cloud.
- `implementations.md` — index of repositories that provide reference implementations of parts of this model.

---

## References

[^1]: **NIST SP 800-207 — Zero Trust Architecture**, §2.1 (Tenets — resource-based authentication and authorization, per-session access, continuous evaluation, dynamic policy). Anchors the underlying Zero Trust discipline behind the security-first architectural lens applied here; the specific L0–L4 + G decomposition is the model's own. https://csrc.nist.gov/pubs/sp/800/207/final

[^2]: **NIST SP 800-53 Rev. 5**, SC-7 (Boundary Protection — monitored and controlled communications at organisational boundaries and key internal boundaries). Also **PCI DSS v4.0.1**, Requirement 1 (network security controls; segmentation as an enforceable, verifiable trust boundary rather than merely organisational grouping). Anchor the L2 invariants of controlled ingress, governed egress and explicit segmentation. https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final and https://www.pcisecuritystandards.org/document_library

# GCP View — Cloud Foundation Model validation and interpretation in Google Cloud

## About this view

This document is one of three Cloud Service Provider views (AWS, Azure, GCP) that stress-test the model defined in `../layer-model.md` against a specific CSP and interpret how each responsibility must be understood given that CSP's native primitives. Its purpose is to explain **how my model of Cloud Foundation survives Google Cloud and how it must be read there** — including the divergences where GCP native semantics do not match a naive product-to-product mapping. Concrete materialisation in code lives in the evidence portfolio referenced from `../implementations.md`.

**Reader assumption**: this view assumes you have read `../layer-model.md`. It uses L0-L4 + G + Landing Zone as established vocabulary.

**Scope of this view**: informed by Google's Cloud Architecture Framework, Enterprise Foundations Blueprint / Security Foundations Guide, Cloud Resource Manager documentation, Organization Policy documentation, Landing Zones design guidance and Zero Trust guidance as primary evidence. Preserves GCP-native semantics rather than smoothing them into cross-CSP equivalence. Assumes basic familiarity with Cloud Identity, Organizations, IAM, VPCs, Shared VPC, Cloud DNS, Cloud KMS.

**Voice discipline** used throughout:

- **I / My** for architectural criterion, experience and stated postures.
- **The model / Ln / G / Landing Zone** for the model's own definitions (already established in `../layer-model.md`).
- **GCP-native terms** (Cloud Identity, Cloud DNS, Shared VPC, Organization Policy, etc.) as verifiable facts from Google's documentation.
- Never "I believe GCP does X" — facts about GCP are verifiable or not made.

---

## Estate Management Plane and Workload Plane in GCP

The model partitions responsibilities at estate scale (Scale A): L0 is the Estate Management Plane; L1–L4 are the Workload Plane. Google's resource hierarchy and cloud-foundation guidance provide a strong structural basis for this partition.

**L0 as Estate Management Plane — Google evidence.** Google's Resource Manager overview describes the hierarchy as having two concurrent functions: *"It binds the lifecycle of a resource to its immediate parent. Projects belong to the organization, not the individual employee who created them"* and *"It provides attachment points for access control and organization policies, which flow down the hierarchy. You can grant roles at a high level (like the organization or a folder)"* ([Google Cloud resource hierarchy](https://docs.cloud.google.com/resource-manager/docs/cloud-platform-resource-hierarchy)). The Enterprise Foundations Blueprint separates foundation from workload explicitly: *"A cloud foundation is the baseline of resources, configurations, and capabilities that enable companies to adopt Google Cloud for their business needs"* and *"After you deploy the controls and governance that are described in this document, you can deploy workloads to Google Cloud"* ([Enterprise Foundations Blueprint](https://docs.cloud.google.com/architecture/security-foundations)). The Organization → Folders → Projects hierarchy plus Cloud Identity trust anchor plus project vending together constitute L0.

**L1–L4 as Workload Plane — Google evidence.** The Landing Zones documentation enumerates the four mandatory foundation components separately — Identity, Resource Hierarchy, Network, Security — and recommends: *"build a landing zone before you deploy your first enterprise workload"* ([GCP Landing Zones](https://docs.cloud.google.com/architecture/landing-zones)). Shared platform capabilities (Cloud DNS zones, Cloud Logging aggregated sinks, platform Cloud KMS key rings, Security Command Center org-level activation, Workforce Identity Federation pools scoped at the organisation) live inside the estate as L1/L2/L3 responsibilities and are consumed from workload projects. L4 workload platforms and services (GKE, Cloud Run, BigQuery, Cloud SQL, Cloud Functions, etc.) run inside workload projects.

**Project dual role.** Google explicitly names the project as *"the fundamental organizing entity"* and, in the same source, as *"the essential prerequisite for creating, enabling, and using all Google Cloud services, managing APIs, enabling billing, adding and removing collaborators, and managing permissions"* ([Google Cloud resource hierarchy](https://docs.cloud.google.com/resource-manager/docs/cloud-platform-resource-hierarchy)). The project functions as a Scale A administrative unit (placed in the hierarchy, holding inheritance, receiving vending) **and** as the container within which L1–L4 responsibilities materialise. Google names both roles concurrently, without treating the duality as contradictory; per-binding classification (see `../composition.md`) handles them. GCP's native IAM inheritance (allow policies at a container resource *"apply to all resources in that container"* — [IAM overview](https://docs.cloud.google.com/iam/docs/overview)) makes the hierarchy an active control surface, reinforcing the L0 role of the project without erasing its container role.

**Scale B in GCP is a service-level concept, not the Estate Management Plane.** GCP services expose their own service-internal control planes (GKE control plane, Cloud Run substrate, Pub/Sub admin APIs, Cloud DNS admin APIs). This is per-service, per-API vocabulary (Scale B). A service classified in L1/L2/L3/L4 that exposes such a service-internal control plane does not become L0 by virtue of that fact; the estate-scale classification is governed by the responsibility-bearing binding, not by whether the service has a service-native admin surface.

**Where the split becomes nuanced in GCP.** Shared VPC crosses project boundaries by design: the host project owns the VPC and service projects consume subnets ([Shared VPC](https://docs.cloud.google.com/vpc/docs/shared-vpc)). Both host and service projects remain L0 administrative units; the network fabric they share is classified per binding (L2 host-owned fabric; L3 per-consumer attachment) and does not compromise the estate/workload partition. VPC Service Controls introduces a third axis of enforcement — *"VPC Service Controls provides an extra layer of security defense for Google Cloud services that is independent of Identity and Access Management (IAM). While IAM enables granular identity-based access control, VPC Service Controls enables broader context-based perimeter security"* ([VPC-SC overview](https://docs.cloud.google.com/vpc-service-controls/docs/overview)) — API-perimeter enforcement distinct from IAM and Organization Policy. VPC-SC decomposes cleanly under per-binding classification: the access policy attached at organisation scope is a G binding with L0 attachment. Assured Workloads applies a regulatory bundle at folder scope enforced via Organization Policy constraints ([Assured Workloads](https://docs.cloud.google.com/assured-workloads/docs/overview)) — L0-attached G composite. None of these constructs contradicts the partition; each is handled by per-binding classification.

---

## Google Cloud resource hierarchy in this view

Google Cloud's native hierarchy is the substrate on which every layer attaches:

```
Cloud Identity / Workspace domain
              │
              ▼
       Organization (resource)
              │
     ┌────────┼────────┐
   Folder  Folder   Folder ...
     │       │        │
   Folder  Project  Project ...
     │
   Project ...
     │
   Resources (Compute, Storage, GKE, etc.)
```

Key properties that shape how the layers materialise in GCP:

- **Cloud Identity or Google Workspace domain is a prerequisite** for the Organization resource. This is an identity trust anchor — see L0 below.
- **The hierarchy serves two architectural purposes relevant to this model**: on one hand, ownership and lifecycle of resources; on the other, attachment points for IAM allow/deny policies and Organization Policy. Google documents both properties in its resource hierarchy overview.
- **IAM bindings are hierarchical and inherit** through Organization → Folders → Projects → Resources. This is architecturally distinct from AWS (account-scoped IAM) and Azure (per-scope RBAC).
- **Organization Policy inherits** through the hierarchy independently from IAM.
- **Projects are GCP's fundamental organising entity** (Google's own terminology); in this model they serve as the primary administrative unit used to materialise workload/environment boundaries. Every GCP resource lives in a project. This is comparable in responsibility to AWS accounts and Azure subscriptions, but with distinct native semantics.

I refer to these properties throughout this view.

---

## L0 — Organisation & Administrative Foundation in GCP

**GCP materialisation**:

- **Cloud Identity or Google Workspace domain** — the identity trust anchor. Not owned by L0, but L0 anchors to it.
- **Organization resource** — automatically provisioned for an associated Cloud Identity or Google Workspace account according to Google's organisation provisioning lifecycle. This is the root of the hierarchy.
- **Folders** — optional hierarchical grouping (up to a defined depth), used for delegation and inheritance boundaries. Foundation team decides folder structure.
- **Projects** — GCP's fundamental organising entity. In this model, projects are the primary administrative unit used to materialise workload/environment boundaries. Every resource lives in a project; projects are attached to a billing account, may inherit from folders, and are the primary boundary for permission and quota.

**L0 in GCP comprises exactly**: the Organization → Folders → Projects hierarchy, the trust coupling to Cloud Identity, and the project vending mechanism. Cloud Identity as identity source, IAM bindings on the hierarchy as cloud authorization, and Organization Policy assignments as enforceable Guardrails are separate responsibilities that attach to the L0 hierarchy but are classified per binding by their own responsibility, ownership and lifecycle.

**Portfolio materialisation (WIP)**: `gcp-org-hierarchy` implements L0 in GCP with the folder tree, platform project factory, org-level IAM foundations, org-level logging sink, tag taxonomy, and org policies (whose classification is G, not L0 — but they live alongside L0 setup for delivery reasons).

**GCP-specific note on tag inheritance**: Google supports tag inheritance through the hierarchy, but per the model this is a governance capability (classified as G), not part of L0. `gcp-org-hierarchy` provides the tag taxonomy scaffolding as part of the L0 repo for delivery convenience; the classification remains G.

---

## L1 — Shared Security & Operational Baselines in GCP

Applying the L1 classification discipline (functional-domain check per the L1 categories in `../layer-model.md`, followed by the three-condition qualification test) to GCP capabilities:

**Cloud DNS as L1 baseline capability**:

- **Public zones**: L1 (public DNS hosting as service).
- **Private zones**: L1 when centralised in a platform project shared to consumer VPCs.
- **DNS forwarding (inbound/outbound endpoints)**: **boundary case**. The DNS service capability is L1; the forwarding endpoints materialise a network-fabric integration responsibility (hybrid connectivity + resolver-plane attachment) — typically owned by the network team with Foundation cadence — and are classified per axiom 2 and the operational test as L2, with an L1 dependency on the DNS capability. Their VPC-scoped deployment is not itself the discriminator. Document per case in `composition.md`.

**Portfolio materialisation (WIP)**: `gcp-dns-baseline` — Cloud DNS zones and hybrid resolver endpoints. Materialises L1 DNS baseline plus the L2-adjacent forwarding endpoints.

**Cloud Logging + Monitoring as L1 baseline**:

- Central log bucket in a platform project (typically `plogs`) receives org-level sink.
- Cloud Monitoring workspace centralised for platform observability; workload-scoped metrics stay per project.
- **L1 by the three-condition test**: contract (log ingestion API + querying), platform-scope ownership (platform team owns the sink and buckets), reusability (any project can be a source).

**Portfolio materialisation (WIP)**: `gcp-observability-baseline` — log bucket + exports (BigQuery / PubSub / GCS) + monitoring + budgets in a dedicated platform project.

**Shared identity capabilities as L1 (with the discipline of the four-concept model)**:

- **Workforce Identity Federation baseline** (e.g., configuring federation with enterprise IdP as reusable pattern consumed by multiple workloads): L1 when it satisfies the three-condition qualification test.
- **Reusable group and role-assignment patterns** built around the identity source: L1 as shared capability.
- **Shared workload-identity capabilities** (e.g., a common Workload Identity Federation pattern for CI/CD systems reused across workloads): L1.
- **Cloud Identity itself as identity source is NOT L1**. Administrative ownership does not change the conceptual nature of an identity system. What may be L1 are the **capabilities built around** the identity source, not the source itself. See the dedicated Identity section below for the full four-concept discipline.

**Cloud KMS as security baseline (with careful classification)**:

- **Platform key ring** deployed centrally in a security/platform project, exposing CMEK integration for multiple consumer workloads → **L1** (satisfies all three conditions: contract via CMEK API, platform ownership, reusability).
- **Per-workload Key Rings** deployed inside a workload project, owned by the workload team → **L4** (workload-scoped materialisation).
- **This is the KMS-family pattern** confirmed across AWS/Azure/GCP: shared platform KMS is L1 baseline; per-workload KMS is L4. Same product, different layers by ownership + scope.
- **GCP-specific note**: Google's current CMEK guidance recommends **centralized key projects per environment**, separate from application projects. **Cloud KMS Autokey** materialises this pattern centrally, provisioning keys at recommended granularity on demand. GCP's native guidance therefore actively supports the L1 platform materialisation — model classification and CSP-native deployment guidance align here.

**Security Command Center (SCC)**:

- Aggregation of security findings across the organisation — L1 when Foundation-operated as centralised security posture. Specific detectors and rules configured within SCC are classified per binding under axiom 2 and principle 2: they belong to G when the binding materialises Foundation governance intent, and to L1 when the binding is a shared security operational capability within the posture baseline. Enforcement mode (preventive, detective, corrective) does not determine the plane.

**Cloud IAM as L1 (only where the qualification test applies)**:

- Foundation-owned IAM bindings at folder/project roots that publish a reusable platform-role contract consumable by multiple workload projects/domains (e.g., `roles/compute.networkAdmin` to network admins at the platform folder) → L1 baseline binding.
- Per-workload IAM bindings (e.g., service account to bucket in workload project) → L4.
- IAM allow does not have a fixed layer — it is classified per binding by scope + ownership + lifecycle.

---

## L2 — Network & Security Foundation in GCP

**Shared VPC as the L2 native primitive**:

Shared VPC is GCP's mechanism for cross-project network sharing:

- **Host project** contains one or more Shared VPC networks; owned by the network/platform team (Shared VPC Admin).
- **Service projects** attach to a host project and their resources use subnets from the host VPC.
- The service project remains a distinct billing and IAM boundary; only network is shared.
- **This is the L2 network fabric materialisation** — the host project owns the VPC, subnets, routes, firewall rules, private connectivity, DNS integrations.

**Portfolio materialisations (WIP) — two L2 landing zone patterns**:

- `gcp-lz-fortinet-multiproject` — FortiGate HA + Shared VPC + peering + static routes + single-region.
- `gcp-lz-ncc-bgp-appliance` — FortiGate HA + NCC (Network Connectivity Center) + BGP + multi-region-ready.

**These two are not options — they document an architectural evolution**. The first fit the operational and economic constraints of its original context. The second came from later requirements: multi-region reach, dynamic routing, reduced peering explosion. Each is a coherent L2 materialisation for its context; each has its own ADRs.

**Other L2 primitives in GCP**:

- **Cloud NAT** — egress control mechanism (controlled egress path, not by itself policy enforcement; policy enforcement is via firewall rules or perimeter appliances).
- **Cloud VPN + Cloud Interconnect** — hybrid connectivity.
- **VPC peering** — direct point-to-point VPC connectivity (topology decision vs Shared VPC or NCC).
- **Cloud Firewall rules** — network policy at VPC/subnet level.
- **NCC (Network Connectivity Center)** — hub-and-spoke connectivity orchestration framework supporting VPC, hybrid and cross-cloud spokes; a L2 topology primitive distinct from Shared VPC and direct VPC peering.
- **Private Service Connect (PSC)** — private connectivity capability (fabric level; consumer-specific PSC endpoints for known workloads are L3, see below).

**Security intent precedes network implementation** applied in GCP:

Both my LZ patterns start from the security intent (controlled egress, explicit east-west, inspection points where the threat model justifies) and then materialise the topology. The choice between peering and NCC is not "which is technically better" — it is the trade-off between simplicity of peering vs. scalability + dynamic routing of NCC, once the security intent is defined.

**Design invariants and reference posture** apply the same as in the model. In GCP specifically:

- Controlled egress via Cloud NAT centralised in the host VPC or through a perimeter appliance (FortiGate in my patterns).
- Explicit east-west policy through firewall rules and, when required, insertion of the perimeter appliance in the east-west path.
- Inspection point placement based on threat model: FortiGate as central inspection in both LZ patterns; Cloud Armor at ingress for L7 protection where applicable.

---

## L3 — Workload Connectivity & Security Enablement in GCP

**L3 responsibility applied to GCP**: preparing the consumer-specific connectivity, security and administrative contracts through which a specific workload consumes the GCP-materialised Foundation.

**L3 patterns in GCP**:

- **Service project attachment to Shared VPC** — when a workload team requests an environment, Foundation attaches a service project to the host VPC, assigns subnets, configures cross-project IAM for `roles/compute.networkUser`, and prepares the workload's connectivity context. This is L3 by responsibility — Foundation-owned, consumer-specific, connectivity contract nature.
- **PSC endpoints prepared for known consumers** — Private Service Connect endpoints to services (Google managed services, third-party via producer PSC, on-premises via Interconnect + PSC) provisioned by Foundation for a specific workload's data path.
- **Cloud DNS zone attachments for consumer VPCs** — when a workload needs specific DNS resolution (private zones, forwarding rules) as part of its enablement.
- **Egress path enforcement for the workload's VPC** — route configuration, tag-based routes, ensuring the workload's egress traverses the perimeter appliance or NAT gateway according to policy.

**Note on cross-layer orchestration vs classification**: a project vending / enablement workflow may automate steps that touch multiple layers in a single flow — for example, attaching the service project to Shared VPC (L3), granting the workload's service account access to a platform Pub/Sub topic (L4-scope authorization, not L3), and applying an org constraint during vending (G). **The automation itself does not determine the classification**. Each step belongs to its own layer by responsibility; the fact that a script runs them together is orchestration, not classification. This mirrors the "cross-layer orchestrator ≠ classification" note in `../layer-model.md`.

**GCP-specific supporting evidence for L3 as distinct responsibility**:

Google Cloud Foundation Fabric (CFF) organises its opinionated stages with `stage 3 = project-factory`, which materialises project vending, baseline attachments and consumer-specific configuration. **Stage numbering is not a mapping to this taxonomy** — CFF's stage 3 happens to correspond well to what this model calls L3 by responsibility, but it is supporting evidence, not proof. Other stage/layer numberings do not automatically map.

The Shared VPC host/service pattern provides GCP-specific evidence for the L2/L3 distinction:

- **L2**: host project + Shared VPC + routing + firewall + hybrid connectivity + perimeter appliance. General capability.
- **L3**: service project attached with specific subnets, IAM, DNS, egress path — prepared for a specific workload class.

Same network fabric, two distinct architectural responsibilities.

---

## L4 — Workload Platforms & Services in GCP

**Common L4 materialisations in GCP** (indicative, not exhaustive):

- **Compute Engine** — VM-based workloads.
- **Google Kubernetes Engine (GKE)** — managed Kubernetes. When operated as shared platform (a GKE fleet consumed by multiple workload teams), it is L4 platform-level; individual application deployments inside are also L4.
- **Cloud Run** — serverless containers.
- **Cloud Functions** — serverless functions.
- **Cloud SQL, Spanner, Firestore** — managed databases.
- **BigQuery** — data warehouse / analytics platform.
- **GCS** — workload data storage (distinct from platform-level KMS in L1).
- **Pub/Sub, Dataflow** — streaming and integration.
- **Service Mesh (Anthos Service Mesh, Istio on GKE)** — application-facing east-west governance inside a Kubernetes cluster.

**Ownership** varies by engagement:

- In large enterprises, L4 is typically owned by platform, systems or application teams distinct from the Foundation team.
- In smaller organisations or greenfield engagements, the Foundation Architect may design and operate L4. My own engagements have included both patterns.
- **The layer defines a responsibility, not a department**. Foundation Architects and Platform / Systems / Application Architects address different layers of the same global architecture.

**Portfolio note**: no L4-scope repositories yet in this portfolio. Materialisations may appear as the portfolio grows (e.g., a shared GKE platform repo, an Istio east-west security repo, a Workload Identity Federation showcase). These are legitimate L4 or L4-adjacent artefacts.

---

## G — Guardrails in GCP

### Cloud Governance and Guardrails in GCP

Google does **not** publish a Cloud Governance methodology directly comparable to AWS CAF's Governance perspective or Microsoft's CAF Govern methodology. Governance concerns are distributed across the six pillars of the Google Cloud Architecture Framework and treated through separately named disciplines rather than through a unified Cloud Governance discipline:

- **Cost concerns** are addressed by the Cost Optimization pillar and explicitly aligned with **cloud FinOps** as *"the operational discipline underpinning cost management"* ([Cost Optimization pillar](https://docs.cloud.google.com/architecture/framework/cost-optimization)). Google does not use "financial governance".
- **Operational concerns** are addressed by the Operational Excellence pillar and treated through **CloudOps** ([Operational Excellence pillar](https://docs.cloud.google.com/architecture/framework/operational-excellence)). Google does not use "operational governance".
- **Compliance, risk and privacy** are addressed by the Security pillar principle *Meet regulatory, compliance, and privacy needs*, which covers regulatory compliance, data residency, risk management, data sovereignty and audit logging ([Meet regulatory, compliance, and privacy needs](https://docs.cloud.google.com/architecture/framework/security/meet-regulatory-compliance-and-privacy-needs)). The Security pillar names this as a *"Cloud governance, risk, and compliance focus area"* — the closest Google comes to a top-level collocation with "Cloud governance".
- **Data governance** materialises as a specific product surface — Dataplex / Knowledge Catalog is positioned as *"a Gemini-powered data catalog that provides universal business context and governance for your entire data estate"* ([Knowledge Catalog / Dataplex](https://docs.cloud.google.com/dataplex/docs/introduction)) — rather than as a discipline chapter.

Google's governance-mechanism doctrine separates two purposes explicitly: *"IAM focuses on who can take actions (authorization); Organization Policy focuses on what resources can do (configuration restrictions). They serve complementary but distinct governance purposes"* ([IAM overview](https://docs.cloud.google.com/iam/docs/overview)).

The Enterprise Foundations Blueprint uses "governance" instrumentally, notably as a foundation property: *"A well-designed foundation enables consistent governance, security controls, scale, visibility, and access to shared services"* ([Enterprise Foundations Blueprint](https://docs.cloud.google.com/architecture/security-foundations)) — governance is one of five properties the foundation enables, not a Google-owned methodology.

**G in this view** names the **enforceable Guardrails** that bound the permitted state, action, configuration and behaviour space around L0–L4 responsibilities in GCP. Their principal materialisation family in GCP is hierarchy-attached policy-as-code and authorization constraint at organisation / folder / project scope: Organization Policy Service (managed + custom constraints), Foundation-owned IAM deny policies, and Principal Access Boundary policies when Foundation-owned. Other GCP mechanisms qualify as G under the same discipline whenever the responsibility-bearing binding is an enforceable Guardrail (for example VPC-SC access policy at organisation scope, when the binding bounds cross-perimeter API access Foundation has ruled out). The broader Cloud Governance discipline in Google's published corpus is thin on the organisational side (Compliance officers and risk managers appear only as audience of the Security pillar principle); the model preserves that asymmetry rather than inventing an organisational governance taxonomy for Google.

### G primitives in GCP

**Organization Policy Service** as the principal G materialisation in GCP:

- Applies to Organization, Folders, Projects, or specific resources via constraints.
- Inherits through the hierarchy by default; can be overridden at lower scopes.
- **Managed constraints** (Google-defined), **custom constraints** (customer-defined for specific resource properties), and legacy boolean/list constraints.
- Google explicitly separates Organization Policy ("what resources can do") from IAM ("who can take actions"). This supports the model's distinction between G (enforceable Guardrails) and cloud authorization (which is not G — see Identity section).

**IAM deny policies** — **no fixed layer**:

- Prevent principals from using certain permissions regardless of allow policies.
- Attach at Organization, Folder, or Project scope; inherit down.
- **Foundation-owned deny policies** at organisation or platform folder scope, enforcing organisational authorization boundaries → **G**.
- **Workload-owned deny bindings** at workload project scope, constraining workload principals → typically **L4** (workload authorization constraint).
- Classification by responsibility + ownership + lifecycle, per axiom 2. Restrictive effect alone does not make a binding G.

**Principal Access Boundary (PAB)** — **no fixed layer**:

- PAB restricts the set of resources a principal is eligible to access; Google evaluates it together with allow and deny policies. PAB does not grant access.
- PAB attaches to sets of principals, not to the resource hierarchy the way allow/deny do.
- **Foundation-owned PAB policies** enforcing enterprise-wide principal/resource boundaries (e.g., preventing corporate identities from accessing resources outside the organisation) → **G**.
- **Workload-owned PAB policies** constraining workload principals within the workload's own authorization envelope → **L4** (workload authorization constraint).
- **The enforcement effect does not determine the architectural plane; the responsibility does**. IAM allow, IAM deny and PAB form the cloud authorization family; their layer follows the binding, not the primitive. This is the same discipline the Azure view captures for RBAC deny assignments and the AWS view captures for IAM permission boundaries.

**VPC Service Controls — worked classification**:

VPC-SC illustrates the per-binding rule on a single product family. The VPC-SC **access policy** attached at organisation scope by Foundation, bounding which cross-perimeter API access paths Foundation has ruled out across the estate, materialises a G binding with L0 attachment. A VPC-SC **service perimeter** is a resource-protection capability around an explicitly specified set of Google-managed service resources ([VPC-SC overview](https://docs.cloud.google.com/vpc-service-controls/docs/overview)); its classification follows the binding — a Foundation-owned perimeter protecting L1 shared services from cross-perimeter API access materialises an L1 security capability, and a workload-scoped perimeter around workload resources materialises the corresponding L4 binding. Ingress and egress rules configure a given perimeter and share its classification. Same mechanism family, different classification per binding.

**Portfolio materialisation (WIP)**: `gcp-lz-guardrails` — cross-cutting policy-as-code for GCP. Materialises the G plane at the organisation and folder scopes with foundational + evolving guardrails.

**Foundational vs Evolving guardrails in GCP**:

- **Foundational** (day 1 alongside L0): allowed regions, disable service account key creation, require CMEK on specific services, mandatory logging exports, resource location restrictions.
- **Evolving** (with system maturation): tag policies for specific workload classes, deny rules discovered during hardening reviews, custom constraints for workload-specific compliance.

**Cross-layer orchestrator**: Google Cloud Foundation Fabric (CFF) materialises L0 setup + G foundational controls + partial L1 baselines in a single Terraform-based flow. This is orchestration across layers, not layer fusion — the layers remain distinct architectural responsibilities.

**Hierarchy shared mechanism note**: in GCP, IAM allow policies, IAM deny policies and Organization Policy use hierarchy scopes as policy attachment or inheritance mechanisms. PAB differs because it constrains sets of principals rather than attaching to the resource hierarchy in the same way. These differences do not collapse the model's responsibilities: classification follows responsibility and lifecycle, not the mechanism through which a control is enforced.

---

## Landing Zone in GCP

**GCP terminology note**: Google Cloud's documentation explicitly equates **"landing zone" with "cloud foundation"**. From the [GCP Landing Zones documentation](https://cloud.google.com/architecture/landing-zones): *"A landing zone, also called a cloud foundation, is a modular and scalable configuration that enables organizations to adopt Google Cloud for their business needs."*

Google does not subdivide Landing Zone as Microsoft does (Platform LZ vs Application LZ). The GCP usage is monolithic: a Landing Zone is the whole governed multi-project environment.

**How this model treats Landing Zone in GCP**:

Consistent with the model's cross-cloud-neutral position, this view treats **Landing Zone as composition principle** — a composition of responsibilities from L0, L1, L2, L3 and G that establishes a governed environment capable of receiving L4 workloads. The GCP-specific terminology divergence (LZ = cloud foundation in Google's usage) is documented here but does not change the model's classification.

**Portfolio Landing Zone materialisations (WIP)** (compositions in the model's sense):

- `gcp-lz-fortinet-multiproject` — materialises the case-specific L2 (Shared VPC + FortiGate + peering fabric) + L3 (service project attachments) architecture, participating in a Landing Zone composition that also integrates the applicable L0 (host and service project layout), L1 baselines and G controls, prepared to receive L4 workloads.
- `gcp-lz-ncc-bgp-appliance` — same repo-scope principle with a different L2 topology (NCC + BGP).

Each L2/L3 landing zone repo materialises the L2/L3 slice of a Landing Zone composition — the coherent whole (L0 + L1 + L2 + L3 + G, receiving L4) is what the model calls a Landing Zone, not any single repo.

---

## Identity in GCP — four-concept discipline applied

Google's own documentation supports the four-concept separation. In GCP terms:

### 1. Identity source

GCP identity sources fall into distinct patterns:

**Google-managed workforce identities**:
- **Cloud Identity** — Google's identity directory.
- **Google Workspace** — superset of Cloud Identity including productivity apps.
- Federation with an external IdP is supported, but the corresponding accounts still exist in Cloud Identity / Workspace.

**Externally managed workforce identities**:
- **Workforce Identity Federation** — the external IdP (Entra ID, Okta, PingIdentity, etc.) remains the identity source; no corresponding Cloud Identity account is required. Google documents this as syncless federation into Google Cloud IAM.

**Classification**: **identity source is external dependency of the model, not L1**. Foundation may administer Cloud Identity operationally, but administrative ownership does not change the conceptual nature of the identity system. What can be L1 are the **reusable capabilities built around the identity source** (Workforce Identity Federation baseline, common groups management, reusable federation patterns, shared workload-identity capabilities) — see the "Shared identity capabilities" bullet in L1 above.

### 2. Cloud authorization

- **IAM allow policies** (role bindings): grant permissions to principals at specific scopes; inherit through the hierarchy.
- **IAM deny policies**: prevent permissions regardless of allow bindings; attach at hierarchy scopes.
- **Principal Access Boundary (PAB)**: constrain the set of resources a principal is eligible to access; evaluated together with allow and deny.
- Cloud authorization in GCP includes both grant and restriction semantics. Allow, deny and PAB are all cloud authorization primitives; their layer placement depends on the binding's scope, ownership and lifecycle:
  - Foundation-owned allow binding at hierarchy root that publishes a reusable platform administrative contract (e.g., network admins group → `roles/compute.networkAdmin` on the platform folder) → L1.
  - Foundation-owned deny / PAB enforcing organisational authorization boundaries → G (see G section above).
  - Workload-owned allow / deny / PAB on workload resources → L4.
- Google explicitly documents: *"IAM focuses on who can take actions; Organization Policy focuses on what resources can do. They serve complementary but distinct governance purposes."* This supports treating cloud authorization (the IAM family) as distinct from governance (Organization Policy). **Restrictive effect within cloud authorization does not automatically make a binding G** — classification is by responsibility + ownership + lifecycle per axiom 2.

### 3. Workload identity

- **Service accounts** — GCP's classic workload identity primitive.
- **Managed Workload Identities** — strongly attested identities bound to Compute Engine and GKE workloads; do not require workload-managed credentials.
- **Workload Identity Federation** — non-service-account-key authentication for external workloads (Kubernetes on other clouds, GitHub Actions, etc.) to GCP.
- **Workload Identity Federation for GKE** — workload identity mechanism for Kubernetes workloads. Kubernetes principals can receive IAM authorization directly where supported, or use impersonation of an IAM service account.
- **Agent identities** — emerging Google-managed identity primitive tied to agentic workload lifecycle; also L4 by default when workload-scoped.
- **Classification**: typically **L4** (workload-scoped identity). Foundation may provide shared patterns (as L1 platform capability) but the specific workload identity binding is L4.

### 4. Governance constraints

- **Organization Policy** — hierarchical constraints on resource configurations (see G section above). Purpose is governance of the environment.
- **Foundation-owned IAM deny and PAB policies** enforcing organisational authorization boundaries materialise governance intent through cloud authorization primitives — see concept 2 (Cloud authorization) and the G section for classification. Workload-owned deny / PAB bindings are cloud authorization at L4, not G.

**Warning against the "IAM = L1" collapse**: the fact that all four concepts attach at the same hierarchy scopes in GCP does not collapse them into a single layer. This is exactly the "hierarchy shared mechanism ≠ collapsing layers" note from `../layer-model.md`. Each of the four concepts is classified by responsibility, per axiom 2. GCP's design (dual-purpose hierarchy, explicit IAM vs Org Policy separation) supports this discipline.

---

## Portfolio implementations — GCP materialisation index

Repositories where the model is materialised in GCP:

| Repo | Layer | Status |
|---|---|---|
| `gcp-org-hierarchy` | L0 (+ G bootstrap) | WIP |
| `gcp-dns-baseline` | L1 (DNS baseline) | WIP |
| `gcp-observability-baseline` | L1 (observability baseline) | WIP |
| `gcp-lz-fortinet-multiproject` | L2 + L3 (Landing Zone composition slice) | WIP |
| `gcp-lz-ncc-bgp-appliance` | L2 + L3 (Landing Zone composition slice) | WIP |
| `gcp-lz-guardrails` | G (cross-cutting) | WIP |
| `terraform-gcp-modules` | Shared modules (cross-layer) | WIP |

---

## Where to go next

- `../layer-model.md` — the model this view validates and interprets against GCP.
- `../composition.md` — how layers compose, including the four-concept identity discipline in more depth.
- `../implementations.md` — cross-CSP implementation index across the portfolio.
- Sibling views: `azure-view.md`, `aws-view.md` (validation and interpretation for Azure and AWS respectively).

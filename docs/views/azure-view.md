# Azure View — Cloud Foundation Model validation and interpretation in Microsoft Azure

## About this view

This document is one of three Cloud Service Provider views (AWS, Azure, GCP) that stress-test the model defined in `../layer-model.md` against a specific CSP and interpret how each responsibility must be understood given that CSP's native primitives. Its purpose is to explain **how the model survives Microsoft Azure and how it must be read there** — including the divergences where Azure native semantics do not match a naive product-to-product mapping. Concrete materialisation in code lives in the evidence portfolio referenced from `../implementations.md`.

**Reader assumption**: this view assumes you have read `../layer-model.md`. It uses L0-L4 + G + Landing Zone as established vocabulary.

**Scope of this view**: informed by Microsoft's Cloud Adoption Framework, Azure Well-Architected Framework, Azure Landing Zone reference architecture (Enterprise-Scale) and Zero Trust guidance as primary evidence. Preserves Azure-native semantics rather than smoothing them into cross-CSP equivalence. Assumes basic familiarity with Entra ID, Management Groups, subscriptions, Azure Policy, vNets, Private Endpoints, Azure Firewall, Key Vault.

**Voice discipline** used throughout:

- **I / My** for architectural criterion, experience and stated postures.
- **The model / Ln / G / Landing Zone** for the model's own definitions.
- **Azure-native terms** (Entra ID, Management Groups, Azure Policy, etc.) as verifiable facts from Microsoft's documentation.
- Never "I believe Azure does X" — facts about Azure are verifiable or not made.

**Azure-specific vocabulary discipline**: Microsoft's CAF terminology (Platform Landing Zone, Application Landing Zone) is close in spirit to distinctions this model makes but uses different granularity. The model keeps its own L0–L4 + G taxonomy; CAF terms are cited as verifiable Microsoft-native usage where they clarify materialisation.

---

## Estate Management Plane and Workload Plane in Azure

The model partitions responsibilities at estate scale (Scale A): L0 is the Estate Management Plane; L1–L4 are the Workload Plane. Microsoft's CAF provides a native Platform/Application separation strongly compatible with this estate/workload distinction, and states the distinction in Microsoft's own words.

**L0 as Estate Management Plane — Microsoft evidence.** The CAF Azure landing zone reference splits the estate explicitly: *"An Azure landing zone consists of two components: Platform landing zone: The centralized foundation that establishes governance, security, and shared resources for all your Azure workloads. Application (workload) landing zones: The environments where workload teams deploy and operate workload resources within the guardrails of the platform landing zone"* ([What is an Azure landing zone?](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/)). Microsoft anchors the administrative structure directly: *"The management group hierarchy provides the governance structure for the Azure environment. It organizes all of your Azure subscriptions and applies governance standards to those subscriptions. The hierarchy separates platform resources and workload resources"* (same source). This provides strong Microsoft-native support for the model's estate/workload partition. The Entra tenant + Management Groups + subscriptions + subscription-vending mechanism together constitute L0.

**L1–L4 as Workload Plane — Microsoft evidence.** Application landing zones host workload resources; CAF describes them as *"the environments where workload teams deploy and operate workload resources"*. Shared platform capabilities (central Log Analytics workspace, Sentinel, central connectivity, Defender for Cloud posture, Private DNS Resolver) live in dedicated Platform subscriptions (Management, Security, Connectivity, Identity per the reference architecture) and are consumed by Application landing zones. L4 workload platforms (AKS, App Service, SQL Database, Cosmos DB, Functions, etc.) run inside Application landing zone subscriptions.

**Subscription dual role.** CAF is explicit: *"Subscriptions serve as boundaries for scale, quota, cost, governance, security, and identity controls for Azure resources that are contained within them"* ([Subscription considerations and recommendations](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/design-area/resource-org-subscriptions)) and *"Subscriptions provide a management boundary for governance and isolation that clearly separates concerns"* (same source). Microsoft names both roles in the same sentence pair: the subscription is a boundary (Scale A administrative unit) **and** the container for resources (workload materialisation). CAF's *subscription vending* operationalises the handoff between the two roles — the Platform team creates and configures the subscription; the Application team deploys the workload. Per-binding classification (see `../composition.md`) handles the dual role.

**Scale B in Azure is a service-level concept, not the Estate Management Plane.** Microsoft's Azure Resource Manager documentation states: *"Azure operations can be divided into two categories - control plane and data plane... You use the control plane to manage resources in your subscription. You use the data plane to use capabilities exposed by your instance of a resource type"* ([Control plane and data plane operations](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/control-plane-and-data-plane)). ARM is the shared control plane through which all Azure resource operations flow: *"Azure Resource Manager handles all control plane requests"* (same source). This is service-level control-plane vocabulary (Scale B). ARM being the control plane for Azure resource operations does not push every ARM-managed resource into L0; a service classified in L1/L2/L3/L4 remains at that layer regardless of whether its create/update APIs are routed through ARM. Estate-scale classification is governed by the responsibility-bearing binding, not by whether the API touches the ARM endpoint.

**Where the split becomes nuanced in Azure.** Microsoft's CAF is flatter than L0–L4 (Platform vs Application, essentially two layers); L1/L2/L3 are the author's finer decomposition inside CAF's Platform LZ concept — Microsoft neither endorses nor contradicts the finer split. The Entra tenant is both the identity source (external prerequisite of L0) and the parent of the Tenant Root Group (structurally L0); the four-concept identity discipline in `../composition.md` handles the distinction. Azure Lighthouse and Azure Arc extend the estate cross-tenant and beyond Azure-native resources respectively; both operate through Estate Management Plane mechanisms (delegated RBAC/Policy) rather than breaking the partition.

---

## Microsoft Azure resource hierarchy in this view

Azure's native hierarchy is anchored in a Microsoft Entra tenant and organised through Management Groups:

```
Microsoft Entra tenant
              │
              ▼
        Tenant Root Group (Management Group)
              │
     ┌────────┼────────┐
    MG      MG       MG ...
     │       │        │
    MG   Subscription  Subscription ...
     │
    Subscription ...
     │
   Resource Groups
     │
   Resources
```

Key properties that shape how the layers materialise in Azure:

- **Microsoft Entra tenant is the trust anchor**. All subscriptions in a Management Group must trust the same Entra tenant.
- **Tenant Root Group ID = Entra tenant ID**. This is an explicit anchor coupling — the hierarchy is anchored to an existing identity tenant.
- **Management Groups (MGs) are hierarchical** (up to six levels of depth). Single hierarchy per tenant.
- **Azure RBAC is per-scope** (Management Group, subscription, resource group, resource). RBAC **role assignments** grant permissions. Azure RBAC also supports **deny assignments** (system-managed, produced by mechanisms like Deployment Stacks), but these are not a general-purpose Foundation governance mechanism. Governance intent in this model is primarily materialised through Azure Policy.
- **Azure Policy attaches at scope** (MG, subscription, resource group, resource) with inheritance downward. It restricts, audits, remediates or modifies — richer effect set than pure deny mechanisms in other CSPs.
- **Subscriptions are the fundamental billing and permission boundary** in Microsoft's terminology; in this model they serve as the primary administrative unit used to materialise workload/environment boundaries.

I refer to these properties throughout this view.

---

## L0 — Organisation & Administrative Foundation in Azure

**Azure materialisation**:

- **Microsoft Entra tenant** — the identity trust anchor. Not owned by L0, but L0 anchors to it. The Tenant Root Group ID equals the Entra tenant ID — an explicit anchor coupling.
- **Management Groups** — hierarchical grouping containers. The Tenant Root Group is the top of the hierarchy; nested MGs enable delegation and inheritance boundaries. Foundation team decides MG structure.
- **Subscriptions** — Azure's primary billing/administrative unit; every Azure resource lives inside a subscription. **The subscription vending mechanism** (via subscription vending automation, EA/MCA/CSP procurement) is a L0 responsibility (the capacity to vend). A specific vending event that prepares a workload environment with connectivity, policies and RBAC is a cross-layer orchestration touching L0 (vending), L3 (connectivity preparation), G (policies) and cloud authorization (RBAC) — each classified independently per axiom 2.
- **Resource Groups** — logical grouping inside a subscription. Not L0-level; they are subscription-scope organising primitives typically owned by the workload team.

**L0 in Azure comprises exactly**: the Management Group hierarchy, the trust coupling to the Entra tenant, and the subscription vending mechanism. Entra ID as identity source, Azure RBAC bindings on the hierarchy as cloud authorization, and Azure Policy assignments as enforceable Guardrails are separate responsibilities that attach to the L0 hierarchy but are classified per binding by their own responsibility, ownership and lifecycle.

**Portfolio materialisation**: `azure-org-hierarchy` implements L0 in Azure with the Management Group hierarchy + subscription vending + baseline policies. Status: WIP (in progress).

**Azure-specific note**: unlike GCP where the Organization resource is provisioned according to the Cloud Identity lifecycle, Azure's Tenant Root Group is created automatically the first time someone uses Management Groups in the tenant. The tenant itself exists prior to any Azure subscription being created.

---

## L1 — Shared Security & Operational Baselines in Azure

Applying the L1 classification discipline (functional-domain check per the L1 categories in `../layer-model.md`, followed by the three-condition qualification test) to Azure capabilities:

**Azure Private DNS Resolver as L1 baseline**:

- Private DNS zones consumed by workload vNets via zone links.
- Inbound/outbound endpoints for hybrid resolution (on-premises ↔ Azure DNS).
- **Boundary case as in AWS Route 53 Resolver and GCP Cloud DNS forwarding**: the DNS service capability is L1; the resolver endpoints materialise a network-fabric integration responsibility (hybrid connectivity + resolver-plane attachment) — typically owned by the network team with Foundation cadence — and are classified per axiom 2 and the operational test as L2, with an L1 dependency on the DNS capability. Their physical location inside vNets is not itself the discriminator.

**Log Analytics workspace as L1 baseline**:

- Central log ingestion for the platform, typically in a dedicated Management subscription.
- Consumed by other subscriptions sending diagnostic logs, activity logs and metrics.
- **L1 by the three-condition test**: contract (log ingestion API + Kusto Query Language over stored data), platform-scope ownership (platform team owns the workspace), reusability (any subscription can be a source).

**Microsoft Sentinel as L1 baseline**:

- SIEM/SOAR built on top of Log Analytics workspace.
- L1 when operated as central security posture aggregation for the organisation.

**Shared identity capabilities as L1 (with the discipline of the four-concept model)**:

- **Foundation-published federation patterns** — documented and reusable federation setups (e.g., a common Workload Identity Federation pattern published as a service consumed by multiple CI/CD systems and cross-cloud workloads): L1 when they satisfy the three-condition qualification test. **Administering Entra ID to federate with an external IdP is administration of the identity source, not a L1 capability**; the L1 capability is the reusable pattern published on top.
- **Reusable group and PIM (Privileged Identity Management) patterns** built around Entra ID and consumed by multiple workload teams: L1 as shared capability.
- **Microsoft Entra ID itself as identity source is NOT L1**. Administrative ownership does not change the conceptual nature of an identity system. What may be L1 are the **capabilities built around** the identity source (patterns, integrations, published services), not the source itself. See the dedicated Identity section below for the full four-concept discipline.

**Azure Key Vault as security baseline (with careful classification)**:

- **Platform Key Vault** deployed centrally in a security/platform subscription, exposing CMK integration for multiple consumer workloads → **L1** (satisfies all three conditions when it exists as such).
- **Per-workload Key Vault** deployed inside a workload subscription, owned by the workload team → **L4** (workload-scoped materialisation).
- **This is the KMS-family pattern** confirmed across AWS/Azure/GCP: shared platform KMS is L1 baseline; per-workload KMS is L4. Same product, different layers by ownership + scope.
- **Azure-specific divergence**: Microsoft's current guidance strongly favours **isolation per application, per region, per environment** for Key Vault — not centralisation. This does not invalidate the model's classification (a shared platform vault is still L1 by binding), but it means the L1 materialisation is less common in Azure than the L4 per-workload pattern. **A valid model classification does not imply that the CSP recommends that materialisation** — model classification and CSP-native deployment guidance are separate questions.

**Microsoft Defender for Cloud (posture management)**:

- Cross-subscription security posture aggregation and recommendations — L1 when Foundation-operated as centralised posture management. Specific initiatives and controls configured within Defender for Cloud are classified per binding under axiom 2 and principle 2: they belong to G when the binding materialises Foundation governance intent, and to L1 when the binding is a shared security operational capability within the posture baseline. Enforcement mode (preventive, detective, corrective) does not determine the plane.

---

## L2 — Network & Security Foundation in Azure

**Azure hub-spoke via vNet peering as one of the L2 patterns**:

- **Hub vNet** in a network subscription contains the perimeter (Azure Firewall, third-party NVA, or FortiGate) and shared connectivity gateways (VPN Gateway, ExpressRoute Gateway).
- **Spoke vNets** in workload subscriptions peer with the hub for controlled connectivity.
- **Cross-subscription peering** is the mechanism — Azure has no native "Shared VNet" analogous to GCP Shared VPC. vNet peering + cross-subscription IAM is the closest architectural equivalent, with distinct native semantics.

**Azure Virtual WAN (vWAN) as an alternative L2 pattern**:

- Managed hub-and-spoke fabric spanning regions with Microsoft-managed backbone.
- Secure Virtual Hub supports Azure Firewall integration for centralised policy and inspection.
- Alternative L2 topology decision — vWAN scales better for multi-region + hybrid; classic hub-spoke via peering is simpler for single-region or small footprint.

**Azure Virtual Network Manager (recent)**:

- Enables cross-subscription network policy and topology management (connectivity, security admin rules).
- VNM is a delivery mechanism that orchestrates network policy across subscriptions; it is not itself a layer classification. Each binding it delivers is classified independently per the operational test in `../composition.md` (cross-layer orchestration is delivery behaviour, never classification).

**Other L2 primitives in Azure**:

- **Azure Firewall** — cloud-native L7 firewall (Basic, Standard, Premium SKUs). Deployed in hub vNet or Secure Virtual Hub.
- **Azure Firewall Manager** — central management of Azure Firewalls and third-party NVAs across subscriptions and Virtual WAN hubs. Delivery mechanism, not a layer classification; each binding it delivers is classified independently per the operational test in `../composition.md`.
- **Azure DDoS Protection** — platform-managed network protection capability at fabric level; specific service layers and packaging options evolve independently of the model classification.
- **Azure Private Link fabric** — private connectivity capability (fabric level; consumer-specific Private Endpoints are L3).
- **ExpressRoute / Site-to-Site VPN** — hybrid connectivity.
- **NAT Gateway** — Azure's controlled egress path mechanism (like AWS NAT Gateway and GCP Cloud NAT — controlled path, not policy enforcement by itself).

**Portfolio materialisation (WIP)**: landing zone repositories for Azure (`azure-lz-hub-spoke-fortigate`, `azure-lz-vwan-fortigate`, `azure-lz-vwan-azfw`). When materialised, they will follow the same architectural evolution pattern as the two GCP LZ patterns — coherent L2 compositions for different contexts, not "options to choose from" but decisions with distinct trade-offs.

**Security intent precedes network implementation** applied in Azure:

The choice between peering-based hub-spoke, vWAN with Azure Firewall, or vWAN with FortiGate NVA is not "which is technically better" — it is the trade-off between simplicity of managed backbone (vWAN) vs. control of custom fabric (peering + NVA of choice), with security intent driving the decision on where inspection points must exist and how east-west policy must be enforced.

**Design invariants and reference posture** apply as in the model. In Azure specifically:

- Controlled egress via NAT Gateway or centralised Azure Firewall / NVA in the hub.
- Explicit east-west policy through NSGs, Application Security Groups, and firewall rules (Azure Firewall or NVA).
- Inspection point placement based on threat model.

---

## L3 — Workload Connectivity & Security Enablement in Azure

**L3 responsibility applied to Azure**: preparing the consumer-specific connectivity, security and administrative contracts through which a specific workload consumes the Azure-materialised Foundation.

**L3 patterns in Azure**:

- **Consumer-specific vNet attachment and connectivity preparation** — when a workload team requests an environment, the underlying subscription is vended (L0 mechanism), and Foundation performs L3 preparation: peering the workload's vNet to the hub, assigning address space, configuring egress paths, preparing DNS zone links. The subscription vending itself is L0 capability; the connectivity+security enablement layered on top is L3 responsibility.
- **Private Endpoints prepared for known consumers** — Foundation deploys Private Endpoints to PaaS services (Storage, Key Vault, SQL, etc.) for a specific workload's data path.
- **Application Gateway or Azure Front Door exposure scaffolding** — regional or global application-delivery primitives respectively, when Foundation prepares them for a known consumer, waiting for the workload team to configure listeners and routing.
- **Egress path enforcement for the workload's vNet** — UDRs (User Defined Routes) forcing traffic through the perimeter, policy assignments enforcing egress patterns.
- **Central Azure Firewall rules for a specific workload class** — added by Foundation when a class of workloads requires known destinations to be allowed.

**Microsoft CAF Application Landing Zone — where L3 responsibility fits inside a broader composition**:

Microsoft's Cloud Adoption Framework describes an Application Landing Zone as the environment (potentially spanning multiple subscriptions, typically **one Application LZ per workload environment** — dev, test, production) prepared to host and operate a workload. It contains subscription placement, inherited policies, RBAC, connectivity attachments, and eventually workload resources. This is a **composition** that includes L0 (subscription placement), G (inherited policies), L3 (connectivity preparation, egress paths, endpoints), cloud authorization (workload-scope RBAC classified per scope), and L4 (the workloads themselves once deployed). **L3 responsibility is one component of this composition**, not the whole packaging. Microsoft does not use "L3" as vocabulary; the model classifies each responsibility inside the Application LZ independently. Application LZ is consistent with the Landing Zone = composition principle documented in the Landing Zone section below.

**Note on cross-layer orchestration vs classification**: subscription vending workflows may automate steps that touch multiple layers in a single flow — attaching the vNet to the hub (L3), granting the workload admin group access to a subscription (L4-scope authorization, not L3), applying Azure Policy assignments (G). **The automation itself does not determine the classification**. Each step belongs to its own layer by responsibility.

---

## L4 — Workload Platforms & Services in Azure

**Common L4 materialisations in Azure** (indicative, not exhaustive):

- **Azure Virtual Machines** — VM-based workloads.
- **Azure Kubernetes Service (AKS)** — managed Kubernetes. Shared platform (multi-tenant AKS operated by a platform team) or per-workload (per-cluster owned by workload team) — both are L4, ownership boundary shifts within the layer.
- **Azure Functions, Azure Container Apps, App Service** — serverless / PaaS runtimes.
- **Azure SQL Database, Cosmos DB, PostgreSQL Flexible Server** — managed databases.
- **Azure Synapse, Fabric, Databricks** — data platforms.
- **Azure Storage** — workload data storage.
- **Service Bus, Event Hubs, Event Grid** — messaging and integration.
- **SAP on Azure** — enterprise application platform running on Azure infrastructure.

**Ownership** varies by engagement:

- In large enterprises, L4 is typically owned by systems / platform / data / application teams distinct from the Foundation team.
- In smaller organisations or greenfield engagements, the Foundation Architect may design and operate L4.
- **The layer defines a responsibility, not a department**.

**Portfolio note**: no L4-scope repositories yet in this portfolio for Azure. Future materialisations may include shared AKS platform, Azure Functions patterns, or SAP on Azure reference implementations.

---

## G — Guardrails in Azure

### Cloud Governance and Guardrails in Azure

Microsoft frames Cloud Governance as a **continuous process**, not as a business-vs-technical partition. The CAF Govern methodology defines it as *"how an organization controls its use of cloud services by establishing guardrails. These guardrails are a set of policies, procedures, and tools that define acceptable and unacceptable cloud activities... In practice, cloud governance covers key domains, such as security, regulatory compliance, operations, cost management, data management, resource provisioning, and even emerging areas like AI"* — and, decisively, as *"not a one-time project, but a continuous process"* ([Build a cloud governance team](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/govern/build-cloud-governance-team)).

The process is a five-step lifecycle:

1. **Build a cloud governance team** — organisational: executive sponsorship, RACI matrix, dedicated team topology.
2. **Assess cloud risks** — *"identify and evaluate all significant risks associated with your organization's use of the cloud"* ([Assess cloud risks](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/govern/assess-cloud-risks)).
3. **Document cloud governance policies** — organisational: policy authoring conventions, *"Use definitive language, such as 'must', 'should', 'must not', and 'shouldn't'"*.
4. **Enforce cloud governance policies** — technical: *"Azure's primary governance tool is Azure Policy. Supplement Azure Policy with Microsoft Defender for Cloud (security), Microsoft Purview (data), Microsoft Entra ID Governance (identity), Azure Monitor (operations), management groups (resource management), infrastructure as code (IaC) (resource management), and configurations within each Azure service"* ([Enforce cloud governance policies](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/govern/enforce-cloud-governance-policies)).
5. **Monitor cloud compliance** — crosses both spaces: technical dashboards + internal / external audits with legal consultation.

Step 1 is one-off; Steps 2–5 form a continuous cycle. The Landing Zone governance design area redirects methodology questions upward: *"For information about governance processes and tools, see Govern in the Cloud Adoption Framework for Azure"* — the platform landing zone *hosts and implements* the enforcement surface without being Cloud Governance itself.

**G in this view** names the **enforceable Guardrails** that bound the permitted state, action, configuration and behaviour space around L0–L4 responsibilities in Azure. Their principal materialisation family aligns with Step 4's technical enforcement surface: Azure Policy assignments (a family of effects — deny, deployIfNotExists, modify, audit), Defender for Cloud initiatives, Foundation-owned RBAC restrictions, and Conditional Access when scoped as enterprise-wide access enforcement — in each case when the responsibility-bearing binding is an enforceable Guardrail bounding a state Foundation has ruled out, not by the presence of the product itself. Among Azure Policy effects, only those that technically bound permitted states materialise G; audit-only assignments that surface findings without bounding state are L1 observability within the shared security/observability baseline. **The broader Cloud Governance discipline in Azure includes the four steps that surround enforcement** — dedicated cloud governance team, executive sponsorship, RACI, risk register, policy authoring, training, internal and external audits — and those remain outside G. Azure supports the model's broader-Governance vs G separation with a process-first framing that is distinct from AWS's structural business-vs-technical partition; both framings coexist in this book and neither is reinterpreted through the other.

### G primitives in Azure

**Azure Policy** as the principal G materialisation in Azure:

- Applies to Management Groups, subscriptions, resource groups, or specific resources.
- Inherits downward through the hierarchy.
- **Effects richer than pure deny mechanisms**: deny (block non-compliant action), audit (log without blocking), auditIfNotExists (log missing related configuration), deployIfNotExists (deploy required related resources for matching resources during evaluation; existing non-compliant resources are addressed through remediation tasks), modify (mutate resource properties during create/update).
- Initiatives (policy sets) group multiple policies for coherent compliance domains (regulatory frameworks, security baselines).
- **Azure Policy is more expressive than AWS SCPs** (which operate as organization-level permission ceilings and do not grant permissions) or GCP Organization Policy (constraints without auto-remediation). Same G responsibility, richer materialisation.

**Azure RBAC — authorization primitive family, classified per binding**:

- RBAC is cloud authorization (its family includes both grant semantics via role assignments and restrict semantics via system-managed deny assignments); Azure Policy is the principal materialisation family for enforceable Guardrails in Azure. Both are distinct architectural responsibilities. Restrictive effect alone does not make a mechanism G.
- RBAC placement follows the same discipline as IAM allow in GCP: no fixed layer, classified by scope + ownership + lifecycle.
- Note: Azure RBAC deny assignments exist as a system-managed mechanism (not user-created today). They are part of RBAC's cloud authorization family, not a separate governance plane; user-facing governance intent in Azure is materialised primarily through Azure Policy.
- **Enforcement effect ≠ architectural plane**: some mechanisms grant, some restrict, some audit, some remediate. Classification is by responsibility, not by whether the mechanism allows or blocks. Governance intent may be materialised through dedicated governance primitives (Azure Policy) or, where appropriate, through cloud-authorization primitives.

**Microsoft Defender for Cloud initiatives**:

- Defender initiatives are collections of Azure Policy assignments; classification is per binding. Assignments that use enforcing effects (deny, deployIfNotExists, modify) to bound permitted states materialise G. Recommendations and posture assessments that surface findings without bounding state are L1 observability within the shared security/observability baseline.
- Regulatory compliance packs (ISO 27001, NIST, PCI-DSS, etc.) map to Defender for Cloud + Azure Policy initiatives; individual assignments inside a pack classify per binding.

**Blueprints (legacy) and current alternatives**:

- Azure Blueprints has been deprecated / superseded by Landing Zone Accelerator + Deployment Environments. When encountered in existing environments, treat as G orchestrator (analogous to Azure Landing Zone Accelerator).

**Portfolio materialisation (WIP)**: `azure-lz-guardrails`. Materialises G plane for Azure with foundational + evolving guardrails.

**Foundational vs Evolving guardrails in Azure**:

- **Foundational** (day 1): allowed regions, mandatory diagnostic settings deployment, resource type restrictions, tag enforcement, encryption mandates via Azure Policy.
- **Evolving**: new initiatives for new workload classes, Defender for Cloud recommendations turned into deny rules, custom policies for organisation-specific compliance.

**Cross-layer orchestrator**: **Azure Landing Zone Accelerator (Enterprise-Scale)** materialises L0 setup (MG hierarchy + subscriptions) + G foundational (baseline policies + Defender initiatives) + partial L1 baselines (Log Analytics workspace, hybrid connectivity) in a single automated flow. This is orchestration across layers, not layer fusion.

**Hierarchy shared mechanism note**: in Azure, Azure RBAC and Azure Policy assignments both attach at Management Group / subscription / resource group scopes. This does not collapse layers — the same hierarchy is used by different responsibilities. Per axiom 2, each responsibility is classified independently. RBAC is a cloud authorization primitive family (no fixed layer); Azure Policy is the principal G materialisation family, and each assignment classifies per binding.

---

## Landing Zone in Azure

**Microsoft terminology note**: Microsoft's Cloud Adoption Framework distinguishes explicitly:

- **Azure Landing Zone** — the whole "proven and flexible architecture for governing, securing, and scaling a multi-subscription Azure environment".
- **Platform Landing Zone** — the centralised foundation (governance, security, shared resources).
- **Application Landing Zone** — the environment where workload teams deploy and operate workload resources.

Microsoft's internal subdivision (Platform vs Application) is closer in spirit to distinctions this model makes, **but the vocabulary is Microsoft-specific**.

**How this model treats Landing Zone in Azure**:

Consistent with the model's cross-cloud-neutral position, this view treats **Landing Zone as composition principle** — a composition of responsibilities from L0, L1, L2, L3 and G that establishes a governed environment capable of receiving L4 workloads. The Azure-specific terminology (Platform LZ vs Application LZ) is documented here as native usage but **is not imported into the model**.

Rough correspondence for the reader familiar with Microsoft CAF:

- Microsoft's **Platform Landing Zone** ≈ this model's Cloud Foundation (L0 + L1 + L2 + L3 + G) as delivery unit.
- Microsoft's **Application Landing Zone** ≈ this model's workload-oriented Landing Zone composition: primarily L3 preparation + inherited G + workload-scope authorization + eventual L4 resources, with L0 involved through subscription placement/vending.

These are conceptual approximations for orientation, not equivalences. Microsoft's Platform LZ includes patterns and prescriptions (specific MG structure, specific naming, specific policy baselines) that this model does not prescribe. An Azure workload may have several Application Landing Zones (one per environment: dev, test, production) rather than a single monolithic one — the workload-to-LZ relation is one-to-many in Microsoft's practice.

**Terminological scope — "Azure Landing Zones" as umbrella term.** Microsoft uses "Azure Landing Zones" as an umbrella that encompasses both Platform LZ and Application LZs together; the model's *Landing Zone* concept has a narrower terminological scope, corresponding primarily to the preparatory / foundational composition that Microsoft expresses through Platform LZ plus the subscription-vending output. The model's L0 / L1 / L2 / L3 + G decomposition is its own analytical lens, not a 1:1 mapping onto CAF subdivisions. Per Microsoft's own text ([Azure landing zones — Cloud Adoption Framework](https://learn.microsoft.com/en-us/azure/cloud-adoption-framework/ready/landing-zone/)), Application LZs may include workload resources and *"centrally managed hosting platforms like Azure Kubernetes Service (AKS)"* that host applications for one or more business units. The presence of such workload platforms inside an Application LZ does not by itself reclassify them under this model — they remain classified per the responsibility-bearing binding rules already stated in `../composition.md` (principle 1 and the operational test). This wider Microsoft usage is a CSP-specific terminological fact the view preserves; it is not a contradiction to normalise, and it does not motivate a redefinition of *Landing Zone* or of L4 in the Global Model.

**Portfolio Landing Zone materialisations for Azure (WIP)**:

- `azure-lz-hub-spoke-fortigate` — classic hub-spoke via peering + FortiGate perimeter — materialises the case-specific L2 (peering fabric + FortiGate) + L3 (spoke vending patterns) architecture, participating in a Landing Zone composition that also integrates the applicable L0 (MG assignment), L1 baselines and G controls.
- `azure-lz-vwan-fortigate` — vWAN Secure Virtual Hub + FortiGate NVA integration — same repo-scope principle with a different L2 topology.
- `azure-lz-vwan-azfw` — vWAN with native Azure Firewall — cloud-native alternative to the FortiGate patterns.

Each L2/L3 landing zone repo materialises the L2/L3 slice of a Landing Zone composition — the coherent whole (L0 + L1 + L2 + L3 + G, receiving L4) is what the model calls a Landing Zone, not any single repo.

---

## Identity in Azure — four-concept discipline applied

Microsoft's design pushes hardest on the discipline because Entra ID is deeply coupled to the tenant. Apply the four concepts rigorously:

### 1. Identity source

Azure's identity source patterns fall into distinct categories:

**Workforce identity source**:
- **Microsoft Entra tenant directory** as native identity directory. Tenant-scoped. Structurally required for any Azure resource to exist.
- **Hybrid identities** synchronised or federated from on-premises Active Directory Domain Services (via Entra Connect, when applicable).
- **External IdP federation** — Entra delegating authentication to an external identity provider (SAML/OIDC federation with Okta, PingIdentity, other CSPs' IdPs).

**External identities / collaboration**:
- **B2B guest users** in the Entra tenant for cross-organisation collaboration.
- **Entra External ID** — Microsoft's evolving capability set for external-identity scenarios (customer identity for consumer-facing apps, business partner identity for B2B).

**Classification**: **identity source is external dependency of the model, not L1**. Even though Foundation administratively operates the Entra tenant, ownership does not change the conceptual nature of the identity system. What may be L1 are the **reusable capabilities built around Entra** (federation baseline, PIM patterns, common group management, shared workload identity patterns) — not the source itself.

### 2. Cloud authorization

- **Azure RBAC role assignments** — grant permissions at Management Group / subscription / resource group / resource scope. Inherits downward through the hierarchy.
- **Azure RBAC deny assignments** — system-managed restriction primitive within the RBAC family (created by mechanisms like Deployment Stacks; not user-created today). Conceptually part of cloud authorization, not a separate governance plane.
- Cloud authorization in Azure includes both grant and (system-managed) restrict semantics. **Placement in the model**: **no fixed layer**. Depends on the binding's scope, ownership and lifecycle:
  - Foundation-owned RBAC at MG root that publishes a reusable platform administrative contract (e.g., network admin group → Network Contributor at platform MG) → L1.
  - Workload-owned RBAC on workload resource (e.g., app service principal → Storage Blob Data Reader on workload storage account) → L4.
- Azure RBAC is separate from Entra ID (source of principals). RBAC evaluates against Entra-authenticated principals for authorization decisions in Azure.
- **Restrictive effect within cloud authorization does not automatically make a binding G** — classification is by responsibility + ownership + lifecycle, per axiom 2.

### 3. Workload identity

- **Managed Identities** (system-assigned or user-assigned) — Azure's native workload identity primitive, tied to Azure resources.
- **Service Principals** — Entra ID application registrations used for authentication of workloads and integrations.
- **Workload Identity Federation** — Entra federation for external workloads (GitHub Actions, Kubernetes on other clouds, etc.) authenticating to Azure without secrets.
- **AKS Workload Identity** — pod-level workload identity via federation with Entra.
- **Classification**: typically **L4** (workload-scoped identity). Foundation may provide shared patterns (as L1 platform capability) but the specific managed identity of a workload is L4.

### 4. Governance constraints

- **Azure Policy** with deny / audit / deployIfNotExists / modify effects (see G section above).
- **Conditional Access policies in Entra** — enforce access conditions (MFA, device compliance, location, risk) on identity authentication. **Governance constraints on identity capabilities** — G, not L1, when they enforce enterprise-wide access policy.
- **Entra ID Governance** (access reviews, entitlement management, PIM approvals) — governance of identity lifecycle and privileged access. G when Foundation-operated as central governance.

**Warning against the "Entra ID = L1" collapse**: Entra ID being tenant-native to Azure does NOT make it L1. This is exactly the trap the four-concept discipline is designed to prevent. Foundation administering Entra does not change its conceptual role as identity source. What may be L1 are Foundation-operated federation baselines, PIM patterns and shared workload identity patterns built on top of Entra.

---

## Portfolio implementations — Azure materialisation index

Repositories where the model is being materialised in Azure. All are currently WIP:

| Repo | Layer | Status |
|---|---|---|
| `azure-org-hierarchy` | L0 (+ G bootstrap) | WIP |
| `terraform-azure-modules` | Shared modules (cross-layer) | WIP |
| `azure-lz-hub-spoke-fortigate` | L2 + L3 (Landing Zone composition slice) | WIP |
| `azure-lz-vwan-fortigate` | L2 + L3 (Landing Zone composition slice) | WIP |
| `azure-lz-vwan-azfw` | L2 + L3 (Landing Zone composition slice) | WIP |
| `azure-lz-guardrails` | G (cross-cutting) | WIP |
| `azure-dns-baseline` | L1 (DNS baseline) | WIP |
| `azure-observability-baseline` | L1 (Log Analytics + Sentinel baseline) | WIP |

This view validates and interprets the model against Azure; concrete materialisation is tracked through the evidence portfolio.

---

## Where to go next

- `../layer-model.md` — the model this view validates and interprets against Azure.
- `../composition.md` — how layers compose, four-concept identity discipline in depth.
- `../implementations.md` — cross-CSP implementation index.
- Sibling views: `gcp-view.md`, `aws-view.md` (validation and interpretation for GCP and AWS respectively).

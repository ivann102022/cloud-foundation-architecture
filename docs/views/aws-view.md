# AWS View — Cloud Foundation Model validation and interpretation in Amazon Web Services

## About this view

This document is one of three Cloud Service Provider views (AWS, Azure, GCP) that stress-test the model defined in `../layer-model.md` against a specific CSP and interpret how each responsibility must be understood given that CSP's native primitives. Its purpose is to explain **how the model survives AWS and how it must be read there** — including the divergences where AWS-native semantics do not match a naive product-to-product mapping. Concrete materialisation in code lives in the evidence portfolio referenced from `../implementations.md`.

**Reader assumption**: this view assumes you have read `../layer-model.md`. It uses L0-L4 + G + Landing Zone as established vocabulary.

**Scope of this view**: informed by AWS reference architectures (Well-Architected, SRA, Control Tower documentation, Multi-Account Strategy whitepaper) as primary evidence. Preserves AWS-native semantics rather than smoothing them into cross-CSP equivalence. Assumes basic familiarity with Organizations, OUs, IAM, IAM Identity Center, VPCs, Transit Gateway, PrivateLink, Route 53 Resolver, Control Tower, SCPs, RCPs.

**Voice discipline** used throughout:

- **I / My** for architectural criterion, experience and stated postures.
- **The model / Ln / G / Landing Zone** for the model's own definitions.
- **AWS-native terms** (Organizations, OUs, IAM, IAM Identity Center, SCPs, RCPs, VPC, TGW, Cloud WAN, PrivateLink, VPC Lattice, etc.) as verifiable facts from AWS documentation.
- Never "I believe AWS does X" — facts about AWS are verifiable or not made.

**AWS-specific vocabulary discipline**: "IAM" is a heavily overloaded term in AWS. AWS IAM refers to authorization primitives (roles, policies, permission boundaries) that are **account-scoped**; IAM Identity Center is a separate workforce access layer. The four-concept identity discipline (see `../composition.md`) keeps them cleanly separated.

---

## Estate Management Plane and Workload Plane in AWS

The model partitions responsibilities at estate scale (Scale A): L0 is the Estate Management Plane; L1–L4 are the Workload Plane. AWS's own reference architecture provides a strong structural analogue for this partition.

**L0 as Estate Management Plane — AWS evidence.** The *Organizing Your AWS Environment Using Multiple Accounts* whitepaper distinguishes two OU families: *"Foundational OUs are used to group AWS accounts that support the management, governance, and common infrastructure of your AWS environment"* (Security OU + Infrastructure OU) versus *"Application OUs are used to group AWS accounts for production and nonproduction workload environments"* (Workloads OU) ([recommended OUs and accounts](https://docs.aws.amazon.com/whitepapers/latest/organizing-your-aws-environment/recommended-ous-and-accounts.html)). SEC01-BP01 of the Well-Architected Security Pillar anchors the account as a security boundary: *"AWS accounts provide a security isolation boundary between workloads or resources that operate at different sensitivity levels"* ([SEC01-BP01](https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/sec_securely_operate_multi_accounts.html)). The Organizations → OU → Account hierarchy, its trust coupling and Account Factory / Control Tower vending constitute L0; SCPs and RCPs attach to that hierarchy as G responsibilities.

**L1–L4 as Workload Plane — AWS evidence.** The Application / Workloads OU pattern places business workloads in dedicated accounts. Shared platform capabilities — centralised logging (Log Archive account), central security services (Security Tooling account), shared networking, DNS, KMS — materialise inside the estate as L1/L2/L3 responsibilities that workloads consume. L4 workload platforms and services (EC2, EKS, Lambda, Aurora, Redshift, etc.) live inside the Application accounts. SEC01-BP01 states the intent directly: *"Establish common guardrails and isolation between environments (such as production, development, and test) and workloads through a multi-account strategy"*.

**Account dual role.** SEC01-BP01 treats the account as *"a strong isolation boundary for security, billing, and access"*, and the multi-account whitepaper describes the account as an isolation boundary for identity and access management within which cloud resources and data are contained. The same AWS account functions as a Scale A administrative unit **and** as the container within which L1–L4 responsibilities materialise. AWS names both roles concurrently, without treating the duality as contradictory; per-binding classification (see `../composition.md`) handles them.

**Scale B in AWS is a service-level concept, not the Estate Management Plane.** CloudTrail uses *"management events"* as a service-API classification: *"Management events provide visibility into management operations that are performed on resources in your AWS account. These are also known as control plane operations"* — examples given are IAM `AttachRolePolicy`, EC2 `CreateSubnet`, CloudTrail `CreateTrail` ([CloudTrail logging management events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/logging-management-events-with-cloudtrail.html)). This is a per-service, per-API classification (Scale B). A service classified in L1/L2/L3/L4 whose APIs are labelled "management events" in CloudTrail does not become L0 by virtue of that label; the estate-scale classification is governed by the responsibility-bearing binding, not by the CloudTrail event category.

**Where the split becomes nuanced in AWS.** The AWS *management account* is one specific account (payer, organisation anchor, exempt from SCPs) — a distinct concept from the model's Estate Management Plane. The overload of the word "management" is native to AWS vocabulary; the model uses "management account" strictly in the AWS-specific sense and reserves Estate Management Plane for Scale A. Additionally, RAM-shared resources (Shared VPC, TGW attachments) cross account boundaries by design: the sharing account remains an L0 unit and the shared network fabric is classified per its binding (L2 host-owned fabric; L3 per-consumer attachment). The dual role and the cross-account sharing are handled by per-binding classification and do not compromise the estate/workload split.

---

## Amazon Web Services resource hierarchy in this view

AWS's native hierarchy is organised through Organizations:

```
Management account
       │
       ▼
   Root (Organizations root)
       │
   ┌───┼───────┐
  OU   OU     OU ...
   │    │      │
  OU  Account  Account ...
   │
 Account ...
       │
     Regions
       │
     VPCs
       │
     Resources
```

Key properties that shape how the layers materialise in AWS:

- **Management account is the organisation anchor**. It creates the organisation; SCPs and RCPs do not apply to it; root user of this account is inherently privileged.
- **Organizations enables SCPs (Service Control Policies) and RCPs (Resource Control Policies)** as governance mechanisms at organisation root / OU / account level.
- **OUs are hierarchical grouping containers** for accounts. Foundation team decides OU structure.
- **Accounts are the primary tenancy boundary** in AWS — every AWS resource lives in an account. Account-scoped IAM is native; there is no hierarchical IAM in AWS.
- **IAM is account-scoped**. IAM roles, policies and resource policies operate within an account. What Organizations adds is (a) organisation-level restriction via SCPs/RCPs and (b) cross-account delegation via role assumption and Identity Center.
- **IAM Identity Center** (formerly AWS SSO) is a separate workforce identity access layer that federates external IdPs and provisions access across accounts. It is NOT the same as IAM.

I refer to these properties throughout this view.

---

## L0 — Organisation & Administrative Foundation in AWS

**AWS materialisation**:

- **Management account** — the organisation anchor. Created when the organisation is created. Root user of this account has elevated privileges that SCPs/RCPs cannot restrict. L0 core element.
- **Organizations (as service)** — creates and manages the organisation, OUs, accounts. Enables central services (SCPs, RCPs, RAM, org-integrated services). L0 as capability.
- **OUs (Organizational Units)** — hierarchical grouping containers for accounts. L0 as structural elements.
- **Accounts (as containers)** — the primary tenancy boundary. Account provisioning (via Account Factory in Control Tower, direct Organizations API, or other automation) is a L0 mechanism (the capacity to vend accounts).

**L0 in AWS comprises exactly**: the Organizations → OU → Account hierarchy, the trust coupling to the identity source that the organisation uses, and the account vending mechanism. IAM Identity Center as workforce access, SCPs / RCPs / Tag Policies as enforceable Guardrails, and account-scoped IAM as cloud authorization are separate responsibilities that attach to the L0 hierarchy but are classified per binding by their own responsibility, ownership and lifecycle.

**Portfolio materialisation**: `aws-org-hierarchy` implements L0 in AWS with the OU tree + account vending patterns + baseline organisation-level configuration. Status: WIP.

**AWS-specific note on identity anchoring**: AWS does not have a native "identity tenant" concept the way Azure has Entra tenants. The L0 anchor in AWS is the trust coupling between the AWS Organization and whatever identity source the organisation adopts — not the identity source itself, and not the federation mechanism used to authenticate principals against that source. The identity source (an external IdP, Active Directory reached through AWS Directory Service, IAM Identity Center's internal directory as fallback, legacy IAM users, or AWS root users for exceptional access) is an external dependency of the model, classified per the four-concept identity discipline. The federation mechanism (IAM Identity Center as workforce access layer) is a candidate L1 pattern when it satisfies the L1 qualification test — see the L1 section and the four-concept identity discipline below. L0 owns the coupling; L0 does not operate the identity source and L0 does not operate the federation.

**AWS-specific note on account vending**: an event that provisions a new account with baseline configuration (baseline SCPs applied, IAM Identity Center enrolment, VPC pre-provisioned, log archive routing configured) is a **cross-layer orchestration** touching L0 (account creation), G (SCPs/RCPs), L1 (Identity Center enrolment, log routing), L3 (connectivity attachment), each classified independently per axiom 2.

---

## L1 — Shared Security & Operational Baselines in AWS

Applying the L1 classification discipline (functional-domain check per the L1 categories in `../layer-model.md`, followed by the three-condition qualification test) to AWS capabilities:

**Route 53 Resolver as L1 baseline**:

- Private hosted zones consumed by workload VPCs via VPC associations.
- Route 53 Resolver endpoints (inbound/outbound) for hybrid DNS resolution.
- **Boundary case as in Azure Private DNS Resolver and GCP Cloud DNS forwarding**: the DNS service capability is L1; the Resolver endpoints materialise a network-fabric integration responsibility (hybrid connectivity + resolver-plane attachment) — typically owned by the network team with Foundation cadence — and are classified per axiom 2 and the operational test as L2, with an L1 dependency on the DNS capability. Their physical location inside VPCs is not itself the discriminator.

**CloudWatch Logs + CloudTrail (organization trail) as L1 baseline**:

- CloudWatch Logs as central log aggregation service consumed by workloads sending logs.
- CloudTrail organization trail as centralised audit log delivery to a Log Archive account.
- **L1 by the three-condition test**: contract (log ingestion + query APIs), platform-scope ownership (typically Log Archive / Security Tooling accounts owned by Foundation), reusability (any account can be a source).

**Amazon GuardDuty (organisation delegation) as L1 security baseline**:

- Organisation-wide threat detection service with findings aggregated to a Security Tooling account.
- L1 as centralised security posture baseline.

**AWS Security Hub as L1 security baseline**:

- Aggregated compliance findings across the organisation, delegated administrator model.
- L1 when Foundation-operated as central posture aggregation. Specific security standards enabled within it are classified per binding under axiom 2 and principle 2: they belong to G when the binding materialises Foundation governance intent, and to L1 when the binding is a shared security operational capability within the posture baseline. Enforcement mode (preventive, detective, corrective) does not determine the plane.

**Shared identity capabilities as L1 (with the discipline of the four-concept model)**:

- **IAM Identity Center as workforce access baseline** — when configured as reusable federation setup with external IdP (Entra, Okta, etc.) providing permission sets consumed by multiple accounts, satisfies the three-condition qualification test. **This is a Foundation-published federation pattern, not "IAM Identity Center = L1 identity of AWS"**.
- **Reusable permission set catalogues** designed by Foundation and consumed by multiple accounts: L1 as shared pattern.
- **Foundation-published workload identity patterns** (e.g., a common Workload Identity Federation setup for GitHub Actions authenticating to AWS across multiple accounts): L1.
- **External IdP itself as identity source is NOT L1**. The IdP is external dependency. IAM Identity Center as a service that federates to it is workforce access mechanism — see the Identity section below for the full discipline.

**AWS KMS as security baseline (with careful classification)**:

- **Platform CMKs** deployed centrally in a security account and shared via key policies + IAM to multiple consumer workloads → **L1** (satisfies all three conditions).
- **Per-workload CMKs** deployed inside a workload account, owned by the workload team → **L4** (workload-scoped materialisation).
- **This is the KMS-family pattern** confirmed across AWS/Azure/GCP: shared platform KMS is L1 baseline; per-workload KMS is L4. Same product, different layers by ownership + scope.

**Secrets Manager**:

- Platform-scoped secrets shared via cross-account resource policies → L1 when genuine shared platform.
- Per-workload secrets → L4.

---

## L2 — Network & Security Foundation in AWS

**AWS Transit Gateway (TGW) as classic L2 primitive**:

- Hub for cross-VPC, cross-account, hybrid connectivity.
- Typically lives in a network account and is shared via RAM to member accounts.
- Multi-region via TGW peering.
- One of the two dominant L2 topology patterns in AWS.

**AWS Cloud WAN as global-scale L2 alternative**:

- Managed WAN service with core network + segments + attachments. Multi-region native.
- Alternative to TGW for global-scale multi-region hybrid networks. Central network policy document, declarative segmentation.
- Supports peering with existing TGW for hybrid architectures.
- **L2 classification**: another valid topology choice for the network fabric responsibility. Selection between TGW and Cloud WAN is an ADR-level decision based on scale + operational preference + multi-region complexity.

**Amazon VPC + VPC sharing via RAM**:

- **VPCs are account-scoped** natively. Cross-account network sharing requires explicit mechanisms.
- **VPC sharing via AWS RAM** allows the network account to own the VPC and share **subnets** with participant accounts. Participant accounts create resources in the shared subnets but do not own the VPC-level constructs.
- **This is architecturally distinct from GCP Shared VPC** (host project owns VPC + service projects consume as attachment) and from Azure vNet peering (peer relationship between separate vNets). Same architectural concept (cross-account shared network fabric), three CSP-specific implementations with distinct native semantics.

**Perimeter and inspection primitives**:

- **AWS Network Firewall** — managed L7 firewall for VPC traffic inspection.
- **Gateway Load Balancer (GWLB)** — transparent load balancing + traffic steering for third-party NVAs (FortiGate, Palo Alto, Check Point, etc.). Enables inserting third-party appliances into the traffic path.
- **AWS Firewall Manager** — central management of WAF, Shield, Network Firewall and Security Group policies across accounts. Firewall Manager is a delivery mechanism that orchestrates policy across layers; it is not itself a layer classification. Each binding it delivers is classified independently per the operational test in `../composition.md` (see also "Cross-layer orchestration is not layer fusion" there).

**Egress control primitives**:

- **NAT Gateway** — controlled egress path (like Azure NAT Gateway and GCP Cloud NAT). Controlled path, not policy enforcement by itself.
- **VPC endpoints (gateway type) for S3/DynamoDB** — private connectivity capability at fabric level.

**Hybrid connectivity**:

- **Direct Connect** — dedicated physical connectivity.
- **Site-to-Site VPN** — encrypted tunnels to on-premises.
- Both attach to TGW or Cloud WAN.

**AWS PrivateLink fabric**:

- Private connectivity capability enabling service consumers to reach service providers privately.
- **PrivateLink as capability** is L2 (fabric level).
- Consumer-specific VPC endpoints and endpoint services prepared for known workloads are L3 (see below).

**Portfolio materialisation (WIP)**: `aws-lz-fortinet-tgw-connect` — an AWS landing zone materialising L2 with FortiGate perimeter + TGW Connect for BGP-based routing. Follows the same architectural evolution pattern as the two GCP LZ patterns.

**Security intent precedes network implementation** applied in AWS: whether the choice is TGW + FortiGate + Direct Connect, or Cloud WAN + Network Firewall + Direct Connect + VPN, the security intent (who talks to whom, where inspection is required, how egress is governed) drives the topology decision. Multi-region + hybrid + centralised policy preference favours Cloud WAN; simpler regional or hub-spoke patterns favour TGW.

---

## L3 — Workload Connectivity & Security Enablement in AWS

**L3 responsibility applied to AWS**: preparing the consumer-specific connectivity, security and administrative contracts through which a specific workload consumes the AWS-materialised Foundation.

**L3 patterns in AWS**:

- **Consumer-specific VPC attachments to TGW or Cloud WAN** — when a workload team requests an environment, the underlying account is vended (L0 mechanism), and Foundation performs L3 preparation: attaching the workload's VPC to TGW/Cloud WAN with appropriate route table associations, assigning IP address space, configuring egress paths through the perimeter.
- **PrivateLink endpoints prepared for known consumers** — Foundation deploys VPC endpoints (Interface type for PrivateLink-supported services, Gateway type for S3/DynamoDB) to AWS services or third-party endpoint services for a specific workload's data path. Newer VPC Lattice mechanisms (Service Network VPC associations, service-network-type VPC endpoints for Lattice service networks) are distinct primitives — see the VPC Lattice discussion below.
- **Application Load Balancer / Network Load Balancer as scaffolding** for a known consumer's exposure needs — deployed by Foundation, waiting for the workload team to configure target groups and listener rules.
- **Route 53 Resolver rule associations** for workload-specific hybrid DNS resolution.
- **Central AWS WAF web ACLs** applied to specific workload-facing ALBs/CloudFront distributions when Foundation operates the WAF centrally.

**AWS VPC Lattice as a L3-shaped primitive**:

VPC Lattice is a managed service networking primitive: service networks + services + auth policies for workload-to-workload communication across VPCs and accounts.

- **Service network** operated by platform team as a **service networking capability** — leans L2/L3 depending on scope. When it is a general-purpose network fabric available to any future consumer → L2 leaning. When it is prepared for known workload classes → L3 leaning.
- **Services and target registrations** by workload teams → L4 (workload configuration).
- **Auth policies on Lattice services** — no fixed layer. Foundation-owned auth policies enforcing shared communication constraints across the service network → **G** (governance over communication paths). Workload-owned auth policies on services managed by the workload team → **L4** (workload authorization binding). Same product, different layers per axiom 2.
- VPC Lattice illustrates once again the axiom-2 discipline: same product, different classifications depending on ownership + scope + trigger.

**Note on cross-layer orchestration vs classification**: an account vending workflow may automate steps that touch multiple layers in a single flow — creating the account (L0), enrolling it in Identity Center (L1), attaching its VPC to TGW (L3), applying baseline SCPs (G), configuring log routing to the Log Archive account (L1). **The automation itself does not determine the classification**. Each step belongs to its own layer by responsibility.

---

## L4 — Workload Platforms & Services in AWS

**Common L4 materialisations in AWS** (indicative, not exhaustive):

- **Amazon EC2** — VM-based workloads.
- **Amazon EKS / ECS / Fargate** — container orchestration. Shared platform (multi-tenant EKS operated by a platform team) or per-workload (per-cluster). Both are L4, ownership boundary shifts within the layer.
- **AWS Lambda** — serverless functions.
- **Amazon RDS / DynamoDB / Aurora / DocumentDB** — managed databases.
- **Amazon Redshift / Athena / EMR / MSK** — data platforms.
- **Amazon S3 (workload buckets)** — workload data storage.
- **Amazon SNS / SQS / EventBridge / Kinesis** — messaging and event streaming.
- **AWS App Runner, Amplify, Elastic Beanstalk** — PaaS runtimes.
- **SAP on AWS, Oracle on AWS** — enterprise application platforms running on AWS infrastructure.

**Ownership** varies by engagement:

- In large enterprises, L4 is typically owned by systems / platform / data / application teams distinct from the Foundation team.
- In smaller organisations or greenfield engagements, the Foundation Architect may design and operate L4.
- **The layer defines a responsibility, not a department**.

**Portfolio note**: no L4-scope repositories yet in this portfolio for AWS. Future materialisations may include shared EKS platform, Lambda patterns, or reference workloads.

---

## G — Guardrails in AWS

### Cloud Governance and Guardrails in AWS

AWS is the CSP whose framing most closely aligns with the boundary this model draws between the broader Cloud Governance concern space and the technical Cloud Foundation. AWS CAF partitions its perspectives into business-oriented (Business, People, Governance) and technical-oriented (Platform, Security, Operations); the Governance perspective is explicitly executive-level: *"the governance perspective focuses on orchestrating your cloud initiatives while maximizing organizational benefits and minimizing transformation-related risks... Common stakeholders include chief transformation officer, CIO, CTO, CFO, CDO, and CRO"* ([CAF Governance perspective](https://docs.aws.amazon.com/whitepapers/latest/overview-aws-cloud-adoption-framework/governance-perspective.html)). Its seven capabilities span Program and project management, Benefits management, Risk management, Cloud financial management, Application portfolio management, Data governance and Data curation — five of them are dominated by organisational, financial or portfolio activities that this model does not classify.

The *Establishing Your Cloud Foundation on AWS* whitepaper is explicit about what falls inside the technical foundation and what does not: *"Governance enables you to define and enforce business and regulatory policies for your cloud environment... A portion of your governance policies is embedded in other capabilities across your environment to ensure that you meet your requirements"* ([Cloud Foundation governance](https://docs.aws.amazon.com/whitepapers/latest/establishing-your-cloud-foundation-on-aws/governance.html)). AWS states that only *a portion* of governance policies materialises as technical capabilities; the rest remains organisational discipline.

The Management & Governance Lens formalises the boundary as three layers: *"A control is a means of mitigating or detecting an issue that is a consequence of risk being realized, while guardrails are a technical implementation to meet those controls"* ([Controls and guardrails](https://docs.aws.amazon.com/wellarchitected/latest/management-and-governance-lens/controlsandguardrails.html)). Risk (Governance perspective output) → control (policy intention in plain language) → guardrail (technical implementation). AWS treats guardrails as the technical implementation tip, not as governance itself.

**G in this view** names the **enforceable Guardrails** that bound the permitted state, action, configuration and behaviour space around L0–L4 responsibilities in AWS. Their principal materialisation family in AWS — the one most closely aligned with AWS-native mechanisms — is hierarchy-attached policy-as-code and authorization constraint at organisation / OU / account scope: SCPs, RCPs, Tag Policies, declarative policies and Foundation-owned permission boundaries. Other AWS mechanisms qualify as G under the same discipline whenever the responsibility-bearing binding is an enforceable Guardrail (Firewall Manager policies enforcing an organisation-wide firewall baseline that workloads cannot circumvent; Config Rules paired with Foundation-owned automated remediation that returns configurations Foundation had ruled out to the permitted envelope). Control Tower's own definition uses "guardrail" the same way: *"a control (sometimes called a guardrail)"* — a preventive, detective or proactive rule expressed in plain language ([Control Tower controls](https://docs.aws.amazon.com/controltower/latest/userguide/controls.html)). Broader Cloud Governance responsibilities in AWS (FinOps, application portfolio management, data governance stewardship, risk assessment, benefits management) remain outside G, structured by AWS CAF Governance perspective and its executive stakeholders.

### G primitives in AWS

**Service Control Policies (SCPs)**:

- Restrict what IAM principals in member accounts can do. Ceiling of maximum available permissions.
- Do not grant. Attach at organisation root / OU / account.
- Do not affect the management account.
- **G by classification**. Foundational G at day 1 (region restrictions, encryption defaults, MFA enforcement); evolving G as new patterns emerge.

**Resource Control Policies (RCPs)** — complementary to SCPs:

- Establish the **maximum available permissions for resources** in member accounts, regardless of whether the accessing principal is inside or outside the organisation.
- Do not grant. Attach at organisation root / OU / account.
- Do not affect resources in the management account. Can affect effective permissions of member account root users.
- **Complementary to SCPs**: **SCPs are principal-side authorization ceilings; RCPs are resource-side authorization ceilings**. A common application of RCPs is controlling access via resource-based policies (including cross-account/external access), but that is one application, not the full definition.
- **G by classification**, complementary to SCPs.
- Supported on a defined subset of AWS services (S3, KMS, SQS, Secrets Manager, STS, CloudWatch Logs, and others — verify current supported list in AWS documentation).

**Declarative Policies** (Organizations authorization vs declarative disciplines):

AWS Organizations distinguishes two policy disciplines:

- **Authorization policies** — SCPs and RCPs (permission ceilings on principals and resources respectively).
- **Declarative policies** — organisation-wide durable service configuration applied directly at the control plane of specific services (EC2, Backup, Security Hub, S3, and others), enforcing baseline configuration even as new resources, accounts or APIs are added. **Tag Policies also belong to this declarative family** according to current AWS Organizations classification.

Declarative policies are a **distinct G mechanism**: they do not restrict authorization, they enforce persistent service configuration. This illustrates that **G is broader than "authorization guardrails"** — an enforceable Guardrail may bound authorization, durable service configuration, resource states, architectural configurations or other permitted states and behaviours.

**G by classification**. Extends G's expressiveness beyond the SCP/RCP pattern.

**Note on permission boundaries**: IAM permission boundaries are a **cloud authorization primitive** (IAM-native ceiling on roles/users), not an AWS Organizations policy type. Their layer follows the binding, not the primitive: Foundation-owned boundaries enforcing enterprise-wide IAM restrictions materialise governance intent through cloud authorization → **G**; workload-owned boundaries constraining workload roles → **L4**. See the identity four-concept discipline below.

**Tag Policies** (part of AWS Organizations declarative policy family):

- Enforce tag key/value standards across the organisation. Attach at organisation root / OU / account.
- **G by classification** (enforcement mechanism). The tag taxonomy that mandates the keys and values permitted across the estate is itself an enforceable Guardrail on resource state (also G), not L0.

**AWS Config**:

- **Split by function**:
  - **Config as recorder + aggregator** (multi-account, multi-region aggregator of configuration state) → L1 (observability baseline for configuration state).
  - **Config Rules** are classified per binding under axiom 2 and principle 2. A Config Rule paired with Foundation-owned automated remediation that returns disallowed configurations to the permitted envelope → G (the binding bounds what may persist). A Config Rule that only records or reports configuration state, without bounding what may exist, is observability of configuration state within the posture baseline → L1. Enforcement mode (preventive, detective, corrective) does not determine the plane by itself; the responsibility-bearing binding does.
- Same product, multiple bindings, classification per binding.

**AWS Firewall Manager**:

- Central management of WAF, Shield, Network Firewall, Security Group policies across accounts.
- Firewall Manager itself is a delivery mechanism, not a layer classification. Cross-layer orchestration is delivery behaviour, never classification (see `../composition.md`, "Cross-layer orchestration is not layer fusion"). Each binding it delivers is classified independently per the operational test.

**Control Tower controls** (formerly "guardrails" — terminology transition in AWS documentation):

- Applied at OU scope; classification is per binding, not per Control Tower category.
- **Preventive** controls materialise as SCPs that bound the permitted authorization envelope → G.
- **Proactive** controls materialise as CloudFormation hooks that bound permitted resource states before deployment succeeds → G.
- **Detective** controls materialise as Config Rules and follow the AWS Config classification above: paired with Foundation-owned automated remediation that returns disallowed configurations to the permitted envelope → G; audit-only → observability of configuration state (L1).
- Bundled at Landing Zone setup as the foundational Guardrail catalogue; augmented over time as evolving Guardrails accrue.

**AWS Backup Audit Manager**:

- Evaluates backup activity across accounts against defined frameworks and generates audit reports on daily and on-demand cadence ([AWS Backup Audit Manager](https://docs.aws.amazon.com/aws-backup/latest/devguide/aws-backup-audit-manager.html)); it does not by itself bound permitted backup states or automatically remediate noncompliance.
- **L1 by classification** (backup-compliance evaluation and reporting within the shared observability/audit baseline). An enforceable Guardrail on permitted backup states — for example an AWS Backup Organizations backup policy applied at OU scope, mandating minimum backup frequency and retention that workloads cannot circumvent — is classified G by the binding that bounds those states, not by Backup Audit Manager.

**Foundational vs Evolving guardrails in AWS**:

- **Foundational** (day 1 alongside Control Tower / Landing Zone Accelerator): default region restrictions, encryption defaults, mandatory CloudTrail organization trail, root user MFA enforcement, mandatory IAM Identity Center enrolment for governed accounts.
- **Evolving**: new SCPs / RCPs for new OUs, tag policies for new workload classes, Config Rules discovered during hardening reviews, Firewall Manager policies for new exposure patterns.

**Cross-layer orchestrator**: **AWS Control Tower** materialises L0 setup (OU hierarchy + Account Factory) + G foundational controls + partial L1 baselines (Identity Center enrolment, CloudTrail organization trail, Log Archive account setup) in a single automated flow. This is orchestration across layers, not layer fusion — the layers remain distinct architectural responsibilities.

**Hierarchy shared mechanism note**: in AWS, SCPs, RCPs, Tag Policies and Control Tower controls all attach at organisation-root / OU / account scopes. This does not collapse layers — the same hierarchy is used by different responsibilities. Per axiom 2, each responsibility is classified independently.

**Enforcement effect ≠ architectural plane**: some mechanisms grant, some restrict, some detect, some remediate. Classification is by responsibility, not by whether the mechanism allows or blocks. Restrictive cloud authorization primitives (like permission boundaries) remain cloud authorization; their layer follows the binding, not the primitive's effect.

---

## Landing Zone in AWS

**AWS terminology note**: AWS Control Tower defines a **landing zone** as "a well-architected, multi-account environment that's based on security and compliance best practices. It is the enterprise-wide container that holds all of your organizational units (OUs), accounts, users, and other resources that you want to be subject to compliance regulation." AWS Landing Zone Accelerator (LZA) extends this with additional automation, more OU structure, more baseline controls, more integrated services.

**AWS uses "Landing Zone" monolithically** — as the whole governed multi-account environment. AWS does not subdivide "Platform Landing Zone" vs "Application Landing Zone" the way Microsoft CAF does. The monolithic usage is closer to how Google Cloud equates "landing zone = cloud foundation".

**How this model treats Landing Zone in AWS**:

Consistent with the model's cross-cloud-neutral position, this view treats **Landing Zone as composition principle** — a composition of responsibilities from L0, L1, L2, L3 and G that establishes a governed environment capable of receiving L4 workloads. The AWS-specific monolithic usage is documented here as native usage but **is not imported into the model**.

Rough correspondence for the reader familiar with AWS terminology:

- AWS Control Tower's / LZA's **landing zone** ≈ this model's Cloud Foundation (L0 + L1 + L2 + L3 + G) as delivery packaging.
- What Microsoft would call an "Application Landing Zone" and this model calls a Landing Zone composition ≈ the account-and-its-attachments assembly that Foundation prepares for a specific workload class — a concept AWS does not name distinctly.

**Portfolio Landing Zone materialisations for AWS (WIP)**:

- `aws-lz-fortinet-tgw-connect` — materialises the case-specific L2 (TGW + FortiGate perimeter) + L3 (attachment patterns) architecture, participating in a Landing Zone composition that also integrates the applicable L0 (account structure), L1 baselines and G controls, prepared to receive L4 workloads.
- `aws-lz-guardrails` — materialises the G plane for AWS with foundational + evolving guardrails using SCPs + RCPs + Config Rules + Firewall Manager; participates in Landing Zone compositions rather than constituting a Landing Zone on its own.

Each L2/L3 landing zone repo materialises the L2/L3 slice of a Landing Zone composition — the coherent whole (L0 + L1 + L2 + L3 + G, receiving L4) is what the model calls a Landing Zone, not any single repo. `aws-lz-guardrails` materialises the G plane that those compositions inherit.

---

## Identity in AWS — four-concept discipline applied

AWS's identity architecture is the CSP where the four-concept discipline matters most because "IAM" is a heavily overloaded term. Apply the four concepts rigorously:

### 1. Identity source

AWS supports multiple identity source patterns. Distinguish:

**Workforce identity sources** (the three that IAM Identity Center supports):
- **External IdP federated to IAM Identity Center** (Microsoft Entra, Okta, PingIdentity, etc.) — the modern pattern for workforce identity.
- **Active Directory** connected through AWS Directory Service (AWS Managed Microsoft AD or self-managed AD via AD Connector).
- **IAM Identity Center directory** (built-in identity store) — an option when no external IdP or AD is available.

**Legacy / exceptional AWS-local identities**:
- **IAM users in accounts** — legacy pattern; still supported but discouraged for workforce access.
- **AWS root users** — per-account, inherent, not for daily use.

**Classification**: **identity source is external dependency of the model, not L1**. Foundation may operate IAM Identity Center administratively, but administrative ownership does not change the conceptual nature of the identity system. What may be L1 are the **capabilities built around** the identity source (federation baseline, permission sets patterns, workload identity federation baselines) — not the source itself.

### 2. Cloud authorization

- **AWS IAM** — grants permissions to principals within an account. Account-scoped. Roles, policies, resource policies.
- **IAM permission boundaries** — IAM-native restriction primitive that caps what an IAM role/user can be granted. Part of the cloud authorization family, not an Organizations governance primitive.
- **IAM Identity Center permission sets** — cross-account role assignment mechanism operated by Identity Center. When a permission set is assigned to a user/group in a target account, Identity Center **creates the corresponding IAM role in that account** and attaches the policies defined by the permission set. The **effective authorization** once a principal assumes that role is evaluated by AWS IAM in the target account.
- Cloud authorization in AWS includes both grant and restriction semantics (allow via IAM policies; restriction via permission boundaries). **Placement in the model**: **no fixed layer**. Depends on the binding's scope, ownership and lifecycle:
  - Foundation-designed permission set catalogue reusable across the organisation → L1 pattern (workforce access baseline).
  - Foundation-owned IAM role in a platform account that publishes a reusable cross-account service-integration contract → L1 baseline binding.
  - Foundation-owned permission boundary enforcing enterprise-wide IAM restrictions on a class of roles → **G** (governance intent materialised through a cloud authorization primitive).
  - Workload-owned IAM role or permission boundary in a workload account → **L4**.
- **IAM Identity Center is workforce access layer, not cloud authorization**. It mediates federation and permission-set assignment; the actual cloud authorization decision happens in AWS IAM within the target account. These are distinct concepts; do not conflate them under "cloud authorization".
- **Restrictive effect within cloud authorization does not automatically make a binding G** — classification is by responsibility + ownership + lifecycle, per axiom 2.

### 3. Workload identity

- **IAM roles for services** (Lambda execution role, ECS task role, EC2 instance profile) — native workload identity mechanism.
- **EKS Pod Identity (native) or IRSA (IAM Roles for Service Accounts, via OIDC)** — Kubernetes workload identity federation.
- **Workload Identity Federation via IAM OIDC / SAML providers** — for external workloads (GitHub Actions, workloads on other clouds, on-premises) authenticating to AWS.
- **Classification**: typically **L4** (workload-scoped identity). Foundation may provide shared federation patterns (as L1 platform capability) but the specific workload's role bindings are L4.

### 4. Governance constraints

- **SCPs** — organisation-scope governance policy expressing a ceiling on identity-based permissions in member accounts (see G section).
- **RCPs** — organisation-scope governance policy expressing a resource-side authorization ceiling for resources in member accounts (see G section).
- **Foundation-owned IAM permission boundaries** enforcing enterprise-wide IAM restrictions materialise governance intent through a cloud authorization primitive — see concept 2 (Cloud authorization) for classification. Workload-owned permission boundaries are cloud authorization at L4, not G.
- **Conditional access policies at the IdP level** (in the external IdP, not in AWS itself) — enforce MFA, device compliance, location, risk before authentication reaches AWS.

**Warning against conflating IAM with identity in AWS**: "AWS IAM" is authorization, not identity source. IAM Identity Center is workforce access, not identity source. External IdPs (or IAM Identity Center's own directory as fallback) are identity source. Managed workload identity (IAM roles for services, IRSA, EKS Pod Identity) is workload identity. Governance restrictions live in G. Each concern classified separately; **AWS's overloaded "IAM" umbrella does not collapse them**.

---

## Portfolio implementations — AWS materialisation index

Repositories where the model is being materialised in AWS. All are currently WIP:

| Repo | Layer | Status |
|---|---|---|
| `aws-org-hierarchy` | L0 (+ G bootstrap) | WIP |
| `terraform-aws-modules` | Shared modules (cross-layer) | WIP |
| `aws-lz-fortinet-tgw-connect` | L2 + L3 (Landing Zone composition slice) | WIP |
| `aws-lz-guardrails` | G (cross-cutting) | WIP |
| `aws-dns-baseline` | L1 (Route 53 Resolver baseline) | WIP |
| `aws-observability-baseline` | L1 (CloudWatch + CloudTrail + Security Hub baseline) | WIP |

This view validates and interprets the model against AWS; concrete materialisation is tracked through the evidence portfolio.

---

## Where to go next

- `../layer-model.md` — the model this view validates and interprets against AWS.
- `../composition.md` — how layers compose, four-concept identity discipline in depth.
- `../implementations.md` — cross-CSP implementation index.
- Sibling views: `gcp-view.md`, `azure-view.md` (validation and interpretation for GCP and Azure respectively).

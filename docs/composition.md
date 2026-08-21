# Composition — how the layers combine without losing classification

## About this document

This chapter closes the theoretical part of the Global Cloud Architecture Model. `layer-model.md` establishes **what** each responsibility is **(L0-L4 + G)**. The three CSP views (`views/{aws,azure,gcp}-view.md`) validate the model against three concrete cloud providers with distinct native semantics. What remains is a compact question: **how do these responsibilities combine in practice without losing their classification?**

This document answers that question with principles and an operational test. CSP-native mechanisms and cross-CSP treatment live in the views; specific Landing Zone delivery lives in the Part 2 evidence portfolio. Assumes the reader has read `layer-model.md` and at least one CSP view.

**Voice discipline** used throughout:

- **I / My** for architectural criterion.
- **The model / Ln / G / Landing Zone** for the model's own definitions.
- **CSP-native terms** as verifiable facts, only where a specific example anchors a principle.
- Never "I believe AWS / Azure / GCP does X" — facts about the CSPs are verifiable or not made.

The three-level authority chain that frames this book — Global Model, CSP Views, Evidence — is stated in the repository README. This chapter operates within that chain: the composition principles below are Global Model authority; where the principles interact with CSP-native semantics, the CSP Views specialise them; where they are materialised in code, Part 2 evidence carries the deep implementation without recreating the principles.

---

## Why composition is a first-class question

The model classifies responsibilities. Real architectures compose several of them at once.

A single administrative operation — vending a project, attaching a subscription, onboarding a workload — routinely touches L0 (placement in the hierarchy), G (baseline policies applied at vending), L1 (baseline services enrolled), L2 (network fabric attachment), L3 (consumer-specific preparation), and later L4 (workload deployment). If the model is any good, it must remain valid under that composition.

Composition is where the model is stress-tested against reality. The three views already demonstrated this per CSP. This chapter formalises the invariants that must hold in any composition, in any CSP.

---

## Principles

Six principles have emerged and survived across AWS, Azure and GCP. I state them normatively; each subsection explains what breaks when the principle is ignored, and anchors it to one or two examples referenced in the views. The first four came from the destructive tests on the three CSP views; principles 5 and 6 emerged from Layer 2 work on organisation hierarchies and were added in v0.2.0.

### 1. A cloud product is never the unit of classification. A responsibility-bearing binding of that product is.

**Rule**: the same cloud product may materialise in different layers depending on the specific binding — who owns it, at what scope, with what lifecycle, in response to what trigger.

**Why it matters**: classifying by product name forces artificial equivalence across CSPs and freezes a product into a single layer even when the same product legitimately serves several responsibilities in the same architecture.

**Anchoring examples** (referenced, not re-explained):

- **KMS family** — a KMS binding within the L1 Security Services functional domain, when materialised as a reusable Foundation-published capability satisfying the L1 qualification test, is L1; a per-workload key ring / CMK / Key Vault fails L1(c) and is therefore not L1. Its resulting Layer is not determined by that failure and must be classified from the binding's own responsibility, ownership, scope, lifecycle and trigger. Same product family, different classification per binding. (See KMS sections in the three views.)
- **IAM allow bindings** — a Foundation-owned binding at hierarchy root that publishes a reusable platform-role contract consumed by multiple accounts/subscriptions/projects is L1; a workload-owned binding on a workload resource is L4. Same primitive, layer per binding. (See Identity concept 2 in each view.)
- **Load balancers** — a load balancer used to converge firewall traffic in the network fabric is L2; a load balancer scaffolded for a known consumer by Foundation is L3; a load balancer created by a Kubernetes controller at workload runtime is L4. Same category, three layers depending on ownership + trigger.

The unit of classification is always **the binding**, never the product. Classification operates at Scale A (estate scale, as defined in `layer-model.md`); a service's Scale B properties — its own management/control/data planes — describe how the service organises its internal operations and do not determine its estate-scale binding.

### 2. Enforcement effect does not determine the architectural plane; the responsibility does.

**Rule**: whether a mechanism grants, restricts, audits, remediates or blocks is a property of its mechanism, not of its classification.

**Why it matters**: the shortcut "grant = authorization / deny = governance" is intuitive and false. It collapses restriction primitives from the cloud authorization family into G by mistake, and misses that governance intent can be materialised through primitives of either family.

**Anchoring examples**:

- **Restriction primitives in the cloud authorization family** — IAM permission boundaries (AWS), RBAC deny assignments (Azure), IAM deny policies and Principal Access Boundary (GCP) all restrict authorization. None of them is automatically G. Their layer follows the binding: Foundation-owned enterprise-wide restrictions materialise governance intent through cloud authorization (→ G); workload-owned restrictions are workload authorization (→ L4).
- **Governance primitives that restrict** — SCPs, RCPs, Azure Policy deny effects, Organization Policy constraints. These are G because their responsibility is organisational policy over the environment, not because they restrict.

Effect describes what the mechanism does. Classification describes what the binding is responsible for. They are separate.

### 3. Classification and recommended deployment topology are separate questions.

**Rule**: how the model classifies a binding is independent of whether the CSP recommends deploying it that way in practice.

**Why it matters**: CSPs publish deployment guidance driven by operational, security or scaling reasons specific to their platform. That guidance is legitimate and often correct. It does not override or determine the model's classification of the binding.

**Anchoring examples**:

- **Key management deployment guidance** — the model classifies a shared platform key ring as L1 regardless of CSP guidance. Google's current CMEK guidance actively recommends centralised key projects per environment (L1 pattern is natively supported and encouraged). Microsoft's Key Vault guidance strongly favours per-application isolation (L4 pattern is more common in practice). Both are valid materialisations of the model; neither invalidates the L1 classification of a genuine shared platform binding.
- **Delivery convenience vs classification** — tag governance is G by classification. In the GCP portfolio, the tag taxonomy is scaffolded inside the L0 organisation-hierarchy repository for delivery convenience. The classification of tag governance remains G; only the delivery packaging co-locates it with L0 setup.

CSP guidance is deployment topology. The model is classification. Both live at the same time and answer different questions.

### 4. Cloud Authorization and G are distinct architectural planes.

**Rule** (refined formulation, validated across AWS + Azure + GCP):

> *Cloud Authorization determines or constrains the effective access relationship between principals and resources. G expresses and enforces Foundation governance intent over the cloud environment, architectural behaviour, or organisational authorization boundaries. Restrictive effect alone does not determine the architectural plane.*

**Corollary**:

> *Governance intent may be materialised through dedicated governance primitives or, where appropriate, through cloud-authorization primitives. Classification follows the responsibility-bearing binding, not the primitive family or its enforcement effect.*

**Why it matters**: this is the strongest instance of principle 2. The two planes have historically been confused because restrictive primitives exist in both. The distinction is not by effect but by responsibility: cloud authorization decides access; governance expresses organisational policy. A Foundation-owned restriction primitive in the authorization family, imposed to enforce enterprise-wide policy, materialises governance intent through the authorization plane and is classified G. A workload-owned restriction in the same primitive family is workload authorization and classified L4. The primitive family is common; the classification is per binding.

The three views apply this principle consistently. Any future work that reintroduces "restrict = G" or "grant = authorization" as a shortcut breaks the invariant.

### 5. Policy placement follows the narrowest common scope that does not exceed the intended enforcement boundary.

Hierarchical enforcement mechanisms (organisation-level policies, IAM bindings, hierarchical firewall policies, tag policies, and equivalents) attach at levels of the resource tree and propagate downward through inheritance. The correct placement is the narrowest scope that contains the resources that must share the control **without extending the control to descendants outside the intent**.

Broader placement is justified only by genuine commonality. Placing broader for administrative convenience — *"I'll set it once at the top and let inheritance do the rest"* — extends the effective domain of the decision beyond its intent. Narrower placement, repeated across sibling scopes, is not equivalent either: it introduces drift, duplication and inconsistency, and it obscures that a common intent existed.

**Where no common ancestor matches the intended boundary without including unintended descendants**, the control should remain at the narrower scopes where the intent is exact, accepting the duplication as a lesser cost. If the pattern of "no matching ancestor" is structural and recurring, the hierarchy itself may not adequately represent the enforcement intent and should be reconsidered — before the pattern is worked around indefinitely by exceptions or drift.

A diagnostic signal: **recurring or structurally significant exceptions** at scopes below X are evidence that X may be broader than the intended enforcement boundary. Isolated exceptions are legitimate; a pattern of exceptions is not.[^1]

### 6. Inheritance amplifies blast radius.

The higher a control is placed in the hierarchy, the larger the set of resources potentially affected by any error — an overly permissive grant, an overly restrictive deny, an incorrect exception, a mistaken change. This is the **blast radius** of the placement.

Higher placement is not wrong in itself; it is more consequential. A control that genuinely applies universally is correctly placed at Organization scope — that is precisely what Organization scope is for. The error is placing broader than the intent requires, because any subsequent mistake at that placement affects everything within its inheritance scope, regardless of whether the mechanism reaches individual resources directly or stops at an intermediate container.

Failure modes as typical consequences (not exhaustive):

- **Over-permissive placement** typically increases unauthorised-access and exposure risk. Because cloud environments generally default to no-access, a broad grant near the top is especially consequential.
- **Over-restrictive placement** typically increases availability and operational risk, and may also *disable security capabilities* (blocking logging, telemetry, security scanning, key rotation, incident response, updates). A mis-placed restriction is not automatically the "safer error"; it can degrade security posture as much as a mis-placed grant.

Ceiling / filter mechanisms (for example AWS SCPs) do not grant on their own: a permissive SCP such as `FullAWSAccess` keeps the ceiling open so that IAM within accounts can still grant permissions; it does not by itself authorise anything. AWS evaluates the SCP chain — an Allow must be present along Root → OU → Account, IAM must additionally grant, and any applicable Deny prevails. Over-placement of a filter therefore also amplifies blast radius, through a different evaluation semantic that is per-CSP.

**Together these two principles turn the hierarchy from an organisational diagram into a deliberate architecture of controlled inheritance.** Classification identifies sets that share characteristics; the hierarchy converts those sets into structural scopes; placement selects the scope that matches the intent; inheritance propagates the control within that scope; awareness of blast radius disciplines placement upward and downward; per-mechanism exceptions refine at narrower scopes where the semantic allows.

**The discipline is universal across CSPs; the mechanics are not.** All hierarchical CSPs — AWS (Organizations, IAM), GCP (Organization Policy Service, IAM), Azure (Azure Policy, RBAC) — inherit downward and require the same placement discipline. Their attach-point ranges differ (in AWS and GCP the hierarchical governance mechanism stops at container level — Account / Project; in Azure the same assignment model spans Management Group through to individual Resource), and their default states and evaluation semantics differ (ceiling-vs-grant, first-match-vs-deny-overrides-allow, additive-vs-authoritative). **This document deliberately does not prescribe universal evaluation-precedence rules** (Allow-over-Deny, first-match-wins, additive-vs-authoritative) — those diverge per mechanism per CSP and belong to the corresponding CSP view or ADR.[^2]

---

## The operational test per binding

Any classification question in this model resolves to three questions applied to a specific binding:

1. **What responsibility does this binding materialise?** (Not what the product does — what this specific binding is doing.)
2. **Who owns it, and at what scope?** (Foundation team or workload team; general-purpose / reusable scope or known-consumer / workload-specific scope.)
3. **What lifecycle or trigger causes it to exist or change?** (Foundation cadence — infrequent, deliberate, wide impact — or workload cadence — frequent, per-team, narrow impact — or a specific trigger such as an onboarding or consumer request.)

The three answers place the binding in L0, L1, L2, L3, L4 or G. **Scope and trigger are load-bearing discriminators**, especially between L2, L3 and L4: the same network fabric material (owned by Foundation with a Foundation lifecycle) is L2 as general-purpose reusable capability and L3 as a consumer-specific attachment triggered by an onboarding request. Losing scope or trigger from the test collapses that distinction.

If the three answers do not converge on one layer, treat it as evidence that the unit of analysis is still composite. Decompose the binding into its constituent responsibility-bearing bindings and apply the test to each.

**Applied to a Foundation-owned KMS platform key ring in a security project** (GCP example, transferable):
1. Responsibility: providing a workload-consumable encryption key baseline. → Responsibility within L1 Security Services functional domain (per `layer-model.md`).
2. Ownership: security/platform team. → Foundation.
3. Lifecycle: infrequent, deliberate, wide impact. → Foundation cadence.
→ **L1**.

**Applied to a per-workload Key Vault in a workload subscription** (Azure example, transferable):
1. Responsibility: encrypting the workload's own data. → Security Services functional domain, workload-scoped materialisation.
2. Ownership: workload team.
3. Lifecycle: workload cadence.
→ Fails L1(c) (not reusable across workload domains). **Not L1.** Failing the L1 qualification test is not itself a routing rule to another Layer: the resulting classification is not determined by the L1 failure and must be resolved from the binding's own responsibility, ownership, scope, lifecycle and trigger under the Global Model.

**Applied to a Foundation-owned IAM permission boundary applied to a class of platform roles** (AWS example, transferable):
1. Responsibility: enforcing an enterprise-wide restriction on what those roles can be granted. → Governance intent over authorization.
2. Ownership: Foundation.
3. Lifecycle: Foundation cadence.
→ **G** (governance intent materialised through a cloud authorization primitive — see principle 4).

The test is intentionally minimal. Principles 1-4 are what guarantee it produces the right answer.

---

## Four-concept identity discipline (condensed)

Identity is the most frequently mis-classified concern in the model, in every CSP. The four-concept discipline forces separation:

- **Identity source** — the directory or IdP that authenticates principals. **External dependency of the model, not L1**. Administrative ownership does not change its conceptual nature.
- **Cloud authorization** — the family of primitives that determine or constrain effective access. Includes both grant primitives and restriction primitives (allow / deny / PAB / permission boundaries / RBAC role and deny assignments). **No fixed layer**; classified per binding.
- **Workload identity** — the identity presented by a workload to obtain permissions (service accounts, managed identities, workload identity federation, pod identity mechanisms). **Typically L4**; Foundation-published patterns for reuse may be L1.
- **Governance constraints** — dedicated governance primitives (Organization Policy / SCPs / RCPs / Azure Policy), and Foundation-owned bindings in the cloud authorization family that materialise governance intent (see principle 4).

**Warning against the shared-mechanism collapse**: identity, authorization, workload identity and governance constraints in every CSP attach at overlapping scopes — the same hierarchy nodes, the same principal graphs. Sharing an attachment mechanism does not collapse the responsibilities into a single layer. Each concept is classified by its own responsibility per axiom 2.

The three CSP views apply this discipline. Any recurrence of "identity → L1" as a monolithic mapping breaks the invariant.

---

## Landing Zone as composition

A Landing Zone in this model is **not a layer**. It is a composition of several layers producing a governed environment ready to receive workloads.

**Structural argument**:

A Landing Zone contains L0 + L1 + L2 + L3 + G participating simultaneously, and receives L4. No single layer accounts for it; therefore it cannot be a layer by construction.

**What Landing Zone composes**:

- **L0** — administrative placement of accounts/subscriptions/projects into the hierarchy, and the vending mechanism that produces them.
- **L1** — consumable baselines the environment relies on (DNS, observability, IAM patterns, KMS platform key material) enrolled or attached.
- **L2** — the network fabric materialisation and its perimeter (whichever topology the case selects).
- **L3** — consumer-specific enablement: attachment of the environment to the network fabric, DNS zone associations, egress path enforcement, endpoint scaffolding.
- **G** — foundational guardrails applied at day 1 plus the mechanism for evolving guardrails over time.
- **L4** — received, not composed. Workload teams deploy L4 into the prepared environment.

**Terminology and scope in this model**: Landing Zone is composition principle. Cloud Foundation is the responsibility scope (L0–L3 + G); a Landing Zone is a delivered composition of that scope prepared for a workload class plus the seat for L4. Each CSP uses "Landing Zone" with its own semantics — AWS monolithic (Control Tower's whole multi-account environment), Microsoft subdividing Platform LZ vs Application LZ, Google equating "landing zone = cloud foundation"; the model keeps its own definition and the three views document each CSP's usage. CSP-branded starter kits (Control Tower / LZA / CFF) orchestrate the composition rather than being the composition itself — see the next section.

---

## Cross-layer orchestration is not layer fusion

Several CSP mechanisms automate the composition of multiple layers in a single procedural flow: **AWS Control Tower**, **Azure Landing Zone Accelerator (Enterprise-Scale)**, and **GCP Cloud Foundation Fabric**. Each of them, in one automated run, produces L0 setup + G foundational controls + partial L1 baselines, and prepares subsequent L3 attachment.

**The orchestration is not classification**. Each step the orchestrator runs remains classified by its own responsibility per axiom 2:

- Creating an account / subscription / project → L0.
- Applying baseline SCPs / Azure Policy / Organization Policy → G.
- Enrolling the new account into the Foundation-published reusable log-ingestion capability → L1.
- Publishing a Foundation-owned reusable workforce-access or federation pattern → L1 pattern; the external identity source itself remains outside L1.
- Attaching the new environment to the network fabric → L3.

The fact that a single Terraform module, a wizard, or a control-plane workflow runs these steps together is a delivery convenience. It does not fuse layers. Any classification derived from "what the orchestrator does as a unit" is a category error; decompose the orchestrator into the steps it runs and classify each per the operational test above.

The same applies to any bespoke vending or onboarding workflow the reader may build. Automation composes layers; it does not merge them.

---

## Applying the framework to a new case

The framework is designed to be applied by the reader to any binding, product, pattern or service — including ones that did not exist when this document was written.

**Method**:

1. Identify **the binding**, not the product. A single product may participate in several bindings within the same architecture.
2. Apply the operational test: responsibility, ownership + scope, lifecycle / trigger.
3. If the answers converge on one layer, that is the classification.
4. If they do not converge on one layer, treat it as evidence that the unit of analysis is still composite. Decompose into its constituent responsibility-bearing bindings and apply the test to each. Composition of independently classified bindings is legitimate; the model's analytical method requires decomposing until responsibilities separate cleanly.
5. Cross-check against the four classification principles:
   - Are you classifying by product name? (Principle 1 violation.)
   - Are you classifying by whether the mechanism grants or restricts? (Principle 2 violation.)
   - Are you conflating CSP deployment guidance with model classification? (Principle 3 violation.)
   - Are you treating a restriction primitive from the cloud authorization family as automatically G? (Principle 4 violation.)

When applying to a novel pattern, decompose into responsibility + ownership + scope + lifecycle / trigger first. The five layers plus G cover the responsibility space of Cloud Foundation as I define it; a new layer would require a genuinely new architectural responsibility that none of the existing layers absorbs, with the burden of proof on the new layer.

---

## Where to go next

- `layer-model.md` — the model this document composes.
- `views/aws-view.md`, `views/azure-view.md`, `views/gcp-view.md` — CSP-specific validations and interpretations that anchored every principle in this chapter.
- `implementations.md` — index of the portfolio repositories that materialise these compositions in real code.

---

## References

[^1]: **NIST SP 800-53 Rev. 5**, AC-6 (Least Privilege — assign authorisations at the narrowest scope consistent with intent). Anchors the placement discipline behind principle 5; the specific narrowest-common-scope formulation and the exceptions diagnostic are the model's own. https://csrc.nist.gov/pubs/sp/800/53/r5/upd1/final

[^2]: **NIST SP 800-207 — Zero Trust Architecture**, §2.1 (Tenets — least privilege enforced per session and per resource rather than by ambient scope). Complementary CSP-native evaluation semantics: **AWS Well-Architected Framework, Security Pillar — Permissions management** https://docs.aws.amazon.com/wellarchitected/latest/security-pillar/permissions-management.html; **AWS Organizations documentation — SCP evaluation** https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps_evaluation.html; **Google Cloud — Organization Policy Service overview** (hierarchical inheritance and evaluation) https://cloud.google.com/resource-manager/docs/organization-policy/overview; **Microsoft — Azure Policy assignment structure** https://learn.microsoft.com/en-us/azure/governance/policy/concepts/assignment-structure. NIST anchors the underlying least-privilege-as-continuous-discipline principle behind principle 6; the CSP references document how the per-CSP evaluation mechanics differ. https://csrc.nist.gov/pubs/sp/800/207/final

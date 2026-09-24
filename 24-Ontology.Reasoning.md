# Reasoning — Ontology — Bane's Lab

> Every algorithm grammar is an instance of the derivation loop, which has ten stages, each on one reasoning axis, joined by transitions that sequence, gate or…

Canonical: https://banes-lab.com/ontology/reasoning

# The Ontology

The ontology is a queryable canon of software architecture. It holds every principle with its relations and its repair, every term with its definition, every algorithm with its contract, the reasoning that derives them, the layers they live in and how every tension between them is resolved, and every reference from one record to another is a link.

# Reasoning

576 of 576 shown

## Sections

- [The derivation loop](#reason-loop-derivation-loop)
- [The substrate](#the-substrate)
- [The reasoning layers](#the-reasoning-layers)
- [The axes](#the-axes)
- [The nodes](#the-nodes)
- [The mathematics](#the-mathematics)
- [The dimensions](#the-dimensions)
- [The lenses](#the-lenses)
- [The modes](#the-modes)
- [The representations](#the-representations)
- [The pattern types](#the-pattern-types)
- [The models](#the-models)
- [The universal axes](#the-universal-axes)
- [The test surfaces](#the-test-surfaces)
- [The techniques](#the-techniques)
- [The invariants](#the-invariants)
- [The uncovered cells](#the-uncovered-cells)
- [The maps](#the-maps)
- [The groundings](#the-groundings)

## The derivation loop

Every algorithm grammar is an instance of the derivation loop, which has ten stages, each on one reasoning axis, joined by transitions that sequence, gate or refute back. Each stage is listed with the contracts that run at it and the records it grounds, and the traversal is taught in [the loop](09-Methodology.Start#the-loop) on the methodology page.

Relations diagram

The derivation loop with its gates.

```mermaid
flowchart TB
n_orient["orient · ontology"]
n_intent["intent · teleology"]
n_see["see · analysis"]
n_derive["derive · reasoning"]
n_project["project · reasoning"]
n_act["act · formalisation"]
n_constrain["constrain · teleology"]
n_verify["verify · verification"]
n_commit["commit · representation"]
n_terminate["terminate · termination"]
n_orient --> n_intent
n_intent -- tel-priority --> n_see
n_see --> n_derive
n_derive --> n_project
n_project --> n_act
n_act --> n_constrain
n_constrain --> n_verify
n_verify -.-> n_derive
n_verify --> n_commit
n_commit --> n_terminate
n_terminate --> n_orient
```

### orient

- Axis: [ontology](24-Ontology.Reasoning#reason-axis-ontology)

Details

Contracts
[Evidence-Before-Generation](23-Ontology.Algorithms#algo-evidence-before-generation), [Semantic Operation Boundary](23-Ontology.Algorithms#algo-semantic-operation-boundary), [Capability Profile](23-Ontology.Algorithms#algo-capability-profile), [Domain Cache Validation](23-Ontology.Algorithms#algo-domain-cache-validation), [Scope Extraction](23-Ontology.Algorithms#algo-scope-extraction), [Domain Knowledge Base](23-Ontology.Algorithms#algo-domain-knowledge-base), [DSL Compliance Loading](23-Ontology.Algorithms#algo-dsl-compliance-loading), [Workspace Configuration Discovery](23-Ontology.Algorithms#algo-workspace-configuration-discovery), [Runtime-Neutral Automation Boundary](23-Ontology.Algorithms#algo-runtime-neutral-automation-boundary), [Capability Degradation](23-Ontology.Algorithms#algo-capability-degradation), [Automation Opportunity Detection](23-Ontology.Algorithms#algo-automation-opportunity-detection), [Runtime-Agnostic Adapter Boundary](23-Ontology.Algorithms#algo-runtime-agnostic-adapter-boundary), [Capability Disclosure](23-Ontology.Algorithms#algo-capability-disclosure), [Iterative Variation Discovery](23-Ontology.Algorithms#algo-iterative-variation-discovery), [Detection Registry](23-Ontology.Algorithms#algo-detection-registry), [Orientation Stage](23-Ontology.Algorithms#algo-orientation-stage), [Authoritative Source Loading](23-Ontology.Algorithms#algo-authoritative-source-loading), [Trust Anchor](23-Ontology.Algorithms#algo-trust-anchor), [Intent & Directionality Normalization](23-Ontology.Algorithms#algo-intent-directionality-normalization), [Skeptical Context Acquisition](23-Ontology.Algorithms#algo-skeptical-context-acquisition), [Dynamic Discovery Pattern Generation](23-Ontology.Algorithms#algo-dynamic-discovery-pattern-generation), [Context Initialization](23-Ontology.Algorithms#algo-context-initialization), [Trust Anchor Declaration](23-Ontology.Algorithms#algo-trust-anchor-declaration), [Profile Compose](23-Ontology.Algorithms#algo-profile-compose), [Seed Composition](23-Ontology.Algorithms#algo-seed-composition), [PAG Document Declaration](23-Ontology.Algorithms#algo-pag-document-declaration), [Analysis Workspace](23-Ontology.Algorithms#algo-analysis-workspace), [Registry Baseline](23-Ontology.Algorithms#algo-registry-baseline), [Taxonomy Jurisdiction](23-Ontology.Algorithms#algo-taxonomy-jurisdiction), [Coverage Workspace](23-Ontology.Algorithms#algo-coverage-workspace)

### intent

- Axis: [teleology](24-Ontology.Reasoning#reason-axis-teleology)

Details

Contracts
[Adaptive Phase Boundary](23-Ontology.Algorithms#algo-adaptive-phase-boundary), [Static-to-Dynamic Readiness](23-Ontology.Algorithms#algo-static-to-dynamic-readiness), [Automation Priority Ordering](23-Ontology.Algorithms#algo-automation-priority-ordering), [Canonical Variation Selection](23-Ontology.Algorithms#algo-canonical-variation-selection), [Developer Decision Gate](23-Ontology.Algorithms#algo-developer-decision-gate), [Teleological Intent Gate](23-Ontology.Algorithms#algo-teleological-intent-gate), [Severity-Ordered Remediation](23-Ontology.Algorithms#algo-severity-ordered-remediation), [Anti-Pattern Priority Matrix](23-Ontology.Algorithms#algo-anti-pattern-priority-matrix), [Reshape Risk Priority](23-Ontology.Algorithms#algo-reshape-risk-priority), [Coverage Risk Prioritisation](23-Ontology.Algorithms#algo-coverage-risk-prioritisation)

### see

- Axis: [analysis](24-Ontology.Reasoning#reason-axis-analysis)

Details

Contracts
[Non-Destructive Domain Investigation](23-Ontology.Algorithms#algo-non-destructive-domain-investigation), [Risk Complexity Reversibility](23-Ontology.Algorithms#algo-risk-complexity-reversibility), [Existing Pattern Extraction](23-Ontology.Algorithms#algo-existing-pattern-extraction), [Knowledge Documentation Relevance](23-Ontology.Algorithms#algo-knowledge-documentation-relevance), [Breaking Point Calculation](23-Ontology.Algorithms#algo-breaking-point-calculation), [Convention Strength Analysis](23-Ontology.Algorithms#algo-convention-strength-analysis), [Scalability Projection](23-Ontology.Algorithms#algo-scalability-projection), [Research Guidance](23-Ontology.Algorithms#algo-research-guidance), [Tool Calibration](23-Ontology.Algorithms#algo-tool-calibration), [PAG Keyword Ontology](23-Ontology.Algorithms#algo-pag-keyword-ontology), [Compliance Gap](23-Ontology.Algorithms#algo-compliance-gap), [Semantic Domain Partitioning](23-Ontology.Algorithms#algo-semantic-domain-partitioning), [Behavioral Signature Extraction](23-Ontology.Algorithms#algo-behavioral-signature-extraction), [Cross-Class Pattern Detection](23-Ontology.Algorithms#algo-cross-class-pattern-detection), [Behavioral Inconsistency](23-Ontology.Algorithms#algo-behavioral-inconsistency), [Sequential Chain Duplication](23-Ontology.Algorithms#algo-sequential-chain-duplication), [Temporal Coupling Detection](23-Ontology.Algorithms#algo-temporal-coupling-detection), [Relational Graph Duplication](23-Ontology.Algorithms#algo-relational-graph-duplication), [Causal Wiring Duplication](23-Ontology.Algorithms#algo-causal-wiring-duplication), [Anomaly Outlier Detection](23-Ontology.Algorithms#algo-anomaly-outlier-detection), [Conceptual Duplication Detection](23-Ontology.Algorithms#algo-conceptual-duplication-detection), [Fractal Scale Duplication](23-Ontology.Algorithms#algo-fractal-scale-duplication), [Path Role Walk](23-Ontology.Algorithms#algo-path-role-walk), [Surface Grid Walk](23-Ontology.Algorithms#algo-surface-grid-walk)

### derive

- Axis: [reasoning](24-Ontology.Reasoning#reason-axis-reasoning)

Details

Contracts
[Principle Extraction](23-Ontology.Algorithms#algo-principle-extraction), [Hybrid Workflow Orchestration](23-Ontology.Algorithms#algo-hybrid-workflow-orchestration), [Context Forking Configuration](23-Ontology.Algorithms#algo-context-forking-configuration), [Verb-Based Execution Classification](23-Ontology.Algorithms#algo-verb-based-execution-classification), [Workflow Type Document Selection](23-Ontology.Algorithms#algo-workflow-type-document-selection), [Workflow Principles Mapping](23-Ontology.Algorithms#algo-workflow-principles-mapping), [Intentional Static Separation](23-Ontology.Algorithms#algo-intentional-static-separation), [Extension Interface Discovery](23-Ontology.Algorithms#algo-extension-interface-discovery), [Pattern Classification](23-Ontology.Algorithms#algo-pattern-classification), [Refactor Intent Classification](23-Ontology.Algorithms#algo-refactor-intent-classification), [Architecture Compliance Targeting](23-Ontology.Algorithms#algo-architecture-compliance-targeting), [Existing Solution Conflict](23-Ontology.Algorithms#algo-existing-solution-conflict), [Planning Stage](23-Ontology.Algorithms#algo-planning-stage), [Principle Activation](23-Ontology.Algorithms#algo-principle-activation), [Protocol Semantic Selection](23-Ontology.Algorithms#algo-protocol-semantic-selection), [Violation Classification](23-Ontology.Algorithms#algo-violation-classification), [PAG Ambiguity Reduction](23-Ontology.Algorithms#algo-pag-ambiguity-reduction), [Anti-Pattern Classification](23-Ontology.Algorithms#algo-anti-pattern-classification), [Abstraction Boundary Principle](23-Ontology.Algorithms#algo-abstraction-boundary-principle), [Base-Class Candidate Selection](23-Ontology.Algorithms#algo-base-class-candidate-selection), [Canonical Config Resolution](23-Ontology.Algorithms#algo-canonical-config-resolution), [Concern Classification](23-Ontology.Algorithms#algo-concern-classification), [Uncovered Gap Derivation](23-Ontology.Algorithms#algo-uncovered-gap-derivation)

### project

- Axis: [reasoning](24-Ontology.Reasoning#reason-axis-reasoning)

Details

Contracts
[Phase Validation Requirement](23-Ontology.Algorithms#algo-phase-validation-requirement), [Validation Strategy Composition](23-Ontology.Algorithms#algo-validation-strategy-composition), [Agent Sequence Definition](23-Ontology.Algorithms#algo-agent-sequence-definition), [Four-Dimensional Agent Graph](23-Ontology.Algorithms#algo-four-dimensional-agent-graph), [Performance-Aware Discovery Design](23-Ontology.Algorithms#algo-performance-aware-discovery-design), [Dynamic Extension Architecture](23-Ontology.Algorithms#algo-dynamic-extension-architecture), [Migration Action Mapping](23-Ontology.Algorithms#algo-migration-action-mapping), [Atomic Refactor Phase](23-Ontology.Algorithms#algo-atomic-refactor-phase), [Phase Decomposition](23-Ontology.Algorithms#algo-phase-decomposition), [Four-Dimensional Phase Graph](23-Ontology.Algorithms#algo-four-dimensional-phase-graph), [Dependency Linearization](23-Ontology.Algorithms#algo-dependency-linearization), [Severity Assignment](23-Ontology.Algorithms#algo-severity-assignment), [Loop Class Labeling](23-Ontology.Algorithms#algo-loop-class-labeling), [PAG Node Decomposition](23-Ontology.Algorithms#algo-pag-node-decomposition), [PAG Structure Declaration](23-Ontology.Algorithms#algo-pag-coordination-construct), [Concrete-vs-Abstract Responsibility Split](23-Ontology.Algorithms#algo-concrete-vs-abstract-responsibility-split), [Template Method Lifecycle](23-Ontology.Algorithms#algo-template-method-lifecycle), [Migration Ordering](23-Ontology.Algorithms#algo-migration-ordering), [Stage Ordering](23-Ontology.Algorithms#algo-stage-ordering), [Name Projection](23-Ontology.Algorithms#algo-name-projection), [Technique and Invariant Selection](23-Ontology.Algorithms#algo-technique-invariant-selection)

### act

- Axis: [formalisation](24-Ontology.Reasoning#reason-axis-formalisation)

Details

Contracts
[Portable Contract Composition](23-Ontology.Algorithms#algo-portable-contract-composition), [Adapter Rendering](23-Ontology.Algorithms#algo-adapter-rendering), [File Modification Recovery](23-Ontology.Algorithms#algo-agent-workflow-file-modification-recovery), [Shared Document Workspace](23-Ontology.Algorithms#algo-shared-document-workspace), [Agent Document Responsibility](23-Ontology.Algorithms#algo-agent-document-responsibility), [Agent Activation Invocation](23-Ontology.Algorithms#algo-agent-activation-invocation), [Parallel Batch Execution](23-Ontology.Algorithms#algo-parallel-batch-execution), [Sequential Agent Execution](23-Ontology.Algorithms#algo-sequential-agent-execution), [Handoff Signal](23-Ontology.Algorithms#algo-handoff-signal), [Orchestrator Action](23-Ontology.Algorithms#algo-orchestrator-action), [Workflow Coordination Sequence](23-Ontology.Algorithms#algo-workflow-coordination-sequence), [Workflow Recovery Loop](23-Ontology.Algorithms#algo-workflow-recovery-loop), [Checklist Integration](23-Ontology.Algorithms#algo-checklist-integration), [Phase Documentation Template](23-Ontology.Algorithms#algo-phase-documentation-template), [Capability Invocation Protocol](23-Ontology.Algorithms#algo-capability-invocation-protocol), [Centralized Reference Resolver](23-Ontology.Algorithms#algo-centralized-reference-resolver), [Cache Invalidation Strategy](23-Ontology.Algorithms#algo-cache-invalidation-strategy), [Manual Fallback Preservation](23-Ontology.Algorithms#algo-manual-fallback-preservation), [Dynamic Failure Isolation](23-Ontology.Algorithms#algo-dynamic-failure-isolation), [Entry Point Migration](23-Ontology.Algorithms#algo-entry-point-migration), [Knowledge Capture](23-Ontology.Algorithms#algo-knowledge-capture), [Replacement Refactor](23-Ontology.Algorithms#algo-replacement-refactor), [Rollback-Centered Execution](23-Ontology.Algorithms#algo-rollback-centered-execution), [Compilation Stage](23-Ontology.Algorithms#algo-compilation-stage), [Codebase Pattern Enforcement](23-Ontology.Algorithms#algo-codebase-pattern-enforcement), [Verb Template Binding](23-Ontology.Algorithms#algo-verb-template-binding), [Task Atomization](23-Ontology.Algorithms#algo-task-atomization), [Ripple Chain Analysis](23-Ontology.Algorithms#algo-ripple-chain-analysis), [Validator Coverage](23-Ontology.Algorithms#algo-validator-coverage), [Structured Observability Context](23-Ontology.Algorithms#algo-structured-observability-context), [Cross-Cutting Surface Coverage](23-Ontology.Algorithms#algo-cross-cutting-surface-coverage), [Legacy Elimination](23-Ontology.Algorithms#algo-legacy-elimination), [Hierarchical Numbering](23-Ontology.Algorithms#algo-hierarchical-numbering), [File-Scoped Fix](23-Ontology.Algorithms#algo-file-scoped-fix), [File Limit Remediation](23-Ontology.Algorithms#algo-file-limit-remediation), [Import Boundary Remediation](23-Ontology.Algorithms#algo-import-boundary-remediation), [Naming Convention Remediation](23-Ontology.Algorithms#algo-naming-convention-remediation), [Base-Class Compliance Remediation](23-Ontology.Algorithms#algo-base-class-compliance-remediation), [CSS Token Remediation](23-Ontology.Algorithms#algo-css-token-remediation), [DOM Factory Remediation](23-Ontology.Algorithms#algo-dom-factory-remediation), [Console Usage Remediation](23-Ontology.Algorithms#algo-console-usage-remediation), [Lifecycle Symmetry Remediation](23-Ontology.Algorithms#algo-lifecycle-symmetry-remediation), [Stylelint Post-Fix](23-Ontology.Algorithms#algo-stylelint-post-fix), [File Modification Recovery](23-Ontology.Algorithms#algo-file-modification-recovery), [Defensive String Normalization](23-Ontology.Algorithms#algo-defensive-string-normalization), [Safe Arithmetic Contract](23-Ontology.Algorithms#algo-safe-arithmetic-contract), [Recursion Control](23-Ontology.Algorithms#algo-recursion-control), [Advanced Tool Escalation](23-Ontology.Algorithms#algo-advanced-tool-escalation), [Idempotent Merge](23-Ontology.Algorithms#algo-idempotent-merge), [Deterministic Merge Core](23-Ontology.Algorithms#algo-deterministic-merge-core), [Persistence Fork](23-Ontology.Algorithms#algo-persistence-fork), [Composed Turn Contract](23-Ontology.Algorithms#algo-composed-turn-contract), [PAG Explicit Control Flow](23-Ontology.Algorithms#algo-pag-explicit-control-flow), [PAG Semantic Operation](23-Ontology.Algorithms#algo-pag-tool-invocation), [Base Schematic Composition](23-Ontology.Algorithms#algo-base-schematic-composition), [Backup-Verified Migration](23-Ontology.Algorithms#algo-backup-verified-migration), [Registry Regeneration](23-Ontology.Algorithms#algo-registry-regeneration), [Anti-Reintroduction Gate](23-Ontology.Algorithms#algo-anti-reintroduction-gate), [Comment Normalization Remediation](23-Ontology.Algorithms#algo-comment-normalization-remediation), [Custom-Rule Derivation](23-Ontology.Algorithms#algo-custom-rule-derivation), [Container Reshape](23-Ontology.Algorithms#algo-container-reshape), [Test Authoring](23-Ontology.Algorithms#algo-test-authoring)

### constrain

- Axis: [teleology](24-Ontology.Reasoning#reason-axis-teleology)

Details

Contracts
[Creation History Collision](23-Ontology.Algorithms#algo-creation-history-collision), [Replacement Safety](23-Ontology.Algorithms#algo-replacement-safety), [Automation Operation Mode](23-Ontology.Algorithms#algo-automation-operation-mode), [Operation Mode Gating](23-Ontology.Algorithms#algo-operation-mode-gating), [Admissibility Constraint Gate](23-Ontology.Algorithms#algo-admissibility-constraint-stage), [Phase-Separated Execution](23-Ontology.Algorithms#algo-phase-separated-execution), [Boundary Reconciliation](23-Ontology.Algorithms#algo-boundary-reconciliation), [PAG Invariant Record](23-Ontology.Algorithms#algo-pag-constraint-boundary), [Vocabulary Admission Gate](23-Ontology.Algorithms#algo-vocabulary-admission-gate)

Grounds
[Governed Autonomous Plan Loop](23-Ontology.Algorithms#algo-governed-autonomous-plan-loop)

### verify

- Axis: [verification](24-Ontology.Reasoning#reason-axis-verification)

Details

Contracts
[Semantic Compliance Validation](23-Ontology.Algorithms#algo-semantic-compliance-validation), [Evidence Grounding Validation](23-Ontology.Algorithms#algo-evidence-grounding-validation), [Algorithmic Embodiment Validation](23-Ontology.Algorithms#algo-algorithmic-embodiment-validation), [Workflow Validation Gate](23-Ontology.Algorithms#algo-workflow-validation-gate), [Measured-vs-Estimated Validation](23-Ontology.Algorithms#algo-measured-vs-estimated-validation), [Architecture Validation Before Persistence](23-Ontology.Algorithms#algo-architecture-validation-before-persistence), [Additive Debt Gate](23-Ontology.Algorithms#algo-additive-debt-gate), [Pattern-Specific Validation](23-Ontology.Algorithms#algo-pattern-specific-validation), [Zero-Duplication Verification](23-Ontology.Algorithms#algo-zero-duplication-verification), [Validation Score](23-Ontology.Algorithms#algo-validation-score), [Validation Stage](23-Ontology.Algorithms#algo-validation-stage), [Semantic Debt Policy](23-Ontology.Algorithms#algo-semantic-debt-policy), [Evidence-Based Claim Verification](23-Ontology.Algorithms#algo-evidence-based-claim-verification), [Validation Suite Battery](23-Ontology.Algorithms#algo-validation-suite-battery), [Repair Stage](23-Ontology.Algorithms#algo-repair-stage), [Bounded Repair Loop](23-Ontology.Algorithms#algo-bounded-repair-loop), [Severity Failure Routing](23-Ontology.Algorithms#algo-severity-failure-routing), [Verification Loop](23-Ontology.Algorithms#algo-verification-loop), [Verification Execution](23-Ontology.Algorithms#algo-verification-execution), [Reverification Gate](23-Ontology.Algorithms#algo-reverification-gate), [Evidence-Gated Claim Verification](23-Ontology.Algorithms#algo-evidence-gated-claim-verification), [Environment Capability Verification](23-Ontology.Algorithms#algo-environment-capability-verification), [Behavioral Self-Test](23-Ontology.Algorithms#algo-behavioral-self-test), [Adversarial Input Testing](23-Ontology.Algorithms#algo-adversarial-input-testing), [Recursive Self-Verification](23-Ontology.Algorithms#algo-recursive-self-verification), [Plan Phase Verification](23-Ontology.Algorithms#algo-plan-phase-verification), [Delta Capture](23-Ontology.Algorithms#algo-delta-capture), [Mode Contract Validation](23-Ontology.Algorithms#algo-mode-contract-validation), [PAG Handoff Gate](23-Ontology.Algorithms#algo-pag-validation-gate), [Anti-Pattern Elimination Verification](23-Ontology.Algorithms#algo-anti-pattern-elimination-verification), [Distillation Metrics](23-Ontology.Algorithms#algo-distillation-metrics), [Machine Verdict Derivation](23-Ontology.Algorithms#algo-machine-verdict-derivation), [Discovery Verification](23-Ontology.Algorithms#algo-discovery-verification), [Evidence Verdict](23-Ontology.Algorithms#algo-evidence-verdict)

### commit

- Axis: [representation](24-Ontology.Reasoning#reason-axis-representation)

Details

Contracts
[Audit Artifact](23-Ontology.Algorithms#algo-audit-artifact), [Final Generation Report](23-Ontology.Algorithms#algo-final-generation-report), [Template Assembly](23-Ontology.Algorithms#algo-template-assembly), [Automation Session Report](23-Ontology.Algorithms#algo-automation-session-report), [Centralization Report](23-Ontology.Algorithms#algo-centralization-report), [Rendering Stage](23-Ontology.Algorithms#algo-rendering-stage), [Checklist Output Rendering](23-Ontology.Algorithms#algo-checklist-output-rendering), [Partial Success Reporting](23-Ontology.Algorithms#algo-partial-success-reporting), [Completion Report](23-Ontology.Algorithms#algo-completion-report), [Investigation Report](23-Ontology.Algorithms#algo-investigation-report), [Action Log](23-Ontology.Algorithms#algo-action-log), [Living Plan State](23-Ontology.Algorithms#algo-living-plan-state), [Version Provenance](23-Ontology.Algorithms#algo-version-provenance), [Versioned Turn Provenance](23-Ontology.Algorithms#algo-versioned-turn-provenance), [Pattern Distillation History](23-Ontology.Algorithms#algo-pattern-distillation-history), [Taxonomy Ledger](23-Ontology.Algorithms#algo-taxonomy-ledger), [Coverage Ledger](23-Ontology.Algorithms#algo-coverage-ledger)

### terminate

- Axis: [termination](24-Ontology.Reasoning#reason-axis-termination)

Details

Contracts
[Agent Generation Completion](23-Ontology.Algorithms#algo-agent-generation-completion), [First-Time Initiation](23-Ontology.Algorithms#algo-first-time-initiation), [Automation Completion Status](23-Ontology.Algorithms#algo-automation-completion-status), [Completion Truthfulness](23-Ontology.Algorithms#algo-completion-truthfulness), [Explicit Termination](23-Ontology.Algorithms#algo-explicit-termination), [Early Success Exit](23-Ontology.Algorithms#algo-early-success-exit), [Iteration Bound](23-Ontology.Algorithms#algo-iteration-bound), [Validation Gate](23-Ontology.Algorithms#algo-validation-gate), [Phase Close Gate](23-Ontology.Algorithms#algo-phase-close-gate), [PAG Well-Formedness Validation](23-Ontology.Algorithms#algo-pag-well-formedness-validation), [Completion Truthfulness](23-Ontology.Algorithms#algo-pattern-distillation-completion-truthfulness), [Bounded Cascade Termination](23-Ontology.Algorithms#algo-bounded-cascade-termination), [Taxonomy Completion](23-Ontology.Algorithms#algo-taxonomy-completion), [Coverage Completion](23-Ontology.Algorithms#algo-coverage-completion)

### orient → intent

Details

[orient](24-Ontology.Reasoning#stage-orient) → [intent](24-Ontology.Reasoning#stage-intent) · Transition: sequences

### intent → see

Details

[intent](24-Ontology.Reasoning#stage-intent) → [see](24-Ontology.Reasoning#stage-see) · Transition: gates · Gate: tel-priority · On fail: redirect

### see → derive

Details

[see](24-Ontology.Reasoning#stage-see) → [derive](24-Ontology.Reasoning#stage-derive) · Transition: sequences

### derive → project

Details

[derive](24-Ontology.Reasoning#stage-derive) → [project](24-Ontology.Reasoning#stage-project) · Transition: sequences

### project → act

Details

[project](24-Ontology.Reasoning#stage-project) → [act](24-Ontology.Reasoning#stage-act) · Transition: sequences

### act → constrain

Details

[act](24-Ontology.Reasoning#stage-act) → [constrain](24-Ontology.Reasoning#stage-constrain) · Transition: sequences

### constrain → verify

Details

[constrain](24-Ontology.Reasoning#stage-constrain) → [verify](24-Ontology.Reasoning#stage-verify) · Transition: sequences

### verify → derive

Details

[verify](24-Ontology.Reasoning#stage-verify) → [derive](24-Ontology.Reasoning#stage-derive) · Transition: refutes-back · Gate: ver-evidence · On fail: derive

### verify → commit

Details

[verify](24-Ontology.Reasoning#stage-verify) → [commit](24-Ontology.Reasoning#stage-commit) · Transition: sequences

### commit → terminate

Details

[commit](24-Ontology.Reasoning#stage-commit) → [terminate](24-Ontology.Reasoning#stage-terminate) · Transition: sequences

### terminate → orient

Details

[terminate](24-Ontology.Reasoning#stage-terminate) → [orient](24-Ontology.Reasoning#stage-orient) · Transition: sequences · Gate: ter-stop · On pass: stop

## The substrate

Beneath the loop lies the generative substrate, meaning the cycle every node passes through, the recursion that turns emergence back into a new difference, and the math types each node yields.

Recursion · [emergence](24-Ontology.Reasoning#reason-substrate-node-emergence) → [difference](24-Ontology.Reasoning#reason-substrate-node-difference)

Relations diagram

The substrate cycle and its recursion.

```mermaid
flowchart LR
n_existence["existence"]
n_difference["difference"]
n_relation["relation"]
n_structure["structure"]
n_transformation["transformation"]
n_constraint["constraint"]
n_emergence["emergence"]
n_existence --> n_difference
n_difference --> n_relation
n_relation --> n_structure
n_structure --> n_transformation
n_transformation --> n_constraint
n_constraint --> n_emergence
n_emergence -.-> n_difference
```

### Existence

- Layer: [substrate](24-Ontology.Reasoning#reason-layer-substrate)
- Math type: [set-theory](24-Ontology.Reasoning#reason-math-type-set-theory)

Details

Math types
[set-theory](24-Ontology.Reasoning#reason-math-type-set-theory)

### Difference

- Layer: [substrate](24-Ontology.Reasoning#reason-layer-substrate)
- Math type: [logic](24-Ontology.Reasoning#reason-math-type-logic)

Details

Math types
[logic](24-Ontology.Reasoning#reason-math-type-logic)

### Relation

- Layer: [substrate](24-Ontology.Reasoning#reason-layer-substrate)
- Math type: [graph](24-Ontology.Reasoning#reason-math-type-graph)

Details

Math types
[graph](24-Ontology.Reasoning#reason-math-type-graph), [category-theory](24-Ontology.Reasoning#reason-math-domain-category-theory)

### Structure

- Layer: [substrate](24-Ontology.Reasoning#reason-layer-substrate)
- Math type: [algebra](24-Ontology.Reasoning#reason-math-type-algebra)

Details

Math types
[algebra](24-Ontology.Reasoning#reason-math-type-algebra)

### Transformation

- Layer: [substrate](24-Ontology.Reasoning#reason-layer-substrate)
- Math type: [analysis](24-Ontology.Reasoning#reason-math-type-analysis)

Details

Math types
[analysis](24-Ontology.Reasoning#reason-math-type-analysis)

### Constraint

- Layer: [substrate](24-Ontology.Reasoning#reason-layer-substrate)
- Math type: [optimisation](24-Ontology.Reasoning#reason-math-type-optimisation)

Details

Math types
[optimisation](24-Ontology.Reasoning#reason-math-type-optimisation)

### Invariant

- Layer: [substrate](24-Ontology.Reasoning#reason-layer-substrate)
- Math type: [topology](24-Ontology.Reasoning#reason-math-type-topology)

Details

Math types
[topology](24-Ontology.Reasoning#reason-math-type-topology), symmetry

### Information

- Layer: [substrate](24-Ontology.Reasoning#reason-layer-substrate)
- Math type: [information-theory](24-Ontology.Reasoning#reason-math-type-information-theory)

Details

Math types
[information-theory](24-Ontology.Reasoning#reason-math-type-information-theory)

### Procedure

- Layer: [substrate](24-Ontology.Reasoning#reason-layer-substrate)
- Math type: [computation](24-Ontology.Reasoning#reason-math-type-computation)

Details

Math types
[computation](24-Ontology.Reasoning#reason-math-type-computation)

### Emergence

- Layer: [substrate](24-Ontology.Reasoning#reason-layer-substrate)
- Math type: [dynamical-systems](24-Ontology.Reasoning#reason-math-type-dynamical-systems)

Details

Math types
[dynamical-systems](24-Ontology.Reasoning#reason-math-type-dynamical-systems), [complexity](24-Ontology.Reasoning#reason-lens-complexity)

## The reasoning layers

The reasoning axes are arranged on these layers, each listed with the question it answers and the axes it holds.

### Substrate

Details

Question
How does anything come to be?

### Epistemic

Details

Question
How is it known?

Axes
[ontology](24-Ontology.Reasoning#reason-axis-ontology), [analysis](24-Ontology.Reasoning#reason-axis-analysis), [reasoning](24-Ontology.Reasoning#reason-axis-reasoning), [representation](24-Ontology.Reasoning#reason-axis-representation), [formalisation](24-Ontology.Reasoning#reason-axis-formalisation)

### Conative

Details

Question
What is worth doing?

Axes
[teleology](24-Ontology.Reasoning#reason-axis-teleology)

### Evaluative

Details

Question
Is it right, and is it done?

Axes
[verification](24-Ontology.Reasoning#reason-axis-verification), [termination](24-Ontology.Reasoning#reason-axis-termination)

## The axes

Each reasoning axis is a typed, terminating question on one layer, listed with the nodes a run may select on it and the contracts positioned on it.

### ontology

- Layer: [epistemic](24-Ontology.Reasoning#reason-layer-epistemic)
- Mandatory: when-relevant
- Math type: [set-theory](24-Ontology.Reasoning#reason-math-type-set-theory)
- Selectable: yes

Details

Question
What is it?

Nodes
[ont-identity](24-Ontology.Reasoning#reason-node-ont-identity), [ont-composition](24-Ontology.Reasoning#reason-node-ont-composition), [ont-structure](24-Ontology.Reasoning#reason-node-ont-structure), [ont-relation](24-Ontology.Reasoning#reason-node-ont-relation), [ont-space](24-Ontology.Reasoning#reason-node-ont-space), [ont-time](24-Ontology.Reasoning#reason-node-ont-time), [ont-state](24-Ontology.Reasoning#reason-node-ont-state), [ont-change](24-Ontology.Reasoning#reason-node-ont-change), [ont-behaviour](24-Ontology.Reasoning#reason-node-ont-behaviour), [ont-function](24-Ontology.Reasoning#reason-node-ont-function), [ont-cause](24-Ontology.Reasoning#reason-node-ont-cause), [ont-meaning](24-Ontology.Reasoning#reason-node-ont-meaning), [ont-scale](24-Ontology.Reasoning#reason-node-ont-scale), [ont-probability](24-Ontology.Reasoning#reason-node-ont-probability), [ont-novelty](24-Ontology.Reasoning#reason-node-ont-novelty)

Contracts
[Evidence-Before-Generation](23-Ontology.Algorithms#algo-evidence-before-generation), [Semantic Operation Boundary](23-Ontology.Algorithms#algo-semantic-operation-boundary), [Capability Profile](23-Ontology.Algorithms#algo-capability-profile), [Domain Cache Validation](23-Ontology.Algorithms#algo-domain-cache-validation), [Scope Extraction](23-Ontology.Algorithms#algo-scope-extraction), [Domain Knowledge Base](23-Ontology.Algorithms#algo-domain-knowledge-base), [DSL Compliance Loading](23-Ontology.Algorithms#algo-dsl-compliance-loading), [Workspace Configuration Discovery](23-Ontology.Algorithms#algo-workspace-configuration-discovery), [Runtime-Neutral Automation Boundary](23-Ontology.Algorithms#algo-runtime-neutral-automation-boundary), [Capability Degradation](23-Ontology.Algorithms#algo-capability-degradation), [Automation Opportunity Detection](23-Ontology.Algorithms#algo-automation-opportunity-detection), [Runtime-Agnostic Adapter Boundary](23-Ontology.Algorithms#algo-runtime-agnostic-adapter-boundary), [Capability Disclosure](23-Ontology.Algorithms#algo-capability-disclosure), [Iterative Variation Discovery](23-Ontology.Algorithms#algo-iterative-variation-discovery), [Detection Registry](23-Ontology.Algorithms#algo-detection-registry), [Orientation Stage](23-Ontology.Algorithms#algo-orientation-stage), [Authoritative Source Loading](23-Ontology.Algorithms#algo-authoritative-source-loading), [Trust Anchor](23-Ontology.Algorithms#algo-trust-anchor), [Intent & Directionality Normalization](23-Ontology.Algorithms#algo-intent-directionality-normalization), [Skeptical Context Acquisition](23-Ontology.Algorithms#algo-skeptical-context-acquisition), [Dynamic Discovery Pattern Generation](23-Ontology.Algorithms#algo-dynamic-discovery-pattern-generation), [Context Initialization](23-Ontology.Algorithms#algo-context-initialization), [Trust Anchor Declaration](23-Ontology.Algorithms#algo-trust-anchor-declaration), [Profile Compose](23-Ontology.Algorithms#algo-profile-compose), [Seed Composition](23-Ontology.Algorithms#algo-seed-composition), [PAG Document Declaration](23-Ontology.Algorithms#algo-pag-document-declaration), [Analysis Workspace](23-Ontology.Algorithms#algo-analysis-workspace), [Registry Baseline](23-Ontology.Algorithms#algo-registry-baseline), [Taxonomy Jurisdiction](23-Ontology.Algorithms#algo-taxonomy-jurisdiction), [Coverage Workspace](23-Ontology.Algorithms#algo-coverage-workspace)

### analysis

- Layer: [epistemic](24-Ontology.Reasoning#reason-layer-epistemic)
- Mandatory: when-relevant
- Math type: [graph](24-Ontology.Reasoning#reason-math-type-graph)
- Selectable: yes

Details

Question
How is it to be seen?

Nodes
[ana-structural](24-Ontology.Reasoning#reason-node-ana-structural), [ana-temporal](24-Ontology.Reasoning#reason-node-ana-temporal), [ana-spatial](24-Ontology.Reasoning#reason-node-ana-spatial), [ana-statistical](24-Ontology.Reasoning#reason-node-ana-statistical), [ana-frequency](24-Ontology.Reasoning#reason-node-ana-frequency), [ana-sequential](24-Ontology.Reasoning#reason-node-ana-sequential), [ana-relational](24-Ontology.Reasoning#reason-node-ana-relational), [ana-behavioural](24-Ontology.Reasoning#reason-node-ana-behavioural), [ana-functional](24-Ontology.Reasoning#reason-node-ana-functional), [ana-semantic](24-Ontology.Reasoning#reason-node-ana-semantic), [ana-causal](24-Ontology.Reasoning#reason-node-ana-causal), [ana-predictive](24-Ontology.Reasoning#reason-node-ana-predictive), [ana-anomaly](24-Ontology.Reasoning#reason-node-ana-anomaly), [ana-evolutionary](24-Ontology.Reasoning#reason-node-ana-evolutionary), [ana-fractal](24-Ontology.Reasoning#reason-node-ana-fractal)

Contracts
[Non-Destructive Domain Investigation](23-Ontology.Algorithms#algo-non-destructive-domain-investigation), [Risk Complexity Reversibility](23-Ontology.Algorithms#algo-risk-complexity-reversibility), [Existing Pattern Extraction](23-Ontology.Algorithms#algo-existing-pattern-extraction), [Knowledge Documentation Relevance](23-Ontology.Algorithms#algo-knowledge-documentation-relevance), [Breaking Point Calculation](23-Ontology.Algorithms#algo-breaking-point-calculation), [Convention Strength Analysis](23-Ontology.Algorithms#algo-convention-strength-analysis), [Scalability Projection](23-Ontology.Algorithms#algo-scalability-projection), [Research Guidance](23-Ontology.Algorithms#algo-research-guidance), [Tool Calibration](23-Ontology.Algorithms#algo-tool-calibration), [PAG Keyword Ontology](23-Ontology.Algorithms#algo-pag-keyword-ontology), [Compliance Gap](23-Ontology.Algorithms#algo-compliance-gap), [Semantic Domain Partitioning](23-Ontology.Algorithms#algo-semantic-domain-partitioning), [Behavioral Signature Extraction](23-Ontology.Algorithms#algo-behavioral-signature-extraction), [Cross-Class Pattern Detection](23-Ontology.Algorithms#algo-cross-class-pattern-detection), [Behavioral Inconsistency](23-Ontology.Algorithms#algo-behavioral-inconsistency), [Sequential Chain Duplication](23-Ontology.Algorithms#algo-sequential-chain-duplication), [Temporal Coupling Detection](23-Ontology.Algorithms#algo-temporal-coupling-detection), [Relational Graph Duplication](23-Ontology.Algorithms#algo-relational-graph-duplication), [Causal Wiring Duplication](23-Ontology.Algorithms#algo-causal-wiring-duplication), [Anomaly Outlier Detection](23-Ontology.Algorithms#algo-anomaly-outlier-detection), [Conceptual Duplication Detection](23-Ontology.Algorithms#algo-conceptual-duplication-detection), [Fractal Scale Duplication](23-Ontology.Algorithms#algo-fractal-scale-duplication), [Path Role Walk](23-Ontology.Algorithms#algo-path-role-walk), [Surface Grid Walk](23-Ontology.Algorithms#algo-surface-grid-walk)

### reasoning

- Layer: [epistemic](24-Ontology.Reasoning#reason-layer-epistemic)
- Mandatory: when-relevant
- Math type: [logic](24-Ontology.Reasoning#reason-math-type-logic)
- Selectable: yes

Details

Question
Why, and what follows?

Nodes
[rea-observation](24-Ontology.Reasoning#reason-node-rea-observation), [rea-description](24-Ontology.Reasoning#reason-node-rea-description), [rea-comparison](24-Ontology.Reasoning#reason-node-rea-comparison), [rea-classification](24-Ontology.Reasoning#reason-node-rea-classification), [rea-explanation](24-Ontology.Reasoning#reason-node-rea-explanation), [rea-prediction](24-Ontology.Reasoning#reason-node-rea-prediction), [rea-intervention](24-Ontology.Reasoning#reason-node-rea-intervention), [rea-creation](24-Ontology.Reasoning#reason-node-rea-creation), [rea-reflection](24-Ontology.Reasoning#reason-node-rea-reflection)

Contracts
[Principle Extraction](23-Ontology.Algorithms#algo-principle-extraction), [Phase Validation Requirement](23-Ontology.Algorithms#algo-phase-validation-requirement), [Validation Strategy Composition](23-Ontology.Algorithms#algo-validation-strategy-composition), [Hybrid Workflow Orchestration](23-Ontology.Algorithms#algo-hybrid-workflow-orchestration), [Context Forking Configuration](23-Ontology.Algorithms#algo-context-forking-configuration), [Verb-Based Execution Classification](23-Ontology.Algorithms#algo-verb-based-execution-classification), [Workflow Type Document Selection](23-Ontology.Algorithms#algo-workflow-type-document-selection), [Agent Sequence Definition](23-Ontology.Algorithms#algo-agent-sequence-definition), [Four-Dimensional Agent Graph](23-Ontology.Algorithms#algo-four-dimensional-agent-graph), [Workflow Principles Mapping](23-Ontology.Algorithms#algo-workflow-principles-mapping), [Intentional Static Separation](23-Ontology.Algorithms#algo-intentional-static-separation), [Extension Interface Discovery](23-Ontology.Algorithms#algo-extension-interface-discovery), [Performance-Aware Discovery Design](23-Ontology.Algorithms#algo-performance-aware-discovery-design), [Dynamic Extension Architecture](23-Ontology.Algorithms#algo-dynamic-extension-architecture), [Pattern Classification](23-Ontology.Algorithms#algo-pattern-classification), [Refactor Intent Classification](23-Ontology.Algorithms#algo-refactor-intent-classification), [Architecture Compliance Targeting](23-Ontology.Algorithms#algo-architecture-compliance-targeting), [Existing Solution Conflict](23-Ontology.Algorithms#algo-existing-solution-conflict), [Migration Action Mapping](23-Ontology.Algorithms#algo-migration-action-mapping), [Atomic Refactor Phase](23-Ontology.Algorithms#algo-atomic-refactor-phase), [Planning Stage](23-Ontology.Algorithms#algo-planning-stage), [Principle Activation](23-Ontology.Algorithms#algo-principle-activation), [Protocol Semantic Selection](23-Ontology.Algorithms#algo-protocol-semantic-selection), [Phase Decomposition](23-Ontology.Algorithms#algo-phase-decomposition), [Four-Dimensional Phase Graph](23-Ontology.Algorithms#algo-four-dimensional-phase-graph), [Dependency Linearization](23-Ontology.Algorithms#algo-dependency-linearization), [Severity Assignment](23-Ontology.Algorithms#algo-severity-assignment), [Loop Class Labeling](23-Ontology.Algorithms#algo-loop-class-labeling), [Violation Classification](23-Ontology.Algorithms#algo-violation-classification), [PAG Node Decomposition](23-Ontology.Algorithms#algo-pag-node-decomposition), [PAG Structure Declaration](23-Ontology.Algorithms#algo-pag-coordination-construct), [PAG Ambiguity Reduction](23-Ontology.Algorithms#algo-pag-ambiguity-reduction), [Anti-Pattern Classification](23-Ontology.Algorithms#algo-anti-pattern-classification), [Abstraction Boundary Principle](23-Ontology.Algorithms#algo-abstraction-boundary-principle), [Base-Class Candidate Selection](23-Ontology.Algorithms#algo-base-class-candidate-selection), [Concrete-vs-Abstract Responsibility Split](23-Ontology.Algorithms#algo-concrete-vs-abstract-responsibility-split), [Template Method Lifecycle](23-Ontology.Algorithms#algo-template-method-lifecycle), [Migration Ordering](23-Ontology.Algorithms#algo-migration-ordering), [Canonical Config Resolution](23-Ontology.Algorithms#algo-canonical-config-resolution), [Stage Ordering](23-Ontology.Algorithms#algo-stage-ordering), [Concern Classification](23-Ontology.Algorithms#algo-concern-classification), [Name Projection](23-Ontology.Algorithms#algo-name-projection), [Uncovered Gap Derivation](23-Ontology.Algorithms#algo-uncovered-gap-derivation), [Technique and Invariant Selection](23-Ontology.Algorithms#algo-technique-invariant-selection)

### representation

- Layer: [epistemic](24-Ontology.Reasoning#reason-layer-epistemic)
- Mandatory: when-relevant
- Math type: [information-theory](24-Ontology.Reasoning#reason-math-type-information-theory)
- Selectable: yes

Details

Question
How is it encoded?

Nodes
[rep-symbolic](24-Ontology.Reasoning#reason-node-rep-symbolic), [rep-numerical](24-Ontology.Reasoning#reason-node-rep-numerical), [rep-geometric](24-Ontology.Reasoning#reason-node-rep-geometric), [rep-topological](24-Ontology.Reasoning#reason-node-rep-topological), [rep-information-theoretic](24-Ontology.Reasoning#reason-node-rep-information-theoretic), [rep-probabilistic](24-Ontology.Reasoning#reason-node-rep-probabilistic), [rep-dynamical](24-Ontology.Reasoning#reason-node-rep-dynamical), [rep-computational](24-Ontology.Reasoning#reason-node-rep-computational)

Contracts
[Audit Artifact](23-Ontology.Algorithms#algo-audit-artifact), [Final Generation Report](23-Ontology.Algorithms#algo-final-generation-report), [Template Assembly](23-Ontology.Algorithms#algo-template-assembly), [Automation Session Report](23-Ontology.Algorithms#algo-automation-session-report), [Centralization Report](23-Ontology.Algorithms#algo-centralization-report), [Rendering Stage](23-Ontology.Algorithms#algo-rendering-stage), [Checklist Output Rendering](23-Ontology.Algorithms#algo-checklist-output-rendering), [Partial Success Reporting](23-Ontology.Algorithms#algo-partial-success-reporting), [Completion Report](23-Ontology.Algorithms#algo-completion-report), [Investigation Report](23-Ontology.Algorithms#algo-investigation-report), [Action Log](23-Ontology.Algorithms#algo-action-log), [Living Plan State](23-Ontology.Algorithms#algo-living-plan-state), [Version Provenance](23-Ontology.Algorithms#algo-version-provenance), [Versioned Turn Provenance](23-Ontology.Algorithms#algo-versioned-turn-provenance), [Pattern Distillation History](23-Ontology.Algorithms#algo-pattern-distillation-history), [Taxonomy Ledger](23-Ontology.Algorithms#algo-taxonomy-ledger), [Coverage Ledger](23-Ontology.Algorithms#algo-coverage-ledger)

### formalisation

- Layer: [epistemic](24-Ontology.Reasoning#reason-layer-epistemic)
- Mandatory: when-relevant
- Math type: [computation](24-Ontology.Reasoning#reason-math-type-computation)
- Selectable: yes

Details

Question
What does it resolve to?

Nodes
[for-existence](24-Ontology.Reasoning#reason-node-for-existence), [for-structure](24-Ontology.Reasoning#reason-node-for-structure), [for-relation](24-Ontology.Reasoning#reason-node-for-relation), [for-space](24-Ontology.Reasoning#reason-node-for-space), [for-transformation](24-Ontology.Reasoning#reason-node-for-transformation), [for-invariance](24-Ontology.Reasoning#reason-node-for-invariance), [for-uncertainty](24-Ontology.Reasoning#reason-node-for-uncertainty), [for-computation](24-Ontology.Reasoning#reason-node-for-computation), [for-abstraction](24-Ontology.Reasoning#reason-node-for-abstraction), [for-creation](24-Ontology.Reasoning#reason-node-for-creation), [for-absence](24-Ontology.Reasoning#reason-node-for-absence)

Contracts
[Portable Contract Composition](23-Ontology.Algorithms#algo-portable-contract-composition), [Adapter Rendering](23-Ontology.Algorithms#algo-adapter-rendering), [File Modification Recovery](23-Ontology.Algorithms#algo-agent-workflow-file-modification-recovery), [Shared Document Workspace](23-Ontology.Algorithms#algo-shared-document-workspace), [Agent Document Responsibility](23-Ontology.Algorithms#algo-agent-document-responsibility), [Agent Activation Invocation](23-Ontology.Algorithms#algo-agent-activation-invocation), [Parallel Batch Execution](23-Ontology.Algorithms#algo-parallel-batch-execution), [Sequential Agent Execution](23-Ontology.Algorithms#algo-sequential-agent-execution), [Handoff Signal](23-Ontology.Algorithms#algo-handoff-signal), [Orchestrator Action](23-Ontology.Algorithms#algo-orchestrator-action), [Workflow Coordination Sequence](23-Ontology.Algorithms#algo-workflow-coordination-sequence), [Workflow Recovery Loop](23-Ontology.Algorithms#algo-workflow-recovery-loop), [Checklist Integration](23-Ontology.Algorithms#algo-checklist-integration), [Phase Documentation Template](23-Ontology.Algorithms#algo-phase-documentation-template), [Capability Invocation Protocol](23-Ontology.Algorithms#algo-capability-invocation-protocol), [Centralized Reference Resolver](23-Ontology.Algorithms#algo-centralized-reference-resolver), [Cache Invalidation Strategy](23-Ontology.Algorithms#algo-cache-invalidation-strategy), [Manual Fallback Preservation](23-Ontology.Algorithms#algo-manual-fallback-preservation), [Dynamic Failure Isolation](23-Ontology.Algorithms#algo-dynamic-failure-isolation), [Entry Point Migration](23-Ontology.Algorithms#algo-entry-point-migration), [Knowledge Capture](23-Ontology.Algorithms#algo-knowledge-capture), [Replacement Refactor](23-Ontology.Algorithms#algo-replacement-refactor), [Rollback-Centered Execution](23-Ontology.Algorithms#algo-rollback-centered-execution), [Compilation Stage](23-Ontology.Algorithms#algo-compilation-stage), [Codebase Pattern Enforcement](23-Ontology.Algorithms#algo-codebase-pattern-enforcement), [Verb Template Binding](23-Ontology.Algorithms#algo-verb-template-binding), [Task Atomization](23-Ontology.Algorithms#algo-task-atomization), [Ripple Chain Analysis](23-Ontology.Algorithms#algo-ripple-chain-analysis), [Validator Coverage](23-Ontology.Algorithms#algo-validator-coverage), [Structured Observability Context](23-Ontology.Algorithms#algo-structured-observability-context), [Cross-Cutting Surface Coverage](23-Ontology.Algorithms#algo-cross-cutting-surface-coverage), [Legacy Elimination](23-Ontology.Algorithms#algo-legacy-elimination), [Hierarchical Numbering](23-Ontology.Algorithms#algo-hierarchical-numbering), [File-Scoped Fix](23-Ontology.Algorithms#algo-file-scoped-fix), [File Limit Remediation](23-Ontology.Algorithms#algo-file-limit-remediation), [Import Boundary Remediation](23-Ontology.Algorithms#algo-import-boundary-remediation), [Naming Convention Remediation](23-Ontology.Algorithms#algo-naming-convention-remediation), [Base-Class Compliance Remediation](23-Ontology.Algorithms#algo-base-class-compliance-remediation), [CSS Token Remediation](23-Ontology.Algorithms#algo-css-token-remediation), [DOM Factory Remediation](23-Ontology.Algorithms#algo-dom-factory-remediation), [Console Usage Remediation](23-Ontology.Algorithms#algo-console-usage-remediation), [Lifecycle Symmetry Remediation](23-Ontology.Algorithms#algo-lifecycle-symmetry-remediation), [Stylelint Post-Fix](23-Ontology.Algorithms#algo-stylelint-post-fix), [File Modification Recovery](23-Ontology.Algorithms#algo-file-modification-recovery), [Defensive String Normalization](23-Ontology.Algorithms#algo-defensive-string-normalization), [Safe Arithmetic Contract](23-Ontology.Algorithms#algo-safe-arithmetic-contract), [Recursion Control](23-Ontology.Algorithms#algo-recursion-control), [Advanced Tool Escalation](23-Ontology.Algorithms#algo-advanced-tool-escalation), [Idempotent Merge](23-Ontology.Algorithms#algo-idempotent-merge), [Deterministic Merge Core](23-Ontology.Algorithms#algo-deterministic-merge-core), [Persistence Fork](23-Ontology.Algorithms#algo-persistence-fork), [Composed Turn Contract](23-Ontology.Algorithms#algo-composed-turn-contract), [PAG Explicit Control Flow](23-Ontology.Algorithms#algo-pag-explicit-control-flow), [PAG Semantic Operation](23-Ontology.Algorithms#algo-pag-tool-invocation), [Base Schematic Composition](23-Ontology.Algorithms#algo-base-schematic-composition), [Backup-Verified Migration](23-Ontology.Algorithms#algo-backup-verified-migration), [Registry Regeneration](23-Ontology.Algorithms#algo-registry-regeneration), [Anti-Reintroduction Gate](23-Ontology.Algorithms#algo-anti-reintroduction-gate), [Comment Normalization Remediation](23-Ontology.Algorithms#algo-comment-normalization-remediation), [Custom-Rule Derivation](23-Ontology.Algorithms#algo-custom-rule-derivation), [Container Reshape](23-Ontology.Algorithms#algo-container-reshape), [Test Authoring](23-Ontology.Algorithms#algo-test-authoring)

### teleology

- Layer: [conative](24-Ontology.Reasoning#reason-layer-conative)
- Mandatory: always
- Math type: [optimisation](24-Ontology.Reasoning#reason-math-type-optimisation)
- Selectable: no

Details

Question
What is it for?

Nodes
[tel-objective](24-Ontology.Reasoning#reason-node-tel-objective), [tel-utility](24-Ontology.Reasoning#reason-node-tel-utility), [tel-cost](24-Ontology.Reasoning#reason-node-tel-cost), [tel-priority](24-Ontology.Reasoning#reason-node-tel-priority)

Contracts
[Creation History Collision](23-Ontology.Algorithms#algo-creation-history-collision), [Adaptive Phase Boundary](23-Ontology.Algorithms#algo-adaptive-phase-boundary), [Replacement Safety](23-Ontology.Algorithms#algo-replacement-safety), [Static-to-Dynamic Readiness](23-Ontology.Algorithms#algo-static-to-dynamic-readiness), [Automation Operation Mode](23-Ontology.Algorithms#algo-automation-operation-mode), [Automation Priority Ordering](23-Ontology.Algorithms#algo-automation-priority-ordering), [Operation Mode Gating](23-Ontology.Algorithms#algo-operation-mode-gating), [Canonical Variation Selection](23-Ontology.Algorithms#algo-canonical-variation-selection), [Developer Decision Gate](23-Ontology.Algorithms#algo-developer-decision-gate), [Teleological Intent Gate](23-Ontology.Algorithms#algo-teleological-intent-gate), [Admissibility Constraint Gate](23-Ontology.Algorithms#algo-admissibility-constraint-stage), [Severity-Ordered Remediation](23-Ontology.Algorithms#algo-severity-ordered-remediation), [Phase-Separated Execution](23-Ontology.Algorithms#algo-phase-separated-execution), [Boundary Reconciliation](23-Ontology.Algorithms#algo-boundary-reconciliation), [PAG Invariant Record](23-Ontology.Algorithms#algo-pag-constraint-boundary), [Anti-Pattern Priority Matrix](23-Ontology.Algorithms#algo-anti-pattern-priority-matrix), [Reshape Risk Priority](23-Ontology.Algorithms#algo-reshape-risk-priority), [Vocabulary Admission Gate](23-Ontology.Algorithms#algo-vocabulary-admission-gate), [Coverage Risk Prioritisation](23-Ontology.Algorithms#algo-coverage-risk-prioritisation)

### verification

- Layer: [evaluative](24-Ontology.Reasoning#reason-layer-evaluative)
- Mandatory: always
- Math type: [logic](24-Ontology.Reasoning#reason-math-type-logic)
- Selectable: no

Details

Question
Is it real?

Nodes
[ver-evidence](24-Ontology.Reasoning#reason-node-ver-evidence), [ver-ground-truth](24-Ontology.Reasoning#reason-node-ver-ground-truth), [ver-falsification](24-Ontology.Reasoning#reason-node-ver-falsification), [ver-confidence](24-Ontology.Reasoning#reason-node-ver-confidence), [ver-refutation](24-Ontology.Reasoning#reason-node-ver-refutation), [ver-population](24-Ontology.Reasoning#reason-node-ver-population), [ver-freshness](24-Ontology.Reasoning#reason-node-ver-freshness), [ver-standing](24-Ontology.Reasoning#reason-node-ver-standing), [ver-refusal](24-Ontology.Reasoning#reason-node-ver-refusal)

Contracts
[Semantic Compliance Validation](23-Ontology.Algorithms#algo-semantic-compliance-validation), [Evidence Grounding Validation](23-Ontology.Algorithms#algo-evidence-grounding-validation), [Algorithmic Embodiment Validation](23-Ontology.Algorithms#algo-algorithmic-embodiment-validation), [Workflow Validation Gate](23-Ontology.Algorithms#algo-workflow-validation-gate), [Measured-vs-Estimated Validation](23-Ontology.Algorithms#algo-measured-vs-estimated-validation), [Architecture Validation Before Persistence](23-Ontology.Algorithms#algo-architecture-validation-before-persistence), [Additive Debt Gate](23-Ontology.Algorithms#algo-additive-debt-gate), [Pattern-Specific Validation](23-Ontology.Algorithms#algo-pattern-specific-validation), [Zero-Duplication Verification](23-Ontology.Algorithms#algo-zero-duplication-verification), [Validation Score](23-Ontology.Algorithms#algo-validation-score), [Validation Stage](23-Ontology.Algorithms#algo-validation-stage), [Semantic Debt Policy](23-Ontology.Algorithms#algo-semantic-debt-policy), [Evidence-Based Claim Verification](23-Ontology.Algorithms#algo-evidence-based-claim-verification), [Validation Suite Battery](23-Ontology.Algorithms#algo-validation-suite-battery), [Repair Stage](23-Ontology.Algorithms#algo-repair-stage), [Bounded Repair Loop](23-Ontology.Algorithms#algo-bounded-repair-loop), [Severity Failure Routing](23-Ontology.Algorithms#algo-severity-failure-routing), [Verification Loop](23-Ontology.Algorithms#algo-verification-loop), [Verification Execution](23-Ontology.Algorithms#algo-verification-execution), [Reverification Gate](23-Ontology.Algorithms#algo-reverification-gate), [Evidence-Gated Claim Verification](23-Ontology.Algorithms#algo-evidence-gated-claim-verification), [Environment Capability Verification](23-Ontology.Algorithms#algo-environment-capability-verification), [Behavioral Self-Test](23-Ontology.Algorithms#algo-behavioral-self-test), [Adversarial Input Testing](23-Ontology.Algorithms#algo-adversarial-input-testing), [Recursive Self-Verification](23-Ontology.Algorithms#algo-recursive-self-verification), [Plan Phase Verification](23-Ontology.Algorithms#algo-plan-phase-verification), [Delta Capture](23-Ontology.Algorithms#algo-delta-capture), [Mode Contract Validation](23-Ontology.Algorithms#algo-mode-contract-validation), [PAG Handoff Gate](23-Ontology.Algorithms#algo-pag-validation-gate), [Anti-Pattern Elimination Verification](23-Ontology.Algorithms#algo-anti-pattern-elimination-verification), [Distillation Metrics](23-Ontology.Algorithms#algo-distillation-metrics), [Machine Verdict Derivation](23-Ontology.Algorithms#algo-machine-verdict-derivation), [Discovery Verification](23-Ontology.Algorithms#algo-discovery-verification), [Evidence Verdict](23-Ontology.Algorithms#algo-evidence-verdict)

### termination

- Layer: [evaluative](24-Ontology.Reasoning#reason-layer-evaluative)
- Mandatory: always
- Math type: [set-theory](24-Ontology.Reasoning#reason-math-type-set-theory)
- Selectable: no

Details

Question
Is it done?

Nodes
[ter-completion](24-Ontology.Reasoning#reason-node-ter-completion), [ter-saturation](24-Ontology.Reasoning#reason-node-ter-saturation), [ter-diminishing-returns](24-Ontology.Reasoning#reason-node-ter-diminishing-returns), [ter-block](24-Ontology.Reasoning#reason-node-ter-block), [ter-stop](24-Ontology.Reasoning#reason-node-ter-stop), [ter-promotion](24-Ontology.Reasoning#reason-node-ter-promotion), [ter-publication](24-Ontology.Reasoning#reason-node-ter-publication)

Contracts
[Agent Generation Completion](23-Ontology.Algorithms#algo-agent-generation-completion), [First-Time Initiation](23-Ontology.Algorithms#algo-first-time-initiation), [Automation Completion Status](23-Ontology.Algorithms#algo-automation-completion-status), [Completion Truthfulness](23-Ontology.Algorithms#algo-completion-truthfulness), [Explicit Termination](23-Ontology.Algorithms#algo-explicit-termination), [Early Success Exit](23-Ontology.Algorithms#algo-early-success-exit), [Iteration Bound](23-Ontology.Algorithms#algo-iteration-bound), [Validation Gate](23-Ontology.Algorithms#algo-validation-gate), [Phase Close Gate](23-Ontology.Algorithms#algo-phase-close-gate), [PAG Well-Formedness Validation](23-Ontology.Algorithms#algo-pag-well-formedness-validation), [Completion Truthfulness](23-Ontology.Algorithms#algo-pattern-distillation-completion-truthfulness), [Bounded Cascade Termination](23-Ontology.Algorithms#algo-bounded-cascade-termination), [Taxonomy Completion](23-Ontology.Algorithms#algo-taxonomy-completion), [Coverage Completion](23-Ontology.Algorithms#algo-coverage-completion)

## The nodes

Every node on the axes is listed with the concept it resolves to, the question it asks, the math type it yields, the shape of its answer, its decision test and its role, and the surfaces and contracts that ground themselves in it.

### ont-identity

- Axis: [ontology](24-Ontology.Reasoning#reason-axis-ontology)
- Math type: [set-theory](24-Ontology.Reasoning#reason-math-type-set-theory)
- Concept: [identity](24-Ontology.Reasoning#reason-dimension-identity)

Details

### ont-composition

- Axis: [ontology](24-Ontology.Reasoning#reason-axis-ontology)
- Math type: [set-theory](24-Ontology.Reasoning#reason-math-type-set-theory)
- Concept: [composition](24-Ontology.Reasoning#reason-dimension-composition)

Details

### ont-structure

- Axis: [ontology](24-Ontology.Reasoning#reason-axis-ontology)
- Math type: [algebra](24-Ontology.Reasoning#reason-math-type-algebra)
- Concept: [structure](24-Ontology.Reasoning#reason-dimension-structure)

Details

### ont-relation

- Axis: [ontology](24-Ontology.Reasoning#reason-axis-ontology)
- Math type: [graph](24-Ontology.Reasoning#reason-math-type-graph)
- Concept: [relation](24-Ontology.Reasoning#reason-dimension-relation)

Details

### ont-space

- Axis: [ontology](24-Ontology.Reasoning#reason-axis-ontology)
- Math type: [topology](24-Ontology.Reasoning#reason-math-type-topology)
- Concept: [space](24-Ontology.Reasoning#reason-dimension-space)

Details

### ont-time

- Axis: [ontology](24-Ontology.Reasoning#reason-axis-ontology)
- Math type: [analysis](24-Ontology.Reasoning#reason-math-type-analysis)
- Concept: [time](24-Ontology.Reasoning#reason-dimension-time)

Details

### ont-state

- Axis: [ontology](24-Ontology.Reasoning#reason-axis-ontology)
- Math type: [set-theory](24-Ontology.Reasoning#reason-math-type-set-theory)
- Concept: [state](24-Ontology.Reasoning#reason-dimension-state)

Details

### ont-change

- Axis: [ontology](24-Ontology.Reasoning#reason-axis-ontology)
- Math type: [analysis](24-Ontology.Reasoning#reason-math-type-analysis)
- Concept: [change](24-Ontology.Reasoning#reason-dimension-change)

Details

### ont-behaviour

- Axis: [ontology](24-Ontology.Reasoning#reason-axis-ontology)
- Math type: [dynamical-systems](24-Ontology.Reasoning#reason-math-type-dynamical-systems)
- Concept: [behaviour](24-Ontology.Reasoning#reason-dimension-behaviour)

Details

### ont-function

- Axis: [ontology](24-Ontology.Reasoning#reason-axis-ontology)
- Math type: [analysis](24-Ontology.Reasoning#reason-math-type-analysis)
- Concept: [function](24-Ontology.Reasoning#reason-dimension-function)

Details

### ont-cause

- Axis: [ontology](24-Ontology.Reasoning#reason-axis-ontology)
- Math type: [analysis](24-Ontology.Reasoning#reason-math-type-analysis)
- Concept: [cause](24-Ontology.Reasoning#reason-dimension-cause)

Details

### ont-meaning

- Axis: [ontology](24-Ontology.Reasoning#reason-axis-ontology)
- Math type: [logic](24-Ontology.Reasoning#reason-math-type-logic)
- Concept: [meaning](24-Ontology.Reasoning#reason-dimension-meaning)

Details

### ont-scale

- Axis: [ontology](24-Ontology.Reasoning#reason-axis-ontology)
- Math type: [topology](24-Ontology.Reasoning#reason-math-type-topology)
- Concept: [scale](24-Ontology.Reasoning#reason-dimension-scale)

Details

### ont-probability

- Axis: [ontology](24-Ontology.Reasoning#reason-axis-ontology)
- Math type: [probability](24-Ontology.Reasoning#reason-math-type-probability)
- Concept: [probability](24-Ontology.Reasoning#reason-dimension-probability)

Details

### ont-novelty

- Axis: [ontology](24-Ontology.Reasoning#reason-axis-ontology)
- Math type: [probability](24-Ontology.Reasoning#reason-math-type-probability)
- Concept: [novelty](24-Ontology.Reasoning#reason-dimension-novelty)

Details

Grounded by
[Concrete-vs-Abstract Responsibility Split](23-Ontology.Algorithms#algo-concrete-vs-abstract-responsibility-split)

### ana-structural

- Axis: [analysis](24-Ontology.Reasoning#reason-axis-analysis)
- Math type: [algebra](24-Ontology.Reasoning#reason-math-type-algebra)
- Concept: [structural](24-Ontology.Reasoning#reason-lens-structural)

Details

### ana-temporal

- Axis: [analysis](24-Ontology.Reasoning#reason-axis-analysis)
- Math type: [analysis](24-Ontology.Reasoning#reason-math-type-analysis)
- Concept: [temporal](24-Ontology.Reasoning#reason-lens-temporal)

Details

Grounded by
[Temporal Coupling Detection](23-Ontology.Algorithms#algo-temporal-coupling-detection)

### ana-spatial

- Axis: [analysis](24-Ontology.Reasoning#reason-axis-analysis)
- Math type: [topology](24-Ontology.Reasoning#reason-math-type-topology)
- Concept: [spatial](24-Ontology.Reasoning#reason-lens-spatial)

Details

### ana-statistical

- Axis: [analysis](24-Ontology.Reasoning#reason-axis-analysis)
- Math type: [probability](24-Ontology.Reasoning#reason-math-type-probability)
- Concept: [statistical](24-Ontology.Reasoning#reason-lens-statistical)

Details

### ana-frequency

- Axis: [analysis](24-Ontology.Reasoning#reason-axis-analysis)
- Math type: [information-theory](24-Ontology.Reasoning#reason-math-type-information-theory)
- Concept: [frequency](24-Ontology.Reasoning#reason-lens-frequency)

Details

### ana-sequential

- Axis: [analysis](24-Ontology.Reasoning#reason-axis-analysis)
- Math type: [logic](24-Ontology.Reasoning#reason-math-type-logic)
- Concept: [sequential](24-Ontology.Reasoning#reason-lens-sequential)

Details

Grounded by
[Sequential Chain Duplication](23-Ontology.Algorithms#algo-sequential-chain-duplication)

### ana-relational

- Axis: [analysis](24-Ontology.Reasoning#reason-axis-analysis)
- Math type: [graph](24-Ontology.Reasoning#reason-math-type-graph)
- Concept: [relational](24-Ontology.Reasoning#reason-lens-relational)

Details

Grounded by
[Relational Graph Duplication](23-Ontology.Algorithms#algo-relational-graph-duplication)

### ana-behavioural

- Axis: [analysis](24-Ontology.Reasoning#reason-axis-analysis)
- Math type: [dynamical-systems](24-Ontology.Reasoning#reason-math-type-dynamical-systems)
- Concept: [behavioural](24-Ontology.Reasoning#reason-lens-behavioural)

Details

### ana-functional

- Axis: [analysis](24-Ontology.Reasoning#reason-axis-analysis)
- Math type: [analysis](24-Ontology.Reasoning#reason-math-type-analysis)
- Concept: [functional](24-Ontology.Reasoning#reason-lens-functional)

Details

### ana-semantic

- Axis: [analysis](24-Ontology.Reasoning#reason-axis-analysis)
- Math type: [logic](24-Ontology.Reasoning#reason-math-type-logic)
- Concept: [semantic](24-Ontology.Reasoning#reason-lens-semantic)

Details

Grounded by
[Conceptual Duplication Detection](23-Ontology.Algorithms#algo-conceptual-duplication-detection)

### ana-causal

- Axis: [analysis](24-Ontology.Reasoning#reason-axis-analysis)
- Math type: [analysis](24-Ontology.Reasoning#reason-math-type-analysis)
- Concept: [causal](24-Ontology.Reasoning#reason-lens-causal)

Details

Grounded by
[Causal Wiring Duplication](23-Ontology.Algorithms#algo-causal-wiring-duplication)

### ana-predictive

- Axis: [analysis](24-Ontology.Reasoning#reason-axis-analysis)
- Math type: [probability](24-Ontology.Reasoning#reason-math-type-probability)
- Concept: [predictive](24-Ontology.Reasoning#reason-lens-predictive)

Details

### ana-anomaly

- Axis: [analysis](24-Ontology.Reasoning#reason-axis-analysis)
- Math type: [probability](24-Ontology.Reasoning#reason-math-type-probability)
- Concept: [anomaly](24-Ontology.Reasoning#reason-lens-anomaly)

Details

Grounded by
[Anomaly Outlier Detection](23-Ontology.Algorithms#algo-anomaly-outlier-detection)

### ana-evolutionary

- Axis: [analysis](24-Ontology.Reasoning#reason-axis-analysis)
- Math type: [dynamical-systems](24-Ontology.Reasoning#reason-math-type-dynamical-systems)
- Concept: [evolutionary](24-Ontology.Reasoning#reason-lens-evolutionary)

Details

### ana-fractal

- Axis: [analysis](24-Ontology.Reasoning#reason-axis-analysis)
- Math type: [topology](24-Ontology.Reasoning#reason-math-type-topology)
- Concept: [fractal](24-Ontology.Reasoning#reason-lens-fractal)

Details

Grounded by
[Fractal Scale Duplication](23-Ontology.Algorithms#algo-fractal-scale-duplication)

### rea-observation

- Axis: [reasoning](24-Ontology.Reasoning#reason-axis-reasoning)
- Math type: [set-theory](24-Ontology.Reasoning#reason-math-type-set-theory)
- Concept: [observation](24-Ontology.Reasoning#reason-mode-observation)

Details

### rea-description

- Axis: [reasoning](24-Ontology.Reasoning#reason-axis-reasoning)
- Math type: [logic](24-Ontology.Reasoning#reason-math-type-logic)
- Concept: [description](24-Ontology.Reasoning#reason-mode-description)

Details

### rea-comparison

- Axis: [reasoning](24-Ontology.Reasoning#reason-axis-reasoning)
- Math type: [logic](24-Ontology.Reasoning#reason-math-type-logic)
- Concept: [comparison](24-Ontology.Reasoning#reason-mode-comparison)

Details

### rea-classification

- Axis: [reasoning](24-Ontology.Reasoning#reason-axis-reasoning)
- Math type: [set-theory](24-Ontology.Reasoning#reason-math-type-set-theory)
- Concept: [classification](24-Ontology.Reasoning#reason-mode-classification)

Details

### rea-explanation

- Axis: [reasoning](24-Ontology.Reasoning#reason-axis-reasoning)
- Math type: [analysis](24-Ontology.Reasoning#reason-math-type-analysis)
- Concept: [explanation](24-Ontology.Reasoning#reason-mode-explanation)

Details

### rea-prediction

- Axis: [reasoning](24-Ontology.Reasoning#reason-axis-reasoning)
- Math type: [probability](24-Ontology.Reasoning#reason-math-type-probability)
- Concept: [prediction](24-Ontology.Reasoning#reason-mode-prediction)

Details

### rea-intervention

- Axis: [reasoning](24-Ontology.Reasoning#reason-axis-reasoning)
- Math type: [analysis](24-Ontology.Reasoning#reason-math-type-analysis)
- Concept: [intervention](24-Ontology.Reasoning#reason-mode-intervention)

Details

### rea-creation

- Axis: [reasoning](24-Ontology.Reasoning#reason-axis-reasoning)
- Math type: [computation](24-Ontology.Reasoning#reason-math-type-computation)
- Concept: [creation](24-Ontology.Reasoning#reason-mode-creation)

Details

### rea-reflection

- Axis: [reasoning](24-Ontology.Reasoning#reason-axis-reasoning)
- Math type: [topology](24-Ontology.Reasoning#reason-math-type-topology)
- Concept: [reflection](24-Ontology.Reasoning#reason-mode-reflection)

Details

### rep-symbolic

- Axis: [representation](24-Ontology.Reasoning#reason-axis-representation)
- Math type: [algebra](24-Ontology.Reasoning#reason-math-type-algebra)
- Concept: [symbolic](24-Ontology.Reasoning#reason-representation-symbolic)

Details

Question
Is it encoded as equations or notation?

### rep-numerical

- Axis: [representation](24-Ontology.Reasoning#reason-axis-representation)
- Math type: [probability](24-Ontology.Reasoning#reason-math-type-probability)
- Concept: [numerical](24-Ontology.Reasoning#reason-representation-numerical)

Details

Question
Is it encoded as quantities?

### rep-geometric

- Axis: [representation](24-Ontology.Reasoning#reason-axis-representation)
- Math type: [topology](24-Ontology.Reasoning#reason-math-type-topology)
- Concept: [geometric](24-Ontology.Reasoning#reason-representation-geometric)

Details

Question
Is it encoded as shapes or coordinates?

### rep-topological

- Axis: [representation](24-Ontology.Reasoning#reason-axis-representation)
- Math type: [topology](24-Ontology.Reasoning#reason-math-type-topology)
- Concept: [topological](24-Ontology.Reasoning#reason-representation-topological)

Details

Question
Is it encoded as connectivity or continuity?

### rep-information-theoretic

- Axis: [representation](24-Ontology.Reasoning#reason-axis-representation)
- Math type: [information-theory](24-Ontology.Reasoning#reason-math-type-information-theory)
- Concept: [information-theoretic](24-Ontology.Reasoning#reason-representation-information-theoretic)

Details

Question
Is it encoded as entropy or compression?

### rep-probabilistic

- Axis: [representation](24-Ontology.Reasoning#reason-axis-representation)
- Math type: [probability](24-Ontology.Reasoning#reason-math-type-probability)
- Concept: [probabilistic](24-Ontology.Reasoning#reason-representation-probabilistic)

Details

Question
Is it encoded as distributions?

### rep-dynamical

- Axis: [representation](24-Ontology.Reasoning#reason-axis-representation)
- Math type: [dynamical-systems](24-Ontology.Reasoning#reason-math-type-dynamical-systems)
- Concept: [dynamical](24-Ontology.Reasoning#reason-representation-dynamical)

Details

Question
Is it encoded as state transitions?

### rep-computational

- Axis: [representation](24-Ontology.Reasoning#reason-axis-representation)
- Math type: [computation](24-Ontology.Reasoning#reason-math-type-computation)
- Concept: [computational](24-Ontology.Reasoning#reason-representation-computational)

Details

Question
Is it encoded as an algorithm?

### for-existence

- Axis: [formalisation](24-Ontology.Reasoning#reason-axis-formalisation)
- Math type: [set-theory](24-Ontology.Reasoning#reason-math-type-set-theory)

Details

Question
What object exists?

### for-structure

- Axis: [formalisation](24-Ontology.Reasoning#reason-axis-formalisation)
- Math type: [algebra](24-Ontology.Reasoning#reason-math-type-algebra)

Details

Question
What structure holds?

### for-relation

- Axis: [formalisation](24-Ontology.Reasoning#reason-axis-formalisation)
- Math type: [graph](24-Ontology.Reasoning#reason-math-type-graph)

Details

Question
What mapping connects objects?

### for-space

- Axis: [formalisation](24-Ontology.Reasoning#reason-axis-formalisation)
- Math type: [topology](24-Ontology.Reasoning#reason-math-type-topology)

Details

Question
What environment contains them?

### for-transformation

- Axis: [formalisation](24-Ontology.Reasoning#reason-axis-formalisation)
- Math type: [analysis](24-Ontology.Reasoning#reason-math-type-analysis)

Details

Question
What operation applies?

### for-invariance

- Axis: [formalisation](24-Ontology.Reasoning#reason-axis-formalisation)
- Math type: [topology](24-Ontology.Reasoning#reason-math-type-topology)

Details

Question
What is preserved?

### for-uncertainty

- Axis: [formalisation](24-Ontology.Reasoning#reason-axis-formalisation)
- Math type: [probability](24-Ontology.Reasoning#reason-math-type-probability)

Details

Question
What is uncertain?

### for-computation

- Axis: [formalisation](24-Ontology.Reasoning#reason-axis-formalisation)
- Math type: [computation](24-Ontology.Reasoning#reason-math-type-computation)

Details

Question
What is computable?

### for-abstraction

- Axis: [formalisation](24-Ontology.Reasoning#reason-axis-formalisation)
- Math type: [topology](24-Ontology.Reasoning#reason-math-type-topology)

Details

Question
What generalises?

### for-creation

- Axis: [formalisation](24-Ontology.Reasoning#reason-axis-formalisation)
- Math type: [computation](24-Ontology.Reasoning#reason-math-type-computation)

Details

Question
What new structure can emerge?

### for-absence

- Axis: [formalisation](24-Ontology.Reasoning#reason-axis-formalisation)
- Math type: [set-theory](24-Ontology.Reasoning#reason-math-type-set-theory)

Details

Question
What is absent, and is it distinguished from unknown, omitted and zero?

Answer shape
set

Decision test
every absence a later check must distinguish is represented as its own value

### tel-objective

- Axis: [teleology](24-Ontology.Reasoning#reason-axis-teleology)
- Math type: [optimisation](24-Ontology.Reasoning#reason-math-type-optimisation)

Details

Question
What is the objective?

### tel-utility

- Axis: [teleology](24-Ontology.Reasoning#reason-axis-teleology)
- Math type: [optimisation](24-Ontology.Reasoning#reason-math-type-optimisation)

Details

Question
How much does this advance the objective?

Answer shape
number

### tel-cost

- Axis: [teleology](24-Ontology.Reasoning#reason-axis-teleology)
- Math type: [optimisation](24-Ontology.Reasoning#reason-math-type-optimisation)

Details

Question
What does this cost?

Answer shape
number

### tel-priority

- Axis: [teleology](24-Ontology.Reasoning#reason-axis-teleology)
- Math type: [optimisation](24-Ontology.Reasoning#reason-math-type-optimisation)

Details

Question
Is this the highest-worth admissible branch?

Answer shape
boolean

Decision test
the branch has the highest utility minus cost among the admissible branches

Role
injection-gate

Grounded by
[Adaptive Phase Boundary](23-Ontology.Algorithms#algo-adaptive-phase-boundary), [Automation Priority Ordering](23-Ontology.Algorithms#algo-automation-priority-ordering), [Developer Decision Gate](23-Ontology.Algorithms#algo-developer-decision-gate), [Teleological Intent Gate](23-Ontology.Algorithms#algo-teleological-intent-gate), [Severity Assignment](23-Ontology.Algorithms#algo-severity-assignment), [Severity Failure Routing](23-Ontology.Algorithms#algo-severity-failure-routing), [Severity-Ordered Remediation](23-Ontology.Algorithms#algo-severity-ordered-remediation), [Anti-Pattern Priority Matrix](23-Ontology.Algorithms#algo-anti-pattern-priority-matrix), [Reshape Risk Priority](23-Ontology.Algorithms#algo-reshape-risk-priority), [Vocabulary Admission Gate](23-Ontology.Algorithms#algo-vocabulary-admission-gate), [Coverage Risk Prioritisation](23-Ontology.Algorithms#algo-coverage-risk-prioritisation)

### ver-evidence

- Axis: [verification](24-Ontology.Reasoning#reason-axis-verification)
- Math type: [logic](24-Ontology.Reasoning#reason-math-type-logic)

Details

Question
What evidence supports this?

Answer shape
evidence-set

Decision test
the evidence set is non-empty

Role
both

Grounded by
[semantic-correctness](24-Ontology.Reasoning#reason-test-surface-semantic-correctness), [functional-correctness](24-Ontology.Reasoning#reason-test-surface-functional-correctness), [state-correctness](24-Ontology.Reasoning#reason-test-surface-state-correctness), [interface-correctness](24-Ontology.Reasoning#reason-test-surface-interface-correctness), [interaction-correctness](24-Ontology.Reasoning#reason-test-surface-interaction-correctness), [temporal-correctness](24-Ontology.Reasoning#reason-test-surface-temporal-correctness), [concurrency-correctness](24-Ontology.Reasoning#reason-test-surface-concurrency-correctness), [memory-correctness](24-Ontology.Reasoning#reason-test-surface-memory-correctness), [resource-correctness](24-Ontology.Reasoning#reason-test-surface-resource-correctness), [performance-correctness](24-Ontology.Reasoning#reason-test-surface-performance-correctness), [reliability-correctness](24-Ontology.Reasoning#reason-test-surface-reliability-correctness), [availability-correctness](24-Ontology.Reasoning#reason-test-surface-availability-correctness), [consistency-correctness](24-Ontology.Reasoning#reason-test-surface-consistency-correctness), [data-correctness](24-Ontology.Reasoning#reason-test-surface-data-correctness), [numerical-correctness](24-Ontology.Reasoning#reason-test-surface-numerical-correctness), [security-correctness](24-Ontology.Reasoning#reason-test-surface-security-correctness), [determinism-correctness](24-Ontology.Reasoning#reason-test-surface-determinism-correctness), [protocol-correctness](24-Ontology.Reasoning#reason-test-surface-protocol-correctness), [configuration-correctness](24-Ontology.Reasoning#reason-test-surface-configuration-correctness), [observability-correctness](24-Ontology.Reasoning#reason-test-surface-observability-correctness), [Evidence Grounding Validation](23-Ontology.Algorithms#algo-evidence-grounding-validation), [Workflow Validation Gate](23-Ontology.Algorithms#algo-workflow-validation-gate), [Additive Debt Gate](23-Ontology.Algorithms#algo-additive-debt-gate), [Zero-Duplication Verification](23-Ontology.Algorithms#algo-zero-duplication-verification), [Evidence-Based Claim Verification](23-Ontology.Algorithms#algo-evidence-based-claim-verification), [Verification Execution](23-Ontology.Algorithms#algo-verification-execution), [Reverification Gate](23-Ontology.Algorithms#algo-reverification-gate), [Evidence-Gated Claim Verification](23-Ontology.Algorithms#algo-evidence-gated-claim-verification), [Environment Capability Verification](23-Ontology.Algorithms#algo-environment-capability-verification), [Recursive Self-Verification](23-Ontology.Algorithms#algo-recursive-self-verification), [Plan Phase Verification](23-Ontology.Algorithms#algo-plan-phase-verification), [Mode Contract Validation](23-Ontology.Algorithms#algo-mode-contract-validation), [PAG Handoff Gate](23-Ontology.Algorithms#algo-pag-validation-gate), [Anti-Pattern Elimination Verification](23-Ontology.Algorithms#algo-anti-pattern-elimination-verification), [Machine Verdict Derivation](23-Ontology.Algorithms#algo-machine-verdict-derivation), [Discovery Verification](23-Ontology.Algorithms#algo-discovery-verification), [Evidence Verdict](23-Ontology.Algorithms#algo-evidence-verdict)

### ver-ground-truth

- Axis: [verification](24-Ontology.Reasoning#reason-axis-verification)
- Math type: [logic](24-Ontology.Reasoning#reason-math-type-logic)

Details

Question
Is it true against reality, not merely coherent?

Grounded by
[semantic-correctness](24-Ontology.Reasoning#reason-test-surface-semantic-correctness), [functional-correctness](24-Ontology.Reasoning#reason-test-surface-functional-correctness), [state-correctness](24-Ontology.Reasoning#reason-test-surface-state-correctness), [interface-correctness](24-Ontology.Reasoning#reason-test-surface-interface-correctness), [interaction-correctness](24-Ontology.Reasoning#reason-test-surface-interaction-correctness), [temporal-correctness](24-Ontology.Reasoning#reason-test-surface-temporal-correctness), [concurrency-correctness](24-Ontology.Reasoning#reason-test-surface-concurrency-correctness), [memory-correctness](24-Ontology.Reasoning#reason-test-surface-memory-correctness), [resource-correctness](24-Ontology.Reasoning#reason-test-surface-resource-correctness), [performance-correctness](24-Ontology.Reasoning#reason-test-surface-performance-correctness), [reliability-correctness](24-Ontology.Reasoning#reason-test-surface-reliability-correctness), [availability-correctness](24-Ontology.Reasoning#reason-test-surface-availability-correctness), [consistency-correctness](24-Ontology.Reasoning#reason-test-surface-consistency-correctness), [data-correctness](24-Ontology.Reasoning#reason-test-surface-data-correctness), [numerical-correctness](24-Ontology.Reasoning#reason-test-surface-numerical-correctness), [security-correctness](24-Ontology.Reasoning#reason-test-surface-security-correctness), [determinism-correctness](24-Ontology.Reasoning#reason-test-surface-determinism-correctness), [protocol-correctness](24-Ontology.Reasoning#reason-test-surface-protocol-correctness), [configuration-correctness](24-Ontology.Reasoning#reason-test-surface-configuration-correctness), [observability-correctness](24-Ontology.Reasoning#reason-test-surface-observability-correctness)

### ver-falsification

- Axis: [verification](24-Ontology.Reasoning#reason-axis-verification)
- Math type: [logic](24-Ontology.Reasoning#reason-math-type-logic)

Details

Question
What would refute it?

### ver-confidence

- Axis: [verification](24-Ontology.Reasoning#reason-axis-verification)
- Math type: [probability](24-Ontology.Reasoning#reason-math-type-probability)

Details

Question
How confident is it, and is that enough?

Answer shape
number[0,1]

Decision test
confidence is at or above the threshold

### ver-refutation

- Axis: [verification](24-Ontology.Reasoning#reason-axis-verification)
- Math type: [logic](24-Ontology.Reasoning#reason-math-type-logic)

Details

Question
Does refutation outweigh support?

### ver-population

- Axis: [verification](24-Ontology.Reasoning#reason-axis-verification)
- Math type: [set-theory](24-Ontology.Reasoning#reason-math-type-set-theory)

Details

Question
Over what set was this checked?

Answer shape
n / N

Decision test
the declared population is non-empty and every member is measured or named absent

Role
both

Grounded by
[PAG Handoff Gate](23-Ontology.Algorithms#algo-pag-validation-gate)

### ver-freshness

- Axis: [verification](24-Ontology.Reasoning#reason-axis-verification)
- Math type: [information-theory](24-Ontology.Reasoning#reason-math-type-information-theory)

Details

Question
Was the read derived after the last relevant mutator?

Answer shape
boolean

Decision test
the fingerprint of the inputs and the code matches the output's declared derivation

### ver-standing

- Axis: [verification](24-Ontology.Reasoning#reason-axis-verification)
- Math type: [logic](24-Ontology.Reasoning#reason-math-type-logic)

Details

Question
Did the read set move beneath the verdict?

Answer shape
boolean

Decision test
the moved set is empty

Grounded by
[PAG Handoff Gate](23-Ontology.Algorithms#algo-pag-validation-gate)

### ver-refusal

- Axis: [verification](24-Ontology.Reasoning#reason-axis-verification)
- Math type: [logic](24-Ontology.Reasoning#reason-math-type-logic)

Details

Question
Where does this stage refuse to continue?

Answer shape
set

Decision test
a refusal condition is named before the irreversible write

Role
injection-gate

Grounded by
[PAG Handoff Gate](23-Ontology.Algorithms#algo-pag-validation-gate)

### ter-completion

- Axis: [termination](24-Ontology.Reasoning#reason-axis-termination)
- Math type: [set-theory](24-Ontology.Reasoning#reason-math-type-set-theory)

Details

Question
Is every task done?

Answer shape
boolean

Decision test
every task is done

Role
completion-marker

### ter-saturation

- Axis: [termination](24-Ontology.Reasoning#reason-axis-termination)
- Math type: [set-theory](24-Ontology.Reasoning#reason-math-type-set-theory)

Details

Question
Is nothing left to resolve?

Answer shape
boolean

Decision test
no open items remain

Role
both

### ter-diminishing-returns

- Axis: [termination](24-Ontology.Reasoning#reason-axis-termination)
- Math type: [dynamical-systems](24-Ontology.Reasoning#reason-math-type-dynamical-systems)

Details

Question
Has progress stopped increasing?

Answer shape
counter

Decision test
progress is unchanged across a bounded window

Role
injection-gate

### ter-block

- Axis: [termination](24-Ontology.Reasoning#reason-axis-termination)
- Math type: [logic](24-Ontology.Reasoning#reason-math-type-logic)

Details

Question
Is it blocked on external input?

Answer shape
boolean

Grounded by
[PAG Handoff Gate](23-Ontology.Algorithms#algo-pag-validation-gate)

### ter-stop

- Axis: [termination](24-Ontology.Reasoning#reason-axis-termination)
- Math type: [optimisation](24-Ontology.Reasoning#reason-math-type-optimisation)

Details

Question
Is it complete and verified, saturated, or blocked?

Answer shape
boolean

Decision test
saturation, completion and verification all hold

Role
completion-marker

Grounded by
[Agent Generation Completion](23-Ontology.Algorithms#algo-agent-generation-completion), [First-Time Initiation](23-Ontology.Algorithms#algo-first-time-initiation), [Automation Completion Status](23-Ontology.Algorithms#algo-automation-completion-status), [Completion Truthfulness](23-Ontology.Algorithms#algo-completion-truthfulness), [Explicit Termination](23-Ontology.Algorithms#algo-explicit-termination), [Iteration Bound](23-Ontology.Algorithms#algo-iteration-bound), [Validation Gate](23-Ontology.Algorithms#algo-validation-gate), [Phase Close Gate](23-Ontology.Algorithms#algo-phase-close-gate), [Completion Truthfulness](23-Ontology.Algorithms#algo-pattern-distillation-completion-truthfulness), [Bounded Cascade Termination](23-Ontology.Algorithms#algo-bounded-cascade-termination), [Taxonomy Completion](23-Ontology.Algorithms#algo-taxonomy-completion), [Coverage Completion](23-Ontology.Algorithms#algo-coverage-completion)

### ter-promotion

- Axis: [termination](24-Ontology.Reasoning#reason-axis-termination)
- Math type: [set-theory](24-Ontology.Reasoning#reason-math-type-set-theory)

Details

Question
Is the candidate promoted, or only produced?

Answer shape
boolean

Decision test
a clean verdict precedes the move into accepted state

### ter-publication

- Axis: [termination](24-Ontology.Reasoning#reason-axis-termination)
- Math type: [logic](24-Ontology.Reasoning#reason-math-type-logic)

Details

Question
Is the boundary to the external system explicit, and who crosses it?

Answer shape
boolean

Decision test
the publication gate names its party

## The mathematics

The predicates are typed by these math types, each listed with its contracts and the domains of mathematics it draws on.

### set-theory

- Domain: [Set theory](24-Ontology.Reasoning#reason-math-domain-set-theory)

Details

Question
What members exist?

Predicate family
membership · cardinality · emptiness

Yields shape
set | boolean

Contracts
[Evidence-Before-Generation](23-Ontology.Algorithms#algo-evidence-before-generation), [Capability Profile](23-Ontology.Algorithms#algo-capability-profile), [Scope Extraction](23-Ontology.Algorithms#algo-scope-extraction), [Domain Knowledge Base](23-Ontology.Algorithms#algo-domain-knowledge-base), [Existing Pattern Extraction](23-Ontology.Algorithms#algo-existing-pattern-extraction), [DSL Compliance Loading](23-Ontology.Algorithms#algo-dsl-compliance-loading), [Workspace Configuration Discovery](23-Ontology.Algorithms#algo-workspace-configuration-discovery), [Smell Taxonomy](23-Ontology.Algorithms#algo-smell-taxonomy), [Canonical Semantics](23-Ontology.Algorithms#algo-canonical-semantics), [Self-Description and Discovery](23-Ontology.Algorithms#algo-self-description-and-discovery), [Concept Cluster Extraction](23-Ontology.Algorithms#algo-concept-cluster-extraction), [Responsibility Boundary](23-Ontology.Algorithms#algo-responsibility-boundary), [Canonical Data](23-Ontology.Algorithms#algo-canonical-data), [Self-Description Manifest](23-Ontology.Algorithms#algo-self-description-manifest), [Runtime Discovery](23-Ontology.Algorithms#algo-runtime-discovery), [Capability Degradation](23-Ontology.Algorithms#algo-capability-degradation), [Automation Opportunity Detection](23-Ontology.Algorithms#algo-automation-opportunity-detection), [Capability Disclosure](23-Ontology.Algorithms#algo-capability-disclosure), [Detection Registry](23-Ontology.Algorithms#algo-detection-registry), [Orientation Stage](23-Ontology.Algorithms#algo-orientation-stage), [Authoritative Source Loading](23-Ontology.Algorithms#algo-authoritative-source-loading), [Skeptical Context Acquisition](23-Ontology.Algorithms#algo-skeptical-context-acquisition), [Explicit Termination](23-Ontology.Algorithms#algo-explicit-termination), [Context Initialization](23-Ontology.Algorithms#algo-context-initialization), [Early Success Exit](23-Ontology.Algorithms#algo-early-success-exit), [Trust Anchor Declaration](23-Ontology.Algorithms#algo-trust-anchor-declaration), [Token Source-of-Truth](23-Ontology.Algorithms#algo-token-source-of-truth), [Custom Type Registration](23-Ontology.Algorithms#algo-custom-type-registration), [Profile Compose](23-Ontology.Algorithms#algo-profile-compose), [Seed Composition](23-Ontology.Algorithms#algo-seed-composition), [PAG Document Declaration](23-Ontology.Algorithms#algo-pag-document-declaration), [PAG Keyword Ontology](23-Ontology.Algorithms#algo-pag-keyword-ontology), [Analysis Workspace](23-Ontology.Algorithms#algo-analysis-workspace), [Registry Baseline](23-Ontology.Algorithms#algo-registry-baseline), [Semantic Domain Partitioning](23-Ontology.Algorithms#algo-semantic-domain-partitioning), [Cross-Class Pattern Detection](23-Ontology.Algorithms#algo-cross-class-pattern-detection), [Temporal Coupling Detection](23-Ontology.Algorithms#algo-temporal-coupling-detection), [Taxonomy Jurisdiction](23-Ontology.Algorithms#algo-taxonomy-jurisdiction), [Coverage Workspace](23-Ontology.Algorithms#algo-coverage-workspace), [Surface Grid Walk](23-Ontology.Algorithms#algo-surface-grid-walk)

### logic

- Domain: [Logic](24-Ontology.Reasoning#reason-math-domain-logic)

Details

Question
Does it hold, and what follows from it?

Predicate family
boolean predicate

Yields shape
boolean

Contracts
[Semantic Operation Boundary](23-Ontology.Algorithms#algo-semantic-operation-boundary), [Domain Cache Validation](23-Ontology.Algorithms#algo-domain-cache-validation), [Principle Extraction](23-Ontology.Algorithms#algo-principle-extraction), [Phase Validation Requirement](23-Ontology.Algorithms#algo-phase-validation-requirement), [Validation Strategy Composition](23-Ontology.Algorithms#algo-validation-strategy-composition), [Semantic Compliance Validation](23-Ontology.Algorithms#algo-semantic-compliance-validation), [Algorithmic Embodiment Validation](23-Ontology.Algorithms#algo-algorithmic-embodiment-validation), [Agent Generation Completion](23-Ontology.Algorithms#algo-agent-generation-completion), [Hybrid Workflow Orchestration](23-Ontology.Algorithms#algo-hybrid-workflow-orchestration), [Context Forking Configuration](23-Ontology.Algorithms#algo-context-forking-configuration), [Verb-Based Execution Classification](23-Ontology.Algorithms#algo-verb-based-execution-classification), [Workflow Type Document Selection](23-Ontology.Algorithms#algo-workflow-type-document-selection), [Handoff Signal](23-Ontology.Algorithms#algo-handoff-signal), [Orchestrator Action](23-Ontology.Algorithms#algo-orchestrator-action), [Workflow Principles Mapping](23-Ontology.Algorithms#algo-workflow-principles-mapping), [Workflow Validation Gate](23-Ontology.Algorithms#algo-workflow-validation-gate), [Anti-Pattern Inversion](23-Ontology.Algorithms#algo-anti-pattern-inversion), [Architecture Smell Record](23-Ontology.Algorithms#algo-architecture-smell-record), [Architectural Force Classification](23-Ontology.Algorithms#algo-architectural-force-classification), [Conflict and Tension Resolution](23-Ontology.Algorithms#algo-conflict-and-tension-resolution), [Violation Detection](23-Ontology.Algorithms#algo-violation-detection), [Enforcement Gate](23-Ontology.Algorithms#algo-enforcement-gate), [Modular Boundary Compliance](23-Ontology.Algorithms#algo-modular-boundary-compliance), [Contract Compatibility](23-Ontology.Algorithms#algo-contract-compatibility), [Domain Boundary Governance](23-Ontology.Algorithms#algo-domain-boundary-governance), [Runtime Extensibility](23-Ontology.Algorithms#algo-runtime-extensibility), [Event and Messaging Consistency](23-Ontology.Algorithms#algo-event-and-messaging-consistency), [State and Transaction Safety](23-Ontology.Algorithms#algo-state-and-transaction-safety), [Correctness Verification](23-Ontology.Algorithms#algo-correctness-verification), [Resilience Policy](23-Ontology.Algorithms#algo-resilience-policy), [Security Governance](23-Ontology.Algorithms#algo-security-governance), [Control Plane Coordination](23-Ontology.Algorithms#algo-control-plane-coordination), [Metaprogramming Safety](23-Ontology.Algorithms#algo-metaprogramming-safety), [Model Architecture Governance](23-Ontology.Algorithms#algo-model-lifecycle-governance), [Relationship Schema Validation](23-Ontology.Algorithms#algo-relationship-schema-validation), [Constraints Over Shortcuts](23-Ontology.Algorithms#algo-no-shortcuts), [Forward Compatibility Over Backward Compatibility](23-Ontology.Algorithms#algo-no-backward-compat), [Fail-Fast Over Fallback](23-Ontology.Algorithms#algo-no-fallback), [Explicit Removal Over Deprecation](23-Ontology.Algorithms#algo-no-deprecation), [Greenfield Over Legacy](23-Ontology.Algorithms#algo-no-legacy), [Single-Path Determinism Over Dual-Path](23-Ontology.Algorithms#algo-no-dual-path), [Immediacy Over Deferring](23-Ontology.Algorithms#algo-no-deferring), [Mandatory Over Optional](23-Ontology.Algorithms#algo-no-optional), [Now Over For-Now](23-Ontology.Algorithms#algo-no-for-now), [Observed Execution Over Unobserved](23-Ontology.Algorithms#algo-no-unobserved), [Compression Over Repetition](23-Ontology.Algorithms#algo-no-uncompressed), [Approved Evolution Over Unapproved](23-Ontology.Algorithms#algo-no-unapproved), [Enforced Feedback Over Ignored](23-Ontology.Algorithms#algo-no-ignored-feedback), [Single Owner Over Shared Ownership](23-Ontology.Algorithms#algo-no-shared-ownership), [Bounded Lifetime Over Unbounded](23-Ontology.Algorithms#algo-no-unbounded), [Enforced Symmetry Over Asymmetric Lifecycle](23-Ontology.Algorithms#algo-no-asymmetric), [Explicit Retention Over Implicit](23-Ontology.Algorithms#algo-no-implicit-retention), [Structural Release Over Discipline](23-Ontology.Algorithms#algo-no-discipline-release), [Immutable Data Over Mutable State](23-Ontology.Algorithms#algo-no-mutable), [Errors As Language Over Silent Errors](23-Ontology.Algorithms#algo-no-silent), [Explicit Invalidity Over Hidden](23-Ontology.Algorithms#algo-no-hidden-invalidity), [Event Emission Over Parent Callbacks](23-Ontology.Algorithms#algo-no-callbacks), [Monotonic Growth Over Retraction](23-Ontology.Algorithms#algo-no-retraction), [Semantic Addressing Over Location Addressing](23-Ontology.Algorithms#algo-no-location), [Ordinal Time Over Timestamps](23-Ontology.Algorithms#algo-no-timestamps), [Homoiconicity Over Separation](23-Ontology.Algorithms#algo-no-separation), [Bounded Complexity Over Unlimited](23-Ontology.Algorithms#algo-no-unlimited), [Computed Health Over Metric Health](23-Ontology.Algorithms#algo-no-metrics), [Secret Store Over Hardcoded Secrets](23-Ontology.Algorithms#algo-no-hardcoded-secrets), [Boundary Validation Over Unvalidated Input](23-Ontology.Algorithms#algo-no-unvalidated-input), [Least Privilege Over Broad Privilege](23-Ontology.Algorithms#algo-no-broad-privilege), [Config Externalization Over Env Fallback](23-Ontology.Algorithms#algo-no-env-fallback), [Profile-First Over Unmeasured Optimization](23-Ontology.Algorithms#algo-no-unmeasured-optimization), [Rule As Code Over Convention](23-Ontology.Algorithms#algo-no-convention-enforcement), [Design By Contract Over Implicit Contract](23-Ontology.Algorithms#algo-no-implicit-contract), [Versioned Evolution Over Breaking Change](23-Ontology.Algorithms#algo-no-breaking-change), [Schema-Validated Boundary Over Untyped](23-Ontology.Algorithms#algo-no-untyped-boundary), [Atomic Boundary Over Partial Commit](23-Ontology.Algorithms#algo-no-partial-commit), [Saga Compensation Over Distributed 2PC](23-Ontology.Algorithms#algo-no-distributed-2pc), [Async Events Over Synchronous Cross-Boundary](23-Ontology.Algorithms#algo-no-sync-cross-boundary), [Observable Signals Over Opaque Runtime](23-Ontology.Algorithms#algo-no-opaque-runtime), [Injected Dependency Over Hidden](23-Ontology.Algorithms#algo-no-hidden-dependency), [Convention Discovery Over Hardcoded Wiring](23-Ontology.Algorithms#algo-no-hardcoded-wiring), [Declarative Config Over Imperative](23-Ontology.Algorithms#algo-no-imperative-config), [Anti-Corruption Layer Over Cross-Context Leak](23-Ontology.Algorithms#algo-no-leaky-context), [Injected Nondeterminism Over Hidden](23-Ontology.Algorithms#algo-no-hidden-nondeterminism), [Pattern By Fit Over Speculative Pattern](23-Ontology.Algorithms#algo-no-speculative-pattern), [Document Truth Alignment](23-Ontology.Algorithms#algo-document-truth-alignment), [Interface Contract](23-Ontology.Algorithms#algo-interface-contract), [Substitutability](23-Ontology.Algorithms#algo-substitutability), [Extension Point](23-Ontology.Algorithms#algo-extension-point), [Behavioral Dispatch](23-Ontology.Algorithms#algo-behavioral-dispatch), [Port Adapter](23-Ontology.Algorithms#algo-port-adapter), [Transaction Boundary](23-Ontology.Algorithms#algo-transaction-boundary), [Idempotent Side Effect](23-Ontology.Algorithms#algo-idempotent-side-effect), [Deterministic Core](23-Ontology.Algorithms#algo-deterministic-core), [Error Boundary](23-Ontology.Algorithms#algo-error-boundary), [Cache Correctness](23-Ontology.Algorithms#algo-cache-correctness), [Security Policy](23-Ontology.Algorithms#algo-security-policy), [Control Plane](23-Ontology.Algorithms#algo-control-plane), [Model Lifecycle Governance](23-Ontology.Algorithms#algo-ai-model-governance), [Universal Architectural Concern Template](23-Ontology.Algorithms#algo-universal-architectural-concern-template), [Consumer Config SSOT](23-Ontology.Algorithms#algo-consumer-config-ssot), [Runtime-Neutral Automation Boundary](23-Ontology.Algorithms#algo-runtime-neutral-automation-boundary), [Intentional Static Separation](23-Ontology.Algorithms#algo-intentional-static-separation), [Extension Interface Discovery](23-Ontology.Algorithms#algo-extension-interface-discovery), [Performance-Aware Discovery Design](23-Ontology.Algorithms#algo-performance-aware-discovery-design), [Dynamic Extension Architecture](23-Ontology.Algorithms#algo-dynamic-extension-architecture), [Cache Invalidation Strategy](23-Ontology.Algorithms#algo-cache-invalidation-strategy), [Dynamic Failure Isolation](23-Ontology.Algorithms#algo-dynamic-failure-isolation), [Measured-vs-Estimated Validation](23-Ontology.Algorithms#algo-measured-vs-estimated-validation), [Architecture Validation Before Persistence](23-Ontology.Algorithms#algo-architecture-validation-before-persistence), [Automation Completion Status](23-Ontology.Algorithms#algo-automation-completion-status), [Runtime-Agnostic Adapter Boundary](23-Ontology.Algorithms#algo-runtime-agnostic-adapter-boundary), [Pattern Classification](23-Ontology.Algorithms#algo-pattern-classification), [Refactor Intent Classification](23-Ontology.Algorithms#algo-refactor-intent-classification), [Architecture Compliance Targeting](23-Ontology.Algorithms#algo-architecture-compliance-targeting), [Existing Solution Conflict](23-Ontology.Algorithms#algo-existing-solution-conflict), [Additive Debt Gate](23-Ontology.Algorithms#algo-additive-debt-gate), [Pattern-Specific Validation](23-Ontology.Algorithms#algo-pattern-specific-validation), [Zero-Duplication Verification](23-Ontology.Algorithms#algo-zero-duplication-verification), [Completion Truthfulness](23-Ontology.Algorithms#algo-completion-truthfulness), [Trust Anchor](23-Ontology.Algorithms#algo-trust-anchor), [Intent & Directionality Normalization](23-Ontology.Algorithms#algo-intent-directionality-normalization), [Planning Stage](23-Ontology.Algorithms#algo-planning-stage), [Principle Activation](23-Ontology.Algorithms#algo-principle-activation), [Protocol Semantic Selection](23-Ontology.Algorithms#algo-protocol-semantic-selection), [Loop Class Labeling](23-Ontology.Algorithms#algo-loop-class-labeling), [Codebase Pattern Enforcement](23-Ontology.Algorithms#algo-codebase-pattern-enforcement), [Validator Coverage](23-Ontology.Algorithms#algo-validator-coverage), [Structured Observability Context](23-Ontology.Algorithms#algo-structured-observability-context), [Cross-Cutting Surface Coverage](23-Ontology.Algorithms#algo-cross-cutting-surface-coverage), [Legacy Elimination](23-Ontology.Algorithms#algo-legacy-elimination), [Validation Stage](23-Ontology.Algorithms#algo-validation-stage), [Semantic Debt Policy](23-Ontology.Algorithms#algo-semantic-debt-policy), [Evidence-Based Claim Verification](23-Ontology.Algorithms#algo-evidence-based-claim-verification), [Validation Suite Battery](23-Ontology.Algorithms#algo-validation-suite-battery), [Verification Execution](23-Ontology.Algorithms#algo-verification-execution), [Violation Classification](23-Ontology.Algorithms#algo-violation-classification), [Reverification Gate](23-Ontology.Algorithms#algo-reverification-gate), [Evidence-Gated Claim Verification](23-Ontology.Algorithms#algo-evidence-gated-claim-verification), [Environment Capability Verification](23-Ontology.Algorithms#algo-environment-capability-verification), [Behavioral Self-Test](23-Ontology.Algorithms#algo-behavioral-self-test), [Adversarial Input Testing](23-Ontology.Algorithms#algo-adversarial-input-testing), [Safe Arithmetic Contract](23-Ontology.Algorithms#algo-safe-arithmetic-contract), [Type-Keyed Appearance](23-Ontology.Algorithms#algo-type-keyed-appearance), [Plan Phase Verification](23-Ontology.Algorithms#algo-plan-phase-verification), [Delta Capture](23-Ontology.Algorithms#algo-delta-capture), [Mode Contract Validation](23-Ontology.Algorithms#algo-mode-contract-validation), [PAG Handoff Gate](23-Ontology.Algorithms#algo-pag-validation-gate), [PAG Explicit Control Flow](23-Ontology.Algorithms#algo-pag-explicit-control-flow), [PAG Ambiguity Reduction](23-Ontology.Algorithms#algo-pag-ambiguity-reduction), [PAG Well-Formedness Validation](23-Ontology.Algorithms#algo-pag-well-formedness-validation), [Anti-Pattern Classification](23-Ontology.Algorithms#algo-anti-pattern-classification), [Abstraction Boundary Principle](23-Ontology.Algorithms#algo-abstraction-boundary-principle), [Base-Class Candidate Selection](23-Ontology.Algorithms#algo-base-class-candidate-selection), [Anti-Pattern Elimination Verification](23-Ontology.Algorithms#algo-anti-pattern-elimination-verification), [Completion Truthfulness](23-Ontology.Algorithms#algo-pattern-distillation-completion-truthfulness), [Canonical Config Resolution](23-Ontology.Algorithms#algo-canonical-config-resolution), [Machine Verdict Derivation](23-Ontology.Algorithms#algo-machine-verdict-derivation), [Concern Classification](23-Ontology.Algorithms#algo-concern-classification), [Discovery Verification](23-Ontology.Algorithms#algo-discovery-verification), [Taxonomy Completion](23-Ontology.Algorithms#algo-taxonomy-completion), [Uncovered Gap Derivation](23-Ontology.Algorithms#algo-uncovered-gap-derivation), [Evidence Verdict](23-Ontology.Algorithms#algo-evidence-verdict), [Coverage Completion](23-Ontology.Algorithms#algo-coverage-completion)

### graph

- Domain: Graphs / Category theory

Details

Question
What connects what?

Predicate family
reachability · coverage · degree

Yields shape
edge-list

Contracts
[Four-Dimensional Agent Graph](23-Ontology.Algorithms#algo-four-dimensional-agent-graph), [Anti-Pattern Relationship Record](23-Ontology.Algorithms#algo-anti-pattern-relationship-record), [Architectural Relationship Record](23-Ontology.Algorithms#algo-architectural-relationship-record), [Architecture Knowledge Graph](23-Ontology.Algorithms#algo-architecture-knowledge-graph), [Dependency Closure](23-Ontology.Algorithms#algo-dependency-closure), [Reinforcement Propagation](23-Ontology.Algorithms#algo-reinforcement-propagation), [Observability and Auditability](23-Ontology.Algorithms#algo-observability-and-auditability), [Causality and Ordering](23-Ontology.Algorithms#algo-causality-and-ordering), [Coupling Control](23-Ontology.Algorithms#algo-coupling-control), [Observability Trace](23-Ontology.Algorithms#algo-observability-trace), [Causality Ordering](23-Ontology.Algorithms#algo-causality-ordering), [Finite State Machine](23-Ontology.Algorithms#algo-finite-state-machine), [Statecharts](23-Ontology.Algorithms#algo-statecharts), [Petri Nets](23-Ontology.Algorithms#algo-petri-nets), [Migration Action Mapping](23-Ontology.Algorithms#algo-migration-action-mapping), [Phase Decomposition](23-Ontology.Algorithms#algo-phase-decomposition), [Four-Dimensional Phase Graph](23-Ontology.Algorithms#algo-four-dimensional-phase-graph), [Dependency Linearization](23-Ontology.Algorithms#algo-dependency-linearization), [Ripple Chain Analysis](23-Ontology.Algorithms#algo-ripple-chain-analysis), [PAG Node Decomposition](23-Ontology.Algorithms#algo-pag-node-decomposition), [PAG Structure Declaration](23-Ontology.Algorithms#algo-pag-coordination-construct), [Relational Graph Duplication](23-Ontology.Algorithms#algo-relational-graph-duplication), [Causal Wiring Duplication](23-Ontology.Algorithms#algo-causal-wiring-duplication), [Stage Ordering](23-Ontology.Algorithms#algo-stage-ordering), [Path Role Walk](23-Ontology.Algorithms#algo-path-role-walk)

### algebra

- Domain: [Algebra](24-Ontology.Reasoning#reason-math-domain-algebra)

Details

Question
How are parts arranged under laws?

Predicate family
composition · ordering invariant

Yields shape
ordered-structure

Contracts
[Agent Sequence Definition](23-Ontology.Algorithms#algo-agent-sequence-definition), [Anti-Pattern Remediation Algebra](23-Ontology.Algorithms#algo-anti-pattern-remediation-algebra), [Architecture Refactoring Roadmap](23-Ontology.Algorithms#algo-architecture-refactoring-roadmap), [Structural Mediation](23-Ontology.Algorithms#algo-structural-mediation), [Atomic Refactor Phase](23-Ontology.Algorithms#algo-atomic-refactor-phase), [Hierarchical Numbering](23-Ontology.Algorithms#algo-hierarchical-numbering), [Cascade Layer Partition](23-Ontology.Algorithms#algo-cascade-layer-partition), [Assembly Composition](23-Ontology.Algorithms#algo-assembly-composition), [Sequential Chain Duplication](23-Ontology.Algorithms#algo-sequential-chain-duplication), [Concrete-vs-Abstract Responsibility Split](23-Ontology.Algorithms#algo-concrete-vs-abstract-responsibility-split), [Template Method Lifecycle](23-Ontology.Algorithms#algo-template-method-lifecycle), [Migration Ordering](23-Ontology.Algorithms#algo-migration-ordering), [Name Projection](23-Ontology.Algorithms#algo-name-projection), [Technique and Invariant Selection](23-Ontology.Algorithms#algo-technique-invariant-selection)

### analysis

- Domain: Functions / Analysis

Details

Question
How do states vary?

Predicate family
operation applied to state

Yields shape
operation

Contracts
[Non-Destructive Domain Investigation](23-Ontology.Algorithms#algo-non-destructive-domain-investigation), [Risk Complexity Reversibility](23-Ontology.Algorithms#algo-risk-complexity-reversibility), [Measurement Normalization](23-Ontology.Algorithms#algo-measurement-normalization), [Streaming Dataflow](23-Ontology.Algorithms#algo-streaming-dataflow), [Event Messaging](23-Ontology.Algorithms#algo-event-messaging), [Streaming Dataflow](23-Ontology.Algorithms#algo-architecture-streaming-dataflow), [Breaking Point Calculation](23-Ontology.Algorithms#algo-breaking-point-calculation), [Scalability Projection](23-Ontology.Algorithms#algo-scalability-projection), [Behavioral Signature Extraction](23-Ontology.Algorithms#algo-behavioral-signature-extraction)

### optimisation

- Domain: Axioms / Optimisation

Details

Question
What is admissible or best?

Predicate family
validation · threshold · argmax

Yields shape
boolean | ranking

Contracts
[Creation History Collision](23-Ontology.Algorithms#algo-creation-history-collision), [Adaptive Phase Boundary](23-Ontology.Algorithms#algo-adaptive-phase-boundary), [Replacement Safety](23-Ontology.Algorithms#algo-replacement-safety), [First-Time Initiation](23-Ontology.Algorithms#algo-first-time-initiation), [Severity Policy](23-Ontology.Algorithms#algo-severity-policy), [Refactor Selection](23-Ontology.Algorithms#algo-refactor-selection), [Architecture Assessment](23-Ontology.Algorithms#algo-architecture-assessment), [Pattern Selection](23-Ontology.Algorithms#algo-pattern-selection), [Architectural Style Selection](23-Ontology.Algorithms#algo-architectural-style-selection), [Performance and Scalability](23-Ontology.Algorithms#algo-performance-and-scalability), [Architecture Evolution Governance](23-Ontology.Algorithms#algo-architecture-evolution-governance), [Architectural Recommendation](23-Ontology.Algorithms#algo-architectural-recommendation), [Architecture Decision Support](23-Ontology.Algorithms#algo-architecture-decision-support), [Architectural Style Boundary](23-Ontology.Algorithms#algo-architectural-style-boundary), [Verification Fitness](23-Ontology.Algorithms#algo-verification-fitness), [Performance Scaling](23-Ontology.Algorithms#algo-performance-scaling), [Governance Evolution](23-Ontology.Algorithms#algo-governance-evolution), [Architecture Selection Meta-Algorithm](23-Ontology.Algorithms#algo-architecture-selection-meta-algorithm), [Static-to-Dynamic Readiness](23-Ontology.Algorithms#algo-static-to-dynamic-readiness), [Automation Operation Mode](23-Ontology.Algorithms#algo-automation-operation-mode), [Automation Priority Ordering](23-Ontology.Algorithms#algo-automation-priority-ordering), [Operation Mode Gating](23-Ontology.Algorithms#algo-operation-mode-gating), [Canonical Variation Selection](23-Ontology.Algorithms#algo-canonical-variation-selection), [Developer Decision Gate](23-Ontology.Algorithms#algo-developer-decision-gate), [Teleological Intent Gate](23-Ontology.Algorithms#algo-teleological-intent-gate), [Severity Assignment](23-Ontology.Algorithms#algo-severity-assignment), [Admissibility Constraint Gate](23-Ontology.Algorithms#algo-admissibility-constraint-stage), [Severity Failure Routing](23-Ontology.Algorithms#algo-severity-failure-routing), [Severity-Ordered Remediation](23-Ontology.Algorithms#algo-severity-ordered-remediation), [Phase-Separated Execution](23-Ontology.Algorithms#algo-phase-separated-execution), [Validation Gate](23-Ontology.Algorithms#algo-validation-gate), [Layer Fitness Enforcement](23-Ontology.Algorithms#algo-layer-fitness-enforcement), [Boundary Reconciliation](23-Ontology.Algorithms#algo-boundary-reconciliation), [Phase Close Gate](23-Ontology.Algorithms#algo-phase-close-gate), [PAG Invariant Record](23-Ontology.Algorithms#algo-pag-constraint-boundary), [Anti-Pattern Priority Matrix](23-Ontology.Algorithms#algo-anti-pattern-priority-matrix), [Bounded Cascade Termination](23-Ontology.Algorithms#algo-bounded-cascade-termination), [Reshape Risk Priority](23-Ontology.Algorithms#algo-reshape-risk-priority), [Vocabulary Admission Gate](23-Ontology.Algorithms#algo-vocabulary-admission-gate), [Coverage Risk Prioritisation](23-Ontology.Algorithms#algo-coverage-risk-prioritisation)

### topology

- Domain: Topology / Symmetry

Details

Question
What is preserved under change?

Predicate family
invariant / symmetry

Yields shape
boolean

Contracts
[Portability and Deployment Environment](23-Ontology.Algorithms#algo-portability-and-deployment-environment), [Domain Boundary](23-Ontology.Algorithms#algo-domain-boundary), [Portability Environment](23-Ontology.Algorithms#algo-portability-environment), [Placement Isolation](23-Ontology.Algorithms#algo-placement-isolation), [Fractal Scale Duplication](23-Ontology.Algorithms#algo-fractal-scale-duplication)

### probability

- Domain: [Probability](24-Ontology.Reasoning#reason-math-domain-probability)

Details

Question
How certain or likely is it?

Predicate family
confidence · distribution · counter

Yields shape
number[0,1]

Contracts
[Knowledge Documentation Relevance](23-Ontology.Algorithms#algo-knowledge-documentation-relevance), [Evidence Grounding Validation](23-Ontology.Algorithms#algo-evidence-grounding-validation), [RAG Knowledge Boundary](23-Ontology.Algorithms#algo-rag-knowledge-boundary), [Queuing Theory](23-Ontology.Algorithms#algo-queuing-theory), [Convention Strength Analysis](23-Ontology.Algorithms#algo-convention-strength-analysis), [Research Guidance](23-Ontology.Algorithms#algo-research-guidance), [Validation Score](23-Ontology.Algorithms#algo-validation-score), [Tool Calibration](23-Ontology.Algorithms#algo-tool-calibration), [Recursive Self-Verification](23-Ontology.Algorithms#algo-recursive-self-verification), [Compliance Gap](23-Ontology.Algorithms#algo-compliance-gap), [Behavioral Inconsistency](23-Ontology.Algorithms#algo-behavioral-inconsistency), [Anomaly Outlier Detection](23-Ontology.Algorithms#algo-anomaly-outlier-detection), [Distillation Metrics](23-Ontology.Algorithms#algo-distillation-metrics)

### information-theory

- Domain: [Information theory](24-Ontology.Reasoning#reason-math-domain-information-theory)

Details

Question
What is novel, and how compressible is it?

Predicate family
novelty · dedup · hash

Yields shape
hash | novelty-score

Contracts
[Audit Artifact](23-Ontology.Algorithms#algo-audit-artifact), [Final Generation Report](23-Ontology.Algorithms#algo-final-generation-report), [Template Assembly](23-Ontology.Algorithms#algo-template-assembly), [Automation Session Report](23-Ontology.Algorithms#algo-automation-session-report), [Centralization Report](23-Ontology.Algorithms#algo-centralization-report), [Rendering Stage](23-Ontology.Algorithms#algo-rendering-stage), [Checklist Output Rendering](23-Ontology.Algorithms#algo-checklist-output-rendering), [Partial Success Reporting](23-Ontology.Algorithms#algo-partial-success-reporting), [Completion Report](23-Ontology.Algorithms#algo-completion-report), [Investigation Report](23-Ontology.Algorithms#algo-investigation-report), [Action Log](23-Ontology.Algorithms#algo-action-log), [Living Plan State](23-Ontology.Algorithms#algo-living-plan-state), [Version Provenance](23-Ontology.Algorithms#algo-version-provenance), [Versioned Turn Provenance](23-Ontology.Algorithms#algo-versioned-turn-provenance), [Conceptual Duplication Detection](23-Ontology.Algorithms#algo-conceptual-duplication-detection), [Pattern Distillation History](23-Ontology.Algorithms#algo-pattern-distillation-history), [Taxonomy Ledger](23-Ontology.Algorithms#algo-taxonomy-ledger), [Coverage Ledger](23-Ontology.Algorithms#algo-coverage-ledger)

### computation

- Domain: [Computation](24-Ontology.Reasoning#reason-math-domain-computation)

Details

Question
What can be generated or solved?

Predicate family
algorithm / loop

Yields shape
procedure

Contracts
[Portable Contract Composition](23-Ontology.Algorithms#algo-portable-contract-composition), [Adapter Rendering](23-Ontology.Algorithms#algo-adapter-rendering), [Agent Creator Kernel](23-Ontology.Algorithms#algo-agent-creator-kernel), [File Modification Recovery](23-Ontology.Algorithms#algo-agent-workflow-file-modification-recovery), [Shared Document Workspace](23-Ontology.Algorithms#algo-shared-document-workspace), [Agent Document Responsibility](23-Ontology.Algorithms#algo-agent-document-responsibility), [Agent Activation Invocation](23-Ontology.Algorithms#algo-agent-activation-invocation), [Parallel Batch Execution](23-Ontology.Algorithms#algo-parallel-batch-execution), [Sequential Agent Execution](23-Ontology.Algorithms#algo-sequential-agent-execution), [Workflow Coordination Sequence](23-Ontology.Algorithms#algo-workflow-coordination-sequence), [Checklist Integration](23-Ontology.Algorithms#algo-checklist-integration), [Phase Documentation Template](23-Ontology.Algorithms#algo-phase-documentation-template), [Capability Invocation Protocol](23-Ontology.Algorithms#algo-capability-invocation-protocol), [Workflow Creation Kernel](23-Ontology.Algorithms#algo-workflow-creation-kernel), [Anti-Pattern Rule Compiler](23-Ontology.Algorithms#algo-anti-pattern-rule-compiler), [Architecture Fitness Function Generation](23-Ontology.Algorithms#algo-architecture-fitness-function-generation), [Architecture Catalog Compiler](23-Ontology.Algorithms#algo-architecture-catalog-compiler), [Master Architecture Governance Kernel](23-Ontology.Algorithms#algo-master-architecture-governance-kernel), [Architectural Contract Kernel](23-Ontology.Algorithms#algo-architectural-contract-kernel), [Construction Boundary](23-Ontology.Algorithms#algo-construction-boundary), [Saga Compensation](23-Ontology.Algorithms#algo-saga-compensation), [Declarative Metaprogramming](23-Ontology.Algorithms#algo-declarative-metaprogramming), [Manifest-Driven Documentation](23-Ontology.Algorithms#algo-manifest-driven-documentation), [Centralized Reference Resolver](23-Ontology.Algorithms#algo-centralized-reference-resolver), [Manual Fallback Preservation](23-Ontology.Algorithms#algo-manual-fallback-preservation), [Entry Point Migration](23-Ontology.Algorithms#algo-entry-point-migration), [Knowledge Capture](23-Ontology.Algorithms#algo-knowledge-capture), [Automation Kernel](23-Ontology.Algorithms#algo-automation-kernel), [Replacement Refactor](23-Ontology.Algorithms#algo-replacement-refactor), [Rollback-Centered Execution](23-Ontology.Algorithms#algo-rollback-centered-execution), [Centralization Kernel](23-Ontology.Algorithms#algo-centralization-kernel), [Dynamic Discovery Pattern Generation](23-Ontology.Algorithms#algo-dynamic-discovery-pattern-generation), [Compilation Stage](23-Ontology.Algorithms#algo-compilation-stage), [Verb Template Binding](23-Ontology.Algorithms#algo-verb-template-binding), [Task Atomization](23-Ontology.Algorithms#algo-task-atomization), [Checklist Creation Kernel](23-Ontology.Algorithms#algo-checklist-creation-kernel), [File-Scoped Fix](23-Ontology.Algorithms#algo-file-scoped-fix), [File Limit Remediation](23-Ontology.Algorithms#algo-file-limit-remediation), [Import Boundary Remediation](23-Ontology.Algorithms#algo-import-boundary-remediation), [Naming Convention Remediation](23-Ontology.Algorithms#algo-naming-convention-remediation), [Base-Class Compliance Remediation](23-Ontology.Algorithms#algo-base-class-compliance-remediation), [CSS Token Remediation](23-Ontology.Algorithms#algo-css-token-remediation), [DOM Factory Remediation](23-Ontology.Algorithms#algo-dom-factory-remediation), [Console Usage Remediation](23-Ontology.Algorithms#algo-console-usage-remediation), [Lifecycle Symmetry Remediation](23-Ontology.Algorithms#algo-lifecycle-symmetry-remediation), [Stylelint Post-Fix](23-Ontology.Algorithms#algo-stylelint-post-fix), [Codebase Verification Kernel](23-Ontology.Algorithms#algo-codebase-verification-kernel), [File Modification Recovery](23-Ontology.Algorithms#algo-file-modification-recovery), [Defensive String Normalization](23-Ontology.Algorithms#algo-defensive-string-normalization), [Advanced Tool Escalation](23-Ontology.Algorithms#algo-advanced-tool-escalation), [Contract-Based Verification Kernel](23-Ontology.Algorithms#algo-contract-based-verification-kernel), [Governed Construction Boundary](23-Ontology.Algorithms#algo-governed-construction-boundary), [Type-Migration Centralization](23-Ontology.Algorithms#algo-type-migration-centralization), [Governed Autonomous Plan Loop](23-Ontology.Algorithms#algo-governed-autonomous-plan-loop), [Idempotent Merge](23-Ontology.Algorithms#algo-idempotent-merge), [Deterministic Merge Core](23-Ontology.Algorithms#algo-deterministic-merge-core), [Persistence Fork](23-Ontology.Algorithms#algo-persistence-fork), [Living Profile Kernel](23-Ontology.Algorithms#algo-living-profile-kernel), [Composed Turn Contract](23-Ontology.Algorithms#algo-composed-turn-contract), [Loop-Owned Mode Selection](23-Ontology.Algorithms#algo-loop-owned-mode-selection), [PAG Semantic Operation](23-Ontology.Algorithms#algo-pag-tool-invocation), [PAG Authoring Kernel](23-Ontology.Algorithms#algo-pag-authoring-kernel), [Base Schematic Composition](23-Ontology.Algorithms#algo-base-schematic-composition), [Backup-Verified Migration](23-Ontology.Algorithms#algo-backup-verified-migration), [Registry Regeneration](23-Ontology.Algorithms#algo-registry-regeneration), [Anti-Reintroduction Gate](23-Ontology.Algorithms#algo-anti-reintroduction-gate), [Pattern Distiller Kernel](23-Ontology.Algorithms#algo-pattern-distiller-kernel), [Quality Governance Loop](23-Ontology.Algorithms#algo-quality-governance-loop), [Comment Normalization Remediation](23-Ontology.Algorithms#algo-comment-normalization-remediation), [Custom-Rule Derivation](23-Ontology.Algorithms#algo-custom-rule-derivation), [Container Reshape](23-Ontology.Algorithms#algo-container-reshape), [Taxonomy Kernel](23-Ontology.Algorithms#algo-taxonomy-kernel), [Test Authoring](23-Ontology.Algorithms#algo-test-authoring), [Test Coverage Kernel](23-Ontology.Algorithms#algo-test-coverage-kernel)

### dynamical-systems

- Domain: Complexity / Dynamical systems

Details

Question
What stable pattern arises, and has it converged?

Predicate family
fixed-point · convergence · oscillation

Yields shape
boolean | counter

Contracts
[Workflow Recovery Loop](23-Ontology.Algorithms#algo-workflow-recovery-loop), [Anti-Pattern Propagation Kernel](23-Ontology.Algorithms#algo-anti-pattern-propagation-kernel), [Resilience Control](23-Ontology.Algorithms#algo-resilience-control), [Recovery Deployment](23-Ontology.Algorithms#algo-recovery-deployment), [Iterative Variation Discovery](23-Ontology.Algorithms#algo-iterative-variation-discovery), [Repair Stage](23-Ontology.Algorithms#algo-repair-stage), [Bounded Repair Loop](23-Ontology.Algorithms#algo-bounded-repair-loop), [Verification Loop](23-Ontology.Algorithms#algo-verification-loop), [Iteration Bound](23-Ontology.Algorithms#algo-iteration-bound), [Recursion Control](23-Ontology.Algorithms#algo-recursion-control)

### number

Details

Studies
quantity

Question
What can be counted or measured?

### algebra

Details

Studies
operations and structures

Question
What rules govern transformations?

### geometry

Details

Studies
space and form

Question
What shapes and spaces exist?

### topology

Details

Studies
continuity and connectivity

Question
What remains invariant under deformation?

### analysis

Details

Studies
change and limits

Question
How do quantities vary?

### logic

Details

Studies
truth and inference

Question
What statements follow from others?

### set-theory

Details

Studies
collection and membership

Question
What objects can be constructed?

### combinatorics

Details

Studies
discrete arrangements

Question
How many configurations exist?

### probability

Details

Studies
uncertainty

Question
What outcomes are possible and likely?

### information-theory

Details

Studies
information and compression

Question
What patterns can be encoded?

### computation

Details

Studies
procedures and algorithms

Question
What can be generated or solved?

### category-theory

Details

Studies
relationships between structures

Question
How do mathematical worlds connect?

## The dimensions

The ontological dimensions are what can be observed about a subject, and each is listed with the test surfaces that observe it.

### identity

- Nature: object

Details

Question
What exists?

Surfaces
[data-correctness](24-Ontology.Reasoning#reason-test-surface-data-correctness)

### composition

- Nature: elements

Details

Question
What is it made of?

Surfaces
[memory-correctness](24-Ontology.Reasoning#reason-test-surface-memory-correctness), [resource-correctness](24-Ontology.Reasoning#reason-test-surface-resource-correctness)

### structure

- Nature: arrangement

Details

Question
How are parts arranged?

Surfaces
[interface-correctness](24-Ontology.Reasoning#reason-test-surface-interface-correctness)

### relation

- Nature: mapping

Details

Question
What connects it to other things?

Surfaces
[interaction-correctness](24-Ontology.Reasoning#reason-test-surface-interaction-correctness), [consistency-correctness](24-Ontology.Reasoning#reason-test-surface-consistency-correctness), [protocol-correctness](24-Ontology.Reasoning#reason-test-surface-protocol-correctness)

### space

- Nature: geometry

Details

Question
Where is it?

### time

- Nature: process

Details

Question
When does it occur?

Surfaces
[temporal-correctness](24-Ontology.Reasoning#reason-test-surface-temporal-correctness)

### state

- Nature: condition

Details

Question
What condition is it in?

Surfaces
[state-correctness](24-Ontology.Reasoning#reason-test-surface-state-correctness), [configuration-correctness](24-Ontology.Reasoning#reason-test-surface-configuration-correctness)

### change

- Nature: operation

Details

Question
How does it transform?

### behaviour

- Nature: dynamics

Details

Question
What does it do?

Surfaces
[concurrency-correctness](24-Ontology.Reasoning#reason-test-surface-concurrency-correctness)

### function

- Nature: mapping

Details

Question
What role does it fulfil?

Surfaces
[functional-correctness](24-Ontology.Reasoning#reason-test-surface-functional-correctness)

### cause

- Nature: mechanism

Details

Question
Why does it happen?

Surfaces
[security-correctness](24-Ontology.Reasoning#reason-test-surface-security-correctness)

### meaning

- Nature: semantics

Details

Question
What does it signify?

Surfaces
[semantic-correctness](24-Ontology.Reasoning#reason-test-surface-semantic-correctness), [observability-correctness](24-Ontology.Reasoning#reason-test-surface-observability-correctness)

### scale

- Nature: hierarchy

Details

Question
At what level does it exist?

Surfaces
[performance-correctness](24-Ontology.Reasoning#reason-test-surface-performance-correctness), [numerical-correctness](24-Ontology.Reasoning#reason-test-surface-numerical-correctness)

### probability

- Nature: distribution

Details

Question
How certain is it?

Surfaces
[reliability-correctness](24-Ontology.Reasoning#reason-test-surface-reliability-correctness), [availability-correctness](24-Ontology.Reasoning#reason-test-surface-availability-correctness)

### novelty

- Nature: creation

Details

Question
What deviates from expectation?

Surfaces
[determinism-correctness](24-Ontology.Reasoning#reason-test-surface-determinism-correctness)

## The lenses

The analysis lenses are how a subject is seen. Each sits on one universal axis and is listed with the fields of mathematics it draws on, the surfaces and detectors it feeds and the test surfaces that see through it.

### structural

- Nature: arrangement
- Universal axis: [arrangement](24-Ontology.Reasoning#reason-universal-axis-arrangement)

Details

Question
How are the parts organised?

Fields
[algebra](24-Ontology.Reasoning#reason-math-type-algebra), [category-theory](24-Ontology.Reasoning#reason-math-domain-category-theory)

Surfaces
structural_duplication, copy_paste_duplication

Detectors
[Behavioral Signature Extraction](23-Ontology.Algorithms#algo-behavioral-signature-extraction), [Cross-Class Pattern Detection](23-Ontology.Algorithms#algo-cross-class-pattern-detection)

Test surfaces
[interface-correctness](24-Ontology.Reasoning#reason-test-surface-interface-correctness), [data-correctness](24-Ontology.Reasoning#reason-test-surface-data-correctness), [configuration-correctness](24-Ontology.Reasoning#reason-test-surface-configuration-correctness)

### temporal

- Nature: time
- Universal axis: [dynamics](24-Ontology.Reasoning#reason-universal-axis-dynamics)

Details

Question
How does it vary through time?

Fields
differential-equations, [dynamical-systems](24-Ontology.Reasoning#reason-math-type-dynamical-systems)

Surfaces
temporal_coupling

Detectors
[Temporal Coupling Detection](23-Ontology.Algorithms#algo-temporal-coupling-detection)

Test surfaces
[temporal-correctness](24-Ontology.Reasoning#reason-test-surface-temporal-correctness), [concurrency-correctness](24-Ontology.Reasoning#reason-test-surface-concurrency-correctness), [availability-correctness](24-Ontology.Reasoning#reason-test-surface-availability-correctness)

### spatial

- Nature: location
- Universal axis: [arrangement](24-Ontology.Reasoning#reason-universal-axis-arrangement)

Details

Question
How is it distributed in space?

Fields
[geometry](24-Ontology.Reasoning#reason-math-domain-geometry), [topology](24-Ontology.Reasoning#reason-math-type-topology)

Surfaces
none

Detectors
none

### statistical

- Nature: distribution
- Universal axis: [abstraction](24-Ontology.Reasoning#reason-universal-axis-abstraction)

Details

Question
What regularities emerge from many observations?

Fields
[probability](24-Ontology.Reasoning#reason-math-type-probability), statistics

Surfaces
none

Detectors
none

Test surfaces
[performance-correctness](24-Ontology.Reasoning#reason-test-surface-performance-correctness), [consistency-correctness](24-Ontology.Reasoning#reason-test-surface-consistency-correctness)

### frequency

- Nature: recurrence
- Universal axis: [dynamics](24-Ontology.Reasoning#reason-universal-axis-dynamics)

Details

Question
What repeats, and how often?

Fields
harmonic-analysis

Surfaces
copy_paste_duplication

Detectors
[Cross-Class Pattern Detection](23-Ontology.Algorithms#algo-cross-class-pattern-detection)

Test surfaces
[observability-correctness](24-Ontology.Reasoning#reason-test-surface-observability-correctness)

### sequential

- Nature: order
- Universal axis: [dynamics](24-Ontology.Reasoning#reason-universal-axis-dynamics)

Details

Question
In what order do things occur?

Fields
[logic](24-Ontology.Reasoning#reason-math-type-logic), [combinatorics](24-Ontology.Reasoning#reason-math-domain-combinatorics)

Surfaces
sequential_duplication

Detectors
[Sequential Chain Duplication](23-Ontology.Algorithms#algo-sequential-chain-duplication)

Test surfaces
[state-correctness](24-Ontology.Reasoning#reason-test-surface-state-correctness), [protocol-correctness](24-Ontology.Reasoning#reason-test-surface-protocol-correctness)

### relational

- Nature: relationships
- Universal axis: [interaction](24-Ontology.Reasoning#reason-universal-axis-interaction)

Details

Question
What connects what?

Fields
[algebra](24-Ontology.Reasoning#reason-math-type-algebra), [category-theory](24-Ontology.Reasoning#reason-math-domain-category-theory)

Surfaces
relational_duplication

Detectors
[Relational Graph Duplication](23-Ontology.Algorithms#algo-relational-graph-duplication)

Test surfaces
[interaction-correctness](24-Ontology.Reasoning#reason-test-surface-interaction-correctness)

### behavioural

- Nature: action
- Universal axis: [interaction](24-Ontology.Reasoning#reason-universal-axis-interaction)

Details

Question
How does an entity tend to act?

Fields
[dynamical-systems](24-Ontology.Reasoning#reason-math-type-dynamical-systems)

Surfaces
behavioral_inconsistency

Detectors
[Behavioral Inconsistency](23-Ontology.Algorithms#algo-behavioral-inconsistency), [Behavioral Signature Extraction](23-Ontology.Algorithms#algo-behavioral-signature-extraction)

Test surfaces
[functional-correctness](24-Ontology.Reasoning#reason-test-surface-functional-correctness), [resource-correctness](24-Ontology.Reasoning#reason-test-surface-resource-correctness)

### functional

- Nature: purpose
- Universal axis: [abstraction](24-Ontology.Reasoning#reason-universal-axis-abstraction)

Details

Question
What role does something perform?

Fields
functional-analysis

Surfaces
none

Detectors
none

### semantic

- Nature: meaning
- Universal axis: [abstraction](24-Ontology.Reasoning#reason-universal-axis-abstraction)

Details

Question
What meaning is conveyed?

Fields
none

Surfaces
conceptual_duplication

Detectors
[Conceptual Duplication Detection](23-Ontology.Algorithms#algo-conceptual-duplication-detection)

Test surfaces
[semantic-correctness](24-Ontology.Reasoning#reason-test-surface-semantic-correctness)

### causal

- Nature: cause
- Universal axis: [interaction](24-Ontology.Reasoning#reason-universal-axis-interaction)

Details

Question
What produces what?

Fields
mathematical-modelling

Surfaces
causal_duplication

Detectors
[Causal Wiring Duplication](23-Ontology.Algorithms#algo-causal-wiring-duplication)

Test surfaces
[security-correctness](24-Ontology.Reasoning#reason-test-surface-security-correctness)

### predictive

- Nature: expectation
- Universal axis: [abstraction](24-Ontology.Reasoning#reason-universal-axis-abstraction)

Details

Question
What usually follows?

Fields
applied-mathematics

Surfaces
none

Detectors
none

### anomaly

- Nature: exception
- Universal axis: [abstraction](24-Ontology.Reasoning#reason-universal-axis-abstraction)

Details

Question
What breaks the normal pattern?

Fields
statistics

Surfaces
behavioral_inconsistency

Detectors
[Anomaly Outlier Detection](23-Ontology.Algorithms#algo-anomaly-outlier-detection)

Test surfaces
[reliability-correctness](24-Ontology.Reasoning#reason-test-surface-reliability-correctness), [numerical-correctness](24-Ontology.Reasoning#reason-test-surface-numerical-correctness), [determinism-correctness](24-Ontology.Reasoning#reason-test-surface-determinism-correctness)

### evolutionary

- Nature: development
- Universal axis: [dynamics](24-Ontology.Reasoning#reason-universal-axis-dynamics)

Details

Question
How does the pattern itself change?

Fields
[dynamical-systems](24-Ontology.Reasoning#reason-math-type-dynamical-systems)

Surfaces
none

Detectors
none

Test surfaces
[memory-correctness](24-Ontology.Reasoning#reason-test-surface-memory-correctness)

### fractal

- Nature: self-similarity
- Universal axis: [abstraction](24-Ontology.Reasoning#reason-universal-axis-abstraction)

Details

Question
Does the same structure recur at different scales?

Fields
fractal-geometry, renormalisation

Surfaces
scale_duplication

Detectors
[Fractal Scale Duplication](23-Ontology.Algorithms#algo-fractal-scale-duplication)

### transformational

- Nature: transformation
- Universal axis: [dynamics](24-Ontology.Reasoning#reason-universal-axis-dynamics)

Details

Question
How does one state become another?

Fields
[algebra](24-Ontology.Reasoning#reason-math-type-algebra), [computation](24-Ontology.Reasoning#reason-math-type-computation)

Surfaces
none

Detectors
none

### invariant

- Nature: invariance
- Universal axis: [arrangement](24-Ontology.Reasoning#reason-universal-axis-arrangement)

Details

Question
What remains unchanged?

Fields
symmetry, [topology](24-Ontology.Reasoning#reason-math-type-topology)

Surfaces
none

Detectors
none

### optimisation

- Nature: selection
- Universal axis: [abstraction](24-Ontology.Reasoning#reason-universal-axis-abstraction)

Details

Question
What is the best possible state?

Fields
operations-research

Surfaces
none

Detectors
none

### complexity

- Nature: difficulty
- Universal axis: [abstraction](24-Ontology.Reasoning#reason-universal-axis-abstraction)

Details

Question
How difficult is the transformation?

Fields
computation-theory

Surfaces
none

Detectors
none

## The modes

Each reasoning mode is listed with the practice it names and the techniques that work in it.

### observation

Details

Mode
identifying patterns or examples

Question
What is there?

Techniques
[static-analysis](24-Ontology.Reasoning#reason-technique-static-analysis), [runtime-validation](24-Ontology.Reasoning#reason-technique-runtime-validation), [profiling](24-Ontology.Reasoning#reason-technique-profiling), [heap-analysis](24-Ontology.Reasoning#reason-technique-heap-analysis), [monitoring](24-Ontology.Reasoning#reason-technique-monitoring)

### description

Details

Mode
defining objects

Question
How can it be characterised?

Techniques
[tracing](24-Ontology.Reasoning#reason-technique-tracing)

### comparison

Details

Mode
finding similarities and differences

Question
How is it similar or different?

Techniques
[unit-testing](24-Ontology.Reasoning#reason-technique-unit-testing), [integration-testing](24-Ontology.Reasoning#reason-technique-integration-testing), [end-to-end-testing](24-Ontology.Reasoning#reason-technique-end-to-end-testing), [differential-testing](24-Ontology.Reasoning#reason-technique-differential-testing), [contract-testing](24-Ontology.Reasoning#reason-technique-contract-testing), [assertion-checking](24-Ontology.Reasoning#reason-technique-assertion-checking)

### classification

Details

Mode
grouping by properties

Question
Which kind is it?

Techniques
[property-based-testing](24-Ontology.Reasoning#reason-technique-property-based-testing)

### abstraction

Details

Mode
removing irrelevant details

### generalisation

Details

Mode
extending examples into principles

### formalisation

Details

Mode
expressing ideas symbolically

### explanation

Details

Mode
identifying mechanisms

Question
Why is it this way?

Techniques
[model-checking](24-Ontology.Reasoning#reason-technique-model-checking)

### deduction

Details

Mode
deriving necessary consequences

### construction

Details

Mode
building objects that satisfy rules

### proof

Details

Mode
establishing certainty

### prediction

Details

Mode
inferring future states

Question
What comes next?

Techniques
[load-testing](24-Ontology.Reasoning#reason-technique-load-testing), [stress-testing](24-Ontology.Reasoning#reason-technique-stress-testing)

### optimisation

Details

Mode
selecting preferred solutions

### intervention

Details

Mode
modifying systems

Question
How can it be changed?

Techniques
[fault-injection](24-Ontology.Reasoning#reason-technique-fault-injection), [chaos-testing](24-Ontology.Reasoning#reason-technique-chaos-testing)

### creation

Details

Mode
generating new structures

Question
Can new examples be produced?

Techniques
[fuzz-testing](24-Ontology.Reasoning#reason-technique-fuzz-testing)

### reflection

Details

Mode
discovering the principles behind the examples

Question
What general principles emerge?

Techniques
[deterministic-replay](24-Ontology.Reasoning#reason-technique-deterministic-replay)

## The representations

A result can be encoded in any of these representation layers.

### symbolic

Details

equations, formulas, notation

### logical

Details

statements, predicates, proofs

### numerical

Details

numbers, quantities, measurements

### algebraic

Details

operations, groups, fields

### geometric

Details

shapes, coordinates, spaces

### topological

Details

connectivity, continuity

### graphical

Details

diagrams, graphs, networks

### matrix

Details

linear transformations

### functional

Details

mappings between spaces

### information-theoretic

Details

entropy, encoding, compression

### probabilistic

Details

distributions and likelihoods

### dynamical

Details

state transitions

### computational

Details

algorithms and programs

### categorical

Details

objects and morphisms

## The pattern types

Each pattern type is listed with the mathematical viewpoint it takes.

### symbolic

Details

formal systems and equations

### numerical

Details

quantity and arithmetic

### algebraic

Details

operations and transformations

### geometric

Details

shape and space

### topological

Details

connectivity and invariance

### logical

Details

truth and implication

### combinatorial

Details

possible arrangements

### statistical

Details

distribution and variation

### probabilistic

Details

randomness and uncertainty

### information

Details

compression and complexity

### dynamical

Details

change over time

### computational

Details

procedures and algorithms

### categorical

Details

relationships between structures

### fractal

Details

recursive self-similarity

## The models

The models are sequences that restate the same cycle from different starting points.

### ontogenesis

- Question: How does a pattern come to be?
- Recursion: emergence → difference

Details

Sequence
[existence](24-Ontology.Reasoning#reason-substrate-node-existence) → [difference](24-Ontology.Reasoning#reason-substrate-node-difference) → [relation](24-Ontology.Reasoning#reason-substrate-node-relation) → [structure](24-Ontology.Reasoning#reason-substrate-node-structure) → [transformation](24-Ontology.Reasoning#reason-substrate-node-transformation) → [constraint](24-Ontology.Reasoning#reason-substrate-node-constraint) → [emergence](24-Ontology.Reasoning#reason-substrate-node-emergence)

### epistemology

- Question: How is a pattern known?

Details

Sequence
[observation](24-Ontology.Reasoning#reason-mode-observation) → [description](24-Ontology.Reasoning#reason-mode-description) → [comparison](24-Ontology.Reasoning#reason-mode-comparison) → [classification](24-Ontology.Reasoning#reason-mode-classification) → [explanation](24-Ontology.Reasoning#reason-mode-explanation) → [prediction](24-Ontology.Reasoning#reason-mode-prediction) → [intervention](24-Ontology.Reasoning#reason-mode-intervention) → [creation](24-Ontology.Reasoning#reason-mode-creation) → [reflection](24-Ontology.Reasoning#reason-mode-reflection)

### cognition

- Question: How does a system perceive, act, and adapt?
- Recursion: evolution → difference

Details

Sequence
[existence](24-Ontology.Reasoning#reason-substrate-node-existence) → [difference](24-Ontology.Reasoning#reason-substrate-node-difference) → [relation](24-Ontology.Reasoning#reason-substrate-node-relation) → [structure](24-Ontology.Reasoning#reason-substrate-node-structure) → [transformation](24-Ontology.Reasoning#reason-substrate-node-transformation) → [constraint](24-Ontology.Reasoning#reason-substrate-node-constraint) → [emergence](24-Ontology.Reasoning#reason-substrate-node-emergence) → [representation](24-Ontology.Reasoning#reason-axis-representation) → memory → [prediction](24-Ontology.Reasoning#reason-mode-prediction) → action → feedback → evolution

### pattern-cycle

- Question: How does pattern-work proceed?
- Recursion: create → exist

Details

Sequence
exist → differentiate → relate → organise → transform → constrain → stabilise → represent → reason → predict → create

## The universal axes

The five universal axes are listed with the dimensions each one subsumes and the lenses that sit on it.

### existence

Details

Question
What entities are present?

Subsumes
[identity](24-Ontology.Reasoning#reason-dimension-identity)

### arrangement

Details

Question
How are they organised?

Subsumes
[structure](24-Ontology.Reasoning#reason-dimension-structure), [space](24-Ontology.Reasoning#reason-dimension-space)

Lenses
[structural](24-Ontology.Reasoning#reason-lens-structural), [spatial](24-Ontology.Reasoning#reason-lens-spatial), [invariant](24-Ontology.Reasoning#reason-lens-invariant)

### dynamics

Details

Question
How do they change?

Subsumes
[time](24-Ontology.Reasoning#reason-dimension-time), evolution

Lenses
[temporal](24-Ontology.Reasoning#reason-lens-temporal), [frequency](24-Ontology.Reasoning#reason-lens-frequency), [sequential](24-Ontology.Reasoning#reason-lens-sequential), [evolutionary](24-Ontology.Reasoning#reason-lens-evolutionary), [transformational](24-Ontology.Reasoning#reason-lens-transformational)

### interaction

Details

Question
How do they influence one another?

Subsumes
[relation](24-Ontology.Reasoning#reason-dimension-relation), [behaviour](24-Ontology.Reasoning#reason-dimension-behaviour), causality

Lenses
[relational](24-Ontology.Reasoning#reason-lens-relational), [behavioural](24-Ontology.Reasoning#reason-lens-behavioural), [causal](24-Ontology.Reasoning#reason-lens-causal)

### abstraction

Details

Question
What meaning or principle can be inferred?

Subsumes
semantics, [function](24-Ontology.Reasoning#reason-dimension-function), [prediction](24-Ontology.Reasoning#reason-mode-prediction)

Lenses
[statistical](24-Ontology.Reasoning#reason-lens-statistical), [functional](24-Ontology.Reasoning#reason-lens-functional), [semantic](24-Ontology.Reasoning#reason-lens-semantic), [predictive](24-Ontology.Reasoning#reason-lens-predictive), [anomaly](24-Ontology.Reasoning#reason-lens-anomaly), [fractal](24-Ontology.Reasoning#reason-lens-fractal), [optimisation](24-Ontology.Reasoning#reason-lens-optimisation), [complexity](24-Ontology.Reasoning#reason-lens-complexity)

## The test surfaces

The test surfaces are what a system can be wrong about. Each is a dimension seen through a lens, listed with the invariant that must hold, the techniques that observe it, the predicate and what grounds it, the evidence it requires and the verdicts it can return. The architecture page reads the same grid in [what can drift, seen through how it drifts](18-Architecture.Coverage#what-can-drift-seen-through-how-it-drifts).

### semantic-correctness

- Dimension: [meaning](24-Ontology.Reasoning#reason-dimension-meaning)
- Lens: [semantic](24-Ontology.Reasoning#reason-lens-semantic)
- Invariant: [correct-outputs](24-Ontology.Reasoning#reason-invariant-correct-outputs)

Details

Failure modes
wrong value, incorrect algorithm, wrong computation

Techniques
[unit-testing](24-Ontology.Reasoning#reason-technique-unit-testing), [property-based-testing](24-Ontology.Reasoning#reason-technique-property-based-testing), [differential-testing](24-Ontology.Reasoning#reason-technique-differential-testing), [assertion-checking](24-Ontology.Reasoning#reason-technique-assertion-checking)

Predicate grounds
[ver-ground-truth](24-Ontology.Reasoning#reason-node-ver-ground-truth)

Evidence
test-result · required

Evidence grounds
[ver-evidence](24-Ontology.Reasoning#reason-node-ver-evidence)

Verdicts
pass, fail, unknown

Predicate · equivalence

```text
output(input) = expected(input)
```

### functional-correctness

- Dimension: [function](24-Ontology.Reasoning#reason-dimension-function)
- Lens: [behavioural](24-Ontology.Reasoning#reason-lens-behavioural)
- Invariant: [correct-state-evolution](24-Ontology.Reasoning#reason-invariant-correct-state-evolution)

Details

Failure modes
invalid workflow, missing transition, incorrect business rule

Techniques
[integration-testing](24-Ontology.Reasoning#reason-technique-integration-testing), [model-checking](24-Ontology.Reasoning#reason-technique-model-checking)

Predicate grounds
[ver-ground-truth](24-Ontology.Reasoning#reason-node-ver-ground-truth)

Evidence
test-result · required

Evidence grounds
[ver-evidence](24-Ontology.Reasoning#reason-node-ver-evidence)

Verdicts
pass, fail, unknown

Predicate · invariant

```text
transition in allowedTransitions
```

### state-correctness

- Dimension: [state](24-Ontology.Reasoning#reason-dimension-state)
- Lens: [sequential](24-Ontology.Reasoning#reason-lens-sequential)
- Invariant: [valid-state-transitions](24-Ontology.Reasoning#reason-invariant-valid-state-transitions)

Details

Failure modes
invalid state, broken state transitions, violated lifecycle rules

Techniques
[assertion-checking](24-Ontology.Reasoning#reason-technique-assertion-checking), [property-based-testing](24-Ontology.Reasoning#reason-technique-property-based-testing)

Predicate grounds
[ver-ground-truth](24-Ontology.Reasoning#reason-node-ver-ground-truth)

Evidence
test-result · required

Evidence grounds
[ver-evidence](24-Ontology.Reasoning#reason-node-ver-evidence)

Verdicts
pass, fail, unknown

Predicate · temporal-order

```text
state[t+1] in next(state[t])
```

### interface-correctness

- Dimension: [structure](24-Ontology.Reasoning#reason-dimension-structure)
- Lens: [structural](24-Ontology.Reasoning#reason-lens-structural)
- Invariant: [valid-interfaces-and-contracts](24-Ontology.Reasoning#reason-invariant-valid-interfaces-and-contracts)

Details

Failure modes
invalid input/output shape, schema mismatch, contract violation

Techniques
[runtime-validation](24-Ontology.Reasoning#reason-technique-runtime-validation), [contract-testing](24-Ontology.Reasoning#reason-technique-contract-testing)

Predicate grounds
[ver-ground-truth](24-Ontology.Reasoning#reason-node-ver-ground-truth)

Evidence
test-result · required

Evidence grounds
[ver-evidence](24-Ontology.Reasoning#reason-node-ver-evidence)

Verdicts
pass, fail, unknown

Predicate · schema

```text
payload models declaredSchema
```

### interaction-correctness

- Dimension: [relation](24-Ontology.Reasoning#reason-dimension-relation)
- Lens: [relational](24-Ontology.Reasoning#reason-lens-relational)
- Invariant: [correct-interactions](24-Ontology.Reasoning#reason-invariant-correct-interactions)

Details

Failure modes
wrong API response, incorrect UI behaviour, invalid component communication

Techniques
[end-to-end-testing](24-Ontology.Reasoning#reason-technique-end-to-end-testing), [contract-testing](24-Ontology.Reasoning#reason-technique-contract-testing), [integration-testing](24-Ontology.Reasoning#reason-technique-integration-testing)

Predicate grounds
[ver-ground-truth](24-Ontology.Reasoning#reason-node-ver-ground-truth)

Evidence
test-result · required

Evidence grounds
[ver-evidence](24-Ontology.Reasoning#reason-node-ver-evidence)

Verdicts
pass, fail, unknown

Predicate · equivalence

```text
response = contract(request)
```

### temporal-correctness

- Dimension: [time](24-Ontology.Reasoning#reason-dimension-time)
- Lens: [temporal](24-Ontology.Reasoning#reason-lens-temporal)
- Invariant: [acceptable-execution-time](24-Ontology.Reasoning#reason-invariant-acceptable-execution-time)

Details

Failure modes
timeout, deadline miss, stale data, starvation

Techniques
[load-testing](24-Ontology.Reasoning#reason-technique-load-testing), [monitoring](24-Ontology.Reasoning#reason-technique-monitoring), [tracing](24-Ontology.Reasoning#reason-technique-tracing)

Predicate grounds
[ver-ground-truth](24-Ontology.Reasoning#reason-node-ver-ground-truth)

Evidence
measurement · required

Evidence grounds
[ver-evidence](24-Ontology.Reasoning#reason-node-ver-evidence)

Verdicts
pass, fail, unknown

Predicate · bound

```text
elapsed <= deadline
```

### concurrency-correctness

- Dimension: [behaviour](24-Ontology.Reasoning#reason-dimension-behaviour)
- Lens: [temporal](24-Ontology.Reasoning#reason-lens-temporal)
- Invariant: [safe-concurrent-behaviour](24-Ontology.Reasoning#reason-invariant-safe-concurrent-behaviour)

Details

Failure modes
race conditions, deadlocks, livelocks, ordering failures

Techniques
[stress-testing](24-Ontology.Reasoning#reason-technique-stress-testing), [deterministic-replay](24-Ontology.Reasoning#reason-technique-deterministic-replay)

Predicate grounds
[ver-ground-truth](24-Ontology.Reasoning#reason-node-ver-ground-truth)

Evidence
runtime-observation · required

Evidence grounds
[ver-evidence](24-Ontology.Reasoning#reason-node-ver-evidence)

Verdicts
pass, fail, unknown

Predicate · invariant

```text
for-all interleavings: linearizable(history)
```

### memory-correctness

- Dimension: [composition](24-Ontology.Reasoning#reason-dimension-composition)
- Lens: [evolutionary](24-Ontology.Reasoning#reason-lens-evolutionary)
- Invariant: [controlled-memory-usage](24-Ontology.Reasoning#reason-invariant-controlled-memory-usage)

Details

Failure modes
memory leaks, excessive allocation, fragmentation, retention bugs

Techniques
[heap-analysis](24-Ontology.Reasoning#reason-technique-heap-analysis), [profiling](24-Ontology.Reasoning#reason-technique-profiling)

Predicate grounds
[ver-ground-truth](24-Ontology.Reasoning#reason-node-ver-ground-truth)

Evidence
measurement · required

Evidence grounds
[ver-evidence](24-Ontology.Reasoning#reason-node-ver-evidence)

Verdicts
pass, fail, unknown

Predicate · bound

```text
liveSet bounded as t grows and retained delta approaches 0
```

### resource-correctness

- Dimension: [composition](24-Ontology.Reasoning#reason-dimension-composition)
- Lens: [behavioural](24-Ontology.Reasoning#reason-lens-behavioural)
- Invariant: [acceptable-resource-consumption](24-Ontology.Reasoning#reason-invariant-acceptable-resource-consumption)

Details

Failure modes
file/socket/connection/handle leaks

Techniques
[monitoring](24-Ontology.Reasoning#reason-technique-monitoring), [assertion-checking](24-Ontology.Reasoning#reason-technique-assertion-checking)

Predicate grounds
[ver-ground-truth](24-Ontology.Reasoning#reason-node-ver-ground-truth)

Evidence
runtime-observation · required

Evidence grounds
[ver-evidence](24-Ontology.Reasoning#reason-node-ver-evidence)

Verdicts
pass, fail, unknown

Predicate · absence

```text
acquired = released (no leaked handles)
```

### performance-correctness

- Dimension: [scale](24-Ontology.Reasoning#reason-dimension-scale)
- Lens: [statistical](24-Ontology.Reasoning#reason-lens-statistical)
- Invariant: [acceptable-execution-time](24-Ontology.Reasoning#reason-invariant-acceptable-execution-time)

Details

Failure modes
slow algorithms, excessive CPU, high latency, throughput degradation

Techniques
[profiling](24-Ontology.Reasoning#reason-technique-profiling), [load-testing](24-Ontology.Reasoning#reason-technique-load-testing)

Predicate grounds
[ver-ground-truth](24-Ontology.Reasoning#reason-node-ver-ground-truth)

Evidence
measurement · required

Evidence grounds
[ver-evidence](24-Ontology.Reasoning#reason-node-ver-evidence)

Verdicts
pass, fail, unknown

Predicate · bound

```text
latency_p99 <= budget and throughput >= floor
```

### reliability-correctness

- Dimension: [probability](24-Ontology.Reasoning#reason-dimension-probability)
- Lens: [anomaly](24-Ontology.Reasoning#reason-lens-anomaly)
- Invariant: [reliability-under-faults](24-Ontology.Reasoning#reason-invariant-reliability-under-faults)

Details

Failure modes
crashes, unhandled exceptions, process termination

Techniques
[chaos-testing](24-Ontology.Reasoning#reason-technique-chaos-testing), [fault-injection](24-Ontology.Reasoning#reason-technique-fault-injection), [monitoring](24-Ontology.Reasoning#reason-technique-monitoring)

Predicate grounds
[ver-ground-truth](24-Ontology.Reasoning#reason-node-ver-ground-truth)

Evidence
runtime-observation · required

Evidence grounds
[ver-evidence](24-Ontology.Reasoning#reason-node-ver-evidence)

Verdicts
pass, fail, unknown

Predicate · absence

```text
no input leads to an unhandled fault
```

### availability-correctness

- Dimension: [probability](24-Ontology.Reasoning#reason-dimension-probability)
- Lens: [temporal](24-Ontology.Reasoning#reason-lens-temporal)
- Invariant: [availability-under-stress](24-Ontology.Reasoning#reason-invariant-availability-under-stress)

Details

Failure modes
service outage, cascading failure, degraded service

Techniques
[chaos-testing](24-Ontology.Reasoning#reason-technique-chaos-testing), [fault-injection](24-Ontology.Reasoning#reason-technique-fault-injection)

Predicate grounds
[ver-ground-truth](24-Ontology.Reasoning#reason-node-ver-ground-truth)

Evidence
runtime-observation · required

Evidence grounds
[ver-evidence](24-Ontology.Reasoning#reason-node-ver-evidence)

Verdicts
pass, fail, unknown

Predicate · bound

```text
uptime >= SLO under the declared fault set
```

### consistency-correctness

- Dimension: [relation](24-Ontology.Reasoning#reason-dimension-relation)
- Lens: [statistical](24-Ontology.Reasoning#reason-lens-statistical)
- Invariant: [consistency-across-components](24-Ontology.Reasoning#reason-invariant-consistency-across-components)

Details

Failure modes
stale cache, divergent replicas, invalid synchronization

Techniques
[differential-testing](24-Ontology.Reasoning#reason-technique-differential-testing), [assertion-checking](24-Ontology.Reasoning#reason-technique-assertion-checking)

Predicate grounds
[ver-ground-truth](24-Ontology.Reasoning#reason-node-ver-ground-truth)

Evidence
test-result · required

Evidence grounds
[ver-evidence](24-Ontology.Reasoning#reason-node-ver-evidence)

Verdicts
pass, fail, unknown

Predicate · invariant

```text
for-all replicas: converge(state)
```

### data-correctness

- Dimension: [identity](24-Ontology.Reasoning#reason-dimension-identity)
- Lens: [structural](24-Ontology.Reasoning#reason-lens-structural)
- Invariant: [correct-outputs](24-Ontology.Reasoning#reason-invariant-correct-outputs)

Details

Failure modes
corrupted persistence, invalid migrations, duplicate records

Techniques
[assertion-checking](24-Ontology.Reasoning#reason-technique-assertion-checking), [integration-testing](24-Ontology.Reasoning#reason-technique-integration-testing)

Predicate grounds
[ver-ground-truth](24-Ontology.Reasoning#reason-node-ver-ground-truth)

Evidence
test-result · required

Evidence grounds
[ver-evidence](24-Ontology.Reasoning#reason-node-ver-evidence)

Verdicts
pass, fail, unknown

Predicate · invariant

```text
persisted = written and migrate then inverse = identity
```

### numerical-correctness

- Dimension: [scale](24-Ontology.Reasoning#reason-dimension-scale)
- Lens: [anomaly](24-Ontology.Reasoning#reason-lens-anomaly)
- Invariant: [numerical-validity](24-Ontology.Reasoning#reason-invariant-numerical-validity)

Details

Failure modes
overflow, precision loss, NaN propagation

Techniques
[property-based-testing](24-Ontology.Reasoning#reason-technique-property-based-testing), [static-analysis](24-Ontology.Reasoning#reason-technique-static-analysis)

Predicate grounds
[ver-ground-truth](24-Ontology.Reasoning#reason-node-ver-ground-truth)

Evidence
analysis-report · required

Evidence grounds
[ver-evidence](24-Ontology.Reasoning#reason-node-ver-evidence)

Verdicts
pass, fail, unknown

Predicate · invariant

```text
result is finite and not overflow and not NaN
```

### security-correctness

- Dimension: [cause](24-Ontology.Reasoning#reason-dimension-cause)
- Lens: [causal](24-Ontology.Reasoning#reason-lens-causal)
- Invariant: [security-boundaries](24-Ontology.Reasoning#reason-invariant-security-boundaries)

Details

Failure modes
injection, privilege escalation, unsafe deserialization

Techniques
[static-analysis](24-Ontology.Reasoning#reason-technique-static-analysis), [fuzz-testing](24-Ontology.Reasoning#reason-technique-fuzz-testing)

Predicate grounds
[ver-ground-truth](24-Ontology.Reasoning#reason-node-ver-ground-truth)

Evidence
analysis-report · required

Evidence grounds
[ver-evidence](24-Ontology.Reasoning#reason-node-ver-evidence)

Verdicts
pass, fail, unknown

Predicate · absence

```text
no input yields privilege escalation or injection
```

### determinism-correctness

- Dimension: [novelty](24-Ontology.Reasoning#reason-dimension-novelty)
- Lens: [anomaly](24-Ontology.Reasoning#reason-lens-anomaly)
- Invariant: [deterministic-behaviour-where-required](24-Ontology.Reasoning#reason-invariant-deterministic-behaviour-where-required)

Details

Failure modes
the same input producing different outputs

Techniques
[property-based-testing](24-Ontology.Reasoning#reason-technique-property-based-testing), [deterministic-replay](24-Ontology.Reasoning#reason-technique-deterministic-replay)

Predicate grounds
[ver-ground-truth](24-Ontology.Reasoning#reason-node-ver-ground-truth)

Evidence
test-result · required

Evidence grounds
[ver-evidence](24-Ontology.Reasoning#reason-node-ver-evidence)

Verdicts
pass, fail, unknown

Predicate · equivalence

```text
f(x) = f(x) across runs
```

### protocol-correctness

- Dimension: [relation](24-Ontology.Reasoning#reason-dimension-relation)
- Lens: [sequential](24-Ontology.Reasoning#reason-lens-sequential)
- Invariant: [protocol-compliance](24-Ontology.Reasoning#reason-invariant-protocol-compliance)

Details

Failure modes
invalid message ordering, malformed communication sequence

Techniques
[contract-testing](24-Ontology.Reasoning#reason-technique-contract-testing), [model-checking](24-Ontology.Reasoning#reason-technique-model-checking)

Predicate grounds
[ver-ground-truth](24-Ontology.Reasoning#reason-node-ver-ground-truth)

Evidence
test-result · required

Evidence grounds
[ver-evidence](24-Ontology.Reasoning#reason-node-ver-evidence)

Verdicts
pass, fail, unknown

Predicate · temporal-order

```text
messageSeq in protocolGrammar
```

### configuration-correctness

- Dimension: [state](24-Ontology.Reasoning#reason-dimension-state)
- Lens: [structural](24-Ontology.Reasoning#reason-lens-structural)
- Invariant: [configuration-validity](24-Ontology.Reasoning#reason-invariant-configuration-validity)

Details

Failure modes
invalid environment variables, feature flag errors, deployment mismatch

Techniques
[runtime-validation](24-Ontology.Reasoning#reason-technique-runtime-validation), [static-analysis](24-Ontology.Reasoning#reason-technique-static-analysis)

Predicate grounds
[ver-ground-truth](24-Ontology.Reasoning#reason-node-ver-ground-truth)

Evidence
analysis-report · required

Evidence grounds
[ver-evidence](24-Ontology.Reasoning#reason-node-ver-evidence)

Verdicts
pass, fail, unknown

Predicate · schema

```text
config models configSchema
```

### observability-correctness

- Dimension: [meaning](24-Ontology.Reasoning#reason-dimension-meaning)
- Lens: [frequency](24-Ontology.Reasoning#reason-lens-frequency)
- Invariant: [accurate-observability](24-Ontology.Reasoning#reason-invariant-accurate-observability)

Details

Failure modes
missing logs, incorrect metrics, broken traces

Techniques
[monitoring](24-Ontology.Reasoning#reason-technique-monitoring), [tracing](24-Ontology.Reasoning#reason-technique-tracing)

Predicate grounds
[ver-ground-truth](24-Ontology.Reasoning#reason-node-ver-ground-truth)

Evidence
runtime-observation · required

Evidence grounds
[ver-evidence](24-Ontology.Reasoning#reason-node-ver-evidence)

Verdicts
pass, fail, unknown

Predicate · invariant

```text
for-all event: emitted and measurable
```

## The techniques

Each technique a surface is observed by works in one reasoning mode and is listed with the surfaces that use it.

### static-analysis

- Mode: [observation](24-Ontology.Reasoning#reason-mode-observation)

Details

Principle
Reads structure and types for defects before execution

Surfaces
[numerical-correctness](24-Ontology.Reasoning#reason-test-surface-numerical-correctness), [security-correctness](24-Ontology.Reasoning#reason-test-surface-security-correctness), [configuration-correctness](24-Ontology.Reasoning#reason-test-surface-configuration-correctness)

### unit-testing

- Mode: [comparison](24-Ontology.Reasoning#reason-mode-comparison)

Details

Principle
Compares observed with expected results on an isolated unit

Surfaces
[semantic-correctness](24-Ontology.Reasoning#reason-test-surface-semantic-correctness)

### integration-testing

- Mode: [comparison](24-Ontology.Reasoning#reason-mode-comparison)

Details

Principle
Compares observed with expected results across cooperating parts

Surfaces
[functional-correctness](24-Ontology.Reasoning#reason-test-surface-functional-correctness), [interaction-correctness](24-Ontology.Reasoning#reason-test-surface-interaction-correctness), [data-correctness](24-Ontology.Reasoning#reason-test-surface-data-correctness)

### end-to-end-testing

- Mode: [comparison](24-Ontology.Reasoning#reason-mode-comparison)

Details

Principle
Compares observed with expected results on the whole system

Surfaces
[interaction-correctness](24-Ontology.Reasoning#reason-test-surface-interaction-correctness)

### property-based-testing

- Mode: [classification](24-Ontology.Reasoning#reason-mode-classification)

Details

Principle
Asserts that an invariant holds across a generated input space

Surfaces
[semantic-correctness](24-Ontology.Reasoning#reason-test-surface-semantic-correctness), [state-correctness](24-Ontology.Reasoning#reason-test-surface-state-correctness), [numerical-correctness](24-Ontology.Reasoning#reason-test-surface-numerical-correctness), [determinism-correctness](24-Ontology.Reasoning#reason-test-surface-determinism-correctness)

### differential-testing

- Mode: [comparison](24-Ontology.Reasoning#reason-mode-comparison)

Details

Principle
Compares observed results with a reference implementation, the oracle

Surfaces
[semantic-correctness](24-Ontology.Reasoning#reason-test-surface-semantic-correctness), [consistency-correctness](24-Ontology.Reasoning#reason-test-surface-consistency-correctness)

### contract-testing

- Mode: [comparison](24-Ontology.Reasoning#reason-mode-comparison)

Details

Principle
Compares an observed interface with an agreed contract

Surfaces
[interface-correctness](24-Ontology.Reasoning#reason-test-surface-interface-correctness), [interaction-correctness](24-Ontology.Reasoning#reason-test-surface-interaction-correctness), [protocol-correctness](24-Ontology.Reasoning#reason-test-surface-protocol-correctness)

### runtime-validation

- Mode: [observation](24-Ontology.Reasoning#reason-mode-observation)

Details

Principle
Checks boundary data against its declared shape at runtime

Surfaces
[interface-correctness](24-Ontology.Reasoning#reason-test-surface-interface-correctness), [configuration-correctness](24-Ontology.Reasoning#reason-test-surface-configuration-correctness)

### assertion-checking

- Mode: [comparison](24-Ontology.Reasoning#reason-mode-comparison)

Details

Principle
Checks a runtime condition against an assumed invariant

Surfaces
[semantic-correctness](24-Ontology.Reasoning#reason-test-surface-semantic-correctness), [state-correctness](24-Ontology.Reasoning#reason-test-surface-state-correctness), [resource-correctness](24-Ontology.Reasoning#reason-test-surface-resource-correctness), [consistency-correctness](24-Ontology.Reasoning#reason-test-surface-consistency-correctness), [data-correctness](24-Ontology.Reasoning#reason-test-surface-data-correctness)

### fuzz-testing

- Mode: [creation](24-Ontology.Reasoning#reason-mode-creation)

Details

Principle
Generates adversarial inputs to provoke unhandled failures

Surfaces
[security-correctness](24-Ontology.Reasoning#reason-test-surface-security-correctness)

### load-testing

- Mode: [prediction](24-Ontology.Reasoning#reason-mode-prediction)

Details

Principle
Projects behaviour under expected demand

Surfaces
[temporal-correctness](24-Ontology.Reasoning#reason-test-surface-temporal-correctness), [performance-correctness](24-Ontology.Reasoning#reason-test-surface-performance-correctness)

### stress-testing

- Mode: [prediction](24-Ontology.Reasoning#reason-mode-prediction)

Details

Principle
Projects behaviour past its limits to expose timing and ordering defects

Surfaces
[concurrency-correctness](24-Ontology.Reasoning#reason-test-surface-concurrency-correctness)

### profiling

- Mode: [observation](24-Ontology.Reasoning#reason-mode-observation)

Details

Principle
Measures the distribution of execution cost

Surfaces
[memory-correctness](24-Ontology.Reasoning#reason-test-surface-memory-correctness), [performance-correctness](24-Ontology.Reasoning#reason-test-surface-performance-correctness)

### heap-analysis

- Mode: [observation](24-Ontology.Reasoning#reason-mode-observation)

Details

Principle
Measures allocation and retention over time

Surfaces
[memory-correctness](24-Ontology.Reasoning#reason-test-surface-memory-correctness)

### tracing

- Mode: [description](24-Ontology.Reasoning#reason-mode-description)

Details

Principle
Describes the runtime flow across components

Surfaces
[temporal-correctness](24-Ontology.Reasoning#reason-test-surface-temporal-correctness), [observability-correctness](24-Ontology.Reasoning#reason-test-surface-observability-correctness)

### fault-injection

- Mode: [intervention](24-Ontology.Reasoning#reason-mode-intervention)

Details

Principle
Induces a failure and observes the response

Surfaces
[reliability-correctness](24-Ontology.Reasoning#reason-test-surface-reliability-correctness), [availability-correctness](24-Ontology.Reasoning#reason-test-surface-availability-correctness)

### chaos-testing

- Mode: [intervention](24-Ontology.Reasoning#reason-mode-intervention)

Details

Principle
Induces random failures and observes how the system recovers

Surfaces
[reliability-correctness](24-Ontology.Reasoning#reason-test-surface-reliability-correctness), [availability-correctness](24-Ontology.Reasoning#reason-test-surface-availability-correctness)

### model-checking

- Mode: [explanation](24-Ontology.Reasoning#reason-mode-explanation)

Details

Principle
Proves that a property holds across the reachable state space

Surfaces
[functional-correctness](24-Ontology.Reasoning#reason-test-surface-functional-correctness), [protocol-correctness](24-Ontology.Reasoning#reason-test-surface-protocol-correctness)

### deterministic-replay

- Mode: [reflection](24-Ontology.Reasoning#reason-mode-reflection)

Details

Principle
Reproduces a run to isolate a non-deterministic cause

Surfaces
[concurrency-correctness](24-Ontology.Reasoning#reason-test-surface-concurrency-correctness), [determinism-correctness](24-Ontology.Reasoning#reason-test-surface-determinism-correctness)

### monitoring

- Mode: [observation](24-Ontology.Reasoning#reason-mode-observation)

Details

Principle
Observes live behaviour for deviations from normal

Surfaces
[temporal-correctness](24-Ontology.Reasoning#reason-test-surface-temporal-correctness), [resource-correctness](24-Ontology.Reasoning#reason-test-surface-resource-correctness), [reliability-correctness](24-Ontology.Reasoning#reason-test-surface-reliability-correctness), [observability-correctness](24-Ontology.Reasoning#reason-test-surface-observability-correctness)

## The invariants

Each invariant the test surfaces assert is listed with the surfaces that assert it.

### correct-outputs

Details

Invariant
Outputs are correct

Surfaces
[semantic-correctness](24-Ontology.Reasoning#reason-test-surface-semantic-correctness), [data-correctness](24-Ontology.Reasoning#reason-test-surface-data-correctness)

### correct-state-evolution

Details

Invariant
State evolves correctly

Surfaces
[functional-correctness](24-Ontology.Reasoning#reason-test-surface-functional-correctness)

### valid-state-transitions

Details

Invariant
State transitions are valid

Surfaces
[state-correctness](24-Ontology.Reasoning#reason-test-surface-state-correctness)

### correct-interactions

Details

Invariant
Interactions between components are correct

Surfaces
[interaction-correctness](24-Ontology.Reasoning#reason-test-surface-interaction-correctness)

### valid-interfaces-and-contracts

Details

Invariant
Interfaces and contracts are valid

Surfaces
[interface-correctness](24-Ontology.Reasoning#reason-test-surface-interface-correctness)

### acceptable-execution-time

Details

Invariant
Execution time is acceptable

Surfaces
[temporal-correctness](24-Ontology.Reasoning#reason-test-surface-temporal-correctness), [performance-correctness](24-Ontology.Reasoning#reason-test-surface-performance-correctness)

### acceptable-resource-consumption

Details

Invariant
Resource consumption is acceptable

Surfaces
[resource-correctness](24-Ontology.Reasoning#reason-test-surface-resource-correctness)

### safe-concurrent-behaviour

Details

Invariant
Concurrent behaviour is safe

Surfaces
[concurrency-correctness](24-Ontology.Reasoning#reason-test-surface-concurrency-correctness)

### controlled-memory-usage

Details

Invariant
Memory usage is controlled

Surfaces
[memory-correctness](24-Ontology.Reasoning#reason-test-surface-memory-correctness)

### reliability-under-faults

Details

Invariant
The system stays reliable under faults

Surfaces
[reliability-correctness](24-Ontology.Reasoning#reason-test-surface-reliability-correctness)

### availability-under-stress

Details

Invariant
The system stays available under stress

Surfaces
[availability-correctness](24-Ontology.Reasoning#reason-test-surface-availability-correctness)

### consistency-across-components

Details

Invariant
Components stay consistent with each other

Surfaces
[consistency-correctness](24-Ontology.Reasoning#reason-test-surface-consistency-correctness)

### deterministic-behaviour-where-required

Details

Invariant
Behaviour is deterministic where determinism is required

Surfaces
[determinism-correctness](24-Ontology.Reasoning#reason-test-surface-determinism-correctness)

### numerical-validity

Details

Invariant
Numerical results are valid

Surfaces
[numerical-correctness](24-Ontology.Reasoning#reason-test-surface-numerical-correctness)

### security-boundaries

Details

Invariant
Security boundaries hold

Surfaces
[security-correctness](24-Ontology.Reasoning#reason-test-surface-security-correctness)

### protocol-compliance

Details

Invariant
Communication complies with its protocol

Surfaces
[protocol-correctness](24-Ontology.Reasoning#reason-test-surface-protocol-correctness)

### configuration-validity

Details

Invariant
Configuration is valid

Surfaces
[configuration-correctness](24-Ontology.Reasoning#reason-test-surface-configuration-correctness)

### accurate-observability

Details

Invariant
Logs, metrics and traces report the system accurately

Surfaces
[observability-correctness](24-Ontology.Reasoning#reason-test-surface-observability-correctness)

### epi-reachable-check

Details

Invariant
Every representation in jurisdiction has a computable check

### epi-declared-domain

Details

Invariant
A check's domain is explicit and reported beside its verdict

### epi-declared-dependency

Details

Invariant
A dependency is declared by the referent, never inferred from a name

### epi-verdict-is-representation

Details

Invariant
A verdict is itself a representation and stays checkable

### epi-preserved-distinction

Details

Invariant
A lowering keeps every distinction a later check needs

### epi-fresh-read

Details

Invariant
A check reads a representation derived after the last relevant mutator

### epi-one-derivation

Details

Invariant
One canonical question has one authoritative derivation

### epi-weakest-link

Details

Invariant
A chain is as certain as its least certain link

### epi-observation-locates

Details

Invariant
Dynamic observation locates a failure and never certifies absence

### epi-terminate-on-three

Details

Invariant
Work stops only when saturation, completion and verification all hold

## The uncovered cells

These cells of the dimension and lens grid are not yet covered by any surface. The list is derived from the grid and the surfaces, never stored.

### identity through temporal

Details

[identity](24-Ontology.Reasoning#reason-dimension-identity) through [temporal](24-Ontology.Reasoning#reason-lens-temporal)

### identity through spatial

Details

[identity](24-Ontology.Reasoning#reason-dimension-identity) through [spatial](24-Ontology.Reasoning#reason-lens-spatial)

### identity through statistical

Details

[identity](24-Ontology.Reasoning#reason-dimension-identity) through [statistical](24-Ontology.Reasoning#reason-lens-statistical)

### identity through frequency

Details

[identity](24-Ontology.Reasoning#reason-dimension-identity) through [frequency](24-Ontology.Reasoning#reason-lens-frequency)

### identity through sequential

Details

[identity](24-Ontology.Reasoning#reason-dimension-identity) through [sequential](24-Ontology.Reasoning#reason-lens-sequential)

### identity through relational

Details

[identity](24-Ontology.Reasoning#reason-dimension-identity) through [relational](24-Ontology.Reasoning#reason-lens-relational)

### identity through behavioural

Details

[identity](24-Ontology.Reasoning#reason-dimension-identity) through [behavioural](24-Ontology.Reasoning#reason-lens-behavioural)

### identity through functional

Details

[identity](24-Ontology.Reasoning#reason-dimension-identity) through [functional](24-Ontology.Reasoning#reason-lens-functional)

### identity through semantic

Details

[identity](24-Ontology.Reasoning#reason-dimension-identity) through [semantic](24-Ontology.Reasoning#reason-lens-semantic)

### identity through causal

Details

[identity](24-Ontology.Reasoning#reason-dimension-identity) through [causal](24-Ontology.Reasoning#reason-lens-causal)

### identity through predictive

Details

[identity](24-Ontology.Reasoning#reason-dimension-identity) through [predictive](24-Ontology.Reasoning#reason-lens-predictive)

### identity through anomaly

Details

[identity](24-Ontology.Reasoning#reason-dimension-identity) through [anomaly](24-Ontology.Reasoning#reason-lens-anomaly)

### identity through evolutionary

Details

[identity](24-Ontology.Reasoning#reason-dimension-identity) through [evolutionary](24-Ontology.Reasoning#reason-lens-evolutionary)

### identity through fractal

Details

[identity](24-Ontology.Reasoning#reason-dimension-identity) through [fractal](24-Ontology.Reasoning#reason-lens-fractal)

### identity through transformational

Details

[identity](24-Ontology.Reasoning#reason-dimension-identity) through [transformational](24-Ontology.Reasoning#reason-lens-transformational)

### identity through invariant

Details

[identity](24-Ontology.Reasoning#reason-dimension-identity) through [invariant](24-Ontology.Reasoning#reason-lens-invariant)

### identity through optimisation

Details

[identity](24-Ontology.Reasoning#reason-dimension-identity) through [optimisation](24-Ontology.Reasoning#reason-lens-optimisation)

### identity through complexity

Details

[identity](24-Ontology.Reasoning#reason-dimension-identity) through [complexity](24-Ontology.Reasoning#reason-lens-complexity)

### composition through structural

Details

[composition](24-Ontology.Reasoning#reason-dimension-composition) through [structural](24-Ontology.Reasoning#reason-lens-structural)

### composition through temporal

Details

[composition](24-Ontology.Reasoning#reason-dimension-composition) through [temporal](24-Ontology.Reasoning#reason-lens-temporal)

### composition through spatial

Details

[composition](24-Ontology.Reasoning#reason-dimension-composition) through [spatial](24-Ontology.Reasoning#reason-lens-spatial)

### composition through statistical

Details

[composition](24-Ontology.Reasoning#reason-dimension-composition) through [statistical](24-Ontology.Reasoning#reason-lens-statistical)

### composition through frequency

Details

[composition](24-Ontology.Reasoning#reason-dimension-composition) through [frequency](24-Ontology.Reasoning#reason-lens-frequency)

### composition through sequential

Details

[composition](24-Ontology.Reasoning#reason-dimension-composition) through [sequential](24-Ontology.Reasoning#reason-lens-sequential)

### composition through relational

Details

[composition](24-Ontology.Reasoning#reason-dimension-composition) through [relational](24-Ontology.Reasoning#reason-lens-relational)

### composition through functional

Details

[composition](24-Ontology.Reasoning#reason-dimension-composition) through [functional](24-Ontology.Reasoning#reason-lens-functional)

### composition through semantic

Details

[composition](24-Ontology.Reasoning#reason-dimension-composition) through [semantic](24-Ontology.Reasoning#reason-lens-semantic)

### composition through causal

Details

[composition](24-Ontology.Reasoning#reason-dimension-composition) through [causal](24-Ontology.Reasoning#reason-lens-causal)

### composition through predictive

Details

[composition](24-Ontology.Reasoning#reason-dimension-composition) through [predictive](24-Ontology.Reasoning#reason-lens-predictive)

### composition through anomaly

Details

[composition](24-Ontology.Reasoning#reason-dimension-composition) through [anomaly](24-Ontology.Reasoning#reason-lens-anomaly)

### composition through fractal

Details

[composition](24-Ontology.Reasoning#reason-dimension-composition) through [fractal](24-Ontology.Reasoning#reason-lens-fractal)

### composition through transformational

Details

[composition](24-Ontology.Reasoning#reason-dimension-composition) through [transformational](24-Ontology.Reasoning#reason-lens-transformational)

### composition through invariant

Details

[composition](24-Ontology.Reasoning#reason-dimension-composition) through [invariant](24-Ontology.Reasoning#reason-lens-invariant)

### composition through optimisation

Details

[composition](24-Ontology.Reasoning#reason-dimension-composition) through [optimisation](24-Ontology.Reasoning#reason-lens-optimisation)

### composition through complexity

Details

[composition](24-Ontology.Reasoning#reason-dimension-composition) through [complexity](24-Ontology.Reasoning#reason-lens-complexity)

### structure through temporal

Details

[structure](24-Ontology.Reasoning#reason-dimension-structure) through [temporal](24-Ontology.Reasoning#reason-lens-temporal)

### structure through spatial

Details

[structure](24-Ontology.Reasoning#reason-dimension-structure) through [spatial](24-Ontology.Reasoning#reason-lens-spatial)

### structure through statistical

Details

[structure](24-Ontology.Reasoning#reason-dimension-structure) through [statistical](24-Ontology.Reasoning#reason-lens-statistical)

### structure through frequency

Details

[structure](24-Ontology.Reasoning#reason-dimension-structure) through [frequency](24-Ontology.Reasoning#reason-lens-frequency)

### structure through sequential

Details

[structure](24-Ontology.Reasoning#reason-dimension-structure) through [sequential](24-Ontology.Reasoning#reason-lens-sequential)

### structure through relational

Details

[structure](24-Ontology.Reasoning#reason-dimension-structure) through [relational](24-Ontology.Reasoning#reason-lens-relational)

### structure through behavioural

Details

[structure](24-Ontology.Reasoning#reason-dimension-structure) through [behavioural](24-Ontology.Reasoning#reason-lens-behavioural)

### structure through functional

Details

[structure](24-Ontology.Reasoning#reason-dimension-structure) through [functional](24-Ontology.Reasoning#reason-lens-functional)

### structure through semantic

Details

[structure](24-Ontology.Reasoning#reason-dimension-structure) through [semantic](24-Ontology.Reasoning#reason-lens-semantic)

### structure through causal

Details

[structure](24-Ontology.Reasoning#reason-dimension-structure) through [causal](24-Ontology.Reasoning#reason-lens-causal)

### structure through predictive

Details

[structure](24-Ontology.Reasoning#reason-dimension-structure) through [predictive](24-Ontology.Reasoning#reason-lens-predictive)

### structure through anomaly

Details

[structure](24-Ontology.Reasoning#reason-dimension-structure) through [anomaly](24-Ontology.Reasoning#reason-lens-anomaly)

### structure through evolutionary

Details

[structure](24-Ontology.Reasoning#reason-dimension-structure) through [evolutionary](24-Ontology.Reasoning#reason-lens-evolutionary)

### structure through fractal

Details

[structure](24-Ontology.Reasoning#reason-dimension-structure) through [fractal](24-Ontology.Reasoning#reason-lens-fractal)

### structure through transformational

Details

[structure](24-Ontology.Reasoning#reason-dimension-structure) through [transformational](24-Ontology.Reasoning#reason-lens-transformational)

### structure through invariant

Details

[structure](24-Ontology.Reasoning#reason-dimension-structure) through [invariant](24-Ontology.Reasoning#reason-lens-invariant)

### structure through optimisation

Details

[structure](24-Ontology.Reasoning#reason-dimension-structure) through [optimisation](24-Ontology.Reasoning#reason-lens-optimisation)

### structure through complexity

Details

[structure](24-Ontology.Reasoning#reason-dimension-structure) through [complexity](24-Ontology.Reasoning#reason-lens-complexity)

### relation through structural

Details

[relation](24-Ontology.Reasoning#reason-dimension-relation) through [structural](24-Ontology.Reasoning#reason-lens-structural)

### relation through temporal

Details

[relation](24-Ontology.Reasoning#reason-dimension-relation) through [temporal](24-Ontology.Reasoning#reason-lens-temporal)

### relation through spatial

Details

[relation](24-Ontology.Reasoning#reason-dimension-relation) through [spatial](24-Ontology.Reasoning#reason-lens-spatial)

### relation through frequency

Details

[relation](24-Ontology.Reasoning#reason-dimension-relation) through [frequency](24-Ontology.Reasoning#reason-lens-frequency)

### relation through behavioural

Details

[relation](24-Ontology.Reasoning#reason-dimension-relation) through [behavioural](24-Ontology.Reasoning#reason-lens-behavioural)

### relation through functional

Details

[relation](24-Ontology.Reasoning#reason-dimension-relation) through [functional](24-Ontology.Reasoning#reason-lens-functional)

### relation through semantic

Details

[relation](24-Ontology.Reasoning#reason-dimension-relation) through [semantic](24-Ontology.Reasoning#reason-lens-semantic)

### relation through causal

Details

[relation](24-Ontology.Reasoning#reason-dimension-relation) through [causal](24-Ontology.Reasoning#reason-lens-causal)

### relation through predictive

Details

[relation](24-Ontology.Reasoning#reason-dimension-relation) through [predictive](24-Ontology.Reasoning#reason-lens-predictive)

### relation through anomaly

Details

[relation](24-Ontology.Reasoning#reason-dimension-relation) through [anomaly](24-Ontology.Reasoning#reason-lens-anomaly)

### relation through evolutionary

Details

[relation](24-Ontology.Reasoning#reason-dimension-relation) through [evolutionary](24-Ontology.Reasoning#reason-lens-evolutionary)

### relation through fractal

Details

[relation](24-Ontology.Reasoning#reason-dimension-relation) through [fractal](24-Ontology.Reasoning#reason-lens-fractal)

### relation through transformational

Details

[relation](24-Ontology.Reasoning#reason-dimension-relation) through [transformational](24-Ontology.Reasoning#reason-lens-transformational)

### relation through invariant

Details

[relation](24-Ontology.Reasoning#reason-dimension-relation) through [invariant](24-Ontology.Reasoning#reason-lens-invariant)

### relation through optimisation

Details

[relation](24-Ontology.Reasoning#reason-dimension-relation) through [optimisation](24-Ontology.Reasoning#reason-lens-optimisation)

### relation through complexity

Details

[relation](24-Ontology.Reasoning#reason-dimension-relation) through [complexity](24-Ontology.Reasoning#reason-lens-complexity)

### space through structural

Details

[space](24-Ontology.Reasoning#reason-dimension-space) through [structural](24-Ontology.Reasoning#reason-lens-structural)

### space through temporal

Details

[space](24-Ontology.Reasoning#reason-dimension-space) through [temporal](24-Ontology.Reasoning#reason-lens-temporal)

### space through spatial

Details

[space](24-Ontology.Reasoning#reason-dimension-space) through [spatial](24-Ontology.Reasoning#reason-lens-spatial)

### space through statistical

Details

[space](24-Ontology.Reasoning#reason-dimension-space) through [statistical](24-Ontology.Reasoning#reason-lens-statistical)

### space through frequency

Details

[space](24-Ontology.Reasoning#reason-dimension-space) through [frequency](24-Ontology.Reasoning#reason-lens-frequency)

### space through sequential

Details

[space](24-Ontology.Reasoning#reason-dimension-space) through [sequential](24-Ontology.Reasoning#reason-lens-sequential)

### space through relational

Details

[space](24-Ontology.Reasoning#reason-dimension-space) through [relational](24-Ontology.Reasoning#reason-lens-relational)

### space through behavioural

Details

[space](24-Ontology.Reasoning#reason-dimension-space) through [behavioural](24-Ontology.Reasoning#reason-lens-behavioural)

### space through functional

Details

[space](24-Ontology.Reasoning#reason-dimension-space) through [functional](24-Ontology.Reasoning#reason-lens-functional)

### space through semantic

Details

[space](24-Ontology.Reasoning#reason-dimension-space) through [semantic](24-Ontology.Reasoning#reason-lens-semantic)

### space through causal

Details

[space](24-Ontology.Reasoning#reason-dimension-space) through [causal](24-Ontology.Reasoning#reason-lens-causal)

### space through predictive

Details

[space](24-Ontology.Reasoning#reason-dimension-space) through [predictive](24-Ontology.Reasoning#reason-lens-predictive)

### space through anomaly

Details

[space](24-Ontology.Reasoning#reason-dimension-space) through [anomaly](24-Ontology.Reasoning#reason-lens-anomaly)

### space through evolutionary

Details

[space](24-Ontology.Reasoning#reason-dimension-space) through [evolutionary](24-Ontology.Reasoning#reason-lens-evolutionary)

### space through fractal

Details

[space](24-Ontology.Reasoning#reason-dimension-space) through [fractal](24-Ontology.Reasoning#reason-lens-fractal)

### space through transformational

Details

[space](24-Ontology.Reasoning#reason-dimension-space) through [transformational](24-Ontology.Reasoning#reason-lens-transformational)

### space through invariant

Details

[space](24-Ontology.Reasoning#reason-dimension-space) through [invariant](24-Ontology.Reasoning#reason-lens-invariant)

### space through optimisation

Details

[space](24-Ontology.Reasoning#reason-dimension-space) through [optimisation](24-Ontology.Reasoning#reason-lens-optimisation)

### space through complexity

Details

[space](24-Ontology.Reasoning#reason-dimension-space) through [complexity](24-Ontology.Reasoning#reason-lens-complexity)

### time through structural

Details

[time](24-Ontology.Reasoning#reason-dimension-time) through [structural](24-Ontology.Reasoning#reason-lens-structural)

### time through spatial

Details

[time](24-Ontology.Reasoning#reason-dimension-time) through [spatial](24-Ontology.Reasoning#reason-lens-spatial)

### time through statistical

Details

[time](24-Ontology.Reasoning#reason-dimension-time) through [statistical](24-Ontology.Reasoning#reason-lens-statistical)

### time through frequency

Details

[time](24-Ontology.Reasoning#reason-dimension-time) through [frequency](24-Ontology.Reasoning#reason-lens-frequency)

### time through sequential

Details

[time](24-Ontology.Reasoning#reason-dimension-time) through [sequential](24-Ontology.Reasoning#reason-lens-sequential)

### time through relational

Details

[time](24-Ontology.Reasoning#reason-dimension-time) through [relational](24-Ontology.Reasoning#reason-lens-relational)

### time through behavioural

Details

[time](24-Ontology.Reasoning#reason-dimension-time) through [behavioural](24-Ontology.Reasoning#reason-lens-behavioural)

### time through functional

Details

[time](24-Ontology.Reasoning#reason-dimension-time) through [functional](24-Ontology.Reasoning#reason-lens-functional)

### time through semantic

Details

[time](24-Ontology.Reasoning#reason-dimension-time) through [semantic](24-Ontology.Reasoning#reason-lens-semantic)

### time through causal

Details

[time](24-Ontology.Reasoning#reason-dimension-time) through [causal](24-Ontology.Reasoning#reason-lens-causal)

### time through predictive

Details

[time](24-Ontology.Reasoning#reason-dimension-time) through [predictive](24-Ontology.Reasoning#reason-lens-predictive)

### time through anomaly

Details

[time](24-Ontology.Reasoning#reason-dimension-time) through [anomaly](24-Ontology.Reasoning#reason-lens-anomaly)

### time through evolutionary

Details

[time](24-Ontology.Reasoning#reason-dimension-time) through [evolutionary](24-Ontology.Reasoning#reason-lens-evolutionary)

### time through fractal

Details

[time](24-Ontology.Reasoning#reason-dimension-time) through [fractal](24-Ontology.Reasoning#reason-lens-fractal)

### time through transformational

Details

[time](24-Ontology.Reasoning#reason-dimension-time) through [transformational](24-Ontology.Reasoning#reason-lens-transformational)

### time through invariant

Details

[time](24-Ontology.Reasoning#reason-dimension-time) through [invariant](24-Ontology.Reasoning#reason-lens-invariant)

### time through optimisation

Details

[time](24-Ontology.Reasoning#reason-dimension-time) through [optimisation](24-Ontology.Reasoning#reason-lens-optimisation)

### time through complexity

Details

[time](24-Ontology.Reasoning#reason-dimension-time) through [complexity](24-Ontology.Reasoning#reason-lens-complexity)

### state through temporal

Details

[state](24-Ontology.Reasoning#reason-dimension-state) through [temporal](24-Ontology.Reasoning#reason-lens-temporal)

### state through spatial

Details

[state](24-Ontology.Reasoning#reason-dimension-state) through [spatial](24-Ontology.Reasoning#reason-lens-spatial)

### state through statistical

Details

[state](24-Ontology.Reasoning#reason-dimension-state) through [statistical](24-Ontology.Reasoning#reason-lens-statistical)

### state through frequency

Details

[state](24-Ontology.Reasoning#reason-dimension-state) through [frequency](24-Ontology.Reasoning#reason-lens-frequency)

### state through relational

Details

[state](24-Ontology.Reasoning#reason-dimension-state) through [relational](24-Ontology.Reasoning#reason-lens-relational)

### state through behavioural

Details

[state](24-Ontology.Reasoning#reason-dimension-state) through [behavioural](24-Ontology.Reasoning#reason-lens-behavioural)

### state through functional

Details

[state](24-Ontology.Reasoning#reason-dimension-state) through [functional](24-Ontology.Reasoning#reason-lens-functional)

### state through semantic

Details

[state](24-Ontology.Reasoning#reason-dimension-state) through [semantic](24-Ontology.Reasoning#reason-lens-semantic)

### state through causal

Details

[state](24-Ontology.Reasoning#reason-dimension-state) through [causal](24-Ontology.Reasoning#reason-lens-causal)

### state through predictive

Details

[state](24-Ontology.Reasoning#reason-dimension-state) through [predictive](24-Ontology.Reasoning#reason-lens-predictive)

### state through anomaly

Details

[state](24-Ontology.Reasoning#reason-dimension-state) through [anomaly](24-Ontology.Reasoning#reason-lens-anomaly)

### state through evolutionary

Details

[state](24-Ontology.Reasoning#reason-dimension-state) through [evolutionary](24-Ontology.Reasoning#reason-lens-evolutionary)

### state through fractal

Details

[state](24-Ontology.Reasoning#reason-dimension-state) through [fractal](24-Ontology.Reasoning#reason-lens-fractal)

### state through transformational

Details

[state](24-Ontology.Reasoning#reason-dimension-state) through [transformational](24-Ontology.Reasoning#reason-lens-transformational)

### state through invariant

Details

[state](24-Ontology.Reasoning#reason-dimension-state) through [invariant](24-Ontology.Reasoning#reason-lens-invariant)

### state through optimisation

Details

[state](24-Ontology.Reasoning#reason-dimension-state) through [optimisation](24-Ontology.Reasoning#reason-lens-optimisation)

### state through complexity

Details

[state](24-Ontology.Reasoning#reason-dimension-state) through [complexity](24-Ontology.Reasoning#reason-lens-complexity)

### change through structural

Details

[change](24-Ontology.Reasoning#reason-dimension-change) through [structural](24-Ontology.Reasoning#reason-lens-structural)

### change through temporal

Details

[change](24-Ontology.Reasoning#reason-dimension-change) through [temporal](24-Ontology.Reasoning#reason-lens-temporal)

### change through spatial

Details

[change](24-Ontology.Reasoning#reason-dimension-change) through [spatial](24-Ontology.Reasoning#reason-lens-spatial)

### change through statistical

Details

[change](24-Ontology.Reasoning#reason-dimension-change) through [statistical](24-Ontology.Reasoning#reason-lens-statistical)

### change through frequency

Details

[change](24-Ontology.Reasoning#reason-dimension-change) through [frequency](24-Ontology.Reasoning#reason-lens-frequency)

### change through sequential

Details

[change](24-Ontology.Reasoning#reason-dimension-change) through [sequential](24-Ontology.Reasoning#reason-lens-sequential)

### change through relational

Details

[change](24-Ontology.Reasoning#reason-dimension-change) through [relational](24-Ontology.Reasoning#reason-lens-relational)

### change through behavioural

Details

[change](24-Ontology.Reasoning#reason-dimension-change) through [behavioural](24-Ontology.Reasoning#reason-lens-behavioural)

### change through functional

Details

[change](24-Ontology.Reasoning#reason-dimension-change) through [functional](24-Ontology.Reasoning#reason-lens-functional)

### change through semantic

Details

[change](24-Ontology.Reasoning#reason-dimension-change) through [semantic](24-Ontology.Reasoning#reason-lens-semantic)

### change through causal

Details

[change](24-Ontology.Reasoning#reason-dimension-change) through [causal](24-Ontology.Reasoning#reason-lens-causal)

### change through predictive

Details

[change](24-Ontology.Reasoning#reason-dimension-change) through [predictive](24-Ontology.Reasoning#reason-lens-predictive)

### change through anomaly

Details

[change](24-Ontology.Reasoning#reason-dimension-change) through [anomaly](24-Ontology.Reasoning#reason-lens-anomaly)

### change through evolutionary

Details

[change](24-Ontology.Reasoning#reason-dimension-change) through [evolutionary](24-Ontology.Reasoning#reason-lens-evolutionary)

### change through fractal

Details

[change](24-Ontology.Reasoning#reason-dimension-change) through [fractal](24-Ontology.Reasoning#reason-lens-fractal)

### change through transformational

Details

[change](24-Ontology.Reasoning#reason-dimension-change) through [transformational](24-Ontology.Reasoning#reason-lens-transformational)

### change through invariant

Details

[change](24-Ontology.Reasoning#reason-dimension-change) through [invariant](24-Ontology.Reasoning#reason-lens-invariant)

### change through optimisation

Details

[change](24-Ontology.Reasoning#reason-dimension-change) through [optimisation](24-Ontology.Reasoning#reason-lens-optimisation)

### change through complexity

Details

[change](24-Ontology.Reasoning#reason-dimension-change) through [complexity](24-Ontology.Reasoning#reason-lens-complexity)

### behaviour through structural

Details

[behaviour](24-Ontology.Reasoning#reason-dimension-behaviour) through [structural](24-Ontology.Reasoning#reason-lens-structural)

### behaviour through spatial

Details

[behaviour](24-Ontology.Reasoning#reason-dimension-behaviour) through [spatial](24-Ontology.Reasoning#reason-lens-spatial)

### behaviour through statistical

Details

[behaviour](24-Ontology.Reasoning#reason-dimension-behaviour) through [statistical](24-Ontology.Reasoning#reason-lens-statistical)

### behaviour through frequency

Details

[behaviour](24-Ontology.Reasoning#reason-dimension-behaviour) through [frequency](24-Ontology.Reasoning#reason-lens-frequency)

### behaviour through sequential

Details

[behaviour](24-Ontology.Reasoning#reason-dimension-behaviour) through [sequential](24-Ontology.Reasoning#reason-lens-sequential)

### behaviour through relational

Details

[behaviour](24-Ontology.Reasoning#reason-dimension-behaviour) through [relational](24-Ontology.Reasoning#reason-lens-relational)

### behaviour through behavioural

Details

[behaviour](24-Ontology.Reasoning#reason-dimension-behaviour) through [behavioural](24-Ontology.Reasoning#reason-lens-behavioural)

### behaviour through functional

Details

[behaviour](24-Ontology.Reasoning#reason-dimension-behaviour) through [functional](24-Ontology.Reasoning#reason-lens-functional)

### behaviour through semantic

Details

[behaviour](24-Ontology.Reasoning#reason-dimension-behaviour) through [semantic](24-Ontology.Reasoning#reason-lens-semantic)

### behaviour through causal

Details

[behaviour](24-Ontology.Reasoning#reason-dimension-behaviour) through [causal](24-Ontology.Reasoning#reason-lens-causal)

### behaviour through predictive

Details

[behaviour](24-Ontology.Reasoning#reason-dimension-behaviour) through [predictive](24-Ontology.Reasoning#reason-lens-predictive)

### behaviour through anomaly

Details

[behaviour](24-Ontology.Reasoning#reason-dimension-behaviour) through [anomaly](24-Ontology.Reasoning#reason-lens-anomaly)

### behaviour through evolutionary

Details

[behaviour](24-Ontology.Reasoning#reason-dimension-behaviour) through [evolutionary](24-Ontology.Reasoning#reason-lens-evolutionary)

### behaviour through fractal

Details

[behaviour](24-Ontology.Reasoning#reason-dimension-behaviour) through [fractal](24-Ontology.Reasoning#reason-lens-fractal)

### behaviour through transformational

Details

[behaviour](24-Ontology.Reasoning#reason-dimension-behaviour) through [transformational](24-Ontology.Reasoning#reason-lens-transformational)

### behaviour through invariant

Details

[behaviour](24-Ontology.Reasoning#reason-dimension-behaviour) through [invariant](24-Ontology.Reasoning#reason-lens-invariant)

### behaviour through optimisation

Details

[behaviour](24-Ontology.Reasoning#reason-dimension-behaviour) through [optimisation](24-Ontology.Reasoning#reason-lens-optimisation)

### behaviour through complexity

Details

[behaviour](24-Ontology.Reasoning#reason-dimension-behaviour) through [complexity](24-Ontology.Reasoning#reason-lens-complexity)

### function through structural

Details

[function](24-Ontology.Reasoning#reason-dimension-function) through [structural](24-Ontology.Reasoning#reason-lens-structural)

### function through temporal

Details

[function](24-Ontology.Reasoning#reason-dimension-function) through [temporal](24-Ontology.Reasoning#reason-lens-temporal)

### function through spatial

Details

[function](24-Ontology.Reasoning#reason-dimension-function) through [spatial](24-Ontology.Reasoning#reason-lens-spatial)

### function through statistical

Details

[function](24-Ontology.Reasoning#reason-dimension-function) through [statistical](24-Ontology.Reasoning#reason-lens-statistical)

### function through frequency

Details

[function](24-Ontology.Reasoning#reason-dimension-function) through [frequency](24-Ontology.Reasoning#reason-lens-frequency)

### function through sequential

Details

[function](24-Ontology.Reasoning#reason-dimension-function) through [sequential](24-Ontology.Reasoning#reason-lens-sequential)

### function through relational

Details

[function](24-Ontology.Reasoning#reason-dimension-function) through [relational](24-Ontology.Reasoning#reason-lens-relational)

### function through functional

Details

[function](24-Ontology.Reasoning#reason-dimension-function) through [functional](24-Ontology.Reasoning#reason-lens-functional)

### function through semantic

Details

[function](24-Ontology.Reasoning#reason-dimension-function) through [semantic](24-Ontology.Reasoning#reason-lens-semantic)

### function through causal

Details

[function](24-Ontology.Reasoning#reason-dimension-function) through [causal](24-Ontology.Reasoning#reason-lens-causal)

### function through predictive

Details

[function](24-Ontology.Reasoning#reason-dimension-function) through [predictive](24-Ontology.Reasoning#reason-lens-predictive)

### function through anomaly

Details

[function](24-Ontology.Reasoning#reason-dimension-function) through [anomaly](24-Ontology.Reasoning#reason-lens-anomaly)

### function through evolutionary

Details

[function](24-Ontology.Reasoning#reason-dimension-function) through [evolutionary](24-Ontology.Reasoning#reason-lens-evolutionary)

### function through fractal

Details

[function](24-Ontology.Reasoning#reason-dimension-function) through [fractal](24-Ontology.Reasoning#reason-lens-fractal)

### function through transformational

Details

[function](24-Ontology.Reasoning#reason-dimension-function) through [transformational](24-Ontology.Reasoning#reason-lens-transformational)

### function through invariant

Details

[function](24-Ontology.Reasoning#reason-dimension-function) through [invariant](24-Ontology.Reasoning#reason-lens-invariant)

### function through optimisation

Details

[function](24-Ontology.Reasoning#reason-dimension-function) through [optimisation](24-Ontology.Reasoning#reason-lens-optimisation)

### function through complexity

Details

[function](24-Ontology.Reasoning#reason-dimension-function) through [complexity](24-Ontology.Reasoning#reason-lens-complexity)

### cause through structural

Details

[cause](24-Ontology.Reasoning#reason-dimension-cause) through [structural](24-Ontology.Reasoning#reason-lens-structural)

### cause through temporal

Details

[cause](24-Ontology.Reasoning#reason-dimension-cause) through [temporal](24-Ontology.Reasoning#reason-lens-temporal)

### cause through spatial

Details

[cause](24-Ontology.Reasoning#reason-dimension-cause) through [spatial](24-Ontology.Reasoning#reason-lens-spatial)

### cause through statistical

Details

[cause](24-Ontology.Reasoning#reason-dimension-cause) through [statistical](24-Ontology.Reasoning#reason-lens-statistical)

### cause through frequency

Details

[cause](24-Ontology.Reasoning#reason-dimension-cause) through [frequency](24-Ontology.Reasoning#reason-lens-frequency)

### cause through sequential

Details

[cause](24-Ontology.Reasoning#reason-dimension-cause) through [sequential](24-Ontology.Reasoning#reason-lens-sequential)

### cause through relational

Details

[cause](24-Ontology.Reasoning#reason-dimension-cause) through [relational](24-Ontology.Reasoning#reason-lens-relational)

### cause through behavioural

Details

[cause](24-Ontology.Reasoning#reason-dimension-cause) through [behavioural](24-Ontology.Reasoning#reason-lens-behavioural)

### cause through functional

Details

[cause](24-Ontology.Reasoning#reason-dimension-cause) through [functional](24-Ontology.Reasoning#reason-lens-functional)

### cause through semantic

Details

[cause](24-Ontology.Reasoning#reason-dimension-cause) through [semantic](24-Ontology.Reasoning#reason-lens-semantic)

### cause through predictive

Details

[cause](24-Ontology.Reasoning#reason-dimension-cause) through [predictive](24-Ontology.Reasoning#reason-lens-predictive)

### cause through anomaly

Details

[cause](24-Ontology.Reasoning#reason-dimension-cause) through [anomaly](24-Ontology.Reasoning#reason-lens-anomaly)

### cause through evolutionary

Details

[cause](24-Ontology.Reasoning#reason-dimension-cause) through [evolutionary](24-Ontology.Reasoning#reason-lens-evolutionary)

### cause through fractal

Details

[cause](24-Ontology.Reasoning#reason-dimension-cause) through [fractal](24-Ontology.Reasoning#reason-lens-fractal)

### cause through transformational

Details

[cause](24-Ontology.Reasoning#reason-dimension-cause) through [transformational](24-Ontology.Reasoning#reason-lens-transformational)

### cause through invariant

Details

[cause](24-Ontology.Reasoning#reason-dimension-cause) through [invariant](24-Ontology.Reasoning#reason-lens-invariant)

### cause through optimisation

Details

[cause](24-Ontology.Reasoning#reason-dimension-cause) through [optimisation](24-Ontology.Reasoning#reason-lens-optimisation)

### cause through complexity

Details

[cause](24-Ontology.Reasoning#reason-dimension-cause) through [complexity](24-Ontology.Reasoning#reason-lens-complexity)

### meaning through structural

Details

[meaning](24-Ontology.Reasoning#reason-dimension-meaning) through [structural](24-Ontology.Reasoning#reason-lens-structural)

### meaning through temporal

Details

[meaning](24-Ontology.Reasoning#reason-dimension-meaning) through [temporal](24-Ontology.Reasoning#reason-lens-temporal)

### meaning through spatial

Details

[meaning](24-Ontology.Reasoning#reason-dimension-meaning) through [spatial](24-Ontology.Reasoning#reason-lens-spatial)

### meaning through statistical

Details

[meaning](24-Ontology.Reasoning#reason-dimension-meaning) through [statistical](24-Ontology.Reasoning#reason-lens-statistical)

### meaning through sequential

Details

[meaning](24-Ontology.Reasoning#reason-dimension-meaning) through [sequential](24-Ontology.Reasoning#reason-lens-sequential)

### meaning through relational

Details

[meaning](24-Ontology.Reasoning#reason-dimension-meaning) through [relational](24-Ontology.Reasoning#reason-lens-relational)

### meaning through behavioural

Details

[meaning](24-Ontology.Reasoning#reason-dimension-meaning) through [behavioural](24-Ontology.Reasoning#reason-lens-behavioural)

### meaning through functional

Details

[meaning](24-Ontology.Reasoning#reason-dimension-meaning) through [functional](24-Ontology.Reasoning#reason-lens-functional)

### meaning through causal

Details

[meaning](24-Ontology.Reasoning#reason-dimension-meaning) through [causal](24-Ontology.Reasoning#reason-lens-causal)

### meaning through predictive

Details

[meaning](24-Ontology.Reasoning#reason-dimension-meaning) through [predictive](24-Ontology.Reasoning#reason-lens-predictive)

### meaning through anomaly

Details

[meaning](24-Ontology.Reasoning#reason-dimension-meaning) through [anomaly](24-Ontology.Reasoning#reason-lens-anomaly)

### meaning through evolutionary

Details

[meaning](24-Ontology.Reasoning#reason-dimension-meaning) through [evolutionary](24-Ontology.Reasoning#reason-lens-evolutionary)

### meaning through fractal

Details

[meaning](24-Ontology.Reasoning#reason-dimension-meaning) through [fractal](24-Ontology.Reasoning#reason-lens-fractal)

### meaning through transformational

Details

[meaning](24-Ontology.Reasoning#reason-dimension-meaning) through [transformational](24-Ontology.Reasoning#reason-lens-transformational)

### meaning through invariant

Details

[meaning](24-Ontology.Reasoning#reason-dimension-meaning) through [invariant](24-Ontology.Reasoning#reason-lens-invariant)

### meaning through optimisation

Details

[meaning](24-Ontology.Reasoning#reason-dimension-meaning) through [optimisation](24-Ontology.Reasoning#reason-lens-optimisation)

### meaning through complexity

Details

[meaning](24-Ontology.Reasoning#reason-dimension-meaning) through [complexity](24-Ontology.Reasoning#reason-lens-complexity)

### scale through structural

Details

[scale](24-Ontology.Reasoning#reason-dimension-scale) through [structural](24-Ontology.Reasoning#reason-lens-structural)

### scale through temporal

Details

[scale](24-Ontology.Reasoning#reason-dimension-scale) through [temporal](24-Ontology.Reasoning#reason-lens-temporal)

### scale through spatial

Details

[scale](24-Ontology.Reasoning#reason-dimension-scale) through [spatial](24-Ontology.Reasoning#reason-lens-spatial)

### scale through frequency

Details

[scale](24-Ontology.Reasoning#reason-dimension-scale) through [frequency](24-Ontology.Reasoning#reason-lens-frequency)

### scale through sequential

Details

[scale](24-Ontology.Reasoning#reason-dimension-scale) through [sequential](24-Ontology.Reasoning#reason-lens-sequential)

### scale through relational

Details

[scale](24-Ontology.Reasoning#reason-dimension-scale) through [relational](24-Ontology.Reasoning#reason-lens-relational)

### scale through behavioural

Details

[scale](24-Ontology.Reasoning#reason-dimension-scale) through [behavioural](24-Ontology.Reasoning#reason-lens-behavioural)

### scale through functional

Details

[scale](24-Ontology.Reasoning#reason-dimension-scale) through [functional](24-Ontology.Reasoning#reason-lens-functional)

### scale through semantic

Details

[scale](24-Ontology.Reasoning#reason-dimension-scale) through [semantic](24-Ontology.Reasoning#reason-lens-semantic)

### scale through causal

Details

[scale](24-Ontology.Reasoning#reason-dimension-scale) through [causal](24-Ontology.Reasoning#reason-lens-causal)

### scale through predictive

Details

[scale](24-Ontology.Reasoning#reason-dimension-scale) through [predictive](24-Ontology.Reasoning#reason-lens-predictive)

### scale through evolutionary

Details

[scale](24-Ontology.Reasoning#reason-dimension-scale) through [evolutionary](24-Ontology.Reasoning#reason-lens-evolutionary)

### scale through fractal

Details

[scale](24-Ontology.Reasoning#reason-dimension-scale) through [fractal](24-Ontology.Reasoning#reason-lens-fractal)

### scale through transformational

Details

[scale](24-Ontology.Reasoning#reason-dimension-scale) through [transformational](24-Ontology.Reasoning#reason-lens-transformational)

### scale through invariant

Details

[scale](24-Ontology.Reasoning#reason-dimension-scale) through [invariant](24-Ontology.Reasoning#reason-lens-invariant)

### scale through optimisation

Details

[scale](24-Ontology.Reasoning#reason-dimension-scale) through [optimisation](24-Ontology.Reasoning#reason-lens-optimisation)

### scale through complexity

Details

[scale](24-Ontology.Reasoning#reason-dimension-scale) through [complexity](24-Ontology.Reasoning#reason-lens-complexity)

### probability through structural

Details

[probability](24-Ontology.Reasoning#reason-dimension-probability) through [structural](24-Ontology.Reasoning#reason-lens-structural)

### probability through spatial

Details

[probability](24-Ontology.Reasoning#reason-dimension-probability) through [spatial](24-Ontology.Reasoning#reason-lens-spatial)

### probability through statistical

Details

[probability](24-Ontology.Reasoning#reason-dimension-probability) through [statistical](24-Ontology.Reasoning#reason-lens-statistical)

### probability through frequency

Details

[probability](24-Ontology.Reasoning#reason-dimension-probability) through [frequency](24-Ontology.Reasoning#reason-lens-frequency)

### probability through sequential

Details

[probability](24-Ontology.Reasoning#reason-dimension-probability) through [sequential](24-Ontology.Reasoning#reason-lens-sequential)

### probability through relational

Details

[probability](24-Ontology.Reasoning#reason-dimension-probability) through [relational](24-Ontology.Reasoning#reason-lens-relational)

### probability through behavioural

Details

[probability](24-Ontology.Reasoning#reason-dimension-probability) through [behavioural](24-Ontology.Reasoning#reason-lens-behavioural)

### probability through functional

Details

[probability](24-Ontology.Reasoning#reason-dimension-probability) through [functional](24-Ontology.Reasoning#reason-lens-functional)

### probability through semantic

Details

[probability](24-Ontology.Reasoning#reason-dimension-probability) through [semantic](24-Ontology.Reasoning#reason-lens-semantic)

### probability through causal

Details

[probability](24-Ontology.Reasoning#reason-dimension-probability) through [causal](24-Ontology.Reasoning#reason-lens-causal)

### probability through predictive

Details

[probability](24-Ontology.Reasoning#reason-dimension-probability) through [predictive](24-Ontology.Reasoning#reason-lens-predictive)

### probability through evolutionary

Details

[probability](24-Ontology.Reasoning#reason-dimension-probability) through [evolutionary](24-Ontology.Reasoning#reason-lens-evolutionary)

### probability through fractal

Details

[probability](24-Ontology.Reasoning#reason-dimension-probability) through [fractal](24-Ontology.Reasoning#reason-lens-fractal)

### probability through transformational

Details

[probability](24-Ontology.Reasoning#reason-dimension-probability) through [transformational](24-Ontology.Reasoning#reason-lens-transformational)

### probability through invariant

Details

[probability](24-Ontology.Reasoning#reason-dimension-probability) through [invariant](24-Ontology.Reasoning#reason-lens-invariant)

### probability through optimisation

Details

[probability](24-Ontology.Reasoning#reason-dimension-probability) through [optimisation](24-Ontology.Reasoning#reason-lens-optimisation)

### probability through complexity

Details

[probability](24-Ontology.Reasoning#reason-dimension-probability) through [complexity](24-Ontology.Reasoning#reason-lens-complexity)

### novelty through structural

Details

[novelty](24-Ontology.Reasoning#reason-dimension-novelty) through [structural](24-Ontology.Reasoning#reason-lens-structural)

### novelty through temporal

Details

[novelty](24-Ontology.Reasoning#reason-dimension-novelty) through [temporal](24-Ontology.Reasoning#reason-lens-temporal)

### novelty through spatial

Details

[novelty](24-Ontology.Reasoning#reason-dimension-novelty) through [spatial](24-Ontology.Reasoning#reason-lens-spatial)

### novelty through statistical

Details

[novelty](24-Ontology.Reasoning#reason-dimension-novelty) through [statistical](24-Ontology.Reasoning#reason-lens-statistical)

### novelty through frequency

Details

[novelty](24-Ontology.Reasoning#reason-dimension-novelty) through [frequency](24-Ontology.Reasoning#reason-lens-frequency)

### novelty through sequential

Details

[novelty](24-Ontology.Reasoning#reason-dimension-novelty) through [sequential](24-Ontology.Reasoning#reason-lens-sequential)

### novelty through relational

Details

[novelty](24-Ontology.Reasoning#reason-dimension-novelty) through [relational](24-Ontology.Reasoning#reason-lens-relational)

### novelty through behavioural

Details

[novelty](24-Ontology.Reasoning#reason-dimension-novelty) through [behavioural](24-Ontology.Reasoning#reason-lens-behavioural)

### novelty through functional

Details

[novelty](24-Ontology.Reasoning#reason-dimension-novelty) through [functional](24-Ontology.Reasoning#reason-lens-functional)

### novelty through semantic

Details

[novelty](24-Ontology.Reasoning#reason-dimension-novelty) through [semantic](24-Ontology.Reasoning#reason-lens-semantic)

### novelty through causal

Details

[novelty](24-Ontology.Reasoning#reason-dimension-novelty) through [causal](24-Ontology.Reasoning#reason-lens-causal)

### novelty through predictive

Details

[novelty](24-Ontology.Reasoning#reason-dimension-novelty) through [predictive](24-Ontology.Reasoning#reason-lens-predictive)

### novelty through evolutionary

Details

[novelty](24-Ontology.Reasoning#reason-dimension-novelty) through [evolutionary](24-Ontology.Reasoning#reason-lens-evolutionary)

### novelty through fractal

Details

[novelty](24-Ontology.Reasoning#reason-dimension-novelty) through [fractal](24-Ontology.Reasoning#reason-lens-fractal)

### novelty through transformational

Details

[novelty](24-Ontology.Reasoning#reason-dimension-novelty) through [transformational](24-Ontology.Reasoning#reason-lens-transformational)

### novelty through invariant

Details

[novelty](24-Ontology.Reasoning#reason-dimension-novelty) through [invariant](24-Ontology.Reasoning#reason-lens-invariant)

### novelty through optimisation

Details

[novelty](24-Ontology.Reasoning#reason-dimension-novelty) through [optimisation](24-Ontology.Reasoning#reason-lens-optimisation)

### novelty through complexity

Details

[novelty](24-Ontology.Reasoning#reason-dimension-novelty) through [complexity](24-Ontology.Reasoning#reason-lens-complexity)

## The maps

The reasoning face carries these maps beside its records, namely the foundation sequence with the math types on each of its layers, the invariant groups, and the operations a pattern admits.

### Foundation sequence

Details

logic-set-theory-axioms → [structure](24-Ontology.Reasoning#reason-substrate-node-structure) → [change](24-Ontology.Reasoning#reason-dimension-change) → relationships → possibility → application

### structure

Details

[algebra](24-Ontology.Reasoning#reason-math-type-algebra), [geometry](24-Ontology.Reasoning#reason-math-domain-geometry)

### change

Details

[analysis](24-Ontology.Reasoning#reason-math-type-analysis), [dynamics](24-Ontology.Reasoning#reason-universal-axis-dynamics)

### relationships

Details

[category-theory](24-Ontology.Reasoning#reason-math-domain-category-theory), [information-theory](24-Ontology.Reasoning#reason-math-type-information-theory)

### possibility

Details

[probability](24-Ontology.Reasoning#reason-math-type-probability), [computation](24-Ontology.Reasoning#reason-math-type-computation), [complexity](24-Ontology.Reasoning#reason-lens-complexity)

### generative

Details

objects, relations, transformations, constraints, [emergence](24-Ontology.Reasoning#reason-substrate-node-emergence)

### systemic

Details

entity, [relation](24-Ontology.Reasoning#reason-substrate-node-relation), [state](24-Ontology.Reasoning#reason-dimension-state), [transformation](24-Ontology.Reasoning#reason-substrate-node-transformation), [constraint](24-Ontology.Reasoning#reason-substrate-node-constraint), [information](24-Ontology.Reasoning#reason-substrate-node-information), feedback, [emergence](24-Ontology.Reasoning#reason-substrate-node-emergence)

### Members

Details

detection, [classification](24-Ontology.Reasoning#reason-mode-classification), [explanation](24-Ontology.Reasoning#reason-mode-explanation), [prediction](24-Ontology.Reasoning#reason-mode-prediction), generation

## The groundings

Every grounding edge the reasoning face declares is listed with the record it leaves from and the record or grammar it lands on, or with the label it carries where it names a rule rather than a record.

### ver-evidence

Details

[ver-evidence](24-Ontology.Reasoning#reason-node-ver-evidence) → Carries: claims-are-lies

### constrain

Details

[constrain](24-Ontology.Reasoning#stage-constrain) → Lands on: [Governed Autonomous Plan Loop](23-Ontology.Algorithms#algo-governed-autonomous-plan-loop)

### derivation-loop

Details

[derivation-loop](24-Ontology.Reasoning#reason-loop-derivation-loop) → Lands on: [Checklist Creation Kernel](23-Ontology.Algorithms#algo-checklist-creation-kernel)

### derivation-loop

Details

[derivation-loop](24-Ontology.Reasoning#reason-loop-derivation-loop) → Lands on: pag:template:checklist

---

[Algorithms](23-Ontology.Algorithms) · [Schema](25-Ontology.Schema)

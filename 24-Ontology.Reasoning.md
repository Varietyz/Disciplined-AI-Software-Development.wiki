# Reasoning — Ontology — Bane's Lab

> Every algorithm grammar is an instance of the derivation loop, which has ten stages, each on one reasoning axis, joined by transitions that sequence, gate or…

Canonical: https://banes-lab.com/ontology/reasoning

# The Ontology

The ontology is a queryable canon of software architecture. It holds every principle with its relations and its repair, every term with its definition, every algorithm with its contract, the reasoning that derives them, the layers they live in and how every tension between them is resolved, and every reference from one record to another is a link.

# Reasoning

594 of 594 shown

## Sections

- [The derivation loop](#reasoning-loop-derivation-loop)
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
- [Failure shapes](#the-failure-shapes)
- [The uncovered cells](#the-uncovered-cells)
- [The maps](#the-maps)
- [The groundings](#the-groundings)

## The derivation loop

Every algorithm grammar is an instance of the derivation loop, which has ten stages, each on one reasoning axis, joined by transitions that sequence, gate or refute back. Each stage is listed with the contracts that run at it and the records it grounds, and the traversal is taught in [the loop](09-Methodology.Start#the-loop) on the methodology page.

How it is checked

**Checked by**

the reasoning-native check, which requires every process grammar's kernel to map the loop's stages and every staged record to name a real stage and that stage's axis

**Population**

Every process grammar, its kernel and its staged records

**Freshness**

A verdict stands until the loop, a grammar or a staged record changes

**Refusal**

The gate fails on an unknown stage, a stage whose axis does not match, or a kernel that omits the verify stage

**Observation**

None, because the loop is a procedure the grammars instantiate, and nothing observes it while a run executes

**Evidence**

Watched to fire and to accept: a suite plants an unknown stage, a mismatched axis and a kernel that omits the verify stage, and passes a fully typed staged record

**Authoritative side**

The loop's stage list, which every kernel and staged record cites

**Depends on**

Not answered

**Shape it refuses**

Not answered

Relations diagram

The derivation loop with its gates.

```mermaid
flowchart TB
n_orient["orient · ontology"]
n_intent["intent · teleology"]
n_see["see · analysis"]
n_derive["derive · reasoning"]
n_project["project · reasoning"]
n_act["act · formalization"]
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

- Axis: [ontology](24-Ontology.Reasoning#reasoning-axis-ontology)

Details

Contracts
[Evidence-Before-Generation](23-Ontology.Algorithms#algorithms-evidence-before-generation), [Semantic Operation Boundary](23-Ontology.Algorithms#algorithms-semantic-operation-boundary), [Capability Profile](23-Ontology.Algorithms#algorithms-capability-profile), [Domain Cache Validation](23-Ontology.Algorithms#algorithms-domain-cache-validation), [Scope Extraction](23-Ontology.Algorithms#algorithms-scope-extraction), [Domain Knowledge Base](23-Ontology.Algorithms#algorithms-domain-knowledge-base), [DSL Compliance Loading](23-Ontology.Algorithms#algorithms-dsl-compliance-loading), [Workspace Configuration Discovery](23-Ontology.Algorithms#algorithms-workspace-configuration-discovery), [Runtime-Neutral Automation Boundary](23-Ontology.Algorithms#algorithms-runtime-neutral-automation-boundary), [Capability Degradation](23-Ontology.Algorithms#algorithms-capability-degradation), [Automation Opportunity Detection](23-Ontology.Algorithms#algorithms-automation-opportunity-detection), [Runtime-Agnostic Adapter Boundary](23-Ontology.Algorithms#algorithms-runtime-agnostic-adapter-boundary), [Capability Disclosure](23-Ontology.Algorithms#algorithms-capability-disclosure), [Iterative Variation Discovery](23-Ontology.Algorithms#algorithms-iterative-variation-discovery), [Detection Registry](23-Ontology.Algorithms#algorithms-detection-registry), [Orientation Stage](23-Ontology.Algorithms#algorithms-orientation-stage), [Authoritative Source Loading](23-Ontology.Algorithms#algorithms-authoritative-source-loading), [Trust Anchor](23-Ontology.Algorithms#algorithms-trust-anchor), [Intent & Directionality Normalization](23-Ontology.Algorithms#algorithms-intent-directionality-normalization), [Skeptical Context Acquisition](23-Ontology.Algorithms#algorithms-skeptical-context-acquisition), [Dynamic Discovery Pattern Generation](23-Ontology.Algorithms#algorithms-dynamic-discovery-pattern-generation), [Context Initialization](23-Ontology.Algorithms#algorithms-context-initialization), [Trust Anchor Declaration](23-Ontology.Algorithms#algorithms-trust-anchor-declaration), [Coverage Workspace](23-Ontology.Algorithms#algorithms-coverage-workspace), [PAG Document Declaration](23-Ontology.Algorithms#algorithms-pag-document-declaration), [Analysis Workspace](23-Ontology.Algorithms#algorithms-analysis-workspace), [Registry Baseline](23-Ontology.Algorithms#algorithms-registry-baseline), [Profile Compose](23-Ontology.Algorithms#algorithms-profile-compose), [Seed Composition](23-Ontology.Algorithms#algorithms-seed-composition), [Taxonomy Jurisdiction](23-Ontology.Algorithms#algorithms-taxonomy-jurisdiction)

How it is checked

Checked by
the reasoning-native check, which requires every process grammar's kernel to map the loop's stages and every staged record to name a real stage and that stage's axis

Population
Every process grammar, its kernel and its staged records

Freshness
A verdict stands until the loop, a grammar or a staged record changes

Refusal
The gate fails on an unknown stage, a stage whose axis does not match, or a kernel that omits the verify stage

Observation
None, because the loop is a procedure the grammars instantiate, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants an unknown stage, a mismatched axis and a kernel that omits the verify stage, and passes a fully typed staged record

Authoritative side
The loop's stage list, which every kernel and staged record cites

Depends on
Not answered

Shape it refuses
Not answered

### intent

- Axis: [teleology](24-Ontology.Reasoning#reasoning-axis-teleology)

Details

Contracts
[Adaptive Phase Boundary](23-Ontology.Algorithms#algorithms-adaptive-phase-boundary), [Static-to-Dynamic Readiness](23-Ontology.Algorithms#algorithms-static-to-dynamic-readiness), [Automation Priority Ordering](23-Ontology.Algorithms#algorithms-automation-priority-ordering), [Canonical Variation Selection](23-Ontology.Algorithms#algorithms-canonical-variation-selection), [Developer Decision Gate](23-Ontology.Algorithms#algorithms-developer-decision-gate), [Teleological Intent Gate](23-Ontology.Algorithms#algorithms-teleological-intent-gate), [Severity-Ordered Remediation](23-Ontology.Algorithms#algorithms-severity-ordered-remediation), [Coverage Risk Prioritization](23-Ontology.Algorithms#algorithms-coverage-risk-prioritization), [Anti-Pattern Priority Matrix](23-Ontology.Algorithms#algorithms-anti-pattern-priority-matrix), [Reshape Risk Priority](23-Ontology.Algorithms#algorithms-reshape-risk-priority)

How it is checked

Checked by
the reasoning-native check, which requires every process grammar's kernel to map the loop's stages and every staged record to name a real stage and that stage's axis

Population
Every process grammar, its kernel and its staged records

Freshness
A verdict stands until the loop, a grammar or a staged record changes

Refusal
The gate fails on an unknown stage, a stage whose axis does not match, or a kernel that omits the verify stage

Observation
None, because the loop is a procedure the grammars instantiate, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants an unknown stage, a mismatched axis and a kernel that omits the verify stage, and passes a fully typed staged record

Authoritative side
The loop's stage list, which every kernel and staged record cites

Depends on
Not answered

Shape it refuses
Not answered

### see

- Axis: [analysis](24-Ontology.Reasoning#reasoning-axis-analysis)

Details

Contracts
[Non-Destructive Domain Investigation](23-Ontology.Algorithms#algorithms-non-destructive-domain-investigation), [Risk Complexity Reversibility](23-Ontology.Algorithms#algorithms-risk-complexity-reversibility), [Existing Pattern Extraction](23-Ontology.Algorithms#algorithms-existing-pattern-extraction), [Knowledge Documentation Relevance](23-Ontology.Algorithms#algorithms-knowledge-documentation-relevance), [Breaking Point Calculation](23-Ontology.Algorithms#algorithms-breaking-point-calculation), [Convention Strength Analysis](23-Ontology.Algorithms#algorithms-convention-strength-analysis), [Scalability Projection](23-Ontology.Algorithms#algorithms-scalability-projection), [Research Guidance](23-Ontology.Algorithms#algorithms-research-guidance), [Tool Calibration](23-Ontology.Algorithms#algorithms-tool-calibration), [Lifetime Resolution](23-Ontology.Algorithms#algorithms-lifetime-resolution), [Surface Grid Walk](23-Ontology.Algorithms#algorithms-surface-grid-walk), [PAG Keyword Ontology](23-Ontology.Algorithms#algorithms-pag-keyword-ontology), [Compliance Gap](23-Ontology.Algorithms#algorithms-compliance-gap), [Semantic Domain Partitioning](23-Ontology.Algorithms#algorithms-semantic-domain-partitioning), [Behavioral Signature Extraction](23-Ontology.Algorithms#algorithms-behavioral-signature-extraction), [Cross-Class Pattern Detection](23-Ontology.Algorithms#algorithms-cross-class-pattern-detection), [Behavioral Inconsistency](23-Ontology.Algorithms#algorithms-behavioral-inconsistency), [Sequential Chain Duplication](23-Ontology.Algorithms#algorithms-sequential-chain-duplication), [Temporal Coupling Detection](23-Ontology.Algorithms#algorithms-temporal-coupling-detection), [Relational Graph Duplication](23-Ontology.Algorithms#algorithms-relational-graph-duplication), [Causal Wiring Duplication](23-Ontology.Algorithms#algorithms-causal-wiring-duplication), [Anomaly Outlier Detection](23-Ontology.Algorithms#algorithms-anomaly-outlier-detection), [Conceptual Duplication Detection](23-Ontology.Algorithms#algorithms-conceptual-duplication-detection), [Fractal Scale Duplication](23-Ontology.Algorithms#algorithms-fractal-scale-duplication), [Path Role Walk](23-Ontology.Algorithms#algorithms-path-role-walk)

How it is checked

Checked by
the reasoning-native check, which requires every process grammar's kernel to map the loop's stages and every staged record to name a real stage and that stage's axis

Population
Every process grammar, its kernel and its staged records

Freshness
A verdict stands until the loop, a grammar or a staged record changes

Refusal
The gate fails on an unknown stage, a stage whose axis does not match, or a kernel that omits the verify stage

Observation
None, because the loop is a procedure the grammars instantiate, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants an unknown stage, a mismatched axis and a kernel that omits the verify stage, and passes a fully typed staged record

Authoritative side
The loop's stage list, which every kernel and staged record cites

Depends on
Not answered

Shape it refuses
Not answered

### derive

- Axis: [reasoning](24-Ontology.Reasoning#reasoning-axis-reasoning)

Details

Contracts
[Principle Extraction](23-Ontology.Algorithms#algorithms-principle-extraction), [Hybrid Workflow Orchestration](23-Ontology.Algorithms#algorithms-hybrid-workflow-orchestration), [Context Forking Configuration](23-Ontology.Algorithms#algorithms-context-forking-configuration), [Verb-Based Execution Classification](23-Ontology.Algorithms#algorithms-verb-based-execution-classification), [Workflow Type Document Selection](23-Ontology.Algorithms#algorithms-workflow-type-document-selection), [Workflow Principles Mapping](23-Ontology.Algorithms#algorithms-workflow-principles-mapping), [Intentional Static Separation](23-Ontology.Algorithms#algorithms-intentional-static-separation), [Extension Interface Discovery](23-Ontology.Algorithms#algorithms-extension-interface-discovery), [Pattern Classification](23-Ontology.Algorithms#algorithms-pattern-classification), [Refactor Intent Classification](23-Ontology.Algorithms#algorithms-refactor-intent-classification), [Architecture Compliance Targeting](23-Ontology.Algorithms#algorithms-architecture-compliance-targeting), [Existing Solution Conflict](23-Ontology.Algorithms#algorithms-existing-solution-conflict), [Planning Stage](23-Ontology.Algorithms#algorithms-planning-stage), [Principle Activation](23-Ontology.Algorithms#algorithms-principle-activation), [Protocol Semantic Selection](23-Ontology.Algorithms#algorithms-protocol-semantic-selection), [Violation Classification](23-Ontology.Algorithms#algorithms-violation-classification), [Invocation Join](23-Ontology.Algorithms#algorithms-invocation-join), [Duplicate Disposition Walk](23-Ontology.Algorithms#algorithms-duplicate-disposition-walk), [Uncovered Gap Derivation](23-Ontology.Algorithms#algorithms-uncovered-gap-derivation), [PAG Ambiguity Reduction](23-Ontology.Algorithms#algorithms-pag-ambiguity-reduction), [Anti-Pattern Classification](23-Ontology.Algorithms#algorithms-anti-pattern-classification), [Abstraction Boundary Principle](23-Ontology.Algorithms#algorithms-abstraction-boundary-principle), [Base-Class Candidate Selection](23-Ontology.Algorithms#algorithms-base-class-candidate-selection), [Canonical Config Resolution](23-Ontology.Algorithms#algorithms-canonical-config-resolution), [Concern Classification](23-Ontology.Algorithms#algorithms-concern-classification), [Container Ladder](23-Ontology.Algorithms#algorithms-container-ladder), [Export Triage Ladder](23-Ontology.Algorithms#algorithms-export-triage-ladder)

How it is checked

Checked by
the reasoning-native check, which requires every process grammar's kernel to map the loop's stages and every staged record to name a real stage and that stage's axis

Population
Every process grammar, its kernel and its staged records

Freshness
A verdict stands until the loop, a grammar or a staged record changes

Refusal
The gate fails on an unknown stage, a stage whose axis does not match, or a kernel that omits the verify stage

Observation
None, because the loop is a procedure the grammars instantiate, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants an unknown stage, a mismatched axis and a kernel that omits the verify stage, and passes a fully typed staged record

Authoritative side
The loop's stage list, which every kernel and staged record cites

Depends on
Not answered

Shape it refuses
Not answered

### project

- Axis: [reasoning](24-Ontology.Reasoning#reasoning-axis-reasoning)

Details

Contracts
[Phase Validation Requirement](23-Ontology.Algorithms#algorithms-phase-validation-requirement), [Validation Strategy Composition](23-Ontology.Algorithms#algorithms-validation-strategy-composition), [Agent Sequence Definition](23-Ontology.Algorithms#algorithms-agent-sequence-definition), [Four-Dimensional Agent Graph](23-Ontology.Algorithms#algorithms-four-dimensional-agent-graph), [Performance-Aware Discovery Design](23-Ontology.Algorithms#algorithms-performance-aware-discovery-design), [Dynamic Extension Architecture](23-Ontology.Algorithms#algorithms-dynamic-extension-architecture), [Migration Action Mapping](23-Ontology.Algorithms#algorithms-migration-action-mapping), [Atomic Refactor Phase](23-Ontology.Algorithms#algorithms-atomic-refactor-phase), [Phase Decomposition](23-Ontology.Algorithms#algorithms-phase-decomposition), [Four-Dimensional Phase Graph](23-Ontology.Algorithms#algorithms-four-dimensional-phase-graph), [Dependency Linearization](23-Ontology.Algorithms#algorithms-dependency-linearization), [Severity Assignment](23-Ontology.Algorithms#algorithms-severity-assignment), [Loop Class Labeling](23-Ontology.Algorithms#algorithms-loop-class-labeling), [Technique and Invariant Selection](23-Ontology.Algorithms#algorithms-technique-invariant-selection), [PAG Node Decomposition](23-Ontology.Algorithms#algorithms-pag-node-decomposition), [PAG Structure Declaration](23-Ontology.Algorithms#algorithms-pag-coordination-construct), [Concrete-vs-Abstract Responsibility Split](23-Ontology.Algorithms#algorithms-concrete-vs-abstract-responsibility-split), [Template Method Lifecycle](23-Ontology.Algorithms#algorithms-template-method-lifecycle), [Migration Ordering](23-Ontology.Algorithms#algorithms-migration-ordering), [Stage Ordering](23-Ontology.Algorithms#algorithms-stage-ordering), [Name Projection](23-Ontology.Algorithms#algorithms-name-projection), [Dialect Resolution](23-Ontology.Algorithms#algorithms-dialect-resolution)

How it is checked

Checked by
the reasoning-native check, which requires every process grammar's kernel to map the loop's stages and every staged record to name a real stage and that stage's axis

Population
Every process grammar, its kernel and its staged records

Freshness
A verdict stands until the loop, a grammar or a staged record changes

Refusal
The gate fails on an unknown stage, a stage whose axis does not match, or a kernel that omits the verify stage

Observation
None, because the loop is a procedure the grammars instantiate, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants an unknown stage, a mismatched axis and a kernel that omits the verify stage, and passes a fully typed staged record

Authoritative side
The loop's stage list, which every kernel and staged record cites

Depends on
Not answered

Shape it refuses
Not answered

### act

- Axis: [formalization](24-Ontology.Reasoning#reasoning-axis-formalization)

Details

Contracts
[Portable Contract Composition](23-Ontology.Algorithms#algorithms-portable-contract-composition), [Adapter Rendering](23-Ontology.Algorithms#algorithms-adapter-rendering), [File Modification Recovery](23-Ontology.Algorithms#algorithms-agent-workflow-file-modification-recovery), [Shared Document Workspace](23-Ontology.Algorithms#algorithms-shared-document-workspace), [Agent Document Responsibility](23-Ontology.Algorithms#algorithms-agent-document-responsibility), [Agent Activation Invocation](23-Ontology.Algorithms#algorithms-agent-activation-invocation), [Parallel Batch Execution](23-Ontology.Algorithms#algorithms-parallel-batch-execution), [Sequential Agent Execution](23-Ontology.Algorithms#algorithms-sequential-agent-execution), [Handoff Signal](23-Ontology.Algorithms#algorithms-handoff-signal), [Orchestrator Action](23-Ontology.Algorithms#algorithms-orchestrator-action), [Workflow Coordination Sequence](23-Ontology.Algorithms#algorithms-workflow-coordination-sequence), [Workflow Recovery Loop](23-Ontology.Algorithms#algorithms-workflow-recovery-loop), [Checklist Integration](23-Ontology.Algorithms#algorithms-checklist-integration), [Phase Documentation Template](23-Ontology.Algorithms#algorithms-phase-documentation-template), [Capability Invocation Protocol](23-Ontology.Algorithms#algorithms-capability-invocation-protocol), [Centralized Reference Resolver](23-Ontology.Algorithms#algorithms-centralized-reference-resolver), [Cache Invalidation Strategy](23-Ontology.Algorithms#algorithms-cache-invalidation-strategy), [Manual Fallback Preservation](23-Ontology.Algorithms#algorithms-manual-fallback-preservation), [Dynamic Failure Isolation](23-Ontology.Algorithms#algorithms-dynamic-failure-isolation), [Entry Point Migration](23-Ontology.Algorithms#algorithms-entry-point-migration), [Knowledge Capture](23-Ontology.Algorithms#algorithms-knowledge-capture), [Replacement Refactor](23-Ontology.Algorithms#algorithms-replacement-refactor), [Rollback-Centered Execution](23-Ontology.Algorithms#algorithms-rollback-centered-execution), [Compilation Stage](23-Ontology.Algorithms#algorithms-compilation-stage), [Codebase Pattern Enforcement](23-Ontology.Algorithms#algorithms-codebase-pattern-enforcement), [Verb Template Binding](23-Ontology.Algorithms#algorithms-verb-template-binding), [Task Atomization](23-Ontology.Algorithms#algorithms-task-atomization), [Ripple Chain Analysis](23-Ontology.Algorithms#algorithms-ripple-chain-analysis), [Validator Coverage](23-Ontology.Algorithms#algorithms-validator-coverage), [Structured Observability Context](23-Ontology.Algorithms#algorithms-structured-observability-context), [Cross-Cutting Surface Coverage](23-Ontology.Algorithms#algorithms-cross-cutting-surface-coverage), [Legacy Elimination](23-Ontology.Algorithms#algorithms-legacy-elimination), [Hierarchical Numbering](23-Ontology.Algorithms#algorithms-hierarchical-numbering), [File-Scoped Fix](23-Ontology.Algorithms#algorithms-file-scoped-fix), [File Limit Remediation](23-Ontology.Algorithms#algorithms-file-limit-remediation), [Import Boundary Remediation](23-Ontology.Algorithms#algorithms-import-boundary-remediation), [Naming Convention Remediation](23-Ontology.Algorithms#algorithms-naming-convention-remediation), [Base-Class Compliance Remediation](23-Ontology.Algorithms#algorithms-base-class-compliance-remediation), [CSS Token Remediation](23-Ontology.Algorithms#algorithms-css-token-remediation), [DOM Factory Remediation](23-Ontology.Algorithms#algorithms-dom-factory-remediation), [Console Usage Remediation](23-Ontology.Algorithms#algorithms-console-usage-remediation), [Lifecycle Symmetry Remediation](23-Ontology.Algorithms#algorithms-lifecycle-symmetry-remediation), [Stylelint Post-Fix](23-Ontology.Algorithms#algorithms-stylelint-post-fix), [File Modification Recovery](23-Ontology.Algorithms#algorithms-file-modification-recovery), [Defensive String Normalization](23-Ontology.Algorithms#algorithms-defensive-string-normalization), [Safe Arithmetic Contract](23-Ontology.Algorithms#algorithms-safe-arithmetic-contract), [Recursion Control](23-Ontology.Algorithms#algorithms-recursion-control), [Advanced Tool Escalation](23-Ontology.Algorithms#algorithms-advanced-tool-escalation), [Test Authoring](23-Ontology.Algorithms#algorithms-test-authoring), [PAG Explicit Control Flow](23-Ontology.Algorithms#algorithms-pag-explicit-control-flow), [PAG Semantic Operation](23-Ontology.Algorithms#algorithms-pag-tool-invocation), [Base Schematic Composition](23-Ontology.Algorithms#algorithms-base-schematic-composition), [Backup-Verified Migration](23-Ontology.Algorithms#algorithms-backup-verified-migration), [Registry Regeneration](23-Ontology.Algorithms#algorithms-registry-regeneration), [Anti-Reintroduction Gate](23-Ontology.Algorithms#algorithms-anti-reintroduction-gate), [Idempotent Merge](23-Ontology.Algorithms#algorithms-idempotent-merge), [Deterministic Merge Core](23-Ontology.Algorithms#algorithms-deterministic-merge-core), [Persistence Fork](23-Ontology.Algorithms#algorithms-persistence-fork), [Comment Normalization Remediation](23-Ontology.Algorithms#algorithms-comment-normalization-remediation), [Custom-Rule Derivation](23-Ontology.Algorithms#algorithms-custom-rule-derivation), [Composed Turn Contract](23-Ontology.Algorithms#algorithms-composed-turn-contract), [Container Reshape](23-Ontology.Algorithms#algorithms-container-reshape)

How it is checked

Checked by
the reasoning-native check, which requires every process grammar's kernel to map the loop's stages and every staged record to name a real stage and that stage's axis

Population
Every process grammar, its kernel and its staged records

Freshness
A verdict stands until the loop, a grammar or a staged record changes

Refusal
The gate fails on an unknown stage, a stage whose axis does not match, or a kernel that omits the verify stage

Observation
None, because the loop is a procedure the grammars instantiate, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants an unknown stage, a mismatched axis and a kernel that omits the verify stage, and passes a fully typed staged record

Authoritative side
The loop's stage list, which every kernel and staged record cites

Depends on
Not answered

Shape it refuses
Not answered

### constrain

- Axis: [teleology](24-Ontology.Reasoning#reasoning-axis-teleology)

Details

Contracts
[Creation History Collision](23-Ontology.Algorithms#algorithms-creation-history-collision), [Replacement Safety](23-Ontology.Algorithms#algorithms-replacement-safety), [Automation Operation Mode](23-Ontology.Algorithms#algorithms-automation-operation-mode), [Operation Mode Gating](23-Ontology.Algorithms#algorithms-operation-mode-gating), [Admissibility Constraint Gate](23-Ontology.Algorithms#algorithms-admissibility-constraint-stage), [Phase-Separated Execution](23-Ontology.Algorithms#algorithms-phase-separated-execution), [PAG Invariant Record](23-Ontology.Algorithms#algorithms-pag-constraint-boundary), [Boundary Reconciliation](23-Ontology.Algorithms#algorithms-boundary-reconciliation), [Vocabulary Admission Gate](23-Ontology.Algorithms#algorithms-vocabulary-admission-gate)

Grounds
[Governed Autonomous Plan Loop](23-Ontology.Algorithms#algorithms-governed-autonomous-plan-loop)

How it is checked

Checked by
the reasoning-native check, which requires every process grammar's kernel to map the loop's stages and every staged record to name a real stage and that stage's axis

Population
Every process grammar, its kernel and its staged records

Freshness
A verdict stands until the loop, a grammar or a staged record changes

Refusal
The gate fails on an unknown stage, a stage whose axis does not match, or a kernel that omits the verify stage

Observation
None, because the loop is a procedure the grammars instantiate, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants an unknown stage, a mismatched axis and a kernel that omits the verify stage, and passes a fully typed staged record

Authoritative side
The loop's stage list, which every kernel and staged record cites

Depends on
Not answered

Shape it refuses
Not answered

### verify

- Axis: [verification](24-Ontology.Reasoning#reasoning-axis-verification)

Details

Contracts
[Semantic Compliance Validation](23-Ontology.Algorithms#algorithms-semantic-compliance-validation), [Evidence Grounding Validation](23-Ontology.Algorithms#algorithms-evidence-grounding-validation), [Algorithmic Embodiment Validation](23-Ontology.Algorithms#algorithms-algorithmic-embodiment-validation), [Workflow Validation Gate](23-Ontology.Algorithms#algorithms-workflow-validation-gate), [Measured-vs-Estimated Validation](23-Ontology.Algorithms#algorithms-measured-vs-estimated-validation), [Architecture Validation Before Persistence](23-Ontology.Algorithms#algorithms-architecture-validation-before-persistence), [Additive Debt Gate](23-Ontology.Algorithms#algorithms-additive-debt-gate), [Pattern-Specific Validation](23-Ontology.Algorithms#algorithms-pattern-specific-validation), [Zero-Duplication Verification](23-Ontology.Algorithms#algorithms-zero-duplication-verification), [Validation Score](23-Ontology.Algorithms#algorithms-validation-score), [Validation Stage](23-Ontology.Algorithms#algorithms-validation-stage), [Semantic Debt Policy](23-Ontology.Algorithms#algorithms-semantic-debt-policy), [Evidence-Based Claim Verification](23-Ontology.Algorithms#algorithms-evidence-based-claim-verification), [Validation Suite Battery](23-Ontology.Algorithms#algorithms-validation-suite-battery), [Repair Stage](23-Ontology.Algorithms#algorithms-repair-stage), [Bounded Repair Loop](23-Ontology.Algorithms#algorithms-bounded-repair-loop), [Severity Failure Routing](23-Ontology.Algorithms#algorithms-severity-failure-routing), [Verification Loop](23-Ontology.Algorithms#algorithms-verification-loop), [Verification Execution](23-Ontology.Algorithms#algorithms-verification-execution), [Reverification Gate](23-Ontology.Algorithms#algorithms-reverification-gate), [Evidence-Gated Claim Verification](23-Ontology.Algorithms#algorithms-evidence-gated-claim-verification), [Environment Capability Verification](23-Ontology.Algorithms#algorithms-environment-capability-verification), [Behavioral Self-Test](23-Ontology.Algorithms#algorithms-behavioral-self-test), [Adversarial Input Testing](23-Ontology.Algorithms#algorithms-adversarial-input-testing), [Recursive Self-Verification](23-Ontology.Algorithms#algorithms-recursive-self-verification), [Evidence Verdict](23-Ontology.Algorithms#algorithms-evidence-verdict), [PAG Handoff Gate](23-Ontology.Algorithms#algorithms-pag-validation-gate), [Anti-Pattern Elimination Verification](23-Ontology.Algorithms#algorithms-anti-pattern-elimination-verification), [Distillation Metrics](23-Ontology.Algorithms#algorithms-distillation-metrics), [Delta Capture](23-Ontology.Algorithms#algorithms-delta-capture), [Plan Phase Verification](23-Ontology.Algorithms#algorithms-plan-phase-verification), [Machine Verdict Derivation](23-Ontology.Algorithms#algorithms-machine-verdict-derivation), [Mode Contract Validation](23-Ontology.Algorithms#algorithms-mode-contract-validation), [Discovery Verification](23-Ontology.Algorithms#algorithms-discovery-verification), [Alignment Cadence](23-Ontology.Algorithms#algorithms-alignment-cadence)

How it is checked

Checked by
the reasoning-native check, which requires every process grammar's kernel to map the loop's stages and every staged record to name a real stage and that stage's axis

Population
Every process grammar, its kernel and its staged records

Freshness
A verdict stands until the loop, a grammar or a staged record changes

Refusal
The gate fails on an unknown stage, a stage whose axis does not match, or a kernel that omits the verify stage

Observation
None, because the loop is a procedure the grammars instantiate, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants an unknown stage, a mismatched axis and a kernel that omits the verify stage, and passes a fully typed staged record

Authoritative side
The loop's stage list, which every kernel and staged record cites

Depends on
Not answered

Shape it refuses
Not answered

### commit

- Axis: [representation](24-Ontology.Reasoning#reasoning-axis-representation)

Details

Contracts
[Audit Artifact](23-Ontology.Algorithms#algorithms-audit-artifact), [Final Generation Report](23-Ontology.Algorithms#algorithms-final-generation-report), [Template Assembly](23-Ontology.Algorithms#algorithms-template-assembly), [Automation Session Report](23-Ontology.Algorithms#algorithms-automation-session-report), [Centralization Report](23-Ontology.Algorithms#algorithms-centralization-report), [Rendering Stage](23-Ontology.Algorithms#algorithms-rendering-stage), [Checklist Output Rendering](23-Ontology.Algorithms#algorithms-checklist-output-rendering), [Partial Success Reporting](23-Ontology.Algorithms#algorithms-partial-success-reporting), [Completion Report](23-Ontology.Algorithms#algorithms-completion-report), [Investigation Report](23-Ontology.Algorithms#algorithms-investigation-report), [Action Log](23-Ontology.Algorithms#algorithms-action-log), [Convergence Walk](23-Ontology.Algorithms#algorithms-convergence-walk), [Coverage Ledger](23-Ontology.Algorithms#algorithms-coverage-ledger), [Pattern Distillation History](23-Ontology.Algorithms#algorithms-pattern-distillation-history), [Version Provenance](23-Ontology.Algorithms#algorithms-version-provenance), [Living Plan State](23-Ontology.Algorithms#algorithms-living-plan-state), [Versioned Turn Provenance](23-Ontology.Algorithms#algorithms-versioned-turn-provenance), [Taxonomy Ledger](23-Ontology.Algorithms#algorithms-taxonomy-ledger)

How it is checked

Checked by
the reasoning-native check, which requires every process grammar's kernel to map the loop's stages and every staged record to name a real stage and that stage's axis

Population
Every process grammar, its kernel and its staged records

Freshness
A verdict stands until the loop, a grammar or a staged record changes

Refusal
The gate fails on an unknown stage, a stage whose axis does not match, or a kernel that omits the verify stage

Observation
None, because the loop is a procedure the grammars instantiate, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants an unknown stage, a mismatched axis and a kernel that omits the verify stage, and passes a fully typed staged record

Authoritative side
The loop's stage list, which every kernel and staged record cites

Depends on
Not answered

Shape it refuses
Not answered

### terminate

- Axis: [termination](24-Ontology.Reasoning#reasoning-axis-termination)

Details

Contracts
[Agent Generation Completion](23-Ontology.Algorithms#algorithms-agent-generation-completion), [First-Time Initiation](23-Ontology.Algorithms#algorithms-first-time-initiation), [Automation Completion Status](23-Ontology.Algorithms#algorithms-automation-completion-status), [Completion Truthfulness](23-Ontology.Algorithms#algorithms-completion-truthfulness), [Explicit Termination](23-Ontology.Algorithms#algorithms-explicit-termination), [Early Success Exit](23-Ontology.Algorithms#algorithms-early-success-exit), [Iteration Bound](23-Ontology.Algorithms#algorithms-iteration-bound), [Validation Gate](23-Ontology.Algorithms#algorithms-validation-gate), [Coverage Completion](23-Ontology.Algorithms#algorithms-coverage-completion), [PAG Well-Formedness Validation](23-Ontology.Algorithms#algorithms-pag-well-formedness-validation), [Completion Truthfulness](23-Ontology.Algorithms#algorithms-pattern-distillation-completion-truthfulness), [Phase Close Gate](23-Ontology.Algorithms#algorithms-phase-close-gate), [Bounded Cascade Termination](23-Ontology.Algorithms#algorithms-bounded-cascade-termination), [Taxonomy Completion](23-Ontology.Algorithms#algorithms-taxonomy-completion)

How it is checked

Checked by
the reasoning-native check, which requires every process grammar's kernel to map the loop's stages and every staged record to name a real stage and that stage's axis

Population
Every process grammar, its kernel and its staged records

Freshness
A verdict stands until the loop, a grammar or a staged record changes

Refusal
The gate fails on an unknown stage, a stage whose axis does not match, or a kernel that omits the verify stage

Observation
None, because the loop is a procedure the grammars instantiate, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants an unknown stage, a mismatched axis and a kernel that omits the verify stage, and passes a fully typed staged record

Authoritative side
The loop's stage list, which every kernel and staged record cites

Depends on
Not answered

Shape it refuses
Not answered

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

Recursion · [emergence](24-Ontology.Reasoning#reasoning-substrate-node-emergence) → [difference](24-Ontology.Reasoning#reasoning-substrate-node-difference)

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

- Layer: [Substrate](24-Ontology.Reasoning#reasoning-layer-substrate)
- Math type: [set-theory](24-Ontology.Reasoning#reasoning-math-type-set-theory)

Details

How it is checked

Checked by
the ontology resolution gate over every model step, math type, genesis tag and construct that names a substrate node

Population
Every model, document construct and genesis tag that names the substrate node

Freshness
A verdict stands until the substrate or a record that names one of its nodes changes

Refusal
The gate fails on a reference to a substrate node that does not exist

Observation
None, because a substrate node is a primitive of pattern formation, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: one suite plants a step outside its model's step kind, another plants a ground whose kind exists and whose id does not, and the bundled data validates clean

Authoritative side
The substrate node list, which every step, math type, tag and construct that names a node cites

Depends on
Not answered

Shape it refuses
Not answered

### Difference

- Layer: [Substrate](24-Ontology.Reasoning#reasoning-layer-substrate)
- Math type: [logic](24-Ontology.Reasoning#reasoning-math-type-logic)

Details

How it is checked

Checked by
the ontology resolution gate over every model step, math type, genesis tag and construct that names a substrate node

Population
Every model, document construct and genesis tag that names the substrate node

Freshness
A verdict stands until the substrate or a record that names one of its nodes changes

Refusal
The gate fails on a reference to a substrate node that does not exist

Observation
None, because a substrate node is a primitive of pattern formation, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: one suite plants a step outside its model's step kind, another plants a ground whose kind exists and whose id does not, and the bundled data validates clean

Authoritative side
The substrate node list, which every step, math type, tag and construct that names a node cites

Depends on
Not answered

Shape it refuses
Not answered

### Relation

- Layer: [Substrate](24-Ontology.Reasoning#reasoning-layer-substrate)
- Math type: [graph](24-Ontology.Reasoning#reasoning-math-type-graph)

Details

How it is checked

Checked by
the ontology resolution gate over every model step, math type, genesis tag and construct that names a substrate node

Population
Every model, document construct and genesis tag that names the substrate node

Freshness
A verdict stands until the substrate or a record that names one of its nodes changes

Refusal
The gate fails on a reference to a substrate node that does not exist

Observation
None, because a substrate node is a primitive of pattern formation, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: one suite plants a step outside its model's step kind, another plants a ground whose kind exists and whose id does not, and the bundled data validates clean

Authoritative side
The substrate node list, which every step, math type, tag and construct that names a node cites

Depends on
Not answered

Shape it refuses
Not answered

### Structure

- Layer: [Substrate](24-Ontology.Reasoning#reasoning-layer-substrate)
- Math type: [algebra](24-Ontology.Reasoning#reasoning-math-type-algebra)

Details

How it is checked

Checked by
the ontology resolution gate over every model step, math type, genesis tag and construct that names a substrate node

Population
Every model, document construct and genesis tag that names the substrate node

Freshness
A verdict stands until the substrate or a record that names one of its nodes changes

Refusal
The gate fails on a reference to a substrate node that does not exist

Observation
None, because a substrate node is a primitive of pattern formation, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: one suite plants a step outside its model's step kind, another plants a ground whose kind exists and whose id does not, and the bundled data validates clean

Authoritative side
The substrate node list, which every step, math type, tag and construct that names a node cites

Depends on
Not answered

Shape it refuses
Not answered

### Transformation

- Layer: [Substrate](24-Ontology.Reasoning#reasoning-layer-substrate)
- Math type: [analysis](24-Ontology.Reasoning#reasoning-math-type-analysis)

Details

How it is checked

Checked by
the ontology resolution gate over every model step, math type, genesis tag and construct that names a substrate node

Population
Every model, document construct and genesis tag that names the substrate node

Freshness
A verdict stands until the substrate or a record that names one of its nodes changes

Refusal
The gate fails on a reference to a substrate node that does not exist

Observation
None, because a substrate node is a primitive of pattern formation, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: one suite plants a step outside its model's step kind, another plants a ground whose kind exists and whose id does not, and the bundled data validates clean

Authoritative side
The substrate node list, which every step, math type, tag and construct that names a node cites

Depends on
Not answered

Shape it refuses
Not answered

### Constraint

- Layer: [Substrate](24-Ontology.Reasoning#reasoning-layer-substrate)
- Math type: [optimization](24-Ontology.Reasoning#reasoning-math-type-optimization)

Details

How it is checked

Checked by
the ontology resolution gate over every model step, math type, genesis tag and construct that names a substrate node

Population
Every model, document construct and genesis tag that names the substrate node

Freshness
A verdict stands until the substrate or a record that names one of its nodes changes

Refusal
The gate fails on a reference to a substrate node that does not exist

Observation
None, because a substrate node is a primitive of pattern formation, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: one suite plants a step outside its model's step kind, another plants a ground whose kind exists and whose id does not, and the bundled data validates clean

Authoritative side
The substrate node list, which every step, math type, tag and construct that names a node cites

Depends on
Not answered

Shape it refuses
Not answered

### Invariant

- Layer: [Substrate](24-Ontology.Reasoning#reasoning-layer-substrate)
- Math type: [topology](24-Ontology.Reasoning#reasoning-math-type-topology)

Details

How it is checked

Checked by
the ontology resolution gate over every model step, math type, genesis tag and construct that names a substrate node

Population
Every model, document construct and genesis tag that names the substrate node

Freshness
A verdict stands until the substrate or a record that names one of its nodes changes

Refusal
The gate fails on a reference to a substrate node that does not exist

Observation
None, because a substrate node is a primitive of pattern formation, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: one suite plants a step outside its model's step kind, another plants a ground whose kind exists and whose id does not, and the bundled data validates clean

Authoritative side
The substrate node list, which every step, math type, tag and construct that names a node cites

Depends on
Not answered

Shape it refuses
Not answered

### Uncertainty

- Layer: [Substrate](24-Ontology.Reasoning#reasoning-layer-substrate)
- Math type: [probability](24-Ontology.Reasoning#reasoning-math-type-probability)

Details

How it is checked

Checked by
the ontology resolution gate over every model step, math type, genesis tag and construct that names a substrate node

Population
Every model, document construct and genesis tag that names the substrate node

Freshness
A verdict stands until the substrate or a record that names one of its nodes changes

Refusal
The gate fails on a reference to a substrate node that does not exist

Observation
None, because a substrate node is a primitive of pattern formation, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: one suite plants a step outside its model's step kind, another plants a ground whose kind exists and whose id does not, and the bundled data validates clean

Authoritative side
The substrate node list, which every step, math type, tag and construct that names a node cites

Depends on
Not answered

Shape it refuses
Not answered

### Information

- Layer: [Substrate](24-Ontology.Reasoning#reasoning-layer-substrate)
- Math type: [information-theory](24-Ontology.Reasoning#reasoning-math-type-information-theory)

Details

How it is checked

Checked by
the ontology resolution gate over every model step, math type, genesis tag and construct that names a substrate node

Population
Every model, document construct and genesis tag that names the substrate node

Freshness
A verdict stands until the substrate or a record that names one of its nodes changes

Refusal
The gate fails on a reference to a substrate node that does not exist

Observation
None, because a substrate node is a primitive of pattern formation, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: one suite plants a step outside its model's step kind, another plants a ground whose kind exists and whose id does not, and the bundled data validates clean

Authoritative side
The substrate node list, which every step, math type, tag and construct that names a node cites

Depends on
Not answered

Shape it refuses
Not answered

### Procedure

- Layer: [Substrate](24-Ontology.Reasoning#reasoning-layer-substrate)
- Math type: [computation](24-Ontology.Reasoning#reasoning-math-type-computation)

Details

How it is checked

Checked by
the ontology resolution gate over every model step, math type, genesis tag and construct that names a substrate node

Population
Every model, document construct and genesis tag that names the substrate node

Freshness
A verdict stands until the substrate or a record that names one of its nodes changes

Refusal
The gate fails on a reference to a substrate node that does not exist

Observation
None, because a substrate node is a primitive of pattern formation, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: one suite plants a step outside its model's step kind, another plants a ground whose kind exists and whose id does not, and the bundled data validates clean

Authoritative side
The substrate node list, which every step, math type, tag and construct that names a node cites

Depends on
Not answered

Shape it refuses
Not answered

### Emergence

- Layer: [Substrate](24-Ontology.Reasoning#reasoning-layer-substrate)
- Math type: [dynamical-systems](24-Ontology.Reasoning#reasoning-math-type-dynamical-systems)

Details

How it is checked

Checked by
the ontology resolution gate over every model step, math type, genesis tag and construct that names a substrate node

Population
Every model, document construct and genesis tag that names the substrate node

Freshness
A verdict stands until the substrate or a record that names one of its nodes changes

Refusal
The gate fails on a reference to a substrate node that does not exist

Observation
None, because a substrate node is a primitive of pattern formation, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: one suite plants a step outside its model's step kind, another plants a ground whose kind exists and whose id does not, and the bundled data validates clean

Authoritative side
The substrate node list, which every step, math type, tag and construct that names a node cites

Depends on
Not answered

Shape it refuses
Not answered

## The reasoning layers

The reasoning axes are arranged on these layers, each listed with the question it answers and the axes it holds.

### Substrate

Details

Question
How does anything come to be?

How it is checked

Checked by
the ontology resolution gate, which requires every axis and substrate node that names a layer to resolve

Population
Every axis and substrate node that names the layer

Freshness
A verdict stands until the layer list or a record that names a layer changes

Refusal
The gate fails on an axis or substrate node that names a layer that does not exist

Observation
None, because a layer is a grouping of axes, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants an axis that names a missing layer, and the bundled references resolve

Authoritative side
The layer list, which every axis and substrate node that names a layer cites

Depends on
Not answered

Shape it refuses
Not answered

### Epistemic

Details

Question
How is it known?

Axes
[ontology](24-Ontology.Reasoning#reasoning-axis-ontology), [analysis](24-Ontology.Reasoning#reasoning-axis-analysis), [reasoning](24-Ontology.Reasoning#reasoning-axis-reasoning), [representation](24-Ontology.Reasoning#reasoning-axis-representation), [formalization](24-Ontology.Reasoning#reasoning-axis-formalization)

How it is checked

Checked by
the ontology resolution gate, which requires every axis and substrate node that names a layer to resolve

Population
Every axis and substrate node that names the layer

Freshness
A verdict stands until the layer list or a record that names a layer changes

Refusal
The gate fails on an axis or substrate node that names a layer that does not exist

Observation
None, because a layer is a grouping of axes, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants an axis that names a missing layer, and the bundled references resolve

Authoritative side
The layer list, which every axis and substrate node that names a layer cites

Depends on
Not answered

Shape it refuses
Not answered

### Conative

Details

Question
What is worth doing?

Axes
[teleology](24-Ontology.Reasoning#reasoning-axis-teleology)

How it is checked

Checked by
the ontology resolution gate, which requires every axis and substrate node that names a layer to resolve

Population
Every axis and substrate node that names the layer

Freshness
A verdict stands until the layer list or a record that names a layer changes

Refusal
The gate fails on an axis or substrate node that names a layer that does not exist

Observation
None, because a layer is a grouping of axes, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants an axis that names a missing layer, and the bundled references resolve

Authoritative side
The layer list, which every axis and substrate node that names a layer cites

Depends on
Not answered

Shape it refuses
Not answered

### Evaluative

Details

Question
Is it right, and is it done?

Axes
[verification](24-Ontology.Reasoning#reasoning-axis-verification), [termination](24-Ontology.Reasoning#reasoning-axis-termination)

How it is checked

Checked by
the ontology resolution gate, which requires every axis and substrate node that names a layer to resolve

Population
Every axis and substrate node that names the layer

Freshness
A verdict stands until the layer list or a record that names a layer changes

Refusal
The gate fails on an axis or substrate node that names a layer that does not exist

Observation
None, because a layer is a grouping of axes, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants an axis that names a missing layer, and the bundled references resolve

Authoritative side
The layer list, which every axis and substrate node that names a layer cites

Depends on
Not answered

Shape it refuses
Not answered

## The axes

Each reasoning axis is a typed, terminating question on one layer, listed with the nodes a run may select on it and the contracts positioned on it.

### ontology

- Layer: [Epistemic](24-Ontology.Reasoning#reasoning-layer-epistemic)
- Mandatory: when-relevant
- Math type: [set-theory](24-Ontology.Reasoning#reasoning-math-type-set-theory)
- Selectable: yes

Details

Question
What is it?

Nodes
[ont-identity](24-Ontology.Reasoning#reasoning-node-ont-identity), [ont-composition](24-Ontology.Reasoning#reasoning-node-ont-composition), [ont-structure](24-Ontology.Reasoning#reasoning-node-ont-structure), [ont-relation](24-Ontology.Reasoning#reasoning-node-ont-relation), [ont-space](24-Ontology.Reasoning#reasoning-node-ont-space), [ont-time](24-Ontology.Reasoning#reasoning-node-ont-time), [ont-state](24-Ontology.Reasoning#reasoning-node-ont-state), [ont-change](24-Ontology.Reasoning#reasoning-node-ont-change), [ont-behavior](24-Ontology.Reasoning#reasoning-node-ont-behavior), [ont-function](24-Ontology.Reasoning#reasoning-node-ont-function), [ont-cause](24-Ontology.Reasoning#reasoning-node-ont-cause), [ont-meaning](24-Ontology.Reasoning#reasoning-node-ont-meaning), [ont-scale](24-Ontology.Reasoning#reasoning-node-ont-scale), [ont-probability](24-Ontology.Reasoning#reasoning-node-ont-probability), [ont-novelty](24-Ontology.Reasoning#reasoning-node-ont-novelty)

Contracts
[Evidence-Before-Generation](23-Ontology.Algorithms#algorithms-evidence-before-generation), [Semantic Operation Boundary](23-Ontology.Algorithms#algorithms-semantic-operation-boundary), [Capability Profile](23-Ontology.Algorithms#algorithms-capability-profile), [Domain Cache Validation](23-Ontology.Algorithms#algorithms-domain-cache-validation), [Scope Extraction](23-Ontology.Algorithms#algorithms-scope-extraction), [Domain Knowledge Base](23-Ontology.Algorithms#algorithms-domain-knowledge-base), [DSL Compliance Loading](23-Ontology.Algorithms#algorithms-dsl-compliance-loading), [Workspace Configuration Discovery](23-Ontology.Algorithms#algorithms-workspace-configuration-discovery), [Runtime-Neutral Automation Boundary](23-Ontology.Algorithms#algorithms-runtime-neutral-automation-boundary), [Capability Degradation](23-Ontology.Algorithms#algorithms-capability-degradation), [Automation Opportunity Detection](23-Ontology.Algorithms#algorithms-automation-opportunity-detection), [Runtime-Agnostic Adapter Boundary](23-Ontology.Algorithms#algorithms-runtime-agnostic-adapter-boundary), [Capability Disclosure](23-Ontology.Algorithms#algorithms-capability-disclosure), [Iterative Variation Discovery](23-Ontology.Algorithms#algorithms-iterative-variation-discovery), [Detection Registry](23-Ontology.Algorithms#algorithms-detection-registry), [Orientation Stage](23-Ontology.Algorithms#algorithms-orientation-stage), [Authoritative Source Loading](23-Ontology.Algorithms#algorithms-authoritative-source-loading), [Trust Anchor](23-Ontology.Algorithms#algorithms-trust-anchor), [Intent & Directionality Normalization](23-Ontology.Algorithms#algorithms-intent-directionality-normalization), [Skeptical Context Acquisition](23-Ontology.Algorithms#algorithms-skeptical-context-acquisition), [Dynamic Discovery Pattern Generation](23-Ontology.Algorithms#algorithms-dynamic-discovery-pattern-generation), [Context Initialization](23-Ontology.Algorithms#algorithms-context-initialization), [Trust Anchor Declaration](23-Ontology.Algorithms#algorithms-trust-anchor-declaration), [Coverage Workspace](23-Ontology.Algorithms#algorithms-coverage-workspace), [PAG Document Declaration](23-Ontology.Algorithms#algorithms-pag-document-declaration), [Analysis Workspace](23-Ontology.Algorithms#algorithms-analysis-workspace), [Registry Baseline](23-Ontology.Algorithms#algorithms-registry-baseline), [Profile Compose](23-Ontology.Algorithms#algorithms-profile-compose), [Seed Composition](23-Ontology.Algorithms#algorithms-seed-composition), [Taxonomy Jurisdiction](23-Ontology.Algorithms#algorithms-taxonomy-jurisdiction)

How it is checked

Checked by
the ontology resolution gate, which requires every node, loop stage and grammar ground that names an axis to resolve

Population
Every reasoning node, loop stage and algorithm record that names the axis

Freshness
A verdict stands until the axis list or a record that names an axis changes

Refusal
The gate fails on a node, stage or ground that names an axis that does not exist

Observation
None, because an axis is a category of question, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants a node whose axis does not exist and a staged record whose axis is not its stage's axis, and the bundled records validate clean

Authoritative side
The axis list, which every node, stage and ground that names an axis cites

Depends on
Not answered

Shape it refuses
Not answered

### analysis

- Layer: [Epistemic](24-Ontology.Reasoning#reasoning-layer-epistemic)
- Mandatory: when-relevant
- Math type: [graph](24-Ontology.Reasoning#reasoning-math-type-graph)
- Selectable: yes

Details

Question
How is it to be seen?

Nodes
[ana-structural](24-Ontology.Reasoning#reasoning-node-ana-structural), [ana-temporal](24-Ontology.Reasoning#reasoning-node-ana-temporal), [ana-spatial](24-Ontology.Reasoning#reasoning-node-ana-spatial), [ana-statistical](24-Ontology.Reasoning#reasoning-node-ana-statistical), [ana-frequency](24-Ontology.Reasoning#reasoning-node-ana-frequency), [ana-sequential](24-Ontology.Reasoning#reasoning-node-ana-sequential), [ana-relational](24-Ontology.Reasoning#reasoning-node-ana-relational), [ana-behavioral](24-Ontology.Reasoning#reasoning-node-ana-behavioral), [ana-functional](24-Ontology.Reasoning#reasoning-node-ana-functional), [ana-semantic](24-Ontology.Reasoning#reasoning-node-ana-semantic), [ana-causal](24-Ontology.Reasoning#reasoning-node-ana-causal), [ana-predictive](24-Ontology.Reasoning#reasoning-node-ana-predictive), [ana-anomaly](24-Ontology.Reasoning#reasoning-node-ana-anomaly), [ana-evolutionary](24-Ontology.Reasoning#reasoning-node-ana-evolutionary), [ana-fractal](24-Ontology.Reasoning#reasoning-node-ana-fractal)

Contracts
[Non-Destructive Domain Investigation](23-Ontology.Algorithms#algorithms-non-destructive-domain-investigation), [Risk Complexity Reversibility](23-Ontology.Algorithms#algorithms-risk-complexity-reversibility), [Existing Pattern Extraction](23-Ontology.Algorithms#algorithms-existing-pattern-extraction), [Knowledge Documentation Relevance](23-Ontology.Algorithms#algorithms-knowledge-documentation-relevance), [Breaking Point Calculation](23-Ontology.Algorithms#algorithms-breaking-point-calculation), [Convention Strength Analysis](23-Ontology.Algorithms#algorithms-convention-strength-analysis), [Scalability Projection](23-Ontology.Algorithms#algorithms-scalability-projection), [Research Guidance](23-Ontology.Algorithms#algorithms-research-guidance), [Tool Calibration](23-Ontology.Algorithms#algorithms-tool-calibration), [Lifetime Resolution](23-Ontology.Algorithms#algorithms-lifetime-resolution), [Surface Grid Walk](23-Ontology.Algorithms#algorithms-surface-grid-walk), [PAG Keyword Ontology](23-Ontology.Algorithms#algorithms-pag-keyword-ontology), [Compliance Gap](23-Ontology.Algorithms#algorithms-compliance-gap), [Semantic Domain Partitioning](23-Ontology.Algorithms#algorithms-semantic-domain-partitioning), [Behavioral Signature Extraction](23-Ontology.Algorithms#algorithms-behavioral-signature-extraction), [Cross-Class Pattern Detection](23-Ontology.Algorithms#algorithms-cross-class-pattern-detection), [Behavioral Inconsistency](23-Ontology.Algorithms#algorithms-behavioral-inconsistency), [Sequential Chain Duplication](23-Ontology.Algorithms#algorithms-sequential-chain-duplication), [Temporal Coupling Detection](23-Ontology.Algorithms#algorithms-temporal-coupling-detection), [Relational Graph Duplication](23-Ontology.Algorithms#algorithms-relational-graph-duplication), [Causal Wiring Duplication](23-Ontology.Algorithms#algorithms-causal-wiring-duplication), [Anomaly Outlier Detection](23-Ontology.Algorithms#algorithms-anomaly-outlier-detection), [Conceptual Duplication Detection](23-Ontology.Algorithms#algorithms-conceptual-duplication-detection), [Fractal Scale Duplication](23-Ontology.Algorithms#algorithms-fractal-scale-duplication), [Path Role Walk](23-Ontology.Algorithms#algorithms-path-role-walk)

How it is checked

Checked by
the ontology resolution gate, which requires every node, loop stage and grammar ground that names an axis to resolve

Population
Every reasoning node, loop stage and algorithm record that names the axis

Freshness
A verdict stands until the axis list or a record that names an axis changes

Refusal
The gate fails on a node, stage or ground that names an axis that does not exist

Observation
None, because an axis is a category of question, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants a node whose axis does not exist and a staged record whose axis is not its stage's axis, and the bundled records validate clean

Authoritative side
The axis list, which every node, stage and ground that names an axis cites

Depends on
Not answered

Shape it refuses
Not answered

### reasoning

- Layer: [Epistemic](24-Ontology.Reasoning#reasoning-layer-epistemic)
- Mandatory: when-relevant
- Math type: [logic](24-Ontology.Reasoning#reasoning-math-type-logic)
- Selectable: yes

Details

Question
Why, and what follows?

Nodes
[rea-observation](24-Ontology.Reasoning#reasoning-node-rea-observation), [rea-description](24-Ontology.Reasoning#reasoning-node-rea-description), [rea-comparison](24-Ontology.Reasoning#reasoning-node-rea-comparison), [rea-classification](24-Ontology.Reasoning#reasoning-node-rea-classification), [rea-explanation](24-Ontology.Reasoning#reasoning-node-rea-explanation), [rea-prediction](24-Ontology.Reasoning#reasoning-node-rea-prediction), [rea-intervention](24-Ontology.Reasoning#reasoning-node-rea-intervention), [rea-creation](24-Ontology.Reasoning#reasoning-node-rea-creation), [rea-reflection](24-Ontology.Reasoning#reasoning-node-rea-reflection)

Contracts
[Principle Extraction](23-Ontology.Algorithms#algorithms-principle-extraction), [Phase Validation Requirement](23-Ontology.Algorithms#algorithms-phase-validation-requirement), [Validation Strategy Composition](23-Ontology.Algorithms#algorithms-validation-strategy-composition), [Hybrid Workflow Orchestration](23-Ontology.Algorithms#algorithms-hybrid-workflow-orchestration), [Context Forking Configuration](23-Ontology.Algorithms#algorithms-context-forking-configuration), [Verb-Based Execution Classification](23-Ontology.Algorithms#algorithms-verb-based-execution-classification), [Workflow Type Document Selection](23-Ontology.Algorithms#algorithms-workflow-type-document-selection), [Agent Sequence Definition](23-Ontology.Algorithms#algorithms-agent-sequence-definition), [Four-Dimensional Agent Graph](23-Ontology.Algorithms#algorithms-four-dimensional-agent-graph), [Workflow Principles Mapping](23-Ontology.Algorithms#algorithms-workflow-principles-mapping), [Intentional Static Separation](23-Ontology.Algorithms#algorithms-intentional-static-separation), [Extension Interface Discovery](23-Ontology.Algorithms#algorithms-extension-interface-discovery), [Performance-Aware Discovery Design](23-Ontology.Algorithms#algorithms-performance-aware-discovery-design), [Dynamic Extension Architecture](23-Ontology.Algorithms#algorithms-dynamic-extension-architecture), [Pattern Classification](23-Ontology.Algorithms#algorithms-pattern-classification), [Refactor Intent Classification](23-Ontology.Algorithms#algorithms-refactor-intent-classification), [Architecture Compliance Targeting](23-Ontology.Algorithms#algorithms-architecture-compliance-targeting), [Existing Solution Conflict](23-Ontology.Algorithms#algorithms-existing-solution-conflict), [Migration Action Mapping](23-Ontology.Algorithms#algorithms-migration-action-mapping), [Atomic Refactor Phase](23-Ontology.Algorithms#algorithms-atomic-refactor-phase), [Planning Stage](23-Ontology.Algorithms#algorithms-planning-stage), [Principle Activation](23-Ontology.Algorithms#algorithms-principle-activation), [Protocol Semantic Selection](23-Ontology.Algorithms#algorithms-protocol-semantic-selection), [Phase Decomposition](23-Ontology.Algorithms#algorithms-phase-decomposition), [Four-Dimensional Phase Graph](23-Ontology.Algorithms#algorithms-four-dimensional-phase-graph), [Dependency Linearization](23-Ontology.Algorithms#algorithms-dependency-linearization), [Severity Assignment](23-Ontology.Algorithms#algorithms-severity-assignment), [Loop Class Labeling](23-Ontology.Algorithms#algorithms-loop-class-labeling), [Violation Classification](23-Ontology.Algorithms#algorithms-violation-classification), [Invocation Join](23-Ontology.Algorithms#algorithms-invocation-join), [Duplicate Disposition Walk](23-Ontology.Algorithms#algorithms-duplicate-disposition-walk), [Uncovered Gap Derivation](23-Ontology.Algorithms#algorithms-uncovered-gap-derivation), [Technique and Invariant Selection](23-Ontology.Algorithms#algorithms-technique-invariant-selection), [PAG Node Decomposition](23-Ontology.Algorithms#algorithms-pag-node-decomposition), [PAG Structure Declaration](23-Ontology.Algorithms#algorithms-pag-coordination-construct), [PAG Ambiguity Reduction](23-Ontology.Algorithms#algorithms-pag-ambiguity-reduction), [Anti-Pattern Classification](23-Ontology.Algorithms#algorithms-anti-pattern-classification), [Abstraction Boundary Principle](23-Ontology.Algorithms#algorithms-abstraction-boundary-principle), [Base-Class Candidate Selection](23-Ontology.Algorithms#algorithms-base-class-candidate-selection), [Concrete-vs-Abstract Responsibility Split](23-Ontology.Algorithms#algorithms-concrete-vs-abstract-responsibility-split), [Template Method Lifecycle](23-Ontology.Algorithms#algorithms-template-method-lifecycle), [Migration Ordering](23-Ontology.Algorithms#algorithms-migration-ordering), [Canonical Config Resolution](23-Ontology.Algorithms#algorithms-canonical-config-resolution), [Stage Ordering](23-Ontology.Algorithms#algorithms-stage-ordering), [Concern Classification](23-Ontology.Algorithms#algorithms-concern-classification), [Name Projection](23-Ontology.Algorithms#algorithms-name-projection), [Container Ladder](23-Ontology.Algorithms#algorithms-container-ladder), [Export Triage Ladder](23-Ontology.Algorithms#algorithms-export-triage-ladder), [Dialect Resolution](23-Ontology.Algorithms#algorithms-dialect-resolution)

How it is checked

Checked by
the ontology resolution gate, which requires every node, loop stage and grammar ground that names an axis to resolve

Population
Every reasoning node, loop stage and algorithm record that names the axis

Freshness
A verdict stands until the axis list or a record that names an axis changes

Refusal
The gate fails on a node, stage or ground that names an axis that does not exist

Observation
None, because an axis is a category of question, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants a node whose axis does not exist and a staged record whose axis is not its stage's axis, and the bundled records validate clean

Authoritative side
The axis list, which every node, stage and ground that names an axis cites

Depends on
Not answered

Shape it refuses
Not answered

### representation

- Layer: [Epistemic](24-Ontology.Reasoning#reasoning-layer-epistemic)
- Mandatory: when-relevant
- Math type: [information-theory](24-Ontology.Reasoning#reasoning-math-type-information-theory)
- Selectable: yes

Details

Question
How is it encoded?

Nodes
[rep-symbolic](24-Ontology.Reasoning#reasoning-node-rep-symbolic), [rep-numerical](24-Ontology.Reasoning#reasoning-node-rep-numerical), [rep-geometric](24-Ontology.Reasoning#reasoning-node-rep-geometric), [rep-topological](24-Ontology.Reasoning#reasoning-node-rep-topological), [rep-information-theoretic](24-Ontology.Reasoning#reasoning-node-rep-information-theoretic), [rep-probabilistic](24-Ontology.Reasoning#reasoning-node-rep-probabilistic), [rep-dynamical](24-Ontology.Reasoning#reasoning-node-rep-dynamical), [rep-computational](24-Ontology.Reasoning#reasoning-node-rep-computational)

Contracts
[Audit Artifact](23-Ontology.Algorithms#algorithms-audit-artifact), [Final Generation Report](23-Ontology.Algorithms#algorithms-final-generation-report), [Template Assembly](23-Ontology.Algorithms#algorithms-template-assembly), [Automation Session Report](23-Ontology.Algorithms#algorithms-automation-session-report), [Centralization Report](23-Ontology.Algorithms#algorithms-centralization-report), [Rendering Stage](23-Ontology.Algorithms#algorithms-rendering-stage), [Checklist Output Rendering](23-Ontology.Algorithms#algorithms-checklist-output-rendering), [Partial Success Reporting](23-Ontology.Algorithms#algorithms-partial-success-reporting), [Completion Report](23-Ontology.Algorithms#algorithms-completion-report), [Investigation Report](23-Ontology.Algorithms#algorithms-investigation-report), [Action Log](23-Ontology.Algorithms#algorithms-action-log), [Convergence Walk](23-Ontology.Algorithms#algorithms-convergence-walk), [Coverage Ledger](23-Ontology.Algorithms#algorithms-coverage-ledger), [Pattern Distillation History](23-Ontology.Algorithms#algorithms-pattern-distillation-history), [Version Provenance](23-Ontology.Algorithms#algorithms-version-provenance), [Living Plan State](23-Ontology.Algorithms#algorithms-living-plan-state), [Versioned Turn Provenance](23-Ontology.Algorithms#algorithms-versioned-turn-provenance), [Taxonomy Ledger](23-Ontology.Algorithms#algorithms-taxonomy-ledger)

How it is checked

Checked by
the ontology resolution gate, which requires every node, loop stage and grammar ground that names an axis to resolve

Population
Every reasoning node, loop stage and algorithm record that names the axis

Freshness
A verdict stands until the axis list or a record that names an axis changes

Refusal
The gate fails on a node, stage or ground that names an axis that does not exist

Observation
None, because an axis is a category of question, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants a node whose axis does not exist and a staged record whose axis is not its stage's axis, and the bundled records validate clean

Authoritative side
The axis list, which every node, stage and ground that names an axis cites

Depends on
Not answered

Shape it refuses
Not answered

### formalization

- Layer: [Epistemic](24-Ontology.Reasoning#reasoning-layer-epistemic)
- Mandatory: when-relevant
- Math type: [computation](24-Ontology.Reasoning#reasoning-math-type-computation)
- Selectable: yes

Details

Question
What does it resolve to?

Nodes
[for-existence](24-Ontology.Reasoning#reasoning-node-for-existence), [for-structure](24-Ontology.Reasoning#reasoning-node-for-structure), [for-relation](24-Ontology.Reasoning#reasoning-node-for-relation), [for-space](24-Ontology.Reasoning#reasoning-node-for-space), [for-transformation](24-Ontology.Reasoning#reasoning-node-for-transformation), [for-invariance](24-Ontology.Reasoning#reasoning-node-for-invariance), [for-uncertainty](24-Ontology.Reasoning#reasoning-node-for-uncertainty), [for-computation](24-Ontology.Reasoning#reasoning-node-for-computation), [for-abstraction](24-Ontology.Reasoning#reasoning-node-for-abstraction), [for-creation](24-Ontology.Reasoning#reasoning-node-for-creation), [for-absence](24-Ontology.Reasoning#reasoning-node-for-absence)

Contracts
[Portable Contract Composition](23-Ontology.Algorithms#algorithms-portable-contract-composition), [Adapter Rendering](23-Ontology.Algorithms#algorithms-adapter-rendering), [File Modification Recovery](23-Ontology.Algorithms#algorithms-agent-workflow-file-modification-recovery), [Shared Document Workspace](23-Ontology.Algorithms#algorithms-shared-document-workspace), [Agent Document Responsibility](23-Ontology.Algorithms#algorithms-agent-document-responsibility), [Agent Activation Invocation](23-Ontology.Algorithms#algorithms-agent-activation-invocation), [Parallel Batch Execution](23-Ontology.Algorithms#algorithms-parallel-batch-execution), [Sequential Agent Execution](23-Ontology.Algorithms#algorithms-sequential-agent-execution), [Handoff Signal](23-Ontology.Algorithms#algorithms-handoff-signal), [Orchestrator Action](23-Ontology.Algorithms#algorithms-orchestrator-action), [Workflow Coordination Sequence](23-Ontology.Algorithms#algorithms-workflow-coordination-sequence), [Workflow Recovery Loop](23-Ontology.Algorithms#algorithms-workflow-recovery-loop), [Checklist Integration](23-Ontology.Algorithms#algorithms-checklist-integration), [Phase Documentation Template](23-Ontology.Algorithms#algorithms-phase-documentation-template), [Capability Invocation Protocol](23-Ontology.Algorithms#algorithms-capability-invocation-protocol), [Centralized Reference Resolver](23-Ontology.Algorithms#algorithms-centralized-reference-resolver), [Cache Invalidation Strategy](23-Ontology.Algorithms#algorithms-cache-invalidation-strategy), [Manual Fallback Preservation](23-Ontology.Algorithms#algorithms-manual-fallback-preservation), [Dynamic Failure Isolation](23-Ontology.Algorithms#algorithms-dynamic-failure-isolation), [Entry Point Migration](23-Ontology.Algorithms#algorithms-entry-point-migration), [Knowledge Capture](23-Ontology.Algorithms#algorithms-knowledge-capture), [Replacement Refactor](23-Ontology.Algorithms#algorithms-replacement-refactor), [Rollback-Centered Execution](23-Ontology.Algorithms#algorithms-rollback-centered-execution), [Compilation Stage](23-Ontology.Algorithms#algorithms-compilation-stage), [Codebase Pattern Enforcement](23-Ontology.Algorithms#algorithms-codebase-pattern-enforcement), [Verb Template Binding](23-Ontology.Algorithms#algorithms-verb-template-binding), [Task Atomization](23-Ontology.Algorithms#algorithms-task-atomization), [Ripple Chain Analysis](23-Ontology.Algorithms#algorithms-ripple-chain-analysis), [Validator Coverage](23-Ontology.Algorithms#algorithms-validator-coverage), [Structured Observability Context](23-Ontology.Algorithms#algorithms-structured-observability-context), [Cross-Cutting Surface Coverage](23-Ontology.Algorithms#algorithms-cross-cutting-surface-coverage), [Legacy Elimination](23-Ontology.Algorithms#algorithms-legacy-elimination), [Hierarchical Numbering](23-Ontology.Algorithms#algorithms-hierarchical-numbering), [File-Scoped Fix](23-Ontology.Algorithms#algorithms-file-scoped-fix), [File Limit Remediation](23-Ontology.Algorithms#algorithms-file-limit-remediation), [Import Boundary Remediation](23-Ontology.Algorithms#algorithms-import-boundary-remediation), [Naming Convention Remediation](23-Ontology.Algorithms#algorithms-naming-convention-remediation), [Base-Class Compliance Remediation](23-Ontology.Algorithms#algorithms-base-class-compliance-remediation), [CSS Token Remediation](23-Ontology.Algorithms#algorithms-css-token-remediation), [DOM Factory Remediation](23-Ontology.Algorithms#algorithms-dom-factory-remediation), [Console Usage Remediation](23-Ontology.Algorithms#algorithms-console-usage-remediation), [Lifecycle Symmetry Remediation](23-Ontology.Algorithms#algorithms-lifecycle-symmetry-remediation), [Stylelint Post-Fix](23-Ontology.Algorithms#algorithms-stylelint-post-fix), [File Modification Recovery](23-Ontology.Algorithms#algorithms-file-modification-recovery), [Defensive String Normalization](23-Ontology.Algorithms#algorithms-defensive-string-normalization), [Safe Arithmetic Contract](23-Ontology.Algorithms#algorithms-safe-arithmetic-contract), [Recursion Control](23-Ontology.Algorithms#algorithms-recursion-control), [Advanced Tool Escalation](23-Ontology.Algorithms#algorithms-advanced-tool-escalation), [Test Authoring](23-Ontology.Algorithms#algorithms-test-authoring), [PAG Explicit Control Flow](23-Ontology.Algorithms#algorithms-pag-explicit-control-flow), [PAG Semantic Operation](23-Ontology.Algorithms#algorithms-pag-tool-invocation), [Base Schematic Composition](23-Ontology.Algorithms#algorithms-base-schematic-composition), [Backup-Verified Migration](23-Ontology.Algorithms#algorithms-backup-verified-migration), [Registry Regeneration](23-Ontology.Algorithms#algorithms-registry-regeneration), [Anti-Reintroduction Gate](23-Ontology.Algorithms#algorithms-anti-reintroduction-gate), [Idempotent Merge](23-Ontology.Algorithms#algorithms-idempotent-merge), [Deterministic Merge Core](23-Ontology.Algorithms#algorithms-deterministic-merge-core), [Persistence Fork](23-Ontology.Algorithms#algorithms-persistence-fork), [Comment Normalization Remediation](23-Ontology.Algorithms#algorithms-comment-normalization-remediation), [Custom-Rule Derivation](23-Ontology.Algorithms#algorithms-custom-rule-derivation), [Composed Turn Contract](23-Ontology.Algorithms#algorithms-composed-turn-contract), [Container Reshape](23-Ontology.Algorithms#algorithms-container-reshape)

How it is checked

Checked by
the ontology resolution gate, which requires every node, loop stage and grammar ground that names an axis to resolve

Population
Every reasoning node, loop stage and algorithm record that names the axis

Freshness
A verdict stands until the axis list or a record that names an axis changes

Refusal
The gate fails on a node, stage or ground that names an axis that does not exist

Observation
None, because an axis is a category of question, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants a node whose axis does not exist and a staged record whose axis is not its stage's axis, and the bundled records validate clean

Authoritative side
The axis list, which every node, stage and ground that names an axis cites

Depends on
Not answered

Shape it refuses
Not answered

### teleology

- Layer: [Conative](24-Ontology.Reasoning#reasoning-layer-conative)
- Mandatory: always
- Math type: [optimization](24-Ontology.Reasoning#reasoning-math-type-optimization)
- Selectable: no

Details

Question
What is it for?

Nodes
[tel-objective](24-Ontology.Reasoning#reasoning-node-tel-objective), [tel-utility](24-Ontology.Reasoning#reasoning-node-tel-utility), [tel-cost](24-Ontology.Reasoning#reasoning-node-tel-cost), [tel-priority](24-Ontology.Reasoning#reasoning-node-tel-priority)

Contracts
[Creation History Collision](23-Ontology.Algorithms#algorithms-creation-history-collision), [Adaptive Phase Boundary](23-Ontology.Algorithms#algorithms-adaptive-phase-boundary), [Replacement Safety](23-Ontology.Algorithms#algorithms-replacement-safety), [Static-to-Dynamic Readiness](23-Ontology.Algorithms#algorithms-static-to-dynamic-readiness), [Automation Operation Mode](23-Ontology.Algorithms#algorithms-automation-operation-mode), [Automation Priority Ordering](23-Ontology.Algorithms#algorithms-automation-priority-ordering), [Operation Mode Gating](23-Ontology.Algorithms#algorithms-operation-mode-gating), [Canonical Variation Selection](23-Ontology.Algorithms#algorithms-canonical-variation-selection), [Developer Decision Gate](23-Ontology.Algorithms#algorithms-developer-decision-gate), [Teleological Intent Gate](23-Ontology.Algorithms#algorithms-teleological-intent-gate), [Admissibility Constraint Gate](23-Ontology.Algorithms#algorithms-admissibility-constraint-stage), [Severity-Ordered Remediation](23-Ontology.Algorithms#algorithms-severity-ordered-remediation), [Phase-Separated Execution](23-Ontology.Algorithms#algorithms-phase-separated-execution), [Coverage Risk Prioritization](23-Ontology.Algorithms#algorithms-coverage-risk-prioritization), [PAG Invariant Record](23-Ontology.Algorithms#algorithms-pag-constraint-boundary), [Anti-Pattern Priority Matrix](23-Ontology.Algorithms#algorithms-anti-pattern-priority-matrix), [Boundary Reconciliation](23-Ontology.Algorithms#algorithms-boundary-reconciliation), [Reshape Risk Priority](23-Ontology.Algorithms#algorithms-reshape-risk-priority), [Vocabulary Admission Gate](23-Ontology.Algorithms#algorithms-vocabulary-admission-gate)

How it is checked

Checked by
the ontology resolution gate, which requires every node, loop stage and grammar ground that names an axis to resolve

Population
Every reasoning node, loop stage and algorithm record that names the axis

Freshness
A verdict stands until the axis list or a record that names an axis changes

Refusal
The gate fails on a node, stage or ground that names an axis that does not exist

Observation
None, because an axis is a category of question, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants a node whose axis does not exist and a staged record whose axis is not its stage's axis, and the bundled records validate clean

Authoritative side
The axis list, which every node, stage and ground that names an axis cites

Depends on
Not answered

Shape it refuses
Not answered

### verification

- Layer: [Evaluative](24-Ontology.Reasoning#reasoning-layer-evaluative)
- Mandatory: always
- Math type: [logic](24-Ontology.Reasoning#reasoning-math-type-logic)
- Selectable: no

Details

Question
Is it real?

Nodes
[ver-evidence](24-Ontology.Reasoning#reasoning-node-ver-evidence), [ver-ground-truth](24-Ontology.Reasoning#reasoning-node-ver-ground-truth), [ver-falsification](24-Ontology.Reasoning#reasoning-node-ver-falsification), [ver-confidence](24-Ontology.Reasoning#reasoning-node-ver-confidence), [ver-refutation](24-Ontology.Reasoning#reasoning-node-ver-refutation), [ver-population](24-Ontology.Reasoning#reasoning-node-ver-population), [ver-freshness](24-Ontology.Reasoning#reasoning-node-ver-freshness), [ver-standing](24-Ontology.Reasoning#reasoning-node-ver-standing), [ver-refusal](24-Ontology.Reasoning#reasoning-node-ver-refusal), [ver-observation](24-Ontology.Reasoning#reasoning-node-ver-observation)

Contracts
[Semantic Compliance Validation](23-Ontology.Algorithms#algorithms-semantic-compliance-validation), [Evidence Grounding Validation](23-Ontology.Algorithms#algorithms-evidence-grounding-validation), [Algorithmic Embodiment Validation](23-Ontology.Algorithms#algorithms-algorithmic-embodiment-validation), [Workflow Validation Gate](23-Ontology.Algorithms#algorithms-workflow-validation-gate), [Measured-vs-Estimated Validation](23-Ontology.Algorithms#algorithms-measured-vs-estimated-validation), [Architecture Validation Before Persistence](23-Ontology.Algorithms#algorithms-architecture-validation-before-persistence), [Additive Debt Gate](23-Ontology.Algorithms#algorithms-additive-debt-gate), [Pattern-Specific Validation](23-Ontology.Algorithms#algorithms-pattern-specific-validation), [Zero-Duplication Verification](23-Ontology.Algorithms#algorithms-zero-duplication-verification), [Validation Score](23-Ontology.Algorithms#algorithms-validation-score), [Validation Stage](23-Ontology.Algorithms#algorithms-validation-stage), [Semantic Debt Policy](23-Ontology.Algorithms#algorithms-semantic-debt-policy), [Evidence-Based Claim Verification](23-Ontology.Algorithms#algorithms-evidence-based-claim-verification), [Validation Suite Battery](23-Ontology.Algorithms#algorithms-validation-suite-battery), [Repair Stage](23-Ontology.Algorithms#algorithms-repair-stage), [Bounded Repair Loop](23-Ontology.Algorithms#algorithms-bounded-repair-loop), [Severity Failure Routing](23-Ontology.Algorithms#algorithms-severity-failure-routing), [Verification Loop](23-Ontology.Algorithms#algorithms-verification-loop), [Verification Execution](23-Ontology.Algorithms#algorithms-verification-execution), [Reverification Gate](23-Ontology.Algorithms#algorithms-reverification-gate), [Evidence-Gated Claim Verification](23-Ontology.Algorithms#algorithms-evidence-gated-claim-verification), [Environment Capability Verification](23-Ontology.Algorithms#algorithms-environment-capability-verification), [Behavioral Self-Test](23-Ontology.Algorithms#algorithms-behavioral-self-test), [Adversarial Input Testing](23-Ontology.Algorithms#algorithms-adversarial-input-testing), [Recursive Self-Verification](23-Ontology.Algorithms#algorithms-recursive-self-verification), [Evidence Verdict](23-Ontology.Algorithms#algorithms-evidence-verdict), [PAG Handoff Gate](23-Ontology.Algorithms#algorithms-pag-validation-gate), [Anti-Pattern Elimination Verification](23-Ontology.Algorithms#algorithms-anti-pattern-elimination-verification), [Distillation Metrics](23-Ontology.Algorithms#algorithms-distillation-metrics), [Delta Capture](23-Ontology.Algorithms#algorithms-delta-capture), [Plan Phase Verification](23-Ontology.Algorithms#algorithms-plan-phase-verification), [Machine Verdict Derivation](23-Ontology.Algorithms#algorithms-machine-verdict-derivation), [Mode Contract Validation](23-Ontology.Algorithms#algorithms-mode-contract-validation), [Discovery Verification](23-Ontology.Algorithms#algorithms-discovery-verification), [Alignment Cadence](23-Ontology.Algorithms#algorithms-alignment-cadence)

How it is checked

Checked by
the ontology resolution gate, which requires every node, loop stage and grammar ground that names an axis to resolve

Population
Every reasoning node, loop stage and algorithm record that names the axis

Freshness
A verdict stands until the axis list or a record that names an axis changes

Refusal
The gate fails on a node, stage or ground that names an axis that does not exist

Observation
None, because an axis is a category of question, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants a node whose axis does not exist and a staged record whose axis is not its stage's axis, and the bundled records validate clean

Authoritative side
The axis list, which every node, stage and ground that names an axis cites

Depends on
Not answered

Shape it refuses
Not answered

### termination

- Layer: [Evaluative](24-Ontology.Reasoning#reasoning-layer-evaluative)
- Mandatory: always
- Math type: [set-theory](24-Ontology.Reasoning#reasoning-math-type-set-theory)
- Selectable: no

Details

Question
Is it done?

Nodes
[ter-completion](24-Ontology.Reasoning#reasoning-node-ter-completion), [ter-saturation](24-Ontology.Reasoning#reasoning-node-ter-saturation), [ter-diminishing-returns](24-Ontology.Reasoning#reasoning-node-ter-diminishing-returns), [ter-block](24-Ontology.Reasoning#reasoning-node-ter-block), [ter-stop](24-Ontology.Reasoning#reasoning-node-ter-stop), [ter-promotion](24-Ontology.Reasoning#reasoning-node-ter-promotion), [ter-publication](24-Ontology.Reasoning#reasoning-node-ter-publication)

Contracts
[Agent Generation Completion](23-Ontology.Algorithms#algorithms-agent-generation-completion), [First-Time Initiation](23-Ontology.Algorithms#algorithms-first-time-initiation), [Automation Completion Status](23-Ontology.Algorithms#algorithms-automation-completion-status), [Completion Truthfulness](23-Ontology.Algorithms#algorithms-completion-truthfulness), [Explicit Termination](23-Ontology.Algorithms#algorithms-explicit-termination), [Early Success Exit](23-Ontology.Algorithms#algorithms-early-success-exit), [Iteration Bound](23-Ontology.Algorithms#algorithms-iteration-bound), [Validation Gate](23-Ontology.Algorithms#algorithms-validation-gate), [Coverage Completion](23-Ontology.Algorithms#algorithms-coverage-completion), [PAG Well-Formedness Validation](23-Ontology.Algorithms#algorithms-pag-well-formedness-validation), [Completion Truthfulness](23-Ontology.Algorithms#algorithms-pattern-distillation-completion-truthfulness), [Phase Close Gate](23-Ontology.Algorithms#algorithms-phase-close-gate), [Bounded Cascade Termination](23-Ontology.Algorithms#algorithms-bounded-cascade-termination), [Taxonomy Completion](23-Ontology.Algorithms#algorithms-taxonomy-completion)

How it is checked

Checked by
the ontology resolution gate, which requires every node, loop stage and grammar ground that names an axis to resolve

Population
Every reasoning node, loop stage and algorithm record that names the axis

Freshness
A verdict stands until the axis list or a record that names an axis changes

Refusal
The gate fails on a node, stage or ground that names an axis that does not exist

Observation
None, because an axis is a category of question, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants a node whose axis does not exist and a staged record whose axis is not its stage's axis, and the bundled records validate clean

Authoritative side
The axis list, which every node, stage and ground that names an axis cites

Depends on
Not answered

Shape it refuses
Not answered

## The nodes

Every node on the axes is listed with the concept it resolves to, the question it asks, the math type it yields, the shape of its answer, its decision test and its role, and the surfaces and contracts that ground themselves in it.

### Identity

- Axis: [ontology](24-Ontology.Reasoning#reasoning-axis-ontology)
- Math type: [set-theory](24-Ontology.Reasoning#reasoning-math-type-set-theory)
- Concept: [identity](24-Ontology.Reasoning#reasoning-dimension-identity)

Details

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### Composition

- Axis: [ontology](24-Ontology.Reasoning#reasoning-axis-ontology)
- Math type: [set-theory](24-Ontology.Reasoning#reasoning-math-type-set-theory)
- Concept: [composition](24-Ontology.Reasoning#reasoning-dimension-composition)

Details

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### Structure

- Axis: [ontology](24-Ontology.Reasoning#reasoning-axis-ontology)
- Math type: [algebra](24-Ontology.Reasoning#reasoning-math-type-algebra)
- Concept: [structure](24-Ontology.Reasoning#reasoning-dimension-structure)

Details

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### Relation

- Axis: [ontology](24-Ontology.Reasoning#reasoning-axis-ontology)
- Math type: [graph](24-Ontology.Reasoning#reasoning-math-type-graph)
- Concept: [relation](24-Ontology.Reasoning#reasoning-dimension-relation)

Details

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### Space

- Axis: [ontology](24-Ontology.Reasoning#reasoning-axis-ontology)
- Math type: [topology](24-Ontology.Reasoning#reasoning-math-type-topology)
- Concept: [space](24-Ontology.Reasoning#reasoning-dimension-space)

Details

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### Time

- Axis: [ontology](24-Ontology.Reasoning#reasoning-axis-ontology)
- Math type: [analysis](24-Ontology.Reasoning#reasoning-math-type-analysis)
- Concept: [time](24-Ontology.Reasoning#reasoning-dimension-time)

Details

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### State

- Axis: [ontology](24-Ontology.Reasoning#reasoning-axis-ontology)
- Math type: [set-theory](24-Ontology.Reasoning#reasoning-math-type-set-theory)
- Concept: [state](24-Ontology.Reasoning#reasoning-dimension-state)

Details

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### Change

- Axis: [ontology](24-Ontology.Reasoning#reasoning-axis-ontology)
- Math type: [analysis](24-Ontology.Reasoning#reasoning-math-type-analysis)
- Concept: [change](24-Ontology.Reasoning#reasoning-dimension-change)

Details

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### Behavior

- Axis: [ontology](24-Ontology.Reasoning#reasoning-axis-ontology)
- Math type: [dynamical-systems](24-Ontology.Reasoning#reasoning-math-type-dynamical-systems)
- Concept: [behavior](24-Ontology.Reasoning#reasoning-dimension-behavior)

Details

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### Function

- Axis: [ontology](24-Ontology.Reasoning#reasoning-axis-ontology)
- Math type: [analysis](24-Ontology.Reasoning#reasoning-math-type-analysis)
- Concept: [function](24-Ontology.Reasoning#reasoning-dimension-function)

Details

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### Cause

- Axis: [ontology](24-Ontology.Reasoning#reasoning-axis-ontology)
- Math type: [analysis](24-Ontology.Reasoning#reasoning-math-type-analysis)
- Concept: [cause](24-Ontology.Reasoning#reasoning-dimension-cause)

Details

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### Meaning

- Axis: [ontology](24-Ontology.Reasoning#reasoning-axis-ontology)
- Math type: [logic](24-Ontology.Reasoning#reasoning-math-type-logic)
- Concept: [meaning](24-Ontology.Reasoning#reasoning-dimension-meaning)

Details

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### Scale

- Axis: [ontology](24-Ontology.Reasoning#reasoning-axis-ontology)
- Math type: [topology](24-Ontology.Reasoning#reasoning-math-type-topology)
- Concept: [scale](24-Ontology.Reasoning#reasoning-dimension-scale)

Details

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### Probability

- Axis: [ontology](24-Ontology.Reasoning#reasoning-axis-ontology)
- Math type: [probability](24-Ontology.Reasoning#reasoning-math-type-probability)
- Concept: [probability](24-Ontology.Reasoning#reasoning-dimension-probability)

Details

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### Novelty

- Axis: [ontology](24-Ontology.Reasoning#reasoning-axis-ontology)
- Math type: [probability](24-Ontology.Reasoning#reasoning-math-type-probability)
- Concept: [novelty](24-Ontology.Reasoning#reasoning-dimension-novelty)

Details

Grounded by
[Concrete-vs-Abstract Responsibility Split](23-Ontology.Algorithms#algorithms-concrete-vs-abstract-responsibility-split)

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### Structural Analysis

- Axis: [analysis](24-Ontology.Reasoning#reasoning-axis-analysis)
- Math type: [algebra](24-Ontology.Reasoning#reasoning-math-type-algebra)
- Concept: [structural](24-Ontology.Reasoning#reasoning-lens-structure)

Details

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### Temporal Analysis

- Axis: [analysis](24-Ontology.Reasoning#reasoning-axis-analysis)
- Math type: [analysis](24-Ontology.Reasoning#reasoning-math-type-analysis)
- Concept: [temporal](24-Ontology.Reasoning#reasoning-lens-time)

Details

Grounded by
[Temporal Coupling Detection](23-Ontology.Algorithms#algorithms-temporal-coupling-detection)

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### Spatial Analysis

- Axis: [analysis](24-Ontology.Reasoning#reasoning-axis-analysis)
- Math type: [topology](24-Ontology.Reasoning#reasoning-math-type-topology)
- Concept: [spatial](24-Ontology.Reasoning#reasoning-lens-space)

Details

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### Statistical Analysis

- Axis: [analysis](24-Ontology.Reasoning#reasoning-axis-analysis)
- Math type: [probability](24-Ontology.Reasoning#reasoning-math-type-probability)
- Concept: [statistical](24-Ontology.Reasoning#reasoning-lens-statistical)

Details

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### Frequency Analysis

- Axis: [analysis](24-Ontology.Reasoning#reasoning-axis-analysis)
- Math type: [information-theory](24-Ontology.Reasoning#reasoning-math-type-information-theory)
- Concept: [frequency](24-Ontology.Reasoning#reasoning-lens-frequency)

Details

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### Sequential Analysis

- Axis: [analysis](24-Ontology.Reasoning#reasoning-axis-analysis)
- Math type: [logic](24-Ontology.Reasoning#reasoning-math-type-logic)
- Concept: [sequential](24-Ontology.Reasoning#reasoning-lens-sequential)

Details

Grounded by
[Sequential Chain Duplication](23-Ontology.Algorithms#algorithms-sequential-chain-duplication)

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### Relational Analysis

- Axis: [analysis](24-Ontology.Reasoning#reasoning-axis-analysis)
- Math type: [graph](24-Ontology.Reasoning#reasoning-math-type-graph)
- Concept: [relational](24-Ontology.Reasoning#reasoning-lens-relation)

Details

Grounded by
[Relational Graph Duplication](23-Ontology.Algorithms#algorithms-relational-graph-duplication)

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### Behavioral Analysis

- Axis: [analysis](24-Ontology.Reasoning#reasoning-axis-analysis)
- Math type: [dynamical-systems](24-Ontology.Reasoning#reasoning-math-type-dynamical-systems)
- Concept: [behavioral](24-Ontology.Reasoning#reasoning-lens-behavior)

Details

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### Functional Analysis

- Axis: [analysis](24-Ontology.Reasoning#reasoning-axis-analysis)
- Math type: [analysis](24-Ontology.Reasoning#reasoning-math-type-analysis)
- Concept: [functional](24-Ontology.Reasoning#reasoning-lens-function)

Details

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### Semantic Analysis

- Axis: [analysis](24-Ontology.Reasoning#reasoning-axis-analysis)
- Math type: [logic](24-Ontology.Reasoning#reasoning-math-type-logic)
- Concept: [semantic](24-Ontology.Reasoning#reasoning-lens-meaning)

Details

Grounded by
[Conceptual Duplication Detection](23-Ontology.Algorithms#algorithms-conceptual-duplication-detection)

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### Causal Analysis

- Axis: [analysis](24-Ontology.Reasoning#reasoning-axis-analysis)
- Math type: [analysis](24-Ontology.Reasoning#reasoning-math-type-analysis)
- Concept: [causal](24-Ontology.Reasoning#reasoning-lens-cause)

Details

Grounded by
[Causal Wiring Duplication](23-Ontology.Algorithms#algorithms-causal-wiring-duplication)

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### Predictive Analysis

- Axis: [analysis](24-Ontology.Reasoning#reasoning-axis-analysis)
- Math type: [probability](24-Ontology.Reasoning#reasoning-math-type-probability)
- Concept: [predictive](24-Ontology.Reasoning#reasoning-lens-prediction)

Details

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### Anomaly Analysis

- Axis: [analysis](24-Ontology.Reasoning#reasoning-axis-analysis)
- Math type: [probability](24-Ontology.Reasoning#reasoning-math-type-probability)
- Concept: [anomaly](24-Ontology.Reasoning#reasoning-lens-anomaly)

Details

Grounded by
[Anomaly Outlier Detection](23-Ontology.Algorithms#algorithms-anomaly-outlier-detection)

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### Evolutionary Analysis

- Axis: [analysis](24-Ontology.Reasoning#reasoning-axis-analysis)
- Math type: [dynamical-systems](24-Ontology.Reasoning#reasoning-math-type-dynamical-systems)
- Concept: [evolutionary](24-Ontology.Reasoning#reasoning-lens-change)

Details

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### Fractal Analysis

- Axis: [analysis](24-Ontology.Reasoning#reasoning-axis-analysis)
- Math type: [topology](24-Ontology.Reasoning#reasoning-math-type-topology)
- Concept: [fractal](24-Ontology.Reasoning#reasoning-lens-fractal)

Details

Grounded by
[Fractal Scale Duplication](23-Ontology.Algorithms#algorithms-fractal-scale-duplication)

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### Observation

- Axis: [reasoning](24-Ontology.Reasoning#reasoning-axis-reasoning)
- Math type: [set-theory](24-Ontology.Reasoning#reasoning-math-type-set-theory)
- Concept: [observation](24-Ontology.Reasoning#reasoning-mode-observation)

Details

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### Description

- Axis: [reasoning](24-Ontology.Reasoning#reasoning-axis-reasoning)
- Math type: [logic](24-Ontology.Reasoning#reasoning-math-type-logic)
- Concept: [description](24-Ontology.Reasoning#reasoning-mode-description)

Details

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### Comparison

- Axis: [reasoning](24-Ontology.Reasoning#reasoning-axis-reasoning)
- Math type: [logic](24-Ontology.Reasoning#reasoning-math-type-logic)
- Concept: [comparison](24-Ontology.Reasoning#reasoning-mode-comparison)

Details

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### Classification

- Axis: [reasoning](24-Ontology.Reasoning#reasoning-axis-reasoning)
- Math type: [set-theory](24-Ontology.Reasoning#reasoning-math-type-set-theory)
- Concept: [classification](24-Ontology.Reasoning#reasoning-mode-classification)

Details

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### Explanation

- Axis: [reasoning](24-Ontology.Reasoning#reasoning-axis-reasoning)
- Math type: [analysis](24-Ontology.Reasoning#reasoning-math-type-analysis)
- Concept: [explanation](24-Ontology.Reasoning#reasoning-mode-explanation)

Details

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### Prediction

- Axis: [reasoning](24-Ontology.Reasoning#reasoning-axis-reasoning)
- Math type: [probability](24-Ontology.Reasoning#reasoning-math-type-probability)
- Concept: [prediction](24-Ontology.Reasoning#reasoning-mode-prediction)

Details

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### Intervention

- Axis: [reasoning](24-Ontology.Reasoning#reasoning-axis-reasoning)
- Math type: [analysis](24-Ontology.Reasoning#reasoning-math-type-analysis)
- Concept: [intervention](24-Ontology.Reasoning#reasoning-mode-intervention)

Details

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### Creation

- Axis: [reasoning](24-Ontology.Reasoning#reasoning-axis-reasoning)
- Math type: [computation](24-Ontology.Reasoning#reasoning-math-type-computation)
- Concept: [creation](24-Ontology.Reasoning#reasoning-mode-creation)

Details

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### Reflection

- Axis: [reasoning](24-Ontology.Reasoning#reasoning-axis-reasoning)
- Math type: [topology](24-Ontology.Reasoning#reasoning-math-type-topology)
- Concept: [reflection](24-Ontology.Reasoning#reasoning-mode-reflection)

Details

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### Symbolic Representation

- Axis: [representation](24-Ontology.Reasoning#reasoning-axis-representation)
- Math type: [algebra](24-Ontology.Reasoning#reasoning-math-type-algebra)
- Concept: [symbolic](24-Ontology.Reasoning#reasoning-representation-symbolic)

Details

Question
Is it encoded as equations or notation?

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### Numerical Representation

- Axis: [representation](24-Ontology.Reasoning#reasoning-axis-representation)
- Math type: [probability](24-Ontology.Reasoning#reasoning-math-type-probability)
- Concept: [numerical](24-Ontology.Reasoning#reasoning-representation-number)

Details

Question
Is it encoded as quantities?

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### Geometric Representation

- Axis: [representation](24-Ontology.Reasoning#reasoning-axis-representation)
- Math type: [topology](24-Ontology.Reasoning#reasoning-math-type-topology)
- Concept: [geometric](24-Ontology.Reasoning#reasoning-representation-geometry)

Details

Question
Is it encoded as shapes or coordinates?

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### Topological Representation

- Axis: [representation](24-Ontology.Reasoning#reasoning-axis-representation)
- Math type: [topology](24-Ontology.Reasoning#reasoning-math-type-topology)
- Concept: [topological](24-Ontology.Reasoning#reasoning-representation-topology)

Details

Question
Is it encoded as connectivity or continuity?

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### Information-Theoretic Representation

- Axis: [representation](24-Ontology.Reasoning#reasoning-axis-representation)
- Math type: [information-theory](24-Ontology.Reasoning#reasoning-math-type-information-theory)
- Concept: [information-theoretic](24-Ontology.Reasoning#reasoning-representation-information-theory)

Details

Question
Is it encoded as entropy or compression?

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### Probabilistic Representation

- Axis: [representation](24-Ontology.Reasoning#reasoning-axis-representation)
- Math type: [probability](24-Ontology.Reasoning#reasoning-math-type-probability)
- Concept: [probabilistic](24-Ontology.Reasoning#reasoning-representation-probability)

Details

Question
Is it encoded as distributions?

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### Dynamical Representation

- Axis: [representation](24-Ontology.Reasoning#reasoning-axis-representation)
- Math type: [dynamical-systems](24-Ontology.Reasoning#reasoning-math-type-dynamical-systems)
- Concept: [dynamical](24-Ontology.Reasoning#reasoning-representation-dynamical-systems)

Details

Question
Is it encoded as state transitions?

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### Computational Representation

- Axis: [representation](24-Ontology.Reasoning#reasoning-axis-representation)
- Math type: [computation](24-Ontology.Reasoning#reasoning-math-type-computation)
- Concept: [computational](24-Ontology.Reasoning#reasoning-representation-computation)

Details

Question
Is it encoded as an algorithm?

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### Existence

- Axis: [formalization](24-Ontology.Reasoning#reasoning-axis-formalization)
- Math type: [set-theory](24-Ontology.Reasoning#reasoning-math-type-set-theory)

Details

Question
What object exists?

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### Formal Structure

- Axis: [formalization](24-Ontology.Reasoning#reasoning-axis-formalization)
- Math type: [algebra](24-Ontology.Reasoning#reasoning-math-type-algebra)

Details

Question
What structure holds?

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### Mapping

- Axis: [formalization](24-Ontology.Reasoning#reasoning-axis-formalization)
- Math type: [graph](24-Ontology.Reasoning#reasoning-math-type-graph)

Details

Question
What mapping connects objects?

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### Environment

- Axis: [formalization](24-Ontology.Reasoning#reasoning-axis-formalization)
- Math type: [topology](24-Ontology.Reasoning#reasoning-math-type-topology)

Details

Question
What environment contains them?

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### Transformation

- Axis: [formalization](24-Ontology.Reasoning#reasoning-axis-formalization)
- Math type: [analysis](24-Ontology.Reasoning#reasoning-math-type-analysis)

Details

Question
What operation applies?

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### Invariance

- Axis: [formalization](24-Ontology.Reasoning#reasoning-axis-formalization)
- Math type: [topology](24-Ontology.Reasoning#reasoning-math-type-topology)

Details

Question
What is preserved?

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### Uncertainty

- Axis: [formalization](24-Ontology.Reasoning#reasoning-axis-formalization)
- Math type: [probability](24-Ontology.Reasoning#reasoning-math-type-probability)

Details

Question
What is uncertain?

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### Computability

- Axis: [formalization](24-Ontology.Reasoning#reasoning-axis-formalization)
- Math type: [computation](24-Ontology.Reasoning#reasoning-math-type-computation)

Details

Question
What is computable?

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### Abstraction

- Axis: [formalization](24-Ontology.Reasoning#reasoning-axis-formalization)
- Math type: [topology](24-Ontology.Reasoning#reasoning-math-type-topology)

Details

Question
What generalizes?

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### Emergence

- Axis: [formalization](24-Ontology.Reasoning#reasoning-axis-formalization)
- Math type: [computation](24-Ontology.Reasoning#reasoning-math-type-computation)

Details

Question
What new structure can emerge?

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### Absence

- Axis: [formalization](24-Ontology.Reasoning#reasoning-axis-formalization)
- Math type: [set-theory](24-Ontology.Reasoning#reasoning-math-type-set-theory)

Details

Question
What is absent, and is it distinguished from unknown, omitted and zero?

Answer shape
set

Decision test
every absence a later check must distinguish is represented as its own value

Grounded by
[SLOT](25-Ontology.Grammar#pag-keyword-node-slot)

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### Objective

- Axis: [teleology](24-Ontology.Reasoning#reasoning-axis-teleology)
- Math type: [optimization](24-Ontology.Reasoning#reasoning-math-type-optimization)

Details

Question
What is the objective?

Grounded by
[META](25-Ontology.Grammar#pag-keyword-meta-meta), [USE](25-Ontology.Grammar#pag-keyword-meta-use), [TEMPLATE](25-Ontology.Grammar#pag-keyword-meta-template), [CUE](25-Ontology.Grammar#pag-keyword-meta-cue), [PURPOSE](25-Ontology.Grammar#pag-keyword-meta-purpose), [meta_block](25-Ontology.Grammar#pag-production-meta-block), [meta_field](25-Ontology.Grammar#pag-production-meta-field), [node_meta_tag](25-Ontology.Grammar#pag-production-node-meta-tag)

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### Branch Utility

- Axis: [teleology](24-Ontology.Reasoning#reasoning-axis-teleology)
- Math type: [optimization](24-Ontology.Reasoning#reasoning-math-type-optimization)

Details

Question
How much does this advance the objective?

Answer shape
number

Grounded by
[PRIORITY](25-Ontology.Grammar#pag-keyword-priority-queue-priority)

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### Branch Cost

- Axis: [teleology](24-Ontology.Reasoning#reasoning-axis-teleology)
- Math type: [optimization](24-Ontology.Reasoning#reasoning-math-type-optimization)

Details

Question
What does this cost?

Answer shape
number

Grounded by
[PRIORITY](25-Ontology.Grammar#pag-keyword-priority-queue-priority)

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### Branch Priority

- Axis: [teleology](24-Ontology.Reasoning#reasoning-axis-teleology)
- Math type: [optimization](24-Ontology.Reasoning#reasoning-math-type-optimization)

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
[Adaptive Phase Boundary](23-Ontology.Algorithms#algorithms-adaptive-phase-boundary), [Automation Priority Ordering](23-Ontology.Algorithms#algorithms-automation-priority-ordering), [Developer Decision Gate](23-Ontology.Algorithms#algorithms-developer-decision-gate), [Teleological Intent Gate](23-Ontology.Algorithms#algorithms-teleological-intent-gate), [Severity Assignment](23-Ontology.Algorithms#algorithms-severity-assignment), [Severity Failure Routing](23-Ontology.Algorithms#algorithms-severity-failure-routing), [Severity-Ordered Remediation](23-Ontology.Algorithms#algorithms-severity-ordered-remediation), [Coverage Risk Prioritization](23-Ontology.Algorithms#algorithms-coverage-risk-prioritization), [Anti-Pattern Priority Matrix](23-Ontology.Algorithms#algorithms-anti-pattern-priority-matrix), [Reshape Risk Priority](23-Ontology.Algorithms#algorithms-reshape-risk-priority), [Vocabulary Admission Gate](23-Ontology.Algorithms#algorithms-vocabulary-admission-gate), [RANK](25-Ontology.Grammar#pag-keyword-action-rank), [PRIORITY_QUEUE](25-Ontology.Grammar#pag-keyword-priority-queue-priority-queue), [PEEK](25-Ontology.Grammar#pag-keyword-priority-queue-peek), [REQUEST_DECISION](25-Ontology.Grammar#pag-keyword-semantic-operation-request-decision), [priority_queue_declaration](25-Ontology.Grammar#pag-production-priority-queue-declaration)

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### Evidence

- Axis: [verification](24-Ontology.Reasoning#reasoning-axis-verification)
- Math type: [set-theory](24-Ontology.Reasoning#reasoning-math-type-set-theory)

Details

Question
What evidence supports this?

Answer shape
set

Decision test
the evidence set is non-empty

Role
both

Grounded by
[semantic-correctness](24-Ontology.Reasoning#reasoning-test-surface-semantic-correctness), [functional-correctness](24-Ontology.Reasoning#reasoning-test-surface-functional-correctness), [state-correctness](24-Ontology.Reasoning#reasoning-test-surface-state-correctness), [interface-correctness](24-Ontology.Reasoning#reasoning-test-surface-interface-correctness), [interaction-correctness](24-Ontology.Reasoning#reasoning-test-surface-interaction-correctness), [temporal-correctness](24-Ontology.Reasoning#reasoning-test-surface-temporal-correctness), [concurrency-correctness](24-Ontology.Reasoning#reasoning-test-surface-concurrency-correctness), [memory-correctness](24-Ontology.Reasoning#reasoning-test-surface-memory-correctness), [resource-correctness](24-Ontology.Reasoning#reasoning-test-surface-resource-correctness), [performance-correctness](24-Ontology.Reasoning#reasoning-test-surface-performance-correctness), [reliability-correctness](24-Ontology.Reasoning#reasoning-test-surface-reliability-correctness), [availability-correctness](24-Ontology.Reasoning#reasoning-test-surface-availability-correctness), [consistency-correctness](24-Ontology.Reasoning#reasoning-test-surface-consistency-correctness), [data-correctness](24-Ontology.Reasoning#reasoning-test-surface-data-correctness), [numerical-correctness](24-Ontology.Reasoning#reasoning-test-surface-numerical-correctness), [security-correctness](24-Ontology.Reasoning#reasoning-test-surface-security-correctness), [determinism-correctness](24-Ontology.Reasoning#reasoning-test-surface-determinism-correctness), [protocol-correctness](24-Ontology.Reasoning#reasoning-test-surface-protocol-correctness), [configuration-correctness](24-Ontology.Reasoning#reasoning-test-surface-configuration-correctness), [observability-correctness](24-Ontology.Reasoning#reasoning-test-surface-observability-correctness), [Evidence Grounding Validation](23-Ontology.Algorithms#algorithms-evidence-grounding-validation), [Workflow Validation Gate](23-Ontology.Algorithms#algorithms-workflow-validation-gate), [Additive Debt Gate](23-Ontology.Algorithms#algorithms-additive-debt-gate), [Zero-Duplication Verification](23-Ontology.Algorithms#algorithms-zero-duplication-verification), [Evidence-Based Claim Verification](23-Ontology.Algorithms#algorithms-evidence-based-claim-verification), [Verification Execution](23-Ontology.Algorithms#algorithms-verification-execution), [Reverification Gate](23-Ontology.Algorithms#algorithms-reverification-gate), [Evidence-Gated Claim Verification](23-Ontology.Algorithms#algorithms-evidence-gated-claim-verification), [Environment Capability Verification](23-Ontology.Algorithms#algorithms-environment-capability-verification), [Recursive Self-Verification](23-Ontology.Algorithms#algorithms-recursive-self-verification), [Evidence Verdict](23-Ontology.Algorithms#algorithms-evidence-verdict), [PAG Handoff Gate](23-Ontology.Algorithms#algorithms-pag-validation-gate), [Anti-Pattern Elimination Verification](23-Ontology.Algorithms#algorithms-anti-pattern-elimination-verification), [Plan Phase Verification](23-Ontology.Algorithms#algorithms-plan-phase-verification), [Machine Verdict Derivation](23-Ontology.Algorithms#algorithms-machine-verdict-derivation), [Mode Contract Validation](23-Ontology.Algorithms#algorithms-mode-contract-validation), [Discovery Verification](23-Ontology.Algorithms#algorithms-discovery-verification), [VALIDATE](25-Ontology.Grammar#pag-keyword-action-validate), [VERIFY](25-Ontology.Grammar#pag-keyword-action-verify), [REPORT](25-Ontology.Grammar#pag-keyword-action-report), [EVIDENCE](25-Ontology.Grammar#pag-keyword-action-evidence), [ASSERT](25-Ontology.Grammar#pag-keyword-validation-assert), [REQUIRE](25-Ontology.Grammar#pag-keyword-validation-require), [CHECK](25-Ontology.Grammar#pag-keyword-validation-check), [RULE_ID](25-Ontology.Grammar#pag-keyword-validation-rule-id), [VERDICT](25-Ontology.Grammar#pag-keyword-report-verdict), [VALIDATE_ARTIFACT](25-Ontology.Grammar#pag-keyword-semantic-operation-validate-artifact), [handoff_gate](25-Ontology.Grammar#pag-production-handoff-gate), [check_line](25-Ontology.Grammar#pag-production-check-line), [check_marker](25-Ontology.Grammar#pag-production-check-marker), [report_block](25-Ontology.Grammar#pag-production-report-block)

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### Ground Truth

- Axis: [verification](24-Ontology.Reasoning#reasoning-axis-verification)
- Math type: [logic](24-Ontology.Reasoning#reasoning-math-type-logic)

Details

Question
Is it true against reality, not merely coherent?

Grounded by
[semantic-correctness](24-Ontology.Reasoning#reasoning-test-surface-semantic-correctness), [functional-correctness](24-Ontology.Reasoning#reasoning-test-surface-functional-correctness), [state-correctness](24-Ontology.Reasoning#reasoning-test-surface-state-correctness), [interface-correctness](24-Ontology.Reasoning#reasoning-test-surface-interface-correctness), [interaction-correctness](24-Ontology.Reasoning#reasoning-test-surface-interaction-correctness), [temporal-correctness](24-Ontology.Reasoning#reasoning-test-surface-temporal-correctness), [concurrency-correctness](24-Ontology.Reasoning#reasoning-test-surface-concurrency-correctness), [memory-correctness](24-Ontology.Reasoning#reasoning-test-surface-memory-correctness), [resource-correctness](24-Ontology.Reasoning#reasoning-test-surface-resource-correctness), [performance-correctness](24-Ontology.Reasoning#reasoning-test-surface-performance-correctness), [reliability-correctness](24-Ontology.Reasoning#reasoning-test-surface-reliability-correctness), [availability-correctness](24-Ontology.Reasoning#reasoning-test-surface-availability-correctness), [consistency-correctness](24-Ontology.Reasoning#reasoning-test-surface-consistency-correctness), [data-correctness](24-Ontology.Reasoning#reasoning-test-surface-data-correctness), [numerical-correctness](24-Ontology.Reasoning#reasoning-test-surface-numerical-correctness), [security-correctness](24-Ontology.Reasoning#reasoning-test-surface-security-correctness), [determinism-correctness](24-Ontology.Reasoning#reasoning-test-surface-determinism-correctness), [protocol-correctness](24-Ontology.Reasoning#reasoning-test-surface-protocol-correctness), [configuration-correctness](24-Ontology.Reasoning#reasoning-test-surface-configuration-correctness), [observability-correctness](24-Ontology.Reasoning#reasoning-test-surface-observability-correctness), [TRUST](25-Ontology.Grammar#pag-keyword-meta-trust)

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### Refutation Condition

- Axis: [verification](24-Ontology.Reasoning#reasoning-axis-verification)
- Math type: [logic](24-Ontology.Reasoning#reasoning-math-type-logic)

Details

Question
What would refute it?

Grounded by
[OBJECTOR](25-Ontology.Grammar#pag-keyword-invariant-objector), [invariant_record](25-Ontology.Grammar#pag-production-invariant-record)

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### Confidence

- Axis: [verification](24-Ontology.Reasoning#reasoning-axis-verification)
- Math type: [probability](24-Ontology.Reasoning#reasoning-math-type-probability)

Details

Question
How confident is it, and is that enough?

Answer shape
number[0,1]

Decision test
confidence is at or above the threshold

Grounded by
[UNKNOWN](25-Ontology.Grammar#pag-keyword-validation-unknown), [verdict](25-Ontology.Grammar#pag-production-verdict)

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### Support Against Refutation

- Axis: [verification](24-Ontology.Reasoning#reasoning-axis-verification)
- Math type: [logic](24-Ontology.Reasoning#reasoning-math-type-logic)

Details

Question
Does refutation outweigh support?

Grounded by
[REFUTES](25-Ontology.Grammar#pag-keyword-coordination-refutes), [RESULT](25-Ontology.Grammar#pag-keyword-validation-result), [REPAIR](25-Ontology.Grammar#pag-keyword-validation-repair), [result_line](25-Ontology.Grammar#pag-production-result-line), [repair_edge](25-Ontology.Grammar#pag-production-repair-edge)

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### Population

- Axis: [verification](24-Ontology.Reasoning#reasoning-axis-verification)
- Math type: [set-theory](24-Ontology.Reasoning#reasoning-math-type-set-theory)

Details

Question
Over what set was this checked?

Answer shape
ratio

Decision test
the declared population is non-empty and every member is measured or named absent

Role
both

Grounded by
[PAG Handoff Gate](23-Ontology.Algorithms#algorithms-pag-validation-gate), [POPULATION](25-Ontology.Grammar#pag-keyword-validation-population), [DOMAIN](25-Ontology.Grammar#pag-keyword-report-domain), [POPULATIONS](25-Ontology.Grammar#pag-keyword-report-populations), [OVER](25-Ontology.Grammar#pag-keyword-invariant-over), [population_clause](25-Ontology.Grammar#pag-production-population-clause), [report_field](25-Ontology.Grammar#pag-production-report-field)

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### Freshness

- Axis: [verification](24-Ontology.Reasoning#reasoning-axis-verification)
- Math type: [information-theory](24-Ontology.Reasoning#reasoning-math-type-information-theory)

Details

Question
Was the read derived after the last relevant mutator?

Answer shape
boolean

Decision test
the fingerprint of the inputs and the code matches the output's declared derivation

Grounded by
[FRESHNESS](25-Ontology.Grammar#pag-keyword-validation-freshness), [INPUTS](25-Ontology.Grammar#pag-keyword-report-inputs), [CODE](25-Ontology.Grammar#pag-keyword-report-code), [OUTPUT](25-Ontology.Grammar#pag-keyword-report-output), [freshness_clause](25-Ontology.Grammar#pag-production-freshness-clause), [report_field](25-Ontology.Grammar#pag-production-report-field)

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### Standing

- Axis: [verification](24-Ontology.Reasoning#reasoning-axis-verification)
- Math type: [logic](24-Ontology.Reasoning#reasoning-math-type-logic)

Details

Question
Did the read set move beneath the verdict?

Answer shape
boolean

Decision test
the moved set is empty

Grounded by
[PAG Handoff Gate](23-Ontology.Algorithms#algorithms-pag-validation-gate), [STANDING](25-Ontology.Grammar#pag-keyword-validation-standing), [standing_line](25-Ontology.Grammar#pag-production-standing-line)

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### Refusal

- Axis: [verification](24-Ontology.Reasoning#reasoning-axis-verification)
- Math type: [set-theory](24-Ontology.Reasoning#reasoning-math-type-set-theory)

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
[PAG Handoff Gate](23-Ontology.Algorithms#algorithms-pag-validation-gate), [DELETE](25-Ontology.Grammar#pag-keyword-action-delete), [MOVE](25-Ontology.Grammar#pag-keyword-action-move), [FAIL](25-Ontology.Grammar#pag-keyword-action-fail), [REFUSE](25-Ontology.Grammar#pag-keyword-validation-refuse), [REFUSALS](25-Ontology.Grammar#pag-keyword-report-refusals), [PERSIST_ARTIFACT](25-Ontology.Grammar#pag-keyword-semantic-operation-persist-artifact), [refusal_line](25-Ontology.Grammar#pag-production-refusal-line)

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### Located Observation

- Axis: [verification](24-Ontology.Reasoning#reasoning-axis-verification)
- Math type: [set-theory](24-Ontology.Reasoning#reasoning-math-type-set-theory)

Details

Question
Does the observation locate a failure, or is an absence of failures read as proof?

Answer shape
set

Decision test
every observed location is reported as located, and no observed absence is reported as verified

Grounded by
[OBSERVED](25-Ontology.Grammar#pag-keyword-report-observed), [report_field](25-Ontology.Grammar#pag-production-report-field)

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### Completion

- Axis: [termination](24-Ontology.Reasoning#reasoning-axis-termination)
- Math type: [set-theory](24-Ontology.Reasoning#reasoning-math-type-set-theory)

Details

Question
Is every task done?

Answer shape
boolean

Decision test
every task is done

Role
completion-marker

Grounded by
[RETURN](25-Ontology.Grammar#pag-keyword-action-return), [FINALIZE](25-Ontology.Grammar#pag-keyword-action-finalize), [COMPLETION](25-Ontology.Grammar#pag-keyword-report-completion)

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### Saturation

- Axis: [termination](24-Ontology.Reasoning#reasoning-axis-termination)
- Math type: [set-theory](24-Ontology.Reasoning#reasoning-math-type-set-theory)

Details

Question
Is nothing left to resolve?

Answer shape
boolean

Decision test
no open items remain

Role
both

Grounded by
[COMPLETION](25-Ontology.Grammar#pag-keyword-report-completion)

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### Diminishing Returns

- Axis: [termination](24-Ontology.Reasoning#reasoning-axis-termination)
- Math type: [dynamical-systems](24-Ontology.Reasoning#reasoning-math-type-dynamical-systems)

Details

Question
Has progress stopped increasing?

Answer shape
counter

Decision test
progress is unchanged across a bounded window

Role
injection-gate

Grounded by
[RETRY](25-Ontology.Grammar#pag-keyword-coordination-retry), [RECURSION_LIMIT](25-Ontology.Grammar#pag-keyword-meta-recursion-limit)

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### Blocked Run

- Axis: [termination](24-Ontology.Reasoning#reasoning-axis-termination)
- Math type: [logic](24-Ontology.Reasoning#reasoning-math-type-logic)

Details

Question
Is it blocked on external input?

Answer shape
boolean

Grounded by
[PAG Handoff Gate](23-Ontology.Algorithms#algorithms-pag-validation-gate), [WAIT](25-Ontology.Grammar#pag-keyword-action-wait), [AWAIT](25-Ontology.Grammar#pag-keyword-coordination-await), [WAIT](25-Ontology.Grammar#pag-keyword-coordination-wait), [UNKNOWN](25-Ontology.Grammar#pag-keyword-validation-unknown), [BLOCKED](25-Ontology.Grammar#pag-keyword-validation-blocked), [RESULT](25-Ontology.Grammar#pag-keyword-validation-result), [UNRESOLVED](25-Ontology.Grammar#pag-keyword-report-unresolved), [result_line](25-Ontology.Grammar#pag-production-result-line), [wait_statement](25-Ontology.Grammar#pag-production-wait-statement)

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### Stop Condition

- Axis: [termination](24-Ontology.Reasoning#reasoning-axis-termination)
- Math type: [optimization](24-Ontology.Reasoning#reasoning-math-type-optimization)

Details

Question
Do saturation, completion and verification all hold, or is the run blocked?

Answer shape
boolean

Decision test
saturation, completion and verification all hold, or ter-block holds

Role
completion-marker

Grounded by
[Agent Generation Completion](23-Ontology.Algorithms#algorithms-agent-generation-completion), [First-Time Initiation](23-Ontology.Algorithms#algorithms-first-time-initiation), [Automation Completion Status](23-Ontology.Algorithms#algorithms-automation-completion-status), [Completion Truthfulness](23-Ontology.Algorithms#algorithms-completion-truthfulness), [Explicit Termination](23-Ontology.Algorithms#algorithms-explicit-termination), [Iteration Bound](23-Ontology.Algorithms#algorithms-iteration-bound), [Validation Gate](23-Ontology.Algorithms#algorithms-validation-gate), [Coverage Completion](23-Ontology.Algorithms#algorithms-coverage-completion), [Completion Truthfulness](23-Ontology.Algorithms#algorithms-pattern-distillation-completion-truthfulness), [Phase Close Gate](23-Ontology.Algorithms#algorithms-phase-close-gate), [Bounded Cascade Termination](23-Ontology.Algorithms#algorithms-bounded-cascade-termination), [Taxonomy Completion](23-Ontology.Algorithms#algorithms-taxonomy-completion), [EXIT](25-Ontology.Grammar#pag-keyword-action-exit), [STOP](25-Ontology.Grammar#pag-keyword-control-flow-stop), [HANDOFF](25-Ontology.Grammar#pag-keyword-validation-handoff), [GATE](25-Ontology.Grammar#pag-keyword-validation-gate), [COMPLETION](25-Ontology.Grammar#pag-keyword-report-completion), [report_field](25-Ontology.Grammar#pag-production-report-field)

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### Promotion

- Axis: [termination](24-Ontology.Reasoning#reasoning-axis-termination)
- Math type: [set-theory](24-Ontology.Reasoning#reasoning-math-type-set-theory)

Details

Question
Is the candidate promoted, or only produced?

Answer shape
boolean

Decision test
a clean verdict precedes the move into accepted state

Grounded by
[BACKUP](25-Ontology.Grammar#pag-keyword-action-backup), [RESTORE](25-Ontology.Grammar#pag-keyword-action-restore), [PROMOTE](25-Ontology.Grammar#pag-keyword-validation-promote)

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

### Publication

- Axis: [termination](24-Ontology.Reasoning#reasoning-axis-termination)
- Math type: [logic](24-Ontology.Reasoning#reasoning-math-type-logic)

Details

Question
Is the boundary to the external system explicit, and who crosses it?

Answer shape
boolean

Decision test
the publication gate names its party

Grounded by
[PUBLISH](25-Ontology.Grammar#pag-keyword-validation-publish), [REQUEST_DECISION](25-Ontology.Grammar#pag-keyword-semantic-operation-request-decision)

How it is checked

Checked by
the structured-document validator, which requires the gate clause each node grounds wherever a document writes, reads, stops or reports

Population
Every structured document whose constructs ground the node

Freshness
A verdict stands until the document, the grammar or the node changes

Refusal
The validator fails a gate that omits the clause the node asks for

Observation
None, because a node is a question a gate asks; the answer comes from the check the gate runs

Evidence
Watched to fire and to accept: a suite plants a check with no evidence, a gate with no population, a write with no refusal and a node with no gate, and validates a well-formed document clean

Authoritative side
The gate clause the node asks for, which every document's gate conforms to

Depends on
Not answered

Shape it refuses
Not answered

## The mathematics

The predicates are typed by these math types, each listed with its contracts and the domains of mathematics it draws on.

### set-theory

Details

Question
What members exist?

Fields
[set-theory](24-Ontology.Reasoning#reasoning-math-domain-set-theory)

Predicate family
membership · cardinality · emptiness

Yields shape
set | boolean | ratio

Contracts
[Evidence-Before-Generation](23-Ontology.Algorithms#algorithms-evidence-before-generation), [Capability Profile](23-Ontology.Algorithms#algorithms-capability-profile), [Scope Extraction](23-Ontology.Algorithms#algorithms-scope-extraction), [Domain Knowledge Base](23-Ontology.Algorithms#algorithms-domain-knowledge-base), [Existing Pattern Extraction](23-Ontology.Algorithms#algorithms-existing-pattern-extraction), [DSL Compliance Loading](23-Ontology.Algorithms#algorithms-dsl-compliance-loading), [Workspace Configuration Discovery](23-Ontology.Algorithms#algorithms-workspace-configuration-discovery), [Smell Taxonomy](23-Ontology.Algorithms#algorithms-smell-taxonomy), [Responsibility Boundary](23-Ontology.Algorithms#algorithms-responsibility-boundary), [Canonical Data](23-Ontology.Algorithms#algorithms-canonical-data), [Self-Description Manifest](23-Ontology.Algorithms#algorithms-self-description-manifest), [Runtime Discovery](23-Ontology.Algorithms#algorithms-runtime-discovery), [Canonical Semantics](23-Ontology.Algorithms#algorithms-canonical-semantics), [Self-Description and Discovery](23-Ontology.Algorithms#algorithms-self-description-and-discovery), [Concept Cluster Extraction](23-Ontology.Algorithms#algorithms-concept-cluster-extraction), [Capability Degradation](23-Ontology.Algorithms#algorithms-capability-degradation), [Automation Opportunity Detection](23-Ontology.Algorithms#algorithms-automation-opportunity-detection), [Capability Disclosure](23-Ontology.Algorithms#algorithms-capability-disclosure), [Detection Registry](23-Ontology.Algorithms#algorithms-detection-registry), [Orientation Stage](23-Ontology.Algorithms#algorithms-orientation-stage), [Authoritative Source Loading](23-Ontology.Algorithms#algorithms-authoritative-source-loading), [Skeptical Context Acquisition](23-Ontology.Algorithms#algorithms-skeptical-context-acquisition), [Explicit Termination](23-Ontology.Algorithms#algorithms-explicit-termination), [Context Initialization](23-Ontology.Algorithms#algorithms-context-initialization), [Early Success Exit](23-Ontology.Algorithms#algorithms-early-success-exit), [Trust Anchor Declaration](23-Ontology.Algorithms#algorithms-trust-anchor-declaration), [Duplicate Disposition Walk](23-Ontology.Algorithms#algorithms-duplicate-disposition-walk), [Lifetime Resolution](23-Ontology.Algorithms#algorithms-lifetime-resolution), [Coverage Workspace](23-Ontology.Algorithms#algorithms-coverage-workspace), [Surface Grid Walk](23-Ontology.Algorithms#algorithms-surface-grid-walk), [PAG Document Declaration](23-Ontology.Algorithms#algorithms-pag-document-declaration), [PAG Keyword Ontology](23-Ontology.Algorithms#algorithms-pag-keyword-ontology), [Analysis Workspace](23-Ontology.Algorithms#algorithms-analysis-workspace), [Registry Baseline](23-Ontology.Algorithms#algorithms-registry-baseline), [Semantic Domain Partitioning](23-Ontology.Algorithms#algorithms-semantic-domain-partitioning), [Cross-Class Pattern Detection](23-Ontology.Algorithms#algorithms-cross-class-pattern-detection), [Temporal Coupling Detection](23-Ontology.Algorithms#algorithms-temporal-coupling-detection), [Profile Compose](23-Ontology.Algorithms#algorithms-profile-compose), [Seed Composition](23-Ontology.Algorithms#algorithms-seed-composition), [Token Source-of-Truth](23-Ontology.Algorithms#algorithms-token-source-of-truth), [Custom Type Registration](23-Ontology.Algorithms#algorithms-custom-type-registration), [Taxonomy Jurisdiction](23-Ontology.Algorithms#algorithms-taxonomy-jurisdiction)

How it is checked

Checked by
the yields check, which holds every algorithm's yields and every node's answer shape within the math type's shapes, the ontology resolution gate over every record that names the math type

Population
Every algorithm record, node, axis and substrate node that names the math type

Freshness
A verdict stands until the math type's shapes or a record that names it changes

Refusal
The gate fails on a yield or answer shape outside the type's shapes, or a reference to a type that does not exist

Observation
None, because a math type is a family of answers, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: one suite plants a node with a dangling math type, another plants an answer shape outside the type's shapes, and the bundled data validates clean

Authoritative side
The math type's shapes, which every yield and answer shape conforms to

Depends on
Not answered

Shape it refuses
Not answered

### logic

Details

Question
Does it hold, and what follows from it?

Fields
[logic](24-Ontology.Reasoning#reasoning-math-domain-logic)

Predicate family
boolean predicate

Yields shape
boolean

Contracts
[Semantic Operation Boundary](23-Ontology.Algorithms#algorithms-semantic-operation-boundary), [Domain Cache Validation](23-Ontology.Algorithms#algorithms-domain-cache-validation), [Principle Extraction](23-Ontology.Algorithms#algorithms-principle-extraction), [Phase Validation Requirement](23-Ontology.Algorithms#algorithms-phase-validation-requirement), [Validation Strategy Composition](23-Ontology.Algorithms#algorithms-validation-strategy-composition), [Semantic Compliance Validation](23-Ontology.Algorithms#algorithms-semantic-compliance-validation), [Algorithmic Embodiment Validation](23-Ontology.Algorithms#algorithms-algorithmic-embodiment-validation), [Agent Generation Completion](23-Ontology.Algorithms#algorithms-agent-generation-completion), [Hybrid Workflow Orchestration](23-Ontology.Algorithms#algorithms-hybrid-workflow-orchestration), [Context Forking Configuration](23-Ontology.Algorithms#algorithms-context-forking-configuration), [Verb-Based Execution Classification](23-Ontology.Algorithms#algorithms-verb-based-execution-classification), [Workflow Type Document Selection](23-Ontology.Algorithms#algorithms-workflow-type-document-selection), [Handoff Signal](23-Ontology.Algorithms#algorithms-handoff-signal), [Orchestrator Action](23-Ontology.Algorithms#algorithms-orchestrator-action), [Workflow Principles Mapping](23-Ontology.Algorithms#algorithms-workflow-principles-mapping), [Workflow Validation Gate](23-Ontology.Algorithms#algorithms-workflow-validation-gate), [Anti-Pattern Inversion](23-Ontology.Algorithms#algorithms-anti-pattern-inversion), [Architecture Smell Record](23-Ontology.Algorithms#algorithms-architecture-smell-record), [Document Truth Alignment](23-Ontology.Algorithms#algorithms-document-truth-alignment), [Interface Contract](23-Ontology.Algorithms#algorithms-interface-contract), [Substitutability](23-Ontology.Algorithms#algorithms-substitutability), [Extension Point](23-Ontology.Algorithms#algorithms-extension-point), [Behavioral Dispatch](23-Ontology.Algorithms#algorithms-behavioral-dispatch), [Port Adapter](23-Ontology.Algorithms#algorithms-port-adapter), [Transaction Boundary](23-Ontology.Algorithms#algorithms-transaction-boundary), [Idempotent Side Effect](23-Ontology.Algorithms#algorithms-idempotent-side-effect), [Deterministic Core](23-Ontology.Algorithms#algorithms-deterministic-core), [Error Boundary](23-Ontology.Algorithms#algorithms-error-boundary), [Cache Correctness](23-Ontology.Algorithms#algorithms-cache-correctness), [Security Policy](23-Ontology.Algorithms#algorithms-security-policy), [Control Plane](23-Ontology.Algorithms#algorithms-control-plane), [Universal Architectural Concern Template](23-Ontology.Algorithms#algorithms-universal-architectural-concern-template), [Consumer Config SSOT](23-Ontology.Algorithms#algorithms-consumer-config-ssot), [Architectural Force Classification](23-Ontology.Algorithms#algorithms-architectural-force-classification), [Conflict and Tension Resolution](23-Ontology.Algorithms#algorithms-conflict-and-tension-resolution), [Violation Detection](23-Ontology.Algorithms#algorithms-violation-detection), [Enforcement Gate](23-Ontology.Algorithms#algorithms-enforcement-gate), [Modular Boundary Compliance](23-Ontology.Algorithms#algorithms-modular-boundary-compliance), [Contract Compatibility](23-Ontology.Algorithms#algorithms-contract-compatibility), [Runtime Extensibility](23-Ontology.Algorithms#algorithms-runtime-extensibility), [Event and Messaging Consistency](23-Ontology.Algorithms#algorithms-event-and-messaging-consistency), [State and Transaction Safety](23-Ontology.Algorithms#algorithms-state-and-transaction-safety), [Correctness Verification](23-Ontology.Algorithms#algorithms-correctness-verification), [Resilience Policy](23-Ontology.Algorithms#algorithms-resilience-policy), [Security Governance](23-Ontology.Algorithms#algorithms-security-governance), [Control Plane Coordination](23-Ontology.Algorithms#algorithms-control-plane-coordination), [Metaprogramming Safety](23-Ontology.Algorithms#algorithms-metaprogramming-safety), [Model Lifecycle Governance](23-Ontology.Algorithms#algorithms-model-lifecycle-governance), [Relationship Schema Validation](23-Ontology.Algorithms#algorithms-relationship-schema-validation), [Constraints Over Shortcuts](23-Ontology.Algorithms#algorithms-no-shortcuts), [Forward Compatibility Over Backward Compatibility](23-Ontology.Algorithms#algorithms-no-backward-compat), [Fail-Fast Over Fallback](23-Ontology.Algorithms#algorithms-no-fallback), [Explicit Removal Over Deprecation](23-Ontology.Algorithms#algorithms-no-deprecation), [Greenfield Over Legacy](23-Ontology.Algorithms#algorithms-no-legacy), [Single-Path Determinism Over Dual-Path](23-Ontology.Algorithms#algorithms-no-dual-path), [Immediacy Over Deferring](23-Ontology.Algorithms#algorithms-no-deferring), [Mandatory Over Optional](23-Ontology.Algorithms#algorithms-no-optional), [Now Over For-Now](23-Ontology.Algorithms#algorithms-no-for-now), [Observed Execution Over Unobserved](23-Ontology.Algorithms#algorithms-no-unobserved), [Compression Over Repetition](23-Ontology.Algorithms#algorithms-no-uncompressed), [Approved Evolution Over Unapproved](23-Ontology.Algorithms#algorithms-no-unapproved), [Enforced Feedback Over Ignored](23-Ontology.Algorithms#algorithms-no-ignored-feedback), [Single Owner Over Shared Ownership](23-Ontology.Algorithms#algorithms-no-shared-ownership), [Bounded Lifetime Over Unbounded](23-Ontology.Algorithms#algorithms-no-unbounded), [Enforced Symmetry Over Asymmetric Lifecycle](23-Ontology.Algorithms#algorithms-no-asymmetric), [Explicit Retention Over Implicit](23-Ontology.Algorithms#algorithms-no-implicit-retention), [Structural Release Over Discipline](23-Ontology.Algorithms#algorithms-no-discipline-release), [Immutable Data Over Mutable State](23-Ontology.Algorithms#algorithms-no-mutable), [Errors As Language Over Silent Errors](23-Ontology.Algorithms#algorithms-no-silent), [Explicit Invalidity Over Hidden](23-Ontology.Algorithms#algorithms-no-hidden-invalidity), [Event Emission Over Parent Callbacks](23-Ontology.Algorithms#algorithms-no-callbacks), [Monotonic Growth Over Retraction](23-Ontology.Algorithms#algorithms-no-retraction), [Semantic Addressing Over Location Addressing](23-Ontology.Algorithms#algorithms-no-location), [Ordinal Time Over Timestamps](23-Ontology.Algorithms#algorithms-no-timestamps), [Homoiconicity Over Separation](23-Ontology.Algorithms#algorithms-no-separation), [Bounded Complexity Over Unlimited](23-Ontology.Algorithms#algorithms-no-unlimited), [Computed Health Over Metric Health](23-Ontology.Algorithms#algorithms-no-metrics), [Secret Store Over Hardcoded Secrets](23-Ontology.Algorithms#algorithms-no-hardcoded-secrets), [Boundary Validation Over Unvalidated Input](23-Ontology.Algorithms#algorithms-no-unvalidated-input), [Least Privilege Over Broad Privilege](23-Ontology.Algorithms#algorithms-no-broad-privilege), [Config Externalization Over Env Fallback](23-Ontology.Algorithms#algorithms-no-env-fallback), [Profile-First Over Unmeasured Optimization](23-Ontology.Algorithms#algorithms-no-unmeasured-optimization), [Rule As Code Over Convention](23-Ontology.Algorithms#algorithms-no-convention-enforcement), [Design By Contract Over Implicit Contract](23-Ontology.Algorithms#algorithms-no-implicit-contract), [Versioned Evolution Over Breaking Change](23-Ontology.Algorithms#algorithms-no-breaking-change), [Schema-Validated Boundary Over Untyped](23-Ontology.Algorithms#algorithms-no-untyped-boundary), [Atomic Boundary Over Partial Commit](23-Ontology.Algorithms#algorithms-no-partial-commit), [Saga Compensation Over Distributed 2PC](23-Ontology.Algorithms#algorithms-no-distributed-2pc), [Async Events Over Synchronous Cross-Boundary](23-Ontology.Algorithms#algorithms-no-sync-cross-boundary), [Observable Signals Over Opaque Runtime](23-Ontology.Algorithms#algorithms-no-opaque-runtime), [Injected Dependency Over Hidden](23-Ontology.Algorithms#algorithms-no-hidden-dependency), [Convention Discovery Over Hardcoded Wiring](23-Ontology.Algorithms#algorithms-no-hardcoded-wiring), [Declarative Config Over Imperative](23-Ontology.Algorithms#algorithms-no-imperative-config), [Anti-Corruption Layer Over Cross-Context Leak](23-Ontology.Algorithms#algorithms-no-leaky-context), [Injected Nondeterminism Over Hidden](23-Ontology.Algorithms#algorithms-no-hidden-nondeterminism), [Pattern By Fit Over Speculative Pattern](23-Ontology.Algorithms#algorithms-no-speculative-pattern), [Runtime-Neutral Automation Boundary](23-Ontology.Algorithms#algorithms-runtime-neutral-automation-boundary), [Intentional Static Separation](23-Ontology.Algorithms#algorithms-intentional-static-separation), [Extension Interface Discovery](23-Ontology.Algorithms#algorithms-extension-interface-discovery), [Performance-Aware Discovery Design](23-Ontology.Algorithms#algorithms-performance-aware-discovery-design), [Dynamic Extension Architecture](23-Ontology.Algorithms#algorithms-dynamic-extension-architecture), [Cache Invalidation Strategy](23-Ontology.Algorithms#algorithms-cache-invalidation-strategy), [Dynamic Failure Isolation](23-Ontology.Algorithms#algorithms-dynamic-failure-isolation), [Measured-vs-Estimated Validation](23-Ontology.Algorithms#algorithms-measured-vs-estimated-validation), [Architecture Validation Before Persistence](23-Ontology.Algorithms#algorithms-architecture-validation-before-persistence), [Automation Completion Status](23-Ontology.Algorithms#algorithms-automation-completion-status), [Runtime-Agnostic Adapter Boundary](23-Ontology.Algorithms#algorithms-runtime-agnostic-adapter-boundary), [Pattern Classification](23-Ontology.Algorithms#algorithms-pattern-classification), [Refactor Intent Classification](23-Ontology.Algorithms#algorithms-refactor-intent-classification), [Architecture Compliance Targeting](23-Ontology.Algorithms#algorithms-architecture-compliance-targeting), [Existing Solution Conflict](23-Ontology.Algorithms#algorithms-existing-solution-conflict), [Additive Debt Gate](23-Ontology.Algorithms#algorithms-additive-debt-gate), [Pattern-Specific Validation](23-Ontology.Algorithms#algorithms-pattern-specific-validation), [Zero-Duplication Verification](23-Ontology.Algorithms#algorithms-zero-duplication-verification), [Completion Truthfulness](23-Ontology.Algorithms#algorithms-completion-truthfulness), [Trust Anchor](23-Ontology.Algorithms#algorithms-trust-anchor), [Intent & Directionality Normalization](23-Ontology.Algorithms#algorithms-intent-directionality-normalization), [Planning Stage](23-Ontology.Algorithms#algorithms-planning-stage), [Principle Activation](23-Ontology.Algorithms#algorithms-principle-activation), [Protocol Semantic Selection](23-Ontology.Algorithms#algorithms-protocol-semantic-selection), [Loop Class Labeling](23-Ontology.Algorithms#algorithms-loop-class-labeling), [Codebase Pattern Enforcement](23-Ontology.Algorithms#algorithms-codebase-pattern-enforcement), [Validator Coverage](23-Ontology.Algorithms#algorithms-validator-coverage), [Structured Observability Context](23-Ontology.Algorithms#algorithms-structured-observability-context), [Cross-Cutting Surface Coverage](23-Ontology.Algorithms#algorithms-cross-cutting-surface-coverage), [Legacy Elimination](23-Ontology.Algorithms#algorithms-legacy-elimination), [Validation Stage](23-Ontology.Algorithms#algorithms-validation-stage), [Semantic Debt Policy](23-Ontology.Algorithms#algorithms-semantic-debt-policy), [Evidence-Based Claim Verification](23-Ontology.Algorithms#algorithms-evidence-based-claim-verification), [Validation Suite Battery](23-Ontology.Algorithms#algorithms-validation-suite-battery), [Verification Execution](23-Ontology.Algorithms#algorithms-verification-execution), [Violation Classification](23-Ontology.Algorithms#algorithms-violation-classification), [Reverification Gate](23-Ontology.Algorithms#algorithms-reverification-gate), [Evidence-Gated Claim Verification](23-Ontology.Algorithms#algorithms-evidence-gated-claim-verification), [Environment Capability Verification](23-Ontology.Algorithms#algorithms-environment-capability-verification), [Behavioral Self-Test](23-Ontology.Algorithms#algorithms-behavioral-self-test), [Adversarial Input Testing](23-Ontology.Algorithms#algorithms-adversarial-input-testing), [Safe Arithmetic Contract](23-Ontology.Algorithms#algorithms-safe-arithmetic-contract), [Invocation Join](23-Ontology.Algorithms#algorithms-invocation-join), [Uncovered Gap Derivation](23-Ontology.Algorithms#algorithms-uncovered-gap-derivation), [Evidence Verdict](23-Ontology.Algorithms#algorithms-evidence-verdict), [Coverage Completion](23-Ontology.Algorithms#algorithms-coverage-completion), [PAG Handoff Gate](23-Ontology.Algorithms#algorithms-pag-validation-gate), [PAG Explicit Control Flow](23-Ontology.Algorithms#algorithms-pag-explicit-control-flow), [PAG Ambiguity Reduction](23-Ontology.Algorithms#algorithms-pag-ambiguity-reduction), [PAG Well-Formedness Validation](23-Ontology.Algorithms#algorithms-pag-well-formedness-validation), [Anti-Pattern Classification](23-Ontology.Algorithms#algorithms-anti-pattern-classification), [Abstraction Boundary Principle](23-Ontology.Algorithms#algorithms-abstraction-boundary-principle), [Base-Class Candidate Selection](23-Ontology.Algorithms#algorithms-base-class-candidate-selection), [Anti-Pattern Elimination Verification](23-Ontology.Algorithms#algorithms-anti-pattern-elimination-verification), [Completion Truthfulness](23-Ontology.Algorithms#algorithms-pattern-distillation-completion-truthfulness), [Delta Capture](23-Ontology.Algorithms#algorithms-delta-capture), [Plan Phase Verification](23-Ontology.Algorithms#algorithms-plan-phase-verification), [Canonical Config Resolution](23-Ontology.Algorithms#algorithms-canonical-config-resolution), [Machine Verdict Derivation](23-Ontology.Algorithms#algorithms-machine-verdict-derivation), [Mode Contract Validation](23-Ontology.Algorithms#algorithms-mode-contract-validation), [Type-Keyed Appearance](23-Ontology.Algorithms#algorithms-type-keyed-appearance), [Concern Classification](23-Ontology.Algorithms#algorithms-concern-classification), [Discovery Verification](23-Ontology.Algorithms#algorithms-discovery-verification), [Taxonomy Completion](23-Ontology.Algorithms#algorithms-taxonomy-completion), [Container Ladder](23-Ontology.Algorithms#algorithms-container-ladder), [Export Triage Ladder](23-Ontology.Algorithms#algorithms-export-triage-ladder), [Alignment Cadence](23-Ontology.Algorithms#algorithms-alignment-cadence)

How it is checked

Checked by
the yields check, which holds every algorithm's yields and every node's answer shape within the math type's shapes, the ontology resolution gate over every record that names the math type

Population
Every algorithm record, node, axis and substrate node that names the math type

Freshness
A verdict stands until the math type's shapes or a record that names it changes

Refusal
The gate fails on a yield or answer shape outside the type's shapes, or a reference to a type that does not exist

Observation
None, because a math type is a family of answers, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: one suite plants a node with a dangling math type, another plants an answer shape outside the type's shapes, and the bundled data validates clean

Authoritative side
The math type's shapes, which every yield and answer shape conforms to

Depends on
Not answered

Shape it refuses
Not answered

### graph

Details

Question
What connects what?

Fields
[category-theory](24-Ontology.Reasoning#reasoning-math-domain-category-theory)

Predicate family
reachability · coverage · degree

Yields shape
edge-list

Contracts
[Four-Dimensional Agent Graph](23-Ontology.Algorithms#algorithms-four-dimensional-agent-graph), [Anti-Pattern Relationship Record](23-Ontology.Algorithms#algorithms-anti-pattern-relationship-record), [Coupling Control](23-Ontology.Algorithms#algorithms-coupling-control), [Observability Trace](23-Ontology.Algorithms#algorithms-observability-trace), [Causality Ordering](23-Ontology.Algorithms#algorithms-causality-ordering), [Finite State Machine](23-Ontology.Algorithms#algorithms-finite-state-machine), [Statecharts](23-Ontology.Algorithms#algorithms-statecharts), [Petri Nets](23-Ontology.Algorithms#algorithms-petri-nets), [Architectural Relationship Record](23-Ontology.Algorithms#algorithms-architectural-relationship-record), [Architecture Knowledge Graph](23-Ontology.Algorithms#algorithms-architecture-knowledge-graph), [Dependency Closure](23-Ontology.Algorithms#algorithms-dependency-closure), [Reinforcement Propagation](23-Ontology.Algorithms#algorithms-reinforcement-propagation), [Observability and Auditability](23-Ontology.Algorithms#algorithms-observability-and-auditability), [Migration Action Mapping](23-Ontology.Algorithms#algorithms-migration-action-mapping), [Phase Decomposition](23-Ontology.Algorithms#algorithms-phase-decomposition), [Four-Dimensional Phase Graph](23-Ontology.Algorithms#algorithms-four-dimensional-phase-graph), [Dependency Linearization](23-Ontology.Algorithms#algorithms-dependency-linearization), [Ripple Chain Analysis](23-Ontology.Algorithms#algorithms-ripple-chain-analysis), [PAG Node Decomposition](23-Ontology.Algorithms#algorithms-pag-node-decomposition), [PAG Structure Declaration](23-Ontology.Algorithms#algorithms-pag-coordination-construct), [Relational Graph Duplication](23-Ontology.Algorithms#algorithms-relational-graph-duplication), [Causal Wiring Duplication](23-Ontology.Algorithms#algorithms-causal-wiring-duplication), [Stage Ordering](23-Ontology.Algorithms#algorithms-stage-ordering), [Path Role Walk](23-Ontology.Algorithms#algorithms-path-role-walk)

How it is checked

Checked by
the yields check, which holds every algorithm's yields and every node's answer shape within the math type's shapes, the ontology resolution gate over every record that names the math type

Population
Every algorithm record, node, axis and substrate node that names the math type

Freshness
A verdict stands until the math type's shapes or a record that names it changes

Refusal
The gate fails on a yield or answer shape outside the type's shapes, or a reference to a type that does not exist

Observation
None, because a math type is a family of answers, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: one suite plants a node with a dangling math type, another plants an answer shape outside the type's shapes, and the bundled data validates clean

Authoritative side
The math type's shapes, which every yield and answer shape conforms to

Depends on
Not answered

Shape it refuses
Not answered

### algebra

Details

Question
How are parts arranged under laws?

Fields
[algebra](24-Ontology.Reasoning#reasoning-math-domain-algebra)

Predicate family
composition · ordering invariant

Yields shape
ordered-structure

Contracts
[Agent Sequence Definition](23-Ontology.Algorithms#algorithms-agent-sequence-definition), [Anti-Pattern Remediation Algebra](23-Ontology.Algorithms#algorithms-anti-pattern-remediation-algebra), [Structural Mediation](23-Ontology.Algorithms#algorithms-structural-mediation), [Architecture Refactoring Roadmap](23-Ontology.Algorithms#algorithms-architecture-refactoring-roadmap), [Atomic Refactor Phase](23-Ontology.Algorithms#algorithms-atomic-refactor-phase), [Hierarchical Numbering](23-Ontology.Algorithms#algorithms-hierarchical-numbering), [Technique and Invariant Selection](23-Ontology.Algorithms#algorithms-technique-invariant-selection), [Sequential Chain Duplication](23-Ontology.Algorithms#algorithms-sequential-chain-duplication), [Concrete-vs-Abstract Responsibility Split](23-Ontology.Algorithms#algorithms-concrete-vs-abstract-responsibility-split), [Template Method Lifecycle](23-Ontology.Algorithms#algorithms-template-method-lifecycle), [Migration Ordering](23-Ontology.Algorithms#algorithms-migration-ordering), [Cascade Layer Partition](23-Ontology.Algorithms#algorithms-cascade-layer-partition), [Assembly Composition](23-Ontology.Algorithms#algorithms-assembly-composition), [Name Projection](23-Ontology.Algorithms#algorithms-name-projection), [Dialect Resolution](23-Ontology.Algorithms#algorithms-dialect-resolution)

How it is checked

Checked by
the yields check, which holds every algorithm's yields and every node's answer shape within the math type's shapes, the ontology resolution gate over every record that names the math type

Population
Every algorithm record, node, axis and substrate node that names the math type

Freshness
A verdict stands until the math type's shapes or a record that names it changes

Refusal
The gate fails on a yield or answer shape outside the type's shapes, or a reference to a type that does not exist

Observation
None, because a math type is a family of answers, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: one suite plants a node with a dangling math type, another plants an answer shape outside the type's shapes, and the bundled data validates clean

Authoritative side
The math type's shapes, which every yield and answer shape conforms to

Depends on
Not answered

Shape it refuses
Not answered

### analysis

Details

Question
How do states vary?

Fields
[analysis](24-Ontology.Reasoning#reasoning-math-domain-analysis)

Predicate family
operation applied to state

Yields shape
operation

Contracts
[Non-Destructive Domain Investigation](23-Ontology.Algorithms#algorithms-non-destructive-domain-investigation), [Risk Complexity Reversibility](23-Ontology.Algorithms#algorithms-risk-complexity-reversibility), [Event Messaging](23-Ontology.Algorithms#algorithms-event-messaging), [Streaming Dataflow](23-Ontology.Algorithms#algorithms-streaming-dataflow), [Measurement Normalization](23-Ontology.Algorithms#algorithms-measurement-normalization), [Breaking Point Calculation](23-Ontology.Algorithms#algorithms-breaking-point-calculation), [Scalability Projection](23-Ontology.Algorithms#algorithms-scalability-projection), [Behavioral Signature Extraction](23-Ontology.Algorithms#algorithms-behavioral-signature-extraction)

How it is checked

Checked by
the yields check, which holds every algorithm's yields and every node's answer shape within the math type's shapes, the ontology resolution gate over every record that names the math type

Population
Every algorithm record, node, axis and substrate node that names the math type

Freshness
A verdict stands until the math type's shapes or a record that names it changes

Refusal
The gate fails on a yield or answer shape outside the type's shapes, or a reference to a type that does not exist

Observation
None, because a math type is a family of answers, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: one suite plants a node with a dangling math type, another plants an answer shape outside the type's shapes, and the bundled data validates clean

Authoritative side
The math type's shapes, which every yield and answer shape conforms to

Depends on
Not answered

Shape it refuses
Not answered

### optimization

Details

Question
What is admissible or best?

Predicate family
validation · threshold · argmax

Yields shape
boolean | ranking | number

Contracts
[Creation History Collision](23-Ontology.Algorithms#algorithms-creation-history-collision), [Adaptive Phase Boundary](23-Ontology.Algorithms#algorithms-adaptive-phase-boundary), [Replacement Safety](23-Ontology.Algorithms#algorithms-replacement-safety), [First-Time Initiation](23-Ontology.Algorithms#algorithms-first-time-initiation), [Architectural Style Boundary](23-Ontology.Algorithms#algorithms-architectural-style-boundary), [Verification Fitness](23-Ontology.Algorithms#algorithms-verification-fitness), [Performance Scaling](23-Ontology.Algorithms#algorithms-performance-scaling), [Architecture Selection Meta-Algorithm](23-Ontology.Algorithms#algorithms-architecture-selection-meta-algorithm), [Severity Policy](23-Ontology.Algorithms#algorithms-severity-policy), [Refactor Selection](23-Ontology.Algorithms#algorithms-refactor-selection), [Architecture Assessment](23-Ontology.Algorithms#algorithms-architecture-assessment), [Pattern Selection](23-Ontology.Algorithms#algorithms-pattern-selection), [Performance and Scalability](23-Ontology.Algorithms#algorithms-performance-and-scalability), [Architecture Evolution Governance](23-Ontology.Algorithms#algorithms-architecture-evolution-governance), [Architectural Recommendation](23-Ontology.Algorithms#algorithms-architectural-recommendation), [Architecture Decision Support](23-Ontology.Algorithms#algorithms-architecture-decision-support), [Static-to-Dynamic Readiness](23-Ontology.Algorithms#algorithms-static-to-dynamic-readiness), [Automation Operation Mode](23-Ontology.Algorithms#algorithms-automation-operation-mode), [Automation Priority Ordering](23-Ontology.Algorithms#algorithms-automation-priority-ordering), [Operation Mode Gating](23-Ontology.Algorithms#algorithms-operation-mode-gating), [Canonical Variation Selection](23-Ontology.Algorithms#algorithms-canonical-variation-selection), [Developer Decision Gate](23-Ontology.Algorithms#algorithms-developer-decision-gate), [Teleological Intent Gate](23-Ontology.Algorithms#algorithms-teleological-intent-gate), [Severity Assignment](23-Ontology.Algorithms#algorithms-severity-assignment), [Admissibility Constraint Gate](23-Ontology.Algorithms#algorithms-admissibility-constraint-stage), [Severity Failure Routing](23-Ontology.Algorithms#algorithms-severity-failure-routing), [Severity-Ordered Remediation](23-Ontology.Algorithms#algorithms-severity-ordered-remediation), [Phase-Separated Execution](23-Ontology.Algorithms#algorithms-phase-separated-execution), [Validation Gate](23-Ontology.Algorithms#algorithms-validation-gate), [Coverage Risk Prioritization](23-Ontology.Algorithms#algorithms-coverage-risk-prioritization), [PAG Invariant Record](23-Ontology.Algorithms#algorithms-pag-constraint-boundary), [Anti-Pattern Priority Matrix](23-Ontology.Algorithms#algorithms-anti-pattern-priority-matrix), [Boundary Reconciliation](23-Ontology.Algorithms#algorithms-boundary-reconciliation), [Phase Close Gate](23-Ontology.Algorithms#algorithms-phase-close-gate), [Bounded Cascade Termination](23-Ontology.Algorithms#algorithms-bounded-cascade-termination), [Layer Fitness Enforcement](23-Ontology.Algorithms#algorithms-layer-fitness-enforcement), [Reshape Risk Priority](23-Ontology.Algorithms#algorithms-reshape-risk-priority), [Vocabulary Admission Gate](23-Ontology.Algorithms#algorithms-vocabulary-admission-gate)

How it is checked

Checked by
the yields check, which holds every algorithm's yields and every node's answer shape within the math type's shapes, the ontology resolution gate over every record that names the math type

Population
Every algorithm record, node, axis and substrate node that names the math type

Freshness
A verdict stands until the math type's shapes or a record that names it changes

Refusal
The gate fails on a yield or answer shape outside the type's shapes, or a reference to a type that does not exist

Observation
None, because a math type is a family of answers, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: one suite plants a node with a dangling math type, another plants an answer shape outside the type's shapes, and the bundled data validates clean

Authoritative side
The math type's shapes, which every yield and answer shape conforms to

Depends on
Not answered

Shape it refuses
Not answered

### topology

Details

Question
What is preserved under change?

Fields
[topology](24-Ontology.Reasoning#reasoning-math-domain-topology)

Predicate family
invariant / symmetry

Yields shape
boolean

Contracts
[Domain Boundary](23-Ontology.Algorithms#algorithms-domain-boundary), [Portability Environment](23-Ontology.Algorithms#algorithms-portability-environment), [Fractal Scale Duplication](23-Ontology.Algorithms#algorithms-fractal-scale-duplication), [Placement Isolation](23-Ontology.Algorithms#algorithms-placement-isolation)

How it is checked

Checked by
the yields check, which holds every algorithm's yields and every node's answer shape within the math type's shapes, the ontology resolution gate over every record that names the math type

Population
Every algorithm record, node, axis and substrate node that names the math type

Freshness
A verdict stands until the math type's shapes or a record that names it changes

Refusal
The gate fails on a yield or answer shape outside the type's shapes, or a reference to a type that does not exist

Observation
None, because a math type is a family of answers, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: one suite plants a node with a dangling math type, another plants an answer shape outside the type's shapes, and the bundled data validates clean

Authoritative side
The math type's shapes, which every yield and answer shape conforms to

Depends on
Not answered

Shape it refuses
Not answered

### probability

Details

Question
How certain or likely is it?

Fields
[probability](24-Ontology.Reasoning#reasoning-math-domain-probability)

Predicate family
confidence · distribution · counter

Yields shape
number[0,1]

Contracts
[Knowledge Documentation Relevance](23-Ontology.Algorithms#algorithms-knowledge-documentation-relevance), [Evidence Grounding Validation](23-Ontology.Algorithms#algorithms-evidence-grounding-validation), [RAG Knowledge Boundary](23-Ontology.Algorithms#algorithms-rag-knowledge-boundary), [Queuing Theory](23-Ontology.Algorithms#algorithms-queuing-theory), [Convention Strength Analysis](23-Ontology.Algorithms#algorithms-convention-strength-analysis), [Research Guidance](23-Ontology.Algorithms#algorithms-research-guidance), [Validation Score](23-Ontology.Algorithms#algorithms-validation-score), [Tool Calibration](23-Ontology.Algorithms#algorithms-tool-calibration), [Recursive Self-Verification](23-Ontology.Algorithms#algorithms-recursive-self-verification), [Compliance Gap](23-Ontology.Algorithms#algorithms-compliance-gap), [Behavioral Inconsistency](23-Ontology.Algorithms#algorithms-behavioral-inconsistency), [Anomaly Outlier Detection](23-Ontology.Algorithms#algorithms-anomaly-outlier-detection), [Distillation Metrics](23-Ontology.Algorithms#algorithms-distillation-metrics)

How it is checked

Checked by
the yields check, which holds every algorithm's yields and every node's answer shape within the math type's shapes, the ontology resolution gate over every record that names the math type

Population
Every algorithm record, node, axis and substrate node that names the math type

Freshness
A verdict stands until the math type's shapes or a record that names it changes

Refusal
The gate fails on a yield or answer shape outside the type's shapes, or a reference to a type that does not exist

Observation
None, because a math type is a family of answers, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: one suite plants a node with a dangling math type, another plants an answer shape outside the type's shapes, and the bundled data validates clean

Authoritative side
The math type's shapes, which every yield and answer shape conforms to

Depends on
Not answered

Shape it refuses
Not answered

### information-theory

Details

Question
What is novel, and how compressible is it?

Fields
[information-theory](24-Ontology.Reasoning#reasoning-math-domain-information-theory)

Predicate family
novelty · dedup · hash

Yields shape
hash | novelty-score | boolean

Contracts
[Audit Artifact](23-Ontology.Algorithms#algorithms-audit-artifact), [Final Generation Report](23-Ontology.Algorithms#algorithms-final-generation-report), [Template Assembly](23-Ontology.Algorithms#algorithms-template-assembly), [Automation Session Report](23-Ontology.Algorithms#algorithms-automation-session-report), [Centralization Report](23-Ontology.Algorithms#algorithms-centralization-report), [Rendering Stage](23-Ontology.Algorithms#algorithms-rendering-stage), [Checklist Output Rendering](23-Ontology.Algorithms#algorithms-checklist-output-rendering), [Partial Success Reporting](23-Ontology.Algorithms#algorithms-partial-success-reporting), [Completion Report](23-Ontology.Algorithms#algorithms-completion-report), [Investigation Report](23-Ontology.Algorithms#algorithms-investigation-report), [Action Log](23-Ontology.Algorithms#algorithms-action-log), [Coverage Ledger](23-Ontology.Algorithms#algorithms-coverage-ledger), [Conceptual Duplication Detection](23-Ontology.Algorithms#algorithms-conceptual-duplication-detection), [Pattern Distillation History](23-Ontology.Algorithms#algorithms-pattern-distillation-history), [Version Provenance](23-Ontology.Algorithms#algorithms-version-provenance), [Living Plan State](23-Ontology.Algorithms#algorithms-living-plan-state), [Versioned Turn Provenance](23-Ontology.Algorithms#algorithms-versioned-turn-provenance), [Taxonomy Ledger](23-Ontology.Algorithms#algorithms-taxonomy-ledger)

How it is checked

Checked by
the yields check, which holds every algorithm's yields and every node's answer shape within the math type's shapes, the ontology resolution gate over every record that names the math type

Population
Every algorithm record, node, axis and substrate node that names the math type

Freshness
A verdict stands until the math type's shapes or a record that names it changes

Refusal
The gate fails on a yield or answer shape outside the type's shapes, or a reference to a type that does not exist

Observation
None, because a math type is a family of answers, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: one suite plants a node with a dangling math type, another plants an answer shape outside the type's shapes, and the bundled data validates clean

Authoritative side
The math type's shapes, which every yield and answer shape conforms to

Depends on
Not answered

Shape it refuses
Not answered

### computation

Details

Question
What procedure produces it?

Fields
[computation](24-Ontology.Reasoning#reasoning-math-domain-computation)

Predicate family
algorithm / loop

Yields shape
procedure

Contracts
[Portable Contract Composition](23-Ontology.Algorithms#algorithms-portable-contract-composition), [Adapter Rendering](23-Ontology.Algorithms#algorithms-adapter-rendering), [Agent Creator Kernel](23-Ontology.Algorithms#algorithms-agent-creator-kernel), [File Modification Recovery](23-Ontology.Algorithms#algorithms-agent-workflow-file-modification-recovery), [Shared Document Workspace](23-Ontology.Algorithms#algorithms-shared-document-workspace), [Agent Document Responsibility](23-Ontology.Algorithms#algorithms-agent-document-responsibility), [Agent Activation Invocation](23-Ontology.Algorithms#algorithms-agent-activation-invocation), [Parallel Batch Execution](23-Ontology.Algorithms#algorithms-parallel-batch-execution), [Sequential Agent Execution](23-Ontology.Algorithms#algorithms-sequential-agent-execution), [Workflow Coordination Sequence](23-Ontology.Algorithms#algorithms-workflow-coordination-sequence), [Checklist Integration](23-Ontology.Algorithms#algorithms-checklist-integration), [Phase Documentation Template](23-Ontology.Algorithms#algorithms-phase-documentation-template), [Capability Invocation Protocol](23-Ontology.Algorithms#algorithms-capability-invocation-protocol), [Workflow Creation Kernel](23-Ontology.Algorithms#algorithms-workflow-creation-kernel), [Anti-Pattern Rule Compiler](23-Ontology.Algorithms#algorithms-anti-pattern-rule-compiler), [Architectural Contract Kernel](23-Ontology.Algorithms#algorithms-architectural-contract-kernel), [Construction Boundary](23-Ontology.Algorithms#algorithms-construction-boundary), [Saga Compensation](23-Ontology.Algorithms#algorithms-saga-compensation), [Declarative Metaprogramming](23-Ontology.Algorithms#algorithms-declarative-metaprogramming), [Manifest-Driven Documentation](23-Ontology.Algorithms#algorithms-manifest-driven-documentation), [Architecture Fitness Function Generation](23-Ontology.Algorithms#algorithms-architecture-fitness-function-generation), [Architecture Catalog Compiler](23-Ontology.Algorithms#algorithms-architecture-catalog-compiler), [Master Architecture Governance Kernel](23-Ontology.Algorithms#algorithms-master-architecture-governance-kernel), [Centralized Reference Resolver](23-Ontology.Algorithms#algorithms-centralized-reference-resolver), [Manual Fallback Preservation](23-Ontology.Algorithms#algorithms-manual-fallback-preservation), [Entry Point Migration](23-Ontology.Algorithms#algorithms-entry-point-migration), [Knowledge Capture](23-Ontology.Algorithms#algorithms-knowledge-capture), [Automation Kernel](23-Ontology.Algorithms#algorithms-automation-kernel), [Replacement Refactor](23-Ontology.Algorithms#algorithms-replacement-refactor), [Rollback-Centered Execution](23-Ontology.Algorithms#algorithms-rollback-centered-execution), [Centralization Kernel](23-Ontology.Algorithms#algorithms-centralization-kernel), [Dynamic Discovery Pattern Generation](23-Ontology.Algorithms#algorithms-dynamic-discovery-pattern-generation), [Compilation Stage](23-Ontology.Algorithms#algorithms-compilation-stage), [Verb Template Binding](23-Ontology.Algorithms#algorithms-verb-template-binding), [Task Atomization](23-Ontology.Algorithms#algorithms-task-atomization), [Checklist Creation Kernel](23-Ontology.Algorithms#algorithms-checklist-creation-kernel), [File-Scoped Fix](23-Ontology.Algorithms#algorithms-file-scoped-fix), [File Limit Remediation](23-Ontology.Algorithms#algorithms-file-limit-remediation), [Import Boundary Remediation](23-Ontology.Algorithms#algorithms-import-boundary-remediation), [Naming Convention Remediation](23-Ontology.Algorithms#algorithms-naming-convention-remediation), [Base-Class Compliance Remediation](23-Ontology.Algorithms#algorithms-base-class-compliance-remediation), [CSS Token Remediation](23-Ontology.Algorithms#algorithms-css-token-remediation), [DOM Factory Remediation](23-Ontology.Algorithms#algorithms-dom-factory-remediation), [Console Usage Remediation](23-Ontology.Algorithms#algorithms-console-usage-remediation), [Lifecycle Symmetry Remediation](23-Ontology.Algorithms#algorithms-lifecycle-symmetry-remediation), [Stylelint Post-Fix](23-Ontology.Algorithms#algorithms-stylelint-post-fix), [Codebase Verification Kernel](23-Ontology.Algorithms#algorithms-codebase-verification-kernel), [File Modification Recovery](23-Ontology.Algorithms#algorithms-file-modification-recovery), [Defensive String Normalization](23-Ontology.Algorithms#algorithms-defensive-string-normalization), [Advanced Tool Escalation](23-Ontology.Algorithms#algorithms-advanced-tool-escalation), [Contract-Based Verification Kernel](23-Ontology.Algorithms#algorithms-contract-based-verification-kernel), [Convergence Walk](23-Ontology.Algorithms#algorithms-convergence-walk), [Test Authoring](23-Ontology.Algorithms#algorithms-test-authoring), [Test Coverage Kernel](23-Ontology.Algorithms#algorithms-test-coverage-kernel), [PAG Semantic Operation](23-Ontology.Algorithms#algorithms-pag-tool-invocation), [PAG Authoring Kernel](23-Ontology.Algorithms#algorithms-pag-authoring-kernel), [Base Schematic Composition](23-Ontology.Algorithms#algorithms-base-schematic-composition), [Backup-Verified Migration](23-Ontology.Algorithms#algorithms-backup-verified-migration), [Registry Regeneration](23-Ontology.Algorithms#algorithms-registry-regeneration), [Anti-Reintroduction Gate](23-Ontology.Algorithms#algorithms-anti-reintroduction-gate), [Pattern Distiller Kernel](23-Ontology.Algorithms#algorithms-pattern-distiller-kernel), [Idempotent Merge](23-Ontology.Algorithms#algorithms-idempotent-merge), [Deterministic Merge Core](23-Ontology.Algorithms#algorithms-deterministic-merge-core), [Persistence Fork](23-Ontology.Algorithms#algorithms-persistence-fork), [Living Profile Kernel](23-Ontology.Algorithms#algorithms-living-profile-kernel), [Governed Autonomous Plan Loop](23-Ontology.Algorithms#algorithms-governed-autonomous-plan-loop), [Quality Governance Loop](23-Ontology.Algorithms#algorithms-quality-governance-loop), [Comment Normalization Remediation](23-Ontology.Algorithms#algorithms-comment-normalization-remediation), [Custom-Rule Derivation](23-Ontology.Algorithms#algorithms-custom-rule-derivation), [Composed Turn Contract](23-Ontology.Algorithms#algorithms-composed-turn-contract), [Loop-Owned Mode Selection](23-Ontology.Algorithms#algorithms-loop-owned-mode-selection), [Governed Construction Boundary](23-Ontology.Algorithms#algorithms-governed-construction-boundary), [Type-Migration Centralization](23-Ontology.Algorithms#algorithms-type-migration-centralization), [Container Reshape](23-Ontology.Algorithms#algorithms-container-reshape), [Taxonomy Kernel](23-Ontology.Algorithms#algorithms-taxonomy-kernel)

How it is checked

Checked by
the yields check, which holds every algorithm's yields and every node's answer shape within the math type's shapes, the ontology resolution gate over every record that names the math type

Population
Every algorithm record, node, axis and substrate node that names the math type

Freshness
A verdict stands until the math type's shapes or a record that names it changes

Refusal
The gate fails on a yield or answer shape outside the type's shapes, or a reference to a type that does not exist

Observation
None, because a math type is a family of answers, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: one suite plants a node with a dangling math type, another plants an answer shape outside the type's shapes, and the bundled data validates clean

Authoritative side
The math type's shapes, which every yield and answer shape conforms to

Depends on
Not answered

Shape it refuses
Not answered

### dynamical-systems

Details

Question
What stable pattern arises, and has it converged?

Predicate family
fixed-point · convergence · oscillation

Yields shape
boolean | counter

Contracts
[Workflow Recovery Loop](23-Ontology.Algorithms#algorithms-workflow-recovery-loop), [Anti-Pattern Propagation Kernel](23-Ontology.Algorithms#algorithms-anti-pattern-propagation-kernel), [Resilience Control](23-Ontology.Algorithms#algorithms-resilience-control), [Recovery Deployment](23-Ontology.Algorithms#algorithms-recovery-deployment), [Iterative Variation Discovery](23-Ontology.Algorithms#algorithms-iterative-variation-discovery), [Repair Stage](23-Ontology.Algorithms#algorithms-repair-stage), [Bounded Repair Loop](23-Ontology.Algorithms#algorithms-bounded-repair-loop), [Verification Loop](23-Ontology.Algorithms#algorithms-verification-loop), [Iteration Bound](23-Ontology.Algorithms#algorithms-iteration-bound), [Recursion Control](23-Ontology.Algorithms#algorithms-recursion-control)

How it is checked

Checked by
the yields check, which holds every algorithm's yields and every node's answer shape within the math type's shapes, the ontology resolution gate over every record that names the math type

Population
Every algorithm record, node, axis and substrate node that names the math type

Freshness
A verdict stands until the math type's shapes or a record that names it changes

Refusal
The gate fails on a yield or answer shape outside the type's shapes, or a reference to a type that does not exist

Observation
None, because a math type is a family of answers, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: one suite plants a node with a dangling math type, another plants an answer shape outside the type's shapes, and the bundled data validates clean

Authoritative side
The math type's shapes, which every yield and answer shape conforms to

Depends on
Not answered

Shape it refuses
Not answered

### number

Details

Studies
quantity

Question
What can be counted or measured?

How it is checked

Checked by
the ontology resolution gate over the math types and foundations that name the domain

Population
Every math type and foundation layer that names the domain

Freshness
A verdict stands until the domain list or a record that names a domain changes

Refusal
The gate fails on a reference to a domain that does not exist

Observation
None, because a math domain is a field of study, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants a math type that names a missing domain, and the bundled references resolve

Authoritative side
The domain list, which every math type and foundation that names a domain cites

Depends on
Not answered

Shape it refuses
Not answered

### algebra

Details

Studies
operations and structures

Question
What rules govern transformations?

How it is checked

Checked by
the ontology resolution gate over the math types and foundations that name the domain

Population
Every math type and foundation layer that names the domain

Freshness
A verdict stands until the domain list or a record that names a domain changes

Refusal
The gate fails on a reference to a domain that does not exist

Observation
None, because a math domain is a field of study, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants a math type that names a missing domain, and the bundled references resolve

Authoritative side
The domain list, which every math type and foundation that names a domain cites

Depends on
Not answered

Shape it refuses
Not answered

### geometry

Details

Studies
space and form

Question
What shapes and spaces exist?

How it is checked

Checked by
the ontology resolution gate over the math types and foundations that name the domain

Population
Every math type and foundation layer that names the domain

Freshness
A verdict stands until the domain list or a record that names a domain changes

Refusal
The gate fails on a reference to a domain that does not exist

Observation
None, because a math domain is a field of study, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants a math type that names a missing domain, and the bundled references resolve

Authoritative side
The domain list, which every math type and foundation that names a domain cites

Depends on
Not answered

Shape it refuses
Not answered

### topology

Details

Studies
continuity and connectivity

Question
What remains invariant under deformation?

How it is checked

Checked by
the ontology resolution gate over the math types and foundations that name the domain

Population
Every math type and foundation layer that names the domain

Freshness
A verdict stands until the domain list or a record that names a domain changes

Refusal
The gate fails on a reference to a domain that does not exist

Observation
None, because a math domain is a field of study, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants a math type that names a missing domain, and the bundled references resolve

Authoritative side
The domain list, which every math type and foundation that names a domain cites

Depends on
Not answered

Shape it refuses
Not answered

### analysis

Details

Studies
change and limits

Question
How do quantities vary?

How it is checked

Checked by
the ontology resolution gate over the math types and foundations that name the domain

Population
Every math type and foundation layer that names the domain

Freshness
A verdict stands until the domain list or a record that names a domain changes

Refusal
The gate fails on a reference to a domain that does not exist

Observation
None, because a math domain is a field of study, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants a math type that names a missing domain, and the bundled references resolve

Authoritative side
The domain list, which every math type and foundation that names a domain cites

Depends on
Not answered

Shape it refuses
Not answered

### logic

Details

Studies
truth and inference

Question
What statements follow from others?

How it is checked

Checked by
the ontology resolution gate over the math types and foundations that name the domain

Population
Every math type and foundation layer that names the domain

Freshness
A verdict stands until the domain list or a record that names a domain changes

Refusal
The gate fails on a reference to a domain that does not exist

Observation
None, because a math domain is a field of study, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants a math type that names a missing domain, and the bundled references resolve

Authoritative side
The domain list, which every math type and foundation that names a domain cites

Depends on
Not answered

Shape it refuses
Not answered

### set-theory

Details

Studies
collection and membership

Question
What objects can be constructed?

How it is checked

Checked by
the ontology resolution gate over the math types and foundations that name the domain

Population
Every math type and foundation layer that names the domain

Freshness
A verdict stands until the domain list or a record that names a domain changes

Refusal
The gate fails on a reference to a domain that does not exist

Observation
None, because a math domain is a field of study, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants a math type that names a missing domain, and the bundled references resolve

Authoritative side
The domain list, which every math type and foundation that names a domain cites

Depends on
Not answered

Shape it refuses
Not answered

### combinatorics

Details

Studies
discrete arrangements

Question
How many configurations exist?

How it is checked

Checked by
the ontology resolution gate over the math types and foundations that name the domain

Population
Every math type and foundation layer that names the domain

Freshness
A verdict stands until the domain list or a record that names a domain changes

Refusal
The gate fails on a reference to a domain that does not exist

Observation
None, because a math domain is a field of study, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants a math type that names a missing domain, and the bundled references resolve

Authoritative side
The domain list, which every math type and foundation that names a domain cites

Depends on
Not answered

Shape it refuses
Not answered

### probability

Details

Studies
uncertainty

Question
What outcomes are possible and likely?

How it is checked

Checked by
the ontology resolution gate over the math types and foundations that name the domain

Population
Every math type and foundation layer that names the domain

Freshness
A verdict stands until the domain list or a record that names a domain changes

Refusal
The gate fails on a reference to a domain that does not exist

Observation
None, because a math domain is a field of study, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants a math type that names a missing domain, and the bundled references resolve

Authoritative side
The domain list, which every math type and foundation that names a domain cites

Depends on
Not answered

Shape it refuses
Not answered

### information-theory

Details

Studies
information and compression

Question
What patterns can be encoded?

How it is checked

Checked by
the ontology resolution gate over the math types and foundations that name the domain

Population
Every math type and foundation layer that names the domain

Freshness
A verdict stands until the domain list or a record that names a domain changes

Refusal
The gate fails on a reference to a domain that does not exist

Observation
None, because a math domain is a field of study, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants a math type that names a missing domain, and the bundled references resolve

Authoritative side
The domain list, which every math type and foundation that names a domain cites

Depends on
Not answered

Shape it refuses
Not answered

### computation

Details

Studies
procedures and algorithms

Question
What can be generated or solved?

How it is checked

Checked by
the ontology resolution gate over the math types and foundations that name the domain

Population
Every math type and foundation layer that names the domain

Freshness
A verdict stands until the domain list or a record that names a domain changes

Refusal
The gate fails on a reference to a domain that does not exist

Observation
None, because a math domain is a field of study, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants a math type that names a missing domain, and the bundled references resolve

Authoritative side
The domain list, which every math type and foundation that names a domain cites

Depends on
Not answered

Shape it refuses
Not answered

### category-theory

Details

Studies
relationships between structures

Question
How do mathematical worlds connect?

How it is checked

Checked by
the ontology resolution gate over the math types and foundations that name the domain

Population
Every math type and foundation layer that names the domain

Freshness
A verdict stands until the domain list or a record that names a domain changes

Refusal
The gate fails on a reference to a domain that does not exist

Observation
None, because a math domain is a field of study, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants a math type that names a missing domain, and the bundled references resolve

Authoritative side
The domain list, which every math type and foundation that names a domain cites

Depends on
Not answered

Shape it refuses
Not answered

## The dimensions

The ontological dimensions are what can be observed about a subject, and each is listed with the test surfaces that observe it.

### identity

- Nature: object

Details

Question
What exists?

Surfaces
[data-correctness](24-Ontology.Reasoning#reasoning-test-surface-data-correctness)

How it is checked

Checked by
the test-surface catalog, which pairs each dimension with a lens and the techniques that check the pair, the ontology resolution gate over every surface and node that names the dimension

Population
Every test surface and ontology node that names the dimension

Freshness
A verdict stands until the dimension, the surfaces that name it or their lenses change

Refusal
The gate fails on a surface or node that names a dimension that does not exist

Observation
None, because a dimension is a question asked of a system; the techniques its surfaces list observe the system

Evidence
Watched to fire and to accept: a suite plants a surface whose dimension does not exist, and the bundled surfaces validate clean

Authoritative side
The dimension list, which every surface and node that names a dimension cites

Depends on
Not answered

Shape it refuses
Not answered

### composition

- Nature: elements

Details

Question
What is it made of?

Surfaces
[memory-correctness](24-Ontology.Reasoning#reasoning-test-surface-memory-correctness), [resource-correctness](24-Ontology.Reasoning#reasoning-test-surface-resource-correctness)

How it is checked

Checked by
the test-surface catalog, which pairs each dimension with a lens and the techniques that check the pair, the ontology resolution gate over every surface and node that names the dimension

Population
Every test surface and ontology node that names the dimension

Freshness
A verdict stands until the dimension, the surfaces that name it or their lenses change

Refusal
The gate fails on a surface or node that names a dimension that does not exist

Observation
None, because a dimension is a question asked of a system; the techniques its surfaces list observe the system

Evidence
Watched to fire and to accept: a suite plants a surface whose dimension does not exist, and the bundled surfaces validate clean

Authoritative side
The dimension list, which every surface and node that names a dimension cites

Depends on
Not answered

Shape it refuses
Not answered

### structure

- Nature: arrangement

Details

Question
How are parts arranged?

Surfaces
[interface-correctness](24-Ontology.Reasoning#reasoning-test-surface-interface-correctness)

How it is checked

Checked by
the test-surface catalog, which pairs each dimension with a lens and the techniques that check the pair, the ontology resolution gate over every surface and node that names the dimension

Population
Every test surface and ontology node that names the dimension

Freshness
A verdict stands until the dimension, the surfaces that name it or their lenses change

Refusal
The gate fails on a surface or node that names a dimension that does not exist

Observation
None, because a dimension is a question asked of a system; the techniques its surfaces list observe the system

Evidence
Watched to fire and to accept: a suite plants a surface whose dimension does not exist, and the bundled surfaces validate clean

Authoritative side
The dimension list, which every surface and node that names a dimension cites

Depends on
Not answered

Shape it refuses
Not answered

### relation

- Nature: mapping

Details

Question
What connects it to other things?

Surfaces
[interaction-correctness](24-Ontology.Reasoning#reasoning-test-surface-interaction-correctness), [consistency-correctness](24-Ontology.Reasoning#reasoning-test-surface-consistency-correctness), [protocol-correctness](24-Ontology.Reasoning#reasoning-test-surface-protocol-correctness)

How it is checked

Checked by
the test-surface catalog, which pairs each dimension with a lens and the techniques that check the pair, the ontology resolution gate over every surface and node that names the dimension

Population
Every test surface and ontology node that names the dimension

Freshness
A verdict stands until the dimension, the surfaces that name it or their lenses change

Refusal
The gate fails on a surface or node that names a dimension that does not exist

Observation
None, because a dimension is a question asked of a system; the techniques its surfaces list observe the system

Evidence
Watched to fire and to accept: a suite plants a surface whose dimension does not exist, and the bundled surfaces validate clean

Authoritative side
The dimension list, which every surface and node that names a dimension cites

Depends on
Not answered

Shape it refuses
Not answered

### space

- Nature: position

Details

Question
Where is it?

Fields
[geometry](24-Ontology.Reasoning#reasoning-math-domain-geometry)

How it is checked

Checked by
the test-surface catalog, which pairs each dimension with a lens and the techniques that check the pair, the ontology resolution gate over every surface and node that names the dimension

Population
Every test surface and ontology node that names the dimension

Freshness
A verdict stands until the dimension, the surfaces that name it or their lenses change

Refusal
The gate fails on a surface or node that names a dimension that does not exist

Observation
None, because a dimension is a question asked of a system; the techniques its surfaces list observe the system

Evidence
Watched to fire and to accept: a suite plants a surface whose dimension does not exist, and the bundled surfaces validate clean

Authoritative side
The dimension list, which every surface and node that names a dimension cites

Depends on
Not answered

Shape it refuses
Not answered

### time

- Nature: process

Details

Question
When does it occur?

Surfaces
[temporal-correctness](24-Ontology.Reasoning#reasoning-test-surface-temporal-correctness)

How it is checked

Checked by
the test-surface catalog, which pairs each dimension with a lens and the techniques that check the pair, the ontology resolution gate over every surface and node that names the dimension

Population
Every test surface and ontology node that names the dimension

Freshness
A verdict stands until the dimension, the surfaces that name it or their lenses change

Refusal
The gate fails on a surface or node that names a dimension that does not exist

Observation
None, because a dimension is a question asked of a system; the techniques its surfaces list observe the system

Evidence
Watched to fire and to accept: a suite plants a surface whose dimension does not exist, and the bundled surfaces validate clean

Authoritative side
The dimension list, which every surface and node that names a dimension cites

Depends on
Not answered

Shape it refuses
Not answered

### state

- Nature: condition

Details

Question
What condition is it in?

Surfaces
[state-correctness](24-Ontology.Reasoning#reasoning-test-surface-state-correctness), [configuration-correctness](24-Ontology.Reasoning#reasoning-test-surface-configuration-correctness)

How it is checked

Checked by
the test-surface catalog, which pairs each dimension with a lens and the techniques that check the pair, the ontology resolution gate over every surface and node that names the dimension

Population
Every test surface and ontology node that names the dimension

Freshness
A verdict stands until the dimension, the surfaces that name it or their lenses change

Refusal
The gate fails on a surface or node that names a dimension that does not exist

Observation
None, because a dimension is a question asked of a system; the techniques its surfaces list observe the system

Evidence
Watched to fire and to accept: a suite plants a surface whose dimension does not exist, and the bundled surfaces validate clean

Authoritative side
The dimension list, which every surface and node that names a dimension cites

Depends on
Not answered

Shape it refuses
Not answered

### change

- Nature: operation

Details

Question
How does it transform?

How it is checked

Checked by
the test-surface catalog, which pairs each dimension with a lens and the techniques that check the pair, the ontology resolution gate over every surface and node that names the dimension

Population
Every test surface and ontology node that names the dimension

Freshness
A verdict stands until the dimension, the surfaces that name it or their lenses change

Refusal
The gate fails on a surface or node that names a dimension that does not exist

Observation
None, because a dimension is a question asked of a system; the techniques its surfaces list observe the system

Evidence
Watched to fire and to accept: a suite plants a surface whose dimension does not exist, and the bundled surfaces validate clean

Authoritative side
The dimension list, which every surface and node that names a dimension cites

Depends on
Not answered

Shape it refuses
Not answered

### behavior

- Nature: dynamics

Details

Question
What does it do?

Surfaces
[concurrency-correctness](24-Ontology.Reasoning#reasoning-test-surface-concurrency-correctness)

How it is checked

Checked by
the test-surface catalog, which pairs each dimension with a lens and the techniques that check the pair, the ontology resolution gate over every surface and node that names the dimension

Population
Every test surface and ontology node that names the dimension

Freshness
A verdict stands until the dimension, the surfaces that name it or their lenses change

Refusal
The gate fails on a surface or node that names a dimension that does not exist

Observation
None, because a dimension is a question asked of a system; the techniques its surfaces list observe the system

Evidence
Watched to fire and to accept: a suite plants a surface whose dimension does not exist, and the bundled surfaces validate clean

Authoritative side
The dimension list, which every surface and node that names a dimension cites

Depends on
Not answered

Shape it refuses
Not answered

### function

- Nature: mapping

Details

Question
What role does it fulfill?

Surfaces
[functional-correctness](24-Ontology.Reasoning#reasoning-test-surface-functional-correctness)

How it is checked

Checked by
the test-surface catalog, which pairs each dimension with a lens and the techniques that check the pair, the ontology resolution gate over every surface and node that names the dimension

Population
Every test surface and ontology node that names the dimension

Freshness
A verdict stands until the dimension, the surfaces that name it or their lenses change

Refusal
The gate fails on a surface or node that names a dimension that does not exist

Observation
None, because a dimension is a question asked of a system; the techniques its surfaces list observe the system

Evidence
Watched to fire and to accept: a suite plants a surface whose dimension does not exist, and the bundled surfaces validate clean

Authoritative side
The dimension list, which every surface and node that names a dimension cites

Depends on
Not answered

Shape it refuses
Not answered

### cause

- Nature: mechanism

Details

Question
Why does it happen?

Surfaces
[security-correctness](24-Ontology.Reasoning#reasoning-test-surface-security-correctness)

How it is checked

Checked by
the test-surface catalog, which pairs each dimension with a lens and the techniques that check the pair, the ontology resolution gate over every surface and node that names the dimension

Population
Every test surface and ontology node that names the dimension

Freshness
A verdict stands until the dimension, the surfaces that name it or their lenses change

Refusal
The gate fails on a surface or node that names a dimension that does not exist

Observation
None, because a dimension is a question asked of a system; the techniques its surfaces list observe the system

Evidence
Watched to fire and to accept: a suite plants a surface whose dimension does not exist, and the bundled surfaces validate clean

Authoritative side
The dimension list, which every surface and node that names a dimension cites

Depends on
Not answered

Shape it refuses
Not answered

### meaning

- Nature: semantics

Details

Question
What does it signify?

Surfaces
[semantic-correctness](24-Ontology.Reasoning#reasoning-test-surface-semantic-correctness), [observability-correctness](24-Ontology.Reasoning#reasoning-test-surface-observability-correctness)

How it is checked

Checked by
the test-surface catalog, which pairs each dimension with a lens and the techniques that check the pair, the ontology resolution gate over every surface and node that names the dimension

Population
Every test surface and ontology node that names the dimension

Freshness
A verdict stands until the dimension, the surfaces that name it or their lenses change

Refusal
The gate fails on a surface or node that names a dimension that does not exist

Observation
None, because a dimension is a question asked of a system; the techniques its surfaces list observe the system

Evidence
Watched to fire and to accept: a suite plants a surface whose dimension does not exist, and the bundled surfaces validate clean

Authoritative side
The dimension list, which every surface and node that names a dimension cites

Depends on
Not answered

Shape it refuses
Not answered

### scale

- Nature: hierarchy

Details

Question
At what level does it exist?

Surfaces
[performance-correctness](24-Ontology.Reasoning#reasoning-test-surface-performance-correctness), [numerical-correctness](24-Ontology.Reasoning#reasoning-test-surface-numerical-correctness)

How it is checked

Checked by
the test-surface catalog, which pairs each dimension with a lens and the techniques that check the pair, the ontology resolution gate over every surface and node that names the dimension

Population
Every test surface and ontology node that names the dimension

Freshness
A verdict stands until the dimension, the surfaces that name it or their lenses change

Refusal
The gate fails on a surface or node that names a dimension that does not exist

Observation
None, because a dimension is a question asked of a system; the techniques its surfaces list observe the system

Evidence
Watched to fire and to accept: a suite plants a surface whose dimension does not exist, and the bundled surfaces validate clean

Authoritative side
The dimension list, which every surface and node that names a dimension cites

Depends on
Not answered

Shape it refuses
Not answered

### probability

- Nature: distribution

Details

Question
How certain is it?

Surfaces
[reliability-correctness](24-Ontology.Reasoning#reasoning-test-surface-reliability-correctness), [availability-correctness](24-Ontology.Reasoning#reasoning-test-surface-availability-correctness)

How it is checked

Checked by
the test-surface catalog, which pairs each dimension with a lens and the techniques that check the pair, the ontology resolution gate over every surface and node that names the dimension

Population
Every test surface and ontology node that names the dimension

Freshness
A verdict stands until the dimension, the surfaces that name it or their lenses change

Refusal
The gate fails on a surface or node that names a dimension that does not exist

Observation
None, because a dimension is a question asked of a system; the techniques its surfaces list observe the system

Evidence
Watched to fire and to accept: a suite plants a surface whose dimension does not exist, and the bundled surfaces validate clean

Authoritative side
The dimension list, which every surface and node that names a dimension cites

Depends on
Not answered

Shape it refuses
Not answered

### novelty

- Nature: creation

Details

Question
What deviates from expectation?

Surfaces
[determinism-correctness](24-Ontology.Reasoning#reasoning-test-surface-determinism-correctness)

How it is checked

Checked by
the test-surface catalog, which pairs each dimension with a lens and the techniques that check the pair, the ontology resolution gate over every surface and node that names the dimension

Population
Every test surface and ontology node that names the dimension

Freshness
A verdict stands until the dimension, the surfaces that name it or their lenses change

Refusal
The gate fails on a surface or node that names a dimension that does not exist

Observation
None, because a dimension is a question asked of a system; the techniques its surfaces list observe the system

Evidence
Watched to fire and to accept: a suite plants a surface whose dimension does not exist, and the bundled surfaces validate clean

Authoritative side
The dimension list, which every surface and node that names a dimension cites

Depends on
Not answered

Shape it refuses
Not answered

## The lenses

The analysis lenses are how a subject is seen. Each sits on one universal axis and is listed with the fields of mathematics it draws on, the surfaces and detectors it feeds and the test surfaces that see through it.

### structure

- Nature: arrangement
- Universal axis: [arrangement](24-Ontology.Reasoning#reasoning-universal-axis-arrangement)

Details

Question
How are the parts organized?

Fields
[algebra](24-Ontology.Reasoning#reasoning-math-domain-algebra), [category-theory](24-Ontology.Reasoning#reasoning-math-domain-category-theory)

Surfaces
structural_duplication, copy_paste_duplication

Detectors
[Behavioral Signature Extraction](23-Ontology.Algorithms#algorithms-behavioral-signature-extraction), [Cross-Class Pattern Detection](23-Ontology.Algorithms#algorithms-cross-class-pattern-detection)

Test surfaces
[interface-correctness](24-Ontology.Reasoning#reasoning-test-surface-interface-correctness), [data-correctness](24-Ontology.Reasoning#reasoning-test-surface-data-correctness), [configuration-correctness](24-Ontology.Reasoning#reasoning-test-surface-configuration-correctness)

How it is checked

Checked by
the detectors each lens names, which resolve to algorithms records and scan code for the lens's duplication shapes, the test-surface catalog, which pairs each lens with a dimension

Population
The code the lens's detectors scan, and every surface that names the lens

Freshness
A verdict stands until the scanned code, a detector or a surface changes

Refusal
The gate fails on a detector that resolves to no record, or a surface that names an unknown lens

Observation
None, because a lens is a way of reading structure; its detectors read source, not a running system

Evidence
Watched to fire and to accept: one suite plants a surface whose lens does not exist, another plants a detector that resolves to no record, and the bundled data validates clean

Authoritative side
The lens list and the algorithm records, which a surface and a detector cite

Depends on
Not answered

Shape it refuses
Not answered

### time

- Nature: time
- Universal axis: [dynamics](24-Ontology.Reasoning#reasoning-universal-axis-dynamics)

Details

Question
How does it vary through time?

Fields
differential-equations, dynamical-systems

Surfaces
temporal_coupling

Detectors
[Temporal Coupling Detection](23-Ontology.Algorithms#algorithms-temporal-coupling-detection)

Test surfaces
[temporal-correctness](24-Ontology.Reasoning#reasoning-test-surface-temporal-correctness), [concurrency-correctness](24-Ontology.Reasoning#reasoning-test-surface-concurrency-correctness), [availability-correctness](24-Ontology.Reasoning#reasoning-test-surface-availability-correctness)

How it is checked

Checked by
the detectors each lens names, which resolve to algorithms records and scan code for the lens's duplication shapes, the test-surface catalog, which pairs each lens with a dimension

Population
The code the lens's detectors scan, and every surface that names the lens

Freshness
A verdict stands until the scanned code, a detector or a surface changes

Refusal
The gate fails on a detector that resolves to no record, or a surface that names an unknown lens

Observation
None, because a lens is a way of reading structure; its detectors read source, not a running system

Evidence
Watched to fire and to accept: one suite plants a surface whose lens does not exist, another plants a detector that resolves to no record, and the bundled data validates clean

Authoritative side
The lens list and the algorithm records, which a surface and a detector cite

Depends on
Not answered

Shape it refuses
Not answered

### space

- Nature: location
- Universal axis: [arrangement](24-Ontology.Reasoning#reasoning-universal-axis-arrangement)

Details

Question
How is it distributed in space?

Fields
[geometry](24-Ontology.Reasoning#reasoning-math-domain-geometry), [topology](24-Ontology.Reasoning#reasoning-math-domain-topology)

Surfaces
none

Detectors
none

How it is checked

Checked by
the detectors each lens names, which resolve to algorithms records and scan code for the lens's duplication shapes, the test-surface catalog, which pairs each lens with a dimension

Population
The code the lens's detectors scan, and every surface that names the lens

Freshness
A verdict stands until the scanned code, a detector or a surface changes

Refusal
The gate fails on a detector that resolves to no record, or a surface that names an unknown lens

Observation
None, because a lens is a way of reading structure; its detectors read source, not a running system

Evidence
Watched to fire and to accept: one suite plants a surface whose lens does not exist, another plants a detector that resolves to no record, and the bundled data validates clean

Authoritative side
The lens list and the algorithm records, which a surface and a detector cite

Depends on
Not answered

Shape it refuses
Not answered

### statistical

- Nature: distribution
- Universal axis: [abstraction](24-Ontology.Reasoning#reasoning-universal-axis-abstraction)

Details

Question
What regularities emerge from many observations?

Fields
[probability](24-Ontology.Reasoning#reasoning-math-domain-probability), statistics

Surfaces
none

Detectors
none

Test surfaces
[performance-correctness](24-Ontology.Reasoning#reasoning-test-surface-performance-correctness), [consistency-correctness](24-Ontology.Reasoning#reasoning-test-surface-consistency-correctness)

How it is checked

Checked by
the detectors each lens names, which resolve to algorithms records and scan code for the lens's duplication shapes, the test-surface catalog, which pairs each lens with a dimension

Population
The code the lens's detectors scan, and every surface that names the lens

Freshness
A verdict stands until the scanned code, a detector or a surface changes

Refusal
The gate fails on a detector that resolves to no record, or a surface that names an unknown lens

Observation
None, because a lens is a way of reading structure; its detectors read source, not a running system

Evidence
Watched to fire and to accept: one suite plants a surface whose lens does not exist, another plants a detector that resolves to no record, and the bundled data validates clean

Authoritative side
The lens list and the algorithm records, which a surface and a detector cite

Depends on
Not answered

Shape it refuses
Not answered

### frequency

- Nature: recurrence
- Universal axis: [dynamics](24-Ontology.Reasoning#reasoning-universal-axis-dynamics)

Details

Question
What repeats, and how often?

Fields
harmonic-analysis

Surfaces
copy_paste_duplication

Detectors
[Cross-Class Pattern Detection](23-Ontology.Algorithms#algorithms-cross-class-pattern-detection)

Test surfaces
[observability-correctness](24-Ontology.Reasoning#reasoning-test-surface-observability-correctness)

How it is checked

Checked by
the detectors each lens names, which resolve to algorithms records and scan code for the lens's duplication shapes, the test-surface catalog, which pairs each lens with a dimension

Population
The code the lens's detectors scan, and every surface that names the lens

Freshness
A verdict stands until the scanned code, a detector or a surface changes

Refusal
The gate fails on a detector that resolves to no record, or a surface that names an unknown lens

Observation
None, because a lens is a way of reading structure; its detectors read source, not a running system

Evidence
Watched to fire and to accept: one suite plants a surface whose lens does not exist, another plants a detector that resolves to no record, and the bundled data validates clean

Authoritative side
The lens list and the algorithm records, which a surface and a detector cite

Depends on
Not answered

Shape it refuses
Not answered

### sequential

- Nature: order
- Universal axis: [dynamics](24-Ontology.Reasoning#reasoning-universal-axis-dynamics)

Details

Question
In what order do things occur?

Fields
[logic](24-Ontology.Reasoning#reasoning-math-domain-logic), [combinatorics](24-Ontology.Reasoning#reasoning-math-domain-combinatorics)

Surfaces
sequential_duplication

Detectors
[Sequential Chain Duplication](23-Ontology.Algorithms#algorithms-sequential-chain-duplication)

Test surfaces
[state-correctness](24-Ontology.Reasoning#reasoning-test-surface-state-correctness), [protocol-correctness](24-Ontology.Reasoning#reasoning-test-surface-protocol-correctness)

How it is checked

Checked by
the detectors each lens names, which resolve to algorithms records and scan code for the lens's duplication shapes, the test-surface catalog, which pairs each lens with a dimension

Population
The code the lens's detectors scan, and every surface that names the lens

Freshness
A verdict stands until the scanned code, a detector or a surface changes

Refusal
The gate fails on a detector that resolves to no record, or a surface that names an unknown lens

Observation
None, because a lens is a way of reading structure; its detectors read source, not a running system

Evidence
Watched to fire and to accept: one suite plants a surface whose lens does not exist, another plants a detector that resolves to no record, and the bundled data validates clean

Authoritative side
The lens list and the algorithm records, which a surface and a detector cite

Depends on
Not answered

Shape it refuses
Not answered

### relation

- Nature: relationships
- Universal axis: [interaction](24-Ontology.Reasoning#reasoning-universal-axis-interaction)

Details

Question
What connects what?

Fields
[algebra](24-Ontology.Reasoning#reasoning-math-domain-algebra), [category-theory](24-Ontology.Reasoning#reasoning-math-domain-category-theory)

Surfaces
relational_duplication

Detectors
[Relational Graph Duplication](23-Ontology.Algorithms#algorithms-relational-graph-duplication)

Test surfaces
[interaction-correctness](24-Ontology.Reasoning#reasoning-test-surface-interaction-correctness)

How it is checked

Checked by
the detectors each lens names, which resolve to algorithms records and scan code for the lens's duplication shapes, the test-surface catalog, which pairs each lens with a dimension

Population
The code the lens's detectors scan, and every surface that names the lens

Freshness
A verdict stands until the scanned code, a detector or a surface changes

Refusal
The gate fails on a detector that resolves to no record, or a surface that names an unknown lens

Observation
None, because a lens is a way of reading structure; its detectors read source, not a running system

Evidence
Watched to fire and to accept: one suite plants a surface whose lens does not exist, another plants a detector that resolves to no record, and the bundled data validates clean

Authoritative side
The lens list and the algorithm records, which a surface and a detector cite

Depends on
Not answered

Shape it refuses
Not answered

### behavior

- Nature: action
- Universal axis: [interaction](24-Ontology.Reasoning#reasoning-universal-axis-interaction)

Details

Question
How does an entity tend to act?

Fields
dynamical-systems

Surfaces
behavioral_inconsistency

Detectors
[Behavioral Inconsistency](23-Ontology.Algorithms#algorithms-behavioral-inconsistency), [Behavioral Signature Extraction](23-Ontology.Algorithms#algorithms-behavioral-signature-extraction)

Test surfaces
[functional-correctness](24-Ontology.Reasoning#reasoning-test-surface-functional-correctness), [resource-correctness](24-Ontology.Reasoning#reasoning-test-surface-resource-correctness)

How it is checked

Checked by
the detectors each lens names, which resolve to algorithms records and scan code for the lens's duplication shapes, the test-surface catalog, which pairs each lens with a dimension

Population
The code the lens's detectors scan, and every surface that names the lens

Freshness
A verdict stands until the scanned code, a detector or a surface changes

Refusal
The gate fails on a detector that resolves to no record, or a surface that names an unknown lens

Observation
None, because a lens is a way of reading structure; its detectors read source, not a running system

Evidence
Watched to fire and to accept: one suite plants a surface whose lens does not exist, another plants a detector that resolves to no record, and the bundled data validates clean

Authoritative side
The lens list and the algorithm records, which a surface and a detector cite

Depends on
Not answered

Shape it refuses
Not answered

### function

- Nature: purpose
- Universal axis: [abstraction](24-Ontology.Reasoning#reasoning-universal-axis-abstraction)

Details

Question
What role does something perform?

Fields
functional-analysis

Surfaces
none

Detectors
none

How it is checked

Checked by
the detectors each lens names, which resolve to algorithms records and scan code for the lens's duplication shapes, the test-surface catalog, which pairs each lens with a dimension

Population
The code the lens's detectors scan, and every surface that names the lens

Freshness
A verdict stands until the scanned code, a detector or a surface changes

Refusal
The gate fails on a detector that resolves to no record, or a surface that names an unknown lens

Observation
None, because a lens is a way of reading structure; its detectors read source, not a running system

Evidence
Watched to fire and to accept: one suite plants a surface whose lens does not exist, another plants a detector that resolves to no record, and the bundled data validates clean

Authoritative side
The lens list and the algorithm records, which a surface and a detector cite

Depends on
Not answered

Shape it refuses
Not answered

### meaning

- Nature: meaning
- Universal axis: [abstraction](24-Ontology.Reasoning#reasoning-universal-axis-abstraction)

Details

Question
What meaning is conveyed?

Fields
none

Surfaces
conceptual_duplication

Detectors
[Conceptual Duplication Detection](23-Ontology.Algorithms#algorithms-conceptual-duplication-detection)

Test surfaces
[semantic-correctness](24-Ontology.Reasoning#reasoning-test-surface-semantic-correctness)

How it is checked

Checked by
the detectors each lens names, which resolve to algorithms records and scan code for the lens's duplication shapes, the test-surface catalog, which pairs each lens with a dimension

Population
The code the lens's detectors scan, and every surface that names the lens

Freshness
A verdict stands until the scanned code, a detector or a surface changes

Refusal
The gate fails on a detector that resolves to no record, or a surface that names an unknown lens

Observation
None, because a lens is a way of reading structure; its detectors read source, not a running system

Evidence
Watched to fire and to accept: one suite plants a surface whose lens does not exist, another plants a detector that resolves to no record, and the bundled data validates clean

Authoritative side
The lens list and the algorithm records, which a surface and a detector cite

Depends on
Not answered

Shape it refuses
Not answered

### cause

- Nature: cause
- Universal axis: [interaction](24-Ontology.Reasoning#reasoning-universal-axis-interaction)

Details

Question
What produces what?

Fields
mathematical-modeling

Surfaces
causal_duplication

Detectors
[Causal Wiring Duplication](23-Ontology.Algorithms#algorithms-causal-wiring-duplication)

Test surfaces
[security-correctness](24-Ontology.Reasoning#reasoning-test-surface-security-correctness)

How it is checked

Checked by
the detectors each lens names, which resolve to algorithms records and scan code for the lens's duplication shapes, the test-surface catalog, which pairs each lens with a dimension

Population
The code the lens's detectors scan, and every surface that names the lens

Freshness
A verdict stands until the scanned code, a detector or a surface changes

Refusal
The gate fails on a detector that resolves to no record, or a surface that names an unknown lens

Observation
None, because a lens is a way of reading structure; its detectors read source, not a running system

Evidence
Watched to fire and to accept: one suite plants a surface whose lens does not exist, another plants a detector that resolves to no record, and the bundled data validates clean

Authoritative side
The lens list and the algorithm records, which a surface and a detector cite

Depends on
Not answered

Shape it refuses
Not answered

### prediction

- Nature: expectation
- Universal axis: [abstraction](24-Ontology.Reasoning#reasoning-universal-axis-abstraction)

Details

Question
What usually follows?

Fields
applied-mathematics

Surfaces
none

Detectors
none

How it is checked

Checked by
the detectors each lens names, which resolve to algorithms records and scan code for the lens's duplication shapes, the test-surface catalog, which pairs each lens with a dimension

Population
The code the lens's detectors scan, and every surface that names the lens

Freshness
A verdict stands until the scanned code, a detector or a surface changes

Refusal
The gate fails on a detector that resolves to no record, or a surface that names an unknown lens

Observation
None, because a lens is a way of reading structure; its detectors read source, not a running system

Evidence
Watched to fire and to accept: one suite plants a surface whose lens does not exist, another plants a detector that resolves to no record, and the bundled data validates clean

Authoritative side
The lens list and the algorithm records, which a surface and a detector cite

Depends on
Not answered

Shape it refuses
Not answered

### anomaly

- Nature: exception
- Universal axis: [abstraction](24-Ontology.Reasoning#reasoning-universal-axis-abstraction)

Details

Question
What breaks the normal pattern?

Fields
statistics

Surfaces
behavioral_inconsistency

Detectors
[Anomaly Outlier Detection](23-Ontology.Algorithms#algorithms-anomaly-outlier-detection)

Test surfaces
[reliability-correctness](24-Ontology.Reasoning#reasoning-test-surface-reliability-correctness), [numerical-correctness](24-Ontology.Reasoning#reasoning-test-surface-numerical-correctness), [determinism-correctness](24-Ontology.Reasoning#reasoning-test-surface-determinism-correctness)

How it is checked

Checked by
the detectors each lens names, which resolve to algorithms records and scan code for the lens's duplication shapes, the test-surface catalog, which pairs each lens with a dimension

Population
The code the lens's detectors scan, and every surface that names the lens

Freshness
A verdict stands until the scanned code, a detector or a surface changes

Refusal
The gate fails on a detector that resolves to no record, or a surface that names an unknown lens

Observation
None, because a lens is a way of reading structure; its detectors read source, not a running system

Evidence
Watched to fire and to accept: one suite plants a surface whose lens does not exist, another plants a detector that resolves to no record, and the bundled data validates clean

Authoritative side
The lens list and the algorithm records, which a surface and a detector cite

Depends on
Not answered

Shape it refuses
Not answered

### change

- Nature: development
- Universal axis: [dynamics](24-Ontology.Reasoning#reasoning-universal-axis-dynamics)

Details

Question
How does the pattern itself change?

Fields
dynamical-systems

Surfaces
none

Detectors
none

Test surfaces
[memory-correctness](24-Ontology.Reasoning#reasoning-test-surface-memory-correctness)

How it is checked

Checked by
the detectors each lens names, which resolve to algorithms records and scan code for the lens's duplication shapes, the test-surface catalog, which pairs each lens with a dimension

Population
The code the lens's detectors scan, and every surface that names the lens

Freshness
A verdict stands until the scanned code, a detector or a surface changes

Refusal
The gate fails on a detector that resolves to no record, or a surface that names an unknown lens

Observation
None, because a lens is a way of reading structure; its detectors read source, not a running system

Evidence
Watched to fire and to accept: one suite plants a surface whose lens does not exist, another plants a detector that resolves to no record, and the bundled data validates clean

Authoritative side
The lens list and the algorithm records, which a surface and a detector cite

Depends on
Not answered

Shape it refuses
Not answered

### fractal

- Nature: self-similarity
- Universal axis: [abstraction](24-Ontology.Reasoning#reasoning-universal-axis-abstraction)

Details

Question
Does the same structure recur at different scales?

Fields
fractal-geometry, renormalisation

Surfaces
scale_duplication

Detectors
[Fractal Scale Duplication](23-Ontology.Algorithms#algorithms-fractal-scale-duplication)

How it is checked

Checked by
the detectors each lens names, which resolve to algorithms records and scan code for the lens's duplication shapes, the test-surface catalog, which pairs each lens with a dimension

Population
The code the lens's detectors scan, and every surface that names the lens

Freshness
A verdict stands until the scanned code, a detector or a surface changes

Refusal
The gate fails on a detector that resolves to no record, or a surface that names an unknown lens

Observation
None, because a lens is a way of reading structure; its detectors read source, not a running system

Evidence
Watched to fire and to accept: one suite plants a surface whose lens does not exist, another plants a detector that resolves to no record, and the bundled data validates clean

Authoritative side
The lens list and the algorithm records, which a surface and a detector cite

Depends on
Not answered

Shape it refuses
Not answered

### transformation

- Nature: transformation
- Universal axis: [dynamics](24-Ontology.Reasoning#reasoning-universal-axis-dynamics)

Details

Question
How does one state become another?

Fields
[algebra](24-Ontology.Reasoning#reasoning-math-domain-algebra), [computation](24-Ontology.Reasoning#reasoning-math-domain-computation)

Surfaces
none

Detectors
none

How it is checked

Checked by
the detectors each lens names, which resolve to algorithms records and scan code for the lens's duplication shapes, the test-surface catalog, which pairs each lens with a dimension

Population
The code the lens's detectors scan, and every surface that names the lens

Freshness
A verdict stands until the scanned code, a detector or a surface changes

Refusal
The gate fails on a detector that resolves to no record, or a surface that names an unknown lens

Observation
None, because a lens is a way of reading structure; its detectors read source, not a running system

Evidence
Watched to fire and to accept: one suite plants a surface whose lens does not exist, another plants a detector that resolves to no record, and the bundled data validates clean

Authoritative side
The lens list and the algorithm records, which a surface and a detector cite

Depends on
Not answered

Shape it refuses
Not answered

### invariant

- Nature: invariance
- Universal axis: [arrangement](24-Ontology.Reasoning#reasoning-universal-axis-arrangement)

Details

Question
What remains unchanged?

Fields
[topology](24-Ontology.Reasoning#reasoning-math-domain-topology), symmetry

Surfaces
none

Detectors
none

How it is checked

Checked by
the detectors each lens names, which resolve to algorithms records and scan code for the lens's duplication shapes, the test-surface catalog, which pairs each lens with a dimension

Population
The code the lens's detectors scan, and every surface that names the lens

Freshness
A verdict stands until the scanned code, a detector or a surface changes

Refusal
The gate fails on a detector that resolves to no record, or a surface that names an unknown lens

Observation
None, because a lens is a way of reading structure; its detectors read source, not a running system

Evidence
Watched to fire and to accept: one suite plants a surface whose lens does not exist, another plants a detector that resolves to no record, and the bundled data validates clean

Authoritative side
The lens list and the algorithm records, which a surface and a detector cite

Depends on
Not answered

Shape it refuses
Not answered

### optimization

- Nature: selection
- Universal axis: [abstraction](24-Ontology.Reasoning#reasoning-universal-axis-abstraction)

Details

Question
What is the best possible state?

Fields
operations-research

Surfaces
none

Detectors
none

How it is checked

Checked by
the detectors each lens names, which resolve to algorithms records and scan code for the lens's duplication shapes, the test-surface catalog, which pairs each lens with a dimension

Population
The code the lens's detectors scan, and every surface that names the lens

Freshness
A verdict stands until the scanned code, a detector or a surface changes

Refusal
The gate fails on a detector that resolves to no record, or a surface that names an unknown lens

Observation
None, because a lens is a way of reading structure; its detectors read source, not a running system

Evidence
Watched to fire and to accept: one suite plants a surface whose lens does not exist, another plants a detector that resolves to no record, and the bundled data validates clean

Authoritative side
The lens list and the algorithm records, which a surface and a detector cite

Depends on
Not answered

Shape it refuses
Not answered

### complexity

- Nature: difficulty
- Universal axis: [abstraction](24-Ontology.Reasoning#reasoning-universal-axis-abstraction)

Details

Question
How difficult is the transformation?

Fields
computation-theory

Surfaces
none

Detectors
none

How it is checked

Checked by
the detectors each lens names, which resolve to algorithms records and scan code for the lens's duplication shapes, the test-surface catalog, which pairs each lens with a dimension

Population
The code the lens's detectors scan, and every surface that names the lens

Freshness
A verdict stands until the scanned code, a detector or a surface changes

Refusal
The gate fails on a detector that resolves to no record, or a surface that names an unknown lens

Observation
None, because a lens is a way of reading structure; its detectors read source, not a running system

Evidence
Watched to fire and to accept: one suite plants a surface whose lens does not exist, another plants a detector that resolves to no record, and the bundled data validates clean

Authoritative side
The lens list and the algorithm records, which a surface and a detector cite

Depends on
Not answered

Shape it refuses
Not answered

## The modes

Each reasoning mode is listed with the practice it names and the techniques that work in it.

### observation

Details

Mode
identifying patterns or examples

Question
What is there?

Techniques
[static-analysis](24-Ontology.Reasoning#reasoning-technique-static-analysis), [runtime-validation](24-Ontology.Reasoning#reasoning-technique-runtime-validation), [profiling](24-Ontology.Reasoning#reasoning-technique-profiling), [heap-analysis](24-Ontology.Reasoning#reasoning-technique-heap-analysis), [monitoring](24-Ontology.Reasoning#reasoning-technique-monitoring)

How it is checked

Checked by
the ontology resolution gate over the techniques, nodes and structured-document constructs that name the mode, the model-step check for every model whose steps are modes

Population
Every technique, node, model step and document construct that names the mode

Freshness
A verdict stands until the mode list or a record that names a mode changes

Refusal
The gate fails on a technique, node, model step or construct that names a mode that does not exist

Observation
None, because a mode is a way of reasoning, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants a technique whose mode does not exist, and the bundled records validate clean

Authoritative side
The mode list, which every technique, node, step and construct that names a mode cites

Depends on
Not answered

Shape it refuses
Not answered

### description

Details

Mode
defining objects

Question
How can it be characterized?

Techniques
[tracing](24-Ontology.Reasoning#reasoning-technique-tracing)

How it is checked

Checked by
the ontology resolution gate over the techniques, nodes and structured-document constructs that name the mode, the model-step check for every model whose steps are modes

Population
Every technique, node, model step and document construct that names the mode

Freshness
A verdict stands until the mode list or a record that names a mode changes

Refusal
The gate fails on a technique, node, model step or construct that names a mode that does not exist

Observation
None, because a mode is a way of reasoning, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants a technique whose mode does not exist, and the bundled records validate clean

Authoritative side
The mode list, which every technique, node, step and construct that names a mode cites

Depends on
Not answered

Shape it refuses
Not answered

### comparison

Details

Mode
finding similarities and differences

Question
How is it similar or different?

Techniques
[unit-testing](24-Ontology.Reasoning#reasoning-technique-unit-testing), [integration-testing](24-Ontology.Reasoning#reasoning-technique-integration-testing), [end-to-end-testing](24-Ontology.Reasoning#reasoning-technique-end-to-end-testing), [differential-testing](24-Ontology.Reasoning#reasoning-technique-differential-testing), [contract-testing](24-Ontology.Reasoning#reasoning-technique-contract-testing), [assertion-checking](24-Ontology.Reasoning#reasoning-technique-assertion-checking), [read-after-write-verification](24-Ontology.Reasoning#reasoning-technique-read-after-write-verification)

How it is checked

Checked by
the ontology resolution gate over the techniques, nodes and structured-document constructs that name the mode, the model-step check for every model whose steps are modes

Population
Every technique, node, model step and document construct that names the mode

Freshness
A verdict stands until the mode list or a record that names a mode changes

Refusal
The gate fails on a technique, node, model step or construct that names a mode that does not exist

Observation
None, because a mode is a way of reasoning, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants a technique whose mode does not exist, and the bundled records validate clean

Authoritative side
The mode list, which every technique, node, step and construct that names a mode cites

Depends on
Not answered

Shape it refuses
Not answered

### classification

Details

Mode
grouping by properties

Question
Which kind is it?

Techniques
[property-based-testing](24-Ontology.Reasoning#reasoning-technique-property-based-testing)

How it is checked

Checked by
the ontology resolution gate over the techniques, nodes and structured-document constructs that name the mode, the model-step check for every model whose steps are modes

Population
Every technique, node, model step and document construct that names the mode

Freshness
A verdict stands until the mode list or a record that names a mode changes

Refusal
The gate fails on a technique, node, model step or construct that names a mode that does not exist

Observation
None, because a mode is a way of reasoning, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants a technique whose mode does not exist, and the bundled records validate clean

Authoritative side
The mode list, which every technique, node, step and construct that names a mode cites

Depends on
Not answered

Shape it refuses
Not answered

### abstraction

Details

Mode
removing irrelevant details

How it is checked

Checked by
the ontology resolution gate over the techniques, nodes and structured-document constructs that name the mode, the model-step check for every model whose steps are modes

Population
Every technique, node, model step and document construct that names the mode

Freshness
A verdict stands until the mode list or a record that names a mode changes

Refusal
The gate fails on a technique, node, model step or construct that names a mode that does not exist

Observation
None, because a mode is a way of reasoning, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants a technique whose mode does not exist, and the bundled records validate clean

Authoritative side
The mode list, which every technique, node, step and construct that names a mode cites

Depends on
Not answered

Shape it refuses
Not answered

### generalization

Details

Mode
extending examples into principles

How it is checked

Checked by
the ontology resolution gate over the techniques, nodes and structured-document constructs that name the mode, the model-step check for every model whose steps are modes

Population
Every technique, node, model step and document construct that names the mode

Freshness
A verdict stands until the mode list or a record that names a mode changes

Refusal
The gate fails on a technique, node, model step or construct that names a mode that does not exist

Observation
None, because a mode is a way of reasoning, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants a technique whose mode does not exist, and the bundled records validate clean

Authoritative side
The mode list, which every technique, node, step and construct that names a mode cites

Depends on
Not answered

Shape it refuses
Not answered

### formalization

Details

Mode
expressing ideas symbolically

How it is checked

Checked by
the ontology resolution gate over the techniques, nodes and structured-document constructs that name the mode, the model-step check for every model whose steps are modes

Population
Every technique, node, model step and document construct that names the mode

Freshness
A verdict stands until the mode list or a record that names a mode changes

Refusal
The gate fails on a technique, node, model step or construct that names a mode that does not exist

Observation
None, because a mode is a way of reasoning, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants a technique whose mode does not exist, and the bundled records validate clean

Authoritative side
The mode list, which every technique, node, step and construct that names a mode cites

Depends on
Not answered

Shape it refuses
Not answered

### explanation

Details

Mode
identifying mechanisms

Question
Why is it this way?

Techniques
[model-checking](24-Ontology.Reasoning#reasoning-technique-model-checking)

How it is checked

Checked by
the ontology resolution gate over the techniques, nodes and structured-document constructs that name the mode, the model-step check for every model whose steps are modes

Population
Every technique, node, model step and document construct that names the mode

Freshness
A verdict stands until the mode list or a record that names a mode changes

Refusal
The gate fails on a technique, node, model step or construct that names a mode that does not exist

Observation
None, because a mode is a way of reasoning, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants a technique whose mode does not exist, and the bundled records validate clean

Authoritative side
The mode list, which every technique, node, step and construct that names a mode cites

Depends on
Not answered

Shape it refuses
Not answered

### deduction

Details

Mode
deriving necessary consequences

How it is checked

Checked by
the ontology resolution gate over the techniques, nodes and structured-document constructs that name the mode, the model-step check for every model whose steps are modes

Population
Every technique, node, model step and document construct that names the mode

Freshness
A verdict stands until the mode list or a record that names a mode changes

Refusal
The gate fails on a technique, node, model step or construct that names a mode that does not exist

Observation
None, because a mode is a way of reasoning, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants a technique whose mode does not exist, and the bundled records validate clean

Authoritative side
The mode list, which every technique, node, step and construct that names a mode cites

Depends on
Not answered

Shape it refuses
Not answered

### construction

Details

Mode
building objects that satisfy rules

How it is checked

Checked by
the ontology resolution gate over the techniques, nodes and structured-document constructs that name the mode, the model-step check for every model whose steps are modes

Population
Every technique, node, model step and document construct that names the mode

Freshness
A verdict stands until the mode list or a record that names a mode changes

Refusal
The gate fails on a technique, node, model step or construct that names a mode that does not exist

Observation
None, because a mode is a way of reasoning, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants a technique whose mode does not exist, and the bundled records validate clean

Authoritative side
The mode list, which every technique, node, step and construct that names a mode cites

Depends on
Not answered

Shape it refuses
Not answered

### proof

Details

Mode
establishing certainty

How it is checked

Checked by
the ontology resolution gate over the techniques, nodes and structured-document constructs that name the mode, the model-step check for every model whose steps are modes

Population
Every technique, node, model step and document construct that names the mode

Freshness
A verdict stands until the mode list or a record that names a mode changes

Refusal
The gate fails on a technique, node, model step or construct that names a mode that does not exist

Observation
None, because a mode is a way of reasoning, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants a technique whose mode does not exist, and the bundled records validate clean

Authoritative side
The mode list, which every technique, node, step and construct that names a mode cites

Depends on
Not answered

Shape it refuses
Not answered

### prediction

Details

Mode
inferring future states

Question
What comes next?

Techniques
[load-testing](24-Ontology.Reasoning#reasoning-technique-load-testing), [stress-testing](24-Ontology.Reasoning#reasoning-technique-stress-testing)

How it is checked

Checked by
the ontology resolution gate over the techniques, nodes and structured-document constructs that name the mode, the model-step check for every model whose steps are modes

Population
Every technique, node, model step and document construct that names the mode

Freshness
A verdict stands until the mode list or a record that names a mode changes

Refusal
The gate fails on a technique, node, model step or construct that names a mode that does not exist

Observation
None, because a mode is a way of reasoning, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants a technique whose mode does not exist, and the bundled records validate clean

Authoritative side
The mode list, which every technique, node, step and construct that names a mode cites

Depends on
Not answered

Shape it refuses
Not answered

### optimization

Details

Mode
selecting preferred solutions

How it is checked

Checked by
the ontology resolution gate over the techniques, nodes and structured-document constructs that name the mode, the model-step check for every model whose steps are modes

Population
Every technique, node, model step and document construct that names the mode

Freshness
A verdict stands until the mode list or a record that names a mode changes

Refusal
The gate fails on a technique, node, model step or construct that names a mode that does not exist

Observation
None, because a mode is a way of reasoning, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants a technique whose mode does not exist, and the bundled records validate clean

Authoritative side
The mode list, which every technique, node, step and construct that names a mode cites

Depends on
Not answered

Shape it refuses
Not answered

### intervention

Details

Mode
modifying systems

Question
How can it be changed?

Techniques
[fault-injection](24-Ontology.Reasoning#reasoning-technique-fault-injection), [chaos-testing](24-Ontology.Reasoning#reasoning-technique-chaos-testing), [mutation-testing](24-Ontology.Reasoning#reasoning-technique-mutation-testing)

How it is checked

Checked by
the ontology resolution gate over the techniques, nodes and structured-document constructs that name the mode, the model-step check for every model whose steps are modes

Population
Every technique, node, model step and document construct that names the mode

Freshness
A verdict stands until the mode list or a record that names a mode changes

Refusal
The gate fails on a technique, node, model step or construct that names a mode that does not exist

Observation
None, because a mode is a way of reasoning, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants a technique whose mode does not exist, and the bundled records validate clean

Authoritative side
The mode list, which every technique, node, step and construct that names a mode cites

Depends on
Not answered

Shape it refuses
Not answered

### creation

Details

Mode
generating new structures

Question
Can new examples be produced?

Techniques
[fuzz-testing](24-Ontology.Reasoning#reasoning-technique-fuzz-testing)

How it is checked

Checked by
the ontology resolution gate over the techniques, nodes and structured-document constructs that name the mode, the model-step check for every model whose steps are modes

Population
Every technique, node, model step and document construct that names the mode

Freshness
A verdict stands until the mode list or a record that names a mode changes

Refusal
The gate fails on a technique, node, model step or construct that names a mode that does not exist

Observation
None, because a mode is a way of reasoning, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants a technique whose mode does not exist, and the bundled records validate clean

Authoritative side
The mode list, which every technique, node, step and construct that names a mode cites

Depends on
Not answered

Shape it refuses
Not answered

### reflection

Details

Mode
discovering the principles behind the examples

Question
What general principles emerge?

Techniques
[deterministic-replay](24-Ontology.Reasoning#reasoning-technique-deterministic-replay)

How it is checked

Checked by
the ontology resolution gate over the techniques, nodes and structured-document constructs that name the mode, the model-step check for every model whose steps are modes

Population
Every technique, node, model step and document construct that names the mode

Freshness
A verdict stands until the mode list or a record that names a mode changes

Refusal
The gate fails on a technique, node, model step or construct that names a mode that does not exist

Observation
None, because a mode is a way of reasoning, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants a technique whose mode does not exist, and the bundled records validate clean

Authoritative side
The mode list, which every technique, node, step and construct that names a mode cites

Depends on
Not answered

Shape it refuses
Not answered

## The representations

A result can be encoded in any of these representation layers.

### symbolic

Details

equations, formulas, notation

How it is checked

Checked by
the ontology resolution gate over the nodes and structured-document constructs that name the representation

Population
Every node and document construct that names the representation

Freshness
A verdict stands until the representations or a record that names one changes

Refusal
The gate fails on a node or construct that names a representation that does not exist

Observation
None, because a representation is a form of encoding, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants a node that names a missing representation, and the bundled references resolve

Authoritative side
The representation list, which every node and construct that names a representation cites

Depends on
Not answered

Shape it refuses
Not answered

### logical

Details

statements, predicates, proofs

How it is checked

Checked by
the ontology resolution gate over the nodes and structured-document constructs that name the representation

Population
Every node and document construct that names the representation

Freshness
A verdict stands until the representations or a record that names one changes

Refusal
The gate fails on a node or construct that names a representation that does not exist

Observation
None, because a representation is a form of encoding, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants a node that names a missing representation, and the bundled references resolve

Authoritative side
The representation list, which every node and construct that names a representation cites

Depends on
Not answered

Shape it refuses
Not answered

### numerical

Details

numbers, quantities, measurements

How it is checked

Checked by
the ontology resolution gate over the nodes and structured-document constructs that name the representation

Population
Every node and document construct that names the representation

Freshness
A verdict stands until the representations or a record that names one changes

Refusal
The gate fails on a node or construct that names a representation that does not exist

Observation
None, because a representation is a form of encoding, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants a node that names a missing representation, and the bundled references resolve

Authoritative side
The representation list, which every node and construct that names a representation cites

Depends on
Not answered

Shape it refuses
Not answered

### algebraic

Details

operations, groups, fields

How it is checked

Checked by
the ontology resolution gate over the nodes and structured-document constructs that name the representation

Population
Every node and document construct that names the representation

Freshness
A verdict stands until the representations or a record that names one changes

Refusal
The gate fails on a node or construct that names a representation that does not exist

Observation
None, because a representation is a form of encoding, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants a node that names a missing representation, and the bundled references resolve

Authoritative side
The representation list, which every node and construct that names a representation cites

Depends on
Not answered

Shape it refuses
Not answered

### geometric

Details

shapes, coordinates, spaces

How it is checked

Checked by
the ontology resolution gate over the nodes and structured-document constructs that name the representation

Population
Every node and document construct that names the representation

Freshness
A verdict stands until the representations or a record that names one changes

Refusal
The gate fails on a node or construct that names a representation that does not exist

Observation
None, because a representation is a form of encoding, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants a node that names a missing representation, and the bundled references resolve

Authoritative side
The representation list, which every node and construct that names a representation cites

Depends on
Not answered

Shape it refuses
Not answered

### topological

Details

connectivity, continuity

How it is checked

Checked by
the ontology resolution gate over the nodes and structured-document constructs that name the representation

Population
Every node and document construct that names the representation

Freshness
A verdict stands until the representations or a record that names one changes

Refusal
The gate fails on a node or construct that names a representation that does not exist

Observation
None, because a representation is a form of encoding, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants a node that names a missing representation, and the bundled references resolve

Authoritative side
The representation list, which every node and construct that names a representation cites

Depends on
Not answered

Shape it refuses
Not answered

### graphical

Details

diagrams, graphs, networks

How it is checked

Checked by
the ontology resolution gate over the nodes and structured-document constructs that name the representation

Population
Every node and document construct that names the representation

Freshness
A verdict stands until the representations or a record that names one changes

Refusal
The gate fails on a node or construct that names a representation that does not exist

Observation
None, because a representation is a form of encoding, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants a node that names a missing representation, and the bundled references resolve

Authoritative side
The representation list, which every node and construct that names a representation cites

Depends on
Not answered

Shape it refuses
Not answered

### matrix

Details

linear transformations

How it is checked

Checked by
the ontology resolution gate over the nodes and structured-document constructs that name the representation

Population
Every node and document construct that names the representation

Freshness
A verdict stands until the representations or a record that names one changes

Refusal
The gate fails on a node or construct that names a representation that does not exist

Observation
None, because a representation is a form of encoding, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants a node that names a missing representation, and the bundled references resolve

Authoritative side
The representation list, which every node and construct that names a representation cites

Depends on
Not answered

Shape it refuses
Not answered

### functional

Details

mappings between spaces

How it is checked

Checked by
the ontology resolution gate over the nodes and structured-document constructs that name the representation

Population
Every node and document construct that names the representation

Freshness
A verdict stands until the representations or a record that names one changes

Refusal
The gate fails on a node or construct that names a representation that does not exist

Observation
None, because a representation is a form of encoding, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants a node that names a missing representation, and the bundled references resolve

Authoritative side
The representation list, which every node and construct that names a representation cites

Depends on
Not answered

Shape it refuses
Not answered

### information-theoretic

Details

entropy, encoding, compression

How it is checked

Checked by
the ontology resolution gate over the nodes and structured-document constructs that name the representation

Population
Every node and document construct that names the representation

Freshness
A verdict stands until the representations or a record that names one changes

Refusal
The gate fails on a node or construct that names a representation that does not exist

Observation
None, because a representation is a form of encoding, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants a node that names a missing representation, and the bundled references resolve

Authoritative side
The representation list, which every node and construct that names a representation cites

Depends on
Not answered

Shape it refuses
Not answered

### probabilistic

Details

distributions and likelihoods

How it is checked

Checked by
the ontology resolution gate over the nodes and structured-document constructs that name the representation

Population
Every node and document construct that names the representation

Freshness
A verdict stands until the representations or a record that names one changes

Refusal
The gate fails on a node or construct that names a representation that does not exist

Observation
None, because a representation is a form of encoding, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants a node that names a missing representation, and the bundled references resolve

Authoritative side
The representation list, which every node and construct that names a representation cites

Depends on
Not answered

Shape it refuses
Not answered

### dynamical

Details

state transitions

How it is checked

Checked by
the ontology resolution gate over the nodes and structured-document constructs that name the representation

Population
Every node and document construct that names the representation

Freshness
A verdict stands until the representations or a record that names one changes

Refusal
The gate fails on a node or construct that names a representation that does not exist

Observation
None, because a representation is a form of encoding, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants a node that names a missing representation, and the bundled references resolve

Authoritative side
The representation list, which every node and construct that names a representation cites

Depends on
Not answered

Shape it refuses
Not answered

### computational

Details

algorithms and programs

How it is checked

Checked by
the ontology resolution gate over the nodes and structured-document constructs that name the representation

Population
Every node and document construct that names the representation

Freshness
A verdict stands until the representations or a record that names one changes

Refusal
The gate fails on a node or construct that names a representation that does not exist

Observation
None, because a representation is a form of encoding, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants a node that names a missing representation, and the bundled references resolve

Authoritative side
The representation list, which every node and construct that names a representation cites

Depends on
Not answered

Shape it refuses
Not answered

### categorical

Details

objects and morphisms

How it is checked

Checked by
the ontology resolution gate over the nodes and structured-document constructs that name the representation

Population
Every node and document construct that names the representation

Freshness
A verdict stands until the representations or a record that names one changes

Refusal
The gate fails on a node or construct that names a representation that does not exist

Observation
None, because a representation is a form of encoding, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants a node that names a missing representation, and the bundled references resolve

Authoritative side
The representation list, which every node and construct that names a representation cites

Depends on
Not answered

Shape it refuses
Not answered

## The pattern types

Each pattern type is listed with the mathematical viewpoint it takes.

### symbolic

Details

formal systems and equations

How it is checked

Checked by
the ontology resolution gate over every ground that names the pattern type

Population
Every construct and record that grounds the pattern type

Freshness
A verdict stands until the pattern types or a record that names one changes

Refusal
The gate fails on a ground that names a pattern type that does not exist

Observation
None, because a pattern type is a viewpoint on structure, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants a ground whose kind exists and whose id does not, and a ground filed under the wrong kind, and passes a well-formed one

Authoritative side
The pattern type list, which every ground that names a type cites

Depends on
Not answered

Shape it refuses
Not answered

### numerical

Details

quantity and arithmetic

How it is checked

Checked by
the ontology resolution gate over every ground that names the pattern type

Population
Every construct and record that grounds the pattern type

Freshness
A verdict stands until the pattern types or a record that names one changes

Refusal
The gate fails on a ground that names a pattern type that does not exist

Observation
None, because a pattern type is a viewpoint on structure, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants a ground whose kind exists and whose id does not, and a ground filed under the wrong kind, and passes a well-formed one

Authoritative side
The pattern type list, which every ground that names a type cites

Depends on
Not answered

Shape it refuses
Not answered

### algebraic

Details

operations and transformations

How it is checked

Checked by
the ontology resolution gate over every ground that names the pattern type

Population
Every construct and record that grounds the pattern type

Freshness
A verdict stands until the pattern types or a record that names one changes

Refusal
The gate fails on a ground that names a pattern type that does not exist

Observation
None, because a pattern type is a viewpoint on structure, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants a ground whose kind exists and whose id does not, and a ground filed under the wrong kind, and passes a well-formed one

Authoritative side
The pattern type list, which every ground that names a type cites

Depends on
Not answered

Shape it refuses
Not answered

### geometric

Details

shape and space

How it is checked

Checked by
the ontology resolution gate over every ground that names the pattern type

Population
Every construct and record that grounds the pattern type

Freshness
A verdict stands until the pattern types or a record that names one changes

Refusal
The gate fails on a ground that names a pattern type that does not exist

Observation
None, because a pattern type is a viewpoint on structure, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants a ground whose kind exists and whose id does not, and a ground filed under the wrong kind, and passes a well-formed one

Authoritative side
The pattern type list, which every ground that names a type cites

Depends on
Not answered

Shape it refuses
Not answered

### topological

Details

connectivity and invariance

How it is checked

Checked by
the ontology resolution gate over every ground that names the pattern type

Population
Every construct and record that grounds the pattern type

Freshness
A verdict stands until the pattern types or a record that names one changes

Refusal
The gate fails on a ground that names a pattern type that does not exist

Observation
None, because a pattern type is a viewpoint on structure, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants a ground whose kind exists and whose id does not, and a ground filed under the wrong kind, and passes a well-formed one

Authoritative side
The pattern type list, which every ground that names a type cites

Depends on
Not answered

Shape it refuses
Not answered

### logical

Details

truth and implication

How it is checked

Checked by
the ontology resolution gate over every ground that names the pattern type

Population
Every construct and record that grounds the pattern type

Freshness
A verdict stands until the pattern types or a record that names one changes

Refusal
The gate fails on a ground that names a pattern type that does not exist

Observation
None, because a pattern type is a viewpoint on structure, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants a ground whose kind exists and whose id does not, and a ground filed under the wrong kind, and passes a well-formed one

Authoritative side
The pattern type list, which every ground that names a type cites

Depends on
Not answered

Shape it refuses
Not answered

### combinatorial

Details

possible arrangements

How it is checked

Checked by
the ontology resolution gate over every ground that names the pattern type

Population
Every construct and record that grounds the pattern type

Freshness
A verdict stands until the pattern types or a record that names one changes

Refusal
The gate fails on a ground that names a pattern type that does not exist

Observation
None, because a pattern type is a viewpoint on structure, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants a ground whose kind exists and whose id does not, and a ground filed under the wrong kind, and passes a well-formed one

Authoritative side
The pattern type list, which every ground that names a type cites

Depends on
Not answered

Shape it refuses
Not answered

### statistical

Details

distribution and variation

How it is checked

Checked by
the ontology resolution gate over every ground that names the pattern type

Population
Every construct and record that grounds the pattern type

Freshness
A verdict stands until the pattern types or a record that names one changes

Refusal
The gate fails on a ground that names a pattern type that does not exist

Observation
None, because a pattern type is a viewpoint on structure, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants a ground whose kind exists and whose id does not, and a ground filed under the wrong kind, and passes a well-formed one

Authoritative side
The pattern type list, which every ground that names a type cites

Depends on
Not answered

Shape it refuses
Not answered

### probabilistic

Details

randomness and uncertainty

How it is checked

Checked by
the ontology resolution gate over every ground that names the pattern type

Population
Every construct and record that grounds the pattern type

Freshness
A verdict stands until the pattern types or a record that names one changes

Refusal
The gate fails on a ground that names a pattern type that does not exist

Observation
None, because a pattern type is a viewpoint on structure, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants a ground whose kind exists and whose id does not, and a ground filed under the wrong kind, and passes a well-formed one

Authoritative side
The pattern type list, which every ground that names a type cites

Depends on
Not answered

Shape it refuses
Not answered

### information

Details

compression and complexity

How it is checked

Checked by
the ontology resolution gate over every ground that names the pattern type

Population
Every construct and record that grounds the pattern type

Freshness
A verdict stands until the pattern types or a record that names one changes

Refusal
The gate fails on a ground that names a pattern type that does not exist

Observation
None, because a pattern type is a viewpoint on structure, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants a ground whose kind exists and whose id does not, and a ground filed under the wrong kind, and passes a well-formed one

Authoritative side
The pattern type list, which every ground that names a type cites

Depends on
Not answered

Shape it refuses
Not answered

### dynamical

Details

change over time

How it is checked

Checked by
the ontology resolution gate over every ground that names the pattern type

Population
Every construct and record that grounds the pattern type

Freshness
A verdict stands until the pattern types or a record that names one changes

Refusal
The gate fails on a ground that names a pattern type that does not exist

Observation
None, because a pattern type is a viewpoint on structure, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants a ground whose kind exists and whose id does not, and a ground filed under the wrong kind, and passes a well-formed one

Authoritative side
The pattern type list, which every ground that names a type cites

Depends on
Not answered

Shape it refuses
Not answered

### computational

Details

procedures and algorithms

How it is checked

Checked by
the ontology resolution gate over every ground that names the pattern type

Population
Every construct and record that grounds the pattern type

Freshness
A verdict stands until the pattern types or a record that names one changes

Refusal
The gate fails on a ground that names a pattern type that does not exist

Observation
None, because a pattern type is a viewpoint on structure, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants a ground whose kind exists and whose id does not, and a ground filed under the wrong kind, and passes a well-formed one

Authoritative side
The pattern type list, which every ground that names a type cites

Depends on
Not answered

Shape it refuses
Not answered

### categorical

Details

relationships between structures

How it is checked

Checked by
the ontology resolution gate over every ground that names the pattern type

Population
Every construct and record that grounds the pattern type

Freshness
A verdict stands until the pattern types or a record that names one changes

Refusal
The gate fails on a ground that names a pattern type that does not exist

Observation
None, because a pattern type is a viewpoint on structure, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants a ground whose kind exists and whose id does not, and a ground filed under the wrong kind, and passes a well-formed one

Authoritative side
The pattern type list, which every ground that names a type cites

Depends on
Not answered

Shape it refuses
Not answered

### fractal

Details

recursive self-similarity

How it is checked

Checked by
the ontology resolution gate over every ground that names the pattern type

Population
Every construct and record that grounds the pattern type

Freshness
A verdict stands until the pattern types or a record that names one changes

Refusal
The gate fails on a ground that names a pattern type that does not exist

Observation
None, because a pattern type is a viewpoint on structure, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants a ground whose kind exists and whose id does not, and a ground filed under the wrong kind, and passes a well-formed one

Authoritative side
The pattern type list, which every ground that names a type cites

Depends on
Not answered

Shape it refuses
Not answered

## The models

The models are sequences that restate the same cycle from different starting points.

### ontogenesis

- Question: How does a pattern come to be?
- Recursion: emergence → difference

Details

Sequence
[existence](24-Ontology.Reasoning#reasoning-substrate-node-existence) → [difference](24-Ontology.Reasoning#reasoning-substrate-node-difference) → [relation](24-Ontology.Reasoning#reasoning-substrate-node-relation) → [structure](24-Ontology.Reasoning#reasoning-substrate-node-structure) → [transformation](24-Ontology.Reasoning#reasoning-substrate-node-transformation) → [constraint](24-Ontology.Reasoning#reasoning-substrate-node-constraint) → [emergence](24-Ontology.Reasoning#reasoning-substrate-node-emergence)

How it is checked

Checked by
the model-step check, which holds every step to the model's declared step kind, the document-type check, which requires every structured document type to name a model

Population
Every model, its steps, and every document type that names it

Freshness
A verdict stands until the model, its step kind or a document type that names it changes

Refusal
The gate fails on a step outside the declared kind, or a document type whose model does not resolve

Observation
None, because a model is a sequence of reasoning steps, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: one suite plants a step outside the model's step kind, another plants a document type whose model does not resolve, and the bundled data validates clean

Authoritative side
The model's declared step kind, which each step conforms to, and the model, which a document type cites

Depends on
Not answered

Shape it refuses
Not answered

### epistemology

- Question: How is a pattern known?

Details

Sequence
[observation](24-Ontology.Reasoning#reasoning-mode-observation) → [description](24-Ontology.Reasoning#reasoning-mode-description) → [comparison](24-Ontology.Reasoning#reasoning-mode-comparison) → [classification](24-Ontology.Reasoning#reasoning-mode-classification) → [explanation](24-Ontology.Reasoning#reasoning-mode-explanation) → [prediction](24-Ontology.Reasoning#reasoning-mode-prediction) → [intervention](24-Ontology.Reasoning#reasoning-mode-intervention) → [creation](24-Ontology.Reasoning#reasoning-mode-creation) → [reflection](24-Ontology.Reasoning#reasoning-mode-reflection)

How it is checked

Checked by
the model-step check, which holds every step to the model's declared step kind, the document-type check, which requires every structured document type to name a model

Population
Every model, its steps, and every document type that names it

Freshness
A verdict stands until the model, its step kind or a document type that names it changes

Refusal
The gate fails on a step outside the declared kind, or a document type whose model does not resolve

Observation
None, because a model is a sequence of reasoning steps, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: one suite plants a step outside the model's step kind, another plants a document type whose model does not resolve, and the bundled data validates clean

Authoritative side
The model's declared step kind, which each step conforms to, and the model, which a document type cites

Depends on
Not answered

Shape it refuses
Not answered

### cognition

- Question: How does a system perceive, act, and adapt?
- Recursion: evolution → difference

Details

Sequence
existence → difference → relation → structure → transformation → constraint → emergence → representation → memory → prediction → action → feedback → evolution

How it is checked

Checked by
the model-step check, which holds every step to the model's declared step kind, the document-type check, which requires every structured document type to name a model

Population
Every model, its steps, and every document type that names it

Freshness
A verdict stands until the model, its step kind or a document type that names it changes

Refusal
The gate fails on a step outside the declared kind, or a document type whose model does not resolve

Observation
None, because a model is a sequence of reasoning steps, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: one suite plants a step outside the model's step kind, another plants a document type whose model does not resolve, and the bundled data validates clean

Authoritative side
The model's declared step kind, which each step conforms to, and the model, which a document type cites

Depends on
Not answered

Shape it refuses
Not answered

### pattern-cycle

- Question: How does pattern-work proceed?
- Recursion: create → exist

Details

Sequence
exist → differentiate → relate → organize → transform → constrain → stabilize → represent → reasoning → predict → create

How it is checked

Checked by
the model-step check, which holds every step to the model's declared step kind, the document-type check, which requires every structured document type to name a model

Population
Every model, its steps, and every document type that names it

Freshness
A verdict stands until the model, its step kind or a document type that names it changes

Refusal
The gate fails on a step outside the declared kind, or a document type whose model does not resolve

Observation
None, because a model is a sequence of reasoning steps, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: one suite plants a step outside the model's step kind, another plants a document type whose model does not resolve, and the bundled data validates clean

Authoritative side
The model's declared step kind, which each step conforms to, and the model, which a document type cites

Depends on
Not answered

Shape it refuses
Not answered

## The universal axes

The five universal axes are listed with the dimensions each one subsumes and the lenses that sit on it.

### existence

Details

Question
What entities are present?

Subsumes
[identity](24-Ontology.Reasoning#reasoning-dimension-identity)

How it is checked

Checked by
the ontology resolution gate, which requires every lens to name a universal axis that exists

Population
Every lens that names the universal axis

Freshness
A verdict stands until the universal axes or a lens changes

Refusal
The gate fails on a lens that names a universal axis that does not exist

Observation
None, because a universal axis groups lenses, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants a lens whose universal axis does not exist, and the bundled lenses validate clean

Authoritative side
The universal axis list, which every lens cites

Depends on
Not answered

Shape it refuses
Not answered

### arrangement

Details

Question
How are they organized?

Subsumes
[structure](24-Ontology.Reasoning#reasoning-dimension-structure), [space](24-Ontology.Reasoning#reasoning-dimension-space)

Lenses
[structural](24-Ontology.Reasoning#reasoning-lens-structure), [spatial](24-Ontology.Reasoning#reasoning-lens-space), [invariant](24-Ontology.Reasoning#reasoning-lens-invariant)

How it is checked

Checked by
the ontology resolution gate, which requires every lens to name a universal axis that exists

Population
Every lens that names the universal axis

Freshness
A verdict stands until the universal axes or a lens changes

Refusal
The gate fails on a lens that names a universal axis that does not exist

Observation
None, because a universal axis groups lenses, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants a lens whose universal axis does not exist, and the bundled lenses validate clean

Authoritative side
The universal axis list, which every lens cites

Depends on
Not answered

Shape it refuses
Not answered

### dynamics

Details

Question
How do they change?

Subsumes
[time](24-Ontology.Reasoning#reasoning-dimension-time), [change](24-Ontology.Reasoning#reasoning-dimension-change)

Lenses
[temporal](24-Ontology.Reasoning#reasoning-lens-time), [frequency](24-Ontology.Reasoning#reasoning-lens-frequency), [sequential](24-Ontology.Reasoning#reasoning-lens-sequential), [evolutionary](24-Ontology.Reasoning#reasoning-lens-change), [transformational](24-Ontology.Reasoning#reasoning-lens-transformation)

How it is checked

Checked by
the ontology resolution gate, which requires every lens to name a universal axis that exists

Population
Every lens that names the universal axis

Freshness
A verdict stands until the universal axes or a lens changes

Refusal
The gate fails on a lens that names a universal axis that does not exist

Observation
None, because a universal axis groups lenses, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants a lens whose universal axis does not exist, and the bundled lenses validate clean

Authoritative side
The universal axis list, which every lens cites

Depends on
Not answered

Shape it refuses
Not answered

### interaction

Details

Question
How do they influence one another?

Subsumes
[relation](24-Ontology.Reasoning#reasoning-dimension-relation), [behavior](24-Ontology.Reasoning#reasoning-dimension-behavior), [cause](24-Ontology.Reasoning#reasoning-dimension-cause)

Lenses
[relational](24-Ontology.Reasoning#reasoning-lens-relation), [behavioral](24-Ontology.Reasoning#reasoning-lens-behavior), [causal](24-Ontology.Reasoning#reasoning-lens-cause)

How it is checked

Checked by
the ontology resolution gate, which requires every lens to name a universal axis that exists

Population
Every lens that names the universal axis

Freshness
A verdict stands until the universal axes or a lens changes

Refusal
The gate fails on a lens that names a universal axis that does not exist

Observation
None, because a universal axis groups lenses, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants a lens whose universal axis does not exist, and the bundled lenses validate clean

Authoritative side
The universal axis list, which every lens cites

Depends on
Not answered

Shape it refuses
Not answered

### abstraction

Details

Question
What meaning or principle can be inferred?

Subsumes
[meaning](24-Ontology.Reasoning#reasoning-dimension-meaning), [function](24-Ontology.Reasoning#reasoning-dimension-function), [probability](24-Ontology.Reasoning#reasoning-dimension-probability)

Lenses
[statistical](24-Ontology.Reasoning#reasoning-lens-statistical), [functional](24-Ontology.Reasoning#reasoning-lens-function), [semantic](24-Ontology.Reasoning#reasoning-lens-meaning), [predictive](24-Ontology.Reasoning#reasoning-lens-prediction), [anomaly](24-Ontology.Reasoning#reasoning-lens-anomaly), [fractal](24-Ontology.Reasoning#reasoning-lens-fractal), [optimization](24-Ontology.Reasoning#reasoning-lens-optimization), [complexity](24-Ontology.Reasoning#reasoning-lens-complexity)

How it is checked

Checked by
the ontology resolution gate, which requires every lens to name a universal axis that exists

Population
Every lens that names the universal axis

Freshness
A verdict stands until the universal axes or a lens changes

Refusal
The gate fails on a lens that names a universal axis that does not exist

Observation
None, because a universal axis groups lenses, and nothing observes it while a run executes

Evidence
Watched to fire and to accept: a suite plants a lens whose universal axis does not exist, and the bundled lenses validate clean

Authoritative side
The universal axis list, which every lens cites

Depends on
Not answered

Shape it refuses
Not answered

## The test surfaces

The test surfaces are what a system can be wrong about. Each is a dimension seen through a lens, listed with the invariant that must hold, the techniques that observe it, the predicate and what grounds it, the evidence it requires and the verdicts it can return. The architecture page reads the same grid in [what can drift, seen through how it drifts](18-Architecture.Coverage#what-can-drift-seen-through-how-it-drifts).

### semantic-correctness

- Dimension: [meaning](24-Ontology.Reasoning#reasoning-dimension-meaning)
- Lens: [semantic](24-Ontology.Reasoning#reasoning-lens-meaning)
- Invariant: [correct-outputs](24-Ontology.Reasoning#reasoning-invariant-correct-outputs)
- Predicate: [equivalence](26-Ontology.Schema#vocabulary-predicate-type-equivalence)

Details

Fit
An output is correct when it signifies what the input asked for, so the surface compares the meaning of the result with the meaning expected.

Failure modes
wrong value, incorrect algorithm, wrong computation

Techniques
[unit-testing](24-Ontology.Reasoning#reasoning-technique-unit-testing), [property-based-testing](24-Ontology.Reasoning#reasoning-technique-property-based-testing), [differential-testing](24-Ontology.Reasoning#reasoning-technique-differential-testing), [assertion-checking](24-Ontology.Reasoning#reasoning-technique-assertion-checking)

Predicate grounds
[ver-ground-truth](24-Ontology.Reasoning#reasoning-node-ver-ground-truth)

Evidence
[test-result](26-Ontology.Schema#vocabulary-evidence-source-test-result) · required

Evidence grounds
[ver-evidence](24-Ontology.Reasoning#reasoning-node-ver-evidence)

Verdicts
[pass](26-Ontology.Schema#vocabulary-verdict-pass), [fail](26-Ontology.Schema#vocabulary-verdict-fail), [unknown](26-Ontology.Schema#vocabulary-verdict-unknown)

Predicate

```text
output(input) = expected(input)
```

How it is checked

Checked by
the techniques each surface lists, whose results the surface's predicate and evidence decide, the covered-surfaces check, which validates every surface a module declares covered

Population
Every module that declares the surface covered, and the code under that module

Freshness
A verdict stands until the module's code, its declaration or the surface changes

Refusal
The covered-surfaces check fails a module that declares an unknown surface; a surface whose evidence is empty stays unknown, never pass

Observation
The runtime techniques among the surface's list, which locate failures without certifying their absence

Evidence
Watched to fire and to accept: a suite plants a surface with no techniques, an empty verdict domain, a blank predicate and a colliding cell, and the bundled surfaces validate clean

Authoritative side
The evidence the surface's techniques produce, which the verdict is decided from, so an empty evidence set leaves it unknown

Depends on
Not answered

Shape it refuses
Not answered

### functional-correctness

- Dimension: [function](24-Ontology.Reasoning#reasoning-dimension-function)
- Lens: [behavioral](24-Ontology.Reasoning#reasoning-lens-behavior)
- Invariant: [correct-state-evolution](24-Ontology.Reasoning#reasoning-invariant-correct-state-evolution)
- Predicate: [invariant](26-Ontology.Schema#vocabulary-predicate-type-invariant)

Details

Fit
A workflow fulfils its role through the actions it takes, so the surface reads the role from the transitions the system actually performs.

Failure modes
invalid workflow, missing transition, incorrect business rule

Techniques
[integration-testing](24-Ontology.Reasoning#reasoning-technique-integration-testing), [model-checking](24-Ontology.Reasoning#reasoning-technique-model-checking)

Predicate grounds
[ver-ground-truth](24-Ontology.Reasoning#reasoning-node-ver-ground-truth)

Evidence
[test-result](26-Ontology.Schema#vocabulary-evidence-source-test-result) · required

Evidence grounds
[ver-evidence](24-Ontology.Reasoning#reasoning-node-ver-evidence)

Verdicts
[pass](26-Ontology.Schema#vocabulary-verdict-pass), [fail](26-Ontology.Schema#vocabulary-verdict-fail), [unknown](26-Ontology.Schema#vocabulary-verdict-unknown)

Predicate

```text
transition in allowedTransitions
```

How it is checked

Checked by
the techniques each surface lists, whose results the surface's predicate and evidence decide, the covered-surfaces check, which validates every surface a module declares covered

Population
Every module that declares the surface covered, and the code under that module

Freshness
A verdict stands until the module's code, its declaration or the surface changes

Refusal
The covered-surfaces check fails a module that declares an unknown surface; a surface whose evidence is empty stays unknown, never pass

Observation
The runtime techniques among the surface's list, which locate failures without certifying their absence

Evidence
Watched to fire and to accept: a suite plants a surface with no techniques, an empty verdict domain, a blank predicate and a colliding cell, and the bundled surfaces validate clean

Authoritative side
The evidence the surface's techniques produce, which the verdict is decided from, so an empty evidence set leaves it unknown

Depends on
Not answered

Shape it refuses
Not answered

### state-correctness

- Dimension: [state](24-Ontology.Reasoning#reasoning-dimension-state)
- Lens: [sequential](24-Ontology.Reasoning#reasoning-lens-sequential)
- Invariant: [valid-state-transitions](24-Ontology.Reasoning#reasoning-invariant-valid-state-transitions)
- Predicate: [temporal-order](26-Ontology.Schema#vocabulary-predicate-type-temporal-order)

Details

Fit
A state is valid only relative to the one before it, so the surface checks conditions in the order they occur.

Failure modes
invalid state, broken state transitions, violated lifecycle rules

Techniques
[assertion-checking](24-Ontology.Reasoning#reasoning-technique-assertion-checking), [property-based-testing](24-Ontology.Reasoning#reasoning-technique-property-based-testing)

Predicate grounds
[ver-ground-truth](24-Ontology.Reasoning#reasoning-node-ver-ground-truth)

Evidence
[test-result](26-Ontology.Schema#vocabulary-evidence-source-test-result) · required

Evidence grounds
[ver-evidence](24-Ontology.Reasoning#reasoning-node-ver-evidence)

Verdicts
[pass](26-Ontology.Schema#vocabulary-verdict-pass), [fail](26-Ontology.Schema#vocabulary-verdict-fail), [unknown](26-Ontology.Schema#vocabulary-verdict-unknown)

Predicate

```text
state[t+1] in next(state[t])
```

How it is checked

Checked by
the techniques each surface lists, whose results the surface's predicate and evidence decide, the covered-surfaces check, which validates every surface a module declares covered

Population
Every module that declares the surface covered, and the code under that module

Freshness
A verdict stands until the module's code, its declaration or the surface changes

Refusal
The covered-surfaces check fails a module that declares an unknown surface; a surface whose evidence is empty stays unknown, never pass

Observation
The runtime techniques among the surface's list, which locate failures without certifying their absence

Evidence
Watched to fire and to accept: a suite plants a surface with no techniques, an empty verdict domain, a blank predicate and a colliding cell, and the bundled surfaces validate clean

Authoritative side
The evidence the surface's techniques produce, which the verdict is decided from, so an empty evidence set leaves it unknown

Depends on
Not answered

Shape it refuses
Not answered

### interface-correctness

- Dimension: [structure](24-Ontology.Reasoning#reasoning-dimension-structure)
- Lens: [structural](24-Ontology.Reasoning#reasoning-lens-structure)
- Invariant: [valid-interfaces-and-contracts](24-Ontology.Reasoning#reasoning-invariant-valid-interfaces-and-contracts)
- Predicate: [schema](26-Ontology.Schema#vocabulary-predicate-type-schema)

Details

Fit
A contract is an arrangement of fields and types, so the surface compares the shape of a payload with the shape the contract declares.

Failure modes
invalid input/output shape, schema mismatch, contract violation

Techniques
[runtime-validation](24-Ontology.Reasoning#reasoning-technique-runtime-validation), [contract-testing](24-Ontology.Reasoning#reasoning-technique-contract-testing)

Predicate grounds
[ver-ground-truth](24-Ontology.Reasoning#reasoning-node-ver-ground-truth)

Evidence
[test-result](26-Ontology.Schema#vocabulary-evidence-source-test-result) · required

Evidence grounds
[ver-evidence](24-Ontology.Reasoning#reasoning-node-ver-evidence)

Verdicts
[pass](26-Ontology.Schema#vocabulary-verdict-pass), [fail](26-Ontology.Schema#vocabulary-verdict-fail), [unknown](26-Ontology.Schema#vocabulary-verdict-unknown)

Predicate

```text
payload models declaredSchema
```

How it is checked

Checked by
the techniques each surface lists, whose results the surface's predicate and evidence decide, the covered-surfaces check, which validates every surface a module declares covered

Population
Every module that declares the surface covered, and the code under that module

Freshness
A verdict stands until the module's code, its declaration or the surface changes

Refusal
The covered-surfaces check fails a module that declares an unknown surface; a surface whose evidence is empty stays unknown, never pass

Observation
The runtime techniques among the surface's list, which locate failures without certifying their absence

Evidence
Watched to fire and to accept: a suite plants a surface with no techniques, an empty verdict domain, a blank predicate and a colliding cell, and the bundled surfaces validate clean

Authoritative side
The evidence the surface's techniques produce, which the verdict is decided from, so an empty evidence set leaves it unknown

Depends on
Not answered

Shape it refuses
Not answered

### interaction-correctness

- Dimension: [relation](24-Ontology.Reasoning#reasoning-dimension-relation)
- Lens: [relational](24-Ontology.Reasoning#reasoning-lens-relation)
- Invariant: [correct-interactions](24-Ontology.Reasoning#reasoning-invariant-correct-interactions)
- Predicate: [equivalence](26-Ontology.Schema#vocabulary-predicate-type-equivalence)

Details

Fit
An interaction is the connection between two components, so the surface checks each request against the response its counterpart owes.

Failure modes
wrong API response, incorrect UI behavior, invalid component communication

Techniques
[end-to-end-testing](24-Ontology.Reasoning#reasoning-technique-end-to-end-testing), [contract-testing](24-Ontology.Reasoning#reasoning-technique-contract-testing), [integration-testing](24-Ontology.Reasoning#reasoning-technique-integration-testing)

Predicate grounds
[ver-ground-truth](24-Ontology.Reasoning#reasoning-node-ver-ground-truth)

Evidence
[test-result](26-Ontology.Schema#vocabulary-evidence-source-test-result) · required

Evidence grounds
[ver-evidence](24-Ontology.Reasoning#reasoning-node-ver-evidence)

Verdicts
[pass](26-Ontology.Schema#vocabulary-verdict-pass), [fail](26-Ontology.Schema#vocabulary-verdict-fail), [unknown](26-Ontology.Schema#vocabulary-verdict-unknown)

Predicate

```text
response = contract(request)
```

How it is checked

Checked by
the techniques each surface lists, whose results the surface's predicate and evidence decide, the covered-surfaces check, which validates every surface a module declares covered

Population
Every module that declares the surface covered, and the code under that module

Freshness
A verdict stands until the module's code, its declaration or the surface changes

Refusal
The covered-surfaces check fails a module that declares an unknown surface; a surface whose evidence is empty stays unknown, never pass

Observation
The runtime techniques among the surface's list, which locate failures without certifying their absence

Evidence
Watched to fire and to accept: a suite plants a surface with no techniques, an empty verdict domain, a blank predicate and a colliding cell, and the bundled surfaces validate clean

Authoritative side
The evidence the surface's techniques produce, which the verdict is decided from, so an empty evidence set leaves it unknown

Depends on
Not answered

Shape it refuses
Not answered

### temporal-correctness

- Dimension: [time](24-Ontology.Reasoning#reasoning-dimension-time)
- Lens: [temporal](24-Ontology.Reasoning#reasoning-lens-time)
- Invariant: [acceptable-execution-time](24-Ontology.Reasoning#reasoning-invariant-acceptable-execution-time)
- Predicate: [bound](26-Ontology.Schema#vocabulary-predicate-type-bound)

Details

Fit
Execution time is a duration measured across a run, so the surface compares elapsed time with the deadline.

Failure modes
timeout, deadline miss, stale data, starvation

Techniques
[load-testing](24-Ontology.Reasoning#reasoning-technique-load-testing), [monitoring](24-Ontology.Reasoning#reasoning-technique-monitoring), [tracing](24-Ontology.Reasoning#reasoning-technique-tracing)

Predicate grounds
[ver-ground-truth](24-Ontology.Reasoning#reasoning-node-ver-ground-truth)

Evidence
[measurement](26-Ontology.Schema#vocabulary-evidence-source-measurement) · required

Evidence grounds
[ver-evidence](24-Ontology.Reasoning#reasoning-node-ver-evidence)

Verdicts
[pass](26-Ontology.Schema#vocabulary-verdict-pass), [fail](26-Ontology.Schema#vocabulary-verdict-fail), [unknown](26-Ontology.Schema#vocabulary-verdict-unknown)

Predicate

```text
elapsed <= deadline
```

How it is checked

Checked by
the techniques each surface lists, whose results the surface's predicate and evidence decide, the covered-surfaces check, which validates every surface a module declares covered

Population
Every module that declares the surface covered, and the code under that module

Freshness
A verdict stands until the module's code, its declaration or the surface changes

Refusal
The covered-surfaces check fails a module that declares an unknown surface; a surface whose evidence is empty stays unknown, never pass

Observation
The runtime techniques among the surface's list, which locate failures without certifying their absence

Evidence
Watched to fire and to accept: a suite plants a surface with no techniques, an empty verdict domain, a blank predicate and a colliding cell, and the bundled surfaces validate clean

Authoritative side
The evidence the surface's techniques produce, which the verdict is decided from, so an empty evidence set leaves it unknown

Depends on
Not answered

Shape it refuses
Not answered

### concurrency-correctness

- Dimension: [behavior](24-Ontology.Reasoning#reasoning-dimension-behavior)
- Lens: [temporal](24-Ontology.Reasoning#reasoning-lens-time)
- Invariant: [safe-concurrent-behavior](24-Ontology.Reasoning#reasoning-invariant-safe-concurrent-behavior)
- Predicate: [invariant](26-Ontology.Schema#vocabulary-predicate-type-invariant)

Details

Fit
Concurrent code misbehaves only in particular interleavings, so the surface examines what the system does across the orderings time allows.

Failure modes
race conditions, deadlocks, livelocks, ordering failures

Techniques
[stress-testing](24-Ontology.Reasoning#reasoning-technique-stress-testing), [deterministic-replay](24-Ontology.Reasoning#reasoning-technique-deterministic-replay)

Predicate grounds
[ver-ground-truth](24-Ontology.Reasoning#reasoning-node-ver-ground-truth)

Evidence
[runtime-observation](26-Ontology.Schema#vocabulary-evidence-source-runtime-observation) · required

Evidence grounds
[ver-evidence](24-Ontology.Reasoning#reasoning-node-ver-evidence)

Verdicts
[pass](26-Ontology.Schema#vocabulary-verdict-pass), [fail](26-Ontology.Schema#vocabulary-verdict-fail), [unknown](26-Ontology.Schema#vocabulary-verdict-unknown)

Predicate

```text
for-all interleavings: linearizable(history)
```

How it is checked

Checked by
the techniques each surface lists, whose results the surface's predicate and evidence decide, the covered-surfaces check, which validates every surface a module declares covered

Population
Every module that declares the surface covered, and the code under that module

Freshness
A verdict stands until the module's code, its declaration or the surface changes

Refusal
The covered-surfaces check fails a module that declares an unknown surface; a surface whose evidence is empty stays unknown, never pass

Observation
The runtime techniques among the surface's list, which locate failures without certifying their absence

Evidence
Watched to fire and to accept: a suite plants a surface with no techniques, an empty verdict domain, a blank predicate and a colliding cell, and the bundled surfaces validate clean

Authoritative side
The evidence the surface's techniques produce, which the verdict is decided from, so an empty evidence set leaves it unknown

Depends on
Not answered

Shape it refuses
Not answered

### memory-correctness

- Dimension: [composition](24-Ontology.Reasoning#reasoning-dimension-composition)
- Lens: [evolutionary](24-Ontology.Reasoning#reasoning-lens-change)
- Invariant: [controlled-memory-usage](24-Ontology.Reasoning#reasoning-invariant-controlled-memory-usage)
- Predicate: [bound](26-Ontology.Schema#vocabulary-predicate-type-bound)

Details

Fit
A leak shows as the live set growing in content over a long run, so the surface tracks what memory holds as the run develops.

Failure modes
memory leaks, excessive allocation, fragmentation, retention bugs

Techniques
[heap-analysis](24-Ontology.Reasoning#reasoning-technique-heap-analysis), [profiling](24-Ontology.Reasoning#reasoning-technique-profiling)

Predicate grounds
[ver-ground-truth](24-Ontology.Reasoning#reasoning-node-ver-ground-truth)

Evidence
[measurement](26-Ontology.Schema#vocabulary-evidence-source-measurement) · required

Evidence grounds
[ver-evidence](24-Ontology.Reasoning#reasoning-node-ver-evidence)

Verdicts
[pass](26-Ontology.Schema#vocabulary-verdict-pass), [fail](26-Ontology.Schema#vocabulary-verdict-fail), [unknown](26-Ontology.Schema#vocabulary-verdict-unknown)

Predicate

```text
liveSet bounded as t grows and retained delta approaches 0
```

How it is checked

Checked by
the techniques each surface lists, whose results the surface's predicate and evidence decide, the covered-surfaces check, which validates every surface a module declares covered

Population
Every module that declares the surface covered, and the code under that module

Freshness
A verdict stands until the module's code, its declaration or the surface changes

Refusal
The covered-surfaces check fails a module that declares an unknown surface; a surface whose evidence is empty stays unknown, never pass

Observation
The runtime techniques among the surface's list, which locate failures without certifying their absence

Evidence
Watched to fire and to accept: a suite plants a surface with no techniques, an empty verdict domain, a blank predicate and a colliding cell, and the bundled surfaces validate clean

Authoritative side
The evidence the surface's techniques produce, which the verdict is decided from, so an empty evidence set leaves it unknown

Depends on
Not answered

Shape it refuses
Not answered

### resource-correctness

- Dimension: [composition](24-Ontology.Reasoning#reasoning-dimension-composition)
- Lens: [behavioral](24-Ontology.Reasoning#reasoning-lens-behavior)
- Invariant: [acceptable-resource-consumption](24-Ontology.Reasoning#reasoning-invariant-acceptable-resource-consumption)
- Predicate: [absence](26-Ontology.Schema#vocabulary-predicate-type-absence)

Details

Fit
A handle leak is a resource the system acquires and never gives back, so the surface pairs each acquisition with its release.

Failure modes
file/socket/connection/handle leaks

Techniques
[monitoring](24-Ontology.Reasoning#reasoning-technique-monitoring), [assertion-checking](24-Ontology.Reasoning#reasoning-technique-assertion-checking)

Predicate grounds
[ver-ground-truth](24-Ontology.Reasoning#reasoning-node-ver-ground-truth)

Evidence
[runtime-observation](26-Ontology.Schema#vocabulary-evidence-source-runtime-observation) · required

Evidence grounds
[ver-evidence](24-Ontology.Reasoning#reasoning-node-ver-evidence)

Verdicts
[pass](26-Ontology.Schema#vocabulary-verdict-pass), [fail](26-Ontology.Schema#vocabulary-verdict-fail), [unknown](26-Ontology.Schema#vocabulary-verdict-unknown)

Predicate

```text
acquired = released (no leaked handles)
```

How it is checked

Checked by
the techniques each surface lists, whose results the surface's predicate and evidence decide, the covered-surfaces check, which validates every surface a module declares covered

Population
Every module that declares the surface covered, and the code under that module

Freshness
A verdict stands until the module's code, its declaration or the surface changes

Refusal
The covered-surfaces check fails a module that declares an unknown surface; a surface whose evidence is empty stays unknown, never pass

Observation
The runtime techniques among the surface's list, which locate failures without certifying their absence

Evidence
Watched to fire and to accept: a suite plants a surface with no techniques, an empty verdict domain, a blank predicate and a colliding cell, and the bundled surfaces validate clean

Authoritative side
The evidence the surface's techniques produce, which the verdict is decided from, so an empty evidence set leaves it unknown

Depends on
Not answered

Shape it refuses
Not answered

### performance-correctness

- Dimension: [scale](24-Ontology.Reasoning#reasoning-dimension-scale)
- Lens: [statistical](24-Ontology.Reasoning#reasoning-lens-statistical)
- Invariant: [acceptable-execution-time](24-Ontology.Reasoning#reasoning-invariant-acceptable-execution-time)
- Predicate: [bound](26-Ontology.Schema#vocabulary-predicate-type-bound)

Details

Fit
Performance depends on load, and one request says little about it, so the surface reads latency and throughput as distributions over many requests.

Failure modes
slow algorithms, excessive CPU, high latency, throughput degradation

Techniques
[profiling](24-Ontology.Reasoning#reasoning-technique-profiling), [load-testing](24-Ontology.Reasoning#reasoning-technique-load-testing)

Predicate grounds
[ver-ground-truth](24-Ontology.Reasoning#reasoning-node-ver-ground-truth)

Evidence
[measurement](26-Ontology.Schema#vocabulary-evidence-source-measurement) · required

Evidence grounds
[ver-evidence](24-Ontology.Reasoning#reasoning-node-ver-evidence)

Verdicts
[pass](26-Ontology.Schema#vocabulary-verdict-pass), [fail](26-Ontology.Schema#vocabulary-verdict-fail), [unknown](26-Ontology.Schema#vocabulary-verdict-unknown)

Predicate

```text
latency_p99 <= budget and throughput >= floor
```

How it is checked

Checked by
the techniques each surface lists, whose results the surface's predicate and evidence decide, the covered-surfaces check, which validates every surface a module declares covered

Population
Every module that declares the surface covered, and the code under that module

Freshness
A verdict stands until the module's code, its declaration or the surface changes

Refusal
The covered-surfaces check fails a module that declares an unknown surface; a surface whose evidence is empty stays unknown, never pass

Observation
The runtime techniques among the surface's list, which locate failures without certifying their absence

Evidence
Watched to fire and to accept: a suite plants a surface with no techniques, an empty verdict domain, a blank predicate and a colliding cell, and the bundled surfaces validate clean

Authoritative side
The evidence the surface's techniques produce, which the verdict is decided from, so an empty evidence set leaves it unknown

Depends on
Not answered

Shape it refuses
Not answered

### reliability-correctness

- Dimension: [probability](24-Ontology.Reasoning#reasoning-dimension-probability)
- Lens: [anomaly](24-Ontology.Reasoning#reasoning-lens-anomaly)
- Invariant: [reliability-under-faults](24-Ontology.Reasoning#reasoning-invariant-reliability-under-faults)
- Predicate: [absence](26-Ontology.Schema#vocabulary-predicate-type-absence)

Details

Fit
A crash is a rare departure from normal running, so the surface looks for the inputs and faults that make it likely.

Failure modes
crashes, unhandled exceptions, process termination

Techniques
[chaos-testing](24-Ontology.Reasoning#reasoning-technique-chaos-testing), [fault-injection](24-Ontology.Reasoning#reasoning-technique-fault-injection), [monitoring](24-Ontology.Reasoning#reasoning-technique-monitoring)

Predicate grounds
[ver-ground-truth](24-Ontology.Reasoning#reasoning-node-ver-ground-truth)

Evidence
[runtime-observation](26-Ontology.Schema#vocabulary-evidence-source-runtime-observation) · required

Evidence grounds
[ver-evidence](24-Ontology.Reasoning#reasoning-node-ver-evidence)

Verdicts
[pass](26-Ontology.Schema#vocabulary-verdict-pass), [fail](26-Ontology.Schema#vocabulary-verdict-fail), [unknown](26-Ontology.Schema#vocabulary-verdict-unknown)

Predicate

```text
no input leads to an unhandled fault
```

How it is checked

Checked by
the techniques each surface lists, whose results the surface's predicate and evidence decide, the covered-surfaces check, which validates every surface a module declares covered

Population
Every module that declares the surface covered, and the code under that module

Freshness
A verdict stands until the module's code, its declaration or the surface changes

Refusal
The covered-surfaces check fails a module that declares an unknown surface; a surface whose evidence is empty stays unknown, never pass

Observation
The runtime techniques among the surface's list, which locate failures without certifying their absence

Evidence
Watched to fire and to accept: a suite plants a surface with no techniques, an empty verdict domain, a blank predicate and a colliding cell, and the bundled surfaces validate clean

Authoritative side
The evidence the surface's techniques produce, which the verdict is decided from, so an empty evidence set leaves it unknown

Depends on
Not answered

Shape it refuses
Not answered

### availability-correctness

- Dimension: [probability](24-Ontology.Reasoning#reasoning-dimension-probability)
- Lens: [temporal](24-Ontology.Reasoning#reasoning-lens-time)
- Invariant: [availability-under-stress](24-Ontology.Reasoning#reasoning-invariant-availability-under-stress)
- Predicate: [bound](26-Ontology.Schema#vocabulary-predicate-type-bound)

Details

Fit
Availability is the share of time the service answers, so the surface measures uptime over a period under a declared fault set.

Failure modes
service outage, cascading failure, degraded service

Techniques
[chaos-testing](24-Ontology.Reasoning#reasoning-technique-chaos-testing), [fault-injection](24-Ontology.Reasoning#reasoning-technique-fault-injection)

Predicate grounds
[ver-ground-truth](24-Ontology.Reasoning#reasoning-node-ver-ground-truth)

Evidence
[runtime-observation](26-Ontology.Schema#vocabulary-evidence-source-runtime-observation) · required

Evidence grounds
[ver-evidence](24-Ontology.Reasoning#reasoning-node-ver-evidence)

Verdicts
[pass](26-Ontology.Schema#vocabulary-verdict-pass), [fail](26-Ontology.Schema#vocabulary-verdict-fail), [unknown](26-Ontology.Schema#vocabulary-verdict-unknown)

Predicate

```text
uptime >= SLO under the declared fault set
```

How it is checked

Checked by
the techniques each surface lists, whose results the surface's predicate and evidence decide, the covered-surfaces check, which validates every surface a module declares covered

Population
Every module that declares the surface covered, and the code under that module

Freshness
A verdict stands until the module's code, its declaration or the surface changes

Refusal
The covered-surfaces check fails a module that declares an unknown surface; a surface whose evidence is empty stays unknown, never pass

Observation
The runtime techniques among the surface's list, which locate failures without certifying their absence

Evidence
Watched to fire and to accept: a suite plants a surface with no techniques, an empty verdict domain, a blank predicate and a colliding cell, and the bundled surfaces validate clean

Authoritative side
The evidence the surface's techniques produce, which the verdict is decided from, so an empty evidence set leaves it unknown

Depends on
Not answered

Shape it refuses
Not answered

### consistency-correctness

- Dimension: [relation](24-Ontology.Reasoning#reasoning-dimension-relation)
- Lens: [statistical](24-Ontology.Reasoning#reasoning-lens-statistical)
- Invariant: [consistency-across-components](24-Ontology.Reasoning#reasoning-invariant-consistency-across-components)
- Predicate: [invariant](26-Ontology.Schema#vocabulary-predicate-type-invariant)

Details

Fit
Replicas agree or drift as a population, so the surface compares the state of every copy with the others.

Failure modes
stale cache, divergent replicas, invalid synchronization

Techniques
[differential-testing](24-Ontology.Reasoning#reasoning-technique-differential-testing), [assertion-checking](24-Ontology.Reasoning#reasoning-technique-assertion-checking)

Predicate grounds
[ver-ground-truth](24-Ontology.Reasoning#reasoning-node-ver-ground-truth)

Evidence
[test-result](26-Ontology.Schema#vocabulary-evidence-source-test-result) · required

Evidence grounds
[ver-evidence](24-Ontology.Reasoning#reasoning-node-ver-evidence)

Verdicts
[pass](26-Ontology.Schema#vocabulary-verdict-pass), [fail](26-Ontology.Schema#vocabulary-verdict-fail), [unknown](26-Ontology.Schema#vocabulary-verdict-unknown)

Predicate

```text
for-all replicas: converge(state)
```

How it is checked

Checked by
the techniques each surface lists, whose results the surface's predicate and evidence decide, the covered-surfaces check, which validates every surface a module declares covered

Population
Every module that declares the surface covered, and the code under that module

Freshness
A verdict stands until the module's code, its declaration or the surface changes

Refusal
The covered-surfaces check fails a module that declares an unknown surface; a surface whose evidence is empty stays unknown, never pass

Observation
The runtime techniques among the surface's list, which locate failures without certifying their absence

Evidence
Watched to fire and to accept: a suite plants a surface with no techniques, an empty verdict domain, a blank predicate and a colliding cell, and the bundled surfaces validate clean

Authoritative side
The evidence the surface's techniques produce, which the verdict is decided from, so an empty evidence set leaves it unknown

Depends on
Not answered

Shape it refuses
Not answered

### data-correctness

- Dimension: [identity](24-Ontology.Reasoning#reasoning-dimension-identity)
- Lens: [structural](24-Ontology.Reasoning#reasoning-lens-structure)
- Invariant: [correct-outputs](24-Ontology.Reasoning#reasoning-invariant-correct-outputs)
- Predicate: [invariant](26-Ontology.Schema#vocabulary-predicate-type-invariant)

Details

Fit
Persisted data is correct when each record is still the same record in the same shape, so the surface checks identity and layout across writes and migrations.

Failure modes
corrupted persistence, invalid migrations, duplicate records

Techniques
[assertion-checking](24-Ontology.Reasoning#reasoning-technique-assertion-checking), [integration-testing](24-Ontology.Reasoning#reasoning-technique-integration-testing)

Predicate grounds
[ver-ground-truth](24-Ontology.Reasoning#reasoning-node-ver-ground-truth)

Evidence
[test-result](26-Ontology.Schema#vocabulary-evidence-source-test-result) · required

Evidence grounds
[ver-evidence](24-Ontology.Reasoning#reasoning-node-ver-evidence)

Verdicts
[pass](26-Ontology.Schema#vocabulary-verdict-pass), [fail](26-Ontology.Schema#vocabulary-verdict-fail), [unknown](26-Ontology.Schema#vocabulary-verdict-unknown)

Predicate

```text
persisted = written and migrate then inverse = identity
```

How it is checked

Checked by
the techniques each surface lists, whose results the surface's predicate and evidence decide, the covered-surfaces check, which validates every surface a module declares covered

Population
Every module that declares the surface covered, and the code under that module

Freshness
A verdict stands until the module's code, its declaration or the surface changes

Refusal
The covered-surfaces check fails a module that declares an unknown surface; a surface whose evidence is empty stays unknown, never pass

Observation
The runtime techniques among the surface's list, which locate failures without certifying their absence

Evidence
Watched to fire and to accept: a suite plants a surface with no techniques, an empty verdict domain, a blank predicate and a colliding cell, and the bundled surfaces validate clean

Authoritative side
The evidence the surface's techniques produce, which the verdict is decided from, so an empty evidence set leaves it unknown

Depends on
Not answered

Shape it refuses
Not answered

### numerical-correctness

- Dimension: [scale](24-Ontology.Reasoning#reasoning-dimension-scale)
- Lens: [anomaly](24-Ontology.Reasoning#reasoning-lens-anomaly)
- Invariant: [numerical-validity](24-Ontology.Reasoning#reasoning-invariant-numerical-validity)
- Predicate: [invariant](26-Ontology.Schema#vocabulary-predicate-type-invariant)

Details

Fit
Numbers fail at the edges of their range, so the surface looks for the magnitudes where a result overflows, loses precision or turns into NaN.

Failure modes
overflow, precision loss, NaN propagation

Techniques
[property-based-testing](24-Ontology.Reasoning#reasoning-technique-property-based-testing), [static-analysis](24-Ontology.Reasoning#reasoning-technique-static-analysis)

Predicate grounds
[ver-ground-truth](24-Ontology.Reasoning#reasoning-node-ver-ground-truth)

Evidence
[analysis-report](26-Ontology.Schema#vocabulary-evidence-source-analysis-report) · required

Evidence grounds
[ver-evidence](24-Ontology.Reasoning#reasoning-node-ver-evidence)

Verdicts
[pass](26-Ontology.Schema#vocabulary-verdict-pass), [fail](26-Ontology.Schema#vocabulary-verdict-fail), [unknown](26-Ontology.Schema#vocabulary-verdict-unknown)

Predicate

```text
result is finite and not overflow and not NaN
```

How it is checked

Checked by
the techniques each surface lists, whose results the surface's predicate and evidence decide, the covered-surfaces check, which validates every surface a module declares covered

Population
Every module that declares the surface covered, and the code under that module

Freshness
A verdict stands until the module's code, its declaration or the surface changes

Refusal
The covered-surfaces check fails a module that declares an unknown surface; a surface whose evidence is empty stays unknown, never pass

Observation
The runtime techniques among the surface's list, which locate failures without certifying their absence

Evidence
Watched to fire and to accept: a suite plants a surface with no techniques, an empty verdict domain, a blank predicate and a colliding cell, and the bundled surfaces validate clean

Authoritative side
The evidence the surface's techniques produce, which the verdict is decided from, so an empty evidence set leaves it unknown

Depends on
Not answered

Shape it refuses
Not answered

### security-correctness

- Dimension: [cause](24-Ontology.Reasoning#reasoning-dimension-cause)
- Lens: [causal](24-Ontology.Reasoning#reasoning-lens-cause)
- Invariant: [security-boundaries](24-Ontology.Reasoning#reasoning-invariant-security-boundaries)
- Predicate: [absence](26-Ontology.Schema#vocabulary-predicate-type-absence)

Details

Fit
An exploit is a chain from an input to an effect the boundary should prevent, so the surface traces what each input can cause.

Failure modes
injection, privilege escalation, unsafe deserialization

Techniques
[static-analysis](24-Ontology.Reasoning#reasoning-technique-static-analysis), [fuzz-testing](24-Ontology.Reasoning#reasoning-technique-fuzz-testing)

Predicate grounds
[ver-ground-truth](24-Ontology.Reasoning#reasoning-node-ver-ground-truth)

Evidence
[analysis-report](26-Ontology.Schema#vocabulary-evidence-source-analysis-report) · required

Evidence grounds
[ver-evidence](24-Ontology.Reasoning#reasoning-node-ver-evidence)

Verdicts
[pass](26-Ontology.Schema#vocabulary-verdict-pass), [fail](26-Ontology.Schema#vocabulary-verdict-fail), [unknown](26-Ontology.Schema#vocabulary-verdict-unknown)

Predicate

```text
no input yields privilege escalation or injection
```

How it is checked

Checked by
the techniques each surface lists, whose results the surface's predicate and evidence decide, the covered-surfaces check, which validates every surface a module declares covered

Population
Every module that declares the surface covered, and the code under that module

Freshness
A verdict stands until the module's code, its declaration or the surface changes

Refusal
The covered-surfaces check fails a module that declares an unknown surface; a surface whose evidence is empty stays unknown, never pass

Observation
The runtime techniques among the surface's list, which locate failures without certifying their absence

Evidence
Watched to fire and to accept: a suite plants a surface with no techniques, an empty verdict domain, a blank predicate and a colliding cell, and the bundled surfaces validate clean

Authoritative side
The evidence the surface's techniques produce, which the verdict is decided from, so an empty evidence set leaves it unknown

Depends on
Not answered

Shape it refuses
Not answered

### determinism-correctness

- Dimension: [novelty](24-Ontology.Reasoning#reasoning-dimension-novelty)
- Lens: [anomaly](24-Ontology.Reasoning#reasoning-lens-anomaly)
- Invariant: [deterministic-behavior-where-required](24-Ontology.Reasoning#reasoning-invariant-deterministic-behavior-where-required)
- Predicate: [equivalence](26-Ontology.Schema#vocabulary-predicate-type-equivalence)

Details

Fit
Nondeterminism appears as an output that differs from the one expected for the same input, so the surface repeats runs and looks for the deviation.

Failure modes
the same input producing different outputs

Techniques
[property-based-testing](24-Ontology.Reasoning#reasoning-technique-property-based-testing), [deterministic-replay](24-Ontology.Reasoning#reasoning-technique-deterministic-replay)

Predicate grounds
[ver-ground-truth](24-Ontology.Reasoning#reasoning-node-ver-ground-truth)

Evidence
[test-result](26-Ontology.Schema#vocabulary-evidence-source-test-result) · required

Evidence grounds
[ver-evidence](24-Ontology.Reasoning#reasoning-node-ver-evidence)

Verdicts
[pass](26-Ontology.Schema#vocabulary-verdict-pass), [fail](26-Ontology.Schema#vocabulary-verdict-fail), [unknown](26-Ontology.Schema#vocabulary-verdict-unknown)

Predicate

```text
f(x) = f(x) across runs
```

How it is checked

Checked by
the techniques each surface lists, whose results the surface's predicate and evidence decide, the covered-surfaces check, which validates every surface a module declares covered

Population
Every module that declares the surface covered, and the code under that module

Freshness
A verdict stands until the module's code, its declaration or the surface changes

Refusal
The covered-surfaces check fails a module that declares an unknown surface; a surface whose evidence is empty stays unknown, never pass

Observation
The runtime techniques among the surface's list, which locate failures without certifying their absence

Evidence
Watched to fire and to accept: a suite plants a surface with no techniques, an empty verdict domain, a blank predicate and a colliding cell, and the bundled surfaces validate clean

Authoritative side
The evidence the surface's techniques produce, which the verdict is decided from, so an empty evidence set leaves it unknown

Depends on
Not answered

Shape it refuses
Not answered

### protocol-correctness

- Dimension: [relation](24-Ontology.Reasoning#reasoning-dimension-relation)
- Lens: [sequential](24-Ontology.Reasoning#reasoning-lens-sequential)
- Invariant: [protocol-compliance](24-Ontology.Reasoning#reasoning-invariant-protocol-compliance)
- Predicate: [temporal-order](26-Ontology.Schema#vocabulary-predicate-type-temporal-order)

Details

Fit
A protocol is a relation between parties that holds only in a given order of messages, so the surface checks the sequence against the protocol's grammar.

Failure modes
invalid message ordering, malformed communication sequence

Techniques
[contract-testing](24-Ontology.Reasoning#reasoning-technique-contract-testing), [model-checking](24-Ontology.Reasoning#reasoning-technique-model-checking)

Predicate grounds
[ver-ground-truth](24-Ontology.Reasoning#reasoning-node-ver-ground-truth)

Evidence
[test-result](26-Ontology.Schema#vocabulary-evidence-source-test-result) · required

Evidence grounds
[ver-evidence](24-Ontology.Reasoning#reasoning-node-ver-evidence)

Verdicts
[pass](26-Ontology.Schema#vocabulary-verdict-pass), [fail](26-Ontology.Schema#vocabulary-verdict-fail), [unknown](26-Ontology.Schema#vocabulary-verdict-unknown)

Predicate

```text
messageSeq in protocolGrammar
```

How it is checked

Checked by
the techniques each surface lists, whose results the surface's predicate and evidence decide, the covered-surfaces check, which validates every surface a module declares covered

Population
Every module that declares the surface covered, and the code under that module

Freshness
A verdict stands until the module's code, its declaration or the surface changes

Refusal
The covered-surfaces check fails a module that declares an unknown surface; a surface whose evidence is empty stays unknown, never pass

Observation
The runtime techniques among the surface's list, which locate failures without certifying their absence

Evidence
Watched to fire and to accept: a suite plants a surface with no techniques, an empty verdict domain, a blank predicate and a colliding cell, and the bundled surfaces validate clean

Authoritative side
The evidence the surface's techniques produce, which the verdict is decided from, so an empty evidence set leaves it unknown

Depends on
Not answered

Shape it refuses
Not answered

### configuration-correctness

- Dimension: [state](24-Ontology.Reasoning#reasoning-dimension-state)
- Lens: [structural](24-Ontology.Reasoning#reasoning-lens-structure)
- Invariant: [configuration-validity](24-Ontology.Reasoning#reasoning-invariant-configuration-validity)
- Predicate: [schema](26-Ontology.Schema#vocabulary-predicate-type-schema)

Details

Fit
Configuration is the condition a deployment starts in, and it is valid when its keys and values take the declared shape, so the surface checks it against its schema.

Failure modes
invalid environment variables, feature flag errors, deployment mismatch

Techniques
[runtime-validation](24-Ontology.Reasoning#reasoning-technique-runtime-validation), [static-analysis](24-Ontology.Reasoning#reasoning-technique-static-analysis)

Predicate grounds
[ver-ground-truth](24-Ontology.Reasoning#reasoning-node-ver-ground-truth)

Evidence
[analysis-report](26-Ontology.Schema#vocabulary-evidence-source-analysis-report) · required

Evidence grounds
[ver-evidence](24-Ontology.Reasoning#reasoning-node-ver-evidence)

Verdicts
[pass](26-Ontology.Schema#vocabulary-verdict-pass), [fail](26-Ontology.Schema#vocabulary-verdict-fail), [unknown](26-Ontology.Schema#vocabulary-verdict-unknown)

Predicate

```text
config models configSchema
```

How it is checked

Checked by
the techniques each surface lists, whose results the surface's predicate and evidence decide, the covered-surfaces check, which validates every surface a module declares covered

Population
Every module that declares the surface covered, and the code under that module

Freshness
A verdict stands until the module's code, its declaration or the surface changes

Refusal
The covered-surfaces check fails a module that declares an unknown surface; a surface whose evidence is empty stays unknown, never pass

Observation
The runtime techniques among the surface's list, which locate failures without certifying their absence

Evidence
Watched to fire and to accept: a suite plants a surface with no techniques, an empty verdict domain, a blank predicate and a colliding cell, and the bundled surfaces validate clean

Authoritative side
The evidence the surface's techniques produce, which the verdict is decided from, so an empty evidence set leaves it unknown

Depends on
Not answered

Shape it refuses
Not answered

### observability-correctness

- Dimension: [meaning](24-Ontology.Reasoning#reasoning-dimension-meaning)
- Lens: [frequency](24-Ontology.Reasoning#reasoning-lens-frequency)
- Invariant: [accurate-observability](24-Ontology.Reasoning#reasoning-invariant-accurate-observability)
- Predicate: [invariant](26-Ontology.Schema#vocabulary-predicate-type-invariant)

Details

Fit
A signal is accurate when every event it stands for is emitted each time the event occurs, so the surface compares how often events happen with how often they are reported.

Failure modes
missing logs, incorrect metrics, broken traces

Techniques
[monitoring](24-Ontology.Reasoning#reasoning-technique-monitoring), [tracing](24-Ontology.Reasoning#reasoning-technique-tracing)

Predicate grounds
[ver-ground-truth](24-Ontology.Reasoning#reasoning-node-ver-ground-truth)

Evidence
[runtime-observation](26-Ontology.Schema#vocabulary-evidence-source-runtime-observation) · required

Evidence grounds
[ver-evidence](24-Ontology.Reasoning#reasoning-node-ver-evidence)

Verdicts
[pass](26-Ontology.Schema#vocabulary-verdict-pass), [fail](26-Ontology.Schema#vocabulary-verdict-fail), [unknown](26-Ontology.Schema#vocabulary-verdict-unknown)

Predicate

```text
for-all event: emitted and measurable
```

How it is checked

Checked by
the techniques each surface lists, whose results the surface's predicate and evidence decide, the covered-surfaces check, which validates every surface a module declares covered

Population
Every module that declares the surface covered, and the code under that module

Freshness
A verdict stands until the module's code, its declaration or the surface changes

Refusal
The covered-surfaces check fails a module that declares an unknown surface; a surface whose evidence is empty stays unknown, never pass

Observation
The runtime techniques among the surface's list, which locate failures without certifying their absence

Evidence
Watched to fire and to accept: a suite plants a surface with no techniques, an empty verdict domain, a blank predicate and a colliding cell, and the bundled surfaces validate clean

Authoritative side
The evidence the surface's techniques produce, which the verdict is decided from, so an empty evidence set leaves it unknown

Depends on
Not answered

Shape it refuses
Not answered

## The techniques

Each technique a surface is observed by works in one reasoning mode and is listed with the surfaces that use it.

### static-analysis

- Mode: [observation](24-Ontology.Reasoning#reasoning-mode-observation)

Details

Principle
Reads structure and types for defects before execution

Refused by rules
[Static Analysis](21-Ontology.Principles#architecture-static-analysis)

Goes silent when
Reports nothing when its rule never visits the construct, as with a misspelled visitor key

Surfaces
[numerical-correctness](24-Ontology.Reasoning#reasoning-test-surface-numerical-correctness), [security-correctness](24-Ontology.Reasoning#reasoning-test-surface-security-correctness), [configuration-correctness](24-Ontology.Reasoning#reasoning-test-surface-configuration-correctness)

How it is checked

Checked by
the test surfaces that list the technique, whose predicates decide what a run of the technique shows

Population
Every surface that lists the technique, and the code those surfaces cover

Freshness
A verdict stands until the technique, a surface that lists it or the covered code changes

Refusal
The gate fails a surface that lists an unknown technique, and a technique that states no way it fails

Observation
The technique's own runs, which locate failures; its fails field names the way it goes silent

Evidence
Watched to fire and to accept: one suite plants a surface that lists an unknown technique, another plants a technique that states no way it fails, and the bundled data validates clean

Authoritative side
The technique record, which every surface that lists it cites

Depends on
Not answered

Shape it refuses
Not answered

### unit-testing

- Mode: [comparison](24-Ontology.Reasoning#reasoning-mode-comparison)

Details

Principle
Compares observed with expected results on an isolated unit

Goes silent when
Passes when the doubles that isolate the unit no longer behave like the real collaborators

Surfaces
[semantic-correctness](24-Ontology.Reasoning#reasoning-test-surface-semantic-correctness)

How it is checked

Checked by
the test surfaces that list the technique, whose predicates decide what a run of the technique shows

Population
Every surface that lists the technique, and the code those surfaces cover

Freshness
A verdict stands until the technique, a surface that lists it or the covered code changes

Refusal
The gate fails a surface that lists an unknown technique, and a technique that states no way it fails

Observation
The technique's own runs, which locate failures; its fails field names the way it goes silent

Evidence
Watched to fire and to accept: one suite plants a surface that lists an unknown technique, another plants a technique that states no way it fails, and the bundled data validates clean

Authoritative side
The technique record, which every surface that lists it cites

Depends on
Not answered

Shape it refuses
Not answered

### integration-testing

- Mode: [comparison](24-Ontology.Reasoning#reasoning-mode-comparison)

Details

Principle
Compares observed with expected results across cooperating parts

Goes silent when
Passes on an environment that differs from production in the part that fails

Surfaces
[functional-correctness](24-Ontology.Reasoning#reasoning-test-surface-functional-correctness), [interaction-correctness](24-Ontology.Reasoning#reasoning-test-surface-interaction-correctness), [data-correctness](24-Ontology.Reasoning#reasoning-test-surface-data-correctness)

How it is checked

Checked by
the test surfaces that list the technique, whose predicates decide what a run of the technique shows

Population
Every surface that lists the technique, and the code those surfaces cover

Freshness
A verdict stands until the technique, a surface that lists it or the covered code changes

Refusal
The gate fails a surface that lists an unknown technique, and a technique that states no way it fails

Observation
The technique's own runs, which locate failures; its fails field names the way it goes silent

Evidence
Watched to fire and to accept: one suite plants a surface that lists an unknown technique, another plants a technique that states no way it fails, and the bundled data validates clean

Authoritative side
The technique record, which every surface that lists it cites

Depends on
Not answered

Shape it refuses
Not answered

### end-to-end-testing

- Mode: [comparison](24-Ontology.Reasoning#reasoning-mode-comparison)

Details

Principle
Compares observed with expected results on the whole system

Goes silent when
Is retried until it passes, so an intermittent failure is read as noise

Surfaces
[interaction-correctness](24-Ontology.Reasoning#reasoning-test-surface-interaction-correctness)

How it is checked

Checked by
the test surfaces that list the technique, whose predicates decide what a run of the technique shows

Population
Every surface that lists the technique, and the code those surfaces cover

Freshness
A verdict stands until the technique, a surface that lists it or the covered code changes

Refusal
The gate fails a surface that lists an unknown technique, and a technique that states no way it fails

Observation
The technique's own runs, which locate failures; its fails field names the way it goes silent

Evidence
Watched to fire and to accept: one suite plants a surface that lists an unknown technique, another plants a technique that states no way it fails, and the bundled data validates clean

Authoritative side
The technique record, which every surface that lists it cites

Depends on
Not answered

Shape it refuses
Not answered

### property-based-testing

- Mode: [classification](24-Ontology.Reasoning#reasoning-mode-classification)

Details

Principle
Asserts that an invariant holds across a generated input space

Refused by rules
[Property-Based Testing](21-Ontology.Principles#architecture-property-based-testing)

Goes silent when
Passes when the generator never produces the inputs that break the property

Surfaces
[semantic-correctness](24-Ontology.Reasoning#reasoning-test-surface-semantic-correctness), [state-correctness](24-Ontology.Reasoning#reasoning-test-surface-state-correctness), [numerical-correctness](24-Ontology.Reasoning#reasoning-test-surface-numerical-correctness), [determinism-correctness](24-Ontology.Reasoning#reasoning-test-surface-determinism-correctness)

How it is checked

Checked by
the test surfaces that list the technique, whose predicates decide what a run of the technique shows

Population
Every surface that lists the technique, and the code those surfaces cover

Freshness
A verdict stands until the technique, a surface that lists it or the covered code changes

Refusal
The gate fails a surface that lists an unknown technique, and a technique that states no way it fails

Observation
The technique's own runs, which locate failures; its fails field names the way it goes silent

Evidence
Watched to fire and to accept: one suite plants a surface that lists an unknown technique, another plants a technique that states no way it fails, and the bundled data validates clean

Authoritative side
The technique record, which every surface that lists it cites

Depends on
Not answered

Shape it refuses
Not answered

### differential-testing

- Mode: [comparison](24-Ontology.Reasoning#reasoning-mode-comparison)

Details

Principle
Compares observed results with a reference implementation, the oracle

Goes silent when
Passes when the reference implementation shares the defect

Surfaces
[semantic-correctness](24-Ontology.Reasoning#reasoning-test-surface-semantic-correctness), [consistency-correctness](24-Ontology.Reasoning#reasoning-test-surface-consistency-correctness)

How it is checked

Checked by
the test surfaces that list the technique, whose predicates decide what a run of the technique shows

Population
Every surface that lists the technique, and the code those surfaces cover

Freshness
A verdict stands until the technique, a surface that lists it or the covered code changes

Refusal
The gate fails a surface that lists an unknown technique, and a technique that states no way it fails

Observation
The technique's own runs, which locate failures; its fails field names the way it goes silent

Evidence
Watched to fire and to accept: one suite plants a surface that lists an unknown technique, another plants a technique that states no way it fails, and the bundled data validates clean

Authoritative side
The technique record, which every surface that lists it cites

Depends on
Not answered

Shape it refuses
Not answered

### contract-testing

- Mode: [comparison](24-Ontology.Reasoning#reasoning-mode-comparison)

Details

Principle
Compares an observed interface with an agreed contract

Goes silent when
Passes against a copy of the contract that drifted from the one the provider serves

Surfaces
[interface-correctness](24-Ontology.Reasoning#reasoning-test-surface-interface-correctness), [interaction-correctness](24-Ontology.Reasoning#reasoning-test-surface-interaction-correctness), [protocol-correctness](24-Ontology.Reasoning#reasoning-test-surface-protocol-correctness)

How it is checked

Checked by
the test surfaces that list the technique, whose predicates decide what a run of the technique shows

Population
Every surface that lists the technique, and the code those surfaces cover

Freshness
A verdict stands until the technique, a surface that lists it or the covered code changes

Refusal
The gate fails a surface that lists an unknown technique, and a technique that states no way it fails

Observation
The technique's own runs, which locate failures; its fails field names the way it goes silent

Evidence
Watched to fire and to accept: one suite plants a surface that lists an unknown technique, another plants a technique that states no way it fails, and the bundled data validates clean

Authoritative side
The technique record, which every surface that lists it cites

Depends on
Not answered

Shape it refuses
Not answered

### runtime-validation

- Mode: [observation](24-Ontology.Reasoning#reasoning-mode-observation)

Details

Principle
Checks boundary data against its declared shape at runtime

Goes silent when
Never runs on a path that reaches the core without crossing the boundary

Surfaces
[interface-correctness](24-Ontology.Reasoning#reasoning-test-surface-interface-correctness), [configuration-correctness](24-Ontology.Reasoning#reasoning-test-surface-configuration-correctness)

How it is checked

Checked by
the test surfaces that list the technique, whose predicates decide what a run of the technique shows

Population
Every surface that lists the technique, and the code those surfaces cover

Freshness
A verdict stands until the technique, a surface that lists it or the covered code changes

Refusal
The gate fails a surface that lists an unknown technique, and a technique that states no way it fails

Observation
The technique's own runs, which locate failures; its fails field names the way it goes silent

Evidence
Watched to fire and to accept: one suite plants a surface that lists an unknown technique, another plants a technique that states no way it fails, and the bundled data validates clean

Authoritative side
The technique record, which every surface that lists it cites

Depends on
Not answered

Shape it refuses
Not answered

### assertion-checking

- Mode: [comparison](24-Ontology.Reasoning#reasoning-mode-comparison)

Details

Principle
Checks a runtime condition against an assumed invariant

Goes silent when
Is compiled out or disabled in the build that runs in production

Surfaces
[semantic-correctness](24-Ontology.Reasoning#reasoning-test-surface-semantic-correctness), [state-correctness](24-Ontology.Reasoning#reasoning-test-surface-state-correctness), [resource-correctness](24-Ontology.Reasoning#reasoning-test-surface-resource-correctness), [consistency-correctness](24-Ontology.Reasoning#reasoning-test-surface-consistency-correctness), [data-correctness](24-Ontology.Reasoning#reasoning-test-surface-data-correctness)

How it is checked

Checked by
the test surfaces that list the technique, whose predicates decide what a run of the technique shows

Population
Every surface that lists the technique, and the code those surfaces cover

Freshness
A verdict stands until the technique, a surface that lists it or the covered code changes

Refusal
The gate fails a surface that lists an unknown technique, and a technique that states no way it fails

Observation
The technique's own runs, which locate failures; its fails field names the way it goes silent

Evidence
Watched to fire and to accept: one suite plants a surface that lists an unknown technique, another plants a technique that states no way it fails, and the bundled data validates clean

Authoritative side
The technique record, which every surface that lists it cites

Depends on
Not answered

Shape it refuses
Not answered

### fuzz-testing

- Mode: [creation](24-Ontology.Reasoning#reasoning-mode-creation)

Details

Principle
Generates adversarial inputs to provoke unhandled failures

Goes silent when
Stops before the generated inputs reach the failing region, and the run reports no crash

Surfaces
[security-correctness](24-Ontology.Reasoning#reasoning-test-surface-security-correctness)

How it is checked

Checked by
the test surfaces that list the technique, whose predicates decide what a run of the technique shows

Population
Every surface that lists the technique, and the code those surfaces cover

Freshness
A verdict stands until the technique, a surface that lists it or the covered code changes

Refusal
The gate fails a surface that lists an unknown technique, and a technique that states no way it fails

Observation
The technique's own runs, which locate failures; its fails field names the way it goes silent

Evidence
Watched to fire and to accept: one suite plants a surface that lists an unknown technique, another plants a technique that states no way it fails, and the bundled data validates clean

Authoritative side
The technique record, which every surface that lists it cites

Depends on
Not answered

Shape it refuses
Not answered

### load-testing

- Mode: [prediction](24-Ontology.Reasoning#reasoning-mode-prediction)

Details

Principle
Projects behavior under expected demand

Goes silent when
Runs a workload shaped unlike real demand

Surfaces
[temporal-correctness](24-Ontology.Reasoning#reasoning-test-surface-temporal-correctness), [performance-correctness](24-Ontology.Reasoning#reasoning-test-surface-performance-correctness)

How it is checked

Checked by
the test surfaces that list the technique, whose predicates decide what a run of the technique shows

Population
Every surface that lists the technique, and the code those surfaces cover

Freshness
A verdict stands until the technique, a surface that lists it or the covered code changes

Refusal
The gate fails a surface that lists an unknown technique, and a technique that states no way it fails

Observation
The technique's own runs, which locate failures; its fails field names the way it goes silent

Evidence
Watched to fire and to accept: one suite plants a surface that lists an unknown technique, another plants a technique that states no way it fails, and the bundled data validates clean

Authoritative side
The technique record, which every surface that lists it cites

Depends on
Not answered

Shape it refuses
Not answered

### stress-testing

- Mode: [prediction](24-Ontology.Reasoning#reasoning-mode-prediction)

Details

Principle
Projects behavior past its limits to expose timing and ordering defects

Goes silent when
Ends at a limit below the one production reaches

Surfaces
[concurrency-correctness](24-Ontology.Reasoning#reasoning-test-surface-concurrency-correctness)

How it is checked

Checked by
the test surfaces that list the technique, whose predicates decide what a run of the technique shows

Population
Every surface that lists the technique, and the code those surfaces cover

Freshness
A verdict stands until the technique, a surface that lists it or the covered code changes

Refusal
The gate fails a surface that lists an unknown technique, and a technique that states no way it fails

Observation
The technique's own runs, which locate failures; its fails field names the way it goes silent

Evidence
Watched to fire and to accept: one suite plants a surface that lists an unknown technique, another plants a technique that states no way it fails, and the bundled data validates clean

Authoritative side
The technique record, which every surface that lists it cites

Depends on
Not answered

Shape it refuses
Not answered

### profiling

- Mode: [observation](24-Ontology.Reasoning#reasoning-mode-observation)

Details

Principle
Measures the distribution of execution cost

Refused by rules
[Profiling](21-Ontology.Principles#architecture-profiling)

Goes silent when
Samples too coarsely to see a short, frequent cost

Surfaces
[memory-correctness](24-Ontology.Reasoning#reasoning-test-surface-memory-correctness), [performance-correctness](24-Ontology.Reasoning#reasoning-test-surface-performance-correctness)

How it is checked

Checked by
the test surfaces that list the technique, whose predicates decide what a run of the technique shows

Population
Every surface that lists the technique, and the code those surfaces cover

Freshness
A verdict stands until the technique, a surface that lists it or the covered code changes

Refusal
The gate fails a surface that lists an unknown technique, and a technique that states no way it fails

Observation
The technique's own runs, which locate failures; its fails field names the way it goes silent

Evidence
Watched to fire and to accept: one suite plants a surface that lists an unknown technique, another plants a technique that states no way it fails, and the bundled data validates clean

Authoritative side
The technique record, which every surface that lists it cites

Depends on
Not answered

Shape it refuses
Not answered

### heap-analysis

- Mode: [observation](24-Ontology.Reasoning#reasoning-mode-observation)

Details

Principle
Measures allocation and retention over time

Goes silent when
Measures a run too short for retention to show

Surfaces
[memory-correctness](24-Ontology.Reasoning#reasoning-test-surface-memory-correctness)

How it is checked

Checked by
the test surfaces that list the technique, whose predicates decide what a run of the technique shows

Population
Every surface that lists the technique, and the code those surfaces cover

Freshness
A verdict stands until the technique, a surface that lists it or the covered code changes

Refusal
The gate fails a surface that lists an unknown technique, and a technique that states no way it fails

Observation
The technique's own runs, which locate failures; its fails field names the way it goes silent

Evidence
Watched to fire and to accept: one suite plants a surface that lists an unknown technique, another plants a technique that states no way it fails, and the bundled data validates clean

Authoritative side
The technique record, which every surface that lists it cites

Depends on
Not answered

Shape it refuses
Not answered

### tracing

- Mode: [description](24-Ontology.Reasoning#reasoning-mode-description)

Details

Principle
Describes the runtime flow across components

Goes silent when
Loses spans at an uninstrumented hop, and the trace reads as complete

Surfaces
[temporal-correctness](24-Ontology.Reasoning#reasoning-test-surface-temporal-correctness), [observability-correctness](24-Ontology.Reasoning#reasoning-test-surface-observability-correctness)

How it is checked

Checked by
the test surfaces that list the technique, whose predicates decide what a run of the technique shows

Population
Every surface that lists the technique, and the code those surfaces cover

Freshness
A verdict stands until the technique, a surface that lists it or the covered code changes

Refusal
The gate fails a surface that lists an unknown technique, and a technique that states no way it fails

Observation
The technique's own runs, which locate failures; its fails field names the way it goes silent

Evidence
Watched to fire and to accept: one suite plants a surface that lists an unknown technique, another plants a technique that states no way it fails, and the bundled data validates clean

Authoritative side
The technique record, which every surface that lists it cites

Depends on
Not answered

Shape it refuses
Not answered

### fault-injection

- Mode: [intervention](24-Ontology.Reasoning#reasoning-mode-intervention)

Details

Principle
Induces a failure and observes the response

Goes silent when
Injects only the faults the developer anticipated

Surfaces
[reliability-correctness](24-Ontology.Reasoning#reasoning-test-surface-reliability-correctness), [availability-correctness](24-Ontology.Reasoning#reasoning-test-surface-availability-correctness)

How it is checked

Checked by
the test surfaces that list the technique, whose predicates decide what a run of the technique shows

Population
Every surface that lists the technique, and the code those surfaces cover

Freshness
A verdict stands until the technique, a surface that lists it or the covered code changes

Refusal
The gate fails a surface that lists an unknown technique, and a technique that states no way it fails

Observation
The technique's own runs, which locate failures; its fails field names the way it goes silent

Evidence
Watched to fire and to accept: one suite plants a surface that lists an unknown technique, another plants a technique that states no way it fails, and the bundled data validates clean

Authoritative side
The technique record, which every surface that lists it cites

Depends on
Not answered

Shape it refuses
Not answered

### chaos-testing

- Mode: [intervention](24-Ontology.Reasoning#reasoning-mode-intervention)

Details

Principle
Induces random failures and observes how the system recovers

Goes silent when
Runs where the dependency that fails in production is absent

Surfaces
[reliability-correctness](24-Ontology.Reasoning#reasoning-test-surface-reliability-correctness), [availability-correctness](24-Ontology.Reasoning#reasoning-test-surface-availability-correctness)

How it is checked

Checked by
the test surfaces that list the technique, whose predicates decide what a run of the technique shows

Population
Every surface that lists the technique, and the code those surfaces cover

Freshness
A verdict stands until the technique, a surface that lists it or the covered code changes

Refusal
The gate fails a surface that lists an unknown technique, and a technique that states no way it fails

Observation
The technique's own runs, which locate failures; its fails field names the way it goes silent

Evidence
Watched to fire and to accept: one suite plants a surface that lists an unknown technique, another plants a technique that states no way it fails, and the bundled data validates clean

Authoritative side
The technique record, which every surface that lists it cites

Depends on
Not answered

Shape it refuses
Not answered

### model-checking

- Mode: [explanation](24-Ontology.Reasoning#reasoning-mode-explanation)

Details

Principle
Proves that a property holds across the reachable state space

Goes silent when
Proves the model while the code drifts away from it

Surfaces
[functional-correctness](24-Ontology.Reasoning#reasoning-test-surface-functional-correctness), [protocol-correctness](24-Ontology.Reasoning#reasoning-test-surface-protocol-correctness)

How it is checked

Checked by
the test surfaces that list the technique, whose predicates decide what a run of the technique shows

Population
Every surface that lists the technique, and the code those surfaces cover

Freshness
A verdict stands until the technique, a surface that lists it or the covered code changes

Refusal
The gate fails a surface that lists an unknown technique, and a technique that states no way it fails

Observation
The technique's own runs, which locate failures; its fails field names the way it goes silent

Evidence
Watched to fire and to accept: one suite plants a surface that lists an unknown technique, another plants a technique that states no way it fails, and the bundled data validates clean

Authoritative side
The technique record, which every surface that lists it cites

Depends on
Not answered

Shape it refuses
Not answered

### deterministic-replay

- Mode: [reflection](24-Ontology.Reasoning#reasoning-mode-reflection)

Details

Principle
Reproduces a run to isolate a non-deterministic cause

Goes silent when
Replays a recording that left out the source of the non-determinism

Surfaces
[concurrency-correctness](24-Ontology.Reasoning#reasoning-test-surface-concurrency-correctness), [determinism-correctness](24-Ontology.Reasoning#reasoning-test-surface-determinism-correctness)

How it is checked

Checked by
the test surfaces that list the technique, whose predicates decide what a run of the technique shows

Population
Every surface that lists the technique, and the code those surfaces cover

Freshness
A verdict stands until the technique, a surface that lists it or the covered code changes

Refusal
The gate fails a surface that lists an unknown technique, and a technique that states no way it fails

Observation
The technique's own runs, which locate failures; its fails field names the way it goes silent

Evidence
Watched to fire and to accept: one suite plants a surface that lists an unknown technique, another plants a technique that states no way it fails, and the bundled data validates clean

Authoritative side
The technique record, which every surface that lists it cites

Depends on
Not answered

Shape it refuses
Not answered

### monitoring

- Mode: [observation](24-Ontology.Reasoning#reasoning-mode-observation)

Details

Principle
Observes live behavior for deviations from normal

Refused by rules
[Monitoring](21-Ontology.Principles#architecture-monitoring)

Goes silent when
Reports no deviation because the signal it watches was never emitted

Surfaces
[temporal-correctness](24-Ontology.Reasoning#reasoning-test-surface-temporal-correctness), [resource-correctness](24-Ontology.Reasoning#reasoning-test-surface-resource-correctness), [reliability-correctness](24-Ontology.Reasoning#reasoning-test-surface-reliability-correctness), [observability-correctness](24-Ontology.Reasoning#reasoning-test-surface-observability-correctness)

How it is checked

Checked by
the test surfaces that list the technique, whose predicates decide what a run of the technique shows

Population
Every surface that lists the technique, and the code those surfaces cover

Freshness
A verdict stands until the technique, a surface that lists it or the covered code changes

Refusal
The gate fails a surface that lists an unknown technique, and a technique that states no way it fails

Observation
The technique's own runs, which locate failures; its fails field names the way it goes silent

Evidence
Watched to fire and to accept: one suite plants a surface that lists an unknown technique, another plants a technique that states no way it fails, and the bundled data validates clean

Authoritative side
The technique record, which every surface that lists it cites

Depends on
Not answered

Shape it refuses
Not answered

### mutation-testing

- Mode: [intervention](24-Ontology.Reasoning#reasoning-mode-intervention)

Details

Principle
Introduces a deliberate defect and checks that the tests or the rule report it

Goes silent when
Counts a mutant as caught by a test that fails for an unrelated reason

How it is checked

Checked by
the test surfaces that list the technique, whose predicates decide what a run of the technique shows

Population
Every surface that lists the technique, and the code those surfaces cover

Freshness
A verdict stands until the technique, a surface that lists it or the covered code changes

Refusal
The gate fails a surface that lists an unknown technique, and a technique that states no way it fails

Observation
The technique's own runs, which locate failures; its fails field names the way it goes silent

Evidence
Watched to fire and to accept: one suite plants a surface that lists an unknown technique, another plants a technique that states no way it fails, and the bundled data validates clean

Authoritative side
The technique record, which every surface that lists it cites

Depends on
Not answered

Shape it refuses
Not answered

### read-after-write-verification

- Mode: [comparison](24-Ontology.Reasoning#reasoning-mode-comparison)

Details

Principle
Reads back what was written and compares it with what was meant to be written

Goes silent when
Reads from a cache or a buffer instead of the store the write reached

How it is checked

Checked by
the test surfaces that list the technique, whose predicates decide what a run of the technique shows

Population
Every surface that lists the technique, and the code those surfaces cover

Freshness
A verdict stands until the technique, a surface that lists it or the covered code changes

Refusal
The gate fails a surface that lists an unknown technique, and a technique that states no way it fails

Observation
The technique's own runs, which locate failures; its fails field names the way it goes silent

Evidence
Watched to fire and to accept: one suite plants a surface that lists an unknown technique, another plants a technique that states no way it fails, and the bundled data validates clean

Authoritative side
The technique record, which every surface that lists it cites

Depends on
Not answered

Shape it refuses
Not answered

## The invariants

Each invariant the test surfaces assert is listed with the surfaces that assert it.

### Correct Outputs

Details

Invariant
Outputs are correct

Surfaces
[semantic-correctness](24-Ontology.Reasoning#reasoning-test-surface-semantic-correctness), [data-correctness](24-Ontology.Reasoning#reasoning-test-surface-data-correctness)

How it is checked

Checked by
the test surfaces that assert the invariant, through the techniques each surface lists, the structured-document validator, for each epistemic invariant the grammar's constructs ground

Population
Every test surface and document construct that names the invariant

Freshness
A verdict stands until the invariant, a surface that asserts it or a construct that grounds it changes

Refusal
The gate fails on a surface that names an unknown invariant, and the document validator fails a gate that omits a grounded clause

Observation
The runtime techniques among the surfaces that assert the invariant, which locate a violation without certifying its absence

Evidence
Watched to fire and to accept: one suite plants a surface that names an unknown invariant, another plants an invariant record with no clauses, and the bundled data validates clean

Authoritative side
The invariant record, which every surface and document construct that asserts it cites

Depends on
Not answered

Shape it refuses
Not answered

### Correct State Evolution

Details

Invariant
State evolves correctly

Surfaces
[functional-correctness](24-Ontology.Reasoning#reasoning-test-surface-functional-correctness)

How it is checked

Checked by
the test surfaces that assert the invariant, through the techniques each surface lists, the structured-document validator, for each epistemic invariant the grammar's constructs ground

Population
Every test surface and document construct that names the invariant

Freshness
A verdict stands until the invariant, a surface that asserts it or a construct that grounds it changes

Refusal
The gate fails on a surface that names an unknown invariant, and the document validator fails a gate that omits a grounded clause

Observation
The runtime techniques among the surfaces that assert the invariant, which locate a violation without certifying its absence

Evidence
Watched to fire and to accept: one suite plants a surface that names an unknown invariant, another plants an invariant record with no clauses, and the bundled data validates clean

Authoritative side
The invariant record, which every surface and document construct that asserts it cites

Depends on
Not answered

Shape it refuses
Not answered

### Valid State Transitions

Details

Invariant
State transitions are valid

Surfaces
[state-correctness](24-Ontology.Reasoning#reasoning-test-surface-state-correctness)

How it is checked

Checked by
the test surfaces that assert the invariant, through the techniques each surface lists, the structured-document validator, for each epistemic invariant the grammar's constructs ground

Population
Every test surface and document construct that names the invariant

Freshness
A verdict stands until the invariant, a surface that asserts it or a construct that grounds it changes

Refusal
The gate fails on a surface that names an unknown invariant, and the document validator fails a gate that omits a grounded clause

Observation
The runtime techniques among the surfaces that assert the invariant, which locate a violation without certifying its absence

Evidence
Watched to fire and to accept: one suite plants a surface that names an unknown invariant, another plants an invariant record with no clauses, and the bundled data validates clean

Authoritative side
The invariant record, which every surface and document construct that asserts it cites

Depends on
Not answered

Shape it refuses
Not answered

### Correct Interactions

Details

Invariant
Interactions between components are correct

Surfaces
[interaction-correctness](24-Ontology.Reasoning#reasoning-test-surface-interaction-correctness)

How it is checked

Checked by
the test surfaces that assert the invariant, through the techniques each surface lists, the structured-document validator, for each epistemic invariant the grammar's constructs ground

Population
Every test surface and document construct that names the invariant

Freshness
A verdict stands until the invariant, a surface that asserts it or a construct that grounds it changes

Refusal
The gate fails on a surface that names an unknown invariant, and the document validator fails a gate that omits a grounded clause

Observation
The runtime techniques among the surfaces that assert the invariant, which locate a violation without certifying its absence

Evidence
Watched to fire and to accept: one suite plants a surface that names an unknown invariant, another plants an invariant record with no clauses, and the bundled data validates clean

Authoritative side
The invariant record, which every surface and document construct that asserts it cites

Depends on
Not answered

Shape it refuses
Not answered

### Valid Interfaces and Contracts

Details

Invariant
Interfaces and contracts are valid

Surfaces
[interface-correctness](24-Ontology.Reasoning#reasoning-test-surface-interface-correctness)

How it is checked

Checked by
the test surfaces that assert the invariant, through the techniques each surface lists, the structured-document validator, for each epistemic invariant the grammar's constructs ground

Population
Every test surface and document construct that names the invariant

Freshness
A verdict stands until the invariant, a surface that asserts it or a construct that grounds it changes

Refusal
The gate fails on a surface that names an unknown invariant, and the document validator fails a gate that omits a grounded clause

Observation
The runtime techniques among the surfaces that assert the invariant, which locate a violation without certifying its absence

Evidence
Watched to fire and to accept: one suite plants a surface that names an unknown invariant, another plants an invariant record with no clauses, and the bundled data validates clean

Authoritative side
The invariant record, which every surface and document construct that asserts it cites

Depends on
Not answered

Shape it refuses
Not answered

### Acceptable Execution Time

Details

Invariant
Execution time is acceptable

Surfaces
[temporal-correctness](24-Ontology.Reasoning#reasoning-test-surface-temporal-correctness), [performance-correctness](24-Ontology.Reasoning#reasoning-test-surface-performance-correctness)

How it is checked

Checked by
the test surfaces that assert the invariant, through the techniques each surface lists, the structured-document validator, for each epistemic invariant the grammar's constructs ground

Population
Every test surface and document construct that names the invariant

Freshness
A verdict stands until the invariant, a surface that asserts it or a construct that grounds it changes

Refusal
The gate fails on a surface that names an unknown invariant, and the document validator fails a gate that omits a grounded clause

Observation
The runtime techniques among the surfaces that assert the invariant, which locate a violation without certifying its absence

Evidence
Watched to fire and to accept: one suite plants a surface that names an unknown invariant, another plants an invariant record with no clauses, and the bundled data validates clean

Authoritative side
The invariant record, which every surface and document construct that asserts it cites

Depends on
Not answered

Shape it refuses
Not answered

### Acceptable Resource Consumption

Details

Invariant
Resource consumption is acceptable

Surfaces
[resource-correctness](24-Ontology.Reasoning#reasoning-test-surface-resource-correctness)

How it is checked

Checked by
the test surfaces that assert the invariant, through the techniques each surface lists, the structured-document validator, for each epistemic invariant the grammar's constructs ground

Population
Every test surface and document construct that names the invariant

Freshness
A verdict stands until the invariant, a surface that asserts it or a construct that grounds it changes

Refusal
The gate fails on a surface that names an unknown invariant, and the document validator fails a gate that omits a grounded clause

Observation
The runtime techniques among the surfaces that assert the invariant, which locate a violation without certifying its absence

Evidence
Watched to fire and to accept: one suite plants a surface that names an unknown invariant, another plants an invariant record with no clauses, and the bundled data validates clean

Authoritative side
The invariant record, which every surface and document construct that asserts it cites

Depends on
Not answered

Shape it refuses
Not answered

### Safe Concurrent Behavior

Details

Invariant
Concurrent behavior is safe

Surfaces
[concurrency-correctness](24-Ontology.Reasoning#reasoning-test-surface-concurrency-correctness)

How it is checked

Checked by
the test surfaces that assert the invariant, through the techniques each surface lists, the structured-document validator, for each epistemic invariant the grammar's constructs ground

Population
Every test surface and document construct that names the invariant

Freshness
A verdict stands until the invariant, a surface that asserts it or a construct that grounds it changes

Refusal
The gate fails on a surface that names an unknown invariant, and the document validator fails a gate that omits a grounded clause

Observation
The runtime techniques among the surfaces that assert the invariant, which locate a violation without certifying its absence

Evidence
Watched to fire and to accept: one suite plants a surface that names an unknown invariant, another plants an invariant record with no clauses, and the bundled data validates clean

Authoritative side
The invariant record, which every surface and document construct that asserts it cites

Depends on
Not answered

Shape it refuses
Not answered

### Controlled Memory Usage

Details

Invariant
Memory usage is controlled

Surfaces
[memory-correctness](24-Ontology.Reasoning#reasoning-test-surface-memory-correctness)

How it is checked

Checked by
the test surfaces that assert the invariant, through the techniques each surface lists, the structured-document validator, for each epistemic invariant the grammar's constructs ground

Population
Every test surface and document construct that names the invariant

Freshness
A verdict stands until the invariant, a surface that asserts it or a construct that grounds it changes

Refusal
The gate fails on a surface that names an unknown invariant, and the document validator fails a gate that omits a grounded clause

Observation
The runtime techniques among the surfaces that assert the invariant, which locate a violation without certifying its absence

Evidence
Watched to fire and to accept: one suite plants a surface that names an unknown invariant, another plants an invariant record with no clauses, and the bundled data validates clean

Authoritative side
The invariant record, which every surface and document construct that asserts it cites

Depends on
Not answered

Shape it refuses
Not answered

### Reliability Under Faults

Details

Invariant
The system stays reliable under faults

Surfaces
[reliability-correctness](24-Ontology.Reasoning#reasoning-test-surface-reliability-correctness)

How it is checked

Checked by
the test surfaces that assert the invariant, through the techniques each surface lists, the structured-document validator, for each epistemic invariant the grammar's constructs ground

Population
Every test surface and document construct that names the invariant

Freshness
A verdict stands until the invariant, a surface that asserts it or a construct that grounds it changes

Refusal
The gate fails on a surface that names an unknown invariant, and the document validator fails a gate that omits a grounded clause

Observation
The runtime techniques among the surfaces that assert the invariant, which locate a violation without certifying its absence

Evidence
Watched to fire and to accept: one suite plants a surface that names an unknown invariant, another plants an invariant record with no clauses, and the bundled data validates clean

Authoritative side
The invariant record, which every surface and document construct that asserts it cites

Depends on
Not answered

Shape it refuses
Not answered

### Availability Under Stress

Details

Invariant
The system stays available under stress

Surfaces
[availability-correctness](24-Ontology.Reasoning#reasoning-test-surface-availability-correctness)

How it is checked

Checked by
the test surfaces that assert the invariant, through the techniques each surface lists, the structured-document validator, for each epistemic invariant the grammar's constructs ground

Population
Every test surface and document construct that names the invariant

Freshness
A verdict stands until the invariant, a surface that asserts it or a construct that grounds it changes

Refusal
The gate fails on a surface that names an unknown invariant, and the document validator fails a gate that omits a grounded clause

Observation
The runtime techniques among the surfaces that assert the invariant, which locate a violation without certifying its absence

Evidence
Watched to fire and to accept: one suite plants a surface that names an unknown invariant, another plants an invariant record with no clauses, and the bundled data validates clean

Authoritative side
The invariant record, which every surface and document construct that asserts it cites

Depends on
Not answered

Shape it refuses
Not answered

### Consistency Across Components

Details

Invariant
Components stay consistent with each other

Surfaces
[consistency-correctness](24-Ontology.Reasoning#reasoning-test-surface-consistency-correctness)

How it is checked

Checked by
the test surfaces that assert the invariant, through the techniques each surface lists, the structured-document validator, for each epistemic invariant the grammar's constructs ground

Population
Every test surface and document construct that names the invariant

Freshness
A verdict stands until the invariant, a surface that asserts it or a construct that grounds it changes

Refusal
The gate fails on a surface that names an unknown invariant, and the document validator fails a gate that omits a grounded clause

Observation
The runtime techniques among the surfaces that assert the invariant, which locate a violation without certifying its absence

Evidence
Watched to fire and to accept: one suite plants a surface that names an unknown invariant, another plants an invariant record with no clauses, and the bundled data validates clean

Authoritative side
The invariant record, which every surface and document construct that asserts it cites

Depends on
Not answered

Shape it refuses
Not answered

### Required Determinism

Details

Invariant
Behavior is deterministic where determinism is required

Surfaces
[determinism-correctness](24-Ontology.Reasoning#reasoning-test-surface-determinism-correctness)

How it is checked

Checked by
the test surfaces that assert the invariant, through the techniques each surface lists, the structured-document validator, for each epistemic invariant the grammar's constructs ground

Population
Every test surface and document construct that names the invariant

Freshness
A verdict stands until the invariant, a surface that asserts it or a construct that grounds it changes

Refusal
The gate fails on a surface that names an unknown invariant, and the document validator fails a gate that omits a grounded clause

Observation
The runtime techniques among the surfaces that assert the invariant, which locate a violation without certifying its absence

Evidence
Watched to fire and to accept: one suite plants a surface that names an unknown invariant, another plants an invariant record with no clauses, and the bundled data validates clean

Authoritative side
The invariant record, which every surface and document construct that asserts it cites

Depends on
Not answered

Shape it refuses
Not answered

### Numerical Validity

Details

Invariant
Numerical results are valid

Surfaces
[numerical-correctness](24-Ontology.Reasoning#reasoning-test-surface-numerical-correctness)

How it is checked

Checked by
the test surfaces that assert the invariant, through the techniques each surface lists, the structured-document validator, for each epistemic invariant the grammar's constructs ground

Population
Every test surface and document construct that names the invariant

Freshness
A verdict stands until the invariant, a surface that asserts it or a construct that grounds it changes

Refusal
The gate fails on a surface that names an unknown invariant, and the document validator fails a gate that omits a grounded clause

Observation
The runtime techniques among the surfaces that assert the invariant, which locate a violation without certifying its absence

Evidence
Watched to fire and to accept: one suite plants a surface that names an unknown invariant, another plants an invariant record with no clauses, and the bundled data validates clean

Authoritative side
The invariant record, which every surface and document construct that asserts it cites

Depends on
Not answered

Shape it refuses
Not answered

### Security Boundaries

Details

Invariant
Security boundaries hold

Surfaces
[security-correctness](24-Ontology.Reasoning#reasoning-test-surface-security-correctness)

How it is checked

Checked by
the test surfaces that assert the invariant, through the techniques each surface lists, the structured-document validator, for each epistemic invariant the grammar's constructs ground

Population
Every test surface and document construct that names the invariant

Freshness
A verdict stands until the invariant, a surface that asserts it or a construct that grounds it changes

Refusal
The gate fails on a surface that names an unknown invariant, and the document validator fails a gate that omits a grounded clause

Observation
The runtime techniques among the surfaces that assert the invariant, which locate a violation without certifying its absence

Evidence
Watched to fire and to accept: one suite plants a surface that names an unknown invariant, another plants an invariant record with no clauses, and the bundled data validates clean

Authoritative side
The invariant record, which every surface and document construct that asserts it cites

Depends on
Not answered

Shape it refuses
Not answered

### Protocol Compliance

Details

Invariant
Communication complies with its protocol

Surfaces
[protocol-correctness](24-Ontology.Reasoning#reasoning-test-surface-protocol-correctness)

How it is checked

Checked by
the test surfaces that assert the invariant, through the techniques each surface lists, the structured-document validator, for each epistemic invariant the grammar's constructs ground

Population
Every test surface and document construct that names the invariant

Freshness
A verdict stands until the invariant, a surface that asserts it or a construct that grounds it changes

Refusal
The gate fails on a surface that names an unknown invariant, and the document validator fails a gate that omits a grounded clause

Observation
The runtime techniques among the surfaces that assert the invariant, which locate a violation without certifying its absence

Evidence
Watched to fire and to accept: one suite plants a surface that names an unknown invariant, another plants an invariant record with no clauses, and the bundled data validates clean

Authoritative side
The invariant record, which every surface and document construct that asserts it cites

Depends on
Not answered

Shape it refuses
Not answered

### Configuration Validity

Details

Invariant
Configuration is valid

Surfaces
[configuration-correctness](24-Ontology.Reasoning#reasoning-test-surface-configuration-correctness)

How it is checked

Checked by
the test surfaces that assert the invariant, through the techniques each surface lists, the structured-document validator, for each epistemic invariant the grammar's constructs ground

Population
Every test surface and document construct that names the invariant

Freshness
A verdict stands until the invariant, a surface that asserts it or a construct that grounds it changes

Refusal
The gate fails on a surface that names an unknown invariant, and the document validator fails a gate that omits a grounded clause

Observation
The runtime techniques among the surfaces that assert the invariant, which locate a violation without certifying its absence

Evidence
Watched to fire and to accept: one suite plants a surface that names an unknown invariant, another plants an invariant record with no clauses, and the bundled data validates clean

Authoritative side
The invariant record, which every surface and document construct that asserts it cites

Depends on
Not answered

Shape it refuses
Not answered

### Accurate Observability

Details

Invariant
Logs, metrics and traces report the system accurately

Surfaces
[observability-correctness](24-Ontology.Reasoning#reasoning-test-surface-observability-correctness)

How it is checked

Checked by
the test surfaces that assert the invariant, through the techniques each surface lists, the structured-document validator, for each epistemic invariant the grammar's constructs ground

Population
Every test surface and document construct that names the invariant

Freshness
A verdict stands until the invariant, a surface that asserts it or a construct that grounds it changes

Refusal
The gate fails on a surface that names an unknown invariant, and the document validator fails a gate that omits a grounded clause

Observation
The runtime techniques among the surfaces that assert the invariant, which locate a violation without certifying its absence

Evidence
Watched to fire and to accept: one suite plants a surface that names an unknown invariant, another plants an invariant record with no clauses, and the bundled data validates clean

Authoritative side
The invariant record, which every surface and document construct that asserts it cites

Depends on
Not answered

Shape it refuses
Not answered

### Reachable Check

Details

Invariant
Every representation in jurisdiction has a computable check

Grounded by
[JURISDICTION](25-Ontology.Grammar#pag-keyword-meta-jurisdiction), [INVARIANT](25-Ontology.Grammar#pag-keyword-invariant-invariant), [meta_field](25-Ontology.Grammar#pag-production-meta-field)

How it is checked

Checked by
the test surfaces that assert the invariant, through the techniques each surface lists, the structured-document validator, for each epistemic invariant the grammar's constructs ground

Population
Every test surface and document construct that names the invariant

Freshness
A verdict stands until the invariant, a surface that asserts it or a construct that grounds it changes

Refusal
The gate fails on a surface that names an unknown invariant, and the document validator fails a gate that omits a grounded clause

Observation
The runtime techniques among the surfaces that assert the invariant, which locate a violation without certifying its absence

Evidence
Watched to fire and to accept: one suite plants a surface that names an unknown invariant, another plants an invariant record with no clauses, and the bundled data validates clean

Authoritative side
The invariant record, which every surface and document construct that asserts it cites

Depends on
Not answered

Shape it refuses
Not answered

### Declared Domain

Details

Invariant
A check's domain is explicit and reported beside its verdict

Grounded by
[POPULATION](25-Ontology.Grammar#pag-keyword-validation-population)

How it is checked

Checked by
the test surfaces that assert the invariant, through the techniques each surface lists, the structured-document validator, for each epistemic invariant the grammar's constructs ground

Population
Every test surface and document construct that names the invariant

Freshness
A verdict stands until the invariant, a surface that asserts it or a construct that grounds it changes

Refusal
The gate fails on a surface that names an unknown invariant, and the document validator fails a gate that omits a grounded clause

Observation
The runtime techniques among the surfaces that assert the invariant, which locate a violation without certifying its absence

Evidence
Watched to fire and to accept: one suite plants a surface that names an unknown invariant, another plants an invariant record with no clauses, and the bundled data validates clean

Authoritative side
The invariant record, which every surface and document construct that asserts it cites

Depends on
Not answered

Shape it refuses
Not answered

### Declared Dependency

Details

Invariant
A dependency is declared by the referent, never inferred from a name

Grounded by
[LINK](25-Ontology.Grammar#pag-keyword-action-link), [PROPAGATE](25-Ontology.Grammar#pag-keyword-action-propagate), [RENAME](25-Ontology.Grammar#pag-keyword-action-rename), [DAG](25-Ontology.Grammar#pag-keyword-dag-dag), [DEPENDS_ON](25-Ontology.Grammar#pag-keyword-dag-depends-on), [dag_declaration](25-Ontology.Grammar#pag-production-dag-declaration), [edge_clause](25-Ontology.Grammar#pag-production-edge-clause)

How it is checked

Checked by
the test surfaces that assert the invariant, through the techniques each surface lists, the structured-document validator, for each epistemic invariant the grammar's constructs ground

Population
Every test surface and document construct that names the invariant

Freshness
A verdict stands until the invariant, a surface that asserts it or a construct that grounds it changes

Refusal
The gate fails on a surface that names an unknown invariant, and the document validator fails a gate that omits a grounded clause

Observation
The runtime techniques among the surfaces that assert the invariant, which locate a violation without certifying its absence

Evidence
Watched to fire and to accept: one suite plants a surface that names an unknown invariant, another plants an invariant record with no clauses, and the bundled data validates clean

Authoritative side
The invariant record, which every surface and document construct that asserts it cites

Depends on
Not answered

Shape it refuses
Not answered

### Checked Verdict

Details

Invariant
A verdict is itself a representation and has a reachable check of its own

Grounded by
[VERDICT](25-Ontology.Grammar#pag-keyword-report-verdict), [report_block](25-Ontology.Grammar#pag-production-report-block)

How it is checked

Checked by
the test surfaces that assert the invariant, through the techniques each surface lists, the structured-document validator, for each epistemic invariant the grammar's constructs ground

Population
Every test surface and document construct that names the invariant

Freshness
A verdict stands until the invariant, a surface that asserts it or a construct that grounds it changes

Refusal
The gate fails on a surface that names an unknown invariant, and the document validator fails a gate that omits a grounded clause

Observation
The runtime techniques among the surfaces that assert the invariant, which locate a violation without certifying its absence

Evidence
Watched to fire and to accept: one suite plants a surface that names an unknown invariant, another plants an invariant record with no clauses, and the bundled data validates clean

Authoritative side
The invariant record, which every surface and document construct that asserts it cites

Depends on
Not answered

Shape it refuses
Not answered

### Preserved Distinction

Details

Invariant
A lowering keeps every distinction a later check needs

Grounded by
[CONVERT](25-Ontology.Grammar#pag-keyword-action-convert), [PRESERVES](25-Ontology.Grammar#pag-keyword-node-preserves), [preserves_clause](25-Ontology.Grammar#pag-production-preserves-clause)

How it is checked

Checked by
the test surfaces that assert the invariant, through the techniques each surface lists, the structured-document validator, for each epistemic invariant the grammar's constructs ground

Population
Every test surface and document construct that names the invariant

Freshness
A verdict stands until the invariant, a surface that asserts it or a construct that grounds it changes

Refusal
The gate fails on a surface that names an unknown invariant, and the document validator fails a gate that omits a grounded clause

Observation
The runtime techniques among the surfaces that assert the invariant, which locate a violation without certifying its absence

Evidence
Watched to fire and to accept: one suite plants a surface that names an unknown invariant, another plants an invariant record with no clauses, and the bundled data validates clean

Authoritative side
The invariant record, which every surface and document construct that asserts it cites

Depends on
Not answered

Shape it refuses
Not answered

### Fresh Read

Details

Invariant
A check reads a representation derived after the last relevant mutator

Grounded by
[FRESHNESS](25-Ontology.Grammar#pag-keyword-validation-freshness)

How it is checked

Checked by
the test surfaces that assert the invariant, through the techniques each surface lists, the structured-document validator, for each epistemic invariant the grammar's constructs ground

Population
Every test surface and document construct that names the invariant

Freshness
A verdict stands until the invariant, a surface that asserts it or a construct that grounds it changes

Refusal
The gate fails on a surface that names an unknown invariant, and the document validator fails a gate that omits a grounded clause

Observation
The runtime techniques among the surfaces that assert the invariant, which locate a violation without certifying its absence

Evidence
Watched to fire and to accept: one suite plants a surface that names an unknown invariant, another plants an invariant record with no clauses, and the bundled data validates clean

Authoritative side
The invariant record, which every surface and document construct that asserts it cites

Depends on
Not answered

Shape it refuses
Not answered

### One Derivation

Details

Invariant
One canonical question has one authoritative derivation

Grounded by
[COPY](25-Ontology.Grammar#pag-keyword-action-copy)

How it is checked

Checked by
the test surfaces that assert the invariant, through the techniques each surface lists, the structured-document validator, for each epistemic invariant the grammar's constructs ground

Population
Every test surface and document construct that names the invariant

Freshness
A verdict stands until the invariant, a surface that asserts it or a construct that grounds it changes

Refusal
The gate fails on a surface that names an unknown invariant, and the document validator fails a gate that omits a grounded clause

Observation
The runtime techniques among the surfaces that assert the invariant, which locate a violation without certifying its absence

Evidence
Watched to fire and to accept: one suite plants a surface that names an unknown invariant, another plants an invariant record with no clauses, and the bundled data validates clean

Authoritative side
The invariant record, which every surface and document construct that asserts it cites

Depends on
Not answered

Shape it refuses
Not answered

### Weakest Link

Details

Invariant
A chain is as certain as its least certain link, and a link below the floor is removed from the chain

Grounded by
[PRIORITY](25-Ontology.Grammar#pag-keyword-meta-priority)

How it is checked

Checked by
the test surfaces that assert the invariant, through the techniques each surface lists, the structured-document validator, for each epistemic invariant the grammar's constructs ground

Population
Every test surface and document construct that names the invariant

Freshness
A verdict stands until the invariant, a surface that asserts it or a construct that grounds it changes

Refusal
The gate fails on a surface that names an unknown invariant, and the document validator fails a gate that omits a grounded clause

Observation
The runtime techniques among the surfaces that assert the invariant, which locate a violation without certifying its absence

Evidence
Watched to fire and to accept: one suite plants a surface that names an unknown invariant, another plants an invariant record with no clauses, and the bundled data validates clean

Authoritative side
The invariant record, which every surface and document construct that asserts it cites

Depends on
Not answered

Shape it refuses
Not answered

### Observation Scope

Details

Invariant
Dynamic observation locates a failure and never certifies absence

Grounded by
[OBSERVED](25-Ontology.Grammar#pag-keyword-report-observed)

How it is checked

Checked by
the test surfaces that assert the invariant, through the techniques each surface lists, the structured-document validator, for each epistemic invariant the grammar's constructs ground

Population
Every test surface and document construct that names the invariant

Freshness
A verdict stands until the invariant, a surface that asserts it or a construct that grounds it changes

Refusal
The gate fails on a surface that names an unknown invariant, and the document validator fails a gate that omits a grounded clause

Observation
The runtime techniques among the surfaces that assert the invariant, which locate a violation without certifying its absence

Evidence
Watched to fire and to accept: one suite plants a surface that names an unknown invariant, another plants an invariant record with no clauses, and the bundled data validates clean

Authoritative side
The invariant record, which every surface and document construct that asserts it cites

Depends on
Not answered

Shape it refuses
Not answered

### Three-Condition Stop

Details

Invariant
A run stops when saturation, completion and verification all hold, or when it is blocked on something outside it

Grounded by
[COMPLETION](25-Ontology.Grammar#pag-keyword-report-completion)

How it is checked

Checked by
the test surfaces that assert the invariant, through the techniques each surface lists, the structured-document validator, for each epistemic invariant the grammar's constructs ground

Population
Every test surface and document construct that names the invariant

Freshness
A verdict stands until the invariant, a surface that asserts it or a construct that grounds it changes

Refusal
The gate fails on a surface that names an unknown invariant, and the document validator fails a gate that omits a grounded clause

Observation
The runtime techniques among the surfaces that assert the invariant, which locate a violation without certifying its absence

Evidence
Watched to fire and to accept: one suite plants a surface that names an unknown invariant, another plants an invariant record with no clauses, and the bundled data validates clean

Authoritative side
The invariant record, which every surface and document construct that asserts it cites

Depends on
Not answered

Shape it refuses
Not answered

## Failure shapes

Each failure shape names a way a check goes wrong without failing, the invariant it breaks, its fix, the records it shows up in and the quality rules that refuse it.

### No reachable check

Details

Shape
A representation that no check reaches.

Fix
Declare the representation into a check's jurisdiction, or state in writing that it lies outside it.

Breaks
[epi-reachable-check](24-Ontology.Reasoning#reasoning-invariant-epi-reachable-check)

Seen in
[Manual-Only Governance](21-Ontology.Principles#architecture-manual-only-governance), [Unobservable Failure](21-Ontology.Principles#architecture-unobservable-failure), [Untested Implementation](22-Ontology.Lexicon#lexicon-untested-implementation)

Refused by rules
None, because whether a representation is reachable is a property of the gate's jurisdiction, which no source rule sees

How it is checked

Checked by
the quality rules each shape names, which refuse its syntactic signature where one exists, the classification step of the verification substrate, which files every silent failure under a shape before a fix is chosen

Population
Every source file the named rules lint, and every failure a check or a review classifies

Freshness
A verdict stands until the linted source, a named rule or the shape's instances change

Refusal
A named rule fails the lint stage on the signature; the invariant each shape breaks is gated in every structured document that grounds it

Observation
The runtime observations that locate a failure, which are then filed under a shape

Evidence
Watched to fire and to accept: a suite plants a shape that names no invariant and no canon, and the bundled shapes validate clean

Authoritative side
The invariant the shape breaks, which the shape cites, while each named rule conforms to the shape's signature

Depends on
Not answered

Shape it refuses
Not answered

### Empty domain

Details

Shape
A check that ran over an empty domain and reported a pass.

Fix
Report the population beside every rate, and confirm at start-up that every name the check uses resolves.

Breaks
[epi-declared-domain](24-Ontology.Reasoning#reasoning-invariant-epi-declared-domain)

Seen in
[Silent Failure](22-Ontology.Lexicon#lexicon-silent-failure)

Refused by rules
empty-block, exception-handling

How it is checked

Checked by
the quality rules each shape names, which refuse its syntactic signature where one exists, the classification step of the verification substrate, which files every silent failure under a shape before a fix is chosen

Population
Every source file the named rules lint, and every failure a check or a review classifies

Freshness
A verdict stands until the linted source, a named rule or the shape's instances change

Refusal
A named rule fails the lint stage on the signature; the invariant each shape breaks is gated in every structured document that grounds it

Observation
The runtime observations that locate a failure, which are then filed under a shape

Evidence
Watched to fire and to accept: a suite plants a shape that names no invariant and no canon, and the bundled shapes validate clean

Authoritative side
The invariant the shape breaks, which the shape cites, while each named rule conforms to the shape's signature

Depends on
Not answered

Shape it refuses
Not answered

### Spent parent

Details

Shape
A parent counted as read while its children were never read.

Fix
Subtract the read set from the child set and report what remains.

Breaks
[epi-declared-domain](24-Ontology.Reasoning#reasoning-invariant-epi-declared-domain)

Refused by rules
None, because a read set is known only while the run executes

How it is checked

Checked by
the quality rules each shape names, which refuse its syntactic signature where one exists, the classification step of the verification substrate, which files every silent failure under a shape before a fix is chosen

Population
Every source file the named rules lint, and every failure a check or a review classifies

Freshness
A verdict stands until the linted source, a named rule or the shape's instances change

Refusal
A named rule fails the lint stage on the signature; the invariant each shape breaks is gated in every structured document that grounds it

Observation
The runtime observations that locate a failure, which are then filed under a shape

Evidence
Watched to fire and to accept: a suite plants a shape that names no invariant and no canon, and the bundled shapes validate clean

Authoritative side
The invariant the shape breaks, which the shape cites, while each named rule conforms to the shape's signature

Depends on
Not answered

Shape it refuses
Not answered

### Edge from spelling

Details

Shape
A dependency created because two names share a word.

Fix
Join on the id the referent declares.

Breaks
[epi-declared-dependency](24-Ontology.Reasoning#reasoning-invariant-epi-declared-dependency)

Seen in
[Hidden Dependencies](22-Ontology.Lexicon#lexicon-hidden-dependencies)

Refused by rules
None, because a join on spelling reads like any other string comparison in source

How it is checked

Checked by
the quality rules each shape names, which refuse its syntactic signature where one exists, the classification step of the verification substrate, which files every silent failure under a shape before a fix is chosen

Population
Every source file the named rules lint, and every failure a check or a review classifies

Freshness
A verdict stands until the linted source, a named rule or the shape's instances change

Refusal
A named rule fails the lint stage on the signature; the invariant each shape breaks is gated in every structured document that grounds it

Observation
The runtime observations that locate a failure, which are then filed under a shape

Evidence
Watched to fire and to accept: a suite plants a shape that names no invariant and no canon, and the bundled shapes validate clean

Authoritative side
The invariant the shape breaks, which the shape cites, while each named rule conforms to the shape's signature

Depends on
Not answered

Shape it refuses
Not answered

### Trusted leaf

Details

Shape
A node inside the graph that is trusted without a check, such as an exit code or a modification time.

Fix
Route the node through a check that can fail, and disclose what no check can reach.

Breaks
[epi-verdict-is-representation](24-Ontology.Reasoning#reasoning-invariant-epi-verdict-is-representation)

Seen in
[Flaky Test Normalization](21-Ontology.Principles#architecture-flaky-test-normalization), [Mock Mirage](21-Ontology.Principles#architecture-mock-mirage), [Security Theater](21-Ontology.Principles#architecture-security-theater)

Refused by rules
error-handling

How it is checked

Checked by
the quality rules each shape names, which refuse its syntactic signature where one exists, the classification step of the verification substrate, which files every silent failure under a shape before a fix is chosen

Population
Every source file the named rules lint, and every failure a check or a review classifies

Freshness
A verdict stands until the linted source, a named rule or the shape's instances change

Refusal
A named rule fails the lint stage on the signature; the invariant each shape breaks is gated in every structured document that grounds it

Observation
The runtime observations that locate a failure, which are then filed under a shape

Evidence
Watched to fire and to accept: a suite plants a shape that names no invariant and no canon, and the bundled shapes validate clean

Authoritative side
The invariant the shape breaks, which the shape cites, while each named rule conforms to the shape's signature

Depends on
Not answered

Shape it refuses
Not answered

### Lossy lowering

Details

Shape
A reshaped representation that dropped a distinction a later check needs.

Fix
Keep the distinction, and refuse at the writer anything the layout cannot express.

Breaks
[epi-preserved-distinction](24-Ontology.Reasoning#reasoning-invariant-epi-preserved-distinction)

Seen in
[Null Semantics Drift](21-Ontology.Principles#architecture-null-semantics-drift), [Schema Drift](21-Ontology.Principles#architecture-schema-drift), [Silent Data Corruption](21-Ontology.Principles#architecture-silent-data-corruption)

Refused by rules
type-safety

How it is checked

Checked by
the quality rules each shape names, which refuse its syntactic signature where one exists, the classification step of the verification substrate, which files every silent failure under a shape before a fix is chosen

Population
Every source file the named rules lint, and every failure a check or a review classifies

Freshness
A verdict stands until the linted source, a named rule or the shape's instances change

Refusal
A named rule fails the lint stage on the signature; the invariant each shape breaks is gated in every structured document that grounds it

Observation
The runtime observations that locate a failure, which are then filed under a shape

Evidence
Watched to fire and to accept: a suite plants a shape that names no invariant and no canon, and the bundled shapes validate clean

Authoritative side
The invariant the shape breaks, which the shape cites, while each named rule conforms to the shape's signature

Depends on
Not answered

Shape it refuses
Not answered

### Stale read

Details

Shape
A check that reads a representation the run already changed.

Fix
Derive after the last mutator, and decide freshness by the fingerprint of the inputs and the code.

Breaks
[epi-fresh-read](24-Ontology.Reasoning#reasoning-invariant-epi-fresh-read)

Seen in
[Cache Poisoning by Design](21-Ontology.Principles#architecture-cache-poisoning-by-design)

Refused by rules
None, because no catalogued rule refuses a cache keyed by time or by lifetime alone

How it is checked

Checked by
the quality rules each shape names, which refuse its syntactic signature where one exists, the classification step of the verification substrate, which files every silent failure under a shape before a fix is chosen

Population
Every source file the named rules lint, and every failure a check or a review classifies

Freshness
A verdict stands until the linted source, a named rule or the shape's instances change

Refusal
A named rule fails the lint stage on the signature; the invariant each shape breaks is gated in every structured document that grounds it

Observation
The runtime observations that locate a failure, which are then filed under a shape

Evidence
Watched to fire and to accept: a suite plants a shape that names no invariant and no canon, and the bundled shapes validate clean

Authoritative side
The invariant the shape breaks, which the shape cites, while each named rule conforms to the shape's signature

Depends on
Not answered

Shape it refuses
Not answered

### Two derivations

Details

Shape
One question answered by two derivations that can drift apart.

Fix
Collapse them to one derivation, computed by the producer of the answer.

Breaks
[epi-one-derivation](24-Ontology.Reasoning#reasoning-invariant-epi-one-derivation)

Seen in
[Duplicated Authority](22-Ontology.Lexicon#lexicon-duplicated-authority)

Refused by rules
duplicate-code

How it is checked

Checked by
the quality rules each shape names, which refuse its syntactic signature where one exists, the classification step of the verification substrate, which files every silent failure under a shape before a fix is chosen

Population
Every source file the named rules lint, and every failure a check or a review classifies

Freshness
A verdict stands until the linted source, a named rule or the shape's instances change

Refusal
A named rule fails the lint stage on the signature; the invariant each shape breaks is gated in every structured document that grounds it

Observation
The runtime observations that locate a failure, which are then filed under a shape

Evidence
Watched to fire and to accept: a suite plants a shape that names no invariant and no canon, and the bundled shapes validate clean

Authoritative side
The invariant the shape breaks, which the shape cites, while each named rule conforms to the shape's signature

Depends on
Not answered

Shape it refuses
Not answered

### Weak link kept

Details

Shape
A link below the certainty floor kept in a chain with a flag on it.

Fix
Remove the link from the chain.

Breaks
[epi-weakest-link](24-Ontology.Reasoning#reasoning-invariant-epi-weakest-link)

Refused by rules
None, because the certainty of a link is a property of the chain, which no source rule sees

How it is checked

Checked by
the quality rules each shape names, which refuse its syntactic signature where one exists, the classification step of the verification substrate, which files every silent failure under a shape before a fix is chosen

Population
Every source file the named rules lint, and every failure a check or a review classifies

Freshness
A verdict stands until the linted source, a named rule or the shape's instances change

Refusal
A named rule fails the lint stage on the signature; the invariant each shape breaks is gated in every structured document that grounds it

Observation
The runtime observations that locate a failure, which are then filed under a shape

Evidence
Watched to fire and to accept: a suite plants a shape that names no invariant and no canon, and the bundled shapes validate clean

Authoritative side
The invariant the shape breaks, which the shape cites, while each named rule conforms to the shape's signature

Depends on
Not answered

Shape it refuses
Not answered

### Absence certified by observation

Details

Shape
No observed failure read as proof that no failure exists.

Fix
Use the observation to locate failures, and leave the verdict on absence to a check.

Breaks
[epi-observation-locates](24-Ontology.Reasoning#reasoning-invariant-epi-observation-locates)

Refused by rules
None, because the shape lies in how a report is read, not in source

How it is checked

Checked by
the quality rules each shape names, which refuse its syntactic signature where one exists, the classification step of the verification substrate, which files every silent failure under a shape before a fix is chosen

Population
Every source file the named rules lint, and every failure a check or a review classifies

Freshness
A verdict stands until the linted source, a named rule or the shape's instances change

Refusal
A named rule fails the lint stage on the signature; the invariant each shape breaks is gated in every structured document that grounds it

Observation
The runtime observations that locate a failure, which are then filed under a shape

Evidence
Watched to fire and to accept: a suite plants a shape that names no invariant and no canon, and the bundled shapes validate clean

Authoritative side
The invariant the shape breaks, which the shape cites, while each named rule conforms to the shape's signature

Depends on
Not answered

Shape it refuses
Not answered

### Stop on confidence

Details

Shape
A run that stops because the model is confident, before completion, saturation and verification hold.

Fix
Stop only when the three conditions hold, or when the run is blocked on something outside it.

Breaks
[epi-terminate-on-three](24-Ontology.Reasoning#reasoning-invariant-epi-terminate-on-three)

Refused by rules
None, because the shape lies in how a run decides to stop, not in source

How it is checked

Checked by
the quality rules each shape names, which refuse its syntactic signature where one exists, the classification step of the verification substrate, which files every silent failure under a shape before a fix is chosen

Population
Every source file the named rules lint, and every failure a check or a review classifies

Freshness
A verdict stands until the linted source, a named rule or the shape's instances change

Refusal
A named rule fails the lint stage on the signature; the invariant each shape breaks is gated in every structured document that grounds it

Observation
The runtime observations that locate a failure, which are then filed under a shape

Evidence
Watched to fire and to accept: a suite plants a shape that names no invariant and no canon, and the bundled shapes validate clean

Authoritative side
The invariant the shape breaks, which the shape cites, while each named rule conforms to the shape's signature

Depends on
Not answered

Shape it refuses
Not answered

### Unfailable floor

Details

Shape
A threshold set below what its population already meets, so the check it guards cannot fail until most of the population is gone.

Fix
Set the floor from the population as it stands, and plant a case below it to watch the check fail.

Breaks
[epi-verdict-is-representation](24-Ontology.Reasoning#reasoning-invariant-epi-verdict-is-representation)

Refused by rules
None, because whether a floor can be reached is a property of the population, which no source rule sees

How it is checked

Checked by
the quality rules each shape names, which refuse its syntactic signature where one exists, the classification step of the verification substrate, which files every silent failure under a shape before a fix is chosen

Population
Every source file the named rules lint, and every failure a check or a review classifies

Freshness
A verdict stands until the linted source, a named rule or the shape's instances change

Refusal
A named rule fails the lint stage on the signature; the invariant each shape breaks is gated in every structured document that grounds it

Observation
The runtime observations that locate a failure, which are then filed under a shape

Evidence
Watched to fire and to accept: a suite plants a shape that names no invariant and no canon, and the bundled shapes validate clean

Authoritative side
The invariant the shape breaks, which the shape cites, while each named rule conforms to the shape's signature

Depends on
Not answered

Shape it refuses
Not answered

### Verdictless verifier

Details

Shape
A tool named as a verifier that reports no pass, no fail and no exit code, so what it examines has no check at all.

Fix
Give the tool a verdict and an exit code, or rename it to the probe it is.

Breaks
[epi-reachable-check](24-Ontology.Reasoning#reasoning-invariant-epi-reachable-check)

Refused by rules
None, because whether a tool issues a verdict is a property of its output contract, which no source rule sees

How it is checked

Checked by
the quality rules each shape names, which refuse its syntactic signature where one exists, the classification step of the verification substrate, which files every silent failure under a shape before a fix is chosen

Population
Every source file the named rules lint, and every failure a check or a review classifies

Freshness
A verdict stands until the linted source, a named rule or the shape's instances change

Refusal
A named rule fails the lint stage on the signature; the invariant each shape breaks is gated in every structured document that grounds it

Observation
The runtime observations that locate a failure, which are then filed under a shape

Evidence
Watched to fire and to accept: a suite plants a shape that names no invariant and no canon, and the bundled shapes validate clean

Authoritative side
The invariant the shape breaks, which the shape cites, while each named rule conforms to the shape's signature

Depends on
Not answered

Shape it refuses
Not answered

### Unindexed construct kind

Details

Shape
A kind of construct the index a family of checks reads never records, so every check over that index misses every construct of the kind.

Fix
Record the kind in the index, and confirm that a planted construct of the kind is reported.

Breaks
[epi-preserved-distinction](24-Ontology.Reasoning#reasoning-invariant-epi-preserved-distinction)

Refused by rules
None, because an index's coverage of construct kinds is a property of its builder, which no source rule sees

How it is checked

Checked by
the quality rules each shape names, which refuse its syntactic signature where one exists, the classification step of the verification substrate, which files every silent failure under a shape before a fix is chosen

Population
Every source file the named rules lint, and every failure a check or a review classifies

Freshness
A verdict stands until the linted source, a named rule or the shape's instances change

Refusal
A named rule fails the lint stage on the signature; the invariant each shape breaks is gated in every structured document that grounds it

Observation
The runtime observations that locate a failure, which are then filed under a shape

Evidence
Watched to fire and to accept: a suite plants a shape that names no invariant and no canon, and the bundled shapes validate clean

Authoritative side
The invariant the shape breaks, which the shape cites, while each named rule conforms to the shape's signature

Depends on
Not answered

Shape it refuses
Not answered

## The uncovered cells

These cells of the dimension and lens grid are not yet covered by any surface. The list is derived from the grid and the surfaces, never stored.

### identity through temporal

Details

[identity](24-Ontology.Reasoning#reasoning-dimension-identity) through [temporal](24-Ontology.Reasoning#reasoning-lens-time)

### identity through spatial

Details

[identity](24-Ontology.Reasoning#reasoning-dimension-identity) through [spatial](24-Ontology.Reasoning#reasoning-lens-space)

### identity through statistical

Details

[identity](24-Ontology.Reasoning#reasoning-dimension-identity) through [statistical](24-Ontology.Reasoning#reasoning-lens-statistical)

### identity through frequency

Details

[identity](24-Ontology.Reasoning#reasoning-dimension-identity) through [frequency](24-Ontology.Reasoning#reasoning-lens-frequency)

### identity through sequential

Details

[identity](24-Ontology.Reasoning#reasoning-dimension-identity) through [sequential](24-Ontology.Reasoning#reasoning-lens-sequential)

### identity through relational

Details

[identity](24-Ontology.Reasoning#reasoning-dimension-identity) through [relational](24-Ontology.Reasoning#reasoning-lens-relation)

### identity through behavioral

Details

[identity](24-Ontology.Reasoning#reasoning-dimension-identity) through [behavioral](24-Ontology.Reasoning#reasoning-lens-behavior)

### identity through functional

Details

[identity](24-Ontology.Reasoning#reasoning-dimension-identity) through [functional](24-Ontology.Reasoning#reasoning-lens-function)

### identity through semantic

Details

[identity](24-Ontology.Reasoning#reasoning-dimension-identity) through [semantic](24-Ontology.Reasoning#reasoning-lens-meaning)

### identity through causal

Details

[identity](24-Ontology.Reasoning#reasoning-dimension-identity) through [causal](24-Ontology.Reasoning#reasoning-lens-cause)

### identity through predictive

Details

[identity](24-Ontology.Reasoning#reasoning-dimension-identity) through [predictive](24-Ontology.Reasoning#reasoning-lens-prediction)

### identity through anomaly

Details

[identity](24-Ontology.Reasoning#reasoning-dimension-identity) through [anomaly](24-Ontology.Reasoning#reasoning-lens-anomaly)

### identity through evolutionary

Details

[identity](24-Ontology.Reasoning#reasoning-dimension-identity) through [evolutionary](24-Ontology.Reasoning#reasoning-lens-change)

### identity through fractal

Details

[identity](24-Ontology.Reasoning#reasoning-dimension-identity) through [fractal](24-Ontology.Reasoning#reasoning-lens-fractal)

### identity through transformational

Details

[identity](24-Ontology.Reasoning#reasoning-dimension-identity) through [transformational](24-Ontology.Reasoning#reasoning-lens-transformation)

### identity through invariant

Details

[identity](24-Ontology.Reasoning#reasoning-dimension-identity) through [invariant](24-Ontology.Reasoning#reasoning-lens-invariant)

### identity through optimization

Details

[identity](24-Ontology.Reasoning#reasoning-dimension-identity) through [optimization](24-Ontology.Reasoning#reasoning-lens-optimization)

### identity through complexity

Details

[identity](24-Ontology.Reasoning#reasoning-dimension-identity) through [complexity](24-Ontology.Reasoning#reasoning-lens-complexity)

### composition through structural

Details

[composition](24-Ontology.Reasoning#reasoning-dimension-composition) through [structural](24-Ontology.Reasoning#reasoning-lens-structure)

### composition through temporal

Details

[composition](24-Ontology.Reasoning#reasoning-dimension-composition) through [temporal](24-Ontology.Reasoning#reasoning-lens-time)

### composition through spatial

Details

[composition](24-Ontology.Reasoning#reasoning-dimension-composition) through [spatial](24-Ontology.Reasoning#reasoning-lens-space)

### composition through statistical

Details

[composition](24-Ontology.Reasoning#reasoning-dimension-composition) through [statistical](24-Ontology.Reasoning#reasoning-lens-statistical)

### composition through frequency

Details

[composition](24-Ontology.Reasoning#reasoning-dimension-composition) through [frequency](24-Ontology.Reasoning#reasoning-lens-frequency)

### composition through sequential

Details

[composition](24-Ontology.Reasoning#reasoning-dimension-composition) through [sequential](24-Ontology.Reasoning#reasoning-lens-sequential)

### composition through relational

Details

[composition](24-Ontology.Reasoning#reasoning-dimension-composition) through [relational](24-Ontology.Reasoning#reasoning-lens-relation)

### composition through functional

Details

[composition](24-Ontology.Reasoning#reasoning-dimension-composition) through [functional](24-Ontology.Reasoning#reasoning-lens-function)

### composition through semantic

Details

[composition](24-Ontology.Reasoning#reasoning-dimension-composition) through [semantic](24-Ontology.Reasoning#reasoning-lens-meaning)

### composition through causal

Details

[composition](24-Ontology.Reasoning#reasoning-dimension-composition) through [causal](24-Ontology.Reasoning#reasoning-lens-cause)

### composition through predictive

Details

[composition](24-Ontology.Reasoning#reasoning-dimension-composition) through [predictive](24-Ontology.Reasoning#reasoning-lens-prediction)

### composition through anomaly

Details

[composition](24-Ontology.Reasoning#reasoning-dimension-composition) through [anomaly](24-Ontology.Reasoning#reasoning-lens-anomaly)

### composition through fractal

Details

[composition](24-Ontology.Reasoning#reasoning-dimension-composition) through [fractal](24-Ontology.Reasoning#reasoning-lens-fractal)

### composition through transformational

Details

[composition](24-Ontology.Reasoning#reasoning-dimension-composition) through [transformational](24-Ontology.Reasoning#reasoning-lens-transformation)

### composition through invariant

Details

[composition](24-Ontology.Reasoning#reasoning-dimension-composition) through [invariant](24-Ontology.Reasoning#reasoning-lens-invariant)

### composition through optimization

Details

[composition](24-Ontology.Reasoning#reasoning-dimension-composition) through [optimization](24-Ontology.Reasoning#reasoning-lens-optimization)

### composition through complexity

Details

[composition](24-Ontology.Reasoning#reasoning-dimension-composition) through [complexity](24-Ontology.Reasoning#reasoning-lens-complexity)

### structure through temporal

Details

[structure](24-Ontology.Reasoning#reasoning-dimension-structure) through [temporal](24-Ontology.Reasoning#reasoning-lens-time)

### structure through spatial

Details

[structure](24-Ontology.Reasoning#reasoning-dimension-structure) through [spatial](24-Ontology.Reasoning#reasoning-lens-space)

### structure through statistical

Details

[structure](24-Ontology.Reasoning#reasoning-dimension-structure) through [statistical](24-Ontology.Reasoning#reasoning-lens-statistical)

### structure through frequency

Details

[structure](24-Ontology.Reasoning#reasoning-dimension-structure) through [frequency](24-Ontology.Reasoning#reasoning-lens-frequency)

### structure through sequential

Details

[structure](24-Ontology.Reasoning#reasoning-dimension-structure) through [sequential](24-Ontology.Reasoning#reasoning-lens-sequential)

### structure through relational

Details

[structure](24-Ontology.Reasoning#reasoning-dimension-structure) through [relational](24-Ontology.Reasoning#reasoning-lens-relation)

### structure through behavioral

Details

[structure](24-Ontology.Reasoning#reasoning-dimension-structure) through [behavioral](24-Ontology.Reasoning#reasoning-lens-behavior)

### structure through functional

Details

[structure](24-Ontology.Reasoning#reasoning-dimension-structure) through [functional](24-Ontology.Reasoning#reasoning-lens-function)

### structure through semantic

Details

[structure](24-Ontology.Reasoning#reasoning-dimension-structure) through [semantic](24-Ontology.Reasoning#reasoning-lens-meaning)

### structure through causal

Details

[structure](24-Ontology.Reasoning#reasoning-dimension-structure) through [causal](24-Ontology.Reasoning#reasoning-lens-cause)

### structure through predictive

Details

[structure](24-Ontology.Reasoning#reasoning-dimension-structure) through [predictive](24-Ontology.Reasoning#reasoning-lens-prediction)

### structure through anomaly

Details

[structure](24-Ontology.Reasoning#reasoning-dimension-structure) through [anomaly](24-Ontology.Reasoning#reasoning-lens-anomaly)

### structure through evolutionary

Details

[structure](24-Ontology.Reasoning#reasoning-dimension-structure) through [evolutionary](24-Ontology.Reasoning#reasoning-lens-change)

### structure through fractal

Details

[structure](24-Ontology.Reasoning#reasoning-dimension-structure) through [fractal](24-Ontology.Reasoning#reasoning-lens-fractal)

### structure through transformational

Details

[structure](24-Ontology.Reasoning#reasoning-dimension-structure) through [transformational](24-Ontology.Reasoning#reasoning-lens-transformation)

### structure through invariant

Details

[structure](24-Ontology.Reasoning#reasoning-dimension-structure) through [invariant](24-Ontology.Reasoning#reasoning-lens-invariant)

### structure through optimization

Details

[structure](24-Ontology.Reasoning#reasoning-dimension-structure) through [optimization](24-Ontology.Reasoning#reasoning-lens-optimization)

### structure through complexity

Details

[structure](24-Ontology.Reasoning#reasoning-dimension-structure) through [complexity](24-Ontology.Reasoning#reasoning-lens-complexity)

### relation through structural

Details

[relation](24-Ontology.Reasoning#reasoning-dimension-relation) through [structural](24-Ontology.Reasoning#reasoning-lens-structure)

### relation through temporal

Details

[relation](24-Ontology.Reasoning#reasoning-dimension-relation) through [temporal](24-Ontology.Reasoning#reasoning-lens-time)

### relation through spatial

Details

[relation](24-Ontology.Reasoning#reasoning-dimension-relation) through [spatial](24-Ontology.Reasoning#reasoning-lens-space)

### relation through frequency

Details

[relation](24-Ontology.Reasoning#reasoning-dimension-relation) through [frequency](24-Ontology.Reasoning#reasoning-lens-frequency)

### relation through behavioral

Details

[relation](24-Ontology.Reasoning#reasoning-dimension-relation) through [behavioral](24-Ontology.Reasoning#reasoning-lens-behavior)

### relation through functional

Details

[relation](24-Ontology.Reasoning#reasoning-dimension-relation) through [functional](24-Ontology.Reasoning#reasoning-lens-function)

### relation through semantic

Details

[relation](24-Ontology.Reasoning#reasoning-dimension-relation) through [semantic](24-Ontology.Reasoning#reasoning-lens-meaning)

### relation through causal

Details

[relation](24-Ontology.Reasoning#reasoning-dimension-relation) through [causal](24-Ontology.Reasoning#reasoning-lens-cause)

### relation through predictive

Details

[relation](24-Ontology.Reasoning#reasoning-dimension-relation) through [predictive](24-Ontology.Reasoning#reasoning-lens-prediction)

### relation through anomaly

Details

[relation](24-Ontology.Reasoning#reasoning-dimension-relation) through [anomaly](24-Ontology.Reasoning#reasoning-lens-anomaly)

### relation through evolutionary

Details

[relation](24-Ontology.Reasoning#reasoning-dimension-relation) through [evolutionary](24-Ontology.Reasoning#reasoning-lens-change)

### relation through fractal

Details

[relation](24-Ontology.Reasoning#reasoning-dimension-relation) through [fractal](24-Ontology.Reasoning#reasoning-lens-fractal)

### relation through transformational

Details

[relation](24-Ontology.Reasoning#reasoning-dimension-relation) through [transformational](24-Ontology.Reasoning#reasoning-lens-transformation)

### relation through invariant

Details

[relation](24-Ontology.Reasoning#reasoning-dimension-relation) through [invariant](24-Ontology.Reasoning#reasoning-lens-invariant)

### relation through optimization

Details

[relation](24-Ontology.Reasoning#reasoning-dimension-relation) through [optimization](24-Ontology.Reasoning#reasoning-lens-optimization)

### relation through complexity

Details

[relation](24-Ontology.Reasoning#reasoning-dimension-relation) through [complexity](24-Ontology.Reasoning#reasoning-lens-complexity)

### space through structural

Details

[space](24-Ontology.Reasoning#reasoning-dimension-space) through [structural](24-Ontology.Reasoning#reasoning-lens-structure)

### space through temporal

Details

[space](24-Ontology.Reasoning#reasoning-dimension-space) through [temporal](24-Ontology.Reasoning#reasoning-lens-time)

### space through spatial

Details

[space](24-Ontology.Reasoning#reasoning-dimension-space) through [spatial](24-Ontology.Reasoning#reasoning-lens-space)

### space through statistical

Details

[space](24-Ontology.Reasoning#reasoning-dimension-space) through [statistical](24-Ontology.Reasoning#reasoning-lens-statistical)

### space through frequency

Details

[space](24-Ontology.Reasoning#reasoning-dimension-space) through [frequency](24-Ontology.Reasoning#reasoning-lens-frequency)

### space through sequential

Details

[space](24-Ontology.Reasoning#reasoning-dimension-space) through [sequential](24-Ontology.Reasoning#reasoning-lens-sequential)

### space through relational

Details

[space](24-Ontology.Reasoning#reasoning-dimension-space) through [relational](24-Ontology.Reasoning#reasoning-lens-relation)

### space through behavioral

Details

[space](24-Ontology.Reasoning#reasoning-dimension-space) through [behavioral](24-Ontology.Reasoning#reasoning-lens-behavior)

### space through functional

Details

[space](24-Ontology.Reasoning#reasoning-dimension-space) through [functional](24-Ontology.Reasoning#reasoning-lens-function)

### space through semantic

Details

[space](24-Ontology.Reasoning#reasoning-dimension-space) through [semantic](24-Ontology.Reasoning#reasoning-lens-meaning)

### space through causal

Details

[space](24-Ontology.Reasoning#reasoning-dimension-space) through [causal](24-Ontology.Reasoning#reasoning-lens-cause)

### space through predictive

Details

[space](24-Ontology.Reasoning#reasoning-dimension-space) through [predictive](24-Ontology.Reasoning#reasoning-lens-prediction)

### space through anomaly

Details

[space](24-Ontology.Reasoning#reasoning-dimension-space) through [anomaly](24-Ontology.Reasoning#reasoning-lens-anomaly)

### space through evolutionary

Details

[space](24-Ontology.Reasoning#reasoning-dimension-space) through [evolutionary](24-Ontology.Reasoning#reasoning-lens-change)

### space through fractal

Details

[space](24-Ontology.Reasoning#reasoning-dimension-space) through [fractal](24-Ontology.Reasoning#reasoning-lens-fractal)

### space through transformational

Details

[space](24-Ontology.Reasoning#reasoning-dimension-space) through [transformational](24-Ontology.Reasoning#reasoning-lens-transformation)

### space through invariant

Details

[space](24-Ontology.Reasoning#reasoning-dimension-space) through [invariant](24-Ontology.Reasoning#reasoning-lens-invariant)

### space through optimization

Details

[space](24-Ontology.Reasoning#reasoning-dimension-space) through [optimization](24-Ontology.Reasoning#reasoning-lens-optimization)

### space through complexity

Details

[space](24-Ontology.Reasoning#reasoning-dimension-space) through [complexity](24-Ontology.Reasoning#reasoning-lens-complexity)

### time through structural

Details

[time](24-Ontology.Reasoning#reasoning-dimension-time) through [structural](24-Ontology.Reasoning#reasoning-lens-structure)

### time through spatial

Details

[time](24-Ontology.Reasoning#reasoning-dimension-time) through [spatial](24-Ontology.Reasoning#reasoning-lens-space)

### time through statistical

Details

[time](24-Ontology.Reasoning#reasoning-dimension-time) through [statistical](24-Ontology.Reasoning#reasoning-lens-statistical)

### time through frequency

Details

[time](24-Ontology.Reasoning#reasoning-dimension-time) through [frequency](24-Ontology.Reasoning#reasoning-lens-frequency)

### time through sequential

Details

[time](24-Ontology.Reasoning#reasoning-dimension-time) through [sequential](24-Ontology.Reasoning#reasoning-lens-sequential)

### time through relational

Details

[time](24-Ontology.Reasoning#reasoning-dimension-time) through [relational](24-Ontology.Reasoning#reasoning-lens-relation)

### time through behavioral

Details

[time](24-Ontology.Reasoning#reasoning-dimension-time) through [behavioral](24-Ontology.Reasoning#reasoning-lens-behavior)

### time through functional

Details

[time](24-Ontology.Reasoning#reasoning-dimension-time) through [functional](24-Ontology.Reasoning#reasoning-lens-function)

### time through semantic

Details

[time](24-Ontology.Reasoning#reasoning-dimension-time) through [semantic](24-Ontology.Reasoning#reasoning-lens-meaning)

### time through causal

Details

[time](24-Ontology.Reasoning#reasoning-dimension-time) through [causal](24-Ontology.Reasoning#reasoning-lens-cause)

### time through predictive

Details

[time](24-Ontology.Reasoning#reasoning-dimension-time) through [predictive](24-Ontology.Reasoning#reasoning-lens-prediction)

### time through anomaly

Details

[time](24-Ontology.Reasoning#reasoning-dimension-time) through [anomaly](24-Ontology.Reasoning#reasoning-lens-anomaly)

### time through evolutionary

Details

[time](24-Ontology.Reasoning#reasoning-dimension-time) through [evolutionary](24-Ontology.Reasoning#reasoning-lens-change)

### time through fractal

Details

[time](24-Ontology.Reasoning#reasoning-dimension-time) through [fractal](24-Ontology.Reasoning#reasoning-lens-fractal)

### time through transformational

Details

[time](24-Ontology.Reasoning#reasoning-dimension-time) through [transformational](24-Ontology.Reasoning#reasoning-lens-transformation)

### time through invariant

Details

[time](24-Ontology.Reasoning#reasoning-dimension-time) through [invariant](24-Ontology.Reasoning#reasoning-lens-invariant)

### time through optimization

Details

[time](24-Ontology.Reasoning#reasoning-dimension-time) through [optimization](24-Ontology.Reasoning#reasoning-lens-optimization)

### time through complexity

Details

[time](24-Ontology.Reasoning#reasoning-dimension-time) through [complexity](24-Ontology.Reasoning#reasoning-lens-complexity)

### state through temporal

Details

[state](24-Ontology.Reasoning#reasoning-dimension-state) through [temporal](24-Ontology.Reasoning#reasoning-lens-time)

### state through spatial

Details

[state](24-Ontology.Reasoning#reasoning-dimension-state) through [spatial](24-Ontology.Reasoning#reasoning-lens-space)

### state through statistical

Details

[state](24-Ontology.Reasoning#reasoning-dimension-state) through [statistical](24-Ontology.Reasoning#reasoning-lens-statistical)

### state through frequency

Details

[state](24-Ontology.Reasoning#reasoning-dimension-state) through [frequency](24-Ontology.Reasoning#reasoning-lens-frequency)

### state through relational

Details

[state](24-Ontology.Reasoning#reasoning-dimension-state) through [relational](24-Ontology.Reasoning#reasoning-lens-relation)

### state through behavioral

Details

[state](24-Ontology.Reasoning#reasoning-dimension-state) through [behavioral](24-Ontology.Reasoning#reasoning-lens-behavior)

### state through functional

Details

[state](24-Ontology.Reasoning#reasoning-dimension-state) through [functional](24-Ontology.Reasoning#reasoning-lens-function)

### state through semantic

Details

[state](24-Ontology.Reasoning#reasoning-dimension-state) through [semantic](24-Ontology.Reasoning#reasoning-lens-meaning)

### state through causal

Details

[state](24-Ontology.Reasoning#reasoning-dimension-state) through [causal](24-Ontology.Reasoning#reasoning-lens-cause)

### state through predictive

Details

[state](24-Ontology.Reasoning#reasoning-dimension-state) through [predictive](24-Ontology.Reasoning#reasoning-lens-prediction)

### state through anomaly

Details

[state](24-Ontology.Reasoning#reasoning-dimension-state) through [anomaly](24-Ontology.Reasoning#reasoning-lens-anomaly)

### state through evolutionary

Details

[state](24-Ontology.Reasoning#reasoning-dimension-state) through [evolutionary](24-Ontology.Reasoning#reasoning-lens-change)

### state through fractal

Details

[state](24-Ontology.Reasoning#reasoning-dimension-state) through [fractal](24-Ontology.Reasoning#reasoning-lens-fractal)

### state through transformational

Details

[state](24-Ontology.Reasoning#reasoning-dimension-state) through [transformational](24-Ontology.Reasoning#reasoning-lens-transformation)

### state through invariant

Details

[state](24-Ontology.Reasoning#reasoning-dimension-state) through [invariant](24-Ontology.Reasoning#reasoning-lens-invariant)

### state through optimization

Details

[state](24-Ontology.Reasoning#reasoning-dimension-state) through [optimization](24-Ontology.Reasoning#reasoning-lens-optimization)

### state through complexity

Details

[state](24-Ontology.Reasoning#reasoning-dimension-state) through [complexity](24-Ontology.Reasoning#reasoning-lens-complexity)

### change through structural

Details

[change](24-Ontology.Reasoning#reasoning-dimension-change) through [structural](24-Ontology.Reasoning#reasoning-lens-structure)

### change through temporal

Details

[change](24-Ontology.Reasoning#reasoning-dimension-change) through [temporal](24-Ontology.Reasoning#reasoning-lens-time)

### change through spatial

Details

[change](24-Ontology.Reasoning#reasoning-dimension-change) through [spatial](24-Ontology.Reasoning#reasoning-lens-space)

### change through statistical

Details

[change](24-Ontology.Reasoning#reasoning-dimension-change) through [statistical](24-Ontology.Reasoning#reasoning-lens-statistical)

### change through frequency

Details

[change](24-Ontology.Reasoning#reasoning-dimension-change) through [frequency](24-Ontology.Reasoning#reasoning-lens-frequency)

### change through sequential

Details

[change](24-Ontology.Reasoning#reasoning-dimension-change) through [sequential](24-Ontology.Reasoning#reasoning-lens-sequential)

### change through relational

Details

[change](24-Ontology.Reasoning#reasoning-dimension-change) through [relational](24-Ontology.Reasoning#reasoning-lens-relation)

### change through behavioral

Details

[change](24-Ontology.Reasoning#reasoning-dimension-change) through [behavioral](24-Ontology.Reasoning#reasoning-lens-behavior)

### change through functional

Details

[change](24-Ontology.Reasoning#reasoning-dimension-change) through [functional](24-Ontology.Reasoning#reasoning-lens-function)

### change through semantic

Details

[change](24-Ontology.Reasoning#reasoning-dimension-change) through [semantic](24-Ontology.Reasoning#reasoning-lens-meaning)

### change through causal

Details

[change](24-Ontology.Reasoning#reasoning-dimension-change) through [causal](24-Ontology.Reasoning#reasoning-lens-cause)

### change through predictive

Details

[change](24-Ontology.Reasoning#reasoning-dimension-change) through [predictive](24-Ontology.Reasoning#reasoning-lens-prediction)

### change through anomaly

Details

[change](24-Ontology.Reasoning#reasoning-dimension-change) through [anomaly](24-Ontology.Reasoning#reasoning-lens-anomaly)

### change through evolutionary

Details

[change](24-Ontology.Reasoning#reasoning-dimension-change) through [evolutionary](24-Ontology.Reasoning#reasoning-lens-change)

### change through fractal

Details

[change](24-Ontology.Reasoning#reasoning-dimension-change) through [fractal](24-Ontology.Reasoning#reasoning-lens-fractal)

### change through transformational

Details

[change](24-Ontology.Reasoning#reasoning-dimension-change) through [transformational](24-Ontology.Reasoning#reasoning-lens-transformation)

### change through invariant

Details

[change](24-Ontology.Reasoning#reasoning-dimension-change) through [invariant](24-Ontology.Reasoning#reasoning-lens-invariant)

### change through optimization

Details

[change](24-Ontology.Reasoning#reasoning-dimension-change) through [optimization](24-Ontology.Reasoning#reasoning-lens-optimization)

### change through complexity

Details

[change](24-Ontology.Reasoning#reasoning-dimension-change) through [complexity](24-Ontology.Reasoning#reasoning-lens-complexity)

### behavior through structural

Details

[behavior](24-Ontology.Reasoning#reasoning-dimension-behavior) through [structural](24-Ontology.Reasoning#reasoning-lens-structure)

### behavior through spatial

Details

[behavior](24-Ontology.Reasoning#reasoning-dimension-behavior) through [spatial](24-Ontology.Reasoning#reasoning-lens-space)

### behavior through statistical

Details

[behavior](24-Ontology.Reasoning#reasoning-dimension-behavior) through [statistical](24-Ontology.Reasoning#reasoning-lens-statistical)

### behavior through frequency

Details

[behavior](24-Ontology.Reasoning#reasoning-dimension-behavior) through [frequency](24-Ontology.Reasoning#reasoning-lens-frequency)

### behavior through sequential

Details

[behavior](24-Ontology.Reasoning#reasoning-dimension-behavior) through [sequential](24-Ontology.Reasoning#reasoning-lens-sequential)

### behavior through relational

Details

[behavior](24-Ontology.Reasoning#reasoning-dimension-behavior) through [relational](24-Ontology.Reasoning#reasoning-lens-relation)

### behavior through behavioral

Details

[behavior](24-Ontology.Reasoning#reasoning-dimension-behavior) through [behavioral](24-Ontology.Reasoning#reasoning-lens-behavior)

### behavior through functional

Details

[behavior](24-Ontology.Reasoning#reasoning-dimension-behavior) through [functional](24-Ontology.Reasoning#reasoning-lens-function)

### behavior through semantic

Details

[behavior](24-Ontology.Reasoning#reasoning-dimension-behavior) through [semantic](24-Ontology.Reasoning#reasoning-lens-meaning)

### behavior through causal

Details

[behavior](24-Ontology.Reasoning#reasoning-dimension-behavior) through [causal](24-Ontology.Reasoning#reasoning-lens-cause)

### behavior through predictive

Details

[behavior](24-Ontology.Reasoning#reasoning-dimension-behavior) through [predictive](24-Ontology.Reasoning#reasoning-lens-prediction)

### behavior through anomaly

Details

[behavior](24-Ontology.Reasoning#reasoning-dimension-behavior) through [anomaly](24-Ontology.Reasoning#reasoning-lens-anomaly)

### behavior through evolutionary

Details

[behavior](24-Ontology.Reasoning#reasoning-dimension-behavior) through [evolutionary](24-Ontology.Reasoning#reasoning-lens-change)

### behavior through fractal

Details

[behavior](24-Ontology.Reasoning#reasoning-dimension-behavior) through [fractal](24-Ontology.Reasoning#reasoning-lens-fractal)

### behavior through transformational

Details

[behavior](24-Ontology.Reasoning#reasoning-dimension-behavior) through [transformational](24-Ontology.Reasoning#reasoning-lens-transformation)

### behavior through invariant

Details

[behavior](24-Ontology.Reasoning#reasoning-dimension-behavior) through [invariant](24-Ontology.Reasoning#reasoning-lens-invariant)

### behavior through optimization

Details

[behavior](24-Ontology.Reasoning#reasoning-dimension-behavior) through [optimization](24-Ontology.Reasoning#reasoning-lens-optimization)

### behavior through complexity

Details

[behavior](24-Ontology.Reasoning#reasoning-dimension-behavior) through [complexity](24-Ontology.Reasoning#reasoning-lens-complexity)

### function through structural

Details

[function](24-Ontology.Reasoning#reasoning-dimension-function) through [structural](24-Ontology.Reasoning#reasoning-lens-structure)

### function through temporal

Details

[function](24-Ontology.Reasoning#reasoning-dimension-function) through [temporal](24-Ontology.Reasoning#reasoning-lens-time)

### function through spatial

Details

[function](24-Ontology.Reasoning#reasoning-dimension-function) through [spatial](24-Ontology.Reasoning#reasoning-lens-space)

### function through statistical

Details

[function](24-Ontology.Reasoning#reasoning-dimension-function) through [statistical](24-Ontology.Reasoning#reasoning-lens-statistical)

### function through frequency

Details

[function](24-Ontology.Reasoning#reasoning-dimension-function) through [frequency](24-Ontology.Reasoning#reasoning-lens-frequency)

### function through sequential

Details

[function](24-Ontology.Reasoning#reasoning-dimension-function) through [sequential](24-Ontology.Reasoning#reasoning-lens-sequential)

### function through relational

Details

[function](24-Ontology.Reasoning#reasoning-dimension-function) through [relational](24-Ontology.Reasoning#reasoning-lens-relation)

### function through functional

Details

[function](24-Ontology.Reasoning#reasoning-dimension-function) through [functional](24-Ontology.Reasoning#reasoning-lens-function)

### function through semantic

Details

[function](24-Ontology.Reasoning#reasoning-dimension-function) through [semantic](24-Ontology.Reasoning#reasoning-lens-meaning)

### function through causal

Details

[function](24-Ontology.Reasoning#reasoning-dimension-function) through [causal](24-Ontology.Reasoning#reasoning-lens-cause)

### function through predictive

Details

[function](24-Ontology.Reasoning#reasoning-dimension-function) through [predictive](24-Ontology.Reasoning#reasoning-lens-prediction)

### function through anomaly

Details

[function](24-Ontology.Reasoning#reasoning-dimension-function) through [anomaly](24-Ontology.Reasoning#reasoning-lens-anomaly)

### function through evolutionary

Details

[function](24-Ontology.Reasoning#reasoning-dimension-function) through [evolutionary](24-Ontology.Reasoning#reasoning-lens-change)

### function through fractal

Details

[function](24-Ontology.Reasoning#reasoning-dimension-function) through [fractal](24-Ontology.Reasoning#reasoning-lens-fractal)

### function through transformational

Details

[function](24-Ontology.Reasoning#reasoning-dimension-function) through [transformational](24-Ontology.Reasoning#reasoning-lens-transformation)

### function through invariant

Details

[function](24-Ontology.Reasoning#reasoning-dimension-function) through [invariant](24-Ontology.Reasoning#reasoning-lens-invariant)

### function through optimization

Details

[function](24-Ontology.Reasoning#reasoning-dimension-function) through [optimization](24-Ontology.Reasoning#reasoning-lens-optimization)

### function through complexity

Details

[function](24-Ontology.Reasoning#reasoning-dimension-function) through [complexity](24-Ontology.Reasoning#reasoning-lens-complexity)

### cause through structural

Details

[cause](24-Ontology.Reasoning#reasoning-dimension-cause) through [structural](24-Ontology.Reasoning#reasoning-lens-structure)

### cause through temporal

Details

[cause](24-Ontology.Reasoning#reasoning-dimension-cause) through [temporal](24-Ontology.Reasoning#reasoning-lens-time)

### cause through spatial

Details

[cause](24-Ontology.Reasoning#reasoning-dimension-cause) through [spatial](24-Ontology.Reasoning#reasoning-lens-space)

### cause through statistical

Details

[cause](24-Ontology.Reasoning#reasoning-dimension-cause) through [statistical](24-Ontology.Reasoning#reasoning-lens-statistical)

### cause through frequency

Details

[cause](24-Ontology.Reasoning#reasoning-dimension-cause) through [frequency](24-Ontology.Reasoning#reasoning-lens-frequency)

### cause through sequential

Details

[cause](24-Ontology.Reasoning#reasoning-dimension-cause) through [sequential](24-Ontology.Reasoning#reasoning-lens-sequential)

### cause through relational

Details

[cause](24-Ontology.Reasoning#reasoning-dimension-cause) through [relational](24-Ontology.Reasoning#reasoning-lens-relation)

### cause through behavioral

Details

[cause](24-Ontology.Reasoning#reasoning-dimension-cause) through [behavioral](24-Ontology.Reasoning#reasoning-lens-behavior)

### cause through functional

Details

[cause](24-Ontology.Reasoning#reasoning-dimension-cause) through [functional](24-Ontology.Reasoning#reasoning-lens-function)

### cause through semantic

Details

[cause](24-Ontology.Reasoning#reasoning-dimension-cause) through [semantic](24-Ontology.Reasoning#reasoning-lens-meaning)

### cause through predictive

Details

[cause](24-Ontology.Reasoning#reasoning-dimension-cause) through [predictive](24-Ontology.Reasoning#reasoning-lens-prediction)

### cause through anomaly

Details

[cause](24-Ontology.Reasoning#reasoning-dimension-cause) through [anomaly](24-Ontology.Reasoning#reasoning-lens-anomaly)

### cause through evolutionary

Details

[cause](24-Ontology.Reasoning#reasoning-dimension-cause) through [evolutionary](24-Ontology.Reasoning#reasoning-lens-change)

### cause through fractal

Details

[cause](24-Ontology.Reasoning#reasoning-dimension-cause) through [fractal](24-Ontology.Reasoning#reasoning-lens-fractal)

### cause through transformational

Details

[cause](24-Ontology.Reasoning#reasoning-dimension-cause) through [transformational](24-Ontology.Reasoning#reasoning-lens-transformation)

### cause through invariant

Details

[cause](24-Ontology.Reasoning#reasoning-dimension-cause) through [invariant](24-Ontology.Reasoning#reasoning-lens-invariant)

### cause through optimization

Details

[cause](24-Ontology.Reasoning#reasoning-dimension-cause) through [optimization](24-Ontology.Reasoning#reasoning-lens-optimization)

### cause through complexity

Details

[cause](24-Ontology.Reasoning#reasoning-dimension-cause) through [complexity](24-Ontology.Reasoning#reasoning-lens-complexity)

### meaning through structural

Details

[meaning](24-Ontology.Reasoning#reasoning-dimension-meaning) through [structural](24-Ontology.Reasoning#reasoning-lens-structure)

### meaning through temporal

Details

[meaning](24-Ontology.Reasoning#reasoning-dimension-meaning) through [temporal](24-Ontology.Reasoning#reasoning-lens-time)

### meaning through spatial

Details

[meaning](24-Ontology.Reasoning#reasoning-dimension-meaning) through [spatial](24-Ontology.Reasoning#reasoning-lens-space)

### meaning through statistical

Details

[meaning](24-Ontology.Reasoning#reasoning-dimension-meaning) through [statistical](24-Ontology.Reasoning#reasoning-lens-statistical)

### meaning through sequential

Details

[meaning](24-Ontology.Reasoning#reasoning-dimension-meaning) through [sequential](24-Ontology.Reasoning#reasoning-lens-sequential)

### meaning through relational

Details

[meaning](24-Ontology.Reasoning#reasoning-dimension-meaning) through [relational](24-Ontology.Reasoning#reasoning-lens-relation)

### meaning through behavioral

Details

[meaning](24-Ontology.Reasoning#reasoning-dimension-meaning) through [behavioral](24-Ontology.Reasoning#reasoning-lens-behavior)

### meaning through functional

Details

[meaning](24-Ontology.Reasoning#reasoning-dimension-meaning) through [functional](24-Ontology.Reasoning#reasoning-lens-function)

### meaning through causal

Details

[meaning](24-Ontology.Reasoning#reasoning-dimension-meaning) through [causal](24-Ontology.Reasoning#reasoning-lens-cause)

### meaning through predictive

Details

[meaning](24-Ontology.Reasoning#reasoning-dimension-meaning) through [predictive](24-Ontology.Reasoning#reasoning-lens-prediction)

### meaning through anomaly

Details

[meaning](24-Ontology.Reasoning#reasoning-dimension-meaning) through [anomaly](24-Ontology.Reasoning#reasoning-lens-anomaly)

### meaning through evolutionary

Details

[meaning](24-Ontology.Reasoning#reasoning-dimension-meaning) through [evolutionary](24-Ontology.Reasoning#reasoning-lens-change)

### meaning through fractal

Details

[meaning](24-Ontology.Reasoning#reasoning-dimension-meaning) through [fractal](24-Ontology.Reasoning#reasoning-lens-fractal)

### meaning through transformational

Details

[meaning](24-Ontology.Reasoning#reasoning-dimension-meaning) through [transformational](24-Ontology.Reasoning#reasoning-lens-transformation)

### meaning through invariant

Details

[meaning](24-Ontology.Reasoning#reasoning-dimension-meaning) through [invariant](24-Ontology.Reasoning#reasoning-lens-invariant)

### meaning through optimization

Details

[meaning](24-Ontology.Reasoning#reasoning-dimension-meaning) through [optimization](24-Ontology.Reasoning#reasoning-lens-optimization)

### meaning through complexity

Details

[meaning](24-Ontology.Reasoning#reasoning-dimension-meaning) through [complexity](24-Ontology.Reasoning#reasoning-lens-complexity)

### scale through structural

Details

[scale](24-Ontology.Reasoning#reasoning-dimension-scale) through [structural](24-Ontology.Reasoning#reasoning-lens-structure)

### scale through temporal

Details

[scale](24-Ontology.Reasoning#reasoning-dimension-scale) through [temporal](24-Ontology.Reasoning#reasoning-lens-time)

### scale through spatial

Details

[scale](24-Ontology.Reasoning#reasoning-dimension-scale) through [spatial](24-Ontology.Reasoning#reasoning-lens-space)

### scale through frequency

Details

[scale](24-Ontology.Reasoning#reasoning-dimension-scale) through [frequency](24-Ontology.Reasoning#reasoning-lens-frequency)

### scale through sequential

Details

[scale](24-Ontology.Reasoning#reasoning-dimension-scale) through [sequential](24-Ontology.Reasoning#reasoning-lens-sequential)

### scale through relational

Details

[scale](24-Ontology.Reasoning#reasoning-dimension-scale) through [relational](24-Ontology.Reasoning#reasoning-lens-relation)

### scale through behavioral

Details

[scale](24-Ontology.Reasoning#reasoning-dimension-scale) through [behavioral](24-Ontology.Reasoning#reasoning-lens-behavior)

### scale through functional

Details

[scale](24-Ontology.Reasoning#reasoning-dimension-scale) through [functional](24-Ontology.Reasoning#reasoning-lens-function)

### scale through semantic

Details

[scale](24-Ontology.Reasoning#reasoning-dimension-scale) through [semantic](24-Ontology.Reasoning#reasoning-lens-meaning)

### scale through causal

Details

[scale](24-Ontology.Reasoning#reasoning-dimension-scale) through [causal](24-Ontology.Reasoning#reasoning-lens-cause)

### scale through predictive

Details

[scale](24-Ontology.Reasoning#reasoning-dimension-scale) through [predictive](24-Ontology.Reasoning#reasoning-lens-prediction)

### scale through evolutionary

Details

[scale](24-Ontology.Reasoning#reasoning-dimension-scale) through [evolutionary](24-Ontology.Reasoning#reasoning-lens-change)

### scale through fractal

Details

[scale](24-Ontology.Reasoning#reasoning-dimension-scale) through [fractal](24-Ontology.Reasoning#reasoning-lens-fractal)

### scale through transformational

Details

[scale](24-Ontology.Reasoning#reasoning-dimension-scale) through [transformational](24-Ontology.Reasoning#reasoning-lens-transformation)

### scale through invariant

Details

[scale](24-Ontology.Reasoning#reasoning-dimension-scale) through [invariant](24-Ontology.Reasoning#reasoning-lens-invariant)

### scale through optimization

Details

[scale](24-Ontology.Reasoning#reasoning-dimension-scale) through [optimization](24-Ontology.Reasoning#reasoning-lens-optimization)

### scale through complexity

Details

[scale](24-Ontology.Reasoning#reasoning-dimension-scale) through [complexity](24-Ontology.Reasoning#reasoning-lens-complexity)

### probability through structural

Details

[probability](24-Ontology.Reasoning#reasoning-dimension-probability) through [structural](24-Ontology.Reasoning#reasoning-lens-structure)

### probability through spatial

Details

[probability](24-Ontology.Reasoning#reasoning-dimension-probability) through [spatial](24-Ontology.Reasoning#reasoning-lens-space)

### probability through statistical

Details

[probability](24-Ontology.Reasoning#reasoning-dimension-probability) through [statistical](24-Ontology.Reasoning#reasoning-lens-statistical)

### probability through frequency

Details

[probability](24-Ontology.Reasoning#reasoning-dimension-probability) through [frequency](24-Ontology.Reasoning#reasoning-lens-frequency)

### probability through sequential

Details

[probability](24-Ontology.Reasoning#reasoning-dimension-probability) through [sequential](24-Ontology.Reasoning#reasoning-lens-sequential)

### probability through relational

Details

[probability](24-Ontology.Reasoning#reasoning-dimension-probability) through [relational](24-Ontology.Reasoning#reasoning-lens-relation)

### probability through behavioral

Details

[probability](24-Ontology.Reasoning#reasoning-dimension-probability) through [behavioral](24-Ontology.Reasoning#reasoning-lens-behavior)

### probability through functional

Details

[probability](24-Ontology.Reasoning#reasoning-dimension-probability) through [functional](24-Ontology.Reasoning#reasoning-lens-function)

### probability through semantic

Details

[probability](24-Ontology.Reasoning#reasoning-dimension-probability) through [semantic](24-Ontology.Reasoning#reasoning-lens-meaning)

### probability through causal

Details

[probability](24-Ontology.Reasoning#reasoning-dimension-probability) through [causal](24-Ontology.Reasoning#reasoning-lens-cause)

### probability through predictive

Details

[probability](24-Ontology.Reasoning#reasoning-dimension-probability) through [predictive](24-Ontology.Reasoning#reasoning-lens-prediction)

### probability through evolutionary

Details

[probability](24-Ontology.Reasoning#reasoning-dimension-probability) through [evolutionary](24-Ontology.Reasoning#reasoning-lens-change)

### probability through fractal

Details

[probability](24-Ontology.Reasoning#reasoning-dimension-probability) through [fractal](24-Ontology.Reasoning#reasoning-lens-fractal)

### probability through transformational

Details

[probability](24-Ontology.Reasoning#reasoning-dimension-probability) through [transformational](24-Ontology.Reasoning#reasoning-lens-transformation)

### probability through invariant

Details

[probability](24-Ontology.Reasoning#reasoning-dimension-probability) through [invariant](24-Ontology.Reasoning#reasoning-lens-invariant)

### probability through optimization

Details

[probability](24-Ontology.Reasoning#reasoning-dimension-probability) through [optimization](24-Ontology.Reasoning#reasoning-lens-optimization)

### probability through complexity

Details

[probability](24-Ontology.Reasoning#reasoning-dimension-probability) through [complexity](24-Ontology.Reasoning#reasoning-lens-complexity)

### novelty through structural

Details

[novelty](24-Ontology.Reasoning#reasoning-dimension-novelty) through [structural](24-Ontology.Reasoning#reasoning-lens-structure)

### novelty through temporal

Details

[novelty](24-Ontology.Reasoning#reasoning-dimension-novelty) through [temporal](24-Ontology.Reasoning#reasoning-lens-time)

### novelty through spatial

Details

[novelty](24-Ontology.Reasoning#reasoning-dimension-novelty) through [spatial](24-Ontology.Reasoning#reasoning-lens-space)

### novelty through statistical

Details

[novelty](24-Ontology.Reasoning#reasoning-dimension-novelty) through [statistical](24-Ontology.Reasoning#reasoning-lens-statistical)

### novelty through frequency

Details

[novelty](24-Ontology.Reasoning#reasoning-dimension-novelty) through [frequency](24-Ontology.Reasoning#reasoning-lens-frequency)

### novelty through sequential

Details

[novelty](24-Ontology.Reasoning#reasoning-dimension-novelty) through [sequential](24-Ontology.Reasoning#reasoning-lens-sequential)

### novelty through relational

Details

[novelty](24-Ontology.Reasoning#reasoning-dimension-novelty) through [relational](24-Ontology.Reasoning#reasoning-lens-relation)

### novelty through behavioral

Details

[novelty](24-Ontology.Reasoning#reasoning-dimension-novelty) through [behavioral](24-Ontology.Reasoning#reasoning-lens-behavior)

### novelty through functional

Details

[novelty](24-Ontology.Reasoning#reasoning-dimension-novelty) through [functional](24-Ontology.Reasoning#reasoning-lens-function)

### novelty through semantic

Details

[novelty](24-Ontology.Reasoning#reasoning-dimension-novelty) through [semantic](24-Ontology.Reasoning#reasoning-lens-meaning)

### novelty through causal

Details

[novelty](24-Ontology.Reasoning#reasoning-dimension-novelty) through [causal](24-Ontology.Reasoning#reasoning-lens-cause)

### novelty through predictive

Details

[novelty](24-Ontology.Reasoning#reasoning-dimension-novelty) through [predictive](24-Ontology.Reasoning#reasoning-lens-prediction)

### novelty through evolutionary

Details

[novelty](24-Ontology.Reasoning#reasoning-dimension-novelty) through [evolutionary](24-Ontology.Reasoning#reasoning-lens-change)

### novelty through fractal

Details

[novelty](24-Ontology.Reasoning#reasoning-dimension-novelty) through [fractal](24-Ontology.Reasoning#reasoning-lens-fractal)

### novelty through transformational

Details

[novelty](24-Ontology.Reasoning#reasoning-dimension-novelty) through [transformational](24-Ontology.Reasoning#reasoning-lens-transformation)

### novelty through invariant

Details

[novelty](24-Ontology.Reasoning#reasoning-dimension-novelty) through [invariant](24-Ontology.Reasoning#reasoning-lens-invariant)

### novelty through optimization

Details

[novelty](24-Ontology.Reasoning#reasoning-dimension-novelty) through [optimization](24-Ontology.Reasoning#reasoning-lens-optimization)

### novelty through complexity

Details

[novelty](24-Ontology.Reasoning#reasoning-dimension-novelty) through [complexity](24-Ontology.Reasoning#reasoning-lens-complexity)

## The maps

The reasoning collection carries these maps beside its records, namely the foundation sequence with the math types on each of its layers, the invariant groups, and the operations a pattern admits.

### Foundation sequence

Details

logic-set-theory-axioms → structure → change → relationships → possibility → application

### structure

Details

[algebra](24-Ontology.Reasoning#reasoning-math-type-algebra), geometry

### change

Details

[analysis](24-Ontology.Reasoning#reasoning-math-type-analysis), dynamics

### relationships

Details

category-theory, [information-theory](24-Ontology.Reasoning#reasoning-math-type-information-theory)

### possibility

Details

[probability](24-Ontology.Reasoning#reasoning-math-type-probability), [computation](24-Ontology.Reasoning#reasoning-math-type-computation), complexity

### generative

Details

objects, relations, transformations, constraints, [emergence](24-Ontology.Reasoning#reasoning-substrate-node-emergence)

### systemic

Details

entity, [relation](24-Ontology.Reasoning#reasoning-substrate-node-relation), state, [transformation](24-Ontology.Reasoning#reasoning-substrate-node-transformation), [constraint](24-Ontology.Reasoning#reasoning-substrate-node-constraint), [information](24-Ontology.Reasoning#reasoning-substrate-node-information), feedback, [emergence](24-Ontology.Reasoning#reasoning-substrate-node-emergence)

### Members

Details

detection, classification, explanation, prediction, generation

## The groundings

Every grounding edge the reasoning collection declares is listed with the record it leaves from and the record or grammar it lands on, or with the label it carries where it names a rule rather than a record.

### ver-evidence

Details

[ver-evidence](24-Ontology.Reasoning#reasoning-node-ver-evidence) → Carries: an unverified claim carries no weight

### constrain

Details

[constrain](24-Ontology.Reasoning#stage-constrain) → Lands on: [Governed Autonomous Plan Loop](23-Ontology.Algorithms#algorithms-governed-autonomous-plan-loop)

### derivation-loop

Details

[derivation-loop](24-Ontology.Reasoning#reasoning-loop-derivation-loop) → Lands on: [Checklist Creation Kernel](23-Ontology.Algorithms#algorithms-checklist-creation-kernel)

### derivation-loop

Details

[derivation-loop](24-Ontology.Reasoning#reasoning-loop-derivation-loop) → Lands on: [checklist](25-Ontology.Grammar#pag-template-checklist)

---

[Algorithms](23-Ontology.Algorithms) · [Grammar](25-Ontology.Grammar)

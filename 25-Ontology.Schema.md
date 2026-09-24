# Schema — Ontology — Bane's Lab

> Every record is classified by this closed kind taxonomy, listed in decision order with each kind's discriminator, what it is distinguished from, the definition…

Canonical: https://banes-lab.com/ontology/schema

# The Ontology

The ontology is a queryable canon of software architecture. It holds every principle with its relations and its repair, every term with its definition, every algorithm with its contract, the reasoning that derives them, the layers they live in and how every tension between them is resolved, and every reference from one record to another is a link.

# Schema

485 of 485 shown

## Sections

- [The kind taxonomy](#the-kind-taxonomy)
- [The relation ranges](#the-relation-ranges)
- [The forces](#the-forces)
- [The layer topology](#the-layer-topology)
- [The membership](#the-membership)
- [The resolutions](#the-resolutions)

## The kind taxonomy

Every record is classified by this closed kind taxonomy, listed in decision order with each kind's discriminator, what it is distinguished from, the definition openings that signal it, and how many principles and terms carry it. The reasoning behind the taxonomy is described in [every record has a kind](16-Architecture.Principles#every-record-has-a-kind) on the architecture page.

The canon resolves, because every edge names a record that exists and every kind is in range.

### anti-pattern

- Principles of this kind: 78
- Terms of this kind: 314

Details

Discriminator
an undesirable, recurring solution or condition that a well-designed system avoids

Distinguished from
vs quality-attribute — it is a thing to eliminate, not a good property; it is referenced only via conflicts_with

Definition openings
a defect where, a defect in which, a failure that, an undesirable

### metric

- Principles of this kind: 5
- Terms of this kind: 11

Details

Discriminator
a quantitative measure or rate tracked as a number

Distinguished from
vs quality-attribute — the measurement itself (Cost, Latency), not the property being measured (Performance)

Definition openings
a measure of, the rate at which, the resource or financial

### quality-attribute

- Principles of this kind: 29
- Terms of this kind: 317

Details

Discriminator
a desirable property a system exhibits to a degree ('the degree to which…')

Distinguished from
vs capability — a property the system has more or less of, not a discrete thing it can do

Definition openings
the degree to which, the ease with which, the extent to which, the proportion of time

### principle

- Principles of this kind: 71
- Terms of this kind: 6

Details

Discriminator
a normative design rule prescribing how to build ('you should…')

Distinguished from
vs constraint — a prescriptive ideal/value, not a hard boundary that must hold

Definition openings
none

### constraint

- Principles of this kind: 25
- Terms of this kind: 181

Details

Discriminator
a rule or precondition that must hold for correctness or acceptance ('requires that…')

Distinguished from
vs principle — a binding boundary/requirement, not a prescriptive ideal

Definition openings
predefined conditions, a rule or precondition, a clear assignment of responsibility

### capability

- Principles of this kind: 6
- Terms of this kind: 331

Details

Discriminator
a discrete ability the system gains ('the ability to…')

Distinguished from
vs mechanism — what can be done, not the concrete facility that provides it

Definition openings
the ability to, the ability of, the capacity to

### activity

- Principles of this kind: 25
- Terms of this kind: 34

Details

Discriminator
an action or process that is performed ('the activity of …-ing')

Distinguished from
vs technique — the doing itself, not the reusable method for doing it

Definition openings
the activity of, the act of, the practice of

### pattern

- Principles of this kind: 69
- Terms of this kind: 8

Details

Discriminator
a named, reusable structural solution to a recurring design problem

Distinguished from
vs mechanism — a design-level arrangement of parts, not a concrete runtime facility

Definition openings
an architecture that, an architecture isolating, a design pattern

### mechanism

- Principles of this kind: 71
- Terms of this kind: 39

Details

Discriminator
a concrete facility or means that implements behavior at runtime ('a facility that…')

Distinguished from
vs technique — a runtime thing that operates, not a method a person or tool applies

Definition openings
a facility that, a mechanism that

### technique

- Principles of this kind: 15
- Terms of this kind: 17

Details

Discriminator
a repeatable method or skill applied to achieve a result ('a technique for…')

Distinguished from
vs approach — a specific method, not a broad guiding strategy

Definition openings
a technique for, a method for

### approach

- Principles of this kind: 9
- Terms of this kind: 13

Details

Discriminator
a broad strategy or paradigm for tackling a class of problems

Distinguished from
vs style — a problem-solving strategy, not a convention of expression

Definition openings
an approach in which, a strategy for, a paradigm

### model

- Principles of this kind: 18
- Terms of this kind: 17

Details

Discriminator
a conceptual representation or abstraction of a domain, data, or behavior ('a model of…')

Distinguished from
vs artifact — the conceptual representation, not a concrete produced instance of it

Definition openings
a conceptual representation, an abstraction of

### artifact

- Principles of this kind: 9
- Terms of this kind: 67

Details

Discriminator
a concrete produced or consumed thing — a document, schema, or data

Distinguished from
vs mechanism — a static thing produced or read, not active behavior

Definition openings
a formal definition of, a precise, authoritative description, descriptive data about

### style

- Principles of this kind: 16
- Terms of this kind: 2

Details

Discriminator
a convention of expression or organization ('a … style')

Distinguished from
vs approach — how something is written or arranged, not the strategy for solving

Definition openings
a convention of

## The relation ranges

The relation ranges say which kinds each edge relation may point at. The polarity law says that one relation, conflicts with, points only at anti-patterns, and the slots the ranges constrain are derived in [principles are typed](16-Architecture.Principles#principles-are-typed) on the architecture page.

Relations diagram

Which kinds each relation may point at.

```mermaid
flowchart LR
n_relation_conflicts_with["conflicts_with"]
n_relation_enables["enables"]
n_relation_reinforces["reinforces"]
n_relation_requires["requires"]
n_relation_tensions_with["tensions_with"]
n_anti_pattern["anti-pattern"]
n_metric["metric"]
n_quality_attribute["quality-attribute"]
n_principle["principle"]
n_constraint["constraint"]
n_capability["capability"]
n_activity["activity"]
n_pattern["pattern"]
n_mechanism["mechanism"]
n_technique["technique"]
n_approach["approach"]
n_model["model"]
n_artifact["artifact"]
n_style["style"]
n_relation_conflicts_with --> n_anti_pattern
n_relation_enables --> n_metric
n_relation_enables --> n_quality_attribute
n_relation_enables --> n_principle
n_relation_enables --> n_constraint
n_relation_enables --> n_capability
n_relation_enables --> n_activity
n_relation_enables --> n_pattern
n_relation_enables --> n_mechanism
n_relation_enables --> n_technique
n_relation_enables --> n_approach
n_relation_enables --> n_model
n_relation_enables --> n_artifact
n_relation_enables --> n_style
n_relation_reinforces --> n_metric
n_relation_reinforces --> n_quality_attribute
n_relation_reinforces --> n_principle
n_relation_reinforces --> n_constraint
n_relation_reinforces --> n_capability
n_relation_reinforces --> n_activity
n_relation_reinforces --> n_pattern
n_relation_reinforces --> n_mechanism
n_relation_reinforces --> n_technique
n_relation_reinforces --> n_approach
n_relation_reinforces --> n_model
n_relation_reinforces --> n_artifact
n_relation_reinforces --> n_style
n_relation_requires --> n_metric
n_relation_requires --> n_quality_attribute
n_relation_requires --> n_principle
n_relation_requires --> n_constraint
n_relation_requires --> n_capability
n_relation_requires --> n_activity
n_relation_requires --> n_pattern
n_relation_requires --> n_mechanism
n_relation_requires --> n_technique
n_relation_requires --> n_approach
n_relation_requires --> n_model
n_relation_requires --> n_artifact
n_relation_requires --> n_style
n_relation_tensions_with --> n_metric
n_relation_tensions_with --> n_quality_attribute
n_relation_tensions_with --> n_principle
n_relation_tensions_with --> n_constraint
n_relation_tensions_with --> n_capability
n_relation_tensions_with --> n_activity
n_relation_tensions_with --> n_pattern
n_relation_tensions_with --> n_mechanism
n_relation_tensions_with --> n_technique
n_relation_tensions_with --> n_approach
n_relation_tensions_with --> n_model
n_relation_tensions_with --> n_artifact
n_relation_tensions_with --> n_style
```

### conflicts_with

Details

Kinds in range
[anti-pattern](25-Ontology.Schema#kind-anti-pattern)

### enables

Details

Kinds in range
[metric](25-Ontology.Schema#kind-metric), [quality-attribute](25-Ontology.Schema#kind-quality-attribute), [principle](25-Ontology.Schema#kind-principle), [constraint](25-Ontology.Schema#kind-constraint), [capability](25-Ontology.Schema#kind-capability), [activity](25-Ontology.Schema#kind-activity), [pattern](25-Ontology.Schema#kind-pattern), [mechanism](25-Ontology.Schema#kind-mechanism), [technique](25-Ontology.Schema#kind-technique), [approach](25-Ontology.Schema#kind-approach), [model](25-Ontology.Schema#kind-model), [artifact](25-Ontology.Schema#kind-artifact), [style](25-Ontology.Schema#kind-style)

### reinforces

Details

Kinds in range
[metric](25-Ontology.Schema#kind-metric), [quality-attribute](25-Ontology.Schema#kind-quality-attribute), [principle](25-Ontology.Schema#kind-principle), [constraint](25-Ontology.Schema#kind-constraint), [capability](25-Ontology.Schema#kind-capability), [activity](25-Ontology.Schema#kind-activity), [pattern](25-Ontology.Schema#kind-pattern), [mechanism](25-Ontology.Schema#kind-mechanism), [technique](25-Ontology.Schema#kind-technique), [approach](25-Ontology.Schema#kind-approach), [model](25-Ontology.Schema#kind-model), [artifact](25-Ontology.Schema#kind-artifact), [style](25-Ontology.Schema#kind-style)

### requires

Details

Kinds in range
[metric](25-Ontology.Schema#kind-metric), [quality-attribute](25-Ontology.Schema#kind-quality-attribute), [principle](25-Ontology.Schema#kind-principle), [constraint](25-Ontology.Schema#kind-constraint), [capability](25-Ontology.Schema#kind-capability), [activity](25-Ontology.Schema#kind-activity), [pattern](25-Ontology.Schema#kind-pattern), [mechanism](25-Ontology.Schema#kind-mechanism), [technique](25-Ontology.Schema#kind-technique), [approach](25-Ontology.Schema#kind-approach), [model](25-Ontology.Schema#kind-model), [artifact](25-Ontology.Schema#kind-artifact), [style](25-Ontology.Schema#kind-style)

### tensions_with

Details

Kinds in range
[metric](25-Ontology.Schema#kind-metric), [quality-attribute](25-Ontology.Schema#kind-quality-attribute), [principle](25-Ontology.Schema#kind-principle), [constraint](25-Ontology.Schema#kind-constraint), [capability](25-Ontology.Schema#kind-capability), [activity](25-Ontology.Schema#kind-activity), [pattern](25-Ontology.Schema#kind-pattern), [mechanism](25-Ontology.Schema#kind-mechanism), [technique](25-Ontology.Schema#kind-technique), [approach](25-Ontology.Schema#kind-approach), [model](25-Ontology.Schema#kind-model), [artifact](25-Ontology.Schema#kind-artifact), [style](25-Ontology.Schema#kind-style)

## The forces

The algorithms and principles are joined by these canonical forces. Each force names the contracts that answer to it and the principles whose scope it is.

### architecture evolution

Details

Contracts
[Admissibility Constraint Gate](23-Ontology.Algorithms#algo-admissibility-constraint-stage), [Analysis Workspace](23-Ontology.Algorithms#algo-analysis-workspace), [Anti-Pattern Elimination Verification](23-Ontology.Algorithms#algo-anti-pattern-elimination-verification), [Anti-Pattern Relationship Record](23-Ontology.Algorithms#algo-anti-pattern-relationship-record), [Anti-Reintroduction Gate](23-Ontology.Algorithms#algo-anti-reintroduction-gate), [Architectural Contract Algebra](23-Ontology.Algorithms#algo-architectural-contract-algebra), [Architectural Force Classification](23-Ontology.Algorithms#algo-architectural-force-classification), [Architectural Recommendation](23-Ontology.Algorithms#algo-architectural-recommendation), [Architectural Relationship Algebra](23-Ontology.Algorithms#algo-architectural-relationship-algebra), [Architecture Assessment](23-Ontology.Algorithms#algo-architecture-assessment), [Architecture Decision Support](23-Ontology.Algorithms#algo-architecture-decision-support), [Architecture Evolution Governance](23-Ontology.Algorithms#algo-architecture-evolution-governance), [Architecture Fitness Function Generation](23-Ontology.Algorithms#algo-architecture-fitness-function-generation), [Architecture Knowledge Graph](23-Ontology.Algorithms#algo-architecture-knowledge-graph), [Backup-Verified Migration](23-Ontology.Algorithms#algo-backup-verified-migration), [<Centralization Concern>](23-Ontology.Algorithms#algo-centralization-concern), [Centralization Kernel](23-Ontology.Algorithms#algo-centralization-kernel), [Centralized Reference Resolver](23-Ontology.Algorithms#algo-centralized-reference-resolver), [Checklist Creation Kernel](23-Ontology.Algorithms#algo-checklist-creation-kernel), [<Checklist Governance Concern>](23-Ontology.Algorithms#algo-checklist-governance-concern), [Checklist Integration](23-Ontology.Algorithms#algo-checklist-integration), [Checklist Output Rendering](23-Ontology.Algorithms#algo-checklist-output-rendering), [Codebase Pattern Enforcement](23-Ontology.Algorithms#algo-codebase-pattern-enforcement), [Compilation Stage](23-Ontology.Algorithms#algo-compilation-stage), [Concept Cluster Extraction](23-Ontology.Algorithms#algo-concept-cluster-extraction), [Container Reshape](23-Ontology.Algorithms#algo-container-reshape), [Contract Compatibility](23-Ontology.Algorithms#algo-contract-compatibility), [Coverage Ledger](23-Ontology.Algorithms#algo-coverage-ledger), [Cross-Cutting Surface Coverage](23-Ontology.Algorithms#algo-cross-cutting-surface-coverage), [Cross-Stage Invariants](23-Ontology.Algorithms#algo-cross-stage-invariants), [CSS Type-Cascade Kernel](23-Ontology.Algorithms#algo-css-type-cascade-concern), [Dependency Closure](23-Ontology.Algorithms#algo-dependency-closure), [Detection Registry](23-Ontology.Algorithms#algo-detection-registry), [Distillation Metrics](23-Ontology.Algorithms#algo-distillation-metrics), [DSL Compliance Loading](23-Ontology.Algorithms#algo-dsl-compliance-loading), [Enforcement Gate](23-Ontology.Algorithms#algo-enforcement-gate), [Entry Point Migration](23-Ontology.Algorithms#algo-entry-point-migration), [Four-Dimensional Phase Graph](23-Ontology.Algorithms#algo-four-dimensional-phase-graph), [Fractal Scale Duplication](23-Ontology.Algorithms#algo-fractal-scale-duplication), [Governance Evolution](23-Ontology.Algorithms#algo-governance-evolution), [Hierarchical Numbering](23-Ontology.Algorithms#algo-hierarchical-numbering), [Knowledge Capture](23-Ontology.Algorithms#algo-knowledge-capture), [Layer Fitness Enforcement](23-Ontology.Algorithms#algo-layer-fitness-enforcement), [Legacy Elimination](23-Ontology.Algorithms#algo-legacy-elimination), [Master Architecture Governance Kernel](23-Ontology.Algorithms#algo-master-architecture-governance-kernel), [Migration Action Mapping](23-Ontology.Algorithms#algo-migration-action-mapping), [Migration Ordering](23-Ontology.Algorithms#algo-migration-ordering), [Naming Convention Remediation](23-Ontology.Algorithms#algo-naming-convention-remediation), [Completion Truthfulness](23-Ontology.Algorithms#algo-pattern-distillation-completion-truthfulness), [Phase Decomposition](23-Ontology.Algorithms#algo-phase-decomposition), [Planning Stage](23-Ontology.Algorithms#algo-planning-stage), [Principle Activation](23-Ontology.Algorithms#algo-principle-activation), [Reinforcement Propagation](23-Ontology.Algorithms#algo-reinforcement-propagation), [Rendering Stage](23-Ontology.Algorithms#algo-rendering-stage), [Reshape Risk Priority](23-Ontology.Algorithms#algo-reshape-risk-priority), [Ripple Chain Analysis](23-Ontology.Algorithms#algo-ripple-chain-analysis), [Rollback-Centered Execution](23-Ontology.Algorithms#algo-rollback-centered-execution), [Semantic Debt Policy](23-Ontology.Algorithms#algo-semantic-debt-policy), [Severity Assignment](23-Ontology.Algorithms#algo-severity-assignment), [Taxonomy Jurisdiction](23-Ontology.Algorithms#algo-taxonomy-jurisdiction), [Taxonomy Kernel](23-Ontology.Algorithms#algo-taxonomy-kernel), [Taxonomy Ledger](23-Ontology.Algorithms#algo-taxonomy-ledger), [Teleological Intent Gate](23-Ontology.Algorithms#algo-teleological-intent-gate), [Template Assembly](23-Ontology.Algorithms#algo-template-assembly), [Test Coverage Kernel](23-Ontology.Algorithms#algo-test-coverage-kernel), [Type-Migration Centralization](23-Ontology.Algorithms#algo-type-migration-centralization), [Universal Architectural Concern Template](23-Ontology.Algorithms#algo-universal-architectural-concern-template), [Validation Suite Battery](23-Ontology.Algorithms#algo-validation-suite-battery), [Verification Fitness](23-Ontology.Algorithms#algo-verification-fitness), [Version Provenance](23-Ontology.Algorithms#algo-version-provenance), [Workflow Creation Kernel](23-Ontology.Algorithms#algo-workflow-creation-kernel), [<Workflow Orchestration Concern>](23-Ontology.Algorithms#algo-workflow-orchestration-concern), [Workflow Validation Gate](23-Ontology.Algorithms#algo-workflow-validation-gate)

Principles
[Unowned Risk](21-Ontology.Principles#arch-unowned-risk), [Unversioned Breaking Change](21-Ontology.Principles#arch-unversioned-breaking-change), [Stringly Typed Programming](21-Ontology.Principles#arch-stringly-typed-programming), [Boolean Trap](21-Ontology.Principles#arch-boolean-trap), [Golden Hammer](21-Ontology.Principles#arch-golden-hammer), [Lava Flow](21-Ontology.Principles#arch-lava-flow), [Zombie Code](21-Ontology.Principles#arch-zombie-code), [Cyclic Deployment Dependency](21-Ontology.Principles#arch-cyclic-deployment-dependency), [N Plus One Query](21-Ontology.Principles#arch-n-plus-one-query), [Personal Data Oversharing](21-Ontology.Principles#arch-personal-data-oversharing), [Irreversible Migration](21-Ontology.Principles#arch-irreversible-migration)

### causality ordering

Details

Contracts
[Architectural Contract Kernel](23-Ontology.Algorithms#algo-architectural-contract-kernel), [Automation Priority Ordering](23-Ontology.Algorithms#algo-automation-priority-ordering), [Boundary Reconciliation](23-Ontology.Algorithms#algo-boundary-reconciliation), [Causal Wiring Duplication](23-Ontology.Algorithms#algo-causal-wiring-duplication), [Causality and Ordering](23-Ontology.Algorithms#algo-causality-and-ordering), [Causality Ordering](23-Ontology.Algorithms#algo-causality-ordering), [Dependency Linearization](23-Ontology.Algorithms#algo-dependency-linearization), [Event and Messaging Consistency](23-Ontology.Algorithms#algo-event-and-messaging-consistency), [Event Messaging](23-Ontology.Algorithms#algo-event-messaging), [Living Plan State](23-Ontology.Algorithms#algo-living-plan-state), [Migration Ordering](23-Ontology.Algorithms#algo-migration-ordering), [Observability and Auditability](23-Ontology.Algorithms#algo-observability-and-auditability), [PAG Structure Declaration](23-Ontology.Algorithms#algo-pag-coordination-construct), [Sequential Chain Duplication](23-Ontology.Algorithms#algo-sequential-chain-duplication), [Stage Ordering](23-Ontology.Algorithms#algo-stage-ordering), [Streaming Dataflow](23-Ontology.Algorithms#algo-streaming-dataflow), [Versioned Turn Provenance](23-Ontology.Algorithms#algo-versioned-turn-provenance)

Principles
[Implicit Contract](21-Ontology.Principles#arch-implicit-contract), [Temporal Coupling](21-Ontology.Principles#arch-temporal-coupling)

### contract compatibility

Details

Contracts
[Abstraction Boundary Principle](23-Ontology.Algorithms#algo-abstraction-boundary-principle), [Adapter Rendering](23-Ontology.Algorithms#algo-adapter-rendering), [Agent Creator Kernel](23-Ontology.Algorithms#algo-agent-creator-kernel), [<Agent Generation Concern>](23-Ontology.Algorithms#algo-agent-generation-concern), [Anti-Pattern Classification](23-Ontology.Algorithms#algo-anti-pattern-classification), [Anti-Pattern Inversion](23-Ontology.Algorithms#algo-anti-pattern-inversion), [Anti-Reintroduction Gate](23-Ontology.Algorithms#algo-anti-reintroduction-gate), [Architectural Contract Algebra](23-Ontology.Algorithms#algo-architectural-contract-algebra), [Architectural Contract Kernel](23-Ontology.Algorithms#algo-architectural-contract-kernel), [Architectural Relationship Algebra](23-Ontology.Algorithms#algo-architectural-relationship-algebra), [Architectural Relationship Record](23-Ontology.Algorithms#algo-architectural-relationship-record), [Architectural Style Boundary](23-Ontology.Algorithms#algo-architectural-style-boundary), [<Architecture Anti-Pattern>](23-Ontology.Algorithms#algo-architecture-anti-pattern), [Architecture Selection Meta-Algorithm](23-Ontology.Algorithms#algo-architecture-selection-meta-algorithm), [Architecture Smell Record](23-Ontology.Algorithms#algo-architecture-smell-record), [Streaming Dataflow](23-Ontology.Algorithms#algo-architecture-streaming-dataflow), [Architecture Validation Before Persistence](23-Ontology.Algorithms#algo-architecture-validation-before-persistence), [<Automation Concern>](23-Ontology.Algorithms#algo-automation-concern), [Automation Kernel](23-Ontology.Algorithms#algo-automation-kernel), [Automation Operation Mode](23-Ontology.Algorithms#algo-automation-operation-mode), [Base-Class Candidate Selection](23-Ontology.Algorithms#algo-base-class-candidate-selection), [Behavioral Dispatch](23-Ontology.Algorithms#algo-behavioral-dispatch), [Behavioral Self-Test](23-Ontology.Algorithms#algo-behavioral-self-test), [Composed Turn Contract](23-Ontology.Algorithms#algo-composed-turn-contract), [Concrete-vs-Abstract Responsibility Split](23-Ontology.Algorithms#algo-concrete-vs-abstract-responsibility-split), [Console Usage Remediation](23-Ontology.Algorithms#algo-console-usage-remediation), [Construction Boundary](23-Ontology.Algorithms#algo-construction-boundary), [Consumer Config SSOT](23-Ontology.Algorithms#algo-consumer-config-ssot), [<Context Verification Concern>](23-Ontology.Algorithms#algo-context-verification-concern), [Contract-Based Verification Kernel](23-Ontology.Algorithms#algo-contract-based-verification-kernel), [Contract Compatibility](23-Ontology.Algorithms#algo-contract-compatibility), [Correctness Verification](23-Ontology.Algorithms#algo-correctness-verification), [Coupling Control](23-Ontology.Algorithms#algo-coupling-control), [CSS Type-Cascade Kernel](23-Ontology.Algorithms#algo-css-type-cascade-concern), [Custom Type Registration](23-Ontology.Algorithms#algo-custom-type-registration), [Declarative Metaprogramming](23-Ontology.Algorithms#algo-declarative-metaprogramming), [Document Truth Alignment](23-Ontology.Algorithms#algo-document-truth-alignment), [Domain Knowledge Base](23-Ontology.Algorithms#algo-domain-knowledge-base), [DSL Compliance Loading](23-Ontology.Algorithms#algo-dsl-compliance-loading), [Dynamic Extension Architecture](23-Ontology.Algorithms#algo-dynamic-extension-architecture), [Enforcement Gate](23-Ontology.Algorithms#algo-enforcement-gate), [Error Boundary](23-Ontology.Algorithms#algo-error-boundary), [Event and Messaging Consistency](23-Ontology.Algorithms#algo-event-and-messaging-consistency), [Extension Interface Discovery](23-Ontology.Algorithms#algo-extension-interface-discovery), [Extension Point](23-Ontology.Algorithms#algo-extension-point), [File-Scoped Fix](23-Ontology.Algorithms#algo-file-scoped-fix), [Four-Dimensional Agent Graph](23-Ontology.Algorithms#algo-four-dimensional-agent-graph), [Four-Dimensional Phase Graph](23-Ontology.Algorithms#algo-four-dimensional-phase-graph), [Interface Contract](23-Ontology.Algorithms#algo-interface-contract), [Layer Fitness Enforcement](23-Ontology.Algorithms#algo-layer-fitness-enforcement), [Manifest-Driven Documentation](23-Ontology.Algorithms#algo-manifest-driven-documentation), [Metaprogramming Safety](23-Ontology.Algorithms#algo-metaprogramming-safety), [Mode Contract Validation](23-Ontology.Algorithms#algo-mode-contract-validation), [<Mode-Driven Response Schema>](23-Ontology.Algorithms#algo-mode-driven-response-schema), [Model Architecture Governance](23-Ontology.Algorithms#algo-model-lifecycle-governance), [Name Projection](23-Ontology.Algorithms#algo-name-projection), [Operation Mode Gating](23-Ontology.Algorithms#algo-operation-mode-gating), [PAG Authoring Kernel](23-Ontology.Algorithms#algo-pag-authoring-kernel), [PAG Document Declaration](23-Ontology.Algorithms#algo-pag-document-declaration), [PAG Node Decomposition](23-Ontology.Algorithms#algo-pag-node-decomposition), [PAG Semantic Operation](23-Ontology.Algorithms#algo-pag-tool-invocation), [<Pattern Distillation Concern>](23-Ontology.Algorithms#algo-pattern-distillation-concern), [Pattern Selection](23-Ontology.Algorithms#algo-pattern-selection), [Phase-Separated Execution](23-Ontology.Algorithms#algo-phase-separated-execution), [Placement Isolation](23-Ontology.Algorithms#algo-placement-isolation), [Portable Contract Composition](23-Ontology.Algorithms#algo-portable-contract-composition), [Principle Activation](23-Ontology.Algorithms#algo-principle-activation), [Refactor Selection](23-Ontology.Algorithms#algo-refactor-selection), [Responsibility Boundary](23-Ontology.Algorithms#algo-responsibility-boundary), [Risk Complexity Reversibility](23-Ontology.Algorithms#algo-risk-complexity-reversibility), [Runtime-Agnostic Adapter Boundary](23-Ontology.Algorithms#algo-runtime-agnostic-adapter-boundary), [Runtime Discovery](23-Ontology.Algorithms#algo-runtime-discovery), [Runtime Extensibility](23-Ontology.Algorithms#algo-runtime-extensibility), [Safe Arithmetic Contract](23-Ontology.Algorithms#algo-safe-arithmetic-contract), [Scope Extraction](23-Ontology.Algorithms#algo-scope-extraction), [Security Policy](23-Ontology.Algorithms#algo-security-policy), [Self-Description and Discovery](23-Ontology.Algorithms#algo-self-description-and-discovery), [Self-Description Manifest](23-Ontology.Algorithms#algo-self-description-manifest), [Semantic Operation Boundary](23-Ontology.Algorithms#algo-semantic-operation-boundary), [State and Transaction Safety](23-Ontology.Algorithms#algo-state-and-transaction-safety), [Streaming Dataflow](23-Ontology.Algorithms#algo-streaming-dataflow), [Structural Mediation](23-Ontology.Algorithms#algo-structural-mediation), [Substitutability](23-Ontology.Algorithms#algo-substitutability), [Technique and Invariant Selection](23-Ontology.Algorithms#algo-technique-invariant-selection), [Template Assembly](23-Ontology.Algorithms#algo-template-assembly), [Template Method Lifecycle](23-Ontology.Algorithms#algo-template-method-lifecycle), [Type-Keyed Appearance](23-Ontology.Algorithms#algo-type-keyed-appearance), [Universal Architectural Concern Template](23-Ontology.Algorithms#algo-universal-architectural-concern-template), [Workflow Creation Kernel](23-Ontology.Algorithms#algo-workflow-creation-kernel), [<Workflow Orchestration Concern>](23-Ontology.Algorithms#algo-workflow-orchestration-concern), [Workflow Validation Gate](23-Ontology.Algorithms#algo-workflow-validation-gate)

Principles
[Schema Drift](21-Ontology.Principles#arch-schema-drift), [Implicit Contract](21-Ontology.Principles#arch-implicit-contract), [Unobservable Failure](21-Ontology.Principles#arch-unobservable-failure), [Unversioned Breaking Change](21-Ontology.Principles#arch-unversioned-breaking-change), [Distributed Monolith](21-Ontology.Principles#arch-distributed-monolith), [Feature Envy](21-Ontology.Principles#arch-feature-envy), [Inappropriate Intimacy](21-Ontology.Principles#arch-inappropriate-intimacy), [Data Clumps](21-Ontology.Principles#arch-data-clumps), [Long Parameter List](21-Ontology.Principles#arch-long-parameter-list), [Over-Abstraction](21-Ontology.Principles#arch-over-abstraction), [Pattern Cargo Cult](21-Ontology.Principles#arch-pattern-cargo-cult), [Temporal Coupling](21-Ontology.Principles#arch-temporal-coupling), [Anemic Domain Model](21-Ontology.Principles#arch-anemic-domain-model), [Chatty Interface](21-Ontology.Principles#arch-chatty-interface), [Silent Data Corruption](21-Ontology.Principles#arch-silent-data-corruption), [Read-Your-Writes Violation](21-Ontology.Principles#arch-read-your-writes-violation), [Irreversible Migration](21-Ontology.Principles#arch-irreversible-migration), [Test Pyramid Inversion](21-Ontology.Principles#arch-test-pyramid-inversion), [Mock Mirage](21-Ontology.Principles#arch-mock-mirage), [Prompt Sprawl](21-Ontology.Principles#arch-prompt-sprawl)

### control coordination

Details

Contracts
[Admissibility Constraint Gate](23-Ontology.Algorithms#algo-admissibility-constraint-stage), [Agent Activation Invocation](23-Ontology.Algorithms#algo-agent-activation-invocation), [Agent Sequence Definition](23-Ontology.Algorithms#algo-agent-sequence-definition), [Automation Completion Status](23-Ontology.Algorithms#algo-automation-completion-status), [<Automation Concern>](23-Ontology.Algorithms#algo-automation-concern), [Automation Opportunity Detection](23-Ontology.Algorithms#algo-automation-opportunity-detection), [Behavioral Dispatch](23-Ontology.Algorithms#algo-behavioral-dispatch), [Behavioral Signature Extraction](23-Ontology.Algorithms#algo-behavioral-signature-extraction), [Bounded Repair Loop](23-Ontology.Algorithms#algo-bounded-repair-loop), [Checklist Creation Kernel](23-Ontology.Algorithms#algo-checklist-creation-kernel), [Checklist Integration](23-Ontology.Algorithms#algo-checklist-integration), [Compilation Stage](23-Ontology.Algorithms#algo-compilation-stage), [Concrete-vs-Abstract Responsibility Split](23-Ontology.Algorithms#algo-concrete-vs-abstract-responsibility-split), [Context Forking Configuration](23-Ontology.Algorithms#algo-context-forking-configuration), [Control Plane](23-Ontology.Algorithms#algo-control-plane), [Control Plane Coordination](23-Ontology.Algorithms#algo-control-plane-coordination), [Cross-Stage Invariants](23-Ontology.Algorithms#algo-cross-stage-invariants), [Dependency Linearization](23-Ontology.Algorithms#algo-dependency-linearization), [Explicit Termination](23-Ontology.Algorithms#algo-explicit-termination), [Four-Dimensional Agent Graph](23-Ontology.Algorithms#algo-four-dimensional-agent-graph), [Four-Dimensional Phase Graph](23-Ontology.Algorithms#algo-four-dimensional-phase-graph), [Handoff Signal](23-Ontology.Algorithms#algo-handoff-signal), [Hierarchical Numbering](23-Ontology.Algorithms#algo-hierarchical-numbering), [Hybrid Workflow Orchestration](23-Ontology.Algorithms#algo-hybrid-workflow-orchestration), [Loop Class Labeling](23-Ontology.Algorithms#algo-loop-class-labeling), [Orchestrator Action](23-Ontology.Algorithms#algo-orchestrator-action), [Orientation Stage](23-Ontology.Algorithms#algo-orientation-stage), [PAG Structure Declaration](23-Ontology.Algorithms#algo-pag-coordination-construct), [PAG Explicit Control Flow](23-Ontology.Algorithms#algo-pag-explicit-control-flow), [Parallel Batch Execution](23-Ontology.Algorithms#algo-parallel-batch-execution), [Pattern Selection](23-Ontology.Algorithms#algo-pattern-selection), [Phase Decomposition](23-Ontology.Algorithms#algo-phase-decomposition), [Phase Documentation Template](23-Ontology.Algorithms#algo-phase-documentation-template), [Planning Stage](23-Ontology.Algorithms#algo-planning-stage), [Rendering Stage](23-Ontology.Algorithms#algo-rendering-stage), [Repair Stage](23-Ontology.Algorithms#algo-repair-stage), [Sequential Agent Execution](23-Ontology.Algorithms#algo-sequential-agent-execution), [Severity Assignment](23-Ontology.Algorithms#algo-severity-assignment), [Severity Failure Routing](23-Ontology.Algorithms#algo-severity-failure-routing), [Shared Document Workspace](23-Ontology.Algorithms#algo-shared-document-workspace), [Task Atomization](23-Ontology.Algorithms#algo-task-atomization), [Teleological Intent Gate](23-Ontology.Algorithms#algo-teleological-intent-gate), [Template Assembly](23-Ontology.Algorithms#algo-template-assembly), [Temporal Coupling Detection](23-Ontology.Algorithms#algo-temporal-coupling-detection), [Verb-Based Execution Classification](23-Ontology.Algorithms#algo-verb-based-execution-classification), [Verb Template Binding](23-Ontology.Algorithms#algo-verb-template-binding), [Workflow Coordination Sequence](23-Ontology.Algorithms#algo-workflow-coordination-sequence), [Workflow Creation Kernel](23-Ontology.Algorithms#algo-workflow-creation-kernel), [<Workflow Orchestration Concern>](23-Ontology.Algorithms#algo-workflow-orchestration-concern), [Workflow Type Document Selection](23-Ontology.Algorithms#algo-workflow-type-document-selection)

Principles
[God Object](21-Ontology.Principles#arch-god-object), [Middle Man](21-Ontology.Principles#arch-middle-man), [Transaction Script Sprawl](21-Ontology.Principles#arch-transaction-script-sprawl), [Fat Controller](21-Ontology.Principles#arch-fat-controller), [Repository Dump](21-Ontology.Principles#arch-repository-dump)

### correctness verification

Details

Contracts
[Action Log](23-Ontology.Algorithms#algo-action-log), [Adaptive Phase Boundary](23-Ontology.Algorithms#algo-adaptive-phase-boundary), [Admissibility Constraint Gate](23-Ontology.Algorithms#algo-admissibility-constraint-stage), [Advanced Tool Escalation](23-Ontology.Algorithms#algo-advanced-tool-escalation), [Adversarial Input Testing](23-Ontology.Algorithms#algo-adversarial-input-testing), [Agent Creator Kernel](23-Ontology.Algorithms#algo-agent-creator-kernel), [Agent Generation Completion](23-Ontology.Algorithms#algo-agent-generation-completion), [<Agent Generation Concern>](23-Ontology.Algorithms#algo-agent-generation-concern), [Agent Sequence Definition](23-Ontology.Algorithms#algo-agent-sequence-definition), [File Modification Recovery](23-Ontology.Algorithms#algo-agent-workflow-file-modification-recovery), [Model Lifecycle Governance](23-Ontology.Algorithms#algo-ai-model-governance), [Algorithmic Embodiment Validation](23-Ontology.Algorithms#algo-algorithmic-embodiment-validation), [Anomaly Outlier Detection](23-Ontology.Algorithms#algo-anomaly-outlier-detection), [Anti-Pattern Elimination Verification](23-Ontology.Algorithms#algo-anti-pattern-elimination-verification), [Anti-Pattern Inversion](23-Ontology.Algorithms#algo-anti-pattern-inversion), [Anti-Pattern Priority Matrix](23-Ontology.Algorithms#algo-anti-pattern-priority-matrix), [Anti-Pattern Propagation Kernel](23-Ontology.Algorithms#algo-anti-pattern-propagation-kernel), [Anti-Pattern Remediation Algebra](23-Ontology.Algorithms#algo-anti-pattern-remediation-algebra), [Anti-Pattern Rule Compiler](23-Ontology.Algorithms#algo-anti-pattern-rule-compiler), [Anti-Reintroduction Gate](23-Ontology.Algorithms#algo-anti-reintroduction-gate), [Architectural Contract Algebra](23-Ontology.Algorithms#algo-architectural-contract-algebra), [Architectural Contract Kernel](23-Ontology.Algorithms#algo-architectural-contract-kernel), [Architectural Relationship Algebra](23-Ontology.Algorithms#algo-architectural-relationship-algebra), [<Architecture Anti-Pattern>](23-Ontology.Algorithms#algo-architecture-anti-pattern), [Architecture Compliance Targeting](23-Ontology.Algorithms#algo-architecture-compliance-targeting), [Architecture Evolution Governance](23-Ontology.Algorithms#algo-architecture-evolution-governance), [Architecture Refactoring Roadmap](23-Ontology.Algorithms#algo-architecture-refactoring-roadmap), [Architecture Selection Meta-Algorithm](23-Ontology.Algorithms#algo-architecture-selection-meta-algorithm), [Architecture Smell Record](23-Ontology.Algorithms#algo-architecture-smell-record), [Architecture Validation Before Persistence](23-Ontology.Algorithms#algo-architecture-validation-before-persistence), [Atomic Refactor Phase](23-Ontology.Algorithms#algo-atomic-refactor-phase), [Audit Artifact](23-Ontology.Algorithms#algo-audit-artifact), [Authoritative Source Loading](23-Ontology.Algorithms#algo-authoritative-source-loading), [Automation Completion Status](23-Ontology.Algorithms#algo-automation-completion-status), [<Automation Concern>](23-Ontology.Algorithms#algo-automation-concern), [Automation Kernel](23-Ontology.Algorithms#algo-automation-kernel), [Automation Operation Mode](23-Ontology.Algorithms#algo-automation-operation-mode), [Automation Session Report](23-Ontology.Algorithms#algo-automation-session-report), [Backup-Verified Migration](23-Ontology.Algorithms#algo-backup-verified-migration), [Base-Class Compliance Remediation](23-Ontology.Algorithms#algo-base-class-compliance-remediation), [Boundary Reconciliation](23-Ontology.Algorithms#algo-boundary-reconciliation), [Bounded Cascade Termination](23-Ontology.Algorithms#algo-bounded-cascade-termination), [Cache Correctness](23-Ontology.Algorithms#algo-cache-correctness), [Canonical Data](23-Ontology.Algorithms#algo-canonical-data), [Capability Degradation](23-Ontology.Algorithms#algo-capability-degradation), [Capability Invocation Protocol](23-Ontology.Algorithms#algo-capability-invocation-protocol), [Capability Profile](23-Ontology.Algorithms#algo-capability-profile), [Causality and Ordering](23-Ontology.Algorithms#algo-causality-and-ordering), [Causality Ordering](23-Ontology.Algorithms#algo-causality-ordering), [<Centralization Concern>](23-Ontology.Algorithms#algo-centralization-concern), [Centralization Kernel](23-Ontology.Algorithms#algo-centralization-kernel), [Centralization Report](23-Ontology.Algorithms#algo-centralization-report), [Checklist Creation Kernel](23-Ontology.Algorithms#algo-checklist-creation-kernel), [<Checklist Governance Concern>](23-Ontology.Algorithms#algo-checklist-governance-concern), [Checklist Output Rendering](23-Ontology.Algorithms#algo-checklist-output-rendering), [Codebase Pattern Enforcement](23-Ontology.Algorithms#algo-codebase-pattern-enforcement), [Codebase Verification Kernel](23-Ontology.Algorithms#algo-codebase-verification-kernel), [Comment Normalization Remediation](23-Ontology.Algorithms#algo-comment-normalization-remediation), [Compilation Stage](23-Ontology.Algorithms#algo-compilation-stage), [Completion Report](23-Ontology.Algorithms#algo-completion-report), [Completion Truthfulness](23-Ontology.Algorithms#algo-completion-truthfulness), [Compliance Gap](23-Ontology.Algorithms#algo-compliance-gap), [<Compliance Verification Concern>](23-Ontology.Algorithms#algo-compliance-verification-concern), [Console Usage Remediation](23-Ontology.Algorithms#algo-console-usage-remediation), [Consumer Config SSOT](23-Ontology.Algorithms#algo-consumer-config-ssot), [Context Forking Configuration](23-Ontology.Algorithms#algo-context-forking-configuration), [Context Initialization](23-Ontology.Algorithms#algo-context-initialization), [<Context Verification Concern>](23-Ontology.Algorithms#algo-context-verification-concern), [Contract-Based Verification Kernel](23-Ontology.Algorithms#algo-contract-based-verification-kernel), [Contract Compatibility](23-Ontology.Algorithms#algo-contract-compatibility), [Correctness Verification](23-Ontology.Algorithms#algo-correctness-verification), [Coverage Completion](23-Ontology.Algorithms#algo-coverage-completion), [Coverage Ledger](23-Ontology.Algorithms#algo-coverage-ledger), [Coverage Risk Prioritisation](23-Ontology.Algorithms#algo-coverage-risk-prioritisation), [Coverage Workspace](23-Ontology.Algorithms#algo-coverage-workspace), [Cross-Stage Invariants](23-Ontology.Algorithms#algo-cross-stage-invariants), [CSS Token Remediation](23-Ontology.Algorithms#algo-css-token-remediation), [Custom-Rule Derivation](23-Ontology.Algorithms#algo-custom-rule-derivation), [Declarative Metaprogramming](23-Ontology.Algorithms#algo-declarative-metaprogramming), [Dependency Linearization](23-Ontology.Algorithms#algo-dependency-linearization), [Detection Registry](23-Ontology.Algorithms#algo-detection-registry), [Deterministic Core](23-Ontology.Algorithms#algo-deterministic-core), [Deterministic Merge Core](23-Ontology.Algorithms#algo-deterministic-merge-core), [Discovery Verification](23-Ontology.Algorithms#algo-discovery-verification), [Document Truth Alignment](23-Ontology.Algorithms#algo-document-truth-alignment), [DOM Factory Remediation](23-Ontology.Algorithms#algo-dom-factory-remediation), [Domain Cache Validation](23-Ontology.Algorithms#algo-domain-cache-validation), [DSL Compliance Loading](23-Ontology.Algorithms#algo-dsl-compliance-loading), [Dynamic Extension Architecture](23-Ontology.Algorithms#algo-dynamic-extension-architecture), [Dynamic Failure Isolation](23-Ontology.Algorithms#algo-dynamic-failure-isolation), [Early Success Exit](23-Ontology.Algorithms#algo-early-success-exit), [Enforcement Gate](23-Ontology.Algorithms#algo-enforcement-gate), [Environment Capability Verification](23-Ontology.Algorithms#algo-environment-capability-verification), [Event and Messaging Consistency](23-Ontology.Algorithms#algo-event-and-messaging-consistency), [Evidence-Based Claim Verification](23-Ontology.Algorithms#algo-evidence-based-claim-verification), [Evidence-Gated Claim Verification](23-Ontology.Algorithms#algo-evidence-gated-claim-verification), [Evidence Grounding Validation](23-Ontology.Algorithms#algo-evidence-grounding-validation), [Evidence Verdict](23-Ontology.Algorithms#algo-evidence-verdict), [Existing Pattern Extraction](23-Ontology.Algorithms#algo-existing-pattern-extraction), [Explicit Termination](23-Ontology.Algorithms#algo-explicit-termination), [Extension Point](23-Ontology.Algorithms#algo-extension-point), [File Limit Remediation](23-Ontology.Algorithms#algo-file-limit-remediation), [File Modification Recovery](23-Ontology.Algorithms#algo-file-modification-recovery), [File-Scoped Fix](23-Ontology.Algorithms#algo-file-scoped-fix), [Final Generation Report](23-Ontology.Algorithms#algo-final-generation-report), [Governed Autonomous Plan Loop](23-Ontology.Algorithms#algo-governed-autonomous-plan-loop), [<Governed Plan Concern>](23-Ontology.Algorithms#algo-governed-plan-concern), [Handoff Signal](23-Ontology.Algorithms#algo-handoff-signal), [Import Boundary Remediation](23-Ontology.Algorithms#algo-import-boundary-remediation), [Intent & Directionality Normalization](23-Ontology.Algorithms#algo-intent-directionality-normalization), [Investigation Report](23-Ontology.Algorithms#algo-investigation-report), [Iteration Bound](23-Ontology.Algorithms#algo-iteration-bound), [Knowledge Capture](23-Ontology.Algorithms#algo-knowledge-capture), [Legacy Elimination](23-Ontology.Algorithms#algo-legacy-elimination), [Lifecycle Symmetry Remediation](23-Ontology.Algorithms#algo-lifecycle-symmetry-remediation), [<Living Accumulation Concern>](23-Ontology.Algorithms#algo-living-accumulation-concern), [Living Plan State](23-Ontology.Algorithms#algo-living-plan-state), [Loop-Owned Mode Selection](23-Ontology.Algorithms#algo-loop-owned-mode-selection), [Machine Verdict Derivation](23-Ontology.Algorithms#algo-machine-verdict-derivation), [Manifest-Driven Documentation](23-Ontology.Algorithms#algo-manifest-driven-documentation), [Master Architecture Governance Kernel](23-Ontology.Algorithms#algo-master-architecture-governance-kernel), [Measured-vs-Estimated Validation](23-Ontology.Algorithms#algo-measured-vs-estimated-validation), [Metaprogramming Safety](23-Ontology.Algorithms#algo-metaprogramming-safety), [Migration Ordering](23-Ontology.Algorithms#algo-migration-ordering), [Mode Contract Validation](23-Ontology.Algorithms#algo-mode-contract-validation), [<Mode-Driven Response Schema>](23-Ontology.Algorithms#algo-mode-driven-response-schema), [Modular Boundary Compliance](23-Ontology.Algorithms#algo-modular-boundary-compliance), [Naming Convention Remediation](23-Ontology.Algorithms#algo-naming-convention-remediation), [Operation Mode Gating](23-Ontology.Algorithms#algo-operation-mode-gating), [Orientation Stage](23-Ontology.Algorithms#algo-orientation-stage), [PAG Ambiguity Reduction](23-Ontology.Algorithms#algo-pag-ambiguity-reduction), [PAG Authoring Kernel](23-Ontology.Algorithms#algo-pag-authoring-kernel), [PAG Invariant Record](23-Ontology.Algorithms#algo-pag-constraint-boundary), [PAG Explicit Control Flow](23-Ontology.Algorithms#algo-pag-explicit-control-flow), [<PAG Instruction Concern>](23-Ontology.Algorithms#algo-pag-instruction-concern), [PAG Keyword Ontology](23-Ontology.Algorithms#algo-pag-keyword-ontology), [PAG Handoff Gate](23-Ontology.Algorithms#algo-pag-validation-gate), [PAG Well-Formedness Validation](23-Ontology.Algorithms#algo-pag-well-formedness-validation), [Partial Success Reporting](23-Ontology.Algorithms#algo-partial-success-reporting), [Pattern Classification](23-Ontology.Algorithms#algo-pattern-classification), [Completion Truthfulness](23-Ontology.Algorithms#algo-pattern-distillation-completion-truthfulness), [<Pattern Distillation Concern>](23-Ontology.Algorithms#algo-pattern-distillation-concern), [Pattern Distiller Kernel](23-Ontology.Algorithms#algo-pattern-distiller-kernel), [Pattern-Specific Validation](23-Ontology.Algorithms#algo-pattern-specific-validation), [Phase Close Gate](23-Ontology.Algorithms#algo-phase-close-gate), [Phase Decomposition](23-Ontology.Algorithms#algo-phase-decomposition), [Phase-Separated Execution](23-Ontology.Algorithms#algo-phase-separated-execution), [Phase Validation Requirement](23-Ontology.Algorithms#algo-phase-validation-requirement), [Plan Phase Verification](23-Ontology.Algorithms#algo-plan-phase-verification), [Planning Stage](23-Ontology.Algorithms#algo-planning-stage), [Portability and Deployment Environment](23-Ontology.Algorithms#algo-portability-and-deployment-environment), [Portability Environment](23-Ontology.Algorithms#algo-portability-environment), [Portable Contract Composition](23-Ontology.Algorithms#algo-portable-contract-composition), [Principle Activation](23-Ontology.Algorithms#algo-principle-activation), [Protocol Semantic Selection](23-Ontology.Algorithms#algo-protocol-semantic-selection), [Quality Governance Loop](23-Ontology.Algorithms#algo-quality-governance-loop), [RAG Knowledge Boundary](23-Ontology.Algorithms#algo-rag-knowledge-boundary), [Recursive Self-Verification](23-Ontology.Algorithms#algo-recursive-self-verification), [Refactor Selection](23-Ontology.Algorithms#algo-refactor-selection), [Relationship Schema Validation](23-Ontology.Algorithms#algo-relationship-schema-validation), [Rendering Stage](23-Ontology.Algorithms#algo-rendering-stage), [Repair Stage](23-Ontology.Algorithms#algo-repair-stage), [Replacement Refactor](23-Ontology.Algorithms#algo-replacement-refactor), [Replacement Safety](23-Ontology.Algorithms#algo-replacement-safety), [Reshape Risk Priority](23-Ontology.Algorithms#algo-reshape-risk-priority), [Reverification Gate](23-Ontology.Algorithms#algo-reverification-gate), [Ripple Chain Analysis](23-Ontology.Algorithms#algo-ripple-chain-analysis), [Rollback-Centered Execution](23-Ontology.Algorithms#algo-rollback-centered-execution), [Runtime Discovery](23-Ontology.Algorithms#algo-runtime-discovery), [Runtime-Neutral Automation Boundary](23-Ontology.Algorithms#algo-runtime-neutral-automation-boundary), [Security Governance](23-Ontology.Algorithms#algo-security-governance), [Security Policy](23-Ontology.Algorithms#algo-security-policy), [Semantic Compliance Validation](23-Ontology.Algorithms#algo-semantic-compliance-validation), [Semantic Debt Policy](23-Ontology.Algorithms#algo-semantic-debt-policy), [Sequential Agent Execution](23-Ontology.Algorithms#algo-sequential-agent-execution), [Severity-Ordered Remediation](23-Ontology.Algorithms#algo-severity-ordered-remediation), [Skeptical Context Acquisition](23-Ontology.Algorithms#algo-skeptical-context-acquisition), [Smell Taxonomy](23-Ontology.Algorithms#algo-smell-taxonomy), [State and Transaction Safety](23-Ontology.Algorithms#algo-state-and-transaction-safety), [Static-to-Dynamic Readiness](23-Ontology.Algorithms#algo-static-to-dynamic-readiness), [Stylelint Post-Fix](23-Ontology.Algorithms#algo-stylelint-post-fix), [Substitutability](23-Ontology.Algorithms#algo-substitutability), [Surface Grid Walk](23-Ontology.Algorithms#algo-surface-grid-walk), [Task Atomization](23-Ontology.Algorithms#algo-task-atomization), [Taxonomy Completion](23-Ontology.Algorithms#algo-taxonomy-completion), [Taxonomy Kernel](23-Ontology.Algorithms#algo-taxonomy-kernel), [Technique and Invariant Selection](23-Ontology.Algorithms#algo-technique-invariant-selection), [Teleological Intent Gate](23-Ontology.Algorithms#algo-teleological-intent-gate), [Test Authoring](23-Ontology.Algorithms#algo-test-authoring), [<Test Coverage Concern>](23-Ontology.Algorithms#algo-test-coverage-concern), [Test Coverage Kernel](23-Ontology.Algorithms#algo-test-coverage-kernel), [Tool Calibration](23-Ontology.Algorithms#algo-tool-calibration), [Trust Anchor](23-Ontology.Algorithms#algo-trust-anchor), [Trust Anchor Declaration](23-Ontology.Algorithms#algo-trust-anchor-declaration), [Type-Migration Centralization](23-Ontology.Algorithms#algo-type-migration-centralization), [Uncovered Gap Derivation](23-Ontology.Algorithms#algo-uncovered-gap-derivation), [Universal Architectural Concern Template](23-Ontology.Algorithms#algo-universal-architectural-concern-template), [Validation Gate](23-Ontology.Algorithms#algo-validation-gate), [Validation Score](23-Ontology.Algorithms#algo-validation-score), [Validation Stage](23-Ontology.Algorithms#algo-validation-stage), [Validation Strategy Composition](23-Ontology.Algorithms#algo-validation-strategy-composition), [Validation Suite Battery](23-Ontology.Algorithms#algo-validation-suite-battery), [Validator Coverage](23-Ontology.Algorithms#algo-validator-coverage), [Verb Template Binding](23-Ontology.Algorithms#algo-verb-template-binding), [Verification Execution](23-Ontology.Algorithms#algo-verification-execution), [Verification Fitness](23-Ontology.Algorithms#algo-verification-fitness), [Verification Loop](23-Ontology.Algorithms#algo-verification-loop), [Violation Classification](23-Ontology.Algorithms#algo-violation-classification), [Workflow Coordination Sequence](23-Ontology.Algorithms#algo-workflow-coordination-sequence), [Workflow Creation Kernel](23-Ontology.Algorithms#algo-workflow-creation-kernel), [<Workflow Orchestration Concern>](23-Ontology.Algorithms#algo-workflow-orchestration-concern), [Workflow Recovery Loop](23-Ontology.Algorithms#algo-workflow-recovery-loop), [Workflow Validation Gate](23-Ontology.Algorithms#algo-workflow-validation-gate), [Zero-Duplication Verification](23-Ontology.Algorithms#algo-zero-duplication-verification)

Principles
[Manual-Only Governance](21-Ontology.Principles#arch-manual-only-governance), [Middle Man](21-Ontology.Principles#arch-middle-man), [Primitive Obsession](21-Ontology.Principles#arch-primitive-obsession), [Long Parameter List](21-Ontology.Principles#arch-long-parameter-list), [Pattern Cargo Cult](21-Ontology.Principles#arch-pattern-cargo-cult), [Temporal Coupling](21-Ontology.Principles#arch-temporal-coupling), [Exception Control Flow](21-Ontology.Principles#arch-exception-control-flow), [Transaction Script Sprawl](21-Ontology.Principles#arch-transaction-script-sprawl), [Fat Controller](21-Ontology.Principles#arch-fat-controller), [Repository Dump](21-Ontology.Principles#arch-repository-dump), [Cache Poisoning by Design](21-Ontology.Principles#arch-cache-poisoning-by-design), [Silent Data Corruption](21-Ontology.Principles#arch-silent-data-corruption), [Log-as-Control-Flow](21-Ontology.Principles#arch-log-as-control-flow), [Mock Mirage](21-Ontology.Principles#arch-mock-mirage), [Flaky Test Normalization](21-Ontology.Principles#arch-flaky-test-normalization)

### domain boundary

Details

Contracts
[Adaptive Phase Boundary](23-Ontology.Algorithms#algo-adaptive-phase-boundary), [Agent Creator Kernel](23-Ontology.Algorithms#algo-agent-creator-kernel), [<Agent Generation Concern>](23-Ontology.Algorithms#algo-agent-generation-concern), [Architectural Style Boundary](23-Ontology.Algorithms#algo-architectural-style-boundary), [Architectural Style Selection](23-Ontology.Algorithms#algo-architectural-style-selection), [Audit Artifact](23-Ontology.Algorithms#algo-audit-artifact), [<Automation Concern>](23-Ontology.Algorithms#algo-automation-concern), [Base-Class Candidate Selection](23-Ontology.Algorithms#algo-base-class-candidate-selection), [Behavioral Signature Extraction](23-Ontology.Algorithms#algo-behavioral-signature-extraction), [Conceptual Duplication Detection](23-Ontology.Algorithms#algo-conceptual-duplication-detection), [Concern Classification](23-Ontology.Algorithms#algo-concern-classification), [Creation History Collision](23-Ontology.Algorithms#algo-creation-history-collision), [Domain Boundary](23-Ontology.Algorithms#algo-domain-boundary), [Domain Boundary Governance](23-Ontology.Algorithms#algo-domain-boundary-governance), [Domain Cache Validation](23-Ontology.Algorithms#algo-domain-cache-validation), [Domain Knowledge Base](23-Ontology.Algorithms#algo-domain-knowledge-base), [Event Messaging](23-Ontology.Algorithms#algo-event-messaging), [Evidence-Before-Generation](23-Ontology.Algorithms#algo-evidence-before-generation), [Final Generation Report](23-Ontology.Algorithms#algo-final-generation-report), [Intentional Static Separation](23-Ontology.Algorithms#algo-intentional-static-separation), [Knowledge Documentation Relevance](23-Ontology.Algorithms#algo-knowledge-documentation-relevance), [Non-Destructive Domain Investigation](23-Ontology.Algorithms#algo-non-destructive-domain-investigation), [PAG Node Decomposition](23-Ontology.Algorithms#algo-pag-node-decomposition), [Port Adapter](23-Ontology.Algorithms#algo-port-adapter), [Portable Contract Composition](23-Ontology.Algorithms#algo-portable-contract-composition), [Principle Extraction](23-Ontology.Algorithms#algo-principle-extraction), [Relational Graph Duplication](23-Ontology.Algorithms#algo-relational-graph-duplication), [Risk Complexity Reversibility](23-Ontology.Algorithms#algo-risk-complexity-reversibility), [Scope Extraction](23-Ontology.Algorithms#algo-scope-extraction), [Semantic Domain Partitioning](23-Ontology.Algorithms#algo-semantic-domain-partitioning)

Principles
[God Object](21-Ontology.Principles#arch-god-object), [Primitive Obsession](21-Ontology.Principles#arch-primitive-obsession), [Magic Value](21-Ontology.Principles#arch-magic-value), [Anemic Domain Model](21-Ontology.Principles#arch-anemic-domain-model), [Transaction Script Sprawl](21-Ontology.Principles#arch-transaction-script-sprawl), [Repository Dump](21-Ontology.Principles#arch-repository-dump), [Utility Dump](21-Ontology.Principles#arch-utility-dump), [Framework Leakage](21-Ontology.Principles#arch-framework-leakage), [Vendor Lock-In Leakage](21-Ontology.Principles#arch-vendor-lock-in-leakage), [Big-Upfront Frozen Architecture](21-Ontology.Principles#arch-big-upfront-frozen-architecture), [Architecture Astronaut](21-Ontology.Principles#arch-architecture-astronaut)

### event messaging

Details

Contracts
[Causality and Ordering](23-Ontology.Algorithms#algo-causality-and-ordering), [Causality Ordering](23-Ontology.Algorithms#algo-causality-ordering), [Console Usage Remediation](23-Ontology.Algorithms#algo-console-usage-remediation), [DSL Compliance Loading](23-Ontology.Algorithms#algo-dsl-compliance-loading), [Event and Messaging Consistency](23-Ontology.Algorithms#algo-event-and-messaging-consistency), [Event Messaging](23-Ontology.Algorithms#algo-event-messaging), [Handoff Signal](23-Ontology.Algorithms#algo-handoff-signal), [Hybrid Workflow Orchestration](23-Ontology.Algorithms#algo-hybrid-workflow-orchestration), [Orchestrator Action](23-Ontology.Algorithms#algo-orchestrator-action), [PAG Structure Declaration](23-Ontology.Algorithms#algo-pag-coordination-construct), [Parallel Batch Execution](23-Ontology.Algorithms#algo-parallel-batch-execution), [Profile Compose](23-Ontology.Algorithms#algo-profile-compose), [Quality Governance Loop](23-Ontology.Algorithms#algo-quality-governance-loop), [Saga Compensation](23-Ontology.Algorithms#algo-saga-compensation), [Sequential Agent Execution](23-Ontology.Algorithms#algo-sequential-agent-execution), [Template Assembly](23-Ontology.Algorithms#algo-template-assembly), [Workflow Creation Kernel](23-Ontology.Algorithms#algo-workflow-creation-kernel), [<Workflow Orchestration Concern>](23-Ontology.Algorithms#algo-workflow-orchestration-concern), [Workflow Validation Gate](23-Ontology.Algorithms#algo-workflow-validation-gate)

Principles
[Unversioned Breaking Change](21-Ontology.Principles#arch-unversioned-breaking-change), [Message Chain](21-Ontology.Principles#arch-message-chain), [Hidden Side Effect](21-Ontology.Principles#arch-hidden-side-effect), [Action at a Distance](21-Ontology.Principles#arch-action-at-a-distance), [Dual Write](21-Ontology.Principles#arch-dual-write)

### metaprogramming modeling

Details

Contracts
[Authoritative Source Loading](23-Ontology.Algorithms#algo-authoritative-source-loading), [Declarative Metaprogramming](23-Ontology.Algorithms#algo-declarative-metaprogramming), [DSL Compliance Loading](23-Ontology.Algorithms#algo-dsl-compliance-loading), [Dynamic Discovery Pattern Generation](23-Ontology.Algorithms#algo-dynamic-discovery-pattern-generation), [First-Time Initiation](23-Ontology.Algorithms#algo-first-time-initiation), [Metaprogramming Safety](23-Ontology.Algorithms#algo-metaprogramming-safety), [Orientation Stage](23-Ontology.Algorithms#algo-orientation-stage), [PAG Authoring Kernel](23-Ontology.Algorithms#algo-pag-authoring-kernel), [PAG Document Declaration](23-Ontology.Algorithms#algo-pag-document-declaration), [<PAG Instruction Concern>](23-Ontology.Algorithms#algo-pag-instruction-concern), [PAG Keyword Ontology](23-Ontology.Algorithms#algo-pag-keyword-ontology), [Phase Decomposition](23-Ontology.Algorithms#algo-phase-decomposition), [Phase Documentation Template](23-Ontology.Algorithms#algo-phase-documentation-template), [Template Assembly](23-Ontology.Algorithms#algo-template-assembly), [Verb Template Binding](23-Ontology.Algorithms#algo-verb-template-binding), [Workflow Creation Kernel](23-Ontology.Algorithms#algo-workflow-creation-kernel), [<Workflow Orchestration Concern>](23-Ontology.Algorithms#algo-workflow-orchestration-concern), [Workflow Validation Gate](23-Ontology.Algorithms#algo-workflow-validation-gate)

Principles
[Opaque Runtime Behavior](21-Ontology.Principles#arch-opaque-runtime-behavior)

### model governance

Details

Contracts
[Advanced Tool Escalation](23-Ontology.Algorithms#algo-advanced-tool-escalation), [Agent Activation Invocation](23-Ontology.Algorithms#algo-agent-activation-invocation), [Agent Document Responsibility](23-Ontology.Algorithms#algo-agent-document-responsibility), [Agent Generation Completion](23-Ontology.Algorithms#algo-agent-generation-completion), [<Agent Generation Concern>](23-Ontology.Algorithms#algo-agent-generation-concern), [Agent Sequence Definition](23-Ontology.Algorithms#algo-agent-sequence-definition), [Model Lifecycle Governance](23-Ontology.Algorithms#algo-ai-model-governance), [Anti-Pattern Inversion](23-Ontology.Algorithms#algo-anti-pattern-inversion), [Architecture Smell Record](23-Ontology.Algorithms#algo-architecture-smell-record), [Canonical Config Resolution](23-Ontology.Algorithms#algo-canonical-config-resolution), [Canonical Data](23-Ontology.Algorithms#algo-canonical-data), [Canonical Semantics](23-Ontology.Algorithms#algo-canonical-semantics), [Capability Invocation Protocol](23-Ontology.Algorithms#algo-capability-invocation-protocol), [Causality and Ordering](23-Ontology.Algorithms#algo-causality-and-ordering), [Causality Ordering](23-Ontology.Algorithms#algo-causality-ordering), [<Checklist Governance Concern>](23-Ontology.Algorithms#algo-checklist-governance-concern), [Checklist Integration](23-Ontology.Algorithms#algo-checklist-integration), [Context Forking Configuration](23-Ontology.Algorithms#algo-context-forking-configuration), [Cross-Stage Invariants](23-Ontology.Algorithms#algo-cross-stage-invariants), [Custom-Rule Derivation](23-Ontology.Algorithms#algo-custom-rule-derivation), [Declarative Metaprogramming](23-Ontology.Algorithms#algo-declarative-metaprogramming), [Delta Capture](23-Ontology.Algorithms#algo-delta-capture), [Domain Boundary Governance](23-Ontology.Algorithms#algo-domain-boundary-governance), [DSL Compliance Loading](23-Ontology.Algorithms#algo-dsl-compliance-loading), [Evidence-Based Claim Verification](23-Ontology.Algorithms#algo-evidence-based-claim-verification), [Evidence-Before-Generation](23-Ontology.Algorithms#algo-evidence-before-generation), [Evidence Grounding Validation](23-Ontology.Algorithms#algo-evidence-grounding-validation), [First-Time Initiation](23-Ontology.Algorithms#algo-first-time-initiation), [Four-Dimensional Agent Graph](23-Ontology.Algorithms#algo-four-dimensional-agent-graph), [Four-Dimensional Phase Graph](23-Ontology.Algorithms#algo-four-dimensional-phase-graph), [Handoff Signal](23-Ontology.Algorithms#algo-handoff-signal), [Hybrid Workflow Orchestration](23-Ontology.Algorithms#algo-hybrid-workflow-orchestration), [Living Profile Kernel](23-Ontology.Algorithms#algo-living-profile-kernel), [Machine Verdict Derivation](23-Ontology.Algorithms#algo-machine-verdict-derivation), [Metaprogramming Safety](23-Ontology.Algorithms#algo-metaprogramming-safety), [Model Architecture Governance](23-Ontology.Algorithms#algo-model-lifecycle-governance), [Orchestrator Action](23-Ontology.Algorithms#algo-orchestrator-action), [PAG Ambiguity Reduction](23-Ontology.Algorithms#algo-pag-ambiguity-reduction), [PAG Authoring Kernel](23-Ontology.Algorithms#algo-pag-authoring-kernel), [PAG Invariant Record](23-Ontology.Algorithms#algo-pag-constraint-boundary), [<PAG Instruction Concern>](23-Ontology.Algorithms#algo-pag-instruction-concern), [PAG Handoff Gate](23-Ontology.Algorithms#algo-pag-validation-gate), [PAG Well-Formedness Validation](23-Ontology.Algorithms#algo-pag-well-formedness-validation), [Parallel Batch Execution](23-Ontology.Algorithms#algo-parallel-batch-execution), [Performance and Scalability](23-Ontology.Algorithms#algo-performance-and-scalability), [Phase Documentation Template](23-Ontology.Algorithms#algo-phase-documentation-template), [Phase Validation Requirement](23-Ontology.Algorithms#algo-phase-validation-requirement), [Profile Compose](23-Ontology.Algorithms#algo-profile-compose), [Quality Governance Loop](23-Ontology.Algorithms#algo-quality-governance-loop), [RAG Knowledge Boundary](23-Ontology.Algorithms#algo-rag-knowledge-boundary), [Research Guidance](23-Ontology.Algorithms#algo-research-guidance), [Runtime-Agnostic Adapter Boundary](23-Ontology.Algorithms#algo-runtime-agnostic-adapter-boundary), [Security Governance](23-Ontology.Algorithms#algo-security-governance), [Security Policy](23-Ontology.Algorithms#algo-security-policy), [Self-Description Manifest](23-Ontology.Algorithms#algo-self-description-manifest), [Sequential Agent Execution](23-Ontology.Algorithms#algo-sequential-agent-execution), [Shared Document Workspace](23-Ontology.Algorithms#algo-shared-document-workspace), [Template Assembly](23-Ontology.Algorithms#algo-template-assembly), [Type-Migration Centralization](23-Ontology.Algorithms#algo-type-migration-centralization), [Universal Architectural Concern Template](23-Ontology.Algorithms#algo-universal-architectural-concern-template), [Validation Stage](23-Ontology.Algorithms#algo-validation-stage), [Validation Strategy Composition](23-Ontology.Algorithms#algo-validation-strategy-composition), [Verb-Based Execution Classification](23-Ontology.Algorithms#algo-verb-based-execution-classification), [Violation Detection](23-Ontology.Algorithms#algo-violation-detection), [Vocabulary Admission Gate](23-Ontology.Algorithms#algo-vocabulary-admission-gate), [Workflow Coordination Sequence](23-Ontology.Algorithms#algo-workflow-coordination-sequence), [Workflow Creation Kernel](23-Ontology.Algorithms#algo-workflow-creation-kernel), [<Workflow Orchestration Concern>](23-Ontology.Algorithms#algo-workflow-orchestration-concern), [Workflow Principles Mapping](23-Ontology.Algorithms#algo-workflow-principles-mapping), [Workflow Recovery Loop](23-Ontology.Algorithms#algo-workflow-recovery-loop), [Workflow Type Document Selection](23-Ontology.Algorithms#algo-workflow-type-document-selection), [Workflow Validation Gate](23-Ontology.Algorithms#algo-workflow-validation-gate), [Workspace Configuration Discovery](23-Ontology.Algorithms#algo-workspace-configuration-discovery)

Principles
[Schema Drift](21-Ontology.Principles#arch-schema-drift), [Boundary Leakage](21-Ontology.Principles#arch-boundary-leakage), [Inconsistent Error Model](21-Ontology.Principles#arch-inconsistent-error-model), [Anemic Domain Model](21-Ontology.Principles#arch-anemic-domain-model), [Vendor Lock-In Leakage](21-Ontology.Principles#arch-vendor-lock-in-leakage), [Security Theater](21-Ontology.Principles#arch-security-theater), [Authorization Scattering](21-Ontology.Principles#arch-authorization-scattering), [Architecture Astronaut](21-Ontology.Principles#arch-architecture-astronaut), [Prompt Sprawl](21-Ontology.Principles#arch-prompt-sprawl), [Ungrounded Content](21-Ontology.Principles#arch-ungrounded-content), [Model Version Ambiguity](21-Ontology.Principles#arch-model-version-ambiguity)

### modularity

Details

Contracts
[Abstraction Boundary Principle](23-Ontology.Algorithms#algo-abstraction-boundary-principle), [Adaptive Phase Boundary](23-Ontology.Algorithms#algo-adaptive-phase-boundary), [Agent Document Responsibility](23-Ontology.Algorithms#algo-agent-document-responsibility), [Agent Sequence Definition](23-Ontology.Algorithms#algo-agent-sequence-definition), [Anti-Pattern Propagation Kernel](23-Ontology.Algorithms#algo-anti-pattern-propagation-kernel), [Architectural Contract Algebra](23-Ontology.Algorithms#algo-architectural-contract-algebra), [Architectural Style Boundary](23-Ontology.Algorithms#algo-architectural-style-boundary), [Architectural Style Selection](23-Ontology.Algorithms#algo-architectural-style-selection), [<Architecture Anti-Pattern>](23-Ontology.Algorithms#algo-architecture-anti-pattern), [Architecture Compliance Targeting](23-Ontology.Algorithms#algo-architecture-compliance-targeting), [Assembly Composition](23-Ontology.Algorithms#algo-assembly-composition), [Base-Class Candidate Selection](23-Ontology.Algorithms#algo-base-class-candidate-selection), [Base Schematic Composition](23-Ontology.Algorithms#algo-base-schematic-composition), [Canonical Data](23-Ontology.Algorithms#algo-canonical-data), [Cascade Layer Partition](23-Ontology.Algorithms#algo-cascade-layer-partition), [Centralized Reference Resolver](23-Ontology.Algorithms#algo-centralized-reference-resolver), [Comment Normalization Remediation](23-Ontology.Algorithms#algo-comment-normalization-remediation), [Concrete-vs-Abstract Responsibility Split](23-Ontology.Algorithms#algo-concrete-vs-abstract-responsibility-split), [Construction Boundary](23-Ontology.Algorithms#algo-construction-boundary), [Consumer Config SSOT](23-Ontology.Algorithms#algo-consumer-config-ssot), [Container Reshape](23-Ontology.Algorithms#algo-container-reshape), [Correctness Verification](23-Ontology.Algorithms#algo-correctness-verification), [Coupling Control](23-Ontology.Algorithms#algo-coupling-control), [Custom-Rule Derivation](23-Ontology.Algorithms#algo-custom-rule-derivation), [Defensive String Normalization](23-Ontology.Algorithms#algo-defensive-string-normalization), [Delta Capture](23-Ontology.Algorithms#algo-delta-capture), [Document Truth Alignment](23-Ontology.Algorithms#algo-document-truth-alignment), [DOM Factory Remediation](23-Ontology.Algorithms#algo-dom-factory-remediation), [Domain Boundary](23-Ontology.Algorithms#algo-domain-boundary), [Domain Boundary Governance](23-Ontology.Algorithms#algo-domain-boundary-governance), [Entry Point Migration](23-Ontology.Algorithms#algo-entry-point-migration), [Error Boundary](23-Ontology.Algorithms#algo-error-boundary), [Extension Interface Discovery](23-Ontology.Algorithms#algo-extension-interface-discovery), [File Limit Remediation](23-Ontology.Algorithms#algo-file-limit-remediation), [Fractal Scale Duplication](23-Ontology.Algorithms#algo-fractal-scale-duplication), [Governed Construction Boundary](23-Ontology.Algorithms#algo-governed-construction-boundary), [Handoff Signal](23-Ontology.Algorithms#algo-handoff-signal), [Import Boundary Remediation](23-Ontology.Algorithms#algo-import-boundary-remediation), [Intentional Static Separation](23-Ontology.Algorithms#algo-intentional-static-separation), [Manifest-Driven Documentation](23-Ontology.Algorithms#algo-manifest-driven-documentation), [Modular Boundary Compliance](23-Ontology.Algorithms#algo-modular-boundary-compliance), [Observability and Auditability](23-Ontology.Algorithms#algo-observability-and-auditability), [PAG Node Decomposition](23-Ontology.Algorithms#algo-pag-node-decomposition), [PAG Handoff Gate](23-Ontology.Algorithms#algo-pag-validation-gate), [Path Role Walk](23-Ontology.Algorithms#algo-path-role-walk), [<Pattern Distillation Concern>](23-Ontology.Algorithms#algo-pattern-distillation-concern), [Pattern Distillation History](23-Ontology.Algorithms#algo-pattern-distillation-history), [Pattern Distiller Kernel](23-Ontology.Algorithms#algo-pattern-distiller-kernel), [Phase Validation Requirement](23-Ontology.Algorithms#algo-phase-validation-requirement), [Planning Stage](23-Ontology.Algorithms#algo-planning-stage), [Profile Compose](23-Ontology.Algorithms#algo-profile-compose), [RAG Knowledge Boundary](23-Ontology.Algorithms#algo-rag-knowledge-boundary), [Relational Graph Duplication](23-Ontology.Algorithms#algo-relational-graph-duplication), [Responsibility Boundary](23-Ontology.Algorithms#algo-responsibility-boundary), [Rollback-Centered Execution](23-Ontology.Algorithms#algo-rollback-centered-execution), [Runtime-Agnostic Adapter Boundary](23-Ontology.Algorithms#algo-runtime-agnostic-adapter-boundary), [Runtime-Neutral Automation Boundary](23-Ontology.Algorithms#algo-runtime-neutral-automation-boundary), [Scope Extraction](23-Ontology.Algorithms#algo-scope-extraction), [Semantic Domain Partitioning](23-Ontology.Algorithms#algo-semantic-domain-partitioning), [Semantic Operation Boundary](23-Ontology.Algorithms#algo-semantic-operation-boundary), [State and Transaction Safety](23-Ontology.Algorithms#algo-state-and-transaction-safety), [Structural Mediation](23-Ontology.Algorithms#algo-structural-mediation), [Task Atomization](23-Ontology.Algorithms#algo-task-atomization), [<Taxonomy Concern>](23-Ontology.Algorithms#algo-taxonomy-concern), [Taxonomy Kernel](23-Ontology.Algorithms#algo-taxonomy-kernel), [Transaction Boundary](23-Ontology.Algorithms#algo-transaction-boundary), [Trust Anchor Declaration](23-Ontology.Algorithms#algo-trust-anchor-declaration), [Universal Architectural Concern Template](23-Ontology.Algorithms#algo-universal-architectural-concern-template), [Validation Strategy Composition](23-Ontology.Algorithms#algo-validation-strategy-composition)

Principles
[Big Ball of Mud](21-Ontology.Principles#arch-big-ball-of-mud), [God Object](21-Ontology.Principles#arch-god-object), [Concrete Coupling](21-Ontology.Principles#arch-concrete-coupling), [Shared Mutable State](21-Ontology.Principles#arch-shared-mutable-state), [Boundary Leakage](21-Ontology.Principles#arch-boundary-leakage), [Distributed Monolith](21-Ontology.Principles#arch-distributed-monolith), [Shotgun Surgery](21-Ontology.Principles#arch-shotgun-surgery), [Divergent Change](21-Ontology.Principles#arch-divergent-change), [Feature Envy](21-Ontology.Principles#arch-feature-envy), [Inappropriate Intimacy](21-Ontology.Principles#arch-inappropriate-intimacy), [Middle Man](21-Ontology.Principles#arch-middle-man), [Long Parameter List](21-Ontology.Principles#arch-long-parameter-list), [Premature Abstraction](21-Ontology.Principles#arch-premature-abstraction), [Temporal Coupling](21-Ontology.Principles#arch-temporal-coupling), [Anemic Domain Model](21-Ontology.Principles#arch-anemic-domain-model), [Utility Dump](21-Ontology.Principles#arch-utility-dump), [Vendor Lock-In Leakage](21-Ontology.Principles#arch-vendor-lock-in-leakage), [Circular Dependency](21-Ontology.Principles#arch-circular-dependency), [Synchronous Chain Trap](21-Ontology.Principles#arch-synchronous-chain-trap), [Chatty Interface](21-Ontology.Principles#arch-chatty-interface), [Secret Sprawl](21-Ontology.Principles#arch-secret-sprawl)

### object creation

Details

Contracts
[Advanced Tool Escalation](23-Ontology.Algorithms#algo-advanced-tool-escalation), [Codebase Pattern Enforcement](23-Ontology.Algorithms#algo-codebase-pattern-enforcement), [Compilation Stage](23-Ontology.Algorithms#algo-compilation-stage), [Construction Boundary](23-Ontology.Algorithms#algo-construction-boundary), [CSS Type-Cascade Kernel](23-Ontology.Algorithms#algo-css-type-cascade-concern), [DOM Factory Remediation](23-Ontology.Algorithms#algo-dom-factory-remediation), [Governed Construction Boundary](23-Ontology.Algorithms#algo-governed-construction-boundary), [Layer Fitness Enforcement](23-Ontology.Algorithms#algo-layer-fitness-enforcement)

Principles
[Long Parameter List](21-Ontology.Principles#arch-long-parameter-list)

### observability traceability

Details

Contracts
[Model Lifecycle Governance](23-Ontology.Algorithms#algo-ai-model-governance), [<Architecture Anti-Pattern>](23-Ontology.Algorithms#algo-architecture-anti-pattern), [<Automation Concern>](23-Ontology.Algorithms#algo-automation-concern), [Causality and Ordering](23-Ontology.Algorithms#algo-causality-and-ordering), [Checklist Output Rendering](23-Ontology.Algorithms#algo-checklist-output-rendering), [Console Usage Remediation](23-Ontology.Algorithms#algo-console-usage-remediation), [Discovery Verification](23-Ontology.Algorithms#algo-discovery-verification), [Dynamic Extension Architecture](23-Ontology.Algorithms#algo-dynamic-extension-architecture), [Event and Messaging Consistency](23-Ontology.Algorithms#algo-event-and-messaging-consistency), [Evidence-Gated Claim Verification](23-Ontology.Algorithms#algo-evidence-gated-claim-verification), [Evidence Grounding Validation](23-Ontology.Algorithms#algo-evidence-grounding-validation), [Extension Point](23-Ontology.Algorithms#algo-extension-point), [Non-Destructive Domain Investigation](23-Ontology.Algorithms#algo-non-destructive-domain-investigation), [Observability and Auditability](23-Ontology.Algorithms#algo-observability-and-auditability), [Observability Trace](23-Ontology.Algorithms#algo-observability-trace), [Plan Phase Verification](23-Ontology.Algorithms#algo-plan-phase-verification), [Recovery Deployment](23-Ontology.Algorithms#algo-recovery-deployment), [Structured Observability Context](23-Ontology.Algorithms#algo-structured-observability-context), [Taxonomy Ledger](23-Ontology.Algorithms#algo-taxonomy-ledger), [Universal Architectural Concern Template](23-Ontology.Algorithms#algo-universal-architectural-concern-template), [Validation Suite Battery](23-Ontology.Algorithms#algo-validation-suite-battery), [Versioned Turn Provenance](23-Ontology.Algorithms#algo-versioned-turn-provenance), [Violation Detection](23-Ontology.Algorithms#algo-violation-detection), [Workflow Coordination Sequence](23-Ontology.Algorithms#algo-workflow-coordination-sequence)

Principles
[Observability Noise](21-Ontology.Principles#arch-observability-noise), [Mock Mirage](21-Ontology.Principles#arch-mock-mirage)

### performance scaling

Details

Contracts
[Adaptive Phase Boundary](23-Ontology.Algorithms#algo-adaptive-phase-boundary), [<Automation Concern>](23-Ontology.Algorithms#algo-automation-concern), [Automation Kernel](23-Ontology.Algorithms#algo-automation-kernel), [Automation Session Report](23-Ontology.Algorithms#algo-automation-session-report), [Breaking Point Calculation](23-Ontology.Algorithms#algo-breaking-point-calculation), [Cross-Cutting Surface Coverage](23-Ontology.Algorithms#algo-cross-cutting-surface-coverage), [Knowledge Capture](23-Ontology.Algorithms#algo-knowledge-capture), [Measured-vs-Estimated Validation](23-Ontology.Algorithms#algo-measured-vs-estimated-validation), [Performance and Scalability](23-Ontology.Algorithms#algo-performance-and-scalability), [Performance-Aware Discovery Design](23-Ontology.Algorithms#algo-performance-aware-discovery-design), [Performance Scaling](23-Ontology.Algorithms#algo-performance-scaling), [Scalability Projection](23-Ontology.Algorithms#algo-scalability-projection), [Semantic Domain Partitioning](23-Ontology.Algorithms#algo-semantic-domain-partitioning), [Token Source-of-Truth](23-Ontology.Algorithms#algo-token-source-of-truth)

Principles
[Feature-Only Design](21-Ontology.Principles#arch-feature-only-design)

### resilience recovery

Details

Contracts
[File Modification Recovery](23-Ontology.Algorithms#algo-agent-workflow-file-modification-recovery), [Streaming Dataflow](23-Ontology.Algorithms#algo-architecture-streaming-dataflow), [<Automation Concern>](23-Ontology.Algorithms#algo-automation-concern), [Automation Kernel](23-Ontology.Algorithms#algo-automation-kernel), [Boundary Reconciliation](23-Ontology.Algorithms#algo-boundary-reconciliation), [Bounded Cascade Termination](23-Ontology.Algorithms#algo-bounded-cascade-termination), [Bounded Repair Loop](23-Ontology.Algorithms#algo-bounded-repair-loop), [Cache Correctness](23-Ontology.Algorithms#algo-cache-correctness), [Capability Degradation](23-Ontology.Algorithms#algo-capability-degradation), [Centralized Reference Resolver](23-Ontology.Algorithms#algo-centralized-reference-resolver), [Cross-Cutting Surface Coverage](23-Ontology.Algorithms#algo-cross-cutting-surface-coverage), [Dynamic Extension Architecture](23-Ontology.Algorithms#algo-dynamic-extension-architecture), [Error Boundary](23-Ontology.Algorithms#algo-error-boundary), [Event and Messaging Consistency](23-Ontology.Algorithms#algo-event-and-messaging-consistency), [Explicit Termination](23-Ontology.Algorithms#algo-explicit-termination), [File Modification Recovery](23-Ontology.Algorithms#algo-file-modification-recovery), [Governed Autonomous Plan Loop](23-Ontology.Algorithms#algo-governed-autonomous-plan-loop), [Idempotent Side Effect](23-Ontology.Algorithms#algo-idempotent-side-effect), [Manual Fallback Preservation](23-Ontology.Algorithms#algo-manual-fallback-preservation), [Orchestrator Action](23-Ontology.Algorithms#algo-orchestrator-action), [Persistence Fork](23-Ontology.Algorithms#algo-persistence-fork), [Recovery Deployment](23-Ontology.Algorithms#algo-recovery-deployment), [Repair Stage](23-Ontology.Algorithms#algo-repair-stage), [Resilience Control](23-Ontology.Algorithms#algo-resilience-control), [Resilience Policy](23-Ontology.Algorithms#algo-resilience-policy), [Rollback-Centered Execution](23-Ontology.Algorithms#algo-rollback-centered-execution), [Severity Failure Routing](23-Ontology.Algorithms#algo-severity-failure-routing), [State and Transaction Safety](23-Ontology.Algorithms#algo-state-and-transaction-safety), [Static-to-Dynamic Readiness](23-Ontology.Algorithms#algo-static-to-dynamic-readiness), [Streaming Dataflow](23-Ontology.Algorithms#algo-streaming-dataflow), [Workflow Creation Kernel](23-Ontology.Algorithms#algo-workflow-creation-kernel), [Workflow Principles Mapping](23-Ontology.Algorithms#algo-workflow-principles-mapping), [Workflow Recovery Loop](23-Ontology.Algorithms#algo-workflow-recovery-loop)

Principles
[Retry Storm](21-Ontology.Principles#arch-retry-storm), [Timeout Omission](21-Ontology.Principles#arch-timeout-omission), [Missing Backpressure](21-Ontology.Principles#arch-missing-backpressure), [Log-as-Control-Flow](21-Ontology.Principles#arch-log-as-control-flow), [Manual Runbook Dependency](21-Ontology.Principles#arch-manual-runbook-dependency)

### runtime extensibility

Details

Contracts
[Agent Creator Kernel](23-Ontology.Algorithms#algo-agent-creator-kernel), [<Agent Generation Concern>](23-Ontology.Algorithms#algo-agent-generation-concern), [Algorithmic Embodiment Validation](23-Ontology.Algorithms#algo-algorithmic-embodiment-validation), [<Automation Concern>](23-Ontology.Algorithms#algo-automation-concern), [Automation Kernel](23-Ontology.Algorithms#algo-automation-kernel), [Automation Opportunity Detection](23-Ontology.Algorithms#algo-automation-opportunity-detection), [Automation Session Report](23-Ontology.Algorithms#algo-automation-session-report), [Cache Invalidation Strategy](23-Ontology.Algorithms#algo-cache-invalidation-strategy), [<Centralization Concern>](23-Ontology.Algorithms#algo-centralization-concern), [Centralization Kernel](23-Ontology.Algorithms#algo-centralization-kernel), [Checklist Creation Kernel](23-Ontology.Algorithms#algo-checklist-creation-kernel), [<Checklist Governance Concern>](23-Ontology.Algorithms#algo-checklist-governance-concern), [Compliance Gap](23-Ontology.Algorithms#algo-compliance-gap), [Composed Turn Contract](23-Ontology.Algorithms#algo-composed-turn-contract), [Context Forking Configuration](23-Ontology.Algorithms#algo-context-forking-configuration), [Context Initialization](23-Ontology.Algorithms#algo-context-initialization), [Convention Strength Analysis](23-Ontology.Algorithms#algo-convention-strength-analysis), [Correctness Verification](23-Ontology.Algorithms#algo-correctness-verification), [Detection Registry](23-Ontology.Algorithms#algo-detection-registry), [DSL Compliance Loading](23-Ontology.Algorithms#algo-dsl-compliance-loading), [Dynamic Discovery Pattern Generation](23-Ontology.Algorithms#algo-dynamic-discovery-pattern-generation), [Dynamic Extension Architecture](23-Ontology.Algorithms#algo-dynamic-extension-architecture), [Dynamic Failure Isolation](23-Ontology.Algorithms#algo-dynamic-failure-isolation), [Enforcement Gate](23-Ontology.Algorithms#algo-enforcement-gate), [Entry Point Migration](23-Ontology.Algorithms#algo-entry-point-migration), [Evidence-Before-Generation](23-Ontology.Algorithms#algo-evidence-before-generation), [Extension Interface Discovery](23-Ontology.Algorithms#algo-extension-interface-discovery), [Extension Point](23-Ontology.Algorithms#algo-extension-point), [Governed Autonomous Plan Loop](23-Ontology.Algorithms#algo-governed-autonomous-plan-loop), [Hybrid Workflow Orchestration](23-Ontology.Algorithms#algo-hybrid-workflow-orchestration), [Intentional Static Separation](23-Ontology.Algorithms#algo-intentional-static-separation), [Iterative Variation Discovery](23-Ontology.Algorithms#algo-iterative-variation-discovery), [Knowledge Documentation Relevance](23-Ontology.Algorithms#algo-knowledge-documentation-relevance), [Measured-vs-Estimated Validation](23-Ontology.Algorithms#algo-measured-vs-estimated-validation), [Migration Action Mapping](23-Ontology.Algorithms#algo-migration-action-mapping), [<Mode-Driven Response Schema>](23-Ontology.Algorithms#algo-mode-driven-response-schema), [Non-Destructive Domain Investigation](23-Ontology.Algorithms#algo-non-destructive-domain-investigation), [PAG Semantic Operation](23-Ontology.Algorithms#algo-pag-tool-invocation), [Pattern Classification](23-Ontology.Algorithms#algo-pattern-classification), [Completion Truthfulness](23-Ontology.Algorithms#algo-pattern-distillation-completion-truthfulness), [Pattern Distiller Kernel](23-Ontology.Algorithms#algo-pattern-distiller-kernel), [Performance-Aware Discovery Design](23-Ontology.Algorithms#algo-performance-aware-discovery-design), [Phase-Separated Execution](23-Ontology.Algorithms#algo-phase-separated-execution), [Protocol Semantic Selection](23-Ontology.Algorithms#algo-protocol-semantic-selection), [Registry Baseline](23-Ontology.Algorithms#algo-registry-baseline), [Registry Regeneration](23-Ontology.Algorithms#algo-registry-regeneration), [Ripple Chain Analysis](23-Ontology.Algorithms#algo-ripple-chain-analysis), [Runtime Discovery](23-Ontology.Algorithms#algo-runtime-discovery), [Runtime Extensibility](23-Ontology.Algorithms#algo-runtime-extensibility), [Runtime-Neutral Automation Boundary](23-Ontology.Algorithms#algo-runtime-neutral-automation-boundary), [Scalability Projection](23-Ontology.Algorithms#algo-scalability-projection), [Self-Description and Discovery](23-Ontology.Algorithms#algo-self-description-and-discovery), [Skeptical Context Acquisition](23-Ontology.Algorithms#algo-skeptical-context-acquisition), [Static-to-Dynamic Readiness](23-Ontology.Algorithms#algo-static-to-dynamic-readiness), [Validator Coverage](23-Ontology.Algorithms#algo-validator-coverage), [Verification Fitness](23-Ontology.Algorithms#algo-verification-fitness), [Workflow Creation Kernel](23-Ontology.Algorithms#algo-workflow-creation-kernel), [<Workflow Orchestration Concern>](23-Ontology.Algorithms#algo-workflow-orchestration-concern), [Workflow Validation Gate](23-Ontology.Algorithms#algo-workflow-validation-gate), [Workspace Configuration Discovery](23-Ontology.Algorithms#algo-workspace-configuration-discovery)

Principles
[Opaque Runtime Behavior](21-Ontology.Principles#arch-opaque-runtime-behavior), [Speculative Generality](21-Ontology.Principles#arch-speculative-generality)

### security governance

Details

Contracts
[Model Lifecycle Governance](23-Ontology.Algorithms#algo-ai-model-governance), [Architectural Contract Kernel](23-Ontology.Algorithms#algo-architectural-contract-kernel), [Architecture Catalog Compiler](23-Ontology.Algorithms#algo-architecture-catalog-compiler), [Architecture Evolution Governance](23-Ontology.Algorithms#algo-architecture-evolution-governance), [Checklist Creation Kernel](23-Ontology.Algorithms#algo-checklist-creation-kernel), [<Checklist Governance Concern>](23-Ontology.Algorithms#algo-checklist-governance-concern), [Conflict and Tension Resolution](23-Ontology.Algorithms#algo-conflict-and-tension-resolution), [Control Plane](23-Ontology.Algorithms#algo-control-plane), [Control Plane Coordination](23-Ontology.Algorithms#algo-control-plane-coordination), [Cross-Cutting Surface Coverage](23-Ontology.Algorithms#algo-cross-cutting-surface-coverage), [Developer Decision Gate](23-Ontology.Algorithms#algo-developer-decision-gate), [Domain Boundary Governance](23-Ontology.Algorithms#algo-domain-boundary-governance), [Error Boundary](23-Ontology.Algorithms#algo-error-boundary), [Governance Evolution](23-Ontology.Algorithms#algo-governance-evolution), [Governed Autonomous Plan Loop](23-Ontology.Algorithms#algo-governed-autonomous-plan-loop), [<Governed Plan Concern>](23-Ontology.Algorithms#algo-governed-plan-concern), [Loop-Owned Mode Selection](23-Ontology.Algorithms#algo-loop-owned-mode-selection), [Master Architecture Governance Kernel](23-Ontology.Algorithms#algo-master-architecture-governance-kernel), [<Mode-Driven Response Schema>](23-Ontology.Algorithms#algo-mode-driven-response-schema), [Model Architecture Governance](23-Ontology.Algorithms#algo-model-lifecycle-governance), [PAG Invariant Record](23-Ontology.Algorithms#algo-pag-constraint-boundary), [Phase Close Gate](23-Ontology.Algorithms#algo-phase-close-gate), [Plan Phase Verification](23-Ontology.Algorithms#algo-plan-phase-verification), [Quality-Engine Kernel](23-Ontology.Algorithms#algo-quality-engine-concern), [Quality Governance Loop](23-Ontology.Algorithms#algo-quality-governance-loop), [Recursion Control](23-Ontology.Algorithms#algo-recursion-control), [Security Governance](23-Ontology.Algorithms#algo-security-governance), [Security Policy](23-Ontology.Algorithms#algo-security-policy), [Severity Policy](23-Ontology.Algorithms#algo-severity-policy), [Trust Anchor](23-Ontology.Algorithms#algo-trust-anchor), [Version Provenance](23-Ontology.Algorithms#algo-version-provenance)

Principles
[Schema Drift](21-Ontology.Principles#arch-schema-drift), [Manual-Only Governance](21-Ontology.Principles#arch-manual-only-governance), [Fat Controller](21-Ontology.Principles#arch-fat-controller), [Cache Poisoning by Design](21-Ontology.Principles#arch-cache-poisoning-by-design), [Security Theater](21-Ontology.Principles#arch-security-theater), [Authorization Scattering](21-Ontology.Principles#arch-authorization-scattering), [Secret Sprawl](21-Ontology.Principles#arch-secret-sprawl), [Feature-Only Design](21-Ontology.Principles#arch-feature-only-design)

### semantic consistency

Details

Contracts
[Additive Debt Gate](23-Ontology.Algorithms#algo-additive-debt-gate), [Agent Document Responsibility](23-Ontology.Algorithms#algo-agent-document-responsibility), [Anomaly Outlier Detection](23-Ontology.Algorithms#algo-anomaly-outlier-detection), [Anti-Pattern Classification](23-Ontology.Algorithms#algo-anti-pattern-classification), [Anti-Pattern Elimination Verification](23-Ontology.Algorithms#algo-anti-pattern-elimination-verification), [Anti-Pattern Propagation Kernel](23-Ontology.Algorithms#algo-anti-pattern-propagation-kernel), [Architecture Compliance Targeting](23-Ontology.Algorithms#algo-architecture-compliance-targeting), [Streaming Dataflow](23-Ontology.Algorithms#algo-architecture-streaming-dataflow), [Automation Opportunity Detection](23-Ontology.Algorithms#algo-automation-opportunity-detection), [Base-Class Candidate Selection](23-Ontology.Algorithms#algo-base-class-candidate-selection), [Base-Class Compliance Remediation](23-Ontology.Algorithms#algo-base-class-compliance-remediation), [Behavioral Inconsistency](23-Ontology.Algorithms#algo-behavioral-inconsistency), [Behavioral Signature Extraction](23-Ontology.Algorithms#algo-behavioral-signature-extraction), [Cache Invalidation Strategy](23-Ontology.Algorithms#algo-cache-invalidation-strategy), [Canonical Config Resolution](23-Ontology.Algorithms#algo-canonical-config-resolution), [Canonical Data](23-Ontology.Algorithms#algo-canonical-data), [Canonical Semantics](23-Ontology.Algorithms#algo-canonical-semantics), [Canonical Variation Selection](23-Ontology.Algorithms#algo-canonical-variation-selection), [Capability Disclosure](23-Ontology.Algorithms#algo-capability-disclosure), [Causal Wiring Duplication](23-Ontology.Algorithms#algo-causal-wiring-duplication), [<Centralization Concern>](23-Ontology.Algorithms#algo-centralization-concern), [Centralization Kernel](23-Ontology.Algorithms#algo-centralization-kernel), [Centralization Report](23-Ontology.Algorithms#algo-centralization-report), [Centralized Reference Resolver](23-Ontology.Algorithms#algo-centralized-reference-resolver), [Comment Normalization Remediation](23-Ontology.Algorithms#algo-comment-normalization-remediation), [Completion Truthfulness](23-Ontology.Algorithms#algo-completion-truthfulness), [Composed Turn Contract](23-Ontology.Algorithms#algo-composed-turn-contract), [Conceptual Duplication Detection](23-Ontology.Algorithms#algo-conceptual-duplication-detection), [Concern Classification](23-Ontology.Algorithms#algo-concern-classification), [Console Usage Remediation](23-Ontology.Algorithms#algo-console-usage-remediation), [Control Plane](23-Ontology.Algorithms#algo-control-plane), [Control Plane Coordination](23-Ontology.Algorithms#algo-control-plane-coordination), [Creation History Collision](23-Ontology.Algorithms#algo-creation-history-collision), [Cross-Class Pattern Detection](23-Ontology.Algorithms#algo-cross-class-pattern-detection), [Custom Type Registration](23-Ontology.Algorithms#algo-custom-type-registration), [Defensive String Normalization](23-Ontology.Algorithms#algo-defensive-string-normalization), [Distillation Metrics](23-Ontology.Algorithms#algo-distillation-metrics), [Domain Boundary](23-Ontology.Algorithms#algo-domain-boundary), [Domain Cache Validation](23-Ontology.Algorithms#algo-domain-cache-validation), [Entry Point Migration](23-Ontology.Algorithms#algo-entry-point-migration), [Existing Pattern Extraction](23-Ontology.Algorithms#algo-existing-pattern-extraction), [Existing Solution Conflict](23-Ontology.Algorithms#algo-existing-solution-conflict), [Idempotent Side Effect](23-Ontology.Algorithms#algo-idempotent-side-effect), [Intent & Directionality Normalization](23-Ontology.Algorithms#algo-intent-directionality-normalization), [Interface Contract](23-Ontology.Algorithms#algo-interface-contract), [Iterative Variation Discovery](23-Ontology.Algorithms#algo-iterative-variation-discovery), [Measurement Normalization](23-Ontology.Algorithms#algo-measurement-normalization), [<Mode-Driven Response Schema>](23-Ontology.Algorithms#algo-mode-driven-response-schema), [Name Projection](23-Ontology.Algorithms#algo-name-projection), [PAG Ambiguity Reduction](23-Ontology.Algorithms#algo-pag-ambiguity-reduction), [PAG Document Declaration](23-Ontology.Algorithms#algo-pag-document-declaration), [<PAG Instruction Concern>](23-Ontology.Algorithms#algo-pag-instruction-concern), [PAG Keyword Ontology](23-Ontology.Algorithms#algo-pag-keyword-ontology), [Path Role Walk](23-Ontology.Algorithms#algo-path-role-walk), [Pattern Classification](23-Ontology.Algorithms#algo-pattern-classification), [Completion Truthfulness](23-Ontology.Algorithms#algo-pattern-distillation-completion-truthfulness), [<Pattern Distillation Concern>](23-Ontology.Algorithms#algo-pattern-distillation-concern), [Pattern Distiller Kernel](23-Ontology.Algorithms#algo-pattern-distiller-kernel), [Pattern-Specific Validation](23-Ontology.Algorithms#algo-pattern-specific-validation), [Persistence Fork](23-Ontology.Algorithms#algo-persistence-fork), [Portable Contract Composition](23-Ontology.Algorithms#algo-portable-contract-composition), [Protocol Semantic Selection](23-Ontology.Algorithms#algo-protocol-semantic-selection), [Quality-Engine Kernel](23-Ontology.Algorithms#algo-quality-engine-concern), [Quality Governance Loop](23-Ontology.Algorithms#algo-quality-governance-loop), [Refactor Intent Classification](23-Ontology.Algorithms#algo-refactor-intent-classification), [Replacement Refactor](23-Ontology.Algorithms#algo-replacement-refactor), [Runtime-Agnostic Adapter Boundary](23-Ontology.Algorithms#algo-runtime-agnostic-adapter-boundary), [Runtime-Neutral Automation Boundary](23-Ontology.Algorithms#algo-runtime-neutral-automation-boundary), [Seed Composition](23-Ontology.Algorithms#algo-seed-composition), [Semantic Compliance Validation](23-Ontology.Algorithms#algo-semantic-compliance-validation), [Semantic Debt Policy](23-Ontology.Algorithms#algo-semantic-debt-policy), [Semantic Domain Partitioning](23-Ontology.Algorithms#algo-semantic-domain-partitioning), [Semantic Operation Boundary](23-Ontology.Algorithms#algo-semantic-operation-boundary), [Sequential Chain Duplication](23-Ontology.Algorithms#algo-sequential-chain-duplication), [Shared Document Workspace](23-Ontology.Algorithms#algo-shared-document-workspace), [Stage Ordering](23-Ontology.Algorithms#algo-stage-ordering), [Surface Grid Walk](23-Ontology.Algorithms#algo-surface-grid-walk), [Taxonomy Completion](23-Ontology.Algorithms#algo-taxonomy-completion), [<Taxonomy Concern>](23-Ontology.Algorithms#algo-taxonomy-concern), [Taxonomy Jurisdiction](23-Ontology.Algorithms#algo-taxonomy-jurisdiction), [Taxonomy Kernel](23-Ontology.Algorithms#algo-taxonomy-kernel), [Template Method Lifecycle](23-Ontology.Algorithms#algo-template-method-lifecycle), [Temporal Coupling Detection](23-Ontology.Algorithms#algo-temporal-coupling-detection), [<Test Coverage Concern>](23-Ontology.Algorithms#algo-test-coverage-concern), [Test Coverage Kernel](23-Ontology.Algorithms#algo-test-coverage-kernel), [Token Source-of-Truth](23-Ontology.Algorithms#algo-token-source-of-truth), [Transaction Boundary](23-Ontology.Algorithms#algo-transaction-boundary), [Type-Migration Centralization](23-Ontology.Algorithms#algo-type-migration-centralization), [Validation Stage](23-Ontology.Algorithms#algo-validation-stage), [Violation Classification](23-Ontology.Algorithms#algo-violation-classification), [Vocabulary Admission Gate](23-Ontology.Algorithms#algo-vocabulary-admission-gate), [Workflow Coordination Sequence](23-Ontology.Algorithms#algo-workflow-coordination-sequence), [Workspace Configuration Discovery](23-Ontology.Algorithms#algo-workspace-configuration-discovery), [Zero-Duplication Verification](23-Ontology.Algorithms#algo-zero-duplication-verification)

Principles
[God Object](21-Ontology.Principles#arch-god-object), [Hardcoded Configuration](21-Ontology.Principles#arch-hardcoded-configuration), [Null Semantics Drift](21-Ontology.Principles#arch-null-semantics-drift), [Anemic Domain Model](21-Ontology.Principles#arch-anemic-domain-model), [Flaky Test Normalization](21-Ontology.Principles#arch-flaky-test-normalization)

### state transaction

Details

Contracts
[File Modification Recovery](23-Ontology.Algorithms#algo-agent-workflow-file-modification-recovery), [Atomic Refactor Phase](23-Ontology.Algorithms#algo-atomic-refactor-phase), [Automation Operation Mode](23-Ontology.Algorithms#algo-automation-operation-mode), [Context Forking Configuration](23-Ontology.Algorithms#algo-context-forking-configuration), [Custom-Rule Derivation](23-Ontology.Algorithms#algo-custom-rule-derivation), [Early Success Exit](23-Ontology.Algorithms#algo-early-success-exit), [Event and Messaging Consistency](23-Ontology.Algorithms#algo-event-and-messaging-consistency), [File Modification Recovery](23-Ontology.Algorithms#algo-file-modification-recovery), [Governed Autonomous Plan Loop](23-Ontology.Algorithms#algo-governed-autonomous-plan-loop), [<Governed Plan Concern>](23-Ontology.Algorithms#algo-governed-plan-concern), [Hybrid Workflow Orchestration](23-Ontology.Algorithms#algo-hybrid-workflow-orchestration), [Idempotent Merge](23-Ontology.Algorithms#algo-idempotent-merge), [Idempotent Side Effect](23-Ontology.Algorithms#algo-idempotent-side-effect), [<Living Accumulation Concern>](23-Ontology.Algorithms#algo-living-accumulation-concern), [Living Plan State](23-Ontology.Algorithms#algo-living-plan-state), [Loop-Owned Mode Selection](23-Ontology.Algorithms#algo-loop-owned-mode-selection), [Non-Destructive Domain Investigation](23-Ontology.Algorithms#algo-non-destructive-domain-investigation), [Operation Mode Gating](23-Ontology.Algorithms#algo-operation-mode-gating), [Orchestrator Action](23-Ontology.Algorithms#algo-orchestrator-action), [<Pattern Distillation Concern>](23-Ontology.Algorithms#algo-pattern-distillation-concern), [Phase Close Gate](23-Ontology.Algorithms#algo-phase-close-gate), [Phase-Separated Execution](23-Ontology.Algorithms#algo-phase-separated-execution), [Replacement Safety](23-Ontology.Algorithms#algo-replacement-safety), [Resilience Policy](23-Ontology.Algorithms#algo-resilience-policy), [Rollback-Centered Execution](23-Ontology.Algorithms#algo-rollback-centered-execution), [Sequential Agent Execution](23-Ontology.Algorithms#algo-sequential-agent-execution), [State and Transaction Safety](23-Ontology.Algorithms#algo-state-and-transaction-safety), [Transaction Boundary](23-Ontology.Algorithms#algo-transaction-boundary), [Versioned Turn Provenance](23-Ontology.Algorithms#algo-versioned-turn-provenance), [Workflow Creation Kernel](23-Ontology.Algorithms#algo-workflow-creation-kernel), [<Workflow Orchestration Concern>](23-Ontology.Algorithms#algo-workflow-orchestration-concern), [Workflow Principles Mapping](23-Ontology.Algorithms#algo-workflow-principles-mapping), [Workflow Recovery Loop](23-Ontology.Algorithms#algo-workflow-recovery-loop)

Principles
[Big Ball of Mud](21-Ontology.Principles#arch-big-ball-of-mud), [Hardcoded Configuration](21-Ontology.Principles#arch-hardcoded-configuration), [Shared Mutable State](21-Ontology.Principles#arch-shared-mutable-state), [Distributed Monolith](21-Ontology.Principles#arch-distributed-monolith), [Ambient Context](21-Ontology.Principles#arch-ambient-context), [Transaction Script Sprawl](21-Ontology.Principles#arch-transaction-script-sprawl), [Lost Update](21-Ontology.Principles#arch-lost-update), [Big-Bang Release](21-Ontology.Principles#arch-big-bang-release)

### streaming dataflow

Details

Contracts
[Architecture Fitness Function Generation](23-Ontology.Algorithms#algo-architecture-fitness-function-generation), [Streaming Dataflow](23-Ontology.Algorithms#algo-architecture-streaming-dataflow), [Automation Kernel](23-Ontology.Algorithms#algo-automation-kernel), [Backup-Verified Migration](23-Ontology.Algorithms#algo-backup-verified-migration), [<Living Accumulation Concern>](23-Ontology.Algorithms#algo-living-accumulation-concern), [Rollback-Centered Execution](23-Ontology.Algorithms#algo-rollback-centered-execution), [Streaming Dataflow](23-Ontology.Algorithms#algo-streaming-dataflow)

Principles
none

## The layer topology

The layer topology holds the four core layers, the domains beneath them, the cross-cutting domains and the edges that join them. Every layer is an algorithm contract, and each record names the categories of principle and term that belong to it. Why a layer grouping exists beside the topical one is described in [the canon is grouped twice](16-Architecture.Principles#the-canon-is-grouped-twice) on the architecture page.

Relations diagram

The layer topology.

```mermaid
flowchart TB
n_layer_atomic_boundary["Atomic Boundary"]
n_layer_causality_core["Causality Core"]
n_layer_computation_core["Computation Core"]
n_layer_contracts_core["Contracts Core"]
n_layer_correctness_core["Correctness Core"]
n_layer_declarative_core["Declarative Core"]
n_layer_design_patterns_core["Design Patterns Core"]
n_layer_domain_modeling["Domain Modeling"]
n_layer_enforcement_core["Enforcement Core"]
n_layer_evolution_principles["Evolution Principles"]
n_layer_execution_core["Execution Core"]
n_layer_extensibility_core["Extensibility Core"]
n_layer_human_factors["Human Factors"]
n_layer_observability["Observability"]
n_layer_performance_core["Performance Core"]
n_layer_resource_core["Resource Core"]
n_layer_security_core["Security Core"]
n_layer_structural_core["Structural Core"]
n_layer_resource_core -- observe --> n_layer_computation_core
n_layer_computation_core -- feeds --> n_layer_execution_core
n_layer_resource_core -- feeds --> n_layer_execution_core
n_layer_execution_core -- feeds --> n_layer_structural_core
n_layer_structural_core -- feedback --> n_layer_execution_core
n_layer_structural_core -- feeds --> n_layer_human_factors
n_layer_structural_core -- feeds --> n_layer_evolution_principles
n_layer_evolution_principles -- feeds --> n_layer_human_factors
n_layer_correctness_core -- cross-cuts --> n_layer_structural_core
n_layer_security_core -- cross-cuts --> n_layer_structural_core
n_layer_performance_core -- cross-cuts --> n_layer_structural_core
n_layer_contracts_core -- cross-cuts --> n_layer_structural_core
n_layer_causality_core -- cross-cuts --> n_layer_structural_core
n_layer_declarative_core -- cross-cuts --> n_layer_structural_core
n_layer_extensibility_core -- cross-cuts --> n_layer_structural_core
n_layer_observability -- cross-cuts --> n_layer_structural_core
n_layer_enforcement_core -- cross-cuts --> n_layer_structural_core
n_layer_atomic_boundary -- cross-cuts --> n_layer_structural_core
n_layer_domain_modeling -- cross-cuts --> n_layer_structural_core
n_layer_design_patterns_core -- cross-cuts --> n_layer_structural_core
```

### Atomic Boundary

- Contract: [Atomic Boundary](23-Ontology.Algorithms#algo-atomic-boundary)

Details

Member categories
[Transactions / State / Concurrency](21-Ontology.Principles#arch-category-transactions-state-concurrency)

Outgoing edges
cross-cuts → [Structural Core](25-Ontology.Schema#layer-structural-core)

Incoming edges
none

### Causality Core

- Contract: [Causality Core](23-Ontology.Algorithms#algo-causality-core)

Details

Member categories
[Causality / Ordering / Distributed Time](21-Ontology.Principles#arch-category-causality-ordering-distributed-time)

Outgoing edges
cross-cuts → [Structural Core](25-Ontology.Schema#layer-structural-core)

Incoming edges
none

### Computation Core

- Contract: [Computation Core](23-Ontology.Algorithms#algo-computation-core)

Details

Member categories
[Correctness / Determinism / Verification](21-Ontology.Principles#arch-category-correctness-determinism-verification)

Outgoing edges
feeds → [Execution Core](25-Ontology.Schema#layer-execution-core)

Incoming edges
observe → [Resource Core](25-Ontology.Schema#layer-resource-core)

### Contracts Core

- Contract: [Contracts Core](23-Ontology.Algorithms#algo-contracts-core)

Details

Member categories
[Contracts / Interfaces / Compatibility](21-Ontology.Principles#arch-category-contracts-interfaces-compatibility), [Schema / Canonical Data / Semantics](21-Ontology.Principles#arch-category-schema-canonical-data-semantics)

Outgoing edges
cross-cuts → [Structural Core](25-Ontology.Schema#layer-structural-core)

Incoming edges
none

### Correctness Core

- Contract: [Correctness Core](23-Ontology.Algorithms#algo-correctness-core)

Details

Member categories
[Error Handling / Resilience](21-Ontology.Principles#arch-category-error-handling-resilience), [Model Architecture](21-Ontology.Principles#arch-category-model-architecture), [Self-Healing / Recovery / Deployment Safety](21-Ontology.Principles#arch-category-self-healing-recovery-deployment-safety), [Quality Attributes](22-Ontology.Lexicon#lex-category-quality-attributes)

Outgoing edges
cross-cuts → [Structural Core](25-Ontology.Schema#layer-structural-core)

Incoming edges
none

### Declarative Core

- Contract: [Declarative Core](23-Ontology.Algorithms#algo-declarative-core)

Details

Member categories
[Metadata / Self-Description / Declarative Systems](21-Ontology.Principles#arch-category-metadata-self-description-declarative-systems), [Metaprogramming / Language-Oriented Architecture](21-Ontology.Principles#arch-category-metaprogramming-language-oriented-architecture)

Outgoing edges
cross-cuts → [Structural Core](25-Ontology.Schema#layer-structural-core)

Incoming edges
none

### Design Patterns Core

- Contract: [Design Patterns Core](23-Ontology.Algorithms#algo-design-patterns-core)

Details

Member categories
[Behavioral Patterns](21-Ontology.Principles#arch-category-behavioral-patterns), [Creational Patterns](21-Ontology.Principles#arch-category-creational-patterns), [Structural Patterns](21-Ontology.Principles#arch-category-structural-patterns)

Outgoing edges
cross-cuts → [Structural Core](25-Ontology.Schema#layer-structural-core)

Incoming edges
none

### Domain Modeling

- Contract: [Domain Modeling](23-Ontology.Algorithms#algo-domain-modeling)

Details

Member categories
[Domain Architecture](21-Ontology.Principles#arch-category-domain-architecture)

Outgoing edges
cross-cuts → [Structural Core](25-Ontology.Schema#layer-structural-core)

Incoming edges
none

### Enforcement Core

- Contract: [Enforcement Core](23-Ontology.Algorithms#algo-enforcement-core)

Details

Member categories
[anti-patterns](21-Ontology.Principles#arch-category-anti-patterns)

Outgoing edges
cross-cuts → [Structural Core](25-Ontology.Schema#layer-structural-core)

Incoming edges
none

### Evolution Principles

- Contract: [Evolution Principles](23-Ontology.Algorithms#algo-evolution-principles)

Details

Member categories
[Architecture Review / Evolution / Governance Artifacts](21-Ontology.Principles#arch-category-architecture-review-evolution-governance-artifacts), [Architecture Review Evolution Governance](22-Ontology.Lexicon#lex-category-architecture-review-evolution-governance)

Outgoing edges
feeds → [Human Factors](25-Ontology.Schema#layer-human-factors)

Incoming edges
feeds → [Structural Core](25-Ontology.Schema#layer-structural-core)

### Execution Core

- Contract: [Execution Core](23-Ontology.Algorithms#algo-execution-core)

Details

Member categories
[Control / Coordination / Centralization](21-Ontology.Principles#arch-category-control-coordination-centralization), [Event / Messaging / Asynchronous Architecture](21-Ontology.Principles#arch-category-event-messaging-asynchronous-architecture), [Streaming / Pipeline / Dataflow Processing](21-Ontology.Principles#arch-category-streaming-pipeline-dataflow-processing), [Event Messaging Async](22-Ontology.Lexicon#lex-category-event-messaging-async)

Outgoing edges
feeds → [Structural Core](25-Ontology.Schema#layer-structural-core)

Incoming edges
feeds → [Computation Core](25-Ontology.Schema#layer-computation-core), feeds → [Resource Core](25-Ontology.Schema#layer-resource-core), feedback → [Structural Core](25-Ontology.Schema#layer-structural-core)

### Extensibility Core

- Contract: [Extensibility Core](23-Ontology.Algorithms#algo-extensibility-core)

Details

Member categories
[Plugin / Extensibility / IoC](21-Ontology.Principles#arch-category-plugin-extensibility-ioc), [Runtime Discovery / Dynamic Binding](21-Ontology.Principles#arch-category-runtime-discovery-dynamic-binding)

Outgoing edges
cross-cuts → [Structural Core](25-Ontology.Schema#layer-structural-core)

Incoming edges
none

### Human Factors

- Contract: [Human Factors](23-Ontology.Algorithms#algo-human-factors)

Details

Member categories
none

Outgoing edges
none

Incoming edges
feeds → [Structural Core](25-Ontology.Schema#layer-structural-core), feeds → [Evolution Principles](25-Ontology.Schema#layer-evolution-principles)

### Observability

- Contract: [Observability](23-Ontology.Algorithms#algo-observability)

Details

Member categories
[Observability / Auditability / Traceability](21-Ontology.Principles#arch-category-observability-auditability-traceability)

Outgoing edges
cross-cuts → [Structural Core](25-Ontology.Schema#layer-structural-core)

Incoming edges
none

### Performance Core

- Contract: [Performance Core](23-Ontology.Algorithms#algo-performance-core)

Details

Member categories
[Scalability / Performance / Optimization](21-Ontology.Principles#arch-category-scalability-performance-optimization)

Outgoing edges
cross-cuts → [Structural Core](25-Ontology.Schema#layer-structural-core)

Incoming edges
none

### Resource Core

- Contract: [Resource Core](23-Ontology.Algorithms#algo-resource-core)

Details

Member categories
[Portability / Infrastructure / Deployment](21-Ontology.Principles#arch-category-portability-infrastructure-deployment)

Outgoing edges
observe → [Computation Core](25-Ontology.Schema#layer-computation-core), feeds → [Execution Core](25-Ontology.Schema#layer-execution-core)

Incoming edges
none

### Security Core

- Contract: [Security Core](23-Ontology.Algorithms#algo-security-core)

Details

Member categories
[Security / Privacy / Compliance / Governance](21-Ontology.Principles#arch-category-security-privacy-compliance-governance), [Security Privacy Compliance](22-Ontology.Lexicon#lex-category-security-privacy-compliance)

Outgoing edges
cross-cuts → [Structural Core](25-Ontology.Schema#layer-structural-core)

Incoming edges
none

### Structural Core

- Contract: [Structural Core](23-Ontology.Algorithms#algo-structural-core)

Details

Member categories
[Codebase / System Architecture Styles](21-Ontology.Principles#arch-category-codebase-system-architecture-styles), [Core Modular Design](21-Ontology.Principles#arch-category-core-modular-design), [SOLID / Object-Oriented Design](21-Ontology.Principles#arch-category-solid-object-oriented-design), [Taxonomy / Classification / Naming](21-Ontology.Principles#arch-category-taxonomy-classification-naming), [Core Vocabulary](22-Ontology.Lexicon#lex-category-core-vocabulary)

Outgoing edges
feedback → [Execution Core](25-Ontology.Schema#layer-execution-core), feeds → [Human Factors](25-Ontology.Schema#layer-human-factors), feeds → [Evolution Principles](25-Ontology.Schema#layer-evolution-principles)

Incoming edges
feeds → [Execution Core](25-Ontology.Schema#layer-execution-core), cross-cuts → [Correctness Core](25-Ontology.Schema#layer-correctness-core), cross-cuts → [Security Core](25-Ontology.Schema#layer-security-core), cross-cuts → [Performance Core](25-Ontology.Schema#layer-performance-core), cross-cuts → [Contracts Core](25-Ontology.Schema#layer-contracts-core), cross-cuts → [Causality Core](25-Ontology.Schema#layer-causality-core), cross-cuts → [Declarative Core](25-Ontology.Schema#layer-declarative-core), cross-cuts → [Extensibility Core](25-Ontology.Schema#layer-extensibility-core), cross-cuts → [Observability](25-Ontology.Schema#layer-observability), cross-cuts → [Enforcement Core](25-Ontology.Schema#layer-enforcement-core), cross-cuts → [Atomic Boundary](25-Ontology.Schema#layer-atomic-boundary), cross-cuts → [Domain Modeling](25-Ontology.Schema#layer-domain-modeling), cross-cuts → [Design Patterns Core](25-Ontology.Schema#layer-design-patterns-core)

## The membership

Every category of principle and term is listed with the layer it belongs to.

### anti-patterns

Details

[anti-patterns](21-Ontology.Principles#arch-category-anti-patterns) · [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

### Architecture Review / Evolution / Governance Artifacts

Details

[Architecture Review / Evolution / Governance Artifacts](21-Ontology.Principles#arch-category-architecture-review-evolution-governance-artifacts) · [Evolution Principles](25-Ontology.Schema#layer-evolution-principles)

### Behavioral Patterns

Details

[Behavioral Patterns](21-Ontology.Principles#arch-category-behavioral-patterns) · [Design Patterns Core](25-Ontology.Schema#layer-design-patterns-core)

### Causality / Ordering / Distributed Time

Details

[Causality / Ordering / Distributed Time](21-Ontology.Principles#arch-category-causality-ordering-distributed-time) · [Causality Core](25-Ontology.Schema#layer-causality-core)

### Codebase / System Architecture Styles

Details

[Codebase / System Architecture Styles](21-Ontology.Principles#arch-category-codebase-system-architecture-styles) · [Structural Core](25-Ontology.Schema#layer-structural-core)

### Contracts / Interfaces / Compatibility

Details

[Contracts / Interfaces / Compatibility](21-Ontology.Principles#arch-category-contracts-interfaces-compatibility) · [Contracts Core](25-Ontology.Schema#layer-contracts-core)

### Control / Coordination / Centralization

Details

[Control / Coordination / Centralization](21-Ontology.Principles#arch-category-control-coordination-centralization) · [Execution Core](25-Ontology.Schema#layer-execution-core)

### Core Modular Design

Details

[Core Modular Design](21-Ontology.Principles#arch-category-core-modular-design) · [Structural Core](25-Ontology.Schema#layer-structural-core)

### Correctness / Determinism / Verification

Details

[Correctness / Determinism / Verification](21-Ontology.Principles#arch-category-correctness-determinism-verification) · [Computation Core](25-Ontology.Schema#layer-computation-core)

### Creational Patterns

Details

[Creational Patterns](21-Ontology.Principles#arch-category-creational-patterns) · [Design Patterns Core](25-Ontology.Schema#layer-design-patterns-core)

### Domain Architecture

Details

[Domain Architecture](21-Ontology.Principles#arch-category-domain-architecture) · [Domain Modeling](25-Ontology.Schema#layer-domain-modeling)

### Error Handling / Resilience

Details

[Error Handling / Resilience](21-Ontology.Principles#arch-category-error-handling-resilience) · [Correctness Core](25-Ontology.Schema#layer-correctness-core)

### Event / Messaging / Asynchronous Architecture

Details

[Event / Messaging / Asynchronous Architecture](21-Ontology.Principles#arch-category-event-messaging-asynchronous-architecture) · [Execution Core](25-Ontology.Schema#layer-execution-core)

### Metadata / Self-Description / Declarative Systems

Details

[Metadata / Self-Description / Declarative Systems](21-Ontology.Principles#arch-category-metadata-self-description-declarative-systems) · [Declarative Core](25-Ontology.Schema#layer-declarative-core)

### Metaprogramming / Language-Oriented Architecture

Details

[Metaprogramming / Language-Oriented Architecture](21-Ontology.Principles#arch-category-metaprogramming-language-oriented-architecture) · [Declarative Core](25-Ontology.Schema#layer-declarative-core)

### Model Architecture

Details

[Model Architecture](21-Ontology.Principles#arch-category-model-architecture) · [Correctness Core](25-Ontology.Schema#layer-correctness-core)

### Observability / Auditability / Traceability

Details

[Observability / Auditability / Traceability](21-Ontology.Principles#arch-category-observability-auditability-traceability) · [Observability](25-Ontology.Schema#layer-observability)

### Plugin / Extensibility / IoC

Details

[Plugin / Extensibility / IoC](21-Ontology.Principles#arch-category-plugin-extensibility-ioc) · [Extensibility Core](25-Ontology.Schema#layer-extensibility-core)

### Portability / Infrastructure / Deployment

Details

[Portability / Infrastructure / Deployment](21-Ontology.Principles#arch-category-portability-infrastructure-deployment) · [Resource Core](25-Ontology.Schema#layer-resource-core)

### Runtime Discovery / Dynamic Binding

Details

[Runtime Discovery / Dynamic Binding](21-Ontology.Principles#arch-category-runtime-discovery-dynamic-binding) · [Extensibility Core](25-Ontology.Schema#layer-extensibility-core)

### Scalability / Performance / Optimization

Details

[Scalability / Performance / Optimization](21-Ontology.Principles#arch-category-scalability-performance-optimization) · [Performance Core](25-Ontology.Schema#layer-performance-core)

### Schema / Canonical Data / Semantics

Details

[Schema / Canonical Data / Semantics](21-Ontology.Principles#arch-category-schema-canonical-data-semantics) · [Contracts Core](25-Ontology.Schema#layer-contracts-core)

### Security / Privacy / Compliance / Governance

Details

[Security / Privacy / Compliance / Governance](21-Ontology.Principles#arch-category-security-privacy-compliance-governance) · [Security Core](25-Ontology.Schema#layer-security-core)

### Self-Healing / Recovery / Deployment Safety

Details

[Self-Healing / Recovery / Deployment Safety](21-Ontology.Principles#arch-category-self-healing-recovery-deployment-safety) · [Correctness Core](25-Ontology.Schema#layer-correctness-core)

### SOLID / Object-Oriented Design

Details

[SOLID / Object-Oriented Design](21-Ontology.Principles#arch-category-solid-object-oriented-design) · [Structural Core](25-Ontology.Schema#layer-structural-core)

### Streaming / Pipeline / Dataflow Processing

Details

[Streaming / Pipeline / Dataflow Processing](21-Ontology.Principles#arch-category-streaming-pipeline-dataflow-processing) · [Execution Core](25-Ontology.Schema#layer-execution-core)

### Structural Patterns

Details

[Structural Patterns](21-Ontology.Principles#arch-category-structural-patterns) · [Design Patterns Core](25-Ontology.Schema#layer-design-patterns-core)

### Taxonomy / Classification / Naming

Details

[Taxonomy / Classification / Naming](21-Ontology.Principles#arch-category-taxonomy-classification-naming) · [Structural Core](25-Ontology.Schema#layer-structural-core)

### Transactions / State / Concurrency

Details

[Transactions / State / Concurrency](21-Ontology.Principles#arch-category-transactions-state-concurrency) · [Atomic Boundary](25-Ontology.Schema#layer-atomic-boundary)

### Architecture Review Evolution Governance

Details

[Architecture Review Evolution Governance](22-Ontology.Lexicon#lex-category-architecture-review-evolution-governance) · [Evolution Principles](25-Ontology.Schema#layer-evolution-principles)

### Core Vocabulary

Details

[Core Vocabulary](22-Ontology.Lexicon#lex-category-core-vocabulary) · [Structural Core](25-Ontology.Schema#layer-structural-core)

### Event Messaging Async

Details

[Event Messaging Async](22-Ontology.Lexicon#lex-category-event-messaging-async) · [Execution Core](25-Ontology.Schema#layer-execution-core)

### Quality Attributes

Details

[Quality Attributes](22-Ontology.Lexicon#lex-category-quality-attributes) · [Correctness Core](25-Ontology.Schema#layer-correctness-core)

### Security Privacy Compliance

Details

[Security Privacy Compliance](22-Ontology.Lexicon#lex-category-security-privacy-compliance) · [Security Core](25-Ontology.Schema#layer-security-core)

## The resolutions

Every tension edge in the canon is listed with its resolution, meaning the two records, the mechanism that settles it, the layer each side owns and the rule. An explicit resolution is one the canon states, and the rest are derived from the layers the two sides occupy, by the derivation described in [separate, trade, or mitigate](16-Architecture.Principles#separate-trade-or-mitigate) on the architecture page.

### Do Not Repeat Yourself (DRY) against Locality of Behavior

- Mechanism: mitigation
- Stated by the canon

Details

Scope of the first
[Do Not Repeat Yourself (DRY)](21-Ontology.Principles#arch-duplicate-code) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Scope of the second
[Locality of Behavior](22-Ontology.Lexicon#lex-locality-of-behavior) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Rule
Knowledge that means the same thing, such as a rule, a schema or a single source of truth, is centralized. Code that only looks alike stays local, because abstracting a coincidental similarity produces shared code with no shared meaning.

### Normalization against Query Performance

- Mechanism: scope-separation
- Stated by the canon

Details

Scope of the first
[Normalization](21-Ontology.Principles#arch-normalization) · Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Scope of the second
[Query Performance](22-Ontology.Lexicon#lex-query-performance) · Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Rule
The source of truth is normalized into one canonical store with no duplication. Derived read models, or projections, are denormalized for query performance, and the canonical store never is, so the two live in separate scopes: the system of record and the read projection.

### Normalization against Denormalized Read Models

- Mechanism: scope-separation
- Stated by the canon

Details

Scope of the first
[Normalization](21-Ontology.Principles#arch-normalization) · Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Scope of the second
[Denormalized Read Models](22-Ontology.Lexicon#lex-denormalized-read-models) · Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Rule
The canonical store is normalized, and only the read models rebuilt from it are denormalized. Normalization governs the write model and denormalization governs the read projection, so the two never compete over one store.

### Database Normalization against Read Performance

- Mechanism: scope-separation
- Stated by the canon

Details

Scope of the first
[Database Normalization](21-Ontology.Principles#arch-database-normalization) · Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Scope of the second
[Read Performance](22-Ontology.Lexicon#lex-read-performance) · Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Rule
The canonical schema stays normalized. Read performance comes from derived, denormalized projections rebuilt from it, never from denormalizing the source of truth.

### Assessment against Time Cost

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Assessment](21-Ontology.Principles#arch-assessment) · Layer: [Evolution Principles](25-Ontology.Schema#layer-evolution-principles)

Scope of the second
[Time Cost](22-Ontology.Lexicon#lex-time-cost) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Rule
"assessment" (evolution-principles layer) is traded against "Time Cost" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Time Cost" and choosing an explicit operating point.

### Architecture Review against Delivery Speed

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Architecture Review](21-Ontology.Principles#arch-architecture-review) · Layer: [Evolution Principles](25-Ontology.Schema#layer-evolution-principles)

Scope of the second
[Delivery Speed](22-Ontology.Lexicon#lex-delivery-speed) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Rule
"architecture-review" (evolution-principles layer) is traded against "Delivery Speed" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Delivery Speed" and choosing an explicit operating point.

### Design Review against Iteration Speed

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Design Review](21-Ontology.Principles#arch-design-review) · Layer: [Evolution Principles](25-Ontology.Schema#layer-evolution-principles)

Scope of the second
[Iteration Speed](22-Ontology.Lexicon#lex-iteration-speed) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Rule
"design-review" (evolution-principles layer) is traded against "Iteration Speed" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Iteration Speed" and choosing an explicit operating point.

### Code Review against Throughput

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Code Review](21-Ontology.Principles#arch-code-review) · Layer: [Evolution Principles](25-Ontology.Schema#layer-evolution-principles)

Scope of the second
[Throughput](21-Ontology.Principles#arch-throughput) · Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Rule
"code-review" (evolution-principles layer) is traded against "Throughput" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Throughput" and choosing an explicit operating point.

### Impact Analysis against Analysis Overhead

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Impact Analysis](21-Ontology.Principles#arch-impact-analysis) · Layer: [Evolution Principles](25-Ontology.Schema#layer-evolution-principles)

Scope of the second
[Analysis Overhead](22-Ontology.Lexicon#lex-analysis-overhead) · Layer: [Evolution Principles](25-Ontology.Schema#layer-evolution-principles)

Rule
"impact-analysis" (evolution-principles layer) is traded against "Analysis Overhead" (evolution-principles layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Analysis Overhead" and choosing an explicit operating point.

### Gap Analysis against Time Cost

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Gap Analysis](21-Ontology.Principles#arch-gap-analysis) · Layer: [Evolution Principles](25-Ontology.Schema#layer-evolution-principles)

Scope of the second
[Time Cost](22-Ontology.Lexicon#lex-time-cost) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Rule
"gap-analysis" (evolution-principles layer) is traded against "Time Cost" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Time Cost" and choosing an explicit operating point.

### Fitness Functions against Rule Maintenance

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Fitness Functions](21-Ontology.Principles#arch-fitness-functions) · Layer: [Evolution Principles](25-Ontology.Schema#layer-evolution-principles)

Scope of the second
[Rule Maintenance](22-Ontology.Lexicon#lex-rule-maintenance) · Layer: [Evolution Principles](25-Ontology.Schema#layer-evolution-principles)

Rule
"fitness-functions" (evolution-principles layer) is traded against "Rule Maintenance" (evolution-principles layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Rule Maintenance" and choosing an explicit operating point.

### Quality Attributes against Competing Attributes

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Quality Attributes](21-Ontology.Principles#arch-quality-attributes) · Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Scope of the second
[Competing Attributes](22-Ontology.Lexicon#lex-competing-attributes) · Layer: [Evolution Principles](25-Ontology.Schema#layer-evolution-principles)

Rule
"quality-attributes" (performance-core layer) is traded against "Competing Attributes" (evolution-principles layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Competing Attributes" and choosing an explicit operating point.

### Architecture Decision Records (ADR) against Documentation Maintenance

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Architecture Decision Records (ADR)](21-Ontology.Principles#arch-architecture-decision-records) · Layer: [Evolution Principles](25-Ontology.Schema#layer-evolution-principles)

Scope of the second
[Documentation Maintenance](22-Ontology.Lexicon#lex-documentation-maintenance) · Layer: [Evolution Principles](25-Ontology.Schema#layer-evolution-principles)

Rule
"architecture-decision-records" (evolution-principles layer) is traded against "Documentation Maintenance" (evolution-principles layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Documentation Maintenance" and choosing an explicit operating point.

### Evolutionary Architecture against Governance Discipline

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Evolutionary Architecture](21-Ontology.Principles#arch-evolutionary-architecture) · Layer: [Evolution Principles](25-Ontology.Schema#layer-evolution-principles)

Scope of the second
[Governance Discipline](22-Ontology.Lexicon#lex-governance-discipline) · Layer: [Evolution Principles](25-Ontology.Schema#layer-evolution-principles)

Rule
"evolutionary-architecture" (evolution-principles layer) is traded against "Governance Discipline" (evolution-principles layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Governance Discipline" and choosing an explicit operating point.

### Minimum Viable Architecture against Future Scalability

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Minimum Viable Architecture](21-Ontology.Principles#arch-minimum-viable-architecture) · Layer: [Evolution Principles](25-Ontology.Schema#layer-evolution-principles)

Scope of the second
[Future Scalability](22-Ontology.Lexicon#lex-future-scalability) · Layer: [Evolution Principles](25-Ontology.Schema#layer-evolution-principles)

Rule
"minimum-viable-architecture" (evolution-principles layer) is traded against "Future Scalability" (evolution-principles layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Future Scalability" and choosing an explicit operating point.

### Greenfield Development against Unknown Requirements

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Greenfield Development](21-Ontology.Principles#arch-greenfield-development) · Layer: [Evolution Principles](25-Ontology.Schema#layer-evolution-principles)

Scope of the second
[Unknown Requirements](22-Ontology.Lexicon#lex-unknown-requirements) · Layer: [Evolution Principles](25-Ontology.Schema#layer-evolution-principles)

Rule
"greenfield-development" (evolution-principles layer) is traded against "Unknown Requirements" (evolution-principles layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Unknown Requirements" and choosing an explicit operating point.

### Greenfield Development against Legacy Constraints

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Greenfield Development](21-Ontology.Principles#arch-greenfield-development) · Layer: [Evolution Principles](25-Ontology.Schema#layer-evolution-principles)

Scope of the second
[Legacy Constraints](22-Ontology.Lexicon#lex-legacy-constraints) · Layer: [Evolution Principles](25-Ontology.Schema#layer-evolution-principles)

Rule
"greenfield-development" (evolution-principles layer) is traded against "Legacy Constraints" (evolution-principles layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Legacy Constraints" and choosing an explicit operating point.

### First-Principles Design against Reuse of Established Patterns

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[First-Principles Design](21-Ontology.Principles#arch-first-principles-design) · Layer: [Evolution Principles](25-Ontology.Schema#layer-evolution-principles)

Scope of the second
[Reuse of Established Patterns](22-Ontology.Lexicon#lex-reuse-of-established-patterns) · Layer: [Evolution Principles](25-Ontology.Schema#layer-evolution-principles)

Rule
"first-principles-design" (evolution-principles layer) is traded against "Reuse of Established Patterns" (evolution-principles layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Reuse of Established Patterns" and choosing an explicit operating point.

### Reference Architecture against Team Autonomy

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Reference Architecture](21-Ontology.Principles#arch-reference-architecture) · Layer: [Evolution Principles](25-Ontology.Schema#layer-evolution-principles)

Scope of the second
[Team Autonomy](22-Ontology.Lexicon#lex-team-autonomy) · Layer: [Human Factors](25-Ontology.Schema#layer-human-factors)

Rule
"reference-architecture" (evolution-principles layer) is traded against "Team Autonomy" (human-factors layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Team Autonomy" and choosing an explicit operating point.

### Pattern Consistency against Local Optimization

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Pattern Consistency](21-Ontology.Principles#arch-pattern-consistency) · Layer: [Evolution Principles](25-Ontology.Schema#layer-evolution-principles)

Scope of the second
[Local Optimization](22-Ontology.Lexicon#lex-local-optimization) · Layer: [Evolution Principles](25-Ontology.Schema#layer-evolution-principles)

Rule
"pattern-consistency" (evolution-principles layer) is traded against "Local Optimization" (evolution-principles layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Local Optimization" and choosing an explicit operating point.

### Architectural Consistency against Local Autonomy

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Architectural Consistency](21-Ontology.Principles#arch-architectural-consistency) · Layer: [Evolution Principles](25-Ontology.Schema#layer-evolution-principles)

Scope of the second
[Local Autonomy](22-Ontology.Lexicon#lex-local-autonomy) · Layer: [Evolution Principles](25-Ontology.Schema#layer-evolution-principles)

Rule
"architectural-consistency" (evolution-principles layer) is traded against "Local Autonomy" (evolution-principles layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Local Autonomy" and choosing an explicit operating point.

### Standardization against Innovation/Autonomy

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Standardization](21-Ontology.Principles#arch-standardization) · Layer: [Evolution Principles](25-Ontology.Schema#layer-evolution-principles)

Scope of the second
[Innovation/Autonomy](22-Ontology.Lexicon#lex-innovation-autonomy) · Layer: [Evolution Principles](25-Ontology.Schema#layer-evolution-principles)

Rule
"standardization" (evolution-principles layer) is traded against "Innovation/Autonomy" (evolution-principles layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Innovation/Autonomy" and choosing an explicit operating point.

### Strategy Pattern against Class Count

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Strategy Pattern](21-Ontology.Principles#arch-strategy-pattern) · Layer: [Design Patterns Core](25-Ontology.Schema#layer-design-patterns-core)

Scope of the second
[Class Count](22-Ontology.Lexicon#lex-class-count) · Layer: [Design Patterns Core](25-Ontology.Schema#layer-design-patterns-core)

Rule
"strategy-pattern" (design-patterns-core layer) is traded against "Class Count" (design-patterns-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Class Count" and choosing an explicit operating point.

### Template Method Pattern against Inheritance Coupling

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Template Method Pattern](21-Ontology.Principles#arch-template-method-pattern) · Layer: [Design Patterns Core](25-Ontology.Schema#layer-design-patterns-core)

Scope of the second
[Inheritance Coupling](22-Ontology.Lexicon#lex-inheritance-coupling) · Layer: [Design Patterns Core](25-Ontology.Schema#layer-design-patterns-core)

Rule
"template-method-pattern" (design-patterns-core layer) is traded against "Inheritance Coupling" (design-patterns-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Inheritance Coupling" and choosing an explicit operating point.

### Observer Pattern against Ordering

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Observer Pattern](21-Ontology.Principles#arch-observer-pattern) · Layer: [Design Patterns Core](25-Ontology.Schema#layer-design-patterns-core)

Scope of the second
[Ordering](22-Ontology.Lexicon#lex-ordering) · Layer: [Causality Core](25-Ontology.Schema#layer-causality-core)

Rule
"observer-pattern" (design-patterns-core layer) is traded against "Ordering" (causality-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Ordering" and choosing an explicit operating point.

### Observer Pattern against Debuggability

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Observer Pattern](21-Ontology.Principles#arch-observer-pattern) · Layer: [Design Patterns Core](25-Ontology.Schema#layer-design-patterns-core)

Scope of the second
[Debuggability](22-Ontology.Lexicon#lex-debuggability) · Layer: [Observability](25-Ontology.Schema#layer-observability)

Rule
"observer-pattern" (design-patterns-core layer) is traded against "Debuggability" (observability layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Debuggability" and choosing an explicit operating point.

### Mediator Pattern against Mediator God Object

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Mediator Pattern](21-Ontology.Principles#arch-mediator-pattern) · Layer: [Design Patterns Core](25-Ontology.Schema#layer-design-patterns-core)

Scope of the second
[Mediator God Object](22-Ontology.Lexicon#lex-mediator-god-object) · Layer: [Design Patterns Core](25-Ontology.Schema#layer-design-patterns-core)

Rule
"mediator-pattern" (design-patterns-core layer) is traded against "Mediator God Object" (design-patterns-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Mediator God Object" and choosing an explicit operating point.

### Command Pattern against Simplicity

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Command Pattern](21-Ontology.Principles#arch-command-pattern) · Layer: [Design Patterns Core](25-Ontology.Schema#layer-design-patterns-core)

Scope of the second
[Simplicity](22-Ontology.Lexicon#lex-simplicity) · Layer: [Human Factors](25-Ontology.Schema#layer-human-factors)

Rule
"command-pattern" (design-patterns-core layer) is traded against "Simplicity" (human-factors layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Simplicity" and choosing an explicit operating point.

### State Pattern against Class Proliferation

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[State Pattern](21-Ontology.Principles#arch-state-pattern) · Layer: [Design Patterns Core](25-Ontology.Schema#layer-design-patterns-core)

Scope of the second
[Class Proliferation](22-Ontology.Lexicon#lex-class-proliferation) · Layer: [Design Patterns Core](25-Ontology.Schema#layer-design-patterns-core)

Rule
"state-pattern" (design-patterns-core layer) is traded against "Class Proliferation" (design-patterns-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Class Proliferation" and choosing an explicit operating point.

### Chain of Responsibility Pattern against Traceability

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Chain of Responsibility Pattern](21-Ontology.Principles#arch-chain-of-responsibility-pattern) · Layer: [Design Patterns Core](25-Ontology.Schema#layer-design-patterns-core)

Scope of the second
[Traceability](21-Ontology.Principles#arch-traceability) · Layer: [Observability](25-Ontology.Schema#layer-observability)

Rule
"chain-of-responsibility-pattern" (design-patterns-core layer) is traded against "Traceability" (observability layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Traceability" and choosing an explicit operating point.

### Iterator Pattern against Simplicity

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Iterator Pattern](21-Ontology.Principles#arch-iterator-pattern) · Layer: [Design Patterns Core](25-Ontology.Schema#layer-design-patterns-core)

Scope of the second
[Simplicity](22-Ontology.Lexicon#lex-simplicity) · Layer: [Human Factors](25-Ontology.Schema#layer-human-factors)

Rule
"iterator-pattern" (design-patterns-core layer) is traded against "Simplicity" (human-factors layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Simplicity" and choosing an explicit operating point.

### Visitor Pattern against Element Stability

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Visitor Pattern](21-Ontology.Principles#arch-visitor-pattern) · Layer: [Design Patterns Core](25-Ontology.Schema#layer-design-patterns-core)

Scope of the second
[Element Stability](22-Ontology.Lexicon#lex-element-stability) · Layer: [Design Patterns Core](25-Ontology.Schema#layer-design-patterns-core)

Rule
"visitor-pattern" (design-patterns-core layer) is traded against "Element Stability" (design-patterns-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Element Stability" and choosing an explicit operating point.

### Memento Pattern against Memory Footprint

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Memento Pattern](21-Ontology.Principles#arch-memento-pattern) · Layer: [Design Patterns Core](25-Ontology.Schema#layer-design-patterns-core)

Scope of the second
[Memory Footprint](22-Ontology.Lexicon#lex-memory-footprint) · Layer: [Design Patterns Core](25-Ontology.Schema#layer-design-patterns-core)

Rule
"memento-pattern" (design-patterns-core layer) is traded against "Memory Footprint" (design-patterns-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Memory Footprint" and choosing an explicit operating point.

### Null Object Pattern against Silent No-Op Risk

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Null Object Pattern](21-Ontology.Principles#arch-null-object-pattern) · Layer: [Design Patterns Core](25-Ontology.Schema#layer-design-patterns-core)

Scope of the second
[Silent No-Op Risk](22-Ontology.Lexicon#lex-silent-no-op-risk) · Layer: [Design Patterns Core](25-Ontology.Schema#layer-design-patterns-core)

Rule
"null-object-pattern" (design-patterns-core layer) is traded against "Silent No-Op Risk" (design-patterns-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Silent No-Op Risk" and choosing an explicit operating point.

### Finite State Machine against State Explosion

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Finite State Machine](21-Ontology.Principles#arch-finite-state-machine) · Layer: [Design Patterns Core](25-Ontology.Schema#layer-design-patterns-core)

Scope of the second
[State Explosion](22-Ontology.Lexicon#lex-state-explosion) · Layer: [Design Patterns Core](25-Ontology.Schema#layer-design-patterns-core)

Rule
"finite-state-machine" (design-patterns-core layer) is traded against "State Explosion" (design-patterns-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "State Explosion" and choosing an explicit operating point.

### Statecharts against Tooling Complexity

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Statecharts](21-Ontology.Principles#arch-statecharts) · Layer: [Design Patterns Core](25-Ontology.Schema#layer-design-patterns-core)

Scope of the second
[Tooling Complexity](22-Ontology.Lexicon#lex-tooling-complexity) · Layer: [Human Factors](25-Ontology.Schema#layer-human-factors)

Rule
"statecharts" (design-patterns-core layer) is traded against "Tooling Complexity" (human-factors layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Tooling Complexity" and choosing an explicit operating point.

### Causality against Parallelism

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Causality](21-Ontology.Principles#arch-causality) · Layer: [Causality Core](25-Ontology.Schema#layer-causality-core)

Scope of the second
[Parallelism](21-Ontology.Principles#arch-parallelism) · Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Rule
"causality" (causality-core layer) is traded against "Parallelism" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Parallelism" and choosing an explicit operating point.

### Causal Consistency against Latency/Availability

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Causal Consistency](21-Ontology.Principles#arch-causal-consistency) · Layer: [Causality Core](25-Ontology.Schema#layer-causality-core)

Scope of the second
[Latency/Availability](22-Ontology.Lexicon#lex-latency-availability) · Layer: [Causality Core](25-Ontology.Schema#layer-causality-core)

Rule
"causal-consistency" (causality-core layer) is traded against "Latency/Availability" (causality-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Latency/Availability" and choosing an explicit operating point.

### Happens-Before Relationship against Parallel Execution

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Happens-Before Relationship](21-Ontology.Principles#arch-happens-before-relationship) · Layer: [Causality Core](25-Ontology.Schema#layer-causality-core)

Scope of the second
[Parallel Execution](22-Ontology.Lexicon#lex-parallel-execution) · Layer: [Causality Core](25-Ontology.Schema#layer-causality-core)

Rule
"happens-before-relationship" (causality-core layer) is traded against "Parallel Execution" (causality-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Parallel Execution" and choosing an explicit operating point.

### Event Ordering against Throughput

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Event Ordering](21-Ontology.Principles#arch-event-ordering) · Layer: [Causality Core](25-Ontology.Schema#layer-causality-core)

Scope of the second
[Throughput](21-Ontology.Principles#arch-throughput) · Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Rule
"event-ordering" (causality-core layer) is traded against "Throughput" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Throughput" and choosing an explicit operating point.

### Causal Dependency against Graph Complexity

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Causal Dependency](21-Ontology.Principles#arch-causal-dependency) · Layer: [Causality Core](25-Ontology.Schema#layer-causality-core)

Scope of the second
[Graph Complexity](22-Ontology.Lexicon#lex-graph-complexity) · Layer: [Causality Core](25-Ontology.Schema#layer-causality-core)

Rule
"causal-dependency" (causality-core layer) is traded against "Graph Complexity" (causality-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Graph Complexity" and choosing an explicit operating point.

### Dependency Graph against Dynamic Loading

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Dependency Graph](21-Ontology.Principles#arch-dependency-graph) · Layer: [Causality Core](25-Ontology.Schema#layer-causality-core)

Scope of the second
[Dynamic Loading](22-Ontology.Lexicon#lex-dynamic-loading) · Layer: [Causality Core](25-Ontology.Schema#layer-causality-core)

Rule
"dependency-graph" (causality-core layer) is traded against "Dynamic Loading" (causality-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Dynamic Loading" and choosing an explicit operating point.

### Directed Acyclic Graph (DAG) against Bidirectional Collaboration

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Directed Acyclic Graph (DAG)](21-Ontology.Principles#arch-directed-acyclic-graph) · Layer: [Causality Core](25-Ontology.Schema#layer-causality-core)

Scope of the second
[Bidirectional Collaboration](22-Ontology.Lexicon#lex-bidirectional-collaboration) · Layer: [Causality Core](25-Ontology.Schema#layer-causality-core)

Rule
"directed-acyclic-graph" (causality-core layer) is traded against "Bidirectional Collaboration" (causality-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Bidirectional Collaboration" and choosing an explicit operating point.

### Vector Clocks against Metadata Size

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Vector Clocks](21-Ontology.Principles#arch-vector-clocks) · Layer: [Causality Core](25-Ontology.Schema#layer-causality-core)

Scope of the second
[Metadata Size](22-Ontology.Lexicon#lex-metadata-size) · Layer: [Causality Core](25-Ontology.Schema#layer-causality-core)

Rule
"vector-clocks" (causality-core layer) is traded against "Metadata Size" (causality-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Metadata Size" and choosing an explicit operating point.

### Lamport Clocks against No Concurrent Causality Distinction

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Lamport Clocks](21-Ontology.Principles#arch-lamport-clocks) · Layer: [Causality Core](25-Ontology.Schema#layer-causality-core)

Scope of the second
[No Concurrent Causality Distinction](22-Ontology.Lexicon#lex-no-concurrent-causality-distinction) · Layer: [Causality Core](25-Ontology.Schema#layer-causality-core)

Rule
"lamport-clocks" (causality-core layer) is traded against "No Concurrent Causality Distinction" (causality-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "No Concurrent Causality Distinction" and choosing an explicit operating point.

### Hybrid Logical Clocks against Clock Skew

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Hybrid Logical Clocks](21-Ontology.Principles#arch-hybrid-logical-clocks) · Layer: [Causality Core](25-Ontology.Schema#layer-causality-core)

Scope of the second
[Clock Skew](22-Ontology.Lexicon#lex-clock-skew) · Layer: [Causality Core](25-Ontology.Schema#layer-causality-core)

Rule
"hybrid-logical-clocks" (causality-core layer) is traded against "Clock Skew" (causality-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Clock Skew" and choosing an explicit operating point.

### CRDTs against Metadata Overhead

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[CRDTs](21-Ontology.Principles#arch-crdts) · Layer: [Causality Core](25-Ontology.Schema#layer-causality-core)

Scope of the second
[Metadata Overhead](22-Ontology.Lexicon#lex-metadata-overhead) · Layer: [Causality Core](25-Ontology.Schema#layer-causality-core)

Rule
"crdts" (causality-core layer) is traded against "Metadata Overhead" (causality-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Metadata Overhead" and choosing an explicit operating point.

### CRDTs against Last-Write-Wins Overwrite

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[CRDTs](21-Ontology.Principles#arch-crdts) · Layer: [Causality Core](25-Ontology.Schema#layer-causality-core)

Scope of the second
[Last-Write-Wins Overwrite](22-Ontology.Lexicon#lex-last-write-wins-overwrite) · Layer: [Causality Core](25-Ontology.Schema#layer-causality-core)

Rule
"crdts" (causality-core layer) is traded against "Last-Write-Wins Overwrite" (causality-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Last-Write-Wins Overwrite" and choosing an explicit operating point.

### Total-Order Broadcast against Latency

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Total-Order Broadcast](21-Ontology.Principles#arch-total-order-broadcast) · Layer: [Causality Core](25-Ontology.Schema#layer-causality-core)

Scope of the second
[Latency](21-Ontology.Principles#arch-latency) · Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Rule
"total-order-broadcast" (causality-core layer) is traded against "Latency" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Latency" and choosing an explicit operating point.

### CAP Theorem against Latency

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[CAP Theorem](21-Ontology.Principles#arch-cap-theorem) · Layer: [Causality Core](25-Ontology.Schema#layer-causality-core)

Scope of the second
[Latency](21-Ontology.Principles#arch-latency) · Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Rule
"cap-theorem" (causality-core layer) is traded against "Latency" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Latency" and choosing an explicit operating point.

### PACELC Theorem against Throughput

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[PACELC Theorem](21-Ontology.Principles#arch-pacelc-theorem) · Layer: [Causality Core](25-Ontology.Schema#layer-causality-core)

Scope of the second
[Throughput](21-Ontology.Principles#arch-throughput) · Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Rule
"pacelc-theorem" (causality-core layer) is traded against "Throughput" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Throughput" and choosing an explicit operating point.

### Ports and Adapters Architecture against Boilerplate

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Ports and Adapters Architecture](21-Ontology.Principles#arch-ports-and-adapters-architecture) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Scope of the second
[Boilerplate](22-Ontology.Lexicon#lex-boilerplate) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Rule
"ports-and-adapters-architecture" (structural-core layer) is traded against "Boilerplate" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Boilerplate" and choosing an explicit operating point.

### Hexagonal Architecture against Initial Complexity

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Hexagonal Architecture](21-Ontology.Principles#arch-hexagonal-architecture) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Scope of the second
[Initial Complexity](22-Ontology.Lexicon#lex-initial-complexity) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Rule
"hexagonal-architecture" (structural-core layer) is traded against "Initial Complexity" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Initial Complexity" and choosing an explicit operating point.

### Clean Architecture against Boilerplate

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Clean Architecture](21-Ontology.Principles#arch-clean-architecture) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Scope of the second
[Boilerplate](22-Ontology.Lexicon#lex-boilerplate) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Rule
"clean-architecture" (structural-core layer) is traded against "Boilerplate" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Boilerplate" and choosing an explicit operating point.

### Layered Architecture against Anemic Layers

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Layered Architecture](21-Ontology.Principles#arch-layered-architecture) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Scope of the second
[Anemic Layers](22-Ontology.Lexicon#lex-anemic-layers) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Rule
"layered-architecture" (structural-core layer) is traded against "Anemic Layers" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Anemic Layers" and choosing an explicit operating point.

### Component-Based Architecture against Integration Overhead

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Component-Based Architecture](21-Ontology.Principles#arch-component-based-architecture) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Scope of the second
[Integration Overhead](22-Ontology.Lexicon#lex-integration-overhead) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Rule
"component-based-architecture" (structural-core layer) is traded against "Integration Overhead" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Integration Overhead" and choosing an explicit operating point.

### Package by Feature against Shared Technical Concerns

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Package by Feature](21-Ontology.Principles#arch-package-by-feature) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Scope of the second
[Shared Technical Concerns](22-Ontology.Lexicon#lex-shared-technical-concerns) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Rule
"package-by-feature" (structural-core layer) is traded against "Shared Technical Concerns" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Shared Technical Concerns" and choosing an explicit operating point.

### Microservices against Operational Complexity

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Microservices](21-Ontology.Principles#arch-microservices) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Scope of the second
[Operational Complexity](22-Ontology.Lexicon#lex-operational-complexity) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Rule
"microservices" (structural-core layer) is traded against "Operational Complexity" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Operational Complexity" and choosing an explicit operating point.

### Microservices against Consistency

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Microservices](21-Ontology.Principles#arch-microservices) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Scope of the second
[Consistency](21-Ontology.Principles#arch-consistency) · Layer: [Atomic Boundary](25-Ontology.Schema#layer-atomic-boundary)

Rule
"microservices" (structural-core layer) is traded against "Consistency" (atomic-boundary layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Consistency" and choosing an explicit operating point.

### Monolith Architecture against Team Autonomy

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Monolith Architecture](21-Ontology.Principles#arch-monolith-architecture) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Scope of the second
[Team Autonomy](22-Ontology.Lexicon#lex-team-autonomy) · Layer: [Human Factors](25-Ontology.Schema#layer-human-factors)

Rule
"monolith-architecture" (structural-core layer) is traded against "Team Autonomy" (human-factors layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Team Autonomy" and choosing an explicit operating point.

### Monolith Architecture against Independent Scaling

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Monolith Architecture](21-Ontology.Principles#arch-monolith-architecture) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Scope of the second
[Independent Scaling](22-Ontology.Lexicon#lex-independent-scaling) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Rule
"monolith-architecture" (structural-core layer) is traded against "Independent Scaling" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Independent Scaling" and choosing an explicit operating point.

### Pipes and Filters against End-to-End Traceability

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Pipes and Filters](21-Ontology.Principles#arch-pipes-and-filters) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Scope of the second
[End-to-End Traceability](22-Ontology.Lexicon#lex-end-to-end-traceability) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Rule
"pipes-and-filters" (structural-core layer) is traded against "End-to-End Traceability" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "End-to-End Traceability" and choosing an explicit operating point.

### Service-Oriented Architecture against Operational Overhead

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Service-Oriented Architecture](21-Ontology.Principles#arch-service-oriented-architecture) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Scope of the second
[Operational Overhead](22-Ontology.Lexicon#lex-operational-overhead) · Layer: [Resource Core](25-Ontology.Schema#layer-resource-core)

Rule
"service-oriented-architecture" (structural-core layer) is traded against "Operational Overhead" (resource-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Operational Overhead" and choosing an explicit operating point.

### Space-Based Architecture against Consistency

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Space-Based Architecture](21-Ontology.Principles#arch-space-based-architecture) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Scope of the second
[Consistency](21-Ontology.Principles#arch-consistency) · Layer: [Atomic Boundary](25-Ontology.Schema#layer-atomic-boundary)

Rule
"space-based-architecture" (structural-core layer) is traded against "Consistency" (atomic-boundary layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Consistency" and choosing an explicit operating point.

### Design by Contract against Development Speed

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Design by Contract](21-Ontology.Principles#arch-design-by-contract) · Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Scope of the second
[Development Speed](22-Ontology.Lexicon#lex-development-speed) · Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Rule
"design-by-contract" (contracts-core layer) is traded against "Development Speed" (contracts-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Development Speed" and choosing an explicit operating point.

### Explicit Contracts against Rapid Prototyping

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Explicit Contracts](21-Ontology.Principles#arch-explicit-contracts) · Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Scope of the second
[Rapid Prototyping](22-Ontology.Lexicon#lex-rapid-prototyping) · Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Rule
"explicit-contracts" (contracts-core layer) is traded against "Rapid Prototyping" (contracts-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Rapid Prototyping" and choosing an explicit operating point.

### Stable Interfaces against Evolution Speed

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Stable Interfaces](21-Ontology.Principles#arch-stable-interfaces) · Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Scope of the second
[Evolution Speed](22-Ontology.Lexicon#lex-evolution-speed) · Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Rule
"stable-interfaces" (contracts-core layer) is traded against "Evolution Speed" (contracts-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Evolution Speed" and choosing an explicit operating point.

### Interface-Based Design against Interface Overuse

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Interface-Based Design](21-Ontology.Principles#arch-interface-based-design) · Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Scope of the second
[Interface Overuse](22-Ontology.Lexicon#lex-interface-overuse) · Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Rule
"interface-based-design" (contracts-core layer) is traded against "Interface Overuse" (contracts-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Interface Overuse" and choosing an explicit operating point.

### Contract-First Design against Iteration Speed

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Contract-First Design](21-Ontology.Principles#arch-contract-first-design) · Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Scope of the second
[Iteration Speed](22-Ontology.Lexicon#lex-iteration-speed) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Rule
"contract-first-design" (contracts-core layer) is traded against "Iteration Speed" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Iteration Speed" and choosing an explicit operating point.

### API Contract against Evolution

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[API Contract](21-Ontology.Principles#arch-api-contract) · Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Scope of the second
[Evolution](22-Ontology.Lexicon#lex-evolution) · Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Rule
"api-contract" (contracts-core layer) is traded against "Evolution" (contracts-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Evolution" and choosing an explicit operating point.

### Service Contract against Distributed Evolution

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Service Contract](21-Ontology.Principles#arch-service-contract) · Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Scope of the second
[Distributed Evolution](22-Ontology.Lexicon#lex-distributed-evolution) · Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Rule
"service-contract" (contracts-core layer) is traded against "Distributed Evolution" (contracts-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Distributed Evolution" and choosing an explicit operating point.

### Data Contract against Flexible Ingestion

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Data Contract](21-Ontology.Principles#arch-data-contract) · Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Scope of the second
[Flexible Ingestion](22-Ontology.Lexicon#lex-flexible-ingestion) · Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Rule
"data-contract" (contracts-core layer) is traded against "Flexible Ingestion" (contracts-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Flexible Ingestion" and choosing an explicit operating point.

### Schema Contract against Schema Flexibility

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Schema Contract](21-Ontology.Principles#arch-schema-contract) · Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Scope of the second
[Schema Flexibility](22-Ontology.Lexicon#lex-schema-flexibility) · Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Rule
"schema-contract" (contracts-core layer) is traded against "Schema Flexibility" (contracts-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Schema Flexibility" and choosing an explicit operating point.

### Semantic Contracts against Cross-Domain Translation

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Semantic Contracts](21-Ontology.Principles#arch-semantic-contracts) · Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Scope of the second
[Cross-Domain Translation](22-Ontology.Lexicon#lex-cross-domain-translation) · Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Rule
"semantic-contracts" (contracts-core layer) is traded against "Cross-Domain Translation" (contracts-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Cross-Domain Translation" and choosing an explicit operating point.

### Preconditions against Permissive APIs

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Preconditions](21-Ontology.Principles#arch-preconditions) · Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Scope of the second
[Permissive APIs](22-Ontology.Lexicon#lex-permissive-apis) · Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Rule
"preconditions" (contracts-core layer) is traded against "Permissive APIs" (contracts-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Permissive APIs" and choosing an explicit operating point.

### Postconditions against Runtime Cost

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Postconditions](21-Ontology.Principles#arch-postconditions) · Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Scope of the second
[Runtime Cost](22-Ontology.Lexicon#lex-runtime-cost) · Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Rule
"postconditions" (contracts-core layer) is traded against "Runtime Cost" (contracts-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Runtime Cost" and choosing an explicit operating point.

### Invariants against Flexibility

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Invariants](21-Ontology.Principles#arch-invariants) · Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Scope of the second
[Flexibility](22-Ontology.Lexicon#lex-flexibility) · Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Rule
"invariants" (contracts-core layer) is traded against "Flexibility" (contracts-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Flexibility" and choosing an explicit operating point.

### Backward Compatibility against Cleanup / Simplification

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Backward Compatibility](21-Ontology.Principles#arch-backward-compatibility) · Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Scope of the second
[Cleanup / Simplification](22-Ontology.Lexicon#lex-cleanup-simplification) · Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Rule
"backward-compatibility" (contracts-core layer) is traded against "Cleanup / Simplification" (contracts-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Cleanup / Simplification" and choosing an explicit operating point.

### Forward Compatibility against Strong Validation

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Forward Compatibility](21-Ontology.Principles#arch-forward-compatibility) · Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Scope of the second
[Strong Validation](22-Ontology.Lexicon#lex-strong-validation) · Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Rule
"forward-compatibility" (contracts-core layer) is traded against "Strong Validation" (contracts-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Strong Validation" and choosing an explicit operating point.

### Versioning against Version Sprawl

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Versioning](21-Ontology.Principles#arch-versioning) · Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Scope of the second
[Version Sprawl](22-Ontology.Lexicon#lex-version-sprawl) · Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Rule
"versioning" (contracts-core layer) is traded against "Version Sprawl" (contracts-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Version Sprawl" and choosing an explicit operating point.

### Protocol Compatibility against Protocol Optimization

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Protocol Compatibility](21-Ontology.Principles#arch-protocol-compatibility) · Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Scope of the second
[Protocol Optimization](22-Ontology.Lexicon#lex-protocol-optimization) · Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Rule
"protocol-compatibility" (contracts-core layer) is traded against "Protocol Optimization" (contracts-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Protocol Optimization" and choosing an explicit operating point.

### Interoperability against Domain-Specific Optimization

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Interoperability](21-Ontology.Principles#arch-interoperability) · Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Scope of the second
[Domain-Specific Optimization](22-Ontology.Lexicon#lex-domain-specific-optimization) · Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Rule
"interoperability" (contracts-core layer) is traded against "Domain-Specific Optimization" (contracts-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Domain-Specific Optimization" and choosing an explicit operating point.

### Uniform Interface against Specialized Endpoints

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Uniform Interface](21-Ontology.Principles#arch-uniform-interface) · Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Scope of the second
[Specialized Endpoints](22-Ontology.Lexicon#lex-specialized-endpoints) · Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Rule
"uniform-interface" (contracts-core layer) is traded against "Specialized Endpoints" (contracts-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Specialized Endpoints" and choosing an explicit operating point.

### Consumer-Driven Contracts against Provider Autonomy

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Consumer-Driven Contracts](21-Ontology.Principles#arch-consumer-driven-contracts) · Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Scope of the second
[Provider Autonomy](22-Ontology.Lexicon#lex-provider-autonomy) · Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Rule
"consumer-driven-contracts" (contracts-core layer) is traded against "Provider Autonomy" (contracts-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Provider Autonomy" and choosing an explicit operating point.

### Control Plane against Availability

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Control Plane](21-Ontology.Principles#arch-control-plane) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Scope of the second
[Availability](22-Ontology.Lexicon#lex-availability) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Rule
"control-plane" (execution-core layer) is traded against "Availability" (correctness-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Availability" and choosing an explicit operating point.

### Orchestration against Centralized Coordinator Coupling

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Orchestration](21-Ontology.Principles#arch-orchestration) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Scope of the second
[Centralized Coordinator Coupling](22-Ontology.Lexicon#lex-centralized-coordinator-coupling) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Rule
"orchestration" (execution-core layer) is traded against "Centralized Coordinator Coupling" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Centralized Coordinator Coupling" and choosing an explicit operating point.

### Centralized Configuration against Central Dependency Risk

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Centralized Configuration](21-Ontology.Principles#arch-centralized-configuration) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Scope of the second
[Central Dependency Risk](22-Ontology.Lexicon#lex-central-dependency-risk) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Rule
"centralized-configuration" (execution-core layer) is traded against "Central Dependency Risk" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Central Dependency Risk" and choosing an explicit operating point.

### Centralized Authentication against Identity Provider Availability

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Centralized Authentication](21-Ontology.Principles#arch-centralized-authentication) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Scope of the second
[Identity Provider Availability](22-Ontology.Lexicon#lex-identity-provider-availability) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Rule
"centralized-authentication" (execution-core layer) is traded against "Identity Provider Availability" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Identity Provider Availability" and choosing an explicit operating point.

### Centralized Logging against Cost/Personal Data Exposure

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Centralized Logging](21-Ontology.Principles#arch-centralized-logging) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Scope of the second
[Cost/Personal Data Exposure](22-Ontology.Lexicon#lex-cost-personal-data-exposure) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Rule
"centralized-logging" (execution-core layer) is traded against "Cost/Personal Data Exposure" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Cost/Personal Data Exposure" and choosing an explicit operating point.

### Decentralization against Governance

- Mechanism: scope-separation
- Derived from the layers

Details

Scope of the first
[Decentralization](21-Ontology.Principles#arch-decentralization) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Scope of the second
[Governance](21-Ontology.Principles#arch-governance) · Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Rule
"decentralization" governs the execution-core layer and "Governance" the security-core layer — two principles in different layers; apply each within its own layer instead of trading one off inside the other.

### Decentralization against Consistency

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Decentralization](21-Ontology.Principles#arch-decentralization) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Scope of the second
[Consistency](21-Ontology.Principles#arch-consistency) · Layer: [Atomic Boundary](25-Ontology.Schema#layer-atomic-boundary)

Rule
"decentralization" (execution-core layer) is traded against "Consistency" (atomic-boundary layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Consistency" and choosing an explicit operating point.

### Leader Election against Availability

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Leader Election](21-Ontology.Principles#arch-leader-election) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Scope of the second
[Availability](22-Ontology.Lexicon#lex-availability) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Rule
"leader-election" (execution-core layer) is traded against "Availability" (correctness-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Availability" and choosing an explicit operating point.

### Consensus against Latency

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Consensus](21-Ontology.Principles#arch-consensus) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Scope of the second
[Latency](21-Ontology.Principles#arch-latency) · Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Rule
"consensus" (execution-core layer) is traded against "Latency" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Latency" and choosing an explicit operating point.

### Consensus against Availability

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Consensus](21-Ontology.Principles#arch-consensus) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Scope of the second
[Availability](22-Ontology.Lexicon#lex-availability) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Rule
"consensus" (execution-core layer) is traded against "Availability" (correctness-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Availability" and choosing an explicit operating point.

### Choreography against Traceability

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Choreography](21-Ontology.Principles#arch-choreography) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Scope of the second
[Traceability](21-Ontology.Principles#arch-traceability) · Layer: [Observability](25-Ontology.Schema#layer-observability)

Rule
"choreography" (execution-core layer) is traded against "Traceability" (observability layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Traceability" and choosing an explicit operating point.

### Single Responsibility Principle (SRP) against Excessive Fragmentation

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Single Responsibility Principle (SRP)](21-Ontology.Principles#arch-single-responsibility) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Scope of the second
[Excessive Fragmentation](22-Ontology.Lexicon#lex-excessive-fragmentation) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Rule
"single-responsibility" (structural-core layer) is traded against "Excessive Fragmentation" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Excessive Fragmentation" and choosing an explicit operating point.

### Separation of Concerns against Over-Layering

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Separation of Concerns](21-Ontology.Principles#arch-separation-of-concerns) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Scope of the second
[Over-Layering](22-Ontology.Lexicon#lex-over-layering) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Rule
"separation-of-concerns" (structural-core layer) is traded against "Over-Layering" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Over-Layering" and choosing an explicit operating point.

### Do Not Repeat Yourself (DRY) against Simplicity

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Do Not Repeat Yourself (DRY)](21-Ontology.Principles#arch-duplicate-code) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Scope of the second
[Simplicity](22-Ontology.Lexicon#lex-simplicity) · Layer: [Human Factors](25-Ontology.Schema#layer-human-factors)

Rule
"duplicate-code" (structural-core layer) is traded against "Simplicity" (human-factors layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Simplicity" and choosing an explicit operating point.

### High Cohesion against Over-Specialization

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[High Cohesion](21-Ontology.Principles#arch-high-cohesion) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Scope of the second
[Over-Specialization](22-Ontology.Lexicon#lex-over-specialization) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Rule
"high-cohesion" (structural-core layer) is traded against "Over-Specialization" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Over-Specialization" and choosing an explicit operating point.

### Low Coupling against Runtime Indirection

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Low Coupling](21-Ontology.Principles#arch-low-coupling) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Scope of the second
[Runtime Indirection](22-Ontology.Lexicon#lex-runtime-indirection) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Rule
"low-coupling" (structural-core layer) is traded against "Runtime Indirection" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Runtime Indirection" and choosing an explicit operating point.

### Encapsulation against Debuggability

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Encapsulation](21-Ontology.Principles#arch-encapsulation) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Scope of the second
[Debuggability](22-Ontology.Lexicon#lex-debuggability) · Layer: [Observability](25-Ontology.Schema#layer-observability)

Rule
"encapsulation" (structural-core layer) is traded against "Debuggability" (observability layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Debuggability" and choosing an explicit operating point.

### Information Hiding against Observability

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Information Hiding](21-Ontology.Principles#arch-information-hiding) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Scope of the second
[Observability](21-Ontology.Principles#arch-observability) · Layer: [Observability](25-Ontology.Schema#layer-observability)

Rule
"information-hiding" (structural-core layer) is traded against "Observability" (observability layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Observability" and choosing an explicit operating point.

### Abstraction against Simplicity

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Abstraction](21-Ontology.Principles#arch-abstraction) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Scope of the second
[Simplicity](22-Ontology.Lexicon#lex-simplicity) · Layer: [Human Factors](25-Ontology.Schema#layer-human-factors)

Rule
"abstraction" (structural-core layer) is traded against "Simplicity" (human-factors layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Simplicity" and choosing an explicit operating point.

### Modularity against Cross-Cutting Concerns

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Modularity](21-Ontology.Principles#arch-modularity) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Scope of the second
[Cross-Cutting Concerns](22-Ontology.Lexicon#lex-cross-cutting-concerns) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Rule
"modularity" (structural-core layer) is traded against "Cross-Cutting Concerns" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Cross-Cutting Concerns" and choosing an explicit operating point.

### Composability against Performance Overhead

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Composability](21-Ontology.Principles#arch-composability) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Scope of the second
[Performance Overhead](22-Ontology.Lexicon#lex-performance-overhead) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Rule
"composability" (structural-core layer) is traded against "Performance Overhead" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Performance Overhead" and choosing an explicit operating point.

### Composition Over Inheritance against Simplicity for Trivial Reuse

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Composition Over Inheritance](21-Ontology.Principles#arch-composition-over-inheritance) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Scope of the second
[Simplicity for Trivial Reuse](22-Ontology.Lexicon#lex-simplicity-for-trivial-reuse) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Rule
"composition-over-inheritance" (structural-core layer) is traded against "Simplicity for Trivial Reuse" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Simplicity for Trivial Reuse" and choosing an explicit operating point.

### Reusability against YAGNI

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Reusability](21-Ontology.Principles#arch-reusability) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Scope of the second
[YAGNI](22-Ontology.Lexicon#lex-yagni) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Rule
"reusability" (structural-core layer) is traded against "YAGNI" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "YAGNI" and choosing an explicit operating point.

### Reusability against Over-Generalization

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Reusability](21-Ontology.Principles#arch-reusability) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Scope of the second
[Over-Generalization](22-Ontology.Lexicon#lex-over-generalization) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Rule
"reusability" (structural-core layer) is traded against "Over-Generalization" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Over-Generalization" and choosing an explicit operating point.

### Replaceability against Deep Optimization

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Replaceability](21-Ontology.Principles#arch-replaceability) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Scope of the second
[Deep Optimization](22-Ontology.Lexicon#lex-deep-optimization) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Rule
"replaceability" (structural-core layer) is traded against "Deep Optimization" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Deep Optimization" and choosing an explicit operating point.

### Interchangeability against Specialized Optimization

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Interchangeability](21-Ontology.Principles#arch-interchangeability) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Scope of the second
[Specialized Optimization](22-Ontology.Lexicon#lex-specialized-optimization) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Rule
"interchangeability" (structural-core layer) is traded against "Specialized Optimization" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Specialized Optimization" and choosing an explicit operating point.

### Independence against Coordination Cost

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Independence](21-Ontology.Principles#arch-independence) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Scope of the second
[Coordination Cost](22-Ontology.Lexicon#lex-coordination-cost) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Rule
"independence" (structural-core layer) is traded against "Coordination Cost" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Coordination Cost" and choosing an explicit operating point.

### Autonomy against Governance

- Mechanism: scope-separation
- Derived from the layers

Details

Scope of the first
[Autonomy](21-Ontology.Principles#arch-autonomy) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Scope of the second
[Governance](21-Ontology.Principles#arch-governance) · Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Rule
"autonomy" governs the structural-core layer and "Governance" the security-core layer — two principles in different layers; apply each within its own layer instead of trading one off inside the other.

### Autonomy against Standardization

- Mechanism: scope-separation
- Derived from the layers

Details

Scope of the first
[Autonomy](21-Ontology.Principles#arch-autonomy) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Scope of the second
[Standardization](21-Ontology.Principles#arch-standardization) · Layer: [Evolution Principles](25-Ontology.Schema#layer-evolution-principles)

Rule
"autonomy" governs the structural-core layer and "Standardization" the evolution-principles layer — two principles in different layers; apply each within its own layer instead of trading one off inside the other.

### Determinism against Runtime Adaptivity

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Determinism](21-Ontology.Principles#arch-determinism) · Layer: [Computation Core](25-Ontology.Schema#layer-computation-core)

Scope of the second
[Runtime Adaptivity](22-Ontology.Lexicon#lex-runtime-adaptivity) · Layer: [Computation Core](25-Ontology.Schema#layer-computation-core)

Rule
"determinism" (computation-core layer) is traded against "Runtime Adaptivity" (computation-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Runtime Adaptivity" and choosing an explicit operating point.

### Predictability against Dynamic Runtime Behavior

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Predictability](21-Ontology.Principles#arch-predictability) · Layer: [Computation Core](25-Ontology.Schema#layer-computation-core)

Scope of the second
[Dynamic Runtime Behavior](22-Ontology.Lexicon#lex-dynamic-runtime-behavior) · Layer: [Computation Core](25-Ontology.Schema#layer-computation-core)

Rule
"predictability" (computation-core layer) is traded against "Dynamic Runtime Behavior" (computation-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Dynamic Runtime Behavior" and choosing an explicit operating point.

### Referential Transparency against Stateful IO

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Referential Transparency](21-Ontology.Principles#arch-referential-transparency) · Layer: [Computation Core](25-Ontology.Schema#layer-computation-core)

Scope of the second
[Stateful IO](22-Ontology.Lexicon#lex-stateful-io) · Layer: [Computation Core](25-Ontology.Schema#layer-computation-core)

Rule
"referential-transparency" (computation-core layer) is traded against "Stateful IO" (computation-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Stateful IO" and choosing an explicit operating point.

### Pure Functions against Stateful Operations

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Pure Functions](21-Ontology.Principles#arch-pure-functions) · Layer: [Computation Core](25-Ontology.Schema#layer-computation-core)

Scope of the second
[Stateful Operations](22-Ontology.Lexicon#lex-stateful-operations) · Layer: [Computation Core](25-Ontology.Schema#layer-computation-core)

Rule
"pure-functions" (computation-core layer) is traded against "Stateful Operations" (computation-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Stateful Operations" and choosing an explicit operating point.

### Immutability against Allocation Cost

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Immutability](21-Ontology.Principles#arch-immutability) · Layer: [Computation Core](25-Ontology.Schema#layer-computation-core)

Scope of the second
[Allocation Cost](22-Ontology.Lexicon#lex-allocation-cost) · Layer: [Computation Core](25-Ontology.Schema#layer-computation-core)

Rule
"immutability" (computation-core layer) is traded against "Allocation Cost" (computation-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Allocation Cost" and choosing an explicit operating point.

### Reproducibility against Continuous Updates

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Reproducibility](21-Ontology.Principles#arch-reproducibility) · Layer: [Computation Core](25-Ontology.Schema#layer-computation-core)

Scope of the second
[Continuous Updates](22-Ontology.Lexicon#lex-continuous-updates) · Layer: [Computation Core](25-Ontology.Schema#layer-computation-core)

Rule
"reproducibility" (computation-core layer) is traded against "Continuous Updates" (computation-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Continuous Updates" and choosing an explicit operating point.

### Repeatability against Real-World Variability

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Repeatability](21-Ontology.Principles#arch-repeatability) · Layer: [Computation Core](25-Ontology.Schema#layer-computation-core)

Scope of the second
[Real-World Variability](22-Ontology.Lexicon#lex-real-world-variability) · Layer: [Computation Core](25-Ontology.Schema#layer-computation-core)

Rule
"repeatability" (computation-core layer) is traded against "Real-World Variability" (computation-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Real-World Variability" and choosing an explicit operating point.

### Correctness against Delivery Speed

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Correctness](21-Ontology.Principles#arch-correctness) · Layer: [Computation Core](25-Ontology.Schema#layer-computation-core)

Scope of the second
[Delivery Speed](22-Ontology.Lexicon#lex-delivery-speed) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Rule
"correctness" (computation-core layer) is traded against "Delivery Speed" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Delivery Speed" and choosing an explicit operating point.

### Formal Verification against Cost/Complexity

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Formal Verification](21-Ontology.Principles#arch-formal-verification) · Layer: [Computation Core](25-Ontology.Schema#layer-computation-core)

Scope of the second
[Cost/Complexity](22-Ontology.Lexicon#lex-cost-complexity) · Layer: [Computation Core](25-Ontology.Schema#layer-computation-core)

Rule
"formal-verification" (computation-core layer) is traded against "Cost/Complexity" (computation-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Cost/Complexity" and choosing an explicit operating point.

### Specification-Based Testing against Spec Maintenance

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Specification-Based Testing](21-Ontology.Principles#arch-specification-based-testing) · Layer: [Computation Core](25-Ontology.Schema#layer-computation-core)

Scope of the second
[Spec Maintenance](22-Ontology.Lexicon#lex-spec-maintenance) · Layer: [Computation Core](25-Ontology.Schema#layer-computation-core)

Rule
"specification-based-testing" (computation-core layer) is traded against "Spec Maintenance" (computation-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Spec Maintenance" and choosing an explicit operating point.

### Property-Based Testing against Shrinking/Debug Complexity

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Property-Based Testing](21-Ontology.Principles#arch-property-based-testing) · Layer: [Computation Core](25-Ontology.Schema#layer-computation-core)

Scope of the second
[Shrinking/Debug Complexity](22-Ontology.Lexicon#lex-shrinking-debug-complexity) · Layer: [Computation Core](25-Ontology.Schema#layer-computation-core)

Rule
"property-based-testing" (computation-core layer) is traded against "Shrinking/Debug Complexity" (computation-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Shrinking/Debug Complexity" and choosing an explicit operating point.

### Static Analysis against False Positives

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Static Analysis](21-Ontology.Principles#arch-static-analysis) · Layer: [Computation Core](25-Ontology.Schema#layer-computation-core)

Scope of the second
[False Positives](22-Ontology.Lexicon#lex-false-positives) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Rule
"static-analysis" (computation-core layer) is traded against "False Positives" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "False Positives" and choosing an explicit operating point.

### Testability against Encapsulation Extremes

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Testability](21-Ontology.Principles#arch-testability) · Layer: [Computation Core](25-Ontology.Schema#layer-computation-core)

Scope of the second
[Encapsulation Extremes](22-Ontology.Lexicon#lex-encapsulation-extremes) · Layer: [Computation Core](25-Ontology.Schema#layer-computation-core)

Rule
"testability" (computation-core layer) is traded against "Encapsulation Extremes" (computation-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Encapsulation Extremes" and choosing an explicit operating point.

### Validation against Iteration Speed

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Validation](21-Ontology.Principles#arch-validation) · Layer: [Computation Core](25-Ontology.Schema#layer-computation-core)

Scope of the second
[Iteration Speed](22-Ontology.Lexicon#lex-iteration-speed) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Rule
"validation" (computation-core layer) is traded against "Iteration Speed" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Iteration Speed" and choosing an explicit operating point.

### Verification against Cost

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Verification](21-Ontology.Principles#arch-verification) · Layer: [Computation Core](25-Ontology.Schema#layer-computation-core)

Scope of the second
[Cost](22-Ontology.Lexicon#lex-cost) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Rule
"verification" (computation-core layer) is traded against "Cost" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Cost" and choosing an explicit operating point.

### Factory Pattern against Simplicity

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Factory Pattern](21-Ontology.Principles#arch-factory-pattern) · Layer: [Design Patterns Core](25-Ontology.Schema#layer-design-patterns-core)

Scope of the second
[Simplicity](22-Ontology.Lexicon#lex-simplicity) · Layer: [Human Factors](25-Ontology.Schema#layer-human-factors)

Rule
"factory-pattern" (design-patterns-core layer) is traded against "Simplicity" (human-factors layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Simplicity" and choosing an explicit operating point.

### Factory Method Pattern against Inheritance Complexity

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Factory Method Pattern](21-Ontology.Principles#arch-factory-method-pattern) · Layer: [Design Patterns Core](25-Ontology.Schema#layer-design-patterns-core)

Scope of the second
[Inheritance Complexity](22-Ontology.Lexicon#lex-inheritance-complexity) · Layer: [Design Patterns Core](25-Ontology.Schema#layer-design-patterns-core)

Rule
"factory-method-pattern" (design-patterns-core layer) is traded against "Inheritance Complexity" (design-patterns-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Inheritance Complexity" and choosing an explicit operating point.

### Abstract Factory Pattern against Boilerplate

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Abstract Factory Pattern](21-Ontology.Principles#arch-abstract-factory-pattern) · Layer: [Design Patterns Core](25-Ontology.Schema#layer-design-patterns-core)

Scope of the second
[Boilerplate](22-Ontology.Lexicon#lex-boilerplate) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Rule
"abstract-factory-pattern" (design-patterns-core layer) is traded against "Boilerplate" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Boilerplate" and choosing an explicit operating point.

### Builder Pattern against Boilerplate

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Builder Pattern](21-Ontology.Principles#arch-builder-pattern) · Layer: [Design Patterns Core](25-Ontology.Schema#layer-design-patterns-core)

Scope of the second
[Boilerplate](22-Ontology.Lexicon#lex-boilerplate) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Rule
"builder-pattern" (design-patterns-core layer) is traded against "Boilerplate" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Boilerplate" and choosing an explicit operating point.

### Prototype Pattern against Copy Semantics

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Prototype Pattern](21-Ontology.Principles#arch-prototype-pattern) · Layer: [Design Patterns Core](25-Ontology.Schema#layer-design-patterns-core)

Scope of the second
[Copy Semantics](22-Ontology.Lexicon#lex-copy-semantics) · Layer: [Design Patterns Core](25-Ontology.Schema#layer-design-patterns-core)

Rule
"prototype-pattern" (design-patterns-core layer) is traded against "Copy Semantics" (design-patterns-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Copy Semantics" and choosing an explicit operating point.

### Singleton Pattern against Testability

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Singleton Pattern](21-Ontology.Principles#arch-singleton-pattern) · Layer: [Design Patterns Core](25-Ontology.Schema#layer-design-patterns-core)

Scope of the second
[Testability](21-Ontology.Principles#arch-testability) · Layer: [Computation Core](25-Ontology.Schema#layer-computation-core)

Rule
"singleton-pattern" (design-patterns-core layer) is traded against "Testability" (computation-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Testability" and choosing an explicit operating point.

### Singleton Pattern against Dependency Injection

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Singleton Pattern](21-Ontology.Principles#arch-singleton-pattern) · Layer: [Design Patterns Core](25-Ontology.Schema#layer-design-patterns-core)

Scope of the second
[Dependency Injection](21-Ontology.Principles#arch-dependency-injection) · Layer: [Extensibility Core](25-Ontology.Schema#layer-extensibility-core)

Rule
"singleton-pattern" (design-patterns-core layer) is traded against "Dependency Injection" (extensibility-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Dependency Injection" and choosing an explicit operating point.

### Domain-Driven Design (DDD) against Simple CRUD

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Domain-Driven Design (DDD)](21-Ontology.Principles#arch-domain-driven-design) · Layer: [Domain Modeling](25-Ontology.Schema#layer-domain-modeling)

Scope of the second
[Simple CRUD](22-Ontology.Lexicon#lex-simple-crud) · Layer: [Domain Modeling](25-Ontology.Schema#layer-domain-modeling)

Rule
"domain-driven-design" (domain-modeling layer) is traded against "Simple CRUD" (domain-modeling layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Simple CRUD" and choosing an explicit operating point.

### Domain Model against Persistence Simplicity

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Domain Model](21-Ontology.Principles#arch-domain-model) · Layer: [Domain Modeling](25-Ontology.Schema#layer-domain-modeling)

Scope of the second
[Persistence Simplicity](22-Ontology.Lexicon#lex-persistence-simplicity) · Layer: [Domain Modeling](25-Ontology.Schema#layer-domain-modeling)

Rule
"domain-model" (domain-modeling layer) is traded against "Persistence Simplicity" (domain-modeling layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Persistence Simplicity" and choosing an explicit operating point.

### Bounded Context against Cross-Context Reuse

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Bounded Context](21-Ontology.Principles#arch-bounded-context) · Layer: [Domain Modeling](25-Ontology.Schema#layer-domain-modeling)

Scope of the second
[Cross-Context Reuse](22-Ontology.Lexicon#lex-cross-context-reuse) · Layer: [Domain Modeling](25-Ontology.Schema#layer-domain-modeling)

Rule
"bounded-context" (domain-modeling layer) is traded against "Cross-Context Reuse" (domain-modeling layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Cross-Context Reuse" and choosing an explicit operating point.

### Context Mapping against Documentation Overhead

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Context Mapping](21-Ontology.Principles#arch-context-mapping) · Layer: [Domain Modeling](25-Ontology.Schema#layer-domain-modeling)

Scope of the second
[Documentation Overhead](22-Ontology.Lexicon#lex-documentation-overhead) · Layer: [Domain Modeling](25-Ontology.Schema#layer-domain-modeling)

Rule
"context-mapping" (domain-modeling layer) is traded against "Documentation Overhead" (domain-modeling layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Documentation Overhead" and choosing an explicit operating point.

### Anti-Corruption Layer against Mapping Overhead

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Anti-Corruption Layer](21-Ontology.Principles#arch-anti-corruption-layer) · Layer: [Domain Modeling](25-Ontology.Schema#layer-domain-modeling)

Scope of the second
[Mapping Overhead](22-Ontology.Lexicon#lex-mapping-overhead) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Rule
"anti-corruption-layer" (domain-modeling layer) is traded against "Mapping Overhead" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Mapping Overhead" and choosing an explicit operating point.

### Explicit Boundaries against Cross-Cutting Concerns

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Explicit Boundaries](21-Ontology.Principles#arch-explicit-boundaries) · Layer: [Domain Modeling](25-Ontology.Schema#layer-domain-modeling)

Scope of the second
[Cross-Cutting Concerns](22-Ontology.Lexicon#lex-cross-cutting-concerns) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Rule
"explicit-boundaries" (domain-modeling layer) is traded against "Cross-Cutting Concerns" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Cross-Cutting Concerns" and choosing an explicit operating point.

### Aggregate against Aggregate Size

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Aggregate](21-Ontology.Principles#arch-aggregate) · Layer: [Domain Modeling](25-Ontology.Schema#layer-domain-modeling)

Scope of the second
[Aggregate Size](22-Ontology.Lexicon#lex-aggregate-size) · Layer: [Domain Modeling](25-Ontology.Schema#layer-domain-modeling)

Rule
"aggregate" (domain-modeling layer) is traded against "Aggregate Size" (domain-modeling layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Aggregate Size" and choosing an explicit operating point.

### Value Object against Object Count

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Value Object](21-Ontology.Principles#arch-value-object) · Layer: [Domain Modeling](25-Ontology.Schema#layer-domain-modeling)

Scope of the second
[Object Count](22-Ontology.Lexicon#lex-object-count) · Layer: [Domain Modeling](25-Ontology.Schema#layer-domain-modeling)

Rule
"value-object" (domain-modeling layer) is traded against "Object Count" (domain-modeling layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Object Count" and choosing an explicit operating point.

### Entity against Value Object

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Entity](21-Ontology.Principles#arch-entity) · Layer: [Domain Modeling](25-Ontology.Schema#layer-domain-modeling)

Scope of the second
[Value Object](21-Ontology.Principles#arch-value-object) · Layer: [Domain Modeling](25-Ontology.Schema#layer-domain-modeling)

Rule
"entity" (domain-modeling layer) is traded against "Value Object" (domain-modeling layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Value Object" and choosing an explicit operating point.

### Domain Service against Aggregate

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Domain Service](21-Ontology.Principles#arch-domain-service) · Layer: [Domain Modeling](25-Ontology.Schema#layer-domain-modeling)

Scope of the second
[Aggregate](21-Ontology.Principles#arch-aggregate) · Layer: [Domain Modeling](25-Ontology.Schema#layer-domain-modeling)

Rule
"domain-service" (domain-modeling layer) is traded against "Aggregate" (domain-modeling layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Aggregate" and choosing an explicit operating point.

### Defensive Programming against Verbosity

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Defensive Programming](21-Ontology.Principles#arch-defensive-programming) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Scope of the second
[Verbosity](22-Ontology.Lexicon#lex-verbosity) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Rule
"defensive-programming" (correctness-core layer) is traded against "Verbosity" (correctness-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Verbosity" and choosing an explicit operating point.

### Fail Fast against Graceful Degradation

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Fail Fast](21-Ontology.Principles#arch-fail-fast) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Scope of the second
[Graceful Degradation](21-Ontology.Principles#arch-graceful-degradation) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Rule
"fail-fast" (correctness-core layer) is traded against "Graceful Degradation" (correctness-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Graceful Degradation" and choosing an explicit operating point.

### Fail Safe against Availability

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Fail Safe](21-Ontology.Principles#arch-fail-safe) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Scope of the second
[Availability](22-Ontology.Lexicon#lex-availability) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Rule
"fail-safe" (correctness-core layer) is traded against "Availability" (correctness-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Availability" and choosing an explicit operating point.

### Fail Secure against Availability

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Fail Secure](21-Ontology.Principles#arch-fail-secure) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Scope of the second
[Availability](22-Ontology.Lexicon#lex-availability) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Rule
"fail-secure" (correctness-core layer) is traded against "Availability" (correctness-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Availability" and choosing an explicit operating point.

### Graceful Degradation against Consistency / Feature Completeness

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Graceful Degradation](21-Ontology.Principles#arch-graceful-degradation) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Scope of the second
[Consistency / Feature Completeness](22-Ontology.Lexicon#lex-consistency-feature-completeness) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Rule
"graceful-degradation" (correctness-core layer) is traded against "Consistency / Feature Completeness" (correctness-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Consistency / Feature Completeness" and choosing an explicit operating point.

### Fault Tolerance against Cost

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Fault Tolerance](21-Ontology.Principles#arch-fault-tolerance) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Scope of the second
[Cost](22-Ontology.Lexicon#lex-cost) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Rule
"fault-tolerance" (correctness-core layer) is traded against "Cost" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Cost" and choosing an explicit operating point.

### Resilience against Complexity

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Resilience](21-Ontology.Principles#arch-resilience) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Scope of the second
[Complexity](22-Ontology.Lexicon#lex-complexity) · Layer: [Human Factors](25-Ontology.Schema#layer-human-factors)

Rule
"resilience" (correctness-core layer) is traded against "Complexity" (human-factors layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Complexity" and choosing an explicit operating point.

### Robustness Principle against Strict Validation

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Robustness Principle](21-Ontology.Principles#arch-robustness-principle) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Scope of the second
[Strict Validation](22-Ontology.Lexicon#lex-strict-validation) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Rule
"robustness-principle" (correctness-core layer) is traded against "Strict Validation" (correctness-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Strict Validation" and choosing an explicit operating point.

### Error Handling against Simplicity

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Error Handling](21-Ontology.Principles#arch-error-handling) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Scope of the second
[Simplicity](22-Ontology.Lexicon#lex-simplicity) · Layer: [Human Factors](25-Ontology.Schema#layer-human-factors)

Rule
"error-handling" (correctness-core layer) is traded against "Simplicity" (human-factors layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Simplicity" and choosing an explicit operating point.

### Error Boundaries against Hidden Errors

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Error Boundaries](21-Ontology.Principles#arch-error-boundaries) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Scope of the second
[Hidden Errors](22-Ontology.Lexicon#lex-hidden-errors) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Rule
"error-boundaries" (correctness-core layer) is traded against "Hidden Errors" (correctness-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Hidden Errors" and choosing an explicit operating point.

### Fallback Pattern against Stale/Reduced Results

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Fallback Pattern](21-Ontology.Principles#arch-fallback-pattern) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Scope of the second
[Stale/Reduced Results](22-Ontology.Lexicon#lex-stale-reduced-results) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Rule
"fallback-pattern" (correctness-core layer) is traded against "Stale/Reduced Results" (correctness-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Stale/Reduced Results" and choosing an explicit operating point.

### Retry Pattern against Load Amplification

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Retry Pattern](21-Ontology.Principles#arch-retry-pattern) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Scope of the second
[Load Amplification](22-Ontology.Lexicon#lex-load-amplification) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Rule
"retry-pattern" (correctness-core layer) is traded against "Load Amplification" (correctness-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Load Amplification" and choosing an explicit operating point.

### Timeout Pattern against Slow Operation Tolerance

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Timeout Pattern](21-Ontology.Principles#arch-timeout-pattern) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Scope of the second
[Slow Operation Tolerance](22-Ontology.Lexicon#lex-slow-operation-tolerance) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Rule
"timeout-pattern" (correctness-core layer) is traded against "Slow Operation Tolerance" (correctness-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Slow Operation Tolerance" and choosing an explicit operating point.

### Circuit Breaker Pattern against Availability of Degraded Dependency

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Circuit Breaker Pattern](21-Ontology.Principles#arch-circuit-breaker-pattern) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Scope of the second
[Availability of Degraded Dependency](22-Ontology.Lexicon#lex-availability-of-degraded-dependency) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Rule
"circuit-breaker-pattern" (correctness-core layer) is traded against "Availability of Degraded Dependency" (correctness-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Availability of Degraded Dependency" and choosing an explicit operating point.

### Bulkhead Pattern against Resource Utilization

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Bulkhead Pattern](21-Ontology.Principles#arch-bulkhead-pattern) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Scope of the second
[Resource Utilization](21-Ontology.Principles#arch-resource-utilization) · Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Rule
"bulkhead-pattern" (correctness-core layer) is traded against "Resource Utilization" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Resource Utilization" and choosing an explicit operating point.

### Backpressure against Throughput

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Backpressure](21-Ontology.Principles#arch-backpressure) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Scope of the second
[Throughput](21-Ontology.Principles#arch-throughput) · Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Rule
"backpressure" (correctness-core layer) is traded against "Throughput" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Throughput" and choosing an explicit operating point.

### Event-Driven Architecture against Debuggability

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Event-Driven Architecture](21-Ontology.Principles#arch-event-driven-architecture) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Scope of the second
[Debuggability](22-Ontology.Lexicon#lex-debuggability) · Layer: [Observability](25-Ontology.Schema#layer-observability)

Rule
"event-driven-architecture" (execution-core layer) is traded against "Debuggability" (observability layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Debuggability" and choosing an explicit operating point.

### Event-Driven Architecture against Strong Consistency

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Event-Driven Architecture](21-Ontology.Principles#arch-event-driven-architecture) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Scope of the second
[Strong Consistency](22-Ontology.Lexicon#lex-strong-consistency) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Rule
"event-driven-architecture" (execution-core layer) is traded against "Strong Consistency" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Strong Consistency" and choosing an explicit operating point.

### Publish/Subscribe Pattern against Delivery Ordering

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Publish/Subscribe Pattern](21-Ontology.Principles#arch-publish-subscribe-pattern) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Scope of the second
[Delivery Ordering](22-Ontology.Lexicon#lex-delivery-ordering) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Rule
"publish-subscribe-pattern" (execution-core layer) is traded against "Delivery Ordering" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Delivery Ordering" and choosing an explicit operating point.

### Message Queue against Latency

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Message Queue](21-Ontology.Principles#arch-message-queue) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Scope of the second
[Latency](21-Ontology.Principles#arch-latency) · Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Rule
"message-queue" (execution-core layer) is traded against "Latency" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Latency" and choosing an explicit operating point.

### Message Broker against Operational Dependency

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Message Broker](21-Ontology.Principles#arch-message-broker) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Scope of the second
[Operational Dependency](22-Ontology.Lexicon#lex-operational-dependency) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Rule
"message-broker" (execution-core layer) is traded against "Operational Dependency" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Operational Dependency" and choosing an explicit operating point.

### Event Bus against Event Storm / Traceability

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Event Bus](21-Ontology.Principles#arch-event-bus) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Scope of the second
[Event Storm / Traceability](22-Ontology.Lexicon#lex-event-storm-traceability) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Rule
"event-bus" (execution-core layer) is traded against "Event Storm / Traceability" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Event Storm / Traceability" and choosing an explicit operating point.

### Event Stream against Storage Volume

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Event Stream](21-Ontology.Principles#arch-event-stream) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Scope of the second
[Storage Volume](22-Ontology.Lexicon#lex-storage-volume) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Rule
"event-stream" (execution-core layer) is traded against "Storage Volume" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Storage Volume" and choosing an explicit operating point.

### Event Sourcing against Query Complexity

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Event Sourcing](21-Ontology.Principles#arch-event-sourcing) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Scope of the second
[Query Complexity](22-Ontology.Lexicon#lex-query-complexity) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Rule
"event-sourcing" (execution-core layer) is traded against "Query Complexity" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Query Complexity" and choosing an explicit operating point.

### CQRS against Eventual Consistency

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[CQRS](21-Ontology.Principles#arch-command-query-responsibility-segregation) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Scope of the second
[Eventual Consistency](21-Ontology.Principles#arch-eventual-consistency) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Rule
"command-query-responsibility-segregation" (execution-core layer) is traded against "Eventual Consistency" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Eventual Consistency" and choosing an explicit operating point.

### Domain Events against Event Granularity

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Domain Events](21-Ontology.Principles#arch-domain-events) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Scope of the second
[Event Granularity](22-Ontology.Lexicon#lex-event-granularity) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Rule
"domain-events" (execution-core layer) is traded against "Event Granularity" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Event Granularity" and choosing an explicit operating point.

### Integration Events against Duplication with Domain Events

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Integration Events](21-Ontology.Principles#arch-integration-events) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Scope of the second
[Duplication with Domain Events](22-Ontology.Lexicon#lex-duplication-with-domain-events) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Rule
"integration-events" (execution-core layer) is traded against "Duplication with Domain Events" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Duplication with Domain Events" and choosing an explicit operating point.

### Asynchronous Communication against Immediate Consistency

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Asynchronous Communication](21-Ontology.Principles#arch-asynchronous-communication) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Scope of the second
[Immediate Consistency](22-Ontology.Lexicon#lex-immediate-consistency) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Rule
"asynchronous-communication" (execution-core layer) is traded against "Immediate Consistency" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Immediate Consistency" and choosing an explicit operating point.

### Service Autonomy against Global Consistency

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Service Autonomy](21-Ontology.Principles#arch-service-autonomy) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Scope of the second
[Global Consistency](22-Ontology.Lexicon#lex-global-consistency) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Rule
"service-autonomy" (execution-core layer) is traded against "Global Consistency" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Global Consistency" and choosing an explicit operating point.

### Eventual Consistency against User Expectations

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Eventual Consistency](21-Ontology.Principles#arch-eventual-consistency) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Scope of the second
[User Expectations](22-Ontology.Lexicon#lex-user-expectations) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Rule
"eventual-consistency" (execution-core layer) is traded against "User Expectations" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "User Expectations" and choosing an explicit operating point.

### Eventual Consistency against Strong Immediate Consistency

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Eventual Consistency](21-Ontology.Principles#arch-eventual-consistency) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Scope of the second
[Strong Immediate Consistency](22-Ontology.Lexicon#lex-strong-immediate-consistency) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Rule
"eventual-consistency" (execution-core layer) is traded against "Strong Immediate Consistency" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Strong Immediate Consistency" and choosing an explicit operating point.

### Saga Pattern against Workflow Complexity

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Saga Pattern](21-Ontology.Principles#arch-saga-pattern) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Scope of the second
[Workflow Complexity](22-Ontology.Lexicon#lex-workflow-complexity) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Rule
"saga-pattern" (execution-core layer) is traded against "Workflow Complexity" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Workflow Complexity" and choosing an explicit operating point.

### Outbox Pattern against Relay Complexity

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Outbox Pattern](21-Ontology.Principles#arch-outbox-pattern) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Scope of the second
[Relay Complexity](22-Ontology.Lexicon#lex-relay-complexity) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Rule
"outbox-pattern" (execution-core layer) is traded against "Relay Complexity" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Relay Complexity" and choosing an explicit operating point.

### Compensating Transaction against Business Complexity

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Compensating Transaction](21-Ontology.Principles#arch-compensating-transaction) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Scope of the second
[Business Complexity](22-Ontology.Lexicon#lex-business-complexity) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Rule
"compensating-transaction" (execution-core layer) is traded against "Business Complexity" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Business Complexity" and choosing an explicit operating point.

### Append-Only Log against Storage Growth

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Append-Only Log](21-Ontology.Principles#arch-append-only-log) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Scope of the second
[Storage Growth](22-Ontology.Lexicon#lex-storage-growth) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Rule
"append-only-log" (execution-core layer) is traded against "Storage Growth" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Storage Growth" and choosing an explicit operating point.

### Dead-Letter Queue against Operational Overhead

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Dead-Letter Queue](21-Ontology.Principles#arch-dead-letter-queue) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Scope of the second
[Operational Overhead](22-Ontology.Lexicon#lex-operational-overhead) · Layer: [Resource Core](25-Ontology.Schema#layer-resource-core)

Rule
"dead-letter-queue" (execution-core layer) is traded against "Operational Overhead" (resource-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Operational Overhead" and choosing an explicit operating point.

### Idempotent Consumer against State Overhead

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Idempotent Consumer](21-Ontology.Principles#arch-idempotent-consumer) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Scope of the second
[State Overhead](22-Ontology.Lexicon#lex-state-overhead) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Rule
"idempotent-consumer" (execution-core layer) is traded against "State Overhead" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "State Overhead" and choosing an explicit operating point.

### Competing Consumers against Ordering

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Competing Consumers](21-Ontology.Principles#arch-competing-consumers) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Scope of the second
[Ordering](22-Ontology.Lexicon#lex-ordering) · Layer: [Causality Core](25-Ontology.Schema#layer-causality-core)

Rule
"competing-consumers" (execution-core layer) is traded against "Ordering" (causality-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Ordering" and choosing an explicit operating point.

### Self-Describing Architecture against Metadata Drift

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Self-Describing Architecture](21-Ontology.Principles#arch-self-describing-architecture) · Layer: [Declarative Core](25-Ontology.Schema#layer-declarative-core)

Scope of the second
[Metadata Drift](22-Ontology.Lexicon#lex-metadata-drift) · Layer: [Declarative Core](25-Ontology.Schema#layer-declarative-core)

Rule
"self-describing-architecture" (declarative-core layer) is traded against "Metadata Drift" (declarative-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Metadata Drift" and choosing an explicit operating point.

### Self-Describing API against Payload Verbosity

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Self-Describing API](21-Ontology.Principles#arch-self-describing-api) · Layer: [Declarative Core](25-Ontology.Schema#layer-declarative-core)

Scope of the second
[Payload Verbosity](22-Ontology.Lexicon#lex-payload-verbosity) · Layer: [Declarative Core](25-Ontology.Schema#layer-declarative-core)

Rule
"self-describing-api" (declarative-core layer) is traded against "Payload Verbosity" (declarative-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Payload Verbosity" and choosing an explicit operating point.

### Self-Describing Structures against Size Overhead

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Self-Describing Structures](21-Ontology.Principles#arch-self-describing-structures) · Layer: [Declarative Core](25-Ontology.Schema#layer-declarative-core)

Scope of the second
[Size Overhead](22-Ontology.Lexicon#lex-size-overhead) · Layer: [Declarative Core](25-Ontology.Schema#layer-declarative-core)

Rule
"self-describing-structures" (declarative-core layer) is traded against "Size Overhead" (declarative-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Size Overhead" and choosing an explicit operating point.

### Metadata-Driven Design against Debuggability

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Metadata-Driven Design](21-Ontology.Principles#arch-metadata-driven-design) · Layer: [Declarative Core](25-Ontology.Schema#layer-declarative-core)

Scope of the second
[Debuggability](22-Ontology.Lexicon#lex-debuggability) · Layer: [Observability](25-Ontology.Schema#layer-observability)

Rule
"metadata-driven-design" (declarative-core layer) is traded against "Debuggability" (observability layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Debuggability" and choosing an explicit operating point.

### Declarative Configuration against Dynamic Complexity

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Declarative Configuration](21-Ontology.Principles#arch-declarative-configuration) · Layer: [Declarative Core](25-Ontology.Schema#layer-declarative-core)

Scope of the second
[Dynamic Complexity](22-Ontology.Lexicon#lex-dynamic-complexity) · Layer: [Declarative Core](25-Ontology.Schema#layer-declarative-core)

Rule
"declarative-configuration" (declarative-core layer) is traded against "Dynamic Complexity" (declarative-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Dynamic Complexity" and choosing an explicit operating point.

### Convention over Configuration against Explicitness

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Convention over Configuration](21-Ontology.Principles#arch-convention-over-configuration) · Layer: [Declarative Core](25-Ontology.Schema#layer-declarative-core)

Scope of the second
[Explicitness](22-Ontology.Lexicon#lex-explicitness) · Layer: [Declarative Core](25-Ontology.Schema#layer-declarative-core)

Rule
"convention-over-configuration" (declarative-core layer) is traded against "Explicitness" (declarative-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Explicitness" and choosing an explicit operating point.

### Capability Declaration against Declaration Drift

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Capability Declaration](21-Ontology.Principles#arch-capability-declaration) · Layer: [Declarative Core](25-Ontology.Schema#layer-declarative-core)

Scope of the second
[Declaration Drift](22-Ontology.Lexicon#lex-declaration-drift) · Layer: [Declarative Core](25-Ontology.Schema#layer-declarative-core)

Rule
"capability-declaration" (declarative-core layer) is traded against "Declaration Drift" (declarative-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Declaration Drift" and choosing an explicit operating point.

### Manifest-Based Design against Manifest Drift

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Manifest-Based Design](21-Ontology.Principles#arch-manifest-based-design) · Layer: [Declarative Core](25-Ontology.Schema#layer-declarative-core)

Scope of the second
[Manifest Drift](22-Ontology.Lexicon#lex-manifest-drift) · Layer: [Declarative Core](25-Ontology.Schema#layer-declarative-core)

Rule
"manifest-based-design" (declarative-core layer) is traded against "Manifest Drift" (declarative-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Manifest Drift" and choosing an explicit operating point.

### Homoiconicity against Readability

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Homoiconicity](21-Ontology.Principles#arch-homoiconicity) · Layer: [Declarative Core](25-Ontology.Schema#layer-declarative-core)

Scope of the second
[Readability](22-Ontology.Lexicon#lex-readability) · Layer: [Human Factors](25-Ontology.Schema#layer-human-factors)

Rule
"homoiconicity" (declarative-core layer) is traded against "Readability" (human-factors layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Readability" and choosing an explicit operating point.

### Code as Data against Safety/Debuggability

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Code as Data](21-Ontology.Principles#arch-code-as-data) · Layer: [Declarative Core](25-Ontology.Schema#layer-declarative-core)

Scope of the second
[Safety/Debuggability](22-Ontology.Lexicon#lex-safety-debuggability) · Layer: [Declarative Core](25-Ontology.Schema#layer-declarative-core)

Rule
"code-as-data" (declarative-core layer) is traded against "Safety/Debuggability" (declarative-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Safety/Debuggability" and choosing an explicit operating point.

### Metaprogramming against Debuggability

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Metaprogramming](21-Ontology.Principles#arch-metaprogramming) · Layer: [Declarative Core](25-Ontology.Schema#layer-declarative-core)

Scope of the second
[Debuggability](22-Ontology.Lexicon#lex-debuggability) · Layer: [Observability](25-Ontology.Schema#layer-observability)

Rule
"metaprogramming" (declarative-core layer) is traded against "Debuggability" (observability layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Debuggability" and choosing an explicit operating point.

### Metaprogramming against Static Analysis

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Metaprogramming](21-Ontology.Principles#arch-metaprogramming) · Layer: [Declarative Core](25-Ontology.Schema#layer-declarative-core)

Scope of the second
[Static Analysis](21-Ontology.Principles#arch-static-analysis) · Layer: [Computation Core](25-Ontology.Schema#layer-computation-core)

Rule
"metaprogramming" (declarative-core layer) is traded against "Static Analysis" (computation-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Static Analysis" and choosing an explicit operating point.

### Metaprogramming against Explicit Handwritten Code

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Metaprogramming](21-Ontology.Principles#arch-metaprogramming) · Layer: [Declarative Core](25-Ontology.Schema#layer-declarative-core)

Scope of the second
[Explicit Handwritten Code](22-Ontology.Lexicon#lex-explicit-handwritten-code) · Layer: [Declarative Core](25-Ontology.Schema#layer-declarative-core)

Rule
"metaprogramming" (declarative-core layer) is traded against "Explicit Handwritten Code" (declarative-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Explicit Handwritten Code" and choosing an explicit operating point.

### Reflection against Performance/Safety

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Reflection](21-Ontology.Principles#arch-reflection) · Layer: [Declarative Core](25-Ontology.Schema#layer-declarative-core)

Scope of the second
[Performance/Safety](22-Ontology.Lexicon#lex-performance-safety) · Layer: [Declarative Core](25-Ontology.Schema#layer-declarative-core)

Rule
"reflection" (declarative-core layer) is traded against "Performance/Safety" (declarative-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Performance/Safety" and choosing an explicit operating point.

### Reflection against Static Analysis

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Reflection](21-Ontology.Principles#arch-reflection) · Layer: [Declarative Core](25-Ontology.Schema#layer-declarative-core)

Scope of the second
[Static Analysis](21-Ontology.Principles#arch-static-analysis) · Layer: [Computation Core](25-Ontology.Schema#layer-computation-core)

Rule
"reflection" (declarative-core layer) is traded against "Static Analysis" (computation-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Static Analysis" and choosing an explicit operating point.

### Introspection against Encapsulation

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Introspection](21-Ontology.Principles#arch-introspection) · Layer: [Declarative Core](25-Ontology.Schema#layer-declarative-core)

Scope of the second
[Encapsulation](21-Ontology.Principles#arch-encapsulation) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Rule
"introspection" (declarative-core layer) is traded against "Encapsulation" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Encapsulation" and choosing an explicit operating point.

### Compile-Time Evaluation against Build Complexity

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Compile-Time Evaluation](21-Ontology.Principles#arch-compile-time-evaluation) · Layer: [Declarative Core](25-Ontology.Schema#layer-declarative-core)

Scope of the second
[Build Complexity](22-Ontology.Lexicon#lex-build-complexity) · Layer: [Declarative Core](25-Ontology.Schema#layer-declarative-core)

Rule
"compile-time-evaluation" (declarative-core layer) is traded against "Build Complexity" (declarative-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Build Complexity" and choosing an explicit operating point.

### Compile-Time Evaluation against Runtime Dynamic Evaluation

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Compile-Time Evaluation](21-Ontology.Principles#arch-compile-time-evaluation) · Layer: [Declarative Core](25-Ontology.Schema#layer-declarative-core)

Scope of the second
[Runtime Dynamic Evaluation](22-Ontology.Lexicon#lex-runtime-dynamic-evaluation) · Layer: [Declarative Core](25-Ontology.Schema#layer-declarative-core)

Rule
"compile-time-evaluation" (declarative-core layer) is traded against "Runtime Dynamic Evaluation" (declarative-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Runtime Dynamic Evaluation" and choosing an explicit operating point.

### Runtime Code Generation against Security/Debugging

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Runtime Code Generation](21-Ontology.Principles#arch-runtime-code-generation) · Layer: [Declarative Core](25-Ontology.Schema#layer-declarative-core)

Scope of the second
[Security/Debugging](22-Ontology.Lexicon#lex-security-debugging) · Layer: [Declarative Core](25-Ontology.Schema#layer-declarative-core)

Rule
"runtime-code-generation" (declarative-core layer) is traded against "Security/Debugging" (declarative-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Security/Debugging" and choosing an explicit operating point.

### Runtime Code Generation against Static Safety

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Runtime Code Generation](21-Ontology.Principles#arch-runtime-code-generation) · Layer: [Declarative Core](25-Ontology.Schema#layer-declarative-core)

Scope of the second
[Static Safety](22-Ontology.Lexicon#lex-static-safety) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Rule
"runtime-code-generation" (declarative-core layer) is traded against "Static Safety" (correctness-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Static Safety" and choosing an explicit operating point.

### Domain-Specific Language (DSL) against Tooling/Maintenance

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Domain-Specific Language (DSL)](21-Ontology.Principles#arch-domain-specific-language) · Layer: [Declarative Core](25-Ontology.Schema#layer-declarative-core)

Scope of the second
[Tooling/Maintenance](22-Ontology.Lexicon#lex-tooling-maintenance) · Layer: [Declarative Core](25-Ontology.Schema#layer-declarative-core)

Rule
"domain-specific-language" (declarative-core layer) is traded against "Tooling/Maintenance" (declarative-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Tooling/Maintenance" and choosing an explicit operating point.

### Language-Oriented Programming against Toolchain Complexity

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Language-Oriented Programming](21-Ontology.Principles#arch-language-oriented-programming) · Layer: [Declarative Core](25-Ontology.Schema#layer-declarative-core)

Scope of the second
[Toolchain Complexity](22-Ontology.Lexicon#lex-toolchain-complexity) · Layer: [Declarative Core](25-Ontology.Schema#layer-declarative-core)

Rule
"language-oriented-programming" (declarative-core layer) is traded against "Toolchain Complexity" (declarative-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Toolchain Complexity" and choosing an explicit operating point.

### Language-Oriented Programming against One-Size General-Purpose Code

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Language-Oriented Programming](21-Ontology.Principles#arch-language-oriented-programming) · Layer: [Declarative Core](25-Ontology.Schema#layer-declarative-core)

Scope of the second
[One-Size General-Purpose Code](22-Ontology.Lexicon#lex-one-size-general-purpose-code) · Layer: [Declarative Core](25-Ontology.Schema#layer-declarative-core)

Rule
"language-oriented-programming" (declarative-core layer) is traded against "One-Size General-Purpose Code" (declarative-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "One-Size General-Purpose Code" and choosing an explicit operating point.

### Artificial Intelligence Architecture against Determinism

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Artificial Intelligence Architecture](21-Ontology.Principles#arch-artificial-intelligence-architecture) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Scope of the second
[Determinism](21-Ontology.Principles#arch-determinism) · Layer: [Computation Core](25-Ontology.Schema#layer-computation-core)

Rule
"artificial-intelligence-architecture" (correctness-core layer) is traded against "Determinism" (computation-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Determinism" and choosing an explicit operating point.

### Artificial Intelligence Architecture against Explainability

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Artificial Intelligence Architecture](21-Ontology.Principles#arch-artificial-intelligence-architecture) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Scope of the second
[Explainability](21-Ontology.Principles#arch-explainability) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Rule
"artificial-intelligence-architecture" (correctness-core layer) is traded against "Explainability" (correctness-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Explainability" and choosing an explicit operating point.

### Machine Learning Architecture against Experimentation Speed

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Machine Learning Architecture](21-Ontology.Principles#arch-machine-learning-architecture) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Scope of the second
[Experimentation Speed](22-Ontology.Lexicon#lex-experimentation-speed) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Rule
"machine-learning-architecture" (correctness-core layer) is traded against "Experimentation Speed" (correctness-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Experimentation Speed" and choosing an explicit operating point.

### Model Governance against Experiment Velocity

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Model Governance](21-Ontology.Principles#arch-model-governance) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Scope of the second
[Experiment Velocity](22-Ontology.Lexicon#lex-experiment-velocity) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Rule
"model-governance" (correctness-core layer) is traded against "Experiment Velocity" (correctness-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Experiment Velocity" and choosing an explicit operating point.

### Model Evaluation against Metric Completeness

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Model Evaluation](21-Ontology.Principles#arch-model-evaluation) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Scope of the second
[Metric Completeness](22-Ontology.Lexicon#lex-metric-completeness) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Rule
"model-evaluation" (correctness-core layer) is traded against "Metric Completeness" (correctness-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Metric Completeness" and choosing an explicit operating point.

### Model Inference against Latency/Cost

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Model Inference](21-Ontology.Principles#arch-model-inference) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Scope of the second
[Latency/Cost](22-Ontology.Lexicon#lex-latency-cost) · Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Rule
"model-inference" (correctness-core layer) is traded against "Latency/Cost" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Latency/Cost" and choosing an explicit operating point.

### Retrieval-Augmented Generation (RAG) against Retrieval Quality/Latency

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Retrieval-Augmented Generation (RAG)](21-Ontology.Principles#arch-retrieval-augmented-generation) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Scope of the second
[Retrieval Quality/Latency](22-Ontology.Lexicon#lex-retrieval-quality-latency) · Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Rule
"retrieval-augmented-generation" (correctness-core layer) is traded against "Retrieval Quality/Latency" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Retrieval Quality/Latency" and choosing an explicit operating point.

### Vector Search against Explainability/Recall

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Vector Search](21-Ontology.Principles#arch-vector-search) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Scope of the second
[Explainability/Recall](22-Ontology.Lexicon#lex-explainability-recall) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Rule
"vector-search" (correctness-core layer) is traded against "Explainability/Recall" (correctness-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Explainability/Recall" and choosing an explicit operating point.

### Knowledge Graphs against Curation Cost

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Knowledge Graphs](21-Ontology.Principles#arch-knowledge-graphs) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Scope of the second
[Curation Cost](22-Ontology.Lexicon#lex-curation-cost) · Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Rule
"knowledge-graphs" (correctness-core layer) is traded against "Curation Cost" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Curation Cost" and choosing an explicit operating point.

### Explainability against Model Complexity

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Explainability](21-Ontology.Principles#arch-explainability) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Scope of the second
[Model Complexity](22-Ontology.Lexicon#lex-model-complexity) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Rule
"explainability" (correctness-core layer) is traded against "Model Complexity" (correctness-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Model Complexity" and choosing an explicit operating point.

### Model Safety against Capability/Utility

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Model Safety](21-Ontology.Principles#arch-model-safety) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Scope of the second
[Capability/Utility](22-Ontology.Lexicon#lex-capability-utility) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Rule
"model-safety" (correctness-core layer) is traded against "Capability/Utility" (correctness-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Capability/Utility" and choosing an explicit operating point.

### Prompt Engineering against Robustness

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Prompt Engineering](21-Ontology.Principles#arch-prompt-engineering) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Scope of the second
[Robustness](22-Ontology.Lexicon#lex-robustness) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Rule
"prompt-engineering" (correctness-core layer) is traded against "Robustness" (correctness-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Robustness" and choosing an explicit operating point.

### Model Drift Monitoring against Monitoring Cost

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Model Drift Monitoring](21-Ontology.Principles#arch-model-drift-monitoring) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Scope of the second
[Monitoring Cost](22-Ontology.Lexicon#lex-monitoring-cost) · Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Rule
"model-drift-monitoring" (correctness-core layer) is traded against "Monitoring Cost" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Monitoring Cost" and choosing an explicit operating point.

### Agentic Architecture against Determinism

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Agentic Architecture](21-Ontology.Principles#arch-agentic-architecture) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Scope of the second
[Determinism](21-Ontology.Principles#arch-determinism) · Layer: [Computation Core](25-Ontology.Schema#layer-computation-core)

Rule
"agentic-architecture" (correctness-core layer) is traded against "Determinism" (computation-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Determinism" and choosing an explicit operating point.

### Observability against Cost/Noise

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Observability](21-Ontology.Principles#arch-observability) · Layer: [Observability](25-Ontology.Schema#layer-observability)

Scope of the second
[Cost/Noise](22-Ontology.Lexicon#lex-cost-noise) · Layer: [Observability](25-Ontology.Schema#layer-observability)

Rule
"observability" (observability layer) is traded against "Cost/Noise" (observability layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Cost/Noise" and choosing an explicit operating point.

### Logging against Noise/Personal Data Leakage

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Logging](21-Ontology.Principles#arch-logging) · Layer: [Observability](25-Ontology.Schema#layer-observability)

Scope of the second
[Noise/Personal Data Leakage](22-Ontology.Lexicon#lex-noise-personal-data-leakage) · Layer: [Observability](25-Ontology.Schema#layer-observability)

Rule
"logging" (observability layer) is traded against "Noise/Personal Data Leakage" (observability layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Noise/Personal Data Leakage" and choosing an explicit operating point.

### Monitoring against Alert Noise

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Monitoring](21-Ontology.Principles#arch-monitoring) · Layer: [Observability](25-Ontology.Schema#layer-observability)

Scope of the second
[Alert Noise](22-Ontology.Lexicon#lex-alert-noise) · Layer: [Observability](25-Ontology.Schema#layer-observability)

Rule
"monitoring" (observability layer) is traded against "Alert Noise" (observability layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Alert Noise" and choosing an explicit operating point.

### Alerting against Alert Fatigue

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Alerting](21-Ontology.Principles#arch-alerting) · Layer: [Observability](25-Ontology.Schema#layer-observability)

Scope of the second
[Alert Fatigue](22-Ontology.Lexicon#lex-alert-fatigue) · Layer: [Observability](25-Ontology.Schema#layer-observability)

Rule
"alerting" (observability layer) is traded against "Alert Fatigue" (observability layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Alert Fatigue" and choosing an explicit operating point.

### Auditability against Storage/Privacy

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Auditability](21-Ontology.Principles#arch-auditability) · Layer: [Observability](25-Ontology.Schema#layer-observability)

Scope of the second
[Storage/Privacy](22-Ontology.Lexicon#lex-storage-privacy) · Layer: [Observability](25-Ontology.Schema#layer-observability)

Rule
"auditability" (observability layer) is traded against "Storage/Privacy" (observability layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Storage/Privacy" and choosing an explicit operating point.

### Audit Logging against Privacy

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Audit Logging](21-Ontology.Principles#arch-audit-logging) · Layer: [Observability](25-Ontology.Schema#layer-observability)

Scope of the second
[Privacy](22-Ontology.Lexicon#lex-privacy) · Layer: [Observability](25-Ontology.Schema#layer-observability)

Rule
"audit-logging" (observability layer) is traded against "Privacy" (observability layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Privacy" and choosing an explicit operating point.

### Traceability against Metadata Propagation Overhead

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Traceability](21-Ontology.Principles#arch-traceability) · Layer: [Observability](25-Ontology.Schema#layer-observability)

Scope of the second
[Metadata Propagation Overhead](22-Ontology.Lexicon#lex-metadata-propagation-overhead) · Layer: [Observability](25-Ontology.Schema#layer-observability)

Rule
"traceability" (observability layer) is traded against "Metadata Propagation Overhead" (observability layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Metadata Propagation Overhead" and choosing an explicit operating point.

### Correlation ID against Header/Metadata Management

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Correlation ID](21-Ontology.Principles#arch-correlation-id) · Layer: [Observability](25-Ontology.Schema#layer-observability)

Scope of the second
[Header/Metadata Management](22-Ontology.Lexicon#lex-header-metadata-management) · Layer: [Observability](25-Ontology.Schema#layer-observability)

Rule
"correlation-id" (observability layer) is traded against "Header/Metadata Management" (observability layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Header/Metadata Management" and choosing an explicit operating point.

### Causation ID against Metadata Verbosity

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Causation ID](21-Ontology.Principles#arch-causation-id) · Layer: [Observability](25-Ontology.Schema#layer-observability)

Scope of the second
[Metadata Verbosity](22-Ontology.Lexicon#lex-metadata-verbosity) · Layer: [Observability](25-Ontology.Schema#layer-observability)

Rule
"causation-id" (observability layer) is traded against "Metadata Verbosity" (observability layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Metadata Verbosity" and choosing an explicit operating point.

### Distributed Tracing against Overhead/Sampling

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Distributed Tracing](21-Ontology.Principles#arch-distributed-tracing) · Layer: [Observability](25-Ontology.Schema#layer-observability)

Scope of the second
[Overhead/Sampling](22-Ontology.Lexicon#lex-overhead-sampling) · Layer: [Observability](25-Ontology.Schema#layer-observability)

Rule
"distributed-tracing" (observability layer) is traded against "Overhead/Sampling" (observability layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Overhead/Sampling" and choosing an explicit operating point.

### SLO/SLI against Feature Velocity

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[SLO/SLI](21-Ontology.Principles#arch-slo-sli) · Layer: [Observability](25-Ontology.Schema#layer-observability)

Scope of the second
[Feature Velocity](22-Ontology.Lexicon#lex-feature-velocity) · Layer: [Observability](25-Ontology.Schema#layer-observability)

Rule
"slo-sli" (observability layer) is traded against "Feature Velocity" (observability layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Feature Velocity" and choosing an explicit operating point.

### Dashboards against Dashboard Sprawl

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Dashboards](21-Ontology.Principles#arch-dashboards) · Layer: [Observability](25-Ontology.Schema#layer-observability)

Scope of the second
[Dashboard Sprawl](22-Ontology.Lexicon#lex-dashboard-sprawl) · Layer: [Observability](25-Ontology.Schema#layer-observability)

Rule
"dashboards" (observability layer) is traded against "Dashboard Sprawl" (observability layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Dashboard Sprawl" and choosing an explicit operating point.

### Plugin Architecture against Static Analysis

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Plugin Architecture](21-Ontology.Principles#arch-plugin-architecture) · Layer: [Extensibility Core](25-Ontology.Schema#layer-extensibility-core)

Scope of the second
[Static Analysis](21-Ontology.Principles#arch-static-analysis) · Layer: [Computation Core](25-Ontology.Schema#layer-computation-core)

Rule
"plugin-architecture" (extensibility-core layer) is traded against "Static Analysis" (computation-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Static Analysis" and choosing an explicit operating point.

### Plugin Architecture against Security

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Plugin Architecture](21-Ontology.Principles#arch-plugin-architecture) · Layer: [Extensibility Core](25-Ontology.Schema#layer-extensibility-core)

Scope of the second
[Security](22-Ontology.Lexicon#lex-security) · Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Rule
"plugin-architecture" (extensibility-core layer) is traded against "Security" (security-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Security" and choosing an explicit operating point.

### Extension Points against API Surface Growth

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Extension Points](21-Ontology.Principles#arch-extension-points) · Layer: [Extensibility Core](25-Ontology.Schema#layer-extensibility-core)

Scope of the second
[API Surface Growth](22-Ontology.Lexicon#lex-api-surface-growth) · Layer: [Extensibility Core](25-Ontology.Schema#layer-extensibility-core)

Rule
"extension-points" (extensibility-core layer) is traded against "API Surface Growth" (extensibility-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "API Surface Growth" and choosing an explicit operating point.

### Inversion of Control (IoC) against Traceability

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Inversion of Control (IoC)](21-Ontology.Principles#arch-inversion-of-control) · Layer: [Extensibility Core](25-Ontology.Schema#layer-extensibility-core)

Scope of the second
[Traceability](21-Ontology.Principles#arch-traceability) · Layer: [Observability](25-Ontology.Schema#layer-observability)

Rule
"inversion-of-control" (extensibility-core layer) is traded against "Traceability" (observability layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Traceability" and choosing an explicit operating point.

### Dependency Injection against Constructor Complexity

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Dependency Injection](21-Ontology.Principles#arch-dependency-injection) · Layer: [Extensibility Core](25-Ontology.Schema#layer-extensibility-core)

Scope of the second
[Constructor Complexity](22-Ontology.Lexicon#lex-constructor-complexity) · Layer: [Extensibility Core](25-Ontology.Schema#layer-extensibility-core)

Rule
"dependency-injection" (extensibility-core layer) is traded against "Constructor Complexity" (extensibility-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Constructor Complexity" and choosing an explicit operating point.

### Service Registry against Registry Availability

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Service Registry](21-Ontology.Principles#arch-service-registry) · Layer: [Extensibility Core](25-Ontology.Schema#layer-extensibility-core)

Scope of the second
[Registry Availability](22-Ontology.Lexicon#lex-registry-availability) · Layer: [Extensibility Core](25-Ontology.Schema#layer-extensibility-core)

Rule
"service-registry" (extensibility-core layer) is traded against "Registry Availability" (extensibility-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Registry Availability" and choosing an explicit operating point.

### Registry Pattern against Global State

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Registry Pattern](21-Ontology.Principles#arch-registry-pattern) · Layer: [Extensibility Core](25-Ontology.Schema#layer-extensibility-core)

Scope of the second
[Global State](22-Ontology.Lexicon#lex-global-state) · Layer: [Extensibility Core](25-Ontology.Schema#layer-extensibility-core)

Rule
"registry-pattern" (extensibility-core layer) is traded against "Global State" (extensibility-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Global State" and choosing an explicit operating point.

### Service Locator Pattern against Testability

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Service Locator Pattern](21-Ontology.Principles#arch-service-locator-pattern) · Layer: [Extensibility Core](25-Ontology.Schema#layer-extensibility-core)

Scope of the second
[Testability](21-Ontology.Principles#arch-testability) · Layer: [Computation Core](25-Ontology.Schema#layer-computation-core)

Rule
"service-locator-pattern" (extensibility-core layer) is traded against "Testability" (computation-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Testability" and choosing an explicit operating point.

### Service Locator Pattern against Dependency Inversion Principle (DIP)

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Service Locator Pattern](21-Ontology.Principles#arch-service-locator-pattern) · Layer: [Extensibility Core](25-Ontology.Schema#layer-extensibility-core)

Scope of the second
[Dependency Inversion Principle (DIP)](21-Ontology.Principles#arch-dependency-inversion) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Rule
"service-locator-pattern" (extensibility-core layer) is traded against "DIP" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "DIP" and choosing an explicit operating point.

### Service Locator Pattern against Explicit Dependencies

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Service Locator Pattern](21-Ontology.Principles#arch-service-locator-pattern) · Layer: [Extensibility Core](25-Ontology.Schema#layer-extensibility-core)

Scope of the second
[Explicit Dependencies](22-Ontology.Lexicon#lex-explicit-dependencies) · Layer: [Extensibility Core](25-Ontology.Schema#layer-extensibility-core)

Rule
"service-locator-pattern" (extensibility-core layer) is traded against "Explicit Dependencies" (extensibility-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Explicit Dependencies" and choosing an explicit operating point.

### Feature Toggle against Flag Debt

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Feature Toggle](21-Ontology.Principles#arch-feature-toggle) · Layer: [Extensibility Core](25-Ontology.Schema#layer-extensibility-core)

Scope of the second
[Flag Debt](22-Ontology.Lexicon#lex-flag-debt) · Layer: [Extensibility Core](25-Ontology.Schema#layer-extensibility-core)

Rule
"feature-toggle" (extensibility-core layer) is traded against "Flag Debt" (extensibility-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Flag Debt" and choosing an explicit operating point.

### Portability against Platform Optimization

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Portability](21-Ontology.Principles#arch-portability) · Layer: [Resource Core](25-Ontology.Schema#layer-resource-core)

Scope of the second
[Platform Optimization](22-Ontology.Lexicon#lex-platform-optimization) · Layer: [Resource Core](25-Ontology.Schema#layer-resource-core)

Rule
"portability" (resource-core layer) is traded against "Platform Optimization" (resource-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Platform Optimization" and choosing an explicit operating point.

### Platform Independence against Native Optimization

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Platform Independence](21-Ontology.Principles#arch-platform-independence) · Layer: [Resource Core](25-Ontology.Schema#layer-resource-core)

Scope of the second
[Native Optimization](22-Ontology.Lexicon#lex-native-optimization) · Layer: [Resource Core](25-Ontology.Schema#layer-resource-core)

Rule
"platform-independence" (resource-core layer) is traded against "Native Optimization" (resource-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Native Optimization" and choosing an explicit operating point.

### Environment Parity against Cost

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Environment Parity](21-Ontology.Principles#arch-environment-parity) · Layer: [Resource Core](25-Ontology.Schema#layer-resource-core)

Scope of the second
[Cost](22-Ontology.Lexicon#lex-cost) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Rule
"environment-parity" (resource-core layer) is traded against "Cost" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Cost" and choosing an explicit operating point.

### Containerization against Image Complexity

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Containerization](21-Ontology.Principles#arch-containerization) · Layer: [Resource Core](25-Ontology.Schema#layer-resource-core)

Scope of the second
[Image Complexity](22-Ontology.Lexicon#lex-image-complexity) · Layer: [Resource Core](25-Ontology.Schema#layer-resource-core)

Rule
"containerization" (resource-core layer) is traded against "Image Complexity" (resource-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Image Complexity" and choosing an explicit operating point.

### Infrastructure as Code against Tooling Complexity

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Infrastructure as Code](21-Ontology.Principles#arch-infrastructure-as-code) · Layer: [Resource Core](25-Ontology.Schema#layer-resource-core)

Scope of the second
[Tooling Complexity](22-Ontology.Lexicon#lex-tooling-complexity) · Layer: [Human Factors](25-Ontology.Schema#layer-human-factors)

Rule
"infrastructure-as-code" (resource-core layer) is traded against "Tooling Complexity" (human-factors layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Tooling Complexity" and choosing an explicit operating point.

### Standards Compliance against Innovation/Flexibility

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Standards Compliance](21-Ontology.Principles#arch-standards-compliance) · Layer: [Resource Core](25-Ontology.Schema#layer-resource-core)

Scope of the second
[Innovation/Flexibility](22-Ontology.Lexicon#lex-innovation-flexibility) · Layer: [Resource Core](25-Ontology.Schema#layer-resource-core)

Rule
"standards-compliance" (resource-core layer) is traded against "Innovation/Flexibility" (resource-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Innovation/Flexibility" and choosing an explicit operating point.

### Protocol Independence against Protocol-Specific Features

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Protocol Independence](21-Ontology.Principles#arch-protocol-independence) · Layer: [Resource Core](25-Ontology.Schema#layer-resource-core)

Scope of the second
[Protocol-Specific Features](22-Ontology.Lexicon#lex-protocol-specific-features) · Layer: [Resource Core](25-Ontology.Schema#layer-resource-core)

Rule
"protocol-independence" (resource-core layer) is traded against "Protocol-Specific Features" (resource-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Protocol-Specific Features" and choosing an explicit operating point.

### Configuration Externalization against Config Sprawl

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Configuration Externalization](21-Ontology.Principles#arch-configuration-externalization) · Layer: [Resource Core](25-Ontology.Schema#layer-resource-core)

Scope of the second
[Config Sprawl](22-Ontology.Lexicon#lex-config-sprawl) · Layer: [Resource Core](25-Ontology.Schema#layer-resource-core)

Rule
"configuration-externalization" (resource-core layer) is traded against "Config Sprawl" (resource-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Config Sprawl" and choosing an explicit operating point.

### Immutable Infrastructure against Deploy Time

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Immutable Infrastructure](21-Ontology.Principles#arch-immutable-infrastructure) · Layer: [Resource Core](25-Ontology.Schema#layer-resource-core)

Scope of the second
[Deploy Time](22-Ontology.Lexicon#lex-deploy-time) · Layer: [Resource Core](25-Ontology.Schema#layer-resource-core)

Rule
"immutable-infrastructure" (resource-core layer) is traded against "Deploy Time" (resource-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Deploy Time" and choosing an explicit operating point.

### Runtime Discovery against Predictability

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Runtime Discovery](21-Ontology.Principles#arch-runtime-discovery) · Layer: [Extensibility Core](25-Ontology.Schema#layer-extensibility-core)

Scope of the second
[Predictability](21-Ontology.Principles#arch-predictability) · Layer: [Computation Core](25-Ontology.Schema#layer-computation-core)

Rule
"runtime-discovery" (extensibility-core layer) is traded against "Predictability" (computation-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Predictability" and choosing an explicit operating point.

### Runtime Discovery against Static Analysis

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Runtime Discovery](21-Ontology.Principles#arch-runtime-discovery) · Layer: [Extensibility Core](25-Ontology.Schema#layer-extensibility-core)

Scope of the second
[Static Analysis](21-Ontology.Principles#arch-static-analysis) · Layer: [Computation Core](25-Ontology.Schema#layer-computation-core)

Rule
"runtime-discovery" (extensibility-core layer) is traded against "Static Analysis" (computation-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Static Analysis" and choosing an explicit operating point.

### Service Discovery against Operational Complexity

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Service Discovery](21-Ontology.Principles#arch-service-discovery) · Layer: [Extensibility Core](25-Ontology.Schema#layer-extensibility-core)

Scope of the second
[Operational Complexity](22-Ontology.Lexicon#lex-operational-complexity) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Rule
"service-discovery" (extensibility-core layer) is traded against "Operational Complexity" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Operational Complexity" and choosing an explicit operating point.

### Auto-Discovery against Startup Cost

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Auto-Discovery](21-Ontology.Principles#arch-auto-discovery) · Layer: [Extensibility Core](25-Ontology.Schema#layer-extensibility-core)

Scope of the second
[Startup Cost](22-Ontology.Lexicon#lex-startup-cost) · Layer: [Extensibility Core](25-Ontology.Schema#layer-extensibility-core)

Rule
"auto-discovery" (extensibility-core layer) is traded against "Startup Cost" (extensibility-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Startup Cost" and choosing an explicit operating point.

### Dynamic Binding against Static Safety

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Dynamic Binding](21-Ontology.Principles#arch-dynamic-binding) · Layer: [Extensibility Core](25-Ontology.Schema#layer-extensibility-core)

Scope of the second
[Static Safety](22-Ontology.Lexicon#lex-static-safety) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Rule
"dynamic-binding" (extensibility-core layer) is traded against "Static Safety" (correctness-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Static Safety" and choosing an explicit operating point.

### Late Binding against Predictability

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Late Binding](21-Ontology.Principles#arch-late-binding) · Layer: [Extensibility Core](25-Ontology.Schema#layer-extensibility-core)

Scope of the second
[Predictability](21-Ontology.Principles#arch-predictability) · Layer: [Computation Core](25-Ontology.Schema#layer-computation-core)

Rule
"late-binding" (extensibility-core layer) is traded against "Predictability" (computation-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Predictability" and choosing an explicit operating point.

### Runtime Binding against Debugging

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Runtime Binding](21-Ontology.Principles#arch-runtime-binding) · Layer: [Extensibility Core](25-Ontology.Schema#layer-extensibility-core)

Scope of the second
[Debugging](22-Ontology.Lexicon#lex-debugging) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Rule
"runtime-binding" (extensibility-core layer) is traded against "Debugging" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Debugging" and choosing an explicit operating point.

### Dynamic Dispatch against Traceability

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Dynamic Dispatch](21-Ontology.Principles#arch-dynamic-dispatch) · Layer: [Extensibility Core](25-Ontology.Schema#layer-extensibility-core)

Scope of the second
[Traceability](21-Ontology.Principles#arch-traceability) · Layer: [Observability](25-Ontology.Schema#layer-observability)

Rule
"dynamic-dispatch" (extensibility-core layer) is traded against "Traceability" (observability layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Traceability" and choosing an explicit operating point.

### Runtime Extensibility against Predictability

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Runtime Extensibility](21-Ontology.Principles#arch-runtime-extensibility) · Layer: [Extensibility Core](25-Ontology.Schema#layer-extensibility-core)

Scope of the second
[Predictability](21-Ontology.Principles#arch-predictability) · Layer: [Computation Core](25-Ontology.Schema#layer-computation-core)

Rule
"runtime-extensibility" (extensibility-core layer) is traded against "Predictability" (computation-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Predictability" and choosing an explicit operating point.

### Runtime Extensibility against Security

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Runtime Extensibility](21-Ontology.Principles#arch-runtime-extensibility) · Layer: [Extensibility Core](25-Ontology.Schema#layer-extensibility-core)

Scope of the second
[Security](22-Ontology.Lexicon#lex-security) · Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Rule
"runtime-extensibility" (extensibility-core layer) is traded against "Security" (security-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Security" and choosing an explicit operating point.

### Scalability against Simplicity

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Scalability](21-Ontology.Principles#arch-scalability) · Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Scope of the second
[Simplicity](22-Ontology.Lexicon#lex-simplicity) · Layer: [Human Factors](25-Ontology.Schema#layer-human-factors)

Rule
"scalability" (performance-core layer) is traded against "Simplicity" (human-factors layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Simplicity" and choosing an explicit operating point.

### Scalability against Consistency

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Scalability](21-Ontology.Principles#arch-scalability) · Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Scope of the second
[Consistency](21-Ontology.Principles#arch-consistency) · Layer: [Atomic Boundary](25-Ontology.Schema#layer-atomic-boundary)

Rule
"scalability" (performance-core layer) is traded against "Consistency" (atomic-boundary layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Consistency" and choosing an explicit operating point.

### Horizontal Scaling against Distributed Coordination

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Horizontal Scaling](21-Ontology.Principles#arch-horizontal-scaling) · Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Scope of the second
[Distributed Coordination](22-Ontology.Lexicon#lex-distributed-coordination) · Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Rule
"horizontal-scaling" (performance-core layer) is traded against "Distributed Coordination" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Distributed Coordination" and choosing an explicit operating point.

### Vertical Scaling against Cost/Limit

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Vertical Scaling](21-Ontology.Principles#arch-vertical-scaling) · Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Scope of the second
[Cost/Limit](22-Ontology.Lexicon#lex-cost-limit) · Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Rule
"vertical-scaling" (performance-core layer) is traded against "Cost/Limit" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Cost/Limit" and choosing an explicit operating point.

### Elasticity against Warm-Up Latency

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Elasticity](21-Ontology.Principles#arch-elasticity) · Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Scope of the second
[Warm-Up Latency](22-Ontology.Lexicon#lex-warm-up-latency) · Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Rule
"elasticity" (performance-core layer) is traded against "Warm-Up Latency" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Warm-Up Latency" and choosing an explicit operating point.

### Load Balancing against Session Affinity

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Load Balancing](21-Ontology.Principles#arch-load-balancing) · Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Scope of the second
[Session Affinity](22-Ontology.Lexicon#lex-session-affinity) · Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Rule
"load-balancing" (performance-core layer) is traded against "Session Affinity" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Session Affinity" and choosing an explicit operating point.

### Sharding against Cross-Shard Queries

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Sharding](21-Ontology.Principles#arch-sharding) · Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Scope of the second
[Cross-Shard Queries](22-Ontology.Lexicon#lex-cross-shard-queries) · Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Rule
"sharding" (performance-core layer) is traded against "Cross-Shard Queries" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Cross-Shard Queries" and choosing an explicit operating point.

### Partitioning against Rebalancing Complexity

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Partitioning](21-Ontology.Principles#arch-partitioning) · Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Scope of the second
[Rebalancing Complexity](22-Ontology.Lexicon#lex-rebalancing-complexity) · Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Rule
"partitioning" (performance-core layer) is traded against "Rebalancing Complexity" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Rebalancing Complexity" and choosing an explicit operating point.

### Caching against Consistency

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Caching](21-Ontology.Principles#arch-caching) · Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Scope of the second
[Consistency](21-Ontology.Principles#arch-consistency) · Layer: [Atomic Boundary](25-Ontology.Schema#layer-atomic-boundary)

Rule
"caching" (performance-core layer) is traded against "Consistency" (atomic-boundary layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Consistency" and choosing an explicit operating point.

### Caching against Always-Fresh Reads

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Caching](21-Ontology.Principles#arch-caching) · Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Scope of the second
[Always-Fresh Reads](22-Ontology.Lexicon#lex-always-fresh-reads) · Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Rule
"caching" (performance-core layer) is traded against "Always-Fresh Reads" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Always-Fresh Reads" and choosing an explicit operating point.

### Statelessness against State Access Latency

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Statelessness](21-Ontology.Principles#arch-statelessness) · Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Scope of the second
[State Access Latency](22-Ontology.Lexicon#lex-state-access-latency) · Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Rule
"statelessness" (performance-core layer) is traded against "State Access Latency" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "State Access Latency" and choosing an explicit operating point.

### Concurrency against Complexity

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Concurrency](21-Ontology.Principles#arch-concurrency) · Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Scope of the second
[Complexity](22-Ontology.Lexicon#lex-complexity) · Layer: [Human Factors](25-Ontology.Schema#layer-human-factors)

Rule
"concurrency" (performance-core layer) is traded against "Complexity" (human-factors layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Complexity" and choosing an explicit operating point.

### Parallelism against Coordination Overhead

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Parallelism](21-Ontology.Principles#arch-parallelism) · Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Scope of the second
[Coordination Overhead](22-Ontology.Lexicon#lex-coordination-overhead) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Rule
"parallelism" (performance-core layer) is traded against "Coordination Overhead" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Coordination Overhead" and choosing an explicit operating point.

### Throughput against Latency

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Throughput](21-Ontology.Principles#arch-throughput) · Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Scope of the second
[Latency](21-Ontology.Principles#arch-latency) · Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Rule
"throughput" (performance-core layer) is traded against "Latency" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Latency" and choosing an explicit operating point.

### Latency against Throughput/Batching

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Latency](21-Ontology.Principles#arch-latency) · Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Scope of the second
[Throughput/Batching](22-Ontology.Lexicon#lex-throughput-batching) · Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Rule
"latency" (performance-core layer) is traded against "Throughput/Batching" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Throughput/Batching" and choosing an explicit operating point.

### Performance Engineering against Maintainability

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Performance Engineering](21-Ontology.Principles#arch-performance-engineering) · Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Scope of the second
[Maintainability](22-Ontology.Lexicon#lex-maintainability) · Layer: [Human Factors](25-Ontology.Schema#layer-human-factors)

Rule
"performance-engineering" (performance-core layer) is traded against "Maintainability" (human-factors layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Maintainability" and choosing an explicit operating point.

### Algorithmic Efficiency against Implementation Simplicity

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Algorithmic Efficiency](21-Ontology.Principles#arch-algorithmic-efficiency) · Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Scope of the second
[Implementation Simplicity](22-Ontology.Lexicon#lex-implementation-simplicity) · Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Rule
"algorithmic-efficiency" (performance-core layer) is traded against "Implementation Simplicity" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Implementation Simplicity" and choosing an explicit operating point.

### Time Complexity against Space Complexity

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Time Complexity](21-Ontology.Principles#arch-time-complexity) · Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Scope of the second
[Space Complexity](21-Ontology.Principles#arch-space-complexity) · Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Rule
"time-complexity" (performance-core layer) is traded against "Space Complexity" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Space Complexity" and choosing an explicit operating point.

### Big O Notation against Constant-Factor Practicality

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Big O Notation](21-Ontology.Principles#arch-big-o-notation) · Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Scope of the second
[Constant-Factor Practicality](22-Ontology.Lexicon#lex-constant-factor-practicality) · Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Rule
"big-o-notation" (performance-core layer) is traded against "Constant-Factor Practicality" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Constant-Factor Practicality" and choosing an explicit operating point.

### Optimization against Readability/Maintainability

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Optimization](21-Ontology.Principles#arch-optimization) · Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Scope of the second
[Readability/Maintainability](22-Ontology.Lexicon#lex-readability-maintainability) · Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Rule
"optimization" (performance-core layer) is traded against "Readability/Maintainability" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Readability/Maintainability" and choosing an explicit operating point.

### Profiling against Measurement Overhead

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Profiling](21-Ontology.Principles#arch-profiling) · Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Scope of the second
[Measurement Overhead](22-Ontology.Lexicon#lex-measurement-overhead) · Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Rule
"profiling" (performance-core layer) is traded against "Measurement Overhead" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Measurement Overhead" and choosing an explicit operating point.

### Benchmarking against Environment Drift

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Benchmarking](21-Ontology.Principles#arch-benchmarking) · Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Scope of the second
[Environment Drift](22-Ontology.Lexicon#lex-environment-drift) · Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Rule
"benchmarking" (performance-core layer) is traded against "Environment Drift" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Environment Drift" and choosing an explicit operating point.

### Bottleneck Analysis against Distributed Complexity

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Bottleneck Analysis](21-Ontology.Principles#arch-bottleneck-analysis) · Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Scope of the second
[Distributed Complexity](22-Ontology.Lexicon#lex-distributed-complexity) · Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Rule
"bottleneck-analysis" (performance-core layer) is traded against "Distributed Complexity" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Distributed Complexity" and choosing an explicit operating point.

### Resource Utilization against Over-Provisioning

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Resource Utilization](21-Ontology.Principles#arch-resource-utilization) · Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Scope of the second
[Over-Provisioning](22-Ontology.Lexicon#lex-over-provisioning) · Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Rule
"resource-utilization" (performance-core layer) is traded against "Over-Provisioning" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Over-Provisioning" and choosing an explicit operating point.

### Rate Limiting against User Experience

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Rate Limiting](21-Ontology.Principles#arch-rate-limiting) · Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Scope of the second
[User Experience](22-Ontology.Lexicon#lex-user-experience) · Layer: [Human Factors](25-Ontology.Schema#layer-human-factors)

Rule
"rate-limiting" (performance-core layer) is traded against "User Experience" (human-factors layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "User Experience" and choosing an explicit operating point.

### Memory Efficiency against CPU Cost

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Memory Efficiency](21-Ontology.Principles#arch-memory-efficiency) · Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Scope of the second
[CPU Cost](22-Ontology.Lexicon#lex-cpu-cost) · Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Rule
"memory-efficiency" (performance-core layer) is traded against "CPU Cost" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "CPU Cost" and choosing an explicit operating point.

### CDN / Edge Caching against Cache Invalidation

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[CDN / Edge Caching](21-Ontology.Principles#arch-cdn-edge-caching) · Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Scope of the second
[Cache Invalidation](22-Ontology.Lexicon#lex-cache-invalidation) · Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Rule
"cdn-edge-caching" (performance-core layer) is traded against "Cache Invalidation" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Cache Invalidation" and choosing an explicit operating point.

### Read Replica against Read-Your-Writes Consistency

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Read Replica](21-Ontology.Principles#arch-read-replica) · Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Scope of the second
[Read-Your-Writes Consistency](22-Ontology.Lexicon#lex-read-your-writes-consistency) · Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Rule
"read-replica" (performance-core layer) is traded against "Read-Your-Writes Consistency" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Read-Your-Writes Consistency" and choosing an explicit operating point.

### Queuing Theory against Model Assumptions

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Queuing Theory](21-Ontology.Principles#arch-queuing-theory) · Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Scope of the second
[Model Assumptions](22-Ontology.Lexicon#lex-model-assumptions) · Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Rule
"queuing-theory" (performance-core layer) is traded against "Model Assumptions" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Model Assumptions" and choosing an explicit operating point.

### Schema Validation against Flexible Input

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Schema Validation](21-Ontology.Principles#arch-schema-validation) · Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Scope of the second
[Flexible Input](22-Ontology.Lexicon#lex-flexible-input) · Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Rule
"schema-validation" (contracts-core layer) is traded against "Flexible Input" (contracts-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Flexible Input" and choosing an explicit operating point.

### Type Safety against Rapid Scripting

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Type Safety](21-Ontology.Principles#arch-type-safety) · Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Scope of the second
[Rapid Scripting](22-Ontology.Lexicon#lex-rapid-scripting) · Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Rule
"type-safety" (contracts-core layer) is traded against "Rapid Scripting" (contracts-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Rapid Scripting" and choosing an explicit operating point.

### Canonical Model against Bounded Context Autonomy

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Canonical Model](21-Ontology.Principles#arch-canonical-model) · Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Scope of the second
[Bounded Context Autonomy](22-Ontology.Lexicon#lex-bounded-context-autonomy) · Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Rule
"canonical-model" (contracts-core layer) is traded against "Bounded Context Autonomy" (contracts-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Bounded Context Autonomy" and choosing an explicit operating point.

### Canonical Data Model against Bounded Context Purity

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Canonical Data Model](21-Ontology.Principles#arch-canonical-data-model) · Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Scope of the second
[Bounded Context Purity](22-Ontology.Lexicon#lex-bounded-context-purity) · Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Rule
"canonical-data-model" (contracts-core layer) is traded against "Bounded Context Purity" (contracts-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Bounded Context Purity" and choosing an explicit operating point.

### Canonical Data Model against Local Model Autonomy

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Canonical Data Model](21-Ontology.Principles#arch-canonical-data-model) · Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Scope of the second
[Local Model Autonomy](22-Ontology.Lexicon#lex-local-model-autonomy) · Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Rule
"canonical-data-model" (contracts-core layer) is traded against "Local Model Autonomy" (contracts-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Local Model Autonomy" and choosing an explicit operating point.

### Canonical Schema against Service-Specific Schemas

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Canonical Schema](21-Ontology.Principles#arch-canonical-schema) · Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Scope of the second
[Service-Specific Schemas](22-Ontology.Lexicon#lex-service-specific-schemas) · Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Rule
"canonical-schema" (contracts-core layer) is traded against "Service-Specific Schemas" (contracts-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Service-Specific Schemas" and choosing an explicit operating point.

### Canonicalization against Lossless Preservation

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Canonicalization](21-Ontology.Principles#arch-canonicalization) · Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Scope of the second
[Lossless Preservation](22-Ontology.Lexicon#lex-lossless-preservation) · Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Rule
"canonicalization" (contracts-core layer) is traded against "Lossless Preservation" (contracts-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Lossless Preservation" and choosing an explicit operating point.

### Single Source of Truth against Availability

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Single Source of Truth](21-Ontology.Principles#arch-single-source-of-truth) · Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Scope of the second
[Availability](22-Ontology.Lexicon#lex-availability) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Rule
"single-source-of-truth" (contracts-core layer) is traded against "Availability" (correctness-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Availability" and choosing an explicit operating point.

### Single Source of Truth against Decentralization

- Mechanism: scope-separation
- Derived from the layers

Details

Scope of the first
[Single Source of Truth](21-Ontology.Principles#arch-single-source-of-truth) · Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Scope of the second
[Decentralization](21-Ontology.Principles#arch-decentralization) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Rule
"single-source-of-truth" governs the contracts-core layer and "Decentralization" the execution-core layer — two principles in different layers; apply each within its own layer instead of trading one off inside the other.

### Semantic Consistency against Polysemy Across Contexts

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Semantic Consistency](21-Ontology.Principles#arch-semantic-consistency) · Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Scope of the second
[Polysemy Across Contexts](22-Ontology.Lexicon#lex-polysemy-across-contexts) · Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Rule
"semantic-consistency" (contracts-core layer) is traded against "Polysemy Across Contexts" (contracts-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Polysemy Across Contexts" and choosing an explicit operating point.

### Ubiquitous Language against Cross-Context Terminology

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Ubiquitous Language](21-Ontology.Principles#arch-ubiquitous-language) · Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Scope of the second
[Cross-Context Terminology](22-Ontology.Lexicon#lex-cross-context-terminology) · Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Rule
"ubiquitous-language" (contracts-core layer) is traded against "Cross-Context Terminology" (contracts-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Cross-Context Terminology" and choosing an explicit operating point.

### Intent-Revealing Interface against Concise Naming

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Intent-Revealing Interface](21-Ontology.Principles#arch-intent-revealing-interface) · Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Scope of the second
[Concise Naming](22-Ontology.Lexicon#lex-concise-naming) · Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Rule
"intent-revealing-interface" (contracts-core layer) is traded against "Concise Naming" (contracts-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Concise Naming" and choosing an explicit operating point.

### Principle of Least Surprise against Clever Abstractions

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Principle of Least Surprise](21-Ontology.Principles#arch-principle-of-least-surprise) · Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Scope of the second
[Clever Abstractions](22-Ontology.Lexicon#lex-clever-abstractions) · Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Rule
"principle-of-least-surprise" (contracts-core layer) is traded against "Clever Abstractions" (contracts-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Clever Abstractions" and choosing an explicit operating point.

### Security by Design against Developer Ergonomics

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Security by Design](21-Ontology.Principles#arch-security-by-design) · Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Scope of the second
[Developer Ergonomics](22-Ontology.Lexicon#lex-developer-ergonomics) · Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Rule
"security-by-design" (security-core layer) is traded against "Developer Ergonomics" (security-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Developer Ergonomics" and choosing an explicit operating point.

### Defense in Depth against Complexity

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Defense in Depth](21-Ontology.Principles#arch-defense-in-depth) · Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Scope of the second
[Complexity](22-Ontology.Lexicon#lex-complexity) · Layer: [Human Factors](25-Ontology.Schema#layer-human-factors)

Rule
"defense-in-depth" (security-core layer) is traded against "Complexity" (human-factors layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Complexity" and choosing an explicit operating point.

### Least Privilege against Operational Convenience

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Least Privilege](21-Ontology.Principles#arch-least-privilege) · Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Scope of the second
[Operational Convenience](22-Ontology.Lexicon#lex-operational-convenience) · Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Rule
"least-privilege" (security-core layer) is traded against "Operational Convenience" (security-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Operational Convenience" and choosing an explicit operating point.

### Zero Trust Architecture against Latency/Complexity

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Zero Trust Architecture](21-Ontology.Principles#arch-zero-trust-architecture) · Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Scope of the second
[Latency/Complexity](22-Ontology.Lexicon#lex-latency-complexity) · Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Rule
"zero-trust-architecture" (security-core layer) is traded against "Latency/Complexity" (security-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Latency/Complexity" and choosing an explicit operating point.

### Secure by Default against Ease of Initial Use

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Secure by Default](21-Ontology.Principles#arch-secure-by-default) · Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Scope of the second
[Ease of Initial Use](22-Ontology.Lexicon#lex-ease-of-initial-use) · Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Rule
"secure-by-default" (security-core layer) is traded against "Ease of Initial Use" (security-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Ease of Initial Use" and choosing an explicit operating point.

### Attack Surface Reduction against Feature Exposure

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Attack Surface Reduction](21-Ontology.Principles#arch-attack-surface-reduction) · Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Scope of the second
[Feature Exposure](22-Ontology.Lexicon#lex-feature-exposure) · Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Rule
"attack-surface-reduction" (security-core layer) is traded against "Feature Exposure" (security-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Feature Exposure" and choosing an explicit operating point.

### Threat Modeling against Delivery Speed

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Threat Modeling](21-Ontology.Principles#arch-threat-modeling) · Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Scope of the second
[Delivery Speed](22-Ontology.Lexicon#lex-delivery-speed) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Rule
"threat-modeling" (security-core layer) is traded against "Delivery Speed" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Delivery Speed" and choosing an explicit operating point.

### Authentication against User Experience

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Authentication](21-Ontology.Principles#arch-authentication) · Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Scope of the second
[User Experience](22-Ontology.Lexicon#lex-user-experience) · Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Rule
"authentication" (security-core layer) is traded against "UX" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "UX" and choosing an explicit operating point.

### Authorization against Policy Complexity

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Authorization](21-Ontology.Principles#arch-authorization) · Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Scope of the second
[Policy Complexity](22-Ontology.Lexicon#lex-policy-complexity) · Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Rule
"authorization" (security-core layer) is traded against "Policy Complexity" (security-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Policy Complexity" and choosing an explicit operating point.

### Access Control against Usability

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Access Control](21-Ontology.Principles#arch-access-control) · Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Scope of the second
[Usability](22-Ontology.Lexicon#lex-usability) · Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Rule
"access-control" (security-core layer) is traded against "Usability" (security-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Usability" and choosing an explicit operating point.

### RBAC against Role Explosion

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[RBAC](21-Ontology.Principles#arch-role-based-access-control) · Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Scope of the second
[Role Explosion](22-Ontology.Lexicon#lex-role-explosion) · Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Rule
"role-based-access-control" (security-core layer) is traded against "Role Explosion" (security-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Role Explosion" and choosing an explicit operating point.

### ABAC against Policy Complexity

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[ABAC](21-Ontology.Principles#arch-attribute-based-access-control) · Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Scope of the second
[Policy Complexity](22-Ontology.Lexicon#lex-policy-complexity) · Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Rule
"attribute-based-access-control" (security-core layer) is traded against "Policy Complexity" (security-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Policy Complexity" and choosing an explicit operating point.

### Input Validation against Input Flexibility

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Input Validation](21-Ontology.Principles#arch-input-validation) · Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Scope of the second
[Input Flexibility](22-Ontology.Lexicon#lex-input-flexibility) · Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Rule
"input-validation" (security-core layer) is traded against "Input Flexibility" (security-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Input Flexibility" and choosing an explicit operating point.

### Output Encoding against Formatting Flexibility

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Output Encoding](21-Ontology.Principles#arch-output-encoding) · Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Scope of the second
[Formatting Flexibility](22-Ontology.Lexicon#lex-formatting-flexibility) · Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Rule
"output-encoding" (security-core layer) is traded against "Formatting Flexibility" (security-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Formatting Flexibility" and choosing an explicit operating point.

### Encryption at Rest against Key Operations

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Encryption at Rest](21-Ontology.Principles#arch-encryption-at-rest) · Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Scope of the second
[Key Operations](22-Ontology.Lexicon#lex-key-operations) · Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Rule
"encryption-at-rest" (security-core layer) is traded against "Key Operations" (security-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Key Operations" and choosing an explicit operating point.

### Encryption in Transit against Certificate Management

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Encryption in Transit](21-Ontology.Principles#arch-encryption-in-transit) · Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Scope of the second
[Certificate Management](22-Ontology.Lexicon#lex-certificate-management) · Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Rule
"encryption-in-transit" (security-core layer) is traded against "Certificate Management" (security-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Certificate Management" and choosing an explicit operating point.

### Secrets Management against Operational Complexity

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Secrets Management](21-Ontology.Principles#arch-secrets-management) · Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Scope of the second
[Operational Complexity](22-Ontology.Lexicon#lex-operational-complexity) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Rule
"secrets-management" (security-core layer) is traded against "Operational Complexity" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Operational Complexity" and choosing an explicit operating point.

### Privacy by Design against Analytics/Personalization

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Privacy by Design](21-Ontology.Principles#arch-privacy-by-design) · Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Scope of the second
[Analytics/Personalization](22-Ontology.Lexicon#lex-analytics-personalization) · Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Rule
"privacy-by-design" (security-core layer) is traded against "Analytics/Personalization" (security-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Analytics/Personalization" and choosing an explicit operating point.

### Compliance against Delivery Speed

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Compliance](21-Ontology.Principles#arch-compliance) · Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Scope of the second
[Delivery Speed](22-Ontology.Lexicon#lex-delivery-speed) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Rule
"compliance" (security-core layer) is traded against "Delivery Speed" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Delivery Speed" and choosing an explicit operating point.

### Governance against Team Velocity

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Governance](21-Ontology.Principles#arch-governance) · Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Scope of the second
[Team Velocity](22-Ontology.Lexicon#lex-team-velocity) · Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Rule
"governance" (security-core layer) is traded against "Team Velocity" (security-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Team Velocity" and choosing an explicit operating point.

### Policy Enforcement against False Positives

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Policy Enforcement](21-Ontology.Principles#arch-policy-enforcement) · Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Scope of the second
[False Positives](22-Ontology.Lexicon#lex-false-positives) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Rule
"policy-enforcement" (security-core layer) is traded against "False Positives" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "False Positives" and choosing an explicit operating point.

### Policy as Code against Policy Maintenance

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Policy as Code](21-Ontology.Principles#arch-policy-as-code) · Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Scope of the second
[Policy Maintenance](22-Ontology.Lexicon#lex-policy-maintenance) · Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Rule
"policy-as-code" (security-core layer) is traded against "Policy Maintenance" (security-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Policy Maintenance" and choosing an explicit operating point.

### Risk Management against Speed

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Risk Management](21-Ontology.Principles#arch-risk-management) · Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Scope of the second
[Speed](22-Ontology.Lexicon#lex-speed) · Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Rule
"risk-management" (security-core layer) is traded against "Speed" (security-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Speed" and choosing an explicit operating point.

### Continuous Compliance against Pipeline Complexity

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Continuous Compliance](21-Ontology.Principles#arch-continuous-compliance) · Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Scope of the second
[Pipeline Complexity](22-Ontology.Lexicon#lex-pipeline-complexity) · Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Rule
"continuous-compliance" (security-core layer) is traded against "Pipeline Complexity" (security-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Pipeline Complexity" and choosing an explicit operating point.

### CSRF Protection against Client Complexity

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[CSRF Protection](21-Ontology.Principles#arch-csrf-protection) · Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Scope of the second
[Client Complexity](22-Ontology.Lexicon#lex-client-complexity) · Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Rule
"csrf-protection" (security-core layer) is traded against "Client Complexity" (security-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Client Complexity" and choosing an explicit operating point.

### Parameterized Queries against Dynamic Query Flexibility

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Parameterized Queries](21-Ontology.Principles#arch-parameterized-queries) · Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Scope of the second
[Dynamic Query Flexibility](22-Ontology.Lexicon#lex-dynamic-query-flexibility) · Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Rule
"parameterized-queries" (security-core layer) is traded against "Dynamic Query Flexibility" (security-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Dynamic Query Flexibility" and choosing an explicit operating point.

### Session Management against User Convenience

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Session Management](21-Ontology.Principles#arch-session-management) · Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Scope of the second
[User Convenience](22-Ontology.Lexicon#lex-user-convenience) · Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Rule
"session-management" (security-core layer) is traded against "User Convenience" (security-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "User Convenience" and choosing an explicit operating point.

### Self-Healing Architecture against Automation Risk

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Self-Healing Architecture](21-Ontology.Principles#arch-self-healing-architecture) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Scope of the second
[Automation Risk](22-Ontology.Lexicon#lex-automation-risk) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Rule
"self-healing-architecture" (correctness-core layer) is traded against "Automation Risk" (correctness-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Automation Risk" and choosing an explicit operating point.

### Autonomous Recovery against False Recovery Actions

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Autonomous Recovery](21-Ontology.Principles#arch-autonomous-recovery) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Scope of the second
[False Recovery Actions](22-Ontology.Lexicon#lex-false-recovery-actions) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Rule
"autonomous-recovery" (correctness-core layer) is traded against "False Recovery Actions" (correctness-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "False Recovery Actions" and choosing an explicit operating point.

### Health Checks against False Positives

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Health Checks](21-Ontology.Principles#arch-health-checks) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Scope of the second
[False Positives](22-Ontology.Lexicon#lex-false-positives) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Rule
"health-checks" (correctness-core layer) is traded against "False Positives" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "False Positives" and choosing an explicit operating point.

### Failover against Consistency

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Failover](21-Ontology.Principles#arch-failover) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Scope of the second
[Consistency](21-Ontology.Principles#arch-consistency) · Layer: [Atomic Boundary](25-Ontology.Schema#layer-atomic-boundary)

Rule
"failover" (correctness-core layer) is traded against "Consistency" (atomic-boundary layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Consistency" and choosing an explicit operating point.

### Redundancy against Cost

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Redundancy](21-Ontology.Principles#arch-redundancy) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Scope of the second
[Cost](22-Ontology.Lexicon#lex-cost) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Rule
"redundancy" (correctness-core layer) is traded against "Cost" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Cost" and choosing an explicit operating point.

### Replication against Consistency Lag

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Replication](21-Ontology.Principles#arch-replication) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Scope of the second
[Consistency Lag](22-Ontology.Lexicon#lex-consistency-lag) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Rule
"replication" (correctness-core layer) is traded against "Consistency Lag" (correctness-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Consistency Lag" and choosing an explicit operating point.

### Auto-Scaling against Cost/Cold Start

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Auto-Scaling](21-Ontology.Principles#arch-auto-scaling) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Scope of the second
[Cost/Cold Start](22-Ontology.Lexicon#lex-cost-cold-start) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Rule
"auto-scaling" (correctness-core layer) is traded against "Cost/Cold Start" (correctness-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Cost/Cold Start" and choosing an explicit operating point.

### Auto-Scaling against Fixed Capacity

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Auto-Scaling](21-Ontology.Principles#arch-auto-scaling) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Scope of the second
[Fixed Capacity](22-Ontology.Lexicon#lex-fixed-capacity) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Rule
"auto-scaling" (correctness-core layer) is traded against "Fixed Capacity" (correctness-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Fixed Capacity" and choosing an explicit operating point.

### Auto-Remediation against Unsafe Automation

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Auto-Remediation](21-Ontology.Principles#arch-auto-remediation) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Scope of the second
[Unsafe Automation](22-Ontology.Lexicon#lex-unsafe-automation) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Rule
"auto-remediation" (correctness-core layer) is traded against "Unsafe Automation" (correctness-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Unsafe Automation" and choosing an explicit operating point.

### Auto-Remediation against Manual Remediation

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Auto-Remediation](21-Ontology.Principles#arch-auto-remediation) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Scope of the second
[Manual Remediation](22-Ontology.Lexicon#lex-manual-remediation) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Rule
"auto-remediation" (correctness-core layer) is traded against "Manual Remediation" (correctness-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Manual Remediation" and choosing an explicit operating point.

### Rollback against Data Migration Compatibility

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Rollback](21-Ontology.Principles#arch-rollback) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Scope of the second
[Data Migration Compatibility](22-Ontology.Lexicon#lex-data-migration-compatibility) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Rule
"rollback" (correctness-core layer) is traded against "Data Migration Compatibility" (correctness-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Data Migration Compatibility" and choosing an explicit operating point.

### Blue-Green Deployment against Infrastructure Cost

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Blue-Green Deployment](21-Ontology.Principles#arch-blue-green-deployment) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Scope of the second
[Infrastructure Cost](22-Ontology.Lexicon#lex-infrastructure-cost) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Rule
"blue-green-deployment" (correctness-core layer) is traded against "Infrastructure Cost" (correctness-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Infrastructure Cost" and choosing an explicit operating point.

### Canary Deployment against Rollout Complexity

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Canary Deployment](21-Ontology.Principles#arch-canary-deployment) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Scope of the second
[Rollout Complexity](22-Ontology.Lexicon#lex-rollout-complexity) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Rule
"canary-deployment" (correctness-core layer) is traded against "Rollout Complexity" (correctness-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Rollout Complexity" and choosing an explicit operating point.

### Chaos Engineering against Production Risk

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Chaos Engineering](21-Ontology.Principles#arch-chaos-engineering) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Scope of the second
[Production Risk](22-Ontology.Lexicon#lex-production-risk) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Rule
"chaos-engineering" (correctness-core layer) is traded against "Production Risk" (correctness-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Production Risk" and choosing an explicit operating point.

### Graceful Shutdown against Shutdown Latency

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Graceful Shutdown](21-Ontology.Principles#arch-graceful-shutdown) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Scope of the second
[Shutdown Latency](22-Ontology.Lexicon#lex-shutdown-latency) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Rule
"graceful-shutdown" (correctness-core layer) is traded against "Shutdown Latency" (correctness-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Shutdown Latency" and choosing an explicit operating point.

### RAID Redundancy against Write Amplification

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[RAID Redundancy](21-Ontology.Principles#arch-raid-redundancy) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Scope of the second
[Write Amplification](22-Ontology.Lexicon#lex-write-amplification) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Rule
"raid-redundancy" (correctness-core layer) is traded against "Write Amplification" (correctness-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Write Amplification" and choosing an explicit operating point.

### Interface Segregation Principle (ISP) against Interface Proliferation

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Interface Segregation Principle (ISP)](21-Ontology.Principles#arch-interface-segregation) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Scope of the second
[Interface Proliferation](22-Ontology.Lexicon#lex-interface-proliferation) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Rule
"interface-segregation" (structural-core layer) is traded against "Interface Proliferation" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Interface Proliferation" and choosing an explicit operating point.

### Dependency Inversion Principle (DIP) against Runtime Indirection

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Dependency Inversion Principle (DIP)](21-Ontology.Principles#arch-dependency-inversion) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Scope of the second
[Runtime Indirection](22-Ontology.Lexicon#lex-runtime-indirection) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Rule
"dependency-inversion" (structural-core layer) is traded against "Runtime Indirection" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Runtime Indirection" and choosing an explicit operating point.

### Open/Closed Principle (OCP) against Simplicity

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Open/Closed Principle (OCP)](21-Ontology.Principles#arch-open-closed) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Scope of the second
[Simplicity](22-Ontology.Lexicon#lex-simplicity) · Layer: [Human Factors](25-Ontology.Schema#layer-human-factors)

Rule
"open-closed" (structural-core layer) is traded against "Simplicity" (human-factors layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Simplicity" and choosing an explicit operating point.

### Liskov Substitution Principle (LSP) against Narrow Specialized Behavior

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Liskov Substitution Principle (LSP)](21-Ontology.Principles#arch-liskov-substitution) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Scope of the second
[Narrow Specialized Behavior](22-Ontology.Lexicon#lex-narrow-specialized-behavior) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Rule
"liskov-substitution" (structural-core layer) is traded against "Narrow Specialized Behavior" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Narrow Specialized Behavior" and choosing an explicit operating point.

### Polymorphism against Traceability

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Polymorphism](21-Ontology.Principles#arch-polymorphism) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Scope of the second
[Traceability](21-Ontology.Principles#arch-traceability) · Layer: [Observability](25-Ontology.Schema#layer-observability)

Rule
"polymorphism" (structural-core layer) is traded against "Traceability" (observability layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Traceability" and choosing an explicit operating point.

### Streaming Architecture against Ordering/State

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Streaming Architecture](21-Ontology.Principles#arch-streaming-architecture) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Scope of the second
[Ordering/State](22-Ontology.Lexicon#lex-ordering-state) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Rule
"streaming-architecture" (execution-core layer) is traded against "Ordering/State" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Ordering/State" and choosing an explicit operating point.

### Streaming Architecture against Batch-Only Processing

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Streaming Architecture](21-Ontology.Principles#arch-streaming-architecture) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Scope of the second
[Batch-Only Processing](22-Ontology.Lexicon#lex-batch-only-processing) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Rule
"streaming-architecture" (execution-core layer) is traded against "Batch-Only Processing" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Batch-Only Processing" and choosing an explicit operating point.

### Single-Pass Processing against Global Optimization

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Single-Pass Processing](21-Ontology.Principles#arch-single-pass-processing) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Scope of the second
[Global Optimization](22-Ontology.Lexicon#lex-global-optimization) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Rule
"single-pass-processing" (execution-core layer) is traded against "Global Optimization" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Global Optimization" and choosing an explicit operating point.

### Single-Pass Processing against Multi-Pass Full Materialization

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Single-Pass Processing](21-Ontology.Principles#arch-single-pass-processing) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Scope of the second
[Multi-Pass Full Materialization](22-Ontology.Lexicon#lex-multi-pass-full-materialization) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Rule
"single-pass-processing" (execution-core layer) is traded against "Multi-Pass Full Materialization" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Multi-Pass Full Materialization" and choosing an explicit operating point.

### Pipeline Architecture against Error Propagation/Debugging

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Pipeline Architecture](21-Ontology.Principles#arch-pipeline-architecture) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Scope of the second
[Error Propagation/Debugging](22-Ontology.Lexicon#lex-error-propagation-debugging) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Rule
"pipeline-architecture" (execution-core layer) is traded against "Error Propagation/Debugging" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Error Propagation/Debugging" and choosing an explicit operating point.

### Lazy Evaluation against Debuggability/Resource Lifetime

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Lazy Evaluation](21-Ontology.Principles#arch-lazy-evaluation) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Scope of the second
[Debuggability/Resource Lifetime](22-Ontology.Lexicon#lex-debuggability-resource-lifetime) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Rule
"lazy-evaluation" (execution-core layer) is traded against "Debuggability/Resource Lifetime" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Debuggability/Resource Lifetime" and choosing an explicit operating point.

### Lazy Evaluation against Eager Full Materialization

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Lazy Evaluation](21-Ontology.Principles#arch-lazy-evaluation) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Scope of the second
[Eager Full Materialization](22-Ontology.Lexicon#lex-eager-full-materialization) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Rule
"lazy-evaluation" (execution-core layer) is traded against "Eager Full Materialization" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Eager Full Materialization" and choosing an explicit operating point.

### Sequential Access against Lookup Performance

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Sequential Access](21-Ontology.Principles#arch-sequential-access) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Scope of the second
[Lookup Performance](22-Ontology.Lexicon#lex-lookup-performance) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Rule
"sequential-access" (execution-core layer) is traded against "Lookup Performance" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Lookup Performance" and choosing an explicit operating point.

### Sequential Access against Random Access Requirement

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Sequential Access](21-Ontology.Principles#arch-sequential-access) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Scope of the second
[Random Access Requirement](22-Ontology.Lexicon#lex-random-access-requirement) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Rule
"sequential-access" (execution-core layer) is traded against "Random Access Requirement" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Random Access Requirement" and choosing an explicit operating point.

### Forward-Only Processing against Complex Grammar/Global State

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Forward-Only Processing](21-Ontology.Principles#arch-forward-only-processing) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Scope of the second
[Complex Grammar/Global State](22-Ontology.Lexicon#lex-complex-grammar-global-state) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Rule
"forward-only-processing" (execution-core layer) is traded against "Complex Grammar/Global State" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Complex Grammar/Global State" and choosing an explicit operating point.

### Forward-Only Processing against Backtracking Algorithm

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Forward-Only Processing](21-Ontology.Principles#arch-forward-only-processing) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Scope of the second
[Backtracking Algorithm](22-Ontology.Lexicon#lex-backtracking-algorithm) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Rule
"forward-only-processing" (execution-core layer) is traded against "Backtracking Algorithm" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Backtracking Algorithm" and choosing an explicit operating point.

### Dataflow Architecture against State Coordination

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Dataflow Architecture](21-Ontology.Principles#arch-dataflow-architecture) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Scope of the second
[State Coordination](22-Ontology.Lexicon#lex-state-coordination) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Rule
"dataflow-architecture" (execution-core layer) is traded against "State Coordination" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "State Coordination" and choosing an explicit operating point.

### Stateless Processing against Stateful Business Rules

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Stateless Processing](21-Ontology.Principles#arch-stateless-processing) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Scope of the second
[Stateful Business Rules](22-Ontology.Lexicon#lex-stateful-business-rules) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Rule
"stateless-processing" (execution-core layer) is traded against "Stateful Business Rules" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Stateful Business Rules" and choosing an explicit operating point.

### Windowing against Late-Data Handling

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Windowing](21-Ontology.Principles#arch-windowing) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Scope of the second
[Late-Data Handling](22-Ontology.Lexicon#lex-late-data-handling) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Rule
"windowing" (execution-core layer) is traded against "Late-Data Handling" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Late-Data Handling" and choosing an explicit operating point.

### Fan-out/Fan-in against Coordination Overhead

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Fan-out/Fan-in](21-Ontology.Principles#arch-fan-out-fan-in) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Scope of the second
[Coordination Overhead](22-Ontology.Lexicon#lex-coordination-overhead) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Rule
"fan-out-fan-in" (execution-core layer) is traded against "Coordination Overhead" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Coordination Overhead" and choosing an explicit operating point.

### Fan-out/Fan-in against Serial Item Processing

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Fan-out/Fan-in](21-Ontology.Principles#arch-fan-out-fan-in) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Scope of the second
[Serial Item Processing](22-Ontology.Lexicon#lex-serial-item-processing) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Rule
"fan-out-fan-in" (execution-core layer) is traded against "Serial Item Processing" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Serial Item Processing" and choosing an explicit operating point.

### Batch-vs-Stream against Operational Duplication

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Batch-vs-Stream](21-Ontology.Principles#arch-batch-vs-stream) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Scope of the second
[Operational Duplication](22-Ontology.Lexicon#lex-operational-duplication) · Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Rule
"batch-vs-stream" (execution-core layer) is traded against "Operational Duplication" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Operational Duplication" and choosing an explicit operating point.

### Adapter Pattern against Mapping Overhead

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Adapter Pattern](21-Ontology.Principles#arch-adapter-pattern) · Layer: [Design Patterns Core](25-Ontology.Schema#layer-design-patterns-core)

Scope of the second
[Mapping Overhead](22-Ontology.Lexicon#lex-mapping-overhead) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Rule
"adapter-pattern" (design-patterns-core layer) is traded against "Mapping Overhead" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Mapping Overhead" and choosing an explicit operating point.

### Facade Pattern against Over-Centralization

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Facade Pattern](21-Ontology.Principles#arch-facade-pattern) · Layer: [Design Patterns Core](25-Ontology.Schema#layer-design-patterns-core)

Scope of the second
[Over-Centralization](22-Ontology.Lexicon#lex-over-centralization) · Layer: [Design Patterns Core](25-Ontology.Schema#layer-design-patterns-core)

Rule
"facade-pattern" (design-patterns-core layer) is traded against "Over-Centralization" (design-patterns-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Over-Centralization" and choosing an explicit operating point.

### Proxy Pattern against Transparency / Debugging

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Proxy Pattern](21-Ontology.Principles#arch-proxy-pattern) · Layer: [Design Patterns Core](25-Ontology.Schema#layer-design-patterns-core)

Scope of the second
[Transparency / Debugging](22-Ontology.Lexicon#lex-transparency-debugging) · Layer: [Design Patterns Core](25-Ontology.Schema#layer-design-patterns-core)

Rule
"proxy-pattern" (design-patterns-core layer) is traded against "Transparency / Debugging" (design-patterns-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Transparency / Debugging" and choosing an explicit operating point.

### Bridge Pattern against Indirection

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Bridge Pattern](21-Ontology.Principles#arch-bridge-pattern) · Layer: [Design Patterns Core](25-Ontology.Schema#layer-design-patterns-core)

Scope of the second
[Indirection](22-Ontology.Lexicon#lex-indirection) · Layer: [Design Patterns Core](25-Ontology.Schema#layer-design-patterns-core)

Rule
"bridge-pattern" (design-patterns-core layer) is traded against "Indirection" (design-patterns-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Indirection" and choosing an explicit operating point.

### Decorator Pattern against Stack Debugging

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Decorator Pattern](21-Ontology.Principles#arch-decorator-pattern) · Layer: [Design Patterns Core](25-Ontology.Schema#layer-design-patterns-core)

Scope of the second
[Stack Debugging](22-Ontology.Lexicon#lex-stack-debugging) · Layer: [Design Patterns Core](25-Ontology.Schema#layer-design-patterns-core)

Rule
"decorator-pattern" (design-patterns-core layer) is traded against "Stack Debugging" (design-patterns-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Stack Debugging" and choosing an explicit operating point.

### Composite Pattern against Type Safety

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Composite Pattern](21-Ontology.Principles#arch-composite-pattern) · Layer: [Design Patterns Core](25-Ontology.Schema#layer-design-patterns-core)

Scope of the second
[Type Safety](21-Ontology.Principles#arch-type-safety) · Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Rule
"composite-pattern" (design-patterns-core layer) is traded against "Type Safety" (contracts-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Type Safety" and choosing an explicit operating point.

### Flyweight Pattern against Complexity

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Flyweight Pattern](21-Ontology.Principles#arch-flyweight-pattern) · Layer: [Design Patterns Core](25-Ontology.Schema#layer-design-patterns-core)

Scope of the second
[Complexity](22-Ontology.Lexicon#lex-complexity) · Layer: [Human Factors](25-Ontology.Schema#layer-human-factors)

Rule
"flyweight-pattern" (design-patterns-core layer) is traded against "Complexity" (human-factors layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Complexity" and choosing an explicit operating point.

### Closed Vocabulary against Naming Expressiveness

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Closed Vocabulary](21-Ontology.Principles#arch-closed-vocabulary) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Scope of the second
[Naming Expressiveness](22-Ontology.Lexicon#lex-naming-expressiveness) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Rule
"closed-vocabulary" (structural-core layer) is traded against "Naming Expressiveness" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Naming Expressiveness" and choosing an explicit operating point.

### Bounded Nesting Depth against Tree Compactness

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Bounded Nesting Depth](21-Ontology.Principles#arch-bounded-nesting-depth) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Scope of the second
[Tree Compactness](22-Ontology.Lexicon#lex-tree-compactness) · Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Rule
"bounded-nesting-depth" (structural-core layer) is traded against "Tree Compactness" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Tree Compactness" and choosing an explicit operating point.

### Idempotency against State Tracking

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Idempotency](21-Ontology.Principles#arch-idempotency) · Layer: [Atomic Boundary](25-Ontology.Schema#layer-atomic-boundary)

Scope of the second
[State Tracking](22-Ontology.Lexicon#lex-state-tracking) · Layer: [Atomic Boundary](25-Ontology.Schema#layer-atomic-boundary)

Rule
"idempotency" (atomic-boundary layer) is traded against "State Tracking" (atomic-boundary layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "State Tracking" and choosing an explicit operating point.

### Atomicity against Distributed Scalability

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Atomicity](21-Ontology.Principles#arch-atomicity) · Layer: [Atomic Boundary](25-Ontology.Schema#layer-atomic-boundary)

Scope of the second
[Distributed Scalability](22-Ontology.Lexicon#lex-distributed-scalability) · Layer: [Atomic Boundary](25-Ontology.Schema#layer-atomic-boundary)

Rule
"atomicity" (atomic-boundary layer) is traded against "Distributed Scalability" (atomic-boundary layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Distributed Scalability" and choosing an explicit operating point.

### ACID against Distributed Availability

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[ACID](21-Ontology.Principles#arch-acid) · Layer: [Atomic Boundary](25-Ontology.Schema#layer-atomic-boundary)

Scope of the second
[Distributed Availability](22-Ontology.Lexicon#lex-distributed-availability) · Layer: [Atomic Boundary](25-Ontology.Schema#layer-atomic-boundary)

Rule
"acid" (atomic-boundary layer) is traded against "Distributed Availability" (atomic-boundary layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Distributed Availability" and choosing an explicit operating point.

### ACID against BASE/Eventual Consistency

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[ACID](21-Ontology.Principles#arch-acid) · Layer: [Atomic Boundary](25-Ontology.Schema#layer-atomic-boundary)

Scope of the second
[BASE/Eventual Consistency](22-Ontology.Lexicon#lex-base-eventual-consistency) · Layer: [Atomic Boundary](25-Ontology.Schema#layer-atomic-boundary)

Rule
"acid" (atomic-boundary layer) is traded against "BASE/Eventual Consistency" (atomic-boundary layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "BASE/Eventual Consistency" and choosing an explicit operating point.

### Transaction Boundary against Large Transaction Scope

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Transaction Boundary](21-Ontology.Principles#arch-transaction-boundary) · Layer: [Atomic Boundary](25-Ontology.Schema#layer-atomic-boundary)

Scope of the second
[Large Transaction Scope](22-Ontology.Lexicon#lex-large-transaction-scope) · Layer: [Atomic Boundary](25-Ontology.Schema#layer-atomic-boundary)

Rule
"transaction-boundary" (atomic-boundary layer) is traded against "Large Transaction Scope" (atomic-boundary layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Large Transaction Scope" and choosing an explicit operating point.

### Unit of Work Pattern against Repository Complexity

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Unit of Work Pattern](21-Ontology.Principles#arch-unit-of-work-pattern) · Layer: [Atomic Boundary](25-Ontology.Schema#layer-atomic-boundary)

Scope of the second
[Repository Complexity](22-Ontology.Lexicon#lex-repository-complexity) · Layer: [Atomic Boundary](25-Ontology.Schema#layer-atomic-boundary)

Rule
"unit-of-work-pattern" (atomic-boundary layer) is traded against "Repository Complexity" (atomic-boundary layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Repository Complexity" and choosing an explicit operating point.

### Consistency against Availability

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Consistency](21-Ontology.Principles#arch-consistency) · Layer: [Atomic Boundary](25-Ontology.Schema#layer-atomic-boundary)

Scope of the second
[Availability](22-Ontology.Lexicon#lex-availability) · Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Rule
"consistency" (atomic-boundary layer) is traded against "Availability" (correctness-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Availability" and choosing an explicit operating point.

### Consistency against Latency

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Consistency](21-Ontology.Principles#arch-consistency) · Layer: [Atomic Boundary](25-Ontology.Schema#layer-atomic-boundary)

Scope of the second
[Latency](21-Ontology.Principles#arch-latency) · Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Rule
"consistency" (atomic-boundary layer) is traded against "Latency" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Latency" and choosing an explicit operating point.

### Isolation against Throughput

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Isolation](21-Ontology.Principles#arch-isolation) · Layer: [Atomic Boundary](25-Ontology.Schema#layer-atomic-boundary)

Scope of the second
[Throughput](21-Ontology.Principles#arch-throughput) · Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Rule
"isolation" (atomic-boundary layer) is traded against "Throughput" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Throughput" and choosing an explicit operating point.

### Concurrency Control against Performance

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Concurrency Control](21-Ontology.Principles#arch-concurrency-control) · Layer: [Atomic Boundary](25-Ontology.Schema#layer-atomic-boundary)

Scope of the second
[Performance](22-Ontology.Lexicon#lex-performance) · Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Rule
"concurrency-control" (atomic-boundary layer) is traded against "Performance" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Performance" and choosing an explicit operating point.

### Optimistic Locking against Retry Complexity

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Optimistic Locking](21-Ontology.Principles#arch-optimistic-locking) · Layer: [Atomic Boundary](25-Ontology.Schema#layer-atomic-boundary)

Scope of the second
[Retry Complexity](22-Ontology.Lexicon#lex-retry-complexity) · Layer: [Atomic Boundary](25-Ontology.Schema#layer-atomic-boundary)

Rule
"optimistic-locking" (atomic-boundary layer) is traded against "Retry Complexity" (atomic-boundary layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Retry Complexity" and choosing an explicit operating point.

### Pessimistic Locking against Deadlocks

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Pessimistic Locking](21-Ontology.Principles#arch-pessimistic-locking) · Layer: [Atomic Boundary](25-Ontology.Schema#layer-atomic-boundary)

Scope of the second
[Deadlocks](22-Ontology.Lexicon#lex-deadlocks) · Layer: [Atomic Boundary](25-Ontology.Schema#layer-atomic-boundary)

Rule
"pessimistic-locking" (atomic-boundary layer) is traded against "Deadlocks" (atomic-boundary layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Deadlocks" and choosing an explicit operating point.

### Pessimistic Locking against Latency

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Pessimistic Locking](21-Ontology.Principles#arch-pessimistic-locking) · Layer: [Atomic Boundary](25-Ontology.Schema#layer-atomic-boundary)

Scope of the second
[Latency](21-Ontology.Principles#arch-latency) · Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Rule
"pessimistic-locking" (atomic-boundary layer) is traded against "Latency" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Latency" and choosing an explicit operating point.

### Pessimistic Locking against Lock-Free Throughput

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Pessimistic Locking](21-Ontology.Principles#arch-pessimistic-locking) · Layer: [Atomic Boundary](25-Ontology.Schema#layer-atomic-boundary)

Scope of the second
[Lock-Free Throughput](22-Ontology.Lexicon#lex-lock-free-throughput) · Layer: [Atomic Boundary](25-Ontology.Schema#layer-atomic-boundary)

Rule
"pessimistic-locking" (atomic-boundary layer) is traded against "Lock-Free Throughput" (atomic-boundary layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Lock-Free Throughput" and choosing an explicit operating point.

### State Isolation against Data Sharing

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[State Isolation](21-Ontology.Principles#arch-state-isolation) · Layer: [Atomic Boundary](25-Ontology.Schema#layer-atomic-boundary)

Scope of the second
[Data Sharing](22-Ontology.Lexicon#lex-data-sharing) · Layer: [Atomic Boundary](25-Ontology.Schema#layer-atomic-boundary)

Rule
"state-isolation" (atomic-boundary layer) is traded against "Data Sharing" (atomic-boundary layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Data Sharing" and choosing an explicit operating point.

### Controlled Side Effects against Performance Optimization

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Controlled Side Effects](21-Ontology.Principles#arch-controlled-side-effects) · Layer: [Atomic Boundary](25-Ontology.Schema#layer-atomic-boundary)

Scope of the second
[Performance Optimization](22-Ontology.Lexicon#lex-performance-optimization) · Layer: [Atomic Boundary](25-Ontology.Schema#layer-atomic-boundary)

Rule
"controlled-side-effects" (atomic-boundary layer) is traded against "Performance Optimization" (atomic-boundary layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Performance Optimization" and choosing an explicit operating point.

### Petri Nets against Modeling Overhead

- Mechanism: irreducible-tradeoff
- Derived from the layers

Details

Scope of the first
[Petri Nets](21-Ontology.Principles#arch-petri-nets) · Layer: [Atomic Boundary](25-Ontology.Schema#layer-atomic-boundary)

Scope of the second
[Modeling Overhead](22-Ontology.Lexicon#lex-modeling-overhead) · Layer: [Atomic Boundary](25-Ontology.Schema#layer-atomic-boundary)

Rule
"petri-nets" (atomic-boundary layer) is traded against "Modeling Overhead" (atomic-boundary layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Modeling Overhead" and choosing an explicit operating point.

---

[Reasoning](24-Ontology.Reasoning) · [Reading](26-Anatomy.Reading)

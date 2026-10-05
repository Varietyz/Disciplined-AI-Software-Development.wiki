# Schema — Ontology — Bane's Lab

> Every record is classified by this closed kind taxonomy, listed in decision order with each kind's discriminator, what it is distinguished from, the definition…

Canonical: https://banes-lab.com/ontology/schema

# The Ontology

The ontology is a queryable canon of software architecture. It holds every principle with its relations and its repair, every term with its definition, every algorithm with its contract, the reasoning that derives them, the layers they live in and how every tension between them is resolved, and every reference from one record to another is a link.

# Schema

523 of 523 shown

## Sections

- [The kind taxonomy](#the-kind-taxonomy)
- [Severity levels](#the-vocabulary-severity)
- [Domain tiers](#the-vocabulary-domain-tier)
- [Verdicts](#the-vocabulary-verdict)
- [Predicate types](#the-vocabulary-predicate-type)
- [Evidence sources](#the-vocabulary-evidence-source)
- [Resolution mechanisms](#the-vocabulary-resolution-mechanism)
- [Layer edge kinds](#the-vocabulary-layer-edge-kind)
- [Example shapes](#the-vocabulary-example-shape)
- [The relation ranges](#the-relation-ranges)
- [The forces](#the-forces)
- [The layer topology](#the-layer-topology)
- [The membership](#the-membership)
- [The resolutions](#the-resolutions)

## The kind taxonomy

Every record is classified by this closed kind taxonomy, listed in decision order with each kind's discriminator, what it is distinguished from, the definition openings that signal it, and how many principles and terms carry it. The reasoning behind the taxonomy is described in [every record has a kind](16-Architecture.Principles#every-record-has-a-kind) on the architecture page.

The canon resolves across all 3570 records, because every edge names a record that exists, every kind is in range and every record has a check.

### anti-pattern

- Principles of this kind: 85
- Terms of this kind: 382

Details

Discriminator
an undesirable, recurring solution or condition that a well-designed system avoids

Distinguished from
vs quality-attribute — it is a thing to eliminate, not a good property; it is referenced only via conflicts_with

Definition openings
a defect where, a defect in which, a failure that, an undesirable

### metric

- Principles of this kind: 5
- Terms of this kind: 12

Details

Discriminator
a quantitative measure or rate tracked as a number

Distinguished from
vs quality-attribute — the measurement itself (Cost, Latency), not the property being measured (Performance)

Definition openings
a measure of, the rate at which, the resource or financial

### quality-attribute

- Principles of this kind: 29
- Terms of this kind: 312

Details

Discriminator
a desirable property a system exhibits to a degree ('the degree to which…')

Distinguished from
vs capability — a property the system has more or less of, not a discrete thing it can do

Definition openings
the degree to which, the ease with which, the extent to which, the proportion of time

### principle

- Principles of this kind: 81
- Terms of this kind: 5

Details

Discriminator
a normative design rule prescribing how to build ('you should…')

Distinguished from
vs constraint — a prescriptive ideal/value, not a hard boundary that must hold

Definition openings
none

### constraint

- Principles of this kind: 37
- Terms of this kind: 175

Details

Discriminator
a rule or precondition that must hold for correctness or acceptance ('requires that…')

Distinguished from
vs principle — a binding boundary/requirement, not a prescriptive ideal

Definition openings
predefined conditions, a rule or precondition, a clear assignment of responsibility

### capability

- Principles of this kind: 5
- Terms of this kind: 326

Details

Discriminator
a discrete ability the system gains ('the ability to…')

Distinguished from
vs mechanism — what can be done, not the concrete facility that provides it

Definition openings
the ability to, the ability of, the capacity to

### activity

- Principles of this kind: 25
- Terms of this kind: 33

Details

Discriminator
an action or process that is performed ('the activity of …-ing')

Distinguished from
vs technique — the doing itself, not the reusable method for doing it

Definition openings
the activity of, the act of, the practice of

### pattern

- Principles of this kind: 69
- Terms of this kind: 5

Details

Discriminator
a named, reusable structural solution to a recurring design problem

Distinguished from
vs mechanism — a design-level arrangement of parts, not a concrete runtime facility

Definition openings
an architecture that, an architecture isolating, a design pattern

### mechanism

- Principles of this kind: 74
- Terms of this kind: 38

Details

Discriminator
a concrete facility or means that implements behavior at runtime ('a facility that…')

Distinguished from
vs technique — a runtime thing that operates, not a method a person or tool applies

Definition openings
a facility that, a mechanism that

### technique

- Principles of this kind: 15
- Terms of this kind: 285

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
- Terms of this kind: 407

Details

Discriminator
a concrete produced or consumed thing — a document, schema, or data

Distinguished from
vs mechanism — a static thing produced or read, not active behavior

Definition openings
a formal definition of, a precise, authoritative description, descriptive data about

### style

- Principles of this kind: 15
- Terms of this kind: 2

Details

Discriminator
a convention of expression or organization ('a … style')

Distinguished from
vs approach — how something is written or arranged, not the strategy for solving

Definition openings
a convention of

### Check coverage

Details

Principles
checked by: 476 of 476 · population: 476 of 476 · freshness: 476 of 476 · refusal: 476 of 476 · observation: 476 of 476 · evidence: 476 of 476, 453 declared absent · authoritative side: 476 of 476, 8 declared absent · shape it refuses: 443 of 476 · depends on: 391 of 476

Lexicon
checked by: 2012 of 2012 · population: 2012 of 2012 · freshness: 2012 of 2012 · refusal: 2012 of 2012 · observation: 2012 of 2012 · evidence: 2012 of 2012 · authoritative side: 2012 of 2012 · shape it refuses: 0 of 2012 · depends on: 57 of 2012

Algorithms
checked by: 452 of 452 · population: 452 of 452 · freshness: 452 of 452 · refusal: 452 of 452 · observation: 452 of 452, 256 declared absent · evidence: 452 of 452, 299 declared absent · authoritative side: 452 of 452 · shape it refuses: 0 of 452 · depends on: 129 of 452

Reasoning
checked by: 307 of 307 · population: 307 of 307 · freshness: 307 of 307 · refusal: 307 of 307 · observation: 307 of 307, 223 declared absent · evidence: 307 of 307 · authoritative side: 307 of 307 · shape it refuses: 0 of 307 · depends on: 0 of 307

Grammar
checked by: 323 of 323 · population: 323 of 323 · freshness: 323 of 323 · refusal: 323 of 323 · observation: 323 of 323, 323 declared absent · evidence: 323 of 323 · authoritative side: 323 of 323 · shape it refuses: 0 of 323 · depends on: 0 of 323

## Severity levels

Each severity level is listed with its definition and the principles that carry it.

### mandatory

Details

Definition
A principle that applies to every system within its scope.

Principles
[Explicit Boundaries](21-Ontology.Principles#architecture-explicit-boundaries), [Dependency Graph](21-Ontology.Principles#architecture-dependency-graph), [Explicit Contracts](21-Ontology.Principles#architecture-explicit-contracts), [Stable Interfaces](21-Ontology.Principles#architecture-stable-interfaces), [API Contract](21-Ontology.Principles#architecture-api-contract), [Service Contract](21-Ontology.Principles#architecture-service-contract), [Data Contract](21-Ontology.Principles#architecture-data-contract), [Schema Contract](21-Ontology.Principles#architecture-schema-contract), [Semantic Contracts](21-Ontology.Principles#architecture-semantic-contracts), [Preconditions](21-Ontology.Principles#architecture-preconditions), [Invariant](21-Ontology.Principles#architecture-invariant), [Backward Compatibility](21-Ontology.Principles#architecture-backward-compatibility), [Versioning](21-Ontology.Principles#architecture-versioning), [Protocol Compatibility](21-Ontology.Principles#architecture-protocol-compatibility), [Interoperability](21-Ontology.Principles#architecture-interoperability), [Repeatability](21-Ontology.Principles#architecture-repeatability), [Correctness](21-Ontology.Principles#architecture-correctness), [Static Analysis](21-Ontology.Principles#architecture-static-analysis), [Testability](21-Ontology.Principles#architecture-testability), [Validation](21-Ontology.Principles#architecture-validation), [Verification](21-Ontology.Principles#architecture-verification), [Configuration Externalization](21-Ontology.Principles#architecture-configuration-externalization), [Single Responsibility Principle (SRP)](21-Ontology.Principles#architecture-single-responsibility), [Separation of Concerns](21-Ontology.Principles#architecture-separation-of-concerns), [Do Not Repeat Yourself (DRY)](21-Ontology.Principles#architecture-duplicate-code), [High Cohesion](21-Ontology.Principles#architecture-high-cohesion), [Low Coupling](21-Ontology.Principles#architecture-low-coupling), [Encapsulation](21-Ontology.Principles#architecture-encapsulation), [Information Hiding](21-Ontology.Principles#architecture-information-hiding), [Abstraction](21-Ontology.Principles#architecture-abstraction), [Modularity](21-Ontology.Principles#architecture-modularity), [Interface Segregation Principle (ISP)](21-Ontology.Principles#architecture-interface-segregation), [Dependency Inversion Principle (DIP)](21-Ontology.Principles#architecture-dependency-inversion), [Liskov Substitution Principle (LSP)](21-Ontology.Principles#architecture-liskov-substitution), [Defensive Programming](21-Ontology.Principles#architecture-defensive-programming), [Fail Safe](21-Ontology.Principles#architecture-fail-safe), [Fail Secure](21-Ontology.Principles#architecture-fail-secure), [Error Handling](21-Ontology.Principles#architecture-error-handling), [Timeout Pattern](21-Ontology.Principles#architecture-timeout-pattern), [Code Review](21-Ontology.Principles#architecture-code-review), [Architectural Consistency](21-Ontology.Principles#architecture-architectural-consistency), [Model Evaluation](21-Ontology.Principles#architecture-model-evaluation), [Logging](21-Ontology.Principles#architecture-logging), [Monitoring](21-Ontology.Principles#architecture-monitoring), [Alerting](21-Ontology.Principles#architecture-alerting), [Traceability](21-Ontology.Principles#architecture-traceability), [Adapter Pattern](21-Ontology.Principles#architecture-adapter-pattern), [Rollback](21-Ontology.Principles#architecture-rollback), [Schema Validation](21-Ontology.Principles#architecture-schema-validation), [Type Safety](21-Ontology.Principles#architecture-type-safety), [Single Source of Truth](21-Ontology.Principles#architecture-single-source-of-truth), [Semantic Consistency](21-Ontology.Principles#architecture-semantic-consistency), [Security by Design](21-Ontology.Principles#architecture-security-by-design), [Defense in Depth](21-Ontology.Principles#architecture-defense-in-depth), [Least Privilege](21-Ontology.Principles#architecture-least-privilege), [Secure by Default](21-Ontology.Principles#architecture-secure-by-default), [Attack Surface Reduction](21-Ontology.Principles#architecture-attack-surface-reduction), [Authentication](21-Ontology.Principles#architecture-authentication), [Authorization](21-Ontology.Principles#architecture-authorization), [Access Control](21-Ontology.Principles#architecture-access-control), [Input Validation](21-Ontology.Principles#architecture-input-validation), [Output Encoding](21-Ontology.Principles#architecture-output-encoding), [Encryption in Transit](21-Ontology.Principles#architecture-encryption-in-transit), [Secrets Management](21-Ontology.Principles#architecture-secrets-management), [Policy Enforcement](21-Ontology.Principles#architecture-policy-enforcement), [Parameterized Queries](21-Ontology.Principles#architecture-parameterized-queries), [Stated Invariant](21-Ontology.Principles#architecture-stated-invariant), [Derived Record State](21-Ontology.Principles#architecture-derived-record-state), [Declared Subject](21-Ontology.Principles#architecture-declared-subject), [Operand-Free Outcome Surface](21-Ontology.Principles#architecture-operand-free-outcome-surface), [Projection Channel](21-Ontology.Principles#architecture-projection-channel), [Two-Direction Index](21-Ontology.Principles#architecture-two-direction-index), [Independent Lifetime Axes](21-Ontology.Principles#architecture-independent-lifetime-axes), [Write Scope and Read Population](21-Ontology.Principles#architecture-write-scope-and-read-population), [Single Aggregate](21-Ontology.Principles#architecture-single-aggregate), [Closed Vocabulary](21-Ontology.Principles#architecture-closed-vocabulary), [Positional Slot Resolution](21-Ontology.Principles#architecture-positional-slot-resolution), [Concern-Folder Correspondence](21-Ontology.Principles#architecture-concern-folder-correspondence), [Glob-Resolvable Tree](21-Ontology.Principles#architecture-glob-resolvable-tree), [Declared Jurisdiction](21-Ontology.Principles#architecture-declared-jurisdiction), [Bounded Nesting Depth](21-Ontology.Principles#architecture-bounded-nesting-depth), [Sideways Overflow](21-Ontology.Principles#architecture-sideways-overflow), [One Concern Per File](21-Ontology.Principles#architecture-one-concern-per-file), [Narrowest Concern](21-Ontology.Principles#architecture-narrowest-concern), [Agnostic-First Vocabulary](21-Ontology.Principles#architecture-agnostic-first-vocabulary), [Guided Vocabulary Refusal](21-Ontology.Principles#architecture-guided-vocabulary-refusal), [Derived Naming Registry](21-Ontology.Principles#architecture-derived-naming-registry), [Set-Relative Member Name](21-Ontology.Principles#architecture-set-relative-member-name), [Manual Identity Migration](21-Ontology.Principles#architecture-manual-identity-migration), [Collision Consolidation](21-Ontology.Principles#architecture-collision-consolidation), [Mirrored Test Placement](21-Ontology.Principles#architecture-mirrored-test-placement), [Sanctioned Generic Subject](21-Ontology.Principles#architecture-sanctioned-generic-subject), [Conformance at Creation](21-Ontology.Principles#architecture-conformance-at-creation), [Registry-Held Order](21-Ontology.Principles#architecture-registry-held-order), [Externally Resolved Slot](21-Ontology.Principles#architecture-externally-resolved-slot), [Root Spine Files](21-Ontology.Principles#architecture-root-spine-files), [Idempotency](21-Ontology.Principles#architecture-idempotency), [Atomicity](21-Ontology.Principles#architecture-atomicity), [Transaction Boundary](21-Ontology.Principles#architecture-transaction-boundary), [Consistency](21-Ontology.Principles#architecture-consistency), [Concurrency Control](21-Ontology.Principles#architecture-concurrency-control), [State Isolation](21-Ontology.Principles#architecture-state-isolation)

### recommended

Details

Definition
A principle that applies by default and gives way to a stated reason.

Principles
[Bounded Context](21-Ontology.Principles#architecture-bounded-context), [Context Mapping](21-Ontology.Principles#architecture-context-mapping), [Anti-Corruption Layer](21-Ontology.Principles#architecture-anti-corruption-layer), [Value Object](21-Ontology.Principles#architecture-value-object), [Dynamic Dispatch](21-Ontology.Principles#architecture-dynamic-dispatch), [Causal Dependency](21-Ontology.Principles#architecture-causal-dependency), [Design by Contract](21-Ontology.Principles#architecture-design-by-contract), [Interface-Based Design](21-Ontology.Principles#architecture-interface-based-design), [Contract-First Design](21-Ontology.Principles#architecture-contract-first-design), [Postconditions](21-Ontology.Principles#architecture-postconditions), [Forward Compatibility](21-Ontology.Principles#architecture-forward-compatibility), [Uniform Interface](21-Ontology.Principles#architecture-uniform-interface), [Consumer-Driven Contracts](21-Ontology.Principles#architecture-consumer-driven-contracts), [Centralized Authentication](21-Ontology.Principles#architecture-centralized-authentication), [Centralized Logging](21-Ontology.Principles#architecture-centralized-logging), [Determinism](21-Ontology.Principles#architecture-determinism), [Predictability](21-Ontology.Principles#architecture-predictability), [Pure Functions](21-Ontology.Principles#architecture-pure-functions), [Immutability](21-Ontology.Principles#architecture-immutability), [Reproducibility](21-Ontology.Principles#architecture-reproducibility), [Specification-Based Testing](21-Ontology.Principles#architecture-specification-based-testing), [Property-Based Testing](21-Ontology.Principles#architecture-property-based-testing), [Environment Parity](21-Ontology.Principles#architecture-environment-parity), [Protocol Independence](21-Ontology.Principles#architecture-protocol-independence), [Composability](21-Ontology.Principles#architecture-composability), [Composition Over Inheritance](21-Ontology.Principles#architecture-composition-over-inheritance), [Reusability](21-Ontology.Principles#architecture-reusability), [Replaceability](21-Ontology.Principles#architecture-replaceability), [Interchangeability](21-Ontology.Principles#architecture-interchangeability), [Independence](21-Ontology.Principles#architecture-independence), [Open/Closed Principle (OCP)](21-Ontology.Principles#architecture-open-closed), [Polymorphism](21-Ontology.Principles#architecture-polymorphism), [Domain Events](21-Ontology.Principles#architecture-domain-events), [Integration Events](21-Ontology.Principles#architecture-integration-events), [Outbox Pattern](21-Ontology.Principles#architecture-outbox-pattern), [Fail Fast](21-Ontology.Principles#architecture-fail-fast), [Graceful Degradation](21-Ontology.Principles#architecture-graceful-degradation), [Error Boundaries](21-Ontology.Principles#architecture-error-boundaries), [Assessment](21-Ontology.Principles#architecture-assessment), [Architecture Review](21-Ontology.Principles#architecture-architecture-review), [Design Review](21-Ontology.Principles#architecture-design-review), [Impact Analysis](21-Ontology.Principles#architecture-impact-analysis), [Fitness Functions](21-Ontology.Principles#architecture-fitness-functions), [Quality Attributes](21-Ontology.Principles#architecture-quality-attributes), [Architecture Decision Records (ADR)](21-Ontology.Principles#architecture-architecture-decision-records), [First-Principles Design](21-Ontology.Principles#architecture-first-principles-design), [Pattern Consistency](21-Ontology.Principles#architecture-pattern-consistency), [Self-Describing API](21-Ontology.Principles#architecture-self-describing-api), [Declarative Configuration](21-Ontology.Principles#architecture-declarative-configuration), [Capability Declaration](21-Ontology.Principles#architecture-capability-declaration), [Causation ID](21-Ontology.Principles#architecture-causation-id), [Dashboards](21-Ontology.Principles#architecture-dashboards), [Strategy Pattern](21-Ontology.Principles#architecture-strategy-pattern), [Observer Pattern](21-Ontology.Principles#architecture-observer-pattern), [Command Pattern](21-Ontology.Principles#architecture-command-pattern), [State Pattern](21-Ontology.Principles#architecture-state-pattern), [Chain of Responsibility Pattern](21-Ontology.Principles#architecture-chain-of-responsibility-pattern), [Finite State Machine](21-Ontology.Principles#architecture-finite-state-machine), [Factory Pattern](21-Ontology.Principles#architecture-factory-pattern), [Builder Pattern](21-Ontology.Principles#architecture-builder-pattern), [Facade Pattern](21-Ontology.Principles#architecture-facade-pattern), [Composite Pattern](21-Ontology.Principles#architecture-composite-pattern), [Statelessness](21-Ontology.Principles#architecture-statelessness), [Performance Engineering](21-Ontology.Principles#architecture-performance-engineering), [Profiling](21-Ontology.Principles#architecture-profiling), [Benchmarking](21-Ontology.Principles#architecture-benchmarking), [Bottleneck Analysis](21-Ontology.Principles#architecture-bottleneck-analysis), [Pipeline Architecture](21-Ontology.Principles#architecture-pipeline-architecture), [Stateless Processing](21-Ontology.Principles#architecture-stateless-processing), [Extension Points](21-Ontology.Principles#architecture-extension-points), [Inversion of Control (IoC)](21-Ontology.Principles#architecture-inversion-of-control), [Dependency Injection](21-Ontology.Principles#architecture-dependency-injection), [Canonical Schema](21-Ontology.Principles#architecture-canonical-schema), [Canonicalization](21-Ontology.Principles#architecture-canonicalization), [Ubiquitous Language](21-Ontology.Principles#architecture-ubiquitous-language), [Intent-Revealing Interface](21-Ontology.Principles#architecture-intent-revealing-interface), [Principle of Least Surprise](21-Ontology.Principles#architecture-principle-of-least-surprise), [Database Normalization](21-Ontology.Principles#architecture-database-normalization), [Policy as Code](21-Ontology.Principles#architecture-policy-as-code), [Ports and Adapters Architecture](21-Ontology.Principles#architecture-ports-and-adapters-architecture), [Clean Architecture](21-Ontology.Principles#architecture-clean-architecture), [Component-Based Architecture](21-Ontology.Principles#architecture-component-based-architecture), [Package by Feature](21-Ontology.Principles#architecture-package-by-feature), [Pipes and Filters](21-Ontology.Principles#architecture-pipes-and-filters), [Section Lifetime Divergence](21-Ontology.Principles#architecture-section-lifetime-divergence), [Read-Time Join](21-Ontology.Principles#architecture-read-time-join), [One-Sided Liveness](21-Ontology.Principles#architecture-one-sided-liveness), [Reversible Channel Encoding](21-Ontology.Principles#architecture-reversible-channel-encoding), [Declare-Before-Read Order](21-Ontology.Principles#architecture-declare-before-read-order), [Period-Decided Disposition](21-Ontology.Principles#architecture-period-decided-disposition), [State-Arity Limit](21-Ontology.Principles#architecture-state-arity-limit), [Carrier and Payload Split](21-Ontology.Principles#architecture-carrier-and-payload-split), [Joinable Mandated Field](21-Ontology.Principles#architecture-joinable-mandated-field), [Unit of Work Pattern](21-Ontology.Principles#architecture-unit-of-work-pattern), [Controlled Side Effects](21-Ontology.Principles#architecture-controlled-side-effects)

### contextual

Details

Definition
A principle that applies only to the systems its Mandatory for field names, such as distributed systems.

Principles
[Domain-Driven Design (DDD)](21-Ontology.Principles#architecture-domain-driven-design), [Domain Model](21-Ontology.Principles#architecture-domain-model), [Aggregate](21-Ontology.Principles#architecture-aggregate), [Entity](21-Ontology.Principles#architecture-entity), [Domain Service](21-Ontology.Principles#architecture-domain-service), [Runtime Discovery](21-Ontology.Principles#architecture-runtime-discovery), [Service Discovery](21-Ontology.Principles#architecture-service-discovery), [Dynamic Binding](21-Ontology.Principles#architecture-dynamic-binding), [Runtime Extensibility](21-Ontology.Principles#architecture-runtime-extensibility), [Causality](21-Ontology.Principles#architecture-causality), [Causal Consistency](21-Ontology.Principles#architecture-causal-consistency), [Happens-Before Relationship](21-Ontology.Principles#architecture-happens-before-relationship), [Event Ordering](21-Ontology.Principles#architecture-event-ordering), [Directed Acyclic Graph (DAG)](21-Ontology.Principles#architecture-directed-acyclic-graph), [Vector Clocks](21-Ontology.Principles#architecture-vector-clocks), [Lamport Clocks](21-Ontology.Principles#architecture-lamport-clocks), [Hybrid Logical Clocks](21-Ontology.Principles#architecture-hybrid-logical-clocks), [CRDTs](21-Ontology.Principles#architecture-crdts), [Total-Order Broadcast](21-Ontology.Principles#architecture-total-order-broadcast), [CAP Theorem](21-Ontology.Principles#architecture-cap-theorem), [PACELC Theorem](21-Ontology.Principles#architecture-pacelc-theorem), [Control Plane](21-Ontology.Principles#architecture-control-plane), [Orchestration](21-Ontology.Principles#architecture-orchestration), [Centralized Configuration](21-Ontology.Principles#architecture-centralized-configuration), [Decentralization](21-Ontology.Principles#architecture-decentralization), [Leader Election](21-Ontology.Principles#architecture-leader-election), [Consensus](21-Ontology.Principles#architecture-consensus), [Choreography](21-Ontology.Principles#architecture-choreography), [Referential Transparency](21-Ontology.Principles#architecture-referential-transparency), [Formal Verification](21-Ontology.Principles#architecture-formal-verification), [Portability](21-Ontology.Principles#architecture-portability), [Platform Independence](21-Ontology.Principles#architecture-platform-independence), [Containerization](21-Ontology.Principles#architecture-containerization), [Infrastructure as Code](21-Ontology.Principles#architecture-infrastructure-as-code), [Standards Compliance](21-Ontology.Principles#architecture-standards-compliance), [Immutable Infrastructure](21-Ontology.Principles#architecture-immutable-infrastructure), [Autonomy](21-Ontology.Principles#architecture-autonomy), [Event-Driven Architecture](21-Ontology.Principles#architecture-event-driven-architecture), [Publish/Subscribe Pattern](21-Ontology.Principles#architecture-publish-subscribe-pattern), [Message Queue](21-Ontology.Principles#architecture-message-queue), [Message Broker](21-Ontology.Principles#architecture-message-broker), [Event Bus](21-Ontology.Principles#architecture-event-bus), [Event Stream](21-Ontology.Principles#architecture-event-stream), [Event Sourcing](21-Ontology.Principles#architecture-event-sourcing), [Command Query Responsibility Segregation (CQRS)](21-Ontology.Principles#architecture-command-query-responsibility-segregation), [Asynchronous Communication](21-Ontology.Principles#architecture-asynchronous-communication), [Eventual Consistency](21-Ontology.Principles#architecture-eventual-consistency), [Saga Pattern](21-Ontology.Principles#architecture-saga-pattern), [Compensating Transaction](21-Ontology.Principles#architecture-compensating-transaction), [Append-Only Log](21-Ontology.Principles#architecture-append-only-log), [Dead-Letter Queue](21-Ontology.Principles#architecture-dead-letter-queue), [Idempotent Consumer](21-Ontology.Principles#architecture-idempotent-consumer), [Competing Consumers](21-Ontology.Principles#architecture-competing-consumers), [Fault Tolerance](21-Ontology.Principles#architecture-fault-tolerance), [Resilience](21-Ontology.Principles#architecture-resilience), [Robustness Principle](21-Ontology.Principles#architecture-robustness-principle), [Fallback Pattern](21-Ontology.Principles#architecture-fallback-pattern), [Retry Pattern](21-Ontology.Principles#architecture-retry-pattern), [Circuit Breaker Pattern](21-Ontology.Principles#architecture-circuit-breaker-pattern), [Bulkhead Pattern](21-Ontology.Principles#architecture-bulkhead-pattern), [Backpressure](21-Ontology.Principles#architecture-backpressure), [Gap Analysis](21-Ontology.Principles#architecture-gap-analysis), [Evolutionary Architecture](21-Ontology.Principles#architecture-evolutionary-architecture), [Minimum Viable Architecture](21-Ontology.Principles#architecture-minimum-viable-architecture), [Greenfield Development](21-Ontology.Principles#architecture-greenfield-development), [Reference Architecture](21-Ontology.Principles#architecture-reference-architecture), [Standardization](21-Ontology.Principles#architecture-standardization), [Self-Describing Architecture](21-Ontology.Principles#architecture-self-describing-architecture), [Self-Describing Structures](21-Ontology.Principles#architecture-self-describing-structures), [Metadata-Driven Design](21-Ontology.Principles#architecture-metadata-driven-design), [Convention over Configuration](21-Ontology.Principles#architecture-convention-over-configuration), [Manifest-Based Design](21-Ontology.Principles#architecture-manifest-based-design), [Homoiconicity](21-Ontology.Principles#architecture-homoiconicity), [Code as Data](21-Ontology.Principles#architecture-code-as-data), [Metaprogramming](21-Ontology.Principles#architecture-metaprogramming), [Reflection](21-Ontology.Principles#architecture-reflection), [Introspection](21-Ontology.Principles#architecture-introspection), [Compile-Time Evaluation](21-Ontology.Principles#architecture-compile-time-evaluation), [Domain-Specific Language (DSL)](21-Ontology.Principles#architecture-domain-specific-language), [Language-Oriented Programming](21-Ontology.Principles#architecture-language-oriented-programming), [Model-Driven Architecture](21-Ontology.Principles#architecture-model-driven-architecture), [Artificial Intelligence Architecture](21-Ontology.Principles#architecture-artificial-intelligence-architecture), [Machine Learning Architecture](21-Ontology.Principles#architecture-machine-learning-architecture), [Model Governance](21-Ontology.Principles#architecture-model-governance), [Model Inference](21-Ontology.Principles#architecture-model-inference), [Retrieval-Augmented Generation (RAG)](21-Ontology.Principles#architecture-retrieval-augmented-generation), [Vector Search](21-Ontology.Principles#architecture-vector-search), [Knowledge Graphs](21-Ontology.Principles#architecture-knowledge-graphs), [Explainability](21-Ontology.Principles#architecture-explainability), [Model Safety](21-Ontology.Principles#architecture-model-safety), [Prompt Engineering](21-Ontology.Principles#architecture-prompt-engineering), [Model Drift Monitoring](21-Ontology.Principles#architecture-model-drift-monitoring), [Agentic Architecture](21-Ontology.Principles#architecture-agentic-architecture), [Observability](21-Ontology.Principles#architecture-observability), [Auditability](21-Ontology.Principles#architecture-auditability), [Audit Logging](21-Ontology.Principles#architecture-audit-logging), [Correlation ID](21-Ontology.Principles#architecture-correlation-id), [Distributed Tracing](21-Ontology.Principles#architecture-distributed-tracing), [SLO/SLI](21-Ontology.Principles#architecture-slo-sli), [Template Method Pattern](21-Ontology.Principles#architecture-template-method-pattern), [Mediator Pattern](21-Ontology.Principles#architecture-mediator-pattern), [Iterator Pattern](21-Ontology.Principles#architecture-iterator-pattern), [Visitor Pattern](21-Ontology.Principles#architecture-visitor-pattern), [Memento Pattern](21-Ontology.Principles#architecture-memento-pattern), [Null Object Pattern](21-Ontology.Principles#architecture-null-object-pattern), [Statecharts](21-Ontology.Principles#architecture-statecharts), [Factory Method Pattern](21-Ontology.Principles#architecture-factory-method-pattern), [Abstract Factory Pattern](21-Ontology.Principles#architecture-abstract-factory-pattern), [Prototype Pattern](21-Ontology.Principles#architecture-prototype-pattern), [Proxy Pattern](21-Ontology.Principles#architecture-proxy-pattern), [Bridge Pattern](21-Ontology.Principles#architecture-bridge-pattern), [Decorator Pattern](21-Ontology.Principles#architecture-decorator-pattern), [Flyweight Pattern](21-Ontology.Principles#architecture-flyweight-pattern), [Scalability](21-Ontology.Principles#architecture-scalability), [Horizontal Scaling](21-Ontology.Principles#architecture-horizontal-scaling), [Vertical Scaling](21-Ontology.Principles#architecture-vertical-scaling), [Elasticity](21-Ontology.Principles#architecture-elasticity), [Load Balancing](21-Ontology.Principles#architecture-load-balancing), [Sharding](21-Ontology.Principles#architecture-sharding), [Partitioning](21-Ontology.Principles#architecture-partitioning), [Caching](21-Ontology.Principles#architecture-caching), [Concurrency](21-Ontology.Principles#architecture-concurrency), [Parallelism](21-Ontology.Principles#architecture-parallelism), [Throughput](21-Ontology.Principles#architecture-throughput), [Latency](21-Ontology.Principles#architecture-latency), [Algorithmic Efficiency](21-Ontology.Principles#architecture-algorithmic-efficiency), [Time Complexity](21-Ontology.Principles#architecture-time-complexity), [Space Complexity](21-Ontology.Principles#architecture-space-complexity), [Big O Notation](21-Ontology.Principles#architecture-big-o-notation), [Optimization](21-Ontology.Principles#architecture-optimization), [Resource Utilization](21-Ontology.Principles#architecture-resource-utilization), [Rate Limiting](21-Ontology.Principles#architecture-rate-limiting), [Memory Efficiency](21-Ontology.Principles#architecture-memory-efficiency), [CDN / Edge Caching](21-Ontology.Principles#architecture-cdn-edge-caching), [Read Replica](21-Ontology.Principles#architecture-read-replica), [Queuing Theory](21-Ontology.Principles#architecture-queuing-theory), [Streaming Architecture](21-Ontology.Principles#architecture-streaming-architecture), [Single-Pass Processing](21-Ontology.Principles#architecture-single-pass-processing), [Lazy Evaluation](21-Ontology.Principles#architecture-lazy-evaluation), [Sequential Access](21-Ontology.Principles#architecture-sequential-access), [Forward-Only Processing](21-Ontology.Principles#architecture-forward-only-processing), [Dataflow Architecture](21-Ontology.Principles#architecture-dataflow-architecture), [Windowing](21-Ontology.Principles#architecture-windowing), [Fan-out/Fan-in](21-Ontology.Principles#architecture-fan-out-fan-in), [Batch-vs-Stream](21-Ontology.Principles#architecture-batch-vs-stream), [Plugin Architecture](21-Ontology.Principles#architecture-plugin-architecture), [Service Registry](21-Ontology.Principles#architecture-service-registry), [Registry Pattern](21-Ontology.Principles#architecture-registry-pattern), [Feature Toggle](21-Ontology.Principles#architecture-feature-toggle), [Self-Healing Architecture](21-Ontology.Principles#architecture-self-healing-architecture), [Health Checks](21-Ontology.Principles#architecture-health-checks), [Failover](21-Ontology.Principles#architecture-failover), [Redundancy](21-Ontology.Principles#architecture-redundancy), [Replication](21-Ontology.Principles#architecture-replication), [Auto-Scaling](21-Ontology.Principles#architecture-auto-scaling), [Auto-Remediation](21-Ontology.Principles#architecture-auto-remediation), [Blue-Green Deployment](21-Ontology.Principles#architecture-blue-green-deployment), [Canary Deployment](21-Ontology.Principles#architecture-canary-deployment), [Chaos Engineering](21-Ontology.Principles#architecture-chaos-engineering), [Graceful Shutdown](21-Ontology.Principles#architecture-graceful-shutdown), [RAID Redundancy](21-Ontology.Principles#architecture-raid-redundancy), [Canonical Model](21-Ontology.Principles#architecture-canonical-model), [Canonical Data Model](21-Ontology.Principles#architecture-canonical-data-model), [Normalization](21-Ontology.Principles#architecture-normalization), [Zero Trust Architecture](21-Ontology.Principles#architecture-zero-trust-architecture), [Threat Modeling](21-Ontology.Principles#architecture-threat-modeling), [Role-Based Access Control (RBAC)](21-Ontology.Principles#architecture-role-based-access-control), [Attribute-Based Access Control (ABAC)](21-Ontology.Principles#architecture-attribute-based-access-control), [Encryption at Rest](21-Ontology.Principles#architecture-encryption-at-rest), [Privacy by Design](21-Ontology.Principles#architecture-privacy-by-design), [Compliance](21-Ontology.Principles#architecture-compliance), [Governance](21-Ontology.Principles#architecture-governance), [Risk Management](21-Ontology.Principles#architecture-risk-management), [Continuous Compliance](21-Ontology.Principles#architecture-continuous-compliance), [CSRF Protection](21-Ontology.Principles#architecture-csrf-protection), [Session Management](21-Ontology.Principles#architecture-session-management), [Layered Architecture](21-Ontology.Principles#architecture-layered-architecture), [Microservices](21-Ontology.Principles#architecture-microservices), [Monolith Architecture](21-Ontology.Principles#architecture-monolith-architecture), [Service-Oriented Architecture](21-Ontology.Principles#architecture-service-oriented-architecture), [Space-Based Architecture](21-Ontology.Principles#architecture-space-based-architecture), [Write Barrier](21-Ontology.Principles#architecture-write-barrier), [Derived Party Count](21-Ontology.Principles#architecture-derived-party-count), [Fan-In Ceiling](21-Ontology.Principles#architecture-fan-in-ceiling), [Layer Spine Precedence](21-Ontology.Principles#architecture-layer-spine-precedence), [Case Dialect](21-Ontology.Principles#architecture-case-dialect), [ACID](21-Ontology.Principles#architecture-acid), [Isolation](21-Ontology.Principles#architecture-isolation), [Optimistic Locking](21-Ontology.Principles#architecture-optimistic-locking), [Pessimistic Locking](21-Ontology.Principles#architecture-pessimistic-locking), [Petri Nets](21-Ontology.Principles#architecture-petri-nets)

### discouraged

Details

Definition
A design that is avoided unless a stated need calls for it.

Principles
[Big Ball of Mud](21-Ontology.Principles#architecture-big-ball-of-mud), [God Object](21-Ontology.Principles#architecture-god-object), [Concrete Coupling](21-Ontology.Principles#architecture-concrete-coupling), [Schema Drift](21-Ontology.Principles#architecture-schema-drift), [Implicit Contract](21-Ontology.Principles#architecture-implicit-contract), [Hardcoded Configuration](21-Ontology.Principles#architecture-hardcoded-configuration), [Shared Mutable State](21-Ontology.Principles#architecture-shared-mutable-state), [Boundary Leakage](21-Ontology.Principles#architecture-boundary-leakage), [Manual-Only Governance](21-Ontology.Principles#architecture-manual-only-governance), [Opaque Runtime Behavior](21-Ontology.Principles#architecture-opaque-runtime-behavior), [Unowned Risk](21-Ontology.Principles#architecture-unowned-risk), [Unobservable Failure](21-Ontology.Principles#architecture-unobservable-failure), [Unversioned Breaking Change](21-Ontology.Principles#architecture-unversioned-breaking-change), [Distributed Monolith](21-Ontology.Principles#architecture-distributed-monolith), [Shotgun Surgery](21-Ontology.Principles#architecture-shotgun-surgery), [Divergent Change](21-Ontology.Principles#architecture-divergent-change), [Feature Envy](21-Ontology.Principles#architecture-feature-envy), [Inappropriate Intimacy](21-Ontology.Principles#architecture-inappropriate-intimacy), [Message Chain](21-Ontology.Principles#architecture-message-chain), [Middle Man](21-Ontology.Principles#architecture-middle-man), [Data Clumps](21-Ontology.Principles#architecture-data-clumps), [Primitive Obsession](21-Ontology.Principles#architecture-primitive-obsession), [Stringly Typed Programming](21-Ontology.Principles#architecture-stringly-typed-programming), [Boolean Trap](21-Ontology.Principles#architecture-boolean-trap), [Long Parameter List](21-Ontology.Principles#architecture-long-parameter-list), [Magic Value](21-Ontology.Principles#architecture-magic-value), [Speculative Generality](21-Ontology.Principles#architecture-speculative-generality), [Premature Abstraction](21-Ontology.Principles#architecture-premature-abstraction), [Over-Abstraction](21-Ontology.Principles#architecture-over-abstraction), [Golden Hammer](21-Ontology.Principles#architecture-golden-hammer), [Pattern Cargo Cult](21-Ontology.Principles#architecture-pattern-cargo-cult), [Lava Flow](21-Ontology.Principles#architecture-lava-flow), [Zombie Code](21-Ontology.Principles#architecture-zombie-code), [Temporal Coupling](21-Ontology.Principles#architecture-temporal-coupling), [Hidden Side Effect](21-Ontology.Principles#architecture-hidden-side-effect), [Action at a Distance](21-Ontology.Principles#architecture-action-at-a-distance), [Ambient Context](21-Ontology.Principles#architecture-ambient-context), [Inconsistent Error Model](21-Ontology.Principles#architecture-inconsistent-error-model), [Exception Control Flow](21-Ontology.Principles#architecture-exception-control-flow), [Null Semantics Drift](21-Ontology.Principles#architecture-null-semantics-drift), [Anemic Domain Model](21-Ontology.Principles#architecture-anemic-domain-model), [Transaction Script Sprawl](21-Ontology.Principles#architecture-transaction-script-sprawl), [Fat Controller](21-Ontology.Principles#architecture-fat-controller), [Repository Dump](21-Ontology.Principles#architecture-repository-dump), [Utility Dump](21-Ontology.Principles#architecture-utility-dump), [Framework Leakage](21-Ontology.Principles#architecture-framework-leakage), [Vendor Lock-In Leakage](21-Ontology.Principles#architecture-vendor-lock-in-leakage), [Circular Dependency](21-Ontology.Principles#architecture-circular-dependency), [Cyclic Deployment Dependency](21-Ontology.Principles#architecture-cyclic-deployment-dependency), [Synchronous Chain Trap](21-Ontology.Principles#architecture-synchronous-chain-trap), [Chatty Interface](21-Ontology.Principles#architecture-chatty-interface), [N Plus One Query](21-Ontology.Principles#architecture-n-plus-one-query), [Cache Poisoning by Design](21-Ontology.Principles#architecture-cache-poisoning-by-design), [Retry Storm](21-Ontology.Principles#architecture-retry-storm), [Timeout Omission](21-Ontology.Principles#architecture-timeout-omission), [Missing Backpressure](21-Ontology.Principles#architecture-missing-backpressure), [Silent Data Corruption](21-Ontology.Principles#architecture-silent-data-corruption), [Lost Update](21-Ontology.Principles#architecture-lost-update), [Dual Write](21-Ontology.Principles#architecture-dual-write), [Read-Your-Writes Violation](21-Ontology.Principles#architecture-read-your-writes-violation), [Security Theater](21-Ontology.Principles#architecture-security-theater), [Authorization Scattering](21-Ontology.Principles#architecture-authorization-scattering), [Secret Sprawl](21-Ontology.Principles#architecture-secret-sprawl), [Personal Data Oversharing](21-Ontology.Principles#architecture-personal-data-oversharing), [Observability Noise](21-Ontology.Principles#architecture-observability-noise), [Log-as-Control-Flow](21-Ontology.Principles#architecture-log-as-control-flow), [Manual Runbook Dependency](21-Ontology.Principles#architecture-manual-runbook-dependency), [Big-Bang Release](21-Ontology.Principles#architecture-big-bang-release), [Irreversible Migration](21-Ontology.Principles#architecture-irreversible-migration), [Big-Upfront Frozen Architecture](21-Ontology.Principles#architecture-big-upfront-frozen-architecture), [Architecture Astronaut](21-Ontology.Principles#architecture-architecture-astronaut), [Feature-Only Design](21-Ontology.Principles#architecture-feature-only-design), [Test Pyramid Inversion](21-Ontology.Principles#architecture-test-pyramid-inversion), [Mock Mirage](21-Ontology.Principles#architecture-mock-mirage), [Flaky Test Normalization](21-Ontology.Principles#architecture-flaky-test-normalization), [Prompt Sprawl](21-Ontology.Principles#architecture-prompt-sprawl), [Ungrounded Content](21-Ontology.Principles#architecture-ungrounded-content), [Model Version Ambiguity](21-Ontology.Principles#architecture-model-version-ambiguity), [Runtime Code Generation](21-Ontology.Principles#architecture-runtime-code-generation), [Singleton Pattern](21-Ontology.Principles#architecture-singleton-pattern), [Service Locator Pattern](21-Ontology.Principles#architecture-service-locator-pattern), [Contradicted Invariant](21-Ontology.Principles#architecture-contradicted-invariant), [Written Status Marker](21-Ontology.Principles#architecture-written-status-marker), [Invocation-Keyed Report](21-Ontology.Principles#architecture-invocation-keyed-report), [Narrowed Aggregate](21-Ontology.Principles#architecture-narrowed-aggregate), [Cyclic Tiebreak](21-Ontology.Principles#architecture-cyclic-tiebreak), [Destructive Closure](21-Ontology.Principles#architecture-destructive-closure), [Hand-Kept Index](21-Ontology.Principles#architecture-hand-kept-index)

## Domain tiers

Each domain tier is listed with its definition and the contracts whose domain carries it.

### process

Details

Definition
A domain whose contracts run at a stage of the derivation loop and carry a stage, an axis, a math type and a yield.

Contracts
[Evidence-Before-Generation](23-Ontology.Algorithms#algorithms-evidence-before-generation), [Semantic Operation Boundary](23-Ontology.Algorithms#algorithms-semantic-operation-boundary), [Capability Profile](23-Ontology.Algorithms#algorithms-capability-profile), [Creation History Collision](23-Ontology.Algorithms#algorithms-creation-history-collision), [Domain Cache Validation](23-Ontology.Algorithms#algorithms-domain-cache-validation), [Scope Extraction](23-Ontology.Algorithms#algorithms-scope-extraction), [Non-Destructive Domain Investigation](23-Ontology.Algorithms#algorithms-non-destructive-domain-investigation), [Domain Knowledge Base](23-Ontology.Algorithms#algorithms-domain-knowledge-base), [Risk Complexity Reversibility](23-Ontology.Algorithms#algorithms-risk-complexity-reversibility), [Existing Pattern Extraction](23-Ontology.Algorithms#algorithms-existing-pattern-extraction), [Knowledge Documentation Relevance](23-Ontology.Algorithms#algorithms-knowledge-documentation-relevance), [Principle Extraction](23-Ontology.Algorithms#algorithms-principle-extraction), [Adaptive Phase Boundary](23-Ontology.Algorithms#algorithms-adaptive-phase-boundary), [Phase Validation Requirement](23-Ontology.Algorithms#algorithms-phase-validation-requirement), [Portable Contract Composition](23-Ontology.Algorithms#algorithms-portable-contract-composition), [Validation Strategy Composition](23-Ontology.Algorithms#algorithms-validation-strategy-composition), [Replacement Safety](23-Ontology.Algorithms#algorithms-replacement-safety), [Adapter Rendering](23-Ontology.Algorithms#algorithms-adapter-rendering), [Audit Artifact](23-Ontology.Algorithms#algorithms-audit-artifact), [Semantic Compliance Validation](23-Ontology.Algorithms#algorithms-semantic-compliance-validation), [Evidence Grounding Validation](23-Ontology.Algorithms#algorithms-evidence-grounding-validation), [Algorithmic Embodiment Validation](23-Ontology.Algorithms#algorithms-algorithmic-embodiment-validation), [Final Generation Report](23-Ontology.Algorithms#algorithms-final-generation-report), [Agent Generation Completion](23-Ontology.Algorithms#algorithms-agent-generation-completion), [Agent Creator Kernel](23-Ontology.Algorithms#algorithms-agent-creator-kernel), [<Agent Generation Concern>](23-Ontology.Algorithms#algorithms-agent-generation-concern), [Hybrid Workflow Orchestration](23-Ontology.Algorithms#algorithms-hybrid-workflow-orchestration), [DSL Compliance Loading](23-Ontology.Algorithms#algorithms-dsl-compliance-loading), [Agent Workflow File Modification Recovery](23-Ontology.Algorithms#algorithms-agent-workflow-file-modification-recovery), [Context Forking Configuration](23-Ontology.Algorithms#algorithms-context-forking-configuration), [Verb-Based Execution Classification](23-Ontology.Algorithms#algorithms-verb-based-execution-classification), [Workspace Configuration Discovery](23-Ontology.Algorithms#algorithms-workspace-configuration-discovery), [Shared Document Workspace](23-Ontology.Algorithms#algorithms-shared-document-workspace), [Workflow Type Document Selection](23-Ontology.Algorithms#algorithms-workflow-type-document-selection), [Agent Sequence Definition](23-Ontology.Algorithms#algorithms-agent-sequence-definition), [Agent Document Responsibility](23-Ontology.Algorithms#algorithms-agent-document-responsibility), [Agent Activation Invocation](23-Ontology.Algorithms#algorithms-agent-activation-invocation), [Parallel Batch Execution](23-Ontology.Algorithms#algorithms-parallel-batch-execution), [Sequential Agent Execution](23-Ontology.Algorithms#algorithms-sequential-agent-execution), [Four-Dimensional Agent Graph](23-Ontology.Algorithms#algorithms-four-dimensional-agent-graph), [Handoff Signal](23-Ontology.Algorithms#algorithms-handoff-signal), [Orchestrator Action](23-Ontology.Algorithms#algorithms-orchestrator-action), [Workflow Coordination Sequence](23-Ontology.Algorithms#algorithms-workflow-coordination-sequence), [Workflow Recovery Loop](23-Ontology.Algorithms#algorithms-workflow-recovery-loop), [Checklist Integration](23-Ontology.Algorithms#algorithms-checklist-integration), [Phase Documentation Template](23-Ontology.Algorithms#algorithms-phase-documentation-template), [Workflow Principles Mapping](23-Ontology.Algorithms#algorithms-workflow-principles-mapping), [Capability Invocation Protocol](23-Ontology.Algorithms#algorithms-capability-invocation-protocol), [Template Assembly](23-Ontology.Algorithms#algorithms-template-assembly), [First-Time Initiation](23-Ontology.Algorithms#algorithms-first-time-initiation), [Workflow Validation Gate](23-Ontology.Algorithms#algorithms-workflow-validation-gate), [Workflow Creation Kernel](23-Ontology.Algorithms#algorithms-workflow-creation-kernel), [<Workflow Orchestration Concern>](23-Ontology.Algorithms#algorithms-workflow-orchestration-concern), [Static-to-Dynamic Readiness](23-Ontology.Algorithms#algorithms-static-to-dynamic-readiness), [Runtime-Neutral Automation Boundary](23-Ontology.Algorithms#algorithms-runtime-neutral-automation-boundary), [Automation Operation Mode](23-Ontology.Algorithms#algorithms-automation-operation-mode), [Capability Degradation](23-Ontology.Algorithms#algorithms-capability-degradation), [Automation Opportunity Detection](23-Ontology.Algorithms#algorithms-automation-opportunity-detection), [Intentional Static Separation](23-Ontology.Algorithms#algorithms-intentional-static-separation), [Breaking Point Calculation](23-Ontology.Algorithms#algorithms-breaking-point-calculation), [Automation Priority Ordering](23-Ontology.Algorithms#algorithms-automation-priority-ordering), [Convention Strength Analysis](23-Ontology.Algorithms#algorithms-convention-strength-analysis), [Extension Interface Discovery](23-Ontology.Algorithms#algorithms-extension-interface-discovery), [Scalability Projection](23-Ontology.Algorithms#algorithms-scalability-projection), [Performance-Aware Discovery Design](23-Ontology.Algorithms#algorithms-performance-aware-discovery-design), [Dynamic Extension Architecture](23-Ontology.Algorithms#algorithms-dynamic-extension-architecture), [Centralized Reference Resolver](23-Ontology.Algorithms#algorithms-centralized-reference-resolver), [Cache Invalidation Strategy](23-Ontology.Algorithms#algorithms-cache-invalidation-strategy), [Manual Fallback Preservation](23-Ontology.Algorithms#algorithms-manual-fallback-preservation), [Dynamic Failure Isolation](23-Ontology.Algorithms#algorithms-dynamic-failure-isolation), [Entry Point Migration](23-Ontology.Algorithms#algorithms-entry-point-migration), [Measured-vs-Estimated Validation](23-Ontology.Algorithms#algorithms-measured-vs-estimated-validation), [Architecture Validation Before Persistence](23-Ontology.Algorithms#algorithms-architecture-validation-before-persistence), [Knowledge Capture](23-Ontology.Algorithms#algorithms-knowledge-capture), [Automation Session Report](23-Ontology.Algorithms#algorithms-automation-session-report), [Automation Completion Status](23-Ontology.Algorithms#algorithms-automation-completion-status), [Automation Kernel](23-Ontology.Algorithms#algorithms-automation-kernel), [<Automation Concern>](23-Ontology.Algorithms#algorithms-automation-concern), [Runtime-Agnostic Adapter Boundary](23-Ontology.Algorithms#algorithms-runtime-agnostic-adapter-boundary), [Operation Mode Gating](23-Ontology.Algorithms#algorithms-operation-mode-gating), [Capability Disclosure](23-Ontology.Algorithms#algorithms-capability-disclosure), [Pattern Classification](23-Ontology.Algorithms#algorithms-pattern-classification), [Refactor Intent Classification](23-Ontology.Algorithms#algorithms-refactor-intent-classification), [Research Guidance](23-Ontology.Algorithms#algorithms-research-guidance), [Iterative Variation Discovery](23-Ontology.Algorithms#algorithms-iterative-variation-discovery), [Detection Registry](23-Ontology.Algorithms#algorithms-detection-registry), [Canonical Variation Selection](23-Ontology.Algorithms#algorithms-canonical-variation-selection), [Architecture Compliance Targeting](23-Ontology.Algorithms#algorithms-architecture-compliance-targeting), [Existing Solution Conflict](23-Ontology.Algorithms#algorithms-existing-solution-conflict), [Migration Action Mapping](23-Ontology.Algorithms#algorithms-migration-action-mapping), [Atomic Refactor Phase](23-Ontology.Algorithms#algorithms-atomic-refactor-phase), [Replacement Refactor](23-Ontology.Algorithms#algorithms-replacement-refactor), [Additive Debt Gate](23-Ontology.Algorithms#algorithms-additive-debt-gate), [Rollback-Centered Execution](23-Ontology.Algorithms#algorithms-rollback-centered-execution), [Pattern-Specific Validation](23-Ontology.Algorithms#algorithms-pattern-specific-validation), [Zero-Duplication Verification](23-Ontology.Algorithms#algorithms-zero-duplication-verification), [Validation Score](23-Ontology.Algorithms#algorithms-validation-score), [Developer Decision Gate](23-Ontology.Algorithms#algorithms-developer-decision-gate), [Completion Truthfulness](23-Ontology.Algorithms#algorithms-completion-truthfulness), [Centralization Report](23-Ontology.Algorithms#algorithms-centralization-report), [Centralization Kernel](23-Ontology.Algorithms#algorithms-centralization-kernel), [<Centralization Concern>](23-Ontology.Algorithms#algorithms-centralization-concern), [Orientation Stage](23-Ontology.Algorithms#algorithms-orientation-stage), [Authoritative Source Loading](23-Ontology.Algorithms#algorithms-authoritative-source-loading), [Trust Anchor](23-Ontology.Algorithms#algorithms-trust-anchor), [Intent & Directionality Normalization](23-Ontology.Algorithms#algorithms-intent-directionality-normalization), [Skeptical Context Acquisition](23-Ontology.Algorithms#algorithms-skeptical-context-acquisition), [Dynamic Discovery Pattern Generation](23-Ontology.Algorithms#algorithms-dynamic-discovery-pattern-generation), [Teleological Intent Gate](23-Ontology.Algorithms#algorithms-teleological-intent-gate), [Planning Stage](23-Ontology.Algorithms#algorithms-planning-stage), [Principle Activation](23-Ontology.Algorithms#algorithms-principle-activation), [Protocol Semantic Selection](23-Ontology.Algorithms#algorithms-protocol-semantic-selection), [Phase Decomposition](23-Ontology.Algorithms#algorithms-phase-decomposition), [Four-Dimensional Phase Graph](23-Ontology.Algorithms#algorithms-four-dimensional-phase-graph), [Dependency Linearization](23-Ontology.Algorithms#algorithms-dependency-linearization), [Severity Assignment](23-Ontology.Algorithms#algorithms-severity-assignment), [Loop Class Labeling](23-Ontology.Algorithms#algorithms-loop-class-labeling), [Compilation Stage](23-Ontology.Algorithms#algorithms-compilation-stage), [Codebase Pattern Enforcement](23-Ontology.Algorithms#algorithms-codebase-pattern-enforcement), [Verb Template Binding](23-Ontology.Algorithms#algorithms-verb-template-binding), [Task Atomization](23-Ontology.Algorithms#algorithms-task-atomization), [Ripple Chain Analysis](23-Ontology.Algorithms#algorithms-ripple-chain-analysis), [Validator Coverage](23-Ontology.Algorithms#algorithms-validator-coverage), [Structured Observability Context](23-Ontology.Algorithms#algorithms-structured-observability-context), [Cross-Cutting Surface Coverage](23-Ontology.Algorithms#algorithms-cross-cutting-surface-coverage), [Legacy Elimination](23-Ontology.Algorithms#algorithms-legacy-elimination), [Hierarchical Numbering](23-Ontology.Algorithms#algorithms-hierarchical-numbering), [Admissibility Constraint Gate](23-Ontology.Algorithms#algorithms-admissibility-constraint-stage), [Validation Stage](23-Ontology.Algorithms#algorithms-validation-stage), [Semantic Debt Policy](23-Ontology.Algorithms#algorithms-semantic-debt-policy), [Evidence-Based Claim Verification](23-Ontology.Algorithms#algorithms-evidence-based-claim-verification), [Validation Suite Battery](23-Ontology.Algorithms#algorithms-validation-suite-battery), [Repair Stage](23-Ontology.Algorithms#algorithms-repair-stage), [Bounded Repair Loop](23-Ontology.Algorithms#algorithms-bounded-repair-loop), [Severity Failure Routing](23-Ontology.Algorithms#algorithms-severity-failure-routing), [Rendering Stage](23-Ontology.Algorithms#algorithms-rendering-stage), [Checklist Output Rendering](23-Ontology.Algorithms#algorithms-checklist-output-rendering), [Explicit Termination](23-Ontology.Algorithms#algorithms-explicit-termination), [Cross-Stage Invariants](23-Ontology.Algorithms#algorithms-cross-stage-invariants), [Checklist Creation Kernel](23-Ontology.Algorithms#algorithms-checklist-creation-kernel), [<Checklist Governance Concern>](23-Ontology.Algorithms#algorithms-checklist-governance-concern), [Verification Loop](23-Ontology.Algorithms#algorithms-verification-loop), [Context Initialization](23-Ontology.Algorithms#algorithms-context-initialization), [Verification Execution](23-Ontology.Algorithms#algorithms-verification-execution), [Early Success Exit](23-Ontology.Algorithms#algorithms-early-success-exit), [Violation Classification](23-Ontology.Algorithms#algorithms-violation-classification), [Severity-Ordered Remediation](23-Ontology.Algorithms#algorithms-severity-ordered-remediation), [Iteration Bound](23-Ontology.Algorithms#algorithms-iteration-bound), [File-Scoped Fix](23-Ontology.Algorithms#algorithms-file-scoped-fix), [File Limit Remediation](23-Ontology.Algorithms#algorithms-file-limit-remediation), [Import Boundary Remediation](23-Ontology.Algorithms#algorithms-import-boundary-remediation), [Naming Convention Remediation](23-Ontology.Algorithms#algorithms-naming-convention-remediation), [Base-Class Compliance Remediation](23-Ontology.Algorithms#algorithms-base-class-compliance-remediation), [CSS Token Remediation](23-Ontology.Algorithms#algorithms-css-token-remediation), [DOM Factory Remediation](23-Ontology.Algorithms#algorithms-dom-factory-remediation), [Console Usage Remediation](23-Ontology.Algorithms#algorithms-console-usage-remediation), [Lifecycle Symmetry Remediation](23-Ontology.Algorithms#algorithms-lifecycle-symmetry-remediation), [Stylelint Post-Fix](23-Ontology.Algorithms#algorithms-stylelint-post-fix), [Reverification Gate](23-Ontology.Algorithms#algorithms-reverification-gate), [Partial Success Reporting](23-Ontology.Algorithms#algorithms-partial-success-reporting), [Completion Report](23-Ontology.Algorithms#algorithms-completion-report), [Codebase Verification Kernel](23-Ontology.Algorithms#algorithms-codebase-verification-kernel), [<Compliance Verification Concern>](23-Ontology.Algorithms#algorithms-compliance-verification-concern), [Phase-Separated Execution](23-Ontology.Algorithms#algorithms-phase-separated-execution), [Evidence-Gated Claim Verification](23-Ontology.Algorithms#algorithms-evidence-gated-claim-verification), [Validation Gate](23-Ontology.Algorithms#algorithms-validation-gate), [File Modification Recovery](23-Ontology.Algorithms#algorithms-file-modification-recovery), [Trust Anchor Declaration](23-Ontology.Algorithms#algorithms-trust-anchor-declaration), [Environment Capability Verification](23-Ontology.Algorithms#algorithms-environment-capability-verification), [Tool Calibration](23-Ontology.Algorithms#algorithms-tool-calibration), [Behavioral Self-Test](23-Ontology.Algorithms#algorithms-behavioral-self-test), [Adversarial Input Testing](23-Ontology.Algorithms#algorithms-adversarial-input-testing), [Defensive String Normalization](23-Ontology.Algorithms#algorithms-defensive-string-normalization), [Safe Arithmetic Contract](23-Ontology.Algorithms#algorithms-safe-arithmetic-contract), [Recursion Control](23-Ontology.Algorithms#algorithms-recursion-control), [Recursive Self-Verification](23-Ontology.Algorithms#algorithms-recursive-self-verification), [Advanced Tool Escalation](23-Ontology.Algorithms#algorithms-advanced-tool-escalation), [Investigation Report](23-Ontology.Algorithms#algorithms-investigation-report), [Action Log](23-Ontology.Algorithms#algorithms-action-log), [Contract-Based Verification Kernel](23-Ontology.Algorithms#algorithms-contract-based-verification-kernel), [<Context Verification Concern>](23-Ontology.Algorithms#algorithms-context-verification-concern), [Convergence Walk](23-Ontology.Algorithms#algorithms-convergence-walk), [Invocation Join](23-Ontology.Algorithms#algorithms-invocation-join), [Duplicate Disposition Walk](23-Ontology.Algorithms#algorithms-duplicate-disposition-walk), [Lifetime Resolution](23-Ontology.Algorithms#algorithms-lifetime-resolution), [Coverage Workspace](23-Ontology.Algorithms#algorithms-coverage-workspace), [Surface Grid Walk](23-Ontology.Algorithms#algorithms-surface-grid-walk), [Uncovered Gap Derivation](23-Ontology.Algorithms#algorithms-uncovered-gap-derivation), [Coverage Risk Prioritization](23-Ontology.Algorithms#algorithms-coverage-risk-prioritization), [Technique and Invariant Selection](23-Ontology.Algorithms#algorithms-technique-invariant-selection), [Test Authoring](23-Ontology.Algorithms#algorithms-test-authoring), [Evidence Verdict](23-Ontology.Algorithms#algorithms-evidence-verdict), [Coverage Ledger](23-Ontology.Algorithms#algorithms-coverage-ledger), [Coverage Completion](23-Ontology.Algorithms#algorithms-coverage-completion), [Test Coverage Kernel](23-Ontology.Algorithms#algorithms-test-coverage-kernel), [<Test Coverage Concern>](23-Ontology.Algorithms#algorithms-test-coverage-concern), [PAG Document Declaration](23-Ontology.Algorithms#algorithms-pag-document-declaration), [PAG Keyword Ontology](23-Ontology.Algorithms#algorithms-pag-keyword-ontology), [PAG Node Decomposition](23-Ontology.Algorithms#algorithms-pag-node-decomposition), [PAG Handoff Gate](23-Ontology.Algorithms#algorithms-pag-validation-gate), [PAG Explicit Control Flow](23-Ontology.Algorithms#algorithms-pag-explicit-control-flow), [PAG Invariant Record](23-Ontology.Algorithms#algorithms-pag-constraint-boundary), [PAG Semantic Operation](23-Ontology.Algorithms#algorithms-pag-tool-invocation), [PAG Structure Declaration](23-Ontology.Algorithms#algorithms-pag-coordination-construct), [PAG Ambiguity Reduction](23-Ontology.Algorithms#algorithms-pag-ambiguity-reduction), [PAG Authoring Kernel](23-Ontology.Algorithms#algorithms-pag-authoring-kernel), [PAG Well-Formedness Validation](23-Ontology.Algorithms#algorithms-pag-well-formedness-validation), [<PAG Instruction Concern>](23-Ontology.Algorithms#algorithms-pag-instruction-concern), [Analysis Workspace](23-Ontology.Algorithms#algorithms-analysis-workspace), [Registry Baseline](23-Ontology.Algorithms#algorithms-registry-baseline), [Compliance Gap](23-Ontology.Algorithms#algorithms-compliance-gap), [Semantic Domain Partitioning](23-Ontology.Algorithms#algorithms-semantic-domain-partitioning), [Behavioral Signature Extraction](23-Ontology.Algorithms#algorithms-behavioral-signature-extraction), [Cross-Class Pattern Detection](23-Ontology.Algorithms#algorithms-cross-class-pattern-detection), [Behavioral Inconsistency](23-Ontology.Algorithms#algorithms-behavioral-inconsistency), [Sequential Chain Duplication](23-Ontology.Algorithms#algorithms-sequential-chain-duplication), [Temporal Coupling Detection](23-Ontology.Algorithms#algorithms-temporal-coupling-detection), [Relational Graph Duplication](23-Ontology.Algorithms#algorithms-relational-graph-duplication), [Causal Wiring Duplication](23-Ontology.Algorithms#algorithms-causal-wiring-duplication), [Anomaly Outlier Detection](23-Ontology.Algorithms#algorithms-anomaly-outlier-detection), [Conceptual Duplication Detection](23-Ontology.Algorithms#algorithms-conceptual-duplication-detection), [Fractal Scale Duplication](23-Ontology.Algorithms#algorithms-fractal-scale-duplication), [Anti-Pattern Classification](23-Ontology.Algorithms#algorithms-anti-pattern-classification), [Anti-Pattern Priority Matrix](23-Ontology.Algorithms#algorithms-anti-pattern-priority-matrix), [Abstraction Boundary Principle](23-Ontology.Algorithms#algorithms-abstraction-boundary-principle), [Base-Class Candidate Selection](23-Ontology.Algorithms#algorithms-base-class-candidate-selection), [Concrete-vs-Abstract Responsibility Split](23-Ontology.Algorithms#algorithms-concrete-vs-abstract-responsibility-split), [Template Method Lifecycle](23-Ontology.Algorithms#algorithms-template-method-lifecycle), [Base Schematic Composition](23-Ontology.Algorithms#algorithms-base-schematic-composition), [Migration Ordering](23-Ontology.Algorithms#algorithms-migration-ordering), [Backup-Verified Migration](23-Ontology.Algorithms#algorithms-backup-verified-migration), [Anti-Pattern Elimination Verification](23-Ontology.Algorithms#algorithms-anti-pattern-elimination-verification), [Registry Regeneration](23-Ontology.Algorithms#algorithms-registry-regeneration), [Anti-Reintroduction Gate](23-Ontology.Algorithms#algorithms-anti-reintroduction-gate), [Distillation Metrics](23-Ontology.Algorithms#algorithms-distillation-metrics), [Pattern Distillation History](23-Ontology.Algorithms#algorithms-pattern-distillation-history), [Pattern Distillation Completion Truthfulness](23-Ontology.Algorithms#algorithms-pattern-distillation-completion-truthfulness), [Pattern Distiller Kernel](23-Ontology.Algorithms#algorithms-pattern-distiller-kernel), [<Pattern Distillation Concern>](23-Ontology.Algorithms#algorithms-pattern-distillation-concern), [Profile Compose](23-Ontology.Algorithms#algorithms-profile-compose), [Delta Capture](23-Ontology.Algorithms#algorithms-delta-capture), [Idempotent Merge](23-Ontology.Algorithms#algorithms-idempotent-merge), [Version Provenance](23-Ontology.Algorithms#algorithms-version-provenance), [Deterministic Merge Core](23-Ontology.Algorithms#algorithms-deterministic-merge-core), [Persistence Fork](23-Ontology.Algorithms#algorithms-persistence-fork), [Seed Composition](23-Ontology.Algorithms#algorithms-seed-composition), [Living Profile Kernel](23-Ontology.Algorithms#algorithms-living-profile-kernel), [<Living Accumulation Concern>](23-Ontology.Algorithms#algorithms-living-accumulation-concern), [Living Plan State](23-Ontology.Algorithms#algorithms-living-plan-state), [Boundary Reconciliation](23-Ontology.Algorithms#algorithms-boundary-reconciliation), [Phase Close Gate](23-Ontology.Algorithms#algorithms-phase-close-gate), [Plan Phase Verification](23-Ontology.Algorithms#algorithms-plan-phase-verification), [Governed Autonomous Plan Loop](23-Ontology.Algorithms#algorithms-governed-autonomous-plan-loop), [<Governed Plan Concern>](23-Ontology.Algorithms#algorithms-governed-plan-concern), [Quality Governance Loop](23-Ontology.Algorithms#algorithms-quality-governance-loop), [Canonical Config Resolution](23-Ontology.Algorithms#algorithms-canonical-config-resolution), [Stage Ordering](23-Ontology.Algorithms#algorithms-stage-ordering), [Comment Normalization Remediation](23-Ontology.Algorithms#algorithms-comment-normalization-remediation), [Custom-Rule Derivation](23-Ontology.Algorithms#algorithms-custom-rule-derivation), [Machine Verdict Derivation](23-Ontology.Algorithms#algorithms-machine-verdict-derivation), [Bounded Cascade Termination](23-Ontology.Algorithms#algorithms-bounded-cascade-termination), [Quality-Engine Kernel](23-Ontology.Algorithms#algorithms-quality-engine-concern), [Composed Turn Contract](23-Ontology.Algorithms#algorithms-composed-turn-contract), [Loop-Owned Mode Selection](23-Ontology.Algorithms#algorithms-loop-owned-mode-selection), [Versioned Turn Provenance](23-Ontology.Algorithms#algorithms-versioned-turn-provenance), [Mode Contract Validation](23-Ontology.Algorithms#algorithms-mode-contract-validation), [<Mode-Driven Response Schema>](23-Ontology.Algorithms#algorithms-mode-driven-response-schema), [Taxonomy Jurisdiction](23-Ontology.Algorithms#algorithms-taxonomy-jurisdiction), [Reshape Risk Priority](23-Ontology.Algorithms#algorithms-reshape-risk-priority), [Path Role Walk](23-Ontology.Algorithms#algorithms-path-role-walk), [Concern Classification](23-Ontology.Algorithms#algorithms-concern-classification), [Name Projection](23-Ontology.Algorithms#algorithms-name-projection), [Container Reshape](23-Ontology.Algorithms#algorithms-container-reshape), [Vocabulary Admission Gate](23-Ontology.Algorithms#algorithms-vocabulary-admission-gate), [Discovery Verification](23-Ontology.Algorithms#algorithms-discovery-verification), [Taxonomy Ledger](23-Ontology.Algorithms#algorithms-taxonomy-ledger), [Taxonomy Completion](23-Ontology.Algorithms#algorithms-taxonomy-completion), [Container Ladder](23-Ontology.Algorithms#algorithms-container-ladder), [Export Triage Ladder](23-Ontology.Algorithms#algorithms-export-triage-ladder), [Dialect Resolution](23-Ontology.Algorithms#algorithms-dialect-resolution), [Alignment Cadence](23-Ontology.Algorithms#algorithms-alignment-cadence), [Taxonomy Kernel](23-Ontology.Algorithms#algorithms-taxonomy-kernel), [<Taxonomy Concern>](23-Ontology.Algorithms#algorithms-taxonomy-concern)

### leaf

Details

Definition
A domain whose contracts carry a math type and a yield and run at no loop stage.

Contracts
[Anti-Pattern Inversion](23-Ontology.Algorithms#algorithms-anti-pattern-inversion), [Anti-Pattern Propagation Kernel](23-Ontology.Algorithms#algorithms-anti-pattern-propagation-kernel), [Anti-Pattern Remediation Algebra](23-Ontology.Algorithms#algorithms-anti-pattern-remediation-algebra), [Architecture Smell Record](23-Ontology.Algorithms#algorithms-architecture-smell-record), [Anti-Pattern Rule Compiler](23-Ontology.Algorithms#algorithms-anti-pattern-rule-compiler), [Smell Taxonomy](23-Ontology.Algorithms#algorithms-smell-taxonomy), [Anti-Pattern Relationship Record](23-Ontology.Algorithms#algorithms-anti-pattern-relationship-record), [<Architecture Anti-Pattern>](23-Ontology.Algorithms#algorithms-architecture-anti-pattern), [Document Truth Alignment](23-Ontology.Algorithms#algorithms-document-truth-alignment), [Architectural Contract Kernel](23-Ontology.Algorithms#algorithms-architectural-contract-kernel), [Responsibility Boundary](23-Ontology.Algorithms#algorithms-responsibility-boundary), [Coupling Control](23-Ontology.Algorithms#algorithms-coupling-control), [Interface Contract](23-Ontology.Algorithms#algorithms-interface-contract), [Substitutability](23-Ontology.Algorithms#algorithms-substitutability), [Canonical Data](23-Ontology.Algorithms#algorithms-canonical-data), [Domain Boundary](23-Ontology.Algorithms#algorithms-domain-boundary), [Self-Description Manifest](23-Ontology.Algorithms#algorithms-self-description-manifest), [Runtime Discovery](23-Ontology.Algorithms#algorithms-runtime-discovery), [Extension Point](23-Ontology.Algorithms#algorithms-extension-point), [Construction Boundary](23-Ontology.Algorithms#algorithms-construction-boundary), [Structural Mediation](23-Ontology.Algorithms#algorithms-structural-mediation), [Behavioral Dispatch](23-Ontology.Algorithms#algorithms-behavioral-dispatch), [Architectural Style Boundary](23-Ontology.Algorithms#algorithms-architectural-style-boundary), [Port Adapter](23-Ontology.Algorithms#algorithms-port-adapter), [Event Messaging](23-Ontology.Algorithms#algorithms-event-messaging), [Saga Compensation](23-Ontology.Algorithms#algorithms-saga-compensation), [Transaction Boundary](23-Ontology.Algorithms#algorithms-transaction-boundary), [Idempotent Side Effect](23-Ontology.Algorithms#algorithms-idempotent-side-effect), [Deterministic Core](23-Ontology.Algorithms#algorithms-deterministic-core), [Verification Fitness](23-Ontology.Algorithms#algorithms-verification-fitness), [Error Boundary](23-Ontology.Algorithms#algorithms-error-boundary), [Resilience Control](23-Ontology.Algorithms#algorithms-resilience-control), [Recovery Deployment](23-Ontology.Algorithms#algorithms-recovery-deployment), [Observability Trace](23-Ontology.Algorithms#algorithms-observability-trace), [Causality Ordering](23-Ontology.Algorithms#algorithms-causality-ordering), [Performance Scaling](23-Ontology.Algorithms#algorithms-performance-scaling), [Cache Correctness](23-Ontology.Algorithms#algorithms-cache-correctness), [Portability Environment](23-Ontology.Algorithms#algorithms-portability-environment), [Security Policy](23-Ontology.Algorithms#algorithms-security-policy), [Control Plane](23-Ontology.Algorithms#algorithms-control-plane), [Declarative Metaprogramming](23-Ontology.Algorithms#algorithms-declarative-metaprogramming), [Streaming Dataflow](23-Ontology.Algorithms#algorithms-streaming-dataflow), [RAG Knowledge Boundary](23-Ontology.Algorithms#algorithms-rag-knowledge-boundary), [Architecture Selection Meta-Algorithm](23-Ontology.Algorithms#algorithms-architecture-selection-meta-algorithm), [Universal Architectural Concern Template](23-Ontology.Algorithms#algorithms-universal-architectural-concern-template), [Architectural Contract Algebra](23-Ontology.Algorithms#algorithms-architectural-contract-algebra), [Manifest-Driven Documentation](23-Ontology.Algorithms#algorithms-manifest-driven-documentation), [Consumer Config SSOT](23-Ontology.Algorithms#algorithms-consumer-config-ssot), [Finite State Machine](23-Ontology.Algorithms#algorithms-finite-state-machine), [Statecharts](23-Ontology.Algorithms#algorithms-statecharts), [Petri Nets](23-Ontology.Algorithms#algorithms-petri-nets), [Queuing Theory](23-Ontology.Algorithms#algorithms-queuing-theory), [Architectural Relationship Record](23-Ontology.Algorithms#algorithms-architectural-relationship-record), [Architecture Knowledge Graph](23-Ontology.Algorithms#algorithms-architecture-knowledge-graph), [Architectural Force Classification](23-Ontology.Algorithms#algorithms-architectural-force-classification), [Dependency Closure](23-Ontology.Algorithms#algorithms-dependency-closure), [Reinforcement Propagation](23-Ontology.Algorithms#algorithms-reinforcement-propagation), [Conflict and Tension Resolution](23-Ontology.Algorithms#algorithms-conflict-and-tension-resolution), [Severity Policy](23-Ontology.Algorithms#algorithms-severity-policy), [Violation Detection](23-Ontology.Algorithms#algorithms-violation-detection), [Measurement Normalization](23-Ontology.Algorithms#algorithms-measurement-normalization), [Refactor Selection](23-Ontology.Algorithms#algorithms-refactor-selection), [Enforcement Gate](23-Ontology.Algorithms#algorithms-enforcement-gate), [Architecture Assessment](23-Ontology.Algorithms#algorithms-architecture-assessment), [Modular Boundary Compliance](23-Ontology.Algorithms#algorithms-modular-boundary-compliance), [Contract Compatibility](23-Ontology.Algorithms#algorithms-contract-compatibility), [Canonical Semantics](23-Ontology.Algorithms#algorithms-canonical-semantics), [Self-Description and Discovery](23-Ontology.Algorithms#algorithms-self-description-and-discovery), [Runtime Extensibility](23-Ontology.Algorithms#algorithms-runtime-extensibility), [Pattern Selection](23-Ontology.Algorithms#algorithms-pattern-selection), [Event and Messaging Consistency](23-Ontology.Algorithms#algorithms-event-and-messaging-consistency), [State and Transaction Safety](23-Ontology.Algorithms#algorithms-state-and-transaction-safety), [Correctness Verification](23-Ontology.Algorithms#algorithms-correctness-verification), [Resilience Policy](23-Ontology.Algorithms#algorithms-resilience-policy), [Observability and Auditability](23-Ontology.Algorithms#algorithms-observability-and-auditability), [Performance and Scalability](23-Ontology.Algorithms#algorithms-performance-and-scalability), [Security Governance](23-Ontology.Algorithms#algorithms-security-governance), [Architecture Evolution Governance](23-Ontology.Algorithms#algorithms-architecture-evolution-governance), [Control Plane Coordination](23-Ontology.Algorithms#algorithms-control-plane-coordination), [Metaprogramming Safety](23-Ontology.Algorithms#algorithms-metaprogramming-safety), [Model Lifecycle Governance](23-Ontology.Algorithms#algorithms-model-lifecycle-governance), [Architectural Recommendation](23-Ontology.Algorithms#algorithms-architectural-recommendation), [Architecture Fitness Function Generation](23-Ontology.Algorithms#algorithms-architecture-fitness-function-generation), [Architecture Refactoring Roadmap](23-Ontology.Algorithms#algorithms-architecture-refactoring-roadmap), [Concept Cluster Extraction](23-Ontology.Algorithms#algorithms-concept-cluster-extraction), [Architecture Decision Support](23-Ontology.Algorithms#algorithms-architecture-decision-support), [Relationship Schema Validation](23-Ontology.Algorithms#algorithms-relationship-schema-validation), [Architecture Catalog Compiler](23-Ontology.Algorithms#algorithms-architecture-catalog-compiler), [Master Architecture Governance Kernel](23-Ontology.Algorithms#algorithms-master-architecture-governance-kernel), [Architectural Relationship Algebra](23-Ontology.Algorithms#algorithms-architectural-relationship-algebra), [Constraints Over Shortcuts](23-Ontology.Algorithms#algorithms-no-shortcuts), [Forward Compatibility Over Backward Compatibility](23-Ontology.Algorithms#algorithms-no-backward-compat), [Fail-Fast Over Fallback](23-Ontology.Algorithms#algorithms-no-fallback), [Explicit Removal Over Deprecation](23-Ontology.Algorithms#algorithms-no-deprecation), [Greenfield Over Legacy](23-Ontology.Algorithms#algorithms-no-legacy), [Single-Path Determinism Over Dual-Path](23-Ontology.Algorithms#algorithms-no-dual-path), [Immediacy Over Deferring](23-Ontology.Algorithms#algorithms-no-deferring), [Mandatory Over Optional](23-Ontology.Algorithms#algorithms-no-optional), [Now Over For-Now](23-Ontology.Algorithms#algorithms-no-for-now), [Observed Execution Over Unobserved](23-Ontology.Algorithms#algorithms-no-unobserved), [Compression Over Repetition](23-Ontology.Algorithms#algorithms-no-uncompressed), [Approved Evolution Over Unapproved](23-Ontology.Algorithms#algorithms-no-unapproved), [Enforced Feedback Over Ignored](23-Ontology.Algorithms#algorithms-no-ignored-feedback), [Single Owner Over Shared Ownership](23-Ontology.Algorithms#algorithms-no-shared-ownership), [Bounded Lifetime Over Unbounded](23-Ontology.Algorithms#algorithms-no-unbounded), [Enforced Symmetry Over Asymmetric Lifecycle](23-Ontology.Algorithms#algorithms-no-asymmetric), [Explicit Retention Over Implicit](23-Ontology.Algorithms#algorithms-no-implicit-retention), [Structural Release Over Discipline](23-Ontology.Algorithms#algorithms-no-discipline-release), [Immutable Data Over Mutable State](23-Ontology.Algorithms#algorithms-no-mutable), [Errors As Language Over Silent Errors](23-Ontology.Algorithms#algorithms-no-silent), [Explicit Invalidity Over Hidden](23-Ontology.Algorithms#algorithms-no-hidden-invalidity), [Event Emission Over Parent Callbacks](23-Ontology.Algorithms#algorithms-no-callbacks), [Monotonic Growth Over Retraction](23-Ontology.Algorithms#algorithms-no-retraction), [Semantic Addressing Over Location Addressing](23-Ontology.Algorithms#algorithms-no-location), [Ordinal Time Over Timestamps](23-Ontology.Algorithms#algorithms-no-timestamps), [Homoiconicity Over Separation](23-Ontology.Algorithms#algorithms-no-separation), [Bounded Complexity Over Unlimited](23-Ontology.Algorithms#algorithms-no-unlimited), [Computed Health Over Metric Health](23-Ontology.Algorithms#algorithms-no-metrics), [Secret Store Over Hardcoded Secrets](23-Ontology.Algorithms#algorithms-no-hardcoded-secrets), [Boundary Validation Over Unvalidated Input](23-Ontology.Algorithms#algorithms-no-unvalidated-input), [Least Privilege Over Broad Privilege](23-Ontology.Algorithms#algorithms-no-broad-privilege), [Config Externalization Over Env Fallback](23-Ontology.Algorithms#algorithms-no-env-fallback), [Profile-First Over Unmeasured Optimization](23-Ontology.Algorithms#algorithms-no-unmeasured-optimization), [Rule As Code Over Convention](23-Ontology.Algorithms#algorithms-no-convention-enforcement), [Design By Contract Over Implicit Contract](23-Ontology.Algorithms#algorithms-no-implicit-contract), [Versioned Evolution Over Breaking Change](23-Ontology.Algorithms#algorithms-no-breaking-change), [Schema-Validated Boundary Over Untyped](23-Ontology.Algorithms#algorithms-no-untyped-boundary), [Atomic Boundary Over Partial Commit](23-Ontology.Algorithms#algorithms-no-partial-commit), [Saga Compensation Over Distributed 2PC](23-Ontology.Algorithms#algorithms-no-distributed-2pc), [Async Events Over Synchronous Cross-Boundary](23-Ontology.Algorithms#algorithms-no-sync-cross-boundary), [Observable Signals Over Opaque Runtime](23-Ontology.Algorithms#algorithms-no-opaque-runtime), [Injected Dependency Over Hidden](23-Ontology.Algorithms#algorithms-no-hidden-dependency), [Convention Discovery Over Hardcoded Wiring](23-Ontology.Algorithms#algorithms-no-hardcoded-wiring), [Declarative Config Over Imperative](23-Ontology.Algorithms#algorithms-no-imperative-config), [Anti-Corruption Layer Over Cross-Context Leak](23-Ontology.Algorithms#algorithms-no-leaky-context), [Injected Nondeterminism Over Hidden](23-Ontology.Algorithms#algorithms-no-hidden-nondeterminism), [Pattern By Fit Over Speculative Pattern](23-Ontology.Algorithms#algorithms-no-speculative-pattern), [Cascade Layer Partition](23-Ontology.Algorithms#algorithms-cascade-layer-partition), [Token Source-of-Truth](23-Ontology.Algorithms#algorithms-token-source-of-truth), [Type-Keyed Appearance](23-Ontology.Algorithms#algorithms-type-keyed-appearance), [Custom Type Registration](23-Ontology.Algorithms#algorithms-custom-type-registration), [Governed Construction Boundary](23-Ontology.Algorithms#algorithms-governed-construction-boundary), [Placement Isolation](23-Ontology.Algorithms#algorithms-placement-isolation), [Assembly Composition](23-Ontology.Algorithms#algorithms-assembly-composition), [Layer Fitness Enforcement](23-Ontology.Algorithms#algorithms-layer-fitness-enforcement), [Type-Migration Centralization](23-Ontology.Algorithms#algorithms-type-migration-centralization), [CSS Type-Cascade Kernel](23-Ontology.Algorithms#algorithms-css-type-cascade-concern)

### exempt

Details

Definition
A domain whose contracts carry no math type, yield or loop stage.

Contracts
[Structural Core](23-Ontology.Algorithms#algorithms-structural-core), [Correctness Core](23-Ontology.Algorithms#algorithms-correctness-core), [Evolution Principles](23-Ontology.Algorithms#algorithms-evolution-principles), [Resource Core](23-Ontology.Algorithms#algorithms-resource-core), [Execution Core](23-Ontology.Algorithms#algorithms-execution-core), [Computation Core](23-Ontology.Algorithms#algorithms-computation-core), [Security Core](23-Ontology.Algorithms#algorithms-security-core), [Performance Core](23-Ontology.Algorithms#algorithms-performance-core), [Contracts Core](23-Ontology.Algorithms#algorithms-contracts-core), [Causality Core](23-Ontology.Algorithms#algorithms-causality-core), [Declarative Core](23-Ontology.Algorithms#algorithms-declarative-core), [Extensibility Core](23-Ontology.Algorithms#algorithms-extensibility-core), [Observability](23-Ontology.Algorithms#algorithms-observability), [Enforcement Core](23-Ontology.Algorithms#algorithms-enforcement-core), [Atomic Boundary](23-Ontology.Algorithms#algorithms-atomic-boundary), [Human Factors](23-Ontology.Algorithms#algorithms-human-factors), [Domain Modeling](23-Ontology.Algorithms#algorithms-domain-modeling), [Design Patterns Core](23-Ontology.Algorithms#algorithms-design-patterns-core), [State Pattern](23-Ontology.Algorithms#algorithms-state-pattern), [Separation of Concerns](23-Ontology.Algorithms#algorithms-separation-of-concerns), [Concurrency Correctness](23-Ontology.Algorithms#algorithms-concurrency-correctness), [Capacity Planning](23-Ontology.Algorithms#algorithms-capacity-planning)

## Verdicts

Each verdict is listed with its definition and the test surfaces that can return it.

### pass

Details

Definition
A verdict for a surface whose evidence is not empty and every claim in it holds.

Test surfaces
[semantic-correctness](24-Ontology.Reasoning#reasoning-test-surface-semantic-correctness), [functional-correctness](24-Ontology.Reasoning#reasoning-test-surface-functional-correctness), [state-correctness](24-Ontology.Reasoning#reasoning-test-surface-state-correctness), [interface-correctness](24-Ontology.Reasoning#reasoning-test-surface-interface-correctness), [interaction-correctness](24-Ontology.Reasoning#reasoning-test-surface-interaction-correctness), [temporal-correctness](24-Ontology.Reasoning#reasoning-test-surface-temporal-correctness), [concurrency-correctness](24-Ontology.Reasoning#reasoning-test-surface-concurrency-correctness), [memory-correctness](24-Ontology.Reasoning#reasoning-test-surface-memory-correctness), [resource-correctness](24-Ontology.Reasoning#reasoning-test-surface-resource-correctness), [performance-correctness](24-Ontology.Reasoning#reasoning-test-surface-performance-correctness), [reliability-correctness](24-Ontology.Reasoning#reasoning-test-surface-reliability-correctness), [availability-correctness](24-Ontology.Reasoning#reasoning-test-surface-availability-correctness), [consistency-correctness](24-Ontology.Reasoning#reasoning-test-surface-consistency-correctness), [data-correctness](24-Ontology.Reasoning#reasoning-test-surface-data-correctness), [numerical-correctness](24-Ontology.Reasoning#reasoning-test-surface-numerical-correctness), [security-correctness](24-Ontology.Reasoning#reasoning-test-surface-security-correctness), [determinism-correctness](24-Ontology.Reasoning#reasoning-test-surface-determinism-correctness), [protocol-correctness](24-Ontology.Reasoning#reasoning-test-surface-protocol-correctness), [configuration-correctness](24-Ontology.Reasoning#reasoning-test-surface-configuration-correctness), [observability-correctness](24-Ontology.Reasoning#reasoning-test-surface-observability-correctness)

### fail

Details

Definition
A verdict for a surface whose evidence is not empty and a claim in it does not hold.

Test surfaces
[semantic-correctness](24-Ontology.Reasoning#reasoning-test-surface-semantic-correctness), [functional-correctness](24-Ontology.Reasoning#reasoning-test-surface-functional-correctness), [state-correctness](24-Ontology.Reasoning#reasoning-test-surface-state-correctness), [interface-correctness](24-Ontology.Reasoning#reasoning-test-surface-interface-correctness), [interaction-correctness](24-Ontology.Reasoning#reasoning-test-surface-interaction-correctness), [temporal-correctness](24-Ontology.Reasoning#reasoning-test-surface-temporal-correctness), [concurrency-correctness](24-Ontology.Reasoning#reasoning-test-surface-concurrency-correctness), [memory-correctness](24-Ontology.Reasoning#reasoning-test-surface-memory-correctness), [resource-correctness](24-Ontology.Reasoning#reasoning-test-surface-resource-correctness), [performance-correctness](24-Ontology.Reasoning#reasoning-test-surface-performance-correctness), [reliability-correctness](24-Ontology.Reasoning#reasoning-test-surface-reliability-correctness), [availability-correctness](24-Ontology.Reasoning#reasoning-test-surface-availability-correctness), [consistency-correctness](24-Ontology.Reasoning#reasoning-test-surface-consistency-correctness), [data-correctness](24-Ontology.Reasoning#reasoning-test-surface-data-correctness), [numerical-correctness](24-Ontology.Reasoning#reasoning-test-surface-numerical-correctness), [security-correctness](24-Ontology.Reasoning#reasoning-test-surface-security-correctness), [determinism-correctness](24-Ontology.Reasoning#reasoning-test-surface-determinism-correctness), [protocol-correctness](24-Ontology.Reasoning#reasoning-test-surface-protocol-correctness), [configuration-correctness](24-Ontology.Reasoning#reasoning-test-surface-configuration-correctness), [observability-correctness](24-Ontology.Reasoning#reasoning-test-surface-observability-correctness)

### unknown

Details

Definition
A verdict for a surface no evidence reaches, which a report keeps apart from pass.

Test surfaces
[semantic-correctness](24-Ontology.Reasoning#reasoning-test-surface-semantic-correctness), [functional-correctness](24-Ontology.Reasoning#reasoning-test-surface-functional-correctness), [state-correctness](24-Ontology.Reasoning#reasoning-test-surface-state-correctness), [interface-correctness](24-Ontology.Reasoning#reasoning-test-surface-interface-correctness), [interaction-correctness](24-Ontology.Reasoning#reasoning-test-surface-interaction-correctness), [temporal-correctness](24-Ontology.Reasoning#reasoning-test-surface-temporal-correctness), [concurrency-correctness](24-Ontology.Reasoning#reasoning-test-surface-concurrency-correctness), [memory-correctness](24-Ontology.Reasoning#reasoning-test-surface-memory-correctness), [resource-correctness](24-Ontology.Reasoning#reasoning-test-surface-resource-correctness), [performance-correctness](24-Ontology.Reasoning#reasoning-test-surface-performance-correctness), [reliability-correctness](24-Ontology.Reasoning#reasoning-test-surface-reliability-correctness), [availability-correctness](24-Ontology.Reasoning#reasoning-test-surface-availability-correctness), [consistency-correctness](24-Ontology.Reasoning#reasoning-test-surface-consistency-correctness), [data-correctness](24-Ontology.Reasoning#reasoning-test-surface-data-correctness), [numerical-correctness](24-Ontology.Reasoning#reasoning-test-surface-numerical-correctness), [security-correctness](24-Ontology.Reasoning#reasoning-test-surface-security-correctness), [determinism-correctness](24-Ontology.Reasoning#reasoning-test-surface-determinism-correctness), [protocol-correctness](24-Ontology.Reasoning#reasoning-test-surface-protocol-correctness), [configuration-correctness](24-Ontology.Reasoning#reasoning-test-surface-configuration-correctness), [observability-correctness](24-Ontology.Reasoning#reasoning-test-surface-observability-correctness)

## Predicate types

Each predicate type is listed with its definition and the test surfaces that use it.

### invariant

Details

Definition
A claim that a property holds in every state the surface reaches.

Test surfaces
[functional-correctness](24-Ontology.Reasoning#reasoning-test-surface-functional-correctness), [concurrency-correctness](24-Ontology.Reasoning#reasoning-test-surface-concurrency-correctness), [consistency-correctness](24-Ontology.Reasoning#reasoning-test-surface-consistency-correctness), [data-correctness](24-Ontology.Reasoning#reasoning-test-surface-data-correctness), [numerical-correctness](24-Ontology.Reasoning#reasoning-test-surface-numerical-correctness), [observability-correctness](24-Ontology.Reasoning#reasoning-test-surface-observability-correctness)

### equivalence

Details

Definition
A claim that two representations produce the same result.

Test surfaces
[semantic-correctness](24-Ontology.Reasoning#reasoning-test-surface-semantic-correctness), [interaction-correctness](24-Ontology.Reasoning#reasoning-test-surface-interaction-correctness), [determinism-correctness](24-Ontology.Reasoning#reasoning-test-surface-determinism-correctness)

### bound

Details

Definition
A claim that a measured value stays within a limit.

Test surfaces
[temporal-correctness](24-Ontology.Reasoning#reasoning-test-surface-temporal-correctness), [memory-correctness](24-Ontology.Reasoning#reasoning-test-surface-memory-correctness), [performance-correctness](24-Ontology.Reasoning#reasoning-test-surface-performance-correctness), [availability-correctness](24-Ontology.Reasoning#reasoning-test-surface-availability-correctness)

### temporal-order

Details

Definition
A claim that one event happens before another.

Test surfaces
[state-correctness](24-Ontology.Reasoning#reasoning-test-surface-state-correctness), [protocol-correctness](24-Ontology.Reasoning#reasoning-test-surface-protocol-correctness)

### schema

Details

Definition
A claim that a value has its declared shape.

Test surfaces
[interface-correctness](24-Ontology.Reasoning#reasoning-test-surface-interface-correctness), [configuration-correctness](24-Ontology.Reasoning#reasoning-test-surface-configuration-correctness)

### absence

Details

Definition
A claim that something does not occur, over a declared population.

Test surfaces
[resource-correctness](24-Ontology.Reasoning#reasoning-test-surface-resource-correctness), [reliability-correctness](24-Ontology.Reasoning#reasoning-test-surface-reliability-correctness), [security-correctness](24-Ontology.Reasoning#reasoning-test-surface-security-correctness)

## Evidence sources

Each evidence source is listed with its definition and the test surfaces that draw on it.

### test-result

Details

Definition
Evidence from running a test, which covers only the cases the test exercises.

Test surfaces
[semantic-correctness](24-Ontology.Reasoning#reasoning-test-surface-semantic-correctness), [functional-correctness](24-Ontology.Reasoning#reasoning-test-surface-functional-correctness), [state-correctness](24-Ontology.Reasoning#reasoning-test-surface-state-correctness), [interface-correctness](24-Ontology.Reasoning#reasoning-test-surface-interface-correctness), [interaction-correctness](24-Ontology.Reasoning#reasoning-test-surface-interaction-correctness), [consistency-correctness](24-Ontology.Reasoning#reasoning-test-surface-consistency-correctness), [data-correctness](24-Ontology.Reasoning#reasoning-test-surface-data-correctness), [determinism-correctness](24-Ontology.Reasoning#reasoning-test-surface-determinism-correctness), [protocol-correctness](24-Ontology.Reasoning#reasoning-test-surface-protocol-correctness)

### analysis-report

Details

Definition
Evidence from reading the code without running it.

Test surfaces
[numerical-correctness](24-Ontology.Reasoning#reasoning-test-surface-numerical-correctness), [security-correctness](24-Ontology.Reasoning#reasoning-test-surface-security-correctness), [configuration-correctness](24-Ontology.Reasoning#reasoning-test-surface-configuration-correctness)

### runtime-observation

Details

Definition
Evidence seen while the system runs, which locates a failure but cannot show that none exists.

Test surfaces
[concurrency-correctness](24-Ontology.Reasoning#reasoning-test-surface-concurrency-correctness), [resource-correctness](24-Ontology.Reasoning#reasoning-test-surface-resource-correctness), [reliability-correctness](24-Ontology.Reasoning#reasoning-test-surface-reliability-correctness), [availability-correctness](24-Ontology.Reasoning#reasoning-test-surface-availability-correctness), [observability-correctness](24-Ontology.Reasoning#reasoning-test-surface-observability-correctness)

### measurement

Details

Definition
Evidence recorded as a value, such as a latency or a count.

Test surfaces
[temporal-correctness](24-Ontology.Reasoning#reasoning-test-surface-temporal-correctness), [memory-correctness](24-Ontology.Reasoning#reasoning-test-surface-memory-correctness), [performance-correctness](24-Ontology.Reasoning#reasoning-test-surface-performance-correctness)

## Resolution mechanisms

Each resolution mechanism is listed with its definition and the tensions it resolves.

### scope-separation

Details

Definition
A resolution in which each principle holds whole inside its own scope.

Tensions
[Decentralization / Governance](26-Ontology.Schema#tension-decentralization-governance), [Autonomy / Governance](26-Ontology.Schema#tension-autonomy-governance), [Autonomy / Standardization](26-Ontology.Schema#tension-autonomy-standardization), [Single Source of Truth / Decentralization](26-Ontology.Schema#tension-decentralization-single-source-of-truth), [Normalization / Query Performance](26-Ontology.Schema#tension-normalization-query-performance), [Normalization / Denormalized Read Models](26-Ontology.Schema#tension-denormalized-read-models-normalization), [Database Normalization / Read Performance](26-Ontology.Schema#tension-database-normalization-read-performance)

### irreducible-tradeoff

Details

Definition
A resolution in which an operating point is measured, chosen and written down beside the choice.

Tensions
[Domain-Driven Design (DDD) / Simple CRUD](26-Ontology.Schema#tension-domain-driven-design-ddd-simple-crud), [Domain Model / Persistence Simplicity](26-Ontology.Schema#tension-domain-model-persistence-simplicity), [Bounded Context / Cross-Context Reuse](26-Ontology.Schema#tension-bounded-context-cross-context-reuse), [Context Mapping / Documentation Overhead](26-Ontology.Schema#tension-context-mapping-documentation-overhead), [Anti-Corruption Layer / Mapping Overhead](26-Ontology.Schema#tension-anti-corruption-layer-mapping-overhead), [Explicit Boundaries / Cross-Cutting Concerns](26-Ontology.Schema#tension-cross-cutting-concerns-explicit-boundaries), [Aggregate / Aggregate Size](26-Ontology.Schema#tension-aggregate-aggregate-size), [Value Object / Object Count](26-Ontology.Schema#tension-object-count-value-object), [Entity / Value Object](26-Ontology.Schema#tension-entity-value-object), [Domain Service / Aggregate](26-Ontology.Schema#tension-aggregate-domain-service), [Runtime Discovery / Predictability](26-Ontology.Schema#tension-predictability-runtime-discovery), [Runtime Discovery / Static Analysis](26-Ontology.Schema#tension-runtime-discovery-static-analysis), [Runtime Discovery / Startup Cost](26-Ontology.Schema#tension-runtime-discovery-startup-cost), [Service Discovery / Operational Complexity](26-Ontology.Schema#tension-operational-complexity-service-discovery), [Dynamic Binding / Static Safety](26-Ontology.Schema#tension-dynamic-binding-static-safety), [Dynamic Binding / Predictability](26-Ontology.Schema#tension-dynamic-binding-predictability), [Dynamic Binding / Debugging](26-Ontology.Schema#tension-debugging-dynamic-binding), [Dynamic Dispatch / Traceability](26-Ontology.Schema#tension-dynamic-dispatch-traceability), [Runtime Extensibility / Predictability](26-Ontology.Schema#tension-predictability-runtime-extensibility), [Runtime Extensibility / Security](26-Ontology.Schema#tension-runtime-extensibility-security), [Causality / Parallelism](26-Ontology.Schema#tension-causality-parallelism), [Causal Consistency / Latency/Availability](26-Ontology.Schema#tension-causal-consistency-latency-availability), [Happens-Before Relationship / Parallel Execution](26-Ontology.Schema#tension-happens-before-relationship-parallel-execution), [Event Ordering / Throughput](26-Ontology.Schema#tension-event-ordering-throughput), [Causal Dependency / Graph Complexity](26-Ontology.Schema#tension-causal-dependency-graph-complexity), [Dependency Graph / Dynamic Loading](26-Ontology.Schema#tension-dependency-graph-dynamic-loading), [Directed Acyclic Graph (DAG) / Bidirectional Collaboration](26-Ontology.Schema#tension-bidirectional-collaboration-directed-acyclic-graph-dag), [Vector Clocks / Metadata Size](26-Ontology.Schema#tension-metadata-size-vector-clocks), [Lamport Clocks / No Concurrent Causality Distinction](26-Ontology.Schema#tension-lamport-clocks-no-concurrent-causality-distinction), [Hybrid Logical Clocks / Clock Skew](26-Ontology.Schema#tension-clock-skew-hybrid-logical-clocks), [CRDTs / Metadata Overhead](26-Ontology.Schema#tension-crdts-metadata-overhead), [CRDTs / Last-Write-Wins Overwrite](26-Ontology.Schema#tension-crdts-last-write-wins-overwrite), [Total-Order Broadcast / Latency](26-Ontology.Schema#tension-latency-total-order-broadcast), [CAP Theorem / Latency](26-Ontology.Schema#tension-cap-theorem-latency), [PACELC Theorem / Throughput](26-Ontology.Schema#tension-pacelc-theorem-throughput), [Design by Contract / Development Speed](26-Ontology.Schema#tension-design-by-contract-development-speed), [Explicit Contracts / Rapid Prototyping](26-Ontology.Schema#tension-explicit-contracts-rapid-prototyping), [Stable Interfaces / Evolution Speed](26-Ontology.Schema#tension-evolution-speed-stable-interfaces), [Interface-Based Design / Interface Overuse](26-Ontology.Schema#tension-interface-based-design-interface-overuse), [Contract-First Design / Iteration Speed](26-Ontology.Schema#tension-contract-first-design-iteration-speed), [API Contract / Evolution](26-Ontology.Schema#tension-api-contract-evolution), [Service Contract / Distributed Evolution](26-Ontology.Schema#tension-distributed-evolution-service-contract), [Data Contract / Flexible Ingestion](26-Ontology.Schema#tension-data-contract-flexible-ingestion), [Schema Contract / Schema Flexibility](26-Ontology.Schema#tension-schema-contract-schema-flexibility), [Semantic Contracts / Cross-Domain Translation](26-Ontology.Schema#tension-cross-domain-translation-semantic-contracts), [Preconditions / Permissive APIs](26-Ontology.Schema#tension-permissive-apis-preconditions), [Postconditions / Runtime Cost](26-Ontology.Schema#tension-postconditions-runtime-cost), [Invariant / Flexibility](26-Ontology.Schema#tension-flexibility-invariant), [Backward Compatibility / Cleanup / Simplification](26-Ontology.Schema#tension-backward-compatibility-cleanup-simplification), [Forward Compatibility / Strong Validation](26-Ontology.Schema#tension-forward-compatibility-strong-validation), [Versioning / Version Sprawl](26-Ontology.Schema#tension-version-sprawl-versioning), [Protocol Compatibility / Protocol Optimization](26-Ontology.Schema#tension-protocol-compatibility-protocol-optimization), [Interoperability / Domain-Specific Optimization](26-Ontology.Schema#tension-domain-specific-optimization-interoperability), [Uniform Interface / Specialized Endpoints](26-Ontology.Schema#tension-specialized-endpoints-uniform-interface), [Consumer-Driven Contracts / Provider Autonomy](26-Ontology.Schema#tension-consumer-driven-contracts-provider-autonomy), [Control Plane / Availability](26-Ontology.Schema#tension-availability-control-plane), [Orchestration / Centralized Coordinator Coupling](26-Ontology.Schema#tension-centralized-coordinator-coupling-orchestration), [Centralized Configuration / Central Dependency Risk](26-Ontology.Schema#tension-central-dependency-risk-centralized-configuration), [Centralized Authentication / Identity Provider Availability](26-Ontology.Schema#tension-centralized-authentication-identity-provider-availability), [Centralized Logging / Cost/Personal Data Exposure](26-Ontology.Schema#tension-centralized-logging-cost-personal-data-exposure), [Decentralization / Consistency](26-Ontology.Schema#tension-consistency-decentralization), [Leader Election / Availability](26-Ontology.Schema#tension-availability-leader-election), [Consensus / Latency](26-Ontology.Schema#tension-consensus-latency), [Consensus / Availability](26-Ontology.Schema#tension-availability-consensus), [Choreography / Traceability](26-Ontology.Schema#tension-choreography-traceability), [Determinism / Runtime Adaptivity](26-Ontology.Schema#tension-determinism-runtime-adaptivity), [Predictability / Dynamic Runtime Behavior](26-Ontology.Schema#tension-dynamic-runtime-behavior-predictability), [Referential Transparency / Stateful IO](26-Ontology.Schema#tension-referential-transparency-stateful-io), [Pure Functions / Stateful Operations](26-Ontology.Schema#tension-pure-functions-stateful-operations), [Immutability / Allocation Cost](26-Ontology.Schema#tension-allocation-cost-immutability), [Reproducibility / Continuous Updates](26-Ontology.Schema#tension-continuous-updates-reproducibility), [Repeatability / Real-World Variability](26-Ontology.Schema#tension-real-world-variability-repeatability), [Correctness / Delivery Speed](26-Ontology.Schema#tension-correctness-delivery-speed), [Formal Verification / Cost/Complexity](26-Ontology.Schema#tension-cost-complexity-formal-verification), [Specification-Based Testing / Spec Maintenance](26-Ontology.Schema#tension-spec-maintenance-specification-based-testing), [Property-Based Testing / Shrinking/Debug Complexity](26-Ontology.Schema#tension-property-based-testing-shrinking-debug-complexity), [Static Analysis / False Positives](26-Ontology.Schema#tension-false-positives-static-analysis), [Testability / Encapsulation Extremes](26-Ontology.Schema#tension-encapsulation-extremes-testability), [Validation / Iteration Speed](26-Ontology.Schema#tension-iteration-speed-validation), [Verification / Cost](26-Ontology.Schema#tension-cost-verification), [Portability / Platform Optimization](26-Ontology.Schema#tension-platform-optimization-portability), [Platform Independence / Native Optimization](26-Ontology.Schema#tension-native-optimization-platform-independence), [Environment Parity / Cost](26-Ontology.Schema#tension-cost-environment-parity), [Containerization / Image Complexity](26-Ontology.Schema#tension-containerization-image-complexity), [Infrastructure as Code / Tooling Complexity](26-Ontology.Schema#tension-infrastructure-as-code-tooling-complexity), [Standards Compliance / Innovation/Flexibility](26-Ontology.Schema#tension-innovation-flexibility-standards-compliance), [Protocol Independence / Protocol-Specific Features](26-Ontology.Schema#tension-protocol-independence-protocol-specific-features), [Configuration Externalization / Config Sprawl](26-Ontology.Schema#tension-config-sprawl-configuration-externalization), [Immutable Infrastructure / Deploy Time](26-Ontology.Schema#tension-deploy-time-immutable-infrastructure), [Single Responsibility Principle (SRP) / Excessive Fragmentation](26-Ontology.Schema#tension-excessive-fragmentation-single-responsibility-principle-srp), [Separation of Concerns / Over-Layering](26-Ontology.Schema#tension-over-layering-separation-of-concerns), [Do Not Repeat Yourself (DRY) / Simplicity](26-Ontology.Schema#tension-do-not-repeat-yourself-dry-simplicity), [High Cohesion / Over-Specialization](26-Ontology.Schema#tension-high-cohesion-over-specialization), [Low Coupling / Runtime Indirection](26-Ontology.Schema#tension-low-coupling-runtime-indirection), [Encapsulation / Debuggability](26-Ontology.Schema#tension-debuggability-encapsulation), [Information Hiding / Observability](26-Ontology.Schema#tension-information-hiding-observability), [Abstraction / Simplicity](26-Ontology.Schema#tension-abstraction-simplicity), [Modularity / Cross-Cutting Concerns](26-Ontology.Schema#tension-cross-cutting-concerns-modularity), [Composability / Performance Overhead](26-Ontology.Schema#tension-composability-performance-overhead), [Composition Over Inheritance / Simplicity for Trivial Reuse](26-Ontology.Schema#tension-composition-over-inheritance-simplicity-for-trivial-reuse), [Reusability / YAGNI](26-Ontology.Schema#tension-reusability-yagni), [Reusability / Over-Generalization](26-Ontology.Schema#tension-over-generalization-reusability), [Replaceability / Deep Optimization](26-Ontology.Schema#tension-deep-optimization-replaceability), [Interchangeability / Specialized Optimization](26-Ontology.Schema#tension-interchangeability-specialized-optimization), [Independence / Coordination Cost](26-Ontology.Schema#tension-coordination-cost-independence), [Autonomy / Global Consistency](26-Ontology.Schema#tension-autonomy-global-consistency), [Interface Segregation Principle (ISP) / Interface Proliferation](26-Ontology.Schema#tension-interface-proliferation-interface-segregation-principle-isp), [Dependency Inversion Principle (DIP) / Runtime Indirection](26-Ontology.Schema#tension-dependency-inversion-principle-dip-runtime-indirection), [Open/Closed Principle (OCP) / Simplicity](26-Ontology.Schema#tension-open-closed-principle-ocp-simplicity), [Liskov Substitution Principle (LSP) / Narrow Specialized Behavior](26-Ontology.Schema#tension-liskov-substitution-principle-lsp-narrow-specialized-behavior), [Polymorphism / Traceability](26-Ontology.Schema#tension-polymorphism-traceability), [Event-Driven Architecture / Debuggability](26-Ontology.Schema#tension-debuggability-event-driven-architecture), [Event-Driven Architecture / Strong Consistency](26-Ontology.Schema#tension-event-driven-architecture-strong-consistency), [Publish/Subscribe Pattern / Delivery Ordering](26-Ontology.Schema#tension-delivery-ordering-publish-subscribe-pattern), [Message Queue / Latency](26-Ontology.Schema#tension-latency-message-queue), [Message Broker / Operational Dependency](26-Ontology.Schema#tension-message-broker-operational-dependency), [Event Bus / Event Storm / Traceability](26-Ontology.Schema#tension-event-bus-event-storm-traceability), [Event Stream / Storage Volume](26-Ontology.Schema#tension-event-stream-storage-volume), [Event Sourcing / Query Complexity](26-Ontology.Schema#tension-event-sourcing-query-complexity), [Command Query Responsibility Segregation (CQRS) / Eventual Consistency](26-Ontology.Schema#tension-command-query-responsibility-segregation-cqrs-eventual-consistency), [Domain Events / Event Granularity](26-Ontology.Schema#tension-domain-events-event-granularity), [Integration Events / Duplication with Domain Events](26-Ontology.Schema#tension-duplication-with-domain-events-integration-events), [Asynchronous Communication / Immediate Consistency](26-Ontology.Schema#tension-asynchronous-communication-immediate-consistency), [Eventual Consistency / User Expectations](26-Ontology.Schema#tension-eventual-consistency-user-expectations), [Eventual Consistency / Strong Immediate Consistency](26-Ontology.Schema#tension-eventual-consistency-strong-immediate-consistency), [Saga Pattern / Workflow Complexity](26-Ontology.Schema#tension-saga-pattern-workflow-complexity), [Outbox Pattern / Relay Complexity](26-Ontology.Schema#tension-outbox-pattern-relay-complexity), [Compensating Transaction / Business Complexity](26-Ontology.Schema#tension-business-complexity-compensating-transaction), [Append-Only Log / Storage Growth](26-Ontology.Schema#tension-append-only-log-storage-growth), [Dead-Letter Queue / Operational Overhead](26-Ontology.Schema#tension-dead-letter-queue-operational-overhead), [Idempotent Consumer / State Overhead](26-Ontology.Schema#tension-idempotent-consumer-state-overhead), [Competing Consumers / Ordering](26-Ontology.Schema#tension-competing-consumers-ordering), [Defensive Programming / Verbosity](26-Ontology.Schema#tension-defensive-programming-verbosity), [Fail Fast / Graceful Degradation](26-Ontology.Schema#tension-fail-fast-graceful-degradation), [Fail Safe / Availability](26-Ontology.Schema#tension-availability-fail-safe), [Fail Secure / Availability](26-Ontology.Schema#tension-availability-fail-secure), [Graceful Degradation / Consistency / Feature Completeness](26-Ontology.Schema#tension-consistency-feature-completeness-graceful-degradation), [Fault Tolerance / Cost](26-Ontology.Schema#tension-cost-fault-tolerance), [Resilience / Complexity](26-Ontology.Schema#tension-complexity-resilience), [Robustness Principle / Strict Validation](26-Ontology.Schema#tension-robustness-principle-strict-validation), [Error Handling / Simplicity](26-Ontology.Schema#tension-error-handling-simplicity), [Error Boundaries / Hidden Errors](26-Ontology.Schema#tension-error-boundaries-hidden-errors), [Fallback Pattern / Stale/Reduced Results](26-Ontology.Schema#tension-fallback-pattern-stale-reduced-results), [Retry Pattern / Load Amplification](26-Ontology.Schema#tension-load-amplification-retry-pattern), [Timeout Pattern / Slow Operation Tolerance](26-Ontology.Schema#tension-slow-operation-tolerance-timeout-pattern), [Circuit Breaker Pattern / Availability of Degraded Dependency](26-Ontology.Schema#tension-availability-of-degraded-dependency-circuit-breaker-pattern), [Bulkhead Pattern / Resource Utilization](26-Ontology.Schema#tension-bulkhead-pattern-resource-utilization), [Backpressure / Throughput](26-Ontology.Schema#tension-backpressure-throughput), [Assessment / Time Cost](26-Ontology.Schema#tension-assessment-time-cost), [Architecture Review / Delivery Speed](26-Ontology.Schema#tension-architecture-review-delivery-speed), [Design Review / Iteration Speed](26-Ontology.Schema#tension-design-review-iteration-speed), [Code Review / Throughput](26-Ontology.Schema#tension-code-review-throughput), [Impact Analysis / Analysis Overhead](26-Ontology.Schema#tension-analysis-overhead-impact-analysis), [Gap Analysis / Time Cost](26-Ontology.Schema#tension-gap-analysis-time-cost), [Fitness Functions / Rule Maintenance](26-Ontology.Schema#tension-fitness-functions-rule-maintenance), [Quality Attributes / Competing Attributes](26-Ontology.Schema#tension-competing-attributes-quality-attributes), [Architecture Decision Records (ADR) / Documentation Maintenance](26-Ontology.Schema#tension-architecture-decision-records-adr-documentation-maintenance), [Evolutionary Architecture / Governance Discipline](26-Ontology.Schema#tension-evolutionary-architecture-governance-discipline), [Minimum Viable Architecture / Future Scalability](26-Ontology.Schema#tension-future-scalability-minimum-viable-architecture), [Greenfield Development / Unknown Requirements](26-Ontology.Schema#tension-greenfield-development-unknown-requirements), [Greenfield Development / Legacy Constraints](26-Ontology.Schema#tension-greenfield-development-legacy-constraints), [First-Principles Design / Reuse of Established Patterns](26-Ontology.Schema#tension-first-principles-design-reuse-of-established-patterns), [Reference Architecture / Team Autonomy](26-Ontology.Schema#tension-reference-architecture-team-autonomy), [Pattern Consistency / Local Optimization](26-Ontology.Schema#tension-local-optimization-pattern-consistency), [Architectural Consistency / Local Autonomy](26-Ontology.Schema#tension-architectural-consistency-local-autonomy), [Standardization / Innovation/Autonomy](26-Ontology.Schema#tension-innovation-autonomy-standardization), [Self-Describing Architecture / Metadata Drift](26-Ontology.Schema#tension-metadata-drift-self-describing-architecture), [Self-Describing API / Payload Verbosity](26-Ontology.Schema#tension-payload-verbosity-self-describing-api), [Self-Describing Structures / Size Overhead](26-Ontology.Schema#tension-self-describing-structures-size-overhead), [Metadata-Driven Design / Debuggability](26-Ontology.Schema#tension-debuggability-metadata-driven-design), [Declarative Configuration / Dynamic Complexity](26-Ontology.Schema#tension-declarative-configuration-dynamic-complexity), [Convention over Configuration / Explicitness](26-Ontology.Schema#tension-convention-over-configuration-explicitness), [Capability Declaration / Declaration Drift](26-Ontology.Schema#tension-capability-declaration-declaration-drift), [Manifest-Based Design / Manifest Drift](26-Ontology.Schema#tension-manifest-based-design-manifest-drift), [Homoiconicity / Readability](26-Ontology.Schema#tension-homoiconicity-readability), [Code as Data / Safety/Debuggability](26-Ontology.Schema#tension-code-as-data-safety-debuggability), [Metaprogramming / Debuggability](26-Ontology.Schema#tension-debuggability-metaprogramming), [Metaprogramming / Static Analysis](26-Ontology.Schema#tension-metaprogramming-static-analysis), [Metaprogramming / Explicit Handwritten Code](26-Ontology.Schema#tension-explicit-handwritten-code-metaprogramming), [Reflection / Performance/Safety](26-Ontology.Schema#tension-performance-safety-reflection), [Reflection / Static Analysis](26-Ontology.Schema#tension-reflection-static-analysis), [Introspection / Encapsulation](26-Ontology.Schema#tension-encapsulation-introspection), [Compile-Time Evaluation / Build Complexity](26-Ontology.Schema#tension-build-complexity-compile-time-evaluation), [Compile-Time Evaluation / Runtime Dynamic Evaluation](26-Ontology.Schema#tension-compile-time-evaluation-runtime-dynamic-evaluation), [Runtime Code Generation / Security/Debugging](26-Ontology.Schema#tension-runtime-code-generation-security-debugging), [Runtime Code Generation / Static Safety](26-Ontology.Schema#tension-runtime-code-generation-static-safety), [Domain-Specific Language (DSL) / Tooling/Maintenance](26-Ontology.Schema#tension-domain-specific-language-dsl-tooling-maintenance), [Language-Oriented Programming / Toolchain Complexity](26-Ontology.Schema#tension-language-oriented-programming-toolchain-complexity), [Language-Oriented Programming / One-Size General-Purpose Code](26-Ontology.Schema#tension-language-oriented-programming-one-size-general-purpose-code), [Artificial Intelligence Architecture / Determinism](26-Ontology.Schema#tension-artificial-intelligence-architecture-determinism), [Artificial Intelligence Architecture / Explainability](26-Ontology.Schema#tension-artificial-intelligence-architecture-explainability), [Machine Learning Architecture / Experimentation Speed](26-Ontology.Schema#tension-experimentation-speed-machine-learning-architecture), [Model Governance / Experiment Velocity](26-Ontology.Schema#tension-experiment-velocity-model-governance), [Model Evaluation / Metric Completeness](26-Ontology.Schema#tension-metric-completeness-model-evaluation), [Model Inference / Latency/Cost](26-Ontology.Schema#tension-latency-cost-model-inference), [Retrieval-Augmented Generation (RAG) / Retrieval Quality/Latency](26-Ontology.Schema#tension-retrieval-augmented-generation-rag-retrieval-quality-latency), [Vector Search / Explainability/Recall](26-Ontology.Schema#tension-explainability-recall-vector-search), [Knowledge Graphs / Curation Cost](26-Ontology.Schema#tension-curation-cost-knowledge-graphs), [Explainability / Model Complexity](26-Ontology.Schema#tension-explainability-model-complexity), [Model Safety / Capability/Utility](26-Ontology.Schema#tension-capability-utility-model-safety), [Prompt Engineering / Robustness](26-Ontology.Schema#tension-prompt-engineering-robustness), [Model Drift Monitoring / Monitoring Cost](26-Ontology.Schema#tension-model-drift-monitoring-monitoring-cost), [Agentic Architecture / Determinism](26-Ontology.Schema#tension-agentic-architecture-determinism), [Observability / Cost/Noise](26-Ontology.Schema#tension-cost-noise-observability), [Logging / Noise/Personal Data Leakage](26-Ontology.Schema#tension-logging-noise-personal-data-leakage), [Monitoring / Alert Noise](26-Ontology.Schema#tension-alert-noise-monitoring), [Alerting / Alert Fatigue](26-Ontology.Schema#tension-alert-fatigue-alerting), [Auditability / Storage/Privacy](26-Ontology.Schema#tension-auditability-storage-privacy), [Audit Logging / Privacy](26-Ontology.Schema#tension-audit-logging-privacy), [Traceability / Metadata Propagation Overhead](26-Ontology.Schema#tension-metadata-propagation-overhead-traceability), [Correlation ID / Header/Metadata Management](26-Ontology.Schema#tension-correlation-id-header-metadata-management), [Causation ID / Metadata Verbosity](26-Ontology.Schema#tension-causation-id-metadata-verbosity), [Distributed Tracing / Overhead/Sampling](26-Ontology.Schema#tension-distributed-tracing-overhead-sampling), [SLO/SLI / Feature Velocity](26-Ontology.Schema#tension-feature-velocity-slo-sli), [Dashboards / Dashboard Sprawl](26-Ontology.Schema#tension-dashboard-sprawl-dashboards), [Strategy Pattern / Class Count](26-Ontology.Schema#tension-class-count-strategy-pattern), [Template Method Pattern / Inheritance Coupling](26-Ontology.Schema#tension-inheritance-coupling-template-method-pattern), [Observer Pattern / Ordering](26-Ontology.Schema#tension-observer-pattern-ordering), [Observer Pattern / Debuggability](26-Ontology.Schema#tension-debuggability-observer-pattern), [Mediator Pattern / Mediator God Object](26-Ontology.Schema#tension-mediator-god-object-mediator-pattern), [Command Pattern / Simplicity](26-Ontology.Schema#tension-command-pattern-simplicity), [State Pattern / Class Proliferation](26-Ontology.Schema#tension-class-proliferation-state-pattern), [Chain of Responsibility Pattern / Traceability](26-Ontology.Schema#tension-chain-of-responsibility-pattern-traceability), [Iterator Pattern / Simplicity](26-Ontology.Schema#tension-iterator-pattern-simplicity), [Visitor Pattern / Element Stability](26-Ontology.Schema#tension-element-stability-visitor-pattern), [Memento Pattern / Memory Footprint](26-Ontology.Schema#tension-memento-pattern-memory-footprint), [Null Object Pattern / Silent No-Op Risk](26-Ontology.Schema#tension-null-object-pattern-silent-no-op-risk), [Finite State Machine / State Explosion](26-Ontology.Schema#tension-finite-state-machine-state-explosion), [Statecharts / Tooling Complexity](26-Ontology.Schema#tension-statecharts-tooling-complexity), [Factory Pattern / Simplicity](26-Ontology.Schema#tension-factory-pattern-simplicity), [Factory Method Pattern / Inheritance Complexity](26-Ontology.Schema#tension-factory-method-pattern-inheritance-complexity), [Abstract Factory Pattern / Boilerplate](26-Ontology.Schema#tension-abstract-factory-pattern-boilerplate), [Builder Pattern / Boilerplate](26-Ontology.Schema#tension-boilerplate-builder-pattern), [Prototype Pattern / Copy Semantics](26-Ontology.Schema#tension-copy-semantics-prototype-pattern), [Singleton Pattern / Testability](26-Ontology.Schema#tension-singleton-pattern-testability), [Singleton Pattern / Dependency Injection](26-Ontology.Schema#tension-dependency-injection-singleton-pattern), [Adapter Pattern / Mapping Overhead](26-Ontology.Schema#tension-adapter-pattern-mapping-overhead), [Facade Pattern / Over-Centralization](26-Ontology.Schema#tension-facade-pattern-over-centralization), [Proxy Pattern / Transparency / Debugging](26-Ontology.Schema#tension-proxy-pattern-transparency-debugging), [Bridge Pattern / Indirection](26-Ontology.Schema#tension-bridge-pattern-indirection), [Decorator Pattern / Stack Debugging](26-Ontology.Schema#tension-decorator-pattern-stack-debugging), [Composite Pattern / Type Safety](26-Ontology.Schema#tension-composite-pattern-type-safety), [Flyweight Pattern / Complexity](26-Ontology.Schema#tension-complexity-flyweight-pattern), [Scalability / Simplicity](26-Ontology.Schema#tension-scalability-simplicity), [Scalability / Consistency](26-Ontology.Schema#tension-consistency-scalability), [Horizontal Scaling / Distributed Coordination](26-Ontology.Schema#tension-distributed-coordination-horizontal-scaling), [Vertical Scaling / Cost/Limit](26-Ontology.Schema#tension-cost-limit-vertical-scaling), [Elasticity / Warm-Up Latency](26-Ontology.Schema#tension-elasticity-warm-up-latency), [Load Balancing / Session Affinity](26-Ontology.Schema#tension-load-balancing-session-affinity), [Sharding / Cross-Shard Queries](26-Ontology.Schema#tension-cross-shard-queries-sharding), [Partitioning / Rebalancing Complexity](26-Ontology.Schema#tension-partitioning-rebalancing-complexity), [Caching / Consistency](26-Ontology.Schema#tension-caching-consistency), [Caching / Always-Fresh Reads](26-Ontology.Schema#tension-always-fresh-reads-caching), [Statelessness / State Access Latency](26-Ontology.Schema#tension-state-access-latency-statelessness), [Concurrency / Complexity](26-Ontology.Schema#tension-complexity-concurrency), [Parallelism / Coordination Overhead](26-Ontology.Schema#tension-coordination-overhead-parallelism), [Throughput / Latency](26-Ontology.Schema#tension-latency-throughput), [Latency / Throughput/Batching](26-Ontology.Schema#tension-latency-throughput-batching), [Performance Engineering / Maintainability](26-Ontology.Schema#tension-maintainability-performance-engineering), [Algorithmic Efficiency / Implementation Simplicity](26-Ontology.Schema#tension-algorithmic-efficiency-implementation-simplicity), [Time Complexity / Space Complexity](26-Ontology.Schema#tension-space-complexity-time-complexity), [Big O Notation / Constant-Factor Practicality](26-Ontology.Schema#tension-big-o-notation-constant-factor-practicality), [Optimization / Readability/Maintainability](26-Ontology.Schema#tension-optimization-readability-maintainability), [Profiling / Measurement Overhead](26-Ontology.Schema#tension-measurement-overhead-profiling), [Benchmarking / Environment Drift](26-Ontology.Schema#tension-benchmarking-environment-drift), [Bottleneck Analysis / Distributed Complexity](26-Ontology.Schema#tension-bottleneck-analysis-distributed-complexity), [Resource Utilization / Over-Provisioning](26-Ontology.Schema#tension-over-provisioning-resource-utilization), [Rate Limiting / User Experience](26-Ontology.Schema#tension-rate-limiting-user-experience), [Memory Efficiency / CPU Cost](26-Ontology.Schema#tension-cpu-cost-memory-efficiency), [CDN / Edge Caching / Cache Invalidation](26-Ontology.Schema#tension-cache-invalidation-cdn-edge-caching), [Read Replica / Read-Your-Writes Consistency](26-Ontology.Schema#tension-read-replica-read-your-writes-consistency), [Queuing Theory / Model Assumptions](26-Ontology.Schema#tension-model-assumptions-queuing-theory), [Streaming Architecture / Ordering/State](26-Ontology.Schema#tension-ordering-state-streaming-architecture), [Streaming Architecture / Batch-Only Processing](26-Ontology.Schema#tension-batch-only-processing-streaming-architecture), [Single-Pass Processing / Global Optimization](26-Ontology.Schema#tension-global-optimization-single-pass-processing), [Single-Pass Processing / Multi-Pass Full Materialization](26-Ontology.Schema#tension-multi-pass-full-materialization-single-pass-processing), [Pipeline Architecture / Error Propagation/Debugging](26-Ontology.Schema#tension-error-propagation-debugging-pipeline-architecture), [Lazy Evaluation / Debuggability/Resource Lifetime](26-Ontology.Schema#tension-debuggability-resource-lifetime-lazy-evaluation), [Lazy Evaluation / Eager Full Materialization](26-Ontology.Schema#tension-eager-full-materialization-lazy-evaluation), [Sequential Access / Lookup Performance](26-Ontology.Schema#tension-lookup-performance-sequential-access), [Sequential Access / Random Access Requirement](26-Ontology.Schema#tension-random-access-requirement-sequential-access), [Forward-Only Processing / Complex Grammar/Global State](26-Ontology.Schema#tension-complex-grammar-global-state-forward-only-processing), [Forward-Only Processing / Backtracking Algorithm](26-Ontology.Schema#tension-backtracking-algorithm-forward-only-processing), [Dataflow Architecture / State Coordination](26-Ontology.Schema#tension-dataflow-architecture-state-coordination), [Stateless Processing / Stateful Business Rules](26-Ontology.Schema#tension-stateful-business-rules-stateless-processing), [Windowing / Late-Data Handling](26-Ontology.Schema#tension-late-data-handling-windowing), [Fan-out/Fan-in / Coordination Overhead](26-Ontology.Schema#tension-coordination-overhead-fan-out-fan-in), [Fan-out/Fan-in / Serial Item Processing](26-Ontology.Schema#tension-fan-out-fan-in-serial-item-processing), [Batch-vs-Stream / Operational Duplication](26-Ontology.Schema#tension-batch-vs-stream-operational-duplication), [Plugin Architecture / Static Analysis](26-Ontology.Schema#tension-plugin-architecture-static-analysis), [Plugin Architecture / Security](26-Ontology.Schema#tension-plugin-architecture-security), [Extension Points / API Surface Growth](26-Ontology.Schema#tension-api-surface-growth-extension-points), [Inversion of Control (IoC) / Traceability](26-Ontology.Schema#tension-inversion-of-control-ioc-traceability), [Dependency Injection / Constructor Complexity](26-Ontology.Schema#tension-constructor-complexity-dependency-injection), [Service Registry / Registry Availability](26-Ontology.Schema#tension-registry-availability-service-registry), [Registry Pattern / Global State](26-Ontology.Schema#tension-global-state-registry-pattern), [Service Locator Pattern / Testability](26-Ontology.Schema#tension-service-locator-pattern-testability), [Service Locator Pattern / Dependency Inversion Principle (DIP)](26-Ontology.Schema#tension-dependency-inversion-principle-dip-service-locator-pattern), [Service Locator Pattern / Explicit Dependencies](26-Ontology.Schema#tension-explicit-dependencies-service-locator-pattern), [Feature Toggle / Flag Debt](26-Ontology.Schema#tension-feature-toggle-flag-debt), [Self-Healing Architecture / Unsafe Automation](26-Ontology.Schema#tension-self-healing-architecture-unsafe-automation), [Health Checks / False Positives](26-Ontology.Schema#tension-false-positives-health-checks), [Failover / Consistency](26-Ontology.Schema#tension-consistency-failover), [Redundancy / Cost](26-Ontology.Schema#tension-cost-redundancy), [Replication / Consistency Lag](26-Ontology.Schema#tension-consistency-lag-replication), [Auto-Scaling / Cost/Cold Start](26-Ontology.Schema#tension-auto-scaling-cost-cold-start), [Auto-Scaling / Fixed Capacity](26-Ontology.Schema#tension-auto-scaling-fixed-capacity), [Auto-Remediation / Unsafe Automation](26-Ontology.Schema#tension-auto-remediation-unsafe-automation), [Auto-Remediation / Manual Remediation](26-Ontology.Schema#tension-auto-remediation-manual-remediation), [Rollback / Data Migration Compatibility](26-Ontology.Schema#tension-data-migration-compatibility-rollback), [Blue-Green Deployment / Infrastructure Cost](26-Ontology.Schema#tension-blue-green-deployment-infrastructure-cost), [Canary Deployment / Rollout Complexity](26-Ontology.Schema#tension-canary-deployment-rollout-complexity), [Chaos Engineering / Production Risk](26-Ontology.Schema#tension-chaos-engineering-production-risk), [Graceful Shutdown / Shutdown Latency](26-Ontology.Schema#tension-graceful-shutdown-shutdown-latency), [RAID Redundancy / Write Amplification](26-Ontology.Schema#tension-raid-redundancy-write-amplification), [Schema Validation / Flexible Input](26-Ontology.Schema#tension-flexible-input-schema-validation), [Type Safety / Rapid Scripting](26-Ontology.Schema#tension-rapid-scripting-type-safety), [Canonical Model / Bounded Context Autonomy](26-Ontology.Schema#tension-bounded-context-autonomy-canonical-model), [Canonical Data Model / Bounded Context Purity](26-Ontology.Schema#tension-bounded-context-purity-canonical-data-model), [Canonical Data Model / Local Model Autonomy](26-Ontology.Schema#tension-canonical-data-model-local-model-autonomy), [Canonical Schema / Service-Specific Schemas](26-Ontology.Schema#tension-canonical-schema-service-specific-schemas), [Canonicalization / Lossless Preservation](26-Ontology.Schema#tension-canonicalization-lossless-preservation), [Single Source of Truth / Availability](26-Ontology.Schema#tension-availability-single-source-of-truth), [Semantic Consistency / Polysemy Across Contexts](26-Ontology.Schema#tension-polysemy-across-contexts-semantic-consistency), [Ubiquitous Language / Cross-Context Terminology](26-Ontology.Schema#tension-cross-context-terminology-ubiquitous-language), [Intent-Revealing Interface / Concise Naming](26-Ontology.Schema#tension-concise-naming-intent-revealing-interface), [Principle of Least Surprise / Clever Abstractions](26-Ontology.Schema#tension-clever-abstractions-principle-of-least-surprise), [Security by Design / Developer Ergonomics](26-Ontology.Schema#tension-developer-ergonomics-security-by-design), [Defense in Depth / Complexity](26-Ontology.Schema#tension-complexity-defense-in-depth), [Least Privilege / Operational Convenience](26-Ontology.Schema#tension-least-privilege-operational-convenience), [Zero Trust Architecture / Latency/Complexity](26-Ontology.Schema#tension-latency-complexity-zero-trust-architecture), [Secure by Default / Ease of Initial Use](26-Ontology.Schema#tension-ease-of-initial-use-secure-by-default), [Attack Surface Reduction / Feature Exposure](26-Ontology.Schema#tension-attack-surface-reduction-feature-exposure), [Threat Modeling / Delivery Speed](26-Ontology.Schema#tension-delivery-speed-threat-modeling), [Authentication / User Experience](26-Ontology.Schema#tension-authentication-user-experience), [Authorization / Policy Complexity](26-Ontology.Schema#tension-authorization-policy-complexity), [Access Control / Usability](26-Ontology.Schema#tension-access-control-usability), [Role-Based Access Control (RBAC) / Role Explosion](26-Ontology.Schema#tension-role-based-access-control-rbac-role-explosion), [Attribute-Based Access Control (ABAC) / Policy Complexity](26-Ontology.Schema#tension-attribute-based-access-control-abac-policy-complexity), [Input Validation / Input Flexibility](26-Ontology.Schema#tension-input-flexibility-input-validation), [Output Encoding / Formatting Flexibility](26-Ontology.Schema#tension-formatting-flexibility-output-encoding), [Encryption at Rest / Key Operations](26-Ontology.Schema#tension-encryption-at-rest-key-operations), [Encryption in Transit / Certificate Management](26-Ontology.Schema#tension-certificate-management-encryption-in-transit), [Secrets Management / Operational Complexity](26-Ontology.Schema#tension-operational-complexity-secrets-management), [Privacy by Design / Analytics/Personalization](26-Ontology.Schema#tension-analytics-personalization-privacy-by-design), [Compliance / Delivery Speed](26-Ontology.Schema#tension-compliance-delivery-speed), [Governance / Team Velocity](26-Ontology.Schema#tension-governance-team-velocity), [Policy Enforcement / False Positives](26-Ontology.Schema#tension-false-positives-policy-enforcement), [Policy as Code / Policy Maintenance](26-Ontology.Schema#tension-policy-as-code-policy-maintenance), [Risk Management / Speed](26-Ontology.Schema#tension-risk-management-speed), [Continuous Compliance / Pipeline Complexity](26-Ontology.Schema#tension-continuous-compliance-pipeline-complexity), [CSRF Protection / Client Complexity](26-Ontology.Schema#tension-client-complexity-csrf-protection), [Parameterized Queries / Dynamic Query Flexibility](26-Ontology.Schema#tension-dynamic-query-flexibility-parameterized-queries), [Session Management / User Convenience](26-Ontology.Schema#tension-session-management-user-convenience), [Ports and Adapters Architecture / Boilerplate](26-Ontology.Schema#tension-boilerplate-ports-and-adapters-architecture), [Ports and Adapters Architecture / Initial Complexity](26-Ontology.Schema#tension-initial-complexity-ports-and-adapters-architecture), [Clean Architecture / Boilerplate](26-Ontology.Schema#tension-boilerplate-clean-architecture), [Layered Architecture / Anemic Layers](26-Ontology.Schema#tension-anemic-layers-layered-architecture), [Component-Based Architecture / Integration Overhead](26-Ontology.Schema#tension-component-based-architecture-integration-overhead), [Package by Feature / Shared Technical Concerns](26-Ontology.Schema#tension-package-by-feature-shared-technical-concerns), [Microservices / Operational Complexity](26-Ontology.Schema#tension-microservices-operational-complexity), [Microservices / Consistency](26-Ontology.Schema#tension-consistency-microservices), [Monolith Architecture / Team Autonomy](26-Ontology.Schema#tension-monolith-architecture-team-autonomy), [Monolith Architecture / Independent Scaling](26-Ontology.Schema#tension-independent-scaling-monolith-architecture), [Pipes and Filters / End-to-End Traceability](26-Ontology.Schema#tension-end-to-end-traceability-pipes-and-filters), [Service-Oriented Architecture / Operational Overhead](26-Ontology.Schema#tension-operational-overhead-service-oriented-architecture), [Space-Based Architecture / Consistency](26-Ontology.Schema#tension-consistency-space-based-architecture), [Closed Vocabulary / Naming Expressiveness](26-Ontology.Schema#tension-closed-vocabulary-naming-expressiveness), [Bounded Nesting Depth / Tree Compactness](26-Ontology.Schema#tension-bounded-nesting-depth-tree-compactness), [Idempotency / State Tracking](26-Ontology.Schema#tension-idempotency-state-tracking), [Atomicity / Distributed Scalability](26-Ontology.Schema#tension-atomicity-distributed-scalability), [ACID / Distributed Availability](26-Ontology.Schema#tension-acid-distributed-availability), [ACID / BASE/Eventual Consistency](26-Ontology.Schema#tension-acid-base-eventual-consistency), [Transaction Boundary / Large Transaction Scope](26-Ontology.Schema#tension-large-transaction-scope-transaction-boundary), [Unit of Work Pattern / Repository Complexity](26-Ontology.Schema#tension-repository-complexity-unit-of-work-pattern), [Consistency / Availability](26-Ontology.Schema#tension-availability-consistency), [Consistency / Latency](26-Ontology.Schema#tension-consistency-latency), [Isolation / Throughput](26-Ontology.Schema#tension-isolation-throughput), [Concurrency Control / Performance](26-Ontology.Schema#tension-concurrency-control-performance), [Optimistic Locking / Retry Complexity](26-Ontology.Schema#tension-optimistic-locking-retry-complexity), [Pessimistic Locking / Deadlock Freedom](26-Ontology.Schema#tension-deadlock-freedom-pessimistic-locking), [Pessimistic Locking / Latency](26-Ontology.Schema#tension-latency-pessimistic-locking), [Pessimistic Locking / Lock-Free Throughput](26-Ontology.Schema#tension-lock-free-throughput-pessimistic-locking), [State Isolation / Data Sharing](26-Ontology.Schema#tension-data-sharing-state-isolation), [Controlled Side Effects / Performance Optimization](26-Ontology.Schema#tension-controlled-side-effects-performance-optimization), [Petri Nets / Modeling Overhead](26-Ontology.Schema#tension-modeling-overhead-petri-nets)

### mitigation

Details

Definition
A resolution in which a rule names the discriminator between two things that share a scope.

Tensions
[Do Not Repeat Yourself (DRY) / Locality of Behavior](26-Ontology.Schema#tension-do-not-repeat-yourself-dry-locality-of-behavior)

## Layer edge kinds

Each layer edge kind is listed with its definition and the topology edges that carry it.

### feeds

Details

Definition
An edge along which one layer's output becomes the next layer's input.

Edges
[Computation Core → Execution Core](26-Ontology.Schema#layer-computation-core), [Resource Core → Execution Core](26-Ontology.Schema#layer-resource-core), [Execution Core → Structural Core](26-Ontology.Schema#layer-execution-core), [Structural Core → Human Factors](26-Ontology.Schema#layer-structural-core), [Structural Core → Evolution Principles](26-Ontology.Schema#layer-structural-core), [Evolution Principles → Human Factors](26-Ontology.Schema#layer-evolution-principles)

### feedback

Details

Definition
An edge that returns a layer's results to the layer that feeds it.

Edges
[Structural Core → Execution Core](26-Ontology.Schema#layer-structural-core)

### cross-cuts

Details

Definition
An edge from a cross-cutting domain to the structural core it applies across.

Edges
[Correctness Core → Structural Core](26-Ontology.Schema#layer-correctness-core), [Security Core → Structural Core](26-Ontology.Schema#layer-security-core), [Performance Core → Structural Core](26-Ontology.Schema#layer-performance-core), [Contracts Core → Structural Core](26-Ontology.Schema#layer-contracts-core), [Causality Core → Structural Core](26-Ontology.Schema#layer-causality-core), [Declarative Core → Structural Core](26-Ontology.Schema#layer-declarative-core), [Extensibility Core → Structural Core](26-Ontology.Schema#layer-extensibility-core), [Observability → Structural Core](26-Ontology.Schema#layer-observability), [Enforcement Core → Structural Core](26-Ontology.Schema#layer-enforcement-core), [Atomic Boundary → Structural Core](26-Ontology.Schema#layer-atomic-boundary), [Domain Modeling → Structural Core](26-Ontology.Schema#layer-domain-modeling), [Design Patterns Core → Structural Core](26-Ontology.Schema#layer-design-patterns-core)

### observe

Details

Definition
An edge along which one layer reads another layer's state without changing it.

Edges
[Resource Core → Computation Core](26-Ontology.Schema#layer-resource-core)

## Example shapes

Each example shape is listed with its definition and the lexicon categories whose terms carry it.

### placed-file

Details

Definition
A category whose every term carries one file its tag places, written as the folder, a slash and the filename.

Lexicon categories
[Application Concerns](22-Ontology.Lexicon#lexicon-category-application-concerns), [Domain Concerns](22-Ontology.Lexicon#lexicon-category-domain-concerns), [Infrastructure Concerns](22-Ontology.Lexicon#lexicon-category-infrastructure-concerns), [Operations Concerns](22-Ontology.Lexicon#lexicon-category-operations-concerns), [Processing Concerns](22-Ontology.Lexicon#lexicon-category-processing-concerns), [Product Concerns](22-Ontology.Lexicon#lexicon-category-product-concerns), [Runtime Concerns](22-Ontology.Lexicon#lexicon-category-runtime-concerns)

### renamed-file

Details

Definition
A category whose every term carries a rename from the refused word to a covering tag, with the same subject before and after.

Lexicon categories
[Refused Tags](22-Ontology.Lexicon#lexicon-category-refused-tags)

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
[anti-pattern](26-Ontology.Schema#kind-anti-pattern)

### enables

Details

Kinds in range
[metric](26-Ontology.Schema#kind-metric), [quality-attribute](26-Ontology.Schema#kind-quality-attribute), [principle](26-Ontology.Schema#kind-principle), [constraint](26-Ontology.Schema#kind-constraint), [capability](26-Ontology.Schema#kind-capability), [activity](26-Ontology.Schema#kind-activity), [pattern](26-Ontology.Schema#kind-pattern), [mechanism](26-Ontology.Schema#kind-mechanism), [technique](26-Ontology.Schema#kind-technique), [approach](26-Ontology.Schema#kind-approach), [model](26-Ontology.Schema#kind-model), [artifact](26-Ontology.Schema#kind-artifact), [style](26-Ontology.Schema#kind-style)

### reinforces

Details

Kinds in range
[metric](26-Ontology.Schema#kind-metric), [quality-attribute](26-Ontology.Schema#kind-quality-attribute), [principle](26-Ontology.Schema#kind-principle), [constraint](26-Ontology.Schema#kind-constraint), [capability](26-Ontology.Schema#kind-capability), [activity](26-Ontology.Schema#kind-activity), [pattern](26-Ontology.Schema#kind-pattern), [mechanism](26-Ontology.Schema#kind-mechanism), [technique](26-Ontology.Schema#kind-technique), [approach](26-Ontology.Schema#kind-approach), [model](26-Ontology.Schema#kind-model), [artifact](26-Ontology.Schema#kind-artifact), [style](26-Ontology.Schema#kind-style)

### requires

Details

Kinds in range
[metric](26-Ontology.Schema#kind-metric), [quality-attribute](26-Ontology.Schema#kind-quality-attribute), [principle](26-Ontology.Schema#kind-principle), [constraint](26-Ontology.Schema#kind-constraint), [capability](26-Ontology.Schema#kind-capability), [activity](26-Ontology.Schema#kind-activity), [pattern](26-Ontology.Schema#kind-pattern), [mechanism](26-Ontology.Schema#kind-mechanism), [technique](26-Ontology.Schema#kind-technique), [approach](26-Ontology.Schema#kind-approach), [model](26-Ontology.Schema#kind-model), [artifact](26-Ontology.Schema#kind-artifact), [style](26-Ontology.Schema#kind-style)

### tensions_with

Details

Kinds in range
[metric](26-Ontology.Schema#kind-metric), [quality-attribute](26-Ontology.Schema#kind-quality-attribute), [principle](26-Ontology.Schema#kind-principle), [constraint](26-Ontology.Schema#kind-constraint), [capability](26-Ontology.Schema#kind-capability), [activity](26-Ontology.Schema#kind-activity), [pattern](26-Ontology.Schema#kind-pattern), [mechanism](26-Ontology.Schema#kind-mechanism), [technique](26-Ontology.Schema#kind-technique), [approach](26-Ontology.Schema#kind-approach), [model](26-Ontology.Schema#kind-model), [artifact](26-Ontology.Schema#kind-artifact), [style](26-Ontology.Schema#kind-style)

## The forces

The algorithms and principles are joined by these canonical forces. Each force names the contracts that answer to it and the principles whose scope it is.

### architecture evolution

Details

Contracts
[Admissibility Constraint Gate](23-Ontology.Algorithms#algorithms-admissibility-constraint-stage), [Analysis Workspace](23-Ontology.Algorithms#algorithms-analysis-workspace), [Anti-Pattern Elimination Verification](23-Ontology.Algorithms#algorithms-anti-pattern-elimination-verification), [Anti-Pattern Relationship Record](23-Ontology.Algorithms#algorithms-anti-pattern-relationship-record), [Anti-Reintroduction Gate](23-Ontology.Algorithms#algorithms-anti-reintroduction-gate), [Architectural Contract Algebra](23-Ontology.Algorithms#algorithms-architectural-contract-algebra), [Architectural Force Classification](23-Ontology.Algorithms#algorithms-architectural-force-classification), [Architectural Recommendation](23-Ontology.Algorithms#algorithms-architectural-recommendation), [Architectural Relationship Algebra](23-Ontology.Algorithms#algorithms-architectural-relationship-algebra), [Architecture Assessment](23-Ontology.Algorithms#algorithms-architecture-assessment), [Architecture Decision Support](23-Ontology.Algorithms#algorithms-architecture-decision-support), [Architecture Evolution Governance](23-Ontology.Algorithms#algorithms-architecture-evolution-governance), [Architecture Fitness Function Generation](23-Ontology.Algorithms#algorithms-architecture-fitness-function-generation), [Architecture Knowledge Graph](23-Ontology.Algorithms#algorithms-architecture-knowledge-graph), [Backup-Verified Migration](23-Ontology.Algorithms#algorithms-backup-verified-migration), [<Centralization Concern>](23-Ontology.Algorithms#algorithms-centralization-concern), [Centralization Kernel](23-Ontology.Algorithms#algorithms-centralization-kernel), [Centralized Reference Resolver](23-Ontology.Algorithms#algorithms-centralized-reference-resolver), [Checklist Creation Kernel](23-Ontology.Algorithms#algorithms-checklist-creation-kernel), [<Checklist Governance Concern>](23-Ontology.Algorithms#algorithms-checklist-governance-concern), [Checklist Integration](23-Ontology.Algorithms#algorithms-checklist-integration), [Checklist Output Rendering](23-Ontology.Algorithms#algorithms-checklist-output-rendering), [Codebase Pattern Enforcement](23-Ontology.Algorithms#algorithms-codebase-pattern-enforcement), [Compilation Stage](23-Ontology.Algorithms#algorithms-compilation-stage), [Concept Cluster Extraction](23-Ontology.Algorithms#algorithms-concept-cluster-extraction), [Container Reshape](23-Ontology.Algorithms#algorithms-container-reshape), [Contract Compatibility](23-Ontology.Algorithms#algorithms-contract-compatibility), [Coverage Ledger](23-Ontology.Algorithms#algorithms-coverage-ledger), [Cross-Cutting Surface Coverage](23-Ontology.Algorithms#algorithms-cross-cutting-surface-coverage), [Cross-Stage Invariants](23-Ontology.Algorithms#algorithms-cross-stage-invariants), [CSS Type-Cascade Kernel](23-Ontology.Algorithms#algorithms-css-type-cascade-concern), [Dependency Closure](23-Ontology.Algorithms#algorithms-dependency-closure), [Detection Registry](23-Ontology.Algorithms#algorithms-detection-registry), [Distillation Metrics](23-Ontology.Algorithms#algorithms-distillation-metrics), [DSL Compliance Loading](23-Ontology.Algorithms#algorithms-dsl-compliance-loading), [Enforcement Gate](23-Ontology.Algorithms#algorithms-enforcement-gate), [Entry Point Migration](23-Ontology.Algorithms#algorithms-entry-point-migration), [Export Triage Ladder](23-Ontology.Algorithms#algorithms-export-triage-ladder), [Four-Dimensional Phase Graph](23-Ontology.Algorithms#algorithms-four-dimensional-phase-graph), [Fractal Scale Duplication](23-Ontology.Algorithms#algorithms-fractal-scale-duplication), [Hierarchical Numbering](23-Ontology.Algorithms#algorithms-hierarchical-numbering), [Knowledge Capture](23-Ontology.Algorithms#algorithms-knowledge-capture), [Layer Fitness Enforcement](23-Ontology.Algorithms#algorithms-layer-fitness-enforcement), [Legacy Elimination](23-Ontology.Algorithms#algorithms-legacy-elimination), [Master Architecture Governance Kernel](23-Ontology.Algorithms#algorithms-master-architecture-governance-kernel), [Migration Action Mapping](23-Ontology.Algorithms#algorithms-migration-action-mapping), [Migration Ordering](23-Ontology.Algorithms#algorithms-migration-ordering), [Naming Convention Remediation](23-Ontology.Algorithms#algorithms-naming-convention-remediation), [Pattern Distillation Completion Truthfulness](23-Ontology.Algorithms#algorithms-pattern-distillation-completion-truthfulness), [Phase Decomposition](23-Ontology.Algorithms#algorithms-phase-decomposition), [Planning Stage](23-Ontology.Algorithms#algorithms-planning-stage), [Principle Activation](23-Ontology.Algorithms#algorithms-principle-activation), [Reinforcement Propagation](23-Ontology.Algorithms#algorithms-reinforcement-propagation), [Rendering Stage](23-Ontology.Algorithms#algorithms-rendering-stage), [Reshape Risk Priority](23-Ontology.Algorithms#algorithms-reshape-risk-priority), [Ripple Chain Analysis](23-Ontology.Algorithms#algorithms-ripple-chain-analysis), [Rollback-Centered Execution](23-Ontology.Algorithms#algorithms-rollback-centered-execution), [Semantic Debt Policy](23-Ontology.Algorithms#algorithms-semantic-debt-policy), [Severity Assignment](23-Ontology.Algorithms#algorithms-severity-assignment), [Taxonomy Jurisdiction](23-Ontology.Algorithms#algorithms-taxonomy-jurisdiction), [Taxonomy Kernel](23-Ontology.Algorithms#algorithms-taxonomy-kernel), [Taxonomy Ledger](23-Ontology.Algorithms#algorithms-taxonomy-ledger), [Teleological Intent Gate](23-Ontology.Algorithms#algorithms-teleological-intent-gate), [Template Assembly](23-Ontology.Algorithms#algorithms-template-assembly), [Test Coverage Kernel](23-Ontology.Algorithms#algorithms-test-coverage-kernel), [Type-Migration Centralization](23-Ontology.Algorithms#algorithms-type-migration-centralization), [Universal Architectural Concern Template](23-Ontology.Algorithms#algorithms-universal-architectural-concern-template), [Validation Suite Battery](23-Ontology.Algorithms#algorithms-validation-suite-battery), [Verification Fitness](23-Ontology.Algorithms#algorithms-verification-fitness), [Version Provenance](23-Ontology.Algorithms#algorithms-version-provenance), [Workflow Creation Kernel](23-Ontology.Algorithms#algorithms-workflow-creation-kernel), [<Workflow Orchestration Concern>](23-Ontology.Algorithms#algorithms-workflow-orchestration-concern), [Workflow Validation Gate](23-Ontology.Algorithms#algorithms-workflow-validation-gate)

Principles
[Unowned Risk](21-Ontology.Principles#architecture-unowned-risk), [Unversioned Breaking Change](21-Ontology.Principles#architecture-unversioned-breaking-change), [Stringly Typed Programming](21-Ontology.Principles#architecture-stringly-typed-programming), [Boolean Trap](21-Ontology.Principles#architecture-boolean-trap), [Golden Hammer](21-Ontology.Principles#architecture-golden-hammer), [Lava Flow](21-Ontology.Principles#architecture-lava-flow), [Zombie Code](21-Ontology.Principles#architecture-zombie-code), [Cyclic Deployment Dependency](21-Ontology.Principles#architecture-cyclic-deployment-dependency), [N Plus One Query](21-Ontology.Principles#architecture-n-plus-one-query), [Personal Data Oversharing](21-Ontology.Principles#architecture-personal-data-oversharing), [Irreversible Migration](21-Ontology.Principles#architecture-irreversible-migration)

### causality ordering

Details

Contracts
[Architectural Contract Kernel](23-Ontology.Algorithms#algorithms-architectural-contract-kernel), [Automation Priority Ordering](23-Ontology.Algorithms#algorithms-automation-priority-ordering), [Boundary Reconciliation](23-Ontology.Algorithms#algorithms-boundary-reconciliation), [Causal Wiring Duplication](23-Ontology.Algorithms#algorithms-causal-wiring-duplication), [Causality Ordering](23-Ontology.Algorithms#algorithms-causality-ordering), [Dependency Linearization](23-Ontology.Algorithms#algorithms-dependency-linearization), [Event and Messaging Consistency](23-Ontology.Algorithms#algorithms-event-and-messaging-consistency), [Event Messaging](23-Ontology.Algorithms#algorithms-event-messaging), [Living Plan State](23-Ontology.Algorithms#algorithms-living-plan-state), [Migration Ordering](23-Ontology.Algorithms#algorithms-migration-ordering), [Observability and Auditability](23-Ontology.Algorithms#algorithms-observability-and-auditability), [PAG Structure Declaration](23-Ontology.Algorithms#algorithms-pag-coordination-construct), [Sequential Chain Duplication](23-Ontology.Algorithms#algorithms-sequential-chain-duplication), [Stage Ordering](23-Ontology.Algorithms#algorithms-stage-ordering), [Streaming Dataflow](23-Ontology.Algorithms#algorithms-streaming-dataflow), [Versioned Turn Provenance](23-Ontology.Algorithms#algorithms-versioned-turn-provenance)

Principles
[Implicit Contract](21-Ontology.Principles#architecture-implicit-contract), [Temporal Coupling](21-Ontology.Principles#architecture-temporal-coupling)

### contract compatibility

Details

Contracts
[Abstraction Boundary Principle](23-Ontology.Algorithms#algorithms-abstraction-boundary-principle), [Adapter Rendering](23-Ontology.Algorithms#algorithms-adapter-rendering), [Agent Creator Kernel](23-Ontology.Algorithms#algorithms-agent-creator-kernel), [<Agent Generation Concern>](23-Ontology.Algorithms#algorithms-agent-generation-concern), [Anti-Pattern Classification](23-Ontology.Algorithms#algorithms-anti-pattern-classification), [Anti-Pattern Inversion](23-Ontology.Algorithms#algorithms-anti-pattern-inversion), [Anti-Reintroduction Gate](23-Ontology.Algorithms#algorithms-anti-reintroduction-gate), [Architectural Contract Algebra](23-Ontology.Algorithms#algorithms-architectural-contract-algebra), [Architectural Contract Kernel](23-Ontology.Algorithms#algorithms-architectural-contract-kernel), [Architectural Relationship Algebra](23-Ontology.Algorithms#algorithms-architectural-relationship-algebra), [Architectural Relationship Record](23-Ontology.Algorithms#algorithms-architectural-relationship-record), [Architectural Style Boundary](23-Ontology.Algorithms#algorithms-architectural-style-boundary), [<Architecture Anti-Pattern>](23-Ontology.Algorithms#algorithms-architecture-anti-pattern), [Architecture Selection Meta-Algorithm](23-Ontology.Algorithms#algorithms-architecture-selection-meta-algorithm), [Architecture Smell Record](23-Ontology.Algorithms#algorithms-architecture-smell-record), [Architecture Validation Before Persistence](23-Ontology.Algorithms#algorithms-architecture-validation-before-persistence), [<Automation Concern>](23-Ontology.Algorithms#algorithms-automation-concern), [Automation Kernel](23-Ontology.Algorithms#algorithms-automation-kernel), [Automation Operation Mode](23-Ontology.Algorithms#algorithms-automation-operation-mode), [Base-Class Candidate Selection](23-Ontology.Algorithms#algorithms-base-class-candidate-selection), [Behavioral Dispatch](23-Ontology.Algorithms#algorithms-behavioral-dispatch), [Behavioral Self-Test](23-Ontology.Algorithms#algorithms-behavioral-self-test), [Composed Turn Contract](23-Ontology.Algorithms#algorithms-composed-turn-contract), [Concrete-vs-Abstract Responsibility Split](23-Ontology.Algorithms#algorithms-concrete-vs-abstract-responsibility-split), [Console Usage Remediation](23-Ontology.Algorithms#algorithms-console-usage-remediation), [Construction Boundary](23-Ontology.Algorithms#algorithms-construction-boundary), [Consumer Config SSOT](23-Ontology.Algorithms#algorithms-consumer-config-ssot), [<Context Verification Concern>](23-Ontology.Algorithms#algorithms-context-verification-concern), [Contract-Based Verification Kernel](23-Ontology.Algorithms#algorithms-contract-based-verification-kernel), [Contract Compatibility](23-Ontology.Algorithms#algorithms-contract-compatibility), [Correctness Verification](23-Ontology.Algorithms#algorithms-correctness-verification), [Coupling Control](23-Ontology.Algorithms#algorithms-coupling-control), [CSS Type-Cascade Kernel](23-Ontology.Algorithms#algorithms-css-type-cascade-concern), [Custom Type Registration](23-Ontology.Algorithms#algorithms-custom-type-registration), [Declarative Metaprogramming](23-Ontology.Algorithms#algorithms-declarative-metaprogramming), [Dialect Resolution](23-Ontology.Algorithms#algorithms-dialect-resolution), [Document Truth Alignment](23-Ontology.Algorithms#algorithms-document-truth-alignment), [Domain Knowledge Base](23-Ontology.Algorithms#algorithms-domain-knowledge-base), [DSL Compliance Loading](23-Ontology.Algorithms#algorithms-dsl-compliance-loading), [Dynamic Extension Architecture](23-Ontology.Algorithms#algorithms-dynamic-extension-architecture), [Enforcement Gate](23-Ontology.Algorithms#algorithms-enforcement-gate), [Error Boundary](23-Ontology.Algorithms#algorithms-error-boundary), [Event and Messaging Consistency](23-Ontology.Algorithms#algorithms-event-and-messaging-consistency), [Extension Interface Discovery](23-Ontology.Algorithms#algorithms-extension-interface-discovery), [Extension Point](23-Ontology.Algorithms#algorithms-extension-point), [File-Scoped Fix](23-Ontology.Algorithms#algorithms-file-scoped-fix), [Four-Dimensional Agent Graph](23-Ontology.Algorithms#algorithms-four-dimensional-agent-graph), [Four-Dimensional Phase Graph](23-Ontology.Algorithms#algorithms-four-dimensional-phase-graph), [Interface Contract](23-Ontology.Algorithms#algorithms-interface-contract), [Layer Fitness Enforcement](23-Ontology.Algorithms#algorithms-layer-fitness-enforcement), [Manifest-Driven Documentation](23-Ontology.Algorithms#algorithms-manifest-driven-documentation), [Metaprogramming Safety](23-Ontology.Algorithms#algorithms-metaprogramming-safety), [Mode Contract Validation](23-Ontology.Algorithms#algorithms-mode-contract-validation), [<Mode-Driven Response Schema>](23-Ontology.Algorithms#algorithms-mode-driven-response-schema), [Model Lifecycle Governance](23-Ontology.Algorithms#algorithms-model-lifecycle-governance), [Name Projection](23-Ontology.Algorithms#algorithms-name-projection), [Operation Mode Gating](23-Ontology.Algorithms#algorithms-operation-mode-gating), [PAG Authoring Kernel](23-Ontology.Algorithms#algorithms-pag-authoring-kernel), [PAG Document Declaration](23-Ontology.Algorithms#algorithms-pag-document-declaration), [PAG Node Decomposition](23-Ontology.Algorithms#algorithms-pag-node-decomposition), [PAG Semantic Operation](23-Ontology.Algorithms#algorithms-pag-tool-invocation), [<Pattern Distillation Concern>](23-Ontology.Algorithms#algorithms-pattern-distillation-concern), [Pattern Selection](23-Ontology.Algorithms#algorithms-pattern-selection), [Phase-Separated Execution](23-Ontology.Algorithms#algorithms-phase-separated-execution), [Placement Isolation](23-Ontology.Algorithms#algorithms-placement-isolation), [Portable Contract Composition](23-Ontology.Algorithms#algorithms-portable-contract-composition), [Principle Activation](23-Ontology.Algorithms#algorithms-principle-activation), [Refactor Selection](23-Ontology.Algorithms#algorithms-refactor-selection), [Responsibility Boundary](23-Ontology.Algorithms#algorithms-responsibility-boundary), [Risk Complexity Reversibility](23-Ontology.Algorithms#algorithms-risk-complexity-reversibility), [Runtime-Agnostic Adapter Boundary](23-Ontology.Algorithms#algorithms-runtime-agnostic-adapter-boundary), [Runtime Discovery](23-Ontology.Algorithms#algorithms-runtime-discovery), [Runtime Extensibility](23-Ontology.Algorithms#algorithms-runtime-extensibility), [Safe Arithmetic Contract](23-Ontology.Algorithms#algorithms-safe-arithmetic-contract), [Scope Extraction](23-Ontology.Algorithms#algorithms-scope-extraction), [Security Policy](23-Ontology.Algorithms#algorithms-security-policy), [Self-Description and Discovery](23-Ontology.Algorithms#algorithms-self-description-and-discovery), [Self-Description Manifest](23-Ontology.Algorithms#algorithms-self-description-manifest), [Semantic Operation Boundary](23-Ontology.Algorithms#algorithms-semantic-operation-boundary), [State and Transaction Safety](23-Ontology.Algorithms#algorithms-state-and-transaction-safety), [Streaming Dataflow](23-Ontology.Algorithms#algorithms-streaming-dataflow), [Structural Mediation](23-Ontology.Algorithms#algorithms-structural-mediation), [Substitutability](23-Ontology.Algorithms#algorithms-substitutability), [Technique and Invariant Selection](23-Ontology.Algorithms#algorithms-technique-invariant-selection), [Template Assembly](23-Ontology.Algorithms#algorithms-template-assembly), [Template Method Lifecycle](23-Ontology.Algorithms#algorithms-template-method-lifecycle), [Type-Keyed Appearance](23-Ontology.Algorithms#algorithms-type-keyed-appearance), [Universal Architectural Concern Template](23-Ontology.Algorithms#algorithms-universal-architectural-concern-template), [Workflow Creation Kernel](23-Ontology.Algorithms#algorithms-workflow-creation-kernel), [<Workflow Orchestration Concern>](23-Ontology.Algorithms#algorithms-workflow-orchestration-concern), [Workflow Validation Gate](23-Ontology.Algorithms#algorithms-workflow-validation-gate)

Principles
[Schema Drift](21-Ontology.Principles#architecture-schema-drift), [Implicit Contract](21-Ontology.Principles#architecture-implicit-contract), [Unobservable Failure](21-Ontology.Principles#architecture-unobservable-failure), [Unversioned Breaking Change](21-Ontology.Principles#architecture-unversioned-breaking-change), [Distributed Monolith](21-Ontology.Principles#architecture-distributed-monolith), [Feature Envy](21-Ontology.Principles#architecture-feature-envy), [Inappropriate Intimacy](21-Ontology.Principles#architecture-inappropriate-intimacy), [Data Clumps](21-Ontology.Principles#architecture-data-clumps), [Long Parameter List](21-Ontology.Principles#architecture-long-parameter-list), [Over-Abstraction](21-Ontology.Principles#architecture-over-abstraction), [Pattern Cargo Cult](21-Ontology.Principles#architecture-pattern-cargo-cult), [Temporal Coupling](21-Ontology.Principles#architecture-temporal-coupling), [Anemic Domain Model](21-Ontology.Principles#architecture-anemic-domain-model), [Chatty Interface](21-Ontology.Principles#architecture-chatty-interface), [Silent Data Corruption](21-Ontology.Principles#architecture-silent-data-corruption), [Read-Your-Writes Violation](21-Ontology.Principles#architecture-read-your-writes-violation), [Irreversible Migration](21-Ontology.Principles#architecture-irreversible-migration), [Test Pyramid Inversion](21-Ontology.Principles#architecture-test-pyramid-inversion), [Mock Mirage](21-Ontology.Principles#architecture-mock-mirage), [Prompt Sprawl](21-Ontology.Principles#architecture-prompt-sprawl)

### control coordination

Details

Contracts
[Admissibility Constraint Gate](23-Ontology.Algorithms#algorithms-admissibility-constraint-stage), [Agent Activation Invocation](23-Ontology.Algorithms#algorithms-agent-activation-invocation), [Agent Sequence Definition](23-Ontology.Algorithms#algorithms-agent-sequence-definition), [Automation Completion Status](23-Ontology.Algorithms#algorithms-automation-completion-status), [<Automation Concern>](23-Ontology.Algorithms#algorithms-automation-concern), [Automation Opportunity Detection](23-Ontology.Algorithms#algorithms-automation-opportunity-detection), [Behavioral Dispatch](23-Ontology.Algorithms#algorithms-behavioral-dispatch), [Behavioral Signature Extraction](23-Ontology.Algorithms#algorithms-behavioral-signature-extraction), [Bounded Repair Loop](23-Ontology.Algorithms#algorithms-bounded-repair-loop), [Checklist Creation Kernel](23-Ontology.Algorithms#algorithms-checklist-creation-kernel), [Checklist Integration](23-Ontology.Algorithms#algorithms-checklist-integration), [Compilation Stage](23-Ontology.Algorithms#algorithms-compilation-stage), [Concrete-vs-Abstract Responsibility Split](23-Ontology.Algorithms#algorithms-concrete-vs-abstract-responsibility-split), [Context Forking Configuration](23-Ontology.Algorithms#algorithms-context-forking-configuration), [Control Plane](23-Ontology.Algorithms#algorithms-control-plane), [Control Plane Coordination](23-Ontology.Algorithms#algorithms-control-plane-coordination), [Convergence Walk](23-Ontology.Algorithms#algorithms-convergence-walk), [Cross-Stage Invariants](23-Ontology.Algorithms#algorithms-cross-stage-invariants), [Dependency Linearization](23-Ontology.Algorithms#algorithms-dependency-linearization), [Explicit Termination](23-Ontology.Algorithms#algorithms-explicit-termination), [Four-Dimensional Agent Graph](23-Ontology.Algorithms#algorithms-four-dimensional-agent-graph), [Four-Dimensional Phase Graph](23-Ontology.Algorithms#algorithms-four-dimensional-phase-graph), [Handoff Signal](23-Ontology.Algorithms#algorithms-handoff-signal), [Hierarchical Numbering](23-Ontology.Algorithms#algorithms-hierarchical-numbering), [Hybrid Workflow Orchestration](23-Ontology.Algorithms#algorithms-hybrid-workflow-orchestration), [Invocation Join](23-Ontology.Algorithms#algorithms-invocation-join), [Lifetime Resolution](23-Ontology.Algorithms#algorithms-lifetime-resolution), [Loop Class Labeling](23-Ontology.Algorithms#algorithms-loop-class-labeling), [Orchestrator Action](23-Ontology.Algorithms#algorithms-orchestrator-action), [Orientation Stage](23-Ontology.Algorithms#algorithms-orientation-stage), [PAG Structure Declaration](23-Ontology.Algorithms#algorithms-pag-coordination-construct), [PAG Explicit Control Flow](23-Ontology.Algorithms#algorithms-pag-explicit-control-flow), [Parallel Batch Execution](23-Ontology.Algorithms#algorithms-parallel-batch-execution), [Pattern Selection](23-Ontology.Algorithms#algorithms-pattern-selection), [Phase Decomposition](23-Ontology.Algorithms#algorithms-phase-decomposition), [Phase Documentation Template](23-Ontology.Algorithms#algorithms-phase-documentation-template), [Planning Stage](23-Ontology.Algorithms#algorithms-planning-stage), [Rendering Stage](23-Ontology.Algorithms#algorithms-rendering-stage), [Repair Stage](23-Ontology.Algorithms#algorithms-repair-stage), [Sequential Agent Execution](23-Ontology.Algorithms#algorithms-sequential-agent-execution), [Severity Assignment](23-Ontology.Algorithms#algorithms-severity-assignment), [Severity Failure Routing](23-Ontology.Algorithms#algorithms-severity-failure-routing), [Shared Document Workspace](23-Ontology.Algorithms#algorithms-shared-document-workspace), [Task Atomization](23-Ontology.Algorithms#algorithms-task-atomization), [Teleological Intent Gate](23-Ontology.Algorithms#algorithms-teleological-intent-gate), [Template Assembly](23-Ontology.Algorithms#algorithms-template-assembly), [Temporal Coupling Detection](23-Ontology.Algorithms#algorithms-temporal-coupling-detection), [Verb-Based Execution Classification](23-Ontology.Algorithms#algorithms-verb-based-execution-classification), [Verb Template Binding](23-Ontology.Algorithms#algorithms-verb-template-binding), [Workflow Coordination Sequence](23-Ontology.Algorithms#algorithms-workflow-coordination-sequence), [Workflow Creation Kernel](23-Ontology.Algorithms#algorithms-workflow-creation-kernel), [<Workflow Orchestration Concern>](23-Ontology.Algorithms#algorithms-workflow-orchestration-concern), [Workflow Type Document Selection](23-Ontology.Algorithms#algorithms-workflow-type-document-selection)

Principles
[God Object](21-Ontology.Principles#architecture-god-object), [Middle Man](21-Ontology.Principles#architecture-middle-man), [Transaction Script Sprawl](21-Ontology.Principles#architecture-transaction-script-sprawl), [Fat Controller](21-Ontology.Principles#architecture-fat-controller), [Repository Dump](21-Ontology.Principles#architecture-repository-dump)

### correctness verification

Details

Contracts
[Action Log](23-Ontology.Algorithms#algorithms-action-log), [Adaptive Phase Boundary](23-Ontology.Algorithms#algorithms-adaptive-phase-boundary), [Admissibility Constraint Gate](23-Ontology.Algorithms#algorithms-admissibility-constraint-stage), [Advanced Tool Escalation](23-Ontology.Algorithms#algorithms-advanced-tool-escalation), [Adversarial Input Testing](23-Ontology.Algorithms#algorithms-adversarial-input-testing), [Agent Creator Kernel](23-Ontology.Algorithms#algorithms-agent-creator-kernel), [Agent Generation Completion](23-Ontology.Algorithms#algorithms-agent-generation-completion), [<Agent Generation Concern>](23-Ontology.Algorithms#algorithms-agent-generation-concern), [Agent Sequence Definition](23-Ontology.Algorithms#algorithms-agent-sequence-definition), [Agent Workflow File Modification Recovery](23-Ontology.Algorithms#algorithms-agent-workflow-file-modification-recovery), [Algorithmic Embodiment Validation](23-Ontology.Algorithms#algorithms-algorithmic-embodiment-validation), [Alignment Cadence](23-Ontology.Algorithms#algorithms-alignment-cadence), [Anomaly Outlier Detection](23-Ontology.Algorithms#algorithms-anomaly-outlier-detection), [Anti-Pattern Elimination Verification](23-Ontology.Algorithms#algorithms-anti-pattern-elimination-verification), [Anti-Pattern Inversion](23-Ontology.Algorithms#algorithms-anti-pattern-inversion), [Anti-Pattern Priority Matrix](23-Ontology.Algorithms#algorithms-anti-pattern-priority-matrix), [Anti-Pattern Propagation Kernel](23-Ontology.Algorithms#algorithms-anti-pattern-propagation-kernel), [Anti-Pattern Remediation Algebra](23-Ontology.Algorithms#algorithms-anti-pattern-remediation-algebra), [Anti-Pattern Rule Compiler](23-Ontology.Algorithms#algorithms-anti-pattern-rule-compiler), [Anti-Reintroduction Gate](23-Ontology.Algorithms#algorithms-anti-reintroduction-gate), [Architectural Contract Algebra](23-Ontology.Algorithms#algorithms-architectural-contract-algebra), [Architectural Contract Kernel](23-Ontology.Algorithms#algorithms-architectural-contract-kernel), [Architectural Relationship Algebra](23-Ontology.Algorithms#algorithms-architectural-relationship-algebra), [<Architecture Anti-Pattern>](23-Ontology.Algorithms#algorithms-architecture-anti-pattern), [Architecture Compliance Targeting](23-Ontology.Algorithms#algorithms-architecture-compliance-targeting), [Architecture Evolution Governance](23-Ontology.Algorithms#algorithms-architecture-evolution-governance), [Architecture Refactoring Roadmap](23-Ontology.Algorithms#algorithms-architecture-refactoring-roadmap), [Architecture Selection Meta-Algorithm](23-Ontology.Algorithms#algorithms-architecture-selection-meta-algorithm), [Architecture Smell Record](23-Ontology.Algorithms#algorithms-architecture-smell-record), [Architecture Validation Before Persistence](23-Ontology.Algorithms#algorithms-architecture-validation-before-persistence), [Atomic Refactor Phase](23-Ontology.Algorithms#algorithms-atomic-refactor-phase), [Audit Artifact](23-Ontology.Algorithms#algorithms-audit-artifact), [Authoritative Source Loading](23-Ontology.Algorithms#algorithms-authoritative-source-loading), [Automation Completion Status](23-Ontology.Algorithms#algorithms-automation-completion-status), [<Automation Concern>](23-Ontology.Algorithms#algorithms-automation-concern), [Automation Kernel](23-Ontology.Algorithms#algorithms-automation-kernel), [Automation Operation Mode](23-Ontology.Algorithms#algorithms-automation-operation-mode), [Automation Session Report](23-Ontology.Algorithms#algorithms-automation-session-report), [Backup-Verified Migration](23-Ontology.Algorithms#algorithms-backup-verified-migration), [Base-Class Compliance Remediation](23-Ontology.Algorithms#algorithms-base-class-compliance-remediation), [Boundary Reconciliation](23-Ontology.Algorithms#algorithms-boundary-reconciliation), [Bounded Cascade Termination](23-Ontology.Algorithms#algorithms-bounded-cascade-termination), [Cache Correctness](23-Ontology.Algorithms#algorithms-cache-correctness), [Canonical Data](23-Ontology.Algorithms#algorithms-canonical-data), [Capability Degradation](23-Ontology.Algorithms#algorithms-capability-degradation), [Capability Invocation Protocol](23-Ontology.Algorithms#algorithms-capability-invocation-protocol), [Capability Profile](23-Ontology.Algorithms#algorithms-capability-profile), [Causality Ordering](23-Ontology.Algorithms#algorithms-causality-ordering), [<Centralization Concern>](23-Ontology.Algorithms#algorithms-centralization-concern), [Centralization Kernel](23-Ontology.Algorithms#algorithms-centralization-kernel), [Centralization Report](23-Ontology.Algorithms#algorithms-centralization-report), [Checklist Creation Kernel](23-Ontology.Algorithms#algorithms-checklist-creation-kernel), [<Checklist Governance Concern>](23-Ontology.Algorithms#algorithms-checklist-governance-concern), [Checklist Output Rendering](23-Ontology.Algorithms#algorithms-checklist-output-rendering), [Codebase Pattern Enforcement](23-Ontology.Algorithms#algorithms-codebase-pattern-enforcement), [Codebase Verification Kernel](23-Ontology.Algorithms#algorithms-codebase-verification-kernel), [Comment Normalization Remediation](23-Ontology.Algorithms#algorithms-comment-normalization-remediation), [Compilation Stage](23-Ontology.Algorithms#algorithms-compilation-stage), [Completion Report](23-Ontology.Algorithms#algorithms-completion-report), [Completion Truthfulness](23-Ontology.Algorithms#algorithms-completion-truthfulness), [Compliance Gap](23-Ontology.Algorithms#algorithms-compliance-gap), [<Compliance Verification Concern>](23-Ontology.Algorithms#algorithms-compliance-verification-concern), [Console Usage Remediation](23-Ontology.Algorithms#algorithms-console-usage-remediation), [Consumer Config SSOT](23-Ontology.Algorithms#algorithms-consumer-config-ssot), [Context Forking Configuration](23-Ontology.Algorithms#algorithms-context-forking-configuration), [Context Initialization](23-Ontology.Algorithms#algorithms-context-initialization), [<Context Verification Concern>](23-Ontology.Algorithms#algorithms-context-verification-concern), [Contract-Based Verification Kernel](23-Ontology.Algorithms#algorithms-contract-based-verification-kernel), [Contract Compatibility](23-Ontology.Algorithms#algorithms-contract-compatibility), [Correctness Verification](23-Ontology.Algorithms#algorithms-correctness-verification), [Coverage Completion](23-Ontology.Algorithms#algorithms-coverage-completion), [Coverage Ledger](23-Ontology.Algorithms#algorithms-coverage-ledger), [Coverage Risk Prioritization](23-Ontology.Algorithms#algorithms-coverage-risk-prioritization), [Coverage Workspace](23-Ontology.Algorithms#algorithms-coverage-workspace), [Cross-Stage Invariants](23-Ontology.Algorithms#algorithms-cross-stage-invariants), [CSS Token Remediation](23-Ontology.Algorithms#algorithms-css-token-remediation), [Custom-Rule Derivation](23-Ontology.Algorithms#algorithms-custom-rule-derivation), [Declarative Metaprogramming](23-Ontology.Algorithms#algorithms-declarative-metaprogramming), [Dependency Linearization](23-Ontology.Algorithms#algorithms-dependency-linearization), [Detection Registry](23-Ontology.Algorithms#algorithms-detection-registry), [Deterministic Core](23-Ontology.Algorithms#algorithms-deterministic-core), [Deterministic Merge Core](23-Ontology.Algorithms#algorithms-deterministic-merge-core), [Discovery Verification](23-Ontology.Algorithms#algorithms-discovery-verification), [Document Truth Alignment](23-Ontology.Algorithms#algorithms-document-truth-alignment), [DOM Factory Remediation](23-Ontology.Algorithms#algorithms-dom-factory-remediation), [Domain Cache Validation](23-Ontology.Algorithms#algorithms-domain-cache-validation), [DSL Compliance Loading](23-Ontology.Algorithms#algorithms-dsl-compliance-loading), [Duplicate Disposition Walk](23-Ontology.Algorithms#algorithms-duplicate-disposition-walk), [Dynamic Extension Architecture](23-Ontology.Algorithms#algorithms-dynamic-extension-architecture), [Dynamic Failure Isolation](23-Ontology.Algorithms#algorithms-dynamic-failure-isolation), [Early Success Exit](23-Ontology.Algorithms#algorithms-early-success-exit), [Enforcement Gate](23-Ontology.Algorithms#algorithms-enforcement-gate), [Environment Capability Verification](23-Ontology.Algorithms#algorithms-environment-capability-verification), [Event and Messaging Consistency](23-Ontology.Algorithms#algorithms-event-and-messaging-consistency), [Evidence-Based Claim Verification](23-Ontology.Algorithms#algorithms-evidence-based-claim-verification), [Evidence-Gated Claim Verification](23-Ontology.Algorithms#algorithms-evidence-gated-claim-verification), [Evidence Grounding Validation](23-Ontology.Algorithms#algorithms-evidence-grounding-validation), [Evidence Verdict](23-Ontology.Algorithms#algorithms-evidence-verdict), [Existing Pattern Extraction](23-Ontology.Algorithms#algorithms-existing-pattern-extraction), [Explicit Termination](23-Ontology.Algorithms#algorithms-explicit-termination), [Extension Point](23-Ontology.Algorithms#algorithms-extension-point), [File Limit Remediation](23-Ontology.Algorithms#algorithms-file-limit-remediation), [File Modification Recovery](23-Ontology.Algorithms#algorithms-file-modification-recovery), [File-Scoped Fix](23-Ontology.Algorithms#algorithms-file-scoped-fix), [Final Generation Report](23-Ontology.Algorithms#algorithms-final-generation-report), [Governed Autonomous Plan Loop](23-Ontology.Algorithms#algorithms-governed-autonomous-plan-loop), [<Governed Plan Concern>](23-Ontology.Algorithms#algorithms-governed-plan-concern), [Handoff Signal](23-Ontology.Algorithms#algorithms-handoff-signal), [Import Boundary Remediation](23-Ontology.Algorithms#algorithms-import-boundary-remediation), [Intent & Directionality Normalization](23-Ontology.Algorithms#algorithms-intent-directionality-normalization), [Investigation Report](23-Ontology.Algorithms#algorithms-investigation-report), [Iteration Bound](23-Ontology.Algorithms#algorithms-iteration-bound), [Knowledge Capture](23-Ontology.Algorithms#algorithms-knowledge-capture), [Legacy Elimination](23-Ontology.Algorithms#algorithms-legacy-elimination), [Lifecycle Symmetry Remediation](23-Ontology.Algorithms#algorithms-lifecycle-symmetry-remediation), [<Living Accumulation Concern>](23-Ontology.Algorithms#algorithms-living-accumulation-concern), [Living Plan State](23-Ontology.Algorithms#algorithms-living-plan-state), [Loop-Owned Mode Selection](23-Ontology.Algorithms#algorithms-loop-owned-mode-selection), [Machine Verdict Derivation](23-Ontology.Algorithms#algorithms-machine-verdict-derivation), [Manifest-Driven Documentation](23-Ontology.Algorithms#algorithms-manifest-driven-documentation), [Master Architecture Governance Kernel](23-Ontology.Algorithms#algorithms-master-architecture-governance-kernel), [Measured-vs-Estimated Validation](23-Ontology.Algorithms#algorithms-measured-vs-estimated-validation), [Metaprogramming Safety](23-Ontology.Algorithms#algorithms-metaprogramming-safety), [Migration Ordering](23-Ontology.Algorithms#algorithms-migration-ordering), [Mode Contract Validation](23-Ontology.Algorithms#algorithms-mode-contract-validation), [<Mode-Driven Response Schema>](23-Ontology.Algorithms#algorithms-mode-driven-response-schema), [Model Lifecycle Governance](23-Ontology.Algorithms#algorithms-model-lifecycle-governance), [Modular Boundary Compliance](23-Ontology.Algorithms#algorithms-modular-boundary-compliance), [Naming Convention Remediation](23-Ontology.Algorithms#algorithms-naming-convention-remediation), [Operation Mode Gating](23-Ontology.Algorithms#algorithms-operation-mode-gating), [Orientation Stage](23-Ontology.Algorithms#algorithms-orientation-stage), [PAG Ambiguity Reduction](23-Ontology.Algorithms#algorithms-pag-ambiguity-reduction), [PAG Authoring Kernel](23-Ontology.Algorithms#algorithms-pag-authoring-kernel), [PAG Invariant Record](23-Ontology.Algorithms#algorithms-pag-constraint-boundary), [PAG Explicit Control Flow](23-Ontology.Algorithms#algorithms-pag-explicit-control-flow), [<PAG Instruction Concern>](23-Ontology.Algorithms#algorithms-pag-instruction-concern), [PAG Keyword Ontology](23-Ontology.Algorithms#algorithms-pag-keyword-ontology), [PAG Handoff Gate](23-Ontology.Algorithms#algorithms-pag-validation-gate), [PAG Well-Formedness Validation](23-Ontology.Algorithms#algorithms-pag-well-formedness-validation), [Partial Success Reporting](23-Ontology.Algorithms#algorithms-partial-success-reporting), [Pattern Classification](23-Ontology.Algorithms#algorithms-pattern-classification), [Pattern Distillation Completion Truthfulness](23-Ontology.Algorithms#algorithms-pattern-distillation-completion-truthfulness), [<Pattern Distillation Concern>](23-Ontology.Algorithms#algorithms-pattern-distillation-concern), [Pattern Distiller Kernel](23-Ontology.Algorithms#algorithms-pattern-distiller-kernel), [Pattern-Specific Validation](23-Ontology.Algorithms#algorithms-pattern-specific-validation), [Phase Close Gate](23-Ontology.Algorithms#algorithms-phase-close-gate), [Phase Decomposition](23-Ontology.Algorithms#algorithms-phase-decomposition), [Phase-Separated Execution](23-Ontology.Algorithms#algorithms-phase-separated-execution), [Phase Validation Requirement](23-Ontology.Algorithms#algorithms-phase-validation-requirement), [Plan Phase Verification](23-Ontology.Algorithms#algorithms-plan-phase-verification), [Planning Stage](23-Ontology.Algorithms#algorithms-planning-stage), [Portability Environment](23-Ontology.Algorithms#algorithms-portability-environment), [Portable Contract Composition](23-Ontology.Algorithms#algorithms-portable-contract-composition), [Principle Activation](23-Ontology.Algorithms#algorithms-principle-activation), [Protocol Semantic Selection](23-Ontology.Algorithms#algorithms-protocol-semantic-selection), [Quality Governance Loop](23-Ontology.Algorithms#algorithms-quality-governance-loop), [RAG Knowledge Boundary](23-Ontology.Algorithms#algorithms-rag-knowledge-boundary), [Recursive Self-Verification](23-Ontology.Algorithms#algorithms-recursive-self-verification), [Refactor Selection](23-Ontology.Algorithms#algorithms-refactor-selection), [Relationship Schema Validation](23-Ontology.Algorithms#algorithms-relationship-schema-validation), [Rendering Stage](23-Ontology.Algorithms#algorithms-rendering-stage), [Repair Stage](23-Ontology.Algorithms#algorithms-repair-stage), [Replacement Refactor](23-Ontology.Algorithms#algorithms-replacement-refactor), [Replacement Safety](23-Ontology.Algorithms#algorithms-replacement-safety), [Reshape Risk Priority](23-Ontology.Algorithms#algorithms-reshape-risk-priority), [Reverification Gate](23-Ontology.Algorithms#algorithms-reverification-gate), [Ripple Chain Analysis](23-Ontology.Algorithms#algorithms-ripple-chain-analysis), [Rollback-Centered Execution](23-Ontology.Algorithms#algorithms-rollback-centered-execution), [Runtime Discovery](23-Ontology.Algorithms#algorithms-runtime-discovery), [Runtime-Neutral Automation Boundary](23-Ontology.Algorithms#algorithms-runtime-neutral-automation-boundary), [Security Governance](23-Ontology.Algorithms#algorithms-security-governance), [Security Policy](23-Ontology.Algorithms#algorithms-security-policy), [Semantic Compliance Validation](23-Ontology.Algorithms#algorithms-semantic-compliance-validation), [Semantic Debt Policy](23-Ontology.Algorithms#algorithms-semantic-debt-policy), [Sequential Agent Execution](23-Ontology.Algorithms#algorithms-sequential-agent-execution), [Severity-Ordered Remediation](23-Ontology.Algorithms#algorithms-severity-ordered-remediation), [Skeptical Context Acquisition](23-Ontology.Algorithms#algorithms-skeptical-context-acquisition), [Smell Taxonomy](23-Ontology.Algorithms#algorithms-smell-taxonomy), [State and Transaction Safety](23-Ontology.Algorithms#algorithms-state-and-transaction-safety), [Static-to-Dynamic Readiness](23-Ontology.Algorithms#algorithms-static-to-dynamic-readiness), [Stylelint Post-Fix](23-Ontology.Algorithms#algorithms-stylelint-post-fix), [Substitutability](23-Ontology.Algorithms#algorithms-substitutability), [Surface Grid Walk](23-Ontology.Algorithms#algorithms-surface-grid-walk), [Task Atomization](23-Ontology.Algorithms#algorithms-task-atomization), [Taxonomy Completion](23-Ontology.Algorithms#algorithms-taxonomy-completion), [Taxonomy Kernel](23-Ontology.Algorithms#algorithms-taxonomy-kernel), [Technique and Invariant Selection](23-Ontology.Algorithms#algorithms-technique-invariant-selection), [Teleological Intent Gate](23-Ontology.Algorithms#algorithms-teleological-intent-gate), [Test Authoring](23-Ontology.Algorithms#algorithms-test-authoring), [<Test Coverage Concern>](23-Ontology.Algorithms#algorithms-test-coverage-concern), [Test Coverage Kernel](23-Ontology.Algorithms#algorithms-test-coverage-kernel), [Tool Calibration](23-Ontology.Algorithms#algorithms-tool-calibration), [Trust Anchor](23-Ontology.Algorithms#algorithms-trust-anchor), [Trust Anchor Declaration](23-Ontology.Algorithms#algorithms-trust-anchor-declaration), [Type-Migration Centralization](23-Ontology.Algorithms#algorithms-type-migration-centralization), [Uncovered Gap Derivation](23-Ontology.Algorithms#algorithms-uncovered-gap-derivation), [Universal Architectural Concern Template](23-Ontology.Algorithms#algorithms-universal-architectural-concern-template), [Validation Gate](23-Ontology.Algorithms#algorithms-validation-gate), [Validation Score](23-Ontology.Algorithms#algorithms-validation-score), [Validation Stage](23-Ontology.Algorithms#algorithms-validation-stage), [Validation Strategy Composition](23-Ontology.Algorithms#algorithms-validation-strategy-composition), [Validation Suite Battery](23-Ontology.Algorithms#algorithms-validation-suite-battery), [Validator Coverage](23-Ontology.Algorithms#algorithms-validator-coverage), [Verb Template Binding](23-Ontology.Algorithms#algorithms-verb-template-binding), [Verification Execution](23-Ontology.Algorithms#algorithms-verification-execution), [Verification Fitness](23-Ontology.Algorithms#algorithms-verification-fitness), [Verification Loop](23-Ontology.Algorithms#algorithms-verification-loop), [Violation Classification](23-Ontology.Algorithms#algorithms-violation-classification), [Workflow Coordination Sequence](23-Ontology.Algorithms#algorithms-workflow-coordination-sequence), [Workflow Creation Kernel](23-Ontology.Algorithms#algorithms-workflow-creation-kernel), [<Workflow Orchestration Concern>](23-Ontology.Algorithms#algorithms-workflow-orchestration-concern), [Workflow Recovery Loop](23-Ontology.Algorithms#algorithms-workflow-recovery-loop), [Workflow Validation Gate](23-Ontology.Algorithms#algorithms-workflow-validation-gate), [Zero-Duplication Verification](23-Ontology.Algorithms#algorithms-zero-duplication-verification)

Principles
[Manual-Only Governance](21-Ontology.Principles#architecture-manual-only-governance), [Middle Man](21-Ontology.Principles#architecture-middle-man), [Primitive Obsession](21-Ontology.Principles#architecture-primitive-obsession), [Long Parameter List](21-Ontology.Principles#architecture-long-parameter-list), [Pattern Cargo Cult](21-Ontology.Principles#architecture-pattern-cargo-cult), [Temporal Coupling](21-Ontology.Principles#architecture-temporal-coupling), [Exception Control Flow](21-Ontology.Principles#architecture-exception-control-flow), [Transaction Script Sprawl](21-Ontology.Principles#architecture-transaction-script-sprawl), [Fat Controller](21-Ontology.Principles#architecture-fat-controller), [Repository Dump](21-Ontology.Principles#architecture-repository-dump), [Cache Poisoning by Design](21-Ontology.Principles#architecture-cache-poisoning-by-design), [Silent Data Corruption](21-Ontology.Principles#architecture-silent-data-corruption), [Log-as-Control-Flow](21-Ontology.Principles#architecture-log-as-control-flow), [Mock Mirage](21-Ontology.Principles#architecture-mock-mirage), [Flaky Test Normalization](21-Ontology.Principles#architecture-flaky-test-normalization)

### domain boundary

Details

Contracts
[Adaptive Phase Boundary](23-Ontology.Algorithms#algorithms-adaptive-phase-boundary), [Agent Creator Kernel](23-Ontology.Algorithms#algorithms-agent-creator-kernel), [<Agent Generation Concern>](23-Ontology.Algorithms#algorithms-agent-generation-concern), [Architectural Style Boundary](23-Ontology.Algorithms#algorithms-architectural-style-boundary), [Audit Artifact](23-Ontology.Algorithms#algorithms-audit-artifact), [<Automation Concern>](23-Ontology.Algorithms#algorithms-automation-concern), [Base-Class Candidate Selection](23-Ontology.Algorithms#algorithms-base-class-candidate-selection), [Behavioral Signature Extraction](23-Ontology.Algorithms#algorithms-behavioral-signature-extraction), [Conceptual Duplication Detection](23-Ontology.Algorithms#algorithms-conceptual-duplication-detection), [Concern Classification](23-Ontology.Algorithms#algorithms-concern-classification), [Creation History Collision](23-Ontology.Algorithms#algorithms-creation-history-collision), [Domain Boundary](23-Ontology.Algorithms#algorithms-domain-boundary), [Domain Cache Validation](23-Ontology.Algorithms#algorithms-domain-cache-validation), [Domain Knowledge Base](23-Ontology.Algorithms#algorithms-domain-knowledge-base), [Event Messaging](23-Ontology.Algorithms#algorithms-event-messaging), [Evidence-Before-Generation](23-Ontology.Algorithms#algorithms-evidence-before-generation), [Final Generation Report](23-Ontology.Algorithms#algorithms-final-generation-report), [Intentional Static Separation](23-Ontology.Algorithms#algorithms-intentional-static-separation), [Knowledge Documentation Relevance](23-Ontology.Algorithms#algorithms-knowledge-documentation-relevance), [Non-Destructive Domain Investigation](23-Ontology.Algorithms#algorithms-non-destructive-domain-investigation), [PAG Node Decomposition](23-Ontology.Algorithms#algorithms-pag-node-decomposition), [Port Adapter](23-Ontology.Algorithms#algorithms-port-adapter), [Portable Contract Composition](23-Ontology.Algorithms#algorithms-portable-contract-composition), [Principle Extraction](23-Ontology.Algorithms#algorithms-principle-extraction), [Relational Graph Duplication](23-Ontology.Algorithms#algorithms-relational-graph-duplication), [Risk Complexity Reversibility](23-Ontology.Algorithms#algorithms-risk-complexity-reversibility), [Scope Extraction](23-Ontology.Algorithms#algorithms-scope-extraction), [Semantic Domain Partitioning](23-Ontology.Algorithms#algorithms-semantic-domain-partitioning)

Principles
[God Object](21-Ontology.Principles#architecture-god-object), [Primitive Obsession](21-Ontology.Principles#architecture-primitive-obsession), [Magic Value](21-Ontology.Principles#architecture-magic-value), [Anemic Domain Model](21-Ontology.Principles#architecture-anemic-domain-model), [Transaction Script Sprawl](21-Ontology.Principles#architecture-transaction-script-sprawl), [Repository Dump](21-Ontology.Principles#architecture-repository-dump), [Utility Dump](21-Ontology.Principles#architecture-utility-dump), [Framework Leakage](21-Ontology.Principles#architecture-framework-leakage), [Vendor Lock-In Leakage](21-Ontology.Principles#architecture-vendor-lock-in-leakage), [Big-Upfront Frozen Architecture](21-Ontology.Principles#architecture-big-upfront-frozen-architecture), [Architecture Astronaut](21-Ontology.Principles#architecture-architecture-astronaut)

### event messaging

Details

Contracts
[Causality Ordering](23-Ontology.Algorithms#algorithms-causality-ordering), [Console Usage Remediation](23-Ontology.Algorithms#algorithms-console-usage-remediation), [DSL Compliance Loading](23-Ontology.Algorithms#algorithms-dsl-compliance-loading), [Event and Messaging Consistency](23-Ontology.Algorithms#algorithms-event-and-messaging-consistency), [Event Messaging](23-Ontology.Algorithms#algorithms-event-messaging), [Handoff Signal](23-Ontology.Algorithms#algorithms-handoff-signal), [Hybrid Workflow Orchestration](23-Ontology.Algorithms#algorithms-hybrid-workflow-orchestration), [Orchestrator Action](23-Ontology.Algorithms#algorithms-orchestrator-action), [PAG Structure Declaration](23-Ontology.Algorithms#algorithms-pag-coordination-construct), [Parallel Batch Execution](23-Ontology.Algorithms#algorithms-parallel-batch-execution), [Profile Compose](23-Ontology.Algorithms#algorithms-profile-compose), [Quality Governance Loop](23-Ontology.Algorithms#algorithms-quality-governance-loop), [Saga Compensation](23-Ontology.Algorithms#algorithms-saga-compensation), [Sequential Agent Execution](23-Ontology.Algorithms#algorithms-sequential-agent-execution), [Template Assembly](23-Ontology.Algorithms#algorithms-template-assembly), [Workflow Creation Kernel](23-Ontology.Algorithms#algorithms-workflow-creation-kernel), [<Workflow Orchestration Concern>](23-Ontology.Algorithms#algorithms-workflow-orchestration-concern), [Workflow Validation Gate](23-Ontology.Algorithms#algorithms-workflow-validation-gate)

Principles
[Unversioned Breaking Change](21-Ontology.Principles#architecture-unversioned-breaking-change), [Message Chain](21-Ontology.Principles#architecture-message-chain), [Hidden Side Effect](21-Ontology.Principles#architecture-hidden-side-effect), [Action at a Distance](21-Ontology.Principles#architecture-action-at-a-distance), [Dual Write](21-Ontology.Principles#architecture-dual-write)

### metaprogramming modeling

Details

Contracts
[Authoritative Source Loading](23-Ontology.Algorithms#algorithms-authoritative-source-loading), [Declarative Metaprogramming](23-Ontology.Algorithms#algorithms-declarative-metaprogramming), [DSL Compliance Loading](23-Ontology.Algorithms#algorithms-dsl-compliance-loading), [Dynamic Discovery Pattern Generation](23-Ontology.Algorithms#algorithms-dynamic-discovery-pattern-generation), [First-Time Initiation](23-Ontology.Algorithms#algorithms-first-time-initiation), [Metaprogramming Safety](23-Ontology.Algorithms#algorithms-metaprogramming-safety), [Orientation Stage](23-Ontology.Algorithms#algorithms-orientation-stage), [PAG Authoring Kernel](23-Ontology.Algorithms#algorithms-pag-authoring-kernel), [PAG Document Declaration](23-Ontology.Algorithms#algorithms-pag-document-declaration), [<PAG Instruction Concern>](23-Ontology.Algorithms#algorithms-pag-instruction-concern), [PAG Keyword Ontology](23-Ontology.Algorithms#algorithms-pag-keyword-ontology), [Phase Decomposition](23-Ontology.Algorithms#algorithms-phase-decomposition), [Phase Documentation Template](23-Ontology.Algorithms#algorithms-phase-documentation-template), [Template Assembly](23-Ontology.Algorithms#algorithms-template-assembly), [Verb Template Binding](23-Ontology.Algorithms#algorithms-verb-template-binding), [Workflow Creation Kernel](23-Ontology.Algorithms#algorithms-workflow-creation-kernel), [<Workflow Orchestration Concern>](23-Ontology.Algorithms#algorithms-workflow-orchestration-concern), [Workflow Validation Gate](23-Ontology.Algorithms#algorithms-workflow-validation-gate)

Principles
[Opaque Runtime Behavior](21-Ontology.Principles#architecture-opaque-runtime-behavior)

### model governance

Details

Contracts
[Advanced Tool Escalation](23-Ontology.Algorithms#algorithms-advanced-tool-escalation), [Agent Activation Invocation](23-Ontology.Algorithms#algorithms-agent-activation-invocation), [Agent Document Responsibility](23-Ontology.Algorithms#algorithms-agent-document-responsibility), [Agent Generation Completion](23-Ontology.Algorithms#algorithms-agent-generation-completion), [<Agent Generation Concern>](23-Ontology.Algorithms#algorithms-agent-generation-concern), [Agent Sequence Definition](23-Ontology.Algorithms#algorithms-agent-sequence-definition), [Anti-Pattern Inversion](23-Ontology.Algorithms#algorithms-anti-pattern-inversion), [Architecture Smell Record](23-Ontology.Algorithms#algorithms-architecture-smell-record), [Canonical Config Resolution](23-Ontology.Algorithms#algorithms-canonical-config-resolution), [Canonical Data](23-Ontology.Algorithms#algorithms-canonical-data), [Canonical Semantics](23-Ontology.Algorithms#algorithms-canonical-semantics), [Capability Invocation Protocol](23-Ontology.Algorithms#algorithms-capability-invocation-protocol), [Causality Ordering](23-Ontology.Algorithms#algorithms-causality-ordering), [<Checklist Governance Concern>](23-Ontology.Algorithms#algorithms-checklist-governance-concern), [Checklist Integration](23-Ontology.Algorithms#algorithms-checklist-integration), [Context Forking Configuration](23-Ontology.Algorithms#algorithms-context-forking-configuration), [Cross-Stage Invariants](23-Ontology.Algorithms#algorithms-cross-stage-invariants), [Custom-Rule Derivation](23-Ontology.Algorithms#algorithms-custom-rule-derivation), [Declarative Metaprogramming](23-Ontology.Algorithms#algorithms-declarative-metaprogramming), [Delta Capture](23-Ontology.Algorithms#algorithms-delta-capture), [DSL Compliance Loading](23-Ontology.Algorithms#algorithms-dsl-compliance-loading), [Evidence-Based Claim Verification](23-Ontology.Algorithms#algorithms-evidence-based-claim-verification), [Evidence-Before-Generation](23-Ontology.Algorithms#algorithms-evidence-before-generation), [Evidence Grounding Validation](23-Ontology.Algorithms#algorithms-evidence-grounding-validation), [First-Time Initiation](23-Ontology.Algorithms#algorithms-first-time-initiation), [Four-Dimensional Agent Graph](23-Ontology.Algorithms#algorithms-four-dimensional-agent-graph), [Four-Dimensional Phase Graph](23-Ontology.Algorithms#algorithms-four-dimensional-phase-graph), [Handoff Signal](23-Ontology.Algorithms#algorithms-handoff-signal), [Hybrid Workflow Orchestration](23-Ontology.Algorithms#algorithms-hybrid-workflow-orchestration), [Lifetime Resolution](23-Ontology.Algorithms#algorithms-lifetime-resolution), [Living Profile Kernel](23-Ontology.Algorithms#algorithms-living-profile-kernel), [Machine Verdict Derivation](23-Ontology.Algorithms#algorithms-machine-verdict-derivation), [Metaprogramming Safety](23-Ontology.Algorithms#algorithms-metaprogramming-safety), [Model Lifecycle Governance](23-Ontology.Algorithms#algorithms-model-lifecycle-governance), [Orchestrator Action](23-Ontology.Algorithms#algorithms-orchestrator-action), [PAG Ambiguity Reduction](23-Ontology.Algorithms#algorithms-pag-ambiguity-reduction), [PAG Authoring Kernel](23-Ontology.Algorithms#algorithms-pag-authoring-kernel), [PAG Invariant Record](23-Ontology.Algorithms#algorithms-pag-constraint-boundary), [<PAG Instruction Concern>](23-Ontology.Algorithms#algorithms-pag-instruction-concern), [PAG Handoff Gate](23-Ontology.Algorithms#algorithms-pag-validation-gate), [PAG Well-Formedness Validation](23-Ontology.Algorithms#algorithms-pag-well-formedness-validation), [Parallel Batch Execution](23-Ontology.Algorithms#algorithms-parallel-batch-execution), [Performance and Scalability](23-Ontology.Algorithms#algorithms-performance-and-scalability), [Phase Documentation Template](23-Ontology.Algorithms#algorithms-phase-documentation-template), [Phase Validation Requirement](23-Ontology.Algorithms#algorithms-phase-validation-requirement), [Profile Compose](23-Ontology.Algorithms#algorithms-profile-compose), [Quality Governance Loop](23-Ontology.Algorithms#algorithms-quality-governance-loop), [RAG Knowledge Boundary](23-Ontology.Algorithms#algorithms-rag-knowledge-boundary), [Research Guidance](23-Ontology.Algorithms#algorithms-research-guidance), [Runtime-Agnostic Adapter Boundary](23-Ontology.Algorithms#algorithms-runtime-agnostic-adapter-boundary), [Security Governance](23-Ontology.Algorithms#algorithms-security-governance), [Security Policy](23-Ontology.Algorithms#algorithms-security-policy), [Self-Description Manifest](23-Ontology.Algorithms#algorithms-self-description-manifest), [Sequential Agent Execution](23-Ontology.Algorithms#algorithms-sequential-agent-execution), [Shared Document Workspace](23-Ontology.Algorithms#algorithms-shared-document-workspace), [Template Assembly](23-Ontology.Algorithms#algorithms-template-assembly), [Type-Migration Centralization](23-Ontology.Algorithms#algorithms-type-migration-centralization), [Universal Architectural Concern Template](23-Ontology.Algorithms#algorithms-universal-architectural-concern-template), [Validation Stage](23-Ontology.Algorithms#algorithms-validation-stage), [Validation Strategy Composition](23-Ontology.Algorithms#algorithms-validation-strategy-composition), [Verb-Based Execution Classification](23-Ontology.Algorithms#algorithms-verb-based-execution-classification), [Violation Detection](23-Ontology.Algorithms#algorithms-violation-detection), [Vocabulary Admission Gate](23-Ontology.Algorithms#algorithms-vocabulary-admission-gate), [Workflow Coordination Sequence](23-Ontology.Algorithms#algorithms-workflow-coordination-sequence), [Workflow Creation Kernel](23-Ontology.Algorithms#algorithms-workflow-creation-kernel), [<Workflow Orchestration Concern>](23-Ontology.Algorithms#algorithms-workflow-orchestration-concern), [Workflow Principles Mapping](23-Ontology.Algorithms#algorithms-workflow-principles-mapping), [Workflow Recovery Loop](23-Ontology.Algorithms#algorithms-workflow-recovery-loop), [Workflow Type Document Selection](23-Ontology.Algorithms#algorithms-workflow-type-document-selection), [Workflow Validation Gate](23-Ontology.Algorithms#algorithms-workflow-validation-gate), [Workspace Configuration Discovery](23-Ontology.Algorithms#algorithms-workspace-configuration-discovery)

Principles
[Schema Drift](21-Ontology.Principles#architecture-schema-drift), [Boundary Leakage](21-Ontology.Principles#architecture-boundary-leakage), [Inconsistent Error Model](21-Ontology.Principles#architecture-inconsistent-error-model), [Anemic Domain Model](21-Ontology.Principles#architecture-anemic-domain-model), [Vendor Lock-In Leakage](21-Ontology.Principles#architecture-vendor-lock-in-leakage), [Security Theater](21-Ontology.Principles#architecture-security-theater), [Authorization Scattering](21-Ontology.Principles#architecture-authorization-scattering), [Architecture Astronaut](21-Ontology.Principles#architecture-architecture-astronaut), [Prompt Sprawl](21-Ontology.Principles#architecture-prompt-sprawl), [Ungrounded Content](21-Ontology.Principles#architecture-ungrounded-content), [Model Version Ambiguity](21-Ontology.Principles#architecture-model-version-ambiguity)

### modularity

Details

Contracts
[Abstraction Boundary Principle](23-Ontology.Algorithms#algorithms-abstraction-boundary-principle), [Adaptive Phase Boundary](23-Ontology.Algorithms#algorithms-adaptive-phase-boundary), [Agent Document Responsibility](23-Ontology.Algorithms#algorithms-agent-document-responsibility), [Agent Sequence Definition](23-Ontology.Algorithms#algorithms-agent-sequence-definition), [Anti-Pattern Propagation Kernel](23-Ontology.Algorithms#algorithms-anti-pattern-propagation-kernel), [Architectural Contract Algebra](23-Ontology.Algorithms#algorithms-architectural-contract-algebra), [Architectural Style Boundary](23-Ontology.Algorithms#algorithms-architectural-style-boundary), [<Architecture Anti-Pattern>](23-Ontology.Algorithms#algorithms-architecture-anti-pattern), [Architecture Compliance Targeting](23-Ontology.Algorithms#algorithms-architecture-compliance-targeting), [Assembly Composition](23-Ontology.Algorithms#algorithms-assembly-composition), [Base-Class Candidate Selection](23-Ontology.Algorithms#algorithms-base-class-candidate-selection), [Base Schematic Composition](23-Ontology.Algorithms#algorithms-base-schematic-composition), [Canonical Data](23-Ontology.Algorithms#algorithms-canonical-data), [Cascade Layer Partition](23-Ontology.Algorithms#algorithms-cascade-layer-partition), [Centralized Reference Resolver](23-Ontology.Algorithms#algorithms-centralized-reference-resolver), [Comment Normalization Remediation](23-Ontology.Algorithms#algorithms-comment-normalization-remediation), [Concrete-vs-Abstract Responsibility Split](23-Ontology.Algorithms#algorithms-concrete-vs-abstract-responsibility-split), [Construction Boundary](23-Ontology.Algorithms#algorithms-construction-boundary), [Consumer Config SSOT](23-Ontology.Algorithms#algorithms-consumer-config-ssot), [Container Ladder](23-Ontology.Algorithms#algorithms-container-ladder), [Container Reshape](23-Ontology.Algorithms#algorithms-container-reshape), [Correctness Verification](23-Ontology.Algorithms#algorithms-correctness-verification), [Coupling Control](23-Ontology.Algorithms#algorithms-coupling-control), [Custom-Rule Derivation](23-Ontology.Algorithms#algorithms-custom-rule-derivation), [Defensive String Normalization](23-Ontology.Algorithms#algorithms-defensive-string-normalization), [Delta Capture](23-Ontology.Algorithms#algorithms-delta-capture), [Document Truth Alignment](23-Ontology.Algorithms#algorithms-document-truth-alignment), [DOM Factory Remediation](23-Ontology.Algorithms#algorithms-dom-factory-remediation), [Domain Boundary](23-Ontology.Algorithms#algorithms-domain-boundary), [Entry Point Migration](23-Ontology.Algorithms#algorithms-entry-point-migration), [Error Boundary](23-Ontology.Algorithms#algorithms-error-boundary), [Export Triage Ladder](23-Ontology.Algorithms#algorithms-export-triage-ladder), [Extension Interface Discovery](23-Ontology.Algorithms#algorithms-extension-interface-discovery), [File Limit Remediation](23-Ontology.Algorithms#algorithms-file-limit-remediation), [Fractal Scale Duplication](23-Ontology.Algorithms#algorithms-fractal-scale-duplication), [Governed Construction Boundary](23-Ontology.Algorithms#algorithms-governed-construction-boundary), [Handoff Signal](23-Ontology.Algorithms#algorithms-handoff-signal), [Import Boundary Remediation](23-Ontology.Algorithms#algorithms-import-boundary-remediation), [Intentional Static Separation](23-Ontology.Algorithms#algorithms-intentional-static-separation), [Manifest-Driven Documentation](23-Ontology.Algorithms#algorithms-manifest-driven-documentation), [Modular Boundary Compliance](23-Ontology.Algorithms#algorithms-modular-boundary-compliance), [Observability and Auditability](23-Ontology.Algorithms#algorithms-observability-and-auditability), [PAG Node Decomposition](23-Ontology.Algorithms#algorithms-pag-node-decomposition), [PAG Handoff Gate](23-Ontology.Algorithms#algorithms-pag-validation-gate), [Path Role Walk](23-Ontology.Algorithms#algorithms-path-role-walk), [<Pattern Distillation Concern>](23-Ontology.Algorithms#algorithms-pattern-distillation-concern), [Pattern Distillation History](23-Ontology.Algorithms#algorithms-pattern-distillation-history), [Pattern Distiller Kernel](23-Ontology.Algorithms#algorithms-pattern-distiller-kernel), [Phase Validation Requirement](23-Ontology.Algorithms#algorithms-phase-validation-requirement), [Planning Stage](23-Ontology.Algorithms#algorithms-planning-stage), [Profile Compose](23-Ontology.Algorithms#algorithms-profile-compose), [RAG Knowledge Boundary](23-Ontology.Algorithms#algorithms-rag-knowledge-boundary), [Relational Graph Duplication](23-Ontology.Algorithms#algorithms-relational-graph-duplication), [Responsibility Boundary](23-Ontology.Algorithms#algorithms-responsibility-boundary), [Rollback-Centered Execution](23-Ontology.Algorithms#algorithms-rollback-centered-execution), [Runtime-Agnostic Adapter Boundary](23-Ontology.Algorithms#algorithms-runtime-agnostic-adapter-boundary), [Runtime-Neutral Automation Boundary](23-Ontology.Algorithms#algorithms-runtime-neutral-automation-boundary), [Scope Extraction](23-Ontology.Algorithms#algorithms-scope-extraction), [Semantic Domain Partitioning](23-Ontology.Algorithms#algorithms-semantic-domain-partitioning), [Semantic Operation Boundary](23-Ontology.Algorithms#algorithms-semantic-operation-boundary), [State and Transaction Safety](23-Ontology.Algorithms#algorithms-state-and-transaction-safety), [Structural Mediation](23-Ontology.Algorithms#algorithms-structural-mediation), [Task Atomization](23-Ontology.Algorithms#algorithms-task-atomization), [<Taxonomy Concern>](23-Ontology.Algorithms#algorithms-taxonomy-concern), [Taxonomy Kernel](23-Ontology.Algorithms#algorithms-taxonomy-kernel), [Transaction Boundary](23-Ontology.Algorithms#algorithms-transaction-boundary), [Trust Anchor Declaration](23-Ontology.Algorithms#algorithms-trust-anchor-declaration), [Universal Architectural Concern Template](23-Ontology.Algorithms#algorithms-universal-architectural-concern-template), [Validation Strategy Composition](23-Ontology.Algorithms#algorithms-validation-strategy-composition)

Principles
[Big Ball of Mud](21-Ontology.Principles#architecture-big-ball-of-mud), [God Object](21-Ontology.Principles#architecture-god-object), [Concrete Coupling](21-Ontology.Principles#architecture-concrete-coupling), [Shared Mutable State](21-Ontology.Principles#architecture-shared-mutable-state), [Boundary Leakage](21-Ontology.Principles#architecture-boundary-leakage), [Distributed Monolith](21-Ontology.Principles#architecture-distributed-monolith), [Shotgun Surgery](21-Ontology.Principles#architecture-shotgun-surgery), [Divergent Change](21-Ontology.Principles#architecture-divergent-change), [Feature Envy](21-Ontology.Principles#architecture-feature-envy), [Inappropriate Intimacy](21-Ontology.Principles#architecture-inappropriate-intimacy), [Middle Man](21-Ontology.Principles#architecture-middle-man), [Long Parameter List](21-Ontology.Principles#architecture-long-parameter-list), [Premature Abstraction](21-Ontology.Principles#architecture-premature-abstraction), [Temporal Coupling](21-Ontology.Principles#architecture-temporal-coupling), [Anemic Domain Model](21-Ontology.Principles#architecture-anemic-domain-model), [Utility Dump](21-Ontology.Principles#architecture-utility-dump), [Vendor Lock-In Leakage](21-Ontology.Principles#architecture-vendor-lock-in-leakage), [Circular Dependency](21-Ontology.Principles#architecture-circular-dependency), [Synchronous Chain Trap](21-Ontology.Principles#architecture-synchronous-chain-trap), [Chatty Interface](21-Ontology.Principles#architecture-chatty-interface), [Secret Sprawl](21-Ontology.Principles#architecture-secret-sprawl)

### object creation

Details

Contracts
[Advanced Tool Escalation](23-Ontology.Algorithms#algorithms-advanced-tool-escalation), [Codebase Pattern Enforcement](23-Ontology.Algorithms#algorithms-codebase-pattern-enforcement), [Compilation Stage](23-Ontology.Algorithms#algorithms-compilation-stage), [Construction Boundary](23-Ontology.Algorithms#algorithms-construction-boundary), [CSS Type-Cascade Kernel](23-Ontology.Algorithms#algorithms-css-type-cascade-concern), [DOM Factory Remediation](23-Ontology.Algorithms#algorithms-dom-factory-remediation), [Governed Construction Boundary](23-Ontology.Algorithms#algorithms-governed-construction-boundary), [Layer Fitness Enforcement](23-Ontology.Algorithms#algorithms-layer-fitness-enforcement)

Principles
[Long Parameter List](21-Ontology.Principles#architecture-long-parameter-list), [Factory Pattern](21-Ontology.Principles#architecture-factory-pattern), [Prototype Pattern](21-Ontology.Principles#architecture-prototype-pattern), [Singleton Pattern](21-Ontology.Principles#architecture-singleton-pattern)

### observability traceability

Details

Contracts
[Alignment Cadence](23-Ontology.Algorithms#algorithms-alignment-cadence), [<Architecture Anti-Pattern>](23-Ontology.Algorithms#algorithms-architecture-anti-pattern), [<Automation Concern>](23-Ontology.Algorithms#algorithms-automation-concern), [Causality Ordering](23-Ontology.Algorithms#algorithms-causality-ordering), [Checklist Output Rendering](23-Ontology.Algorithms#algorithms-checklist-output-rendering), [Console Usage Remediation](23-Ontology.Algorithms#algorithms-console-usage-remediation), [Convergence Walk](23-Ontology.Algorithms#algorithms-convergence-walk), [Discovery Verification](23-Ontology.Algorithms#algorithms-discovery-verification), [Dynamic Extension Architecture](23-Ontology.Algorithms#algorithms-dynamic-extension-architecture), [Event and Messaging Consistency](23-Ontology.Algorithms#algorithms-event-and-messaging-consistency), [Evidence-Gated Claim Verification](23-Ontology.Algorithms#algorithms-evidence-gated-claim-verification), [Evidence Grounding Validation](23-Ontology.Algorithms#algorithms-evidence-grounding-validation), [Extension Point](23-Ontology.Algorithms#algorithms-extension-point), [Model Lifecycle Governance](23-Ontology.Algorithms#algorithms-model-lifecycle-governance), [Non-Destructive Domain Investigation](23-Ontology.Algorithms#algorithms-non-destructive-domain-investigation), [Observability and Auditability](23-Ontology.Algorithms#algorithms-observability-and-auditability), [Observability Trace](23-Ontology.Algorithms#algorithms-observability-trace), [Plan Phase Verification](23-Ontology.Algorithms#algorithms-plan-phase-verification), [Recovery Deployment](23-Ontology.Algorithms#algorithms-recovery-deployment), [Structured Observability Context](23-Ontology.Algorithms#algorithms-structured-observability-context), [Taxonomy Ledger](23-Ontology.Algorithms#algorithms-taxonomy-ledger), [Universal Architectural Concern Template](23-Ontology.Algorithms#algorithms-universal-architectural-concern-template), [Validation Suite Battery](23-Ontology.Algorithms#algorithms-validation-suite-battery), [Versioned Turn Provenance](23-Ontology.Algorithms#algorithms-versioned-turn-provenance), [Violation Detection](23-Ontology.Algorithms#algorithms-violation-detection), [Workflow Coordination Sequence](23-Ontology.Algorithms#algorithms-workflow-coordination-sequence)

Principles
[Observability Noise](21-Ontology.Principles#architecture-observability-noise), [Mock Mirage](21-Ontology.Principles#architecture-mock-mirage)

### performance scaling

Details

Contracts
[Adaptive Phase Boundary](23-Ontology.Algorithms#algorithms-adaptive-phase-boundary), [<Automation Concern>](23-Ontology.Algorithms#algorithms-automation-concern), [Automation Kernel](23-Ontology.Algorithms#algorithms-automation-kernel), [Automation Session Report](23-Ontology.Algorithms#algorithms-automation-session-report), [Breaking Point Calculation](23-Ontology.Algorithms#algorithms-breaking-point-calculation), [Cross-Cutting Surface Coverage](23-Ontology.Algorithms#algorithms-cross-cutting-surface-coverage), [Knowledge Capture](23-Ontology.Algorithms#algorithms-knowledge-capture), [Measured-vs-Estimated Validation](23-Ontology.Algorithms#algorithms-measured-vs-estimated-validation), [Performance and Scalability](23-Ontology.Algorithms#algorithms-performance-and-scalability), [Performance-Aware Discovery Design](23-Ontology.Algorithms#algorithms-performance-aware-discovery-design), [Performance Scaling](23-Ontology.Algorithms#algorithms-performance-scaling), [Scalability Projection](23-Ontology.Algorithms#algorithms-scalability-projection), [Semantic Domain Partitioning](23-Ontology.Algorithms#algorithms-semantic-domain-partitioning), [Token Source-of-Truth](23-Ontology.Algorithms#algorithms-token-source-of-truth)

Principles
[Feature-Only Design](21-Ontology.Principles#architecture-feature-only-design)

### resilience recovery

Details

Contracts
[Agent Workflow File Modification Recovery](23-Ontology.Algorithms#algorithms-agent-workflow-file-modification-recovery), [<Automation Concern>](23-Ontology.Algorithms#algorithms-automation-concern), [Automation Kernel](23-Ontology.Algorithms#algorithms-automation-kernel), [Boundary Reconciliation](23-Ontology.Algorithms#algorithms-boundary-reconciliation), [Bounded Cascade Termination](23-Ontology.Algorithms#algorithms-bounded-cascade-termination), [Bounded Repair Loop](23-Ontology.Algorithms#algorithms-bounded-repair-loop), [Cache Correctness](23-Ontology.Algorithms#algorithms-cache-correctness), [Capability Degradation](23-Ontology.Algorithms#algorithms-capability-degradation), [Centralized Reference Resolver](23-Ontology.Algorithms#algorithms-centralized-reference-resolver), [Cross-Cutting Surface Coverage](23-Ontology.Algorithms#algorithms-cross-cutting-surface-coverage), [Dynamic Extension Architecture](23-Ontology.Algorithms#algorithms-dynamic-extension-architecture), [Error Boundary](23-Ontology.Algorithms#algorithms-error-boundary), [Event and Messaging Consistency](23-Ontology.Algorithms#algorithms-event-and-messaging-consistency), [Explicit Termination](23-Ontology.Algorithms#algorithms-explicit-termination), [File Modification Recovery](23-Ontology.Algorithms#algorithms-file-modification-recovery), [Governed Autonomous Plan Loop](23-Ontology.Algorithms#algorithms-governed-autonomous-plan-loop), [Idempotent Side Effect](23-Ontology.Algorithms#algorithms-idempotent-side-effect), [Manual Fallback Preservation](23-Ontology.Algorithms#algorithms-manual-fallback-preservation), [Orchestrator Action](23-Ontology.Algorithms#algorithms-orchestrator-action), [Persistence Fork](23-Ontology.Algorithms#algorithms-persistence-fork), [Recovery Deployment](23-Ontology.Algorithms#algorithms-recovery-deployment), [Repair Stage](23-Ontology.Algorithms#algorithms-repair-stage), [Resilience Control](23-Ontology.Algorithms#algorithms-resilience-control), [Resilience Policy](23-Ontology.Algorithms#algorithms-resilience-policy), [Rollback-Centered Execution](23-Ontology.Algorithms#algorithms-rollback-centered-execution), [Severity Failure Routing](23-Ontology.Algorithms#algorithms-severity-failure-routing), [State and Transaction Safety](23-Ontology.Algorithms#algorithms-state-and-transaction-safety), [Static-to-Dynamic Readiness](23-Ontology.Algorithms#algorithms-static-to-dynamic-readiness), [Streaming Dataflow](23-Ontology.Algorithms#algorithms-streaming-dataflow), [Workflow Creation Kernel](23-Ontology.Algorithms#algorithms-workflow-creation-kernel), [Workflow Principles Mapping](23-Ontology.Algorithms#algorithms-workflow-principles-mapping), [Workflow Recovery Loop](23-Ontology.Algorithms#algorithms-workflow-recovery-loop)

Principles
[Retry Storm](21-Ontology.Principles#architecture-retry-storm), [Timeout Omission](21-Ontology.Principles#architecture-timeout-omission), [Missing Backpressure](21-Ontology.Principles#architecture-missing-backpressure), [Log-as-Control-Flow](21-Ontology.Principles#architecture-log-as-control-flow), [Manual Runbook Dependency](21-Ontology.Principles#architecture-manual-runbook-dependency)

### runtime extensibility

Details

Contracts
[Agent Creator Kernel](23-Ontology.Algorithms#algorithms-agent-creator-kernel), [<Agent Generation Concern>](23-Ontology.Algorithms#algorithms-agent-generation-concern), [Algorithmic Embodiment Validation](23-Ontology.Algorithms#algorithms-algorithmic-embodiment-validation), [<Automation Concern>](23-Ontology.Algorithms#algorithms-automation-concern), [Automation Kernel](23-Ontology.Algorithms#algorithms-automation-kernel), [Automation Opportunity Detection](23-Ontology.Algorithms#algorithms-automation-opportunity-detection), [Automation Session Report](23-Ontology.Algorithms#algorithms-automation-session-report), [Cache Invalidation Strategy](23-Ontology.Algorithms#algorithms-cache-invalidation-strategy), [<Centralization Concern>](23-Ontology.Algorithms#algorithms-centralization-concern), [Centralization Kernel](23-Ontology.Algorithms#algorithms-centralization-kernel), [Checklist Creation Kernel](23-Ontology.Algorithms#algorithms-checklist-creation-kernel), [<Checklist Governance Concern>](23-Ontology.Algorithms#algorithms-checklist-governance-concern), [Compliance Gap](23-Ontology.Algorithms#algorithms-compliance-gap), [Composed Turn Contract](23-Ontology.Algorithms#algorithms-composed-turn-contract), [Context Forking Configuration](23-Ontology.Algorithms#algorithms-context-forking-configuration), [Context Initialization](23-Ontology.Algorithms#algorithms-context-initialization), [Convention Strength Analysis](23-Ontology.Algorithms#algorithms-convention-strength-analysis), [Correctness Verification](23-Ontology.Algorithms#algorithms-correctness-verification), [Detection Registry](23-Ontology.Algorithms#algorithms-detection-registry), [DSL Compliance Loading](23-Ontology.Algorithms#algorithms-dsl-compliance-loading), [Dynamic Discovery Pattern Generation](23-Ontology.Algorithms#algorithms-dynamic-discovery-pattern-generation), [Dynamic Extension Architecture](23-Ontology.Algorithms#algorithms-dynamic-extension-architecture), [Dynamic Failure Isolation](23-Ontology.Algorithms#algorithms-dynamic-failure-isolation), [Enforcement Gate](23-Ontology.Algorithms#algorithms-enforcement-gate), [Entry Point Migration](23-Ontology.Algorithms#algorithms-entry-point-migration), [Evidence-Before-Generation](23-Ontology.Algorithms#algorithms-evidence-before-generation), [Extension Interface Discovery](23-Ontology.Algorithms#algorithms-extension-interface-discovery), [Extension Point](23-Ontology.Algorithms#algorithms-extension-point), [Governed Autonomous Plan Loop](23-Ontology.Algorithms#algorithms-governed-autonomous-plan-loop), [Hybrid Workflow Orchestration](23-Ontology.Algorithms#algorithms-hybrid-workflow-orchestration), [Intentional Static Separation](23-Ontology.Algorithms#algorithms-intentional-static-separation), [Iterative Variation Discovery](23-Ontology.Algorithms#algorithms-iterative-variation-discovery), [Knowledge Documentation Relevance](23-Ontology.Algorithms#algorithms-knowledge-documentation-relevance), [Measured-vs-Estimated Validation](23-Ontology.Algorithms#algorithms-measured-vs-estimated-validation), [Migration Action Mapping](23-Ontology.Algorithms#algorithms-migration-action-mapping), [<Mode-Driven Response Schema>](23-Ontology.Algorithms#algorithms-mode-driven-response-schema), [Non-Destructive Domain Investigation](23-Ontology.Algorithms#algorithms-non-destructive-domain-investigation), [PAG Semantic Operation](23-Ontology.Algorithms#algorithms-pag-tool-invocation), [Pattern Classification](23-Ontology.Algorithms#algorithms-pattern-classification), [Pattern Distillation Completion Truthfulness](23-Ontology.Algorithms#algorithms-pattern-distillation-completion-truthfulness), [Pattern Distiller Kernel](23-Ontology.Algorithms#algorithms-pattern-distiller-kernel), [Performance-Aware Discovery Design](23-Ontology.Algorithms#algorithms-performance-aware-discovery-design), [Phase-Separated Execution](23-Ontology.Algorithms#algorithms-phase-separated-execution), [Protocol Semantic Selection](23-Ontology.Algorithms#algorithms-protocol-semantic-selection), [Registry Baseline](23-Ontology.Algorithms#algorithms-registry-baseline), [Registry Regeneration](23-Ontology.Algorithms#algorithms-registry-regeneration), [Ripple Chain Analysis](23-Ontology.Algorithms#algorithms-ripple-chain-analysis), [Runtime Discovery](23-Ontology.Algorithms#algorithms-runtime-discovery), [Runtime Extensibility](23-Ontology.Algorithms#algorithms-runtime-extensibility), [Runtime-Neutral Automation Boundary](23-Ontology.Algorithms#algorithms-runtime-neutral-automation-boundary), [Scalability Projection](23-Ontology.Algorithms#algorithms-scalability-projection), [Self-Description and Discovery](23-Ontology.Algorithms#algorithms-self-description-and-discovery), [Skeptical Context Acquisition](23-Ontology.Algorithms#algorithms-skeptical-context-acquisition), [Static-to-Dynamic Readiness](23-Ontology.Algorithms#algorithms-static-to-dynamic-readiness), [Validator Coverage](23-Ontology.Algorithms#algorithms-validator-coverage), [Verification Fitness](23-Ontology.Algorithms#algorithms-verification-fitness), [Workflow Creation Kernel](23-Ontology.Algorithms#algorithms-workflow-creation-kernel), [<Workflow Orchestration Concern>](23-Ontology.Algorithms#algorithms-workflow-orchestration-concern), [Workflow Validation Gate](23-Ontology.Algorithms#algorithms-workflow-validation-gate), [Workspace Configuration Discovery](23-Ontology.Algorithms#algorithms-workspace-configuration-discovery)

Principles
[Opaque Runtime Behavior](21-Ontology.Principles#architecture-opaque-runtime-behavior), [Speculative Generality](21-Ontology.Principles#architecture-speculative-generality)

### security governance

Details

Contracts
[Architectural Contract Kernel](23-Ontology.Algorithms#algorithms-architectural-contract-kernel), [Architecture Catalog Compiler](23-Ontology.Algorithms#algorithms-architecture-catalog-compiler), [Architecture Evolution Governance](23-Ontology.Algorithms#algorithms-architecture-evolution-governance), [Checklist Creation Kernel](23-Ontology.Algorithms#algorithms-checklist-creation-kernel), [<Checklist Governance Concern>](23-Ontology.Algorithms#algorithms-checklist-governance-concern), [Conflict and Tension Resolution](23-Ontology.Algorithms#algorithms-conflict-and-tension-resolution), [Control Plane](23-Ontology.Algorithms#algorithms-control-plane), [Control Plane Coordination](23-Ontology.Algorithms#algorithms-control-plane-coordination), [Cross-Cutting Surface Coverage](23-Ontology.Algorithms#algorithms-cross-cutting-surface-coverage), [Developer Decision Gate](23-Ontology.Algorithms#algorithms-developer-decision-gate), [Error Boundary](23-Ontology.Algorithms#algorithms-error-boundary), [Governed Autonomous Plan Loop](23-Ontology.Algorithms#algorithms-governed-autonomous-plan-loop), [<Governed Plan Concern>](23-Ontology.Algorithms#algorithms-governed-plan-concern), [Loop-Owned Mode Selection](23-Ontology.Algorithms#algorithms-loop-owned-mode-selection), [Master Architecture Governance Kernel](23-Ontology.Algorithms#algorithms-master-architecture-governance-kernel), [<Mode-Driven Response Schema>](23-Ontology.Algorithms#algorithms-mode-driven-response-schema), [Model Lifecycle Governance](23-Ontology.Algorithms#algorithms-model-lifecycle-governance), [PAG Invariant Record](23-Ontology.Algorithms#algorithms-pag-constraint-boundary), [Phase Close Gate](23-Ontology.Algorithms#algorithms-phase-close-gate), [Plan Phase Verification](23-Ontology.Algorithms#algorithms-plan-phase-verification), [Quality-Engine Kernel](23-Ontology.Algorithms#algorithms-quality-engine-concern), [Quality Governance Loop](23-Ontology.Algorithms#algorithms-quality-governance-loop), [Recursion Control](23-Ontology.Algorithms#algorithms-recursion-control), [Security Governance](23-Ontology.Algorithms#algorithms-security-governance), [Security Policy](23-Ontology.Algorithms#algorithms-security-policy), [Severity Policy](23-Ontology.Algorithms#algorithms-severity-policy), [Trust Anchor](23-Ontology.Algorithms#algorithms-trust-anchor), [Version Provenance](23-Ontology.Algorithms#algorithms-version-provenance)

Principles
[Schema Drift](21-Ontology.Principles#architecture-schema-drift), [Manual-Only Governance](21-Ontology.Principles#architecture-manual-only-governance), [Fat Controller](21-Ontology.Principles#architecture-fat-controller), [Cache Poisoning by Design](21-Ontology.Principles#architecture-cache-poisoning-by-design), [Security Theater](21-Ontology.Principles#architecture-security-theater), [Authorization Scattering](21-Ontology.Principles#architecture-authorization-scattering), [Secret Sprawl](21-Ontology.Principles#architecture-secret-sprawl), [Feature-Only Design](21-Ontology.Principles#architecture-feature-only-design)

### semantic consistency

Details

Contracts
[Additive Debt Gate](23-Ontology.Algorithms#algorithms-additive-debt-gate), [Agent Document Responsibility](23-Ontology.Algorithms#algorithms-agent-document-responsibility), [Anomaly Outlier Detection](23-Ontology.Algorithms#algorithms-anomaly-outlier-detection), [Anti-Pattern Classification](23-Ontology.Algorithms#algorithms-anti-pattern-classification), [Anti-Pattern Elimination Verification](23-Ontology.Algorithms#algorithms-anti-pattern-elimination-verification), [Anti-Pattern Propagation Kernel](23-Ontology.Algorithms#algorithms-anti-pattern-propagation-kernel), [Architecture Compliance Targeting](23-Ontology.Algorithms#algorithms-architecture-compliance-targeting), [Automation Opportunity Detection](23-Ontology.Algorithms#algorithms-automation-opportunity-detection), [Base-Class Candidate Selection](23-Ontology.Algorithms#algorithms-base-class-candidate-selection), [Base-Class Compliance Remediation](23-Ontology.Algorithms#algorithms-base-class-compliance-remediation), [Behavioral Inconsistency](23-Ontology.Algorithms#algorithms-behavioral-inconsistency), [Behavioral Signature Extraction](23-Ontology.Algorithms#algorithms-behavioral-signature-extraction), [Cache Invalidation Strategy](23-Ontology.Algorithms#algorithms-cache-invalidation-strategy), [Canonical Config Resolution](23-Ontology.Algorithms#algorithms-canonical-config-resolution), [Canonical Data](23-Ontology.Algorithms#algorithms-canonical-data), [Canonical Semantics](23-Ontology.Algorithms#algorithms-canonical-semantics), [Canonical Variation Selection](23-Ontology.Algorithms#algorithms-canonical-variation-selection), [Capability Disclosure](23-Ontology.Algorithms#algorithms-capability-disclosure), [Causal Wiring Duplication](23-Ontology.Algorithms#algorithms-causal-wiring-duplication), [<Centralization Concern>](23-Ontology.Algorithms#algorithms-centralization-concern), [Centralization Kernel](23-Ontology.Algorithms#algorithms-centralization-kernel), [Centralization Report](23-Ontology.Algorithms#algorithms-centralization-report), [Centralized Reference Resolver](23-Ontology.Algorithms#algorithms-centralized-reference-resolver), [Comment Normalization Remediation](23-Ontology.Algorithms#algorithms-comment-normalization-remediation), [Completion Truthfulness](23-Ontology.Algorithms#algorithms-completion-truthfulness), [Composed Turn Contract](23-Ontology.Algorithms#algorithms-composed-turn-contract), [Conceptual Duplication Detection](23-Ontology.Algorithms#algorithms-conceptual-duplication-detection), [Concern Classification](23-Ontology.Algorithms#algorithms-concern-classification), [Console Usage Remediation](23-Ontology.Algorithms#algorithms-console-usage-remediation), [Container Ladder](23-Ontology.Algorithms#algorithms-container-ladder), [Control Plane](23-Ontology.Algorithms#algorithms-control-plane), [Control Plane Coordination](23-Ontology.Algorithms#algorithms-control-plane-coordination), [Creation History Collision](23-Ontology.Algorithms#algorithms-creation-history-collision), [Cross-Class Pattern Detection](23-Ontology.Algorithms#algorithms-cross-class-pattern-detection), [Custom Type Registration](23-Ontology.Algorithms#algorithms-custom-type-registration), [Defensive String Normalization](23-Ontology.Algorithms#algorithms-defensive-string-normalization), [Dialect Resolution](23-Ontology.Algorithms#algorithms-dialect-resolution), [Distillation Metrics](23-Ontology.Algorithms#algorithms-distillation-metrics), [Domain Boundary](23-Ontology.Algorithms#algorithms-domain-boundary), [Domain Cache Validation](23-Ontology.Algorithms#algorithms-domain-cache-validation), [Duplicate Disposition Walk](23-Ontology.Algorithms#algorithms-duplicate-disposition-walk), [Entry Point Migration](23-Ontology.Algorithms#algorithms-entry-point-migration), [Existing Pattern Extraction](23-Ontology.Algorithms#algorithms-existing-pattern-extraction), [Existing Solution Conflict](23-Ontology.Algorithms#algorithms-existing-solution-conflict), [Idempotent Side Effect](23-Ontology.Algorithms#algorithms-idempotent-side-effect), [Intent & Directionality Normalization](23-Ontology.Algorithms#algorithms-intent-directionality-normalization), [Interface Contract](23-Ontology.Algorithms#algorithms-interface-contract), [Iterative Variation Discovery](23-Ontology.Algorithms#algorithms-iterative-variation-discovery), [Measurement Normalization](23-Ontology.Algorithms#algorithms-measurement-normalization), [<Mode-Driven Response Schema>](23-Ontology.Algorithms#algorithms-mode-driven-response-schema), [Name Projection](23-Ontology.Algorithms#algorithms-name-projection), [PAG Ambiguity Reduction](23-Ontology.Algorithms#algorithms-pag-ambiguity-reduction), [PAG Document Declaration](23-Ontology.Algorithms#algorithms-pag-document-declaration), [<PAG Instruction Concern>](23-Ontology.Algorithms#algorithms-pag-instruction-concern), [PAG Keyword Ontology](23-Ontology.Algorithms#algorithms-pag-keyword-ontology), [Path Role Walk](23-Ontology.Algorithms#algorithms-path-role-walk), [Pattern Classification](23-Ontology.Algorithms#algorithms-pattern-classification), [Pattern Distillation Completion Truthfulness](23-Ontology.Algorithms#algorithms-pattern-distillation-completion-truthfulness), [<Pattern Distillation Concern>](23-Ontology.Algorithms#algorithms-pattern-distillation-concern), [Pattern Distiller Kernel](23-Ontology.Algorithms#algorithms-pattern-distiller-kernel), [Pattern-Specific Validation](23-Ontology.Algorithms#algorithms-pattern-specific-validation), [Persistence Fork](23-Ontology.Algorithms#algorithms-persistence-fork), [Portable Contract Composition](23-Ontology.Algorithms#algorithms-portable-contract-composition), [Protocol Semantic Selection](23-Ontology.Algorithms#algorithms-protocol-semantic-selection), [Quality-Engine Kernel](23-Ontology.Algorithms#algorithms-quality-engine-concern), [Quality Governance Loop](23-Ontology.Algorithms#algorithms-quality-governance-loop), [Refactor Intent Classification](23-Ontology.Algorithms#algorithms-refactor-intent-classification), [Replacement Refactor](23-Ontology.Algorithms#algorithms-replacement-refactor), [Runtime-Agnostic Adapter Boundary](23-Ontology.Algorithms#algorithms-runtime-agnostic-adapter-boundary), [Runtime-Neutral Automation Boundary](23-Ontology.Algorithms#algorithms-runtime-neutral-automation-boundary), [Seed Composition](23-Ontology.Algorithms#algorithms-seed-composition), [Semantic Compliance Validation](23-Ontology.Algorithms#algorithms-semantic-compliance-validation), [Semantic Debt Policy](23-Ontology.Algorithms#algorithms-semantic-debt-policy), [Semantic Domain Partitioning](23-Ontology.Algorithms#algorithms-semantic-domain-partitioning), [Semantic Operation Boundary](23-Ontology.Algorithms#algorithms-semantic-operation-boundary), [Sequential Chain Duplication](23-Ontology.Algorithms#algorithms-sequential-chain-duplication), [Shared Document Workspace](23-Ontology.Algorithms#algorithms-shared-document-workspace), [Stage Ordering](23-Ontology.Algorithms#algorithms-stage-ordering), [Streaming Dataflow](23-Ontology.Algorithms#algorithms-streaming-dataflow), [Surface Grid Walk](23-Ontology.Algorithms#algorithms-surface-grid-walk), [Taxonomy Completion](23-Ontology.Algorithms#algorithms-taxonomy-completion), [<Taxonomy Concern>](23-Ontology.Algorithms#algorithms-taxonomy-concern), [Taxonomy Jurisdiction](23-Ontology.Algorithms#algorithms-taxonomy-jurisdiction), [Taxonomy Kernel](23-Ontology.Algorithms#algorithms-taxonomy-kernel), [Template Method Lifecycle](23-Ontology.Algorithms#algorithms-template-method-lifecycle), [Temporal Coupling Detection](23-Ontology.Algorithms#algorithms-temporal-coupling-detection), [<Test Coverage Concern>](23-Ontology.Algorithms#algorithms-test-coverage-concern), [Test Coverage Kernel](23-Ontology.Algorithms#algorithms-test-coverage-kernel), [Token Source-of-Truth](23-Ontology.Algorithms#algorithms-token-source-of-truth), [Transaction Boundary](23-Ontology.Algorithms#algorithms-transaction-boundary), [Type-Migration Centralization](23-Ontology.Algorithms#algorithms-type-migration-centralization), [Validation Stage](23-Ontology.Algorithms#algorithms-validation-stage), [Violation Classification](23-Ontology.Algorithms#algorithms-violation-classification), [Vocabulary Admission Gate](23-Ontology.Algorithms#algorithms-vocabulary-admission-gate), [Workflow Coordination Sequence](23-Ontology.Algorithms#algorithms-workflow-coordination-sequence), [Workspace Configuration Discovery](23-Ontology.Algorithms#algorithms-workspace-configuration-discovery), [Zero-Duplication Verification](23-Ontology.Algorithms#algorithms-zero-duplication-verification)

Principles
[God Object](21-Ontology.Principles#architecture-god-object), [Hardcoded Configuration](21-Ontology.Principles#architecture-hardcoded-configuration), [Null Semantics Drift](21-Ontology.Principles#architecture-null-semantics-drift), [Anemic Domain Model](21-Ontology.Principles#architecture-anemic-domain-model), [Flaky Test Normalization](21-Ontology.Principles#architecture-flaky-test-normalization)

### state transaction

Details

Contracts
[Agent Workflow File Modification Recovery](23-Ontology.Algorithms#algorithms-agent-workflow-file-modification-recovery), [Atomic Refactor Phase](23-Ontology.Algorithms#algorithms-atomic-refactor-phase), [Automation Operation Mode](23-Ontology.Algorithms#algorithms-automation-operation-mode), [Context Forking Configuration](23-Ontology.Algorithms#algorithms-context-forking-configuration), [Custom-Rule Derivation](23-Ontology.Algorithms#algorithms-custom-rule-derivation), [Early Success Exit](23-Ontology.Algorithms#algorithms-early-success-exit), [Event and Messaging Consistency](23-Ontology.Algorithms#algorithms-event-and-messaging-consistency), [File Modification Recovery](23-Ontology.Algorithms#algorithms-file-modification-recovery), [Governed Autonomous Plan Loop](23-Ontology.Algorithms#algorithms-governed-autonomous-plan-loop), [<Governed Plan Concern>](23-Ontology.Algorithms#algorithms-governed-plan-concern), [Hybrid Workflow Orchestration](23-Ontology.Algorithms#algorithms-hybrid-workflow-orchestration), [Idempotent Merge](23-Ontology.Algorithms#algorithms-idempotent-merge), [Idempotent Side Effect](23-Ontology.Algorithms#algorithms-idempotent-side-effect), [Invocation Join](23-Ontology.Algorithms#algorithms-invocation-join), [<Living Accumulation Concern>](23-Ontology.Algorithms#algorithms-living-accumulation-concern), [Living Plan State](23-Ontology.Algorithms#algorithms-living-plan-state), [Loop-Owned Mode Selection](23-Ontology.Algorithms#algorithms-loop-owned-mode-selection), [Non-Destructive Domain Investigation](23-Ontology.Algorithms#algorithms-non-destructive-domain-investigation), [Operation Mode Gating](23-Ontology.Algorithms#algorithms-operation-mode-gating), [Orchestrator Action](23-Ontology.Algorithms#algorithms-orchestrator-action), [<Pattern Distillation Concern>](23-Ontology.Algorithms#algorithms-pattern-distillation-concern), [Phase Close Gate](23-Ontology.Algorithms#algorithms-phase-close-gate), [Phase-Separated Execution](23-Ontology.Algorithms#algorithms-phase-separated-execution), [Replacement Safety](23-Ontology.Algorithms#algorithms-replacement-safety), [Resilience Policy](23-Ontology.Algorithms#algorithms-resilience-policy), [Rollback-Centered Execution](23-Ontology.Algorithms#algorithms-rollback-centered-execution), [Sequential Agent Execution](23-Ontology.Algorithms#algorithms-sequential-agent-execution), [State and Transaction Safety](23-Ontology.Algorithms#algorithms-state-and-transaction-safety), [Transaction Boundary](23-Ontology.Algorithms#algorithms-transaction-boundary), [Versioned Turn Provenance](23-Ontology.Algorithms#algorithms-versioned-turn-provenance), [Workflow Creation Kernel](23-Ontology.Algorithms#algorithms-workflow-creation-kernel), [<Workflow Orchestration Concern>](23-Ontology.Algorithms#algorithms-workflow-orchestration-concern), [Workflow Principles Mapping](23-Ontology.Algorithms#algorithms-workflow-principles-mapping), [Workflow Recovery Loop](23-Ontology.Algorithms#algorithms-workflow-recovery-loop)

Principles
[Big Ball of Mud](21-Ontology.Principles#architecture-big-ball-of-mud), [Hardcoded Configuration](21-Ontology.Principles#architecture-hardcoded-configuration), [Shared Mutable State](21-Ontology.Principles#architecture-shared-mutable-state), [Distributed Monolith](21-Ontology.Principles#architecture-distributed-monolith), [Ambient Context](21-Ontology.Principles#architecture-ambient-context), [Transaction Script Sprawl](21-Ontology.Principles#architecture-transaction-script-sprawl), [Lost Update](21-Ontology.Principles#architecture-lost-update), [Big-Bang Release](21-Ontology.Principles#architecture-big-bang-release)

### streaming dataflow

Details

Contracts
[Architecture Fitness Function Generation](23-Ontology.Algorithms#algorithms-architecture-fitness-function-generation), [Automation Kernel](23-Ontology.Algorithms#algorithms-automation-kernel), [Backup-Verified Migration](23-Ontology.Algorithms#algorithms-backup-verified-migration), [<Living Accumulation Concern>](23-Ontology.Algorithms#algorithms-living-accumulation-concern), [Rollback-Centered Execution](23-Ontology.Algorithms#algorithms-rollback-centered-execution), [Streaming Dataflow](23-Ontology.Algorithms#algorithms-streaming-dataflow)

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

- Contract: [Atomic Boundary](23-Ontology.Algorithms#algorithms-atomic-boundary)

Details

Member categories
[Transactions / State / Concurrency](21-Ontology.Principles#architecture-category-transactions-state-concurrency)

Outgoing edges
[cross-cuts](26-Ontology.Schema#vocabulary-layer-edge-kind-cross-cuts) → [Structural Core](26-Ontology.Schema#layer-structural-core)

Incoming edges
none

### Causality Core

- Contract: [Causality Core](23-Ontology.Algorithms#algorithms-causality-core)

Details

Member categories
[Causality / Ordering / Distributed Time](21-Ontology.Principles#architecture-category-causality-ordering-distributed-time)

Outgoing edges
[cross-cuts](26-Ontology.Schema#vocabulary-layer-edge-kind-cross-cuts) → [Structural Core](26-Ontology.Schema#layer-structural-core)

Incoming edges
none

### Computation Core

- Contract: [Computation Core](23-Ontology.Algorithms#algorithms-computation-core)

Details

Member categories
[Correctness / Determinism / Verification](21-Ontology.Principles#architecture-category-correctness-determinism-verification)

Outgoing edges
[feeds](26-Ontology.Schema#vocabulary-layer-edge-kind-feeds) → [Execution Core](26-Ontology.Schema#layer-execution-core)

Incoming edges
[observe](26-Ontology.Schema#vocabulary-layer-edge-kind-observe) → [Resource Core](26-Ontology.Schema#layer-resource-core)

### Contracts Core

- Contract: [Contracts Core](23-Ontology.Algorithms#algorithms-contracts-core)

Details

Member categories
[Contracts / Interfaces / Compatibility](21-Ontology.Principles#architecture-category-contracts-interfaces-compatibility), [Schema / Canonical Data / Semantics](21-Ontology.Principles#architecture-category-schema-canonical-data-semantics)

Outgoing edges
[cross-cuts](26-Ontology.Schema#vocabulary-layer-edge-kind-cross-cuts) → [Structural Core](26-Ontology.Schema#layer-structural-core)

Incoming edges
none

### Correctness Core

- Contract: [Correctness Core](23-Ontology.Algorithms#algorithms-correctness-core)

Details

Member categories
[Error Handling / Resilience](21-Ontology.Principles#architecture-category-error-handling-resilience), [Model Architecture](21-Ontology.Principles#architecture-category-model-architecture), [Self-Healing / Recovery / Deployment Safety](21-Ontology.Principles#architecture-category-self-healing-recovery-deployment-safety), [Quality Attributes](22-Ontology.Lexicon#lexicon-category-quality-attributes)

Outgoing edges
[cross-cuts](26-Ontology.Schema#vocabulary-layer-edge-kind-cross-cuts) → [Structural Core](26-Ontology.Schema#layer-structural-core)

Incoming edges
none

### Declarative Core

- Contract: [Declarative Core](23-Ontology.Algorithms#algorithms-declarative-core)

Details

Member categories
[Metadata / Self-Description / Declarative Systems](21-Ontology.Principles#architecture-category-metadata-self-description-declarative-systems), [Metaprogramming / Language-Oriented Architecture](21-Ontology.Principles#architecture-category-metaprogramming-language-oriented-architecture)

Outgoing edges
[cross-cuts](26-Ontology.Schema#vocabulary-layer-edge-kind-cross-cuts) → [Structural Core](26-Ontology.Schema#layer-structural-core)

Incoming edges
none

### Design Patterns Core

- Contract: [Design Patterns Core](23-Ontology.Algorithms#algorithms-design-patterns-core)

Details

Member categories
[Behavioral Patterns](21-Ontology.Principles#architecture-category-behavioral-patterns), [Creational Patterns](21-Ontology.Principles#architecture-category-creational-patterns), [Structural Patterns](21-Ontology.Principles#architecture-category-structural-patterns)

Outgoing edges
[cross-cuts](26-Ontology.Schema#vocabulary-layer-edge-kind-cross-cuts) → [Structural Core](26-Ontology.Schema#layer-structural-core)

Incoming edges
none

### Domain Modeling

- Contract: [Domain Modeling](23-Ontology.Algorithms#algorithms-domain-modeling)

Details

Member categories
[Domain Architecture](21-Ontology.Principles#architecture-category-domain-architecture)

Outgoing edges
[cross-cuts](26-Ontology.Schema#vocabulary-layer-edge-kind-cross-cuts) → [Structural Core](26-Ontology.Schema#layer-structural-core)

Incoming edges
none

### Enforcement Core

- Contract: [Enforcement Core](23-Ontology.Algorithms#algorithms-enforcement-core)

Details

Member categories
[anti-patterns](21-Ontology.Principles#architecture-category-anti-patterns)

Outgoing edges
[cross-cuts](26-Ontology.Schema#vocabulary-layer-edge-kind-cross-cuts) → [Structural Core](26-Ontology.Schema#layer-structural-core)

Incoming edges
none

### Evolution Principles

- Contract: [Evolution Principles](23-Ontology.Algorithms#algorithms-evolution-principles)

Details

Member categories
[Architecture Review / Evolution / Governance Artifacts](21-Ontology.Principles#architecture-category-architecture-review-evolution-governance-artifacts), [Architecture Review Evolution Governance](22-Ontology.Lexicon#lexicon-category-architecture-review-evolution-governance)

Outgoing edges
[feeds](26-Ontology.Schema#vocabulary-layer-edge-kind-feeds) → [Human Factors](26-Ontology.Schema#layer-human-factors)

Incoming edges
[feeds](26-Ontology.Schema#vocabulary-layer-edge-kind-feeds) → [Structural Core](26-Ontology.Schema#layer-structural-core)

### Execution Core

- Contract: [Execution Core](23-Ontology.Algorithms#algorithms-execution-core)

Details

Member categories
[Control / Coordination / Centralization](21-Ontology.Principles#architecture-category-control-coordination-centralization), [Event / Messaging / Asynchronous Architecture](21-Ontology.Principles#architecture-category-event-messaging-asynchronous-architecture), [Streaming / Pipeline / Dataflow Processing](21-Ontology.Principles#architecture-category-streaming-pipeline-dataflow-processing), [Coordination Surfaces](21-Ontology.Principles#architecture-category-coordination-surfaces), [Event Messaging Async](22-Ontology.Lexicon#lexicon-category-event-messaging-async)

Outgoing edges
[feeds](26-Ontology.Schema#vocabulary-layer-edge-kind-feeds) → [Structural Core](26-Ontology.Schema#layer-structural-core)

Incoming edges
[feeds](26-Ontology.Schema#vocabulary-layer-edge-kind-feeds) → [Computation Core](26-Ontology.Schema#layer-computation-core), [feeds](26-Ontology.Schema#vocabulary-layer-edge-kind-feeds) → [Resource Core](26-Ontology.Schema#layer-resource-core), [feedback](26-Ontology.Schema#vocabulary-layer-edge-kind-feedback) → [Structural Core](26-Ontology.Schema#layer-structural-core)

### Extensibility Core

- Contract: [Extensibility Core](23-Ontology.Algorithms#algorithms-extensibility-core)

Details

Member categories
[Runtime Discovery / Dynamic Binding](21-Ontology.Principles#architecture-category-runtime-discovery-dynamic-binding), [Plugin / Extensibility / IoC](21-Ontology.Principles#architecture-category-plugin-extensibility-ioc)

Outgoing edges
[cross-cuts](26-Ontology.Schema#vocabulary-layer-edge-kind-cross-cuts) → [Structural Core](26-Ontology.Schema#layer-structural-core)

Incoming edges
none

### Human Factors

- Contract: [Human Factors](23-Ontology.Algorithms#algorithms-human-factors)

Details

Member categories
none

Outgoing edges
none

Incoming edges
[feeds](26-Ontology.Schema#vocabulary-layer-edge-kind-feeds) → [Structural Core](26-Ontology.Schema#layer-structural-core), [feeds](26-Ontology.Schema#vocabulary-layer-edge-kind-feeds) → [Evolution Principles](26-Ontology.Schema#layer-evolution-principles)

### Observability

- Contract: [Observability](23-Ontology.Algorithms#algorithms-observability)

Details

Member categories
[Observability / Auditability / Traceability](21-Ontology.Principles#architecture-category-observability-auditability-traceability)

Outgoing edges
[cross-cuts](26-Ontology.Schema#vocabulary-layer-edge-kind-cross-cuts) → [Structural Core](26-Ontology.Schema#layer-structural-core)

Incoming edges
none

### Performance Core

- Contract: [Performance Core](23-Ontology.Algorithms#algorithms-performance-core)

Details

Member categories
[Scalability / Performance / Optimization](21-Ontology.Principles#architecture-category-scalability-performance-optimization)

Outgoing edges
[cross-cuts](26-Ontology.Schema#vocabulary-layer-edge-kind-cross-cuts) → [Structural Core](26-Ontology.Schema#layer-structural-core)

Incoming edges
none

### Resource Core

- Contract: [Resource Core](23-Ontology.Algorithms#algorithms-resource-core)

Details

Member categories
[Portability / Infrastructure / Deployment](21-Ontology.Principles#architecture-category-portability-infrastructure-deployment)

Outgoing edges
[observe](26-Ontology.Schema#vocabulary-layer-edge-kind-observe) → [Computation Core](26-Ontology.Schema#layer-computation-core), [feeds](26-Ontology.Schema#vocabulary-layer-edge-kind-feeds) → [Execution Core](26-Ontology.Schema#layer-execution-core)

Incoming edges
none

### Security Core

- Contract: [Security Core](23-Ontology.Algorithms#algorithms-security-core)

Details

Member categories
[Security / Privacy / Compliance / Governance](21-Ontology.Principles#architecture-category-security-privacy-compliance-governance), [Security Privacy Compliance](22-Ontology.Lexicon#lexicon-category-security-privacy-compliance)

Outgoing edges
[cross-cuts](26-Ontology.Schema#vocabulary-layer-edge-kind-cross-cuts) → [Structural Core](26-Ontology.Schema#layer-structural-core)

Incoming edges
none

### Structural Core

- Contract: [Structural Core](23-Ontology.Algorithms#algorithms-structural-core)

Details

Member categories
[Core Modular Design](21-Ontology.Principles#architecture-category-core-modular-design), [SOLID / Object-Oriented Design](21-Ontology.Principles#architecture-category-solid-object-oriented-design), [Codebase / System Architecture Styles](21-Ontology.Principles#architecture-category-codebase-system-architecture-styles), [Taxonomy / Classification / Naming](21-Ontology.Principles#architecture-category-taxonomy-classification-naming), [Application Concerns](22-Ontology.Lexicon#lexicon-category-application-concerns), [Domain Concerns](22-Ontology.Lexicon#lexicon-category-domain-concerns), [Infrastructure Concerns](22-Ontology.Lexicon#lexicon-category-infrastructure-concerns), [Operations Concerns](22-Ontology.Lexicon#lexicon-category-operations-concerns), [Processing Concerns](22-Ontology.Lexicon#lexicon-category-processing-concerns), [Product Concerns](22-Ontology.Lexicon#lexicon-category-product-concerns), [Refused Tags](22-Ontology.Lexicon#lexicon-category-refused-tags), [Runtime Concerns](22-Ontology.Lexicon#lexicon-category-runtime-concerns), [Core Vocabulary](22-Ontology.Lexicon#lexicon-category-core-vocabulary)

Outgoing edges
[feedback](26-Ontology.Schema#vocabulary-layer-edge-kind-feedback) → [Execution Core](26-Ontology.Schema#layer-execution-core), [feeds](26-Ontology.Schema#vocabulary-layer-edge-kind-feeds) → [Human Factors](26-Ontology.Schema#layer-human-factors), [feeds](26-Ontology.Schema#vocabulary-layer-edge-kind-feeds) → [Evolution Principles](26-Ontology.Schema#layer-evolution-principles)

Incoming edges
[feeds](26-Ontology.Schema#vocabulary-layer-edge-kind-feeds) → [Execution Core](26-Ontology.Schema#layer-execution-core), [cross-cuts](26-Ontology.Schema#vocabulary-layer-edge-kind-cross-cuts) → [Correctness Core](26-Ontology.Schema#layer-correctness-core), [cross-cuts](26-Ontology.Schema#vocabulary-layer-edge-kind-cross-cuts) → [Security Core](26-Ontology.Schema#layer-security-core), [cross-cuts](26-Ontology.Schema#vocabulary-layer-edge-kind-cross-cuts) → [Performance Core](26-Ontology.Schema#layer-performance-core), [cross-cuts](26-Ontology.Schema#vocabulary-layer-edge-kind-cross-cuts) → [Contracts Core](26-Ontology.Schema#layer-contracts-core), [cross-cuts](26-Ontology.Schema#vocabulary-layer-edge-kind-cross-cuts) → [Causality Core](26-Ontology.Schema#layer-causality-core), [cross-cuts](26-Ontology.Schema#vocabulary-layer-edge-kind-cross-cuts) → [Declarative Core](26-Ontology.Schema#layer-declarative-core), [cross-cuts](26-Ontology.Schema#vocabulary-layer-edge-kind-cross-cuts) → [Extensibility Core](26-Ontology.Schema#layer-extensibility-core), [cross-cuts](26-Ontology.Schema#vocabulary-layer-edge-kind-cross-cuts) → [Observability](26-Ontology.Schema#layer-observability), [cross-cuts](26-Ontology.Schema#vocabulary-layer-edge-kind-cross-cuts) → [Enforcement Core](26-Ontology.Schema#layer-enforcement-core), [cross-cuts](26-Ontology.Schema#vocabulary-layer-edge-kind-cross-cuts) → [Atomic Boundary](26-Ontology.Schema#layer-atomic-boundary), [cross-cuts](26-Ontology.Schema#vocabulary-layer-edge-kind-cross-cuts) → [Domain Modeling](26-Ontology.Schema#layer-domain-modeling), [cross-cuts](26-Ontology.Schema#vocabulary-layer-edge-kind-cross-cuts) → [Design Patterns Core](26-Ontology.Schema#layer-design-patterns-core)

## The membership

Every category of principle and term is listed with the layer it belongs to.

### anti-patterns

Details

[anti-patterns](21-Ontology.Principles#architecture-category-anti-patterns) · [Enforcement Core](26-Ontology.Schema#layer-enforcement-core)

### Domain Architecture

Details

[Domain Architecture](21-Ontology.Principles#architecture-category-domain-architecture) · [Domain Modeling](26-Ontology.Schema#layer-domain-modeling)

### Runtime Discovery / Dynamic Binding

Details

[Runtime Discovery / Dynamic Binding](21-Ontology.Principles#architecture-category-runtime-discovery-dynamic-binding) · [Extensibility Core](26-Ontology.Schema#layer-extensibility-core)

### Causality / Ordering / Distributed Time

Details

[Causality / Ordering / Distributed Time](21-Ontology.Principles#architecture-category-causality-ordering-distributed-time) · [Causality Core](26-Ontology.Schema#layer-causality-core)

### Contracts / Interfaces / Compatibility

Details

[Contracts / Interfaces / Compatibility](21-Ontology.Principles#architecture-category-contracts-interfaces-compatibility) · [Contracts Core](26-Ontology.Schema#layer-contracts-core)

### Control / Coordination / Centralization

Details

[Control / Coordination / Centralization](21-Ontology.Principles#architecture-category-control-coordination-centralization) · [Execution Core](26-Ontology.Schema#layer-execution-core)

### Correctness / Determinism / Verification

Details

[Correctness / Determinism / Verification](21-Ontology.Principles#architecture-category-correctness-determinism-verification) · [Computation Core](26-Ontology.Schema#layer-computation-core)

### Portability / Infrastructure / Deployment

Details

[Portability / Infrastructure / Deployment](21-Ontology.Principles#architecture-category-portability-infrastructure-deployment) · [Resource Core](26-Ontology.Schema#layer-resource-core)

### Core Modular Design

Details

[Core Modular Design](21-Ontology.Principles#architecture-category-core-modular-design) · [Structural Core](26-Ontology.Schema#layer-structural-core)

### SOLID / Object-Oriented Design

Details

[SOLID / Object-Oriented Design](21-Ontology.Principles#architecture-category-solid-object-oriented-design) · [Structural Core](26-Ontology.Schema#layer-structural-core)

### Event / Messaging / Asynchronous Architecture

Details

[Event / Messaging / Asynchronous Architecture](21-Ontology.Principles#architecture-category-event-messaging-asynchronous-architecture) · [Execution Core](26-Ontology.Schema#layer-execution-core)

### Error Handling / Resilience

Details

[Error Handling / Resilience](21-Ontology.Principles#architecture-category-error-handling-resilience) · [Correctness Core](26-Ontology.Schema#layer-correctness-core)

### Architecture Review / Evolution / Governance Artifacts

Details

[Architecture Review / Evolution / Governance Artifacts](21-Ontology.Principles#architecture-category-architecture-review-evolution-governance-artifacts) · [Evolution Principles](26-Ontology.Schema#layer-evolution-principles)

### Metadata / Self-Description / Declarative Systems

Details

[Metadata / Self-Description / Declarative Systems](21-Ontology.Principles#architecture-category-metadata-self-description-declarative-systems) · [Declarative Core](26-Ontology.Schema#layer-declarative-core)

### Metaprogramming / Language-Oriented Architecture

Details

[Metaprogramming / Language-Oriented Architecture](21-Ontology.Principles#architecture-category-metaprogramming-language-oriented-architecture) · [Declarative Core](26-Ontology.Schema#layer-declarative-core)

### Model Architecture

Details

[Model Architecture](21-Ontology.Principles#architecture-category-model-architecture) · [Correctness Core](26-Ontology.Schema#layer-correctness-core)

### Observability / Auditability / Traceability

Details

[Observability / Auditability / Traceability](21-Ontology.Principles#architecture-category-observability-auditability-traceability) · [Observability](26-Ontology.Schema#layer-observability)

### Behavioral Patterns

Details

[Behavioral Patterns](21-Ontology.Principles#architecture-category-behavioral-patterns) · [Design Patterns Core](26-Ontology.Schema#layer-design-patterns-core)

### Creational Patterns

Details

[Creational Patterns](21-Ontology.Principles#architecture-category-creational-patterns) · [Design Patterns Core](26-Ontology.Schema#layer-design-patterns-core)

### Structural Patterns

Details

[Structural Patterns](21-Ontology.Principles#architecture-category-structural-patterns) · [Design Patterns Core](26-Ontology.Schema#layer-design-patterns-core)

### Scalability / Performance / Optimization

Details

[Scalability / Performance / Optimization](21-Ontology.Principles#architecture-category-scalability-performance-optimization) · [Performance Core](26-Ontology.Schema#layer-performance-core)

### Streaming / Pipeline / Dataflow Processing

Details

[Streaming / Pipeline / Dataflow Processing](21-Ontology.Principles#architecture-category-streaming-pipeline-dataflow-processing) · [Execution Core](26-Ontology.Schema#layer-execution-core)

### Plugin / Extensibility / IoC

Details

[Plugin / Extensibility / IoC](21-Ontology.Principles#architecture-category-plugin-extensibility-ioc) · [Extensibility Core](26-Ontology.Schema#layer-extensibility-core)

### Self-Healing / Recovery / Deployment Safety

Details

[Self-Healing / Recovery / Deployment Safety](21-Ontology.Principles#architecture-category-self-healing-recovery-deployment-safety) · [Correctness Core](26-Ontology.Schema#layer-correctness-core)

### Schema / Canonical Data / Semantics

Details

[Schema / Canonical Data / Semantics](21-Ontology.Principles#architecture-category-schema-canonical-data-semantics) · [Contracts Core](26-Ontology.Schema#layer-contracts-core)

### Security / Privacy / Compliance / Governance

Details

[Security / Privacy / Compliance / Governance](21-Ontology.Principles#architecture-category-security-privacy-compliance-governance) · [Security Core](26-Ontology.Schema#layer-security-core)

### Codebase / System Architecture Styles

Details

[Codebase / System Architecture Styles](21-Ontology.Principles#architecture-category-codebase-system-architecture-styles) · [Structural Core](26-Ontology.Schema#layer-structural-core)

### Coordination Surfaces

Details

[Coordination Surfaces](21-Ontology.Principles#architecture-category-coordination-surfaces) · [Execution Core](26-Ontology.Schema#layer-execution-core)

### Taxonomy / Classification / Naming

Details

[Taxonomy / Classification / Naming](21-Ontology.Principles#architecture-category-taxonomy-classification-naming) · [Structural Core](26-Ontology.Schema#layer-structural-core)

### Transactions / State / Concurrency

Details

[Transactions / State / Concurrency](21-Ontology.Principles#architecture-category-transactions-state-concurrency) · [Atomic Boundary](26-Ontology.Schema#layer-atomic-boundary)

### Application Concerns

Details

[Application Concerns](22-Ontology.Lexicon#lexicon-category-application-concerns) · [Structural Core](26-Ontology.Schema#layer-structural-core)

### Domain Concerns

Details

[Domain Concerns](22-Ontology.Lexicon#lexicon-category-domain-concerns) · [Structural Core](26-Ontology.Schema#layer-structural-core)

### Infrastructure Concerns

Details

[Infrastructure Concerns](22-Ontology.Lexicon#lexicon-category-infrastructure-concerns) · [Structural Core](26-Ontology.Schema#layer-structural-core)

### Operations Concerns

Details

[Operations Concerns](22-Ontology.Lexicon#lexicon-category-operations-concerns) · [Structural Core](26-Ontology.Schema#layer-structural-core)

### Processing Concerns

Details

[Processing Concerns](22-Ontology.Lexicon#lexicon-category-processing-concerns) · [Structural Core](26-Ontology.Schema#layer-structural-core)

### Product Concerns

Details

[Product Concerns](22-Ontology.Lexicon#lexicon-category-product-concerns) · [Structural Core](26-Ontology.Schema#layer-structural-core)

### Refused Tags

Details

[Refused Tags](22-Ontology.Lexicon#lexicon-category-refused-tags) · [Structural Core](26-Ontology.Schema#layer-structural-core)

### Runtime Concerns

Details

[Runtime Concerns](22-Ontology.Lexicon#lexicon-category-runtime-concerns) · [Structural Core](26-Ontology.Schema#layer-structural-core)

### Event Messaging Async

Details

[Event Messaging Async](22-Ontology.Lexicon#lexicon-category-event-messaging-async) · [Execution Core](26-Ontology.Schema#layer-execution-core)

### Architecture Review Evolution Governance

Details

[Architecture Review Evolution Governance](22-Ontology.Lexicon#lexicon-category-architecture-review-evolution-governance) · [Evolution Principles](26-Ontology.Schema#layer-evolution-principles)

### Quality Attributes

Details

[Quality Attributes](22-Ontology.Lexicon#lexicon-category-quality-attributes) · [Correctness Core](26-Ontology.Schema#layer-correctness-core)

### Security Privacy Compliance

Details

[Security Privacy Compliance](22-Ontology.Lexicon#lexicon-category-security-privacy-compliance) · [Security Core](26-Ontology.Schema#layer-security-core)

### Core Vocabulary

Details

[Core Vocabulary](22-Ontology.Lexicon#lexicon-category-core-vocabulary) · [Structural Core](26-Ontology.Schema#layer-structural-core)

## The resolutions

Every tension edge in the canon is listed with its resolution, meaning the two records, the mechanism that settles it, the layer each side owns and the rule. An explicit resolution is one the canon states, and the rest are derived from the layers the two sides occupy, by the derivation described in [separate, trade, or mitigate](16-Architecture.Principles#separate-trade-or-mitigate) on the architecture page.

### Do Not Repeat Yourself (DRY) against Locality of Behavior

- Mechanism: [mitigation](26-Ontology.Schema#vocabulary-resolution-mechanism-mitigation)
- Stated by the canon

Details

Scope of the first
[Do Not Repeat Yourself (DRY)](21-Ontology.Principles#architecture-duplicate-code) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Scope of the second
[Locality of Behavior](22-Ontology.Lexicon#lexicon-locality-of-behavior) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Rule
Knowledge that means the same thing, such as a rule, a schema or a single source of truth, is centralized. Code that only looks alike stays local, because abstracting a coincidental similarity produces shared code with no shared meaning.

### Normalization against Query Performance

- Mechanism: [scope-separation](26-Ontology.Schema#vocabulary-resolution-mechanism-scope-separation)
- Stated by the canon

Details

Scope of the first
[Normalization](21-Ontology.Principles#architecture-normalization) · Layer: [Contracts Core](26-Ontology.Schema#layer-contracts-core)

Scope of the second
[Query Performance](22-Ontology.Lexicon#lexicon-query-performance) · Layer: [Performance Core](26-Ontology.Schema#layer-performance-core)

Rule
The source of truth is normalized into one canonical store with no duplication. Derived read models, or projections, are denormalized for query performance, and the canonical store never is, so the two live in separate scopes: the system of record and the read projection.

### Normalization against Denormalized Read Models

- Mechanism: [scope-separation](26-Ontology.Schema#vocabulary-resolution-mechanism-scope-separation)
- Stated by the canon

Details

Scope of the first
[Normalization](21-Ontology.Principles#architecture-normalization) · Layer: [Contracts Core](26-Ontology.Schema#layer-contracts-core)

Scope of the second
[Denormalized Read Models](22-Ontology.Lexicon#lexicon-denormalized-read-models) · Layer: [Performance Core](26-Ontology.Schema#layer-performance-core)

Rule
The canonical store is normalized, and only the read models rebuilt from it are denormalized. Normalization governs the write model and denormalization governs the read projection, so the two never compete over one store.

### Database Normalization against Read Performance

- Mechanism: [scope-separation](26-Ontology.Schema#vocabulary-resolution-mechanism-scope-separation)
- Stated by the canon

Details

Scope of the first
[Database Normalization](21-Ontology.Principles#architecture-database-normalization) · Layer: [Contracts Core](26-Ontology.Schema#layer-contracts-core)

Scope of the second
[Read Performance](22-Ontology.Lexicon#lexicon-read-performance) · Layer: [Performance Core](26-Ontology.Schema#layer-performance-core)

Rule
The canonical schema stays normalized. Read performance comes from derived, denormalized projections rebuilt from it, never from denormalizing the source of truth.

### Domain-Driven Design (DDD) against Simple CRUD

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Domain-Driven Design (DDD)](21-Ontology.Principles#architecture-domain-driven-design) · Layer: [Domain Modeling](26-Ontology.Schema#layer-domain-modeling)

Scope of the second
[Simple CRUD](22-Ontology.Lexicon#lexicon-simple-crud) · Layer: [Domain Modeling](26-Ontology.Schema#layer-domain-modeling)

Rule
"domain-driven-design" (domain-modeling layer) is traded against "Simple CRUD" (domain-modeling layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Simple CRUD" and choosing an explicit operating point.

### Domain Model against Persistence Simplicity

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Domain Model](21-Ontology.Principles#architecture-domain-model) · Layer: [Domain Modeling](26-Ontology.Schema#layer-domain-modeling)

Scope of the second
[Persistence Simplicity](22-Ontology.Lexicon#lexicon-persistence-simplicity) · Layer: [Domain Modeling](26-Ontology.Schema#layer-domain-modeling)

Rule
"domain-model" (domain-modeling layer) is traded against "Persistence Simplicity" (domain-modeling layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Persistence Simplicity" and choosing an explicit operating point.

### Bounded Context against Cross-Context Reuse

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Bounded Context](21-Ontology.Principles#architecture-bounded-context) · Layer: [Domain Modeling](26-Ontology.Schema#layer-domain-modeling)

Scope of the second
[Cross-Context Reuse](22-Ontology.Lexicon#lexicon-cross-context-reuse) · Layer: [Domain Modeling](26-Ontology.Schema#layer-domain-modeling)

Rule
"bounded-context" (domain-modeling layer) is traded against "Cross-Context Reuse" (domain-modeling layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Cross-Context Reuse" and choosing an explicit operating point.

### Context Mapping against Documentation Overhead

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Context Mapping](21-Ontology.Principles#architecture-context-mapping) · Layer: [Domain Modeling](26-Ontology.Schema#layer-domain-modeling)

Scope of the second
[Documentation Overhead](22-Ontology.Lexicon#lexicon-documentation-overhead) · Layer: [Domain Modeling](26-Ontology.Schema#layer-domain-modeling)

Rule
"context-mapping" (domain-modeling layer) is traded against "Documentation Overhead" (domain-modeling layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Documentation Overhead" and choosing an explicit operating point.

### Anti-Corruption Layer against Mapping Overhead

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Anti-Corruption Layer](21-Ontology.Principles#architecture-anti-corruption-layer) · Layer: [Domain Modeling](26-Ontology.Schema#layer-domain-modeling)

Scope of the second
[Mapping Overhead](22-Ontology.Lexicon#lexicon-mapping-overhead) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Rule
"anti-corruption-layer" (domain-modeling layer) is traded against "Mapping Overhead" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Mapping Overhead" and choosing an explicit operating point.

### Explicit Boundaries against Cross-Cutting Concerns

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Explicit Boundaries](21-Ontology.Principles#architecture-explicit-boundaries) · Layer: [Domain Modeling](26-Ontology.Schema#layer-domain-modeling)

Scope of the second
[Cross-Cutting Concerns](22-Ontology.Lexicon#lexicon-cross-cutting-concerns) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Rule
"explicit-boundaries" (domain-modeling layer) is traded against "Cross-Cutting Concerns" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Cross-Cutting Concerns" and choosing an explicit operating point.

### Aggregate against Aggregate Size

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Aggregate](21-Ontology.Principles#architecture-aggregate) · Layer: [Domain Modeling](26-Ontology.Schema#layer-domain-modeling)

Scope of the second
[Aggregate Size](22-Ontology.Lexicon#lexicon-aggregate-size) · Layer: [Domain Modeling](26-Ontology.Schema#layer-domain-modeling)

Rule
"aggregate" (domain-modeling layer) is traded against "Aggregate Size" (domain-modeling layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Aggregate Size" and choosing an explicit operating point.

### Value Object against Object Count

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Value Object](21-Ontology.Principles#architecture-value-object) · Layer: [Domain Modeling](26-Ontology.Schema#layer-domain-modeling)

Scope of the second
[Object Count](22-Ontology.Lexicon#lexicon-object-count) · Layer: [Domain Modeling](26-Ontology.Schema#layer-domain-modeling)

Rule
"value-object" (domain-modeling layer) is traded against "Object Count" (domain-modeling layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Object Count" and choosing an explicit operating point.

### Entity against Value Object

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Entity](21-Ontology.Principles#architecture-entity) · Layer: [Domain Modeling](26-Ontology.Schema#layer-domain-modeling)

Scope of the second
[Value Object](21-Ontology.Principles#architecture-value-object) · Layer: [Domain Modeling](26-Ontology.Schema#layer-domain-modeling)

Rule
"entity" (domain-modeling layer) is traded against "Value Object" (domain-modeling layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Value Object" and choosing an explicit operating point.

### Domain Service against Aggregate

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Domain Service](21-Ontology.Principles#architecture-domain-service) · Layer: [Domain Modeling](26-Ontology.Schema#layer-domain-modeling)

Scope of the second
[Aggregate](21-Ontology.Principles#architecture-aggregate) · Layer: [Domain Modeling](26-Ontology.Schema#layer-domain-modeling)

Rule
"domain-service" (domain-modeling layer) is traded against "Aggregate" (domain-modeling layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Aggregate" and choosing an explicit operating point.

### Runtime Discovery against Predictability

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Runtime Discovery](21-Ontology.Principles#architecture-runtime-discovery) · Layer: [Extensibility Core](26-Ontology.Schema#layer-extensibility-core)

Scope of the second
[Predictability](21-Ontology.Principles#architecture-predictability) · Layer: [Computation Core](26-Ontology.Schema#layer-computation-core)

Rule
"runtime-discovery" (extensibility-core layer) is traded against "Predictability" (computation-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Predictability" and choosing an explicit operating point.

### Runtime Discovery against Static Analysis

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Runtime Discovery](21-Ontology.Principles#architecture-runtime-discovery) · Layer: [Extensibility Core](26-Ontology.Schema#layer-extensibility-core)

Scope of the second
[Static Analysis](21-Ontology.Principles#architecture-static-analysis) · Layer: [Computation Core](26-Ontology.Schema#layer-computation-core)

Rule
"runtime-discovery" (extensibility-core layer) is traded against "Static Analysis" (computation-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Static Analysis" and choosing an explicit operating point.

### Runtime Discovery against Startup Cost

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Runtime Discovery](21-Ontology.Principles#architecture-runtime-discovery) · Layer: [Extensibility Core](26-Ontology.Schema#layer-extensibility-core)

Scope of the second
[Startup Cost](22-Ontology.Lexicon#lexicon-startup-cost) · Layer: [Extensibility Core](26-Ontology.Schema#layer-extensibility-core)

Rule
"runtime-discovery" (extensibility-core layer) is traded against "Startup Cost" (extensibility-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Startup Cost" and choosing an explicit operating point.

### Service Discovery against Operational Complexity

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Service Discovery](21-Ontology.Principles#architecture-service-discovery) · Layer: [Extensibility Core](26-Ontology.Schema#layer-extensibility-core)

Scope of the second
[Operational Complexity](22-Ontology.Lexicon#lexicon-operational-complexity) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Rule
"service-discovery" (extensibility-core layer) is traded against "Operational Complexity" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Operational Complexity" and choosing an explicit operating point.

### Dynamic Binding against Static Safety

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Dynamic Binding](21-Ontology.Principles#architecture-dynamic-binding) · Layer: [Extensibility Core](26-Ontology.Schema#layer-extensibility-core)

Scope of the second
[Static Safety](22-Ontology.Lexicon#lexicon-static-safety) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Rule
"dynamic-binding" (extensibility-core layer) is traded against "Static Safety" (correctness-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Static Safety" and choosing an explicit operating point.

### Dynamic Binding against Predictability

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Dynamic Binding](21-Ontology.Principles#architecture-dynamic-binding) · Layer: [Extensibility Core](26-Ontology.Schema#layer-extensibility-core)

Scope of the second
[Predictability](21-Ontology.Principles#architecture-predictability) · Layer: [Computation Core](26-Ontology.Schema#layer-computation-core)

Rule
"dynamic-binding" (extensibility-core layer) is traded against "Predictability" (computation-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Predictability" and choosing an explicit operating point.

### Dynamic Binding against Debugging

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Dynamic Binding](21-Ontology.Principles#architecture-dynamic-binding) · Layer: [Extensibility Core](26-Ontology.Schema#layer-extensibility-core)

Scope of the second
[Debugging](22-Ontology.Lexicon#lexicon-debugging) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Rule
"dynamic-binding" (extensibility-core layer) is traded against "Debugging" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Debugging" and choosing an explicit operating point.

### Dynamic Dispatch against Traceability

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Dynamic Dispatch](21-Ontology.Principles#architecture-dynamic-dispatch) · Layer: [Extensibility Core](26-Ontology.Schema#layer-extensibility-core)

Scope of the second
[Traceability](21-Ontology.Principles#architecture-traceability) · Layer: [Observability](26-Ontology.Schema#layer-observability)

Rule
"dynamic-dispatch" (extensibility-core layer) is traded against "Traceability" (observability layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Traceability" and choosing an explicit operating point.

### Runtime Extensibility against Predictability

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Runtime Extensibility](21-Ontology.Principles#architecture-runtime-extensibility) · Layer: [Extensibility Core](26-Ontology.Schema#layer-extensibility-core)

Scope of the second
[Predictability](21-Ontology.Principles#architecture-predictability) · Layer: [Computation Core](26-Ontology.Schema#layer-computation-core)

Rule
"runtime-extensibility" (extensibility-core layer) is traded against "Predictability" (computation-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Predictability" and choosing an explicit operating point.

### Runtime Extensibility against Security

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Runtime Extensibility](21-Ontology.Principles#architecture-runtime-extensibility) · Layer: [Extensibility Core](26-Ontology.Schema#layer-extensibility-core)

Scope of the second
[Security](22-Ontology.Lexicon#lexicon-security) · Layer: [Security Core](26-Ontology.Schema#layer-security-core)

Rule
"runtime-extensibility" (extensibility-core layer) is traded against "Security" (security-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Security" and choosing an explicit operating point.

### Causality against Parallelism

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Causality](21-Ontology.Principles#architecture-causality) · Layer: [Causality Core](26-Ontology.Schema#layer-causality-core)

Scope of the second
[Parallelism](21-Ontology.Principles#architecture-parallelism) · Layer: [Performance Core](26-Ontology.Schema#layer-performance-core)

Rule
"causality" (causality-core layer) is traded against "Parallelism" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Parallelism" and choosing an explicit operating point.

### Causal Consistency against Latency/Availability

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Causal Consistency](21-Ontology.Principles#architecture-causal-consistency) · Layer: [Causality Core](26-Ontology.Schema#layer-causality-core)

Scope of the second
[Latency/Availability](22-Ontology.Lexicon#lexicon-latency-availability) · Layer: [Causality Core](26-Ontology.Schema#layer-causality-core)

Rule
"causal-consistency" (causality-core layer) is traded against "Latency/Availability" (causality-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Latency/Availability" and choosing an explicit operating point.

### Happens-Before Relationship against Parallel Execution

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Happens-Before Relationship](21-Ontology.Principles#architecture-happens-before-relationship) · Layer: [Causality Core](26-Ontology.Schema#layer-causality-core)

Scope of the second
[Parallel Execution](22-Ontology.Lexicon#lexicon-parallel-execution) · Layer: [Causality Core](26-Ontology.Schema#layer-causality-core)

Rule
"happens-before-relationship" (causality-core layer) is traded against "Parallel Execution" (causality-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Parallel Execution" and choosing an explicit operating point.

### Event Ordering against Throughput

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Event Ordering](21-Ontology.Principles#architecture-event-ordering) · Layer: [Causality Core](26-Ontology.Schema#layer-causality-core)

Scope of the second
[Throughput](21-Ontology.Principles#architecture-throughput) · Layer: [Performance Core](26-Ontology.Schema#layer-performance-core)

Rule
"event-ordering" (causality-core layer) is traded against "Throughput" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Throughput" and choosing an explicit operating point.

### Causal Dependency against Graph Complexity

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Causal Dependency](21-Ontology.Principles#architecture-causal-dependency) · Layer: [Causality Core](26-Ontology.Schema#layer-causality-core)

Scope of the second
[Graph Complexity](22-Ontology.Lexicon#lexicon-graph-complexity) · Layer: [Causality Core](26-Ontology.Schema#layer-causality-core)

Rule
"causal-dependency" (causality-core layer) is traded against "Graph Complexity" (causality-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Graph Complexity" and choosing an explicit operating point.

### Dependency Graph against Dynamic Loading

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Dependency Graph](21-Ontology.Principles#architecture-dependency-graph) · Layer: [Causality Core](26-Ontology.Schema#layer-causality-core)

Scope of the second
[Dynamic Loading](22-Ontology.Lexicon#lexicon-dynamic-loading) · Layer: [Causality Core](26-Ontology.Schema#layer-causality-core)

Rule
"dependency-graph" (causality-core layer) is traded against "Dynamic Loading" (causality-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Dynamic Loading" and choosing an explicit operating point.

### Directed Acyclic Graph (DAG) against Bidirectional Collaboration

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Directed Acyclic Graph (DAG)](21-Ontology.Principles#architecture-directed-acyclic-graph) · Layer: [Causality Core](26-Ontology.Schema#layer-causality-core)

Scope of the second
[Bidirectional Collaboration](22-Ontology.Lexicon#lexicon-bidirectional-collaboration) · Layer: [Causality Core](26-Ontology.Schema#layer-causality-core)

Rule
"directed-acyclic-graph" (causality-core layer) is traded against "Bidirectional Collaboration" (causality-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Bidirectional Collaboration" and choosing an explicit operating point.

### Vector Clocks against Metadata Size

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Vector Clocks](21-Ontology.Principles#architecture-vector-clocks) · Layer: [Causality Core](26-Ontology.Schema#layer-causality-core)

Scope of the second
[Metadata Size](22-Ontology.Lexicon#lexicon-metadata-size) · Layer: [Causality Core](26-Ontology.Schema#layer-causality-core)

Rule
"vector-clocks" (causality-core layer) is traded against "Metadata Size" (causality-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Metadata Size" and choosing an explicit operating point.

### Lamport Clocks against No Concurrent Causality Distinction

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Lamport Clocks](21-Ontology.Principles#architecture-lamport-clocks) · Layer: [Causality Core](26-Ontology.Schema#layer-causality-core)

Scope of the second
[No Concurrent Causality Distinction](22-Ontology.Lexicon#lexicon-no-concurrent-causality-distinction) · Layer: [Causality Core](26-Ontology.Schema#layer-causality-core)

Rule
"lamport-clocks" (causality-core layer) is traded against "No Concurrent Causality Distinction" (causality-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "No Concurrent Causality Distinction" and choosing an explicit operating point.

### Hybrid Logical Clocks against Clock Skew

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Hybrid Logical Clocks](21-Ontology.Principles#architecture-hybrid-logical-clocks) · Layer: [Causality Core](26-Ontology.Schema#layer-causality-core)

Scope of the second
[Clock Skew](22-Ontology.Lexicon#lexicon-clock-skew) · Layer: [Causality Core](26-Ontology.Schema#layer-causality-core)

Rule
"hybrid-logical-clocks" (causality-core layer) is traded against "Clock Skew" (causality-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Clock Skew" and choosing an explicit operating point.

### CRDTs against Metadata Overhead

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[CRDTs](21-Ontology.Principles#architecture-crdts) · Layer: [Causality Core](26-Ontology.Schema#layer-causality-core)

Scope of the second
[Metadata Overhead](22-Ontology.Lexicon#lexicon-metadata-overhead) · Layer: [Causality Core](26-Ontology.Schema#layer-causality-core)

Rule
"crdts" (causality-core layer) is traded against "Metadata Overhead" (causality-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Metadata Overhead" and choosing an explicit operating point.

### CRDTs against Last-Write-Wins Overwrite

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[CRDTs](21-Ontology.Principles#architecture-crdts) · Layer: [Causality Core](26-Ontology.Schema#layer-causality-core)

Scope of the second
[Last-Write-Wins Overwrite](22-Ontology.Lexicon#lexicon-last-write-wins-overwrite) · Layer: [Causality Core](26-Ontology.Schema#layer-causality-core)

Rule
"crdts" (causality-core layer) is traded against "Last-Write-Wins Overwrite" (causality-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Last-Write-Wins Overwrite" and choosing an explicit operating point.

### Total-Order Broadcast against Latency

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Total-Order Broadcast](21-Ontology.Principles#architecture-total-order-broadcast) · Layer: [Causality Core](26-Ontology.Schema#layer-causality-core)

Scope of the second
[Latency](21-Ontology.Principles#architecture-latency) · Layer: [Performance Core](26-Ontology.Schema#layer-performance-core)

Rule
"total-order-broadcast" (causality-core layer) is traded against "Latency" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Latency" and choosing an explicit operating point.

### CAP Theorem against Latency

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[CAP Theorem](21-Ontology.Principles#architecture-cap-theorem) · Layer: [Causality Core](26-Ontology.Schema#layer-causality-core)

Scope of the second
[Latency](21-Ontology.Principles#architecture-latency) · Layer: [Performance Core](26-Ontology.Schema#layer-performance-core)

Rule
"cap-theorem" (causality-core layer) is traded against "Latency" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Latency" and choosing an explicit operating point.

### PACELC Theorem against Throughput

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[PACELC Theorem](21-Ontology.Principles#architecture-pacelc-theorem) · Layer: [Causality Core](26-Ontology.Schema#layer-causality-core)

Scope of the second
[Throughput](21-Ontology.Principles#architecture-throughput) · Layer: [Performance Core](26-Ontology.Schema#layer-performance-core)

Rule
"pacelc-theorem" (causality-core layer) is traded against "Throughput" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Throughput" and choosing an explicit operating point.

### Design by Contract against Development Speed

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Design by Contract](21-Ontology.Principles#architecture-design-by-contract) · Layer: [Contracts Core](26-Ontology.Schema#layer-contracts-core)

Scope of the second
[Development Speed](22-Ontology.Lexicon#lexicon-development-speed) · Layer: [Contracts Core](26-Ontology.Schema#layer-contracts-core)

Rule
"design-by-contract" (contracts-core layer) is traded against "Development Speed" (contracts-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Development Speed" and choosing an explicit operating point.

### Explicit Contracts against Rapid Prototyping

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Explicit Contracts](21-Ontology.Principles#architecture-explicit-contracts) · Layer: [Contracts Core](26-Ontology.Schema#layer-contracts-core)

Scope of the second
[Rapid Prototyping](22-Ontology.Lexicon#lexicon-rapid-prototyping) · Layer: [Contracts Core](26-Ontology.Schema#layer-contracts-core)

Rule
"explicit-contracts" (contracts-core layer) is traded against "Rapid Prototyping" (contracts-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Rapid Prototyping" and choosing an explicit operating point.

### Stable Interfaces against Evolution Speed

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Stable Interfaces](21-Ontology.Principles#architecture-stable-interfaces) · Layer: [Contracts Core](26-Ontology.Schema#layer-contracts-core)

Scope of the second
[Evolution Speed](22-Ontology.Lexicon#lexicon-evolution-speed) · Layer: [Contracts Core](26-Ontology.Schema#layer-contracts-core)

Rule
"stable-interfaces" (contracts-core layer) is traded against "Evolution Speed" (contracts-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Evolution Speed" and choosing an explicit operating point.

### Interface-Based Design against Interface Overuse

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Interface-Based Design](21-Ontology.Principles#architecture-interface-based-design) · Layer: [Contracts Core](26-Ontology.Schema#layer-contracts-core)

Scope of the second
[Interface Overuse](22-Ontology.Lexicon#lexicon-interface-overuse) · Layer: [Contracts Core](26-Ontology.Schema#layer-contracts-core)

Rule
"interface-based-design" (contracts-core layer) is traded against "Interface Overuse" (contracts-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Interface Overuse" and choosing an explicit operating point.

### Contract-First Design against Iteration Speed

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Contract-First Design](21-Ontology.Principles#architecture-contract-first-design) · Layer: [Contracts Core](26-Ontology.Schema#layer-contracts-core)

Scope of the second
[Iteration Speed](22-Ontology.Lexicon#lexicon-iteration-speed) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Rule
"contract-first-design" (contracts-core layer) is traded against "Iteration Speed" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Iteration Speed" and choosing an explicit operating point.

### API Contract against Evolution

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[API Contract](21-Ontology.Principles#architecture-api-contract) · Layer: [Contracts Core](26-Ontology.Schema#layer-contracts-core)

Scope of the second
[Evolution](22-Ontology.Lexicon#lexicon-evolution) · Layer: [Contracts Core](26-Ontology.Schema#layer-contracts-core)

Rule
"api-contract" (contracts-core layer) is traded against "Evolution" (contracts-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Evolution" and choosing an explicit operating point.

### Service Contract against Distributed Evolution

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Service Contract](21-Ontology.Principles#architecture-service-contract) · Layer: [Contracts Core](26-Ontology.Schema#layer-contracts-core)

Scope of the second
[Distributed Evolution](22-Ontology.Lexicon#lexicon-distributed-evolution) · Layer: [Contracts Core](26-Ontology.Schema#layer-contracts-core)

Rule
"service-contract" (contracts-core layer) is traded against "Distributed Evolution" (contracts-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Distributed Evolution" and choosing an explicit operating point.

### Data Contract against Flexible Ingestion

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Data Contract](21-Ontology.Principles#architecture-data-contract) · Layer: [Contracts Core](26-Ontology.Schema#layer-contracts-core)

Scope of the second
[Flexible Ingestion](22-Ontology.Lexicon#lexicon-flexible-ingestion) · Layer: [Contracts Core](26-Ontology.Schema#layer-contracts-core)

Rule
"data-contract" (contracts-core layer) is traded against "Flexible Ingestion" (contracts-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Flexible Ingestion" and choosing an explicit operating point.

### Schema Contract against Schema Flexibility

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Schema Contract](21-Ontology.Principles#architecture-schema-contract) · Layer: [Contracts Core](26-Ontology.Schema#layer-contracts-core)

Scope of the second
[Schema Flexibility](22-Ontology.Lexicon#lexicon-schema-flexibility) · Layer: [Contracts Core](26-Ontology.Schema#layer-contracts-core)

Rule
"schema-contract" (contracts-core layer) is traded against "Schema Flexibility" (contracts-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Schema Flexibility" and choosing an explicit operating point.

### Semantic Contracts against Cross-Domain Translation

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Semantic Contracts](21-Ontology.Principles#architecture-semantic-contracts) · Layer: [Contracts Core](26-Ontology.Schema#layer-contracts-core)

Scope of the second
[Cross-Domain Translation](22-Ontology.Lexicon#lexicon-cross-domain-translation) · Layer: [Contracts Core](26-Ontology.Schema#layer-contracts-core)

Rule
"semantic-contracts" (contracts-core layer) is traded against "Cross-Domain Translation" (contracts-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Cross-Domain Translation" and choosing an explicit operating point.

### Preconditions against Permissive APIs

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Preconditions](21-Ontology.Principles#architecture-preconditions) · Layer: [Contracts Core](26-Ontology.Schema#layer-contracts-core)

Scope of the second
[Permissive APIs](22-Ontology.Lexicon#lexicon-permissive-apis) · Layer: [Contracts Core](26-Ontology.Schema#layer-contracts-core)

Rule
"preconditions" (contracts-core layer) is traded against "Permissive APIs" (contracts-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Permissive APIs" and choosing an explicit operating point.

### Postconditions against Runtime Cost

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Postconditions](21-Ontology.Principles#architecture-postconditions) · Layer: [Contracts Core](26-Ontology.Schema#layer-contracts-core)

Scope of the second
[Runtime Cost](22-Ontology.Lexicon#lexicon-runtime-cost) · Layer: [Contracts Core](26-Ontology.Schema#layer-contracts-core)

Rule
"postconditions" (contracts-core layer) is traded against "Runtime Cost" (contracts-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Runtime Cost" and choosing an explicit operating point.

### Invariant against Flexibility

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Invariant](21-Ontology.Principles#architecture-invariant) · Layer: [Contracts Core](26-Ontology.Schema#layer-contracts-core)

Scope of the second
[Flexibility](22-Ontology.Lexicon#lexicon-flexibility) · Layer: [Contracts Core](26-Ontology.Schema#layer-contracts-core)

Rule
"invariant" (contracts-core layer) is traded against "Flexibility" (contracts-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Flexibility" and choosing an explicit operating point.

### Backward Compatibility against Cleanup / Simplification

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Backward Compatibility](21-Ontology.Principles#architecture-backward-compatibility) · Layer: [Contracts Core](26-Ontology.Schema#layer-contracts-core)

Scope of the second
[Cleanup / Simplification](22-Ontology.Lexicon#lexicon-cleanup-simplification) · Layer: [Contracts Core](26-Ontology.Schema#layer-contracts-core)

Rule
"backward-compatibility" (contracts-core layer) is traded against "Cleanup / Simplification" (contracts-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Cleanup / Simplification" and choosing an explicit operating point.

### Forward Compatibility against Strong Validation

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Forward Compatibility](21-Ontology.Principles#architecture-forward-compatibility) · Layer: [Contracts Core](26-Ontology.Schema#layer-contracts-core)

Scope of the second
[Strong Validation](22-Ontology.Lexicon#lexicon-strong-validation) · Layer: [Contracts Core](26-Ontology.Schema#layer-contracts-core)

Rule
"forward-compatibility" (contracts-core layer) is traded against "Strong Validation" (contracts-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Strong Validation" and choosing an explicit operating point.

### Versioning against Version Sprawl

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Versioning](21-Ontology.Principles#architecture-versioning) · Layer: [Contracts Core](26-Ontology.Schema#layer-contracts-core)

Scope of the second
[Version Sprawl](22-Ontology.Lexicon#lexicon-version-sprawl) · Layer: [Contracts Core](26-Ontology.Schema#layer-contracts-core)

Rule
"versioning" (contracts-core layer) is traded against "Version Sprawl" (contracts-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Version Sprawl" and choosing an explicit operating point.

### Protocol Compatibility against Protocol Optimization

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Protocol Compatibility](21-Ontology.Principles#architecture-protocol-compatibility) · Layer: [Contracts Core](26-Ontology.Schema#layer-contracts-core)

Scope of the second
[Protocol Optimization](22-Ontology.Lexicon#lexicon-protocol-optimization) · Layer: [Contracts Core](26-Ontology.Schema#layer-contracts-core)

Rule
"protocol-compatibility" (contracts-core layer) is traded against "Protocol Optimization" (contracts-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Protocol Optimization" and choosing an explicit operating point.

### Interoperability against Domain-Specific Optimization

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Interoperability](21-Ontology.Principles#architecture-interoperability) · Layer: [Contracts Core](26-Ontology.Schema#layer-contracts-core)

Scope of the second
[Domain-Specific Optimization](22-Ontology.Lexicon#lexicon-domain-specific-optimization) · Layer: [Contracts Core](26-Ontology.Schema#layer-contracts-core)

Rule
"interoperability" (contracts-core layer) is traded against "Domain-Specific Optimization" (contracts-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Domain-Specific Optimization" and choosing an explicit operating point.

### Uniform Interface against Specialized Endpoints

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Uniform Interface](21-Ontology.Principles#architecture-uniform-interface) · Layer: [Contracts Core](26-Ontology.Schema#layer-contracts-core)

Scope of the second
[Specialized Endpoints](22-Ontology.Lexicon#lexicon-specialized-endpoints) · Layer: [Contracts Core](26-Ontology.Schema#layer-contracts-core)

Rule
"uniform-interface" (contracts-core layer) is traded against "Specialized Endpoints" (contracts-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Specialized Endpoints" and choosing an explicit operating point.

### Consumer-Driven Contracts against Provider Autonomy

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Consumer-Driven Contracts](21-Ontology.Principles#architecture-consumer-driven-contracts) · Layer: [Contracts Core](26-Ontology.Schema#layer-contracts-core)

Scope of the second
[Provider Autonomy](22-Ontology.Lexicon#lexicon-provider-autonomy) · Layer: [Contracts Core](26-Ontology.Schema#layer-contracts-core)

Rule
"consumer-driven-contracts" (contracts-core layer) is traded against "Provider Autonomy" (contracts-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Provider Autonomy" and choosing an explicit operating point.

### Control Plane against Availability

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Control Plane](21-Ontology.Principles#architecture-control-plane) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Scope of the second
[Availability](22-Ontology.Lexicon#lexicon-availability) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Rule
"control-plane" (execution-core layer) is traded against "Availability" (correctness-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Availability" and choosing an explicit operating point.

### Orchestration against Centralized Coordinator Coupling

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Orchestration](21-Ontology.Principles#architecture-orchestration) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Scope of the second
[Centralized Coordinator Coupling](22-Ontology.Lexicon#lexicon-centralized-coordinator-coupling) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Rule
"orchestration" (execution-core layer) is traded against "Centralized Coordinator Coupling" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Centralized Coordinator Coupling" and choosing an explicit operating point.

### Centralized Configuration against Central Dependency Risk

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Centralized Configuration](21-Ontology.Principles#architecture-centralized-configuration) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Scope of the second
[Central Dependency Risk](22-Ontology.Lexicon#lexicon-central-dependency-risk) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Rule
"centralized-configuration" (execution-core layer) is traded against "Central Dependency Risk" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Central Dependency Risk" and choosing an explicit operating point.

### Centralized Authentication against Identity Provider Availability

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Centralized Authentication](21-Ontology.Principles#architecture-centralized-authentication) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Scope of the second
[Identity Provider Availability](22-Ontology.Lexicon#lexicon-identity-provider-availability) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Rule
"centralized-authentication" (execution-core layer) is traded against "Identity Provider Availability" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Identity Provider Availability" and choosing an explicit operating point.

### Centralized Logging against Cost/Personal Data Exposure

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Centralized Logging](21-Ontology.Principles#architecture-centralized-logging) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Scope of the second
[Cost/Personal Data Exposure](22-Ontology.Lexicon#lexicon-cost-personal-data-exposure) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Rule
"centralized-logging" (execution-core layer) is traded against "Cost/Personal Data Exposure" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Cost/Personal Data Exposure" and choosing an explicit operating point.

### Decentralization against Governance

- Mechanism: [scope-separation](26-Ontology.Schema#vocabulary-resolution-mechanism-scope-separation)
- Derived from the layers

Details

Scope of the first
[Decentralization](21-Ontology.Principles#architecture-decentralization) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Scope of the second
[Governance](21-Ontology.Principles#architecture-governance) · Layer: [Security Core](26-Ontology.Schema#layer-security-core)

Rule
"decentralization" governs the execution-core layer and "Governance" the security-core layer — two principles in different layers; apply each within its own layer instead of trading one off inside the other.

### Decentralization against Consistency

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Decentralization](21-Ontology.Principles#architecture-decentralization) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Scope of the second
[Consistency](21-Ontology.Principles#architecture-consistency) · Layer: [Atomic Boundary](26-Ontology.Schema#layer-atomic-boundary)

Rule
"decentralization" (execution-core layer) is traded against "Consistency" (atomic-boundary layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Consistency" and choosing an explicit operating point.

### Leader Election against Availability

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Leader Election](21-Ontology.Principles#architecture-leader-election) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Scope of the second
[Availability](22-Ontology.Lexicon#lexicon-availability) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Rule
"leader-election" (execution-core layer) is traded against "Availability" (correctness-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Availability" and choosing an explicit operating point.

### Consensus against Latency

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Consensus](21-Ontology.Principles#architecture-consensus) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Scope of the second
[Latency](21-Ontology.Principles#architecture-latency) · Layer: [Performance Core](26-Ontology.Schema#layer-performance-core)

Rule
"consensus" (execution-core layer) is traded against "Latency" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Latency" and choosing an explicit operating point.

### Consensus against Availability

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Consensus](21-Ontology.Principles#architecture-consensus) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Scope of the second
[Availability](22-Ontology.Lexicon#lexicon-availability) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Rule
"consensus" (execution-core layer) is traded against "Availability" (correctness-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Availability" and choosing an explicit operating point.

### Choreography against Traceability

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Choreography](21-Ontology.Principles#architecture-choreography) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Scope of the second
[Traceability](21-Ontology.Principles#architecture-traceability) · Layer: [Observability](26-Ontology.Schema#layer-observability)

Rule
"choreography" (execution-core layer) is traded against "Traceability" (observability layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Traceability" and choosing an explicit operating point.

### Determinism against Runtime Adaptivity

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Determinism](21-Ontology.Principles#architecture-determinism) · Layer: [Computation Core](26-Ontology.Schema#layer-computation-core)

Scope of the second
[Runtime Adaptivity](22-Ontology.Lexicon#lexicon-runtime-adaptivity) · Layer: [Computation Core](26-Ontology.Schema#layer-computation-core)

Rule
"determinism" (computation-core layer) is traded against "Runtime Adaptivity" (computation-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Runtime Adaptivity" and choosing an explicit operating point.

### Predictability against Dynamic Runtime Behavior

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Predictability](21-Ontology.Principles#architecture-predictability) · Layer: [Computation Core](26-Ontology.Schema#layer-computation-core)

Scope of the second
[Dynamic Runtime Behavior](22-Ontology.Lexicon#lexicon-dynamic-runtime-behavior) · Layer: [Computation Core](26-Ontology.Schema#layer-computation-core)

Rule
"predictability" (computation-core layer) is traded against "Dynamic Runtime Behavior" (computation-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Dynamic Runtime Behavior" and choosing an explicit operating point.

### Referential Transparency against Stateful IO

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Referential Transparency](21-Ontology.Principles#architecture-referential-transparency) · Layer: [Computation Core](26-Ontology.Schema#layer-computation-core)

Scope of the second
[Stateful IO](22-Ontology.Lexicon#lexicon-stateful-io) · Layer: [Computation Core](26-Ontology.Schema#layer-computation-core)

Rule
"referential-transparency" (computation-core layer) is traded against "Stateful IO" (computation-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Stateful IO" and choosing an explicit operating point.

### Pure Functions against Stateful Operations

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Pure Functions](21-Ontology.Principles#architecture-pure-functions) · Layer: [Computation Core](26-Ontology.Schema#layer-computation-core)

Scope of the second
[Stateful Operations](22-Ontology.Lexicon#lexicon-stateful-operations) · Layer: [Computation Core](26-Ontology.Schema#layer-computation-core)

Rule
"pure-functions" (computation-core layer) is traded against "Stateful Operations" (computation-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Stateful Operations" and choosing an explicit operating point.

### Immutability against Allocation Cost

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Immutability](21-Ontology.Principles#architecture-immutability) · Layer: [Computation Core](26-Ontology.Schema#layer-computation-core)

Scope of the second
[Allocation Cost](22-Ontology.Lexicon#lexicon-allocation-cost) · Layer: [Computation Core](26-Ontology.Schema#layer-computation-core)

Rule
"immutability" (computation-core layer) is traded against "Allocation Cost" (computation-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Allocation Cost" and choosing an explicit operating point.

### Reproducibility against Continuous Updates

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Reproducibility](21-Ontology.Principles#architecture-reproducibility) · Layer: [Computation Core](26-Ontology.Schema#layer-computation-core)

Scope of the second
[Continuous Updates](22-Ontology.Lexicon#lexicon-continuous-updates) · Layer: [Computation Core](26-Ontology.Schema#layer-computation-core)

Rule
"reproducibility" (computation-core layer) is traded against "Continuous Updates" (computation-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Continuous Updates" and choosing an explicit operating point.

### Repeatability against Real-World Variability

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Repeatability](21-Ontology.Principles#architecture-repeatability) · Layer: [Computation Core](26-Ontology.Schema#layer-computation-core)

Scope of the second
[Real-World Variability](22-Ontology.Lexicon#lexicon-real-world-variability) · Layer: [Computation Core](26-Ontology.Schema#layer-computation-core)

Rule
"repeatability" (computation-core layer) is traded against "Real-World Variability" (computation-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Real-World Variability" and choosing an explicit operating point.

### Correctness against Delivery Speed

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Correctness](21-Ontology.Principles#architecture-correctness) · Layer: [Computation Core](26-Ontology.Schema#layer-computation-core)

Scope of the second
[Delivery Speed](22-Ontology.Lexicon#lexicon-delivery-speed) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Rule
"correctness" (computation-core layer) is traded against "Delivery Speed" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Delivery Speed" and choosing an explicit operating point.

### Formal Verification against Cost/Complexity

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Formal Verification](21-Ontology.Principles#architecture-formal-verification) · Layer: [Computation Core](26-Ontology.Schema#layer-computation-core)

Scope of the second
[Cost/Complexity](22-Ontology.Lexicon#lexicon-cost-complexity) · Layer: [Computation Core](26-Ontology.Schema#layer-computation-core)

Rule
"formal-verification" (computation-core layer) is traded against "Cost/Complexity" (computation-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Cost/Complexity" and choosing an explicit operating point.

### Specification-Based Testing against Spec Maintenance

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Specification-Based Testing](21-Ontology.Principles#architecture-specification-based-testing) · Layer: [Computation Core](26-Ontology.Schema#layer-computation-core)

Scope of the second
[Spec Maintenance](22-Ontology.Lexicon#lexicon-spec-maintenance) · Layer: [Computation Core](26-Ontology.Schema#layer-computation-core)

Rule
"specification-based-testing" (computation-core layer) is traded against "Spec Maintenance" (computation-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Spec Maintenance" and choosing an explicit operating point.

### Property-Based Testing against Shrinking/Debug Complexity

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Property-Based Testing](21-Ontology.Principles#architecture-property-based-testing) · Layer: [Computation Core](26-Ontology.Schema#layer-computation-core)

Scope of the second
[Shrinking/Debug Complexity](22-Ontology.Lexicon#lexicon-shrinking-debug-complexity) · Layer: [Computation Core](26-Ontology.Schema#layer-computation-core)

Rule
"property-based-testing" (computation-core layer) is traded against "Shrinking/Debug Complexity" (computation-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Shrinking/Debug Complexity" and choosing an explicit operating point.

### Static Analysis against False Positives

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Static Analysis](21-Ontology.Principles#architecture-static-analysis) · Layer: [Computation Core](26-Ontology.Schema#layer-computation-core)

Scope of the second
[False Positives](22-Ontology.Lexicon#lexicon-false-positives) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Rule
"static-analysis" (computation-core layer) is traded against "False Positives" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "False Positives" and choosing an explicit operating point.

### Testability against Encapsulation Extremes

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Testability](21-Ontology.Principles#architecture-testability) · Layer: [Computation Core](26-Ontology.Schema#layer-computation-core)

Scope of the second
[Encapsulation Extremes](22-Ontology.Lexicon#lexicon-encapsulation-extremes) · Layer: [Computation Core](26-Ontology.Schema#layer-computation-core)

Rule
"testability" (computation-core layer) is traded against "Encapsulation Extremes" (computation-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Encapsulation Extremes" and choosing an explicit operating point.

### Validation against Iteration Speed

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Validation](21-Ontology.Principles#architecture-validation) · Layer: [Computation Core](26-Ontology.Schema#layer-computation-core)

Scope of the second
[Iteration Speed](22-Ontology.Lexicon#lexicon-iteration-speed) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Rule
"validation" (computation-core layer) is traded against "Iteration Speed" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Iteration Speed" and choosing an explicit operating point.

### Verification against Cost

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Verification](21-Ontology.Principles#architecture-verification) · Layer: [Computation Core](26-Ontology.Schema#layer-computation-core)

Scope of the second
[Cost](22-Ontology.Lexicon#lexicon-cost) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Rule
"verification" (computation-core layer) is traded against "Cost" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Cost" and choosing an explicit operating point.

### Portability against Platform Optimization

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Portability](21-Ontology.Principles#architecture-portability) · Layer: [Resource Core](26-Ontology.Schema#layer-resource-core)

Scope of the second
[Platform Optimization](22-Ontology.Lexicon#lexicon-platform-optimization) · Layer: [Resource Core](26-Ontology.Schema#layer-resource-core)

Rule
"portability" (resource-core layer) is traded against "Platform Optimization" (resource-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Platform Optimization" and choosing an explicit operating point.

### Platform Independence against Native Optimization

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Platform Independence](21-Ontology.Principles#architecture-platform-independence) · Layer: [Resource Core](26-Ontology.Schema#layer-resource-core)

Scope of the second
[Native Optimization](22-Ontology.Lexicon#lexicon-native-optimization) · Layer: [Resource Core](26-Ontology.Schema#layer-resource-core)

Rule
"platform-independence" (resource-core layer) is traded against "Native Optimization" (resource-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Native Optimization" and choosing an explicit operating point.

### Environment Parity against Cost

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Environment Parity](21-Ontology.Principles#architecture-environment-parity) · Layer: [Resource Core](26-Ontology.Schema#layer-resource-core)

Scope of the second
[Cost](22-Ontology.Lexicon#lexicon-cost) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Rule
"environment-parity" (resource-core layer) is traded against "Cost" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Cost" and choosing an explicit operating point.

### Containerization against Image Complexity

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Containerization](21-Ontology.Principles#architecture-containerization) · Layer: [Resource Core](26-Ontology.Schema#layer-resource-core)

Scope of the second
[Image Complexity](22-Ontology.Lexicon#lexicon-image-complexity) · Layer: [Resource Core](26-Ontology.Schema#layer-resource-core)

Rule
"containerization" (resource-core layer) is traded against "Image Complexity" (resource-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Image Complexity" and choosing an explicit operating point.

### Infrastructure as Code against Tooling Complexity

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Infrastructure as Code](21-Ontology.Principles#architecture-infrastructure-as-code) · Layer: [Resource Core](26-Ontology.Schema#layer-resource-core)

Scope of the second
[Tooling Complexity](22-Ontology.Lexicon#lexicon-tooling-complexity) · Layer: [Human Factors](26-Ontology.Schema#layer-human-factors)

Rule
"infrastructure-as-code" (resource-core layer) is traded against "Tooling Complexity" (human-factors layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Tooling Complexity" and choosing an explicit operating point.

### Standards Compliance against Innovation/Flexibility

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Standards Compliance](21-Ontology.Principles#architecture-standards-compliance) · Layer: [Resource Core](26-Ontology.Schema#layer-resource-core)

Scope of the second
[Innovation/Flexibility](22-Ontology.Lexicon#lexicon-innovation-flexibility) · Layer: [Resource Core](26-Ontology.Schema#layer-resource-core)

Rule
"standards-compliance" (resource-core layer) is traded against "Innovation/Flexibility" (resource-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Innovation/Flexibility" and choosing an explicit operating point.

### Protocol Independence against Protocol-Specific Features

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Protocol Independence](21-Ontology.Principles#architecture-protocol-independence) · Layer: [Resource Core](26-Ontology.Schema#layer-resource-core)

Scope of the second
[Protocol-Specific Features](22-Ontology.Lexicon#lexicon-protocol-specific-features) · Layer: [Resource Core](26-Ontology.Schema#layer-resource-core)

Rule
"protocol-independence" (resource-core layer) is traded against "Protocol-Specific Features" (resource-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Protocol-Specific Features" and choosing an explicit operating point.

### Configuration Externalization against Config Sprawl

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Configuration Externalization](21-Ontology.Principles#architecture-configuration-externalization) · Layer: [Resource Core](26-Ontology.Schema#layer-resource-core)

Scope of the second
[Config Sprawl](22-Ontology.Lexicon#lexicon-config-sprawl) · Layer: [Resource Core](26-Ontology.Schema#layer-resource-core)

Rule
"configuration-externalization" (resource-core layer) is traded against "Config Sprawl" (resource-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Config Sprawl" and choosing an explicit operating point.

### Immutable Infrastructure against Deploy Time

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Immutable Infrastructure](21-Ontology.Principles#architecture-immutable-infrastructure) · Layer: [Resource Core](26-Ontology.Schema#layer-resource-core)

Scope of the second
[Deploy Time](22-Ontology.Lexicon#lexicon-deploy-time) · Layer: [Resource Core](26-Ontology.Schema#layer-resource-core)

Rule
"immutable-infrastructure" (resource-core layer) is traded against "Deploy Time" (resource-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Deploy Time" and choosing an explicit operating point.

### Single Responsibility Principle (SRP) against Excessive Fragmentation

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Single Responsibility Principle (SRP)](21-Ontology.Principles#architecture-single-responsibility) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Scope of the second
[Excessive Fragmentation](22-Ontology.Lexicon#lexicon-excessive-fragmentation) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Rule
"single-responsibility" (structural-core layer) is traded against "Excessive Fragmentation" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Excessive Fragmentation" and choosing an explicit operating point.

### Separation of Concerns against Over-Layering

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Separation of Concerns](21-Ontology.Principles#architecture-separation-of-concerns) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Scope of the second
[Over-Layering](22-Ontology.Lexicon#lexicon-over-layering) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Rule
"separation-of-concerns" (structural-core layer) is traded against "Over-Layering" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Over-Layering" and choosing an explicit operating point.

### Do Not Repeat Yourself (DRY) against Simplicity

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Do Not Repeat Yourself (DRY)](21-Ontology.Principles#architecture-duplicate-code) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Scope of the second
[Simplicity](22-Ontology.Lexicon#lexicon-simplicity) · Layer: [Human Factors](26-Ontology.Schema#layer-human-factors)

Rule
"duplicate-code" (structural-core layer) is traded against "Simplicity" (human-factors layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Simplicity" and choosing an explicit operating point.

### High Cohesion against Over-Specialization

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[High Cohesion](21-Ontology.Principles#architecture-high-cohesion) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Scope of the second
[Over-Specialization](22-Ontology.Lexicon#lexicon-over-specialization) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Rule
"high-cohesion" (structural-core layer) is traded against "Over-Specialization" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Over-Specialization" and choosing an explicit operating point.

### Low Coupling against Runtime Indirection

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Low Coupling](21-Ontology.Principles#architecture-low-coupling) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Scope of the second
[Runtime Indirection](22-Ontology.Lexicon#lexicon-runtime-indirection) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Rule
"low-coupling" (structural-core layer) is traded against "Runtime Indirection" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Runtime Indirection" and choosing an explicit operating point.

### Encapsulation against Debuggability

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Encapsulation](21-Ontology.Principles#architecture-encapsulation) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Scope of the second
[Debuggability](22-Ontology.Lexicon#lexicon-debuggability) · Layer: [Observability](26-Ontology.Schema#layer-observability)

Rule
"encapsulation" (structural-core layer) is traded against "Debuggability" (observability layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Debuggability" and choosing an explicit operating point.

### Information Hiding against Observability

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Information Hiding](21-Ontology.Principles#architecture-information-hiding) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Scope of the second
[Observability](21-Ontology.Principles#architecture-observability) · Layer: [Observability](26-Ontology.Schema#layer-observability)

Rule
"information-hiding" (structural-core layer) is traded against "Observability" (observability layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Observability" and choosing an explicit operating point.

### Abstraction against Simplicity

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Abstraction](21-Ontology.Principles#architecture-abstraction) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Scope of the second
[Simplicity](22-Ontology.Lexicon#lexicon-simplicity) · Layer: [Human Factors](26-Ontology.Schema#layer-human-factors)

Rule
"abstraction" (structural-core layer) is traded against "Simplicity" (human-factors layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Simplicity" and choosing an explicit operating point.

### Modularity against Cross-Cutting Concerns

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Modularity](21-Ontology.Principles#architecture-modularity) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Scope of the second
[Cross-Cutting Concerns](22-Ontology.Lexicon#lexicon-cross-cutting-concerns) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Rule
"modularity" (structural-core layer) is traded against "Cross-Cutting Concerns" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Cross-Cutting Concerns" and choosing an explicit operating point.

### Composability against Performance Overhead

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Composability](21-Ontology.Principles#architecture-composability) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Scope of the second
[Performance Overhead](22-Ontology.Lexicon#lexicon-performance-overhead) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Rule
"composability" (structural-core layer) is traded against "Performance Overhead" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Performance Overhead" and choosing an explicit operating point.

### Composition Over Inheritance against Simplicity for Trivial Reuse

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Composition Over Inheritance](21-Ontology.Principles#architecture-composition-over-inheritance) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Scope of the second
[Simplicity for Trivial Reuse](22-Ontology.Lexicon#lexicon-simplicity-for-trivial-reuse) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Rule
"composition-over-inheritance" (structural-core layer) is traded against "Simplicity for Trivial Reuse" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Simplicity for Trivial Reuse" and choosing an explicit operating point.

### Reusability against YAGNI

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Reusability](21-Ontology.Principles#architecture-reusability) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Scope of the second
[YAGNI](22-Ontology.Lexicon#lexicon-yagni) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Rule
"reusability" (structural-core layer) is traded against "YAGNI" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "YAGNI" and choosing an explicit operating point.

### Reusability against Over-Generalization

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Reusability](21-Ontology.Principles#architecture-reusability) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Scope of the second
[Over-Generalization](22-Ontology.Lexicon#lexicon-over-generalization) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Rule
"reusability" (structural-core layer) is traded against "Over-Generalization" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Over-Generalization" and choosing an explicit operating point.

### Replaceability against Deep Optimization

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Replaceability](21-Ontology.Principles#architecture-replaceability) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Scope of the second
[Deep Optimization](22-Ontology.Lexicon#lexicon-deep-optimization) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Rule
"replaceability" (structural-core layer) is traded against "Deep Optimization" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Deep Optimization" and choosing an explicit operating point.

### Interchangeability against Specialized Optimization

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Interchangeability](21-Ontology.Principles#architecture-interchangeability) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Scope of the second
[Specialized Optimization](22-Ontology.Lexicon#lexicon-specialized-optimization) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Rule
"interchangeability" (structural-core layer) is traded against "Specialized Optimization" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Specialized Optimization" and choosing an explicit operating point.

### Independence against Coordination Cost

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Independence](21-Ontology.Principles#architecture-independence) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Scope of the second
[Coordination Cost](22-Ontology.Lexicon#lexicon-coordination-cost) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Rule
"independence" (structural-core layer) is traded against "Coordination Cost" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Coordination Cost" and choosing an explicit operating point.

### Autonomy against Governance

- Mechanism: [scope-separation](26-Ontology.Schema#vocabulary-resolution-mechanism-scope-separation)
- Derived from the layers

Details

Scope of the first
[Autonomy](21-Ontology.Principles#architecture-autonomy) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Scope of the second
[Governance](21-Ontology.Principles#architecture-governance) · Layer: [Security Core](26-Ontology.Schema#layer-security-core)

Rule
"autonomy" governs the structural-core layer and "Governance" the security-core layer — two principles in different layers; apply each within its own layer instead of trading one off inside the other.

### Autonomy against Standardization

- Mechanism: [scope-separation](26-Ontology.Schema#vocabulary-resolution-mechanism-scope-separation)
- Derived from the layers

Details

Scope of the first
[Autonomy](21-Ontology.Principles#architecture-autonomy) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Scope of the second
[Standardization](21-Ontology.Principles#architecture-standardization) · Layer: [Evolution Principles](26-Ontology.Schema#layer-evolution-principles)

Rule
"autonomy" governs the structural-core layer and "Standardization" the evolution-principles layer — two principles in different layers; apply each within its own layer instead of trading one off inside the other.

### Autonomy against Global Consistency

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Autonomy](21-Ontology.Principles#architecture-autonomy) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Scope of the second
[Global Consistency](22-Ontology.Lexicon#lexicon-global-consistency) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Rule
"autonomy" (structural-core layer) is traded against "Global Consistency" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Global Consistency" and choosing an explicit operating point.

### Interface Segregation Principle (ISP) against Interface Proliferation

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Interface Segregation Principle (ISP)](21-Ontology.Principles#architecture-interface-segregation) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Scope of the second
[Interface Proliferation](22-Ontology.Lexicon#lexicon-interface-proliferation) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Rule
"interface-segregation" (structural-core layer) is traded against "Interface Proliferation" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Interface Proliferation" and choosing an explicit operating point.

### Dependency Inversion Principle (DIP) against Runtime Indirection

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Dependency Inversion Principle (DIP)](21-Ontology.Principles#architecture-dependency-inversion) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Scope of the second
[Runtime Indirection](22-Ontology.Lexicon#lexicon-runtime-indirection) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Rule
"dependency-inversion" (structural-core layer) is traded against "Runtime Indirection" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Runtime Indirection" and choosing an explicit operating point.

### Open/Closed Principle (OCP) against Simplicity

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Open/Closed Principle (OCP)](21-Ontology.Principles#architecture-open-closed) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Scope of the second
[Simplicity](22-Ontology.Lexicon#lexicon-simplicity) · Layer: [Human Factors](26-Ontology.Schema#layer-human-factors)

Rule
"open-closed" (structural-core layer) is traded against "Simplicity" (human-factors layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Simplicity" and choosing an explicit operating point.

### Liskov Substitution Principle (LSP) against Narrow Specialized Behavior

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Liskov Substitution Principle (LSP)](21-Ontology.Principles#architecture-liskov-substitution) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Scope of the second
[Narrow Specialized Behavior](22-Ontology.Lexicon#lexicon-narrow-specialized-behavior) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Rule
"liskov-substitution" (structural-core layer) is traded against "Narrow Specialized Behavior" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Narrow Specialized Behavior" and choosing an explicit operating point.

### Polymorphism against Traceability

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Polymorphism](21-Ontology.Principles#architecture-polymorphism) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Scope of the second
[Traceability](21-Ontology.Principles#architecture-traceability) · Layer: [Observability](26-Ontology.Schema#layer-observability)

Rule
"polymorphism" (structural-core layer) is traded against "Traceability" (observability layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Traceability" and choosing an explicit operating point.

### Event-Driven Architecture against Debuggability

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Event-Driven Architecture](21-Ontology.Principles#architecture-event-driven-architecture) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Scope of the second
[Debuggability](22-Ontology.Lexicon#lexicon-debuggability) · Layer: [Observability](26-Ontology.Schema#layer-observability)

Rule
"event-driven-architecture" (execution-core layer) is traded against "Debuggability" (observability layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Debuggability" and choosing an explicit operating point.

### Event-Driven Architecture against Strong Consistency

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Event-Driven Architecture](21-Ontology.Principles#architecture-event-driven-architecture) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Scope of the second
[Strong Consistency](22-Ontology.Lexicon#lexicon-strong-consistency) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Rule
"event-driven-architecture" (execution-core layer) is traded against "Strong Consistency" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Strong Consistency" and choosing an explicit operating point.

### Publish/Subscribe Pattern against Delivery Ordering

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Publish/Subscribe Pattern](21-Ontology.Principles#architecture-publish-subscribe-pattern) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Scope of the second
[Delivery Ordering](22-Ontology.Lexicon#lexicon-delivery-ordering) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Rule
"publish-subscribe-pattern" (execution-core layer) is traded against "Delivery Ordering" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Delivery Ordering" and choosing an explicit operating point.

### Message Queue against Latency

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Message Queue](21-Ontology.Principles#architecture-message-queue) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Scope of the second
[Latency](21-Ontology.Principles#architecture-latency) · Layer: [Performance Core](26-Ontology.Schema#layer-performance-core)

Rule
"message-queue" (execution-core layer) is traded against "Latency" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Latency" and choosing an explicit operating point.

### Message Broker against Operational Dependency

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Message Broker](21-Ontology.Principles#architecture-message-broker) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Scope of the second
[Operational Dependency](22-Ontology.Lexicon#lexicon-operational-dependency) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Rule
"message-broker" (execution-core layer) is traded against "Operational Dependency" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Operational Dependency" and choosing an explicit operating point.

### Event Bus against Event Storm / Traceability

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Event Bus](21-Ontology.Principles#architecture-event-bus) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Scope of the second
[Event Storm / Traceability](22-Ontology.Lexicon#lexicon-event-storm-traceability) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Rule
"event-bus" (execution-core layer) is traded against "Event Storm / Traceability" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Event Storm / Traceability" and choosing an explicit operating point.

### Event Stream against Storage Volume

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Event Stream](21-Ontology.Principles#architecture-event-stream) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Scope of the second
[Storage Volume](22-Ontology.Lexicon#lexicon-storage-volume) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Rule
"event-stream" (execution-core layer) is traded against "Storage Volume" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Storage Volume" and choosing an explicit operating point.

### Event Sourcing against Query Complexity

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Event Sourcing](21-Ontology.Principles#architecture-event-sourcing) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Scope of the second
[Query Complexity](22-Ontology.Lexicon#lexicon-query-complexity) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Rule
"event-sourcing" (execution-core layer) is traded against "Query Complexity" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Query Complexity" and choosing an explicit operating point.

### Command Query Responsibility Segregation (CQRS) against Eventual Consistency

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Command Query Responsibility Segregation (CQRS)](21-Ontology.Principles#architecture-command-query-responsibility-segregation) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Scope of the second
[Eventual Consistency](21-Ontology.Principles#architecture-eventual-consistency) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Rule
"command-query-responsibility-segregation" (execution-core layer) is traded against "Eventual Consistency" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Eventual Consistency" and choosing an explicit operating point.

### Domain Events against Event Granularity

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Domain Events](21-Ontology.Principles#architecture-domain-events) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Scope of the second
[Event Granularity](22-Ontology.Lexicon#lexicon-event-granularity) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Rule
"domain-events" (execution-core layer) is traded against "Event Granularity" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Event Granularity" and choosing an explicit operating point.

### Integration Events against Duplication with Domain Events

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Integration Events](21-Ontology.Principles#architecture-integration-events) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Scope of the second
[Duplication with Domain Events](22-Ontology.Lexicon#lexicon-duplication-with-domain-events) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Rule
"integration-events" (execution-core layer) is traded against "Duplication with Domain Events" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Duplication with Domain Events" and choosing an explicit operating point.

### Asynchronous Communication against Immediate Consistency

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Asynchronous Communication](21-Ontology.Principles#architecture-asynchronous-communication) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Scope of the second
[Immediate Consistency](22-Ontology.Lexicon#lexicon-immediate-consistency) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Rule
"asynchronous-communication" (execution-core layer) is traded against "Immediate Consistency" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Immediate Consistency" and choosing an explicit operating point.

### Eventual Consistency against User Expectations

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Eventual Consistency](21-Ontology.Principles#architecture-eventual-consistency) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Scope of the second
[User Expectations](22-Ontology.Lexicon#lexicon-user-expectations) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Rule
"eventual-consistency" (execution-core layer) is traded against "User Expectations" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "User Expectations" and choosing an explicit operating point.

### Eventual Consistency against Strong Immediate Consistency

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Eventual Consistency](21-Ontology.Principles#architecture-eventual-consistency) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Scope of the second
[Strong Immediate Consistency](22-Ontology.Lexicon#lexicon-strong-immediate-consistency) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Rule
"eventual-consistency" (execution-core layer) is traded against "Strong Immediate Consistency" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Strong Immediate Consistency" and choosing an explicit operating point.

### Saga Pattern against Workflow Complexity

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Saga Pattern](21-Ontology.Principles#architecture-saga-pattern) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Scope of the second
[Workflow Complexity](22-Ontology.Lexicon#lexicon-workflow-complexity) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Rule
"saga-pattern" (execution-core layer) is traded against "Workflow Complexity" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Workflow Complexity" and choosing an explicit operating point.

### Outbox Pattern against Relay Complexity

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Outbox Pattern](21-Ontology.Principles#architecture-outbox-pattern) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Scope of the second
[Relay Complexity](22-Ontology.Lexicon#lexicon-relay-complexity) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Rule
"outbox-pattern" (execution-core layer) is traded against "Relay Complexity" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Relay Complexity" and choosing an explicit operating point.

### Compensating Transaction against Business Complexity

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Compensating Transaction](21-Ontology.Principles#architecture-compensating-transaction) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Scope of the second
[Business Complexity](22-Ontology.Lexicon#lexicon-business-complexity) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Rule
"compensating-transaction" (execution-core layer) is traded against "Business Complexity" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Business Complexity" and choosing an explicit operating point.

### Append-Only Log against Storage Growth

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Append-Only Log](21-Ontology.Principles#architecture-append-only-log) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Scope of the second
[Storage Growth](22-Ontology.Lexicon#lexicon-storage-growth) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Rule
"append-only-log" (execution-core layer) is traded against "Storage Growth" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Storage Growth" and choosing an explicit operating point.

### Dead-Letter Queue against Operational Overhead

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Dead-Letter Queue](21-Ontology.Principles#architecture-dead-letter-queue) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Scope of the second
[Operational Overhead](22-Ontology.Lexicon#lexicon-operational-overhead) · Layer: [Resource Core](26-Ontology.Schema#layer-resource-core)

Rule
"dead-letter-queue" (execution-core layer) is traded against "Operational Overhead" (resource-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Operational Overhead" and choosing an explicit operating point.

### Idempotent Consumer against State Overhead

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Idempotent Consumer](21-Ontology.Principles#architecture-idempotent-consumer) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Scope of the second
[State Overhead](22-Ontology.Lexicon#lexicon-state-overhead) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Rule
"idempotent-consumer" (execution-core layer) is traded against "State Overhead" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "State Overhead" and choosing an explicit operating point.

### Competing Consumers against Ordering

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Competing Consumers](21-Ontology.Principles#architecture-competing-consumers) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Scope of the second
[Ordering](22-Ontology.Lexicon#lexicon-ordering) · Layer: [Causality Core](26-Ontology.Schema#layer-causality-core)

Rule
"competing-consumers" (execution-core layer) is traded against "Ordering" (causality-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Ordering" and choosing an explicit operating point.

### Defensive Programming against Verbosity

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Defensive Programming](21-Ontology.Principles#architecture-defensive-programming) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Scope of the second
[Verbosity](22-Ontology.Lexicon#lexicon-verbosity) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Rule
"defensive-programming" (correctness-core layer) is traded against "Verbosity" (correctness-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Verbosity" and choosing an explicit operating point.

### Fail Fast against Graceful Degradation

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Fail Fast](21-Ontology.Principles#architecture-fail-fast) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Scope of the second
[Graceful Degradation](21-Ontology.Principles#architecture-graceful-degradation) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Rule
"fail-fast" (correctness-core layer) is traded against "Graceful Degradation" (correctness-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Graceful Degradation" and choosing an explicit operating point.

### Fail Safe against Availability

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Fail Safe](21-Ontology.Principles#architecture-fail-safe) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Scope of the second
[Availability](22-Ontology.Lexicon#lexicon-availability) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Rule
"fail-safe" (correctness-core layer) is traded against "Availability" (correctness-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Availability" and choosing an explicit operating point.

### Fail Secure against Availability

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Fail Secure](21-Ontology.Principles#architecture-fail-secure) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Scope of the second
[Availability](22-Ontology.Lexicon#lexicon-availability) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Rule
"fail-secure" (correctness-core layer) is traded against "Availability" (correctness-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Availability" and choosing an explicit operating point.

### Graceful Degradation against Consistency / Feature Completeness

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Graceful Degradation](21-Ontology.Principles#architecture-graceful-degradation) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Scope of the second
[Consistency / Feature Completeness](22-Ontology.Lexicon#lexicon-consistency-feature-completeness) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Rule
"graceful-degradation" (correctness-core layer) is traded against "Consistency / Feature Completeness" (correctness-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Consistency / Feature Completeness" and choosing an explicit operating point.

### Fault Tolerance against Cost

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Fault Tolerance](21-Ontology.Principles#architecture-fault-tolerance) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Scope of the second
[Cost](22-Ontology.Lexicon#lexicon-cost) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Rule
"fault-tolerance" (correctness-core layer) is traded against "Cost" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Cost" and choosing an explicit operating point.

### Resilience against Complexity

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Resilience](21-Ontology.Principles#architecture-resilience) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Scope of the second
[Complexity](22-Ontology.Lexicon#lexicon-complexity) · Layer: [Human Factors](26-Ontology.Schema#layer-human-factors)

Rule
"resilience" (correctness-core layer) is traded against "Complexity" (human-factors layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Complexity" and choosing an explicit operating point.

### Robustness Principle against Strict Validation

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Robustness Principle](21-Ontology.Principles#architecture-robustness-principle) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Scope of the second
[Strict Validation](22-Ontology.Lexicon#lexicon-strict-validation) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Rule
"robustness-principle" (correctness-core layer) is traded against "Strict Validation" (correctness-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Strict Validation" and choosing an explicit operating point.

### Error Handling against Simplicity

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Error Handling](21-Ontology.Principles#architecture-error-handling) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Scope of the second
[Simplicity](22-Ontology.Lexicon#lexicon-simplicity) · Layer: [Human Factors](26-Ontology.Schema#layer-human-factors)

Rule
"error-handling" (correctness-core layer) is traded against "Simplicity" (human-factors layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Simplicity" and choosing an explicit operating point.

### Error Boundaries against Hidden Errors

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Error Boundaries](21-Ontology.Principles#architecture-error-boundaries) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Scope of the second
[Hidden Errors](22-Ontology.Lexicon#lexicon-hidden-errors) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Rule
"error-boundaries" (correctness-core layer) is traded against "Hidden Errors" (correctness-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Hidden Errors" and choosing an explicit operating point.

### Fallback Pattern against Stale/Reduced Results

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Fallback Pattern](21-Ontology.Principles#architecture-fallback-pattern) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Scope of the second
[Stale/Reduced Results](22-Ontology.Lexicon#lexicon-stale-reduced-results) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Rule
"fallback-pattern" (correctness-core layer) is traded against "Stale/Reduced Results" (correctness-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Stale/Reduced Results" and choosing an explicit operating point.

### Retry Pattern against Load Amplification

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Retry Pattern](21-Ontology.Principles#architecture-retry-pattern) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Scope of the second
[Load Amplification](22-Ontology.Lexicon#lexicon-load-amplification) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Rule
"retry-pattern" (correctness-core layer) is traded against "Load Amplification" (correctness-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Load Amplification" and choosing an explicit operating point.

### Timeout Pattern against Slow Operation Tolerance

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Timeout Pattern](21-Ontology.Principles#architecture-timeout-pattern) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Scope of the second
[Slow Operation Tolerance](22-Ontology.Lexicon#lexicon-slow-operation-tolerance) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Rule
"timeout-pattern" (correctness-core layer) is traded against "Slow Operation Tolerance" (correctness-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Slow Operation Tolerance" and choosing an explicit operating point.

### Circuit Breaker Pattern against Availability of Degraded Dependency

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Circuit Breaker Pattern](21-Ontology.Principles#architecture-circuit-breaker-pattern) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Scope of the second
[Availability of Degraded Dependency](22-Ontology.Lexicon#lexicon-availability-of-degraded-dependency) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Rule
"circuit-breaker-pattern" (correctness-core layer) is traded against "Availability of Degraded Dependency" (correctness-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Availability of Degraded Dependency" and choosing an explicit operating point.

### Bulkhead Pattern against Resource Utilization

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Bulkhead Pattern](21-Ontology.Principles#architecture-bulkhead-pattern) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Scope of the second
[Resource Utilization](21-Ontology.Principles#architecture-resource-utilization) · Layer: [Performance Core](26-Ontology.Schema#layer-performance-core)

Rule
"bulkhead-pattern" (correctness-core layer) is traded against "Resource Utilization" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Resource Utilization" and choosing an explicit operating point.

### Backpressure against Throughput

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Backpressure](21-Ontology.Principles#architecture-backpressure) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Scope of the second
[Throughput](21-Ontology.Principles#architecture-throughput) · Layer: [Performance Core](26-Ontology.Schema#layer-performance-core)

Rule
"backpressure" (correctness-core layer) is traded against "Throughput" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Throughput" and choosing an explicit operating point.

### Assessment against Time Cost

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Assessment](21-Ontology.Principles#architecture-assessment) · Layer: [Evolution Principles](26-Ontology.Schema#layer-evolution-principles)

Scope of the second
[Time Cost](22-Ontology.Lexicon#lexicon-time-cost) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Rule
"assessment" (evolution-principles layer) is traded against "Time Cost" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Time Cost" and choosing an explicit operating point.

### Architecture Review against Delivery Speed

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Architecture Review](21-Ontology.Principles#architecture-architecture-review) · Layer: [Evolution Principles](26-Ontology.Schema#layer-evolution-principles)

Scope of the second
[Delivery Speed](22-Ontology.Lexicon#lexicon-delivery-speed) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Rule
"architecture-review" (evolution-principles layer) is traded against "Delivery Speed" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Delivery Speed" and choosing an explicit operating point.

### Design Review against Iteration Speed

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Design Review](21-Ontology.Principles#architecture-design-review) · Layer: [Evolution Principles](26-Ontology.Schema#layer-evolution-principles)

Scope of the second
[Iteration Speed](22-Ontology.Lexicon#lexicon-iteration-speed) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Rule
"design-review" (evolution-principles layer) is traded against "Iteration Speed" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Iteration Speed" and choosing an explicit operating point.

### Code Review against Throughput

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Code Review](21-Ontology.Principles#architecture-code-review) · Layer: [Evolution Principles](26-Ontology.Schema#layer-evolution-principles)

Scope of the second
[Throughput](21-Ontology.Principles#architecture-throughput) · Layer: [Performance Core](26-Ontology.Schema#layer-performance-core)

Rule
"code-review" (evolution-principles layer) is traded against "Throughput" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Throughput" and choosing an explicit operating point.

### Impact Analysis against Analysis Overhead

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Impact Analysis](21-Ontology.Principles#architecture-impact-analysis) · Layer: [Evolution Principles](26-Ontology.Schema#layer-evolution-principles)

Scope of the second
[Analysis Overhead](22-Ontology.Lexicon#lexicon-analysis-overhead) · Layer: [Evolution Principles](26-Ontology.Schema#layer-evolution-principles)

Rule
"impact-analysis" (evolution-principles layer) is traded against "Analysis Overhead" (evolution-principles layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Analysis Overhead" and choosing an explicit operating point.

### Gap Analysis against Time Cost

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Gap Analysis](21-Ontology.Principles#architecture-gap-analysis) · Layer: [Evolution Principles](26-Ontology.Schema#layer-evolution-principles)

Scope of the second
[Time Cost](22-Ontology.Lexicon#lexicon-time-cost) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Rule
"gap-analysis" (evolution-principles layer) is traded against "Time Cost" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Time Cost" and choosing an explicit operating point.

### Fitness Functions against Rule Maintenance

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Fitness Functions](21-Ontology.Principles#architecture-fitness-functions) · Layer: [Evolution Principles](26-Ontology.Schema#layer-evolution-principles)

Scope of the second
[Rule Maintenance](22-Ontology.Lexicon#lexicon-rule-maintenance) · Layer: [Evolution Principles](26-Ontology.Schema#layer-evolution-principles)

Rule
"fitness-functions" (evolution-principles layer) is traded against "Rule Maintenance" (evolution-principles layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Rule Maintenance" and choosing an explicit operating point.

### Quality Attributes against Competing Attributes

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Quality Attributes](21-Ontology.Principles#architecture-quality-attributes) · Layer: [Performance Core](26-Ontology.Schema#layer-performance-core)

Scope of the second
[Competing Attributes](22-Ontology.Lexicon#lexicon-competing-attributes) · Layer: [Evolution Principles](26-Ontology.Schema#layer-evolution-principles)

Rule
"quality-attributes" (performance-core layer) is traded against "Competing Attributes" (evolution-principles layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Competing Attributes" and choosing an explicit operating point.

### Architecture Decision Records (ADR) against Documentation Maintenance

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Architecture Decision Records (ADR)](21-Ontology.Principles#architecture-architecture-decision-records) · Layer: [Evolution Principles](26-Ontology.Schema#layer-evolution-principles)

Scope of the second
[Documentation Maintenance](22-Ontology.Lexicon#lexicon-documentation-maintenance) · Layer: [Evolution Principles](26-Ontology.Schema#layer-evolution-principles)

Rule
"architecture-decision-records" (evolution-principles layer) is traded against "Documentation Maintenance" (evolution-principles layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Documentation Maintenance" and choosing an explicit operating point.

### Evolutionary Architecture against Governance Discipline

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Evolutionary Architecture](21-Ontology.Principles#architecture-evolutionary-architecture) · Layer: [Evolution Principles](26-Ontology.Schema#layer-evolution-principles)

Scope of the second
[Governance Discipline](22-Ontology.Lexicon#lexicon-governance-discipline) · Layer: [Evolution Principles](26-Ontology.Schema#layer-evolution-principles)

Rule
"evolutionary-architecture" (evolution-principles layer) is traded against "Governance Discipline" (evolution-principles layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Governance Discipline" and choosing an explicit operating point.

### Minimum Viable Architecture against Future Scalability

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Minimum Viable Architecture](21-Ontology.Principles#architecture-minimum-viable-architecture) · Layer: [Evolution Principles](26-Ontology.Schema#layer-evolution-principles)

Scope of the second
[Future Scalability](22-Ontology.Lexicon#lexicon-future-scalability) · Layer: [Evolution Principles](26-Ontology.Schema#layer-evolution-principles)

Rule
"minimum-viable-architecture" (evolution-principles layer) is traded against "Future Scalability" (evolution-principles layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Future Scalability" and choosing an explicit operating point.

### Greenfield Development against Unknown Requirements

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Greenfield Development](21-Ontology.Principles#architecture-greenfield-development) · Layer: [Evolution Principles](26-Ontology.Schema#layer-evolution-principles)

Scope of the second
[Unknown Requirements](22-Ontology.Lexicon#lexicon-unknown-requirements) · Layer: [Evolution Principles](26-Ontology.Schema#layer-evolution-principles)

Rule
"greenfield-development" (evolution-principles layer) is traded against "Unknown Requirements" (evolution-principles layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Unknown Requirements" and choosing an explicit operating point.

### Greenfield Development against Legacy Constraints

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Greenfield Development](21-Ontology.Principles#architecture-greenfield-development) · Layer: [Evolution Principles](26-Ontology.Schema#layer-evolution-principles)

Scope of the second
[Legacy Constraints](22-Ontology.Lexicon#lexicon-legacy-constraints) · Layer: [Evolution Principles](26-Ontology.Schema#layer-evolution-principles)

Rule
"greenfield-development" (evolution-principles layer) is traded against "Legacy Constraints" (evolution-principles layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Legacy Constraints" and choosing an explicit operating point.

### First-Principles Design against Reuse of Established Patterns

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[First-Principles Design](21-Ontology.Principles#architecture-first-principles-design) · Layer: [Evolution Principles](26-Ontology.Schema#layer-evolution-principles)

Scope of the second
[Reuse of Established Patterns](22-Ontology.Lexicon#lexicon-reuse-of-established-patterns) · Layer: [Evolution Principles](26-Ontology.Schema#layer-evolution-principles)

Rule
"first-principles-design" (evolution-principles layer) is traded against "Reuse of Established Patterns" (evolution-principles layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Reuse of Established Patterns" and choosing an explicit operating point.

### Reference Architecture against Team Autonomy

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Reference Architecture](21-Ontology.Principles#architecture-reference-architecture) · Layer: [Evolution Principles](26-Ontology.Schema#layer-evolution-principles)

Scope of the second
[Team Autonomy](22-Ontology.Lexicon#lexicon-team-autonomy) · Layer: [Human Factors](26-Ontology.Schema#layer-human-factors)

Rule
"reference-architecture" (evolution-principles layer) is traded against "Team Autonomy" (human-factors layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Team Autonomy" and choosing an explicit operating point.

### Pattern Consistency against Local Optimization

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Pattern Consistency](21-Ontology.Principles#architecture-pattern-consistency) · Layer: [Evolution Principles](26-Ontology.Schema#layer-evolution-principles)

Scope of the second
[Local Optimization](22-Ontology.Lexicon#lexicon-local-optimization) · Layer: [Evolution Principles](26-Ontology.Schema#layer-evolution-principles)

Rule
"pattern-consistency" (evolution-principles layer) is traded against "Local Optimization" (evolution-principles layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Local Optimization" and choosing an explicit operating point.

### Architectural Consistency against Local Autonomy

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Architectural Consistency](21-Ontology.Principles#architecture-architectural-consistency) · Layer: [Evolution Principles](26-Ontology.Schema#layer-evolution-principles)

Scope of the second
[Local Autonomy](22-Ontology.Lexicon#lexicon-local-autonomy) · Layer: [Evolution Principles](26-Ontology.Schema#layer-evolution-principles)

Rule
"architectural-consistency" (evolution-principles layer) is traded against "Local Autonomy" (evolution-principles layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Local Autonomy" and choosing an explicit operating point.

### Standardization against Innovation/Autonomy

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Standardization](21-Ontology.Principles#architecture-standardization) · Layer: [Evolution Principles](26-Ontology.Schema#layer-evolution-principles)

Scope of the second
[Innovation/Autonomy](22-Ontology.Lexicon#lexicon-innovation-autonomy) · Layer: [Evolution Principles](26-Ontology.Schema#layer-evolution-principles)

Rule
"standardization" (evolution-principles layer) is traded against "Innovation/Autonomy" (evolution-principles layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Innovation/Autonomy" and choosing an explicit operating point.

### Self-Describing Architecture against Metadata Drift

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Self-Describing Architecture](21-Ontology.Principles#architecture-self-describing-architecture) · Layer: [Declarative Core](26-Ontology.Schema#layer-declarative-core)

Scope of the second
[Metadata Drift](22-Ontology.Lexicon#lexicon-metadata-drift) · Layer: [Declarative Core](26-Ontology.Schema#layer-declarative-core)

Rule
"self-describing-architecture" (declarative-core layer) is traded against "Metadata Drift" (declarative-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Metadata Drift" and choosing an explicit operating point.

### Self-Describing API against Payload Verbosity

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Self-Describing API](21-Ontology.Principles#architecture-self-describing-api) · Layer: [Declarative Core](26-Ontology.Schema#layer-declarative-core)

Scope of the second
[Payload Verbosity](22-Ontology.Lexicon#lexicon-payload-verbosity) · Layer: [Declarative Core](26-Ontology.Schema#layer-declarative-core)

Rule
"self-describing-api" (declarative-core layer) is traded against "Payload Verbosity" (declarative-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Payload Verbosity" and choosing an explicit operating point.

### Self-Describing Structures against Size Overhead

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Self-Describing Structures](21-Ontology.Principles#architecture-self-describing-structures) · Layer: [Declarative Core](26-Ontology.Schema#layer-declarative-core)

Scope of the second
[Size Overhead](22-Ontology.Lexicon#lexicon-size-overhead) · Layer: [Declarative Core](26-Ontology.Schema#layer-declarative-core)

Rule
"self-describing-structures" (declarative-core layer) is traded against "Size Overhead" (declarative-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Size Overhead" and choosing an explicit operating point.

### Metadata-Driven Design against Debuggability

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Metadata-Driven Design](21-Ontology.Principles#architecture-metadata-driven-design) · Layer: [Declarative Core](26-Ontology.Schema#layer-declarative-core)

Scope of the second
[Debuggability](22-Ontology.Lexicon#lexicon-debuggability) · Layer: [Observability](26-Ontology.Schema#layer-observability)

Rule
"metadata-driven-design" (declarative-core layer) is traded against "Debuggability" (observability layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Debuggability" and choosing an explicit operating point.

### Declarative Configuration against Dynamic Complexity

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Declarative Configuration](21-Ontology.Principles#architecture-declarative-configuration) · Layer: [Declarative Core](26-Ontology.Schema#layer-declarative-core)

Scope of the second
[Dynamic Complexity](22-Ontology.Lexicon#lexicon-dynamic-complexity) · Layer: [Declarative Core](26-Ontology.Schema#layer-declarative-core)

Rule
"declarative-configuration" (declarative-core layer) is traded against "Dynamic Complexity" (declarative-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Dynamic Complexity" and choosing an explicit operating point.

### Convention over Configuration against Explicitness

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Convention over Configuration](21-Ontology.Principles#architecture-convention-over-configuration) · Layer: [Declarative Core](26-Ontology.Schema#layer-declarative-core)

Scope of the second
[Explicitness](22-Ontology.Lexicon#lexicon-explicitness) · Layer: [Declarative Core](26-Ontology.Schema#layer-declarative-core)

Rule
"convention-over-configuration" (declarative-core layer) is traded against "Explicitness" (declarative-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Explicitness" and choosing an explicit operating point.

### Capability Declaration against Declaration Drift

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Capability Declaration](21-Ontology.Principles#architecture-capability-declaration) · Layer: [Declarative Core](26-Ontology.Schema#layer-declarative-core)

Scope of the second
[Declaration Drift](22-Ontology.Lexicon#lexicon-declaration-drift) · Layer: [Declarative Core](26-Ontology.Schema#layer-declarative-core)

Rule
"capability-declaration" (declarative-core layer) is traded against "Declaration Drift" (declarative-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Declaration Drift" and choosing an explicit operating point.

### Manifest-Based Design against Manifest Drift

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Manifest-Based Design](21-Ontology.Principles#architecture-manifest-based-design) · Layer: [Declarative Core](26-Ontology.Schema#layer-declarative-core)

Scope of the second
[Manifest Drift](22-Ontology.Lexicon#lexicon-manifest-drift) · Layer: [Declarative Core](26-Ontology.Schema#layer-declarative-core)

Rule
"manifest-based-design" (declarative-core layer) is traded against "Manifest Drift" (declarative-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Manifest Drift" and choosing an explicit operating point.

### Homoiconicity against Readability

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Homoiconicity](21-Ontology.Principles#architecture-homoiconicity) · Layer: [Declarative Core](26-Ontology.Schema#layer-declarative-core)

Scope of the second
[Readability](22-Ontology.Lexicon#lexicon-readability) · Layer: [Human Factors](26-Ontology.Schema#layer-human-factors)

Rule
"homoiconicity" (declarative-core layer) is traded against "Readability" (human-factors layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Readability" and choosing an explicit operating point.

### Code as Data against Safety/Debuggability

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Code as Data](21-Ontology.Principles#architecture-code-as-data) · Layer: [Declarative Core](26-Ontology.Schema#layer-declarative-core)

Scope of the second
[Safety/Debuggability](22-Ontology.Lexicon#lexicon-safety-debuggability) · Layer: [Declarative Core](26-Ontology.Schema#layer-declarative-core)

Rule
"code-as-data" (declarative-core layer) is traded against "Safety/Debuggability" (declarative-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Safety/Debuggability" and choosing an explicit operating point.

### Metaprogramming against Debuggability

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Metaprogramming](21-Ontology.Principles#architecture-metaprogramming) · Layer: [Declarative Core](26-Ontology.Schema#layer-declarative-core)

Scope of the second
[Debuggability](22-Ontology.Lexicon#lexicon-debuggability) · Layer: [Observability](26-Ontology.Schema#layer-observability)

Rule
"metaprogramming" (declarative-core layer) is traded against "Debuggability" (observability layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Debuggability" and choosing an explicit operating point.

### Metaprogramming against Static Analysis

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Metaprogramming](21-Ontology.Principles#architecture-metaprogramming) · Layer: [Declarative Core](26-Ontology.Schema#layer-declarative-core)

Scope of the second
[Static Analysis](21-Ontology.Principles#architecture-static-analysis) · Layer: [Computation Core](26-Ontology.Schema#layer-computation-core)

Rule
"metaprogramming" (declarative-core layer) is traded against "Static Analysis" (computation-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Static Analysis" and choosing an explicit operating point.

### Metaprogramming against Explicit Handwritten Code

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Metaprogramming](21-Ontology.Principles#architecture-metaprogramming) · Layer: [Declarative Core](26-Ontology.Schema#layer-declarative-core)

Scope of the second
[Explicit Handwritten Code](22-Ontology.Lexicon#lexicon-explicit-handwritten-code) · Layer: [Declarative Core](26-Ontology.Schema#layer-declarative-core)

Rule
"metaprogramming" (declarative-core layer) is traded against "Explicit Handwritten Code" (declarative-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Explicit Handwritten Code" and choosing an explicit operating point.

### Reflection against Performance/Safety

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Reflection](21-Ontology.Principles#architecture-reflection) · Layer: [Declarative Core](26-Ontology.Schema#layer-declarative-core)

Scope of the second
[Performance/Safety](22-Ontology.Lexicon#lexicon-performance-safety) · Layer: [Declarative Core](26-Ontology.Schema#layer-declarative-core)

Rule
"reflection" (declarative-core layer) is traded against "Performance/Safety" (declarative-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Performance/Safety" and choosing an explicit operating point.

### Reflection against Static Analysis

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Reflection](21-Ontology.Principles#architecture-reflection) · Layer: [Declarative Core](26-Ontology.Schema#layer-declarative-core)

Scope of the second
[Static Analysis](21-Ontology.Principles#architecture-static-analysis) · Layer: [Computation Core](26-Ontology.Schema#layer-computation-core)

Rule
"reflection" (declarative-core layer) is traded against "Static Analysis" (computation-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Static Analysis" and choosing an explicit operating point.

### Introspection against Encapsulation

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Introspection](21-Ontology.Principles#architecture-introspection) · Layer: [Declarative Core](26-Ontology.Schema#layer-declarative-core)

Scope of the second
[Encapsulation](21-Ontology.Principles#architecture-encapsulation) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Rule
"introspection" (declarative-core layer) is traded against "Encapsulation" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Encapsulation" and choosing an explicit operating point.

### Compile-Time Evaluation against Build Complexity

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Compile-Time Evaluation](21-Ontology.Principles#architecture-compile-time-evaluation) · Layer: [Declarative Core](26-Ontology.Schema#layer-declarative-core)

Scope of the second
[Build Complexity](22-Ontology.Lexicon#lexicon-build-complexity) · Layer: [Declarative Core](26-Ontology.Schema#layer-declarative-core)

Rule
"compile-time-evaluation" (declarative-core layer) is traded against "Build Complexity" (declarative-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Build Complexity" and choosing an explicit operating point.

### Compile-Time Evaluation against Runtime Dynamic Evaluation

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Compile-Time Evaluation](21-Ontology.Principles#architecture-compile-time-evaluation) · Layer: [Declarative Core](26-Ontology.Schema#layer-declarative-core)

Scope of the second
[Runtime Dynamic Evaluation](22-Ontology.Lexicon#lexicon-runtime-dynamic-evaluation) · Layer: [Declarative Core](26-Ontology.Schema#layer-declarative-core)

Rule
"compile-time-evaluation" (declarative-core layer) is traded against "Runtime Dynamic Evaluation" (declarative-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Runtime Dynamic Evaluation" and choosing an explicit operating point.

### Runtime Code Generation against Security/Debugging

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Runtime Code Generation](21-Ontology.Principles#architecture-runtime-code-generation) · Layer: [Declarative Core](26-Ontology.Schema#layer-declarative-core)

Scope of the second
[Security/Debugging](22-Ontology.Lexicon#lexicon-security-debugging) · Layer: [Declarative Core](26-Ontology.Schema#layer-declarative-core)

Rule
"runtime-code-generation" (declarative-core layer) is traded against "Security/Debugging" (declarative-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Security/Debugging" and choosing an explicit operating point.

### Runtime Code Generation against Static Safety

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Runtime Code Generation](21-Ontology.Principles#architecture-runtime-code-generation) · Layer: [Declarative Core](26-Ontology.Schema#layer-declarative-core)

Scope of the second
[Static Safety](22-Ontology.Lexicon#lexicon-static-safety) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Rule
"runtime-code-generation" (declarative-core layer) is traded against "Static Safety" (correctness-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Static Safety" and choosing an explicit operating point.

### Domain-Specific Language (DSL) against Tooling/Maintenance

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Domain-Specific Language (DSL)](21-Ontology.Principles#architecture-domain-specific-language) · Layer: [Declarative Core](26-Ontology.Schema#layer-declarative-core)

Scope of the second
[Tooling/Maintenance](22-Ontology.Lexicon#lexicon-tooling-maintenance) · Layer: [Declarative Core](26-Ontology.Schema#layer-declarative-core)

Rule
"domain-specific-language" (declarative-core layer) is traded against "Tooling/Maintenance" (declarative-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Tooling/Maintenance" and choosing an explicit operating point.

### Language-Oriented Programming against Toolchain Complexity

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Language-Oriented Programming](21-Ontology.Principles#architecture-language-oriented-programming) · Layer: [Declarative Core](26-Ontology.Schema#layer-declarative-core)

Scope of the second
[Toolchain Complexity](22-Ontology.Lexicon#lexicon-toolchain-complexity) · Layer: [Declarative Core](26-Ontology.Schema#layer-declarative-core)

Rule
"language-oriented-programming" (declarative-core layer) is traded against "Toolchain Complexity" (declarative-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Toolchain Complexity" and choosing an explicit operating point.

### Language-Oriented Programming against One-Size General-Purpose Code

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Language-Oriented Programming](21-Ontology.Principles#architecture-language-oriented-programming) · Layer: [Declarative Core](26-Ontology.Schema#layer-declarative-core)

Scope of the second
[One-Size General-Purpose Code](22-Ontology.Lexicon#lexicon-one-size-general-purpose-code) · Layer: [Declarative Core](26-Ontology.Schema#layer-declarative-core)

Rule
"language-oriented-programming" (declarative-core layer) is traded against "One-Size General-Purpose Code" (declarative-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "One-Size General-Purpose Code" and choosing an explicit operating point.

### Artificial Intelligence Architecture against Determinism

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Artificial Intelligence Architecture](21-Ontology.Principles#architecture-artificial-intelligence-architecture) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Scope of the second
[Determinism](21-Ontology.Principles#architecture-determinism) · Layer: [Computation Core](26-Ontology.Schema#layer-computation-core)

Rule
"artificial-intelligence-architecture" (correctness-core layer) is traded against "Determinism" (computation-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Determinism" and choosing an explicit operating point.

### Artificial Intelligence Architecture against Explainability

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Artificial Intelligence Architecture](21-Ontology.Principles#architecture-artificial-intelligence-architecture) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Scope of the second
[Explainability](21-Ontology.Principles#architecture-explainability) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Rule
"artificial-intelligence-architecture" (correctness-core layer) is traded against "Explainability" (correctness-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Explainability" and choosing an explicit operating point.

### Machine Learning Architecture against Experimentation Speed

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Machine Learning Architecture](21-Ontology.Principles#architecture-machine-learning-architecture) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Scope of the second
[Experimentation Speed](22-Ontology.Lexicon#lexicon-experimentation-speed) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Rule
"machine-learning-architecture" (correctness-core layer) is traded against "Experimentation Speed" (correctness-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Experimentation Speed" and choosing an explicit operating point.

### Model Governance against Experiment Velocity

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Model Governance](21-Ontology.Principles#architecture-model-governance) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Scope of the second
[Experiment Velocity](22-Ontology.Lexicon#lexicon-experiment-velocity) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Rule
"model-governance" (correctness-core layer) is traded against "Experiment Velocity" (correctness-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Experiment Velocity" and choosing an explicit operating point.

### Model Evaluation against Metric Completeness

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Model Evaluation](21-Ontology.Principles#architecture-model-evaluation) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Scope of the second
[Metric Completeness](22-Ontology.Lexicon#lexicon-metric-completeness) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Rule
"model-evaluation" (correctness-core layer) is traded against "Metric Completeness" (correctness-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Metric Completeness" and choosing an explicit operating point.

### Model Inference against Latency/Cost

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Model Inference](21-Ontology.Principles#architecture-model-inference) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Scope of the second
[Latency/Cost](22-Ontology.Lexicon#lexicon-latency-cost) · Layer: [Performance Core](26-Ontology.Schema#layer-performance-core)

Rule
"model-inference" (correctness-core layer) is traded against "Latency/Cost" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Latency/Cost" and choosing an explicit operating point.

### Retrieval-Augmented Generation (RAG) against Retrieval Quality/Latency

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Retrieval-Augmented Generation (RAG)](21-Ontology.Principles#architecture-retrieval-augmented-generation) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Scope of the second
[Retrieval Quality/Latency](22-Ontology.Lexicon#lexicon-retrieval-quality-latency) · Layer: [Performance Core](26-Ontology.Schema#layer-performance-core)

Rule
"retrieval-augmented-generation" (correctness-core layer) is traded against "Retrieval Quality/Latency" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Retrieval Quality/Latency" and choosing an explicit operating point.

### Vector Search against Explainability/Recall

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Vector Search](21-Ontology.Principles#architecture-vector-search) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Scope of the second
[Explainability/Recall](22-Ontology.Lexicon#lexicon-explainability-recall) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Rule
"vector-search" (correctness-core layer) is traded against "Explainability/Recall" (correctness-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Explainability/Recall" and choosing an explicit operating point.

### Knowledge Graphs against Curation Cost

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Knowledge Graphs](21-Ontology.Principles#architecture-knowledge-graphs) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Scope of the second
[Curation Cost](22-Ontology.Lexicon#lexicon-curation-cost) · Layer: [Performance Core](26-Ontology.Schema#layer-performance-core)

Rule
"knowledge-graphs" (correctness-core layer) is traded against "Curation Cost" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Curation Cost" and choosing an explicit operating point.

### Explainability against Model Complexity

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Explainability](21-Ontology.Principles#architecture-explainability) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Scope of the second
[Model Complexity](22-Ontology.Lexicon#lexicon-model-complexity) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Rule
"explainability" (correctness-core layer) is traded against "Model Complexity" (correctness-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Model Complexity" and choosing an explicit operating point.

### Model Safety against Capability/Utility

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Model Safety](21-Ontology.Principles#architecture-model-safety) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Scope of the second
[Capability/Utility](22-Ontology.Lexicon#lexicon-capability-utility) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Rule
"model-safety" (correctness-core layer) is traded against "Capability/Utility" (correctness-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Capability/Utility" and choosing an explicit operating point.

### Prompt Engineering against Robustness

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Prompt Engineering](21-Ontology.Principles#architecture-prompt-engineering) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Scope of the second
[Robustness](22-Ontology.Lexicon#lexicon-robustness) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Rule
"prompt-engineering" (correctness-core layer) is traded against "Robustness" (correctness-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Robustness" and choosing an explicit operating point.

### Model Drift Monitoring against Monitoring Cost

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Model Drift Monitoring](21-Ontology.Principles#architecture-model-drift-monitoring) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Scope of the second
[Monitoring Cost](22-Ontology.Lexicon#lexicon-monitoring-cost) · Layer: [Performance Core](26-Ontology.Schema#layer-performance-core)

Rule
"model-drift-monitoring" (correctness-core layer) is traded against "Monitoring Cost" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Monitoring Cost" and choosing an explicit operating point.

### Agentic Architecture against Determinism

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Agentic Architecture](21-Ontology.Principles#architecture-agentic-architecture) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Scope of the second
[Determinism](21-Ontology.Principles#architecture-determinism) · Layer: [Computation Core](26-Ontology.Schema#layer-computation-core)

Rule
"agentic-architecture" (correctness-core layer) is traded against "Determinism" (computation-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Determinism" and choosing an explicit operating point.

### Observability against Cost/Noise

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Observability](21-Ontology.Principles#architecture-observability) · Layer: [Observability](26-Ontology.Schema#layer-observability)

Scope of the second
[Cost/Noise](22-Ontology.Lexicon#lexicon-cost-noise) · Layer: [Observability](26-Ontology.Schema#layer-observability)

Rule
"observability" (observability layer) is traded against "Cost/Noise" (observability layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Cost/Noise" and choosing an explicit operating point.

### Logging against Noise/Personal Data Leakage

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Logging](21-Ontology.Principles#architecture-logging) · Layer: [Observability](26-Ontology.Schema#layer-observability)

Scope of the second
[Noise/Personal Data Leakage](22-Ontology.Lexicon#lexicon-noise-personal-data-leakage) · Layer: [Observability](26-Ontology.Schema#layer-observability)

Rule
"logging" (observability layer) is traded against "Noise/Personal Data Leakage" (observability layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Noise/Personal Data Leakage" and choosing an explicit operating point.

### Monitoring against Alert Noise

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Monitoring](21-Ontology.Principles#architecture-monitoring) · Layer: [Observability](26-Ontology.Schema#layer-observability)

Scope of the second
[Alert Noise](22-Ontology.Lexicon#lexicon-alert-noise) · Layer: [Observability](26-Ontology.Schema#layer-observability)

Rule
"monitoring" (observability layer) is traded against "Alert Noise" (observability layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Alert Noise" and choosing an explicit operating point.

### Alerting against Alert Fatigue

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Alerting](21-Ontology.Principles#architecture-alerting) · Layer: [Observability](26-Ontology.Schema#layer-observability)

Scope of the second
[Alert Fatigue](22-Ontology.Lexicon#lexicon-alert-fatigue) · Layer: [Observability](26-Ontology.Schema#layer-observability)

Rule
"alerting" (observability layer) is traded against "Alert Fatigue" (observability layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Alert Fatigue" and choosing an explicit operating point.

### Auditability against Storage/Privacy

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Auditability](21-Ontology.Principles#architecture-auditability) · Layer: [Observability](26-Ontology.Schema#layer-observability)

Scope of the second
[Storage/Privacy](22-Ontology.Lexicon#lexicon-storage-privacy) · Layer: [Observability](26-Ontology.Schema#layer-observability)

Rule
"auditability" (observability layer) is traded against "Storage/Privacy" (observability layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Storage/Privacy" and choosing an explicit operating point.

### Audit Logging against Privacy

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Audit Logging](21-Ontology.Principles#architecture-audit-logging) · Layer: [Observability](26-Ontology.Schema#layer-observability)

Scope of the second
[Privacy](22-Ontology.Lexicon#lexicon-privacy) · Layer: [Observability](26-Ontology.Schema#layer-observability)

Rule
"audit-logging" (observability layer) is traded against "Privacy" (observability layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Privacy" and choosing an explicit operating point.

### Traceability against Metadata Propagation Overhead

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Traceability](21-Ontology.Principles#architecture-traceability) · Layer: [Observability](26-Ontology.Schema#layer-observability)

Scope of the second
[Metadata Propagation Overhead](22-Ontology.Lexicon#lexicon-metadata-propagation-overhead) · Layer: [Observability](26-Ontology.Schema#layer-observability)

Rule
"traceability" (observability layer) is traded against "Metadata Propagation Overhead" (observability layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Metadata Propagation Overhead" and choosing an explicit operating point.

### Correlation ID against Header/Metadata Management

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Correlation ID](21-Ontology.Principles#architecture-correlation-id) · Layer: [Observability](26-Ontology.Schema#layer-observability)

Scope of the second
[Header/Metadata Management](22-Ontology.Lexicon#lexicon-header-metadata-management) · Layer: [Observability](26-Ontology.Schema#layer-observability)

Rule
"correlation-id" (observability layer) is traded against "Header/Metadata Management" (observability layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Header/Metadata Management" and choosing an explicit operating point.

### Causation ID against Metadata Verbosity

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Causation ID](21-Ontology.Principles#architecture-causation-id) · Layer: [Observability](26-Ontology.Schema#layer-observability)

Scope of the second
[Metadata Verbosity](22-Ontology.Lexicon#lexicon-metadata-verbosity) · Layer: [Observability](26-Ontology.Schema#layer-observability)

Rule
"causation-id" (observability layer) is traded against "Metadata Verbosity" (observability layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Metadata Verbosity" and choosing an explicit operating point.

### Distributed Tracing against Overhead/Sampling

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Distributed Tracing](21-Ontology.Principles#architecture-distributed-tracing) · Layer: [Observability](26-Ontology.Schema#layer-observability)

Scope of the second
[Overhead/Sampling](22-Ontology.Lexicon#lexicon-overhead-sampling) · Layer: [Observability](26-Ontology.Schema#layer-observability)

Rule
"distributed-tracing" (observability layer) is traded against "Overhead/Sampling" (observability layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Overhead/Sampling" and choosing an explicit operating point.

### SLO/SLI against Feature Velocity

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[SLO/SLI](21-Ontology.Principles#architecture-slo-sli) · Layer: [Observability](26-Ontology.Schema#layer-observability)

Scope of the second
[Feature Velocity](22-Ontology.Lexicon#lexicon-feature-velocity) · Layer: [Observability](26-Ontology.Schema#layer-observability)

Rule
"slo-sli" (observability layer) is traded against "Feature Velocity" (observability layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Feature Velocity" and choosing an explicit operating point.

### Dashboards against Dashboard Sprawl

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Dashboards](21-Ontology.Principles#architecture-dashboards) · Layer: [Observability](26-Ontology.Schema#layer-observability)

Scope of the second
[Dashboard Sprawl](22-Ontology.Lexicon#lexicon-dashboard-sprawl) · Layer: [Observability](26-Ontology.Schema#layer-observability)

Rule
"dashboards" (observability layer) is traded against "Dashboard Sprawl" (observability layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Dashboard Sprawl" and choosing an explicit operating point.

### Strategy Pattern against Class Count

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Strategy Pattern](21-Ontology.Principles#architecture-strategy-pattern) · Layer: [Design Patterns Core](26-Ontology.Schema#layer-design-patterns-core)

Scope of the second
[Class Count](22-Ontology.Lexicon#lexicon-class-count) · Layer: [Design Patterns Core](26-Ontology.Schema#layer-design-patterns-core)

Rule
"strategy-pattern" (design-patterns-core layer) is traded against "Class Count" (design-patterns-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Class Count" and choosing an explicit operating point.

### Template Method Pattern against Inheritance Coupling

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Template Method Pattern](21-Ontology.Principles#architecture-template-method-pattern) · Layer: [Design Patterns Core](26-Ontology.Schema#layer-design-patterns-core)

Scope of the second
[Inheritance Coupling](22-Ontology.Lexicon#lexicon-inheritance-coupling) · Layer: [Design Patterns Core](26-Ontology.Schema#layer-design-patterns-core)

Rule
"template-method-pattern" (design-patterns-core layer) is traded against "Inheritance Coupling" (design-patterns-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Inheritance Coupling" and choosing an explicit operating point.

### Observer Pattern against Ordering

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Observer Pattern](21-Ontology.Principles#architecture-observer-pattern) · Layer: [Design Patterns Core](26-Ontology.Schema#layer-design-patterns-core)

Scope of the second
[Ordering](22-Ontology.Lexicon#lexicon-ordering) · Layer: [Causality Core](26-Ontology.Schema#layer-causality-core)

Rule
"observer-pattern" (design-patterns-core layer) is traded against "Ordering" (causality-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Ordering" and choosing an explicit operating point.

### Observer Pattern against Debuggability

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Observer Pattern](21-Ontology.Principles#architecture-observer-pattern) · Layer: [Design Patterns Core](26-Ontology.Schema#layer-design-patterns-core)

Scope of the second
[Debuggability](22-Ontology.Lexicon#lexicon-debuggability) · Layer: [Observability](26-Ontology.Schema#layer-observability)

Rule
"observer-pattern" (design-patterns-core layer) is traded against "Debuggability" (observability layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Debuggability" and choosing an explicit operating point.

### Mediator Pattern against Mediator God Object

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Mediator Pattern](21-Ontology.Principles#architecture-mediator-pattern) · Layer: [Design Patterns Core](26-Ontology.Schema#layer-design-patterns-core)

Scope of the second
[Mediator God Object](22-Ontology.Lexicon#lexicon-mediator-god-object) · Layer: [Design Patterns Core](26-Ontology.Schema#layer-design-patterns-core)

Rule
"mediator-pattern" (design-patterns-core layer) is traded against "Mediator God Object" (design-patterns-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Mediator God Object" and choosing an explicit operating point.

### Command Pattern against Simplicity

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Command Pattern](21-Ontology.Principles#architecture-command-pattern) · Layer: [Design Patterns Core](26-Ontology.Schema#layer-design-patterns-core)

Scope of the second
[Simplicity](22-Ontology.Lexicon#lexicon-simplicity) · Layer: [Human Factors](26-Ontology.Schema#layer-human-factors)

Rule
"command-pattern" (design-patterns-core layer) is traded against "Simplicity" (human-factors layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Simplicity" and choosing an explicit operating point.

### State Pattern against Class Proliferation

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[State Pattern](21-Ontology.Principles#architecture-state-pattern) · Layer: [Design Patterns Core](26-Ontology.Schema#layer-design-patterns-core)

Scope of the second
[Class Proliferation](22-Ontology.Lexicon#lexicon-class-proliferation) · Layer: [Design Patterns Core](26-Ontology.Schema#layer-design-patterns-core)

Rule
"state-pattern" (design-patterns-core layer) is traded against "Class Proliferation" (design-patterns-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Class Proliferation" and choosing an explicit operating point.

### Chain of Responsibility Pattern against Traceability

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Chain of Responsibility Pattern](21-Ontology.Principles#architecture-chain-of-responsibility-pattern) · Layer: [Design Patterns Core](26-Ontology.Schema#layer-design-patterns-core)

Scope of the second
[Traceability](21-Ontology.Principles#architecture-traceability) · Layer: [Observability](26-Ontology.Schema#layer-observability)

Rule
"chain-of-responsibility-pattern" (design-patterns-core layer) is traded against "Traceability" (observability layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Traceability" and choosing an explicit operating point.

### Iterator Pattern against Simplicity

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Iterator Pattern](21-Ontology.Principles#architecture-iterator-pattern) · Layer: [Design Patterns Core](26-Ontology.Schema#layer-design-patterns-core)

Scope of the second
[Simplicity](22-Ontology.Lexicon#lexicon-simplicity) · Layer: [Human Factors](26-Ontology.Schema#layer-human-factors)

Rule
"iterator-pattern" (design-patterns-core layer) is traded against "Simplicity" (human-factors layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Simplicity" and choosing an explicit operating point.

### Visitor Pattern against Element Stability

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Visitor Pattern](21-Ontology.Principles#architecture-visitor-pattern) · Layer: [Design Patterns Core](26-Ontology.Schema#layer-design-patterns-core)

Scope of the second
[Element Stability](22-Ontology.Lexicon#lexicon-element-stability) · Layer: [Design Patterns Core](26-Ontology.Schema#layer-design-patterns-core)

Rule
"visitor-pattern" (design-patterns-core layer) is traded against "Element Stability" (design-patterns-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Element Stability" and choosing an explicit operating point.

### Memento Pattern against Memory Footprint

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Memento Pattern](21-Ontology.Principles#architecture-memento-pattern) · Layer: [Design Patterns Core](26-Ontology.Schema#layer-design-patterns-core)

Scope of the second
[Memory Footprint](22-Ontology.Lexicon#lexicon-memory-footprint) · Layer: [Design Patterns Core](26-Ontology.Schema#layer-design-patterns-core)

Rule
"memento-pattern" (design-patterns-core layer) is traded against "Memory Footprint" (design-patterns-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Memory Footprint" and choosing an explicit operating point.

### Null Object Pattern against Silent No-Op Risk

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Null Object Pattern](21-Ontology.Principles#architecture-null-object-pattern) · Layer: [Design Patterns Core](26-Ontology.Schema#layer-design-patterns-core)

Scope of the second
[Silent No-Op Risk](22-Ontology.Lexicon#lexicon-silent-no-op-risk) · Layer: [Design Patterns Core](26-Ontology.Schema#layer-design-patterns-core)

Rule
"null-object-pattern" (design-patterns-core layer) is traded against "Silent No-Op Risk" (design-patterns-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Silent No-Op Risk" and choosing an explicit operating point.

### Finite State Machine against State Explosion

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Finite State Machine](21-Ontology.Principles#architecture-finite-state-machine) · Layer: [Design Patterns Core](26-Ontology.Schema#layer-design-patterns-core)

Scope of the second
[State Explosion](22-Ontology.Lexicon#lexicon-state-explosion) · Layer: [Design Patterns Core](26-Ontology.Schema#layer-design-patterns-core)

Rule
"finite-state-machine" (design-patterns-core layer) is traded against "State Explosion" (design-patterns-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "State Explosion" and choosing an explicit operating point.

### Statecharts against Tooling Complexity

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Statecharts](21-Ontology.Principles#architecture-statecharts) · Layer: [Design Patterns Core](26-Ontology.Schema#layer-design-patterns-core)

Scope of the second
[Tooling Complexity](22-Ontology.Lexicon#lexicon-tooling-complexity) · Layer: [Human Factors](26-Ontology.Schema#layer-human-factors)

Rule
"statecharts" (design-patterns-core layer) is traded against "Tooling Complexity" (human-factors layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Tooling Complexity" and choosing an explicit operating point.

### Factory Pattern against Simplicity

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Factory Pattern](21-Ontology.Principles#architecture-factory-pattern) · Layer: [Design Patterns Core](26-Ontology.Schema#layer-design-patterns-core)

Scope of the second
[Simplicity](22-Ontology.Lexicon#lexicon-simplicity) · Layer: [Human Factors](26-Ontology.Schema#layer-human-factors)

Rule
"factory-pattern" (design-patterns-core layer) is traded against "Simplicity" (human-factors layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Simplicity" and choosing an explicit operating point.

### Factory Method Pattern against Inheritance Complexity

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Factory Method Pattern](21-Ontology.Principles#architecture-factory-method-pattern) · Layer: [Design Patterns Core](26-Ontology.Schema#layer-design-patterns-core)

Scope of the second
[Inheritance Complexity](22-Ontology.Lexicon#lexicon-inheritance-complexity) · Layer: [Design Patterns Core](26-Ontology.Schema#layer-design-patterns-core)

Rule
"factory-method-pattern" (design-patterns-core layer) is traded against "Inheritance Complexity" (design-patterns-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Inheritance Complexity" and choosing an explicit operating point.

### Abstract Factory Pattern against Boilerplate

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Abstract Factory Pattern](21-Ontology.Principles#architecture-abstract-factory-pattern) · Layer: [Design Patterns Core](26-Ontology.Schema#layer-design-patterns-core)

Scope of the second
[Boilerplate](22-Ontology.Lexicon#lexicon-boilerplate) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Rule
"abstract-factory-pattern" (design-patterns-core layer) is traded against "Boilerplate" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Boilerplate" and choosing an explicit operating point.

### Builder Pattern against Boilerplate

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Builder Pattern](21-Ontology.Principles#architecture-builder-pattern) · Layer: [Design Patterns Core](26-Ontology.Schema#layer-design-patterns-core)

Scope of the second
[Boilerplate](22-Ontology.Lexicon#lexicon-boilerplate) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Rule
"builder-pattern" (design-patterns-core layer) is traded against "Boilerplate" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Boilerplate" and choosing an explicit operating point.

### Prototype Pattern against Copy Semantics

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Prototype Pattern](21-Ontology.Principles#architecture-prototype-pattern) · Layer: [Design Patterns Core](26-Ontology.Schema#layer-design-patterns-core)

Scope of the second
[Copy Semantics](22-Ontology.Lexicon#lexicon-copy-semantics) · Layer: [Design Patterns Core](26-Ontology.Schema#layer-design-patterns-core)

Rule
"prototype-pattern" (design-patterns-core layer) is traded against "Copy Semantics" (design-patterns-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Copy Semantics" and choosing an explicit operating point.

### Singleton Pattern against Testability

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Singleton Pattern](21-Ontology.Principles#architecture-singleton-pattern) · Layer: [Design Patterns Core](26-Ontology.Schema#layer-design-patterns-core)

Scope of the second
[Testability](21-Ontology.Principles#architecture-testability) · Layer: [Computation Core](26-Ontology.Schema#layer-computation-core)

Rule
"singleton-pattern" (design-patterns-core layer) is traded against "Testability" (computation-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Testability" and choosing an explicit operating point.

### Singleton Pattern against Dependency Injection

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Singleton Pattern](21-Ontology.Principles#architecture-singleton-pattern) · Layer: [Design Patterns Core](26-Ontology.Schema#layer-design-patterns-core)

Scope of the second
[Dependency Injection](21-Ontology.Principles#architecture-dependency-injection) · Layer: [Extensibility Core](26-Ontology.Schema#layer-extensibility-core)

Rule
"singleton-pattern" (design-patterns-core layer) is traded against "Dependency Injection" (extensibility-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Dependency Injection" and choosing an explicit operating point.

### Adapter Pattern against Mapping Overhead

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Adapter Pattern](21-Ontology.Principles#architecture-adapter-pattern) · Layer: [Design Patterns Core](26-Ontology.Schema#layer-design-patterns-core)

Scope of the second
[Mapping Overhead](22-Ontology.Lexicon#lexicon-mapping-overhead) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Rule
"adapter-pattern" (design-patterns-core layer) is traded against "Mapping Overhead" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Mapping Overhead" and choosing an explicit operating point.

### Facade Pattern against Over-Centralization

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Facade Pattern](21-Ontology.Principles#architecture-facade-pattern) · Layer: [Design Patterns Core](26-Ontology.Schema#layer-design-patterns-core)

Scope of the second
[Over-Centralization](22-Ontology.Lexicon#lexicon-over-centralization) · Layer: [Design Patterns Core](26-Ontology.Schema#layer-design-patterns-core)

Rule
"facade-pattern" (design-patterns-core layer) is traded against "Over-Centralization" (design-patterns-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Over-Centralization" and choosing an explicit operating point.

### Proxy Pattern against Transparency / Debugging

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Proxy Pattern](21-Ontology.Principles#architecture-proxy-pattern) · Layer: [Design Patterns Core](26-Ontology.Schema#layer-design-patterns-core)

Scope of the second
[Transparency / Debugging](22-Ontology.Lexicon#lexicon-transparency-debugging) · Layer: [Design Patterns Core](26-Ontology.Schema#layer-design-patterns-core)

Rule
"proxy-pattern" (design-patterns-core layer) is traded against "Transparency / Debugging" (design-patterns-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Transparency / Debugging" and choosing an explicit operating point.

### Bridge Pattern against Indirection

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Bridge Pattern](21-Ontology.Principles#architecture-bridge-pattern) · Layer: [Design Patterns Core](26-Ontology.Schema#layer-design-patterns-core)

Scope of the second
[Indirection](22-Ontology.Lexicon#lexicon-indirection) · Layer: [Design Patterns Core](26-Ontology.Schema#layer-design-patterns-core)

Rule
"bridge-pattern" (design-patterns-core layer) is traded against "Indirection" (design-patterns-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Indirection" and choosing an explicit operating point.

### Decorator Pattern against Stack Debugging

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Decorator Pattern](21-Ontology.Principles#architecture-decorator-pattern) · Layer: [Design Patterns Core](26-Ontology.Schema#layer-design-patterns-core)

Scope of the second
[Stack Debugging](22-Ontology.Lexicon#lexicon-stack-debugging) · Layer: [Design Patterns Core](26-Ontology.Schema#layer-design-patterns-core)

Rule
"decorator-pattern" (design-patterns-core layer) is traded against "Stack Debugging" (design-patterns-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Stack Debugging" and choosing an explicit operating point.

### Composite Pattern against Type Safety

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Composite Pattern](21-Ontology.Principles#architecture-composite-pattern) · Layer: [Design Patterns Core](26-Ontology.Schema#layer-design-patterns-core)

Scope of the second
[Type Safety](21-Ontology.Principles#architecture-type-safety) · Layer: [Contracts Core](26-Ontology.Schema#layer-contracts-core)

Rule
"composite-pattern" (design-patterns-core layer) is traded against "Type Safety" (contracts-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Type Safety" and choosing an explicit operating point.

### Flyweight Pattern against Complexity

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Flyweight Pattern](21-Ontology.Principles#architecture-flyweight-pattern) · Layer: [Design Patterns Core](26-Ontology.Schema#layer-design-patterns-core)

Scope of the second
[Complexity](22-Ontology.Lexicon#lexicon-complexity) · Layer: [Human Factors](26-Ontology.Schema#layer-human-factors)

Rule
"flyweight-pattern" (design-patterns-core layer) is traded against "Complexity" (human-factors layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Complexity" and choosing an explicit operating point.

### Scalability against Simplicity

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Scalability](21-Ontology.Principles#architecture-scalability) · Layer: [Performance Core](26-Ontology.Schema#layer-performance-core)

Scope of the second
[Simplicity](22-Ontology.Lexicon#lexicon-simplicity) · Layer: [Human Factors](26-Ontology.Schema#layer-human-factors)

Rule
"scalability" (performance-core layer) is traded against "Simplicity" (human-factors layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Simplicity" and choosing an explicit operating point.

### Scalability against Consistency

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Scalability](21-Ontology.Principles#architecture-scalability) · Layer: [Performance Core](26-Ontology.Schema#layer-performance-core)

Scope of the second
[Consistency](21-Ontology.Principles#architecture-consistency) · Layer: [Atomic Boundary](26-Ontology.Schema#layer-atomic-boundary)

Rule
"scalability" (performance-core layer) is traded against "Consistency" (atomic-boundary layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Consistency" and choosing an explicit operating point.

### Horizontal Scaling against Distributed Coordination

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Horizontal Scaling](21-Ontology.Principles#architecture-horizontal-scaling) · Layer: [Performance Core](26-Ontology.Schema#layer-performance-core)

Scope of the second
[Distributed Coordination](22-Ontology.Lexicon#lexicon-distributed-coordination) · Layer: [Performance Core](26-Ontology.Schema#layer-performance-core)

Rule
"horizontal-scaling" (performance-core layer) is traded against "Distributed Coordination" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Distributed Coordination" and choosing an explicit operating point.

### Vertical Scaling against Cost/Limit

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Vertical Scaling](21-Ontology.Principles#architecture-vertical-scaling) · Layer: [Performance Core](26-Ontology.Schema#layer-performance-core)

Scope of the second
[Cost/Limit](22-Ontology.Lexicon#lexicon-cost-limit) · Layer: [Performance Core](26-Ontology.Schema#layer-performance-core)

Rule
"vertical-scaling" (performance-core layer) is traded against "Cost/Limit" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Cost/Limit" and choosing an explicit operating point.

### Elasticity against Warm-Up Latency

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Elasticity](21-Ontology.Principles#architecture-elasticity) · Layer: [Performance Core](26-Ontology.Schema#layer-performance-core)

Scope of the second
[Warm-Up Latency](22-Ontology.Lexicon#lexicon-warm-up-latency) · Layer: [Performance Core](26-Ontology.Schema#layer-performance-core)

Rule
"elasticity" (performance-core layer) is traded against "Warm-Up Latency" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Warm-Up Latency" and choosing an explicit operating point.

### Load Balancing against Session Affinity

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Load Balancing](21-Ontology.Principles#architecture-load-balancing) · Layer: [Performance Core](26-Ontology.Schema#layer-performance-core)

Scope of the second
[Session Affinity](22-Ontology.Lexicon#lexicon-session-affinity) · Layer: [Performance Core](26-Ontology.Schema#layer-performance-core)

Rule
"load-balancing" (performance-core layer) is traded against "Session Affinity" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Session Affinity" and choosing an explicit operating point.

### Sharding against Cross-Shard Queries

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Sharding](21-Ontology.Principles#architecture-sharding) · Layer: [Performance Core](26-Ontology.Schema#layer-performance-core)

Scope of the second
[Cross-Shard Queries](22-Ontology.Lexicon#lexicon-cross-shard-queries) · Layer: [Performance Core](26-Ontology.Schema#layer-performance-core)

Rule
"sharding" (performance-core layer) is traded against "Cross-Shard Queries" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Cross-Shard Queries" and choosing an explicit operating point.

### Partitioning against Rebalancing Complexity

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Partitioning](21-Ontology.Principles#architecture-partitioning) · Layer: [Performance Core](26-Ontology.Schema#layer-performance-core)

Scope of the second
[Rebalancing Complexity](22-Ontology.Lexicon#lexicon-rebalancing-complexity) · Layer: [Performance Core](26-Ontology.Schema#layer-performance-core)

Rule
"partitioning" (performance-core layer) is traded against "Rebalancing Complexity" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Rebalancing Complexity" and choosing an explicit operating point.

### Caching against Consistency

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Caching](21-Ontology.Principles#architecture-caching) · Layer: [Performance Core](26-Ontology.Schema#layer-performance-core)

Scope of the second
[Consistency](21-Ontology.Principles#architecture-consistency) · Layer: [Atomic Boundary](26-Ontology.Schema#layer-atomic-boundary)

Rule
"caching" (performance-core layer) is traded against "Consistency" (atomic-boundary layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Consistency" and choosing an explicit operating point.

### Caching against Always-Fresh Reads

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Caching](21-Ontology.Principles#architecture-caching) · Layer: [Performance Core](26-Ontology.Schema#layer-performance-core)

Scope of the second
[Always-Fresh Reads](22-Ontology.Lexicon#lexicon-always-fresh-reads) · Layer: [Performance Core](26-Ontology.Schema#layer-performance-core)

Rule
"caching" (performance-core layer) is traded against "Always-Fresh Reads" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Always-Fresh Reads" and choosing an explicit operating point.

### Statelessness against State Access Latency

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Statelessness](21-Ontology.Principles#architecture-statelessness) · Layer: [Performance Core](26-Ontology.Schema#layer-performance-core)

Scope of the second
[State Access Latency](22-Ontology.Lexicon#lexicon-state-access-latency) · Layer: [Performance Core](26-Ontology.Schema#layer-performance-core)

Rule
"statelessness" (performance-core layer) is traded against "State Access Latency" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "State Access Latency" and choosing an explicit operating point.

### Concurrency against Complexity

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Concurrency](21-Ontology.Principles#architecture-concurrency) · Layer: [Performance Core](26-Ontology.Schema#layer-performance-core)

Scope of the second
[Complexity](22-Ontology.Lexicon#lexicon-complexity) · Layer: [Human Factors](26-Ontology.Schema#layer-human-factors)

Rule
"concurrency" (performance-core layer) is traded against "Complexity" (human-factors layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Complexity" and choosing an explicit operating point.

### Parallelism against Coordination Overhead

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Parallelism](21-Ontology.Principles#architecture-parallelism) · Layer: [Performance Core](26-Ontology.Schema#layer-performance-core)

Scope of the second
[Coordination Overhead](22-Ontology.Lexicon#lexicon-coordination-overhead) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Rule
"parallelism" (performance-core layer) is traded against "Coordination Overhead" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Coordination Overhead" and choosing an explicit operating point.

### Throughput against Latency

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Throughput](21-Ontology.Principles#architecture-throughput) · Layer: [Performance Core](26-Ontology.Schema#layer-performance-core)

Scope of the second
[Latency](21-Ontology.Principles#architecture-latency) · Layer: [Performance Core](26-Ontology.Schema#layer-performance-core)

Rule
"throughput" (performance-core layer) is traded against "Latency" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Latency" and choosing an explicit operating point.

### Latency against Throughput/Batching

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Latency](21-Ontology.Principles#architecture-latency) · Layer: [Performance Core](26-Ontology.Schema#layer-performance-core)

Scope of the second
[Throughput/Batching](22-Ontology.Lexicon#lexicon-throughput-batching) · Layer: [Performance Core](26-Ontology.Schema#layer-performance-core)

Rule
"latency" (performance-core layer) is traded against "Throughput/Batching" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Throughput/Batching" and choosing an explicit operating point.

### Performance Engineering against Maintainability

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Performance Engineering](21-Ontology.Principles#architecture-performance-engineering) · Layer: [Performance Core](26-Ontology.Schema#layer-performance-core)

Scope of the second
[Maintainability](22-Ontology.Lexicon#lexicon-maintainability) · Layer: [Human Factors](26-Ontology.Schema#layer-human-factors)

Rule
"performance-engineering" (performance-core layer) is traded against "Maintainability" (human-factors layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Maintainability" and choosing an explicit operating point.

### Algorithmic Efficiency against Implementation Simplicity

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Algorithmic Efficiency](21-Ontology.Principles#architecture-algorithmic-efficiency) · Layer: [Performance Core](26-Ontology.Schema#layer-performance-core)

Scope of the second
[Implementation Simplicity](22-Ontology.Lexicon#lexicon-implementation-simplicity) · Layer: [Performance Core](26-Ontology.Schema#layer-performance-core)

Rule
"algorithmic-efficiency" (performance-core layer) is traded against "Implementation Simplicity" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Implementation Simplicity" and choosing an explicit operating point.

### Time Complexity against Space Complexity

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Time Complexity](21-Ontology.Principles#architecture-time-complexity) · Layer: [Performance Core](26-Ontology.Schema#layer-performance-core)

Scope of the second
[Space Complexity](21-Ontology.Principles#architecture-space-complexity) · Layer: [Performance Core](26-Ontology.Schema#layer-performance-core)

Rule
"time-complexity" (performance-core layer) is traded against "Space Complexity" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Space Complexity" and choosing an explicit operating point.

### Big O Notation against Constant-Factor Practicality

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Big O Notation](21-Ontology.Principles#architecture-big-o-notation) · Layer: [Performance Core](26-Ontology.Schema#layer-performance-core)

Scope of the second
[Constant-Factor Practicality](22-Ontology.Lexicon#lexicon-constant-factor-practicality) · Layer: [Performance Core](26-Ontology.Schema#layer-performance-core)

Rule
"big-o-notation" (performance-core layer) is traded against "Constant-Factor Practicality" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Constant-Factor Practicality" and choosing an explicit operating point.

### Optimization against Readability/Maintainability

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Optimization](21-Ontology.Principles#architecture-optimization) · Layer: [Performance Core](26-Ontology.Schema#layer-performance-core)

Scope of the second
[Readability/Maintainability](22-Ontology.Lexicon#lexicon-readability-maintainability) · Layer: [Performance Core](26-Ontology.Schema#layer-performance-core)

Rule
"optimization" (performance-core layer) is traded against "Readability/Maintainability" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Readability/Maintainability" and choosing an explicit operating point.

### Profiling against Measurement Overhead

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Profiling](21-Ontology.Principles#architecture-profiling) · Layer: [Performance Core](26-Ontology.Schema#layer-performance-core)

Scope of the second
[Measurement Overhead](22-Ontology.Lexicon#lexicon-measurement-overhead) · Layer: [Performance Core](26-Ontology.Schema#layer-performance-core)

Rule
"profiling" (performance-core layer) is traded against "Measurement Overhead" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Measurement Overhead" and choosing an explicit operating point.

### Benchmarking against Environment Drift

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Benchmarking](21-Ontology.Principles#architecture-benchmarking) · Layer: [Performance Core](26-Ontology.Schema#layer-performance-core)

Scope of the second
[Environment Drift](22-Ontology.Lexicon#lexicon-environment-drift) · Layer: [Performance Core](26-Ontology.Schema#layer-performance-core)

Rule
"benchmarking" (performance-core layer) is traded against "Environment Drift" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Environment Drift" and choosing an explicit operating point.

### Bottleneck Analysis against Distributed Complexity

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Bottleneck Analysis](21-Ontology.Principles#architecture-bottleneck-analysis) · Layer: [Performance Core](26-Ontology.Schema#layer-performance-core)

Scope of the second
[Distributed Complexity](22-Ontology.Lexicon#lexicon-distributed-complexity) · Layer: [Performance Core](26-Ontology.Schema#layer-performance-core)

Rule
"bottleneck-analysis" (performance-core layer) is traded against "Distributed Complexity" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Distributed Complexity" and choosing an explicit operating point.

### Resource Utilization against Over-Provisioning

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Resource Utilization](21-Ontology.Principles#architecture-resource-utilization) · Layer: [Performance Core](26-Ontology.Schema#layer-performance-core)

Scope of the second
[Over-Provisioning](22-Ontology.Lexicon#lexicon-over-provisioning) · Layer: [Performance Core](26-Ontology.Schema#layer-performance-core)

Rule
"resource-utilization" (performance-core layer) is traded against "Over-Provisioning" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Over-Provisioning" and choosing an explicit operating point.

### Rate Limiting against User Experience

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Rate Limiting](21-Ontology.Principles#architecture-rate-limiting) · Layer: [Performance Core](26-Ontology.Schema#layer-performance-core)

Scope of the second
[User Experience](22-Ontology.Lexicon#lexicon-user-experience) · Layer: [Human Factors](26-Ontology.Schema#layer-human-factors)

Rule
"rate-limiting" (performance-core layer) is traded against "User Experience" (human-factors layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "User Experience" and choosing an explicit operating point.

### Memory Efficiency against CPU Cost

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Memory Efficiency](21-Ontology.Principles#architecture-memory-efficiency) · Layer: [Performance Core](26-Ontology.Schema#layer-performance-core)

Scope of the second
[CPU Cost](22-Ontology.Lexicon#lexicon-cpu-cost) · Layer: [Performance Core](26-Ontology.Schema#layer-performance-core)

Rule
"memory-efficiency" (performance-core layer) is traded against "CPU Cost" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "CPU Cost" and choosing an explicit operating point.

### CDN / Edge Caching against Cache Invalidation

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[CDN / Edge Caching](21-Ontology.Principles#architecture-cdn-edge-caching) · Layer: [Performance Core](26-Ontology.Schema#layer-performance-core)

Scope of the second
[Cache Invalidation](22-Ontology.Lexicon#lexicon-cache-invalidation) · Layer: [Performance Core](26-Ontology.Schema#layer-performance-core)

Rule
"cdn-edge-caching" (performance-core layer) is traded against "Cache Invalidation" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Cache Invalidation" and choosing an explicit operating point.

### Read Replica against Read-Your-Writes Consistency

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Read Replica](21-Ontology.Principles#architecture-read-replica) · Layer: [Performance Core](26-Ontology.Schema#layer-performance-core)

Scope of the second
[Read-Your-Writes Consistency](22-Ontology.Lexicon#lexicon-read-your-writes-consistency) · Layer: [Performance Core](26-Ontology.Schema#layer-performance-core)

Rule
"read-replica" (performance-core layer) is traded against "Read-Your-Writes Consistency" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Read-Your-Writes Consistency" and choosing an explicit operating point.

### Queuing Theory against Model Assumptions

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Queuing Theory](21-Ontology.Principles#architecture-queuing-theory) · Layer: [Performance Core](26-Ontology.Schema#layer-performance-core)

Scope of the second
[Model Assumptions](22-Ontology.Lexicon#lexicon-model-assumptions) · Layer: [Performance Core](26-Ontology.Schema#layer-performance-core)

Rule
"queuing-theory" (performance-core layer) is traded against "Model Assumptions" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Model Assumptions" and choosing an explicit operating point.

### Streaming Architecture against Ordering/State

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Streaming Architecture](21-Ontology.Principles#architecture-streaming-architecture) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Scope of the second
[Ordering/State](22-Ontology.Lexicon#lexicon-ordering-state) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Rule
"streaming-architecture" (execution-core layer) is traded against "Ordering/State" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Ordering/State" and choosing an explicit operating point.

### Streaming Architecture against Batch-Only Processing

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Streaming Architecture](21-Ontology.Principles#architecture-streaming-architecture) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Scope of the second
[Batch-Only Processing](22-Ontology.Lexicon#lexicon-batch-only-processing) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Rule
"streaming-architecture" (execution-core layer) is traded against "Batch-Only Processing" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Batch-Only Processing" and choosing an explicit operating point.

### Single-Pass Processing against Global Optimization

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Single-Pass Processing](21-Ontology.Principles#architecture-single-pass-processing) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Scope of the second
[Global Optimization](22-Ontology.Lexicon#lexicon-global-optimization) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Rule
"single-pass-processing" (execution-core layer) is traded against "Global Optimization" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Global Optimization" and choosing an explicit operating point.

### Single-Pass Processing against Multi-Pass Full Materialization

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Single-Pass Processing](21-Ontology.Principles#architecture-single-pass-processing) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Scope of the second
[Multi-Pass Full Materialization](22-Ontology.Lexicon#lexicon-multi-pass-full-materialization) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Rule
"single-pass-processing" (execution-core layer) is traded against "Multi-Pass Full Materialization" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Multi-Pass Full Materialization" and choosing an explicit operating point.

### Pipeline Architecture against Error Propagation/Debugging

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Pipeline Architecture](21-Ontology.Principles#architecture-pipeline-architecture) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Scope of the second
[Error Propagation/Debugging](22-Ontology.Lexicon#lexicon-error-propagation-debugging) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Rule
"pipeline-architecture" (execution-core layer) is traded against "Error Propagation/Debugging" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Error Propagation/Debugging" and choosing an explicit operating point.

### Lazy Evaluation against Debuggability/Resource Lifetime

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Lazy Evaluation](21-Ontology.Principles#architecture-lazy-evaluation) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Scope of the second
[Debuggability/Resource Lifetime](22-Ontology.Lexicon#lexicon-debuggability-resource-lifetime) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Rule
"lazy-evaluation" (execution-core layer) is traded against "Debuggability/Resource Lifetime" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Debuggability/Resource Lifetime" and choosing an explicit operating point.

### Lazy Evaluation against Eager Full Materialization

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Lazy Evaluation](21-Ontology.Principles#architecture-lazy-evaluation) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Scope of the second
[Eager Full Materialization](22-Ontology.Lexicon#lexicon-eager-full-materialization) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Rule
"lazy-evaluation" (execution-core layer) is traded against "Eager Full Materialization" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Eager Full Materialization" and choosing an explicit operating point.

### Sequential Access against Lookup Performance

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Sequential Access](21-Ontology.Principles#architecture-sequential-access) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Scope of the second
[Lookup Performance](22-Ontology.Lexicon#lexicon-lookup-performance) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Rule
"sequential-access" (execution-core layer) is traded against "Lookup Performance" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Lookup Performance" and choosing an explicit operating point.

### Sequential Access against Random Access Requirement

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Sequential Access](21-Ontology.Principles#architecture-sequential-access) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Scope of the second
[Random Access Requirement](22-Ontology.Lexicon#lexicon-random-access-requirement) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Rule
"sequential-access" (execution-core layer) is traded against "Random Access Requirement" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Random Access Requirement" and choosing an explicit operating point.

### Forward-Only Processing against Complex Grammar/Global State

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Forward-Only Processing](21-Ontology.Principles#architecture-forward-only-processing) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Scope of the second
[Complex Grammar/Global State](22-Ontology.Lexicon#lexicon-complex-grammar-global-state) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Rule
"forward-only-processing" (execution-core layer) is traded against "Complex Grammar/Global State" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Complex Grammar/Global State" and choosing an explicit operating point.

### Forward-Only Processing against Backtracking Algorithm

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Forward-Only Processing](21-Ontology.Principles#architecture-forward-only-processing) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Scope of the second
[Backtracking Algorithm](22-Ontology.Lexicon#lexicon-backtracking-algorithm) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Rule
"forward-only-processing" (execution-core layer) is traded against "Backtracking Algorithm" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Backtracking Algorithm" and choosing an explicit operating point.

### Dataflow Architecture against State Coordination

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Dataflow Architecture](21-Ontology.Principles#architecture-dataflow-architecture) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Scope of the second
[State Coordination](22-Ontology.Lexicon#lexicon-state-coordination) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Rule
"dataflow-architecture" (execution-core layer) is traded against "State Coordination" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "State Coordination" and choosing an explicit operating point.

### Stateless Processing against Stateful Business Rules

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Stateless Processing](21-Ontology.Principles#architecture-stateless-processing) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Scope of the second
[Stateful Business Rules](22-Ontology.Lexicon#lexicon-stateful-business-rules) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Rule
"stateless-processing" (execution-core layer) is traded against "Stateful Business Rules" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Stateful Business Rules" and choosing an explicit operating point.

### Windowing against Late-Data Handling

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Windowing](21-Ontology.Principles#architecture-windowing) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Scope of the second
[Late-Data Handling](22-Ontology.Lexicon#lexicon-late-data-handling) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Rule
"windowing" (execution-core layer) is traded against "Late-Data Handling" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Late-Data Handling" and choosing an explicit operating point.

### Fan-out/Fan-in against Coordination Overhead

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Fan-out/Fan-in](21-Ontology.Principles#architecture-fan-out-fan-in) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Scope of the second
[Coordination Overhead](22-Ontology.Lexicon#lexicon-coordination-overhead) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Rule
"fan-out-fan-in" (execution-core layer) is traded against "Coordination Overhead" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Coordination Overhead" and choosing an explicit operating point.

### Fan-out/Fan-in against Serial Item Processing

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Fan-out/Fan-in](21-Ontology.Principles#architecture-fan-out-fan-in) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Scope of the second
[Serial Item Processing](22-Ontology.Lexicon#lexicon-serial-item-processing) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Rule
"fan-out-fan-in" (execution-core layer) is traded against "Serial Item Processing" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Serial Item Processing" and choosing an explicit operating point.

### Batch-vs-Stream against Operational Duplication

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Batch-vs-Stream](21-Ontology.Principles#architecture-batch-vs-stream) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Scope of the second
[Operational Duplication](22-Ontology.Lexicon#lexicon-operational-duplication) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Rule
"batch-vs-stream" (execution-core layer) is traded against "Operational Duplication" (execution-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Operational Duplication" and choosing an explicit operating point.

### Plugin Architecture against Static Analysis

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Plugin Architecture](21-Ontology.Principles#architecture-plugin-architecture) · Layer: [Extensibility Core](26-Ontology.Schema#layer-extensibility-core)

Scope of the second
[Static Analysis](21-Ontology.Principles#architecture-static-analysis) · Layer: [Computation Core](26-Ontology.Schema#layer-computation-core)

Rule
"plugin-architecture" (extensibility-core layer) is traded against "Static Analysis" (computation-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Static Analysis" and choosing an explicit operating point.

### Plugin Architecture against Security

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Plugin Architecture](21-Ontology.Principles#architecture-plugin-architecture) · Layer: [Extensibility Core](26-Ontology.Schema#layer-extensibility-core)

Scope of the second
[Security](22-Ontology.Lexicon#lexicon-security) · Layer: [Security Core](26-Ontology.Schema#layer-security-core)

Rule
"plugin-architecture" (extensibility-core layer) is traded against "Security" (security-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Security" and choosing an explicit operating point.

### Extension Points against API Surface Growth

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Extension Points](21-Ontology.Principles#architecture-extension-points) · Layer: [Extensibility Core](26-Ontology.Schema#layer-extensibility-core)

Scope of the second
[API Surface Growth](22-Ontology.Lexicon#lexicon-api-surface-growth) · Layer: [Extensibility Core](26-Ontology.Schema#layer-extensibility-core)

Rule
"extension-points" (extensibility-core layer) is traded against "API Surface Growth" (extensibility-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "API Surface Growth" and choosing an explicit operating point.

### Inversion of Control (IoC) against Traceability

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Inversion of Control (IoC)](21-Ontology.Principles#architecture-inversion-of-control) · Layer: [Extensibility Core](26-Ontology.Schema#layer-extensibility-core)

Scope of the second
[Traceability](21-Ontology.Principles#architecture-traceability) · Layer: [Observability](26-Ontology.Schema#layer-observability)

Rule
"inversion-of-control" (extensibility-core layer) is traded against "Traceability" (observability layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Traceability" and choosing an explicit operating point.

### Dependency Injection against Constructor Complexity

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Dependency Injection](21-Ontology.Principles#architecture-dependency-injection) · Layer: [Extensibility Core](26-Ontology.Schema#layer-extensibility-core)

Scope of the second
[Constructor Complexity](22-Ontology.Lexicon#lexicon-constructor-complexity) · Layer: [Extensibility Core](26-Ontology.Schema#layer-extensibility-core)

Rule
"dependency-injection" (extensibility-core layer) is traded against "Constructor Complexity" (extensibility-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Constructor Complexity" and choosing an explicit operating point.

### Service Registry against Registry Availability

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Service Registry](21-Ontology.Principles#architecture-service-registry) · Layer: [Extensibility Core](26-Ontology.Schema#layer-extensibility-core)

Scope of the second
[Registry Availability](22-Ontology.Lexicon#lexicon-registry-availability) · Layer: [Extensibility Core](26-Ontology.Schema#layer-extensibility-core)

Rule
"service-registry" (extensibility-core layer) is traded against "Registry Availability" (extensibility-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Registry Availability" and choosing an explicit operating point.

### Registry Pattern against Global State

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Registry Pattern](21-Ontology.Principles#architecture-registry-pattern) · Layer: [Extensibility Core](26-Ontology.Schema#layer-extensibility-core)

Scope of the second
[Global State](22-Ontology.Lexicon#lexicon-global-state) · Layer: [Extensibility Core](26-Ontology.Schema#layer-extensibility-core)

Rule
"registry-pattern" (extensibility-core layer) is traded against "Global State" (extensibility-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Global State" and choosing an explicit operating point.

### Service Locator Pattern against Testability

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Service Locator Pattern](21-Ontology.Principles#architecture-service-locator-pattern) · Layer: [Extensibility Core](26-Ontology.Schema#layer-extensibility-core)

Scope of the second
[Testability](21-Ontology.Principles#architecture-testability) · Layer: [Computation Core](26-Ontology.Schema#layer-computation-core)

Rule
"service-locator-pattern" (extensibility-core layer) is traded against "Testability" (computation-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Testability" and choosing an explicit operating point.

### Service Locator Pattern against Dependency Inversion Principle (DIP)

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Service Locator Pattern](21-Ontology.Principles#architecture-service-locator-pattern) · Layer: [Extensibility Core](26-Ontology.Schema#layer-extensibility-core)

Scope of the second
[Dependency Inversion Principle (DIP)](21-Ontology.Principles#architecture-dependency-inversion) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Rule
"service-locator-pattern" (extensibility-core layer) is traded against "DIP" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "DIP" and choosing an explicit operating point.

### Service Locator Pattern against Explicit Dependencies

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Service Locator Pattern](21-Ontology.Principles#architecture-service-locator-pattern) · Layer: [Extensibility Core](26-Ontology.Schema#layer-extensibility-core)

Scope of the second
[Explicit Dependencies](22-Ontology.Lexicon#lexicon-explicit-dependencies) · Layer: [Extensibility Core](26-Ontology.Schema#layer-extensibility-core)

Rule
"service-locator-pattern" (extensibility-core layer) is traded against "Explicit Dependencies" (extensibility-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Explicit Dependencies" and choosing an explicit operating point.

### Feature Toggle against Flag Debt

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Feature Toggle](21-Ontology.Principles#architecture-feature-toggle) · Layer: [Extensibility Core](26-Ontology.Schema#layer-extensibility-core)

Scope of the second
[Flag Debt](22-Ontology.Lexicon#lexicon-flag-debt) · Layer: [Extensibility Core](26-Ontology.Schema#layer-extensibility-core)

Rule
"feature-toggle" (extensibility-core layer) is traded against "Flag Debt" (extensibility-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Flag Debt" and choosing an explicit operating point.

### Self-Healing Architecture against Unsafe Automation

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Self-Healing Architecture](21-Ontology.Principles#architecture-self-healing-architecture) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Scope of the second
[Unsafe Automation](22-Ontology.Lexicon#lexicon-unsafe-automation) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Rule
"self-healing-architecture" (correctness-core layer) is traded against "Unsafe Automation" (correctness-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Unsafe Automation" and choosing an explicit operating point.

### Health Checks against False Positives

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Health Checks](21-Ontology.Principles#architecture-health-checks) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Scope of the second
[False Positives](22-Ontology.Lexicon#lexicon-false-positives) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Rule
"health-checks" (correctness-core layer) is traded against "False Positives" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "False Positives" and choosing an explicit operating point.

### Failover against Consistency

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Failover](21-Ontology.Principles#architecture-failover) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Scope of the second
[Consistency](21-Ontology.Principles#architecture-consistency) · Layer: [Atomic Boundary](26-Ontology.Schema#layer-atomic-boundary)

Rule
"failover" (correctness-core layer) is traded against "Consistency" (atomic-boundary layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Consistency" and choosing an explicit operating point.

### Redundancy against Cost

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Redundancy](21-Ontology.Principles#architecture-redundancy) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Scope of the second
[Cost](22-Ontology.Lexicon#lexicon-cost) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Rule
"redundancy" (correctness-core layer) is traded against "Cost" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Cost" and choosing an explicit operating point.

### Replication against Consistency Lag

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Replication](21-Ontology.Principles#architecture-replication) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Scope of the second
[Consistency Lag](22-Ontology.Lexicon#lexicon-consistency-lag) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Rule
"replication" (correctness-core layer) is traded against "Consistency Lag" (correctness-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Consistency Lag" and choosing an explicit operating point.

### Auto-Scaling against Cost/Cold Start

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Auto-Scaling](21-Ontology.Principles#architecture-auto-scaling) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Scope of the second
[Cost/Cold Start](22-Ontology.Lexicon#lexicon-cost-cold-start) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Rule
"auto-scaling" (correctness-core layer) is traded against "Cost/Cold Start" (correctness-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Cost/Cold Start" and choosing an explicit operating point.

### Auto-Scaling against Fixed Capacity

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Auto-Scaling](21-Ontology.Principles#architecture-auto-scaling) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Scope of the second
[Fixed Capacity](22-Ontology.Lexicon#lexicon-fixed-capacity) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Rule
"auto-scaling" (correctness-core layer) is traded against "Fixed Capacity" (correctness-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Fixed Capacity" and choosing an explicit operating point.

### Auto-Remediation against Unsafe Automation

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Auto-Remediation](21-Ontology.Principles#architecture-auto-remediation) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Scope of the second
[Unsafe Automation](22-Ontology.Lexicon#lexicon-unsafe-automation) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Rule
"auto-remediation" (correctness-core layer) is traded against "Unsafe Automation" (correctness-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Unsafe Automation" and choosing an explicit operating point.

### Auto-Remediation against Manual Remediation

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Auto-Remediation](21-Ontology.Principles#architecture-auto-remediation) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Scope of the second
[Manual Remediation](22-Ontology.Lexicon#lexicon-manual-remediation) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Rule
"auto-remediation" (correctness-core layer) is traded against "Manual Remediation" (correctness-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Manual Remediation" and choosing an explicit operating point.

### Rollback against Data Migration Compatibility

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Rollback](21-Ontology.Principles#architecture-rollback) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Scope of the second
[Data Migration Compatibility](22-Ontology.Lexicon#lexicon-data-migration-compatibility) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Rule
"rollback" (correctness-core layer) is traded against "Data Migration Compatibility" (correctness-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Data Migration Compatibility" and choosing an explicit operating point.

### Blue-Green Deployment against Infrastructure Cost

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Blue-Green Deployment](21-Ontology.Principles#architecture-blue-green-deployment) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Scope of the second
[Infrastructure Cost](22-Ontology.Lexicon#lexicon-infrastructure-cost) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Rule
"blue-green-deployment" (correctness-core layer) is traded against "Infrastructure Cost" (correctness-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Infrastructure Cost" and choosing an explicit operating point.

### Canary Deployment against Rollout Complexity

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Canary Deployment](21-Ontology.Principles#architecture-canary-deployment) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Scope of the second
[Rollout Complexity](22-Ontology.Lexicon#lexicon-rollout-complexity) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Rule
"canary-deployment" (correctness-core layer) is traded against "Rollout Complexity" (correctness-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Rollout Complexity" and choosing an explicit operating point.

### Chaos Engineering against Production Risk

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Chaos Engineering](21-Ontology.Principles#architecture-chaos-engineering) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Scope of the second
[Production Risk](22-Ontology.Lexicon#lexicon-production-risk) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Rule
"chaos-engineering" (correctness-core layer) is traded against "Production Risk" (correctness-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Production Risk" and choosing an explicit operating point.

### Graceful Shutdown against Shutdown Latency

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Graceful Shutdown](21-Ontology.Principles#architecture-graceful-shutdown) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Scope of the second
[Shutdown Latency](22-Ontology.Lexicon#lexicon-shutdown-latency) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Rule
"graceful-shutdown" (correctness-core layer) is traded against "Shutdown Latency" (correctness-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Shutdown Latency" and choosing an explicit operating point.

### RAID Redundancy against Write Amplification

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[RAID Redundancy](21-Ontology.Principles#architecture-raid-redundancy) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Scope of the second
[Write Amplification](22-Ontology.Lexicon#lexicon-write-amplification) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Rule
"raid-redundancy" (correctness-core layer) is traded against "Write Amplification" (correctness-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Write Amplification" and choosing an explicit operating point.

### Schema Validation against Flexible Input

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Schema Validation](21-Ontology.Principles#architecture-schema-validation) · Layer: [Contracts Core](26-Ontology.Schema#layer-contracts-core)

Scope of the second
[Flexible Input](22-Ontology.Lexicon#lexicon-flexible-input) · Layer: [Contracts Core](26-Ontology.Schema#layer-contracts-core)

Rule
"schema-validation" (contracts-core layer) is traded against "Flexible Input" (contracts-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Flexible Input" and choosing an explicit operating point.

### Type Safety against Rapid Scripting

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Type Safety](21-Ontology.Principles#architecture-type-safety) · Layer: [Contracts Core](26-Ontology.Schema#layer-contracts-core)

Scope of the second
[Rapid Scripting](22-Ontology.Lexicon#lexicon-rapid-scripting) · Layer: [Contracts Core](26-Ontology.Schema#layer-contracts-core)

Rule
"type-safety" (contracts-core layer) is traded against "Rapid Scripting" (contracts-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Rapid Scripting" and choosing an explicit operating point.

### Canonical Model against Bounded Context Autonomy

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Canonical Model](21-Ontology.Principles#architecture-canonical-model) · Layer: [Contracts Core](26-Ontology.Schema#layer-contracts-core)

Scope of the second
[Bounded Context Autonomy](22-Ontology.Lexicon#lexicon-bounded-context-autonomy) · Layer: [Contracts Core](26-Ontology.Schema#layer-contracts-core)

Rule
"canonical-model" (contracts-core layer) is traded against "Bounded Context Autonomy" (contracts-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Bounded Context Autonomy" and choosing an explicit operating point.

### Canonical Data Model against Bounded Context Purity

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Canonical Data Model](21-Ontology.Principles#architecture-canonical-data-model) · Layer: [Contracts Core](26-Ontology.Schema#layer-contracts-core)

Scope of the second
[Bounded Context Purity](22-Ontology.Lexicon#lexicon-bounded-context-purity) · Layer: [Contracts Core](26-Ontology.Schema#layer-contracts-core)

Rule
"canonical-data-model" (contracts-core layer) is traded against "Bounded Context Purity" (contracts-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Bounded Context Purity" and choosing an explicit operating point.

### Canonical Data Model against Local Model Autonomy

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Canonical Data Model](21-Ontology.Principles#architecture-canonical-data-model) · Layer: [Contracts Core](26-Ontology.Schema#layer-contracts-core)

Scope of the second
[Local Model Autonomy](22-Ontology.Lexicon#lexicon-local-model-autonomy) · Layer: [Contracts Core](26-Ontology.Schema#layer-contracts-core)

Rule
"canonical-data-model" (contracts-core layer) is traded against "Local Model Autonomy" (contracts-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Local Model Autonomy" and choosing an explicit operating point.

### Canonical Schema against Service-Specific Schemas

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Canonical Schema](21-Ontology.Principles#architecture-canonical-schema) · Layer: [Contracts Core](26-Ontology.Schema#layer-contracts-core)

Scope of the second
[Service-Specific Schemas](22-Ontology.Lexicon#lexicon-service-specific-schemas) · Layer: [Contracts Core](26-Ontology.Schema#layer-contracts-core)

Rule
"canonical-schema" (contracts-core layer) is traded against "Service-Specific Schemas" (contracts-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Service-Specific Schemas" and choosing an explicit operating point.

### Canonicalization against Lossless Preservation

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Canonicalization](21-Ontology.Principles#architecture-canonicalization) · Layer: [Contracts Core](26-Ontology.Schema#layer-contracts-core)

Scope of the second
[Lossless Preservation](22-Ontology.Lexicon#lexicon-lossless-preservation) · Layer: [Contracts Core](26-Ontology.Schema#layer-contracts-core)

Rule
"canonicalization" (contracts-core layer) is traded against "Lossless Preservation" (contracts-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Lossless Preservation" and choosing an explicit operating point.

### Single Source of Truth against Availability

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Single Source of Truth](21-Ontology.Principles#architecture-single-source-of-truth) · Layer: [Contracts Core](26-Ontology.Schema#layer-contracts-core)

Scope of the second
[Availability](22-Ontology.Lexicon#lexicon-availability) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Rule
"single-source-of-truth" (contracts-core layer) is traded against "Availability" (correctness-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Availability" and choosing an explicit operating point.

### Single Source of Truth against Decentralization

- Mechanism: [scope-separation](26-Ontology.Schema#vocabulary-resolution-mechanism-scope-separation)
- Derived from the layers

Details

Scope of the first
[Single Source of Truth](21-Ontology.Principles#architecture-single-source-of-truth) · Layer: [Contracts Core](26-Ontology.Schema#layer-contracts-core)

Scope of the second
[Decentralization](21-Ontology.Principles#architecture-decentralization) · Layer: [Execution Core](26-Ontology.Schema#layer-execution-core)

Rule
"single-source-of-truth" governs the contracts-core layer and "Decentralization" the execution-core layer — two principles in different layers; apply each within its own layer instead of trading one off inside the other.

### Semantic Consistency against Polysemy Across Contexts

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Semantic Consistency](21-Ontology.Principles#architecture-semantic-consistency) · Layer: [Contracts Core](26-Ontology.Schema#layer-contracts-core)

Scope of the second
[Polysemy Across Contexts](22-Ontology.Lexicon#lexicon-polysemy-across-contexts) · Layer: [Contracts Core](26-Ontology.Schema#layer-contracts-core)

Rule
"semantic-consistency" (contracts-core layer) is traded against "Polysemy Across Contexts" (contracts-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Polysemy Across Contexts" and choosing an explicit operating point.

### Ubiquitous Language against Cross-Context Terminology

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Ubiquitous Language](21-Ontology.Principles#architecture-ubiquitous-language) · Layer: [Contracts Core](26-Ontology.Schema#layer-contracts-core)

Scope of the second
[Cross-Context Terminology](22-Ontology.Lexicon#lexicon-cross-context-terminology) · Layer: [Contracts Core](26-Ontology.Schema#layer-contracts-core)

Rule
"ubiquitous-language" (contracts-core layer) is traded against "Cross-Context Terminology" (contracts-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Cross-Context Terminology" and choosing an explicit operating point.

### Intent-Revealing Interface against Concise Naming

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Intent-Revealing Interface](21-Ontology.Principles#architecture-intent-revealing-interface) · Layer: [Contracts Core](26-Ontology.Schema#layer-contracts-core)

Scope of the second
[Concise Naming](22-Ontology.Lexicon#lexicon-concise-naming) · Layer: [Contracts Core](26-Ontology.Schema#layer-contracts-core)

Rule
"intent-revealing-interface" (contracts-core layer) is traded against "Concise Naming" (contracts-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Concise Naming" and choosing an explicit operating point.

### Principle of Least Surprise against Clever Abstractions

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Principle of Least Surprise](21-Ontology.Principles#architecture-principle-of-least-surprise) · Layer: [Contracts Core](26-Ontology.Schema#layer-contracts-core)

Scope of the second
[Clever Abstractions](22-Ontology.Lexicon#lexicon-clever-abstractions) · Layer: [Contracts Core](26-Ontology.Schema#layer-contracts-core)

Rule
"principle-of-least-surprise" (contracts-core layer) is traded against "Clever Abstractions" (contracts-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Clever Abstractions" and choosing an explicit operating point.

### Security by Design against Developer Ergonomics

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Security by Design](21-Ontology.Principles#architecture-security-by-design) · Layer: [Security Core](26-Ontology.Schema#layer-security-core)

Scope of the second
[Developer Ergonomics](22-Ontology.Lexicon#lexicon-developer-ergonomics) · Layer: [Security Core](26-Ontology.Schema#layer-security-core)

Rule
"security-by-design" (security-core layer) is traded against "Developer Ergonomics" (security-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Developer Ergonomics" and choosing an explicit operating point.

### Defense in Depth against Complexity

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Defense in Depth](21-Ontology.Principles#architecture-defense-in-depth) · Layer: [Security Core](26-Ontology.Schema#layer-security-core)

Scope of the second
[Complexity](22-Ontology.Lexicon#lexicon-complexity) · Layer: [Human Factors](26-Ontology.Schema#layer-human-factors)

Rule
"defense-in-depth" (security-core layer) is traded against "Complexity" (human-factors layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Complexity" and choosing an explicit operating point.

### Least Privilege against Operational Convenience

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Least Privilege](21-Ontology.Principles#architecture-least-privilege) · Layer: [Security Core](26-Ontology.Schema#layer-security-core)

Scope of the second
[Operational Convenience](22-Ontology.Lexicon#lexicon-operational-convenience) · Layer: [Security Core](26-Ontology.Schema#layer-security-core)

Rule
"least-privilege" (security-core layer) is traded against "Operational Convenience" (security-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Operational Convenience" and choosing an explicit operating point.

### Zero Trust Architecture against Latency/Complexity

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Zero Trust Architecture](21-Ontology.Principles#architecture-zero-trust-architecture) · Layer: [Security Core](26-Ontology.Schema#layer-security-core)

Scope of the second
[Latency/Complexity](22-Ontology.Lexicon#lexicon-latency-complexity) · Layer: [Security Core](26-Ontology.Schema#layer-security-core)

Rule
"zero-trust-architecture" (security-core layer) is traded against "Latency/Complexity" (security-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Latency/Complexity" and choosing an explicit operating point.

### Secure by Default against Ease of Initial Use

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Secure by Default](21-Ontology.Principles#architecture-secure-by-default) · Layer: [Security Core](26-Ontology.Schema#layer-security-core)

Scope of the second
[Ease of Initial Use](22-Ontology.Lexicon#lexicon-ease-of-initial-use) · Layer: [Security Core](26-Ontology.Schema#layer-security-core)

Rule
"secure-by-default" (security-core layer) is traded against "Ease of Initial Use" (security-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Ease of Initial Use" and choosing an explicit operating point.

### Attack Surface Reduction against Feature Exposure

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Attack Surface Reduction](21-Ontology.Principles#architecture-attack-surface-reduction) · Layer: [Security Core](26-Ontology.Schema#layer-security-core)

Scope of the second
[Feature Exposure](22-Ontology.Lexicon#lexicon-feature-exposure) · Layer: [Security Core](26-Ontology.Schema#layer-security-core)

Rule
"attack-surface-reduction" (security-core layer) is traded against "Feature Exposure" (security-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Feature Exposure" and choosing an explicit operating point.

### Threat Modeling against Delivery Speed

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Threat Modeling](21-Ontology.Principles#architecture-threat-modeling) · Layer: [Security Core](26-Ontology.Schema#layer-security-core)

Scope of the second
[Delivery Speed](22-Ontology.Lexicon#lexicon-delivery-speed) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Rule
"threat-modeling" (security-core layer) is traded against "Delivery Speed" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Delivery Speed" and choosing an explicit operating point.

### Authentication against User Experience

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Authentication](21-Ontology.Principles#architecture-authentication) · Layer: [Security Core](26-Ontology.Schema#layer-security-core)

Scope of the second
[User Experience](22-Ontology.Lexicon#lexicon-user-experience) · Layer: [Performance Core](26-Ontology.Schema#layer-performance-core)

Rule
"authentication" (security-core layer) is traded against "UX" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "UX" and choosing an explicit operating point.

### Authorization against Policy Complexity

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Authorization](21-Ontology.Principles#architecture-authorization) · Layer: [Security Core](26-Ontology.Schema#layer-security-core)

Scope of the second
[Policy Complexity](22-Ontology.Lexicon#lexicon-policy-complexity) · Layer: [Security Core](26-Ontology.Schema#layer-security-core)

Rule
"authorization" (security-core layer) is traded against "Policy Complexity" (security-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Policy Complexity" and choosing an explicit operating point.

### Access Control against Usability

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Access Control](21-Ontology.Principles#architecture-access-control) · Layer: [Security Core](26-Ontology.Schema#layer-security-core)

Scope of the second
[Usability](22-Ontology.Lexicon#lexicon-usability) · Layer: [Security Core](26-Ontology.Schema#layer-security-core)

Rule
"access-control" (security-core layer) is traded against "Usability" (security-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Usability" and choosing an explicit operating point.

### Role-Based Access Control (RBAC) against Role Explosion

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Role-Based Access Control (RBAC)](21-Ontology.Principles#architecture-role-based-access-control) · Layer: [Security Core](26-Ontology.Schema#layer-security-core)

Scope of the second
[Role Explosion](22-Ontology.Lexicon#lexicon-role-explosion) · Layer: [Security Core](26-Ontology.Schema#layer-security-core)

Rule
"role-based-access-control" (security-core layer) is traded against "Role Explosion" (security-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Role Explosion" and choosing an explicit operating point.

### Attribute-Based Access Control (ABAC) against Policy Complexity

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Attribute-Based Access Control (ABAC)](21-Ontology.Principles#architecture-attribute-based-access-control) · Layer: [Security Core](26-Ontology.Schema#layer-security-core)

Scope of the second
[Policy Complexity](22-Ontology.Lexicon#lexicon-policy-complexity) · Layer: [Security Core](26-Ontology.Schema#layer-security-core)

Rule
"attribute-based-access-control" (security-core layer) is traded against "Policy Complexity" (security-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Policy Complexity" and choosing an explicit operating point.

### Input Validation against Input Flexibility

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Input Validation](21-Ontology.Principles#architecture-input-validation) · Layer: [Security Core](26-Ontology.Schema#layer-security-core)

Scope of the second
[Input Flexibility](22-Ontology.Lexicon#lexicon-input-flexibility) · Layer: [Security Core](26-Ontology.Schema#layer-security-core)

Rule
"input-validation" (security-core layer) is traded against "Input Flexibility" (security-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Input Flexibility" and choosing an explicit operating point.

### Output Encoding against Formatting Flexibility

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Output Encoding](21-Ontology.Principles#architecture-output-encoding) · Layer: [Security Core](26-Ontology.Schema#layer-security-core)

Scope of the second
[Formatting Flexibility](22-Ontology.Lexicon#lexicon-formatting-flexibility) · Layer: [Security Core](26-Ontology.Schema#layer-security-core)

Rule
"output-encoding" (security-core layer) is traded against "Formatting Flexibility" (security-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Formatting Flexibility" and choosing an explicit operating point.

### Encryption at Rest against Key Operations

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Encryption at Rest](21-Ontology.Principles#architecture-encryption-at-rest) · Layer: [Security Core](26-Ontology.Schema#layer-security-core)

Scope of the second
[Key Operations](22-Ontology.Lexicon#lexicon-key-operations) · Layer: [Security Core](26-Ontology.Schema#layer-security-core)

Rule
"encryption-at-rest" (security-core layer) is traded against "Key Operations" (security-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Key Operations" and choosing an explicit operating point.

### Encryption in Transit against Certificate Management

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Encryption in Transit](21-Ontology.Principles#architecture-encryption-in-transit) · Layer: [Security Core](26-Ontology.Schema#layer-security-core)

Scope of the second
[Certificate Management](22-Ontology.Lexicon#lexicon-certificate-management) · Layer: [Security Core](26-Ontology.Schema#layer-security-core)

Rule
"encryption-in-transit" (security-core layer) is traded against "Certificate Management" (security-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Certificate Management" and choosing an explicit operating point.

### Secrets Management against Operational Complexity

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Secrets Management](21-Ontology.Principles#architecture-secrets-management) · Layer: [Security Core](26-Ontology.Schema#layer-security-core)

Scope of the second
[Operational Complexity](22-Ontology.Lexicon#lexicon-operational-complexity) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Rule
"secrets-management" (security-core layer) is traded against "Operational Complexity" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Operational Complexity" and choosing an explicit operating point.

### Privacy by Design against Analytics/Personalization

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Privacy by Design](21-Ontology.Principles#architecture-privacy-by-design) · Layer: [Security Core](26-Ontology.Schema#layer-security-core)

Scope of the second
[Analytics/Personalization](22-Ontology.Lexicon#lexicon-analytics-personalization) · Layer: [Security Core](26-Ontology.Schema#layer-security-core)

Rule
"privacy-by-design" (security-core layer) is traded against "Analytics/Personalization" (security-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Analytics/Personalization" and choosing an explicit operating point.

### Compliance against Delivery Speed

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Compliance](21-Ontology.Principles#architecture-compliance) · Layer: [Security Core](26-Ontology.Schema#layer-security-core)

Scope of the second
[Delivery Speed](22-Ontology.Lexicon#lexicon-delivery-speed) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Rule
"compliance" (security-core layer) is traded against "Delivery Speed" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Delivery Speed" and choosing an explicit operating point.

### Governance against Team Velocity

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Governance](21-Ontology.Principles#architecture-governance) · Layer: [Security Core](26-Ontology.Schema#layer-security-core)

Scope of the second
[Team Velocity](22-Ontology.Lexicon#lexicon-team-velocity) · Layer: [Security Core](26-Ontology.Schema#layer-security-core)

Rule
"governance" (security-core layer) is traded against "Team Velocity" (security-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Team Velocity" and choosing an explicit operating point.

### Policy Enforcement against False Positives

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Policy Enforcement](21-Ontology.Principles#architecture-policy-enforcement) · Layer: [Security Core](26-Ontology.Schema#layer-security-core)

Scope of the second
[False Positives](22-Ontology.Lexicon#lexicon-false-positives) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Rule
"policy-enforcement" (security-core layer) is traded against "False Positives" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "False Positives" and choosing an explicit operating point.

### Policy as Code against Policy Maintenance

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Policy as Code](21-Ontology.Principles#architecture-policy-as-code) · Layer: [Security Core](26-Ontology.Schema#layer-security-core)

Scope of the second
[Policy Maintenance](22-Ontology.Lexicon#lexicon-policy-maintenance) · Layer: [Security Core](26-Ontology.Schema#layer-security-core)

Rule
"policy-as-code" (security-core layer) is traded against "Policy Maintenance" (security-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Policy Maintenance" and choosing an explicit operating point.

### Risk Management against Speed

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Risk Management](21-Ontology.Principles#architecture-risk-management) · Layer: [Security Core](26-Ontology.Schema#layer-security-core)

Scope of the second
[Speed](22-Ontology.Lexicon#lexicon-speed) · Layer: [Security Core](26-Ontology.Schema#layer-security-core)

Rule
"risk-management" (security-core layer) is traded against "Speed" (security-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Speed" and choosing an explicit operating point.

### Continuous Compliance against Pipeline Complexity

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Continuous Compliance](21-Ontology.Principles#architecture-continuous-compliance) · Layer: [Security Core](26-Ontology.Schema#layer-security-core)

Scope of the second
[Pipeline Complexity](22-Ontology.Lexicon#lexicon-pipeline-complexity) · Layer: [Security Core](26-Ontology.Schema#layer-security-core)

Rule
"continuous-compliance" (security-core layer) is traded against "Pipeline Complexity" (security-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Pipeline Complexity" and choosing an explicit operating point.

### CSRF Protection against Client Complexity

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[CSRF Protection](21-Ontology.Principles#architecture-csrf-protection) · Layer: [Security Core](26-Ontology.Schema#layer-security-core)

Scope of the second
[Client Complexity](22-Ontology.Lexicon#lexicon-client-complexity) · Layer: [Security Core](26-Ontology.Schema#layer-security-core)

Rule
"csrf-protection" (security-core layer) is traded against "Client Complexity" (security-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Client Complexity" and choosing an explicit operating point.

### Parameterized Queries against Dynamic Query Flexibility

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Parameterized Queries](21-Ontology.Principles#architecture-parameterized-queries) · Layer: [Security Core](26-Ontology.Schema#layer-security-core)

Scope of the second
[Dynamic Query Flexibility](22-Ontology.Lexicon#lexicon-dynamic-query-flexibility) · Layer: [Security Core](26-Ontology.Schema#layer-security-core)

Rule
"parameterized-queries" (security-core layer) is traded against "Dynamic Query Flexibility" (security-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Dynamic Query Flexibility" and choosing an explicit operating point.

### Session Management against User Convenience

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Session Management](21-Ontology.Principles#architecture-session-management) · Layer: [Security Core](26-Ontology.Schema#layer-security-core)

Scope of the second
[User Convenience](22-Ontology.Lexicon#lexicon-user-convenience) · Layer: [Security Core](26-Ontology.Schema#layer-security-core)

Rule
"session-management" (security-core layer) is traded against "User Convenience" (security-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "User Convenience" and choosing an explicit operating point.

### Ports and Adapters Architecture against Boilerplate

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Ports and Adapters Architecture](21-Ontology.Principles#architecture-ports-and-adapters-architecture) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Scope of the second
[Boilerplate](22-Ontology.Lexicon#lexicon-boilerplate) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Rule
"ports-and-adapters-architecture" (structural-core layer) is traded against "Boilerplate" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Boilerplate" and choosing an explicit operating point.

### Ports and Adapters Architecture against Initial Complexity

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Ports and Adapters Architecture](21-Ontology.Principles#architecture-ports-and-adapters-architecture) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Scope of the second
[Initial Complexity](22-Ontology.Lexicon#lexicon-initial-complexity) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Rule
"ports-and-adapters-architecture" (structural-core layer) is traded against "Initial Complexity" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Initial Complexity" and choosing an explicit operating point.

### Clean Architecture against Boilerplate

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Clean Architecture](21-Ontology.Principles#architecture-clean-architecture) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Scope of the second
[Boilerplate](22-Ontology.Lexicon#lexicon-boilerplate) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Rule
"clean-architecture" (structural-core layer) is traded against "Boilerplate" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Boilerplate" and choosing an explicit operating point.

### Layered Architecture against Anemic Layers

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Layered Architecture](21-Ontology.Principles#architecture-layered-architecture) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Scope of the second
[Anemic Layers](22-Ontology.Lexicon#lexicon-anemic-layers) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Rule
"layered-architecture" (structural-core layer) is traded against "Anemic Layers" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Anemic Layers" and choosing an explicit operating point.

### Component-Based Architecture against Integration Overhead

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Component-Based Architecture](21-Ontology.Principles#architecture-component-based-architecture) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Scope of the second
[Integration Overhead](22-Ontology.Lexicon#lexicon-integration-overhead) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Rule
"component-based-architecture" (structural-core layer) is traded against "Integration Overhead" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Integration Overhead" and choosing an explicit operating point.

### Package by Feature against Shared Technical Concerns

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Package by Feature](21-Ontology.Principles#architecture-package-by-feature) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Scope of the second
[Shared Technical Concerns](22-Ontology.Lexicon#lexicon-shared-technical-concerns) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Rule
"package-by-feature" (structural-core layer) is traded against "Shared Technical Concerns" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Shared Technical Concerns" and choosing an explicit operating point.

### Microservices against Operational Complexity

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Microservices](21-Ontology.Principles#architecture-microservices) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Scope of the second
[Operational Complexity](22-Ontology.Lexicon#lexicon-operational-complexity) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Rule
"microservices" (structural-core layer) is traded against "Operational Complexity" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Operational Complexity" and choosing an explicit operating point.

### Microservices against Consistency

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Microservices](21-Ontology.Principles#architecture-microservices) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Scope of the second
[Consistency](21-Ontology.Principles#architecture-consistency) · Layer: [Atomic Boundary](26-Ontology.Schema#layer-atomic-boundary)

Rule
"microservices" (structural-core layer) is traded against "Consistency" (atomic-boundary layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Consistency" and choosing an explicit operating point.

### Monolith Architecture against Team Autonomy

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Monolith Architecture](21-Ontology.Principles#architecture-monolith-architecture) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Scope of the second
[Team Autonomy](22-Ontology.Lexicon#lexicon-team-autonomy) · Layer: [Human Factors](26-Ontology.Schema#layer-human-factors)

Rule
"monolith-architecture" (structural-core layer) is traded against "Team Autonomy" (human-factors layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Team Autonomy" and choosing an explicit operating point.

### Monolith Architecture against Independent Scaling

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Monolith Architecture](21-Ontology.Principles#architecture-monolith-architecture) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Scope of the second
[Independent Scaling](22-Ontology.Lexicon#lexicon-independent-scaling) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Rule
"monolith-architecture" (structural-core layer) is traded against "Independent Scaling" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Independent Scaling" and choosing an explicit operating point.

### Pipes and Filters against End-to-End Traceability

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Pipes and Filters](21-Ontology.Principles#architecture-pipes-and-filters) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Scope of the second
[End-to-End Traceability](22-Ontology.Lexicon#lexicon-end-to-end-traceability) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Rule
"pipes-and-filters" (structural-core layer) is traded against "End-to-End Traceability" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "End-to-End Traceability" and choosing an explicit operating point.

### Service-Oriented Architecture against Operational Overhead

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Service-Oriented Architecture](21-Ontology.Principles#architecture-service-oriented-architecture) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Scope of the second
[Operational Overhead](22-Ontology.Lexicon#lexicon-operational-overhead) · Layer: [Resource Core](26-Ontology.Schema#layer-resource-core)

Rule
"service-oriented-architecture" (structural-core layer) is traded against "Operational Overhead" (resource-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Operational Overhead" and choosing an explicit operating point.

### Space-Based Architecture against Consistency

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Space-Based Architecture](21-Ontology.Principles#architecture-space-based-architecture) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Scope of the second
[Consistency](21-Ontology.Principles#architecture-consistency) · Layer: [Atomic Boundary](26-Ontology.Schema#layer-atomic-boundary)

Rule
"space-based-architecture" (structural-core layer) is traded against "Consistency" (atomic-boundary layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Consistency" and choosing an explicit operating point.

### Closed Vocabulary against Naming Expressiveness

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Closed Vocabulary](21-Ontology.Principles#architecture-closed-vocabulary) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Scope of the second
[Naming Expressiveness](22-Ontology.Lexicon#lexicon-naming-expressiveness) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Rule
"closed-vocabulary" (structural-core layer) is traded against "Naming Expressiveness" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Naming Expressiveness" and choosing an explicit operating point.

### Bounded Nesting Depth against Tree Compactness

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Bounded Nesting Depth](21-Ontology.Principles#architecture-bounded-nesting-depth) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Scope of the second
[Tree Compactness](22-Ontology.Lexicon#lexicon-tree-compactness) · Layer: [Structural Core](26-Ontology.Schema#layer-structural-core)

Rule
"bounded-nesting-depth" (structural-core layer) is traded against "Tree Compactness" (structural-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Tree Compactness" and choosing an explicit operating point.

### Idempotency against State Tracking

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Idempotency](21-Ontology.Principles#architecture-idempotency) · Layer: [Atomic Boundary](26-Ontology.Schema#layer-atomic-boundary)

Scope of the second
[State Tracking](22-Ontology.Lexicon#lexicon-state-tracking) · Layer: [Atomic Boundary](26-Ontology.Schema#layer-atomic-boundary)

Rule
"idempotency" (atomic-boundary layer) is traded against "State Tracking" (atomic-boundary layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "State Tracking" and choosing an explicit operating point.

### Atomicity against Distributed Scalability

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Atomicity](21-Ontology.Principles#architecture-atomicity) · Layer: [Atomic Boundary](26-Ontology.Schema#layer-atomic-boundary)

Scope of the second
[Distributed Scalability](22-Ontology.Lexicon#lexicon-distributed-scalability) · Layer: [Atomic Boundary](26-Ontology.Schema#layer-atomic-boundary)

Rule
"atomicity" (atomic-boundary layer) is traded against "Distributed Scalability" (atomic-boundary layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Distributed Scalability" and choosing an explicit operating point.

### ACID against Distributed Availability

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[ACID](21-Ontology.Principles#architecture-acid) · Layer: [Atomic Boundary](26-Ontology.Schema#layer-atomic-boundary)

Scope of the second
[Distributed Availability](22-Ontology.Lexicon#lexicon-distributed-availability) · Layer: [Atomic Boundary](26-Ontology.Schema#layer-atomic-boundary)

Rule
"acid" (atomic-boundary layer) is traded against "Distributed Availability" (atomic-boundary layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Distributed Availability" and choosing an explicit operating point.

### ACID against BASE/Eventual Consistency

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[ACID](21-Ontology.Principles#architecture-acid) · Layer: [Atomic Boundary](26-Ontology.Schema#layer-atomic-boundary)

Scope of the second
[BASE/Eventual Consistency](22-Ontology.Lexicon#lexicon-base-eventual-consistency) · Layer: [Atomic Boundary](26-Ontology.Schema#layer-atomic-boundary)

Rule
"acid" (atomic-boundary layer) is traded against "BASE/Eventual Consistency" (atomic-boundary layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "BASE/Eventual Consistency" and choosing an explicit operating point.

### Transaction Boundary against Large Transaction Scope

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Transaction Boundary](21-Ontology.Principles#architecture-transaction-boundary) · Layer: [Atomic Boundary](26-Ontology.Schema#layer-atomic-boundary)

Scope of the second
[Large Transaction Scope](22-Ontology.Lexicon#lexicon-large-transaction-scope) · Layer: [Atomic Boundary](26-Ontology.Schema#layer-atomic-boundary)

Rule
"transaction-boundary" (atomic-boundary layer) is traded against "Large Transaction Scope" (atomic-boundary layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Large Transaction Scope" and choosing an explicit operating point.

### Unit of Work Pattern against Repository Complexity

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Unit of Work Pattern](21-Ontology.Principles#architecture-unit-of-work-pattern) · Layer: [Atomic Boundary](26-Ontology.Schema#layer-atomic-boundary)

Scope of the second
[Repository Complexity](22-Ontology.Lexicon#lexicon-repository-complexity) · Layer: [Atomic Boundary](26-Ontology.Schema#layer-atomic-boundary)

Rule
"unit-of-work-pattern" (atomic-boundary layer) is traded against "Repository Complexity" (atomic-boundary layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Repository Complexity" and choosing an explicit operating point.

### Consistency against Availability

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Consistency](21-Ontology.Principles#architecture-consistency) · Layer: [Atomic Boundary](26-Ontology.Schema#layer-atomic-boundary)

Scope of the second
[Availability](22-Ontology.Lexicon#lexicon-availability) · Layer: [Correctness Core](26-Ontology.Schema#layer-correctness-core)

Rule
"consistency" (atomic-boundary layer) is traded against "Availability" (correctness-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Availability" and choosing an explicit operating point.

### Consistency against Latency

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Consistency](21-Ontology.Principles#architecture-consistency) · Layer: [Atomic Boundary](26-Ontology.Schema#layer-atomic-boundary)

Scope of the second
[Latency](21-Ontology.Principles#architecture-latency) · Layer: [Performance Core](26-Ontology.Schema#layer-performance-core)

Rule
"consistency" (atomic-boundary layer) is traded against "Latency" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Latency" and choosing an explicit operating point.

### Isolation against Throughput

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Isolation](21-Ontology.Principles#architecture-isolation) · Layer: [Atomic Boundary](26-Ontology.Schema#layer-atomic-boundary)

Scope of the second
[Throughput](21-Ontology.Principles#architecture-throughput) · Layer: [Performance Core](26-Ontology.Schema#layer-performance-core)

Rule
"isolation" (atomic-boundary layer) is traded against "Throughput" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Throughput" and choosing an explicit operating point.

### Concurrency Control against Performance

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Concurrency Control](21-Ontology.Principles#architecture-concurrency-control) · Layer: [Atomic Boundary](26-Ontology.Schema#layer-atomic-boundary)

Scope of the second
[Performance](22-Ontology.Lexicon#lexicon-performance) · Layer: [Performance Core](26-Ontology.Schema#layer-performance-core)

Rule
"concurrency-control" (atomic-boundary layer) is traded against "Performance" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Performance" and choosing an explicit operating point.

### Optimistic Locking against Retry Complexity

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Optimistic Locking](21-Ontology.Principles#architecture-optimistic-locking) · Layer: [Atomic Boundary](26-Ontology.Schema#layer-atomic-boundary)

Scope of the second
[Retry Complexity](22-Ontology.Lexicon#lexicon-retry-complexity) · Layer: [Atomic Boundary](26-Ontology.Schema#layer-atomic-boundary)

Rule
"optimistic-locking" (atomic-boundary layer) is traded against "Retry Complexity" (atomic-boundary layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Retry Complexity" and choosing an explicit operating point.

### Pessimistic Locking against Deadlock Freedom

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Pessimistic Locking](21-Ontology.Principles#architecture-pessimistic-locking) · Layer: [Atomic Boundary](26-Ontology.Schema#layer-atomic-boundary)

Scope of the second
[Deadlock Freedom](22-Ontology.Lexicon#lexicon-deadlock-freedom) · Layer: [Atomic Boundary](26-Ontology.Schema#layer-atomic-boundary)

Rule
"pessimistic-locking" (atomic-boundary layer) is traded against "Deadlocks" (atomic-boundary layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Deadlocks" and choosing an explicit operating point.

### Pessimistic Locking against Latency

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Pessimistic Locking](21-Ontology.Principles#architecture-pessimistic-locking) · Layer: [Atomic Boundary](26-Ontology.Schema#layer-atomic-boundary)

Scope of the second
[Latency](21-Ontology.Principles#architecture-latency) · Layer: [Performance Core](26-Ontology.Schema#layer-performance-core)

Rule
"pessimistic-locking" (atomic-boundary layer) is traded against "Latency" (performance-core layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Latency" and choosing an explicit operating point.

### Pessimistic Locking against Lock-Free Throughput

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Pessimistic Locking](21-Ontology.Principles#architecture-pessimistic-locking) · Layer: [Atomic Boundary](26-Ontology.Schema#layer-atomic-boundary)

Scope of the second
[Lock-Free Throughput](22-Ontology.Lexicon#lexicon-lock-free-throughput) · Layer: [Atomic Boundary](26-Ontology.Schema#layer-atomic-boundary)

Rule
"pessimistic-locking" (atomic-boundary layer) is traded against "Lock-Free Throughput" (atomic-boundary layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Lock-Free Throughput" and choosing an explicit operating point.

### State Isolation against Data Sharing

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[State Isolation](21-Ontology.Principles#architecture-state-isolation) · Layer: [Atomic Boundary](26-Ontology.Schema#layer-atomic-boundary)

Scope of the second
[Data Sharing](22-Ontology.Lexicon#lexicon-data-sharing) · Layer: [Atomic Boundary](26-Ontology.Schema#layer-atomic-boundary)

Rule
"state-isolation" (atomic-boundary layer) is traded against "Data Sharing" (atomic-boundary layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Data Sharing" and choosing an explicit operating point.

### Controlled Side Effects against Performance Optimization

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Controlled Side Effects](21-Ontology.Principles#architecture-controlled-side-effects) · Layer: [Atomic Boundary](26-Ontology.Schema#layer-atomic-boundary)

Scope of the second
[Performance Optimization](22-Ontology.Lexicon#lexicon-performance-optimization) · Layer: [Atomic Boundary](26-Ontology.Schema#layer-atomic-boundary)

Rule
"controlled-side-effects" (atomic-boundary layer) is traded against "Performance Optimization" (atomic-boundary layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Performance Optimization" and choosing an explicit operating point.

### Petri Nets against Modeling Overhead

- Mechanism: [irreducible-tradeoff](26-Ontology.Schema#vocabulary-resolution-mechanism-irreducible-tradeoff)
- Derived from the layers

Details

Scope of the first
[Petri Nets](21-Ontology.Principles#architecture-petri-nets) · Layer: [Atomic Boundary](26-Ontology.Schema#layer-atomic-boundary)

Scope of the second
[Modeling Overhead](22-Ontology.Lexicon#lexicon-modeling-overhead) · Layer: [Atomic Boundary](26-Ontology.Schema#layer-atomic-boundary)

Rule
"petri-nets" (atomic-boundary layer) is traded against "Modeling Overhead" (atomic-boundary layer) — a principle cannot be scope-separated from a quality, metric, or cost it competes with; resolve by measuring "Modeling Overhead" and choosing an explicit operating point.

---

[Grammar](25-Ontology.Grammar) · [Reading](27-Anatomy.Reading)

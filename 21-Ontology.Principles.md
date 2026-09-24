# Ontology — Bane's Lab

> The Ontology: every architectural principle with its relations and repairs, the lexicon of terms, the algorithm contracts, the reasoning spine, the layer topology and the resolved tensions, rendered from the same queryable data the quality tooling reads.

Canonical: https://banes-lab.com/ontology

# The Ontology

The ontology is a queryable canon of software architecture. It holds every principle with its relations and its repair, every term with its definition, every algorithm with its contract, the reasoning that derives them, the layers they live in and how every tension between them is resolved, and every reference from one record to another is a link.

# Principles

446 of 446 shown

## Sections

- [anti-patterns](#arch-category-anti-patterns)
- [Architecture Review / Evolution / Governance Artifacts](#arch-category-architecture-review-evolution-governance-artifacts)
- [Behavioral Patterns](#arch-category-behavioral-patterns)
- [Causality / Ordering / Distributed Time](#arch-category-causality-ordering-distributed-time)
- [Codebase / System Architecture Styles](#arch-category-codebase-system-architecture-styles)
- [Contracts / Interfaces / Compatibility](#arch-category-contracts-interfaces-compatibility)
- [Control / Coordination / Centralization](#arch-category-control-coordination-centralization)
- [Core Modular Design](#arch-category-core-modular-design)
- [Correctness / Determinism / Verification](#arch-category-correctness-determinism-verification)
- [Creational Patterns](#arch-category-creational-patterns)
- [Domain Architecture](#arch-category-domain-architecture)
- [Error Handling / Resilience](#arch-category-error-handling-resilience)
- [Event / Messaging / Asynchronous Architecture](#arch-category-event-messaging-asynchronous-architecture)
- [Metadata / Self-Description / Declarative Systems](#arch-category-metadata-self-description-declarative-systems)
- [Metaprogramming / Language-Oriented Architecture](#arch-category-metaprogramming-language-oriented-architecture)
- [Model Architecture](#arch-category-model-architecture)
- [Observability / Auditability / Traceability](#arch-category-observability-auditability-traceability)
- [Plugin / Extensibility / IoC](#arch-category-plugin-extensibility-ioc)
- [Portability / Infrastructure / Deployment](#arch-category-portability-infrastructure-deployment)
- [Runtime Discovery / Dynamic Binding](#arch-category-runtime-discovery-dynamic-binding)
- [Scalability / Performance / Optimization](#arch-category-scalability-performance-optimization)
- [Schema / Canonical Data / Semantics](#arch-category-schema-canonical-data-semantics)
- [Security / Privacy / Compliance / Governance](#arch-category-security-privacy-compliance-governance)
- [Self-Healing / Recovery / Deployment Safety](#arch-category-self-healing-recovery-deployment-safety)
- [SOLID / Object-Oriented Design](#arch-category-solid-object-oriented-design)
- [Streaming / Pipeline / Dataflow Processing](#arch-category-streaming-pipeline-dataflow-processing)
- [Structural Patterns](#arch-category-structural-patterns)
- [Taxonomy / Classification / Naming](#arch-category-taxonomy-classification-naming)
- [Transactions / State / Concurrency](#arch-category-transactions-state-concurrency)

## anti-patterns

Every principle in this category is listed as a record. Each record carries its kind, its severity, the scopes it applies at and the layer it lives in, then the edge relations that join it to other records, the records that point back at it, the contracts that answer to it and the tensions it takes part in. The descriptors say how it is violated, detected, measured, repaired and enforced. Where the record carries one, an exemplar shows the shape before and after the principle is applied.

Relations diagram

The relations inside this category.

```mermaid
flowchart LR
n_big_ball_of_mud["Big Ball of Mud"]
n_god_object["God Object"]
n_concrete_coupling["Concrete Coupling"]
n_schema_drift["Schema Drift"]
n_implicit_contract["Implicit Contract"]
n_hardcoded_configuration["Hardcoded Configuration"]
n_shared_mutable_state["Shared Mutable State"]
n_boundary_leakage["Boundary Leakage"]
n_manual_only_governance["Manual-Only Governance"]
n_opaque_runtime_behavior["Opaque Runtime Behavior"]
n_unowned_risk["Unowned Risk"]
n_unobservable_failure["Unobservable Failure"]
n_unversioned_breaking_change["Unversioned Breaking Change"]
n_distributed_monolith["Distributed Monolith"]
n_shotgun_surgery["Shotgun Surgery"]
n_divergent_change["Divergent Change"]
n_feature_envy["Feature Envy"]
n_inappropriate_intimacy["Inappropriate Intimacy"]
n_message_chain["Message Chain"]
n_middle_man["Middle Man"]
n_data_clumps["Data Clumps"]
n_primitive_obsession["Primitive Obsession"]
n_stringly_typed_programming["Stringly Typed Programming"]
n_boolean_trap["Boolean Trap"]
n_long_parameter_list["Long Parameter List"]
n_magic_value["Magic Value"]
n_speculative_generality["Speculative Generality"]
n_premature_abstraction["Premature Abstraction"]
n_over_abstraction["Over-Abstraction"]
n_golden_hammer["Golden Hammer"]
n_pattern_cargo_cult["Pattern Cargo Cult"]
n_lava_flow["Lava Flow"]
n_zombie_code["Zombie Code"]
n_temporal_coupling["Temporal Coupling"]
n_hidden_side_effect["Hidden Side Effect"]
n_action_at_a_distance["Action at a Distance"]
n_ambient_context["Ambient Context"]
n_inconsistent_error_model["Inconsistent Error Model"]
n_exception_control_flow["Exception Control Flow"]
n_null_semantics_drift["Null Semantics Drift"]
n_anemic_domain_model["Anemic Domain Model"]
n_transaction_script_sprawl["Transaction Script Sprawl"]
n_fat_controller["Fat Controller"]
n_repository_dump["Repository Dump"]
n_utility_dump["Utility Dump"]
n_framework_leakage["Framework Leakage"]
n_vendor_lock_in_leakage["Vendor Lock-In Leakage"]
n_circular_dependency["Circular Dependency"]
n_cyclic_deployment_dependency["Cyclic Deployment Dependency"]
n_synchronous_chain_trap["Synchronous Chain Trap"]
n_chatty_interface["Chatty Interface"]
n_n_plus_one_query["N Plus One Query"]
n_cache_poisoning_by_design["Cache Poisoning by Design"]
n_retry_storm["Retry Storm"]
n_timeout_omission["Timeout Omission"]
n_missing_backpressure["Missing Backpressure"]
n_silent_data_corruption["Silent Data Corruption"]
n_lost_update["Lost Update"]
n_dual_write["Dual Write"]
n_read_your_writes_violation["Read-Your-Writes Violation"]
n_security_theater["Security Theater"]
n_authorization_scattering["Authorization Scattering"]
n_secret_sprawl["Secret Sprawl"]
n_personal_data_oversharing["Personal Data Oversharing"]
n_observability_noise["Observability Noise"]
n_log_as_control_flow["Log-as-Control-Flow"]
n_manual_runbook_dependency["Manual Runbook Dependency"]
n_big_bang_release["Big-Bang Release"]
n_irreversible_migration["Irreversible Migration"]
n_big_upfront_frozen_architecture["Big-Upfront Frozen Architecture"]
n_architecture_astronaut["Architecture Astronaut"]
n_feature_only_design["Feature-Only Design"]
n_test_pyramid_inversion["Test Pyramid Inversion"]
n_mock_mirage["Mock Mirage"]
n_flaky_test_normalization["Flaky Test Normalization"]
n_prompt_sprawl["Prompt Sprawl"]
n_ungrounded_content["Ungrounded Content"]
n_model_version_ambiguity["Model Version Ambiguity"]
```

### Big Ball of Mud

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [modularity](25-Ontology.Schema#force-modularity), [state_transaction](25-Ontology.Schema#force-state-transaction)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[Component-Based Architecture](21-Ontology.Principles#arch-component-based-architecture), [Modularity](21-Ontology.Principles#arch-modularity)

Violated by
Allow boundaries to remain implicit, permit unrestricted dependencies, mix concerns freely, share mutable state broadly, and accumulate changes without architectural segmentation.

Detected by
[cyclic_dependencies](22-Ontology.Lexicon#lex-cyclic-dependencies), high_graph_density, unowned_modules, cross_layer_imports, large_change_blast_radius

Measured by
none

Refactored by
define_boundaries, split_modules, enforce_dependency_rules, assign_ownership, add_fitness_functions

Enforced by
none

Before

```typescript
function handle(req) {
  const foo = db.query(req.body.sql);
  render(foo);
  email(foo);
  audit(foo);
  cache(foo);
}
```

After

```typescript
class CreateFoo {
  constructor(
    private readonly foos: FooRepository,
    private readonly events: EventPublisher,
  ) {}
  execute(input: CreateFooInput) {
    const foo = Foo.create(input);
    this.foos.save(foo);
    this.events.publish(fooCreated(foo));
  }
}
```

### God Object

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [modularity](25-Ontology.Schema#force-modularity), [semantic_consistency](25-Ontology.Schema#force-semantic-consistency), [domain_boundary](25-Ontology.Schema#force-domain-boundary), [control_coordination](25-Ontology.Schema#force-control-coordination)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[Single Responsibility Principle (SRP)](21-Ontology.Principles#arch-single-responsibility), [High Cohesion](21-Ontology.Principles#arch-high-cohesion)

Violated by
Centralize unrelated responsibilities into one object, route unrelated behavior through it, accumulate state and dependencies, and make the object the default modification point.

Detected by
large_class, many_unrelated_methods, many_dependencies, high_fan_in, multiple_reasons_to_change

Measured by
none

Refactored by
extract_class, split_responsibilities, move_method, extract_domain_service, introduce_facade_only_if_boundary_needed

Enforced by
none

Before

```typescript
class FooManager {
  createFoo() {}
  priceFoo() {}
  renderFoo() {}
  emailFoo() {}
  auditFoo() {}
  shipFoo() {}
}
```

After

```typescript
class FooFactory {
  create(input: CreateFooInput): Foo {}
}
class FooPricer {
  price(foo: Foo): Money {}
}
class FooShipper {
  ship(foo: Foo): void {}
}
```

### Concrete Coupling

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [modularity](25-Ontology.Schema#force-modularity)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[Interface-Based Design](21-Ontology.Principles#arch-interface-based-design), [Abstraction](21-Ontology.Principles#arch-abstraction), [Replaceability](21-Ontology.Principles#arch-replaceability)

Violated by
Let high-level policy depend directly on low-level implementations, vendor APIs, framework classes, or concrete constructors, then spread those concrete assumptions across the core.

Detected by
domain_imports_infrastructure, vendor_sdk_in_core, new_dependency_inside_business_logic, missing_interface_boundary

Measured by
none

Refactored by
extract_interface, introduce_port, extract_adapter, inject_dependency, apply_DIP

Enforced by
none

Before

```typescript
class FooService {
  private readonly store = new SqlFooStore();
}
```

After

```typescript
class FooService {
  constructor(private readonly store: FooStore) {}
}
```

### Schema Drift

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [contract_compatibility](25-Ontology.Schema#force-contract-compatibility), [security_governance](25-Ontology.Schema#force-security-governance), [model_governance](25-Ontology.Schema#force-model-governance)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[Data Contract](21-Ontology.Principles#arch-data-contract), [Canonical Schema](21-Ontology.Principles#arch-canonical-schema)

Violated by
Allow producers, consumers, storage models, and documentation to evolve independently without versioned schema governance, then let payload meaning diverge over time.

Detected by
schema_diff_failure, missing_schema_registry, consumer_parse_errors, undocumented_field_changes, nullability_mismatch

Measured by
none

Refactored by
define_schema_contract, version_schema, add_compatibility_tests, centralize_schema_registry, validate_payloads

Enforced by
none

Before

```typescript
type FooApi = { id: string; label: string };
type FooDb = { id: string; name: string; extra: string };
```

After

```typescript
const FooSchema = schema({ id: fooIdSchema, name: nonEmptyString });
type Foo = Infer<typeof FooSchema>;
fooApi.use(FooSchema);
fooDb.use(FooSchema);
```

### Implicit Contract

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [contract_compatibility](25-Ontology.Schema#force-contract-compatibility), [causality_ordering](25-Ontology.Schema#force-causality-ordering)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[Explicit Contracts](21-Ontology.Principles#arch-explicit-contracts)

Violated by
Encode assumptions in code behavior, naming, [ordering](22-Ontology.Lexicon#lex-ordering), timing, [side effects](22-Ontology.Lexicon#lex-side-effects), or undocumented payload shapes instead of declaring them as explicit contracts.

Detected by
public_API_without_schema, undocumented_side_effect, dynamic_map_boundary, tests_depend_on_internal_behavior, tribal_knowledge_required

Measured by
none

Refactored by
add_explicit_contract, define_preconditions, define_postconditions, add_schema, add_contract_tests

Enforced by
none

Before

```typescript
function saveFoo(foo) {
  return db.insert(foo);
}
```

After

```typescript
interface Foo {
  id: FooId;
  name: NonEmptyString;
}
function saveFoo(foo: Foo): Promise<void> {
  return fooStore.save(foo);
}
```

### Hardcoded Configuration

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [semantic_consistency](25-Ontology.Schema#force-semantic-consistency), [state_transaction](25-Ontology.Schema#force-state-transaction)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[Declarative Configuration](21-Ontology.Principles#arch-declarative-configuration), [Configuration Externalization](21-Ontology.Principles#arch-configuration-externalization)

Violated by
Embed environment, path, credential, feature, service endpoint, or policy values directly into code, then duplicate those assumptions across runtime contexts.

Detected by
hardcoded_URL, hardcoded_path, hardcoded_secret, environment_branching_in_code, duplicated_config_literal

Measured by
none

Refactored by
externalize_configuration, add_config_schema, centralize_config_source, validate_environment, remove_secret_from_code

Enforced by
none

Before

```typescript
const client = new FooClient("https://foo.prod.example", "sk_live_abc123");
```

After

```typescript
const config = FooConfigSchema.parse({
  url: process.env.FOO_URL,
  key: process.env.FOO_KEY,
});
const client = new FooClient(config);
```

### Shared Mutable State

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [modularity](25-Ontology.Schema#force-modularity), [state_transaction](25-Ontology.Schema#force-state-transaction)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[Immutability](21-Ontology.Principles#arch-immutability), [State Isolation](21-Ontology.Principles#arch-state-isolation)

Violated by
Expose writable state across modules, allow multiple actors to mutate it, omit ownership and synchronization, and let behavior depend on mutation order.

Detected by
global_mutable_object, public_mutable_fields, shared_cache_without_policy, race_condition, order_dependent_tests

Measured by
none

Refactored by
encapsulate_state, assign_owner, make_immutable, add_transaction_boundary, apply_concurrency_control

Enforced by
none

Before

```typescript
let currentFoo = null;
function setFoo(f) {
  currentFoo = f;
}
function useFoo() {
  return currentFoo.name;
}
```

After

```typescript
class FooContext {
  constructor(private readonly foo: Foo) {}
  name() {
    return this.foo.name;
  }
}
```

### Boundary Leakage

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [modularity](25-Ontology.Schema#force-modularity), [model_governance](25-Ontology.Schema#force-model-governance)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[Explicit Boundaries](21-Ontology.Principles#arch-explicit-boundaries)

Violated by
Permit internal models, infrastructure types, persistence structures, or private module APIs to cross intended architectural boundaries.

Detected by
internal_package_imported_externally, database_entity_exposed_as_API, vendor_type_in_domain, private_module_used_by_other_module

Measured by
none

Refactored by
restrict_exports, introduce_DTO, add_adapter, add_facade, enforce_import_rules

Enforced by
none

Before

```typescript
app.get("/foo/:id", async (req, res) =>
  res.json(await ormFoo.findByPk(req.params.id)),
);
```

After

```typescript
app.get("/foo/:id", async (req, res) =>
  res.json(toFooDto(await getFoo.execute(req.params.id))),
);
```

### Manual-Only Governance

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [correctness_verification](25-Ontology.Schema#force-correctness-verification), [security_governance](25-Ontology.Schema#force-security-governance)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[Policy as Code](21-Ontology.Principles#arch-policy-as-code)

Violated by
Encode architecture rules in documents, meetings, or reviewer memory without executable checks, [metrics](22-Ontology.Lexicon#lex-metrics), or automated enforcement.

Detected by
rule_exists_only_in_docs, no_CI_gate, reviewer_specific_enforcement, repeated_same_violation, missing_fitness_function

Measured by
none

Refactored by
create_fitness_function, add_static_check, add_policy_as_code, add_architecture_test, track_rule_metrics

Enforced by
none

Before

```typescript
const CONVENTION = "remember to prefix every foo id with foo_";
```

After

```typescript
export const rule = {
  id: "valid-foo-id",
  check: (id: string) => id.startsWith("foo_"),
};
```

### Opaque Runtime Behavior

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [runtime_extensibility](25-Ontology.Schema#force-runtime-extensibility), [metaprogramming_modeling](25-Ontology.Schema#force-metaprogramming-modeling)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[Introspection](21-Ontology.Principles#arch-introspection)

Violated by
Let runtime behavior emerge from hidden reflection, implicit registration, undocumented configuration, [side effects](22-Ontology.Lexicon#lex-side-effects), or untraced dynamic binding.

Detected by
dynamic_binding_without_manifest, missing_startup_report, unlogged_plugin_loading, implicit_reflection_scan, untraceable_side_effect

Measured by
none

Refactored by
add_manifest, log_binding_decisions, emit_runtime_topology, add_capability_declaration, add_discovery_validation

Enforced by
none

Before

```typescript
function processFoo(foo) {
  doWork(foo);
}
```

After

```typescript
function processFoo(foo: Foo) {
  logger.info("foo.process.start", { fooId: foo.id });
  const result = doWork(foo);
  logger.info("foo.process.done", { fooId: foo.id, outcome: result.status });
}
```

### Unowned Risk

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [architecture_evolution](25-Ontology.Schema#force-architecture-evolution)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[Risk Management](21-Ontology.Principles#arch-risk-management)

Violated by
Identify a risk without assigning owner, severity, [mitigation](22-Ontology.Lexicon#lex-mitigation), review date, acceptance status, or escalation path.

Detected by
risk_without_owner, ADR_missing_consequence_owner, security_finding_unassigned, known_gap_without_due_date, accepted_risk_without_expiry

Measured by
none

Refactored by
assign_owner, classify_severity, define_mitigation, record_acceptance, schedule_review

Enforced by
none

Before

```typescript
await payment.charge(foo);
```

After

```typescript
const outcome = await payment.charge(foo);
if (!outcome.ok) {
  logger.error("foo.charge.failed", outcome);
  throw new ChargeFailedError(foo.id);
}
```

### Unobservable Failure

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [contract_compatibility](25-Ontology.Schema#force-contract-compatibility)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[Observability](21-Ontology.Principles#arch-observability)

Violated by
Permit operations to fail without structured logs, [metrics](22-Ontology.Lexicon#lex-metrics), alerts, [traces](22-Ontology.Lexicon#lex-traces), audit records, or user-visible error contracts.

Detected by
empty_catch, swallowed_exception, missing_error_log, no_alert_on_critical_path, missing_trace_span, missing_audit_record

Measured by
none

Refactored by
add_error_boundary, emit_structured_log, add_metric, add_alert, add_trace_span, add_audit_log

Enforced by
none

Before

```typescript
try {
  await ship(foo);
} catch {}
```

After

```typescript
try {
  await ship(foo);
} catch (error) {
  logger.error("foo.ship.failed", error);
  metrics.increment("foo.ship.failure");
  throw new ShipFailedError(foo.id);
}
```

### Unversioned Breaking Change

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [contract_compatibility](25-Ontology.Schema#force-contract-compatibility), [event_messaging](25-Ontology.Schema#force-event-messaging), [architecture_evolution](25-Ontology.Schema#force-architecture-evolution)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[Consumer-Driven Contracts](21-Ontology.Principles#arch-consumer-driven-contracts)

Violated by
Change a public API, [schema](22-Ontology.Lexicon#lex-schema), event, protocol, behavior, or package contract incompatibly without version bump, deprecation path, compatibility test, or migration notice.

Detected by
API_diff_breaking, schema_field_removed, type_narrowed, event_semantics_changed, no_version_bump, no_deprecation_window

Measured by
none

Refactored by
bump_version, add_compatibility_adapter, deprecate_gradually, add_contract_tests, publish_migration_guide

Enforced by
none

Before

```typescript
app.get("/foo", () => ({ label: foo.name }));
```

After

```typescript
app.get("/v2/foo", () => ({ name: foo.name }));
app.get("/v1/foo", () => ({ label: foo.name }));
```

### Distributed Monolith

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [modularity](25-Ontology.Schema#force-modularity), [contract_compatibility](25-Ontology.Schema#force-contract-compatibility), [state_transaction](25-Ontology.Schema#force-state-transaction)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[Microservices](21-Ontology.Principles#arch-microservices)

Violated by
Split deployment units without splitting data ownership, transaction boundaries, [failure isolation](22-Ontology.Lexicon#lex-failure-isolation), [contracts](22-Ontology.Lexicon#lex-contracts), or autonomous release capability.

Detected by
[shared_database](22-Ontology.Lexicon#lex-shared-database), cross_service_transactions, lockstep_deployments, deep_sync_call_chain, shared_business_logic_package, consumer_breakage_on_service_change

Measured by
none

Refactored by
own_data_per_service, define_service_contracts, introduce_events, add_outbox, split_bounded_context, enable_independent_deployment

Enforced by
none

Before

```typescript
async function createFoo(foo) {
  await http.post("bar-service/validate", foo);
  await http.post("baz-service/price", foo);
  await http.post("qux-service/save", foo);
}
```

After

```typescript
async function createFoo(input: CreateFooInput) {
  const foo = Foo.create(input);
  await fooStore.save(foo);
  await outbox.append(fooCreated(foo));
}
```

### Shotgun Surgery

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [modularity](25-Ontology.Schema#force-modularity)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[High Cohesion](21-Ontology.Principles#arch-high-cohesion)

Violated by
Scatter one conceptual responsibility across many files so one change requires many coordinated edits.

Detected by
same_change_touches_many_files, repeated_commit_cochanges, duplicated_rule_fragments

Measured by
none

Refactored by
centralize_rule, extract_module, move_behavior_to_owner, add_single_source_of_truth

Enforced by
none

Before

```typescript
const taxA = value * 0.2;
const taxB = other * 0.2;
const taxC = more * 0.2;
```

After

```typescript
const FOO_TAX_RATE = 0.2;
function taxFoo(value: number) {
  return value * FOO_TAX_RATE;
}
```

### Divergent Change

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [modularity](25-Ontology.Schema#force-modularity)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[Single Responsibility Principle (SRP)](21-Ontology.Principles#arch-single-responsibility)

Violated by
Place unrelated responsibilities in the same module so unrelated change reasons repeatedly modify one artifact.

Detected by
unrelated_commits_touch_same_file, mixed_methods, mixed_dependencies

Measured by
none

Refactored by
split_module, extract_class, separate_concerns, move_method

Enforced by
none

Before

```typescript
class Foo {
  renderHtml() {}
  saveToSql() {}
  sendEmail() {}
  parseCsv() {}
}
```

After

```typescript
class Foo {}
class FooView {
  render(foo: Foo): string {}
}
class FooStore {
  save(foo: Foo): Promise<void> {}
}
```

### Feature Envy

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [modularity](25-Ontology.Schema#force-modularity), [contract_compatibility](25-Ontology.Schema#force-contract-compatibility)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[Encapsulation](21-Ontology.Principles#arch-encapsulation)

Violated by
Let one module repeatedly inspect or manipulate another module’s data instead of moving behavior to the data owner.

Detected by
many_getters_from_other_object, logic_using_foreign_fields, domain_rule_outside_owner

Measured by
none

Refactored by
move_method, encapsulate_state, add_domain_behavior, introduce_service_boundary

Enforced by
none

Before

```typescript
function totalFoo(bar: Bar) {
  return bar.items.reduce((s, i) => s + i.price * i.qty, 0);
}
```

After

```typescript
class Bar {
  total(): Money {
    return this.items.reduce((s, i) => s + i.subtotal(), 0);
  }
}
```

### Inappropriate Intimacy

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [modularity](25-Ontology.Schema#force-modularity), [contract_compatibility](25-Ontology.Schema#force-contract-compatibility)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[Low Coupling](21-Ontology.Principles#arch-low-coupling)

Violated by
Allow modules or classes to rely on each other’s internals, private structure, lifecycle, or undocumented state.

Detected by
friend-like access, private API usage, tests_reach_internals, internal_package_import

Measured by
none

Refactored by
hide_internal, introduce_public_contract, add_facade, restrict_exports

Enforced by
none

Before

```typescript
bar.foo._internalState.status = "ready";
```

After

```typescript
bar.foo.markReady();
```

### Message Chain

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [event_messaging](25-Ontology.Schema#force-event-messaging)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[Low Coupling](21-Ontology.Principles#arch-low-coupling)

Violated by
Require clients to traverse a chain of objects to reach behavior or data, exposing internal object graph structure.

Detected by
a.getB().getC().doX, deep_property_access, repeated_navigation_paths

Measured by
none

Refactored by
hide_delegate, introduce_facade_method, move_behavior_to_owner

Enforced by
none

Before

```typescript
const city = foo.getOwner().getAddress().getCity().getName();
```

After

```typescript
const city = foo.ownerCityName();
```

### Middle Man

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [modularity](25-Ontology.Schema#force-modularity), [correctness_verification](25-Ontology.Schema#force-correctness-verification), [control_coordination](25-Ontology.Schema#force-control-coordination)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[Abstraction](21-Ontology.Principles#arch-abstraction)

Violated by
Insert a module that delegates almost everything without adding policy, [abstraction](24-Ontology.Reasoning#reason-mode-abstraction), [validation](21-Ontology.Principles#arch-validation), [orchestration](21-Ontology.Principles#arch-orchestration), or simplification.

Detected by
thin_methods_only_delegate, low_logic_density, one_to_one_wrapper_methods

Measured by
none

Refactored by
remove_layer, inline_delegate, promote_to_real_facade_if_boundary_needed

Enforced by
none

Before

```typescript
class FooService {
  save(foo: Foo) {
    return this.store.save(foo);
  }
  find(id: FooId) {
    return this.store.find(id);
  }
}
```

After

```typescript
const fooStore: FooStore = new SqlFooStore();
```

### Data Clumps

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [contract_compatibility](25-Ontology.Schema#force-contract-compatibility)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[Value Object](21-Ontology.Principles#arch-value-object)

Violated by
Pass the same group of fields together repeatedly without naming the group as a value object or contract.

Detected by
same_parameters_repeated, same_fields_appear_together, DTO_shape_duplicated

Measured by
none

Refactored by
introduce_value_object, add_DTO, name_concept, validate_as_group

Enforced by
none

Before

```typescript
function shipFoo(street: string, city: string, zip: string, country: string) {}
```

After

```typescript
interface Address {
  street: string;
  city: string;
  zip: string;
  country: string;
}
function shipFoo(address: Address) {}
```

### Primitive Obsession

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [correctness_verification](25-Ontology.Schema#force-correctness-verification), [domain_boundary](25-Ontology.Schema#force-domain-boundary)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[Value Object](21-Ontology.Principles#arch-value-object)

Violated by
Represent meaningful domain concepts as raw strings, numbers, booleans, or maps without type, [validation](21-Ontology.Principles#arch-validation), or behavior.

Detected by
many_string_ids, repeated_validation, boolean_flags, magic_values

Measured by
none

Refactored by
introduce_value_object, narrow_type, add_enum, encapsulate_validation

Enforced by
none

Before

```typescript
function transfer(fooId: string, amount: number, currency: string) {}
```

After

```typescript
class Money {
  constructor(
    readonly amount: number,
    readonly currency: Currency,
  ) {}
}
function transfer(fooId: FooId, money: Money) {}
```

### Stringly Typed Programming

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [architecture_evolution](25-Ontology.Schema#force-architecture-evolution)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[Type Safety](21-Ontology.Principles#arch-type-safety)

Violated by
Encode behavior, types, states, permissions, or protocols as unchecked strings.

Detected by
string_mode_switch, repeated_string_constants, string_permissions, string_status_values

Measured by
none

Refactored by
add_enum, add_discriminated_union, centralize_constants, schema_validate

Enforced by
none

Before

```typescript
if (foo.status === "reddy") ship(foo);
```

After

```typescript
enum FooStatus {
  Ready,
  Shipped,
}
if (foo.status === FooStatus.Ready) ship(foo);
```

### Boolean Trap

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [architecture_evolution](25-Ontology.Schema#force-architecture-evolution)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[Intent-Revealing Interface](21-Ontology.Principles#arch-intent-revealing-interface)

Violated by
Use boolean parameters or flags that hide intent and create ambiguous call sites or combinatorial behavior.

Detected by
method(true, false), multiple_boolean_params, flag_argument_controls_behavior

Measured by
none

Refactored by
replace_boolean_with_enum, split_method, introduce_options_object, name_intent

Enforced by
none

Before

```typescript
createFoo(true, false, true);
```

After

```typescript
createFoo({ active: true, archived: false, notify: true });
```

### Long Parameter List

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [modularity](25-Ontology.Schema#force-modularity), [contract_compatibility](25-Ontology.Schema#force-contract-compatibility), [correctness_verification](25-Ontology.Schema#force-correctness-verification), [object_creation](25-Ontology.Schema#force-object-creation)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[Value Object](21-Ontology.Principles#arch-value-object)

Violated by
Grow function or constructor signatures until related inputs, optional modes, and dependencies become hard to understand or validate.

Detected by
arity_above_threshold, repeated_parameter_groups, many_optional_params

Measured by
none

Refactored by
introduce_parameter_object, builder, [value_object](21-Ontology.Principles#arch-value-object), dependency_container

Enforced by
none

Before

```typescript
function makeFoo(a, b, c, d, e, f, g) {}
```

After

```typescript
interface MakeFooInput {
  a: A;
  b: B;
  c: C;
  d: D;
  e: E;
  f: F;
  g: G;
}
function makeFoo(input: MakeFooInput) {}
```

### Magic Value

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [domain_boundary](25-Ontology.Schema#force-domain-boundary)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[Single Source of Truth](21-Ontology.Principles#arch-single-source-of-truth)

Violated by
Encode policy, [thresholds](22-Ontology.Lexicon#lex-thresholds), status, timing, permissions, or domain rules as unexplained literals.

Detected by
repeated_number_literal, unexplained_string_literal, inline_threshold, hidden_timeout

Measured by
none

Refactored by
name_constant, centralize_rule, externalize_config_if_runtime_variable, document_semantics

Enforced by
none

Before

```typescript
if (foo.retries > 3) fail(foo);
```

After

```typescript
const MAX_FOO_RETRIES = 3;
if (foo.retries > MAX_FOO_RETRIES) fail(foo);
```

### Speculative Generality

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [runtime_extensibility](25-Ontology.Schema#force-runtime-extensibility)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[Minimum Viable Architecture](21-Ontology.Principles#arch-minimum-viable-architecture)

Violated by
Build abstractions, [extension points](21-Ontology.Principles#arch-extension-points), layers, or configuration for variation that has no evidence of existing or near-term need.

Detected by
single_implementation_interface, unused_extension_point, config_never_varies, abstract_base_without_variants

Measured by
none

Refactored by
inline_abstraction, remove_unused_extension, defer_generalization, apply_minimum_viable_architecture

Enforced by
none

Before

```typescript
abstract class AbstractFooProviderFactoryBase<T> {
  abstract create(): T;
}
```

After

```typescript
function createFoo(input: CreateFooInput): Foo {
  return Foo.create(input);
}
```

### Premature Abstraction

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [modularity](25-Ontology.Schema#force-modularity)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[Evolutionary Architecture](21-Ontology.Principles#arch-evolutionary-architecture)

Violated by
Extract a shared abstraction before variation is understood, causing the abstraction to fit no use case well.

Detected by
many_flags_in_shared_abstraction, subclasses_override_most_behavior, callers_work_around_abstraction

Measured by
none

Refactored by
duplicate_until_pattern_stabilizes, split_abstraction, extract_later_from_evidence

Enforced by
none

Before

```typescript
interface FooStrategy {
  run(): void;
}
class OnlyFooStrategy implements FooStrategy {
  run() {}
}
```

After

```typescript
function runFoo() {}
```

### Over-Abstraction

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [contract_compatibility](25-Ontology.Schema#force-contract-compatibility)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[Minimum Viable Architecture](21-Ontology.Principles#arch-minimum-viable-architecture)

Violated by
Add too many interfaces, layers, factories, [adapters](22-Ontology.Lexicon#lex-adapters), or generic types relative to actual variability.

Detected by
deep_call_stack_for_simple_task, one_method_interfaces, factory_of_factory, abstraction_ratio_too_high

Measured by
none

Refactored by
collapse_layers, inline_interface, remove_unused_indirection, preserve_only_real_boundaries

Enforced by
none

Before

```typescript
const foo = fooFactoryProvider.getFactory().createBuilder().build();
```

After

```typescript
const foo = Foo.create(input);
```

### Golden Hammer

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [architecture_evolution](25-Ontology.Schema#force-architecture-evolution)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[First-Principles Design](21-Ontology.Principles#arch-first-principles-design)

Violated by
Apply a familiar pattern, framework, architecture style, or technology to problems regardless of fit.

Detected by
same_pattern_everywhere, solution_precedes_problem, ADR_missing_alternatives, high_workaround_count

Measured by
none

Refactored by
force_analysis, tradeoff_matrix, ADR_with_alternatives, contextual_pattern_selection

Enforced by
none

Before

```typescript
const config = parseFooConfig(runRegexOverEverything(rawYaml));
```

After

```typescript
const config = FooConfigSchema.parse(yaml.load(rawYaml));
```

### Pattern Cargo Cult

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [contract_compatibility](25-Ontology.Schema#force-contract-compatibility), [correctness_verification](25-Ontology.Schema#force-correctness-verification)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[First-Principles Design](21-Ontology.Principles#arch-first-principles-design)

Violated by
Copy named patterns or architecture styles without implementing their required forces, [contracts](22-Ontology.Lexicon#lex-contracts), constraints, or validation gates.

Detected by
ports_without_boundary_rules, plugins_without_contracts, events_without_idempotency, microservices_without_autonomy

Measured by
none

Refactored by
validate_required_forces, add_missing_contracts, rename_if_not_pattern, remove_pattern_shell

Enforced by
none

Before

```typescript
class FooSingletonFactoryObserverProxy {}
```

After

```typescript
class FooService {
  constructor(private readonly store: FooStore) {}
}
```

### Lava Flow

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [architecture_evolution](25-Ontology.Schema#force-architecture-evolution)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[Evolutionary Architecture](21-Ontology.Principles#arch-evolutionary-architecture)

Violated by
Preserve obsolete, half-migrated, or unexplained code paths because no record says whether they are still needed.

Detected by
old_paths_never_called, deprecated_code_without_removal_date, feature_flags_stuck_on_or_off, comments_say_do_not_touch

Measured by
none

Refactored by
usage_instrumentation, owner_assignment, deprecation_plan, delete_after_evidence

Enforced by
none

Before

```typescript
function saveFoo(foo) {
  legacySaveV1(foo);
  if (false) legacySaveV2(foo);
  newSave(foo);
}
```

After

```typescript
function saveFoo(foo: Foo) {
  return fooStore.save(foo);
}
```

### Zombie Code

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [architecture_evolution](25-Ontology.Schema#force-architecture-evolution)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[Evolutionary Architecture](21-Ontology.Principles#arch-evolutionary-architecture)

Violated by
Leave unreachable, unused, or disabled code in the system where it keeps misleading the developer and the model, and can be reactivated by accident.

Detected by
unused_exports, unreachable_branches, dead_feature_flags, zero_runtime_hits

Measured by
none

Refactored by
delete_code, archive_reference, remove_exports, add_dead_code_check

Enforced by
none

Before

```typescript
function computeFoo() {}
function computeFooOld() {}
function computeFooDeprecated() {}
```

After

```typescript
function computeFoo() {}
```

### Temporal Coupling

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [modularity](25-Ontology.Schema#force-modularity), [contract_compatibility](25-Ontology.Schema#force-contract-compatibility), [correctness_verification](25-Ontology.Schema#force-correctness-verification), [causality_ordering](25-Ontology.Schema#force-causality-ordering)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[Statelessness](21-Ontology.Principles#arch-statelessness)

Violated by
Require operations to be called in a specific undocumented order for correctness.

Detected by
must_call_initialize_first, method_fails_before_setup, order_dependent_tests, state_machine_hidden_in_calls

Measured by
none

Refactored by
encode_state_machine, constructor_valid_state, make_order_explicit, add_precondition

Enforced by
none

Before

```typescript
foo.init();
foo.configure();
foo.start();
```

After

```typescript
const foo = Foo.start(config);
```

### Hidden Side Effect

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [event_messaging](25-Ontology.Schema#force-event-messaging)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[Controlled Side Effects](21-Ontology.Principles#arch-controlled-side-effects)

Violated by
Make an operation appear like a query or pure function while it mutates state, performs I/O, emits events, or changes global context.

Detected by
getter_mutates_state, query_writes, function_emits_event_unexpectedly, global_context_modified

Measured by
none

Refactored by
rename_command, separate_query_from_command, make_effect_explicit, move_to_effect_boundary

Enforced by
none

Before

```typescript
function getFoo(id: FooId) {
  audit.log(id);
  return fooStore.find(id);
}
```

After

```typescript
function getFoo(id: FooId) {
  return fooStore.find(id);
}
function auditFooAccess(id: FooId) {
  audit.log(id);
}
```

### Action at a Distance

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [event_messaging](25-Ontology.Schema#force-event-messaging)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[Controlled Side Effects](21-Ontology.Principles#arch-controlled-side-effects)

Violated by
Let one part of the system change behavior far away through globals, monkey patches, shared registries, [ambient context](21-Ontology.Principles#arch-ambient-context), or implicit event listeners.

Detected by
monkey_patch, global_registry_mutation, ambient_context_write, implicit_subscriber_side_effect

Measured by
none

Refactored by
explicit_dependency, localize_effect, trace_causation, restrict_global_mutation

Enforced by
none

Before

```typescript
globalThis.fooFlag = true;
function runFoo() {
  if (globalThis.fooFlag) go();
}
```

After

```typescript
function runFoo(options: { enabled: boolean }) {
  if (options.enabled) go();
}
```

### Ambient Context

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [state_transaction](25-Ontology.Schema#force-state-transaction)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[Dependency Injection](21-Ontology.Principles#arch-dependency-injection)

Violated by
Read user, tenant, locale, transaction, permissions, or request state from implicit global context instead of explicit parameters or scoped context objects.

Detected by
global_current_user, thread_local_business_data, implicit_tenant_lookup, hidden_transaction_context

Measured by
none

Refactored by
pass_context_explicitly, scope_context_object, inject_request_context, limit_ambient_use_to_infrastructure

Enforced by
none

Before

```typescript
function saveFoo(foo) {
  return CurrentTenant.get().db.save(foo);
}
```

After

```typescript
function saveFoo(foo: Foo, tenant: Tenant) {
  return tenant.db.save(foo);
}
```

### Inconsistent Error Model

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [model_governance](25-Ontology.Schema#force-model-governance)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[Semantic Consistency](21-Ontology.Principles#arch-semantic-consistency)

Violated by
Mix exceptions, nulls, booleans, strings, partial objects, console logging, and silent failure for the same error class.

Detected by
same_error_returns_null_or_throws, mixed_error_shapes, string_errors, partial_success_without_contract

Measured by
none

Refactored by
typed_result, standard_error_contract, [error_boundary](23-Ontology.Algorithms#algo-error-boundary), normalize_failure_modes

Enforced by
none

Before

```typescript
function a() {
  return null;
}
function b() {
  throw "bad";
}
function c() {
  return { error: true };
}
```

After

```typescript
function a(): Result<Foo, FooError> {}
function b(): Result<Bar, FooError> {}
function c(): Result<Baz, FooError> {}
```

### Exception Control Flow

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [correctness_verification](25-Ontology.Schema#force-correctness-verification)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[Error Handling](21-Ontology.Principles#arch-error-handling)

Violated by
Use exceptions for expected branching, normal absence, validation alternatives, or loop control.

Detected by
try_catch_for_lookup_absence, exceptions_in_hot_loop, catch_chooses_normal_path

Measured by
none

Refactored by
return_result_type, use_option_type, validate_before_call, branch_explicitly

Enforced by
none

Before

```typescript
try {
  return await fooStore.find(id);
} catch (notFound) {
  return fooStore.create(id);
}
```

After

```typescript
const foo = await fooStore.find(id);
return foo ?? fooStore.create(id);
```

### Null Semantics Drift

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [semantic_consistency](25-Ontology.Schema#force-semantic-consistency)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[Null Object Pattern](21-Ontology.Principles#arch-null-object-pattern)

Violated by
Use null, undefined, empty string, zero, false, missing field, and empty collection interchangeably.

Detected by
null_and_empty_string_same_field, optional_field_without_semantics, truthy_checks_for_domain_state

Measured by
none

Refactored by
define_absence_semantics, use_option_result, schema_nullability, normalize_input

Enforced by
none

Before

```typescript
const foo = find(id);
if (foo) use(foo);
```

After

```typescript
const foo = find(id) ?? Foo.none();
foo.use();
```

### Anemic Domain Model

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [modularity](25-Ontology.Schema#force-modularity), [contract_compatibility](25-Ontology.Schema#force-contract-compatibility), [semantic_consistency](25-Ontology.Schema#force-semantic-consistency), [model_governance](25-Ontology.Schema#force-model-governance), [domain_boundary](25-Ontology.Schema#force-domain-boundary)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[Aggregate](21-Ontology.Principles#arch-aggregate), [Entity](21-Ontology.Principles#arch-entity)

Violated by
Store domain data in passive objects while business rules live in services, controllers, handlers, or scripts.

Detected by
entities_with_getters_setters_only, services_contain_all_rules, validation_outside_aggregate

Measured by
none

Refactored by
move_behavior_to_domain, add_value_object, add_aggregate_invariant, encapsulate_state

Enforced by
none

Before

```typescript
class Foo {
  status: string;
}
function shipFoo(foo: Foo) {
  if (foo.status === "ready") foo.status = "shipped";
}
```

After

```typescript
class Foo {
  private status = FooStatus.Ready;
  ship() {
    if (this.status !== FooStatus.Ready) throw new NotReadyError();
    this.status = FooStatus.Shipped;
  }
}
```

### Transaction Script Sprawl

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [state_transaction](25-Ontology.Schema#force-state-transaction), [correctness_verification](25-Ontology.Schema#force-correctness-verification), [domain_boundary](25-Ontology.Schema#force-domain-boundary), [control_coordination](25-Ontology.Schema#force-control-coordination)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[Domain Service](21-Ontology.Principles#arch-domain-service)

Violated by
Encode business processes as procedural scripts that directly coordinate validation, persistence, external calls, and domain decisions.

Detected by
large_service_method, business_rules_in_controller, repeated_procedure_blocks

Measured by
none

Refactored by
extract_domain_model, extract_use_case, separate_ports, move_rules_to_domain

Enforced by
none

Before

```typescript
function createFooHandler(req) {
  validate(req);
  price(req);
  tax(req);
  persist(req);
  notify(req);
}
```

After

```typescript
class CreateFoo {
  constructor(private readonly foos: FooRepository) {}
  execute(input: CreateFooInput) {
    const foo = Foo.create(input);
    return this.foos.save(foo);
  }
}
```

### Fat Controller

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [correctness_verification](25-Ontology.Schema#force-correctness-verification), [security_governance](25-Ontology.Schema#force-security-governance), [control_coordination](25-Ontology.Schema#force-control-coordination)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[Domain Service](21-Ontology.Principles#arch-domain-service)

Violated by
Put validation, business rules, persistence orchestration, mapping, [authorization](21-Ontology.Principles#arch-authorization), and response formatting in the controller layer.

Detected by
controller_method_too_large, repository_calls_plus_business_rules, domain_logic_in_route_handler

Measured by
none

Refactored by
extract_use_case, move_domain_logic, add_request_mapper, add_application_service

Enforced by
none

Before

```typescript
class FooController {
  create(req) {
    const foo = { ...req.body };
    if (!foo.name) throw 0;
    db.insert(foo);
    email(foo);
  }
}
```

After

```typescript
class FooController {
  constructor(private readonly createFoo: CreateFoo) {}
  create(req: Request) {
    return this.createFoo.execute(req.body);
  }
}
```

### Repository Dump

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [correctness_verification](25-Ontology.Schema#force-correctness-verification), [domain_boundary](25-Ontology.Schema#force-domain-boundary), [control_coordination](25-Ontology.Schema#force-control-coordination)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[Interface Segregation Principle (ISP)](21-Ontology.Principles#arch-interface-segregation)

Violated by
Place business-specific querying, [orchestration](21-Ontology.Principles#arch-orchestration), mapping, [caching](21-Ontology.Principles#arch-caching), [validation](21-Ontology.Principles#arch-validation), and policy into a repository until it becomes a second service layer.

Detected by
repository_methods_encode_business_process, authorization_in_repository, repository_calls_external_services

Measured by
none

Refactored by
extract_query_service, move_policy_to_domain_or_use_case, split_repository, define_persistence_contract

Enforced by
none

Before

```typescript
class FooRepository {
  findActiveFoosForBarInRegionSortedByBaz() {}
}
```

After

```typescript
class FooRepository {
  find(spec: FooSpecification): Foo[] {
    return this.query(spec.toQuery());
  }
}
```

### Utility Dump

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [modularity](25-Ontology.Schema#force-modularity), [domain_boundary](25-Ontology.Schema#force-domain-boundary)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[High Cohesion](21-Ontology.Principles#arch-high-cohesion)

Violated by
Accumulate unrelated helper functions in generic utility modules without ownership, cohesion, or domain language.

Detected by
utils_file_growth, unrelated_helpers, many_modules_import_same_dump, generic_names

Measured by
none

Refactored by
move_helper_to_owner, split_by_domain, extract_value_object, name_concept

Enforced by
none

Before

```typescript
export function formatFoo() {}
export function parseBar() {}
export function hashBaz() {}
```

After

```typescript
export const fooFormatter = { format(foo: Foo): string {} };
export const barParser = { parse(raw: string): Bar {} };
```

### Framework Leakage

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [domain_boundary](25-Ontology.Schema#force-domain-boundary)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[Ports and Adapters Architecture](21-Ontology.Principles#arch-ports-and-adapters-architecture)

Violated by
Let framework classes, decorators, lifecycle assumptions, request objects, ORM entities, or infrastructure annotations enter core domain logic.

Detected by
request_object_in_domain, ORM_entity_as_domain, framework_annotation_in_core, container_lookup_in_business_logic

Measured by
none

Refactored by
add_adapter, map_to_domain_model, introduce_port, move_framework_outward

Enforced by
none

Before

```typescript
class Foo {
  @Column() name: string;
  @OneToMany() bars: Bar[];
}
```

After

```typescript
class Foo {
  constructor(
    readonly name: string,
    readonly bars: readonly Bar[],
  ) {}
}
class FooEntity {
  @Column() name: string;
}
```

### Vendor Lock-In Leakage

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [modularity](25-Ontology.Schema#force-modularity), [model_governance](25-Ontology.Schema#force-model-governance), [domain_boundary](25-Ontology.Schema#force-domain-boundary)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[Anti-Corruption Layer](21-Ontology.Principles#arch-anti-corruption-layer)

Violated by
Spread vendor-specific APIs, models, exceptions, identifiers, or configuration throughout application and domain code.

Detected by
vendor_imports_outside_adapter, vendor_error_types_in_domain, vendor_schema_as_canonical_model

Measured by
none

Refactored by
extract_vendor_adapter, define_port, translate_errors, own_canonical_model

Enforced by
none

Before

```typescript
import { BlobStore } from "acme-blob-sdk";
function saveFoo(foo) {
  return new BlobStore().putObject(foo);
}
```

After

```typescript
interface FooBlobStore {
  put(foo: Foo): Promise<void>;
}
function saveFoo(foo: Foo, store: FooBlobStore) {
  return store.put(foo);
}
```

### Circular Dependency

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [modularity](25-Ontology.Schema#force-modularity)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[Directed Acyclic Graph (DAG)](21-Ontology.Principles#arch-directed-acyclic-graph)

Violated by
Allow modules to depend on each other directly or indirectly until no module can change, test, deploy, or initialize independently.

Detected by
dependency_cycle, mutual_imports, bootstrap_order_hacks, bidirectional_service_calls

Measured by
none

Refactored by
invert_dependency, extract_interface, split_shared_contract, introduce_event_or_mediator

Enforced by
none

Before

```typescript
import { bar } from "./bar";
export const foo = () => bar();
import { foo } from "./foo";
export const bar = () => foo();
```

After

```typescript
export const foo = (run: () => void) => run();
export const bar = () => {};
foo(bar);
```

### Cyclic Deployment Dependency

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [architecture_evolution](25-Ontology.Schema#force-architecture-evolution)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[Service Autonomy](21-Ontology.Principles#arch-service-autonomy)

Violated by
Require two or more services or packages to deploy in lockstep because each depends on the other’s current behavior.

Detected by
coordinated_release_required, consumer_breaks_without_provider_release, mutual_contract_change

Measured by
none

Refactored by
version_contract, backward_compatible_change, consumer_driven_contract_tests, adapter_phase_migration

Enforced by
none

Before

```typescript
fooService.callsAtStartup(barService);
barService.callsAtStartup(fooService);
```

After

```typescript
fooService.publishes(fooReady);
barService.subscribes(fooReady);
```

### Synchronous Chain Trap

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [modularity](25-Ontology.Schema#force-modularity)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[Asynchronous Communication](21-Ontology.Principles#arch-asynchronous-communication)

Violated by
Build deep request-time chains across services or modules, making latency, [availability](22-Ontology.Lexicon#lex-availability), and failure behavior multiplicative.

Detected by
sync_depth_above_threshold, request_path_many_remote_calls, cascading_timeout

Measured by
none

Refactored by
collapse_reads, introduce_async_event, cache_read_model, apply_timeout_bulkhead

Enforced by
none

Before

```typescript
const foo = await a();
const bar = await b(foo);
const baz = await c(bar);
return slowSyncCall(a, b, c);
```

After

```typescript
const [foo, bar, baz] = await Promise.all([a(), b(), c()]);
```

### Chatty Interface

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [modularity](25-Ontology.Schema#force-modularity), [contract_compatibility](25-Ontology.Schema#force-contract-compatibility)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[Uniform Interface](21-Ontology.Principles#arch-uniform-interface)

Violated by
Require many small remote calls to complete one user or business operation.

Detected by
N_plus_1_API_calls, many_calls_per_screen, loop_contains_remote_call

Measured by
none

Refactored by
coarse_grained_endpoint, batch_api, query_projection, data_loader

Enforced by
none

Before

```typescript
const results = [];
for (const id of fooIds) results.push(await fooApi.get(id));
```

After

```typescript
const results = await fooApi.getMany(fooIds);
```

### N Plus One Query

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [architecture_evolution](25-Ontology.Schema#force-architecture-evolution)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[Algorithmic Efficiency](21-Ontology.Principles#arch-algorithmic-efficiency)

Violated by
Fetch a collection, then issue one query or remote call per item rather than fetching required related data intentionally.

Detected by
query_inside_loop, remote_call_inside_loop, query_count_scales_with_rows

Measured by
none

Refactored by
batch_fetch, join_or_include, preload, cache_projection

Enforced by
none

Before

```typescript
const foos = await fooStore.all();
for (const foo of foos) foo.bar = await barStore.find(foo.barId);
```

After

```typescript
const foos = await fooStore.all();
const bars = await barStore.findMany(foos.map((f) => f.barId));
```

### Cache Poisoning by Design

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [correctness_verification](25-Ontology.Schema#force-correctness-verification), [security_governance](25-Ontology.Schema#force-security-governance)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[Caching](21-Ontology.Principles#arch-caching)

Violated by
Cache data without key correctness, tenant isolation, authorization context, freshness, invalidation, or schema version.

Detected by
cache_key_missing_user_or_tenant, cache_without_version, no_invalidation, authorization_not_in_cache_key

Measured by
none

Refactored by
define_cache_contract, include_context_in_key, add_invalidation, add_ttl_and_version

Enforced by
none

Before

```typescript
fooCache.set(request.path, response);
```

After

```typescript
if (response.ok && response.cacheable) {
  fooCache.set(cacheKey(request.identity, request.path), response, {
    ttlMs: 60_000,
  });
}
```

### Retry Storm

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [resilience_recovery](25-Ontology.Schema#force-resilience-recovery)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[Circuit Breaker Pattern](21-Ontology.Principles#arch-circuit-breaker-pattern)

Violated by
Allow many clients or workers to retry failed dependencies aggressively and synchronously, increasing pressure on the failing system.

Detected by
no_backoff, no_jitter, unbounded_retries, retry_on_non_idempotent_operation

Measured by
none

Refactored by
bounded_retry, exponential_backoff, jitter, circuit_breaker, idempotency_key

Enforced by
none

Before

```typescript
while (true) {
  try {
    return await call();
  } catch {}
}
```

After

```typescript
return retry(call, { attempts: 5, backoff: exponentialJitter(), giveUp: dlq });
```

### Timeout Omission

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [resilience_recovery](25-Ontology.Schema#force-resilience-recovery)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[Timeout Pattern](21-Ontology.Principles#arch-timeout-pattern)

Violated by
Call external systems without explicit timeouts, cancellation, or deadline propagation.

Detected by
HTTP_call_without_timeout, DB_query_without_timeout, missing_cancellation_token, no_deadline_propagation

Measured by
none

Refactored by
add_timeout, propagate_deadline, add_cancellation, fallback_or_failfast

Enforced by
none

Before

```typescript
const foo = await fetch(fooUrl);
```

After

```typescript
const foo = await fetch(fooUrl, { signal: AbortSignal.timeout(5000) });
```

### Missing Backpressure

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [resilience_recovery](25-Ontology.Schema#force-resilience-recovery)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[Backpressure](21-Ontology.Principles#arch-backpressure)

Violated by
Accept work faster than the system can process it without queue limits, admission control, rate limits, or shedding.

Detected by
unbounded_queue, no_rate_limit, no_admission_control, memory_grows_with_load

Measured by
none

Refactored by
bounded_queue, rate_limit, load_shed, apply_backpressure_signal

Enforced by
none

Before

```typescript
stream.on("data", (d) => queue.push(process(d)));
```

After

```typescript
stream.pipe(new BoundedFooProcessor({ highWaterMark: 100 }));
```

### Silent Data Corruption

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [contract_compatibility](25-Ontology.Schema#force-contract-compatibility), [correctness_verification](25-Ontology.Schema#force-correctness-verification)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[Fail Fast](21-Ontology.Principles#arch-fail-fast)

Violated by
Accept, transform, or persist invalid data without validation, checksums, [invariants](21-Ontology.Principles#arch-invariants), [reconciliation](22-Ontology.Lexicon#lex-reconciliation), or audit.

Detected by
missing_boundary_validation, no_invariant_check, impossible_state_in_database, reconciliation_failures

Measured by
none

Refactored by
validate_at_boundary, add_invariants, add_reconciliation, audit_data_changes

Enforced by
none

Before

```typescript
const total = Number(a) + Number(b);
save(total);
```

After

```typescript
const total = Money.add(Money.parse(a), Money.parse(b));
save(total);
```

### Lost Update

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [state_transaction](25-Ontology.Schema#force-state-transaction)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[Concurrency Control](21-Ontology.Principles#arch-concurrency-control)

Violated by
Allow concurrent writers to overwrite each other without version checks, locks, compare-and-swap, or transaction isolation.

Detected by
last_write_wins_without_version, no_optimistic_lock, concurrent_update_defects

Measured by
none

Refactored by
[optimistic_locking](21-Ontology.Principles#arch-optimistic-locking), [pessimistic_locking](21-Ontology.Principles#arch-pessimistic-locking), merge_policy, transaction_isolation

Enforced by
none

Before

```typescript
const foo = await load(id);
foo.count += 1;
await save(foo);
```

After

```typescript
await fooStore.update(
  id,
  { count: increment(1) },
  { expectedVersion: foo.version },
);
```

### Dual Write

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [event_messaging](25-Ontology.Schema#force-event-messaging)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[Outbox Pattern](21-Ontology.Principles#arch-outbox-pattern)

Violated by
Write related state to two systems without atomicity, outbox, [saga](22-Ontology.Lexicon#lex-saga), [reconciliation](22-Ontology.Lexicon#lex-reconciliation), or compensation.

Detected by
database_write_then_message_publish, two_databases_updated_without_transaction_or_outbox, manual_repair_needed

Measured by
none

Refactored by
transactional_outbox, [saga](22-Ontology.Lexicon#lex-saga), [idempotent_consumer](21-Ontology.Principles#arch-idempotent-consumer), reconciliation_job

Enforced by
none

Before

```typescript
await db.save(foo);
await searchIndex.add(foo);
```

After

```typescript
await db.save(foo);
await outbox.append(fooCreatedEvent(foo));
```

### Read-Your-Writes Violation

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [contract_compatibility](25-Ontology.Schema#force-contract-compatibility)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[Causal Consistency](21-Ontology.Principles#arch-causal-consistency)

Violated by
Let users or processes perform a write and then read from a stale replica, cache, projection, or eventually consistent view without explicit consistency contract.

Detected by
write_then_stale_read_defect, cache_not_invalidated_after_write, replica_read_after_write

Measured by
none

Refactored by
read_from_primary_after_write, invalidate_cache, show_pending_state, define_consistency_contract

Enforced by
none

Before

```typescript
await primaryDb.write(foo);
const view = await replicaDb.read(foo.id);
```

After

```typescript
await primaryDb.write(foo);
const view = await readAfterWrite(foo.id, { consistency: "read-your-writes" });
```

### Security Theater

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [security_governance](25-Ontology.Schema#force-security-governance), [model_governance](25-Ontology.Schema#force-model-governance)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[Threat Modeling](21-Ontology.Principles#arch-threat-modeling)

Violated by
Add visible security controls that do not reduce the actual threat model or can be bypassed by alternate paths.

Detected by
control_not_linked_to_threat, bypass_endpoint, client_only_security, audit_passes_but_attack_succeeds

Measured by
none

Refactored by
threat_model, server_side_enforcement, penetration_test, [policy_as_code](21-Ontology.Principles#arch-policy-as-code)

Enforced by
none

Before

```typescript
if (password.length > 0) grantFooAccess(user);
```

After

```typescript
const verified = await verifyPassword(password, user.passwordHash);
if (!verified) throw new UnauthorizedError();
grantFooAccess(user);
```

### Authorization Scattering

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [security_governance](25-Ontology.Schema#force-security-governance), [model_governance](25-Ontology.Schema#force-model-governance)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[Authorization](21-Ontology.Principles#arch-authorization)

Violated by
Spread authorization checks across controllers, services, repositories, UI, and ad hoc conditionals without a central policy model.

Detected by
repeated_role_checks, missing_policy_engine, endpoint_without_authz, inconsistent_resource_access

Measured by
none

Refactored by
centralize_policy, [policy_as_code](21-Ontology.Principles#arch-policy-as-code), ABAC_or_RBAC_model, authorization_tests

Enforced by
none

Before

```typescript
if (user.role === "admin") deleteFoo();
if (user.role === "admin" || user.id === foo.owner) editFoo();
```

After

```typescript
if (policy.can(user, "delete", foo)) deleteFoo();
if (policy.can(user, "edit", foo)) editFoo();
```

### Secret Sprawl

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [modularity](25-Ontology.Schema#force-modularity), [security_governance](25-Ontology.Schema#force-security-governance)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[Secrets Management](21-Ontology.Principles#arch-secrets-management)

Violated by
Store credentials, tokens, keys, certificates, or sensitive configuration across code, config files, [logs](22-Ontology.Lexicon#lex-logs), tickets, and local environments.

Detected by
secret_in_repo, secret_in_log, shared_static_token, manual_secret_distribution

Measured by
none

Refactored by
secret_manager, rotate_secret, scan_repository, least_privilege_credential

Enforced by
none

Before

```typescript
const key = "sk_live_abc123";
const dbPass = "hunter2";
```

After

```typescript
const key = await secrets.get("foo.api.key");
const dbPass = await secrets.get("foo.db.password");
```

### Personal Data Oversharing

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [architecture_evolution](25-Ontology.Schema#force-architecture-evolution)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[Privacy by Design](21-Ontology.Principles#arch-privacy-by-design)

Violated by
Collect, store, log, transmit, or expose more personal data than needed for the declared purpose.

Detected by
personal_data_in_logs, unused_sensitive_fields, broad_export, missing_data_minimization

Measured by
none

Refactored by
[data_minimization](22-Ontology.Lexicon#lex-data-minimization), field_redaction, purpose_binding, retention_policy

Enforced by
none

Before

```typescript
logger.info("created foo", { email: user.email, ssn: user.ssn });
```

After

```typescript
logger.info("created foo", { userId: user.id });
```

### Observability Noise

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [observability_traceability](25-Ontology.Schema#force-observability-traceability)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[Alerting](21-Ontology.Principles#arch-alerting)

Violated by
Emit excessive, low-signal logs, [metrics](22-Ontology.Lexicon#lex-metrics), [traces](22-Ontology.Lexicon#lex-traces), or alerts without severity, [ownership](22-Ontology.Lexicon#lex-ownership), cardinality control, or actionability.

Detected by
high_alert_ack_without_action, high_cardinality_metrics, logs_without_context, duplicate_alerts

Measured by
none

Refactored by
define_signal_quality, reduce_cardinality, add_runbook_owner, sample_or_aggregate

Enforced by
none

Before

```typescript
logger.info("entering loop");
for (const f of foos) logger.info("iter", f);
```

After

```typescript
logger.info("foo.batch.processed", { count: foos.length, durationMs });
```

### Log-as-Control-Flow

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [correctness_verification](25-Ontology.Schema#force-correctness-verification), [resilience_recovery](25-Ontology.Schema#force-resilience-recovery)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[Logging](21-Ontology.Principles#arch-logging)

Violated by
Log errors or warnings as if logging itself handles the failure, while the system continues without recovery, propagation, or safe fallback.

Detected by
catch_log_continue, logged_error_without_return_or_throw, critical_log_no_alert

Measured by
none

Refactored by
return_typed_error, fail_fast_or_fallback, add_recovery_policy, alert_critical_failure

Enforced by
none

Before

```typescript
if (lastFooLogLine.includes("FooReady")) startBarProcessor();
```

After

```typescript
fooEvents.on("FooReady", startBarProcessor);
```

### Manual Runbook Dependency

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [resilience_recovery](25-Ontology.Schema#force-resilience-recovery)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[Auto-Remediation](21-Ontology.Principles#arch-auto-remediation)

Violated by
Perform by hand the repeatable operational actions during incidents, deploys, migrations, or recovery.

Detected by
same_manual_incident_steps, manual_migration_sequence, operator_specific_knowledge

Measured by
none

Refactored by
automate_runbook, add_guardrails, validate_preconditions, record_execution_log

Enforced by
none

Before

```typescript
const RUNBOOK = "on failure, ssh in and run restart-foo.sh";
```

After

```typescript
health.onUnhealthy(() => orchestrator.restart("foo"));
```

### Big-Bang Release

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [state_transaction](25-Ontology.Schema#force-state-transaction)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[Canary Deployment](21-Ontology.Principles#arch-canary-deployment)

Violated by
Ship a large, irreversible, all-user change without staged rollout, feature flags, canary, [rollback](21-Ontology.Principles#arch-rollback), or blast-radius control.

Detected by
no_canary, no_feature_flag, no_rollback_plan, large_release_batch

Measured by
none

Refactored by
feature_flag, canary_deploy, blue_green, rollback_plan, small_batch_release

Enforced by
none

Before

```typescript
deployEverything("foo", "bar", "baz");
```

After

```typescript
release("foo", { strategy: canary(0.1) });
```

### Irreversible Migration

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [contract_compatibility](25-Ontology.Schema#force-contract-compatibility), [architecture_evolution](25-Ontology.Schema#force-architecture-evolution)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[Rollback](21-Ontology.Principles#arch-rollback)

Violated by
Apply schema, data, or infrastructure changes that cannot safely run alongside old versions or be rolled back.

Detected by
drop_column_before_consumers_removed, destructive_data_transform_no_backup, no_backward_compatible_phase

Measured by
none

Refactored by
expand_contract_migration, backup, dual_read_write_temporarily, rollback_test

Enforced by
none

Before

```typescript
await db.exec("ALTER TABLE foo DROP COLUMN legacy_name");
```

After

```typescript
await migrate({ up: addFooName, down: restoreFooName });
```

### Big-Upfront Frozen Architecture

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [domain_boundary](25-Ontology.Schema#force-domain-boundary)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[Evolutionary Architecture](21-Ontology.Principles#arch-evolutionary-architecture)

Violated by
Lock in major architectural decisions before validating domain forces, [quality attributes](21-Ontology.Principles#arch-quality-attributes), operational realities, and change vectors.

Detected by
heavy_architecture_before_usage, ADR_without_evidence, future-proofing_without_feedback

Measured by
none

Refactored by
[minimum_viable_architecture](21-Ontology.Principles#arch-minimum-viable-architecture), [evolutionary_architecture](21-Ontology.Principles#arch-evolutionary-architecture), [fitness_functions](21-Ontology.Principles#arch-fitness-functions), decision_review

Enforced by
none

Before

```typescript
const ARCHITECTURE = designAllModulesForNextFiveYears();
```

After

```typescript
const foo = defineModule("foo", { exports: { createFoo } });
registry.add(foo);
```

### Architecture Astronaut

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [model_governance](25-Ontology.Schema#force-model-governance), [domain_boundary](25-Ontology.Schema#force-domain-boundary)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[Minimum Viable Architecture](21-Ontology.Principles#arch-minimum-viable-architecture)

Violated by
Prefer abstract frameworks, taxonomies, meta-models, and generic engines over concrete user, domain, and operational needs.

Detected by
generic_platform_before_product_need, few_real_consumers, high_framework_workaround_count

Measured by
none

Refactored by
anchor_to_use_cases, prove_with_vertical_slice, delete_unused_generality, measure_delivery_cost

Enforced by
none

Before

```typescript
class AbstractFooMetaStrategyOrchestrationEngineFactory {}
```

After

```typescript
class CreateFoo {
  execute(input: CreateFooInput): Foo {}
}
```

### Feature-Only Design

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [security_governance](25-Ontology.Schema#force-security-governance), [performance_scaling](25-Ontology.Schema#force-performance-scaling)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[Quality Attributes](21-Ontology.Principles#arch-quality-attributes)

Violated by
Optimize architecture for immediate feature delivery while ignoring quality attributes such as security, [operability](22-Ontology.Lexicon#lex-operability), [scalability](21-Ontology.Principles#arch-scalability), [maintainability](22-Ontology.Lexicon#lex-maintainability), and evolvability.

Detected by
no_SLOs, no_security_review, no_operability_requirements, quality_attribute_absent_from_ADR

Measured by
none

Refactored by
define_quality_scenarios, add_fitness_functions, [architecture_review](21-Ontology.Principles#arch-architecture-review), risk_register

Enforced by
none

Before

```typescript
function addFooFeature() {
  hack();
  patch();
  bypassLint();
}
```

After

```typescript
function addFooFeature(input: CreateFooInput) {
  return createFoo.execute(input);
}
```

### Test Pyramid Inversion

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [contract_compatibility](25-Ontology.Schema#force-contract-compatibility)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[Testability](21-Ontology.Principles#arch-testability)

Violated by
Rely mainly on slow, brittle end-to-end tests while unit, [contract](22-Ontology.Lexicon#lex-contracts), component, and property tests are sparse.

Detected by
high_E2E_ratio, slow_CI, flaky_integration_tests, low_unit_contract_coverage

Measured by
none

Refactored by
add_unit_tests, contract_tests, component_tests, property_tests, reduce_E2E_scope

Enforced by
none

Before

```typescript
test.e2e("create foo", fullBrowserFlow);
test.e2e("rename foo", fullBrowserFlow);
test.e2e("delete foo", fullBrowserFlow);
```

After

```typescript
test.unit("FooValidator rejects an empty name", () =>
  expect(() => validateFoo({ name: "" })).toThrow(),
);
test.integration("FooRepository persists a Foo", async () => {
  await fooRepository.save(foo);
  expect(await fooRepository.find(foo.id)).toEqual(foo);
});
test.e2e("the critical signup path", criticalPathOnly);
```

### Mock Mirage

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [contract_compatibility](25-Ontology.Schema#force-contract-compatibility), [correctness_verification](25-Ontology.Schema#force-correctness-verification), [observability_traceability](25-Ontology.Schema#force-observability-traceability)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[Specification-Based Testing](21-Ontology.Principles#arch-specification-based-testing)

Violated by
Overuse mocks so tests verify internal calls rather than observable behavior or contracts.

Detected by
tests_fail_on_refactor_without_behavior_change, assert_called_everywhere, no_contract_tests

Measured by
none

Refactored by
test_observable_behavior, contract_test, use_fake_at_boundary, reduce_internal_mocks

Enforced by
none

Before

```typescript
const store = { save: fn(), find: fn().returns(foo) };
```

After

```typescript
const store = new InMemoryFooStore();
runFooStoreContract(store);
```

### Flaky Test Normalization

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [semantic_consistency](25-Ontology.Schema#force-semantic-consistency), [correctness_verification](25-Ontology.Schema#force-correctness-verification)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[Reproducibility](21-Ontology.Principles#arch-reproducibility)

Violated by
Accept intermittent test failures as normal and rerun until green instead of fixing nondeterminism or isolation defects.

Detected by
rerun_to_pass, quarantined_tests_never_fixed, time_order_random_test_failures

Measured by
none

Refactored by
isolate_state, control_time_randomness, fix_race, remove_external_dependency

Enforced by
none

Before

```typescript
test.retry(5)("foo works sometimes", async () => {
  await sleep(random());
  expect(await getFoo()).toBeTruthy();
});
```

After

```typescript
test("foo is created deterministically", async () => {
  const foo = await createFoo.execute(input);
  expect(foo.id).toBe(expectedId);
});
```

### Prompt Sprawl

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [contract_compatibility](25-Ontology.Schema#force-contract-compatibility), [model_governance](25-Ontology.Schema#force-model-governance)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[Prompt Engineering](21-Ontology.Principles#arch-prompt-engineering)

Violated by
Scatter prompts, retrieval rules, model parameters, safety instructions, and output schemas across code without versioning, [evaluation](22-Ontology.Lexicon#lex-evaluation), or ownership.

Detected by
prompt_literals_in_many_files, no_prompt_registry, no_eval_for_prompt_change, model_params_scattered

Measured by
none

Refactored by
prompt_registry, version_prompt, add_eval_suite, centralize_model_config

Enforced by
none

Before

```typescript
const a = model.run("summarize this foo: " + foo);
const b = model.run("pls summarize foo " + foo);
```

After

```typescript
const summary = model.run(FOO_PROMPTS.summarize({ foo }));
```

### Ungrounded Content

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [model_governance](25-Ontology.Schema#force-model-governance)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[Agentic Architecture](21-Ontology.Principles#arch-agentic-architecture)

Violated by
Generate answers, classifications, plans, or decisions without evidence retrieval, source references, confidence limits, or unsupported-claim handling.

Detected by
answer_without_sources_when_sources_required, no_retrieval_trace, unsupported_claims, confidence_not_disclosed

Measured by
none

Refactored by
RAG_boundary, evidence_citation, claim_validation, abstain_or_disclose_uncertainty

Enforced by
none

Before

```typescript
const answer = await model.run(question);
return answer;
```

After

```typescript
const context = await retrieve(question);
const answer = await model.run(FOO_PROMPTS.answer({ question, context }));
return withCitations(answer, context);
```

### Model Version Ambiguity

- Kind: [anti-pattern](25-Ontology.Schema#kind-anti-pattern)
- Severity: discouraged
- Scope: [model_governance](25-Ontology.Schema#force-model-governance)
- Layer: [Enforcement Core](25-Ontology.Schema#layer-enforcement-core)

Details

Requires
none

Reinforces
none

Enables
none

In tension with
none

Conflicts with
none

Referenced by
[Model Governance](21-Ontology.Principles#arch-model-governance)

Violated by
Use models, [embeddings](22-Ontology.Lexicon#lex-embeddings), prompts, or evaluation artifacts without recording version, configuration, [dataset](22-Ontology.Lexicon#lex-dataset), or inference context.

Detected by
model_name_missing_version, embedding_index_unversioned, eval_results_without_config, prompt_not_versioned

Measured by
none

Refactored by
[model_registry](22-Ontology.Lexicon#lex-model-registry), version_prompt_dataset_index, record_inference_context, governance_log

Enforced by
none

Before

```typescript
const result = await model.run(prompt);
```

After

```typescript
const result = await model.run(prompt, {
  model: "foo-llm-2024-06",
  temperature: 0,
});
logger.info("foo.inference", { model: result.model });
```

## Architecture Review / Evolution / Governance Artifacts

Every principle in this category is listed as a record. Each record carries its kind, its severity, the scopes it applies at and the layer it lives in, then the edge relations that join it to other records, the records that point back at it, the contracts that answer to it and the tensions it takes part in. The descriptors say how it is violated, detected, measured, repaired and enforced. Where the record carries one, an exemplar shows the shape before and after the principle is applied.

Relations diagram

The relations inside this category.

```mermaid
flowchart LR
n_assessment["Assessment"]
n_architecture_review["Architecture Review"]
n_design_review["Design Review"]
n_code_review["Code Review"]
n_impact_analysis["Impact Analysis"]
n_gap_analysis["Gap Analysis"]
n_fitness_functions["Fitness Functions"]
n_quality_attributes["Quality Attributes"]
n_architecture_decision_records["Architecture Decision Records (ADR)"]
n_evolutionary_architecture["Evolutionary Architecture"]
n_minimum_viable_architecture["Minimum Viable Architecture"]
n_greenfield_development["Greenfield Development"]
n_first_principles_design["First-Principles Design"]
n_reference_architecture["Reference Architecture"]
n_pattern_consistency["Pattern Consistency"]
n_architectural_consistency["Architectural Consistency"]
n_standardization["Standardization"]
n_assessment --> n_quality_attributes
n_architecture_review --> n_architecture_decision_records
n_architecture_review --> n_architectural_consistency
n_fitness_functions --> n_evolutionary_architecture
n_quality_attributes --> n_architecture_review
n_evolutionary_architecture --> n_fitness_functions
n_greenfield_development --> n_first_principles_design
n_reference_architecture --> n_standardization
n_architectural_consistency --> n_pattern_consistency
```

### Assessment

- Kind: [activity](25-Ontology.Schema#kind-activity)
- Severity: recommended
- Scope: codebase, architecture, risk
- Layer: [Evolution Principles](25-Ontology.Schema#layer-evolution-principles)

Details

Requires
[Criteria](22-Ontology.Lexicon#lex-criteria), [Evidence](22-Ontology.Lexicon#lex-evidence)

Reinforces
[Governance](21-Ontology.Principles#arch-governance), [Quality Attributes](21-Ontology.Principles#arch-quality-attributes)

Enables
[Prioritized Refactoring](22-Ontology.Lexicon#lex-prioritized-refactoring)

In tension with
[Time Cost](22-Ontology.Lexicon#lex-time-cost)

Conflicts with
[Assumption-Based Judgment](22-Ontology.Lexicon#lex-assumption-based-judgment)

Tensions
[Assessment Time Cost](25-Ontology.Schema#tension-assessment-time-cost)

Violated by
decisions without assessment criteria

Detected by
missing evaluation artifacts

Measured by
assessment coverage

Refactored by
Add Assessment Checklist/Report

Enforced by
review process

Before

```typescript
approveFooArchitecture();
```

After

```typescript
const assessment = assess(fooArchitecture, {
  dimensions: ["modularity", "reliability", "security", "operability"],
  evidence: collectArchitectureEvidence(fooSystem),
});
requirePassingAssessment(assessment);
```

### Architecture Review

- Kind: [activity](25-Ontology.Schema#kind-activity)
- Severity: recommended
- Scope: system, component, design change
- Layer: [Evolution Principles](25-Ontology.Schema#layer-evolution-principles)

Details

Requires
[Architecture Criteria](22-Ontology.Lexicon#lex-architecture-criteria), [Architecture Decision Records (ADR)](21-Ontology.Principles#arch-architecture-decision-records)

Reinforces
[Architectural Consistency](21-Ontology.Principles#arch-architectural-consistency)

Enables
[Risk Detection](22-Ontology.Lexicon#lex-risk-detection)

In tension with
[Delivery Speed](22-Ontology.Lexicon#lex-delivery-speed)

Conflicts with
[Unreviewed Structural Change](22-Ontology.Lexicon#lex-unreviewed-structural-change)

Referenced by
[Quality Attributes](21-Ontology.Principles#arch-quality-attributes)

Tensions
[Architecture Review Delivery Speed](25-Ontology.Schema#tension-architecture-review-delivery-speed)

Violated by
major architecture change without review

Detected by
unapproved dependency/style changes

Measured by
review coverage

Refactored by
Add Review, Resolve Findings

Enforced by
pull request gates

Before

```typescript
mergeFooDesign();
```

After

```typescript
const review = architectureReview({
  context: fooContext,
  decisions: fooDecisions,
  risks: fooRisks,
  qualityAttributes: fooQualityAttributes,
});
review.requireApproval(["architecture-owner", "security-owner"]);
```

### Design Review

- Kind: [activity](25-Ontology.Schema#kind-activity)
- Severity: recommended
- Scope: component, module, feature
- Layer: [Evolution Principles](25-Ontology.Schema#layer-evolution-principles)

Details

Requires
[Design Criteria](22-Ontology.Lexicon#lex-design-criteria)

Reinforces
[Correctness](21-Ontology.Principles#arch-correctness), [Maintainability](22-Ontology.Lexicon#lex-maintainability)

Enables
[Early Defect Prevention](22-Ontology.Lexicon#lex-early-defect-prevention)

In tension with
[Iteration Speed](22-Ontology.Lexicon#lex-iteration-speed)

Conflicts with
[Ad-Hoc Design](22-Ontology.Lexicon#lex-ad-hoc-design)

Tensions
[Design Review Iteration Speed](25-Ontology.Schema#tension-design-review-iteration-speed)

Violated by
complex feature without design check

Detected by
missing design record

Measured by
design review finding rate

Refactored by
Revise Design, Add Boundary/Contract

Enforced by
review checklist

Before

```typescript
implementFooDesign(fooDesign);
```

After

```typescript
const review = designReview(fooDesign, {
  contracts: validateContracts,
  failureModes: analyzeFailureModes,
  testability: assessTestability,
});
if (!review.approved) throw new Error("design rejected");
```

### Code Review

- Kind: [activity](25-Ontology.Schema#kind-activity)
- Severity: mandatory
- Scope: code change
- Layer: [Evolution Principles](25-Ontology.Schema#layer-evolution-principles)

Details

Requires
[Review Standards](22-Ontology.Lexicon#lex-review-standards)

Reinforces
[Quality](22-Ontology.Lexicon#lex-quality), [Security](22-Ontology.Lexicon#lex-security), [Consistency](21-Ontology.Principles#arch-consistency)

Enables
[Defect Detection](22-Ontology.Lexicon#lex-defect-detection)

In tension with
[Throughput](21-Ontology.Principles#arch-throughput)

Conflicts with
[Direct-to-main Unreviewed Change](22-Ontology.Lexicon#lex-direct-to-main-unreviewed-change)

Tensions
[Code Review Throughput](25-Ontology.Schema#tension-code-review-throughput)

Violated by
unreviewed production code changes

Detected by
missing approval/review

Measured by
review coverage, defect escape rate

Refactored by
Apply Review Feedback

Enforced by
branch protection

Before

```typescript
git.merge(fooChange);
```

After

```typescript
const review = codeReview(fooChange);
review.require({
  approvals: 2,
  passingChecks: ["tests", "types", "security", "architecture"],
});
git.merge(review.approvedCommit);
```

### Impact Analysis

- Kind: [activity](25-Ontology.Schema#kind-activity)
- Severity: recommended
- Scope: change, dependency graph, API
- Layer: [Evolution Principles](25-Ontology.Schema#layer-evolution-principles)

Details

Requires
[Dependency Graph](21-Ontology.Principles#arch-dependency-graph), [Contracts](22-Ontology.Lexicon#lex-contracts)

Reinforces
[Change Safety](22-Ontology.Lexicon#lex-change-safety)

Enables
[Regression Scope Selection](22-Ontology.Lexicon#lex-regression-scope-selection)

In tension with
[Analysis Overhead](22-Ontology.Lexicon#lex-analysis-overhead)

Conflicts with
[Blind Change](22-Ontology.Lexicon#lex-blind-change)

Referenced by
[Causal Dependency](21-Ontology.Principles#arch-causal-dependency), [Dependency Graph](21-Ontology.Principles#arch-dependency-graph)

Tensions
[Impact Analysis Analysis Overhead](25-Ontology.Schema#tension-analysis-overhead-impact-analysis)

Violated by
breaking dependent behavior without awareness

Detected by
change touching dependencies without impact note

Measured by
affected component count

Refactored by
Add Dependency Map, Add Regression Tests

Enforced by
PR template, dependency tooling

Before

```typescript
renameFooField("name", "label");
```

After

```typescript
const impact = dependencyGraph.impactOf({
  contract: "FooV1.name",
  change: "rename-to-label",
});
for (const consumer of impact.consumers) requireMigration(consumer);
renameFooField("name", "label");
```

### Gap Analysis

- Kind: [activity](25-Ontology.Schema#kind-activity)
- Severity: contextual
- Scope: compliance, architecture, capability
- Layer: [Evolution Principles](25-Ontology.Schema#layer-evolution-principles)

Details

Requires
[Target State](22-Ontology.Lexicon#lex-target-state), [Current State](22-Ontology.Lexicon#lex-current-state)

Reinforces
[Governance](21-Ontology.Principles#arch-governance)

Enables
[Remediation Planning](22-Ontology.Lexicon#lex-remediation-planning)

In tension with
[Time Cost](22-Ontology.Lexicon#lex-time-cost)

Conflicts with
[Undefined Target](22-Ontology.Lexicon#lex-undefined-target)

Tensions
[Gap Analysis Time Cost](25-Ontology.Schema#tension-gap-analysis-time-cost)

Violated by
missing comparison against required controls/principles

Detected by
unknown compliance/architecture status

Measured by
gap count/severity

Refactored by
Add Remediation Plan

Enforced by
governance process

Before

```typescript
declareFooSystemReady();
```

After

```typescript
const target = fooTargetArchitecture();
const current = inspectFooArchitecture();
const gaps = compareArchitecture(current, target);
for (const gap of gaps) assignRemediation(gap);
```

### Fitness Functions

- Kind: [mechanism](25-Ontology.Schema#kind-mechanism)
- Severity: recommended
- Scope: codebase, pipeline, architecture
- Layer: [Evolution Principles](25-Ontology.Schema#layer-evolution-principles)

Details

Requires
[Measurable Architecture Rule](22-Ontology.Lexicon#lex-measurable-architecture-rule)

Reinforces
[Evolutionary Architecture](21-Ontology.Principles#arch-evolutionary-architecture)

Enables
[Automated Architecture Compliance](22-Ontology.Lexicon#lex-automated-architecture-compliance)

In tension with
[Rule Maintenance](22-Ontology.Lexicon#lex-rule-maintenance)

Conflicts with
[Manual Architecture Review Only](22-Ontology.Lexicon#lex-manual-architecture-review-only)

Referenced by
[Evolutionary Architecture](21-Ontology.Principles#arch-evolutionary-architecture)

Tensions
[Fitness Functions Rule Maintenance](25-Ontology.Schema#tension-fitness-functions-rule-maintenance)

Violated by
architecture rule not continuously checked

Detected by
missing executable architecture checks

Measured by
fitness pass/fail trend

Refactored by
Add Fitness Test, Codify Rule

Enforced by
CI architecture tests

Before

```typescript
architectureGuidelines.write("Foo domain must not import infrastructure");
```

After

```typescript
const fitness = forbidImports({
  from: "src/foo/domain/**",
  to: "src/foo/infrastructure/**",
});
pipeline.enforce(fitness);
```

### Quality Attributes

- Kind: [model](25-Ontology.Schema#kind-model)
- Severity: recommended
- Scope: system, service, codebase
- Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Details

Requires
[Attribute Scenarios](22-Ontology.Lexicon#lex-attribute-scenarios)

Reinforces
[Architecture Review](21-Ontology.Principles#arch-architecture-review)

Enables
[Trade-Off Analysis](22-Ontology.Lexicon#lex-trade-off-analysis)

In tension with
[Competing Attributes](22-Ontology.Lexicon#lex-competing-attributes)

Conflicts with
[Feature-Only Design](21-Ontology.Principles#arch-feature-only-design)

Referenced by
[Assessment](21-Ontology.Principles#arch-assessment)

Tensions
[Quality Attributes Competing Attributes](25-Ontology.Schema#tension-competing-attributes-quality-attributes)

Violated by
no explicit nonfunctional requirements

Detected by
missing quality scenarios/SLOs

Measured by
quality attribute scenario pass rate

Refactored by
Define Scenarios, Add Fitness Functions

Enforced by
[architecture review](21-Ontology.Principles#arch-architecture-review)

Before

```typescript
designFooService();
```

After

```typescript
const attributes = defineQualityAttributes({
  availability: "99.95%",
  p95LatencyMs: 200,
  recoveryTimeMinutes: 5,
  dataLossSeconds: 0,
});
designFooService(attributes);
```

### Architecture Decision Records (ADR)

- Kind: [artifact](25-Ontology.Schema#kind-artifact)
- Severity: recommended
- Scope: architecture decision
- Aliases: ADRs
- Layer: [Evolution Principles](25-Ontology.Schema#layer-evolution-principles)

Details

Requires
[Context](22-Ontology.Lexicon#lex-context), [Decision](22-Ontology.Lexicon#lex-decision), [Consequences](22-Ontology.Lexicon#lex-consequences)

Reinforces
[Traceability](21-Ontology.Principles#arch-traceability), [Governance](21-Ontology.Principles#arch-governance)

Enables
[Decision History](22-Ontology.Lexicon#lex-decision-history)

In tension with
[Documentation Maintenance](22-Ontology.Lexicon#lex-documentation-maintenance)

Conflicts with
[Tribal Knowledge](22-Ontology.Lexicon#lex-tribal-knowledge)

Referenced by
[Architecture Review](21-Ontology.Principles#arch-architecture-review)

Tensions
[Architecture Decision Records (ADR) Documentation Maintenance](25-Ontology.Schema#tension-architecture-decision-records-adr-documentation-maintenance)

Violated by
major decision not recorded

Detected by
architecture change without ADR

Measured by
ADR coverage

Refactored by
Add ADR, Link to Change

Enforced by
PR template, review policy

Before

```typescript
chooseFooDatabase("postgres");
```

After

```typescript
const adr = recordDecision({
  id: "ADR-0042",
  title: "Use PostgreSQL for Foo persistence",
  status: "accepted",
  context: fooPersistenceForces,
  decision: "postgres",
  consequences: fooPersistenceConsequences,
});
```

### Evolutionary Architecture

- Kind: [approach](25-Ontology.Schema#kind-approach)
- Severity: contextual
- Scope: system, codebase
- Layer: [Evolution Principles](25-Ontology.Schema#layer-evolution-principles)

Details

Requires
[Fitness Functions](21-Ontology.Principles#arch-fitness-functions), [Incremental Change](22-Ontology.Lexicon#lex-incremental-change)

Reinforces
[Continuous Improvement](22-Ontology.Lexicon#lex-continuous-improvement)

Enables
[Controlled Architecture Evolution](22-Ontology.Lexicon#lex-controlled-architecture-evolution)

In tension with
[Governance Discipline](22-Ontology.Lexicon#lex-governance-discipline)

Conflicts with
[Big-Upfront Frozen Architecture](21-Ontology.Principles#arch-big-upfront-frozen-architecture), [Lava Flow](21-Ontology.Principles#arch-lava-flow), [Premature Abstraction](21-Ontology.Principles#arch-premature-abstraction), [Zombie Code](21-Ontology.Principles#arch-zombie-code)

Referenced by
[Fitness Functions](21-Ontology.Principles#arch-fitness-functions), [Forward Compatibility](21-Ontology.Principles#arch-forward-compatibility)

Tensions
[Evolutionary Architecture Governance Discipline](25-Ontology.Schema#tension-evolutionary-architecture-governance-discipline)

Violated by
architecture decay without feedback loops

Detected by
accumulating unmeasured drift

Measured by
fitness trend, architecture debt

Refactored by
Add Fitness Functions, Refactor Incrementally

Enforced by
CI/CD architecture checks

Before

```typescript
designFinalFooArchitecture();
freezeArchitectureForever();
```

After

```typescript
const fooArchitecture = evolveArchitecture({
  current: minimumFooArchitecture,
  fitnessFunctions: fooFitnessFunctions,
  nextChange: highestValueArchitectureChange,
});
```

### Minimum Viable Architecture

- Kind: [approach](25-Ontology.Schema#kind-approach)
- Severity: contextual
- Scope: greenfield, early product
- Layer: [Evolution Principles](25-Ontology.Schema#layer-evolution-principles)

Details

Requires
[Essential Quality Attributes](22-Ontology.Lexicon#lex-essential-quality-attributes)

Reinforces
[Simplicity](22-Ontology.Lexicon#lex-simplicity)

Enables
[Early Delivery with Guardrails](22-Ontology.Lexicon#lex-early-delivery-with-guardrails)

In tension with
[Future Scalability](22-Ontology.Lexicon#lex-future-scalability)

Conflicts with
[Over-Architecture](22-Ontology.Lexicon#lex-over-architecture), [Architecture Astronaut](21-Ontology.Principles#arch-architecture-astronaut), [Over-Abstraction](21-Ontology.Principles#arch-over-abstraction), [Speculative Generality](21-Ontology.Principles#arch-speculative-generality)

Tensions
[Minimum Viable Architecture Future Scalability](25-Ontology.Schema#tension-future-scalability-minimum-viable-architecture)

Violated by
adding complex patterns before need

Detected by
unused abstractions/infrastructure

Measured by
architecture complexity vs need

Refactored by
Simplify, Defer Optional Mechanisms

Enforced by
[design review](21-Ontology.Principles#arch-design-review)

Before

```typescript
buildServiceMesh();
buildGlobalEventBus();
buildPluginPlatform();
createFooEndpoint();
```

After

```typescript
const architecture = defineMinimumArchitecture({
  useCase: "create-and-read-foo",
  components: ["foo-api", "foo-store"],
  deferredUntilForced: ["service-mesh", "plugin-platform"],
});
```

### Greenfield Development

- Kind: [model](25-Ontology.Schema#kind-model)
- Severity: contextual
- Scope: new codebase, system
- Layer: [Evolution Principles](25-Ontology.Schema#layer-evolution-principles)

Details

Requires
[First-Principles Design](21-Ontology.Principles#arch-first-principles-design)

Reinforces
[Architecture Foundation](22-Ontology.Lexicon#lex-architecture-foundation)

Enables
[Clean Boundary Design](22-Ontology.Lexicon#lex-clean-boundary-design)

In tension with
[Unknown Requirements](22-Ontology.Lexicon#lex-unknown-requirements), [Legacy Constraints](22-Ontology.Lexicon#lex-legacy-constraints)

Conflicts with
none

Tensions
[Greenfield Development Unknown Requirements](25-Ontology.Schema#tension-greenfield-development-unknown-requirements), [Greenfield Development Legacy Constraints](25-Ontology.Schema#tension-greenfield-development-legacy-constraints)

Violated by
premature irreversible architecture choices

Detected by
heavy structure without validated need

Measured by
[initial complexity](22-Ontology.Lexicon#lex-initial-complexity), adaptability

Refactored by
Start Modular, Add ADRs, Define Boundaries

Enforced by
[architecture review](21-Ontology.Principles#arch-architecture-review)

Before

```typescript
copyLegacyFooModule();
retainLegacyFooFlags();
retainLegacyFooSchema();
```

After

```typescript
const fooSystem = designFromCurrentForces({
  domain: fooDomain,
  constraints: currentConstraints,
  contracts: currentContracts,
});
```

### First-Principles Design

- Kind: [approach](25-Ontology.Schema#kind-approach)
- Severity: recommended
- Scope: architecture, domain, component
- Layer: [Evolution Principles](25-Ontology.Schema#layer-evolution-principles)

Details

Requires
[Problem Decomposition](22-Ontology.Lexicon#lex-problem-decomposition)

Reinforces
[Correctness](21-Ontology.Principles#arch-correctness), [Simplicity](22-Ontology.Lexicon#lex-simplicity)

Enables
[Fit-for-Purpose Architecture](22-Ontology.Lexicon#lex-fit-for-purpose-architecture)

In tension with
[Reuse of Established Patterns](22-Ontology.Lexicon#lex-reuse-of-established-patterns)

Conflicts with
[Cargo-Cult Pattern Use](22-Ontology.Lexicon#lex-cargo-cult-pattern-use), [Golden Hammer](21-Ontology.Principles#arch-golden-hammer), [Pattern Cargo Cult](21-Ontology.Principles#arch-pattern-cargo-cult)

Referenced by
[Greenfield Development](21-Ontology.Principles#arch-greenfield-development)

Tensions
[First-Principles Design Reuse of Established Patterns](25-Ontology.Schema#tension-first-principles-design-reuse-of-established-patterns)

Violated by
applying patterns without problem fit

Detected by
unjustified pattern selection

Measured by
decision rationale quality

Refactored by
Re-evaluate Constraints, Remove Misfit Pattern

Enforced by
ADR review

Before

```typescript
useMicroservicesBecauseIndustryUsesMicroservices();
```

After

```typescript
const forces = identifyForces(fooProblem);
const invariants = deriveInvariants(forces);
const design = synthesizeArchitecture({ forces, invariants });
```

### Reference Architecture

- Kind: [artifact](25-Ontology.Schema#kind-artifact)
- Severity: contextual
- Scope: platform, organization, system family
- Layer: [Evolution Principles](25-Ontology.Schema#layer-evolution-principles)

Details

Requires
[Standard Patterns](22-Ontology.Lexicon#lex-standard-patterns), [Quality Goals](22-Ontology.Lexicon#lex-quality-goals)

Reinforces
[Standardization](21-Ontology.Principles#arch-standardization), [Consistency](21-Ontology.Principles#arch-consistency)

Enables
[Reusable Architecture Guidance](22-Ontology.Lexicon#lex-reusable-architecture-guidance)

In tension with
[Team Autonomy](22-Ontology.Lexicon#lex-team-autonomy)

Conflicts with
[Uncoordinated Divergence](22-Ontology.Lexicon#lex-uncoordinated-divergence)

Tensions
[Reference Architecture Team Autonomy](25-Ontology.Schema#tension-reference-architecture-team-autonomy)

Violated by
inconsistent implementations without rationale

Detected by
deviation without ADR

Measured by
conformance/deviation rate

Refactored by
Align to Reference or Document Exception

Enforced by
[architecture review](21-Ontology.Principles#arch-architecture-review)

Before

```typescript
teamA.buildFooOneWay();
teamB.buildFooAnotherWay();
```

After

```typescript
const fooReference = defineReferenceArchitecture({
  modules: ["api", "application", "domain", "adapters"],
  allowedDependencies: fooDependencyRules,
});
teamA.instantiate(fooReference);
teamB.instantiate(fooReference);
```

### Pattern Consistency

- Kind: [quality-attribute](25-Ontology.Schema#kind-quality-attribute)
- Severity: recommended
- Scope: codebase, system
- Layer: [Evolution Principles](25-Ontology.Schema#layer-evolution-principles)

Details

Requires
[Naming/Structure Conventions](22-Ontology.Lexicon#lex-naming-structure-conventions)

Reinforces
[Predictability](21-Ontology.Principles#arch-predictability), [Maintainability](22-Ontology.Lexicon#lex-maintainability)

Enables
[Easier Refactoring](22-Ontology.Lexicon#lex-easier-refactoring)

In tension with
[Local Optimization](22-Ontology.Lexicon#lex-local-optimization)

Conflicts with
[Ad-Hoc Pattern Mixing](22-Ontology.Lexicon#lex-ad-hoc-pattern-mixing)

Referenced by
[Architectural Consistency](21-Ontology.Principles#arch-architectural-consistency), [Convention over Configuration](21-Ontology.Principles#arch-convention-over-configuration)

Tensions
[Pattern Consistency Local Optimization](25-Ontology.Schema#tension-local-optimization-pattern-consistency)

Violated by
same problem solved with incompatible patterns

Detected by
inconsistent implementations of same concern

Measured by
pattern variance count

Refactored by
Normalize Pattern, Extract Shared Convention

Enforced by
linting, [review](22-Ontology.Lexicon#lex-review), scaffolding

Before

```typescript
fooModule.useRepository();
barModule.queryDatabaseDirectly();
bazModule.useActiveRecord();
```

After

```typescript
const persistencePattern = "repository" as const;
fooModule.use(persistencePattern);
barModule.use(persistencePattern);
bazModule.use(persistencePattern);
```

### Architectural Consistency

- Kind: [quality-attribute](25-Ontology.Schema#kind-quality-attribute)
- Severity: mandatory
- Scope: system, codebase
- Layer: [Evolution Principles](25-Ontology.Schema#layer-evolution-principles)

Details

Requires
[Architecture Rules](22-Ontology.Lexicon#lex-architecture-rules), [Governance](21-Ontology.Principles#arch-governance)

Reinforces
[Pattern Consistency](21-Ontology.Principles#arch-pattern-consistency)

Enables
[Predictable Evolution](22-Ontology.Lexicon#lex-predictable-evolution)

In tension with
[Local Autonomy](22-Ontology.Lexicon#lex-local-autonomy)

Conflicts with
[Architecture Drift](22-Ontology.Lexicon#lex-architecture-drift)

Referenced by
[Architecture Review](21-Ontology.Principles#arch-architecture-review)

Tensions
[Architectural Consistency Local Autonomy](25-Ontology.Schema#tension-architectural-consistency-local-autonomy)

Violated by
unapproved boundary/layer/dependency deviations

Detected by
architecture fitness failures

Measured by
violation trend

Refactored by
Align Dependency/Layer/Boundary

Enforced by
architecture tests

Before

```typescript
fooDomain.imports(sqlClient);
barDomain.imports(httpClient);
```

After

```typescript
architectureRules.enforce([
  forbid("domain", "infrastructure"),
  requirePortFor("external-io"),
]);
```

### Standardization

- Kind: [principle](25-Ontology.Schema#kind-principle)
- Severity: contextual
- Scope: codebase, platform, organization
- Layer: [Evolution Principles](25-Ontology.Schema#layer-evolution-principles)

Details

Requires
[Standards Definition](22-Ontology.Lexicon#lex-standards-definition)

Reinforces
[Consistency](21-Ontology.Principles#arch-consistency), [Interoperability](21-Ontology.Principles#arch-interoperability)

Enables
[Reuse](22-Ontology.Lexicon#lex-reuse), [Operability](22-Ontology.Lexicon#lex-operability)

In tension with
[Innovation/Autonomy](22-Ontology.Lexicon#lex-innovation-autonomy)

Conflicts with
[Unbounded Variation](22-Ontology.Lexicon#lex-unbounded-variation)

Referenced by
[Reference Architecture](21-Ontology.Principles#arch-reference-architecture), [Autonomy](21-Ontology.Principles#arch-autonomy)

Tensions
[Standardization Innovation/Autonomy](25-Ontology.Schema#tension-innovation-autonomy-standardization)

Violated by
inconsistent tooling/formats/patterns

Detected by
standards deviation

Measured by
conformance rate

Refactored by
Normalize Tooling/Format/Pattern

Enforced by
CI policies, templates

Before

```typescript
teamA.emit({ foo_id: foo.id });
teamB.emit({ id: foo.id, type: "foo" });
```

After

```typescript
const FooCreatedV1 = standardEvent({
  type: "FooCreated",
  version: 1,
  fields: { fooId: FooIdSchema },
});
teamA.emit(FooCreatedV1.create(foo));
teamB.emit(FooCreatedV1.create(foo));
```

## Behavioral Patterns

Every principle in this category is listed as a record. Each record carries its kind, its severity, the scopes it applies at and the layer it lives in, then the edge relations that join it to other records, the records that point back at it, the contracts that answer to it and the tensions it takes part in. The descriptors say how it is violated, detected, measured, repaired and enforced. Where the record carries one, an exemplar shows the shape before and after the principle is applied.

Relations diagram

The relations inside this category.

```mermaid
flowchart LR
n_strategy_pattern["Strategy Pattern"]
n_template_method_pattern["Template Method Pattern"]
n_observer_pattern["Observer Pattern"]
n_mediator_pattern["Mediator Pattern"]
n_command_pattern["Command Pattern"]
n_state_pattern["State Pattern"]
n_chain_of_responsibility_pattern["Chain of Responsibility Pattern"]
n_iterator_pattern["Iterator Pattern"]
n_visitor_pattern["Visitor Pattern"]
n_memento_pattern["Memento Pattern"]
n_null_object_pattern["Null Object Pattern"]
n_finite_state_machine["Finite State Machine"]
n_statecharts["Statecharts"]
n_finite_state_machine --> n_state_pattern
n_statecharts --> n_finite_state_machine
n_statecharts --> n_finite_state_machine
```

### Strategy Pattern

- Kind: [pattern](25-Ontology.Schema#kind-pattern)
- Severity: recommended
- Scope: algorithm, policy, behavior
- Layer: [Design Patterns Core](25-Ontology.Schema#layer-design-patterns-core)

Details

Requires
[Interchangeable Algorithms](22-Ontology.Lexicon#lex-interchangeable-algorithms)

Reinforces
[Open/Closed Principle (OCP)](21-Ontology.Principles#arch-open-closed), [Polymorphism](21-Ontology.Principles#arch-polymorphism)

Enables
[Runtime Behavior Selection](22-Ontology.Lexicon#lex-runtime-behavior-selection)

In tension with
[Class Count](22-Ontology.Lexicon#lex-class-count)

Conflicts with
[Large Conditional Logic](22-Ontology.Lexicon#lex-large-conditional-logic)

Referenced by
[Composition Over Inheritance](21-Ontology.Principles#arch-composition-over-inheritance), [Open/Closed Principle (OCP)](21-Ontology.Principles#arch-open-closed), [Polymorphism](21-Ontology.Principles#arch-polymorphism)

Tensions
[Strategy Pattern Class Count](25-Ontology.Schema#tension-class-count-strategy-pattern)

Violated by
switch over behavior modes

Detected by
conditional strategy selection with duplicated behavior

Measured by
conditional complexity

Refactored by
Extract Strategy

Enforced by
complexity thresholds, [review](22-Ontology.Lexicon#lex-review)

Before

```typescript
function priceFoo(kind: string, value: number) {
  if (kind === "standard") return value;
  if (kind === "double") return value * 2;
  return 0;
}
```

After

```typescript
interface FooPricing {
  price(value: number): number;
}
const standard: FooPricing = { price: (value) => value };
const doubled: FooPricing = { price: (value) => value * 2 };
function priceFoo(strategy: FooPricing, value: number) {
  return strategy.price(value);
}
```

### Template Method Pattern

- Kind: [pattern](25-Ontology.Schema#kind-pattern)
- Severity: contextual
- Scope: workflow, framework
- Layer: [Design Patterns Core](25-Ontology.Schema#layer-design-patterns-core)

Details

Requires
[Stable Algorithm Skeleton](22-Ontology.Lexicon#lex-stable-algorithm-skeleton)

Reinforces
[Framework Reuse](22-Ontology.Lexicon#lex-framework-reuse)

Enables
[Controlled Variation](22-Ontology.Lexicon#lex-controlled-variation)

In tension with
[Inheritance Coupling](22-Ontology.Lexicon#lex-inheritance-coupling)

Conflicts with
[Duplicated Workflow](22-Ontology.Lexicon#lex-duplicated-workflow)

Tensions
[Template Method Pattern Inheritance Coupling](25-Ontology.Schema#tension-inheritance-coupling-template-method-pattern)

Violated by
copied workflows with small variations

Detected by
duplicated method sequences

Measured by
workflow duplication

Refactored by
Introduce Template Method

Enforced by
[design review](21-Ontology.Principles#arch-design-review)

Before

```typescript
function importJsonFoo(raw: string) {
  validateJson(raw);
  return saveFoo(parseJson(raw));
}
function importCsvFoo(raw: string) {
  validateCsv(raw);
  return saveFoo(parseCsv(raw));
}
```

After

```typescript
abstract class FooImporter {
  import(raw: string) {
    this.validate(raw);
    return saveFoo(this.parse(raw));
  }
  protected abstract validate(raw: string): void;
  protected abstract parse(raw: string): Foo;
}
```

### Observer Pattern

- Kind: [pattern](25-Ontology.Schema#kind-pattern)
- Severity: recommended
- Scope: event notification, runtime
- Layer: [Design Patterns Core](25-Ontology.Schema#layer-design-patterns-core)

Details

Requires
[Subject/Subscriber Contract](22-Ontology.Lexicon#lex-subject-subscriber-contract)

Reinforces
[Event-Driven Architecture](21-Ontology.Principles#arch-event-driven-architecture)

Enables
[Decoupled Notification](22-Ontology.Lexicon#lex-decoupled-notification)

In tension with
[Ordering](22-Ontology.Lexicon#lex-ordering), [Debuggability](22-Ontology.Lexicon#lex-debuggability)

Conflicts with
[Direct Callback Coupling](22-Ontology.Lexicon#lex-direct-callback-coupling)

Tensions
[Observer Pattern Ordering](25-Ontology.Schema#tension-observer-pattern-ordering), [Observer Pattern Debuggability](25-Ontology.Schema#tension-debuggability-observer-pattern)

Violated by
hardcoded notification targets

Detected by
direct calls to multiple listeners

Measured by
subscriber coupling count

Refactored by
Introduce Observer/Event Publisher

Enforced by
event contract tests

Before

```typescript
class FooEditor {
  save(foo: Foo) {
    fooStore.save(foo);
    refreshFooView(foo);
    sendFooEmail(foo);
  }
}
```

After

```typescript
class FooEvents {
  #listeners = new Set<(event: FooEvent) => void>();
  subscribe(listener: (event: FooEvent) => void) {
    this.#listeners.add(listener);
  }
  publish(event: FooEvent) {
    this.#listeners.forEach((listener) => listener(event));
  }
}
class FooEditor {
  constructor(private readonly events: FooEvents) {}
  save(foo: Foo) {
    fooStore.save(foo);
    this.events.publish({ type: "FooSaved", foo });
  }
}
fooEvents.subscribe((event) => refreshFooView(event.foo));
fooEvents.subscribe((event) => sendFooEmail(event.foo));
```

### Mediator Pattern

- Kind: [pattern](25-Ontology.Schema#kind-pattern)
- Severity: contextual
- Scope: object coordination, module
- Layer: [Design Patterns Core](25-Ontology.Schema#layer-design-patterns-core)

Details

Requires
[Coordination Complexity](22-Ontology.Lexicon#lex-coordination-complexity)

Reinforces
[Low Coupling](21-Ontology.Principles#arch-low-coupling)

Enables
[Centralized Interaction Logic](22-Ontology.Lexicon#lex-centralized-interaction-logic)

In tension with
[Mediator God Object](22-Ontology.Lexicon#lex-mediator-god-object)

Conflicts with
[Mesh Dependencies](22-Ontology.Lexicon#lex-mesh-dependencies)

Tensions
[Mediator Pattern Mediator God Object](25-Ontology.Schema#tension-mediator-god-object-mediator-pattern)

Violated by
many-to-many object dependencies

Detected by
dense object dependency graph

Measured by
interaction graph density

Refactored by
Introduce Mediator

Enforced by
dependency graph checks

Before

```typescript
fooEditor.notify(fooList, fooDetails, fooToolbar, foo);
fooList.update(fooDetails, fooToolbar, foo);
```

After

```typescript
class FooMediator {
  constructor(
    private readonly list: FooList,
    private readonly details: FooDetails,
  ) {}
  handle(event: FooEvent) {
    this.list.apply(event);
    this.details.apply(event);
  }
}
```

### Command Pattern

- Kind: [pattern](25-Ontology.Schema#kind-pattern)
- Severity: recommended
- Scope: behavior, invocation, workflow
- Layer: [Design Patterns Core](25-Ontology.Schema#layer-design-patterns-core)

Details

Requires
[Encapsulation](21-Ontology.Principles#arch-encapsulation)

Reinforces
[Open/Closed Principle (OCP)](21-Ontology.Principles#arch-open-closed), [Single Responsibility Principle (SRP)](21-Ontology.Principles#arch-single-responsibility)

Enables
[Undo/Redo](22-Ontology.Lexicon#lex-undo-redo), [Deferred Execution](22-Ontology.Lexicon#lex-deferred-execution), [Request Queuing](22-Ontology.Lexicon#lex-request-queuing)

In tension with
[Simplicity](22-Ontology.Lexicon#lex-simplicity)

Conflicts with
[Direct Method Invocation](22-Ontology.Lexicon#lex-direct-method-invocation)

Tensions
[Command Pattern Simplicity](25-Ontology.Schema#tension-command-pattern-simplicity)

Violated by
inline conditional dispatch on an action name

Detected by
switch/if chains selecting an operation to run

Measured by
dispatch-branch count per action site

Refactored by
Encapsulate Invocation as a Command object

Enforced by
[design review](21-Ontology.Principles#arch-design-review)

Before

```typescript
button.onClick = () => fooEditor.delete(foo.id);
```

After

```typescript
interface FooCommand {
  execute(): void;
  undo(): void;
}
class DeleteFooCommand implements FooCommand {
  constructor(private readonly id: FooId) {}
  execute() {
    fooStore.delete(this.id);
  }
  undo() {
    fooStore.restore(this.id);
  }
}
history.run(new DeleteFooCommand(foo.id));
```

### State Pattern

- Kind: [pattern](25-Ontology.Schema#kind-pattern)
- Severity: recommended
- Scope: behavior, state machine, lifecycle
- Layer: [Design Patterns Core](25-Ontology.Schema#layer-design-patterns-core)

Details

Requires
[Explicit State Model](22-Ontology.Lexicon#lex-explicit-state-model)

Reinforces
[Open/Closed Principle (OCP)](21-Ontology.Principles#arch-open-closed), [Polymorphism](21-Ontology.Principles#arch-polymorphism)

Enables
[State-Local Behavior](22-Ontology.Lexicon#lex-state-local-behavior), [Legal-Transition Enforcement](22-Ontology.Lexicon#lex-legal-transition-enforcement)

In tension with
[Class Proliferation](22-Ontology.Lexicon#lex-class-proliferation)

Conflicts with
[Boolean Flag Soup](22-Ontology.Lexicon#lex-boolean-flag-soup)

Referenced by
[Finite State Machine](21-Ontology.Principles#arch-finite-state-machine)

Tensions
[State Pattern Class Proliferation](25-Ontology.Schema#tension-class-proliferation-state-pattern)

Violated by
behavior branched on scattered status flags

Detected by
repeated conditionals on a status field

Measured by
status-conditional density

Refactored by
Replace State-Conditional with State objects

Enforced by
[design review](21-Ontology.Principles#arch-design-review)

Before

```typescript
function handleFoo(foo: Foo, event: string) {
  if (foo.status === "draft" && event === "submit") foo.status = "review";
  if (foo.status === "review" && event === "approve") foo.status = "published";
}
```

After

```typescript
interface FooState {
  submit(): FooState;
  approve(): FooState;
}
const published: FooState = {
  submit: () => published,
  approve: () => published,
};
const review: FooState = { submit: () => review, approve: () => published };
const draft: FooState = { submit: () => review, approve: () => draft };
class Foo {
  constructor(private state: FooState = draft) {}
  submit() {
    this.state = this.state.submit();
  }
  approve() {
    this.state = this.state.approve();
  }
}
```

### Chain of Responsibility Pattern

- Kind: [pattern](25-Ontology.Schema#kind-pattern)
- Severity: recommended
- Scope: behavior, request handling, pipeline
- Layer: [Design Patterns Core](25-Ontology.Schema#layer-design-patterns-core)

Details

Requires
[Uniform Handler Interface](22-Ontology.Lexicon#lex-uniform-handler-interface)

Reinforces
[Open/Closed Principle (OCP)](21-Ontology.Principles#arch-open-closed), [Single Responsibility Principle (SRP)](21-Ontology.Principles#arch-single-responsibility)

Enables
[Pluggable Handling](22-Ontology.Lexicon#lex-pluggable-handling), [Ordered Fallthrough](22-Ontology.Lexicon#lex-ordered-fallthrough)

In tension with
[Traceability](21-Ontology.Principles#arch-traceability)

Conflicts with
[Monolithic Handler](22-Ontology.Lexicon#lex-monolithic-handler)

Tensions
[Chain of Responsibility Pattern Traceability](25-Ontology.Schema#tension-chain-of-responsibility-pattern-traceability)

Violated by
one handler with nested conditionals for every case

Detected by
long if/else ladders handling heterogeneous requests

Measured by
handler cyclomatic complexity

Refactored by
Extract Handler Chain

Enforced by
[design review](21-Ontology.Principles#arch-design-review)

Before

```typescript
function handleFoo(request: FooRequest) {
  if (request.size > MAX_SIZE) return reject(request);
  if (!request.authorized) return deny(request);
  return process(request);
}
```

After

```typescript
type FooHandler = (request: FooRequest, next: () => FooResult) => FooResult;
const enforceSize: FooHandler = (request, next) =>
  request.size > MAX_SIZE ? reject(request) : next();
const enforceAuth: FooHandler = (request, next) =>
  request.authorized ? next() : deny(request);
const chain = composeHandlers([
  enforceSize,
  enforceAuth,
  () => process(request),
]);
chain(request);
```

### Iterator Pattern

- Kind: [pattern](25-Ontology.Schema#kind-pattern)
- Severity: contextual
- Scope: behavior, traversal, collection
- Layer: [Design Patterns Core](25-Ontology.Schema#layer-design-patterns-core)

Details

Requires
[Uniform Traversal Interface](22-Ontology.Lexicon#lex-uniform-traversal-interface)

Reinforces
[Encapsulation](21-Ontology.Principles#arch-encapsulation), [Single Responsibility Principle (SRP)](21-Ontology.Principles#arch-single-responsibility)

Enables
[Structure-Agnostic Iteration](22-Ontology.Lexicon#lex-structure-agnostic-iteration), [Lazy Traversal](22-Ontology.Lexicon#lex-lazy-traversal)

In tension with
[Simplicity](22-Ontology.Lexicon#lex-simplicity)

Conflicts with
[Exposed Internal Representation](22-Ontology.Lexicon#lex-exposed-internal-representation)

Tensions
[Iterator Pattern Simplicity](25-Ontology.Schema#tension-iterator-pattern-simplicity)

Violated by
callers walking a structure's internal fields directly

Detected by
index/pointer traversal of another type's internals

Measured by
internal-structure access count

Refactored by
Introduce Iterator

Enforced by
[design review](21-Ontology.Principles#arch-design-review)

Before

```typescript
for (let i = 0; i < fooTree.nodes.length; i += 1) visit(fooTree.nodes[i]);
```

After

```typescript
class FooTree {
  #roots: FooNode[] = [];
  *[Symbol.iterator](): Iterator<Foo> {
    for (const node of this.#roots) yield* this.walk(node);
  }
}
for (const foo of fooTree) visit(foo);
```

### Visitor Pattern

- Kind: [pattern](25-Ontology.Schema#kind-pattern)
- Severity: contextual
- Scope: behavior, operation, type hierarchy
- Layer: [Design Patterns Core](25-Ontology.Schema#layer-design-patterns-core)

Details

Requires
[Stable Element Hierarchy](22-Ontology.Lexicon#lex-stable-element-hierarchy)

Reinforces
[Open/Closed Principle (OCP)](21-Ontology.Principles#arch-open-closed), [Separation of Concerns](21-Ontology.Principles#arch-separation-of-concerns)

Enables
[Operation Extension Without Element Change](22-Ontology.Lexicon#lex-operation-extension-without-element-change)

In tension with
[Element Stability](22-Ontology.Lexicon#lex-element-stability)

Conflicts with
[Type-Switch Dispatch](22-Ontology.Lexicon#lex-type-switch-dispatch)

Tensions
[Visitor Pattern Element Stability](25-Ontology.Schema#tension-element-stability-visitor-pattern)

Violated by
operations added by editing every element type

Detected by
type-tag switches repeated per operation

Measured by
type-switch duplication across operations

Refactored by
Introduce Visitor

Enforced by
[design review](21-Ontology.Principles#arch-design-review)

Before

```typescript
function renderFoo(node: FooNode) {
  if (node.kind === "text") return node.value;
  if (node.kind === "group") return node.children.map(renderFoo).join("");
}
```

After

```typescript
interface FooVisitor<T> {
  text(node: TextNode): T;
  group(node: GroupNode): T;
}
class RenderFooVisitor implements FooVisitor<string> {
  text(node: TextNode) {
    return node.value;
  }
  group(node: GroupNode) {
    return node.children.map((child) => child.accept(this)).join("");
  }
}
```

### Memento Pattern

- Kind: [pattern](25-Ontology.Schema#kind-pattern)
- Severity: contextual
- Scope: behavior, state capture, history
- Layer: [Design Patterns Core](25-Ontology.Schema#layer-design-patterns-core)

Details

Requires
[Encapsulation](21-Ontology.Principles#arch-encapsulation)

Reinforces
[Information Hiding](21-Ontology.Principles#arch-information-hiding)

Enables
[Undo/Redo](22-Ontology.Lexicon#lex-undo-redo), [Snapshot/Restore](22-Ontology.Lexicon#lex-snapshot-restore)

In tension with
[Memory Footprint](22-Ontology.Lexicon#lex-memory-footprint)

Conflicts with
[External State Reach-In](22-Ontology.Lexicon#lex-external-state-reach-in)

Tensions
[Memento Pattern Memory Footprint](25-Ontology.Schema#tension-memento-pattern-memory-footprint)

Violated by
callers copying an object's private fields to save state

Detected by
external code reconstructing internal state

Measured by
private-field external access count

Refactored by
Capture State as a Memento

Enforced by
[design review](21-Ontology.Principles#arch-design-review)

Before

```typescript
const backupName = foo.name;
const backupTags = [...foo.tags];
foo.rename(newName);
if (cancelled) {
  foo.name = backupName;
  foo.tags = backupTags;
}
```

After

```typescript
class FooMemento {
  constructor(readonly snapshot: Readonly<Foo>) {}
}
const memento = foo.save();
foo.rename(newName);
if (cancelled) foo.restore(memento);
```

### Null Object Pattern

- Kind: [pattern](25-Ontology.Schema#kind-pattern)
- Severity: contextual
- Scope: behavior, absence, default
- Layer: [Design Patterns Core](25-Ontology.Schema#layer-design-patterns-core)

Details

Requires
[Shared Behavioral Interface](22-Ontology.Lexicon#lex-shared-behavioral-interface)

Reinforces
[Polymorphism](21-Ontology.Principles#arch-polymorphism), [Fail-Safe Defaults](22-Ontology.Lexicon#lex-fail-safe-defaults)

Enables
[Null-Check Elimination](22-Ontology.Lexicon#lex-null-check-elimination)

In tension with
[Silent No-Op Risk](22-Ontology.Lexicon#lex-silent-no-op-risk)

Conflicts with
[Null Semantics Drift](21-Ontology.Principles#arch-null-semantics-drift)

Tensions
[Null Object Pattern Silent No-Op Risk](25-Ontology.Schema#tension-null-object-pattern-silent-no-op-risk)

Violated by
null-guards scattered across every call site

Detected by
repeated null checks before the same operation

Measured by
null-guard density

Refactored by
Introduce Null Object

Enforced by
[design review](21-Ontology.Principles#arch-design-review)

Before

```typescript
const logger = config.logger;
if (logger) logger.info("foo saved");
```

After

```typescript
interface FooLogger {
  info(message: string): void;
}
const NoopFooLogger: FooLogger = { info() {} };
const logger = config.logger ?? NoopFooLogger;
logger.info("foo saved");
```

### Finite State Machine

- Kind: [model](25-Ontology.Schema#kind-model)
- Severity: recommended
- Scope: behavior, state modeling, control flow
- Layer: [Design Patterns Core](25-Ontology.Schema#layer-design-patterns-core)

Details

Requires
[Explicit State Set](22-Ontology.Lexicon#lex-explicit-state-set)

Reinforces
[State Pattern](21-Ontology.Principles#arch-state-pattern), [Correctness](21-Ontology.Principles#arch-correctness)

Enables
[Legal-Transition Enforcement](22-Ontology.Lexicon#lex-legal-transition-enforcement), [Exhaustive State Reasoning](22-Ontology.Lexicon#lex-exhaustive-state-reasoning)

In tension with
[State Explosion](22-Ontology.Lexicon#lex-state-explosion)

Conflicts with
[Boolean Flag Soup](22-Ontology.Lexicon#lex-boolean-flag-soup)

Referenced by
[Statecharts](21-Ontology.Principles#arch-statecharts)

Contracts
[Finite State Machine](23-Ontology.Algorithms#algo-finite-state-machine)

Tensions
[Finite State Machine State Explosion](25-Ontology.Schema#tension-finite-state-machine-state-explosion)

Violated by
behavior driven by ad-hoc combinations of scattered status booleans

Detected by
impossible or contradictory state combinations reachable at runtime

Measured by
count of representable-but-illegal states

Refactored by
Model states and transitions as an explicit FSM

Enforced by
state model review

Before

```typescript
let isOpen = false,
  isLoading = false,
  isError = false;
function onClick() {
  isLoading = true;
  if (isOpen) isOpen = false;
}
```

After

```typescript
type FooState = "closed" | "loading" | "open" | "error";
const transitions: Record<FooState, Partial<Record<FooEvent, FooState>>> = {
  closed: { open: "loading" },
  loading: { ready: "open", fail: "error" },
  open: { close: "closed" },
  error: { retry: "loading" },
};
function next(state: FooState, event: FooEvent): FooState {
  return transitions[state][event] ?? state;
}
```

### Statecharts

- Kind: [model](25-Ontology.Schema#kind-model)
- Severity: contextual
- Scope: behavior, state modeling, hierarchy
- Layer: [Design Patterns Core](25-Ontology.Schema#layer-design-patterns-core)

Details

Requires
[Finite State Machine](21-Ontology.Principles#arch-finite-state-machine)

Reinforces
[Finite State Machine](21-Ontology.Principles#arch-finite-state-machine), [Separation of Concerns](21-Ontology.Principles#arch-separation-of-concerns)

Enables
[Hierarchical States](22-Ontology.Lexicon#lex-hierarchical-states), [Parallel Regions](22-Ontology.Lexicon#lex-parallel-regions), [Guarded Transitions](22-Ontology.Lexicon#lex-guarded-transitions)

In tension with
[Tooling Complexity](22-Ontology.Lexicon#lex-tooling-complexity)

Conflicts with
[Flat State Explosion](22-Ontology.Lexicon#lex-flat-state-explosion)

Contracts
[Statecharts](23-Ontology.Algorithms#algo-statecharts)

Tensions
[Statecharts Tooling Complexity](25-Ontology.Schema#tension-statecharts-tooling-complexity)

Violated by
a flat FSM duplicating shared transitions across many near-identical states

Detected by
combinatorial state growth from independent concerns modeled in one flat machine

Measured by
transition duplication across sibling states

Refactored by
Introduce nested and parallel statechart regions

Enforced by
state model review

Before

```typescript
type S = "idleMuted" | "idleLoud" | "playingMuted" | "playingLoud";
```

After

```typescript
const fooChart = {
  initial: "idle",
  states: { idle: {}, playing: {} },
  parallel: { volume: { states: { muted: {}, loud: {} } } },
};
```

## Causality / Ordering / Distributed Time

Every principle in this category is listed as a record. Each record carries its kind, its severity, the scopes it applies at and the layer it lives in, then the edge relations that join it to other records, the records that point back at it, the contracts that answer to it and the tensions it takes part in. The descriptors say how it is violated, detected, measured, repaired and enforced. Where the record carries one, an exemplar shows the shape before and after the principle is applied.

Relations diagram

The relations inside this category.

```mermaid
flowchart LR
n_causality["Causality"]
n_causal_consistency["Causal Consistency"]
n_happens_before_relationship["Happens-Before Relationship"]
n_event_ordering["Event Ordering"]
n_causal_dependency["Causal Dependency"]
n_dependency_graph["Dependency Graph"]
n_directed_acyclic_graph["Directed Acyclic Graph (DAG)"]
n_vector_clocks["Vector Clocks"]
n_lamport_clocks["Lamport Clocks"]
n_hybrid_logical_clocks["Hybrid Logical Clocks"]
n_crdts["CRDTs"]
n_total_order_broadcast["Total-Order Broadcast"]
n_cap_theorem["CAP Theorem"]
n_pacelc_theorem["PACELC Theorem"]
n_causality --> n_event_ordering
n_event_ordering --> n_causality
n_causal_dependency --> n_causality
n_vector_clocks --> n_causal_consistency
n_hybrid_logical_clocks --> n_happens_before_relationship
n_hybrid_logical_clocks --> n_causal_consistency
n_hybrid_logical_clocks --> n_event_ordering
n_crdts --> n_causal_consistency
n_total_order_broadcast --> n_event_ordering
n_cap_theorem --> n_causal_consistency
n_pacelc_theorem --> n_cap_theorem
n_pacelc_theorem --> n_cap_theorem
```

### Causality

- Kind: [principle](25-Ontology.Schema#kind-principle)
- Severity: contextual
- Scope: event, workflow, distributed state
- Layer: [Causality Core](25-Ontology.Schema#layer-causality-core)

Details

Requires
[Causation Tracking](22-Ontology.Lexicon#lex-causation-tracking)

Reinforces
[Traceability](21-Ontology.Principles#arch-traceability), [Event Ordering](21-Ontology.Principles#arch-event-ordering)

Enables
[Correct Workflow Reasoning](22-Ontology.Lexicon#lex-correct-workflow-reasoning)

In tension with
[Parallelism](21-Ontology.Principles#arch-parallelism)

Conflicts with
[Unordered Side Effects](22-Ontology.Lexicon#lex-unordered-side-effects)

Referenced by
[Event Ordering](21-Ontology.Principles#arch-event-ordering), [Causal Dependency](21-Ontology.Principles#arch-causal-dependency), [Causation ID](21-Ontology.Principles#arch-causation-id), [Distributed Tracing](21-Ontology.Principles#arch-distributed-tracing)

Tensions
[Causality Parallelism](25-Ontology.Schema#tension-causality-parallelism)

Violated by
processing effects without known cause/order

Detected by
missing causation/correlation metadata

Measured by
causal trace completeness

Refactored by
Add Causation ID, Add Ordering Rules

Enforced by
event schema and workflow tests

Before

```typescript
events.push({ type: "BarCreated", at: Date.now() });
events.push({ type: "FooCreated", at: Date.now() });
```

After

```typescript
const fooCreated = append({ type: "FooCreated" });
append({ type: "BarCreated", causedBy: fooCreated.id });
```

### Causal Consistency

- Kind: [model](25-Ontology.Schema#kind-model)
- Severity: contextual
- Scope: distributed data, events
- Layer: [Causality Core](25-Ontology.Schema#layer-causality-core)

Details

Requires
[Causal Ordering](22-Ontology.Lexicon#lex-causal-ordering)

Reinforces
[Eventual Consistency Safety](22-Ontology.Lexicon#lex-eventual-consistency-safety)

Enables
[User-Visible Ordering Guarantees](22-Ontology.Lexicon#lex-user-visible-ordering-guarantees)

In tension with
[Latency/Availability](22-Ontology.Lexicon#lex-latency-availability)

Conflicts with
[Arbitrary Reordering](22-Ontology.Lexicon#lex-arbitrary-reordering), [Read-Your-Writes Violation](21-Ontology.Principles#arch-read-your-writes-violation)

Referenced by
[Vector Clocks](21-Ontology.Principles#arch-vector-clocks), [Hybrid Logical Clocks](21-Ontology.Principles#arch-hybrid-logical-clocks), [CRDTs](21-Ontology.Principles#arch-crdts), [CAP Theorem](21-Ontology.Principles#arch-cap-theorem)

Tensions
[Causal Consistency Latency/Availability](25-Ontology.Schema#tension-causal-consistency-latency-availability)

Violated by
observing effect before cause

Detected by
order anomaly tests

Measured by
causal anomaly rate

Refactored by
Add Causal Metadata, Enforce Read-Your-Writes

Enforced by
consistency tests

Before

```typescript
replica.apply(barCreated);
replica.apply(fooCreated);
```

After

```typescript
replica.applyWhenReady(barCreated, {
  requires: [fooCreated.id],
});
replica.apply(fooCreated);
```

### Happens-Before Relationship

- Kind: [model](25-Ontology.Schema#kind-model)
- Severity: contextual
- Scope: concurrency, distributed events
- Layer: [Causality Core](25-Ontology.Schema#layer-causality-core)

Details

Requires
[Ordering Semantics](22-Ontology.Lexicon#lex-ordering-semantics)

Reinforces
[Correctness](21-Ontology.Principles#arch-correctness), [Causal Reasoning](22-Ontology.Lexicon#lex-causal-reasoning)

Enables
[Race Detection](22-Ontology.Lexicon#lex-race-detection)

In tension with
[Parallel Execution](22-Ontology.Lexicon#lex-parallel-execution)

Conflicts with
[Race Conditions](22-Ontology.Lexicon#lex-race-conditions)

Referenced by
[Hybrid Logical Clocks](21-Ontology.Principles#arch-hybrid-logical-clocks)

Tensions
[Happens-Before Relationship Parallel Execution](25-Ontology.Schema#tension-happens-before-relationship-parallel-execution)

Violated by
assuming unordered operations are ordered

Detected by
race detectors, missing synchronization

Measured by
ordering violation count

Refactored by
Add Synchronization, Add Ordering Constraint

Enforced by
concurrency tests

Before

```typescript
const a = { id: "a", at: Date.now() };
const b = { id: "b", at: Date.now() };
```

After

```typescript
const a = { id: "a", ordinal: 1 };
const b = { id: "b", ordinal: 2, after: [a.id] };
assert(happensBefore(a, b));
```

### Event Ordering

- Kind: [constraint](25-Ontology.Schema#kind-constraint)
- Severity: contextual
- Scope: stream, queue, consumer
- Layer: [Causality Core](25-Ontology.Schema#layer-causality-core)

Details

Requires
[Ordering Key or Sequence](22-Ontology.Lexicon#lex-ordering-key-or-sequence)

Reinforces
[Causality](21-Ontology.Principles#arch-causality)

Enables
[Correct Stateful Processing](22-Ontology.Lexicon#lex-correct-stateful-processing)

In tension with
[Throughput](21-Ontology.Principles#arch-throughput)

Conflicts with
[Unordered Parallel Consumption](22-Ontology.Lexicon#lex-unordered-parallel-consumption)

Referenced by
[Causality](21-Ontology.Principles#arch-causality), [Hybrid Logical Clocks](21-Ontology.Principles#arch-hybrid-logical-clocks), [Total-Order Broadcast](21-Ontology.Principles#arch-total-order-broadcast)

Tensions
[Event Ordering Throughput](25-Ontology.Schema#tension-event-ordering-throughput)

Violated by
stateful consumers processing out of order

Detected by
missing ordering key/sequence checks

Measured by
out-of-order rate

Refactored by
Add Partition Key, Sequence Number, Reorder Buffer

Enforced by
stream config, consumer tests

Before

```typescript
events.sort((a, b) => a.timestamp - b.timestamp);
```

After

```typescript
events.sort((a, b) => a.streamOrdinal - b.streamOrdinal);
```

### Causal Dependency

- Kind: [model](25-Ontology.Schema#kind-model)
- Severity: recommended
- Scope: event, workflow, module
- Layer: [Causality Core](25-Ontology.Schema#layer-causality-core)

Details

Requires
[Dependency Declaration](22-Ontology.Lexicon#lex-dependency-declaration)

Reinforces
[Causality](21-Ontology.Principles#arch-causality), [Traceability](21-Ontology.Principles#arch-traceability)

Enables
[Impact Analysis](21-Ontology.Principles#arch-impact-analysis)

In tension with
[Graph Complexity](22-Ontology.Lexicon#lex-graph-complexity)

Conflicts with
[Hidden Dependency](22-Ontology.Lexicon#lex-hidden-dependency)

Tensions
[Causal Dependency Graph Complexity](25-Ontology.Schema#tension-causal-dependency-graph-complexity)

Violated by
implicit dependency not represented in workflow/event metadata

Detected by
undocumented call/event dependency

Measured by
hidden dependency count

Refactored by
Declare Dependency, Add Causation Link

Enforced by
dependency graph checks

Before

```typescript
processBar(barEvent);
```

After

```typescript
if (!projection.has(barEvent.fooEventId)) defer(barEvent);
else processBar(barEvent);
```

### Dependency Graph

- Kind: [artifact](25-Ontology.Schema#kind-artifact)
- Severity: mandatory
- Scope: codebase, runtime, deployment
- Layer: [Causality Core](25-Ontology.Schema#layer-causality-core)

Details

Requires
[Dependency Extraction](22-Ontology.Lexicon#lex-dependency-extraction)

Reinforces
[Architecture Compliance](22-Ontology.Lexicon#lex-architecture-compliance)

Enables
[Cycle Detection](22-Ontology.Lexicon#lex-cycle-detection), [Impact Analysis](21-Ontology.Principles#arch-impact-analysis)

In tension with
[Dynamic Loading](22-Ontology.Lexicon#lex-dynamic-loading)

Conflicts with
[Hidden Dependencies](22-Ontology.Lexicon#lex-hidden-dependencies)

Referenced by
[Impact Analysis](21-Ontology.Principles#arch-impact-analysis)

Tensions
[Dependency Graph Dynamic Loading](25-Ontology.Schema#tension-dependency-graph-dynamic-loading)

Violated by
undeclared dependencies

Detected by
graph extraction mismatch

Measured by
cycle count, graph density

Refactored by
Break Cycle, Invert Dependency

Enforced by
dependency graph CI checks

Before

```typescript
const tasks = [loadFoo, buildBar, publishBaz];
await Promise.all(tasks.map((task) => task()));
```

After

```typescript
const graph = new DependencyGraph();
graph.add("buildBar", { dependsOn: ["loadFoo"] });
graph.add("publishBaz", { dependsOn: ["buildBar"] });
await graph.execute();
```

### Directed Acyclic Graph (DAG)

- Kind: [constraint](25-Ontology.Schema#kind-constraint)
- Severity: mandatory for dependency architecture
- Scope: dependency graph, workflow, build
- Layer: [Causality Core](25-Ontology.Schema#layer-causality-core)

Details

Requires
[Directed Dependencies](22-Ontology.Lexicon#lex-directed-dependencies)

Reinforces
[Layering](22-Ontology.Lexicon#lex-layering), [Build Order](22-Ontology.Lexicon#lex-build-order)

Enables
[Topological Ordering](22-Ontology.Lexicon#lex-topological-ordering)

In tension with
[Bidirectional Collaboration](22-Ontology.Lexicon#lex-bidirectional-collaboration)

Conflicts with
[Cyclic Dependencies](22-Ontology.Lexicon#lex-cyclic-dependencies), [Circular Dependency](21-Ontology.Principles#arch-circular-dependency)

Tensions
[Directed Acyclic Graph (DAG) Bidirectional Collaboration](25-Ontology.Schema#tension-bidirectional-collaboration-directed-acyclic-graph-dag)

Violated by
dependency cycle

Detected by
[cycle detection](22-Ontology.Lexicon#lex-cycle-detection)

Measured by
cycle count

Refactored by
Invert Dependency, Extract Interface, Split Module

Enforced by
graph checks

Before

```typescript
graph.addEdge("foo", "bar");
graph.addEdge("bar", "foo");
```

After

```typescript
const dag = new Dag();
dag.addEdge("foo", "bar");
if (dag.wouldCreateCycle("bar", "foo")) throw new Error("cycle rejected");
```

### Vector Clocks

- Kind: [mechanism](25-Ontology.Schema#kind-mechanism)
- Severity: contextual
- Scope: distributed events, replication
- Layer: [Causality Core](25-Ontology.Schema#layer-causality-core)

Details

Requires
[Node Identity](22-Ontology.Lexicon#lex-node-identity), [Version Vector](22-Ontology.Lexicon#lex-version-vector)

Reinforces
[Causal Consistency](21-Ontology.Principles#arch-causal-consistency)

Enables
[Concurrent Update Detection](22-Ontology.Lexicon#lex-concurrent-update-detection)

In tension with
[Metadata Size](22-Ontology.Lexicon#lex-metadata-size)

Conflicts with
[Single Global Clock Assumption](22-Ontology.Lexicon#lex-single-global-clock-assumption)

Tensions
[Vector Clocks Metadata Size](25-Ontology.Schema#tension-metadata-size-vector-clocks)

Violated by
unresolved concurrent writes

Detected by
lost causality in distributed updates

Measured by
conflict detection accuracy

Refactored by
Add Version Vector

Enforced by
replication protocol tests

Before

```typescript
const winner = a.updatedAt > b.updatedAt ? a : b;
```

After

```typescript
const relation = compareVectorClocks(a.clock, b.clock);
if (relation === "concurrent") return mergeFoo(a, b);
return relation === "after" ? a : b;
```

### Lamport Clocks

- Kind: [mechanism](25-Ontology.Schema#kind-mechanism)
- Severity: contextual
- Scope: distributed events
- Layer: [Causality Core](25-Ontology.Schema#layer-causality-core)

Details

Requires
[Logical Counter](22-Ontology.Lexicon#lex-logical-counter)

Reinforces
[Happens-Before Reasoning](22-Ontology.Lexicon#lex-happens-before-reasoning)

Enables
[Partial Ordering](22-Ontology.Lexicon#lex-partial-ordering)

In tension with
[No Concurrent Causality Distinction](22-Ontology.Lexicon#lex-no-concurrent-causality-distinction)

Conflicts with
[Wall-Clock Ordering Assumption](22-Ontology.Lexicon#lex-wall-clock-ordering-assumption)

Tensions
[Lamport Clocks No Concurrent Causality Distinction](25-Ontology.Schema#tension-lamport-clocks-no-concurrent-causality-distinction)

Violated by
ordering by unsynchronized wall clocks

Detected by
timestamp ordering anomalies

Measured by
ordering anomaly rate

Refactored by
Add Logical Clock

Enforced by
protocol tests

Before

```typescript
const event = { at: Date.now(), value: foo };
```

After

```typescript
const event = { logicalTime: lamport.tick(), value: foo };
lamport.observe(remoteEvent.logicalTime);
```

### Hybrid Logical Clocks

- Kind: [mechanism](25-Ontology.Schema#kind-mechanism)
- Severity: mandatory for distributed systems
- Scope: event, distributed state, time
- Layer: [Causality Core](25-Ontology.Schema#layer-causality-core)

Details

Requires
[Happens-Before Relationship](21-Ontology.Principles#arch-happens-before-relationship)

Reinforces
[Causal Consistency](21-Ontology.Principles#arch-causal-consistency), [Event Ordering](21-Ontology.Principles#arch-event-ordering)

Enables
[Wall-Clock-Correlated Causal Order](22-Ontology.Lexicon#lex-wall-clock-correlated-causal-order)

In tension with
[Clock Skew](22-Ontology.Lexicon#lex-clock-skew)

Conflicts with
[Physical-Clock-Only Ordering](22-Ontology.Lexicon#lex-physical-clock-only-ordering)

Tensions
[Hybrid Logical Clocks Clock Skew](25-Ontology.Schema#tension-clock-skew-hybrid-logical-clocks)

Violated by
ordering events solely by wall-clock timestamps

Detected by
last-writer-wins on physical time

Measured by
out-of-causal-order event rate

Refactored by
Adopt Hybrid Logical Clocks

Enforced by
distributed-systems review

Before

```typescript
const event = { at: Date.now(), value: foo };
```

After

```typescript
const event = { hlc: hlc.now(), value: foo };
hlc.update(remoteEvent.hlc);
```

### CRDTs

- Kind: [mechanism](25-Ontology.Schema#kind-mechanism)
- Severity: contextual
- Scope: distributed state, replication, convergence
- Layer: [Causality Core](25-Ontology.Schema#layer-causality-core)

Details

Requires
[Commutative Merge](22-Ontology.Lexicon#lex-commutative-merge)

Reinforces
[Eventual Consistency](21-Ontology.Principles#arch-eventual-consistency), [Causal Consistency](21-Ontology.Principles#arch-causal-consistency)

Enables
[Conflict-Free Replica Convergence](22-Ontology.Lexicon#lex-conflict-free-replica-convergence)

In tension with
[Metadata Overhead](22-Ontology.Lexicon#lex-metadata-overhead), [Last-Write-Wins Overwrite](22-Ontology.Lexicon#lex-last-write-wins-overwrite)

Conflicts with
none

Tensions
[CRDTs Metadata Overhead](25-Ontology.Schema#tension-crdts-metadata-overhead), [CRDTs Last-Write-Wins Overwrite](25-Ontology.Schema#tension-crdts-last-write-wins-overwrite)

Violated by
concurrent replica edits silently overwriting each other

Detected by
lost updates under concurrent replication

Measured by
merge-conflict data-loss rate

Refactored by
Model State as a CRDT

Enforced by
replication design review

Before

```typescript
foo.tags = incoming.updatedAt > foo.updatedAt ? incoming.tags : foo.tags;
```

After

```typescript
foo.tags = orSet.merge(foo.tags, incoming.tags);
```

### Total-Order Broadcast

- Kind: [mechanism](25-Ontology.Schema#kind-mechanism)
- Severity: mandatory for distributed systems
- Scope: event, distributed state, ordering
- Layer: [Causality Core](25-Ontology.Schema#layer-causality-core)

Details

Requires
[Consensus](21-Ontology.Principles#arch-consensus)

Reinforces
[Event Ordering](21-Ontology.Principles#arch-event-ordering), [Consistency](21-Ontology.Principles#arch-consistency)

Enables
[Identical Delivery Order Across Nodes](22-Ontology.Lexicon#lex-identical-delivery-order-across-nodes)

In tension with
[Latency](21-Ontology.Principles#arch-latency)

Conflicts with
[Per-Node Independent Ordering](22-Ontology.Lexicon#lex-per-node-independent-ordering)

Tensions
[Total-Order Broadcast Latency](25-Ontology.Schema#tension-latency-total-order-broadcast)

Violated by
replicas applying events in divergent orders

Detected by
state divergence across nodes given same events

Measured by
cross-node order divergence rate

Refactored by
Introduce Total-Order Broadcast

Enforced by
distributed-systems review

Before

```typescript
replica.apply(event);
```

After

```typescript
const sequenced = await totalOrder.broadcast(event);
replica.applyInOrder(sequenced.sequence, sequenced.event);
```

### CAP Theorem

- Kind: [model](25-Ontology.Schema#kind-model)
- Severity: mandatory for distributed systems
- Scope: distributed state, consistency, availability
- Layer: [Causality Core](25-Ontology.Schema#layer-causality-core)

Details

Requires
[Network Partition Possibility](22-Ontology.Lexicon#lex-network-partition-possibility)

Reinforces
[Causal Consistency](21-Ontology.Principles#arch-causal-consistency), [Eventual Consistency](21-Ontology.Principles#arch-eventual-consistency)

Enables
[Explicit Consistency/Availability Choice Under Partition](22-Ontology.Lexicon#lex-explicit-consistency-availability-choice-under-partition)

In tension with
[Latency](21-Ontology.Principles#arch-latency)

Conflicts with
[Assumed Total Consistency And Availability](22-Ontology.Lexicon#lex-assumed-total-consistency-and-availability)

Referenced by
[PACELC Theorem](21-Ontology.Principles#arch-pacelc-theorem)

Tensions
[CAP Theorem Latency](25-Ontology.Schema#tension-cap-theorem-latency)

Violated by
a distributed store assumed to be both strongly consistent and fully available under partition

Detected by
split-brain writes or stalls during network partitions

Measured by
consistency/availability violations during partition events

Refactored by
Choose CP or AP explicitly per data class under partition

Enforced by
distributed-systems review

Before

```typescript
await Promise.all(replicas.map((r) => r.write(foo)));
return "always consistent and available";
```

After

```typescript
const policy = partitionPolicyFor(foo.class);
return policy === "CP" ? writeWithQuorum(foo) : writeAvailableAndReconcile(foo);
```

### PACELC Theorem

- Kind: [model](25-Ontology.Schema#kind-model)
- Severity: contextual
- Scope: distributed state, consistency, latency
- Layer: [Causality Core](25-Ontology.Schema#layer-causality-core)

Details

Requires
[CAP Theorem](21-Ontology.Principles#arch-cap-theorem)

Reinforces
[CAP Theorem](21-Ontology.Principles#arch-cap-theorem), [Latency](21-Ontology.Principles#arch-latency)

Enables
[Latency-Consistency Trade-off When Healthy](22-Ontology.Lexicon#lex-latency-consistency-trade-off-when-healthy)

In tension with
[Throughput](21-Ontology.Principles#arch-throughput)

Conflicts with
[Consistency Assumed Free When Healthy](22-Ontology.Lexicon#lex-consistency-assumed-free-when-healthy)

Tensions
[PACELC Theorem Throughput](25-Ontology.Schema#tension-pacelc-theorem-throughput)

Violated by
consistency treated as free when the network is healthy, ignoring the latency it costs

Detected by
tail latency driven by synchronous cross-region consistency during normal operation

Measured by
latency-vs-staleness tradeoff per read class

Refactored by
Decide else-branch latency-vs-consistency per read class (PACELC)

Enforced by
distributed-systems review

Before

```typescript
const foo = await readFromAllRegionsStrongly(id);
```

After

```typescript
const foo = tolerateStaleness(id.class)
  ? await readLocalReplica(id)
  : await readStronglyAcrossRegions(id);
```

## Codebase / System Architecture Styles

Every principle in this category is listed as a record. Each record carries its kind, its severity, the scopes it applies at and the layer it lives in, then the edge relations that join it to other records, the records that point back at it, the contracts that answer to it and the tensions it takes part in. The descriptors say how it is violated, detected, measured, repaired and enforced. Where the record carries one, an exemplar shows the shape before and after the principle is applied.

Relations diagram

The relations inside this category.

```mermaid
flowchart LR
n_ports_and_adapters_architecture["Ports and Adapters Architecture"]
n_hexagonal_architecture["Hexagonal Architecture"]
n_clean_architecture["Clean Architecture"]
n_layered_architecture["Layered Architecture"]
n_component_based_architecture["Component-Based Architecture"]
n_package_by_feature["Package by Feature"]
n_microservices["Microservices"]
n_monolith_architecture["Monolith Architecture"]
n_pipes_and_filters["Pipes and Filters"]
n_service_oriented_architecture["Service-Oriented Architecture"]
n_space_based_architecture["Space-Based Architecture"]
n_hexagonal_architecture --> n_clean_architecture
```

### Ports and Adapters Architecture

- Kind: [style](25-Ontology.Schema#kind-style)
- Severity: recommended
- Scope: application, service, component
- Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Details

Requires
[Ports](22-Ontology.Lexicon#lex-ports), [Adapters](22-Ontology.Lexicon#lex-adapters), [Dependency Inversion Principle (DIP)](21-Ontology.Principles#arch-dependency-inversion)

Reinforces
[Replaceability](21-Ontology.Principles#arch-replaceability), [Testability](21-Ontology.Principles#arch-testability)

Enables
[Infrastructure Independence](22-Ontology.Lexicon#lex-infrastructure-independence)

In tension with
[Boilerplate](22-Ontology.Lexicon#lex-boilerplate)

Conflicts with
[Infrastructure-Centric Design](22-Ontology.Lexicon#lex-infrastructure-centric-design), [Framework Leakage](21-Ontology.Principles#arch-framework-leakage)

Tensions
[Ports and Adapters Architecture Boilerplate](25-Ontology.Schema#tension-boilerplate-ports-and-adapters-architecture)

Violated by
domain/application importing infrastructure

Detected by
inward/outward dependency violations

Measured by
adapter coverage, boundary purity

Refactored by
Introduce Port, Extract Adapter

Enforced by
layer dependency rules

Before

```typescript
class FooService {
  save(foo: Foo) {
    return sql.query("insert into foo values (?)", foo);
  }
}
```

After

```typescript
interface SaveFooPort {
  save(foo: Foo): Promise<void>;
}
class FooService {
  constructor(private readonly port: SaveFooPort) {}
  save(foo: Foo) {
    return this.port.save(foo);
  }
}
class SqlFooAdapter implements SaveFooPort {
  save(foo: Foo) {
    return sqlFooStore.save(foo);
  }
}
```

### Hexagonal Architecture

- Kind: [style](25-Ontology.Schema#kind-style)
- Severity: recommended
- Scope: application, service
- Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Details

Requires
[Ports and Adapters](22-Ontology.Lexicon#lex-ports-and-adapters), [Domain Core](22-Ontology.Lexicon#lex-domain-core)

Reinforces
[Clean Architecture](21-Ontology.Principles#arch-clean-architecture), [Testability](21-Ontology.Principles#arch-testability)

Enables
[External System Isolation](22-Ontology.Lexicon#lex-external-system-isolation)

In tension with
[Initial Complexity](22-Ontology.Lexicon#lex-initial-complexity)

Conflicts with
[Framework-Centric Core](22-Ontology.Lexicon#lex-framework-centric-core)

Tensions
[Hexagonal Architecture Initial Complexity](25-Ontology.Schema#tension-hexagonal-architecture-initial-complexity)

Violated by
framework/data types in core

Detected by
dependency direction violations

Measured by
core purity score

Refactored by
Move Framework Outward, Add Ports

Enforced by
architecture tests

Before

```typescript
app.post("/foo", async (request) => sqlFooStore.save(await request.json()));
```

After

```typescript
class CreateFooUseCase {
  constructor(
    private readonly foos: FooRepository,
    private readonly events: EventPublisher,
  ) {}
  execute(input: CreateFoo) {
    return createFooCore(input, this.foos, this.events);
  }
}
httpAdapter.bind("POST", "/foo", (input) => useCase.execute(input));
```

### Clean Architecture

- Kind: [style](25-Ontology.Schema#kind-style)
- Severity: recommended
- Scope: application, system
- Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Details

Requires
[Dependency Rule](22-Ontology.Lexicon#lex-dependency-rule), [Use Cases](22-Ontology.Lexicon#lex-use-cases), [Boundaries](22-Ontology.Lexicon#lex-boundaries)

Reinforces
[Dependency Inversion Principle (DIP)](21-Ontology.Principles#arch-dependency-inversion), [Testability](21-Ontology.Principles#arch-testability)

Enables
[Framework Independence](22-Ontology.Lexicon#lex-framework-independence)

In tension with
[Boilerplate](22-Ontology.Lexicon#lex-boilerplate)

Conflicts with
[Layer Leakage](22-Ontology.Lexicon#lex-layer-leakage)

Referenced by
[Hexagonal Architecture](21-Ontology.Principles#arch-hexagonal-architecture), [Dependency Inversion Principle (DIP)](21-Ontology.Principles#arch-dependency-inversion)

Tensions
[Clean Architecture Boilerplate](25-Ontology.Schema#tension-boilerplate-clean-architecture)

Violated by
outer layers imported by inner layers

Detected by
dependency rule violations

Measured by
inward dependency compliance

Refactored by
Move Logic Inward, Extract Interface, Add Adapter

Enforced by
dependency graph rules

Before

```typescript
class FooController {
  async create(request: Request) {
    return orm.foo.create(await request.json());
  }
}
```

After

```typescript
interface CreateFooGateway {
  save(foo: Foo): Promise<void>;
}
class CreateFooInteractor {
  constructor(private readonly gateway: CreateFooGateway) {}
  execute(input: CreateFooInput) {
    return this.gateway.save(Foo.create(input));
  }
}
class FooController {
  constructor(private readonly useCase: CreateFooInteractor) {}
}
```

### Layered Architecture

- Kind: [style](25-Ontology.Schema#kind-style)
- Severity: contextual
- Scope: application, system
- Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Details

Requires
[Layer Separation](22-Ontology.Lexicon#lex-layer-separation)

Reinforces
[Separation of Concerns](21-Ontology.Principles#arch-separation-of-concerns)

Enables
[Structured Code Organization](22-Ontology.Lexicon#lex-structured-code-organization)

In tension with
[Anemic Layers](22-Ontology.Lexicon#lex-anemic-layers)

Conflicts with
[Layer Skipping](22-Ontology.Lexicon#lex-layer-skipping)

Referenced by
[Separation of Concerns](21-Ontology.Principles#arch-separation-of-concerns)

Tensions
[Layered Architecture Anemic Layers](25-Ontology.Schema#tension-anemic-layers-layered-architecture)

Violated by
presentation accessing persistence directly

Detected by
forbidden layer imports

Measured by
layer violation count

Refactored by
Move Logic, Introduce Service/Repository Boundary

Enforced by
layer rules

Before

```typescript
function createFoo(request: Request) {
  return sql.query("insert into foo values (?)", JSON.parse(request.body));
}
```

After

```typescript
class FooController {
  constructor(private readonly service: FooService) {}
}
class FooService {
  constructor(private readonly repository: FooRepository) {}
}
class SqlFooRepository implements FooRepository {
  save(foo: Foo) {
    return fooTable.insert(foo);
  }
}
```

### Component-Based Architecture

- Kind: [style](25-Ontology.Schema#kind-style)
- Severity: recommended
- Scope: component, system
- Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Details

Requires
[Component Boundaries](22-Ontology.Lexicon#lex-component-boundaries), [Contracts](22-Ontology.Lexicon#lex-contracts)

Reinforces
[Modularity](21-Ontology.Principles#arch-modularity), [Composability](21-Ontology.Principles#arch-composability)

Enables
[Reuse](22-Ontology.Lexicon#lex-reuse), [Replaceability](21-Ontology.Principles#arch-replaceability)

In tension with
[Integration Overhead](22-Ontology.Lexicon#lex-integration-overhead)

Conflicts with
[Big Ball of Mud](21-Ontology.Principles#arch-big-ball-of-mud)

Tensions
[Component-Based Architecture Integration Overhead](25-Ontology.Schema#tension-component-based-architecture-integration-overhead)

Violated by
component internals accessed externally

Detected by
boundary import violations

Measured by
component cohesion/coupling

Refactored by
Extract Component, Define Contract

Enforced by
component ownership rules

Before

```typescript
const app = {
  createFoo,
  createBar,
  renderFoo,
  saveBar,
  publishBaz,
};
```

After

```typescript
const fooComponent = defineComponent({
  name: "foo",
  exports: { createFoo, FooView },
  requires: { FooStore, EventBus },
});
```

### Package by Feature

- Kind: [principle](25-Ontology.Schema#kind-principle)
- Severity: recommended
- Scope: package, module
- Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Details

Requires
[Feature Cohesion](22-Ontology.Lexicon#lex-feature-cohesion)

Reinforces
[Modularity](21-Ontology.Principles#arch-modularity), [Bounded Context](21-Ontology.Principles#arch-bounded-context)

Enables
[Locality of Change](22-Ontology.Lexicon#lex-locality-of-change)

In tension with
[Shared Technical Concerns](22-Ontology.Lexicon#lex-shared-technical-concerns)

Conflicts with
[Package by Technical Layer Only](22-Ontology.Lexicon#lex-package-by-technical-layer-only)

Tensions
[Package by Feature Shared Technical Concerns](25-Ontology.Schema#tension-package-by-feature-shared-technical-concerns)

Violated by
feature logic scattered across technical folders

Detected by
change sets spanning many layer packages

Measured by
change locality

Refactored by
Repackage by Feature, Move Classes

Enforced by
package conventions

Before

```typescript
src / controllers / foo.ts;
src / controllers / bar.ts;
src / services / foo.ts;
src / services / bar.ts;
src / repositories / foo.ts;
src / repositories / bar.ts;
```

After

```typescript
src / foo / controller.ts;
src / foo / service.ts;
src / foo / repository.ts;
src / bar / controller.ts;
src / bar / service.ts;
src / bar / repository.ts;
```

### Microservices

- Kind: [style](25-Ontology.Schema#kind-style)
- Severity: contextual
- Scope: system, service, deployment
- Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Details

Requires
[Service Autonomy](21-Ontology.Principles#arch-service-autonomy), [Independent Deployment](22-Ontology.Lexicon#lex-independent-deployment)

Reinforces
[Scalability](21-Ontology.Principles#arch-scalability), [Bounded Context](21-Ontology.Principles#arch-bounded-context)

Enables
[Decentralized Ownership](22-Ontology.Lexicon#lex-decentralized-ownership)

In tension with
[Operational Complexity](22-Ontology.Lexicon#lex-operational-complexity), [Consistency](21-Ontology.Principles#arch-consistency)

Conflicts with
[Distributed Monolith](21-Ontology.Principles#arch-distributed-monolith)

Referenced by
[Decentralization](21-Ontology.Principles#arch-decentralization), [Autonomy](21-Ontology.Principles#arch-autonomy), [Bounded Context](21-Ontology.Principles#arch-bounded-context), [Service Autonomy](21-Ontology.Principles#arch-service-autonomy)

Tensions
[Microservices Operational Complexity](25-Ontology.Schema#tension-microservices-operational-complexity), [Microservices Consistency](25-Ontology.Schema#tension-consistency-microservices)

Violated by
shared databases, synchronous service chains

Detected by
deployment coupling, cross-service transactions

Measured by
deploy independence, coupling metrics

Refactored by
Split Service, [Own Data](22-Ontology.Lexicon#lex-own-data), Add Events

Enforced by
service ownership, API contracts

Before

```typescript
class SharedApplication {
  createFoo(foo: Foo) {
    return sharedDb.insert("foo", foo);
  }
  createBar(bar: Bar) {
    return sharedDb.insert("bar", bar);
  }
}
```

After

```typescript
class FooService {
  constructor(
    private readonly fooStore: FooStore,
    private readonly outbox: Outbox,
  ) {}
  create(foo: Foo) {
    return transact(() => [
      this.fooStore.save(foo),
      this.outbox.append(fooCreated(foo)),
    ]);
  }
}
class BarService {
  constructor(private readonly barStore: BarStore) {}
}
```

### Monolith Architecture

- Kind: [style](25-Ontology.Schema#kind-style)
- Severity: contextual
- Scope: application, deployment
- Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Details

Requires
[Unified Deployment Boundary](22-Ontology.Lexicon#lex-unified-deployment-boundary)

Reinforces
[Operational Simplicity](22-Ontology.Lexicon#lex-operational-simplicity)

Enables
[Transactional Simplicity](22-Ontology.Lexicon#lex-transactional-simplicity)

In tension with
[Team Autonomy](22-Ontology.Lexicon#lex-team-autonomy), [Independent Scaling](22-Ontology.Lexicon#lex-independent-scaling)

Conflicts with
[Unbounded Big Ball of Mud](22-Ontology.Lexicon#lex-unbounded-big-ball-of-mud)

Tensions
[Monolith Architecture Team Autonomy](25-Ontology.Schema#tension-monolith-architecture-team-autonomy), [Monolith Architecture Independent Scaling](25-Ontology.Schema#tension-independent-scaling-monolith-architecture)

Violated by
unclear internal boundaries

Detected by
cyclic packages, high global coupling

Measured by
module boundary health

Refactored by
Modularize Internally, Add Boundaries

Enforced by
modular monolith rules

Before

```typescript
await http.post("foo-service", foo);
await http.post("bar-service", bar);
await http.post("baz-service", baz);
```

After

```typescript
class ModularMonolith {
  constructor(
    readonly foo: FooModule,
    readonly bar: BarModule,
    readonly baz: BazModule,
  ) {}
}
await app.foo.create(foo);
await app.bar.create(bar);
```

### Pipes and Filters

- Kind: [style](25-Ontology.Schema#kind-style)
- Severity: recommended
- Scope: application, data processing, composition
- Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Details

Requires
[Uniform Stage Interface](22-Ontology.Lexicon#lex-uniform-stage-interface)

Reinforces
[Single Responsibility Principle (SRP)](21-Ontology.Principles#arch-single-responsibility), [Composability](21-Ontology.Principles#arch-composability)

Enables
[Reorderable Stages](22-Ontology.Lexicon#lex-reorderable-stages), [Independent Stage Testing](22-Ontology.Lexicon#lex-independent-stage-testing)

In tension with
[End-to-End Traceability](22-Ontology.Lexicon#lex-end-to-end-traceability)

Conflicts with
[Monolithic Transform Function](22-Ontology.Lexicon#lex-monolithic-transform-function)

Tensions
[Pipes and Filters End-to-End Traceability](25-Ontology.Schema#tension-end-to-end-traceability-pipes-and-filters)

Violated by
one function performing every transform step inline

Detected by
long sequential transform bodies

Measured by
transform-step count per function

Refactored by
Extract Filters, Connect via Pipeline

Enforced by
[design review](21-Ontology.Principles#arch-design-review)

Before

```typescript
function processFoo(raw: string) {
  const parsed = parseFoo(raw);
  const cleaned = cleanFoo(parsed);
  return enrichFoo(cleaned);
}
```

After

```typescript
const filters: FooFilter[] = [parseFoo, cleanFoo, enrichFoo];
const fooPipeline = connect(filters);
fooPipeline.run(raw);
```

### Service-Oriented Architecture

- Kind: [style](25-Ontology.Schema#kind-style)
- Severity: contextual
- Scope: application, service, integration
- Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Details

Requires
[Service Contract](21-Ontology.Principles#arch-service-contract)

Reinforces
[Service Autonomy](21-Ontology.Principles#arch-service-autonomy), [Low Coupling](21-Ontology.Principles#arch-low-coupling)

Enables
[Contract-Governed Service Reuse](22-Ontology.Lexicon#lex-contract-governed-service-reuse)

In tension with
[Operational Overhead](22-Ontology.Lexicon#lex-operational-overhead)

Conflicts with
[Shared Monolithic Application](22-Ontology.Lexicon#lex-shared-monolithic-application)

Tensions
[Service-Oriented Architecture Operational Overhead](25-Ontology.Schema#tension-operational-overhead-service-oriented-architecture)

Violated by
capabilities bundled in one application object

Detected by
unrelated operations sharing one class/module

Measured by
capability cohesion per module

Refactored by
Expose Capabilities as Contracted Services

Enforced by
[architecture review](21-Ontology.Principles#arch-architecture-review)

Before

```typescript
class Application {
  createFoo() {}
  createBar() {}
  createBaz() {}
}
```

After

```typescript
const fooService = registerService(
  "FooService",
  { create: createFoo },
  { contract: FooServiceContract },
);
serviceBus.expose(fooService);
```

### Space-Based Architecture

- Kind: [style](25-Ontology.Schema#kind-style)
- Severity: contextual
- Scope: application, scalability, distributed state
- Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Details

Requires
[Replicated In-Memory State](22-Ontology.Lexicon#lex-replicated-in-memory-state)

Reinforces
[Horizontal Scaling](21-Ontology.Principles#arch-horizontal-scaling), [Elasticity](21-Ontology.Principles#arch-elasticity)

Enables
[Database-Bottleneck Removal](22-Ontology.Lexicon#lex-database-bottleneck-removal)

In tension with
[Consistency](21-Ontology.Principles#arch-consistency)

Conflicts with
[Central Database Bottleneck](22-Ontology.Lexicon#lex-central-database-bottleneck)

Tensions
[Space-Based Architecture Consistency](25-Ontology.Schema#tension-consistency-space-based-architecture)

Violated by
all reads/writes funneled through one central database

Detected by
single datastore as the scaling limit

Measured by
central-datastore contention rate

Refactored by
Adopt a Replicated Data Space

Enforced by
[architecture review](21-Ontology.Principles#arch-architecture-review)

Before

```typescript
const foo = await centralDatabase.find(id);
```

After

```typescript
const foo = await fooSpace.read(id);
fooSpace.on("write", replicateToPeers);
```

## Contracts / Interfaces / Compatibility

Every principle in this category is listed as a record. Each record carries its kind, its severity, the scopes it applies at and the layer it lives in, then the edge relations that join it to other records, the records that point back at it, the contracts that answer to it and the tensions it takes part in. The descriptors say how it is violated, detected, measured, repaired and enforced. Where the record carries one, an exemplar shows the shape before and after the principle is applied.

Relations diagram

The relations inside this category.

```mermaid
flowchart LR
n_design_by_contract["Design by Contract"]
n_explicit_contracts["Explicit Contracts"]
n_stable_interfaces["Stable Interfaces"]
n_interface_based_design["Interface-Based Design"]
n_contract_first_design["Contract-First Design"]
n_api_contract["API Contract"]
n_service_contract["Service Contract"]
n_data_contract["Data Contract"]
n_schema_contract["Schema Contract"]
n_semantic_contracts["Semantic Contracts"]
n_preconditions["Preconditions"]
n_postconditions["Postconditions"]
n_invariants["Invariants"]
n_backward_compatibility["Backward Compatibility"]
n_forward_compatibility["Forward Compatibility"]
n_versioning["Versioning"]
n_protocol_compatibility["Protocol Compatibility"]
n_interoperability["Interoperability"]
n_uniform_interface["Uniform Interface"]
n_consumer_driven_contracts["Consumer-Driven Contracts"]
n_design_by_contract --> n_preconditions
n_design_by_contract --> n_postconditions
n_design_by_contract --> n_invariants
n_explicit_contracts --> n_stable_interfaces
n_explicit_contracts --> n_interoperability
n_explicit_contracts --> n_contract_first_design
n_stable_interfaces --> n_versioning
n_stable_interfaces --> n_backward_compatibility
n_interface_based_design --> n_stable_interfaces
n_contract_first_design --> n_explicit_contracts
n_contract_first_design --> n_schema_contract
n_contract_first_design --> n_interoperability
n_contract_first_design --> n_backward_compatibility
n_api_contract --> n_versioning
n_api_contract --> n_stable_interfaces
n_api_contract --> n_interoperability
n_service_contract --> n_api_contract
n_data_contract --> n_interoperability
n_schema_contract --> n_data_contract
n_preconditions --> n_design_by_contract
n_postconditions --> n_invariants
n_backward_compatibility --> n_versioning
n_backward_compatibility --> n_stable_interfaces
n_versioning --> n_stable_interfaces
n_versioning --> n_backward_compatibility
n_protocol_compatibility --> n_versioning
n_protocol_compatibility --> n_interoperability
n_consumer_driven_contracts --> n_explicit_contracts
n_consumer_driven_contracts --> n_backward_compatibility
n_consumer_driven_contracts --> n_contract_first_design
```

### Design by Contract

- Kind: [principle](25-Ontology.Schema#kind-principle)
- Severity: recommended
- Scope: API, function, class, service
- Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Details

Requires
[Preconditions](21-Ontology.Principles#arch-preconditions), [Postconditions](21-Ontology.Principles#arch-postconditions), [Invariants](21-Ontology.Principles#arch-invariants)

Reinforces
[Correctness](21-Ontology.Principles#arch-correctness), [Predictability](21-Ontology.Principles#arch-predictability)

Enables
[Contract Testing](22-Ontology.Lexicon#lex-contract-testing), [Liskov Substitution Principle (LSP)](21-Ontology.Principles#arch-liskov-substitution)

In tension with
[Development Speed](22-Ontology.Lexicon#lex-development-speed)

Conflicts with
[Implicit Behavior](22-Ontology.Lexicon#lex-implicit-behavior)

Referenced by
[Preconditions](21-Ontology.Principles#arch-preconditions), [Correctness](21-Ontology.Principles#arch-correctness)

Tensions
[Design by Contract Development Speed](25-Ontology.Schema#tension-design-by-contract-development-speed)

Violated by
undocumented assumptions, unchecked inputs

Detected by
missing assertions, missing validation, vague public APIs

Measured by
contract coverage

Refactored by
Add Preconditions, Add Postconditions, Add Invariants

Enforced by
assertions, contract tests, [static analysis](24-Ontology.Reasoning#reason-technique-static-analysis)

Before

```typescript
function divideFoo(total: number, count: number) {
  return total / count;
}
```

After

```typescript
function divideFoo(total: number, count: number): number {
  if (!Number.isFinite(total)) throw new Error("pre: total must be finite");
  if (!Number.isInteger(count) || count <= 0)
    throw new Error("pre: count must be positive");
  const result = total / count;
  if (!Number.isFinite(result)) throw new Error("post: result must be finite");
  return result;
}
```

### Explicit Contracts

- Kind: [principle](25-Ontology.Schema#kind-principle)
- Severity: mandatory
- Scope: API, service, data, protocol
- Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Details

Requires
[Stable Interfaces](21-Ontology.Principles#arch-stable-interfaces), [Type Safety](21-Ontology.Principles#arch-type-safety)

Reinforces
[Predictability](21-Ontology.Principles#arch-predictability), [Interoperability](21-Ontology.Principles#arch-interoperability)

Enables
[Contract-First Design](21-Ontology.Principles#arch-contract-first-design)

In tension with
[Rapid Prototyping](22-Ontology.Lexicon#lex-rapid-prototyping)

Conflicts with
[Implicit Payloads](22-Ontology.Lexicon#lex-implicit-payloads), [Implicit Contract](21-Ontology.Principles#arch-implicit-contract)

Referenced by
[Contract-First Design](21-Ontology.Principles#arch-contract-first-design), [Consumer-Driven Contracts](21-Ontology.Principles#arch-consumer-driven-contracts), [Predictability](21-Ontology.Principles#arch-predictability), [Service Autonomy](21-Ontology.Principles#arch-service-autonomy)

Tensions
[Explicit Contracts Rapid Prototyping](25-Ontology.Schema#tension-explicit-contracts-rapid-prototyping)

Violated by
untyped boundaries, undocumented payloads

Detected by
public methods without DTO/schema, dynamic maps at boundaries

Measured by
boundary contract coverage

Refactored by
Add DTO, Add Schema, Add Interface

Enforced by
[schema validation](21-Ontology.Principles#arch-schema-validation), API linting

Before

```typescript
function saveFoo(foo: any): any {
  return fooStore.save(foo);
}
```

After

```typescript
interface SaveFoo {
  execute(
    input: Readonly<{ id: FooId; name: string }>,
  ): Promise<{ saved: true; version: number }>;
}
const saveFoo: SaveFoo = { execute: (input) => fooStore.save(input) };
```

### Stable Interfaces

- Kind: [quality-attribute](25-Ontology.Schema#kind-quality-attribute)
- Severity: mandatory
- Scope: API, module, service
- Aliases: Stable Interface
- Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Details

Requires
[Versioning](21-Ontology.Principles#arch-versioning), [Backward Compatibility](21-Ontology.Principles#arch-backward-compatibility)

Reinforces
[Low Coupling](21-Ontology.Principles#arch-low-coupling), [Replaceability](21-Ontology.Principles#arch-replaceability)

Enables
[Independent Consumers](22-Ontology.Lexicon#lex-independent-consumers)

In tension with
[Evolution Speed](22-Ontology.Lexicon#lex-evolution-speed)

Conflicts with
[Breaking Changes](22-Ontology.Lexicon#lex-breaking-changes)

Referenced by
[Explicit Contracts](21-Ontology.Principles#arch-explicit-contracts), [Interface-Based Design](21-Ontology.Principles#arch-interface-based-design), [API Contract](21-Ontology.Principles#arch-api-contract), [Backward Compatibility](21-Ontology.Principles#arch-backward-compatibility), [Versioning](21-Ontology.Principles#arch-versioning), [Low Coupling](21-Ontology.Principles#arch-low-coupling), [Encapsulation](21-Ontology.Principles#arch-encapsulation), [Composability](21-Ontology.Principles#arch-composability), [Replaceability](21-Ontology.Principles#arch-replaceability), [Explicit Boundaries](21-Ontology.Principles#arch-explicit-boundaries), [Plugin Architecture](21-Ontology.Principles#arch-plugin-architecture), [Extension Points](21-Ontology.Principles#arch-extension-points), [Runtime Extensibility](21-Ontology.Principles#arch-runtime-extensibility), [Principle of Least Surprise](21-Ontology.Principles#arch-principle-of-least-surprise), [Dependency Inversion Principle (DIP)](21-Ontology.Principles#arch-dependency-inversion)

Tensions
[Stable Interfaces Evolution Speed](25-Ontology.Schema#tension-evolution-speed-stable-interfaces)

Violated by
signature churn, [schema drift](21-Ontology.Principles#arch-schema-drift)

Detected by
incompatible API diffs

Measured by
breaking-change frequency

Refactored by
Add Version, Add Adapter, Deprecate Gradually

Enforced by
API diff checks, contract tests

Before

```typescript
class FooService {
  createFoo(name: string, tags: string[], notify: boolean, source: string) {}
}
```

After

```typescript
type CreateFooRequest = Readonly<{
  name: string;
  tags: readonly string[];
  extensions: Readonly<Record<string, unknown>>;
}>;
interface FooService {
  create(request: CreateFooRequest): Promise<FooId>;
}
```

### Interface-Based Design

- Kind: [principle](25-Ontology.Schema#kind-principle)
- Severity: recommended
- Scope: class, module, service
- Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Details

Requires
[Abstraction](21-Ontology.Principles#arch-abstraction), [Stable Interfaces](21-Ontology.Principles#arch-stable-interfaces)

Reinforces
[Dependency Inversion Principle (DIP)](21-Ontology.Principles#arch-dependency-inversion), [Testability](21-Ontology.Principles#arch-testability)

Enables
[Dependency Injection](21-Ontology.Principles#arch-dependency-injection), [Adapter Pattern](21-Ontology.Principles#arch-adapter-pattern)

In tension with
[Interface Overuse](22-Ontology.Lexicon#lex-interface-overuse)

Conflicts with
[Concrete Coupling](21-Ontology.Principles#arch-concrete-coupling)

Referenced by
[Composition Over Inheritance](21-Ontology.Principles#arch-composition-over-inheritance)

Tensions
[Interface-Based Design Interface Overuse](25-Ontology.Schema#tension-interface-based-design-interface-overuse)

Violated by
direct dependency on implementations

Detected by
concrete constructor dependencies

Measured by
interface-to-implementation boundary ratio

Refactored by
Extract Interface, Inject Dependency

Enforced by
dependency rules

Before

```typescript
function processFoo(store: SqlFooStore, foo: Foo) {
  return store.insert(foo);
}
```

After

```typescript
interface FooWriter {
  save(foo: Foo): Promise<void>;
}
function processFoo(store: FooWriter, foo: Foo) {
  return store.save(foo);
}
```

### Contract-First Design

- Kind: [principle](25-Ontology.Schema#kind-principle)
- Severity: recommended
- Scope: API, service, integration
- Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Details

Requires
[Explicit Contracts](21-Ontology.Principles#arch-explicit-contracts), [Schema Contract](21-Ontology.Principles#arch-schema-contract)

Reinforces
[Interoperability](21-Ontology.Principles#arch-interoperability), [Backward Compatibility](21-Ontology.Principles#arch-backward-compatibility)

Enables
[Consumer-Driven Development](22-Ontology.Lexicon#lex-consumer-driven-development)

In tension with
[Iteration Speed](22-Ontology.Lexicon#lex-iteration-speed)

Conflicts with
[Implementation-First Integration](22-Ontology.Lexicon#lex-implementation-first-integration)

Referenced by
[Explicit Contracts](21-Ontology.Principles#arch-explicit-contracts), [Consumer-Driven Contracts](21-Ontology.Principles#arch-consumer-driven-contracts)

Tensions
[Contract-First Design Iteration Speed](25-Ontology.Schema#tension-contract-first-design-iteration-speed)

Violated by
generated contracts from unstable implementation

Detected by
absent contract before implementation

Measured by
contract-first coverage

Refactored by
Define Contract, Generate Stubs, Add Contract Tests

Enforced by
CI contract gates

Before

```typescript
app.post("/foo", async (request) => fooStore.save(await request.json()));
```

After

```typescript
type CreateFooRequest = { name: string };
type CreateFooResponse = { id: FooId; version: 1 };
interface CreateFooContract {
  request: CreateFooRequest;
  response: CreateFooResponse;
}
app.post("/foo", implement<CreateFooContract>(createFoo));
```

### API Contract

- Kind: [constraint](25-Ontology.Schema#kind-constraint)
- Severity: mandatory
- Scope: API, service boundary
- Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Details

Requires
[Schema](22-Ontology.Lexicon#lex-schema), [Versioning](21-Ontology.Principles#arch-versioning), [Stable Interfaces](21-Ontology.Principles#arch-stable-interfaces)

Reinforces
[Interoperability](21-Ontology.Principles#arch-interoperability), [Predictability](21-Ontology.Principles#arch-predictability)

Enables
[Client Compatibility](22-Ontology.Lexicon#lex-client-compatibility)

In tension with
[Evolution](22-Ontology.Lexicon#lex-evolution)

Conflicts with
[Breaking API Change](22-Ontology.Lexicon#lex-breaking-api-change)

Referenced by
[Service Contract](21-Ontology.Principles#arch-service-contract), [Self-Describing API](21-Ontology.Principles#arch-self-describing-api)

Tensions
[API Contract Evolution](25-Ontology.Schema#tension-api-contract-evolution)

Violated by
undocumented endpoints, inconsistent status/error formats

Detected by
OpenAPI drift, missing endpoint schemas

Measured by
contract coverage, breaking diff count

Refactored by
Add OpenAPI, Normalize Responses, Version API

Enforced by
OpenAPI linting, contract tests

Before

```typescript
app.get("/foo/:id", async (request) => fooStore.find(request.params.id));
```

After

```typescript
const getFooApi = endpoint({
  method: "GET",
  path: "/v1/foo/{id}",
  request: FooIdSchema,
  response: FooResponseSchema,
  errors: ["FOO_NOT_FOUND"] as const,
});
```

### Service Contract

- Kind: [constraint](25-Ontology.Schema#kind-constraint)
- Severity: mandatory
- Scope: service, integration
- Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Details

Requires
[API Contract](21-Ontology.Principles#arch-api-contract), [Semantic Contract](22-Ontology.Lexicon#lex-semantic-contract)

Reinforces
[Service Autonomy](21-Ontology.Principles#arch-service-autonomy), [Compatibility](22-Ontology.Lexicon#lex-compatibility)

Enables
[Independent Deployment](22-Ontology.Lexicon#lex-independent-deployment)

In tension with
[Distributed Evolution](22-Ontology.Lexicon#lex-distributed-evolution)

Conflicts with
[Hidden Service Coupling](22-Ontology.Lexicon#lex-hidden-service-coupling)

Referenced by
[Service-Oriented Architecture](21-Ontology.Principles#arch-service-oriented-architecture)

Tensions
[Service Contract Distributed Evolution](25-Ontology.Schema#tension-distributed-evolution-service-contract)

Violated by
undocumented side effects, unstable service behavior

Detected by
consumer failures after service changes

Measured by
consumer contract pass rate

Refactored by
Add Consumer Contract, Define SLA, Version Service

Enforced by
contract tests, deployment gates

Before

```typescript
class FooClient {
  create(body: any) {
    return http.post("/foo", body);
  }
}
```

After

```typescript
interface FooServiceContract {
  create(input: CreateFoo): Promise<Result<FooCreated, FooError>>;
}
class FooClient implements FooServiceContract {
  create(input: CreateFoo) {
    return transport.call("Foo.Create", input);
  }
}
```

### Data Contract

- Kind: [constraint](25-Ontology.Schema#kind-constraint)
- Severity: mandatory
- Scope: data, message, persistence, integration
- Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Details

Requires
[Schema](22-Ontology.Lexicon#lex-schema), [Type Safety](21-Ontology.Principles#arch-type-safety), [Semantic Consistency](21-Ontology.Principles#arch-semantic-consistency)

Reinforces
[Interoperability](21-Ontology.Principles#arch-interoperability), [Data Quality](22-Ontology.Lexicon#lex-data-quality)

Enables
[Schema Evolution](22-Ontology.Lexicon#lex-schema-evolution)

In tension with
[Flexible Ingestion](22-Ontology.Lexicon#lex-flexible-ingestion)

Conflicts with
[Schema Drift](21-Ontology.Principles#arch-schema-drift)

Referenced by
[Schema Contract](21-Ontology.Principles#arch-schema-contract), [Schema Validation](21-Ontology.Principles#arch-schema-validation), [Canonical Data Model](21-Ontology.Principles#arch-canonical-data-model)

Tensions
[Data Contract Flexible Ingestion](25-Ontology.Schema#tension-data-contract-flexible-ingestion)

Violated by
untyped maps, implicit fields, undocumented nullability

Detected by
data validation failures, schema mismatch

Measured by
schema conformance rate

Refactored by
Add DTO, Add Schema, Normalize Field Semantics

Enforced by
schema registry, validation gates

Before

```typescript
type FooMessage = Record<string, unknown>;
queue.publish("foo", payload);
```

After

```typescript
type FooMessageV1 = Readonly<{
  type: "FooCreated";
  version: 1;
  fooId: FooId;
  name: string;
}>;
queue.publish<FooMessageV1>("foo.created.v1", message);
```

### Schema Contract

- Kind: [constraint](25-Ontology.Schema#kind-constraint)
- Severity: mandatory
- Scope: data, API, message
- Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Details

Requires
[Canonical Schema](21-Ontology.Principles#arch-canonical-schema), [Schema Validation](21-Ontology.Principles#arch-schema-validation)

Reinforces
[Data Contract](21-Ontology.Principles#arch-data-contract), [Compatibility](22-Ontology.Lexicon#lex-compatibility)

Enables
[Automated Validation](22-Ontology.Lexicon#lex-automated-validation)

In tension with
[Schema Flexibility](22-Ontology.Lexicon#lex-schema-flexibility)

Conflicts with
[Ad-Hoc Payloads](22-Ontology.Lexicon#lex-ad-hoc-payloads)

Referenced by
[Contract-First Design](21-Ontology.Principles#arch-contract-first-design), [Schema Validation](21-Ontology.Principles#arch-schema-validation), [Canonical Schema](21-Ontology.Principles#arch-canonical-schema)

Tensions
[Schema Contract Schema Flexibility](25-Ontology.Schema#tension-schema-contract-schema-flexibility)

Violated by
unvalidated payloads, undocumented field changes

Detected by
schema diff failures

Measured by
schema validation coverage

Refactored by
Add JSON Schema, Protobuf, Avro, OpenAPI

Enforced by
schema registry, CI schema checks

Before

```typescript
const foo = JSON.parse(raw) as Foo;
```

After

```typescript
const FooSchema = object({ id: string(), count: integer() });
const foo: Foo = FooSchema.parse(JSON.parse(raw));
```

### Semantic Contracts

- Kind: [constraint](25-Ontology.Schema#kind-constraint)
- Severity: mandatory
- Scope: domain, API, data
- Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Details

Requires
[Ubiquitous Language](21-Ontology.Principles#arch-ubiquitous-language), [Domain Model](21-Ontology.Principles#arch-domain-model)

Reinforces
[Semantic Consistency](21-Ontology.Principles#arch-semantic-consistency), [Correctness](21-Ontology.Principles#arch-correctness)

Enables
[Reliable Integration](22-Ontology.Lexicon#lex-reliable-integration)

In tension with
[Cross-Domain Translation](22-Ontology.Lexicon#lex-cross-domain-translation)

Conflicts with
[Ambiguous Naming](22-Ontology.Lexicon#lex-ambiguous-naming)

Referenced by
[Domain Model](21-Ontology.Principles#arch-domain-model), [Semantic Consistency](21-Ontology.Principles#arch-semantic-consistency), [Ubiquitous Language](21-Ontology.Principles#arch-ubiquitous-language)

Tensions
[Semantic Contracts Cross-Domain Translation](25-Ontology.Schema#tension-cross-domain-translation-semantic-contracts)

Violated by
same term with different meanings

Detected by
conflicting field meanings, overloaded names

Measured by
semantic conflict count

Refactored by
Rename, Introduce Bounded Context, Add Anti-Corruption Layer

Enforced by
domain glossary, contract review

Before

```typescript
function reserveFoo(count: number) {
  return fooStore.decrement(count);
}
```

After

```typescript
type PositiveCount = number & { readonly __brand: "PositiveCount" };
function reserveFoo(count: PositiveCount): Promise<{ reserved: true }> {
  return fooInventory.reserveExactly(count);
}
```

### Preconditions

- Kind: [constraint](25-Ontology.Schema#kind-constraint)
- Severity: mandatory
- Scope: function, method, API
- Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Details

Requires
[Input Validation](21-Ontology.Principles#arch-input-validation)

Reinforces
[Design by Contract](21-Ontology.Principles#arch-design-by-contract), [Fail Fast](21-Ontology.Principles#arch-fail-fast)

Enables
[Correctness](21-Ontology.Principles#arch-correctness)

In tension with
[Permissive APIs](22-Ontology.Lexicon#lex-permissive-apis)

Conflicts with
[Implicit Assumptions](22-Ontology.Lexicon#lex-implicit-assumptions)

Referenced by
[Design by Contract](21-Ontology.Principles#arch-design-by-contract), [Fail Fast](21-Ontology.Principles#arch-fail-fast), [Liskov Substitution Principle (LSP)](21-Ontology.Principles#arch-liskov-substitution)

Tensions
[Preconditions Permissive APIs](25-Ontology.Schema#tension-permissive-apis-preconditions)

Violated by
accepting invalid state/input

Detected by
missing validation before state transition

Measured by
invalid-input handling coverage

Refactored by
Add Guard Clause, Add Validator

Enforced by
[validation rules](22-Ontology.Lexicon#lex-validation-rules), [static analysis](24-Ontology.Reasoning#reason-technique-static-analysis)

Before

```typescript
function renameFoo(foo: Foo, name: string) {
  foo.name = name;
}
```

After

```typescript
function renameFoo(foo: Foo, name: string) {
  if (foo.status !== "active") throw new Error("pre: Foo must be active");
  if (name.trim().length === 0) throw new Error("pre: name required");
  foo.rename(name.trim());
}
```

### Postconditions

- Kind: [constraint](25-Ontology.Schema#kind-constraint)
- Severity: recommended
- Scope: function, method, transaction
- Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Details

Requires
[Result Validation](22-Ontology.Lexicon#lex-result-validation), [Invariants](21-Ontology.Principles#arch-invariants)

Reinforces
[Correctness](21-Ontology.Principles#arch-correctness), [Predictability](21-Ontology.Principles#arch-predictability)

Enables
[Testability](21-Ontology.Principles#arch-testability)

In tension with
[Runtime Cost](22-Ontology.Lexicon#lex-runtime-cost)

Conflicts with
[Undefined Results](22-Ontology.Lexicon#lex-undefined-results)

Referenced by
[Design by Contract](21-Ontology.Principles#arch-design-by-contract), [Liskov Substitution Principle (LSP)](21-Ontology.Principles#arch-liskov-substitution)

Tensions
[Postconditions Runtime Cost](25-Ontology.Schema#tension-postconditions-runtime-cost)

Violated by
returning invalid output state

Detected by
missing assertions on results

Measured by
property test coverage

Refactored by
Add Assertions, Add Result Type, Add Contract Tests

Enforced by
property tests, invariant checks

Before

```typescript
async function createFoo(foo: Foo) {
  return fooStore.save(foo);
}
```

After

```typescript
async function createFoo(foo: Foo): Promise<FooId> {
  await fooStore.save(foo);
  const saved = await fooStore.find(foo.id);
  if (!saved) throw new Error("post: Foo must be persisted");
  return saved.id;
}
```

### Invariants

- Kind: [constraint](25-Ontology.Schema#kind-constraint)
- Severity: mandatory
- Scope: entity, aggregate, module, system
- Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Details

Requires
[Encapsulation](21-Ontology.Principles#arch-encapsulation), [Validation](21-Ontology.Principles#arch-validation)

Reinforces
[Correctness](21-Ontology.Principles#arch-correctness), [Consistency](21-Ontology.Principles#arch-consistency)

Enables
[Safe Refactoring](22-Ontology.Lexicon#lex-safe-refactoring)

In tension with
[Flexibility](22-Ontology.Lexicon#lex-flexibility)

Conflicts with
[External State Mutation](22-Ontology.Lexicon#lex-external-state-mutation)

Referenced by
[Design by Contract](21-Ontology.Principles#arch-design-by-contract), [Postconditions](21-Ontology.Principles#arch-postconditions), [Domain Model](21-Ontology.Principles#arch-domain-model), [Aggregate](21-Ontology.Principles#arch-aggregate), [Liskov Substitution Principle (LSP)](21-Ontology.Principles#arch-liskov-substitution), [Consistency](21-Ontology.Principles#arch-consistency)

Tensions
[Invariants Flexibility](25-Ontology.Schema#tension-flexibility-invariants)

Violated by
invalid domain states, broken aggregate rules

Detected by
mutable public state, missing invariant checks

Measured by
invariant test coverage

Refactored by
Encapsulate State, Add Factory, Add Validation

Enforced by
domain tests, constructors, type system

Before

```typescript
class FooAccount {
  balance = 0;
  withdraw(amount: number) {
    this.balance -= amount;
  }
}
```

After

```typescript
class FooAccount {
  #balance = 0;
  withdraw(amount: number) {
    if (amount <= 0 || amount > this.#balance)
      throw new Error("invariant: balance >= 0");
    this.#balance -= amount;
  }
}
```

### Backward Compatibility

- Kind: [constraint](25-Ontology.Schema#kind-constraint)
- Severity: mandatory
- Scope: API, schema, protocol
- Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Details

Requires
[Versioning](21-Ontology.Principles#arch-versioning), [Stable Interfaces](21-Ontology.Principles#arch-stable-interfaces)

Reinforces
[Consumer Safety](22-Ontology.Lexicon#lex-consumer-safety)

Enables
[Incremental Deployment](22-Ontology.Lexicon#lex-incremental-deployment)

In tension with
[Cleanup / Simplification](22-Ontology.Lexicon#lex-cleanup-simplification)

Conflicts with
[Breaking Change](22-Ontology.Lexicon#lex-breaking-change)

Referenced by
[Stable Interfaces](21-Ontology.Principles#arch-stable-interfaces), [Contract-First Design](21-Ontology.Principles#arch-contract-first-design), [Versioning](21-Ontology.Principles#arch-versioning), [Consumer-Driven Contracts](21-Ontology.Principles#arch-consumer-driven-contracts)

Tensions
[Backward Compatibility Cleanup / Simplification](25-Ontology.Schema#tension-backward-compatibility-cleanup-simplification)

Violated by
removing fields, changing semantics, narrowing types

Detected by
API/schema diff

Measured by
breaking-change count

Refactored by
Add Version, Deprecate, Add Adapter

Enforced by
compatibility tests, API diff gates

Before

```typescript
app.get("/foo", () => ({ label: "Foo", tags: [] }));
```

After

```typescript
app.get("/v1/foo", () => ({ name: "Foo" }));
app.get("/v2/foo", () => ({ label: "Foo", tags: [] }));
```

### Forward Compatibility

- Kind: [constraint](25-Ontology.Schema#kind-constraint)
- Severity: recommended
- Scope: API, schema, protocol
- Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Details

Requires
[Extensible Schema](22-Ontology.Lexicon#lex-extensible-schema), [Unknown Field Handling](22-Ontology.Lexicon#lex-unknown-field-handling)

Reinforces
[Evolutionary Architecture](21-Ontology.Principles#arch-evolutionary-architecture)

Enables
[Rolling Upgrades](22-Ontology.Lexicon#lex-rolling-upgrades)

In tension with
[Strong Validation](22-Ontology.Lexicon#lex-strong-validation)

Conflicts with
[Strict Fragile Parsers](22-Ontology.Lexicon#lex-strict-fragile-parsers)

Tensions
[Forward Compatibility Strong Validation](25-Ontology.Schema#tension-forward-compatibility-strong-validation)

Violated by
rejecting unknown safe fields

Detected by
parser failures on additive changes

Measured by
forward-compatibility test pass rate

Refactored by
Add Extension Points, Ignore Unknown Fields Safely

Enforced by
compatibility test matrix

Before

```typescript
function readFoo(input: { name: string }) {
  if (Object.keys(input).length !== 1) throw new Error("unknown field");
  return input.name;
}
```

After

```typescript
type FooEnvelope = { name: string; extensions?: Record<string, unknown> };
function readFoo(input: FooEnvelope) {
  return { name: input.name, extensions: input.extensions ?? {} };
}
```

### Versioning

- Kind: [mechanism](25-Ontology.Schema#kind-mechanism)
- Severity: mandatory
- Scope: API, schema, package, service
- Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Details

Requires
[Stable Interfaces](21-Ontology.Principles#arch-stable-interfaces), [Compatibility Policy](22-Ontology.Lexicon#lex-compatibility-policy)

Reinforces
[Backward Compatibility](21-Ontology.Principles#arch-backward-compatibility), [Governance](21-Ontology.Principles#arch-governance)

Enables
[Controlled Evolution](22-Ontology.Lexicon#lex-controlled-evolution)

In tension with
[Version Sprawl](22-Ontology.Lexicon#lex-version-sprawl)

Conflicts with
[Silent Breaking Changes](22-Ontology.Lexicon#lex-silent-breaking-changes)

Referenced by
[Stable Interfaces](21-Ontology.Principles#arch-stable-interfaces), [API Contract](21-Ontology.Principles#arch-api-contract), [Backward Compatibility](21-Ontology.Principles#arch-backward-compatibility), [Protocol Compatibility](21-Ontology.Principles#arch-protocol-compatibility), [Integration Events](21-Ontology.Principles#arch-integration-events)

Contracts
[Versioned Evolution Over Breaking Change](23-Ontology.Algorithms#algo-no-breaking-change)

Tensions
[Versioning Version Sprawl](25-Ontology.Schema#tension-version-sprawl-versioning)

Violated by
unversioned breaking changes

Detected by
incompatible diff without version bump

Measured by
version compliance, deprecation window

Refactored by
Add Semantic Versioning, Add API Version

Enforced by
release gates, API checks

Before

```typescript
queue.publish("foo.created", { id: foo.id, name: foo.name });
```

After

```typescript
queue.publish("foo.created.v2", {
  schemaVersion: 2,
  id: foo.id,
  label: foo.name,
});
```

### Protocol Compatibility

- Kind: [constraint](25-Ontology.Schema#kind-constraint)
- Severity: mandatory
- Scope: integration, network, message
- Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Details

Requires
[Protocol Contract](22-Ontology.Lexicon#lex-protocol-contract), [Versioning](21-Ontology.Principles#arch-versioning)

Reinforces
[Interoperability](21-Ontology.Principles#arch-interoperability)

Enables
[Multi-Client Integration](22-Ontology.Lexicon#lex-multi-client-integration)

In tension with
[Protocol Optimization](22-Ontology.Lexicon#lex-protocol-optimization)

Conflicts with
[Proprietary Drift](22-Ontology.Lexicon#lex-proprietary-drift)

Tensions
[Protocol Compatibility Protocol Optimization](25-Ontology.Schema#tension-protocol-compatibility-protocol-optimization)

Violated by
unsupported protocol changes

Detected by
protocol conformance failure

Measured by
conformance test pass rate

Refactored by
Add Adapter, Normalize Protocol

Enforced by
conformance tests

Before

```typescript
socket.send(JSON.stringify({ action: "save", foo }));
```

After

```typescript
type FooFrameV1 = { protocol: "foo/1"; type: "save"; payload: Foo };
socket.send(
  encodeFrame<FooFrameV1>({ protocol: "foo/1", type: "save", payload: foo }),
);
```

### Interoperability

- Kind: [quality-attribute](25-Ontology.Schema#kind-quality-attribute)
- Severity: mandatory
- Scope: API, data, protocol, system
- Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Details

Requires
[Contracts](22-Ontology.Lexicon#lex-contracts), [Standards](22-Ontology.Lexicon#lex-standards), [Compatibility](22-Ontology.Lexicon#lex-compatibility)

Reinforces
[Portability](21-Ontology.Principles#arch-portability), [Integration](22-Ontology.Lexicon#lex-integration)

Enables
[Cross-System Communication](22-Ontology.Lexicon#lex-cross-system-communication)

In tension with
[Domain-Specific Optimization](22-Ontology.Lexicon#lex-domain-specific-optimization)

Conflicts with
[Proprietary Coupling](22-Ontology.Lexicon#lex-proprietary-coupling)

Referenced by
[Standardization](21-Ontology.Principles#arch-standardization), [Explicit Contracts](21-Ontology.Principles#arch-explicit-contracts), [Contract-First Design](21-Ontology.Principles#arch-contract-first-design), [API Contract](21-Ontology.Principles#arch-api-contract), [Data Contract](21-Ontology.Principles#arch-data-contract), [Protocol Compatibility](21-Ontology.Principles#arch-protocol-compatibility), [Robustness Principle](21-Ontology.Principles#arch-robustness-principle), [Integration Events](21-Ontology.Principles#arch-integration-events), [Self-Describing API](21-Ontology.Principles#arch-self-describing-api), [Standards Compliance](21-Ontology.Principles#arch-standards-compliance), [Schema Validation](21-Ontology.Principles#arch-schema-validation), [Canonical Data Model](21-Ontology.Principles#arch-canonical-data-model), [Semantic Consistency](21-Ontology.Principles#arch-semantic-consistency), [Adapter Pattern](21-Ontology.Principles#arch-adapter-pattern)

Tensions
[Interoperability Domain-Specific Optimization](25-Ontology.Schema#tension-domain-specific-optimization-interoperability)

Violated by
incompatible formats, hidden assumptions

Detected by
integration test failures

Measured by
interoperability test coverage

Refactored by
Standardize Format, Add Adapter, Add Schema

Enforced by
contract tests, standards checks

Before

```typescript
fooClient.send(serializeWithPrivateFormat(foo));
```

After

```typescript
const payload: JsonFooV1 = toJsonFooV1(foo);
fooClient.send(JSON.stringify(payload), { contentType: "application/json" });
```

### Uniform Interface

- Kind: [constraint](25-Ontology.Schema#kind-constraint)
- Severity: recommended
- Scope: API, resource boundary
- Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Details

Requires
[Consistent Semantics](22-Ontology.Lexicon#lex-consistent-semantics), [Stable Contracts](22-Ontology.Lexicon#lex-stable-contracts)

Reinforces
[Principle of Least Surprise](21-Ontology.Principles#arch-principle-of-least-surprise)

Enables
[API Usability](22-Ontology.Lexicon#lex-api-usability)

In tension with
[Specialized Endpoints](22-Ontology.Lexicon#lex-specialized-endpoints)

Conflicts with
[Ad-Hoc Endpoints](22-Ontology.Lexicon#lex-ad-hoc-endpoints), [Chatty Interface](21-Ontology.Principles#arch-chatty-interface)

Referenced by
[Composite Pattern](21-Ontology.Principles#arch-composite-pattern)

Tensions
[Uniform Interface Specialized Endpoints](25-Ontology.Schema#tension-specialized-endpoints-uniform-interface)

Violated by
inconsistent verbs, response shapes, error formats

Detected by
API lint violations

Measured by
endpoint consistency score

Refactored by
Normalize API, Standardize Error Model

Enforced by
API style guide, OpenAPI linting

Before

```typescript
fooApi.createFoo(foo);
barApi.post("/bar", bar);
bazApi.execute("DELETE_BAZ", baz.id);
```

After

```typescript
resourceClient.post("/foos", foo);
resourceClient.post("/bars", bar);
resourceClient.delete(`/bazes/${baz.id}`);
```

### Consumer-Driven Contracts

- Kind: [constraint](25-Ontology.Schema#kind-constraint)
- Severity: recommended
- Scope: API, service, integration
- Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Details

Requires
[Explicit Contracts](21-Ontology.Principles#arch-explicit-contracts)

Reinforces
[Backward Compatibility](21-Ontology.Principles#arch-backward-compatibility), [Contract-First Design](21-Ontology.Principles#arch-contract-first-design)

Enables
[Provider Change Safety](22-Ontology.Lexicon#lex-provider-change-safety), [Consumer-Verified Compatibility](22-Ontology.Lexicon#lex-consumer-verified-compatibility)

In tension with
[Provider Autonomy](22-Ontology.Lexicon#lex-provider-autonomy)

Conflicts with
[Unversioned Breaking Change](21-Ontology.Principles#arch-unversioned-breaking-change)

Tensions
[Consumer-Driven Contracts Provider Autonomy](25-Ontology.Schema#tension-consumer-driven-contracts-provider-autonomy)

Violated by
providers changing responses with no consumer expectation check

Detected by
integration breaks discovered only in production

Measured by
consumer-break incident rate

Refactored by
Introduce Consumer-Driven Contract tests

Enforced by
contract test gate

Before

```typescript
fooProvider.deploy(newFooApi);
```

After

```typescript
const expectations = collectContractsFrom(["bar-service", "baz-service"]);
const result = verifyProvider(newFooApi, expectations);
if (!result.satisfied) throw new BrokenConsumerContractError(result.violations);
fooProvider.deploy(newFooApi);
```

## Control / Coordination / Centralization

Every principle in this category is listed as a record. Each record carries its kind, its severity, the scopes it applies at and the layer it lives in, then the edge relations that join it to other records, the records that point back at it, the contracts that answer to it and the tensions it takes part in. The descriptors say how it is violated, detected, measured, repaired and enforced. Where the record carries one, an exemplar shows the shape before and after the principle is applied.

Relations diagram

The relations inside this category.

```mermaid
flowchart LR
n_control_plane["Control Plane"]
n_orchestration["Orchestration"]
n_centralized_configuration["Centralized Configuration"]
n_centralized_authentication["Centralized Authentication"]
n_centralized_logging["Centralized Logging"]
n_decentralization["Decentralization"]
n_leader_election["Leader Election"]
n_consensus["Consensus"]
n_choreography["Choreography"]
n_control_plane --> n_orchestration
n_orchestration --> n_control_plane
n_leader_election --> n_consensus
n_leader_election --> n_control_plane
n_choreography --> n_decentralization
```

### Control Plane

- Kind: [artifact](25-Ontology.Schema#kind-artifact)
- Severity: contextual
- Scope: platform, infrastructure, distributed system
- Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Details

Requires
[Management API](22-Ontology.Lexicon#lex-management-api), [Policy](22-Ontology.Lexicon#lex-policy)

Reinforces
[Governance](21-Ontology.Principles#arch-governance), [Orchestration](21-Ontology.Principles#arch-orchestration)

Enables
[Centralized Control of Distributed Runtime](22-Ontology.Lexicon#lex-centralized-control-of-distributed-runtime)

In tension with
[Availability](22-Ontology.Lexicon#lex-availability)

Conflicts with
[Fully Decentralized Control](22-Ontology.Lexicon#lex-fully-decentralized-control)

Referenced by
[Orchestration](21-Ontology.Principles#arch-orchestration), [Leader Election](21-Ontology.Principles#arch-leader-election)

Contracts
[Control Plane](23-Ontology.Algorithms#algo-control-plane)

Tensions
[Control Plane Availability](25-Ontology.Schema#tension-availability-control-plane)

Violated by
unmanaged distributed configuration/control

Detected by
manual node/service control

Measured by
control coverage, control-plane availability

Refactored by
Add Control Plane, Externalize Policy

Enforced by
platform architecture

Before

```typescript
for (const node of fooNodes) {
  node.configure({ retries: 3, timeoutMs: 500 });
}
```

After

```typescript
controlPlane.apply("foo-service", {
  retries: 3,
  timeoutMs: 500,
  rollout: "progressive",
});
```

### Orchestration

- Kind: [mechanism](25-Ontology.Schema#kind-mechanism)
- Severity: contextual
- Scope: workflow, deployment, services
- Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Details

Requires
[Coordinator](22-Ontology.Lexicon#lex-coordinator)

Reinforces
[Control Plane](21-Ontology.Principles#arch-control-plane), [Saga](22-Ontology.Lexicon#lex-saga)

Enables
[Ordered Multi-Step Execution](22-Ontology.Lexicon#lex-ordered-multi-step-execution)

In tension with
[Centralized Coordinator Coupling](22-Ontology.Lexicon#lex-centralized-coordinator-coupling)

Conflicts with
[Pure Choreography](22-Ontology.Lexicon#lex-pure-choreography)

Referenced by
[Control Plane](21-Ontology.Principles#arch-control-plane)

Tensions
[Orchestration Centralized Coordinator Coupling](25-Ontology.Schema#tension-centralized-coordinator-coupling-orchestration)

Violated by
implicit fragile workflow spread across services

Detected by
unclear workflow ownership

Measured by
workflow observability/completion

Refactored by
Add Orchestrator, Define Workflow

Enforced by
workflow tests

Before

```typescript
await fooService.create(foo);
await barService.create(bar);
await bazService.create(baz);
```

After

```typescript
await orchestrator.run("CreateFooFlow", {
  steps: [
    step("foo", () => fooService.create(foo)),
    step("bar", () => barService.create(bar)),
    step("baz", () => bazService.create(baz)),
  ],
});
```

### Centralized Configuration

- Kind: [pattern](25-Ontology.Schema#kind-pattern)
- Severity: contextual
- Scope: service, platform, runtime
- Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Details

Requires
[Config Store](22-Ontology.Lexicon#lex-config-store), [Access Control](21-Ontology.Principles#arch-access-control)

Reinforces
[Governance](21-Ontology.Principles#arch-governance), [Consistency](21-Ontology.Principles#arch-consistency)

Enables
[Unified Config Management](22-Ontology.Lexicon#lex-unified-config-management)

In tension with
[Central Dependency Risk](22-Ontology.Lexicon#lex-central-dependency-risk)

Conflicts with
[Scattered Configuration](22-Ontology.Lexicon#lex-scattered-configuration)

Tensions
[Centralized Configuration Central Dependency Risk](25-Ontology.Schema#tension-central-dependency-risk-centralized-configuration)

Violated by
duplicated divergent configs

Detected by
config drift

Measured by
config drift count

Refactored by
Move to Central Config, Add Schema

Enforced by
config policy

Before

```typescript
const fooConfig = loadLocalFooConfig();
const barConfig = loadLocalBarConfig();
const bazConfig = loadLocalBazConfig();
```

After

```typescript
const config = await configService.readVersioned("platform/v3");
fooApp.apply(config.foo);
barApp.apply(config.bar);
bazApp.apply(config.baz);
```

### Centralized Authentication

- Kind: [pattern](25-Ontology.Schema#kind-pattern)
- Severity: recommended
- Scope: identity, system
- Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Details

Requires
[Identity Provider](22-Ontology.Lexicon#lex-identity-provider)

Reinforces
[Security](22-Ontology.Lexicon#lex-security), [Governance](21-Ontology.Principles#arch-governance)

Enables
[Unified Identity](22-Ontology.Lexicon#lex-unified-identity)

In tension with
[Identity Provider Availability](22-Ontology.Lexicon#lex-identity-provider-availability)

Conflicts with
[Scattered Auth Implementations](22-Ontology.Lexicon#lex-scattered-auth-implementations)

Tensions
[Centralized Authentication Identity Provider Availability](25-Ontology.Schema#tension-centralized-authentication-identity-provider-availability)

Violated by
custom auth per service without federation

Detected by
duplicated credential stores

Measured by
auth centralization coverage

Refactored by
Introduce IdP, Federate Auth

Enforced by
[security policy](23-Ontology.Algorithms#algo-security-policy)

Before

```typescript
fooService.verifyToken(token);
barService.verifyToken(token);
bazService.verifyToken(token);
```

After

```typescript
const identity = await identityProvider.authenticate(token);
await fooService.handle({ identity });
await barService.handle({ identity });
await bazService.handle({ identity });
```

### Centralized Logging

- Kind: [pattern](25-Ontology.Schema#kind-pattern)
- Severity: recommended
- Scope: services, platform
- Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Details

Requires
[Log Aggregation](22-Ontology.Lexicon#lex-log-aggregation)

Reinforces
[Observability](21-Ontology.Principles#arch-observability), [Auditability](21-Ontology.Principles#arch-auditability)

Enables
[Cross-Service Analysis](22-Ontology.Lexicon#lex-cross-service-analysis)

In tension with
[Cost/Personal Data Exposure](22-Ontology.Lexicon#lex-cost-personal-data-exposure)

Conflicts with
[Local-Only Logs](22-Ontology.Lexicon#lex-local-only-logs)

Tensions
[Centralized Logging Cost/Personal Data Exposure](25-Ontology.Schema#tension-centralized-logging-cost-personal-data-exposure)

Violated by
logs only available per instance

Detected by
missing log shipping

Measured by
log ingestion coverage

Refactored by
Add Log Forwarder, Standardize Fields

Enforced by
observability policy

Before

```typescript
fooService.writeLocalLog(event);
barService.writeLocalLog(event);
bazService.writeLocalLog(event);
```

After

```typescript
const sink = new CentralLogSink();
fooService.useLogger(structuredLogger(sink));
barService.useLogger(structuredLogger(sink));
bazService.useLogger(structuredLogger(sink));
```

### Decentralization

- Kind: [principle](25-Ontology.Schema#kind-principle)
- Severity: contextual
- Scope: system, team, service
- Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Details

Requires
[Autonomy](21-Ontology.Principles#arch-autonomy), [Contracts](22-Ontology.Lexicon#lex-contracts)

Reinforces
[Microservices](21-Ontology.Principles#arch-microservices), [Resilience](21-Ontology.Principles#arch-resilience)

Enables
[Independent Ownership](22-Ontology.Lexicon#lex-independent-ownership)

In tension with
[Governance](21-Ontology.Principles#arch-governance), [Consistency](21-Ontology.Principles#arch-consistency)

Conflicts with
[Centralized Control](22-Ontology.Lexicon#lex-centralized-control)

Referenced by
[Choreography](21-Ontology.Principles#arch-choreography), [Autonomy](21-Ontology.Principles#arch-autonomy), [Single Source of Truth](21-Ontology.Principles#arch-single-source-of-truth)

Tensions
[Decentralization Governance](25-Ontology.Schema#tension-decentralization-governance), [Decentralization Consistency](25-Ontology.Schema#tension-consistency-decentralization)

Violated by
central bottleneck for independent decisions/runtime

Detected by
centralized team/service dependency

Measured by
decision/deployment dependency count

Refactored by
Delegate Ownership, Split Service/Control

Enforced by
ownership model

Before

```typescript
const coordinator = new GlobalFooCoordinator();
await coordinator.approveEveryFoo(foo);
```

After

```typescript
await fooNode.validate(foo);
await fooNode.commit(foo);
await fooNode.publish({ type: "FooCommitted", fooId: foo.id });
```

### Leader Election

- Kind: [mechanism](25-Ontology.Schema#kind-mechanism)
- Severity: mandatory for distributed systems
- Scope: distributed system, coordination, availability
- Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Details

Requires
[Consensus](21-Ontology.Principles#arch-consensus)

Reinforces
[Control Plane](21-Ontology.Principles#arch-control-plane), [Fault Tolerance](21-Ontology.Principles#arch-fault-tolerance)

Enables
[Single-Writer Coordination](22-Ontology.Lexicon#lex-single-writer-coordination), [Automatic Failover of Leadership](22-Ontology.Lexicon#lex-automatic-failover-of-leadership)

In tension with
[Availability](22-Ontology.Lexicon#lex-availability)

Conflicts with
[Split-Brain Coordination](22-Ontology.Lexicon#lex-split-brain-coordination)

Tensions
[Leader Election Availability](25-Ontology.Schema#tension-availability-leader-election)

Violated by
multiple nodes assuming the coordinator role at once

Detected by
concurrent leader actions / split-brain

Measured by
split-brain incident rate

Refactored by
Introduce Leader Election

Enforced by
distributed-systems review

Before

```typescript
if (process.env.IS_LEADER === "true") runFooScheduler();
```

After

```typescript
const lease = await fooCoordinator.acquireLeadership("foo-scheduler", {
  ttlMs: 10_000,
});
lease.onAcquired(() => runFooScheduler());
lease.onLost(() => stopFooScheduler());
```

### Consensus

- Kind: [mechanism](25-Ontology.Schema#kind-mechanism)
- Severity: mandatory for distributed systems
- Scope: distributed system, agreement, consistency
- Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Details

Requires
[Quorum](22-Ontology.Lexicon#lex-quorum)

Reinforces
[Consistency](21-Ontology.Principles#arch-consistency), [Fault Tolerance](21-Ontology.Principles#arch-fault-tolerance)

Enables
[Agreed Single Value Across Nodes](22-Ontology.Lexicon#lex-agreed-single-value-across-nodes)

In tension with
[Latency](21-Ontology.Principles#arch-latency), [Availability](22-Ontology.Lexicon#lex-availability)

Conflicts with
[Independent Node Decisions](22-Ontology.Lexicon#lex-independent-node-decisions)

Referenced by
[Total-Order Broadcast](21-Ontology.Principles#arch-total-order-broadcast), [Leader Election](21-Ontology.Principles#arch-leader-election)

Tensions
[Consensus Latency](25-Ontology.Schema#tension-consensus-latency), [Consensus Availability](25-Ontology.Schema#tension-availability-consensus)

Violated by
nodes committing values without quorum agreement

Detected by
divergent committed state across replicas

Measured by
agreement-violation rate

Refactored by
Adopt a Consensus Protocol

Enforced by
distributed-systems review

Before

```typescript
fooNodeA.setValue(value);
```

After

```typescript
const committed = await fooCluster.propose(value, {
  quorum: majority(fooNodes),
});
if (!committed.accepted) throw new NoQuorumError();
```

### Choreography

- Kind: [mechanism](25-Ontology.Schema#kind-mechanism)
- Severity: contextual
- Scope: distributed system, coordination, event
- Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Details

Requires
[Event-Driven Architecture](21-Ontology.Principles#arch-event-driven-architecture)

Reinforces
[Decentralization](21-Ontology.Principles#arch-decentralization), [Service Autonomy](21-Ontology.Principles#arch-service-autonomy)

Enables
[Central-Orchestrator-Free Coordination](22-Ontology.Lexicon#lex-central-orchestrator-free-coordination)

In tension with
[Traceability](21-Ontology.Principles#arch-traceability)

Conflicts with
[Central Orchestrator Bottleneck](22-Ontology.Lexicon#lex-central-orchestrator-bottleneck)

Tensions
[Choreography Traceability](25-Ontology.Schema#tension-choreography-traceability)

Violated by
one orchestrator commanding every step of a cross-service flow

Detected by
a central coordinator coupled to all participants

Measured by
orchestrator fan-out coupling

Refactored by
Coordinate via Choreographed Events

Enforced by
[architecture review](21-Ontology.Principles#arch-architecture-review)

Before

```typescript
await orchestrator.run("CreateFoo", [
  () => createFoo(foo),
  () => reserveBar(foo),
  () => notifyBaz(foo),
]);
```

After

```typescript
fooEvents.on("FooCreated", (event) => barService.reserve(event.fooId));
barEvents.on("BarReserved", (event) => bazService.notify(event.fooId));
```

## Core Modular Design

Every principle in this category is listed as a record. Each record carries its kind, its severity, the scopes it applies at and the layer it lives in, then the edge relations that join it to other records, the records that point back at it, the contracts that answer to it and the tensions it takes part in. The descriptors say how it is violated, detected, measured, repaired and enforced. Where the record carries one, an exemplar shows the shape before and after the principle is applied.

Relations diagram

The relations inside this category.

```mermaid
flowchart LR
n_single_responsibility["Single Responsibility Principle (SRP)"]
n_separation_of_concerns["Separation of Concerns"]
n_duplicate_code["Do Not Repeat Yourself (DRY)"]
n_high_cohesion["High Cohesion"]
n_low_coupling["Low Coupling"]
n_encapsulation["Encapsulation"]
n_information_hiding["Information Hiding"]
n_abstraction["Abstraction"]
n_modularity["Modularity"]
n_composability["Composability"]
n_composition_over_inheritance["Composition Over Inheritance"]
n_reusability["Reusability"]
n_replaceability["Replaceability"]
n_interchangeability["Interchangeability"]
n_independence["Independence"]
n_autonomy["Autonomy"]
n_single_responsibility --> n_high_cohesion
n_single_responsibility --> n_separation_of_concerns
n_single_responsibility --> n_modularity
n_single_responsibility --> n_replaceability
n_single_responsibility --> n_reusability
n_separation_of_concerns --> n_abstraction
n_separation_of_concerns --> n_single_responsibility
n_separation_of_concerns --> n_modularity
n_separation_of_concerns --> n_replaceability
n_duplicate_code --> n_abstraction
n_duplicate_code --> n_reusability
n_high_cohesion --> n_single_responsibility
n_high_cohesion --> n_modularity
n_high_cohesion --> n_encapsulation
n_high_cohesion --> n_replaceability
n_low_coupling --> n_abstraction
n_low_coupling --> n_modularity
n_low_coupling --> n_replaceability
n_encapsulation --> n_information_hiding
n_encapsulation --> n_abstraction
n_encapsulation --> n_low_coupling
n_information_hiding --> n_encapsulation
n_information_hiding --> n_low_coupling
n_information_hiding --> n_replaceability
n_abstraction --> n_low_coupling
n_abstraction --> n_replaceability
n_modularity --> n_high_cohesion
n_modularity --> n_low_coupling
n_modularity --> n_separation_of_concerns
n_modularity --> n_composability
n_modularity --> n_replaceability
n_composability --> n_low_coupling
n_composability --> n_modularity
n_composability --> n_reusability
n_composition_over_inheritance --> n_low_coupling
n_composition_over_inheritance --> n_replaceability
n_reusability --> n_abstraction
n_reusability --> n_duplicate_code
n_reusability --> n_composability
n_replaceability --> n_low_coupling
n_interchangeability --> n_replaceability
n_independence --> n_low_coupling
n_independence --> n_autonomy
n_autonomy --> n_independence
```

### Single Responsibility Principle (SRP)

- Kind: [principle](25-Ontology.Schema#kind-principle)
- Severity: mandatory
- Scope: class, module, service
- Aliases: SRP, Single Responsibility Principle (SRP)
- Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Details

Requires
[High Cohesion](21-Ontology.Principles#arch-high-cohesion), [Explicit Boundaries](21-Ontology.Principles#arch-explicit-boundaries)

Reinforces
[Separation of Concerns](21-Ontology.Principles#arch-separation-of-concerns), [Modularity](21-Ontology.Principles#arch-modularity), [Testability](21-Ontology.Principles#arch-testability)

Enables
[Replaceability](21-Ontology.Principles#arch-replaceability), [Reusability](21-Ontology.Principles#arch-reusability)

In tension with
[Excessive Fragmentation](22-Ontology.Lexicon#lex-excessive-fragmentation)

Conflicts with
[God Object](21-Ontology.Principles#arch-god-object), [Blob Class](22-Ontology.Lexicon#lex-blob-class), [Divergent Change](21-Ontology.Principles#arch-divergent-change)

Referenced by
[Command Pattern](21-Ontology.Principles#arch-command-pattern), [Chain of Responsibility Pattern](21-Ontology.Principles#arch-chain-of-responsibility-pattern), [Iterator Pattern](21-Ontology.Principles#arch-iterator-pattern), [Pipes and Filters](21-Ontology.Principles#arch-pipes-and-filters), [Separation of Concerns](21-Ontology.Principles#arch-separation-of-concerns), [High Cohesion](21-Ontology.Principles#arch-high-cohesion), [Domain Service](21-Ontology.Principles#arch-domain-service), [Interface Segregation Principle (ISP)](21-Ontology.Principles#arch-interface-segregation)

Tensions
[Single Responsibility Principle (SRP) Excessive Fragmentation](25-Ontology.Schema#tension-excessive-fragmentation-single-responsibility-principle-srp)

Violated by
Mixed Responsibilities, Multi-Reason Change

Detected by
high fan-in/fan-out, unrelated methods, unrelated dependencies

Measured by
cohesion score, responsibility count, change-coupling

Refactored by
Extract Class, Extract Module, Split Service, Move Method

Enforced by
architecture tests, package boundaries, [static analysis](24-Ontology.Reasoning#reason-technique-static-analysis)

Before

```typescript
class FooService {
  save(foo: Foo) {
    fooDb.insert(foo);
  }
  send(foo: Foo) {
    fooMail.send(foo);
  }
  report(foo: Foo) {
    return `${foo.id}:${foo.name}`;
  }
}
```

After

```typescript
class FooRepository {
  save(foo: Foo) {
    return fooDb.insert(foo);
  }
}
class FooNotifier {
  send(foo: Foo) {
    return fooMail.send(foo);
  }
}
class FooReporter {
  report(foo: Foo) {
    return `${foo.id}:${foo.name}`;
  }
}
```

### Separation of Concerns

- Kind: [principle](25-Ontology.Schema#kind-principle)
- Severity: mandatory
- Scope: module, package, component, system
- Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Details

Requires
[Explicit Boundaries](21-Ontology.Principles#arch-explicit-boundaries), [Abstraction](21-Ontology.Principles#arch-abstraction)

Reinforces
[Single Responsibility Principle (SRP)](21-Ontology.Principles#arch-single-responsibility), [Modularity](21-Ontology.Principles#arch-modularity), [Layered Architecture](21-Ontology.Principles#arch-layered-architecture)

Enables
[Maintainability](22-Ontology.Lexicon#lex-maintainability), [Replaceability](21-Ontology.Principles#arch-replaceability)

In tension with
[Over-Layering](22-Ontology.Lexicon#lex-over-layering)

Conflicts with
[Cross-Cutting Leakage](22-Ontology.Lexicon#lex-cross-cutting-leakage), [Mixed Layers](22-Ontology.Lexicon#lex-mixed-layers)

Referenced by
[Visitor Pattern](21-Ontology.Principles#arch-visitor-pattern), [Statecharts](21-Ontology.Principles#arch-statecharts), [Layered Architecture](21-Ontology.Principles#arch-layered-architecture), [Single Responsibility Principle (SRP)](21-Ontology.Principles#arch-single-responsibility), [Modularity](21-Ontology.Principles#arch-modularity), [One Concern Per File](21-Ontology.Principles#arch-one-concern-per-file)

Tensions
[Separation of Concerns Over-Layering](25-Ontology.Schema#tension-over-layering-separation-of-concerns)

Violated by
business logic in controllers, persistence logic in domain

Detected by
layer imports, mixed naming roles, cross-boundary logic

Measured by
dependency direction, layer purity, concern overlap

Refactored by
Extract Layer, Move Logic, Introduce Boundary

Enforced by
import rules, dependency graph checks

Before

```typescript
function handleFoo(request: Request) {
  const foo = JSON.parse(request.body);
  fooDb.insert(foo);
  return `<div>${foo.name}</div>`;
}
```

After

```typescript
function parseFoo(request: Request): Foo {
  return decodeFoo(request.body);
}
function saveFoo(foo: Foo) {
  return fooDb.insert(foo);
}
function renderFoo(foo: Foo) {
  return `<div>${foo.name}</div>`;
}
```

### Do Not Repeat Yourself (DRY)

- Kind: [principle](25-Ontology.Schema#kind-principle)
- Severity: mandatory
- Scope: function, module, domain
- Aliases: DRY
- Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Details

Requires
[Abstraction](21-Ontology.Principles#arch-abstraction), [Canonical Source](22-Ontology.Lexicon#lex-canonical-source)

Reinforces
[Single Source of Truth](21-Ontology.Principles#arch-single-source-of-truth), [Reusability](21-Ontology.Principles#arch-reusability)

Enables
[Consistency](21-Ontology.Principles#arch-consistency), [Maintainability](22-Ontology.Lexicon#lex-maintainability)

In tension with
[Locality of Behavior](22-Ontology.Lexicon#lex-locality-of-behavior), [Simplicity](22-Ontology.Lexicon#lex-simplicity)

Conflicts with
[Copy-Paste Programming](22-Ontology.Lexicon#lex-copy-paste-programming)

Referenced by
[Reusability](21-Ontology.Principles#arch-reusability), [Metaprogramming](21-Ontology.Principles#arch-metaprogramming), [Single Source of Truth](21-Ontology.Principles#arch-single-source-of-truth), [Normalization](21-Ontology.Principles#arch-normalization)

Tensions
[Do Not Repeat Yourself (DRY) Locality of Behavior](25-Ontology.Schema#tension-do-not-repeat-yourself-dry-locality-of-behavior), [Do Not Repeat Yourself (DRY) Simplicity](25-Ontology.Schema#tension-do-not-repeat-yourself-dry-simplicity)

Violated by
duplicated logic, duplicated constants, duplicated schemas

Detected by
clone detection, duplicated branches, repeated literals

Measured by
duplication percentage, clone count

Refactored by
Extract Function, Extract Module, Parameterize, Centralize Rule

Enforced by
clone analyzers, lint rules, review gates

Before

```typescript
function validateFoo(foo: Foo) {
  if (!foo.name || foo.name.length > 40) throw new Error("invalid name");
}
function validateBar(bar: Bar) {
  if (!bar.name || bar.name.length > 40) throw new Error("invalid name");
}
```

After

```typescript
function validateName(name: string) {
  if (!name || name.length > 40) throw new Error("invalid name");
}
function validateFoo(foo: Foo) {
  validateName(foo.name);
}
function validateBar(bar: Bar) {
  validateName(bar.name);
}
```

### High Cohesion

- Kind: [quality-attribute](25-Ontology.Schema#kind-quality-attribute)
- Severity: mandatory
- Scope: class, module, component
- Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Details

Requires
[Single Responsibility Principle (SRP)](21-Ontology.Principles#arch-single-responsibility), [Explicit Boundaries](21-Ontology.Principles#arch-explicit-boundaries)

Reinforces
[Modularity](21-Ontology.Principles#arch-modularity), [Encapsulation](21-Ontology.Principles#arch-encapsulation)

Enables
[Testability](21-Ontology.Principles#arch-testability), [Replaceability](21-Ontology.Principles#arch-replaceability)

In tension with
[Over-Specialization](22-Ontology.Lexicon#lex-over-specialization)

Conflicts with
[God Object](21-Ontology.Principles#arch-god-object), [Utility Dump](21-Ontology.Principles#arch-utility-dump), [Shotgun Surgery](21-Ontology.Principles#arch-shotgun-surgery)

Referenced by
[Single Responsibility Principle (SRP)](21-Ontology.Principles#arch-single-responsibility), [Modularity](21-Ontology.Principles#arch-modularity)

Tensions
[High Cohesion Over-Specialization](25-Ontology.Schema#tension-high-cohesion-over-specialization)

Violated by
unrelated methods, unrelated fields, unstable responsibility grouping

Detected by
low LCOM, scattered dependencies, unrelated public API

Measured by
cohesion metrics, change locality

Refactored by
Extract Class, Split Module, Move Method

Enforced by
module ownership, [architecture review](21-Ontology.Principles#arch-architecture-review)

Before

```typescript
class FooManager {
  saveFoo(foo: Foo) {
    return fooDb.insert(foo);
  }
  resizeImage(image: Image) {
    return image.resize(100, 100);
  }
  parseBar(raw: string) {
    return JSON.parse(raw) as Bar;
  }
}
```

After

```typescript
class FooRepository {
  save(foo: Foo) {
    return fooDb.insert(foo);
  }
  load(id: FooId) {
    return fooDb.find(id);
  }
  remove(id: FooId) {
    return fooDb.delete(id);
  }
}
class ImageResizer {
  resize(image: Image) {
    return image.resize(100, 100);
  }
}
class BarParser {
  parse(raw: string) {
    return JSON.parse(raw) as Bar;
  }
}
```

### Low Coupling

- Kind: [quality-attribute](25-Ontology.Schema#kind-quality-attribute)
- Severity: mandatory
- Scope: module, component, service
- Aliases: Loose Coupling
- Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Details

Requires
[Abstraction](21-Ontology.Principles#arch-abstraction), [Stable Interfaces](21-Ontology.Principles#arch-stable-interfaces)

Reinforces
[Modularity](21-Ontology.Principles#arch-modularity), [Replaceability](21-Ontology.Principles#arch-replaceability), [Portability](21-Ontology.Principles#arch-portability)

Enables
[Independent Deployment](22-Ontology.Lexicon#lex-independent-deployment), [Test Isolation](22-Ontology.Lexicon#lex-test-isolation)

In tension with
[Runtime Indirection](22-Ontology.Lexicon#lex-runtime-indirection)

Conflicts with
[Tight Coupling](22-Ontology.Lexicon#lex-tight-coupling), [Cyclic Dependencies](22-Ontology.Lexicon#lex-cyclic-dependencies), [Inappropriate Intimacy](21-Ontology.Principles#arch-inappropriate-intimacy), [Message Chain](21-Ontology.Principles#arch-message-chain)

Referenced by
[Mediator Pattern](21-Ontology.Principles#arch-mediator-pattern), [Service-Oriented Architecture](21-Ontology.Principles#arch-service-oriented-architecture), [Stable Interfaces](21-Ontology.Principles#arch-stable-interfaces), [Encapsulation](21-Ontology.Principles#arch-encapsulation), [Information Hiding](21-Ontology.Principles#arch-information-hiding), [Abstraction](21-Ontology.Principles#arch-abstraction), [Modularity](21-Ontology.Principles#arch-modularity), [Composability](21-Ontology.Principles#arch-composability), [Composition Over Inheritance](21-Ontology.Principles#arch-composition-over-inheritance), [Replaceability](21-Ontology.Principles#arch-replaceability), [Independence](21-Ontology.Principles#arch-independence), [Testability](21-Ontology.Principles#arch-testability), [Anti-Corruption Layer](21-Ontology.Principles#arch-anti-corruption-layer), [Event-Driven Architecture](21-Ontology.Principles#arch-event-driven-architecture), [Publish/Subscribe Pattern](21-Ontology.Principles#arch-publish-subscribe-pattern), [Asynchronous Communication](21-Ontology.Principles#arch-asynchronous-communication), [Interface Segregation Principle (ISP)](21-Ontology.Principles#arch-interface-segregation), [Dependency Inversion Principle (DIP)](21-Ontology.Principles#arch-dependency-inversion)

Tensions
[Low Coupling Runtime Indirection](25-Ontology.Schema#tension-low-coupling-runtime-indirection)

Violated by
concrete imports, [global state](22-Ontology.Lexicon#lex-global-state), bidirectional dependencies

Detected by
dependency cycles, high afferent/efferent coupling

Measured by
coupling metrics, dependency graph density

Refactored by
Introduce Interface, [Dependency Injection](21-Ontology.Principles#arch-dependency-injection), Adapter Extraction

Enforced by
dependency rules, architecture fitness tests

Before

```typescript
class FooService {
  save(foo: Foo) {
    const db = new SqlDatabase("foo-prod");
    barIndex.update(foo);
    return db.table("foos").insert(foo);
  }
}
```

After

```typescript
class FooService {
  constructor(private readonly events: EventSink) {}
  save(foo: Foo) {
    return this.events.emit({ type: "FooSaved", foo });
  }
}
```

### Encapsulation

- Kind: [principle](25-Ontology.Schema#kind-principle)
- Severity: mandatory
- Scope: class, module, component
- Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Details

Requires
[Information Hiding](21-Ontology.Principles#arch-information-hiding), [Stable Interfaces](21-Ontology.Principles#arch-stable-interfaces)

Reinforces
[Abstraction](21-Ontology.Principles#arch-abstraction), [Low Coupling](21-Ontology.Principles#arch-low-coupling)

Enables
[Change Isolation](22-Ontology.Lexicon#lex-change-isolation), [Invariant Protection](22-Ontology.Lexicon#lex-invariant-protection)

In tension with
[Debuggability](22-Ontology.Lexicon#lex-debuggability)

Conflicts with
[Exposed Internals](22-Ontology.Lexicon#lex-exposed-internals), [Anemic Encapsulation](22-Ontology.Lexicon#lex-anemic-encapsulation), [Feature Envy](21-Ontology.Principles#arch-feature-envy)

Referenced by
[Command Pattern](21-Ontology.Principles#arch-command-pattern), [Iterator Pattern](21-Ontology.Principles#arch-iterator-pattern), [Memento Pattern](21-Ontology.Principles#arch-memento-pattern), [Invariants](21-Ontology.Principles#arch-invariants), [High Cohesion](21-Ontology.Principles#arch-high-cohesion), [Information Hiding](21-Ontology.Principles#arch-information-hiding), [Factory Pattern](21-Ontology.Principles#arch-factory-pattern), [Explicit Boundaries](21-Ontology.Principles#arch-explicit-boundaries), [Aggregate](21-Ontology.Principles#arch-aggregate), [Value Object](21-Ontology.Principles#arch-value-object), [Entity](21-Ontology.Principles#arch-entity), [Introspection](21-Ontology.Principles#arch-introspection), [Facade Pattern](21-Ontology.Principles#arch-facade-pattern), [Proxy Pattern](21-Ontology.Principles#arch-proxy-pattern), [State Isolation](21-Ontology.Principles#arch-state-isolation)

Tensions
[Encapsulation Debuggability](25-Ontology.Schema#tension-debuggability-encapsulation)

Violated by
public mutable fields, leaky getters, direct state mutation

Detected by
public state, excessive setters, external invariant manipulation

Measured by
public surface area, mutation exposure

Refactored by
Hide Field, Introduce Method, Restrict Visibility

Enforced by
visibility rules, linting, API review

Before

```typescript
class FooCounter {
  count = 0;
}
const counter = new FooCounter();
counter.count = -100;
```

After

```typescript
class FooCounter {
  #count = 0;
  increment() {
    this.#count += 1;
  }
  value() {
    return this.#count;
  }
}
```

### Information Hiding

- Kind: [principle](25-Ontology.Schema#kind-principle)
- Severity: mandatory
- Scope: class, module, package
- Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Details

Requires
[Encapsulation](21-Ontology.Principles#arch-encapsulation), [Explicit Interfaces](22-Ontology.Lexicon#lex-explicit-interfaces)

Reinforces
[Low Coupling](21-Ontology.Principles#arch-low-coupling), [Replaceability](21-Ontology.Principles#arch-replaceability)

Enables
[Internal Refactoring](22-Ontology.Lexicon#lex-internal-refactoring)

In tension with
[Observability](21-Ontology.Principles#arch-observability)

Conflicts with
[Leaky Abstraction](22-Ontology.Lexicon#lex-leaky-abstraction)

Referenced by
[Memento Pattern](21-Ontology.Principles#arch-memento-pattern), [Encapsulation](21-Ontology.Principles#arch-encapsulation), [Facade Pattern](21-Ontology.Principles#arch-facade-pattern)

Tensions
[Information Hiding Observability](25-Ontology.Schema#tension-information-hiding-observability)

Violated by
exposing implementation details, shared internals

Detected by
internal packages imported externally, exposed persistence models

Measured by
internal API exposure, dependency leakage

Refactored by
Introduce Facade, Hide Module, Restrict Exports

Enforced by
package visibility, module export rules

Before

```typescript
class FooStore {
  public readonly rows = new Map<string, Foo>();
}
fooStore.rows.set(foo.id, foo);
```

After

```typescript
interface FooStore {
  save(foo: Foo): void;
  find(id: string): Foo | undefined;
}
class MapFooStore implements FooStore {
  #rows = new Map<string, Foo>();
  save(foo: Foo) {
    this.#rows.set(foo.id, foo);
  }
  find(id: string) {
    return this.#rows.get(id);
  }
}
```

### Abstraction

- Kind: [principle](25-Ontology.Schema#kind-principle)
- Severity: mandatory
- Scope: class, module, service, system
- Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Details

Requires
[Stable Semantics](22-Ontology.Lexicon#lex-stable-semantics), [Interface Definition](22-Ontology.Lexicon#lex-interface-definition)

Reinforces
[Dependency Inversion Principle (DIP)](21-Ontology.Principles#arch-dependency-inversion), [Low Coupling](21-Ontology.Principles#arch-low-coupling), [Portability](21-Ontology.Principles#arch-portability)

Enables
[Polymorphism](21-Ontology.Principles#arch-polymorphism), [Replaceability](21-Ontology.Principles#arch-replaceability)

In tension with
[Simplicity](22-Ontology.Lexicon#lex-simplicity)

Conflicts with
[Concrete Coupling](21-Ontology.Principles#arch-concrete-coupling), [Middle Man](21-Ontology.Principles#arch-middle-man)

Referenced by
[Interface-Based Design](21-Ontology.Principles#arch-interface-based-design), [Separation of Concerns](21-Ontology.Principles#arch-separation-of-concerns), [Do Not Repeat Yourself (DRY)](21-Ontology.Principles#arch-duplicate-code), [Low Coupling](21-Ontology.Principles#arch-low-coupling), [Encapsulation](21-Ontology.Principles#arch-encapsulation), [Reusability](21-Ontology.Principles#arch-reusability), [Inversion of Control (IoC)](21-Ontology.Principles#arch-inversion-of-control), [Dependency Injection](21-Ontology.Principles#arch-dependency-injection), [Portability](21-Ontology.Principles#arch-portability), [Dynamic Binding](21-Ontology.Principles#arch-dynamic-binding), [Dependency Inversion Principle (DIP)](21-Ontology.Principles#arch-dependency-inversion), [Open/Closed Principle (OCP)](21-Ontology.Principles#arch-open-closed), [Polymorphism](21-Ontology.Principles#arch-polymorphism)

Tensions
[Abstraction Simplicity](25-Ontology.Schema#tension-abstraction-simplicity)

Violated by
hardcoded implementation dependency, implementation leakage

Detected by
concrete type usage across boundaries

Measured by
abstraction ratio, interface stability

Refactored by
Extract Interface, Introduce Port, Generalize Dependency

Enforced by
architecture tests, dependency inversion rules

Before

```typescript
function saveFoo(foo: Foo) {
  return sqlClient.query("insert into foos(id,name) values($1,$2)", [
    foo.id,
    foo.name,
  ]);
}
```

After

```typescript
interface FooRepository {
  save(foo: Foo): Promise<void>;
}
class SqlFooRepository implements FooRepository {
  save(foo: Foo) {
    return sqlClient.query("insert into foos(id,name) values($1,$2)", [
      foo.id,
      foo.name,
    ]);
  }
}
class HttpFooRepository implements FooRepository {
  save(foo: Foo) {
    return http.post("/foos", foo);
  }
}
function saveFoo(foo: Foo, repository: FooRepository) {
  return repository.save(foo);
}
```

### Modularity

- Kind: [principle](25-Ontology.Schema#kind-principle)
- Severity: mandatory
- Scope: package, component, service, system
- Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Details

Requires
[High Cohesion](21-Ontology.Principles#arch-high-cohesion), [Low Coupling](21-Ontology.Principles#arch-low-coupling), [Explicit Boundaries](21-Ontology.Principles#arch-explicit-boundaries)

Reinforces
[Separation of Concerns](21-Ontology.Principles#arch-separation-of-concerns), [Composability](21-Ontology.Principles#arch-composability)

Enables
[Replaceability](21-Ontology.Principles#arch-replaceability), [Plugin Architecture](21-Ontology.Principles#arch-plugin-architecture)

In tension with
[Cross-Cutting Concerns](22-Ontology.Lexicon#lex-cross-cutting-concerns)

Conflicts with
[Big Ball of Mud](21-Ontology.Principles#arch-big-ball-of-mud)

Referenced by
[Component-Based Architecture](21-Ontology.Principles#arch-component-based-architecture), [Package by Feature](21-Ontology.Principles#arch-package-by-feature), [Single Responsibility Principle (SRP)](21-Ontology.Principles#arch-single-responsibility), [Separation of Concerns](21-Ontology.Principles#arch-separation-of-concerns), [High Cohesion](21-Ontology.Principles#arch-high-cohesion), [Low Coupling](21-Ontology.Principles#arch-low-coupling), [Composability](21-Ontology.Principles#arch-composability), [Bounded Context](21-Ontology.Principles#arch-bounded-context), [Explicit Boundaries](21-Ontology.Principles#arch-explicit-boundaries), [Plugin Architecture](21-Ontology.Principles#arch-plugin-architecture)

Tensions
[Modularity Cross-Cutting Concerns](25-Ontology.Schema#tension-cross-cutting-concerns-modularity)

Violated by
[cyclic dependencies](22-Ontology.Lexicon#lex-cyclic-dependencies), [shared mutable state](21-Ontology.Principles#arch-shared-mutable-state), [boundary leakage](21-Ontology.Principles#arch-boundary-leakage)

Detected by
dependency cycles, unstable module graph

Measured by
modularity score, graph density, instability

Refactored by
Split Module, Introduce Boundary, Invert Dependency

Enforced by
module rules, package ownership, [fitness functions](21-Ontology.Principles#arch-fitness-functions)

Before

```typescript
class FooApplication {
  parse(raw: string) {
    return JSON.parse(raw) as Foo;
  }
  save(foo: Foo) {
    return fooDb.insert(foo);
  }
  publish(foo: Foo) {
    return fooBus.emit(foo);
  }
}
```

After

```typescript
export const fooParser = { parse: (raw: string) => decodeFoo(raw) };
export const fooRepository = { save: (foo: Foo) => fooDb.insert(foo) };
export const fooPublisher = { publish: (foo: Foo) => fooBus.emit(foo) };
```

### Composability

- Kind: [principle](25-Ontology.Schema#kind-principle)
- Severity: recommended
- Scope: function, component, system
- Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Details

Requires
[Stable Interfaces](21-Ontology.Principles#arch-stable-interfaces), [Low Coupling](21-Ontology.Principles#arch-low-coupling)

Reinforces
[Modularity](21-Ontology.Principles#arch-modularity), [Reusability](21-Ontology.Principles#arch-reusability)

Enables
[Pipeline Architecture](21-Ontology.Principles#arch-pipeline-architecture), [Plugin Architecture](21-Ontology.Principles#arch-plugin-architecture)

In tension with
[Performance Overhead](22-Ontology.Lexicon#lex-performance-overhead)

Conflicts with
[Monolithic Procedures](22-Ontology.Lexicon#lex-monolithic-procedures)

Referenced by
[Component-Based Architecture](21-Ontology.Principles#arch-component-based-architecture), [Pipes and Filters](21-Ontology.Principles#arch-pipes-and-filters), [Modularity](21-Ontology.Principles#arch-modularity), [Reusability](21-Ontology.Principles#arch-reusability), [Pipeline Architecture](21-Ontology.Principles#arch-pipeline-architecture), [Decorator Pattern](21-Ontology.Principles#arch-decorator-pattern)

Tensions
[Composability Performance Overhead](25-Ontology.Schema#tension-composability-performance-overhead)

Violated by
[hidden side effects](22-Ontology.Lexicon#lex-hidden-side-effects), [incompatible interfaces](22-Ontology.Lexicon#lex-incompatible-interfaces)

Detected by
non-chainable APIs, incompatible contracts

Measured by
composition count, interface compatibility

Refactored by
Normalize Interface, Extract Component, Introduce Adapter

Enforced by
contract tests, type checks

Before

```typescript
function processFoo(raw: string) {
  const foo = JSON.parse(raw) as Foo;
  const normalized = { ...foo, name: foo.name.trim() };
  return fooDb.insert(normalized);
}
```

After

```typescript
const parseFoo = (raw: string): Foo => decodeFoo(raw);
const normalizeFoo = (foo: Foo): Foo => ({ ...foo, name: foo.name.trim() });
const saveFoo = (foo: Foo) => fooDb.insert(foo);
const processFoo = flow(parseFoo, normalizeFoo, saveFoo);
```

### Composition Over Inheritance

- Kind: [principle](25-Ontology.Schema#kind-principle)
- Severity: recommended
- Scope: class, component
- Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Details

Requires
[Delegation](22-Ontology.Lexicon#lex-delegation), [Interface-Based Design](21-Ontology.Principles#arch-interface-based-design)

Reinforces
[Low Coupling](21-Ontology.Principles#arch-low-coupling), [Replaceability](21-Ontology.Principles#arch-replaceability)

Enables
[Strategy Pattern](21-Ontology.Principles#arch-strategy-pattern), [Decorator Pattern](21-Ontology.Principles#arch-decorator-pattern)

In tension with
[Simplicity for Trivial Reuse](22-Ontology.Lexicon#lex-simplicity-for-trivial-reuse)

Conflicts with
[Deep Inheritance Hierarchy](22-Ontology.Lexicon#lex-deep-inheritance-hierarchy)

Referenced by
[Bridge Pattern](21-Ontology.Principles#arch-bridge-pattern)

Tensions
[Composition Over Inheritance Simplicity for Trivial Reuse](25-Ontology.Schema#tension-composition-over-inheritance-simplicity-for-trivial-reuse)

Violated by
fragile base class, inherited behavior misuse

Detected by
inheritance depth, overridden behavior conflicts

Measured by
inheritance depth, composition ratio

Refactored by
Replace Inheritance with Delegation, Extract Strategy

Enforced by
inheritance depth limits, review rules

Before

```typescript
class RetryingSqlFooStore extends SqlFooStore {
  async save(foo: Foo) {
    for (let attempt = 0; attempt < 3; attempt += 1) {
      try {
        return await super.save(foo);
      } catch (error) {
        if (attempt === 2) throw error;
      }
    }
  }
}
```

After

```typescript
class RetryingFooStore implements FooStore {
  constructor(
    private readonly inner: FooStore,
    private readonly attempts: number,
  ) {}
  async save(foo: Foo) {
    for (let attempt = 0; attempt < this.attempts; attempt += 1) {
      try {
        return await this.inner.save(foo);
      } catch (error) {
        if (attempt === this.attempts - 1) throw error;
      }
    }
  }
}
```

### Reusability

- Kind: [quality-attribute](25-Ontology.Schema#kind-quality-attribute)
- Severity: recommended
- Scope: function, module, component
- Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Details

Requires
[Abstraction](21-Ontology.Principles#arch-abstraction), [Stable Contracts](22-Ontology.Lexicon#lex-stable-contracts)

Reinforces
[Do Not Repeat Yourself (DRY)](21-Ontology.Principles#arch-duplicate-code), [Composability](21-Ontology.Principles#arch-composability)

Enables
[Shared Libraries](22-Ontology.Lexicon#lex-shared-libraries), [Product Lines](22-Ontology.Lexicon#lex-product-lines)

In tension with
[YAGNI](22-Ontology.Lexicon#lex-yagni), [Over-Generalization](22-Ontology.Lexicon#lex-over-generalization)

Conflicts with
[Context-Specific Coupling](22-Ontology.Lexicon#lex-context-specific-coupling)

Referenced by
[Single Responsibility Principle (SRP)](21-Ontology.Principles#arch-single-responsibility), [Do Not Repeat Yourself (DRY)](21-Ontology.Principles#arch-duplicate-code), [Composability](21-Ontology.Principles#arch-composability)

Tensions
[Reusability YAGNI](25-Ontology.Schema#tension-reusability-yagni), [Reusability Over-Generalization](25-Ontology.Schema#tension-over-generalization-reusability)

Violated by
hardcoded context, hidden assumptions

Detected by
environment-specific logic in reusable code

Measured by
reuse count, dependency portability

Refactored by
Parameterize, Extract Library, Remove Context Coupling

Enforced by
API review, dependency rules

Before

```typescript
function saveAdminFoo(foo: Foo) {
  return adminFooDb.insert(foo);
}
function savePublicFoo(foo: Foo) {
  return publicFooDb.insert(foo);
}
```

After

```typescript
function saveFoo(store: FooStore, foo: Foo) {
  return store.save(foo);
}
const saveAdminFoo = (foo: Foo) => saveFoo(adminFooStore, foo);
const savePublicFoo = (foo: Foo) => saveFoo(publicFooStore, foo);
```

### Replaceability

- Kind: [quality-attribute](25-Ontology.Schema#kind-quality-attribute)
- Severity: recommended
- Scope: component, service, infrastructure
- Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Details

Requires
[Stable Interfaces](21-Ontology.Principles#arch-stable-interfaces), [Low Coupling](21-Ontology.Principles#arch-low-coupling)

Reinforces
[Dependency Inversion Principle (DIP)](21-Ontology.Principles#arch-dependency-inversion), [Ports and Adapters](22-Ontology.Lexicon#lex-ports-and-adapters)

Enables
[Vendor Swap](22-Ontology.Lexicon#lex-vendor-swap), [Plugin Architecture](21-Ontology.Principles#arch-plugin-architecture)

In tension with
[Deep Optimization](22-Ontology.Lexicon#lex-deep-optimization)

Conflicts with
[Concrete Coupling](21-Ontology.Principles#arch-concrete-coupling)

Referenced by
[Ports and Adapters Architecture](21-Ontology.Principles#arch-ports-and-adapters-architecture), [Component-Based Architecture](21-Ontology.Principles#arch-component-based-architecture), [Stable Interfaces](21-Ontology.Principles#arch-stable-interfaces), [Single Responsibility Principle (SRP)](21-Ontology.Principles#arch-single-responsibility), [Separation of Concerns](21-Ontology.Principles#arch-separation-of-concerns), [High Cohesion](21-Ontology.Principles#arch-high-cohesion), [Low Coupling](21-Ontology.Principles#arch-low-coupling), [Information Hiding](21-Ontology.Principles#arch-information-hiding), [Abstraction](21-Ontology.Principles#arch-abstraction), [Modularity](21-Ontology.Principles#arch-modularity), [Composition Over Inheritance](21-Ontology.Principles#arch-composition-over-inheritance), [Interchangeability](21-Ontology.Principles#arch-interchangeability), [Explicit Boundaries](21-Ontology.Principles#arch-explicit-boundaries), [Dependency Injection](21-Ontology.Principles#arch-dependency-injection), [Portability](21-Ontology.Principles#arch-portability), [Protocol Independence](21-Ontology.Principles#arch-protocol-independence), [Adapter Pattern](21-Ontology.Principles#arch-adapter-pattern)

Tensions
[Replaceability Deep Optimization](25-Ontology.Schema#tension-deep-optimization-replaceability)

Violated by
direct vendor SDK usage in domain/application

Detected by
infrastructure imports in core layers

Measured by
adapter coverage, boundary purity

Refactored by
Introduce Port, Extract Adapter, Invert Dependency

Enforced by
import restrictions, adapter tests

Before

```typescript
class FooService {
  private readonly store = new SqlFooStore();
  save(foo: Foo) {
    return this.store.save(foo);
  }
}
```

After

```typescript
class FooService {
  constructor(private readonly store: FooStore) {}
  save(foo: Foo) {
    return this.store.save(foo);
  }
}
test("saves without a database", async () => {
  const store = new MemoryFooStore();
  await new FooService(store).save(foo);
  expect(store.find(foo.id)).toEqual(foo);
});
```

### Interchangeability

- Kind: [quality-attribute](25-Ontology.Schema#kind-quality-attribute)
- Severity: recommended
- Scope: component, plugin, service
- Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Details

Requires
[Contract Compatibility](22-Ontology.Lexicon#lex-contract-compatibility), [Interface Conformance](22-Ontology.Lexicon#lex-interface-conformance)

Reinforces
[Replaceability](21-Ontology.Principles#arch-replaceability), [Polymorphism](21-Ontology.Principles#arch-polymorphism)

Enables
[Strategy Swap](22-Ontology.Lexicon#lex-strategy-swap), [Plugin Swap](22-Ontology.Lexicon#lex-plugin-swap)

In tension with
[Specialized Optimization](22-Ontology.Lexicon#lex-specialized-optimization)

Conflicts with
[Implementation-Specific Contracts](22-Ontology.Lexicon#lex-implementation-specific-contracts)

Referenced by
[Abstract Factory Pattern](21-Ontology.Principles#arch-abstract-factory-pattern), [Polymorphism](21-Ontology.Principles#arch-polymorphism)

Tensions
[Interchangeability Specialized Optimization](25-Ontology.Schema#tension-interchangeability-specialized-optimization)

Violated by
non-conforming substitutes

Detected by
contract test failure, incompatible schema

Measured by
conformance score, compatibility tests

Refactored by
Normalize Interface, Add Adapter, Align Contract

Enforced by
contract tests, [schema validation](21-Ontology.Principles#arch-schema-validation)

Before

```typescript
function loadFoo(kind: "sql" | "memory", id: FooId) {
  if (kind === "sql") return sqlFooStore.find(id);
  return memoryFooStore.get(id);
}
```

After

```typescript
interface FooStore {
  find(id: FooId): Promise<Foo | undefined>;
}
function loadFoo(store: FooStore, id: FooId) {
  return store.find(id);
}
```

### Independence

- Kind: [principle](25-Ontology.Schema#kind-principle)
- Severity: recommended
- Scope: module, service, deployment
- Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Details

Requires
[Low Coupling](21-Ontology.Principles#arch-low-coupling), [Explicit Boundaries](21-Ontology.Principles#arch-explicit-boundaries)

Reinforces
[Autonomy](21-Ontology.Principles#arch-autonomy), [Portability](21-Ontology.Principles#arch-portability)

Enables
[Independent Testing](22-Ontology.Lexicon#lex-independent-testing), [Independent Deployment](22-Ontology.Lexicon#lex-independent-deployment)

In tension with
[Coordination Cost](22-Ontology.Lexicon#lex-coordination-cost)

Conflicts with
[Shared Runtime Dependency](22-Ontology.Lexicon#lex-shared-runtime-dependency)

Referenced by
[Autonomy](21-Ontology.Principles#arch-autonomy), [Service Autonomy](21-Ontology.Principles#arch-service-autonomy)

Tensions
[Independence Coordination Cost](25-Ontology.Schema#tension-coordination-cost-independence)

Violated by
shared database coupling, synchronous dependency chains

Detected by
shared mutable resources, deployment coupling

Measured by
independent deployability, dependency count

Refactored by
Split Boundary, Introduce Events, Decouple Persistence

Enforced by
deployment rules, service ownership

Before

```typescript
class FooModule {
  create(foo: Foo) {
    barModule.refresh(foo.id);
    bazModule.rebuild(foo.id);
    return fooDb.insert(foo);
  }
}
```

After

```typescript
class FooModule {
  constructor(
    private readonly store: FooStore,
    private readonly events: EventSink,
  ) {}
  async create(foo: Foo) {
    await this.store.save(foo);
    this.events.emit({ type: "FooCreated", fooId: foo.id });
  }
}
```

### Autonomy

- Kind: [principle](25-Ontology.Schema#kind-principle)
- Severity: contextual
- Scope: service, team, bounded context
- Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Details

Requires
[Independence](21-Ontology.Principles#arch-independence), [Service Autonomy](21-Ontology.Principles#arch-service-autonomy)

Reinforces
[Decentralization](21-Ontology.Principles#arch-decentralization), [Resilience](21-Ontology.Principles#arch-resilience)

Enables
[Microservices](21-Ontology.Principles#arch-microservices), [Bounded Context Ownership](22-Ontology.Lexicon#lex-bounded-context-ownership)

In tension with
[Governance](21-Ontology.Principles#arch-governance), [Standardization](21-Ontology.Principles#arch-standardization)

Conflicts with
[Centralized Runtime Control](22-Ontology.Lexicon#lex-centralized-runtime-control)

Referenced by
[Decentralization](21-Ontology.Principles#arch-decentralization), [Independence](21-Ontology.Principles#arch-independence), [Bounded Context](21-Ontology.Principles#arch-bounded-context)

Tensions
[Autonomy Governance](25-Ontology.Schema#tension-autonomy-governance), [Autonomy Standardization](25-Ontology.Schema#tension-autonomy-standardization)

Violated by
cross-service database writes, shared business logic ownership

Detected by
external writes to owned data, cross-team coupling

Measured by
ownership clarity, deployment independence

Refactored by
[Own Data](22-Ontology.Lexicon#lex-own-data), Split Context, Introduce Events

Enforced by
ownership boundaries, API policies

Before

```typescript
async function createFoo(foo: Foo) {
  const bar = await barService.get(foo.barId);
  await bazService.validate(foo, bar);
  return fooStore.save(foo);
}
```

After

```typescript
async function createFoo(foo: Foo) {
  await fooStore.save(foo);
  await outbox.append({ type: "FooCreated", fooId: foo.id, barId: foo.barId });
}
```

## Correctness / Determinism / Verification

Every principle in this category is listed as a record. Each record carries its kind, its severity, the scopes it applies at and the layer it lives in, then the edge relations that join it to other records, the records that point back at it, the contracts that answer to it and the tensions it takes part in. The descriptors say how it is violated, detected, measured, repaired and enforced. Where the record carries one, an exemplar shows the shape before and after the principle is applied.

Relations diagram

The relations inside this category.

```mermaid
flowchart LR
n_determinism["Determinism"]
n_predictability["Predictability"]
n_referential_transparency["Referential Transparency"]
n_pure_functions["Pure Functions"]
n_immutability["Immutability"]
n_reproducibility["Reproducibility"]
n_repeatability["Repeatability"]
n_correctness["Correctness"]
n_formal_verification["Formal Verification"]
n_specification_based_testing["Specification-Based Testing"]
n_property_based_testing["Property-Based Testing"]
n_static_analysis["Static Analysis"]
n_testability["Testability"]
n_validation["Validation"]
n_verification["Verification"]
n_determinism --> n_predictability
n_determinism --> n_reproducibility
n_predictability --> n_determinism
n_referential_transparency --> n_pure_functions
n_referential_transparency --> n_immutability
n_referential_transparency --> n_determinism
n_referential_transparency --> n_testability
n_pure_functions --> n_testability
n_pure_functions --> n_determinism
n_pure_functions --> n_referential_transparency
n_immutability --> n_predictability
n_reproducibility --> n_determinism
n_repeatability --> n_verification
n_repeatability --> n_predictability
n_correctness --> n_validation
n_formal_verification --> n_correctness
n_specification_based_testing --> n_correctness
n_property_based_testing --> n_correctness
n_testability --> n_pure_functions
n_validation --> n_correctness
n_verification --> n_correctness
```

### Determinism

- Kind: [principle](25-Ontology.Schema#kind-principle)
- Severity: recommended
- Scope: function, process, build, test
- Layer: [Computation Core](25-Ontology.Schema#layer-computation-core)

Details

Requires
[Controlled Inputs](22-Ontology.Lexicon#lex-controlled-inputs), [Controlled State](22-Ontology.Lexicon#lex-controlled-state)

Reinforces
[Predictability](21-Ontology.Principles#arch-predictability), [Reproducibility](21-Ontology.Principles#arch-reproducibility)

Enables
[Reliable Testing](22-Ontology.Lexicon#lex-reliable-testing)

In tension with
[Runtime Adaptivity](22-Ontology.Lexicon#lex-runtime-adaptivity)

Conflicts with
[Hidden Time/Randomness/Global State](22-Ontology.Lexicon#lex-hidden-time-randomness-global-state)

Referenced by
[Predictability](21-Ontology.Principles#arch-predictability), [Referential Transparency](21-Ontology.Principles#arch-referential-transparency), [Pure Functions](21-Ontology.Principles#arch-pure-functions), [Reproducibility](21-Ontology.Principles#arch-reproducibility), [Artificial Intelligence Architecture](21-Ontology.Principles#arch-artificial-intelligence-architecture), [Agentic Architecture](21-Ontology.Principles#arch-agentic-architecture)

Tensions
[Determinism Runtime Adaptivity](25-Ontology.Schema#tension-determinism-runtime-adaptivity)

Violated by
nondeterministic behavior without explicit source

Detected by
flaky tests, hidden random/time calls

Measured by
flake rate, reproducibility score

Refactored by
Inject Clock/RNG, Control State

Enforced by
deterministic test rules

Before

```typescript
function makeFoo(name: string) {
  return { id: crypto.randomUUID(), name, createdAt: new Date() };
}
```

After

```typescript
function makeFoo(name: string, id: FooId, createdAt: Date): Foo {
  return { id, name, createdAt };
}
```

### Predictability

- Kind: [quality-attribute](25-Ontology.Schema#kind-quality-attribute)
- Severity: recommended
- Scope: API, module, runtime
- Layer: [Computation Core](25-Ontology.Schema#layer-computation-core)

Details

Requires
[Determinism](21-Ontology.Principles#arch-determinism), [Explicit Contracts](21-Ontology.Principles#arch-explicit-contracts)

Reinforces
[Principle of Least Surprise](21-Ontology.Principles#arch-principle-of-least-surprise)

Enables
[Safe Refactoring](22-Ontology.Lexicon#lex-safe-refactoring)

In tension with
[Dynamic Runtime Behavior](22-Ontology.Lexicon#lex-dynamic-runtime-behavior)

Conflicts with
[Hidden Behavior](22-Ontology.Lexicon#lex-hidden-behavior)

Referenced by
[Pattern Consistency](21-Ontology.Principles#arch-pattern-consistency), [Design by Contract](21-Ontology.Principles#arch-design-by-contract), [Explicit Contracts](21-Ontology.Principles#arch-explicit-contracts), [API Contract](21-Ontology.Principles#arch-api-contract), [Postconditions](21-Ontology.Principles#arch-postconditions), [Determinism](21-Ontology.Principles#arch-determinism), [Immutability](21-Ontology.Principles#arch-immutability), [Repeatability](21-Ontology.Principles#arch-repeatability), [Declarative Configuration](21-Ontology.Principles#arch-declarative-configuration), [Convention over Configuration](21-Ontology.Principles#arch-convention-over-configuration), [Runtime Discovery](21-Ontology.Principles#arch-runtime-discovery), [Late Binding](21-Ontology.Principles#arch-late-binding), [Runtime Extensibility](21-Ontology.Principles#arch-runtime-extensibility), [Principle of Least Surprise](21-Ontology.Principles#arch-principle-of-least-surprise), [State Isolation](21-Ontology.Principles#arch-state-isolation), [Controlled Side Effects](21-Ontology.Principles#arch-controlled-side-effects)

Tensions
[Predictability Dynamic Runtime Behavior](25-Ontology.Schema#tension-dynamic-runtime-behavior-predictability)

Violated by
surprising side effects, implicit ordering

Detected by
nondeterministic tests, ambiguous APIs

Measured by
flake/misuse rate

Refactored by
Make Behavior Explicit, Add Contracts

Enforced by
[tests](22-Ontology.Lexicon#lex-tests), [contracts](22-Ontology.Lexicon#lex-contracts), linting

Before

```typescript
function saveFoo(foo: Foo) {
  if (Math.random() > 0.5) return memoryStore.save(foo);
  return sqlStore.save(foo);
}
```

After

```typescript
function saveFoo(store: FooStore, foo: Foo) {
  return store.save(foo);
}
```

### Referential Transparency

- Kind: [principle](25-Ontology.Schema#kind-principle)
- Severity: contextual
- Scope: function, expression
- Layer: [Computation Core](25-Ontology.Schema#layer-computation-core)

Details

Requires
[Pure Functions](21-Ontology.Principles#arch-pure-functions), [Immutability](21-Ontology.Principles#arch-immutability)

Reinforces
[Determinism](21-Ontology.Principles#arch-determinism), [Testability](21-Ontology.Principles#arch-testability)

Enables
[Safe Substitution](22-Ontology.Lexicon#lex-safe-substitution)

In tension with
[Stateful IO](22-Ontology.Lexicon#lex-stateful-io)

Conflicts with
[Side Effects](22-Ontology.Lexicon#lex-side-effects)

Referenced by
[Pure Functions](21-Ontology.Principles#arch-pure-functions)

Tensions
[Referential Transparency Stateful IO](25-Ontology.Schema#tension-referential-transparency-stateful-io)

Violated by
same input producing different output

Detected by
hidden dependency on time/random/global state

Measured by
pure function coverage

Refactored by
Extract Pure Function, Inject Dependency

Enforced by
[code review](21-Ontology.Principles#arch-code-review), functional boundaries

Before

```typescript
function fooTotal(values: number[]) {
  globalCounter += 1;
  return values.reduce((a, b) => a + b, 0) + globalCounter;
}
```

After

```typescript
function fooTotal(values: readonly number[]) {
  return values.reduce((a, b) => a + b, 0);
}
```

### Pure Functions

- Kind: [technique](25-Ontology.Schema#kind-technique)
- Severity: recommended
- Scope: function, domain logic
- Layer: [Computation Core](25-Ontology.Schema#layer-computation-core)

Details

Requires
[No Side Effects](22-Ontology.Lexicon#lex-no-side-effects), [Explicit Inputs](22-Ontology.Lexicon#lex-explicit-inputs)

Reinforces
[Testability](21-Ontology.Principles#arch-testability), [Determinism](21-Ontology.Principles#arch-determinism)

Enables
[Referential Transparency](21-Ontology.Principles#arch-referential-transparency)

In tension with
[Stateful Operations](22-Ontology.Lexicon#lex-stateful-operations)

Conflicts with
[Hidden IO](22-Ontology.Lexicon#lex-hidden-io)

Referenced by
[Referential Transparency](21-Ontology.Principles#arch-referential-transparency), [Testability](21-Ontology.Principles#arch-testability)

Tensions
[Pure Functions Stateful Operations](25-Ontology.Schema#tension-pure-functions-stateful-operations)

Violated by
mutation, IO, global reads/writes

Detected by
side-effect calls inside pure layer

Measured by
pure core ratio

Refactored by
Extract Pure Logic, Move IO Outward

Enforced by
layer rules, [tests](22-Ontology.Lexicon#lex-tests)

Before

```typescript
function normalizeFoo(foo: Foo) {
  foo.name = foo.name.trim();
  fooStore.save(foo);
  return foo;
}
```

After

```typescript
function normalizeFoo(foo: Foo): Foo {
  return { ...foo, name: foo.name.trim() };
}
```

### Immutability

- Kind: [principle](25-Ontology.Schema#kind-principle)
- Severity: recommended
- Scope: data, value object, concurrency
- Layer: [Computation Core](25-Ontology.Schema#layer-computation-core)

Details

Requires
[Value Semantics](22-Ontology.Lexicon#lex-value-semantics)

Reinforces
[Thread Safety](22-Ontology.Lexicon#lex-thread-safety), [Predictability](21-Ontology.Principles#arch-predictability)

Enables
[Safe Sharing](22-Ontology.Lexicon#lex-safe-sharing)

In tension with
[Allocation Cost](22-Ontology.Lexicon#lex-allocation-cost)

Conflicts with
[Shared Mutable State](21-Ontology.Principles#arch-shared-mutable-state)

Referenced by
[Referential Transparency](21-Ontology.Principles#arch-referential-transparency), [Value Object](21-Ontology.Principles#arch-value-object)

Tensions
[Immutability Allocation Cost](25-Ontology.Schema#tension-allocation-cost-immutability)

Violated by
mutating value objects, exposed mutable collections

Detected by
setters on value objects, mutable public fields

Measured by
mutable state count

Refactored by
Make Immutable, Copy-on-Write

Enforced by
type system, lint rules

Before

```typescript
type Foo = { name: string; tags: string[] };
function addTag(foo: Foo, tag: string) {
  foo.tags.push(tag);
  return foo;
}
```

After

```typescript
type Foo = Readonly<{ name: string; tags: readonly string[] }>;
function addTag(foo: Foo, tag: string): Foo {
  return { ...foo, tags: [...foo.tags, tag] };
}
```

### Reproducibility

- Kind: [quality-attribute](25-Ontology.Schema#kind-quality-attribute)
- Severity: recommended
- Scope: build, test, deployment, ML
- Layer: [Computation Core](25-Ontology.Schema#layer-computation-core)

Details

Requires
[Determinism](21-Ontology.Principles#arch-determinism), [Versioned Inputs](22-Ontology.Lexicon#lex-versioned-inputs)

Reinforces
[Auditability](21-Ontology.Principles#arch-auditability)

Enables
[Debugging](22-Ontology.Lexicon#lex-debugging), [Compliance](21-Ontology.Principles#arch-compliance)

In tension with
[Continuous Updates](22-Ontology.Lexicon#lex-continuous-updates)

Conflicts with
[Floating Dependencies](22-Ontology.Lexicon#lex-floating-dependencies), [Flaky Test Normalization](21-Ontology.Principles#arch-flaky-test-normalization)

Referenced by
[Determinism](21-Ontology.Principles#arch-determinism), [Machine Learning Architecture](21-Ontology.Principles#arch-machine-learning-architecture), [Prompt Engineering](21-Ontology.Principles#arch-prompt-engineering), [Environment Parity](21-Ontology.Principles#arch-environment-parity), [Infrastructure as Code](21-Ontology.Principles#arch-infrastructure-as-code), [Immutable Infrastructure](21-Ontology.Principles#arch-immutable-infrastructure), [Benchmarking](21-Ontology.Principles#arch-benchmarking)

Tensions
[Reproducibility Continuous Updates](25-Ontology.Schema#tension-continuous-updates-reproducibility)

Violated by
unpinned dependencies, nondeterministic builds

Detected by
build output drift

Measured by
reproducible build/test pass rate

Refactored by
Pin Versions, Lock Inputs, Capture Environment

Enforced by
lockfiles, build verification

Before

```typescript
const result = trainFoo(data, { seed: Math.random() });
```

After

```typescript
const config = {
  seed: 42,
  datasetVersion: "foo-v3",
  algorithmVersion: "1.2.0",
} as const;
const result = trainFoo(data, config);
```

### Repeatability

- Kind: [quality-attribute](25-Ontology.Schema#kind-quality-attribute)
- Severity: mandatory
- Scope: test, build, process
- Layer: [Computation Core](25-Ontology.Schema#layer-computation-core)

Details

Requires
[Controlled Inputs](22-Ontology.Lexicon#lex-controlled-inputs)

Reinforces
[Verification](21-Ontology.Principles#arch-verification), [Predictability](21-Ontology.Principles#arch-predictability)

Enables
[Reliable Automation](22-Ontology.Lexicon#lex-reliable-automation)

In tension with
[Real-World Variability](22-Ontology.Lexicon#lex-real-world-variability)

Conflicts with
[Environment-Sensitive Behavior](22-Ontology.Lexicon#lex-environment-sensitive-behavior)

Tensions
[Repeatability Real-World Variability](25-Ontology.Schema#tension-real-world-variability-repeatability)

Violated by
tests depending on ordering/time/external state

Detected by
flaky test results

Measured by
rerun consistency

Refactored by
Isolate Environment, Mock External Inputs

Enforced by
CI rerun policy

Before

```typescript
test("foo", () => expect(runFoo(Date.now())).toEqual(snapshot()));
```

After

```typescript
test("foo", () => {
  const clock = new FixedClock("2026-01-01T00:00:00Z");
  expect(runFoo(clock)).toEqual(expectedFoo);
});
```

### Correctness

- Kind: [quality-attribute](25-Ontology.Schema#kind-quality-attribute)
- Severity: mandatory
- Scope: function, module, system
- Layer: [Computation Core](25-Ontology.Schema#layer-computation-core)

Details

Requires
[Specification](22-Ontology.Lexicon#lex-specification), [Validation](21-Ontology.Principles#arch-validation), [Tests](22-Ontology.Lexicon#lex-tests)

Reinforces
[Design by Contract](21-Ontology.Principles#arch-design-by-contract)

Enables
[Safe Operation](22-Ontology.Lexicon#lex-safe-operation)

In tension with
[Delivery Speed](22-Ontology.Lexicon#lex-delivery-speed)

Conflicts with
[Undefined Behavior](22-Ontology.Lexicon#lex-undefined-behavior)

Referenced by
[Design Review](21-Ontology.Principles#arch-design-review), [First-Principles Design](21-Ontology.Principles#arch-first-principles-design), [Finite State Machine](21-Ontology.Principles#arch-finite-state-machine), [Happens-Before Relationship](21-Ontology.Principles#arch-happens-before-relationship), [Design by Contract](21-Ontology.Principles#arch-design-by-contract), [Semantic Contracts](21-Ontology.Principles#arch-semantic-contracts), [Preconditions](21-Ontology.Principles#arch-preconditions), [Postconditions](21-Ontology.Principles#arch-postconditions), [Invariants](21-Ontology.Principles#arch-invariants), [Formal Verification](21-Ontology.Principles#arch-formal-verification), [Specification-Based Testing](21-Ontology.Principles#arch-specification-based-testing), [Property-Based Testing](21-Ontology.Principles#arch-property-based-testing), [Validation](21-Ontology.Principles#arch-validation), [Verification](21-Ontology.Principles#arch-verification), [Domain Model](21-Ontology.Principles#arch-domain-model), [Fail Fast](21-Ontology.Principles#arch-fail-fast), [Error Handling](21-Ontology.Principles#arch-error-handling), [Model Evaluation](21-Ontology.Principles#arch-model-evaluation), [Schema Validation](21-Ontology.Principles#arch-schema-validation), [Type Safety](21-Ontology.Principles#arch-type-safety), [Single Source of Truth](21-Ontology.Principles#arch-single-source-of-truth), [Semantic Consistency](21-Ontology.Principles#arch-semantic-consistency), [Input Validation](21-Ontology.Principles#arch-input-validation), [Atomicity](21-Ontology.Principles#arch-atomicity), [ACID](21-Ontology.Principles#arch-acid), [Consistency](21-Ontology.Principles#arch-consistency), [Isolation](21-Ontology.Principles#arch-isolation), [Concurrency Control](21-Ontology.Principles#arch-concurrency-control)

Tensions
[Correctness Delivery Speed](25-Ontology.Schema#tension-correctness-delivery-speed)

Violated by
behavior diverging from specification

Detected by
failing tests, invariant violations

Measured by
defect rate, spec coverage

Refactored by
Add Tests, Fix Logic, Add Contracts

Enforced by
CI, formal/static checks

Before

```typescript
function averageFoo(total: number, count: number) {
  return total / count;
}
```

After

```typescript
function averageFoo(total: number, count: number) {
  if (!Number.isFinite(total)) throw new Error("invalid total");
  if (!Number.isInteger(count) || count <= 0) throw new Error("invalid count");
  return total / count;
}
```

### Formal Verification

- Kind: [activity](25-Ontology.Schema#kind-activity)
- Severity: contextual
- Scope: algorithm, protocol, critical system
- Layer: [Computation Core](25-Ontology.Schema#layer-computation-core)

Details

Requires
[Formal Specification](22-Ontology.Lexicon#lex-formal-specification)

Reinforces
[Correctness](21-Ontology.Principles#arch-correctness)

Enables
[Mathematical Assurance](22-Ontology.Lexicon#lex-mathematical-assurance)

In tension with
[Cost/Complexity](22-Ontology.Lexicon#lex-cost-complexity)

Conflicts with
[Informal Validation Only](22-Ontology.Lexicon#lex-informal-validation-only)

Tensions
[Formal Verification Cost/Complexity](25-Ontology.Schema#tension-cost-complexity-formal-verification)

Violated by
critical logic without proof where required

Detected by
missing formal model for critical invariant

Measured by
proven property coverage

Refactored by
Specify Model, Prove Invariant

Enforced by
proof tooling

Before

```typescript
function transferFoo(a: FooBalance, b: FooBalance, amount: number) {
  a.value -= amount;
  b.value += amount;
}
```

After

```typescript
function transferFoo(state: FooState, amount: PositiveAmount): FooState {
  requires(state.from >= amount.value);
  const next = { from: state.from - amount.value, to: state.to + amount.value };
  ensures(next.from + next.to === state.from + state.to);
  return next;
}
```

### Specification-Based Testing

- Kind: [activity](25-Ontology.Schema#kind-activity)
- Severity: recommended
- Scope: function, API, module
- Layer: [Computation Core](25-Ontology.Schema#layer-computation-core)

Details

Requires
[Specification](22-Ontology.Lexicon#lex-specification)

Reinforces
[Correctness](21-Ontology.Principles#arch-correctness), [Contracts](22-Ontology.Lexicon#lex-contracts)

Enables
[Behavior Validation](22-Ontology.Lexicon#lex-behavior-validation)

In tension with
[Spec Maintenance](22-Ontology.Lexicon#lex-spec-maintenance)

Conflicts with
[Implementation-Only Testing](22-Ontology.Lexicon#lex-implementation-only-testing), [Mock Mirage](21-Ontology.Principles#arch-mock-mirage)

Tensions
[Specification-Based Testing Spec Maintenance](25-Ontology.Schema#tension-spec-maintenance-specification-based-testing)

Violated by
tests coupled to implementation details

Detected by
lack of spec-derived tests

Measured by
spec coverage

Refactored by
Add Spec Tests

Enforced by
test gates

Before

```typescript
test("saveFoo", async () => expect(await saveFoo(foo)).toBeTruthy());
```

After

```typescript
describeContract("FooStore", (store) => {
  it("returns the saved Foo", async () => {
    await store.save(foo);
    expect(await store.find(foo.id)).toEqual(foo);
  });
});
```

### Property-Based Testing

- Kind: [activity](25-Ontology.Schema#kind-activity)
- Severity: recommended
- Scope: function, algorithm, parser, domain invariant
- Layer: [Computation Core](25-Ontology.Schema#layer-computation-core)

Details

Requires
[Properties/Invariants](22-Ontology.Lexicon#lex-properties-invariants)

Reinforces
[Correctness](21-Ontology.Principles#arch-correctness), [Robustness](22-Ontology.Lexicon#lex-robustness)

Enables
[Broad Input Exploration](22-Ontology.Lexicon#lex-broad-input-exploration)

In tension with
[Shrinking/Debug Complexity](22-Ontology.Lexicon#lex-shrinking-debug-complexity)

Conflicts with
[Example-Only Testing](22-Ontology.Lexicon#lex-example-only-testing)

Tensions
[Property-Based Testing Shrinking/Debug Complexity](25-Ontology.Schema#tension-property-based-testing-shrinking-debug-complexity)

Violated by
invariant-heavy code with only example tests

Detected by
missing generative tests for critical properties

Measured by
property coverage, counterexample count

Refactored by
Define Property, Add Generator

Enforced by
property test suite

Before

```typescript
test("normalizeFoo", () =>
  expect(normalizeFoo({ name: " Foo " }).name).toBe("Foo"));
```

After

```typescript
property(string(), (name) => {
  const once = normalizeFoo({ name });
  const twice = normalizeFoo(once);
  expect(twice).toEqual(once);
});
```

### Static Analysis

- Kind: [mechanism](25-Ontology.Schema#kind-mechanism)
- Severity: mandatory
- Scope: codebase, build
- Layer: [Computation Core](25-Ontology.Schema#layer-computation-core)

Details

Requires
[Ruleset](22-Ontology.Lexicon#lex-ruleset)

Reinforces
[Type Safety](21-Ontology.Principles#arch-type-safety), [Security](22-Ontology.Lexicon#lex-security), [Architecture Compliance](22-Ontology.Lexicon#lex-architecture-compliance)

Enables
[Automated Enforcement](22-Ontology.Lexicon#lex-automated-enforcement)

In tension with
[False Positives](22-Ontology.Lexicon#lex-false-positives)

Conflicts with
[Unchecked Dynamic Code](22-Ontology.Lexicon#lex-unchecked-dynamic-code)

Referenced by
[Metaprogramming](21-Ontology.Principles#arch-metaprogramming), [Reflection](21-Ontology.Principles#arch-reflection), [Plugin Architecture](21-Ontology.Principles#arch-plugin-architecture), [Runtime Discovery](21-Ontology.Principles#arch-runtime-discovery), [Type Safety](21-Ontology.Principles#arch-type-safety)

Tensions
[Static Analysis False Positives](25-Ontology.Schema#tension-false-positives-static-analysis)

Violated by
ignored analyzer findings

Detected by
static analysis rule failures

Measured by
issue count, false-positive rate

Refactored by
Fix Violations, Tune Rules

Enforced by
CI quality gates

Before

```typescript
const foo: any = loadFoo();
foo.nmae.toUpperCase();
```

After

```typescript
const foo: Foo = loadFoo();
foo.name.toUpperCase();
runTypeCheck({ noImplicitAny: true, strictNullChecks: true });
```

### Testability

- Kind: [quality-attribute](25-Ontology.Schema#kind-quality-attribute)
- Severity: mandatory
- Scope: class, module, service
- Layer: [Computation Core](25-Ontology.Schema#layer-computation-core)

Details

Requires
[Low Coupling](21-Ontology.Principles#arch-low-coupling), [Deterministic Behavior](22-Ontology.Lexicon#lex-deterministic-behavior)

Reinforces
[Dependency Inversion Principle (DIP)](21-Ontology.Principles#arch-dependency-inversion), [Pure Functions](21-Ontology.Principles#arch-pure-functions)

Enables
[Regression Safety](22-Ontology.Lexicon#lex-regression-safety)

In tension with
[Encapsulation Extremes](22-Ontology.Lexicon#lex-encapsulation-extremes)

Conflicts with
[Hidden Dependencies](22-Ontology.Lexicon#lex-hidden-dependencies), [Test Pyramid Inversion](21-Ontology.Principles#arch-test-pyramid-inversion)

Referenced by
[Ports and Adapters Architecture](21-Ontology.Principles#arch-ports-and-adapters-architecture), [Hexagonal Architecture](21-Ontology.Principles#arch-hexagonal-architecture), [Clean Architecture](21-Ontology.Principles#arch-clean-architecture), [Interface-Based Design](21-Ontology.Principles#arch-interface-based-design), [Postconditions](21-Ontology.Principles#arch-postconditions), [Single Responsibility Principle (SRP)](21-Ontology.Principles#arch-single-responsibility), [High Cohesion](21-Ontology.Principles#arch-high-cohesion), [Referential Transparency](21-Ontology.Principles#arch-referential-transparency), [Pure Functions](21-Ontology.Principles#arch-pure-functions), [Singleton Pattern](21-Ontology.Principles#arch-singleton-pattern), [Dependency Injection](21-Ontology.Principles#arch-dependency-injection), [Service Locator Pattern](21-Ontology.Principles#arch-service-locator-pattern), [Stateless Processing](21-Ontology.Principles#arch-stateless-processing), [State Isolation](21-Ontology.Principles#arch-state-isolation), [Controlled Side Effects](21-Ontology.Principles#arch-controlled-side-effects)

Tensions
[Testability Encapsulation Extremes](25-Ontology.Schema#tension-encapsulation-extremes-testability)

Violated by
hardcoded dependencies, [global state](22-Ontology.Lexicon#lex-global-state), nondeterminism

Detected by
difficult setup, excessive mocking, flaky tests

Measured by
test setup complexity, coverage, flake rate

Refactored by
Inject Dependencies, Isolate Side Effects

Enforced by
test gates, [architecture review](21-Ontology.Principles#arch-architecture-review)

Before

```typescript
function createFoo(name: string) {
  return fooDb.save({ id: crypto.randomUUID(), name, createdAt: new Date() });
}
```

After

```typescript
function createFoo(name: string, ids: IdSource, clock: Clock, store: FooStore) {
  return store.save({ id: ids.nextFooId(), name, createdAt: clock.now() });
}
```

### Validation

- Kind: [activity](25-Ontology.Schema#kind-activity)
- Severity: mandatory
- Scope: input, behavior, requirement
- Layer: [Computation Core](25-Ontology.Schema#layer-computation-core)

Details

Requires
[Acceptance Criteria](22-Ontology.Lexicon#lex-acceptance-criteria)

Reinforces
[Correctness](21-Ontology.Principles#arch-correctness)

Enables
[Fitness for Use](22-Ontology.Lexicon#lex-fitness-for-use)

In tension with
[Iteration Speed](22-Ontology.Lexicon#lex-iteration-speed)

Conflicts with
[Assumption-Driven Delivery](22-Ontology.Lexicon#lex-assumption-driven-delivery)

Referenced by
[Invariants](21-Ontology.Principles#arch-invariants), [Correctness](21-Ontology.Principles#arch-correctness), [Fail Fast](21-Ontology.Principles#arch-fail-fast), [Self-Describing Structures](21-Ontology.Principles#arch-self-describing-structures), [Metadata-Driven Design](21-Ontology.Principles#arch-metadata-driven-design), [Canonicalization](21-Ontology.Principles#arch-canonicalization), [Consistency](21-Ontology.Principles#arch-consistency)

Tensions
[Validation Iteration Speed](25-Ontology.Schema#tension-iteration-speed-validation)

Violated by
unvalidated user/system assumptions

Detected by
missing acceptance tests

Measured by
acceptance coverage

Refactored by
Add Validation Rules, Add Acceptance Tests

Enforced by
CI gates, QA policy

Before

```typescript
function createFoo(input: any) {
  return fooStore.save(input);
}
```

After

```typescript
function createFoo(input: unknown) {
  const foo = CreateFooSchema.parse(input);
  return fooStore.save(foo);
}
```

### Verification

- Kind: [activity](25-Ontology.Schema#kind-activity)
- Severity: mandatory
- Scope: implementation, system
- Layer: [Computation Core](25-Ontology.Schema#layer-computation-core)

Details

Requires
[Specification](22-Ontology.Lexicon#lex-specification)

Reinforces
[Correctness](21-Ontology.Principles#arch-correctness)

Enables
[Specification Compliance](22-Ontology.Lexicon#lex-specification-compliance)

In tension with
[Cost](22-Ontology.Lexicon#lex-cost)

Conflicts with
[Untested Implementation](22-Ontology.Lexicon#lex-untested-implementation)

Referenced by
[Repeatability](21-Ontology.Principles#arch-repeatability)

Tensions
[Verification Cost](25-Ontology.Schema#tension-cost-verification)

Violated by
code lacking spec conformance checks

Detected by
missing tests/static checks

Measured by
verification coverage

Refactored by
Add Tests, Add Static Checks

Enforced by
CI gates

Before

```typescript
await fooStore.save(foo);
return { ok: true };
```

After

```typescript
await fooStore.save(foo);
const persisted = await fooStore.find(foo.id);
if (!persisted || persisted.version !== foo.version)
  throw new Error("verification failed");
return { ok: true } as const;
```

## Creational Patterns

Every principle in this category is listed as a record. Each record carries its kind, its severity, the scopes it applies at and the layer it lives in, then the edge relations that join it to other records, the records that point back at it, the contracts that answer to it and the tensions it takes part in. The descriptors say how it is violated, detected, measured, repaired and enforced. Where the record carries one, an exemplar shows the shape before and after the principle is applied.

Relations diagram

The relations inside this category.

```mermaid
flowchart LR
n_factory_pattern["Factory Pattern"]
n_factory_method_pattern["Factory Method Pattern"]
n_abstract_factory_pattern["Abstract Factory Pattern"]
n_builder_pattern["Builder Pattern"]
n_prototype_pattern["Prototype Pattern"]
n_singleton_pattern["Singleton Pattern"]
```

### Factory Pattern

- Kind: [pattern](25-Ontology.Schema#kind-pattern)
- Severity: recommended
- Scope: object creation, module
- Layer: [Design Patterns Core](25-Ontology.Schema#layer-design-patterns-core)

Details

Requires
[Creation Variation](22-Ontology.Lexicon#lex-creation-variation)

Reinforces
[Open/Closed Principle (OCP)](21-Ontology.Principles#arch-open-closed), [Encapsulation](21-Ontology.Principles#arch-encapsulation)

Enables
[Polymorphic Construction](22-Ontology.Lexicon#lex-polymorphic-construction)

In tension with
[Simplicity](22-Ontology.Lexicon#lex-simplicity)

Conflicts with
[Scattered Construction Logic](22-Ontology.Lexicon#lex-scattered-construction-logic)

Referenced by
[Registry Pattern](21-Ontology.Principles#arch-registry-pattern)

Tensions
[Factory Pattern Simplicity](25-Ontology.Schema#tension-factory-pattern-simplicity)

Violated by
duplicated conditional construction

Detected by
repeated constructors/switches

Measured by
construction duplication count

Refactored by
Extract Factory

Enforced by
creation policy review

Before

```typescript
const foo = new Foo("foo", 0, [], new Date(), "draft");
```

After

```typescript
function makeFoo(name: string): Foo {
  return new Foo(fooId(), name, 0, [], clock.now(), "draft");
}
```

### Factory Method Pattern

- Kind: [pattern](25-Ontology.Schema#kind-pattern)
- Severity: contextual
- Scope: class hierarchy, framework
- Layer: [Design Patterns Core](25-Ontology.Schema#layer-design-patterns-core)

Details

Requires
[Subclass-Controlled Creation](22-Ontology.Lexicon#lex-subclass-controlled-creation)

Reinforces
[Open/Closed Principle (OCP)](21-Ontology.Principles#arch-open-closed)

Enables
[Deferred Instantiation](22-Ontology.Lexicon#lex-deferred-instantiation)

In tension with
[Inheritance Complexity](22-Ontology.Lexicon#lex-inheritance-complexity)

Conflicts with
[Concrete Constructor Coupling](22-Ontology.Lexicon#lex-concrete-constructor-coupling)

Tensions
[Factory Method Pattern Inheritance Complexity](25-Ontology.Schema#tension-factory-method-pattern-inheritance-complexity)

Violated by
fixed construction in base workflow

Detected by
base class directly instantiates variant

Measured by
variant construction duplication

Refactored by
Introduce Factory Method

Enforced by
[design review](21-Ontology.Principles#arch-design-review)

Before

```typescript
class FooImporter {
  import(raw: string) {
    return new JsonFooParser().parse(raw);
  }
}
```

After

```typescript
abstract class FooImporter {
  protected abstract parser(): FooParser;
  import(raw: string) {
    return this.parser().parse(raw);
  }
}
class JsonFooImporter extends FooImporter {
  protected parser() {
    return new JsonFooParser();
  }
}
```

### Abstract Factory Pattern

- Kind: [pattern](25-Ontology.Schema#kind-pattern)
- Severity: contextual
- Scope: product family, component
- Layer: [Design Patterns Core](25-Ontology.Schema#layer-design-patterns-core)

Details

Requires
[Related Product Variants](22-Ontology.Lexicon#lex-related-product-variants)

Reinforces
[Interchangeability](21-Ontology.Principles#arch-interchangeability)

Enables
[Family-Level Replacement](22-Ontology.Lexicon#lex-family-level-replacement)

In tension with
[Boilerplate](22-Ontology.Lexicon#lex-boilerplate)

Conflicts with
[Mixed Product Families](22-Ontology.Lexicon#lex-mixed-product-families)

Tensions
[Abstract Factory Pattern Boilerplate](25-Ontology.Schema#tension-abstract-factory-pattern-boilerplate)

Violated by
incompatible product combinations

Detected by
manual selection of related product classes

Measured by
family mismatch defects

Refactored by
Introduce Abstract Factory

Enforced by
factory conformance tests

Before

```typescript
const store = env === "test" ? new MemoryFooStore() : new SqlFooStore();
const bus = env === "test" ? new MemoryFooBus() : new KafkaFooBus();
```

After

```typescript
interface FooPlatformFactory {
  store(): FooStore;
  bus(): FooBus;
}
class TestFooPlatformFactory implements FooPlatformFactory {
  store() {
    return new MemoryFooStore();
  }
  bus() {
    return new MemoryFooBus();
  }
}
```

### Builder Pattern

- Kind: [pattern](25-Ontology.Schema#kind-pattern)
- Severity: recommended
- Scope: object construction, API
- Layer: [Design Patterns Core](25-Ontology.Schema#layer-design-patterns-core)

Details

Requires
[Complex Construction](22-Ontology.Lexicon#lex-complex-construction)

Reinforces
[Intent-Revealing Interface](21-Ontology.Principles#arch-intent-revealing-interface)

Enables
[Valid Object Creation](22-Ontology.Lexicon#lex-valid-object-creation)

In tension with
[Boilerplate](22-Ontology.Lexicon#lex-boilerplate)

Conflicts with
[Telescoping Constructor](22-Ontology.Lexicon#lex-telescoping-constructor)

Tensions
[Builder Pattern Boilerplate](25-Ontology.Schema#tension-boilerplate-builder-pattern)

Violated by
constructors with many optional params

Detected by
high-arity constructors

Measured by
constructor parameter count

Refactored by
Introduce Builder

Enforced by
API review

Before

```typescript
const foo = new Foo("foo_1", "Foo", [], 0, false, undefined, "draft");
```

After

```typescript
const foo = new FooBuilder()
  .withId("foo_1")
  .withName("Foo")
  .withStatus("draft")
  .build();
```

### Prototype Pattern

- Kind: [pattern](25-Ontology.Schema#kind-pattern)
- Severity: contextual
- Scope: object creation, runtime
- Layer: [Design Patterns Core](25-Ontology.Schema#layer-design-patterns-core)

Details

Requires
[Cloneable Template Object](22-Ontology.Lexicon#lex-cloneable-template-object)

Reinforces
[Runtime Extensibility](21-Ontology.Principles#arch-runtime-extensibility)

Enables
[Dynamic Object Creation](22-Ontology.Lexicon#lex-dynamic-object-creation)

In tension with
[Copy Semantics](22-Ontology.Lexicon#lex-copy-semantics)

Conflicts with
[Complex Factory Hierarchies](22-Ontology.Lexicon#lex-complex-factory-hierarchies)

Tensions
[Prototype Pattern Copy Semantics](25-Ontology.Schema#tension-copy-semantics-prototype-pattern)

Violated by
expensive repeated setup

Detected by
duplicate initialization flows

Measured by
initialization duplication/cost

Refactored by
Introduce Prototype, Add Clone Semantics

Enforced by
clone tests

Before

```typescript
function copyFoo(foo: Foo) {
  return new Foo(
    foo.id,
    foo.name,
    [...foo.tags],
    foo.settings.theme,
    foo.settings.mode,
  );
}
```

After

```typescript
class FooPrototype {
  constructor(private readonly base: Foo) {}
  clone(overrides: Partial<Foo> = {}): Foo {
    return structuredClone({ ...this.base, ...overrides });
  }
}
const template = new FooPrototype(await buildExpensiveFoo());
const draft = template.clone({ name: "quick" });
```

### Singleton Pattern

- Kind: [pattern](25-Ontology.Schema#kind-pattern)
- Severity: contextual/discouraged unless justified
- Scope: object creation, lifetime, composition root
- Layer: [Design Patterns Core](25-Ontology.Schema#layer-design-patterns-core)

Details

Requires
[Single-Instance Need](22-Ontology.Lexicon#lex-single-instance-need)

Reinforces
[Controlled Instantiation](22-Ontology.Lexicon#lex-controlled-instantiation)

Enables
[Shared Resource Access](22-Ontology.Lexicon#lex-shared-resource-access)

In tension with
[Testability](21-Ontology.Principles#arch-testability), [Dependency Injection](21-Ontology.Principles#arch-dependency-injection)

Conflicts with
[Global Mutable State](22-Ontology.Lexicon#lex-global-mutable-state)

Tensions
[Singleton Pattern Testability](25-Ontology.Schema#tension-singleton-pattern-testability), [Singleton Pattern Dependency Injection](25-Ontology.Schema#tension-dependency-injection-singleton-pattern)

Violated by
a global mutable instance reached from anywhere

Detected by
static global access to a shared service

Measured by
global-instance reach-in count

Refactored by
Compose Single Instance at the Root, Inject It

Enforced by
composition-root review

Before

```typescript
let instance: FooService | undefined;
function getFooService() {
  return (instance ??= new FooService());
}
```

After

```typescript
class FooService {}
export function composeApp() {
  const fooService = new FooService();
  return { fooService, fooController: new FooController(fooService) };
}
```

## Domain Architecture

Every principle in this category is listed as a record. Each record carries its kind, its severity, the scopes it applies at and the layer it lives in, then the edge relations that join it to other records, the records that point back at it, the contracts that answer to it and the tensions it takes part in. The descriptors say how it is violated, detected, measured, repaired and enforced. Where the record carries one, an exemplar shows the shape before and after the principle is applied.

Relations diagram

The relations inside this category.

```mermaid
flowchart LR
n_domain_driven_design["Domain-Driven Design (DDD)"]
n_domain_model["Domain Model"]
n_bounded_context["Bounded Context"]
n_context_mapping["Context Mapping"]
n_anti_corruption_layer["Anti-Corruption Layer"]
n_explicit_boundaries["Explicit Boundaries"]
n_aggregate["Aggregate"]
n_value_object["Value Object"]
n_entity["Entity"]
n_domain_service["Domain Service"]
n_domain_driven_design --> n_bounded_context
n_domain_driven_design --> n_domain_model
n_bounded_context --> n_explicit_boundaries
n_bounded_context --> n_context_mapping
n_context_mapping --> n_bounded_context
n_context_mapping --> n_explicit_boundaries
n_context_mapping --> n_anti_corruption_layer
n_aggregate --> n_explicit_boundaries
n_entity --> n_domain_model
n_entity -.-> n_value_object
n_domain_service --> n_domain_model
n_domain_service -.-> n_aggregate
```

### Domain-Driven Design (DDD)

- Kind: [style](25-Ontology.Schema#kind-style)
- Severity: contextual
- Scope: domain, bounded context, system
- Aliases: DDD
- Layer: [Domain Modeling](25-Ontology.Schema#layer-domain-modeling)

Details

Requires
[Ubiquitous Language](21-Ontology.Principles#arch-ubiquitous-language), [Bounded Context](21-Ontology.Principles#arch-bounded-context)

Reinforces
[Domain Model](21-Ontology.Principles#arch-domain-model), [Semantic Consistency](21-Ontology.Principles#arch-semantic-consistency)

Enables
[Domain Alignment](22-Ontology.Lexicon#lex-domain-alignment)

In tension with
[Simple CRUD](22-Ontology.Lexicon#lex-simple-crud)

Conflicts with
[Anemic Transaction Script](22-Ontology.Lexicon#lex-anemic-transaction-script)

Referenced by
[Domain Events](21-Ontology.Principles#arch-domain-events), [Ubiquitous Language](21-Ontology.Principles#arch-ubiquitous-language)

Tensions
[Domain-Driven Design (DDD) Simple CRUD](25-Ontology.Schema#tension-domain-driven-design-ddd-simple-crud)

Violated by
domain logic in infrastructure/controllers

Detected by
anemic models, scattered business rules

Measured by
domain logic locality

Refactored by
Extract Domain Model, Add Aggregate, Split Context

Enforced by
layer rules, domain tests

Before

```typescript
function updateFoo(row: FooRow, name: string) {
  row.name = name;
  row.updated_at = Date.now();
  return fooTable.save(row);
}
```

After

```typescript
class Foo {
  private constructor(
    readonly id: FooId,
    private name: string,
  ) {}
  rename(name: FooName) {
    this.name = name.value;
  }
}
foo.rename(FooName.create(name));
```

### Domain Model

- Kind: [artifact](25-Ontology.Schema#kind-artifact)
- Severity: contextual
- Scope: domain, bounded context
- Layer: [Domain Modeling](25-Ontology.Schema#layer-domain-modeling)

Details

Requires
[Ubiquitous Language](21-Ontology.Principles#arch-ubiquitous-language), [Invariants](21-Ontology.Principles#arch-invariants)

Reinforces
[Correctness](21-Ontology.Principles#arch-correctness), [Semantic Contracts](21-Ontology.Principles#arch-semantic-contracts)

Enables
[Business Rule Encapsulation](22-Ontology.Lexicon#lex-business-rule-encapsulation)

In tension with
[Persistence Simplicity](22-Ontology.Lexicon#lex-persistence-simplicity)

Conflicts with
[Anemic Model](22-Ontology.Lexicon#lex-anemic-model)

Referenced by
[Semantic Contracts](21-Ontology.Principles#arch-semantic-contracts), [Domain-Driven Design (DDD)](21-Ontology.Principles#arch-domain-driven-design), [Entity](21-Ontology.Principles#arch-entity), [Domain Service](21-Ontology.Principles#arch-domain-service), [Domain Events](21-Ontology.Principles#arch-domain-events)

Tensions
[Domain Model Persistence Simplicity](25-Ontology.Schema#tension-domain-model-persistence-simplicity)

Violated by
business rules outside domain objects/services

Detected by
procedural domain logic in services/controllers

Measured by
rule locality, invariant coverage

Refactored by
Move Logic to Domain, Add Value Object, Add Aggregate

Enforced by
domain layer rules, [tests](22-Ontology.Lexicon#lex-tests)

Before

```typescript
type Foo = { status: string; count: number };
function closeFoo(foo: Foo) {
  foo.status = "closed";
}
```

After

```typescript
class Foo {
  #status: "open" | "closed" = "open";
  close() {
    if (this.#status === "closed") throw new Error("Foo already closed");
    this.#status = "closed";
  }
}
```

### Bounded Context

- Kind: [constraint](25-Ontology.Schema#kind-constraint)
- Severity: recommended
- Scope: domain, service, team
- Aliases: Bounded Contexts
- Layer: [Domain Modeling](25-Ontology.Schema#layer-domain-modeling)

Details

Requires
[Explicit Boundaries](21-Ontology.Principles#arch-explicit-boundaries), [Ubiquitous Language](21-Ontology.Principles#arch-ubiquitous-language)

Reinforces
[Modularity](21-Ontology.Principles#arch-modularity), [Autonomy](21-Ontology.Principles#arch-autonomy)

Enables
[Context Mapping](21-Ontology.Principles#arch-context-mapping), [Microservices](21-Ontology.Principles#arch-microservices)

In tension with
[Cross-Context Reuse](22-Ontology.Lexicon#lex-cross-context-reuse)

Conflicts with
[Shared Global Model](22-Ontology.Lexicon#lex-shared-global-model)

Referenced by
[Package by Feature](21-Ontology.Principles#arch-package-by-feature), [Microservices](21-Ontology.Principles#arch-microservices), [Domain-Driven Design (DDD)](21-Ontology.Principles#arch-domain-driven-design), [Context Mapping](21-Ontology.Principles#arch-context-mapping)

Tensions
[Bounded Context Cross-Context Reuse](25-Ontology.Schema#tension-bounded-context-cross-context-reuse)

Violated by
cross-context model leakage

Detected by
shared domain entities across contexts

Measured by
context coupling

Refactored by
Split Model, Add Anti-Corruption Layer, Define Context Map

Enforced by
package/service boundaries

Before

```typescript
type FooStatus = "A" | "D";
function priceBar(status: FooStatus) {
  return status === "A" ? 10 : 0;
}
```

After

```typescript
type FooStatus = "active" | "disabled";
type BarEligibility = "eligible" | "ineligible";
function toBarEligibility(status: FooStatus): BarEligibility {
  return status === "active" ? "eligible" : "ineligible";
}
```

### Context Mapping

- Kind: [activity](25-Ontology.Schema#kind-activity)
- Severity: recommended
- Scope: bounded contexts, integration
- Layer: [Domain Modeling](25-Ontology.Schema#layer-domain-modeling)

Details

Requires
[Bounded Context](21-Ontology.Principles#arch-bounded-context), [Relationship Semantics](22-Ontology.Lexicon#lex-relationship-semantics)

Reinforces
[Explicit Boundaries](21-Ontology.Principles#arch-explicit-boundaries), [Integration Clarity](22-Ontology.Lexicon#lex-integration-clarity)

Enables
[Anti-Corruption Layer](21-Ontology.Principles#arch-anti-corruption-layer)

In tension with
[Documentation Overhead](22-Ontology.Lexicon#lex-documentation-overhead)

Conflicts with
[Implicit Integration](22-Ontology.Lexicon#lex-implicit-integration)

Referenced by
[Bounded Context](21-Ontology.Principles#arch-bounded-context)

Tensions
[Context Mapping Documentation Overhead](25-Ontology.Schema#tension-context-mapping-documentation-overhead)

Violated by
undocumented service/domain relationships

Detected by
unclear ownership, ambiguous integration flows

Measured by
undocumented dependency count

Refactored by
Define Context Map, Classify Upstream/Downstream

Enforced by
architecture docs, dependency reviews

Before

```typescript
fooService.writeDirectly(barDatabase, foo);
barService.readDirectly(fooDatabase, foo.id);
```

After

```typescript
const contextMap = {
  upstream: "FooContext",
  downstream: "BarContext",
  relationship: "published-language",
} as const;
fooEvents.publish(toBarIntegrationEvent(foo));
```

### Anti-Corruption Layer

- Kind: [pattern](25-Ontology.Schema#kind-pattern)
- Severity: recommended
- Scope: integration, bounded context boundary
- Layer: [Domain Modeling](25-Ontology.Schema#layer-domain-modeling)

Details

Requires
[Explicit Boundary](22-Ontology.Lexicon#lex-explicit-boundary), [Translation Model](22-Ontology.Lexicon#lex-translation-model)

Reinforces
[Domain Purity](22-Ontology.Lexicon#lex-domain-purity), [Low Coupling](21-Ontology.Principles#arch-low-coupling)

Enables
[Legacy/System Integration](22-Ontology.Lexicon#lex-legacy-system-integration)

In tension with
[Mapping Overhead](22-Ontology.Lexicon#lex-mapping-overhead)

Conflicts with
[Shared Model Coupling](22-Ontology.Lexicon#lex-shared-model-coupling), [Vendor Lock-In Leakage](21-Ontology.Principles#arch-vendor-lock-in-leakage)

Referenced by
[Context Mapping](21-Ontology.Principles#arch-context-mapping), [Adapter Pattern](21-Ontology.Principles#arch-adapter-pattern)

Contracts
[Anti-Corruption Layer Over Cross-Context Leak](23-Ontology.Algorithms#algo-no-leaky-context)

Tensions
[Anti-Corruption Layer Mapping Overhead](25-Ontology.Schema#tension-anti-corruption-layer-mapping-overhead)

Violated by
external model leaking into domain

Detected by
external DTOs used in domain layer

Measured by
leakage count, adapter coverage

Refactored by
Add Translator, Add Adapter, Introduce Boundary DTO

Enforced by
import rules, layer tests

Before

```typescript
function createBar(fooResponse: FooApiResponse) {
  return barService.create({ foo_status: fooResponse.state_code });
}
```

After

```typescript
type BarInput = { eligible: boolean };
function fromFoo(response: FooApiResponse): BarInput {
  return { eligible: response.state_code === "A" };
}
barService.create(fromFoo(fooResponse));
```

### Explicit Boundaries

- Kind: [principle](25-Ontology.Schema#kind-principle)
- Severity: mandatory
- Scope: module, component, service, domain
- Layer: [Domain Modeling](25-Ontology.Schema#layer-domain-modeling)

Details

Requires
[Stable Interfaces](21-Ontology.Principles#arch-stable-interfaces), [Ownership](22-Ontology.Lexicon#lex-ownership)

Reinforces
[Modularity](21-Ontology.Principles#arch-modularity), [Encapsulation](21-Ontology.Principles#arch-encapsulation)

Enables
[Replaceability](21-Ontology.Principles#arch-replaceability), [Governance](21-Ontology.Principles#arch-governance)

In tension with
[Cross-Cutting Concerns](22-Ontology.Lexicon#lex-cross-cutting-concerns)

Conflicts with
[Boundary Leakage](21-Ontology.Principles#arch-boundary-leakage)

Referenced by
[Single Responsibility Principle (SRP)](21-Ontology.Principles#arch-single-responsibility), [Separation of Concerns](21-Ontology.Principles#arch-separation-of-concerns), [High Cohesion](21-Ontology.Principles#arch-high-cohesion), [Modularity](21-Ontology.Principles#arch-modularity), [Independence](21-Ontology.Principles#arch-independence), [Bounded Context](21-Ontology.Principles#arch-bounded-context), [Context Mapping](21-Ontology.Principles#arch-context-mapping), [Aggregate](21-Ontology.Principles#arch-aggregate), [Declared Jurisdiction](21-Ontology.Principles#arch-declared-jurisdiction)

Tensions
[Explicit Boundaries Cross-Cutting Concerns](25-Ontology.Schema#tension-cross-cutting-concerns-explicit-boundaries)

Violated by
internal imports, shared mutable internals

Detected by
forbidden imports, [cyclic dependencies](22-Ontology.Lexicon#lex-cyclic-dependencies)

Measured by
boundary violation count

Refactored by
Move Code, Extract API, Restrict Exports

Enforced by
module rules, architecture tests

Before

```typescript
import { fooDatabase } from "../../foo/infrastructure/database";
export function loadBar(id: string) {
  return fooDatabase.query(id);
}
```

After

```typescript
export interface FooGateway {
  find(id: FooId): Promise<FooSnapshot>;
}
export function loadBar(id: FooId, foos: FooGateway) {
  return foos.find(id);
}
```

### Aggregate

- Kind: [pattern](25-Ontology.Schema#kind-pattern)
- Severity: contextual
- Scope: domain, consistency boundary, bounded context
- Layer: [Domain Modeling](25-Ontology.Schema#layer-domain-modeling)

Details

Requires
[Explicit Boundaries](21-Ontology.Principles#arch-explicit-boundaries)

Reinforces
[Invariants](21-Ontology.Principles#arch-invariants), [Encapsulation](21-Ontology.Principles#arch-encapsulation)

Enables
[Transactional Consistency Boundary](22-Ontology.Lexicon#lex-transactional-consistency-boundary), [Root-Guarded Invariants](22-Ontology.Lexicon#lex-root-guarded-invariants)

In tension with
[Aggregate Size](22-Ontology.Lexicon#lex-aggregate-size)

Conflicts with
[Anemic Domain Model](21-Ontology.Principles#arch-anemic-domain-model)

Referenced by
[Domain Service](21-Ontology.Principles#arch-domain-service)

Tensions
[Aggregate Aggregate Size](25-Ontology.Schema#tension-aggregate-aggregate-size)

Violated by
invariants enforced by services outside the entity cluster

Detected by
cross-entity invariant checks scattered in services

Measured by
out-of-aggregate invariant enforcement count

Refactored by
Define Aggregate Root, Enforce Invariants Within

Enforced by
domain model review

Before

```typescript
fooOrder.total -= item.price;
fooOrderItems.delete(item.id);
```

After

```typescript
class FooOrder {
  #items: FooItem[] = [];
  #total = 0;
  removeItem(id: FooItemId) {
    this.#items = this.#items.filter((item) => item.id !== id);
    this.#total = this.#items.reduce((sum, item) => sum + item.price, 0);
  }
}
```

### Value Object

- Kind: [pattern](25-Ontology.Schema#kind-pattern)
- Severity: recommended
- Scope: domain, modeling, immutability
- Layer: [Domain Modeling](25-Ontology.Schema#layer-domain-modeling)

Details

Requires
[Value Equality](22-Ontology.Lexicon#lex-value-equality)

Reinforces
[Immutability](21-Ontology.Principles#arch-immutability), [Encapsulation](21-Ontology.Principles#arch-encapsulation)

Enables
[Self-Validating Values](22-Ontology.Lexicon#lex-self-validating-values), [Side-Effect-Free Equality](22-Ontology.Lexicon#lex-side-effect-free-equality)

In tension with
[Object Count](22-Ontology.Lexicon#lex-object-count)

Conflicts with
[Primitive Obsession](21-Ontology.Principles#arch-primitive-obsession), [Data Clumps](21-Ontology.Principles#arch-data-clumps), [Long Parameter List](21-Ontology.Principles#arch-long-parameter-list)

Referenced by
[Entity](21-Ontology.Principles#arch-entity)

Tensions
[Value Object Object Count](25-Ontology.Schema#tension-object-count-value-object)

Violated by
domain concepts carried as bare primitives

Detected by
repeated validation of the same primitive shape

Measured by
primitive-typed domain concept count

Refactored by
Introduce Value Object

Enforced by
domain model review

Before

```typescript
function priceFoo(amount: number, currency: string) {
  return { amount, currency };
}
```

After

```typescript
class Money {
  private constructor(
    readonly amount: number,
    readonly currency: string,
  ) {}
  static of(amount: number, currency: string): Money {
    if (amount < 0) throw new Error("negative money");
    return new Money(amount, currency);
  }
  equals(other: Money) {
    return this.amount === other.amount && this.currency === other.currency;
  }
  add(other: Money): Money {
    return Money.of(this.amount + other.amount, this.currency);
  }
}
```

### Entity

- Kind: [pattern](25-Ontology.Schema#kind-pattern)
- Severity: contextual
- Scope: domain, identity, lifecycle
- Layer: [Domain Modeling](25-Ontology.Schema#layer-domain-modeling)

Details

Requires
[Stable Identity](22-Ontology.Lexicon#lex-stable-identity)

Reinforces
[Domain Model](21-Ontology.Principles#arch-domain-model), [Encapsulation](21-Ontology.Principles#arch-encapsulation)

Enables
[Identity-Based Equality](22-Ontology.Lexicon#lex-identity-based-equality), [Lifecycle Tracking](22-Ontology.Lexicon#lex-lifecycle-tracking)

In tension with
[Value Object](21-Ontology.Principles#arch-value-object)

Conflicts with
[Anemic Domain Model](21-Ontology.Principles#arch-anemic-domain-model)

Tensions
[Entity Value Object](25-Ontology.Schema#tension-entity-value-object)

Violated by
identity equated by attribute comparison

Detected by
equality by field value where identity is meant

Measured by
attribute-equality misuse count

Refactored by
Model Identity Explicitly

Enforced by
domain model review

Before

```typescript
type Foo = { id: string; name: string; status: string };
foo.status = "active";
```

After

```typescript
class Foo {
  constructor(
    readonly id: FooId,
    private name: string,
    private status: FooStatus,
  ) {}
  equals(other: Foo) {
    return this.id === other.id;
  }
  activate() {
    this.status = "active";
  }
}
```

### Domain Service

- Kind: [pattern](25-Ontology.Schema#kind-pattern)
- Severity: contextual
- Scope: domain, behavior, coordination
- Layer: [Domain Modeling](25-Ontology.Schema#layer-domain-modeling)

Details

Requires
[Domain Model](21-Ontology.Principles#arch-domain-model)

Reinforces
[Single Responsibility Principle (SRP)](21-Ontology.Principles#arch-single-responsibility), [Ubiquitous Language](21-Ontology.Principles#arch-ubiquitous-language)

Enables
[Cross-Entity Domain Logic](22-Ontology.Lexicon#lex-cross-entity-domain-logic)

In tension with
[Aggregate](21-Ontology.Principles#arch-aggregate)

Conflicts with
[Fat Controller](21-Ontology.Principles#arch-fat-controller), [Transaction Script Sprawl](21-Ontology.Principles#arch-transaction-script-sprawl)

Tensions
[Domain Service Aggregate](25-Ontology.Schema#tension-aggregate-domain-service)

Violated by
multi-entity domain rules living in controllers

Detected by
domain logic in application/transport layers

Measured by
misplaced domain-rule count

Refactored by
Extract Domain Service

Enforced by
domain model review

Before

```typescript
class FooAccount {
  transferTo(other: FooAccount, amount: number) {
    this.balance -= amount;
    other.balance += amount;
  }
}
```

After

```typescript
class FooTransferService {
  transfer(from: FooAccount, to: FooAccount, amount: Money) {
    from.withdraw(amount);
    to.deposit(amount);
  }
}
```

## Error Handling / Resilience

Every principle in this category is listed as a record. Each record carries its kind, its severity, the scopes it applies at and the layer it lives in, then the edge relations that join it to other records, the records that point back at it, the contracts that answer to it and the tensions it takes part in. The descriptors say how it is violated, detected, measured, repaired and enforced. Where the record carries one, an exemplar shows the shape before and after the principle is applied.

Relations diagram

The relations inside this category.

```mermaid
flowchart LR
n_defensive_programming["Defensive Programming"]
n_fail_fast["Fail Fast"]
n_fail_safe["Fail Safe"]
n_fail_secure["Fail Secure"]
n_graceful_degradation["Graceful Degradation"]
n_fault_tolerance["Fault Tolerance"]
n_resilience["Resilience"]
n_robustness_principle["Robustness Principle"]
n_error_handling["Error Handling"]
n_error_boundaries["Error Boundaries"]
n_fallback_pattern["Fallback Pattern"]
n_retry_pattern["Retry Pattern"]
n_timeout_pattern["Timeout Pattern"]
n_circuit_breaker_pattern["Circuit Breaker Pattern"]
n_bulkhead_pattern["Bulkhead Pattern"]
n_backpressure["Backpressure"]
n_defensive_programming --> n_error_handling
n_defensive_programming --> n_fail_fast
n_fail_fast -.-> n_graceful_degradation
n_fail_safe --> n_resilience
n_graceful_degradation --> n_fault_tolerance
n_fault_tolerance --> n_error_handling
n_fault_tolerance --> n_resilience
n_resilience --> n_fault_tolerance
n_error_handling --> n_resilience
n_error_boundaries --> n_resilience
n_fallback_pattern --> n_graceful_degradation
n_retry_pattern --> n_fault_tolerance
n_circuit_breaker_pattern --> n_fault_tolerance
n_circuit_breaker_pattern --> n_backpressure
n_backpressure --> n_resilience
```

### Defensive Programming

- Kind: [principle](25-Ontology.Schema#kind-principle)
- Severity: mandatory
- Scope: function, module, boundary
- Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Details

Requires
[Input Validation](21-Ontology.Principles#arch-input-validation), [Error Handling](21-Ontology.Principles#arch-error-handling)

Reinforces
[Robustness](22-Ontology.Lexicon#lex-robustness), [Fail Fast](21-Ontology.Principles#arch-fail-fast)

Enables
[Safe Failure](22-Ontology.Lexicon#lex-safe-failure)

In tension with
[Verbosity](22-Ontology.Lexicon#lex-verbosity)

Conflicts with
[Trusting Invalid Inputs](22-Ontology.Lexicon#lex-trusting-invalid-inputs)

Tensions
[Defensive Programming Verbosity](25-Ontology.Schema#tension-defensive-programming-verbosity)

Violated by
unchecked assumptions

Detected by
null/empty/range unsafe access

Measured by
guard coverage, runtime exception rate

Refactored by
Add Guards, Validate Inputs

Enforced by
linting, [tests](22-Ontology.Lexicon#lex-tests)

Before

```typescript
function renameFoo(foo: Foo, name: string) {
  foo.name = name.trim();
}
```

After

```typescript
function renameFoo(foo: Foo | undefined, name: unknown) {
  if (!foo) throw new Error("Foo required");
  if (typeof name !== "string" || name.trim().length === 0)
    throw new Error("valid name required");
  return { ...foo, name: name.trim() };
}
```

### Fail Fast

- Kind: [principle](25-Ontology.Schema#kind-principle)
- Severity: recommended
- Scope: input, startup, invariant boundary
- Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Details

Requires
[Preconditions](21-Ontology.Principles#arch-preconditions), [Validation](21-Ontology.Principles#arch-validation)

Reinforces
[Correctness](21-Ontology.Principles#arch-correctness), [Observability](21-Ontology.Principles#arch-observability)

Enables
[Early Defect Detection](22-Ontology.Lexicon#lex-early-defect-detection)

In tension with
[Graceful Degradation](21-Ontology.Principles#arch-graceful-degradation)

Conflicts with
[Silent Failure](22-Ontology.Lexicon#lex-silent-failure), [Silent Data Corruption](21-Ontology.Principles#arch-silent-data-corruption)

Referenced by
[Preconditions](21-Ontology.Principles#arch-preconditions), [Defensive Programming](21-Ontology.Principles#arch-defensive-programming), [Schema Validation](21-Ontology.Principles#arch-schema-validation), [Input Validation](21-Ontology.Principles#arch-input-validation)

Tensions
[Fail Fast Graceful Degradation](25-Ontology.Schema#tension-fail-fast-graceful-degradation)

Violated by
swallowing invalid state

Detected by
ignored exceptions, default fallbacks masking errors

Measured by
late failure rate

Refactored by
Add Guard Clause, Throw Explicit Error

Enforced by
validation tests

Before

```typescript
const fooUrl = process.env.FOO_URL ?? "http://localhost:3000";
startFooApp(fooUrl);
```

After

```typescript
const fooUrl = process.env.FOO_URL;
if (!fooUrl) throw new Error("FOO_URL is required");
startFooApp(new URL(fooUrl));
```

### Fail Safe

- Kind: [principle](25-Ontology.Schema#kind-principle)
- Severity: mandatory
- Scope: runtime, operation, security
- Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Details

Requires
[Safe Defaults](22-Ontology.Lexicon#lex-safe-defaults)

Reinforces
[Resilience](21-Ontology.Principles#arch-resilience)

Enables
[Damage Limitation](22-Ontology.Lexicon#lex-damage-limitation)

In tension with
[Availability](22-Ontology.Lexicon#lex-availability)

Conflicts with
[Unsafe Default Continuation](22-Ontology.Lexicon#lex-unsafe-default-continuation)

Tensions
[Fail Safe Availability](25-Ontology.Schema#tension-availability-fail-safe)

Violated by
continuing in unsafe state

Detected by
fallback to unsafe behavior

Measured by
unsafe failure modes

Refactored by
Add Safe Fallback, Stop Unsafe Operation

Enforced by
failure-mode tests

Before

```typescript
try {
  await openFooGate();
} catch {
  fooGate.unlock();
}
```

After

```typescript
try {
  await openFooGate();
} catch {
  fooGate.lock();
  throw new Error("Foo gate remains locked");
}
```

### Fail Secure

- Kind: [principle](25-Ontology.Schema#kind-principle)
- Severity: mandatory
- Scope: auth, access, infrastructure
- Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Details

Requires
[Secure Defaults](22-Ontology.Lexicon#lex-secure-defaults)

Reinforces
[Security by Design](21-Ontology.Principles#arch-security-by-design)

Enables
[Deny-by-Default Behavior](22-Ontology.Lexicon#lex-deny-by-default-behavior)

In tension with
[Availability](22-Ontology.Lexicon#lex-availability)

Conflicts with
[Fail Open](22-Ontology.Lexicon#lex-fail-open)

Referenced by
[Secure by Default](21-Ontology.Principles#arch-secure-by-default)

Tensions
[Fail Secure Availability](25-Ontology.Schema#tension-availability-fail-secure)

Violated by
allowing access after auth/policy failure

Detected by
fail-open branches

Measured by
fail-open count

Refactored by
Default Deny, Add Explicit Allow

Enforced by
security tests, policy checks

Before

```typescript
function authorizeFoo(token?: string) {
  if (!token) return { role: "admin" };
  return decodeToken(token);
}
```

After

```typescript
function authorizeFoo(token?: string): FooIdentity {
  if (!token) throw new UnauthorizedError();
  const identity = verifyToken(token);
  if (!identity) throw new UnauthorizedError();
  return identity;
}
```

### Graceful Degradation

- Kind: [principle](25-Ontology.Schema#kind-principle)
- Severity: recommended
- Scope: service, UX, system
- Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Details

Requires
[Fallback](22-Ontology.Lexicon#lex-fallback), [Feature Isolation](22-Ontology.Lexicon#lex-feature-isolation)

Reinforces
[Fault Tolerance](21-Ontology.Principles#arch-fault-tolerance)

Enables
[Partial Availability](22-Ontology.Lexicon#lex-partial-availability)

In tension with
[Consistency / Feature Completeness](22-Ontology.Lexicon#lex-consistency-feature-completeness)

Conflicts with
[All-Or-Nothing Failure](22-Ontology.Lexicon#lex-all-or-nothing-failure)

Referenced by
[Fail Fast](21-Ontology.Principles#arch-fail-fast), [Fallback Pattern](21-Ontology.Principles#arch-fallback-pattern)

Tensions
[Graceful Degradation Consistency / Feature Completeness](25-Ontology.Schema#tension-consistency-feature-completeness-graceful-degradation)

Violated by
total outage from noncritical dependency failure

Detected by
critical path dependency on optional service

Measured by
partial availability under failure

Refactored by
Add Fallback, Isolate Optional Dependency

Enforced by
chaos tests

Before

```typescript
async function renderFooPage() {
  const foo = await fooService.get();
  const bar = await barRecommendations.get();
  return render(foo, bar);
}
```

After

```typescript
async function renderFooPage() {
  const foo = await fooService.get();
  const bar = await barRecommendations.get().catch(() => [] as Bar[]);
  return render(foo, bar);
}
```

### Fault Tolerance

- Kind: [quality-attribute](25-Ontology.Schema#kind-quality-attribute)
- Severity: contextual
- Scope: service, system, infrastructure
- Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Details

Requires
[Redundancy](21-Ontology.Principles#arch-redundancy), [Error Handling](21-Ontology.Principles#arch-error-handling)

Reinforces
[Resilience](21-Ontology.Principles#arch-resilience)

Enables
[Continued Operation Under Failure](22-Ontology.Lexicon#lex-continued-operation-under-failure)

In tension with
[Cost](22-Ontology.Lexicon#lex-cost)

Conflicts with
[Single Point of Failure](22-Ontology.Lexicon#lex-single-point-of-failure)

Referenced by
[Leader Election](21-Ontology.Principles#arch-leader-election), [Consensus](21-Ontology.Principles#arch-consensus), [Graceful Degradation](21-Ontology.Principles#arch-graceful-degradation), [Resilience](21-Ontology.Principles#arch-resilience), [Retry Pattern](21-Ontology.Principles#arch-retry-pattern), [Circuit Breaker Pattern](21-Ontology.Principles#arch-circuit-breaker-pattern), [Redundancy](21-Ontology.Principles#arch-redundancy), [Chaos Engineering](21-Ontology.Principles#arch-chaos-engineering), [RAID Redundancy](21-Ontology.Principles#arch-raid-redundancy)

Tensions
[Fault Tolerance Cost](25-Ontology.Schema#tension-cost-fault-tolerance)

Violated by
unrecoverable dependency failure

Detected by
no retry/failover/fallback for critical path

Measured by
failure recovery rate, [availability](22-Ontology.Lexicon#lex-availability)

Refactored by
Add Retry, [Failover](21-Ontology.Principles#arch-failover), [Redundancy](21-Ontology.Principles#arch-redundancy)

Enforced by
resilience tests

Before

```typescript
const foo = await fooReplicaA.read(id);
```

After

```typescript
const foo = await firstSuccessful([
  () => fooReplicaA.read(id),
  () => fooReplicaB.read(id),
  () => fooReplicaC.read(id),
]);
```

### Resilience

- Kind: [quality-attribute](25-Ontology.Schema#kind-quality-attribute)
- Severity: mandatory for production systems
- Scope: service, system, infrastructure
- Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Details

Requires
[Fault Tolerance](21-Ontology.Principles#arch-fault-tolerance), [Observability](21-Ontology.Principles#arch-observability)

Reinforces
[Self-Healing](22-Ontology.Lexicon#lex-self-healing), [Recovery](22-Ontology.Lexicon#lex-recovery)

Enables
[Stability Under Stress](22-Ontology.Lexicon#lex-stability-under-stress)

In tension with
[Complexity](22-Ontology.Lexicon#lex-complexity)

Conflicts with
[Brittle Architecture](22-Ontology.Lexicon#lex-brittle-architecture)

Referenced by
[Decentralization](21-Ontology.Principles#arch-decentralization), [Autonomy](21-Ontology.Principles#arch-autonomy), [Fail Safe](21-Ontology.Principles#arch-fail-safe), [Fault Tolerance](21-Ontology.Principles#arch-fault-tolerance), [Error Handling](21-Ontology.Principles#arch-error-handling), [Error Boundaries](21-Ontology.Principles#arch-error-boundaries), [Backpressure](21-Ontology.Principles#arch-backpressure), [Message Queue](21-Ontology.Principles#arch-message-queue), [Asynchronous Communication](21-Ontology.Principles#arch-asynchronous-communication), [Compensating Transaction](21-Ontology.Principles#arch-compensating-transaction), [Observability](21-Ontology.Principles#arch-observability), [Service Discovery](21-Ontology.Principles#arch-service-discovery), [Statelessness](21-Ontology.Principles#arch-statelessness), [Self-Healing Architecture](21-Ontology.Principles#arch-self-healing-architecture), [Rollback](21-Ontology.Principles#arch-rollback)

Tensions
[Resilience Complexity](25-Ontology.Schema#tension-complexity-resilience)

Violated by
cascading failures

Detected by
[failure propagation](22-Ontology.Lexicon#lex-failure-propagation), lack of isolation

Measured by
MTTR, error budget, [availability](22-Ontology.Lexicon#lex-availability)

Refactored by
Add Circuit Breaker, Bulkhead, [Retry](22-Ontology.Lexicon#lex-retry), [Timeout](22-Ontology.Lexicon#lex-timeout)

Enforced by
[chaos testing](24-Ontology.Reasoning#reason-technique-chaos-testing), SLO gates

Before

```typescript
async function loadFoo(id: FooId) {
  return remoteFoo.get(id);
}
```

After

```typescript
async function loadFoo(id: FooId) {
  return circuitBreaker.execute(() =>
    retry.withBackoff(() => remoteFoo.get(id), { attempts: 3 }),
  );
}
```

### Robustness Principle

- Kind: [principle](25-Ontology.Schema#kind-principle)
- Severity: contextual
- Scope: protocol, API, input processing
- Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Details

Requires
[Strict Output](22-Ontology.Lexicon#lex-strict-output), [Tolerant Input](22-Ontology.Lexicon#lex-tolerant-input)

Reinforces
[Compatibility](22-Ontology.Lexicon#lex-compatibility)

Enables
[Interoperability](21-Ontology.Principles#arch-interoperability)

In tension with
[Strict Validation](22-Ontology.Lexicon#lex-strict-validation)

Conflicts with
[Fragile Parsing](22-Ontology.Lexicon#lex-fragile-parsing)

Tensions
[Robustness Principle Strict Validation](25-Ontology.Schema#tension-robustness-principle-strict-validation)

Violated by
rejecting harmless compatible input variations

Detected by
parser brittleness

Measured by
compatibility failure rate

Refactored by
Normalize Input, Validate Semantics

Enforced by
compatibility test suite

Before

```typescript
function readFoo(message: any) {
  return { id: message.id, name: message.name };
}
function writeFoo(foo: Foo) {
  return { ...foo, debug: globalThis };
}
```

After

```typescript
function readFoo(message: unknown) {
  const value = FooEnvelopeSchema.parse(message);
  return { id: value.id, name: value.name };
}
function writeFoo(foo: Foo): FooEnvelopeV1 {
  return { version: 1, id: foo.id, name: foo.name };
}
```

### Error Handling

- Kind: [principle](25-Ontology.Schema#kind-principle)
- Severity: mandatory
- Scope: function, module, service
- Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Details

Requires
[Error Model](22-Ontology.Lexicon#lex-error-model), [Observability](21-Ontology.Principles#arch-observability)

Reinforces
[Resilience](21-Ontology.Principles#arch-resilience), [Correctness](21-Ontology.Principles#arch-correctness)

Enables
[Controlled Failure](22-Ontology.Lexicon#lex-controlled-failure)

In tension with
[Simplicity](22-Ontology.Lexicon#lex-simplicity)

Conflicts with
[Exception Swallowing](22-Ontology.Lexicon#lex-exception-swallowing), [Exception Control Flow](21-Ontology.Principles#arch-exception-control-flow)

Referenced by
[Defensive Programming](21-Ontology.Principles#arch-defensive-programming), [Fault Tolerance](21-Ontology.Principles#arch-fault-tolerance)

Tensions
[Error Handling Simplicity](25-Ontology.Schema#tension-error-handling-simplicity)

Violated by
ignored errors, generic catches, lost context

Detected by
empty catch blocks, unchecked result errors

Measured by
unhandled error count

Refactored by
Add Error Type, Propagate Context, Handle Explicitly

Enforced by
linting, [tests](22-Ontology.Lexicon#lex-tests)

Before

```typescript
async function loadFoo(id: FooId) {
  try {
    return await fooStore.find(id);
  } catch {
    return null;
  }
}
```

After

```typescript
type LoadFooResult =
  | { ok: true; value: Foo }
  | { ok: false; error: "NOT_FOUND" | "STORE_UNAVAILABLE" };
async function loadFoo(id: FooId): Promise<LoadFooResult> {
  return fooStore.findResult(id);
}
```

### Error Boundaries

- Kind: [pattern](25-Ontology.Schema#kind-pattern)
- Severity: recommended
- Scope: component, UI, service boundary
- Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Details

Requires
[Failure Isolation](22-Ontology.Lexicon#lex-failure-isolation)

Reinforces
[Resilience](21-Ontology.Principles#arch-resilience)

Enables
[Localized Recovery](22-Ontology.Lexicon#lex-localized-recovery)

In tension with
[Hidden Errors](22-Ontology.Lexicon#lex-hidden-errors)

Conflicts with
[Failure Propagation](22-Ontology.Lexicon#lex-failure-propagation)

Tensions
[Error Boundaries Hidden Errors](25-Ontology.Schema#tension-error-boundaries-hidden-errors)

Violated by
uncontained failures crashing whole system

Detected by
uncaught exceptions crossing boundary

Measured by
blast radius

Refactored by
Add Boundary Handler, Isolate Component

Enforced by
failure tests

Before

```typescript
function renderApp() {
  return renderFooPanel(loadFoo());
}
```

After

```typescript
function FooBoundary({ render }: { render(): View }) {
  try {
    return render();
  } catch (error) {
    return renderFooError(toFooError(error));
  }
}
const app = FooBoundary({ render: () => renderFooPanel(loadFoo()) });
```

### Fallback Pattern

- Kind: [pattern](25-Ontology.Schema#kind-pattern)
- Severity: contextual
- Scope: service, dependency call
- Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Details

Requires
[Alternate Behavior](22-Ontology.Lexicon#lex-alternate-behavior)

Reinforces
[Graceful Degradation](21-Ontology.Principles#arch-graceful-degradation)

Enables
[Partial Availability](22-Ontology.Lexicon#lex-partial-availability)

In tension with
[Stale/Reduced Results](22-Ontology.Lexicon#lex-stale-reduced-results)

Conflicts with
[Single Behavior Path](22-Ontology.Lexicon#lex-single-behavior-path)

Tensions
[Fallback Pattern Stale/Reduced Results](25-Ontology.Schema#tension-fallback-pattern-stale-reduced-results)

Violated by
no alternate path for noncritical dependency

Detected by
hard dependency in optional path

Measured by
fallback coverage

Refactored by
Add Fallback Response/Provider

Enforced by
failure injection tests

Before

```typescript
const foo = await primaryFooStore.find(id);
```

After

```typescript
const foo = await primaryFooStore
  .find(id)
  .catch(() => replicaFooStore.find(id));
if (!foo) throw new FooUnavailableError(id);
```

### Retry Pattern

- Kind: [pattern](25-Ontology.Schema#kind-pattern)
- Severity: contextual
- Scope: network, IO, message handling
- Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Details

Requires
[Idempotency](21-Ontology.Principles#arch-idempotency), [Timeout](22-Ontology.Lexicon#lex-timeout), [Backoff](22-Ontology.Lexicon#lex-backoff)

Reinforces
[Fault Tolerance](21-Ontology.Principles#arch-fault-tolerance)

Enables
[Transient Failure Recovery](22-Ontology.Lexicon#lex-transient-failure-recovery)

In tension with
[Load Amplification](22-Ontology.Lexicon#lex-load-amplification)

Conflicts with
[Non-Idempotent Operation](22-Ontology.Lexicon#lex-non-idempotent-operation)

Tensions
[Retry Pattern Load Amplification](25-Ontology.Schema#tension-load-amplification-retry-pattern)

Violated by
blind retry without backoff/idempotency

Detected by
retry loops without timeout/backoff

Measured by
retry success rate, retry storm rate

Refactored by
Add Exponential Backoff, Idempotency Key

Enforced by
resilience libraries, policy checks

Before

```typescript
await remoteFoo.save(foo);
```

After

```typescript
await retry.withBackoff(() => remoteFoo.save(foo), {
  attempts: 3,
  retryIf: isTransientError,
  jitter: true,
});
```

### Timeout Pattern

- Kind: [pattern](25-Ontology.Schema#kind-pattern)
- Severity: mandatory
- Scope: network, IO, dependency call
- Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Details

Requires
[Time Budget](22-Ontology.Lexicon#lex-time-budget)

Reinforces
[Fault Isolation](22-Ontology.Lexicon#lex-fault-isolation)

Enables
[Bounded Waiting](22-Ontology.Lexicon#lex-bounded-waiting)

In tension with
[Slow Operation Tolerance](22-Ontology.Lexicon#lex-slow-operation-tolerance)

Conflicts with
[Infinite Wait](22-Ontology.Lexicon#lex-infinite-wait), [Timeout Omission](21-Ontology.Principles#arch-timeout-omission)

Tensions
[Timeout Pattern Slow Operation Tolerance](25-Ontology.Schema#tension-slow-operation-tolerance-timeout-pattern)

Violated by
external calls without timeout

Detected by
missing timeout config

Measured by
timeout coverage, latency tail

Refactored by
Add Timeout, Propagate Deadline

Enforced by
lint/config checks

Before

```typescript
const foo = await remoteFoo.find(id);
```

After

```typescript
const foo = await withTimeout(
  remoteFoo.find(id),
  500,
  () => new FooTimeoutError(id),
);
```

### Circuit Breaker Pattern

- Kind: [pattern](25-Ontology.Schema#kind-pattern)
- Severity: contextual
- Scope: dependency call, service
- Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Details

Requires
[Failure Threshold](22-Ontology.Lexicon#lex-failure-threshold), [Fallback](22-Ontology.Lexicon#lex-fallback)

Reinforces
[Fault Tolerance](21-Ontology.Principles#arch-fault-tolerance), [Backpressure](21-Ontology.Principles#arch-backpressure)

Enables
[Cascading Failure Prevention](22-Ontology.Lexicon#lex-cascading-failure-prevention)

In tension with
[Availability of Degraded Dependency](22-Ontology.Lexicon#lex-availability-of-degraded-dependency)

Conflicts with
[Unbounded Retry](22-Ontology.Lexicon#lex-unbounded-retry), [Retry Storm](21-Ontology.Principles#arch-retry-storm)

Tensions
[Circuit Breaker Pattern Availability of Degraded Dependency](25-Ontology.Schema#tension-availability-of-degraded-dependency-circuit-breaker-pattern)

Violated by
continuing calls to failing dependency

Detected by
high failure dependency calls without breaker

Measured by
breaker trip rate, downstream error rate

Refactored by
Add Circuit Breaker

Enforced by
[resilience policy](23-Ontology.Algorithms#algo-resilience-policy)

Before

```typescript
async function loadFoo(id: FooId) {
  return remoteFoo.find(id);
}
```

After

```typescript
const fooBreaker = new CircuitBreaker({
  failureThreshold: 5,
  resetAfterMs: 30_000,
});
async function loadFoo(id: FooId) {
  return fooBreaker.execute(() => remoteFoo.find(id));
}
```

### Bulkhead Pattern

- Kind: [pattern](25-Ontology.Schema#kind-pattern)
- Severity: contextual
- Scope: resource pool, service, runtime
- Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Details

Requires
[Resource Isolation](22-Ontology.Lexicon#lex-resource-isolation)

Reinforces
[Fault Isolation](22-Ontology.Lexicon#lex-fault-isolation)

Enables
[Blast-Radius Reduction](22-Ontology.Lexicon#lex-blast-radius-reduction)

In tension with
[Resource Utilization](21-Ontology.Principles#arch-resource-utilization)

Conflicts with
[Shared Resource Pool](22-Ontology.Lexicon#lex-shared-resource-pool)

Tensions
[Bulkhead Pattern Resource Utilization](25-Ontology.Schema#tension-bulkhead-pattern-resource-utilization)

Violated by
one dependency consuming all threads/connections

Detected by
shared pools across critical/noncritical workloads

Measured by
resource saturation isolation

Refactored by
Split Resource Pools, Add Isolation

Enforced by
resource policy

Before

```typescript
const pool = new WorkerPool(100);
pool.submit(fooTask);
pool.submit(barTask);
```

After

```typescript
const fooPool = new WorkerPool(20);
const barPool = new WorkerPool(20);
fooPool.submit(fooTask);
barPool.submit(barTask);
```

### Backpressure

- Kind: [mechanism](25-Ontology.Schema#kind-mechanism)
- Severity: mandatory for high-load systems
- Scope: stream, queue, service
- Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Details

Requires
[Capacity Signaling](22-Ontology.Lexicon#lex-capacity-signaling)

Reinforces
[Resilience](21-Ontology.Principles#arch-resilience), [Stability](22-Ontology.Lexicon#lex-stability)

Enables
[Overload Protection](22-Ontology.Lexicon#lex-overload-protection)

In tension with
[Throughput](21-Ontology.Principles#arch-throughput)

Conflicts with
[Unbounded Ingestion](22-Ontology.Lexicon#lex-unbounded-ingestion), [Missing Backpressure](21-Ontology.Principles#arch-missing-backpressure)

Referenced by
[Circuit Breaker Pattern](21-Ontology.Principles#arch-circuit-breaker-pattern), [Message Queue](21-Ontology.Principles#arch-message-queue), [Rate Limiting](21-Ontology.Principles#arch-rate-limiting), [Streaming Architecture](21-Ontology.Principles#arch-streaming-architecture)

Tensions
[Backpressure Throughput](25-Ontology.Schema#tension-backpressure-throughput)

Violated by
unbounded queues, uncontrolled producers

Detected by
queue growth without throttling

Measured by
queue depth, rejection/throttle rate

Refactored by
Add Rate Limit, Bounded Queue, Demand Signal

Enforced by
load tests, runtime policies

Before

```typescript
stream.on("data", (foo) => processFoo(foo));
```

After

```typescript
for await (const foo of stream) {
  await capacity.acquire();
  void processFoo(foo).finally(() => capacity.release());
}
```

## Event / Messaging / Asynchronous Architecture

Every principle in this category is listed as a record. Each record carries its kind, its severity, the scopes it applies at and the layer it lives in, then the edge relations that join it to other records, the records that point back at it, the contracts that answer to it and the tensions it takes part in. The descriptors say how it is violated, detected, measured, repaired and enforced. Where the record carries one, an exemplar shows the shape before and after the principle is applied.

Relations diagram

The relations inside this category.

```mermaid
flowchart LR
n_event_driven_architecture["Event-Driven Architecture"]
n_publish_subscribe_pattern["Publish/Subscribe Pattern"]
n_message_queue["Message Queue"]
n_message_broker["Message Broker"]
n_event_bus["Event Bus"]
n_event_stream["Event Stream"]
n_event_sourcing["Event Sourcing"]
n_command_query_responsibility_segregation["CQRS"]
n_domain_events["Domain Events"]
n_integration_events["Integration Events"]
n_asynchronous_communication["Asynchronous Communication"]
n_service_autonomy["Service Autonomy"]
n_eventual_consistency["Eventual Consistency"]
n_saga_pattern["Saga Pattern"]
n_outbox_pattern["Outbox Pattern"]
n_compensating_transaction["Compensating Transaction"]
n_append_only_log["Append-Only Log"]
n_dead_letter_queue["Dead-Letter Queue"]
n_idempotent_consumer["Idempotent Consumer"]
n_competing_consumers["Competing Consumers"]
n_event_driven_architecture --> n_asynchronous_communication
n_event_driven_architecture --> n_event_sourcing
n_event_driven_architecture --> n_command_query_responsibility_segregation
n_event_bus --> n_event_driven_architecture
n_event_sourcing --> n_append_only_log
n_event_sourcing --> n_domain_events
n_command_query_responsibility_segregation --> n_event_sourcing
n_command_query_responsibility_segregation -.-> n_eventual_consistency
n_domain_events --> n_event_driven_architecture
n_asynchronous_communication --> n_event_driven_architecture
n_saga_pattern --> n_eventual_consistency
n_compensating_transaction --> n_saga_pattern
n_append_only_log --> n_event_sourcing
n_dead_letter_queue --> n_message_queue
n_idempotent_consumer --> n_eventual_consistency
n_competing_consumers --> n_message_queue
```

### Event-Driven Architecture

- Kind: [style](25-Ontology.Schema#kind-style)
- Severity: contextual
- Scope: service, integration, system
- Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Details

Requires
[Events](22-Ontology.Lexicon#lex-events), [Message Contract](22-Ontology.Lexicon#lex-message-contract), [Idempotency](21-Ontology.Principles#arch-idempotency)

Reinforces
[Low Coupling](21-Ontology.Principles#arch-low-coupling), [Asynchronous Communication](21-Ontology.Principles#arch-asynchronous-communication)

Enables
[Event Sourcing](21-Ontology.Principles#arch-event-sourcing), [CQRS](21-Ontology.Principles#arch-command-query-responsibility-segregation), [Saga](22-Ontology.Lexicon#lex-saga)

In tension with
[Debuggability](22-Ontology.Lexicon#lex-debuggability), [Strong Consistency](22-Ontology.Lexicon#lex-strong-consistency)

Conflicts with
[Hidden Temporal Coupling](22-Ontology.Lexicon#lex-hidden-temporal-coupling)

Referenced by
[Observer Pattern](21-Ontology.Principles#arch-observer-pattern), [Choreography](21-Ontology.Principles#arch-choreography), [Event Bus](21-Ontology.Principles#arch-event-bus), [Domain Events](21-Ontology.Principles#arch-domain-events), [Asynchronous Communication](21-Ontology.Principles#arch-asynchronous-communication), [Idempotency](21-Ontology.Principles#arch-idempotency)

Tensions
[Event-Driven Architecture Debuggability](25-Ontology.Schema#tension-debuggability-event-driven-architecture), [Event-Driven Architecture Strong Consistency](25-Ontology.Schema#tension-event-driven-architecture-strong-consistency)

Violated by
non-idempotent consumers, undocumented event schemas

Detected by
missing correlation IDs, direct synchronous chains

Measured by
event contract coverage, [retry safety](22-Ontology.Lexicon#lex-retry-safety)

Refactored by
Publish Event, Add Outbox, Add Consumer Contract

Enforced by
schema registry, idempotency tests

Before

```typescript
async function createFoo(foo: Foo) {
  await fooStore.save(foo);
  await barService.refresh(foo.id);
  await bazService.notify(foo.id);
}
```

After

```typescript
async function createFoo(foo: Foo) {
  await fooStore.save(foo);
  await events.publish({ type: "FooCreated", fooId: foo.id });
}
events.on("FooCreated", updateBarProjection);
events.on("FooCreated", notifyBaz);
```

### Publish/Subscribe Pattern

- Kind: [pattern](25-Ontology.Schema#kind-pattern)
- Severity: contextual
- Scope: integration, eventing
- Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Details

Requires
[Publisher](22-Ontology.Lexicon#lex-publisher), [Subscriber](22-Ontology.Lexicon#lex-subscriber), [Broker/Event Bus](22-Ontology.Lexicon#lex-broker-event-bus)

Reinforces
[Low Coupling](21-Ontology.Principles#arch-low-coupling)

Enables
[Fan-Out Notification](22-Ontology.Lexicon#lex-fan-out-notification)

In tension with
[Delivery Ordering](22-Ontology.Lexicon#lex-delivery-ordering)

Conflicts with
[Direct Point-to-Point Calls](22-Ontology.Lexicon#lex-direct-point-to-point-calls)

Tensions
[Publish/Subscribe Pattern Delivery Ordering](25-Ontology.Schema#tension-delivery-ordering-publish-subscribe-pattern)

Violated by
publisher knowing all subscribers

Detected by
direct calls to subscriber list

Measured by
publisher-subscriber coupling

Refactored by
Introduce Topic/Event Bus

Enforced by
messaging contracts

Before

```typescript
function saveFoo(foo: Foo) {
  fooStore.save(foo);
  auditFoo(foo);
  indexFoo(foo);
}
```

After

```typescript
publisher.publish("foo.saved", { fooId: foo.id });
subscriber.on("foo.saved", auditFoo);
subscriber.on("foo.saved", indexFoo);
```

### Message Queue

- Kind: [mechanism](25-Ontology.Schema#kind-mechanism)
- Severity: contextual
- Scope: integration, async processing
- Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Details

Requires
[Message Contract](22-Ontology.Lexicon#lex-message-contract), [Consumer](22-Ontology.Lexicon#lex-consumer)

Reinforces
[Resilience](21-Ontology.Principles#arch-resilience), [Backpressure](21-Ontology.Principles#arch-backpressure)

Enables
[Asynchronous Processing](22-Ontology.Lexicon#lex-asynchronous-processing)

In tension with
[Latency](21-Ontology.Principles#arch-latency)

Conflicts with
[In-Memory Direct Invocation](22-Ontology.Lexicon#lex-in-memory-direct-invocation)

Referenced by
[Dead-Letter Queue](21-Ontology.Principles#arch-dead-letter-queue), [Competing Consumers](21-Ontology.Principles#arch-competing-consumers)

Tensions
[Message Queue Latency](25-Ontology.Schema#tension-latency-message-queue)

Violated by
unbounded in-memory work queues

Detected by
synchronous blocking chains for async work

Measured by
queue depth, retry/dead-letter rates

Refactored by
Introduce Queue, Add Worker

Enforced by
infrastructure policy, load tests

Before

```typescript
for (const foo of foos) await processFoo(foo);
```

After

```typescript
for (const foo of foos) await fooQueue.enqueue({ type: "ProcessFoo", foo });
fooWorker.consume(fooQueue, (message) => processFoo(message.foo));
```

### Message Broker

- Kind: [artifact](25-Ontology.Schema#kind-artifact)
- Severity: contextual
- Scope: integration, messaging
- Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Details

Requires
[Message Queue/Topics](22-Ontology.Lexicon#lex-message-queue-topics), [Routing](22-Ontology.Lexicon#lex-routing)

Reinforces
[Decoupling](22-Ontology.Lexicon#lex-decoupling), [Scalability](21-Ontology.Principles#arch-scalability)

Enables
[Pub/Sub](22-Ontology.Lexicon#lex-pub-sub), [Work Distribution](22-Ontology.Lexicon#lex-work-distribution)

In tension with
[Operational Dependency](22-Ontology.Lexicon#lex-operational-dependency)

Conflicts with
[Point-to-Point Coupling](22-Ontology.Lexicon#lex-point-to-point-coupling)

Tensions
[Message Broker Operational Dependency](25-Ontology.Schema#tension-message-broker-operational-dependency)

Violated by
broker bypass for async integration

Detected by
direct service calls in async workflows

Measured by
broker usage coverage

Refactored by
Add Broker, Route Messages

Enforced by
architecture policy

Before

```typescript
await fooService.sendToBar(barMessage);
await fooService.sendToBaz(bazMessage);
```

After

```typescript
await broker.publish("foo.created", fooMessage, { durable: true });
broker.subscribe(
  "foo.created",
  { group: "bar-consumer", ack: "manual" },
  handleBar,
);
broker.subscribe(
  "foo.created",
  { group: "baz-consumer", ack: "manual" },
  handleBaz,
);
```

### Event Bus

- Kind: [mechanism](25-Ontology.Schema#kind-mechanism)
- Severity: contextual
- Scope: application, integration
- Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Details

Requires
[Event Contract](22-Ontology.Lexicon#lex-event-contract), [Subscriber Model](22-Ontology.Lexicon#lex-subscriber-model)

Reinforces
[Pub/Sub](22-Ontology.Lexicon#lex-pub-sub), [Event-Driven Architecture](21-Ontology.Principles#arch-event-driven-architecture)

Enables
[Decoupled Event Distribution](22-Ontology.Lexicon#lex-decoupled-event-distribution)

In tension with
[Event Storm / Traceability](22-Ontology.Lexicon#lex-event-storm-traceability)

Conflicts with
[Direct Event Handler Calls](22-Ontology.Lexicon#lex-direct-event-handler-calls)

Tensions
[Event Bus Event Storm / Traceability](25-Ontology.Schema#tension-event-bus-event-storm-traceability)

Violated by
hidden implicit event dependencies

Detected by
undocumented subscribers

Measured by
event dependency visibility

Refactored by
Introduce Event Bus, Register Handlers

Enforced by
handler registry validation

Before

```typescript
fooEditor.onSave = (foo) => fooView.refresh(foo);
fooEditor.onDelete = (id) => fooView.remove(id);
```

After

```typescript
eventBus.emit({ type: "FooSaved", foo });
eventBus.emit({ type: "FooDeleted", fooId: id });
eventBus.on("FooSaved", (event) => fooView.refresh(event.foo));
```

### Event Stream

- Kind: [mechanism](25-Ontology.Schema#kind-mechanism)
- Severity: contextual
- Scope: stream processing, integration
- Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Details

Requires
[Ordered Log](22-Ontology.Lexicon#lex-ordered-log), [Event Schema](22-Ontology.Lexicon#lex-event-schema)

Reinforces
[Streaming Architecture](21-Ontology.Principles#arch-streaming-architecture)

Enables
[Replay](22-Ontology.Lexicon#lex-replay), [Continuous Processing](22-Ontology.Lexicon#lex-continuous-processing)

In tension with
[Storage Volume](22-Ontology.Lexicon#lex-storage-volume)

Conflicts with
[Mutable State Only](22-Ontology.Lexicon#lex-mutable-state-only)

Referenced by
[Streaming Architecture](21-Ontology.Principles#arch-streaming-architecture)

Tensions
[Event Stream Storage Volume](25-Ontology.Schema#tension-event-stream-storage-volume)

Violated by
non-replayable event processing

Detected by
missing offsets, missing event schema

Measured by
replay success, lag

Refactored by
Add Stream, Add Offset Tracking

Enforced by
stream contract tests

Before

```typescript
const latest = await fooApi.getCurrentState(fooId);
```

After

```typescript
const stream = fooEvents.stream(fooId);
for await (const event of stream) fooProjection.apply(event);
```

### Event Sourcing

- Kind: [pattern](25-Ontology.Schema#kind-pattern)
- Severity: contextual
- Scope: domain, persistence
- Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Details

Requires
[Append-Only Log](21-Ontology.Principles#arch-append-only-log), [Domain Events](21-Ontology.Principles#arch-domain-events)

Reinforces
[Auditability](21-Ontology.Principles#arch-auditability), [Temporal Modeling](22-Ontology.Lexicon#lex-temporal-modeling)

Enables
[Replay](22-Ontology.Lexicon#lex-replay), [Historical Reconstruction](22-Ontology.Lexicon#lex-historical-reconstruction)

In tension with
[Query Complexity](22-Ontology.Lexicon#lex-query-complexity)

Conflicts with
[CRUD-Only State Persistence](22-Ontology.Lexicon#lex-crud-only-state-persistence)

Referenced by
[Event-Driven Architecture](21-Ontology.Principles#arch-event-driven-architecture), [CQRS](21-Ontology.Principles#arch-command-query-responsibility-segregation), [Append-Only Log](21-Ontology.Principles#arch-append-only-log)

Tensions
[Event Sourcing Query Complexity](25-Ontology.Schema#tension-event-sourcing-query-complexity)

Violated by
mutating state without event record

Detected by
state changes lacking events

Measured by
event/state consistency

Refactored by
Persist Events, Build Projections

Enforced by
event append rules

Before

```typescript
type FooRow = { id: FooId; name: string; status: string };
await fooTable.update(foo);
```

After

```typescript
type FooEvent = FooCreated | FooRenamed | FooClosed;
await fooEventStore.append(foo.id, foo.uncommittedEvents());
const foo = fooEventStore.read(fooId).reduce(applyFooEvent, emptyFoo());
```

### CQRS

- Kind: [pattern](25-Ontology.Schema#kind-pattern)
- Severity: contextual
- Scope: application, data access
- Aliases: CQRS
- Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Details

Requires
[Command/Query Separation](22-Ontology.Lexicon#lex-command-query-separation)

Reinforces
[Scalability](21-Ontology.Principles#arch-scalability), [Event Sourcing](21-Ontology.Principles#arch-event-sourcing)

Enables
[Read/Write Model Optimization](22-Ontology.Lexicon#lex-read-write-model-optimization)

In tension with
[Eventual Consistency](21-Ontology.Principles#arch-eventual-consistency)

Conflicts with
[Unified CRUD Model](22-Ontology.Lexicon#lex-unified-crud-model)

Referenced by
[Event-Driven Architecture](21-Ontology.Principles#arch-event-driven-architecture)

Tensions
[CQRS Eventual Consistency](25-Ontology.Schema#tension-cqrs-eventual-consistency)

Violated by
queries mutating state, commands returning complex read models

Detected by
command/query side-effect violations

Measured by
read/write separation compliance

Refactored by
Split Command and Query Models

Enforced by
handler conventions, [tests](22-Ontology.Lexicon#lex-tests)

Before

```typescript
class FooRepository {
  save(foo: Foo) {}
  search(query: string): Foo[] {
    return complexJoin(query);
  }
}
```

After

```typescript
class FooCommandStore {
  save(foo: Foo) {
    return fooDb.write(foo);
  }
}
class FooQueryStore {
  search(query: string) {
    return fooReadModel.search(query);
  }
}
commandBus.execute(new SaveFoo(foo));
queryBus.execute(new SearchFoos(query));
```

### Domain Events

- Kind: [pattern](25-Ontology.Schema#kind-pattern)
- Severity: recommended
- Scope: domain, bounded context
- Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Details

Requires
[Domain Model](21-Ontology.Principles#arch-domain-model), [Event Semantics](22-Ontology.Lexicon#lex-event-semantics)

Reinforces
[Domain-Driven Design (DDD)](21-Ontology.Principles#arch-domain-driven-design), [Event-Driven Architecture](21-Ontology.Principles#arch-event-driven-architecture)

Enables
[Decoupled Domain Reactions](22-Ontology.Lexicon#lex-decoupled-domain-reactions)

In tension with
[Event Granularity](22-Ontology.Lexicon#lex-event-granularity)

Conflicts with
[Infrastructure Events in Domain](22-Ontology.Lexicon#lex-infrastructure-events-in-domain)

Referenced by
[Event Sourcing](21-Ontology.Principles#arch-event-sourcing)

Tensions
[Domain Events Event Granularity](25-Ontology.Schema#tension-domain-events-event-granularity)

Violated by
events named after technical operations only

Detected by
CRUD-named domain events

Measured by
semantic event quality

Refactored by
Rename Event, Emit from Aggregate

Enforced by
domain review

Before

```typescript
class Foo {
  rename(name: string) {
    this.name = name;
  }
}
```

After

```typescript
class Foo {
  #events: FooDomainEvent[] = [];
  rename(name: string) {
    this.name = name;
    this.#events.push({ type: "FooRenamed", fooId: this.id, name });
  }
}
```

### Integration Events

- Kind: [pattern](25-Ontology.Schema#kind-pattern)
- Severity: recommended
- Scope: service boundary, messaging
- Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Details

Requires
[Message Contract](22-Ontology.Lexicon#lex-message-contract), [Versioning](21-Ontology.Principles#arch-versioning)

Reinforces
[Interoperability](21-Ontology.Principles#arch-interoperability)

Enables
[Cross-Service Communication](22-Ontology.Lexicon#lex-cross-service-communication)

In tension with
[Duplication with Domain Events](22-Ontology.Lexicon#lex-duplication-with-domain-events)

Conflicts with
[Internal Domain Event Leakage](22-Ontology.Lexicon#lex-internal-domain-event-leakage)

Tensions
[Integration Events Duplication with Domain Events](25-Ontology.Schema#tension-duplication-with-domain-events-integration-events)

Violated by
exposing internal domain events directly to external consumers

Detected by
internal event schema published externally

Measured by
boundary event contract coverage

Refactored by
Map Domain Event to Integration Event

Enforced by
event schema review

Before

```typescript
barService.consume(fooDomainEvent);
```

After

```typescript
const integrationEvent: FooCreatedV1 = {
  type: "com.example.foo-created.v1",
  fooId: event.fooId,
  occurredAt: clock.now().toISOString(),
};
integrationBus.publish(integrationEvent);
```

### Asynchronous Communication

- Kind: [principle](25-Ontology.Schema#kind-principle)
- Severity: contextual
- Scope: service, system
- Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Details

Requires
[Message Contract](22-Ontology.Lexicon#lex-message-contract), [Retry Safety](22-Ontology.Lexicon#lex-retry-safety)

Reinforces
[Resilience](21-Ontology.Principles#arch-resilience), [Low Coupling](21-Ontology.Principles#arch-low-coupling)

Enables
[Event-Driven Architecture](21-Ontology.Principles#arch-event-driven-architecture)

In tension with
[Immediate Consistency](22-Ontology.Lexicon#lex-immediate-consistency)

Conflicts with
[Blocking Synchronous Chains](22-Ontology.Lexicon#lex-blocking-synchronous-chains), [Synchronous Chain Trap](21-Ontology.Principles#arch-synchronous-chain-trap)

Referenced by
[Event-Driven Architecture](21-Ontology.Principles#arch-event-driven-architecture)

Tensions
[Asynchronous Communication Immediate Consistency](25-Ontology.Schema#tension-asynchronous-communication-immediate-consistency)

Violated by
synchronous call chain for non-immediate work

Detected by
long blocking chains

Measured by
sync dependency depth

Refactored by
Introduce Queue/Event, Add Callback/Projection

Enforced by
[architecture review](21-Ontology.Principles#arch-architecture-review)

Before

```typescript
const bar = await barService.createFromFoo(foo);
const baz = await bazService.createFromBar(bar);
```

After

```typescript
await outbox.append({ type: "FooCreated", fooId: foo.id });
return { accepted: true, fooId: foo.id };
```

### Service Autonomy

- Kind: [principle](25-Ontology.Schema#kind-principle)
- Severity: contextual
- Scope: service, bounded context
- Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Details

Requires
[Own Data](22-Ontology.Lexicon#lex-own-data), [Explicit Contracts](21-Ontology.Principles#arch-explicit-contracts)

Reinforces
[Microservices](21-Ontology.Principles#arch-microservices), [Independence](21-Ontology.Principles#arch-independence)

Enables
[Independent Deployment](22-Ontology.Lexicon#lex-independent-deployment)

In tension with
[Global Consistency](22-Ontology.Lexicon#lex-global-consistency)

Conflicts with
[Shared Database](22-Ontology.Lexicon#lex-shared-database), [Cyclic Deployment Dependency](21-Ontology.Principles#arch-cyclic-deployment-dependency)

Referenced by
[Microservices](21-Ontology.Principles#arch-microservices), [Service-Oriented Architecture](21-Ontology.Principles#arch-service-oriented-architecture), [Service Contract](21-Ontology.Principles#arch-service-contract), [Choreography](21-Ontology.Principles#arch-choreography), [Autonomy](21-Ontology.Principles#arch-autonomy)

Tensions
[Service Autonomy Global Consistency](25-Ontology.Schema#tension-global-consistency-service-autonomy)

Violated by
external writes to service-owned data

Detected by
shared schema writes, cross-service table access

Measured by
ownership violation count

Refactored by
Encapsulate Data, Add API/Event Boundary

Enforced by
database permissions, service contracts

Before

```typescript
async function saveFoo(foo: Foo) {
  await barDb.verify(foo.barId);
  await bazDb.reserve(foo.bazId);
  await fooDb.save(foo);
}
```

After

```typescript
async function saveFoo(foo: Foo) {
  await fooDb.save(foo);
  await outbox.append({
    type: "FooSaved",
    fooId: foo.id,
    barId: foo.barId,
    bazId: foo.bazId,
  });
}
```

### Eventual Consistency

- Kind: [model](25-Ontology.Schema#kind-model)
- Severity: contextual
- Scope: distributed system, data
- Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Details

Requires
[Idempotency](21-Ontology.Principles#arch-idempotency), [Retry](22-Ontology.Lexicon#lex-retry), [Reconciliation](22-Ontology.Lexicon#lex-reconciliation)

Reinforces
[Availability](22-Ontology.Lexicon#lex-availability), [Scalability](21-Ontology.Principles#arch-scalability)

Enables
[Distributed Autonomy](22-Ontology.Lexicon#lex-distributed-autonomy)

In tension with
[User Expectations](22-Ontology.Lexicon#lex-user-expectations), [Strong Immediate Consistency](22-Ontology.Lexicon#lex-strong-immediate-consistency)

Conflicts with
none

Referenced by
[CRDTs](21-Ontology.Principles#arch-crdts), [CAP Theorem](21-Ontology.Principles#arch-cap-theorem), [CQRS](21-Ontology.Principles#arch-command-query-responsibility-segregation), [Saga Pattern](21-Ontology.Principles#arch-saga-pattern), [Idempotent Consumer](21-Ontology.Principles#arch-idempotent-consumer)

Tensions
[Eventual Consistency User Expectations](25-Ontology.Schema#tension-eventual-consistency-user-expectations), [Eventual Consistency Strong Immediate Consistency](25-Ontology.Schema#tension-eventual-consistency-strong-immediate-consistency)

Violated by
assuming immediate cross-service consistency

Detected by
synchronous compensation hacks

Measured by
convergence time, inconsistency window

Refactored by
Add Projection, Add Reconciliation, Add Saga

Enforced by
consistency tests

Before

```typescript
await fooStore.save(foo);
await fooSearch.update(foo);
await fooAnalytics.update(foo);
```

After

```typescript
await fooStore.save(foo);
fooEvents.emit({ type: "FooSaved", foo });
const view = await fooSearchView.find(foo.id);
const converged = view.version >= foo.version;
return { foo: view, converged };
```

### Saga Pattern

- Kind: [pattern](25-Ontology.Schema#kind-pattern)
- Severity: contextual
- Scope: service workflow, distributed system
- Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Details

Requires
[Compensating Transactions](22-Ontology.Lexicon#lex-compensating-transactions), [Idempotency](21-Ontology.Principles#arch-idempotency)

Reinforces
[Eventual Consistency](21-Ontology.Principles#arch-eventual-consistency)

Enables
[Long-Running Transactions](22-Ontology.Lexicon#lex-long-running-transactions)

In tension with
[Workflow Complexity](22-Ontology.Lexicon#lex-workflow-complexity)

Conflicts with
[Global ACID Transaction](22-Ontology.Lexicon#lex-global-acid-transaction)

Referenced by
[Compensating Transaction](21-Ontology.Principles#arch-compensating-transaction)

Tensions
[Saga Pattern Workflow Complexity](25-Ontology.Schema#tension-saga-pattern-workflow-complexity)

Violated by
cross-service transaction requiring atomic database commit

Detected by
distributed transaction attempts

Measured by
compensation coverage

Refactored by
Introduce Saga, Add Compensation

Enforced by
workflow tests

Before

```typescript
const tx = coordinator.begin();
await fooService.prepare(tx, foo);
await barService.prepare(tx, bar);
await bazService.prepare(tx, baz);
await coordinator.commit(tx);
```

After

```typescript
await saga([
  {
    action: () => fooService.create(foo),
    compensate: (id) => fooService.cancel(id),
  },
  {
    action: () => barService.create(bar),
    compensate: (id) => barService.cancel(id),
  },
  {
    action: () => bazService.create(baz),
    compensate: (id) => bazService.cancel(id),
  },
]).run();
```

### Outbox Pattern

- Kind: [pattern](25-Ontology.Schema#kind-pattern)
- Severity: recommended
- Scope: persistence, messaging
- Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Details

Requires
[Local Transaction](22-Ontology.Lexicon#lex-local-transaction), [Message Relay](22-Ontology.Lexicon#lex-message-relay)

Reinforces
[Event Reliability](22-Ontology.Lexicon#lex-event-reliability)

Enables
[Atomic State Change + Message Publish](22-Ontology.Lexicon#lex-atomic-state-change-message-publish)

In tension with
[Relay Complexity](22-Ontology.Lexicon#lex-relay-complexity)

Conflicts with
[Dual Write](21-Ontology.Principles#arch-dual-write)

Tensions
[Outbox Pattern Relay Complexity](25-Ontology.Schema#tension-outbox-pattern-relay-complexity)

Violated by
database write followed by direct publish without atomicity

Detected by
dual-write patterns

Measured by
lost-message rate, outbox coverage

Refactored by
Add Outbox Table, Add Relay Worker

Enforced by
persistence rules, integration tests

Before

```typescript
await fooStore.save(foo);
await eventBus.publish({ type: "FooSaved", fooId: foo.id });
```

After

```typescript
await database.transaction(async (tx) => {
  await tx.foos.save(foo);
  await tx.outbox.insert({ id: eventId(), type: "FooSaved", fooId: foo.id });
});
await outboxRelay.publishPending();
```

### Compensating Transaction

- Kind: [mechanism](25-Ontology.Schema#kind-mechanism)
- Severity: contextual
- Scope: workflow, distributed transaction
- Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Details

Requires
[Reversible/Compensable Step](22-Ontology.Lexicon#lex-reversible-compensable-step)

Reinforces
[Saga Pattern](21-Ontology.Principles#arch-saga-pattern), [Resilience](21-Ontology.Principles#arch-resilience)

Enables
[Failure Recovery](22-Ontology.Lexicon#lex-failure-recovery)

In tension with
[Business Complexity](22-Ontology.Lexicon#lex-business-complexity)

Conflicts with
[Irreversible Side Effects](22-Ontology.Lexicon#lex-irreversible-side-effects)

Tensions
[Compensating Transaction Business Complexity](25-Ontology.Schema#tension-business-complexity-compensating-transaction)

Violated by
unrecoverable partial workflow failure

Detected by
saga steps without compensation

Measured by
compensation coverage

Refactored by
Add Compensation Action

Enforced by
workflow tests

Before

```typescript
await fooService.create(foo);
await barService.create(bar);
```

After

```typescript
const fooId = await fooService.create(foo);
try {
  await barService.create(bar);
} catch (error) {
  await fooService.compensateCreate(fooId);
  throw error;
}
```

### Append-Only Log

- Kind: [pattern](25-Ontology.Schema#kind-pattern)
- Severity: contextual
- Scope: event store, audit, stream
- Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Details

Requires
[Immutable Events](22-Ontology.Lexicon#lex-immutable-events)

Reinforces
[Auditability](21-Ontology.Principles#arch-auditability), [Event Sourcing](21-Ontology.Principles#arch-event-sourcing)

Enables
[Replay](22-Ontology.Lexicon#lex-replay), [Temporal Queries](22-Ontology.Lexicon#lex-temporal-queries)

In tension with
[Storage Growth](22-Ontology.Lexicon#lex-storage-growth)

Conflicts with
[In-Place Mutation](22-Ontology.Lexicon#lex-in-place-mutation)

Referenced by
[Event Sourcing](21-Ontology.Principles#arch-event-sourcing)

Tensions
[Append-Only Log Storage Growth](25-Ontology.Schema#tension-append-only-log-storage-growth)

Violated by
updating historical records destructively

Detected by
mutable event rows

Measured by
append-only compliance

Refactored by
Append Events, Add Snapshot/Compaction

Enforced by
database constraints

Before

```typescript
fooState.set(foo.id, foo);
fooState.delete(foo.id);
```

After

```typescript
type FooLogEntry = FooCreated | FooUpdated | FooRemoved;
fooLog.append({ seq: nextSeq(), type: "FooRemoved", fooId: foo.id });
const state = projectFooLog(fooLog.read());
```

### Dead-Letter Queue

- Kind: [pattern](25-Ontology.Schema#kind-pattern)
- Severity: mandatory for production systems
- Scope: service, messaging, resilience
- Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Details

Requires
[Message Queue](21-Ontology.Principles#arch-message-queue)

Reinforces
[Fault Isolation](22-Ontology.Lexicon#lex-fault-isolation), [Observability](21-Ontology.Principles#arch-observability)

Enables
[Poison-Message Quarantine](22-Ontology.Lexicon#lex-poison-message-quarantine), [Reprocessing After Fix](22-Ontology.Lexicon#lex-reprocessing-after-fix)

In tension with
[Operational Overhead](22-Ontology.Lexicon#lex-operational-overhead)

Conflicts with
[Infinite Redelivery Loop](22-Ontology.Lexicon#lex-infinite-redelivery-loop)

Tensions
[Dead-Letter Queue Operational Overhead](25-Ontology.Schema#tension-dead-letter-queue-operational-overhead)

Violated by
unprocessable messages redelivered forever

Detected by
retry storms on a single poison message

Measured by
redelivery count per failed message

Refactored by
Route Failures to a Dead-Letter Queue

Enforced by
messaging design review

Before

```typescript
worker.consume(fooQueue, async (message) => {
  await processFoo(message);
});
```

After

```typescript
worker.consume(fooQueue, async (message) => {
  try {
    await processFoo(message);
  } catch (error) {
    if (message.attempts >= 5) return fooDeadLetterQueue.send(message, error);
    throw error;
  }
});
```

### Idempotent Consumer

- Kind: [pattern](25-Ontology.Schema#kind-pattern)
- Severity: mandatory for distributed systems
- Scope: service, messaging, correctness
- Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Details

Requires
[Deduplication Key](22-Ontology.Lexicon#lex-deduplication-key)

Reinforces
[Eventual Consistency](21-Ontology.Principles#arch-eventual-consistency), [At-Least-Once Delivery Safety](22-Ontology.Lexicon#lex-at-least-once-delivery-safety)

Enables
[Safe Message Redelivery](22-Ontology.Lexicon#lex-safe-message-redelivery)

In tension with
[State Overhead](22-Ontology.Lexicon#lex-state-overhead)

Conflicts with
[Duplicate Side Effects](22-Ontology.Lexicon#lex-duplicate-side-effects)

Tensions
[Idempotent Consumer State Overhead](25-Ontology.Schema#tension-idempotent-consumer-state-overhead)

Violated by
a redelivered message applied twice

Detected by
duplicate effects under at-least-once delivery

Measured by
duplicate-processing incident rate

Refactored by
Make the Consumer Idempotent

Enforced by
messaging design review

Before

```typescript
worker.consume(fooQueue, (message) => chargeFoo(message.fooId, message.amount));
```

After

```typescript
worker.consume(fooQueue, async (message) => {
  if (await processedMessages.has(message.id)) return;
  await chargeFoo(message.fooId, message.amount);
  await processedMessages.add(message.id);
});
```

### Competing Consumers

- Kind: [pattern](25-Ontology.Schema#kind-pattern)
- Severity: contextual
- Scope: service, messaging, scalability
- Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Details

Requires
[Message Queue](21-Ontology.Principles#arch-message-queue)

Reinforces
[Horizontal Scaling](21-Ontology.Principles#arch-horizontal-scaling), [Load Balancing](21-Ontology.Principles#arch-load-balancing)

Enables
[Parallel Message Processing](22-Ontology.Lexicon#lex-parallel-message-processing), [Consumer Elasticity](22-Ontology.Lexicon#lex-consumer-elasticity)

In tension with
[Ordering](22-Ontology.Lexicon#lex-ordering)

Conflicts with
[Single Serial Consumer](22-Ontology.Lexicon#lex-single-serial-consumer)

Tensions
[Competing Consumers Ordering](25-Ontology.Schema#tension-competing-consumers-ordering)

Violated by
one consumer serially draining a growing backlog

Detected by
queue depth rising with a single processor

Measured by
consumer utilization vs backlog growth

Refactored by
Scale Out Competing Consumers

Enforced by
messaging design review

Before

```typescript
fooWorker.consume(fooQueue, processFoo);
```

After

```typescript
for (let worker = 0; worker < WORKER_COUNT; worker += 1) {
  new FooWorker(worker).consume(fooQueue, processFoo);
}
```

## Metadata / Self-Description / Declarative Systems

Every principle in this category is listed as a record. Each record carries its kind, its severity, the scopes it applies at and the layer it lives in, then the edge relations that join it to other records, the records that point back at it, the contracts that answer to it and the tensions it takes part in. The descriptors say how it is violated, detected, measured, repaired and enforced. Where the record carries one, an exemplar shows the shape before and after the principle is applied.

Relations diagram

The relations inside this category.

```mermaid
flowchart LR
n_self_describing_architecture["Self-Describing Architecture"]
n_self_describing_api["Self-Describing API"]
n_self_describing_structures["Self-Describing Structures"]
n_metadata_driven_design["Metadata-Driven Design"]
n_declarative_configuration["Declarative Configuration"]
n_convention_over_configuration["Convention over Configuration"]
n_capability_declaration["Capability Declaration"]
n_manifest_based_design["Manifest-Based Design"]
n_self_describing_architecture --> n_capability_declaration
n_metadata_driven_design --> n_declarative_configuration
n_manifest_based_design --> n_self_describing_architecture
n_manifest_based_design --> n_capability_declaration
```

### Self-Describing Architecture

- Kind: [principle](25-Ontology.Schema#kind-principle)
- Severity: contextual
- Scope: system, runtime, integration
- Layer: [Declarative Core](25-Ontology.Schema#layer-declarative-core)

Details

Requires
[Metadata](22-Ontology.Lexicon#lex-metadata), [Capability Declaration](21-Ontology.Principles#arch-capability-declaration)

Reinforces
[Discoverability](22-Ontology.Lexicon#lex-discoverability), [Runtime Discovery](21-Ontology.Principles#arch-runtime-discovery)

Enables
[Plugin Architecture](21-Ontology.Principles#arch-plugin-architecture), [Automation](22-Ontology.Lexicon#lex-automation)

In tension with
[Metadata Drift](22-Ontology.Lexicon#lex-metadata-drift)

Conflicts with
[Hidden Runtime Behavior](22-Ontology.Lexicon#lex-hidden-runtime-behavior)

Referenced by
[Manifest-Based Design](21-Ontology.Principles#arch-manifest-based-design)

Tensions
[Self-Describing Architecture Metadata Drift](25-Ontology.Schema#tension-metadata-drift-self-describing-architecture)

Violated by
behavior not represented in metadata/contracts

Detected by
undocumented runtime capability

Measured by
metadata coverage

Refactored by
Add Manifest, Add Metadata, Add Schema

Enforced by
manifest validation, metadata tests

Before

```typescript
const modules = [new FooModule(), new BarModule()];
```

After

```typescript
type ModuleDescriptor = {
  name: string;
  version: string;
  provides: readonly string[];
  requires: readonly string[];
};
const fooModule = defineModule({
  name: "foo",
  version: "1.0.0",
  provides: ["FooStore"],
  requires: ["EventBus"],
});
```

### Self-Describing API

- Kind: [principle](25-Ontology.Schema#kind-principle)
- Severity: recommended
- Scope: API, integration
- Layer: [Declarative Core](25-Ontology.Schema#layer-declarative-core)

Details

Requires
[API Contract](21-Ontology.Principles#arch-api-contract), [Metadata](22-Ontology.Lexicon#lex-metadata)

Reinforces
[Discoverability](22-Ontology.Lexicon#lex-discoverability), [Interoperability](21-Ontology.Principles#arch-interoperability)

Enables
[Client Generation](22-Ontology.Lexicon#lex-client-generation), [HATEOAS-style Navigation](22-Ontology.Lexicon#lex-hateoas-style-navigation)

In tension with
[Payload Verbosity](22-Ontology.Lexicon#lex-payload-verbosity)

Conflicts with
[Opaque API](22-Ontology.Lexicon#lex-opaque-api)

Tensions
[Self-Describing API Payload Verbosity](25-Ontology.Schema#tension-payload-verbosity-self-describing-api)

Violated by
undocumented endpoints, opaque error responses

Detected by
missing OpenAPI/metadata

Measured by
API documentation/contract coverage

Refactored by
Add OpenAPI, Add Metadata, Normalize Responses

Enforced by
API linting, docs gates

Before

```typescript
app.post("/foo", createFoo);
```

After

```typescript
const createFooApi = defineEndpoint({
  method: "POST",
  path: "/foos",
  request: CreateFooSchema,
  response: FooCreatedSchema,
  errors: FooErrorSchema,
});
```

### Self-Describing Structures

- Kind: [principle](25-Ontology.Schema#kind-principle)
- Severity: contextual
- Scope: data, runtime, metadata
- Layer: [Declarative Core](25-Ontology.Schema#layer-declarative-core)

Details

Requires
[Type Metadata](22-Ontology.Lexicon#lex-type-metadata), [Schema](22-Ontology.Lexicon#lex-schema)

Reinforces
[Introspection](21-Ontology.Principles#arch-introspection), [Validation](21-Ontology.Principles#arch-validation)

Enables
[Dynamic Processing](22-Ontology.Lexicon#lex-dynamic-processing)

In tension with
[Size Overhead](22-Ontology.Lexicon#lex-size-overhead)

Conflicts with
[Opaque Binary/Untyped Structures](22-Ontology.Lexicon#lex-opaque-binary-untyped-structures)

Referenced by
[Derived Naming Registry](21-Ontology.Principles#arch-derived-naming-registry)

Tensions
[Self-Describing Structures Size Overhead](25-Ontology.Schema#tension-self-describing-structures-size-overhead)

Violated by
data requiring external hidden assumptions

Detected by
missing type/schema markers

Measured by
metadata completeness

Refactored by
Add Type Tags, Add Schema, Add Manifest

Enforced by
[schema validation](21-Ontology.Principles#arch-schema-validation)

Before

```typescript
const node = ["foo", "foo_1", 3, true];
```

After

```typescript
const node = { kind: "foo", id: "foo_1", count: 3, active: true } as const;
```

### Metadata-Driven Design

- Kind: [approach](25-Ontology.Schema#kind-approach)
- Severity: contextual
- Scope: runtime, configuration, framework
- Layer: [Declarative Core](25-Ontology.Schema#layer-declarative-core)

Details

Requires
[Metadata Schema](22-Ontology.Lexicon#lex-metadata-schema), [Validation](21-Ontology.Principles#arch-validation)

Reinforces
[Declarative Configuration](21-Ontology.Principles#arch-declarative-configuration), [Runtime Discovery](21-Ontology.Principles#arch-runtime-discovery)

Enables
[Code Generation](22-Ontology.Lexicon#lex-code-generation), [Plugins](22-Ontology.Lexicon#lex-plugins)

In tension with
[Debuggability](22-Ontology.Lexicon#lex-debuggability)

Conflicts with
[Hardcoded Behavior](22-Ontology.Lexicon#lex-hardcoded-behavior)

Referenced by
[Model-Driven Architecture](21-Ontology.Principles#arch-model-driven-architecture)

Tensions
[Metadata-Driven Design Debuggability](25-Ontology.Schema#tension-debuggability-metadata-driven-design)

Violated by
unvalidated metadata, hidden magic

Detected by
metadata/config drift

Measured by
metadata coverage, config error rate

Refactored by
Extract Metadata, Add Schema, Validate Config

Enforced by
metadata schema tests

Before

```typescript
if (field === "name") renderText();
if (field === "count") renderNumber();
```

After

```typescript
const fooFields = {
  name: { kind: "text", required: true },
  count: { kind: "integer", min: 0 },
} as const;
renderForm(fooFields);
```

### Declarative Configuration

- Kind: [principle](25-Ontology.Schema#kind-principle)
- Severity: recommended
- Scope: configuration, infrastructure, runtime
- Layer: [Declarative Core](25-Ontology.Schema#layer-declarative-core)

Details

Requires
[Schema Validation](21-Ontology.Principles#arch-schema-validation), [Explicit Semantics](22-Ontology.Lexicon#lex-explicit-semantics)

Reinforces
[Predictability](21-Ontology.Principles#arch-predictability), [Infrastructure as Code](21-Ontology.Principles#arch-infrastructure-as-code)

Enables
[Runtime Configuration without Code Change](22-Ontology.Lexicon#lex-runtime-configuration-without-code-change)

In tension with
[Dynamic Complexity](22-Ontology.Lexicon#lex-dynamic-complexity)

Conflicts with
[Hardcoded Configuration](21-Ontology.Principles#arch-hardcoded-configuration)

Referenced by
[Metadata-Driven Design](21-Ontology.Principles#arch-metadata-driven-design), [Domain-Specific Language (DSL)](21-Ontology.Principles#arch-domain-specific-language), [Infrastructure as Code](21-Ontology.Principles#arch-infrastructure-as-code)

Tensions
[Declarative Configuration Dynamic Complexity](25-Ontology.Schema#tension-declarative-configuration-dynamic-complexity)

Violated by
behavior hidden in code constants

Detected by
hardcoded environment values

Measured by
configuration externalization coverage

Refactored by
Extract Config, Add Config Schema

Enforced by
config linting, [validation](21-Ontology.Principles#arch-validation)

Before

```typescript
const app = new FooApp();
app.enableCache();
app.setRetries(3);
app.register(new BarPlugin());
```

After

```typescript
const config = defineFooConfig({
  cache: { enabled: true },
  retries: 3,
  plugins: ["bar"],
});
const app = FooApp.fromConfig(config);
```

### Convention over Configuration

- Kind: [principle](25-Ontology.Schema#kind-principle)
- Severity: contextual
- Scope: framework, application structure
- Layer: [Declarative Core](25-Ontology.Schema#layer-declarative-core)

Details

Requires
[Stable Conventions](22-Ontology.Lexicon#lex-stable-conventions)

Reinforces
[Pattern Consistency](21-Ontology.Principles#arch-pattern-consistency), [Predictability](21-Ontology.Principles#arch-predictability)

Enables
[Reduced Boilerplate](22-Ontology.Lexicon#lex-reduced-boilerplate)

In tension with
[Explicitness](22-Ontology.Lexicon#lex-explicitness)

Conflicts with
[Excessive Configuration](22-Ontology.Lexicon#lex-excessive-configuration)

Referenced by
[Derived Naming Registry](21-Ontology.Principles#arch-derived-naming-registry)

Tensions
[Convention over Configuration Explicitness](25-Ontology.Schema#tension-convention-over-configuration-explicitness)

Violated by
inconsistent project conventions

Detected by
convention deviations

Measured by
convention compliance score

Refactored by
Normalize Structure, Remove Redundant Config

Enforced by
scaffolding, lint rules

Before

```typescript
registerHandler("foo", "./handlers/foo-handler", "FooHandler");
registerHandler("bar", "./handlers/bar-handler", "BarHandler");
```

After

```typescript
const handlers = discoverHandlers("./handlers/*.handler.ts");
```

### Capability Declaration

- Kind: [mechanism](25-Ontology.Schema#kind-mechanism)
- Severity: recommended
- Scope: plugin, service, runtime
- Layer: [Declarative Core](25-Ontology.Schema#layer-declarative-core)

Details

Requires
[Manifest](22-Ontology.Lexicon#lex-manifest), [Contracts](22-Ontology.Lexicon#lex-contracts)

Reinforces
[Runtime Discovery](21-Ontology.Principles#arch-runtime-discovery), [Self-Description](22-Ontology.Lexicon#lex-self-description)

Enables
[Dynamic Binding](21-Ontology.Principles#arch-dynamic-binding)

In tension with
[Declaration Drift](22-Ontology.Lexicon#lex-declaration-drift)

Conflicts with
[Implicit Capability](22-Ontology.Lexicon#lex-implicit-capability)

Referenced by
[Self-Describing Architecture](21-Ontology.Principles#arch-self-describing-architecture), [Manifest-Based Design](21-Ontology.Principles#arch-manifest-based-design)

Tensions
[Capability Declaration Declaration Drift](25-Ontology.Schema#tension-capability-declaration-declaration-drift)

Violated by
capability exists but is undocumented/unregistered

Detected by
manifest-code mismatch

Measured by
declared/actual capability match rate

Refactored by
Add Manifest Entry, Add Capability Interface

Enforced by
manifest validation, conformance tests

Before

```typescript
try {
  await plugin.exportFoo(foo);
} catch (error) {
  if (isMissingMethod(error)) return;
}
```

After

```typescript
type FooPlugin = {
  capabilities: readonly ("read" | "write" | "export")[];
  exportFoo?: (foo: Foo) => Promise<void>;
};
if (plugin.capabilities.includes("export")) await plugin.exportFoo!(foo);
```

### Manifest-Based Design

- Kind: [pattern](25-Ontology.Schema#kind-pattern)
- Severity: contextual
- Scope: plugin, module, deployment
- Layer: [Declarative Core](25-Ontology.Schema#layer-declarative-core)

Details

Requires
[Manifest Schema](22-Ontology.Lexicon#lex-manifest-schema)

Reinforces
[Self-Describing Architecture](21-Ontology.Principles#arch-self-describing-architecture), [Runtime Discovery](21-Ontology.Principles#arch-runtime-discovery)

Enables
[Plugin Loading](22-Ontology.Lexicon#lex-plugin-loading), [Capability Declaration](21-Ontology.Principles#arch-capability-declaration)

In tension with
[Manifest Drift](22-Ontology.Lexicon#lex-manifest-drift)

Conflicts with
[Hardcoded Registration](22-Ontology.Lexicon#lex-hardcoded-registration)

Tensions
[Manifest-Based Design Manifest Drift](25-Ontology.Schema#tension-manifest-based-design-manifest-drift)

Violated by
undeclared dependencies/capabilities

Detected by
manifest mismatch, load failure

Measured by
manifest validation pass rate

Refactored by
Add Manifest, Validate Manifest, Generate Manifest

Enforced by
CI validation

Before

```typescript
loadPlugin("./foo.js");
loadPlugin("./bar.js");
```

After

```typescript
const manifest = {
  name: "foo-suite",
  plugins: [
    { name: "foo", entry: "./foo.js", version: "1.0.0" },
    { name: "bar", entry: "./bar.js", version: "1.0.0" },
  ],
} as const;
loadManifest(manifest);
```

## Metaprogramming / Language-Oriented Architecture

Every principle in this category is listed as a record. Each record carries its kind, its severity, the scopes it applies at and the layer it lives in, then the edge relations that join it to other records, the records that point back at it, the contracts that answer to it and the tensions it takes part in. The descriptors say how it is violated, detected, measured, repaired and enforced. Where the record carries one, an exemplar shows the shape before and after the principle is applied.

Relations diagram

The relations inside this category.

```mermaid
flowchart LR
n_homoiconicity["Homoiconicity"]
n_code_as_data["Code as Data"]
n_metaprogramming["Metaprogramming"]
n_reflection["Reflection"]
n_introspection["Introspection"]
n_compile_time_evaluation["Compile-Time Evaluation"]
n_runtime_code_generation["Runtime Code Generation"]
n_domain_specific_language["Domain-Specific Language (DSL)"]
n_language_oriented_programming["Language-Oriented Programming"]
n_model_driven_architecture["Model-Driven Architecture"]
n_homoiconicity --> n_metaprogramming
n_code_as_data --> n_homoiconicity
n_reflection --> n_introspection
```

### Homoiconicity

- Kind: [quality-attribute](25-Ontology.Schema#kind-quality-attribute)
- Severity: contextual
- Scope: language, metaprogramming
- Layer: [Declarative Core](25-Ontology.Schema#layer-declarative-core)

Details

Requires
[Code-as-Data Representation](22-Ontology.Lexicon#lex-code-as-data-representation)

Reinforces
[Metaprogramming](21-Ontology.Principles#arch-metaprogramming)

Enables
[Macro Systems](22-Ontology.Lexicon#lex-macro-systems), [DSLs](22-Ontology.Lexicon#lex-dsls)

In tension with
[Readability](22-Ontology.Lexicon#lex-readability)

Conflicts with
[Opaque Syntax Trees](22-Ontology.Lexicon#lex-opaque-syntax-trees)

Referenced by
[Code as Data](21-Ontology.Principles#arch-code-as-data)

Tensions
[Homoiconicity Readability](25-Ontology.Schema#tension-homoiconicity-readability)

Violated by
code transformed as strings where the language offers a code-as-data form

Detected by
language capability check

Measured by
macro/code-as-data usage

Refactored by
Use AST/DSL/Macro Representation

Enforced by
language/tooling constraints

Before

```typescript
function evaluateFoo(foo: Foo) {
  return foo.value * 2;
}
const fooRule = { operation: "multiply", operand: 2 };
```

After

```typescript
type Expr =
  | { op: "value"; key: keyof Foo }
  | { op: "const"; value: number }
  | { op: "multiply"; left: Expr; right: Expr };
const fooRule: Expr = {
  op: "multiply",
  left: { op: "value", key: "value" },
  right: { op: "const", value: 2 },
};
const result = evaluate(fooRule, foo);
```

### Code as Data

- Kind: [principle](25-Ontology.Schema#kind-principle)
- Severity: contextual
- Scope: language, compiler, runtime
- Layer: [Declarative Core](25-Ontology.Schema#layer-declarative-core)

Details

Requires
[AST or Data Representation](22-Ontology.Lexicon#lex-ast-or-data-representation)

Reinforces
[Homoiconicity](21-Ontology.Principles#arch-homoiconicity), [Code Generation](22-Ontology.Lexicon#lex-code-generation)

Enables
[Program Transformation](22-Ontology.Lexicon#lex-program-transformation)

In tension with
[Safety/Debuggability](22-Ontology.Lexicon#lex-safety-debuggability)

Conflicts with
[String-Based Code Generation](22-Ontology.Lexicon#lex-string-based-code-generation)

Tensions
[Code as Data Safety/Debuggability](25-Ontology.Schema#tension-code-as-data-safety-debuggability)

Violated by
unsafe string eval/generation

Detected by
dynamic eval/string code construction

Measured by
unsafe eval count

Refactored by
Use AST Builder, Typed DSL

Enforced by
banned API rules

Before

```typescript
function fooRule(foo: Foo) {
  return foo.count > 3 && foo.active;
}
```

After

```typescript
const fooRule = {
  op: "and",
  args: [
    { op: "gt", field: "count", value: 3 },
    { op: "eq", field: "active", value: true },
  ],
} as const;
executeRule(fooRule, foo);
```

### Metaprogramming

- Kind: [technique](25-Ontology.Schema#kind-technique)
- Severity: contextual
- Scope: compile-time, runtime, framework
- Layer: [Declarative Core](25-Ontology.Schema#layer-declarative-core)

Details

Requires
[Reflection/AST/Code Generation](22-Ontology.Lexicon#lex-reflection-ast-code-generation)

Reinforces
[Do Not Repeat Yourself (DRY)](21-Ontology.Principles#arch-duplicate-code), [DSLs](22-Ontology.Lexicon#lex-dsls)

Enables
[Boilerplate Elimination](22-Ontology.Lexicon#lex-boilerplate-elimination)

In tension with
[Debuggability](22-Ontology.Lexicon#lex-debuggability), [Static Analysis](21-Ontology.Principles#arch-static-analysis), [Explicit Handwritten Code](22-Ontology.Lexicon#lex-explicit-handwritten-code)

Conflicts with
none

Referenced by
[Homoiconicity](21-Ontology.Principles#arch-homoiconicity)

Tensions
[Metaprogramming Debuggability](25-Ontology.Schema#tension-debuggability-metaprogramming), [Metaprogramming Static Analysis](25-Ontology.Schema#tension-metaprogramming-static-analysis), [Metaprogramming Explicit Handwritten Code](25-Ontology.Schema#tension-explicit-handwritten-code-metaprogramming)

Violated by
unsafe/opaque generated behavior

Detected by
dynamic generation without tests/schema

Measured by
generated code coverage, [complexity](24-Ontology.Reasoning#reason-lens-complexity)

Refactored by
Add Generator Tests, Make Metadata Explicit

Enforced by
generator validation

Before

```typescript
class FooDto {
  id!: string;
  name!: string;
}
class BarDto {
  id!: string;
  name!: string;
}
```

After

```typescript
const entity = defineEntity({ id: string(), name: string() });
const FooDto = generateType("FooDto", entity);
const BarDto = generateType("BarDto", entity);
```

### Reflection

- Kind: [mechanism](25-Ontology.Schema#kind-mechanism)
- Severity: contextual
- Scope: runtime, metadata, framework
- Layer: [Declarative Core](25-Ontology.Schema#layer-declarative-core)

Details

Requires
[Runtime Type Metadata](22-Ontology.Lexicon#lex-runtime-type-metadata)

Reinforces
[Introspection](21-Ontology.Principles#arch-introspection), [Runtime Discovery](21-Ontology.Principles#arch-runtime-discovery)

Enables
[Dynamic Binding](21-Ontology.Principles#arch-dynamic-binding)

In tension with
[Performance/Safety](22-Ontology.Lexicon#lex-performance-safety), [Static Analysis](21-Ontology.Principles#arch-static-analysis)

Conflicts with
none

Tensions
[Reflection Performance/Safety](25-Ontology.Schema#tension-performance-safety-reflection), [Reflection Static Analysis](25-Ontology.Schema#tension-reflection-static-analysis)

Violated by
reflection used to bypass contracts/visibility

Detected by
reflective access to internals

Measured by
unsafe reflection count

Refactored by
Replace with Explicit Interface/Metadata

Enforced by
lint/security rules

Before

```typescript
const fields = ["id", "name", "count"];
for (const field of fields) renderField(foo[field]);
```

After

```typescript
for (const [field, metadata] of reflect(FooSchema).entries()) {
  renderField(field, metadata, foo[field]);
}
```

### Introspection

- Kind: [mechanism](25-Ontology.Schema#kind-mechanism)
- Severity: contextual
- Scope: runtime, metadata
- Layer: [Declarative Core](25-Ontology.Schema#layer-declarative-core)

Details

Requires
[Type Metadata](22-Ontology.Lexicon#lex-type-metadata)

Reinforces
[Self-Describing Systems](22-Ontology.Lexicon#lex-self-describing-systems)

Enables
[Discovery](22-Ontology.Lexicon#lex-discovery), [Diagnostics](22-Ontology.Lexicon#lex-diagnostics)

In tension with
[Encapsulation](21-Ontology.Principles#arch-encapsulation)

Conflicts with
[Opaque Runtime](22-Ontology.Lexicon#lex-opaque-runtime), [Opaque Runtime Behavior](21-Ontology.Principles#arch-opaque-runtime-behavior)

Referenced by
[Self-Describing Structures](21-Ontology.Principles#arch-self-describing-structures), [Reflection](21-Ontology.Principles#arch-reflection)

Tensions
[Introspection Encapsulation](25-Ontology.Schema#tension-encapsulation-introspection)

Violated by
relying on undocumented internal structure

Detected by
introspection of private internals

Measured by
introspection usage risk

Refactored by
Add Public Metadata API

Enforced by
API boundaries

Before

```typescript
function supportsExport(plugin: any) {
  try {
    plugin.exportFoo(foo);
    return true;
  } catch {
    return false;
  }
}
```

After

```typescript
function supportsExport(plugin: Plugin) {
  return introspect(plugin).methods.includes("exportFoo");
}
```

### Compile-Time Evaluation

- Kind: [mechanism](25-Ontology.Schema#kind-mechanism)
- Severity: contextual
- Scope: compiler, build
- Layer: [Declarative Core](25-Ontology.Schema#layer-declarative-core)

Details

Requires
[Compile-Time Inputs](22-Ontology.Lexicon#lex-compile-time-inputs)

Reinforces
[Optimization](21-Ontology.Principles#arch-optimization), [Type Safety](21-Ontology.Principles#arch-type-safety)

Enables
[Early Error Detection](22-Ontology.Lexicon#lex-early-error-detection)

In tension with
[Build Complexity](22-Ontology.Lexicon#lex-build-complexity), [Runtime Dynamic Evaluation](22-Ontology.Lexicon#lex-runtime-dynamic-evaluation)

Conflicts with
none

Tensions
[Compile-Time Evaluation Build Complexity](25-Ontology.Schema#tension-build-complexity-compile-time-evaluation), [Compile-Time Evaluation Runtime Dynamic Evaluation](25-Ontology.Schema#tension-compile-time-evaluation-runtime-dynamic-evaluation)

Violated by
runtime work that could be validated/generated at compile time

Detected by
repeated runtime reflection/validation

Measured by
compile-time coverage

Refactored by
Move Check/Generation to Compile Time

Enforced by
compiler plugins/build checks

Before

```typescript
const fooRoutes = buildRoutesAtStartup(fooRouteDefinitions);
```

After

```typescript
const fooRoutes = compileTime(() => buildRoutes(fooRouteDefinitions));
export const routeTable = fooRoutes;
```

### Runtime Code Generation

- Kind: [mechanism](25-Ontology.Schema#kind-mechanism)
- Severity: contextual/discouraged unless justified
- Scope: runtime, framework
- Layer: [Declarative Core](25-Ontology.Schema#layer-declarative-core)

Details

Requires
[Safe Generation Boundary](22-Ontology.Lexicon#lex-safe-generation-boundary)

Reinforces
[Runtime Extensibility](21-Ontology.Principles#arch-runtime-extensibility)

Enables
[Dynamic Optimization/Adaptation](22-Ontology.Lexicon#lex-dynamic-optimization-adaptation)

In tension with
[Security/Debugging](22-Ontology.Lexicon#lex-security-debugging), [Static Safety](22-Ontology.Lexicon#lex-static-safety)

Conflicts with
none

Tensions
[Runtime Code Generation Security/Debugging](25-Ontology.Schema#tension-runtime-code-generation-security-debugging), [Runtime Code Generation Static Safety](25-Ontology.Schema#tension-runtime-code-generation-static-safety)

Violated by
unsafe eval, untrusted code generation

Detected by
dynamic eval with external input

Measured by
unsafe generation paths

Refactored by
Use Safe Generator, Sandbox, Precompile

Enforced by
[security policy](23-Ontology.Algorithms#algo-security-policy)

Before

```typescript
function mapFoo(row: any) {
  return { id: row["foo_id"], name: row["foo_name"], count: row["foo_count"] };
}
```

After

```typescript
const mapFoo = generateMapper<FooRow, Foo>({
  foo_id: "id",
  foo_name: "name",
  foo_count: "count",
});
```

### Domain-Specific Language (DSL)

- Kind: [pattern](25-Ontology.Schema#kind-pattern)
- Severity: contextual
- Scope: domain, configuration, rules
- Layer: [Declarative Core](25-Ontology.Schema#layer-declarative-core)

Details

Requires
[Formal Grammar/Semantics](22-Ontology.Lexicon#lex-formal-grammar-semantics)

Reinforces
[Declarative Configuration](21-Ontology.Principles#arch-declarative-configuration), [Ubiquitous Language](21-Ontology.Principles#arch-ubiquitous-language)

Enables
[Domain Expressiveness](22-Ontology.Lexicon#lex-domain-expressiveness)

In tension with
[Tooling/Maintenance](22-Ontology.Lexicon#lex-tooling-maintenance)

Conflicts with
[General-Purpose Boilerplate](22-Ontology.Lexicon#lex-general-purpose-boilerplate)

Tensions
[Domain-Specific Language (DSL) Tooling/Maintenance](25-Ontology.Schema#tension-domain-specific-language-dsl-tooling-maintenance)

Violated by
ambiguous ad-hoc mini-language

Detected by
stringly-typed rules without parser/schema

Measured by
DSL validation coverage

Refactored by
Define Grammar, Add Parser/Validator

Enforced by
DSL tests, schema/grammar checks

Before

```typescript
createWorkflow([
  { type: "validate", target: "foo" },
  { type: "save", target: "foo" },
  { type: "publish", target: "foo.created" },
]);
```

After

```typescript
fooWorkflow("create", (flow) =>
  flow.validate(FooSchema).save("FooStore").publish("FooCreated"),
);
```

### Language-Oriented Programming

- Kind: [approach](25-Ontology.Schema#kind-approach)
- Severity: contextual
- Scope: domain, platform, code generation
- Layer: [Declarative Core](25-Ontology.Schema#layer-declarative-core)

Details

Requires
[DSLs](22-Ontology.Lexicon#lex-dsls), [Code Generation or Interpreters](22-Ontology.Lexicon#lex-code-generation-or-interpreters)

Reinforces
[Domain Modeling](22-Ontology.Lexicon#lex-domain-modeling)

Enables
[High-Level Domain Expression](22-Ontology.Lexicon#lex-high-level-domain-expression)

In tension with
[Toolchain Complexity](22-Ontology.Lexicon#lex-toolchain-complexity), [One-Size General-Purpose Code](22-Ontology.Lexicon#lex-one-size-general-purpose-code)

Conflicts with
none

Tensions
[Language-Oriented Programming Toolchain Complexity](25-Ontology.Schema#tension-language-oriented-programming-toolchain-complexity), [Language-Oriented Programming One-Size General-Purpose Code](25-Ontology.Schema#tension-language-oriented-programming-one-size-general-purpose-code)

Violated by
proliferation of informal unvalidated DSLs

Detected by
multiple inconsistent rule/config syntaxes

Measured by
language consistency/tooling

Refactored by
Consolidate DSL, Add Tooling

Enforced by
grammar/schema validation

Before

```typescript
function processFoo(config: Record<string, unknown>) {
  interpretAdHocConfig(config);
}
```

After

```typescript
const FooPolicyLanguage = defineLanguage({
  expressions: ["field", "equals", "all", "any"],
  typeChecker: fooPolicyTypeChecker,
  evaluator: fooPolicyEvaluator,
});
FooPolicyLanguage.run(fooPolicy, foo);
```

### Model-Driven Architecture

- Kind: [approach](25-Ontology.Schema#kind-approach)
- Severity: contextual
- Scope: system, code generation, domain model
- Layer: [Declarative Core](25-Ontology.Schema#layer-declarative-core)

Details

Requires
[Formal Model](22-Ontology.Lexicon#lex-formal-model), [Transformation Rules](22-Ontology.Lexicon#lex-transformation-rules)

Reinforces
[Metadata-Driven Design](21-Ontology.Principles#arch-metadata-driven-design)

Enables
[Generated Implementations](22-Ontology.Lexicon#lex-generated-implementations)

In tension with
none

Conflicts with
[Handwritten Divergence](22-Ontology.Lexicon#lex-handwritten-divergence), [Model Drift](22-Ontology.Lexicon#lex-model-drift)

Violated by
generated code manually edited/diverged

Detected by
model-code drift

Measured by
generation conformance

Refactored by
Regenerate, Lock Generated Files, Update Model

Enforced by
generation CI

Before

```typescript
class FooController {}
class FooService {}
class FooRepository {}
class FooDto {}
```

After

```typescript
const fooModel = defineModel({
  entity: "Foo",
  fields: { id: "FooId", name: "string" },
  operations: ["create", "read", "rename"],
});
generateApplication(fooModel);
```

## Model Architecture

Every principle in this category is listed as a record. Each record carries its kind, its severity, the scopes it applies at and the layer it lives in, then the edge relations that join it to other records, the records that point back at it, the contracts that answer to it and the tensions it takes part in. The descriptors say how it is violated, detected, measured, repaired and enforced. Where the record carries one, an exemplar shows the shape before and after the principle is applied.

Relations diagram

The relations inside this category.

```mermaid
flowchart LR
n_artificial_intelligence_architecture["Artificial Intelligence Architecture"]
n_machine_learning_architecture["Machine Learning Architecture"]
n_model_governance["Model Governance"]
n_model_evaluation["Model Evaluation"]
n_model_inference["Model Inference"]
n_retrieval_augmented_generation["Retrieval-Augmented Generation (RAG)"]
n_vector_search["Vector Search"]
n_knowledge_graphs["Knowledge Graphs"]
n_explainability["Explainability"]
n_model_safety["Model Safety"]
n_prompt_engineering["Prompt Engineering"]
n_model_drift_monitoring["Model Drift Monitoring"]
n_agentic_architecture["Agentic Architecture"]
n_artificial_intelligence_architecture --> n_model_governance
n_artificial_intelligence_architecture --> n_model_evaluation
n_artificial_intelligence_architecture --> n_model_safety
n_artificial_intelligence_architecture -.-> n_explainability
n_machine_learning_architecture --> n_model_governance
n_model_governance --> n_model_safety
n_model_evaluation --> n_model_safety
n_model_inference --> n_artificial_intelligence_architecture
n_retrieval_augmented_generation --> n_explainability
n_vector_search --> n_retrieval_augmented_generation
n_knowledge_graphs --> n_explainability
n_model_safety --> n_model_governance
n_prompt_engineering --> n_model_inference
n_prompt_engineering --> n_model_evaluation
n_model_drift_monitoring --> n_model_evaluation
n_model_drift_monitoring --> n_model_governance
n_agentic_architecture --> n_model_inference
n_agentic_architecture --> n_explainability
n_agentic_architecture --> n_model_safety
```

### Artificial Intelligence Architecture

- Kind: [model](25-Ontology.Schema#kind-model)
- Severity: contextual/mandatory for model-backed systems
- Scope: model-backed system, application, platform
- Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Details

Requires
[Model Governance](21-Ontology.Principles#arch-model-governance), [Data/Model Boundaries](22-Ontology.Lexicon#lex-data-model-boundaries)

Reinforces
[Model Evaluation](21-Ontology.Principles#arch-model-evaluation), [Model Safety](21-Ontology.Principles#arch-model-safety)

Enables
[Model-Integrated Systems](22-Ontology.Lexicon#lex-model-integrated-systems)

In tension with
[Determinism](21-Ontology.Principles#arch-determinism), [Explainability](21-Ontology.Principles#arch-explainability)

Conflicts with
[Opaque Ungoverned Model Use](22-Ontology.Lexicon#lex-opaque-ungoverned-model-use)

Referenced by
[Model Inference](21-Ontology.Principles#arch-model-inference)

Tensions
[Artificial Intelligence Architecture Determinism](25-Ontology.Schema#tension-artificial-intelligence-architecture-determinism), [Artificial Intelligence Architecture Explainability](25-Ontology.Schema#tension-artificial-intelligence-architecture-explainability)

Violated by
model behavior integrated without evaluation/governance

Detected by
model calls without tests, [logging](21-Ontology.Principles#arch-logging), [fallback](22-Ontology.Lexicon#lex-fallback), [policy](22-Ontology.Lexicon#lex-policy)

Measured by
model quality/safety/evaluation coverage

Refactored by
Add Evaluation Harness, Add Model Boundary, Add Guardrails

Enforced by
model governance gates

Before

```typescript
async function answerFoo(prompt: string) {
  return model.generate(prompt);
}
```

After

```typescript
async function answerFoo(request: FooRequest) {
  const input = FooRequestSchema.parse(request);
  const context = await fooRetriever.retrieve(input.query);
  const output = await fooModel.generate(buildFooPrompt(input, context));
  return FooResponseSchema.parse(output);
}
```

### Machine Learning Architecture

- Kind: [model](25-Ontology.Schema#kind-model)
- Severity: contextual
- Scope: ML pipeline, model serving, data
- Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Details

Requires
[Data Pipeline](22-Ontology.Lexicon#lex-data-pipeline), [Training/Inference Separation](22-Ontology.Lexicon#lex-training-inference-separation)

Reinforces
[Reproducibility](21-Ontology.Principles#arch-reproducibility), [Model Governance](21-Ontology.Principles#arch-model-governance)

Enables
[Reliable Model Lifecycle](22-Ontology.Lexicon#lex-reliable-model-lifecycle)

In tension with
[Experimentation Speed](22-Ontology.Lexicon#lex-experimentation-speed)

Conflicts with
[Ad-Hoc Notebook-to-Production](22-Ontology.Lexicon#lex-ad-hoc-notebook-to-production)

Tensions
[Machine Learning Architecture Experimentation Speed](25-Ontology.Schema#tension-experimentation-speed-machine-learning-architecture)

Violated by
unversioned data/model/config

Detected by
missing lineage, untracked training inputs

Measured by
[reproducibility](21-Ontology.Principles#arch-reproducibility), drift, evaluation metrics

Refactored by
Add ML Pipeline, Version Data/Model/Config

Enforced by
MLOps gates

Before

```typescript
const model = trainFoo(loadAllData());
serve(model);
```

After

```typescript
const dataset = datasetRegistry.load("foo", "v3");
const features = fooFeaturePipeline.transform(dataset);
const model = trainFoo(features, versionedTrainingConfig);
modelRegistry.register(model, evaluateFooModel(model, validationSet));
```

### Model Governance

- Kind: [activity](25-Ontology.Schema#kind-activity)
- Severity: mandatory for production models
- Scope: model lifecycle, model-backed system
- Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Details

Requires
[Model Registry](22-Ontology.Lexicon#lex-model-registry), [Evaluation](22-Ontology.Lexicon#lex-evaluation), [Approval Policy](22-Ontology.Lexicon#lex-approval-policy)

Reinforces
[Compliance](21-Ontology.Principles#arch-compliance), [Model Safety](21-Ontology.Principles#arch-model-safety)

Enables
[Controlled Model Deployment](22-Ontology.Lexicon#lex-controlled-model-deployment)

In tension with
[Experiment Velocity](22-Ontology.Lexicon#lex-experiment-velocity)

Conflicts with
[Unapproved Model Deployment](22-Ontology.Lexicon#lex-unapproved-model-deployment), [Model Version Ambiguity](21-Ontology.Principles#arch-model-version-ambiguity)

Referenced by
[Artificial Intelligence Architecture](21-Ontology.Principles#arch-artificial-intelligence-architecture), [Machine Learning Architecture](21-Ontology.Principles#arch-machine-learning-architecture), [Model Safety](21-Ontology.Principles#arch-model-safety), [Model Drift Monitoring](21-Ontology.Principles#arch-model-drift-monitoring)

Tensions
[Model Governance Experiment Velocity](25-Ontology.Schema#tension-experiment-velocity-model-governance)

Violated by
deploying unapproved/untracked models

Detected by
model without lineage/approval/eval

Measured by
governance coverage

Refactored by
Add Registry, Add Approval Workflow, Add Eval Gates

Enforced by
CI/CD model gates

Before

```typescript
deployModel(newestModelFile());
```

After

```typescript
const candidate = modelRegistry.get("foo-model", "1.4.0");
requireApproval(candidate, ["model-owner", "risk-owner"]);
requirePolicyCompliance(candidate, fooModelPolicies);
deployModel(candidate);
```

### Model Evaluation

- Kind: [activity](25-Ontology.Schema#kind-activity)
- Severity: mandatory
- Scope: model, model-backed feature, pipeline
- Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Details

Requires
[Dataset](22-Ontology.Lexicon#lex-dataset), [Metrics](22-Ontology.Lexicon#lex-metrics), [Acceptance Criteria](22-Ontology.Lexicon#lex-acceptance-criteria)

Reinforces
[Model Safety](21-Ontology.Principles#arch-model-safety), [Correctness](21-Ontology.Principles#arch-correctness)

Enables
[Model Selection/Regression Detection](22-Ontology.Lexicon#lex-model-selection-regression-detection)

In tension with
[Metric Completeness](22-Ontology.Lexicon#lex-metric-completeness)

Conflicts with
[Untested Model Deployment](22-Ontology.Lexicon#lex-untested-model-deployment)

Referenced by
[Artificial Intelligence Architecture](21-Ontology.Principles#arch-artificial-intelligence-architecture), [Prompt Engineering](21-Ontology.Principles#arch-prompt-engineering), [Model Drift Monitoring](21-Ontology.Principles#arch-model-drift-monitoring)

Tensions
[Model Evaluation Metric Completeness](25-Ontology.Schema#tension-metric-completeness-model-evaluation)

Violated by
model change without evaluation

Detected by
missing eval report/gate

Measured by
task metrics, safety metrics, regression rate

Refactored by
Add Eval Suite, Add Regression Dataset

Enforced by
model CI gates

Before

```typescript
if (model.accuracy > 0.8) deploy(model);
```

After

```typescript
const evaluation = evaluateModel(model, {
  datasets: [fooValidationSet, fooStressSet],
  metrics: [precision, recall, calibration, latencyP95],
  slices: ["foo-kind", "foo-region"],
});
requireThresholds(evaluation, fooModelThresholds);
```

### Model Inference

- Kind: [capability](25-Ontology.Schema#kind-capability)
- Severity: contextual
- Scope: service, model serving
- Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Details

Requires
[Model Artifact](22-Ontology.Lexicon#lex-model-artifact), [Input/Output Contract](22-Ontology.Lexicon#lex-input-output-contract)

Reinforces
[Artificial Intelligence Architecture](21-Ontology.Principles#arch-artificial-intelligence-architecture)

Enables
[Runtime Prediction/Generation](22-Ontology.Lexicon#lex-runtime-prediction-generation)

In tension with
[Latency/Cost](22-Ontology.Lexicon#lex-latency-cost)

Conflicts with
[Training-Time-Only Model Logic](22-Ontology.Lexicon#lex-training-time-only-model-logic)

Referenced by
[Prompt Engineering](21-Ontology.Principles#arch-prompt-engineering), [Agentic Architecture](21-Ontology.Principles#arch-agentic-architecture)

Tensions
[Model Inference Latency/Cost](25-Ontology.Schema#tension-latency-cost-model-inference)

Violated by
inference without validation/observability/fallback

Detected by
raw model calls in business logic

Measured by
[latency](21-Ontology.Principles#arch-latency), error rate, output quality

Refactored by
Add Inference Service, Add Adapter/Contract

Enforced by
serving standards

Before

```typescript
const output = model.predict(input as any);
```

After

```typescript
const input = FooInferenceSchema.parse(rawInput);
const output = await inferenceRuntime.predict(fooModelVersion, input, {
  timeoutMs: 500,
  traceId,
});
return FooPredictionSchema.parse(output);
```

### Retrieval-Augmented Generation (RAG)

- Kind: [pattern](25-Ontology.Schema#kind-pattern)
- Severity: contextual
- Scope: language-model system, knowledge retrieval
- Aliases: RAG
- Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Details

Requires
[Retriever](22-Ontology.Lexicon#lex-retriever), [Document Store](22-Ontology.Lexicon#lex-document-store), [Grounding Strategy](22-Ontology.Lexicon#lex-grounding-strategy)

Reinforces
[Explainability](21-Ontology.Principles#arch-explainability), [Knowledge Freshness](22-Ontology.Lexicon#lex-knowledge-freshness)

Enables
[Contextual Generation](22-Ontology.Lexicon#lex-contextual-generation)

In tension with
[Retrieval Quality/Latency](22-Ontology.Lexicon#lex-retrieval-quality-latency)

Conflicts with
[Ungrounded Generation](22-Ontology.Lexicon#lex-ungrounded-generation)

Referenced by
[Vector Search](21-Ontology.Principles#arch-vector-search)

Tensions
[Retrieval-Augmented Generation (RAG) Retrieval Quality/Latency](25-Ontology.Schema#tension-retrieval-augmented-generation-rag-retrieval-quality-latency)

Violated by
answers generated without relevant retrieved context where required

Detected by
missing citations/context in grounded tasks

Measured by
retrieval precision/recall, groundedness

Refactored by
Add Retriever, Add Reranker, Add Citation Grounding

Enforced by
RAG evals

Before

```typescript
const answer = await model.generate(`Answer: ${question}`);
```

After

```typescript
const query = normalizeFooQuery(question);
const documents = await fooRetriever.search(query, { topK: 8 });
const groundedPrompt = buildGroundedFooPrompt(question, documents);
const answer = await model.generate(groundedPrompt);
return attachCitations(answer, documents);
```

### Vector Search

- Kind: [mechanism](25-Ontology.Schema#kind-mechanism)
- Severity: contextual
- Scope: retrieval, search, RAG
- Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Details

Requires
[Embeddings](22-Ontology.Lexicon#lex-embeddings), [Vector Index](22-Ontology.Lexicon#lex-vector-index)

Reinforces
[Retrieval-Augmented Generation (RAG)](21-Ontology.Principles#arch-retrieval-augmented-generation), [Semantic Search](22-Ontology.Lexicon#lex-semantic-search)

Enables
[Similarity Retrieval](22-Ontology.Lexicon#lex-similarity-retrieval)

In tension with
[Explainability/Recall](22-Ontology.Lexicon#lex-explainability-recall)

Conflicts with
[Exact Keyword Search Only](22-Ontology.Lexicon#lex-exact-keyword-search-only)

Tensions
[Vector Search Explainability/Recall](25-Ontology.Schema#tension-explainability-recall-vector-search)

Violated by
semantic retrieval requirement implemented with only brittle keyword matching

Detected by
poor semantic recall

Measured by
retrieval metrics, [latency](21-Ontology.Principles#arch-latency)

Refactored by
Add Embeddings, Add Vector Index, Tune Retrieval

Enforced by
retrieval evaluation

Before

```typescript
const results = foos.filter((foo) => foo.text.includes(query));
```

After

```typescript
const queryVector = await embedder.embed(query);
const results = await fooVectorIndex.search(queryVector, {
  topK: 10,
  filter: { tenantId },
});
```

### Knowledge Graphs

- Kind: [pattern](25-Ontology.Schema#kind-pattern)
- Severity: contextual
- Scope: knowledge modeling, retrieval, reasoning
- Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Details

Requires
[Entities](22-Ontology.Lexicon#lex-entities), [Relations](22-Ontology.Lexicon#lex-relations), [Schema/Ontology](22-Ontology.Lexicon#lex-schema-ontology)

Reinforces
[Semantic Consistency](21-Ontology.Principles#arch-semantic-consistency), [Explainability](21-Ontology.Principles#arch-explainability)

Enables
[Relationship-Aware Retrieval/Reasoning](22-Ontology.Lexicon#lex-relationship-aware-retrieval-reasoning)

In tension with
[Curation Cost](22-Ontology.Lexicon#lex-curation-cost)

Conflicts with
[Flat Document-Only Knowledge](22-Ontology.Lexicon#lex-flat-document-only-knowledge)

Tensions
[Knowledge Graphs Curation Cost](25-Ontology.Schema#tension-curation-cost-knowledge-graphs)

Violated by
relation-heavy domain modeled only as unstructured text

Detected by
repeated need for entity relationship traversal

Measured by
graph coverage, query accuracy

Refactored by
Extract Entities/Relations, Build Graph

Enforced by
schema/ontology validation

Before

```typescript
const fooLinks = new Map<string, string[]>();
fooLinks.set(foo.id, [bar.id, baz.id]);
```

After

```typescript
const graph = new KnowledgeGraph();
graph.addNode(foo.id, "Foo", foo);
graph.addNode(bar.id, "Bar", bar);
graph.addEdge(foo.id, "DEPENDS_ON", bar.id);
graph.addEdge(bar.id, "PRODUCES", baz.id);
```

### Explainability

- Kind: [quality-attribute](25-Ontology.Schema#kind-quality-attribute)
- Severity: contextual/mandatory in regulated domains
- Scope: model, model-backed system, decision flow
- Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Details

Requires
[Traceability](21-Ontology.Principles#arch-traceability), [Rationale/Evidence](22-Ontology.Lexicon#lex-rationale-evidence)

Reinforces
[Governance](21-Ontology.Principles#arch-governance), [Trust](22-Ontology.Lexicon#lex-trust)

Enables
[Audit and Debugging](22-Ontology.Lexicon#lex-audit-and-debugging)

In tension with
[Model Complexity](22-Ontology.Lexicon#lex-model-complexity)

Conflicts with
[Opaque Black-Box Decisions](22-Ontology.Lexicon#lex-opaque-black-box-decisions)

Referenced by
[Artificial Intelligence Architecture](21-Ontology.Principles#arch-artificial-intelligence-architecture), [Retrieval-Augmented Generation (RAG)](21-Ontology.Principles#arch-retrieval-augmented-generation), [Knowledge Graphs](21-Ontology.Principles#arch-knowledge-graphs), [Agentic Architecture](21-Ontology.Principles#arch-agentic-architecture)

Tensions
[Explainability Model Complexity](25-Ontology.Schema#tension-explainability-model-complexity)

Violated by
consequential model decisions without explanation/evidence

Detected by
missing rationale/feature attribution/citations

Measured by
explanation coverage/quality

Refactored by
Add Explanation Layer, Add Evidence Trace

Enforced by
model governance gates

Before

```typescript
return model.predict(foo.features);
```

After

```typescript
const prediction = await model.predict(foo.features);
const explanation = await explainer.explain({
  modelVersion: model.version,
  input: foo.features,
  prediction,
});
return { prediction, explanation };
```

### Model Safety

- Kind: [quality-attribute](25-Ontology.Schema#kind-quality-attribute)
- Severity: mandatory for model-backed systems
- Scope: model-backed system, model, application
- Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Details

Requires
[Evaluation](22-Ontology.Lexicon#lex-evaluation), [Guardrails](22-Ontology.Lexicon#lex-guardrails), [Monitoring](21-Ontology.Principles#arch-monitoring)

Reinforces
[Model Governance](21-Ontology.Principles#arch-model-governance), [Security](22-Ontology.Lexicon#lex-security)

Enables
[Safe Model Deployment](22-Ontology.Lexicon#lex-safe-model-deployment)

In tension with
[Capability/Utility](22-Ontology.Lexicon#lex-capability-utility)

Conflicts with
[Unguarded Model Autonomy](22-Ontology.Lexicon#lex-unguarded-model-autonomy)

Referenced by
[Artificial Intelligence Architecture](21-Ontology.Principles#arch-artificial-intelligence-architecture), [Model Governance](21-Ontology.Principles#arch-model-governance), [Model Evaluation](21-Ontology.Principles#arch-model-evaluation), [Agentic Architecture](21-Ontology.Principles#arch-agentic-architecture)

Tensions
[Model Safety Capability/Utility](25-Ontology.Schema#tension-capability-utility-model-safety)

Violated by
unsafe outputs/actions without guardrails

Detected by
safety eval failures, missing policy filters

Measured by
safety incident rate, eval pass rate

Refactored by
Add Guardrails, Add Human Review, Add Safety Evals

Enforced by
safety gates, runtime monitors

Before

```typescript
return model.generate(userPrompt);
```

After

```typescript
const input = await safety.validateInput(userPrompt);
const draft = await model.generate(input);
const checked = await safety.validateOutput(draft, {
  policy: "foo-assistant-v2",
});
if (!checked.allowed) return safeRefusal(checked.reasons);
return checked.output;
```

### Prompt Engineering

- Kind: [technique](25-Ontology.Schema#kind-technique)
- Severity: contextual/mandatory for model-backed systems
- Scope: model-backed system, language-model system, application
- Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Details

Requires
[Model Inference](21-Ontology.Principles#arch-model-inference)

Reinforces
[Model Evaluation](21-Ontology.Principles#arch-model-evaluation), [Reproducibility](21-Ontology.Principles#arch-reproducibility)

Enables
[Structured, Versioned Prompts](22-Ontology.Lexicon#lex-structured-versioned-prompts)

In tension with
[Robustness](22-Ontology.Lexicon#lex-robustness)

Conflicts with
[Prompt Sprawl](21-Ontology.Principles#arch-prompt-sprawl)

Tensions
[Prompt Engineering Robustness](25-Ontology.Schema#tension-prompt-engineering-robustness)

Violated by
prompts inlined and duplicated across call sites

Detected by
scattered prompt string literals

Measured by
duplicated prompt count

Refactored by
Centralize and Version Prompts

Enforced by
model design review

Before

```typescript
const answer = await model.generate("summarize: " + text);
```

After

```typescript
const prompt = fooPromptTemplate.render({
  task: "summarize",
  input: text,
  format: "bullet-points",
  maxWords: 100,
});
const answer = await model.generate(prompt, { temperature: 0, stop: ["\n\n"] });
```

### Model Drift Monitoring

- Kind: [activity](25-Ontology.Schema#kind-activity)
- Severity: mandatory for production models
- Scope: model-backed system, model lifecycle, operations
- Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Details

Requires
[Model Evaluation](21-Ontology.Principles#arch-model-evaluation)

Reinforces
[Observability](21-Ontology.Principles#arch-observability), [Model Governance](21-Ontology.Principles#arch-model-governance)

Enables
[Degradation Detection](22-Ontology.Lexicon#lex-degradation-detection), [Retraining Triggers](22-Ontology.Lexicon#lex-retraining-triggers)

In tension with
[Monitoring Cost](22-Ontology.Lexicon#lex-monitoring-cost)

Conflicts with
[Deploy-and-Forget Models](22-Ontology.Lexicon#lex-deploy-and-forget-models)

Tensions
[Model Drift Monitoring Monitoring Cost](25-Ontology.Schema#tension-model-drift-monitoring-monitoring-cost)

Violated by
model quality assumed stable after deployment

Detected by
no ongoing evaluation of live model outputs

Measured by
drift in accuracy/quality metrics over time

Refactored by
Instrument Drift Monitoring

Enforced by
model governance review

Before

```typescript
serveModel(fooModel);
```

After

```typescript
monitor.track(fooModel, {
  metrics: [inputDistribution, predictionConfidence, groundTruthLag],
  alertOn: { populationStabilityIndex: 0.2 },
});
```

### Agentic Architecture

- Kind: [pattern](25-Ontology.Schema#kind-pattern)
- Severity: contextual/mandatory in regulated domains
- Scope: model-backed system, reasoning, decision flow
- Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Details

Requires
[Model Inference](21-Ontology.Principles#arch-model-inference), [Tool Interface](22-Ontology.Lexicon#lex-tool-interface)

Reinforces
[Explainability](21-Ontology.Principles#arch-explainability), [Model Safety](21-Ontology.Principles#arch-model-safety)

Enables
[Bounded Tool-Using Agents](22-Ontology.Lexicon#lex-bounded-tool-using-agents), [Governed Autonomy](22-Ontology.Lexicon#lex-governed-autonomy)

In tension with
[Determinism](21-Ontology.Principles#arch-determinism)

Conflicts with
[Ungrounded Content](21-Ontology.Principles#arch-ungrounded-content)

Tensions
[Agentic Architecture Determinism](25-Ontology.Schema#tension-agentic-architecture-determinism)

Violated by
an unbounded model loop acting with no guardrails

Detected by
agent actions without tool scoping or step limits

Measured by
unguarded agent action rate

Refactored by
Bound the Agent with Tools, Limits, and Review

Enforced by
model safety review

Before

```typescript
const answer = await model.generate(question);
```

After

```typescript
const agent = createFooAgent({
  tools: [searchFoos, calculator, fooStore],
  maxSteps: 8,
});
const answer = await agent.run(question);
```

## Observability / Auditability / Traceability

Every principle in this category is listed as a record. Each record carries its kind, its severity, the scopes it applies at and the layer it lives in, then the edge relations that join it to other records, the records that point back at it, the contracts that answer to it and the tensions it takes part in. The descriptors say how it is violated, detected, measured, repaired and enforced. Where the record carries one, an exemplar shows the shape before and after the principle is applied.

Relations diagram

The relations inside this category.

```mermaid
flowchart LR
n_observability["Observability"]
n_logging["Logging"]
n_monitoring["Monitoring"]
n_alerting["Alerting"]
n_auditability["Auditability"]
n_audit_logging["Audit Logging"]
n_traceability["Traceability"]
n_correlation_id["Correlation ID"]
n_causation_id["Causation ID"]
n_distributed_tracing["Distributed Tracing"]
n_slo_sli["SLO/SLI"]
n_dashboards["Dashboards"]
n_logging --> n_traceability
n_alerting --> n_monitoring
n_auditability --> n_audit_logging
n_auditability --> n_traceability
n_audit_logging --> n_auditability
n_audit_logging --> n_traceability
n_traceability --> n_correlation_id
n_traceability --> n_auditability
n_correlation_id --> n_distributed_tracing
n_distributed_tracing --> n_observability
n_slo_sli --> n_monitoring
n_slo_sli --> n_observability
n_slo_sli --> n_alerting
n_dashboards --> n_monitoring
n_dashboards --> n_observability
n_dashboards --> n_traceability
```

### Observability

- Kind: [quality-attribute](25-Ontology.Schema#kind-quality-attribute)
- Severity: mandatory for production systems
- Scope: service, system, runtime
- Layer: [Observability](25-Ontology.Schema#layer-observability)

Details

Requires
[Logs](22-Ontology.Lexicon#lex-logs), [Metrics](22-Ontology.Lexicon#lex-metrics), [Traces](22-Ontology.Lexicon#lex-traces)

Reinforces
[Resilience](21-Ontology.Principles#arch-resilience), [Debuggability](22-Ontology.Lexicon#lex-debuggability)

Enables
[Incident Diagnosis](22-Ontology.Lexicon#lex-incident-diagnosis)

In tension with
[Cost/Noise](22-Ontology.Lexicon#lex-cost-noise)

Conflicts with
[Opaque System](22-Ontology.Lexicon#lex-opaque-system), [Unobservable Failure](21-Ontology.Principles#arch-unobservable-failure)

Referenced by
[Centralized Logging](21-Ontology.Principles#arch-centralized-logging), [Information Hiding](21-Ontology.Principles#arch-information-hiding), [Fail Fast](21-Ontology.Principles#arch-fail-fast), [Resilience](21-Ontology.Principles#arch-resilience), [Error Handling](21-Ontology.Principles#arch-error-handling), [Dead-Letter Queue](21-Ontology.Principles#arch-dead-letter-queue), [Model Drift Monitoring](21-Ontology.Principles#arch-model-drift-monitoring), [Distributed Tracing](21-Ontology.Principles#arch-distributed-tracing), [SLO/SLI](21-Ontology.Principles#arch-slo-sli), [Dashboards](21-Ontology.Principles#arch-dashboards), [Self-Healing Architecture](21-Ontology.Principles#arch-self-healing-architecture), [Canary Deployment](21-Ontology.Principles#arch-canary-deployment), [Chaos Engineering](21-Ontology.Principles#arch-chaos-engineering)

Tensions
[Observability Cost/Noise](25-Ontology.Schema#tension-cost-noise-observability)

Violated by
production behavior cannot be inferred

Detected by
missing telemetry around critical paths

Measured by
telemetry coverage, MTTR

Refactored by
Add Logs/Metrics/Traces

Enforced by
observability standards

Before

```typescript
async function processFoo(foo: Foo) {
  await fooStore.save(foo);
}
```

After

```typescript
async function processFoo(foo: Foo, telemetry: Telemetry) {
  return telemetry.trace("foo.process", { fooId: foo.id }, async (span) => {
    await fooStore.save(foo);
    span.event("foo.saved");
    telemetry.count("foo.processed", 1);
  });
}
```

### Logging

- Kind: [mechanism](25-Ontology.Schema#kind-mechanism)
- Severity: mandatory
- Scope: application, service
- Layer: [Observability](25-Ontology.Schema#layer-observability)

Details

Requires
[Structured Events](22-Ontology.Lexicon#lex-structured-events), [Context](22-Ontology.Lexicon#lex-context)

Reinforces
[Traceability](21-Ontology.Principles#arch-traceability), [Debugging](22-Ontology.Lexicon#lex-debugging)

Enables
[Incident Analysis](22-Ontology.Lexicon#lex-incident-analysis)

In tension with
[Noise/Personal Data Leakage](22-Ontology.Lexicon#lex-noise-personal-data-leakage)

Conflicts with
[Silent Failure](22-Ontology.Lexicon#lex-silent-failure), [Log-as-Control-Flow](21-Ontology.Principles#arch-log-as-control-flow)

Tensions
[Logging Noise/Personal Data Leakage](25-Ontology.Schema#tension-logging-noise-personal-data-leakage)

Violated by
missing or unstructured critical logs

Detected by
absence of logs on error/business events

Measured by
log coverage, signal/noise ratio

Refactored by
Add Structured Logs, Add Context

Enforced by
logging policy, linting

Before

```typescript
console.log("saved", foo);
```

After

```typescript
logger.info("foo.saved", { fooId: foo.id, version: foo.version });
```

### Monitoring

- Kind: [mechanism](25-Ontology.Schema#kind-mechanism)
- Severity: mandatory
- Scope: service, infrastructure
- Layer: [Observability](25-Ontology.Schema#layer-observability)

Details

Requires
[Metrics](22-Ontology.Lexicon#lex-metrics), [Thresholds](22-Ontology.Lexicon#lex-thresholds)

Reinforces
[Reliability](22-Ontology.Lexicon#lex-reliability)

Enables
[Failure Detection](22-Ontology.Lexicon#lex-failure-detection)

In tension with
[Alert Noise](22-Ontology.Lexicon#lex-alert-noise)

Conflicts with
[Blind Operation](22-Ontology.Lexicon#lex-blind-operation)

Referenced by
[Model Safety](21-Ontology.Principles#arch-model-safety), [Alerting](21-Ontology.Principles#arch-alerting), [SLO/SLI](21-Ontology.Principles#arch-slo-sli), [Dashboards](21-Ontology.Principles#arch-dashboards), [Resource Utilization](21-Ontology.Principles#arch-resource-utilization)

Tensions
[Monitoring Alert Noise](25-Ontology.Schema#tension-alert-noise-monitoring)

Violated by
no metrics for critical resources/SLIs

Detected by
missing dashboards/SLI metrics

Measured by
metric coverage, detection latency

Refactored by
Add Metrics, Define SLIs

Enforced by
production readiness checklist

Before

```typescript
setInterval(() => report(fooQueue.length), 60_000);
```

After

```typescript
metrics.gauge("foo.queue.depth", () => fooQueue.length);
metrics.histogram("foo.processing.duration_ms", fooProcessingDuration);
```

### Alerting

- Kind: [mechanism](25-Ontology.Schema#kind-mechanism)
- Severity: mandatory
- Scope: operations, service
- Layer: [Observability](25-Ontology.Schema#layer-observability)

Details

Requires
[Monitoring](21-Ontology.Principles#arch-monitoring), [Thresholds](22-Ontology.Lexicon#lex-thresholds)

Reinforces
[Incident Response](22-Ontology.Lexicon#lex-incident-response)

Enables
[Timely Intervention](22-Ontology.Lexicon#lex-timely-intervention)

In tension with
[Alert Fatigue](22-Ontology.Lexicon#lex-alert-fatigue)

Conflicts with
[Silent Failure](22-Ontology.Lexicon#lex-silent-failure), [Observability Noise](21-Ontology.Principles#arch-observability-noise)

Referenced by
[SLO/SLI](21-Ontology.Principles#arch-slo-sli)

Tensions
[Alerting Alert Fatigue](25-Ontology.Schema#tension-alert-fatigue-alerting)

Violated by
critical failures without alert

Detected by
incident reported by customers before monitoring caught it

Measured by
MTTD, alert precision

Refactored by
Add Alert, Tune Thresholds

Enforced by
on-call policy

Before

```typescript
if (errorRate > 0.05) notify("foo errors");
```

After

```typescript
alerts.define("FooErrorBudgetBurn", {
  condition: rate("foo.errors", "5m") > 0.05,
  for: "10m",
  severity: "critical",
});
```

### Auditability

- Kind: [quality-attribute](25-Ontology.Schema#kind-quality-attribute)
- Severity: mandatory for regulated/sensitive systems
- Scope: system, data, security
- Layer: [Observability](25-Ontology.Schema#layer-observability)

Details

Requires
[Audit Logging](21-Ontology.Principles#arch-audit-logging), [Traceability](21-Ontology.Principles#arch-traceability)

Reinforces
[Compliance](21-Ontology.Principles#arch-compliance)

Enables
[Accountability](22-Ontology.Lexicon#lex-accountability)

In tension with
[Storage/Privacy](22-Ontology.Lexicon#lex-storage-privacy)

Conflicts with
[Opaque Mutation](22-Ontology.Lexicon#lex-opaque-mutation)

Referenced by
[Centralized Logging](21-Ontology.Principles#arch-centralized-logging), [Reproducibility](21-Ontology.Principles#arch-reproducibility), [Event Sourcing](21-Ontology.Principles#arch-event-sourcing), [Append-Only Log](21-Ontology.Principles#arch-append-only-log), [Audit Logging](21-Ontology.Principles#arch-audit-logging), [Traceability](21-Ontology.Principles#arch-traceability), [Compliance](21-Ontology.Principles#arch-compliance), [Continuous Compliance](21-Ontology.Principles#arch-continuous-compliance)

Tensions
[Auditability Storage/Privacy](25-Ontology.Schema#tension-auditability-storage-privacy)

Violated by
critical action without audit record

Detected by
missing audit event for sensitive operation

Measured by
audit event coverage

Refactored by
Add Audit Log, Add Actor/Reason Metadata

Enforced by
compliance gates

Before

```typescript
function renameFoo(foo: Foo, name: string) {
  foo.name = name;
}
```

After

```typescript
function renameFoo(foo: Foo, name: string, actor: Actor) {
  const previous = foo.name;
  foo.rename(name);
  audit.append({
    action: "FooRenamed",
    fooId: foo.id,
    actorId: actor.id,
    previous,
    next: name,
  });
}
```

### Audit Logging

- Kind: [mechanism](25-Ontology.Schema#kind-mechanism)
- Severity: mandatory for sensitive systems
- Scope: security, compliance, data mutation
- Layer: [Observability](25-Ontology.Schema#layer-observability)

Details

Requires
[Actor](22-Ontology.Lexicon#lex-actor), [Action](22-Ontology.Lexicon#lex-action), [Timestamp](22-Ontology.Lexicon#lex-timestamp), [Target](22-Ontology.Lexicon#lex-target)

Reinforces
[Auditability](21-Ontology.Principles#arch-auditability), [Traceability](21-Ontology.Principles#arch-traceability)

Enables
[Forensics](22-Ontology.Lexicon#lex-forensics)

In tension with
[Privacy](22-Ontology.Lexicon#lex-privacy)

Conflicts with
[Untracked Mutation](22-Ontology.Lexicon#lex-untracked-mutation)

Referenced by
[Auditability](21-Ontology.Principles#arch-auditability)

Tensions
[Audit Logging Privacy](25-Ontology.Schema#tension-audit-logging-privacy)

Violated by
sensitive operation without immutable record

Detected by
missing audit instrumentation

Measured by
audit coverage

Refactored by
Add Audit Event, Protect Audit Store

Enforced by
[policy-as-code](21-Ontology.Principles#arch-policy-as-code), [tests](22-Ontology.Lexicon#lex-tests)

Before

```typescript
logger.info(`user ${user.id} changed foo ${foo.id}`);
```

After

```typescript
auditLog.append({
  eventId: eventId(),
  action: "FOO_UPDATE",
  actorId: user.id,
  resourceId: foo.id,
  occurredAt: clock.now().toISOString(),
});
```

### Traceability

- Kind: [quality-attribute](25-Ontology.Schema#kind-quality-attribute)
- Severity: mandatory
- Scope: request, workflow, change
- Layer: [Observability](25-Ontology.Schema#layer-observability)

Details

Requires
[Correlation ID](21-Ontology.Principles#arch-correlation-id), [Logs/Traces](22-Ontology.Lexicon#lex-logs-traces)

Reinforces
[Debuggability](22-Ontology.Lexicon#lex-debuggability), [Auditability](21-Ontology.Principles#arch-auditability)

Enables
[End-to-End Causality](22-Ontology.Lexicon#lex-end-to-end-causality)

In tension with
[Metadata Propagation Overhead](22-Ontology.Lexicon#lex-metadata-propagation-overhead)

Conflicts with
[Anonymous Flow](22-Ontology.Lexicon#lex-anonymous-flow)

Referenced by
[Architecture Decision Records (ADR)](21-Ontology.Principles#arch-architecture-decision-records), [Chain of Responsibility Pattern](21-Ontology.Principles#arch-chain-of-responsibility-pattern), [Causality](21-Ontology.Principles#arch-causality), [Causal Dependency](21-Ontology.Principles#arch-causal-dependency), [Choreography](21-Ontology.Principles#arch-choreography), [Explainability](21-Ontology.Principles#arch-explainability), [Logging](21-Ontology.Principles#arch-logging), [Auditability](21-Ontology.Principles#arch-auditability), [Audit Logging](21-Ontology.Principles#arch-audit-logging), [Dashboards](21-Ontology.Principles#arch-dashboards), [Inversion of Control (IoC)](21-Ontology.Principles#arch-inversion-of-control), [Dynamic Dispatch](21-Ontology.Principles#arch-dynamic-dispatch), [Polymorphism](21-Ontology.Principles#arch-polymorphism)

Tensions
[Traceability Metadata Propagation Overhead](25-Ontology.Schema#tension-metadata-propagation-overhead-traceability)

Violated by
uncorrelated logs/events

Detected by
missing correlation propagation

Measured by
trace completeness

Refactored by
Add Correlation ID, Propagate Context

Enforced by
middleware, tracing policy

Before

```typescript
await processFoo(foo);
```

After

```typescript
const trace = traceContext.start({ operation: "processFoo", fooId: foo.id });
await processFoo(foo, trace);
trace.finish();
```

### Correlation ID

- Kind: [mechanism](25-Ontology.Schema#kind-mechanism)
- Severity: mandatory for distributed systems
- Scope: request, message, workflow
- Layer: [Observability](25-Ontology.Schema#layer-observability)

Details

Requires
[Context Propagation](22-Ontology.Lexicon#lex-context-propagation)

Reinforces
[Distributed Tracing](21-Ontology.Principles#arch-distributed-tracing)

Enables
[Request-Level Traceability](22-Ontology.Lexicon#lex-request-level-traceability)

In tension with
[Header/Metadata Management](22-Ontology.Lexicon#lex-header-metadata-management)

Conflicts with
[Uncorrelated Events](22-Ontology.Lexicon#lex-uncorrelated-events)

Referenced by
[Traceability](21-Ontology.Principles#arch-traceability)

Tensions
[Correlation ID Header/Metadata Management](25-Ontology.Schema#tension-correlation-id-header-metadata-management)

Violated by
logs/events without correlation identifier

Detected by
missing correlation field

Measured by
correlation coverage

Refactored by
Add Middleware, Propagate Header

Enforced by
logging/tracing standards

Before

```typescript
await http.post("/bar", { fooId: foo.id });
```

After

```typescript
const correlationId =
  request.headers.get("X-Correlation-ID") ?? idSource.next();
await http.post(
  "/bar",
  { fooId: foo.id },
  { headers: { "X-Correlation-ID": correlationId } },
);
```

### Causation ID

- Kind: [mechanism](25-Ontology.Schema#kind-mechanism)
- Severity: recommended
- Scope: event, message, workflow
- Layer: [Observability](25-Ontology.Schema#layer-observability)

Details

Requires
[Event Metadata](22-Ontology.Lexicon#lex-event-metadata)

Reinforces
[Causality](21-Ontology.Principles#arch-causality), [Audit Trail](22-Ontology.Lexicon#lex-audit-trail)

Enables
[Cause-Effect Reconstruction](22-Ontology.Lexicon#lex-cause-effect-reconstruction)

In tension with
[Metadata Verbosity](22-Ontology.Lexicon#lex-metadata-verbosity)

Conflicts with
[Unlinked Events](22-Ontology.Lexicon#lex-unlinked-events)

Tensions
[Causation ID Metadata Verbosity](25-Ontology.Schema#tension-causation-id-metadata-verbosity)

Violated by
event chains without parent cause

Detected by
missing causation field in event metadata

Measured by
causation coverage

Refactored by
Add Causation Metadata

Enforced by
event schema rules

Before

```typescript
events.publish({ id: eventId(), type: "BarCreated", fooId: event.fooId });
```

After

```typescript
events.publish({
  id: eventId(),
  type: "BarCreated",
  fooId: event.fooId,
  correlationId: event.correlationId,
  causationId: event.id,
});
```

### Distributed Tracing

- Kind: [mechanism](25-Ontology.Schema#kind-mechanism)
- Severity: mandatory for distributed systems
- Scope: distributed system, service mesh
- Layer: [Observability](25-Ontology.Schema#layer-observability)

Details

Requires
[Trace Context Propagation](22-Ontology.Lexicon#lex-trace-context-propagation)

Reinforces
[Observability](21-Ontology.Principles#arch-observability), [Causality](21-Ontology.Principles#arch-causality)

Enables
[Latency/Failure Root Cause Analysis](22-Ontology.Lexicon#lex-latency-failure-root-cause-analysis)

In tension with
[Overhead/Sampling](22-Ontology.Lexicon#lex-overhead-sampling)

Conflicts with
[Opaque Distributed Calls](22-Ontology.Lexicon#lex-opaque-distributed-calls)

Referenced by
[Correlation ID](21-Ontology.Principles#arch-correlation-id)

Tensions
[Distributed Tracing Overhead/Sampling](25-Ontology.Schema#tension-distributed-tracing-overhead-sampling)

Violated by
service calls without trace propagation

Detected by
broken traces, missing spans

Measured by
trace completeness, span coverage

Refactored by
Add Tracing Middleware, Propagate Context

Enforced by
observability policy

Before

```typescript
await fooService.call();
await barService.call();
```

After

```typescript
await tracer.span("foo.request", async (span) => {
  await fooService.call({ traceparent: span.traceparent });
  await barService.call({ traceparent: span.traceparent });
});
```

### SLO/SLI

- Kind: [constraint](25-Ontology.Schema#kind-constraint)
- Severity: mandatory for production systems
- Scope: service, reliability, operations
- Layer: [Observability](25-Ontology.Schema#layer-observability)

Details

Requires
[Monitoring](21-Ontology.Principles#arch-monitoring)

Reinforces
[Observability](21-Ontology.Principles#arch-observability), [Alerting](21-Ontology.Principles#arch-alerting)

Enables
[Objective Reliability Targets](22-Ontology.Lexicon#lex-objective-reliability-targets), [Error-Budget Decisions](22-Ontology.Lexicon#lex-error-budget-decisions)

In tension with
[Feature Velocity](22-Ontology.Lexicon#lex-feature-velocity)

Conflicts with
[Vague Reliability Goals](22-Ontology.Lexicon#lex-vague-reliability-goals)

Tensions
[SLO/SLI Feature Velocity](25-Ontology.Schema#tension-feature-velocity-slo-sli)

Violated by
reliability judged by subjective feel

Detected by
no measured indicator behind reliability claims

Measured by
SLO attainment vs error budget

Refactored by
Define SLIs and SLOs

Enforced by
reliability review

Before

```typescript
alert.when(latency > 1000);
```

After

```typescript
const fooLatencySli = ratio("foo.requests.fast", "foo.requests.total");
defineSLO("foo-latency", {
  sli: fooLatencySli,
  objective: 0.99,
  window: "30d",
  errorBudget: 0.01,
});
```

### Dashboards

- Kind: [artifact](25-Ontology.Schema#kind-artifact)
- Severity: recommended
- Scope: service, operations, visibility
- Layer: [Observability](25-Ontology.Schema#layer-observability)

Details

Requires
[Monitoring](21-Ontology.Principles#arch-monitoring)

Reinforces
[Observability](21-Ontology.Principles#arch-observability), [Traceability](21-Ontology.Principles#arch-traceability)

Enables
[At-a-Glance System Health](22-Ontology.Lexicon#lex-at-a-glance-system-health), [Trend Visibility](22-Ontology.Lexicon#lex-trend-visibility)

In tension with
[Dashboard Sprawl](22-Ontology.Lexicon#lex-dashboard-sprawl)

Conflicts with
[Log-Grep-Only Diagnosis](22-Ontology.Lexicon#lex-log-grep-only-diagnosis)

Tensions
[Dashboards Dashboard Sprawl](25-Ontology.Schema#tension-dashboard-sprawl-dashboards)

Violated by
operators grepping raw logs to judge health

Detected by
no curated view of key signals

Measured by
time-to-diagnose during incidents

Refactored by
Build Signal Dashboards

Enforced by
operations review

Before

```typescript
grepLogsForFooErrors();
```

After

```typescript
const fooDashboard = dashboard("foo-health", {
  panels: [
    rate("foo.errors"),
    histogram("foo.latency"),
    gauge("foo.queue.depth"),
  ],
});
```

## Plugin / Extensibility / IoC

Every principle in this category is listed as a record. Each record carries its kind, its severity, the scopes it applies at and the layer it lives in, then the edge relations that join it to other records, the records that point back at it, the contracts that answer to it and the tensions it takes part in. The descriptors say how it is violated, detected, measured, repaired and enforced. Where the record carries one, an exemplar shows the shape before and after the principle is applied.

Relations diagram

The relations inside this category.

```mermaid
flowchart LR
n_plugin_architecture["Plugin Architecture"]
n_extension_points["Extension Points"]
n_inversion_of_control["Inversion of Control (IoC)"]
n_dependency_injection["Dependency Injection"]
n_service_registry["Service Registry"]
n_registry_pattern["Registry Pattern"]
n_service_locator_pattern["Service Locator Pattern"]
n_feature_toggle["Feature Toggle"]
n_plugin_architecture --> n_extension_points
n_extension_points --> n_plugin_architecture
n_inversion_of_control --> n_dependency_injection
```

### Plugin Architecture

- Kind: [style](25-Ontology.Schema#kind-style)
- Severity: contextual
- Scope: component, runtime, system
- Layer: [Extensibility Core](25-Ontology.Schema#layer-extensibility-core)

Details

Requires
[Extension Points](21-Ontology.Principles#arch-extension-points), [Stable Interfaces](21-Ontology.Principles#arch-stable-interfaces), [Discovery](22-Ontology.Lexicon#lex-discovery)

Reinforces
[Open/Closed Principle (OCP)](21-Ontology.Principles#arch-open-closed), [Modularity](21-Ontology.Principles#arch-modularity)

Enables
[Runtime Extensibility](21-Ontology.Principles#arch-runtime-extensibility)

In tension with
[Static Analysis](21-Ontology.Principles#arch-static-analysis), [Security](22-Ontology.Lexicon#lex-security)

Conflicts with
[Hardcoded Extensions](22-Ontology.Lexicon#lex-hardcoded-extensions)

Referenced by
[Modularity](21-Ontology.Principles#arch-modularity), [Composability](21-Ontology.Principles#arch-composability), [Replaceability](21-Ontology.Principles#arch-replaceability), [Self-Describing Architecture](21-Ontology.Principles#arch-self-describing-architecture), [Extension Points](21-Ontology.Principles#arch-extension-points), [Runtime Discovery](21-Ontology.Principles#arch-runtime-discovery), [Runtime Extensibility](21-Ontology.Principles#arch-runtime-extensibility), [Open/Closed Principle (OCP)](21-Ontology.Principles#arch-open-closed)

Tensions
[Plugin Architecture Static Analysis](25-Ontology.Schema#tension-plugin-architecture-static-analysis), [Plugin Architecture Security](25-Ontology.Schema#tension-plugin-architecture-security)

Violated by
core importing plugin implementations

Detected by
direct plugin imports, central switch for plugins

Measured by
plugin isolation score

Refactored by
Introduce SPI, Add Registry, Extract Extension Point

Enforced by
plugin contract tests, dependency rules

Before

```typescript
class FooApp {
  run() {
    new FooExport().run();
    new BarExport().run();
  }
}
```

After

```typescript
interface FooPlugin {
  name: string;
  setup(app: FooApp): void;
}
class FooApp {
  constructor(private readonly plugins: readonly FooPlugin[]) {}
  run() {
    this.plugins.forEach((plugin) => plugin.setup(this));
  }
}
```

### Extension Points

- Kind: [mechanism](25-Ontology.Schema#kind-mechanism)
- Severity: recommended
- Scope: framework, plugin, module
- Layer: [Extensibility Core](25-Ontology.Schema#layer-extensibility-core)

Details

Requires
[Stable Interfaces](21-Ontology.Principles#arch-stable-interfaces), [Contracts](22-Ontology.Lexicon#lex-contracts)

Reinforces
[Open/Closed Principle (OCP)](21-Ontology.Principles#arch-open-closed), [Plugin Architecture](21-Ontology.Principles#arch-plugin-architecture)

Enables
[Third-Party Extension](22-Ontology.Lexicon#lex-third-party-extension)

In tension with
[API Surface Growth](22-Ontology.Lexicon#lex-api-surface-growth)

Conflicts with
[Closed Core](22-Ontology.Lexicon#lex-closed-core)

Referenced by
[Plugin Architecture](21-Ontology.Principles#arch-plugin-architecture), [Runtime Extensibility](21-Ontology.Principles#arch-runtime-extensibility), [Open/Closed Principle (OCP)](21-Ontology.Principles#arch-open-closed)

Tensions
[Extension Points API Surface Growth](25-Ontology.Schema#tension-api-surface-growth-extension-points)

Violated by
modifying internals to add behavior

Detected by
repeated core edits for variants

Measured by
extension coverage

Refactored by
Add Hook, Add SPI, Extract Interface

Enforced by
extension tests, API review

Before

```typescript
function saveFoo(foo: Foo) {
  validateFoo(foo);
  fooStore.save(foo);
  sendFooEmail(foo);
}
```

After

```typescript
type FooHooks = {
  beforeSave: Array<(foo: Foo) => void>;
  afterSave: Array<(foo: Foo) => void>;
};
function saveFoo(foo: Foo, hooks: FooHooks) {
  hooks.beforeSave.forEach((hook) => hook(foo));
  fooStore.save(foo);
  hooks.afterSave.forEach((hook) => hook(foo));
}
```

### Inversion of Control (IoC)

- Kind: [principle](25-Ontology.Schema#kind-principle)
- Severity: recommended
- Scope: framework, runtime, component
- Layer: [Extensibility Core](25-Ontology.Schema#layer-extensibility-core)

Details

Requires
[Abstraction](21-Ontology.Principles#arch-abstraction), [Composition Root](22-Ontology.Lexicon#lex-composition-root)

Reinforces
[Dependency Inversion Principle (DIP)](21-Ontology.Principles#arch-dependency-inversion), [Dependency Injection](21-Ontology.Principles#arch-dependency-injection)

Enables
[Framework Control Flow](22-Ontology.Lexicon#lex-framework-control-flow), [Plugins](22-Ontology.Lexicon#lex-plugins)

In tension with
[Traceability](21-Ontology.Principles#arch-traceability)

Conflicts with
[Direct Control Ownership](22-Ontology.Lexicon#lex-direct-control-ownership)

Tensions
[Inversion of Control (IoC) Traceability](25-Ontology.Schema#tension-inversion-of-control-ioc-traceability)

Violated by
application manually controlling framework-owned lifecycle

Detected by
scattered object lifecycle construction

Measured by
composition centralization

Refactored by
Introduce Container, Extract Composition Root

Enforced by
lifecycle rules

Before

```typescript
class FooJob {
  run() {
    const store = new SqlFooStore();
    return store.save(makeFoo());
  }
}
```

After

```typescript
class FooJob {
  constructor(
    private readonly make: () => Foo,
    private readonly store: FooStore,
  ) {}
  run() {
    return this.store.save(this.make());
  }
}
container.run(FooJob);
```

### Dependency Injection

- Kind: [pattern](25-Ontology.Schema#kind-pattern)
- Severity: recommended
- Scope: class, module, component
- Layer: [Extensibility Core](25-Ontology.Schema#layer-extensibility-core)

Details

Requires
[Abstraction](21-Ontology.Principles#arch-abstraction), [Composition Root](22-Ontology.Lexicon#lex-composition-root)

Reinforces
[Dependency Inversion Principle (DIP)](21-Ontology.Principles#arch-dependency-inversion), [Testability](21-Ontology.Principles#arch-testability)

Enables
[Mocking](22-Ontology.Lexicon#lex-mocking), [Replaceability](21-Ontology.Principles#arch-replaceability)

In tension with
[Constructor Complexity](22-Ontology.Lexicon#lex-constructor-complexity)

Conflicts with
[Hardcoded Instantiation](22-Ontology.Lexicon#lex-hardcoded-instantiation), [Ambient Context](21-Ontology.Principles#arch-ambient-context)

Referenced by
[Interface-Based Design](21-Ontology.Principles#arch-interface-based-design), [Singleton Pattern](21-Ontology.Principles#arch-singleton-pattern), [Inversion of Control (IoC)](21-Ontology.Principles#arch-inversion-of-control), [Dependency Inversion Principle (DIP)](21-Ontology.Principles#arch-dependency-inversion)

Tensions
[Dependency Injection Constructor Complexity](25-Ontology.Schema#tension-constructor-complexity-dependency-injection)

Violated by
newing dependencies inside business logic

Detected by
direct construction of external dependencies

Measured by
injected dependency ratio

Refactored by
Inject Constructor Parameter, Add Factory

Enforced by
lint rules, dependency review

Before

```typescript
class FooService {
  private readonly clock = new SystemClock();
  private readonly store = new SqlFooStore();
}
```

After

```typescript
class FooService {
  constructor(
    private readonly clock: Clock,
    private readonly store: FooStore,
  ) {}
}
```

### Service Registry

- Kind: [mechanism](25-Ontology.Schema#kind-mechanism)
- Severity: contextual
- Scope: runtime, service, plugin
- Layer: [Extensibility Core](25-Ontology.Schema#layer-extensibility-core)

Details

Requires
[Registration Protocol](22-Ontology.Lexicon#lex-registration-protocol)

Reinforces
[Discovery](22-Ontology.Lexicon#lex-discovery), [Runtime Binding](21-Ontology.Principles#arch-runtime-binding)

Enables
[Dynamic Resolution](22-Ontology.Lexicon#lex-dynamic-resolution)

In tension with
[Registry Availability](22-Ontology.Lexicon#lex-registry-availability)

Conflicts with
[Hardcoded Lookup](22-Ontology.Lexicon#lex-hardcoded-lookup)

Referenced by
[Service Discovery](21-Ontology.Principles#arch-service-discovery)

Tensions
[Service Registry Registry Availability](25-Ontology.Schema#tension-registry-availability-service-registry)

Violated by
manual endpoint/plugin lookup

Detected by
static lookup tables

Measured by
registry coverage

Refactored by
Register Service, Add Discovery Client

Enforced by
startup checks, [health checks](21-Ontology.Principles#arch-health-checks)

Before

```typescript
const fooService = new FooService(new SqlFooStore());
const barService = new BarService(new SqlBarStore());
```

After

```typescript
const services = new ServiceRegistry();
services.register("FooStore", () => new SqlFooStore());
services.register("FooService", (r) => new FooService(r.resolve("FooStore")));
```

### Registry Pattern

- Kind: [pattern](25-Ontology.Schema#kind-pattern)
- Severity: contextual
- Scope: runtime, module, plugin
- Layer: [Extensibility Core](25-Ontology.Schema#layer-extensibility-core)

Details

Requires
[Keyed Registration](22-Ontology.Lexicon#lex-keyed-registration)

Reinforces
[Discovery](22-Ontology.Lexicon#lex-discovery), [Factory Pattern](21-Ontology.Principles#arch-factory-pattern)

Enables
[Dynamic Lookup](22-Ontology.Lexicon#lex-dynamic-lookup)

In tension with
[Global State](22-Ontology.Lexicon#lex-global-state)

Conflicts with
[Direct Reference](22-Ontology.Lexicon#lex-direct-reference)

Tensions
[Registry Pattern Global State](25-Ontology.Schema#tension-global-state-registry-pattern)

Violated by
ungoverned global registry

Detected by
mutable global maps without lifecycle

Measured by
registry consistency

Refactored by
Encapsulate Registry, Add Typed Keys

Enforced by
registry validation

Before

```typescript
function makeFoo(kind: string) {
  if (kind === "foo") return new Foo1();
  if (kind === "bar") return new Bar();
  throw new Error("unknown kind");
}
```

After

```typescript
type FooFactory = () => Foo;
const registry = new Map<string, FooFactory>();
export const registerFoo = (kind: string, factory: FooFactory) =>
  registry.set(kind, factory);
export const makeFoo = (kind: string) =>
  registry.get(kind)?.() ?? fail(`unknown ${kind}`);
```

### Service Locator Pattern

- Kind: [pattern](25-Ontology.Schema#kind-pattern)
- Severity: discouraged
- Scope: runtime, dependency access
- Layer: [Extensibility Core](25-Ontology.Schema#layer-extensibility-core)

Details

Requires
[Registry](22-Ontology.Lexicon#lex-registry)

Reinforces
[Runtime Lookup](22-Ontology.Lexicon#lex-runtime-lookup)

Enables
[Late Resolution](22-Ontology.Lexicon#lex-late-resolution)

In tension with
[Testability](21-Ontology.Principles#arch-testability), [Dependency Inversion Principle (DIP)](21-Ontology.Principles#arch-dependency-inversion), [Explicit Dependencies](22-Ontology.Lexicon#lex-explicit-dependencies)

Conflicts with
none

Tensions
[Service Locator Pattern Testability](25-Ontology.Schema#tension-service-locator-pattern-testability), [Service Locator Pattern Dependency Inversion Principle (DIP)](25-Ontology.Schema#tension-dependency-inversion-principle-dip-service-locator-pattern), [Service Locator Pattern Explicit Dependencies](25-Ontology.Schema#tension-explicit-dependencies-service-locator-pattern)

Violated by
hidden dependencies through global locator

Detected by
service locator calls inside domain logic

Measured by
hidden dependency count

Refactored by
Replace with Dependency Injection

Enforced by
banned API rules

Before

```typescript
class FooController {
  save(foo: Foo) {
    const store = serviceLocator.resolve<FooStore>("FooStore");
    return store.save(foo);
  }
}
```

After

```typescript
class FooController {
  constructor(private readonly store: FooStore) {}
  save(foo: Foo) {
    return this.store.save(foo);
  }
}
```

### Feature Toggle

- Kind: [mechanism](25-Ontology.Schema#kind-mechanism)
- Severity: contextual
- Scope: application, release, runtime
- Layer: [Extensibility Core](25-Ontology.Schema#layer-extensibility-core)

Details

Requires
[Externalized Flag State](22-Ontology.Lexicon#lex-externalized-flag-state)

Reinforces
[Continuous Delivery](22-Ontology.Lexicon#lex-continuous-delivery), [Runtime Extensibility](21-Ontology.Principles#arch-runtime-extensibility)

Enables
[Decoupled Deploy and Release](22-Ontology.Lexicon#lex-decoupled-deploy-and-release), [Gradual Rollout](22-Ontology.Lexicon#lex-gradual-rollout)

In tension with
[Flag Debt](22-Ontology.Lexicon#lex-flag-debt)

Conflicts with
[Hardcoded Branch Constant](22-Ontology.Lexicon#lex-hardcoded-branch-constant)

Tensions
[Feature Toggle Flag Debt](25-Ontology.Schema#tension-feature-toggle-flag-debt)

Violated by
release paths gated by a hardcoded boolean constant

Detected by
compile-time flags requiring redeploy to flip

Measured by
redeploys per behavior change

Refactored by
Introduce Runtime Feature Flags

Enforced by
release review

Before

```typescript
if (NEW_FOO_FLOW_ENABLED) runNewFooFlow();
else runOldFooFlow();
```

After

```typescript
if (featureFlags.enabled("new-foo-flow", { user, percentage: 10 }))
  runNewFooFlow();
else runOldFooFlow();
```

## Portability / Infrastructure / Deployment

Every principle in this category is listed as a record. Each record carries its kind, its severity, the scopes it applies at and the layer it lives in, then the edge relations that join it to other records, the records that point back at it, the contracts that answer to it and the tensions it takes part in. The descriptors say how it is violated, detected, measured, repaired and enforced. Where the record carries one, an exemplar shows the shape before and after the principle is applied.

Relations diagram

The relations inside this category.

```mermaid
flowchart LR
n_portability["Portability"]
n_platform_independence["Platform Independence"]
n_environment_parity["Environment Parity"]
n_containerization["Containerization"]
n_infrastructure_as_code["Infrastructure as Code"]
n_standards_compliance["Standards Compliance"]
n_protocol_independence["Protocol Independence"]
n_configuration_externalization["Configuration Externalization"]
n_immutable_infrastructure["Immutable Infrastructure"]
n_platform_independence --> n_portability
n_environment_parity --> n_configuration_externalization
n_environment_parity --> n_infrastructure_as_code
n_containerization --> n_portability
n_containerization --> n_environment_parity
n_protocol_independence --> n_portability
n_configuration_externalization --> n_portability
n_configuration_externalization --> n_environment_parity
n_immutable_infrastructure --> n_infrastructure_as_code
n_immutable_infrastructure --> n_environment_parity
```

### Portability

- Kind: [quality-attribute](25-Ontology.Schema#kind-quality-attribute)
- Severity: contextual
- Scope: application, infrastructure, runtime
- Layer: [Resource Core](25-Ontology.Schema#layer-resource-core)

Details

Requires
[Abstraction](21-Ontology.Principles#arch-abstraction), [Standards](22-Ontology.Lexicon#lex-standards)

Reinforces
[Replaceability](21-Ontology.Principles#arch-replaceability)

Enables
[Platform Migration](22-Ontology.Lexicon#lex-platform-migration)

In tension with
[Platform Optimization](22-Ontology.Lexicon#lex-platform-optimization)

Conflicts with
[Platform-Specific Coupling](22-Ontology.Lexicon#lex-platform-specific-coupling)

Referenced by
[Interoperability](21-Ontology.Principles#arch-interoperability), [Low Coupling](21-Ontology.Principles#arch-low-coupling), [Abstraction](21-Ontology.Principles#arch-abstraction), [Independence](21-Ontology.Principles#arch-independence), [Platform Independence](21-Ontology.Principles#arch-platform-independence), [Containerization](21-Ontology.Principles#arch-containerization), [Protocol Independence](21-Ontology.Principles#arch-protocol-independence), [Configuration Externalization](21-Ontology.Principles#arch-configuration-externalization)

Tensions
[Portability Platform Optimization](25-Ontology.Schema#tension-platform-optimization-portability)

Violated by
direct dependency on non-abstracted platform APIs

Detected by
platform-specific imports in core

Measured by
portability violation count

Refactored by
Add Adapter, Externalize Platform Dependency

Enforced by
dependency rules

Before

```typescript
const path = "C:\\foo\\data\\foos.json";
const processId = windowsApi.currentProcessId();
```

After

```typescript
const path = join(config.dataDirectory, "foos.json");
const processId = runtime.processId();
```

### Platform Independence

- Kind: [principle](25-Ontology.Schema#kind-principle)
- Severity: contextual
- Scope: application, runtime
- Layer: [Resource Core](25-Ontology.Schema#layer-resource-core)

Details

Requires
[Platform Abstraction](22-Ontology.Lexicon#lex-platform-abstraction)

Reinforces
[Portability](21-Ontology.Principles#arch-portability)

Enables
[Cross-Platform Deployment](22-Ontology.Lexicon#lex-cross-platform-deployment)

In tension with
[Native Optimization](22-Ontology.Lexicon#lex-native-optimization)

Conflicts with
[OS/Vendor Lock-In](22-Ontology.Lexicon#lex-os-vendor-lock-in)

Tensions
[Platform Independence Native Optimization](25-Ontology.Schema#tension-native-optimization-platform-independence)

Violated by
hardcoded platform assumptions

Detected by
OS-specific paths/APIs in portable layers

Measured by
cross-platform test pass rate

Refactored by
Abstract Platform API, Normalize Paths

Enforced by
cross-platform CI

Before

```typescript
function saveFoo(foo: Foo) {
  return winRegistry.write("Foo", foo);
}
```

After

```typescript
interface FooPersistence {
  save(foo: Foo): Promise<void>;
}
function saveFoo(foo: Foo, persistence: FooPersistence) {
  return persistence.save(foo);
}
```

### Environment Parity

- Kind: [principle](25-Ontology.Schema#kind-principle)
- Severity: recommended
- Scope: dev, test, staging, production
- Layer: [Resource Core](25-Ontology.Schema#layer-resource-core)

Details

Requires
[Configuration Externalization](21-Ontology.Principles#arch-configuration-externalization), [Infrastructure as Code](21-Ontology.Principles#arch-infrastructure-as-code)

Reinforces
[Reproducibility](21-Ontology.Principles#arch-reproducibility)

Enables
[Reliable Deployment](22-Ontology.Lexicon#lex-reliable-deployment)

In tension with
[Cost](22-Ontology.Lexicon#lex-cost)

Conflicts with
[Snowflake Environments](22-Ontology.Lexicon#lex-snowflake-environments)

Referenced by
[Containerization](21-Ontology.Principles#arch-containerization), [Configuration Externalization](21-Ontology.Principles#arch-configuration-externalization), [Immutable Infrastructure](21-Ontology.Principles#arch-immutable-infrastructure)

Tensions
[Environment Parity Cost](25-Ontology.Schema#tension-cost-environment-parity)

Violated by
environment-specific behavior not config-driven

Detected by
works-in-dev-only defects

Measured by
[environment drift](22-Ontology.Lexicon#lex-environment-drift)

Refactored by
Containerize, Externalize Config, Use IaC

Enforced by
environment drift checks

Before

```typescript
if (env === "dev") useMemoryFooStore();
if (env === "prod") useSqlFooStore();
```

After

```typescript
const container = buildFooImage("foo-app:1.0.0");
runEnvironment("dev", container, devConfig);
runEnvironment("prod", container, prodConfig);
```

### Containerization

- Kind: [mechanism](25-Ontology.Schema#kind-mechanism)
- Severity: contextual
- Scope: application, runtime, deployment
- Layer: [Resource Core](25-Ontology.Schema#layer-resource-core)

Details

Requires
[Image Definition](22-Ontology.Lexicon#lex-image-definition), [Externalized Config](22-Ontology.Lexicon#lex-externalized-config)

Reinforces
[Portability](21-Ontology.Principles#arch-portability), [Environment Parity](21-Ontology.Principles#arch-environment-parity)

Enables
[Repeatable Runtime Packaging](22-Ontology.Lexicon#lex-repeatable-runtime-packaging)

In tension with
[Image Complexity](22-Ontology.Lexicon#lex-image-complexity)

Conflicts with
[Host-Coupled Deployment](22-Ontology.Lexicon#lex-host-coupled-deployment)

Tensions
[Containerization Image Complexity](25-Ontology.Schema#tension-containerization-image-complexity)

Violated by
undeclared host dependency

Detected by
manual host setup requirements

Measured by
image reproducibility

Refactored by
Add Containerfile, Externalize Runtime Dependencies

Enforced by
image scans, build pipeline

Before

```typescript
installFooDependenciesOnHost();
startFooWithHostRuntime();
```

After

```typescript
const image = containerImage({
  base: "node:22-alpine",
  copy: ["dist", "package.json"],
  command: ["node", "dist/main.js"],
});
```

### Infrastructure as Code

- Kind: [activity](25-Ontology.Schema#kind-activity)
- Severity: mandatory for managed infrastructure
- Scope: infrastructure, deployment
- Aliases: IaC
- Layer: [Resource Core](25-Ontology.Schema#layer-resource-core)

Details

Requires
[Declarative Configuration](21-Ontology.Principles#arch-declarative-configuration), [Version Control](22-Ontology.Lexicon#lex-version-control)

Reinforces
[Reproducibility](21-Ontology.Principles#arch-reproducibility), [Governance](21-Ontology.Principles#arch-governance)

Enables
[Automated Provisioning](22-Ontology.Lexicon#lex-automated-provisioning)

In tension with
[Tooling Complexity](22-Ontology.Lexicon#lex-tooling-complexity)

Conflicts with
[Manual Infrastructure Changes](22-Ontology.Lexicon#lex-manual-infrastructure-changes)

Referenced by
[Declarative Configuration](21-Ontology.Principles#arch-declarative-configuration), [Environment Parity](21-Ontology.Principles#arch-environment-parity), [Immutable Infrastructure](21-Ontology.Principles#arch-immutable-infrastructure)

Tensions
[Infrastructure as Code Tooling Complexity](25-Ontology.Schema#tension-infrastructure-as-code-tooling-complexity)

Violated by
untracked manual infra mutation

Detected by
drift between code and live infra

Measured by
drift count, IaC coverage

Refactored by
Codify Resource, Import State

Enforced by
[policy-as-code](21-Ontology.Principles#arch-policy-as-code), drift detection

Before

```typescript
cloudConsole.createDatabase("foo-prod");
cloudConsole.openPort(5432);
```

After

```typescript
const fooDatabase = databaseResource({
  name: "foo-prod",
  engine: "postgres",
  encrypted: true,
  networkPolicy: "foo-only",
});
```

### Standards Compliance

- Kind: [constraint](25-Ontology.Schema#kind-constraint)
- Severity: contextual
- Scope: protocol, security, data, infrastructure
- Layer: [Resource Core](25-Ontology.Schema#layer-resource-core)

Details

Requires
[Applicable Standard](22-Ontology.Lexicon#lex-applicable-standard)

Reinforces
[Interoperability](21-Ontology.Principles#arch-interoperability), [Compliance](21-Ontology.Principles#arch-compliance)

Enables
[Certification/Compatibility](22-Ontology.Lexicon#lex-certification-compatibility)

In tension with
[Innovation/Flexibility](22-Ontology.Lexicon#lex-innovation-flexibility)

Conflicts with
[Proprietary Deviation](22-Ontology.Lexicon#lex-proprietary-deviation)

Tensions
[Standards Compliance Innovation/Flexibility](25-Ontology.Schema#tension-innovation-flexibility-standards-compliance)

Violated by
nonconforming implementation

Detected by
conformance test failure

Measured by
standard compliance score

Refactored by
Align Implementation, Add Conformance Tests

Enforced by
standards checks

Before

```typescript
const payload = encodePrivateFooBinary(foo);
```

After

```typescript
const payload: JsonFooV1 = toJsonFoo(foo);
http.send(JSON.stringify(payload), {
  contentType: "application/json; charset=utf-8",
});
```

### Protocol Independence

- Kind: [principle](25-Ontology.Schema#kind-principle)
- Severity: recommended
- Scope: integration, service boundary
- Layer: [Resource Core](25-Ontology.Schema#layer-resource-core)

Details

Requires
[Adapter/Port Abstraction](22-Ontology.Lexicon#lex-adapter-port-abstraction)

Reinforces
[Portability](21-Ontology.Principles#arch-portability), [Replaceability](21-Ontology.Principles#arch-replaceability)

Enables
[Protocol Swap](22-Ontology.Lexicon#lex-protocol-swap)

In tension with
[Protocol-Specific Features](22-Ontology.Lexicon#lex-protocol-specific-features)

Conflicts with
[Protocol-Coupled Domain Logic](22-Ontology.Lexicon#lex-protocol-coupled-domain-logic)

Tensions
[Protocol Independence Protocol-Specific Features](25-Ontology.Schema#tension-protocol-independence-protocol-specific-features)

Violated by
HTTP/gRPC/etc. types in domain core

Detected by
protocol imports in core layer

Measured by
protocol leakage count

Refactored by
Add Port, Add Protocol Adapter

Enforced by
import rules

Before

```typescript
class FooService {
  handleHttp(request: HttpRequest) {
    return fooStore.save(request.body);
  }
}
```

After

```typescript
class CreateFoo {
  constructor(private readonly store: FooStore) {}
  execute(input: CreateFooInput) {
    return this.store.save(Foo.create(input));
  }
}
httpAdapter.bind(createFoo);
grpcAdapter.bind(createFoo);
```

### Configuration Externalization

- Kind: [principle](25-Ontology.Schema#kind-principle)
- Severity: mandatory
- Scope: application, deployment, runtime
- Layer: [Resource Core](25-Ontology.Schema#layer-resource-core)

Details

Requires
[Config Schema](22-Ontology.Lexicon#lex-config-schema), [Secure Config Handling](22-Ontology.Lexicon#lex-secure-config-handling)

Reinforces
[Portability](21-Ontology.Principles#arch-portability), [Environment Parity](21-Ontology.Principles#arch-environment-parity)

Enables
[Environment-Specific Deployment](22-Ontology.Lexicon#lex-environment-specific-deployment)

In tension with
[Config Sprawl](22-Ontology.Lexicon#lex-config-sprawl)

Conflicts with
[Hardcoded Configuration](21-Ontology.Principles#arch-hardcoded-configuration)

Referenced by
[Environment Parity](21-Ontology.Principles#arch-environment-parity)

Tensions
[Configuration Externalization Config Sprawl](25-Ontology.Schema#tension-config-sprawl-configuration-externalization)

Violated by
environment values hardcoded in code

Detected by
hardcoded URLs/secrets/paths

Measured by
externalized config coverage

Refactored by
Move to Config, Add Validation

Enforced by
secret/config scans

Before

```typescript
const config = {
  fooUrl: "https://foo.prod.example",
  retries: 3,
};
```

After

```typescript
type FooConfig = Readonly<{ fooUrl: URL; retries: number }>;
const config = FooConfigSchema.parse({
  fooUrl: process.env.FOO_URL,
  retries: process.env.FOO_RETRIES,
});
```

### Immutable Infrastructure

- Kind: [approach](25-Ontology.Schema#kind-approach)
- Severity: mandatory for managed infrastructure
- Scope: infrastructure, deployment, reproducibility
- Layer: [Resource Core](25-Ontology.Schema#layer-resource-core)

Details

Requires
[Infrastructure as Code](21-Ontology.Principles#arch-infrastructure-as-code)

Reinforces
[Environment Parity](21-Ontology.Principles#arch-environment-parity), [Reproducibility](21-Ontology.Principles#arch-reproducibility)

Enables
[Deterministic Redeploys](22-Ontology.Lexicon#lex-deterministic-redeploys), [Instance Replacement over Mutation](22-Ontology.Lexicon#lex-instance-replacement-over-mutation)

In tension with
[Deploy Time](22-Ontology.Lexicon#lex-deploy-time)

Conflicts with
[In-Place Server Mutation](22-Ontology.Lexicon#lex-in-place-server-mutation)

Tensions
[Immutable Infrastructure Deploy Time](25-Ontology.Schema#tension-deploy-time-immutable-infrastructure)

Violated by
patching running servers in place

Detected by
SSH mutation of live instances

Measured by
config drift across instances

Refactored by
Replace Instances from Immutable Images

Enforced by
deployment review

Before

```typescript
ssh(server, "apt-get update && systemctl restart foo");
```

After

```typescript
const image = buildFooImage("foo:1.4.0");
replaceInstances("foo", image);
```

## Runtime Discovery / Dynamic Binding

Every principle in this category is listed as a record. Each record carries its kind, its severity, the scopes it applies at and the layer it lives in, then the edge relations that join it to other records, the records that point back at it, the contracts that answer to it and the tensions it takes part in. The descriptors say how it is violated, detected, measured, repaired and enforced. Where the record carries one, an exemplar shows the shape before and after the principle is applied.

Relations diagram

The relations inside this category.

```mermaid
flowchart LR
n_runtime_discovery["Runtime Discovery"]
n_service_discovery["Service Discovery"]
n_auto_discovery["Auto-Discovery"]
n_dynamic_binding["Dynamic Binding"]
n_late_binding["Late Binding"]
n_runtime_binding["Runtime Binding"]
n_dynamic_dispatch["Dynamic Dispatch"]
n_runtime_extensibility["Runtime Extensibility"]
n_runtime_discovery --> n_runtime_extensibility
n_runtime_discovery --> n_service_discovery
n_auto_discovery --> n_runtime_discovery
n_late_binding --> n_dynamic_binding
n_late_binding --> n_runtime_extensibility
n_runtime_binding --> n_dynamic_binding
```

### Runtime Discovery

- Kind: [mechanism](25-Ontology.Schema#kind-mechanism)
- Severity: contextual
- Scope: runtime, plugin, service
- Layer: [Extensibility Core](25-Ontology.Schema#layer-extensibility-core)

Details

Requires
[Metadata](22-Ontology.Lexicon#lex-metadata), [Registry/Discovery Mechanism](22-Ontology.Lexicon#lex-registry-discovery-mechanism)

Reinforces
[Runtime Extensibility](21-Ontology.Principles#arch-runtime-extensibility)

Enables
[Plugin Architecture](21-Ontology.Principles#arch-plugin-architecture), [Service Discovery](21-Ontology.Principles#arch-service-discovery)

In tension with
[Predictability](21-Ontology.Principles#arch-predictability), [Static Analysis](21-Ontology.Principles#arch-static-analysis)

Conflicts with
[Static Linking](22-Ontology.Lexicon#lex-static-linking)

Referenced by
[Self-Describing Architecture](21-Ontology.Principles#arch-self-describing-architecture), [Metadata-Driven Design](21-Ontology.Principles#arch-metadata-driven-design), [Capability Declaration](21-Ontology.Principles#arch-capability-declaration), [Manifest-Based Design](21-Ontology.Principles#arch-manifest-based-design), [Reflection](21-Ontology.Principles#arch-reflection), [Auto-Discovery](21-Ontology.Principles#arch-auto-discovery)

Contracts
[Runtime Discovery](23-Ontology.Algorithms#algo-runtime-discovery)

Tensions
[Runtime Discovery Predictability](25-Ontology.Schema#tension-predictability-runtime-discovery), [Runtime Discovery Static Analysis](25-Ontology.Schema#tension-runtime-discovery-static-analysis)

Violated by
hardcoded dependency discovery

Detected by
manual class/service lists

Measured by
discovery coverage

Refactored by
Add Registry, Add Scanner, Add Manifest

Enforced by
startup validation

Before

```typescript
import { FooHandler } from "./foo-handler";
import { BarHandler } from "./bar-handler";
const handlers = [new FooHandler(), new BarHandler()];
```

After

```typescript
const modules = await discover<HandlerModule>("./handlers/*.handler.js");
const handlers = modules.map((module) => module.create());
```

### Service Discovery

- Kind: [mechanism](25-Ontology.Schema#kind-mechanism)
- Severity: contextual
- Scope: service, network, runtime
- Layer: [Extensibility Core](25-Ontology.Schema#layer-extensibility-core)

Details

Requires
[Service Registry](21-Ontology.Principles#arch-service-registry), [Health Checks](21-Ontology.Principles#arch-health-checks)

Reinforces
[Scalability](21-Ontology.Principles#arch-scalability), [Resilience](21-Ontology.Principles#arch-resilience)

Enables
[Dynamic Routing](22-Ontology.Lexicon#lex-dynamic-routing), [Failover](21-Ontology.Principles#arch-failover)

In tension with
[Operational Complexity](22-Ontology.Lexicon#lex-operational-complexity)

Conflicts with
[Hardcoded Endpoints](22-Ontology.Lexicon#lex-hardcoded-endpoints)

Referenced by
[Runtime Discovery](21-Ontology.Principles#arch-runtime-discovery)

Tensions
[Service Discovery Operational Complexity](25-Ontology.Schema#tension-operational-complexity-service-discovery)

Violated by
fixed service addresses in code

Detected by
hardcoded URLs, missing registry lookup

Measured by
dynamic resolution coverage

Refactored by
Introduce Discovery Client, Externalize Endpoint

Enforced by
config scans, deployment policy

Before

```typescript
const fooUrl = "http://10.0.0.14:8080";
await http.get(`${fooUrl}/foo/${id}`);
```

After

```typescript
const endpoint = await serviceDiscovery.resolve("foo-service");
await http.get(new URL(`/foo/${id}`, endpoint));
```

### Auto-Discovery

- Kind: [mechanism](25-Ontology.Schema#kind-mechanism)
- Severity: contextual
- Scope: plugin, module, service
- Layer: [Extensibility Core](25-Ontology.Schema#layer-extensibility-core)

Details

Requires
[Metadata](22-Ontology.Lexicon#lex-metadata), [Conventions](22-Ontology.Lexicon#lex-conventions)

Reinforces
[Runtime Discovery](21-Ontology.Principles#arch-runtime-discovery)

Enables
[Self-Registration](22-Ontology.Lexicon#lex-self-registration)

In tension with
[Startup Cost](22-Ontology.Lexicon#lex-startup-cost)

Conflicts with
[Manual Registration](22-Ontology.Lexicon#lex-manual-registration)

Tensions
[Auto-Discovery Startup Cost](25-Ontology.Schema#tension-auto-discovery-startup-cost)

Violated by
manual enumeration of discoverable components

Detected by
static lists of handlers/plugins

Measured by
manual registration count

Refactored by
Add Scanner, Add Annotation, Add Manifest

Enforced by
registry validation

Before

```typescript
register(new FooPlugin());
register(new BarPlugin());
register(new BazPlugin());
```

After

```typescript
for (const plugin of await scan<Plugin>("./plugins/*.plugin.js"))
  register(plugin);
```

### Dynamic Binding

- Kind: [mechanism](25-Ontology.Schema#kind-mechanism)
- Severity: contextual
- Scope: runtime, interface, plugin
- Layer: [Extensibility Core](25-Ontology.Schema#layer-extensibility-core)

Details

Requires
[Abstraction](21-Ontology.Principles#arch-abstraction), [Runtime Resolution](22-Ontology.Lexicon#lex-runtime-resolution)

Reinforces
[Polymorphism](21-Ontology.Principles#arch-polymorphism), [Extensibility](22-Ontology.Lexicon#lex-extensibility)

Enables
[Plugin Swap](22-Ontology.Lexicon#lex-plugin-swap)

In tension with
[Static Safety](22-Ontology.Lexicon#lex-static-safety)

Conflicts with
[Compile-Time Binding](22-Ontology.Lexicon#lex-compile-time-binding)

Referenced by
[Capability Declaration](21-Ontology.Principles#arch-capability-declaration), [Reflection](21-Ontology.Principles#arch-reflection), [Late Binding](21-Ontology.Principles#arch-late-binding), [Runtime Binding](21-Ontology.Principles#arch-runtime-binding)

Tensions
[Dynamic Binding Static Safety](25-Ontology.Schema#tension-dynamic-binding-static-safety)

Violated by
fixed concrete binding where runtime selection required

Detected by
hardcoded implementation selection

Measured by
runtime binding coverage

Refactored by
Introduce Factory, [Registry](22-Ontology.Lexicon#lex-registry), Strategy

Enforced by
integration tests

Before

```typescript
const formatter = new JsonFooFormatter();
formatter.format(foo);
```

After

```typescript
const formatter = formatterRegistry.get(config.format);
if (!formatter) throw new Error(`unknown formatter: ${config.format}`);
formatter.format(foo);
```

### Late Binding

- Kind: [mechanism](25-Ontology.Schema#kind-mechanism)
- Severity: contextual
- Scope: runtime, plugin, module
- Layer: [Extensibility Core](25-Ontology.Schema#layer-extensibility-core)

Details

Requires
[Dynamic Binding](21-Ontology.Principles#arch-dynamic-binding)

Reinforces
[Runtime Extensibility](21-Ontology.Principles#arch-runtime-extensibility)

Enables
[Deferred Implementation Choice](22-Ontology.Lexicon#lex-deferred-implementation-choice)

In tension with
[Predictability](21-Ontology.Principles#arch-predictability)

Conflicts with
[Early Binding](22-Ontology.Lexicon#lex-early-binding)

Tensions
[Late Binding Predictability](25-Ontology.Schema#tension-late-binding-predictability)

Violated by
premature concrete resolution

Detected by
compile-time dependency on runtime extension

Measured by
late-bound extension count

Refactored by
Add Interface, Defer Resolution, Add Registry

Enforced by
dependency checks

Before

```typescript
const store = new SqlFooStore();
export const fooService = new FooService(store);
```

After

```typescript
export function bootstrap(config: Config) {
  const store = storeRegistry.create(config.fooStore);
  return new FooService(store);
}
```

### Runtime Binding

- Kind: [mechanism](25-Ontology.Schema#kind-mechanism)
- Severity: contextual
- Scope: runtime, plugin, service
- Layer: [Extensibility Core](25-Ontology.Schema#layer-extensibility-core)

Details

Requires
[Runtime Discovery or Configuration](22-Ontology.Lexicon#lex-runtime-discovery-or-configuration)

Reinforces
[Dynamic Binding](21-Ontology.Principles#arch-dynamic-binding)

Enables
[Environment-Specific Composition](22-Ontology.Lexicon#lex-environment-specific-composition)

In tension with
[Debugging](22-Ontology.Lexicon#lex-debugging)

Conflicts with
[Static Wiring](22-Ontology.Lexicon#lex-static-wiring)

Referenced by
[Service Registry](21-Ontology.Principles#arch-service-registry)

Tensions
[Runtime Binding Debugging](25-Ontology.Schema#tension-debugging-runtime-binding)

Violated by
compile-time wiring of runtime choices

Detected by
fixed binding tables

Measured by
configurable binding coverage

Refactored by
Add DI Container, Add Registry

Enforced by
composition root tests

Before

```typescript
import { FooPolicy } from "./foo-policy";
const policy = new FooPolicy();
```

After

```typescript
const policyModule = await import(config.fooPolicyModule);
const policy: FooPolicy = policyModule.create(config.fooPolicyOptions);
```

### Dynamic Dispatch

- Kind: [mechanism](25-Ontology.Schema#kind-mechanism)
- Severity: recommended
- Scope: method, interface, runtime
- Layer: [Extensibility Core](25-Ontology.Schema#layer-extensibility-core)

Details

Requires
[Polymorphism](21-Ontology.Principles#arch-polymorphism)

Reinforces
[Open/Closed Principle (OCP)](21-Ontology.Principles#arch-open-closed)

Enables
[Replace Conditional with Polymorphism](22-Ontology.Lexicon#lex-replace-conditional-with-polymorphism)

In tension with
[Traceability](21-Ontology.Principles#arch-traceability)

Conflicts with
[Type-Switch Dispatch](22-Ontology.Lexicon#lex-type-switch-dispatch)

Referenced by
[Polymorphism](21-Ontology.Principles#arch-polymorphism)

Tensions
[Dynamic Dispatch Traceability](25-Ontology.Schema#tension-dynamic-dispatch-traceability)

Violated by
manual dispatch over concrete type

Detected by
switch/if chains on type

Measured by
conditional dispatch count

Refactored by
Introduce Polymorphic Method, Strategy

Enforced by
lint rules, [review](22-Ontology.Lexicon#lex-review)

Before

```typescript
function execute(kind: string, foo: Foo) {
  if (kind === "save") return saveFoo(foo);
  if (kind === "publish") return publishFoo(foo);
}
```

After

```typescript
const commands: Record<string, (foo: Foo) => unknown> = {
  save: saveFoo,
  publish: publishFoo,
};
function execute(kind: string, foo: Foo) {
  const command = commands[kind];
  if (!command) throw new Error(`unknown command ${kind}`);
  return command(foo);
}
```

### Runtime Extensibility

- Kind: [quality-attribute](25-Ontology.Schema#kind-quality-attribute)
- Severity: contextual
- Scope: runtime, plugin, system
- Layer: [Extensibility Core](25-Ontology.Schema#layer-extensibility-core)

Details

Requires
[Extension Points](21-Ontology.Principles#arch-extension-points), [Stable Interfaces](21-Ontology.Principles#arch-stable-interfaces)

Reinforces
[Plugin Architecture](21-Ontology.Principles#arch-plugin-architecture), [Open/Closed Principle (OCP)](21-Ontology.Principles#arch-open-closed)

Enables
[Capability Addition without Core Modification](22-Ontology.Lexicon#lex-capability-addition-without-core-modification)

In tension with
[Predictability](21-Ontology.Principles#arch-predictability), [Security](22-Ontology.Lexicon#lex-security)

Conflicts with
[Closed Static Core](22-Ontology.Lexicon#lex-closed-static-core)

Referenced by
[Prototype Pattern](21-Ontology.Principles#arch-prototype-pattern), [Runtime Code Generation](21-Ontology.Principles#arch-runtime-code-generation), [Plugin Architecture](21-Ontology.Principles#arch-plugin-architecture), [Feature Toggle](21-Ontology.Principles#arch-feature-toggle), [Runtime Discovery](21-Ontology.Principles#arch-runtime-discovery), [Late Binding](21-Ontology.Principles#arch-late-binding)

Contracts
[Runtime Extensibility](23-Ontology.Algorithms#algo-runtime-extensibility)

Tensions
[Runtime Extensibility Predictability](25-Ontology.Schema#tension-predictability-runtime-extensibility), [Runtime Extensibility Security](25-Ontology.Schema#tension-runtime-extensibility-security)

Violated by
modifying core for every extension

Detected by
repeated core changes for variants

Measured by
extension/core-change ratio

Refactored by
Add Extension Point, Add Plugin Interface

Enforced by
extension conformance tests

Before

```typescript
switch (pluginName) {
  case "foo":
    return new FooPlugin();
  case "bar":
    return new BarPlugin();
}
```

After

```typescript
export function registerPlugin(name: string, create: () => Plugin) {
  pluginRegistry.set(name, create);
}
const plugin = pluginRegistry.get(pluginName)?.();
```

## Scalability / Performance / Optimization

Every principle in this category is listed as a record. Each record carries its kind, its severity, the scopes it applies at and the layer it lives in, then the edge relations that join it to other records, the records that point back at it, the contracts that answer to it and the tensions it takes part in. The descriptors say how it is violated, detected, measured, repaired and enforced. Where the record carries one, an exemplar shows the shape before and after the principle is applied.

Relations diagram

The relations inside this category.

```mermaid
flowchart LR
n_scalability["Scalability"]
n_horizontal_scaling["Horizontal Scaling"]
n_vertical_scaling["Vertical Scaling"]
n_elasticity["Elasticity"]
n_load_balancing["Load Balancing"]
n_sharding["Sharding"]
n_partitioning["Partitioning"]
n_caching["Caching"]
n_statelessness["Statelessness"]
n_concurrency["Concurrency"]
n_parallelism["Parallelism"]
n_throughput["Throughput"]
n_latency["Latency"]
n_performance_engineering["Performance Engineering"]
n_algorithmic_efficiency["Algorithmic Efficiency"]
n_time_complexity["Time Complexity"]
n_space_complexity["Space Complexity"]
n_big_o_notation["Big O Notation"]
n_optimization["Optimization"]
n_profiling["Profiling"]
n_benchmarking["Benchmarking"]
n_bottleneck_analysis["Bottleneck Analysis"]
n_resource_utilization["Resource Utilization"]
n_rate_limiting["Rate Limiting"]
n_memory_efficiency["Memory Efficiency"]
n_cdn_edge_caching["CDN / Edge Caching"]
n_read_replica["Read Replica"]
n_queuing_theory["Queuing Theory"]
n_scalability --> n_performance_engineering
n_horizontal_scaling --> n_elasticity
n_elasticity --> n_scalability
n_load_balancing --> n_scalability
n_sharding --> n_horizontal_scaling
n_partitioning --> n_scalability
n_partitioning --> n_parallelism
n_caching --> n_scalability
n_statelessness --> n_horizontal_scaling
n_statelessness --> n_load_balancing
n_concurrency --> n_throughput
n_parallelism --> n_throughput
n_throughput --> n_scalability
n_throughput -.-> n_latency
n_latency --> n_performance_engineering
n_performance_engineering --> n_profiling
n_performance_engineering --> n_benchmarking
n_performance_engineering --> n_scalability
n_algorithmic_efficiency --> n_scalability
n_time_complexity --> n_algorithmic_efficiency
n_time_complexity -.-> n_space_complexity
n_space_complexity --> n_resource_utilization
n_space_complexity -.-> n_time_complexity
n_big_o_notation --> n_algorithmic_efficiency
n_optimization --> n_profiling
n_optimization --> n_performance_engineering
n_profiling --> n_performance_engineering
n_benchmarking --> n_performance_engineering
n_bottleneck_analysis --> n_profiling
n_bottleneck_analysis --> n_optimization
n_resource_utilization --> n_performance_engineering
n_memory_efficiency --> n_scalability
n_cdn_edge_caching --> n_caching
n_cdn_edge_caching --> n_latency
n_read_replica --> n_horizontal_scaling
n_read_replica --> n_load_balancing
n_queuing_theory --> n_latency
```

### Scalability

- Kind: [quality-attribute](25-Ontology.Schema#kind-quality-attribute)
- Severity: contextual
- Scope: service, system, infrastructure
- Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Details

Requires
[Load Model](22-Ontology.Lexicon#lex-load-model), [Bottleneck Awareness](22-Ontology.Lexicon#lex-bottleneck-awareness)

Reinforces
[Performance Engineering](21-Ontology.Principles#arch-performance-engineering)

Enables
[Growth Handling](22-Ontology.Lexicon#lex-growth-handling)

In tension with
[Simplicity](22-Ontology.Lexicon#lex-simplicity), [Consistency](21-Ontology.Principles#arch-consistency)

Conflicts with
[Fixed-Capacity Design](22-Ontology.Lexicon#lex-fixed-capacity-design)

Referenced by
[Microservices](21-Ontology.Principles#arch-microservices), [Message Broker](21-Ontology.Principles#arch-message-broker), [CQRS](21-Ontology.Principles#arch-command-query-responsibility-segregation), [Eventual Consistency](21-Ontology.Principles#arch-eventual-consistency), [Service Discovery](21-Ontology.Principles#arch-service-discovery), [Elasticity](21-Ontology.Principles#arch-elasticity), [Load Balancing](21-Ontology.Principles#arch-load-balancing), [Partitioning](21-Ontology.Principles#arch-partitioning), [Caching](21-Ontology.Principles#arch-caching), [Throughput](21-Ontology.Principles#arch-throughput), [Performance Engineering](21-Ontology.Principles#arch-performance-engineering), [Algorithmic Efficiency](21-Ontology.Principles#arch-algorithmic-efficiency), [Memory Efficiency](21-Ontology.Principles#arch-memory-efficiency), [Replication](21-Ontology.Principles#arch-replication), [Stateless Processing](21-Ontology.Principles#arch-stateless-processing)

Tensions
[Scalability Simplicity](25-Ontology.Schema#tension-scalability-simplicity), [Scalability Consistency](25-Ontology.Schema#tension-consistency-scalability)

Violated by
single bottleneck preventing growth

Detected by
saturation under load test

Measured by
throughput under increasing load

Refactored by
Add Caching, [Partitioning](21-Ontology.Principles#arch-partitioning), Async Processing, Scaling

Enforced by
load tests, SLO gates

Before

```typescript
class FooServer {
  private readonly foos = new Map<FooId, Foo>();
  handle(request: FooRequest) {
    return processFoo(request, this.foos);
  }
}
```

After

```typescript
class FooServer {
  constructor(private readonly store: DistributedFooStore) {}
  handle(request: FooRequest) {
    return processFoo(request, this.store);
  }
}
```

### Horizontal Scaling

- Kind: [technique](25-Ontology.Schema#kind-technique)
- Severity: contextual
- Scope: service, infrastructure
- Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Details

Requires
[Statelessness or Shared State Strategy](22-Ontology.Lexicon#lex-statelessness-or-shared-state-strategy)

Reinforces
[Elasticity](21-Ontology.Principles#arch-elasticity), [Availability](22-Ontology.Lexicon#lex-availability)

Enables
[Scale-Out](22-Ontology.Lexicon#lex-scale-out)

In tension with
[Distributed Coordination](22-Ontology.Lexicon#lex-distributed-coordination)

Conflicts with
[Instance-Local State](22-Ontology.Lexicon#lex-instance-local-state)

Referenced by
[Space-Based Architecture](21-Ontology.Principles#arch-space-based-architecture), [Competing Consumers](21-Ontology.Principles#arch-competing-consumers), [Sharding](21-Ontology.Principles#arch-sharding), [Statelessness](21-Ontology.Principles#arch-statelessness), [Read Replica](21-Ontology.Principles#arch-read-replica)

Tensions
[Horizontal Scaling Distributed Coordination](25-Ontology.Schema#tension-distributed-coordination-horizontal-scaling)

Violated by
sticky instance state required for correctness

Detected by
local session/state coupling

Measured by
scale-out efficiency

Refactored by
Externalize State, Add Load Balancer

Enforced by
deployment tests

Before

```typescript
deployFoo({ replicas: 1, cpu: 32, memoryGb: 128 });
```

After

```typescript
deployFoo({ replicas: 12, cpu: 2, memoryGb: 4, stateless: true });
```

### Vertical Scaling

- Kind: [technique](25-Ontology.Schema#kind-technique)
- Severity: contextual
- Scope: infrastructure, process
- Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Details

Requires
[Resource Headroom](22-Ontology.Lexicon#lex-resource-headroom)

Reinforces
[Simplicity](22-Ontology.Lexicon#lex-simplicity)

Enables
[Capacity Increase without Distribution](22-Ontology.Lexicon#lex-capacity-increase-without-distribution)

In tension with
[Cost/Limit](22-Ontology.Lexicon#lex-cost-limit)

Conflicts with
[Hard Resource Ceiling](22-Ontology.Lexicon#lex-hard-resource-ceiling)

Tensions
[Vertical Scaling Cost/Limit](25-Ontology.Schema#tension-cost-limit-vertical-scaling)

Violated by
relying only on vertical scale past ceiling

Detected by
resource saturation trends

Measured by
utilization/headroom

Refactored by
Optimize Resources, Prepare Horizontal Scale

Enforced by
[capacity planning](22-Ontology.Lexicon#lex-capacity-planning)

Before

```typescript
deployFoo({ cpu: 1, memoryGb: 1 });
queueFooWhenSaturated();
```

After

```typescript
deployFoo({ cpu: 8, memoryGb: 32 });
verifyFooCapacity({ targetConcurrency: 200 });
```

### Elasticity

- Kind: [quality-attribute](25-Ontology.Schema#kind-quality-attribute)
- Severity: contextual
- Scope: deployment, infrastructure
- Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Details

Requires
[Auto-Scaling](21-Ontology.Principles#arch-auto-scaling), [Metrics](22-Ontology.Lexicon#lex-metrics)

Reinforces
[Scalability](21-Ontology.Principles#arch-scalability), [Cost Efficiency](22-Ontology.Lexicon#lex-cost-efficiency)

Enables
[Dynamic Capacity](22-Ontology.Lexicon#lex-dynamic-capacity)

In tension with
[Warm-Up Latency](22-Ontology.Lexicon#lex-warm-up-latency)

Conflicts with
[Fixed Provisioning](22-Ontology.Lexicon#lex-fixed-provisioning)

Referenced by
[Space-Based Architecture](21-Ontology.Principles#arch-space-based-architecture), [Horizontal Scaling](21-Ontology.Principles#arch-horizontal-scaling), [Auto-Scaling](21-Ontology.Principles#arch-auto-scaling)

Tensions
[Elasticity Warm-Up Latency](25-Ontology.Schema#tension-elasticity-warm-up-latency)

Violated by
capacity not adapting to demand

Detected by
under/over-provisioning patterns

Measured by
scale response time, utilization

Refactored by
Add Scaling Policy, Remove Stateful Constraint

Enforced by
infrastructure policy

Before

```typescript
deployFooWorkers({ replicas: 10 });
```

After

```typescript
deployFooWorkers({
  minReplicas: 2,
  maxReplicas: 50,
  target: { queueDepthPerReplica: 100 },
});
```

### Load Balancing

- Kind: [mechanism](25-Ontology.Schema#kind-mechanism)
- Severity: contextual
- Scope: traffic, service
- Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Details

Requires
[Multiple Targets](22-Ontology.Lexicon#lex-multiple-targets), [Health Checks](21-Ontology.Principles#arch-health-checks)

Reinforces
[Availability](22-Ontology.Lexicon#lex-availability), [Scalability](21-Ontology.Principles#arch-scalability)

Enables
[Traffic Distribution](22-Ontology.Lexicon#lex-traffic-distribution)

In tension with
[Session Affinity](22-Ontology.Lexicon#lex-session-affinity)

Conflicts with
[Single Target Routing](22-Ontology.Lexicon#lex-single-target-routing)

Referenced by
[Competing Consumers](21-Ontology.Principles#arch-competing-consumers), [Statelessness](21-Ontology.Principles#arch-statelessness), [Read Replica](21-Ontology.Principles#arch-read-replica), [Health Checks](21-Ontology.Principles#arch-health-checks)

Tensions
[Load Balancing Session Affinity](25-Ontology.Schema#tension-load-balancing-session-affinity)

Violated by
uneven traffic causing hotspots

Detected by
skewed instance utilization

Measured by
request distribution, [latency](21-Ontology.Principles#arch-latency)

Refactored by
Add Load Balancer, Externalize Session State

Enforced by
infrastructure config checks

Before

```typescript
const endpoint = fooServers[0];
endpoint.handle(request);
```

After

```typescript
const endpoint = fooLoadBalancer.next({ key: request.fooId });
endpoint.handle(request);
```

### Sharding

- Kind: [pattern](25-Ontology.Schema#kind-pattern)
- Severity: contextual
- Scope: database, storage, messaging
- Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Details

Requires
[Partition Key](22-Ontology.Lexicon#lex-partition-key)

Reinforces
[Horizontal Scaling](21-Ontology.Principles#arch-horizontal-scaling)

Enables
[Large Dataset Scaling](22-Ontology.Lexicon#lex-large-dataset-scaling)

In tension with
[Cross-Shard Queries](22-Ontology.Lexicon#lex-cross-shard-queries)

Conflicts with
[Single Monolithic Store](22-Ontology.Lexicon#lex-single-monolithic-store)

Tensions
[Sharding Cross-Shard Queries](25-Ontology.Schema#tension-cross-shard-queries-sharding)

Violated by
unbounded single partition growth

Detected by
hotspot partitions, storage bottleneck

Measured by
shard balance, query fan-out

Refactored by
Introduce Shard Key, Split Data

Enforced by
data architecture review

Before

```typescript
const foo = await singleFooDatabase.find(id);
```

After

```typescript
const shard = fooShardMap.resolve(id);
const foo = await shard.find(id);
```

### Partitioning

- Kind: [technique](25-Ontology.Schema#kind-technique)
- Severity: contextual
- Scope: data, workload, service
- Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Details

Requires
[Partition Strategy](22-Ontology.Lexicon#lex-partition-strategy)

Reinforces
[Scalability](21-Ontology.Principles#arch-scalability), [Isolation](21-Ontology.Principles#arch-isolation)

Enables
[Parallelism](21-Ontology.Principles#arch-parallelism)

In tension with
[Rebalancing Complexity](22-Ontology.Lexicon#lex-rebalancing-complexity)

Conflicts with
[Global Shared State](22-Ontology.Lexicon#lex-global-shared-state)

Tensions
[Partitioning Rebalancing Complexity](25-Ontology.Schema#tension-partitioning-rebalancing-complexity)

Violated by
no partitioning for unbounded workload

Detected by
hotspot resource usage

Measured by
partition balance

Refactored by
Add Partition Key, Split Workload

Enforced by
[architecture review](21-Ontology.Principles#arch-architecture-review)

Before

```typescript
const events = await fooLog.readAll();
```

After

```typescript
const partition = hash(fooId) % partitionCount;
const events = await fooLog.readPartition(partition);
```

### Caching

- Kind: [pattern](25-Ontology.Schema#kind-pattern)
- Severity: contextual
- Scope: data access, computation, API
- Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Details

Requires
[Invalidation Policy](22-Ontology.Lexicon#lex-invalidation-policy)

Reinforces
[Latency Reduction](22-Ontology.Lexicon#lex-latency-reduction), [Scalability](21-Ontology.Principles#arch-scalability)

Enables
[Reduced Load](22-Ontology.Lexicon#lex-reduced-load)

In tension with
[Consistency](21-Ontology.Principles#arch-consistency), [Always-Fresh Reads](22-Ontology.Lexicon#lex-always-fresh-reads)

Conflicts with
[Cache Poisoning by Design](21-Ontology.Principles#arch-cache-poisoning-by-design)

Referenced by
[CDN / Edge Caching](21-Ontology.Principles#arch-cdn-edge-caching)

Tensions
[Caching Consistency](25-Ontology.Schema#tension-caching-consistency), [Caching Always-Fresh Reads](25-Ontology.Schema#tension-always-fresh-reads-caching)

Violated by
repeated expensive computation/query with stable result

Detected by
hot repeated reads, high latency calls

Measured by
hit ratio, stale read rate

Refactored by
Add Cache, Define TTL/Invalidation

Enforced by
performance tests

Before

```typescript
async function loadFoo(id: FooId) {
  return fooStore.find(id);
}
```

After

```typescript
async function loadFoo(id: FooId) {
  const cached = await fooCache.get(id);
  if (cached) return cached;
  const foo = await fooStore.find(id);
  if (foo) await fooCache.set(id, foo, { ttlMs: 60_000 });
  return foo;
}
```

### Statelessness

- Kind: [principle](25-Ontology.Schema#kind-principle)
- Severity: recommended
- Scope: service, process, handler
- Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Details

Requires
[Externalized State](22-Ontology.Lexicon#lex-externalized-state)

Reinforces
[Horizontal Scaling](21-Ontology.Principles#arch-horizontal-scaling), [Resilience](21-Ontology.Principles#arch-resilience)

Enables
[Load Balancing](21-Ontology.Principles#arch-load-balancing), [Auto-Scaling](21-Ontology.Principles#arch-auto-scaling)

In tension with
[State Access Latency](22-Ontology.Lexicon#lex-state-access-latency)

Conflicts with
[Instance Affinity](22-Ontology.Lexicon#lex-instance-affinity), [Temporal Coupling](21-Ontology.Principles#arch-temporal-coupling)

Tensions
[Statelessness State Access Latency](25-Ontology.Schema#tension-state-access-latency-statelessness)

Violated by
correctness depends on in-memory instance state

Detected by
mutable static/session-local state

Measured by
state externalization coverage

Refactored by
Move State to Store, Use Token/Session Store

Enforced by
architecture tests

Before

```typescript
class FooHandler {
  private currentUser?: User;
  handle(request: Request) {
    this.currentUser = request.user;
    return processFoo(request, this.currentUser);
  }
}
```

After

```typescript
class FooHandler {
  handle(request: Request) {
    return processFoo(request, request.user);
  }
}
```

### Concurrency

- Kind: [model](25-Ontology.Schema#kind-model)
- Severity: contextual
- Scope: runtime, service, algorithm
- Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Details

Requires
[Concurrency Control](21-Ontology.Principles#arch-concurrency-control)

Reinforces
[Throughput](21-Ontology.Principles#arch-throughput)

Enables
[Overlapping Work](22-Ontology.Lexicon#lex-overlapping-work)

In tension with
[Complexity](22-Ontology.Lexicon#lex-complexity)

Conflicts with
[Race Conditions](22-Ontology.Lexicon#lex-race-conditions)

Tensions
[Concurrency Complexity](25-Ontology.Schema#tension-complexity-concurrency)

Violated by
unsafe shared mutation

Detected by
data races, flaky concurrent tests

Measured by
[throughput](21-Ontology.Principles#arch-throughput), race count

Refactored by
Add Synchronization, Use Immutable State

Enforced by
race detectors, [tests](22-Ontology.Lexicon#lex-tests)

Before

```typescript
for (const foo of foos) await processFoo(foo);
```

After

```typescript
await Promise.all(foos.map((foo) => processFoo(foo)));
```

### Parallelism

- Kind: [technique](25-Ontology.Schema#kind-technique)
- Severity: contextual
- Scope: algorithm, processing, runtime
- Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Details

Requires
[Independent Work Units](22-Ontology.Lexicon#lex-independent-work-units)

Reinforces
[Throughput](21-Ontology.Principles#arch-throughput), [Performance](22-Ontology.Lexicon#lex-performance)

Enables
[Multi-Core Utilization](22-Ontology.Lexicon#lex-multi-core-utilization)

In tension with
[Coordination Overhead](22-Ontology.Lexicon#lex-coordination-overhead)

Conflicts with
[Sequential Bottleneck](22-Ontology.Lexicon#lex-sequential-bottleneck)

Referenced by
[Causality](21-Ontology.Principles#arch-causality), [Partitioning](21-Ontology.Principles#arch-partitioning), [Fan-out/Fan-in](21-Ontology.Principles#arch-fan-out-fan-in)

Tensions
[Parallelism Coordination Overhead](25-Ontology.Schema#tension-coordination-overhead-parallelism)

Violated by
serial processing of independent heavy tasks

Detected by
CPU bottlenecks with independent work

Measured by
speedup, utilization

Refactored by
Split Work, Add Parallel Execution

Enforced by
performance benchmarks

Before

```typescript
const results = foos.map((foo) => cpuHeavyFoo(foo));
```

After

```typescript
const results = await workerPool.map(foos, (foo) => cpuHeavyFoo(foo));
```

### Throughput

- Kind: [metric](25-Ontology.Schema#kind-metric)
- Severity: contextual
- Scope: service, pipeline, system
- Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Details

Requires
[Capacity Model](22-Ontology.Lexicon#lex-capacity-model)

Reinforces
[Scalability](21-Ontology.Principles#arch-scalability)

Enables
[Load Handling](22-Ontology.Lexicon#lex-load-handling)

In tension with
[Latency](21-Ontology.Principles#arch-latency)

Conflicts with
[Bottlenecks](22-Ontology.Lexicon#lex-bottlenecks)

Referenced by
[Code Review](21-Ontology.Principles#arch-code-review), [Event Ordering](21-Ontology.Principles#arch-event-ordering), [PACELC Theorem](21-Ontology.Principles#arch-pacelc-theorem), [Backpressure](21-Ontology.Principles#arch-backpressure), [Concurrency](21-Ontology.Principles#arch-concurrency), [Parallelism](21-Ontology.Principles#arch-parallelism), [Fan-out/Fan-in](21-Ontology.Principles#arch-fan-out-fan-in), [Isolation](21-Ontology.Principles#arch-isolation)

Tensions
[Throughput Latency](25-Ontology.Schema#tension-latency-throughput)

Violated by
processing rate below SLO

Detected by
load test failures

Measured by
requests/messages/items per second

Refactored by
Optimize Bottleneck, Add Parallelism, Add Scaling

Enforced by
performance gates

Before

```typescript
for (const foo of foos) await fooStore.save(foo);
```

After

```typescript
for (const batch of chunk(foos, 500)) await fooStore.saveBatch(batch);
```

### Latency

- Kind: [metric](25-Ontology.Schema#kind-metric)
- Severity: contextual
- Scope: API, service, user flow
- Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Details

Requires
[Time Budget](22-Ontology.Lexicon#lex-time-budget)

Reinforces
[User Experience](22-Ontology.Lexicon#lex-user-experience), [Performance Engineering](21-Ontology.Principles#arch-performance-engineering)

Enables
[Responsiveness](22-Ontology.Lexicon#lex-responsiveness)

In tension with
[Throughput/Batching](22-Ontology.Lexicon#lex-throughput-batching)

Conflicts with
[Long Blocking Work](22-Ontology.Lexicon#lex-long-blocking-work)

Referenced by
[Total-Order Broadcast](21-Ontology.Principles#arch-total-order-broadcast), [CAP Theorem](21-Ontology.Principles#arch-cap-theorem), [PACELC Theorem](21-Ontology.Principles#arch-pacelc-theorem), [Consensus](21-Ontology.Principles#arch-consensus), [Message Queue](21-Ontology.Principles#arch-message-queue), [Throughput](21-Ontology.Principles#arch-throughput), [CDN / Edge Caching](21-Ontology.Principles#arch-cdn-edge-caching), [Queuing Theory](21-Ontology.Principles#arch-queuing-theory), [Consistency](21-Ontology.Principles#arch-consistency), [Pessimistic Locking](21-Ontology.Principles#arch-pessimistic-locking)

Tensions
[Latency Throughput/Batching](25-Ontology.Schema#tension-latency-throughput-batching)

Violated by
response time above SLO

Detected by
trace span delays

Measured by
p50/p95/p99 latency

Refactored by
Cache, Async Offload, Optimize Query

Enforced by
SLO gates

Before

```typescript
async function renderFoo(id: FooId) {
  const foo = await fooStore.find(id);
  const bar = await barStore.find(foo.barId);
  const baz = await bazStore.find(foo.bazId);
  return render(foo, bar, baz);
}
```

After

```typescript
async function renderFoo(id: FooId) {
  const foo = await fooStore.find(id);
  const [bar, baz] = await Promise.all([
    barStore.find(foo.barId),
    bazStore.find(foo.bazId),
  ]);
  return render(foo, bar, baz);
}
```

### Performance Engineering

- Kind: [activity](25-Ontology.Schema#kind-activity)
- Severity: recommended
- Scope: codebase, service, system
- Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Details

Requires
[Profiling](21-Ontology.Principles#arch-profiling), [Benchmarking](21-Ontology.Principles#arch-benchmarking)

Reinforces
[Scalability](21-Ontology.Principles#arch-scalability), [Resource Efficiency](22-Ontology.Lexicon#lex-resource-efficiency)

Enables
[Evidence-Based Optimization](22-Ontology.Lexicon#lex-evidence-based-optimization)

In tension with
[Maintainability](22-Ontology.Lexicon#lex-maintainability)

Conflicts with
[Guess-Based Optimization](22-Ontology.Lexicon#lex-guess-based-optimization)

Referenced by
[Scalability](21-Ontology.Principles#arch-scalability), [Latency](21-Ontology.Principles#arch-latency), [Optimization](21-Ontology.Principles#arch-optimization), [Profiling](21-Ontology.Principles#arch-profiling), [Benchmarking](21-Ontology.Principles#arch-benchmarking), [Resource Utilization](21-Ontology.Principles#arch-resource-utilization)

Tensions
[Performance Engineering Maintainability](25-Ontology.Schema#tension-maintainability-performance-engineering)

Violated by
optimization without measurement

Detected by
performance changes lacking benchmark

Measured by
benchmark trend, SLO compliance

Refactored by
Profile, Optimize Bottleneck, Add Benchmark

Enforced by
performance CI

Before

```typescript
optimizeFooCode();
```

After

```typescript
const budget = { p95LatencyMs: 150, throughputPerSecond: 1000 } as const;
const profile = await measureFooWorkload(representativeLoad);
const change = optimize(profile.hotspot);
assertPerformance(change, budget);
```

### Algorithmic Efficiency

- Kind: [principle](25-Ontology.Schema#kind-principle)
- Severity: contextual
- Scope: algorithm, data structure
- Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Details

Requires
[Complexity Awareness](22-Ontology.Lexicon#lex-complexity-awareness)

Reinforces
[Scalability](21-Ontology.Principles#arch-scalability)

Enables
[Efficient Processing](22-Ontology.Lexicon#lex-efficient-processing)

In tension with
[Implementation Simplicity](22-Ontology.Lexicon#lex-implementation-simplicity)

Conflicts with
[Inefficient Algorithm Choice](22-Ontology.Lexicon#lex-inefficient-algorithm-choice), [N Plus One Query](21-Ontology.Principles#arch-n-plus-one-query)

Referenced by
[Time Complexity](21-Ontology.Principles#arch-time-complexity), [Big O Notation](21-Ontology.Principles#arch-big-o-notation)

Tensions
[Algorithmic Efficiency Implementation Simplicity](25-Ontology.Schema#tension-algorithmic-efficiency-implementation-simplicity)

Violated by
avoidable quadratic/exponential behavior

Detected by
complexity analysis, benchmark slope

Measured by
time/space complexity

Refactored by
Replace Algorithm, Add Index, Change Data Structure

Enforced by
[review](22-Ontology.Lexicon#lex-review), benchmarks

Before

```typescript
function hasFoo(foos: Foo[], id: FooId) {
  return foos.some((foo) => foo.id === id);
}
```

After

```typescript
function indexFoos(foos: readonly Foo[]) {
  return new Map(foos.map((foo) => [foo.id, foo]));
}
const hasFoo = (index: ReadonlyMap<FooId, Foo>, id: FooId) => index.has(id);
```

### Time Complexity

- Kind: [metric](25-Ontology.Schema#kind-metric)
- Severity: contextual
- Scope: algorithm, function
- Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Details

Requires
[Input Size Model](22-Ontology.Lexicon#lex-input-size-model)

Reinforces
[Algorithmic Efficiency](21-Ontology.Principles#arch-algorithmic-efficiency)

Enables
[Scalability Analysis](22-Ontology.Lexicon#lex-scalability-analysis)

In tension with
[Space Complexity](21-Ontology.Principles#arch-space-complexity)

Conflicts with
[Unbounded Runtime Growth](22-Ontology.Lexicon#lex-unbounded-runtime-growth)

Referenced by
[Space Complexity](21-Ontology.Principles#arch-space-complexity)

Tensions
[Time Complexity Space Complexity](25-Ontology.Schema#tension-space-complexity-time-complexity)

Violated by
unacceptable asymptotic runtime

Detected by
nested loops over large inputs, benchmark slope

Measured by
Big O, runtime scaling

Refactored by
Improve Algorithm, Add Index/Cache

Enforced by
benchmark thresholds

Before

```typescript
function duplicateFooIds(foos: Foo[]) {
  return foos.filter(
    (foo, index) => foos.findIndex((x) => x.id === foo.id) !== index,
  );
}
```

After

```typescript
function duplicateFooIds(foos: readonly Foo[]) {
  const seen = new Set<FooId>();
  return foos.filter((foo) => seen.has(foo.id) || !seen.add(foo.id));
}
```

### Space Complexity

- Kind: [metric](25-Ontology.Schema#kind-metric)
- Severity: contextual
- Scope: algorithm, process
- Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Details

Requires
[Memory Model](22-Ontology.Lexicon#lex-memory-model)

Reinforces
[Resource Utilization](21-Ontology.Principles#arch-resource-utilization)

Enables
[Memory Scalability](22-Ontology.Lexicon#lex-memory-scalability)

In tension with
[Time Complexity](21-Ontology.Principles#arch-time-complexity)

Conflicts with
[Unbounded Memory Growth](22-Ontology.Lexicon#lex-unbounded-memory-growth)

Referenced by
[Time Complexity](21-Ontology.Principles#arch-time-complexity)

Tensions
[Space Complexity Time Complexity](25-Ontology.Schema#tension-space-complexity-time-complexity)

Violated by
loading unbounded data into memory

Detected by
memory profiling, [full materialization](22-Ontology.Lexicon#lex-full-materialization)

Measured by
Big O space, peak memory

Refactored by
Stream Data, Use Iterator, Chunk Processing

Enforced by
memory benchmarks

Before

```typescript
function processFoos(stream: AsyncIterable<Foo>) {
  return collectAll(stream).then((foos) => foos.map(transformFoo));
}
```

After

```typescript
async function* processFoos(stream: AsyncIterable<Foo>) {
  for await (const foo of stream) yield transformFoo(foo);
}
```

### Big O Notation

- Kind: [technique](25-Ontology.Schema#kind-technique)
- Severity: contextual
- Scope: algorithm
- Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Details

Requires
[Complexity Model](22-Ontology.Lexicon#lex-complexity-model)

Reinforces
[Algorithmic Efficiency](21-Ontology.Principles#arch-algorithmic-efficiency)

Enables
[Comparative Analysis](22-Ontology.Lexicon#lex-comparative-analysis)

In tension with
[Constant-Factor Practicality](22-Ontology.Lexicon#lex-constant-factor-practicality)

Conflicts with
[Anecdotal Performance Claims](22-Ontology.Lexicon#lex-anecdotal-performance-claims)

Tensions
[Big O Notation Constant-Factor Practicality](25-Ontology.Schema#tension-big-o-notation-constant-factor-practicality)

Violated by
ignoring growth behavior for large inputs

Detected by
missing complexity note for critical algorithm

Measured by
asymptotic classification

Refactored by
Analyze Complexity, Replace Algorithm

Enforced by
review checklist

Before

```typescript
function pairFoosWithBars(foos: Foo[], bars: Bar[]) {
  return foos.flatMap((foo) =>
    bars.filter((bar) => bar.fooId === foo.id).map((bar) => [foo, bar]),
  );
}
```

After

```typescript
function pairFoosWithBars(foos: readonly Foo[], bars: readonly Bar[]) {
  const barsByFoo = groupBy(bars, (bar) => bar.fooId);
  return foos.flatMap((foo) =>
    (barsByFoo.get(foo.id) ?? []).map((bar) => [foo, bar]),
  );
}
```

### Optimization

- Kind: [activity](25-Ontology.Schema#kind-activity)
- Severity: contextual
- Scope: code, database, system
- Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Details

Requires
[Profiling](21-Ontology.Principles#arch-profiling), [Bottleneck Evidence](22-Ontology.Lexicon#lex-bottleneck-evidence)

Reinforces
[Performance Engineering](21-Ontology.Principles#arch-performance-engineering)

Enables
[Resource Efficiency](22-Ontology.Lexicon#lex-resource-efficiency)

In tension with
[Readability/Maintainability](22-Ontology.Lexicon#lex-readability-maintainability)

Conflicts with
[Premature Optimization](22-Ontology.Lexicon#lex-premature-optimization)

Referenced by
[Compile-Time Evaluation](21-Ontology.Principles#arch-compile-time-evaluation), [Bottleneck Analysis](21-Ontology.Principles#arch-bottleneck-analysis)

Tensions
[Optimization Readability/Maintainability](25-Ontology.Schema#tension-optimization-readability-maintainability)

Violated by
optimizing without measured bottleneck

Detected by
complex code without performance evidence

Measured by
benchmark delta, SLO improvement

Refactored by
Optimize Bottleneck, Simplify After Optimization

Enforced by
benchmark review

Before

```typescript
const fooCache = new Map<FooId, Foo>();
function loadFoo(id: FooId) {
  return fooCache.get(id) ?? expensiveLoad(id);
}
```

After

```typescript
const profile = profiler.measure("foo.load", representativeFooIds);
if (profile.hotspot === "foo-store-read") {
  enableBoundedFooCache({ maxEntries: 10_000, ttlMs: 30_000 });
}
```

### Profiling

- Kind: [technique](25-Ontology.Schema#kind-technique)
- Severity: recommended
- Scope: runtime, code path
- Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Details

Requires
[Representative Workload](22-Ontology.Lexicon#lex-representative-workload)

Reinforces
[Performance Engineering](21-Ontology.Principles#arch-performance-engineering)

Enables
[Bottleneck Detection](22-Ontology.Lexicon#lex-bottleneck-detection)

In tension with
[Measurement Overhead](22-Ontology.Lexicon#lex-measurement-overhead)

Conflicts with
[Guesswork](22-Ontology.Lexicon#lex-guesswork)

Referenced by
[Performance Engineering](21-Ontology.Principles#arch-performance-engineering), [Optimization](21-Ontology.Principles#arch-optimization), [Bottleneck Analysis](21-Ontology.Principles#arch-bottleneck-analysis)

Tensions
[Profiling Measurement Overhead](25-Ontology.Schema#tension-measurement-overhead-profiling)

Violated by
performance decisions without profiling

Detected by
missing profile evidence

Measured by
hotspot attribution

Refactored by
Profile Path, Target Hotspot

Enforced by
performance review

Before

```typescript
rewriteFooParserForSpeed();
```

After

```typescript
const profile = await profiler.capture(() => parseFooBatch(batch));
const hotspot = profile.topFrame();
optimizeFooFrame(hotspot);
```

### Benchmarking

- Kind: [activity](25-Ontology.Schema#kind-activity)
- Severity: recommended
- Scope: function, service, system
- Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Details

Requires
[Repeatable Test Environment](22-Ontology.Lexicon#lex-repeatable-test-environment)

Reinforces
[Reproducibility](21-Ontology.Principles#arch-reproducibility), [Performance Engineering](21-Ontology.Principles#arch-performance-engineering)

Enables
[Regression Detection](22-Ontology.Lexicon#lex-regression-detection)

In tension with
[Environment Drift](22-Ontology.Lexicon#lex-environment-drift)

Conflicts with
[Anecdotal Timing](22-Ontology.Lexicon#lex-anecdotal-timing)

Referenced by
[Performance Engineering](21-Ontology.Principles#arch-performance-engineering)

Tensions
[Benchmarking Environment Drift](25-Ontology.Schema#tension-benchmarking-environment-drift)

Violated by
performance claim without benchmark

Detected by
missing benchmark for perf-sensitive changes

Measured by
benchmark score/trend

Refactored by
Add Benchmark, Stabilize Environment

Enforced by
benchmark CI

Before

```typescript
const start = clock.now();
runFoo();
report(clock.now() - start);
```

After

```typescript
benchmark("foo.parse", {
  warmup: 100,
  iterations: 10_000,
  run: () => parseFoo(fixture),
});
```

### Bottleneck Analysis

- Kind: [activity](25-Ontology.Schema#kind-activity)
- Severity: recommended
- Scope: code path, system
- Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Details

Requires
[Profiling](21-Ontology.Principles#arch-profiling), [Metrics](22-Ontology.Lexicon#lex-metrics)

Reinforces
[Optimization](21-Ontology.Principles#arch-optimization)

Enables
[Targeted Improvement](22-Ontology.Lexicon#lex-targeted-improvement)

In tension with
[Distributed Complexity](22-Ontology.Lexicon#lex-distributed-complexity)

Conflicts with
[Local Micro-Optimization](22-Ontology.Lexicon#lex-local-micro-optimization)

Tensions
[Bottleneck Analysis Distributed Complexity](25-Ontology.Schema#tension-bottleneck-analysis-distributed-complexity)

Violated by
optimizing non-bottleneck code

Detected by
performance work without hotspot evidence

Measured by
bottleneck contribution percentage

Refactored by
Remove Bottleneck, Parallelize, Cache

Enforced by
performance review

Before

```typescript
addMoreFooWorkers();
```

After

```typescript
const trace = await measureFooPipeline();
const bottleneck = trace.stages.sort((a, b) => b.waitMs - a.waitMs)[0];
removeBottleneck(bottleneck);
```

### Resource Utilization

- Kind: [metric](25-Ontology.Schema#kind-metric)
- Severity: contextual
- Scope: CPU, memory, IO, network
- Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Details

Requires
[Monitoring](21-Ontology.Principles#arch-monitoring)

Reinforces
[Performance Engineering](21-Ontology.Principles#arch-performance-engineering)

Enables
[Capacity Planning](22-Ontology.Lexicon#lex-capacity-planning)

In tension with
[Over-Provisioning](22-Ontology.Lexicon#lex-over-provisioning)

Conflicts with
[Resource Waste/Saturation](22-Ontology.Lexicon#lex-resource-waste-saturation)

Referenced by
[Bulkhead Pattern](21-Ontology.Principles#arch-bulkhead-pattern), [Space Complexity](21-Ontology.Principles#arch-space-complexity)

Tensions
[Resource Utilization Over-Provisioning](25-Ontology.Schema#tension-over-provisioning-resource-utilization)

Violated by
persistent saturation or idle waste

Detected by
monitoring metrics

Measured by
CPU/memory/IO/network utilization

Refactored by
Optimize Resource Use, [Scale](24-Ontology.Reasoning#reason-dimension-scale), Tune Config

Enforced by
SLO/capacity policy

Before

```typescript
deployFoo({ cpu: 16, memoryGb: 64 });
```

After

```typescript
const sizing = rightSizeFoo({
  cpuP95: metrics.cpu("foo", "p95"),
  memoryP95: metrics.memory("foo", "p95"),
  headroom: 0.25,
});
deployFoo(sizing);
```

### Rate Limiting

- Kind: [mechanism](25-Ontology.Schema#kind-mechanism)
- Severity: mandatory for public APIs
- Scope: API, service, queue
- Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Details

Requires
[Quota Policy](22-Ontology.Lexicon#lex-quota-policy)

Reinforces
[Backpressure](21-Ontology.Principles#arch-backpressure), [Security](22-Ontology.Lexicon#lex-security)

Enables
[Abuse/Overload Protection](22-Ontology.Lexicon#lex-abuse-overload-protection)

In tension with
[User Experience](22-Ontology.Lexicon#lex-user-experience)

Conflicts with
[Unbounded Access](22-Ontology.Lexicon#lex-unbounded-access)

Tensions
[Rate Limiting User Experience](25-Ontology.Schema#tension-rate-limiting-user-experience)

Violated by
unlimited calls to constrained resource

Detected by
missing rate limiter on public/expensive endpoints

Measured by
limit hit rate, overload incidents

Refactored by
Add Rate Limiter, Define Quotas

Enforced by
API gateway/policy

Before

```typescript
app.post("/foo", createFoo);
```

After

```typescript
app.post(
  "/foo",
  rateLimit({
    key: (request) => request.identity.id,
    limit: 100,
    windowMs: 60_000,
  }),
  createFoo,
);
```

### Memory Efficiency

- Kind: [quality-attribute](25-Ontology.Schema#kind-quality-attribute)
- Severity: contextual
- Scope: algorithm, process, stream
- Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Details

Requires
[Space Complexity Awareness](22-Ontology.Lexicon#lex-space-complexity-awareness)

Reinforces
[Scalability](21-Ontology.Principles#arch-scalability)

Enables
[Large Input Handling](22-Ontology.Lexicon#lex-large-input-handling)

In tension with
[CPU Cost](22-Ontology.Lexicon#lex-cpu-cost)

Conflicts with
[Full Materialization](22-Ontology.Lexicon#lex-full-materialization)

Referenced by
[Single-Pass Processing](21-Ontology.Principles#arch-single-pass-processing), [Lazy Evaluation](21-Ontology.Principles#arch-lazy-evaluation), [Sequential Access](21-Ontology.Principles#arch-sequential-access), [Flyweight Pattern](21-Ontology.Principles#arch-flyweight-pattern)

Tensions
[Memory Efficiency CPU Cost](25-Ontology.Schema#tension-cpu-cost-memory-efficiency)

Violated by
loading unbounded data into memory

Detected by
memory profile spikes

Measured by
peak memory, allocation rate

Refactored by
Stream, Chunk, Use Iterator

Enforced by
memory benchmarks

Before

```typescript
const copies = foos.map((foo) => structuredClone(foo));
```

After

```typescript
function* fooViews(foos: readonly Foo[]) {
  for (const foo of foos) yield { id: foo.id, name: foo.name };
}
```

### CDN / Edge Caching

- Kind: [mechanism](25-Ontology.Schema#kind-mechanism)
- Severity: contextual
- Scope: service, infrastructure, latency
- Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Details

Requires
[Cacheable Content](22-Ontology.Lexicon#lex-cacheable-content)

Reinforces
[Caching](21-Ontology.Principles#arch-caching), [Latency](21-Ontology.Principles#arch-latency)

Enables
[Origin Offload](22-Ontology.Lexicon#lex-origin-offload), [Geographically-Local Delivery](22-Ontology.Lexicon#lex-geographically-local-delivery)

In tension with
[Cache Invalidation](22-Ontology.Lexicon#lex-cache-invalidation)

Conflicts with
[Origin-Only Serving](22-Ontology.Lexicon#lex-origin-only-serving)

Tensions
[CDN / Edge Caching Cache Invalidation](25-Ontology.Schema#tension-cache-invalidation-cdn-edge-caching)

Violated by
every request hitting the origin regardless of locality

Detected by
static assets served from origin per request

Measured by
origin request rate / cache hit ratio

Refactored by
Serve via CDN / Edge Cache

Enforced by
performance review

Before

```typescript
app.get("/foo/:id/avatar", serveFooAvatarFromOrigin);
```

After

```typescript
app.get(
  "/foo/:id/avatar",
  edgeCache({ ttl: "7d", key: (request) => request.params.id }),
  serveFooAvatarFromOrigin,
);
```

### Read Replica

- Kind: [technique](25-Ontology.Schema#kind-technique)
- Severity: contextual
- Scope: service, database, scalability
- Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Details

Requires
[Replication](21-Ontology.Principles#arch-replication)

Reinforces
[Horizontal Scaling](21-Ontology.Principles#arch-horizontal-scaling), [Load Balancing](21-Ontology.Principles#arch-load-balancing)

Enables
[Read Traffic Offload](22-Ontology.Lexicon#lex-read-traffic-offload)

In tension with
[Read-Your-Writes Consistency](22-Ontology.Lexicon#lex-read-your-writes-consistency)

Conflicts with
[Single-Primary Read Contention](22-Ontology.Lexicon#lex-single-primary-read-contention)

Tensions
[Read Replica Read-Your-Writes Consistency](25-Ontology.Schema#tension-read-replica-read-your-writes-consistency)

Violated by
all reads and writes hitting one primary

Detected by
read load saturating the write primary

Measured by
primary read/write contention ratio

Refactored by
Route Reads to Replicas

Enforced by
database design review

Before

```typescript
const foo = await primaryDb.query(fooQuery);
await primaryDb.write(fooCommand);
```

After

```typescript
const foo = await replicaRouter.read(fooQuery);
await primaryDb.write(fooCommand);
```

### Queuing Theory

- Kind: [model](25-Ontology.Schema#kind-model)
- Severity: contextual
- Scope: performance, capacity, system
- Layer: [Performance Core](25-Ontology.Schema#layer-performance-core)

Details

Requires
[Arrival and Service Rates](22-Ontology.Lexicon#lex-arrival-and-service-rates)

Reinforces
[Capacity Planning](22-Ontology.Lexicon#lex-capacity-planning), [Latency](21-Ontology.Principles#arch-latency)

Enables
[Wait-Time Prediction](22-Ontology.Lexicon#lex-wait-time-prediction), [Utilization-Based Sizing](22-Ontology.Lexicon#lex-utilization-based-sizing)

In tension with
[Model Assumptions](22-Ontology.Lexicon#lex-model-assumptions)

Conflicts with
[Guess-Based Capacity](22-Ontology.Lexicon#lex-guess-based-capacity)

Contracts
[Queuing Theory](23-Ontology.Algorithms#algo-queuing-theory)

Tensions
[Queuing Theory Model Assumptions](25-Ontology.Schema#tension-model-assumptions-queuing-theory)

Violated by
worker pool sized by guesswork with no arrival/service-rate model

Detected by
latency collapsing as utilization approaches saturation

Measured by
predicted vs actual queue depth and wait time

Refactored by
Size the system from an M/M/1 (or M/M/c) queuing model

Enforced by
capacity review

Before

```typescript
const workers = 4;
```

After

```typescript
const rho = arrivalRate / (workers * serviceRate);
if (rho >= 1) throw new Error("unstable queue: utilization >= 1");
const avgWaitMs = mm1WaitTime({ arrivalRate, serviceRate, servers: workers });
```

## Schema / Canonical Data / Semantics

Every principle in this category is listed as a record. Each record carries its kind, its severity, the scopes it applies at and the layer it lives in, then the edge relations that join it to other records, the records that point back at it, the contracts that answer to it and the tensions it takes part in. The descriptors say how it is violated, detected, measured, repaired and enforced. Where the record carries one, an exemplar shows the shape before and after the principle is applied.

Relations diagram

The relations inside this category.

```mermaid
flowchart LR
n_schema_validation["Schema Validation"]
n_type_safety["Type Safety"]
n_canonical_model["Canonical Model"]
n_canonical_data_model["Canonical Data Model"]
n_canonical_schema["Canonical Schema"]
n_canonicalization["Canonicalization"]
n_single_source_of_truth["Single Source of Truth"]
n_normalization["Normalization"]
n_semantic_consistency["Semantic Consistency"]
n_ubiquitous_language["Ubiquitous Language"]
n_intent_revealing_interface["Intent-Revealing Interface"]
n_principle_of_least_surprise["Principle of Least Surprise"]
n_database_normalization["Database Normalization"]
n_canonical_model --> n_semantic_consistency
n_canonical_model --> n_ubiquitous_language
n_canonical_model --> n_single_source_of_truth
n_canonical_data_model --> n_canonical_model
n_canonical_data_model --> n_normalization
n_canonical_schema --> n_canonical_data_model
n_canonical_schema --> n_schema_validation
n_semantic_consistency --> n_ubiquitous_language
n_ubiquitous_language --> n_intent_revealing_interface
n_intent_revealing_interface --> n_principle_of_least_surprise
n_principle_of_least_surprise --> n_intent_revealing_interface
n_database_normalization --> n_single_source_of_truth
```

### Schema Validation

- Kind: [mechanism](25-Ontology.Schema#kind-mechanism)
- Severity: mandatory
- Scope: data, API, message
- Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Details

Requires
[Schema Contract](21-Ontology.Principles#arch-schema-contract)

Reinforces
[Correctness](21-Ontology.Principles#arch-correctness), [Data Contract](21-Ontology.Principles#arch-data-contract)

Enables
[Fail Fast](21-Ontology.Principles#arch-fail-fast), [Interoperability](21-Ontology.Principles#arch-interoperability)

In tension with
[Flexible Input](22-Ontology.Lexicon#lex-flexible-input)

Conflicts with
[Untyped Payloads](22-Ontology.Lexicon#lex-untyped-payloads)

Referenced by
[Schema Contract](21-Ontology.Principles#arch-schema-contract), [Declarative Configuration](21-Ontology.Principles#arch-declarative-configuration), [Canonical Schema](21-Ontology.Principles#arch-canonical-schema)

Tensions
[Schema Validation Flexible Input](25-Ontology.Schema#tension-flexible-input-schema-validation)

Violated by
accepting unvalidated payloads

Detected by
missing validator at boundary

Measured by
validation coverage

Refactored by
Add Schema Validator, Add DTO

Enforced by
[runtime validation](24-Ontology.Reasoning#reason-technique-runtime-validation), CI schema checks

Before

```typescript
const foo = JSON.parse(raw) as Foo;
```

After

```typescript
const FooSchema = object({
  id: string(),
  name: string().min(1),
  count: integer().min(0),
});
const foo = FooSchema.parse(JSON.parse(raw));
```

### Type Safety

- Kind: [mechanism](25-Ontology.Schema#kind-mechanism)
- Severity: mandatory
- Scope: function, module, API, data
- Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Details

Requires
[Explicit Types](22-Ontology.Lexicon#lex-explicit-types)

Reinforces
[Correctness](21-Ontology.Principles#arch-correctness), [Contracts](22-Ontology.Lexicon#lex-contracts)

Enables
[Static Analysis](21-Ontology.Principles#arch-static-analysis)

In tension with
[Rapid Scripting](22-Ontology.Lexicon#lex-rapid-scripting)

Conflicts with
[Dynamic Untyped Boundaries](22-Ontology.Lexicon#lex-dynamic-untyped-boundaries), [Stringly Typed Programming](21-Ontology.Principles#arch-stringly-typed-programming)

Referenced by
[Explicit Contracts](21-Ontology.Principles#arch-explicit-contracts), [Data Contract](21-Ontology.Principles#arch-data-contract), [Static Analysis](21-Ontology.Principles#arch-static-analysis), [Compile-Time Evaluation](21-Ontology.Principles#arch-compile-time-evaluation), [Liskov Substitution Principle (LSP)](21-Ontology.Principles#arch-liskov-substitution), [Composite Pattern](21-Ontology.Principles#arch-composite-pattern)

Tensions
[Type Safety Rapid Scripting](25-Ontology.Schema#tension-rapid-scripting-type-safety)

Violated by
any/unknown maps crossing boundaries

Detected by
weak type usage, unsafe casts

Measured by
type coverage, unsafe cast count

Refactored by
Add Types, Replace Map with DTO, Narrow Types

Enforced by
compiler flags, type checker

Before

```typescript
function loadFoo(id: string): any {
  return fooStore.get(id);
}
const count = loadFoo("x").coutn + 1;
```

After

```typescript
type FooId = string & { readonly __brand: "FooId" };
type Foo = Readonly<{ id: FooId; count: number }>;
function loadFoo(id: FooId): Foo | undefined {
  return fooStore.get(id);
}
```

### Canonical Model

- Kind: [principle](25-Ontology.Schema#kind-principle)
- Severity: contextual
- Scope: domain, integration, data
- Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Details

Requires
[Semantic Consistency](21-Ontology.Principles#arch-semantic-consistency), [Ubiquitous Language](21-Ontology.Principles#arch-ubiquitous-language)

Reinforces
[Single Source of Truth](21-Ontology.Principles#arch-single-source-of-truth)

Enables
[Normalized Translation](22-Ontology.Lexicon#lex-normalized-translation)

In tension with
[Bounded Context Autonomy](22-Ontology.Lexicon#lex-bounded-context-autonomy)

Conflicts with
[Multiple Competing Models](22-Ontology.Lexicon#lex-multiple-competing-models)

Referenced by
[Canonical Data Model](21-Ontology.Principles#arch-canonical-data-model)

Tensions
[Canonical Model Bounded Context Autonomy](25-Ontology.Schema#tension-bounded-context-autonomy-canonical-model)

Violated by
duplicate conflicting representations

Detected by
same concept modeled inconsistently

Measured by
model duplication count

Refactored by
Introduce Canonical Model, Add Translator

Enforced by
schema governance, domain review

Before

```typescript
type ApiFoo = { foo_id: string; label: string };
type DbFoo = { id: string; name: string };
type UiFoo = { key: string; title: string };
```

After

```typescript
type Foo = Readonly<{ id: FooId; name: string }>;
const fromApi = (value: ApiFoo): Foo => ({
  id: fooId(value.foo_id),
  name: value.label,
});
const toUi = (foo: Foo): UiFoo => ({ key: foo.id, title: foo.name });
```

### Canonical Data Model

- Kind: [pattern](25-Ontology.Schema#kind-pattern)
- Severity: contextual
- Scope: integration, enterprise data
- Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Details

Requires
[Canonical Model](21-Ontology.Principles#arch-canonical-model), [Data Contract](21-Ontology.Principles#arch-data-contract)

Reinforces
[Interoperability](21-Ontology.Principles#arch-interoperability), [Normalization](21-Ontology.Principles#arch-normalization)

Enables
[Cross-System Mapping](22-Ontology.Lexicon#lex-cross-system-mapping)

In tension with
[Bounded Context Purity](22-Ontology.Lexicon#lex-bounded-context-purity), [Local Model Autonomy](22-Ontology.Lexicon#lex-local-model-autonomy)

Conflicts with
none

Referenced by
[Canonical Schema](21-Ontology.Principles#arch-canonical-schema)

Tensions
[Canonical Data Model Bounded Context Purity](25-Ontology.Schema#tension-bounded-context-purity-canonical-data-model), [Canonical Data Model Local Model Autonomy](25-Ontology.Schema#tension-canonical-data-model-local-model-autonomy)

Violated by
point-to-point inconsistent mappings

Detected by
duplicated transformation logic

Measured by
transformation duplication

Refactored by
Centralize Data Mapping, Add Anti-Corruption Layer

Enforced by
data contract review

Before

```typescript
fooTable.insert({ foo_id: foo.id, foo_name: foo.name });
barTable.insert({ id: foo.id, label: foo.name });
```

After

```typescript
type CanonicalFoo = Readonly<{ id: FooId; name: string }>;
fooRepository.save(canonicalFoo);
barProjection.apply(canonicalFoo);
```

### Canonical Schema

- Kind: [artifact](25-Ontology.Schema#kind-artifact)
- Severity: recommended
- Scope: data, message, API
- Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Details

Requires
[Canonical Data Model](21-Ontology.Principles#arch-canonical-data-model)

Reinforces
[Schema Contract](21-Ontology.Principles#arch-schema-contract)

Enables
[Schema Validation](21-Ontology.Principles#arch-schema-validation)

In tension with
[Service-Specific Schemas](22-Ontology.Lexicon#lex-service-specific-schemas)

Conflicts with
[Schema Drift](21-Ontology.Principles#arch-schema-drift)

Referenced by
[Schema Contract](21-Ontology.Principles#arch-schema-contract)

Tensions
[Canonical Schema Service-Specific Schemas](25-Ontology.Schema#tension-canonical-schema-service-specific-schemas)

Violated by
divergent schemas for same concept

Detected by
schema diff conflict

Measured by
schema reuse/conformance rate

Refactored by
Align Schema, Add Versioned Schema

Enforced by
schema registry

Before

```typescript
const fooSchema = { id: "string", name: "string" };
const barFooSchema = { fooId: "text", label: "text" };
```

After

```typescript
export const CanonicalFooSchema = schema({
  id: fooIdSchema,
  name: nonEmptyString,
});
fooApi.use(CanonicalFooSchema);
barProjection.use(CanonicalFooSchema);
```

### Canonicalization

- Kind: [technique](25-Ontology.Schema#kind-technique)
- Severity: recommended
- Scope: input, data, security
- Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Details

Requires
[Canonical Format](22-Ontology.Lexicon#lex-canonical-format)

Reinforces
[Validation](21-Ontology.Principles#arch-validation), [Deduplication](22-Ontology.Lexicon#lex-deduplication)

Enables
[Idempotency](21-Ontology.Principles#arch-idempotency), [Security Checks](22-Ontology.Lexicon#lex-security-checks)

In tension with
[Lossless Preservation](22-Ontology.Lexicon#lex-lossless-preservation)

Conflicts with
[Ambiguous Encoding](22-Ontology.Lexicon#lex-ambiguous-encoding)

Tensions
[Canonicalization Lossless Preservation](25-Ontology.Schema#tension-canonicalization-lossless-preservation)

Violated by
comparing non-normalized forms

Detected by
duplicate semantically equivalent values

Measured by
normalization defect count

Refactored by
Normalize Input, Canonicalize Before Compare

Enforced by
validation pipeline

Before

```typescript
const keys = ["Foo", " foo ", "FOO"];
const map = new Map(keys.map((key) => [key, loadFoo(key)]));
```

After

```typescript
function canonicalFooKey(value: string) {
  return value.trim().normalize("NFKC").toLowerCase();
}
const map = new Map(
  keys.map((key) => [canonicalFooKey(key), loadFoo(canonicalFooKey(key))]),
);
```

### Single Source of Truth

- Kind: [principle](25-Ontology.Schema#kind-principle)
- Severity: mandatory
- Scope: configuration, data, rule, schema
- Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Details

Requires
[Ownership](22-Ontology.Lexicon#lex-ownership), [Canonical Definition](22-Ontology.Lexicon#lex-canonical-definition)

Reinforces
[Do Not Repeat Yourself (DRY)](21-Ontology.Principles#arch-duplicate-code), [Consistency](21-Ontology.Principles#arch-consistency)

Enables
[Governance](21-Ontology.Principles#arch-governance), [Correctness](21-Ontology.Principles#arch-correctness)

In tension with
[Availability](22-Ontology.Lexicon#lex-availability), [Decentralization](21-Ontology.Principles#arch-decentralization)

Conflicts with
[Duplicated Authority](22-Ontology.Lexicon#lex-duplicated-authority), [Magic Value](21-Ontology.Principles#arch-magic-value)

Referenced by
[Do Not Repeat Yourself (DRY)](21-Ontology.Principles#arch-duplicate-code), [Canonical Model](21-Ontology.Principles#arch-canonical-model), [Database Normalization](21-Ontology.Principles#arch-database-normalization), [Closed Vocabulary](21-Ontology.Principles#arch-closed-vocabulary), [Derived Naming Registry](21-Ontology.Principles#arch-derived-naming-registry)

Tensions
[Single Source of Truth Availability](25-Ontology.Schema#tension-availability-single-source-of-truth), [Single Source of Truth Decentralization](25-Ontology.Schema#tension-decentralization-single-source-of-truth)

Violated by
duplicate configs/rules/schemas

Detected by
conflicting definitions

Measured by
duplicate authority count

Refactored by
Centralize Definition, Reference Shared Source

Enforced by
config governance, schema registry

Before

```typescript
let fooCount = 0;
const foos: Foo[] = [];
function addFoo(foo: Foo) {
  foos.push(foo);
  fooCount += 1;
}
```

After

```typescript
const foos: Foo[] = [];
function addFoo(foo: Foo) {
  foos.push(foo);
}
function fooCount() {
  return foos.length;
}
```

### Normalization

- Kind: [technique](25-Ontology.Schema#kind-technique)
- Severity: contextual
- Scope: database, schema, data model
- Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Details

Requires
[Data Semantics](22-Ontology.Lexicon#lex-data-semantics)

Reinforces
[Consistency](21-Ontology.Principles#arch-consistency), [Do Not Repeat Yourself (DRY)](21-Ontology.Principles#arch-duplicate-code)

Enables
[Reduced Redundancy](22-Ontology.Lexicon#lex-reduced-redundancy)

In tension with
[Query Performance](22-Ontology.Lexicon#lex-query-performance), [Denormalized Read Models](22-Ontology.Lexicon#lex-denormalized-read-models)

Conflicts with
none

Referenced by
[Canonical Data Model](21-Ontology.Principles#arch-canonical-data-model)

Tensions
[Normalization Query Performance](25-Ontology.Schema#tension-normalization-query-performance), [Normalization Denormalized Read Models](25-Ontology.Schema#tension-denormalized-read-models-normalization)

Violated by
uncontrolled duplicated data

Detected by
update anomalies, duplicated facts

Measured by
redundancy/anomaly count

Refactored by
Extract Entity, Normalize Table, Add Reference

Enforced by
schema review, database constraints

Before

```typescript
type Foo = { id: FooId; barName: string; barEmail: string };
const foos: Foo[] = duplicateBarAcrossFoos();
```

After

```typescript
type Foo = { id: FooId; barId: BarId };
type Bar = { id: BarId; name: string; email: string };
const foos = new Map<FooId, Foo>();
const bars = new Map<BarId, Bar>();
```

### Semantic Consistency

- Kind: [quality-attribute](25-Ontology.Schema#kind-quality-attribute)
- Severity: mandatory
- Scope: domain, API, data
- Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Details

Requires
[Ubiquitous Language](21-Ontology.Principles#arch-ubiquitous-language), [Semantic Contracts](21-Ontology.Principles#arch-semantic-contracts)

Reinforces
[Correctness](21-Ontology.Principles#arch-correctness), [Interoperability](21-Ontology.Principles#arch-interoperability)

Enables
[Disambiguation](22-Ontology.Lexicon#lex-disambiguation)

In tension with
[Polysemy Across Contexts](22-Ontology.Lexicon#lex-polysemy-across-contexts)

Conflicts with
[Ambiguous Naming](22-Ontology.Lexicon#lex-ambiguous-naming), [Inconsistent Error Model](21-Ontology.Principles#arch-inconsistent-error-model)

Referenced by
[Data Contract](21-Ontology.Principles#arch-data-contract), [Semantic Contracts](21-Ontology.Principles#arch-semantic-contracts), [Domain-Driven Design (DDD)](21-Ontology.Principles#arch-domain-driven-design), [Knowledge Graphs](21-Ontology.Principles#arch-knowledge-graphs), [Canonical Model](21-Ontology.Principles#arch-canonical-model)

Tensions
[Semantic Consistency Polysemy Across Contexts](25-Ontology.Schema#tension-polysemy-across-contexts-semantic-consistency)

Violated by
same name with different meanings

Detected by
conflicting glossary/schema definitions

Measured by
semantic conflict count

Refactored by
Rename, Split Context, Add Translator

Enforced by
glossary review, schema review

Before

```typescript
function createFoo(name: string) {}
function renameFoo(label: string) {}
function findFoo(title: string) {}
```

After

```typescript
type FooName = string & { readonly __brand: "FooName" };
function createFoo(name: FooName) {}
function renameFoo(name: FooName) {}
function findFoo(name: FooName) {}
```

### Ubiquitous Language

- Kind: [activity](25-Ontology.Schema#kind-activity)
- Severity: recommended
- Scope: bounded context, domain, codebase
- Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Details

Requires
[Domain Collaboration](22-Ontology.Lexicon#lex-domain-collaboration)

Reinforces
[Domain-Driven Design (DDD)](21-Ontology.Principles#arch-domain-driven-design), [Semantic Contracts](21-Ontology.Principles#arch-semantic-contracts)

Enables
[Intent-Revealing Interface](21-Ontology.Principles#arch-intent-revealing-interface)

In tension with
[Cross-Context Terminology](22-Ontology.Lexicon#lex-cross-context-terminology)

Conflicts with
[Technical/Domain Mismatch](22-Ontology.Lexicon#lex-technical-domain-mismatch)

Referenced by
[Semantic Contracts](21-Ontology.Principles#arch-semantic-contracts), [Domain-Driven Design (DDD)](21-Ontology.Principles#arch-domain-driven-design), [Domain Model](21-Ontology.Principles#arch-domain-model), [Bounded Context](21-Ontology.Principles#arch-bounded-context), [Domain Service](21-Ontology.Principles#arch-domain-service), [Domain-Specific Language (DSL)](21-Ontology.Principles#arch-domain-specific-language), [Canonical Model](21-Ontology.Principles#arch-canonical-model), [Semantic Consistency](21-Ontology.Principles#arch-semantic-consistency), [Closed Vocabulary](21-Ontology.Principles#arch-closed-vocabulary)

Tensions
[Ubiquitous Language Cross-Context Terminology](25-Ontology.Schema#tension-cross-context-terminology-ubiquitous-language)

Violated by
inconsistent domain terms

Detected by
synonym drift, ambiguous names

Measured by
naming consistency score

Refactored by
Rename Class/Method/Field, Update Glossary

Enforced by
naming rules, domain review

Before

```typescript
function changeThingState(record: any, code: string) {
  record.s = code;
}
```

After

```typescript
function activateFoo(foo: Foo) {
  foo.activate();
  fooEvents.emit({ type: "FooActivated", fooId: foo.id });
}
```

### Intent-Revealing Interface

- Kind: [principle](25-Ontology.Schema#kind-principle)
- Severity: recommended
- Scope: API, method, class, module
- Aliases: Intent-Revealing Interfaces, Intent-Revealing API
- Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Details

Requires
[Clear Semantics](22-Ontology.Lexicon#lex-clear-semantics), [Naming Consistency](22-Ontology.Lexicon#lex-naming-consistency)

Reinforces
[Principle of Least Surprise](21-Ontology.Principles#arch-principle-of-least-surprise)

Enables
[Readability](22-Ontology.Lexicon#lex-readability), [Correct Usage](22-Ontology.Lexicon#lex-correct-usage)

In tension with
[Concise Naming](22-Ontology.Lexicon#lex-concise-naming)

Conflicts with
[Ambiguous API](22-Ontology.Lexicon#lex-ambiguous-api), [Boolean Trap](21-Ontology.Principles#arch-boolean-trap)

Referenced by
[Builder Pattern](21-Ontology.Principles#arch-builder-pattern), [Ubiquitous Language](21-Ontology.Principles#arch-ubiquitous-language), [Principle of Least Surprise](21-Ontology.Principles#arch-principle-of-least-surprise)

Tensions
[Intent-Revealing Interface Concise Naming](25-Ontology.Schema#tension-concise-naming-intent-revealing-interface)

Violated by
vague method names, boolean traps

Detected by
generic names, unclear parameters

Measured by
API clarity review findings

Refactored by
Rename Method, Replace Boolean with Enum, Add Value Object

Enforced by
naming lint, API review

Before

```typescript
foo.update("s", "A");
foo.apply(3, true);
```

After

```typescript
foo.activate();
foo.reserve({ quantity: 3, notify: true });
```

### Principle of Least Surprise

- Kind: [principle](25-Ontology.Schema#kind-principle)
- Severity: recommended
- Scope: API, UX, module behavior
- Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Details

Requires
[Predictability](21-Ontology.Principles#arch-predictability), [Convention](22-Ontology.Lexicon#lex-convention)

Reinforces
[Stable Interfaces](21-Ontology.Principles#arch-stable-interfaces), [Intent-Revealing Interface](21-Ontology.Principles#arch-intent-revealing-interface)

Enables
[Safe Use](22-Ontology.Lexicon#lex-safe-use)

In tension with
[Clever Abstractions](22-Ontology.Lexicon#lex-clever-abstractions)

Conflicts with
[Hidden Side Effects](22-Ontology.Lexicon#lex-hidden-side-effects)

Referenced by
[Uniform Interface](21-Ontology.Principles#arch-uniform-interface), [Predictability](21-Ontology.Principles#arch-predictability), [Intent-Revealing Interface](21-Ontology.Principles#arch-intent-revealing-interface)

Tensions
[Principle of Least Surprise Clever Abstractions](25-Ontology.Schema#tension-clever-abstractions-principle-of-least-surprise)

Violated by
unexpected mutation, nonstandard behavior

Detected by
misleading names, [hidden behavior](22-Ontology.Lexicon#lex-hidden-behavior)

Measured by
surprise defects, misuse reports

Refactored by
Rename, Make Side Effects Explicit, Normalize Behavior

Enforced by
API review, [tests](22-Ontology.Lexicon#lex-tests)

Before

```typescript
function getFoo(id: FooId) {
  fooStore.delete(id);
  return undefined;
}
```

After

```typescript
function getFoo(id: FooId) {
  return fooStore.find(id);
}
function deleteFoo(id: FooId) {
  return fooStore.delete(id);
}
```

### Database Normalization

- Kind: [technique](25-Ontology.Schema#kind-technique)
- Severity: recommended
- Scope: schema, data modeling, integrity
- Layer: [Contracts Core](25-Ontology.Schema#layer-contracts-core)

Details

Requires
[Functional Dependencies](22-Ontology.Lexicon#lex-functional-dependencies)

Reinforces
[Single Source of Truth](21-Ontology.Principles#arch-single-source-of-truth), [Data Integrity](22-Ontology.Lexicon#lex-data-integrity)

Enables
[Update-Anomaly Elimination](22-Ontology.Lexicon#lex-update-anomaly-elimination), [Non-Redundant Storage](22-Ontology.Lexicon#lex-non-redundant-storage)

In tension with
[Read Performance](22-Ontology.Lexicon#lex-read-performance)

Conflicts with
[Duplicated Denormalized Columns](22-Ontology.Lexicon#lex-duplicated-denormalized-columns)

Tensions
[Database Normalization Read Performance](25-Ontology.Schema#tension-database-normalization-read-performance)

Violated by
repeating groups and transitively-dependent columns duplicated across rows

Detected by
the same fact stored in multiple places drifting out of sync

Measured by
update-anomaly incidents and redundant-column count

Refactored by
Normalize to 3NF, extracting dependent attributes into their own relations

Enforced by
schema review

Before

```typescript
type FooRow = {
  id: string;
  customerName: string;
  customerCity: string;
  customerCityZip: string;
};
```

After

```typescript
type Foo = { id: FooId; customerId: CustomerId };
type Customer = { id: CustomerId; name: string; cityId: CityId };
type City = { id: CityId; name: string; zip: string };
```

## Security / Privacy / Compliance / Governance

Every principle in this category is listed as a record. Each record carries its kind, its severity, the scopes it applies at and the layer it lives in, then the edge relations that join it to other records, the records that point back at it, the contracts that answer to it and the tensions it takes part in. The descriptors say how it is violated, detected, measured, repaired and enforced. Where the record carries one, an exemplar shows the shape before and after the principle is applied.

Relations diagram

The relations inside this category.

```mermaid
flowchart LR
n_security_by_design["Security by Design"]
n_defense_in_depth["Defense in Depth"]
n_least_privilege["Least Privilege"]
n_zero_trust_architecture["Zero Trust Architecture"]
n_secure_by_default["Secure by Default"]
n_attack_surface_reduction["Attack Surface Reduction"]
n_threat_modeling["Threat Modeling"]
n_authentication["Authentication"]
n_authorization["Authorization"]
n_access_control["Access Control"]
n_role_based_access_control["RBAC"]
n_attribute_based_access_control["ABAC"]
n_input_validation["Input Validation"]
n_output_encoding["Output Encoding"]
n_encryption_at_rest["Encryption at Rest"]
n_encryption_in_transit["Encryption in Transit"]
n_secrets_management["Secrets Management"]
n_privacy_by_design["Privacy by Design"]
n_compliance["Compliance"]
n_governance["Governance"]
n_policy_enforcement["Policy Enforcement"]
n_policy_as_code["Policy as Code"]
n_risk_management["Risk Management"]
n_continuous_compliance["Continuous Compliance"]
n_csrf_protection["CSRF Protection"]
n_parameterized_queries["Parameterized Queries"]
n_session_management["Session Management"]
n_security_by_design --> n_threat_modeling
n_security_by_design --> n_defense_in_depth
n_security_by_design --> n_compliance
n_defense_in_depth --> n_security_by_design
n_least_privilege --> n_access_control
n_zero_trust_architecture --> n_least_privilege
n_attack_surface_reduction --> n_security_by_design
n_threat_modeling --> n_security_by_design
n_threat_modeling --> n_risk_management
n_authentication --> n_access_control
n_authorization --> n_least_privilege
n_access_control --> n_least_privilege
n_role_based_access_control --> n_access_control
n_privacy_by_design --> n_compliance
n_compliance --> n_governance
n_compliance --> n_risk_management
n_governance --> n_compliance
n_policy_enforcement --> n_compliance
n_policy_as_code --> n_continuous_compliance
n_risk_management --> n_compliance
n_risk_management --> n_security_by_design
n_continuous_compliance --> n_policy_as_code
n_continuous_compliance --> n_compliance
n_csrf_protection --> n_authentication
n_csrf_protection --> n_defense_in_depth
n_parameterized_queries --> n_input_validation
n_parameterized_queries --> n_secure_by_default
n_session_management --> n_authentication
n_session_management --> n_access_control
n_session_management --> n_least_privilege
```

### Security by Design

- Kind: [principle](25-Ontology.Schema#kind-principle)
- Severity: mandatory
- Scope: system, service, codebase
- Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Details

Requires
[Threat Modeling](21-Ontology.Principles#arch-threat-modeling), [Secure Defaults](22-Ontology.Lexicon#lex-secure-defaults)

Reinforces
[Defense in Depth](21-Ontology.Principles#arch-defense-in-depth), [Compliance](21-Ontology.Principles#arch-compliance)

Enables
[Proactive Risk Reduction](22-Ontology.Lexicon#lex-proactive-risk-reduction)

In tension with
[Developer Ergonomics](22-Ontology.Lexicon#lex-developer-ergonomics)

Conflicts with
[Security as Afterthought](22-Ontology.Lexicon#lex-security-as-afterthought)

Referenced by
[Fail Secure](21-Ontology.Principles#arch-fail-secure), [Defense in Depth](21-Ontology.Principles#arch-defense-in-depth), [Attack Surface Reduction](21-Ontology.Principles#arch-attack-surface-reduction), [Threat Modeling](21-Ontology.Principles#arch-threat-modeling), [Risk Management](21-Ontology.Principles#arch-risk-management)

Tensions
[Security by Design Developer Ergonomics](25-Ontology.Schema#tension-developer-ergonomics-security-by-design)

Violated by
security controls added only at perimeter

Detected by
missing authz/input validation/threat model

Measured by
security control coverage

Refactored by
Add Security Boundary, Validate Input, Enforce Access

Enforced by
security gates, [policy-as-code](21-Ontology.Principles#arch-policy-as-code)

Before

```typescript
function createFoo(request: Request) {
  return fooStore.save(request.body as Foo);
}
```

After

```typescript
function createFoo(request: Request, identity: Identity) {
  const input = CreateFooSchema.parse(request.body);
  authorize(identity, "foo:create");
  return fooStore.save(Foo.create(input));
}
```

### Defense in Depth

- Kind: [principle](25-Ontology.Schema#kind-principle)
- Severity: mandatory
- Scope: system, infrastructure, application
- Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Details

Requires
[Layered Controls](22-Ontology.Lexicon#lex-layered-controls)

Reinforces
[Security by Design](21-Ontology.Principles#arch-security-by-design)

Enables
[Compromise Containment](22-Ontology.Lexicon#lex-compromise-containment)

In tension with
[Complexity](22-Ontology.Lexicon#lex-complexity)

Conflicts with
[Single Control Reliance](22-Ontology.Lexicon#lex-single-control-reliance)

Referenced by
[Security by Design](21-Ontology.Principles#arch-security-by-design), [CSRF Protection](21-Ontology.Principles#arch-csrf-protection)

Tensions
[Defense in Depth Complexity](25-Ontology.Schema#tension-complexity-defense-in-depth)

Violated by
relying on only one security layer

Detected by
missing secondary control

Measured by
control depth

Refactored by
Add Layered Controls

Enforced by
threat model review

Before

```typescript
app.post("/foo", createFoo);
```

After

```typescript
app.post(
  "/foo",
  authenticate(),
  authorize("foo:create"),
  validate(CreateFooSchema),
  rateLimit({ limit: 100 }),
  audit("FOO_CREATE"),
  createFoo,
);
```

### Least Privilege

- Kind: [principle](25-Ontology.Schema#kind-principle)
- Severity: mandatory
- Scope: user, service, process, data
- Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Details

Requires
[Access Control](21-Ontology.Principles#arch-access-control), [Minimal Permissions](22-Ontology.Lexicon#lex-minimal-permissions)

Reinforces
[Zero Trust](22-Ontology.Lexicon#lex-zero-trust), [Damage Limitation](22-Ontology.Lexicon#lex-damage-limitation)

Enables
[Reduced Blast Radius](22-Ontology.Lexicon#lex-reduced-blast-radius)

In tension with
[Operational Convenience](22-Ontology.Lexicon#lex-operational-convenience)

Conflicts with
[Broad Admin Access](22-Ontology.Lexicon#lex-broad-admin-access)

Referenced by
[Zero Trust Architecture](21-Ontology.Principles#arch-zero-trust-architecture), [Authorization](21-Ontology.Principles#arch-authorization), [Access Control](21-Ontology.Principles#arch-access-control), [Session Management](21-Ontology.Principles#arch-session-management)

Contracts
[Least Privilege Over Broad Privilege](23-Ontology.Algorithms#algo-no-broad-privilege)

Tensions
[Least Privilege Operational Convenience](25-Ontology.Schema#tension-least-privilege-operational-convenience)

Violated by
excessive permissions

Detected by
overbroad roles/scopes

Measured by
privilege excess count

Refactored by
Narrow Role, Split Permission

Enforced by
IAM policy checks

Before

```typescript
class FooJob {
  constructor(private readonly db: AdminDatabase) {}
  run(foo: Foo) {
    return this.db.execute(`insert into foo values (?)`, foo);
  }
}
```

After

```typescript
interface FooWriter {
  insert(foo: Foo): Promise<void>;
}
class FooJob {
  constructor(private readonly foos: FooWriter) {}
  run(foo: Foo) {
    return this.foos.insert(foo);
  }
}
```

### Zero Trust Architecture

- Kind: [style](25-Ontology.Schema#kind-style)
- Severity: contextual
- Scope: system, network, identity
- Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Details

Requires
[Strong Identity](22-Ontology.Lexicon#lex-strong-identity), [Continuous Authorization](22-Ontology.Lexicon#lex-continuous-authorization)

Reinforces
[Least Privilege](21-Ontology.Principles#arch-least-privilege)

Enables
[Perimeterless Security](22-Ontology.Lexicon#lex-perimeterless-security)

In tension with
[Latency/Complexity](22-Ontology.Lexicon#lex-latency-complexity)

Conflicts with
[Trusted Internal Network Assumption](22-Ontology.Lexicon#lex-trusted-internal-network-assumption)

Tensions
[Zero Trust Architecture Latency/Complexity](25-Ontology.Schema#tension-latency-complexity-zero-trust-architecture)

Violated by
implicit trust based on network location

Detected by
internal endpoints without authz/authn

Measured by
trustless control coverage

Refactored by
Add AuthN/AuthZ, Segment Network

Enforced by
[policy-as-code](21-Ontology.Principles#arch-policy-as-code), gateway rules

Before

```typescript
if (request.network === "internal") return createFoo(request.body);
```

After

```typescript
const identity = authenticate(request.credentials);
authorize(identity, "foo:create", { resource: request.body.id });
verifyDevice(request.deviceAttestation);
return createFoo(CreateFooSchema.parse(request.body));
```

### Secure by Default

- Kind: [principle](25-Ontology.Schema#kind-principle)
- Severity: mandatory
- Scope: configuration, API, product
- Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Details

Requires
[Safe Defaults](22-Ontology.Lexicon#lex-safe-defaults)

Reinforces
[Fail Secure](21-Ontology.Principles#arch-fail-secure)

Enables
[Reduced Misconfiguration Risk](22-Ontology.Lexicon#lex-reduced-misconfiguration-risk)

In tension with
[Ease of Initial Use](22-Ontology.Lexicon#lex-ease-of-initial-use)

Conflicts with
[Insecure Defaults](22-Ontology.Lexicon#lex-insecure-defaults)

Referenced by
[Parameterized Queries](21-Ontology.Principles#arch-parameterized-queries)

Tensions
[Secure by Default Ease of Initial Use](25-Ontology.Schema#tension-ease-of-initial-use-secure-by-default)

Violated by
default open access, default weak settings

Detected by
insecure default config

Measured by
insecure default count

Refactored by
Change Default to Secure, Require Explicit Opt-In

Enforced by
config policy

Before

```typescript
const fooApi = createApi({ public: true, tls: false, audit: false });
```

After

```typescript
const fooApi = createApi({
  public: false,
  tls: "required",
  authentication: "required",
  audit: true,
});
```

### Attack Surface Reduction

- Kind: [principle](25-Ontology.Schema#kind-principle)
- Severity: mandatory
- Scope: API, service, infrastructure
- Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Details

Requires
[Minimal Exposure](22-Ontology.Lexicon#lex-minimal-exposure)

Reinforces
[Security by Design](21-Ontology.Principles#arch-security-by-design)

Enables
[Reduced Exploitability](22-Ontology.Lexicon#lex-reduced-exploitability)

In tension with
[Feature Exposure](22-Ontology.Lexicon#lex-feature-exposure)

Conflicts with
[Unnecessary Public Surface](22-Ontology.Lexicon#lex-unnecessary-public-surface)

Tensions
[Attack Surface Reduction Feature Exposure](25-Ontology.Schema#tension-attack-surface-reduction-feature-exposure)

Violated by
unused open ports/endpoints/permissions

Detected by
exposed unused routes/services

Measured by
exposed surface count

Refactored by
Remove Endpoint, Restrict Access, Disable Feature

Enforced by
attack surface scanning

Before

```typescript
app.enableDebugConsole();
app.exposeAdminApi();
app.loadAllPlugins();
```

After

```typescript
app.register(fooPublicApi);
app.disable("debug-console");
app.disable("admin-api");
app.loadPlugins(approvedFooPlugins);
```

### Threat Modeling

- Kind: [activity](25-Ontology.Schema#kind-activity)
- Severity: mandatory for sensitive systems
- Scope: feature, system, architecture
- Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Details

Requires
[Assets](22-Ontology.Lexicon#lex-assets), [Trust Boundaries](22-Ontology.Lexicon#lex-trust-boundaries), [Threat Scenarios](22-Ontology.Lexicon#lex-threat-scenarios)

Reinforces
[Security by Design](21-Ontology.Principles#arch-security-by-design), [Risk Management](21-Ontology.Principles#arch-risk-management)

Enables
[Control Selection](22-Ontology.Lexicon#lex-control-selection)

In tension with
[Delivery Speed](22-Ontology.Lexicon#lex-delivery-speed)

Conflicts with
[Assumption-Driven Security](22-Ontology.Lexicon#lex-assumption-driven-security), [Security Theater](21-Ontology.Principles#arch-security-theater)

Referenced by
[Security by Design](21-Ontology.Principles#arch-security-by-design)

Tensions
[Threat Modeling Delivery Speed](25-Ontology.Schema#tension-delivery-speed-threat-modeling)

Violated by
security-sensitive change without threat review

Detected by
missing threat model for sensitive flow

Measured by
threat model coverage

Refactored by
Add Threat Model, Add Mitigation

Enforced by
security review gates

Before

```typescript
designFooUpload();
shipFooUpload();
```

After

```typescript
const threats = modelThreats(fooUploadFlow, [
  "spoofing",
  "tampering",
  "repudiation",
  "disclosure",
  "denial",
  "elevation",
]);
for (const threat of threats) requireMitigation(threat);
shipFooUpload();
```

### Authentication

- Kind: [mechanism](25-Ontology.Schema#kind-mechanism)
- Severity: mandatory
- Scope: user, service, API
- Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Details

Requires
[Identity Proof](22-Ontology.Lexicon#lex-identity-proof)

Reinforces
[Access Control](21-Ontology.Principles#arch-access-control)

Enables
[Identity-Aware Authorization](22-Ontology.Lexicon#lex-identity-aware-authorization)

In tension with
[User Experience](22-Ontology.Lexicon#lex-user-experience)

Conflicts with
[Anonymous Sensitive Access](22-Ontology.Lexicon#lex-anonymous-sensitive-access)

Referenced by
[CSRF Protection](21-Ontology.Principles#arch-csrf-protection), [Session Management](21-Ontology.Principles#arch-session-management)

Tensions
[Authentication User Experience](25-Ontology.Schema#tension-authentication-user-experience)

Violated by
sensitive action without identity verification

Detected by
unauthenticated protected endpoints

Measured by
auth coverage

Refactored by
Add AuthN Middleware/Provider

Enforced by
route policies, [tests](22-Ontology.Lexicon#lex-tests)

Before

```typescript
const userId = request.headers.get("X-User-ID");
return loadFooFor(userId!);
```

After

```typescript
const credential = requireHeader(request, "Authorization");
const identity = await authenticator.verify(credential);
if (!identity) throw new UnauthorizedError();
return loadFooFor(identity.subject);
```

### Authorization

- Kind: [mechanism](25-Ontology.Schema#kind-mechanism)
- Severity: mandatory
- Scope: API, domain action, data access
- Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Details

Requires
[Authenticated Principal](22-Ontology.Lexicon#lex-authenticated-principal), [Policy](22-Ontology.Lexicon#lex-policy)

Reinforces
[Least Privilege](21-Ontology.Principles#arch-least-privilege)

Enables
[Controlled Access](22-Ontology.Lexicon#lex-controlled-access)

In tension with
[Policy Complexity](22-Ontology.Lexicon#lex-policy-complexity)

Conflicts with
[Authenticated-Equals-Authorized](22-Ontology.Lexicon#lex-authenticated-equals-authorized), [Authorization Scattering](21-Ontology.Principles#arch-authorization-scattering)

Referenced by
[Proxy Pattern](21-Ontology.Principles#arch-proxy-pattern)

Tensions
[Authorization Policy Complexity](25-Ontology.Schema#tension-authorization-policy-complexity)

Violated by
missing permission check

Detected by
protected operation without authz guard

Measured by
authorization coverage

Refactored by
Add Policy Check, Centralize Authorization

Enforced by
security tests, [policy-as-code](21-Ontology.Principles#arch-policy-as-code)

Before

```typescript
const identity = authenticate(request);
return fooStore.delete(request.params.id);
```

After

```typescript
const identity = authenticate(request);
authorize(identity, "foo:delete", { fooId: request.params.id });
return fooStore.delete(request.params.id);
```

### Access Control

- Kind: [mechanism](25-Ontology.Schema#kind-mechanism)
- Severity: mandatory
- Scope: API, data, infrastructure
- Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Details

Requires
[Authorization Policy](22-Ontology.Lexicon#lex-authorization-policy)

Reinforces
[Least Privilege](21-Ontology.Principles#arch-least-privilege)

Enables
[Resource Protection](22-Ontology.Lexicon#lex-resource-protection)

In tension with
[Usability](22-Ontology.Lexicon#lex-usability)

Conflicts with
[Unrestricted Access](22-Ontology.Lexicon#lex-unrestricted-access)

Referenced by
[Centralized Configuration](21-Ontology.Principles#arch-centralized-configuration), [Least Privilege](21-Ontology.Principles#arch-least-privilege), [Authentication](21-Ontology.Principles#arch-authentication), [RBAC](21-Ontology.Principles#arch-role-based-access-control), [Session Management](21-Ontology.Principles#arch-session-management)

Tensions
[Access Control Usability](25-Ontology.Schema#tension-access-control-usability)

Violated by
broad or missing access controls

Detected by
resource endpoint lacking policy

Measured by
access control coverage

Refactored by
Add ACL/RBAC/ABAC Policy

Enforced by
policy tests

Before

```typescript
if (user.role === "admin") return fooStore.findAll();
```

After

```typescript
const decision = accessPolicy.evaluate({
  subject: user,
  action: "foo:list",
  resource: { tenantId: request.tenantId },
});
if (!decision.allowed) throw new ForbiddenError();
return fooStore.findAll(request.tenantId);
```

### RBAC

- Kind: [model](25-Ontology.Schema#kind-model)
- Severity: contextual
- Scope: user, role, resource
- Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Details

Requires
[Role Definitions](22-Ontology.Lexicon#lex-role-definitions)

Reinforces
[Access Control](21-Ontology.Principles#arch-access-control)

Enables
[Coarse-Grained Permission Management](22-Ontology.Lexicon#lex-coarse-grained-permission-management)

In tension with
[Role Explosion](22-Ontology.Lexicon#lex-role-explosion)

Conflicts with
[Ad-Hoc Permission Checks](22-Ontology.Lexicon#lex-ad-hoc-permission-checks)

Tensions
[RBAC Role Explosion](25-Ontology.Schema#tension-rbac-role-explosion)

Violated by
hardcoded user-specific access logic

Detected by
scattered role checks

Measured by
role-policy consistency

Refactored by
Centralize Role Policy

Enforced by
authorization tests

Before

```typescript
if (user.name === "Developer") allowDeleteFoo();
```

After

```typescript
const roles = new Map([
  ["foo-reader", ["foo:read"]],
  ["foo-editor", ["foo:read", "foo:write"]],
  ["foo-admin", ["foo:read", "foo:write", "foo:delete"]],
]);
authorizeRole(user.roles, "foo:delete", roles);
```

### ABAC

- Kind: [model](25-Ontology.Schema#kind-model)
- Severity: contextual
- Scope: user, resource, context
- Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Details

Requires
[Attribute Definitions](22-Ontology.Lexicon#lex-attribute-definitions), [Policy Engine](22-Ontology.Lexicon#lex-policy-engine)

Reinforces
[Fine-Grained Access Control](22-Ontology.Lexicon#lex-fine-grained-access-control)

Enables
[Context-Aware Authorization](22-Ontology.Lexicon#lex-context-aware-authorization)

In tension with
[Policy Complexity](22-Ontology.Lexicon#lex-policy-complexity)

Conflicts with
[Hardcoded Rules](22-Ontology.Lexicon#lex-hardcoded-rules)

Tensions
[ABAC Policy Complexity](25-Ontology.Schema#tension-abac-policy-complexity)

Violated by
complex access logic embedded in code

Detected by
duplicated attribute checks in handlers

Measured by
policy centralization

Refactored by
Extract Policy, Add Policy Engine

Enforced by
[policy-as-code](21-Ontology.Principles#arch-policy-as-code)

Before

```typescript
if (user.role === "editor") return updateFoo(foo);
```

After

```typescript
const decision = policy.evaluate({
  subject: { id: user.id, department: user.department },
  action: "foo:update",
  resource: { ownerId: foo.ownerId, classification: foo.classification },
  environment: { time: clock.now() },
});
if (!decision.allowed) throw new ForbiddenError();
```

### Input Validation

- Kind: [mechanism](25-Ontology.Schema#kind-mechanism)
- Severity: mandatory
- Scope: API, boundary, function
- Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Details

Requires
[Validation Rules](22-Ontology.Lexicon#lex-validation-rules), [Schema](22-Ontology.Lexicon#lex-schema)

Reinforces
[Security](22-Ontology.Lexicon#lex-security), [Correctness](21-Ontology.Principles#arch-correctness)

Enables
[Fail Fast](21-Ontology.Principles#arch-fail-fast)

In tension with
[Input Flexibility](22-Ontology.Lexicon#lex-input-flexibility)

Conflicts with
[Trusting External Input](22-Ontology.Lexicon#lex-trusting-external-input)

Referenced by
[Preconditions](21-Ontology.Principles#arch-preconditions), [Defensive Programming](21-Ontology.Principles#arch-defensive-programming), [Parameterized Queries](21-Ontology.Principles#arch-parameterized-queries)

Contracts
[Boundary Validation Over Unvalidated Input](23-Ontology.Algorithms#algo-no-unvalidated-input)

Tensions
[Input Validation Input Flexibility](25-Ontology.Schema#tension-input-flexibility-input-validation)

Violated by
raw external data entering core logic

Detected by
missing boundary validators

Measured by
validation coverage

Refactored by
Add Validator, Add Schema

Enforced by
validation middleware, [tests](22-Ontology.Lexicon#lex-tests)

Before

```typescript
const input = request.body as Foo;
fooStore.save(input);
```

After

```typescript
const input = CreateFooSchema.parse(request.body);
fooStore.save(input);
```

### Output Encoding

- Kind: [mechanism](25-Ontology.Schema#kind-mechanism)
- Severity: mandatory
- Scope: UI, API, serialization
- Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Details

Requires
[Context-Aware Encoding](22-Ontology.Lexicon#lex-context-aware-encoding)

Reinforces
[Injection Prevention](22-Ontology.Lexicon#lex-injection-prevention)

Enables
[Safe Rendering](22-Ontology.Lexicon#lex-safe-rendering)

In tension with
[Formatting Flexibility](22-Ontology.Lexicon#lex-formatting-flexibility)

Conflicts with
[Raw Output Rendering](22-Ontology.Lexicon#lex-raw-output-rendering)

Tensions
[Output Encoding Formatting Flexibility](25-Ontology.Schema#tension-formatting-flexibility-output-encoding)

Violated by
unescaped user-controlled output

Detected by
raw HTML/SQL/shell output paths

Measured by
unsafe sink count

Refactored by
Encode Output, Use Safe Templates

Enforced by
security linting

Before

```typescript
response.html(`<div>${foo.name}</div>`);
```

After

```typescript
response.html(`<div>${escapeHtml(foo.name)}</div>`);
```

### Encryption at Rest

- Kind: [mechanism](25-Ontology.Schema#kind-mechanism)
- Severity: mandatory for sensitive data
- Scope: storage, database, backups
- Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Details

Requires
[Key Management](22-Ontology.Lexicon#lex-key-management)

Reinforces
[Data Protection](22-Ontology.Lexicon#lex-data-protection)

Enables
[Confidentiality of Stored Data](22-Ontology.Lexicon#lex-confidentiality-of-stored-data)

In tension with
[Key Operations](22-Ontology.Lexicon#lex-key-operations)

Conflicts with
[Plaintext Sensitive Storage](22-Ontology.Lexicon#lex-plaintext-sensitive-storage)

Tensions
[Encryption at Rest Key Operations](25-Ontology.Schema#tension-encryption-at-rest-key-operations)

Violated by
sensitive data stored unencrypted

Detected by
storage config scan

Measured by
encrypted storage coverage

Refactored by
Enable Encryption, Add KMS

Enforced by
infrastructure policy

Before

```typescript
await disk.write("foos.json", JSON.stringify(foos));
```

After

```typescript
const ciphertext = await keyManager.encrypt(
  "foo-data-key",
  JSON.stringify(foos),
);
await disk.write("foos.enc", ciphertext);
```

### Encryption in Transit

- Kind: [mechanism](25-Ontology.Schema#kind-mechanism)
- Severity: mandatory
- Scope: network, service communication
- Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Details

Requires
[TLS/mTLS](22-Ontology.Lexicon#lex-tls-mtls)

Reinforces
[Confidentiality](22-Ontology.Lexicon#lex-confidentiality), [Integrity](22-Ontology.Lexicon#lex-integrity)

Enables
[Secure Communication](22-Ontology.Lexicon#lex-secure-communication)

In tension with
[Certificate Management](22-Ontology.Lexicon#lex-certificate-management)

Conflicts with
[Plaintext Transport](22-Ontology.Lexicon#lex-plaintext-transport)

Tensions
[Encryption in Transit Certificate Management](25-Ontology.Schema#tension-certificate-management-encryption-in-transit)

Violated by
sensitive traffic over plaintext

Detected by
HTTP/plain socket usage

Measured by
encrypted transport coverage

Refactored by
Enable TLS/mTLS

Enforced by
gateway/network policy

Before

```typescript
const client = new HttpClient("http://foo.internal");
```

After

```typescript
const client = new HttpClient("https://foo.internal", {
  tls: { minVersion: "TLSv1.3", verifyPeer: true },
});
```

### Secrets Management

- Kind: [activity](25-Ontology.Schema#kind-activity)
- Severity: mandatory
- Scope: config, deployment, runtime
- Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Details

Requires
[Secret Store](22-Ontology.Lexicon#lex-secret-store), [Rotation Policy](22-Ontology.Lexicon#lex-rotation-policy)

Reinforces
[Secure Configuration](22-Ontology.Lexicon#lex-secure-configuration)

Enables
[Safe Credential Handling](22-Ontology.Lexicon#lex-safe-credential-handling)

In tension with
[Operational Complexity](22-Ontology.Lexicon#lex-operational-complexity)

Conflicts with
[Hardcoded Secrets](22-Ontology.Lexicon#lex-hardcoded-secrets), [Secret Sprawl](21-Ontology.Principles#arch-secret-sprawl)

Contracts
[Secret Store Over Hardcoded Secrets](23-Ontology.Algorithms#algo-no-hardcoded-secrets)

Tensions
[Secrets Management Operational Complexity](25-Ontology.Schema#tension-operational-complexity-secrets-management)

Violated by
secrets in code/config files/logs

Detected by
secret scanning

Measured by
secret exposure count

Refactored by
Move to Secret Manager, Rotate Secret

Enforced by
secret scans, CI gates

Before

```typescript
const fooClient = new FooClient({ apiKey: "foo_live_abc123" });
```

After

```typescript
const apiKey = await secretStore.read("services/foo/api-key");
if (!apiKey) throw new Error("missing foo api key");
const fooClient = new FooClient({ apiKey });
```

### Privacy by Design

- Kind: [principle](25-Ontology.Schema#kind-principle)
- Severity: mandatory for systems holding personal data
- Scope: data, product, system
- Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Details

Requires
[Data Minimization](22-Ontology.Lexicon#lex-data-minimization), [Consent/Policy](22-Ontology.Lexicon#lex-consent-policy)

Reinforces
[Compliance](21-Ontology.Principles#arch-compliance), [Security](22-Ontology.Lexicon#lex-security)

Enables
[Privacy Compliance](22-Ontology.Lexicon#lex-privacy-compliance)

In tension with
[Analytics/Personalization](22-Ontology.Lexicon#lex-analytics-personalization)

Conflicts with
[Unbounded Data Collection](22-Ontology.Lexicon#lex-unbounded-data-collection), [Personal Data Oversharing](21-Ontology.Principles#arch-personal-data-oversharing)

Tensions
[Privacy by Design Analytics/Personalization](25-Ontology.Schema#tension-analytics-personalization-privacy-by-design)

Violated by
collecting or retaining unnecessary personal data

Detected by
personal-data flow without policy

Measured by
personal-data surface, retention compliance

Refactored by
Minimize Data, Add Retention/Delete Controls

Enforced by
privacy review, [policy-as-code](21-Ontology.Principles#arch-policy-as-code)

Before

```typescript
auditLog.append({ user, request, foo, headers: request.headers });
```

After

```typescript
auditLog.append({
  actorId: pseudonymize(user.id),
  action: "FOO_READ",
  fooId: foo.id,
  purpose: "support",
});
```

### Compliance

- Kind: [constraint](25-Ontology.Schema#kind-constraint)
- Severity: contextual/mandatory when regulated
- Scope: system, organization, process
- Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Details

Requires
[Controls](22-Ontology.Lexicon#lex-controls), [Evidence](22-Ontology.Lexicon#lex-evidence), [Auditability](21-Ontology.Principles#arch-auditability)

Reinforces
[Governance](21-Ontology.Principles#arch-governance), [Risk Management](21-Ontology.Principles#arch-risk-management)

Enables
[Regulatory Alignment](22-Ontology.Lexicon#lex-regulatory-alignment)

In tension with
[Delivery Speed](22-Ontology.Lexicon#lex-delivery-speed)

Conflicts with
[Uncontrolled Change](22-Ontology.Lexicon#lex-uncontrolled-change)

Referenced by
[Reproducibility](21-Ontology.Principles#arch-reproducibility), [Model Governance](21-Ontology.Principles#arch-model-governance), [Auditability](21-Ontology.Principles#arch-auditability), [Standards Compliance](21-Ontology.Principles#arch-standards-compliance), [Security by Design](21-Ontology.Principles#arch-security-by-design), [Privacy by Design](21-Ontology.Principles#arch-privacy-by-design), [Governance](21-Ontology.Principles#arch-governance), [Policy Enforcement](21-Ontology.Principles#arch-policy-enforcement), [Risk Management](21-Ontology.Principles#arch-risk-management), [Continuous Compliance](21-Ontology.Principles#arch-continuous-compliance)

Tensions
[Compliance Delivery Speed](25-Ontology.Schema#tension-compliance-delivery-speed)

Violated by
missing controls/evidence for required regulation

Detected by
compliance gap assessment

Measured by
control pass rate

Refactored by
Add Control, Add Evidence Capture

Enforced by
compliance gates

Before

```typescript
storeFooData(foo);
```

After

```typescript
const classified = classify(foo);
const controls = compliance.requirements(classified, "foo-storage");
await enforceControls(controls);
await storeFooData(foo);
```

### Governance

- Kind: [principle](25-Ontology.Schema#kind-principle)
- Severity: contextual
- Scope: organization, architecture, platform
- Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Details

Requires
[Policy](22-Ontology.Lexicon#lex-policy), [Standards](22-Ontology.Lexicon#lex-standards), [Review](22-Ontology.Lexicon#lex-review)

Reinforces
[Compliance](21-Ontology.Principles#arch-compliance), [Consistency](21-Ontology.Principles#arch-consistency)

Enables
[Controlled Evolution](22-Ontology.Lexicon#lex-controlled-evolution)

In tension with
[Team Velocity](22-Ontology.Lexicon#lex-team-velocity)

Conflicts with
[Unbounded Autonomy](22-Ontology.Lexicon#lex-unbounded-autonomy)

Referenced by
[Assessment](21-Ontology.Principles#arch-assessment), [Gap Analysis](21-Ontology.Principles#arch-gap-analysis), [Architecture Decision Records (ADR)](21-Ontology.Principles#arch-architecture-decision-records), [Architectural Consistency](21-Ontology.Principles#arch-architectural-consistency), [Versioning](21-Ontology.Principles#arch-versioning), [Control Plane](21-Ontology.Principles#arch-control-plane), [Centralized Configuration](21-Ontology.Principles#arch-centralized-configuration), [Centralized Authentication](21-Ontology.Principles#arch-centralized-authentication), [Decentralization](21-Ontology.Principles#arch-decentralization), [Autonomy](21-Ontology.Principles#arch-autonomy), [Explicit Boundaries](21-Ontology.Principles#arch-explicit-boundaries), [Explainability](21-Ontology.Principles#arch-explainability), [Infrastructure as Code](21-Ontology.Principles#arch-infrastructure-as-code), [Single Source of Truth](21-Ontology.Principles#arch-single-source-of-truth), [Compliance](21-Ontology.Principles#arch-compliance)

Tensions
[Governance Team Velocity](25-Ontology.Schema#tension-governance-team-velocity)

Violated by
unmanaged architecture divergence

Detected by
standard violations, undocumented decisions

Measured by
policy compliance

Refactored by
Add Standards, Add Review Process

Enforced by
architecture board, [policy-as-code](21-Ontology.Principles#arch-policy-as-code)

Before

```typescript
teams.defineFooApisIndependently();
```

After

```typescript
const governance = defineArchitecturePolicy({
  apiVersioning: "required",
  schemaRegistry: "required",
  ownership: "single-team",
});
architectureGate.enforce(governance);
```

### Policy Enforcement

- Kind: [mechanism](25-Ontology.Schema#kind-mechanism)
- Severity: mandatory
- Scope: code, infrastructure, runtime
- Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Details

Requires
[Defined Policy](22-Ontology.Lexicon#lex-defined-policy)

Reinforces
[Compliance](21-Ontology.Principles#arch-compliance), [Security](22-Ontology.Lexicon#lex-security)

Enables
[Automated Control](22-Ontology.Lexicon#lex-automated-control)

In tension with
[False Positives](22-Ontology.Lexicon#lex-false-positives)

Conflicts with
[Manual-Only Review](22-Ontology.Lexicon#lex-manual-only-review)

Tensions
[Policy Enforcement False Positives](25-Ontology.Schema#tension-false-positives-policy-enforcement)

Violated by
unenforced policy

Detected by
policy drift

Measured by
policy violation count

Refactored by
Codify Policy, Add Gate

Enforced by
CI/CD, runtime policy engine

Before

```typescript
if (!policyAllows(user, foo)) fooLog.record("policy violation");
return updateFoo(foo);
```

After

```typescript
if (!policyAllows(user, foo)) throw new ForbiddenError();
return updateFoo(foo);
```

### Policy as Code

- Kind: [mechanism](25-Ontology.Schema#kind-mechanism)
- Severity: recommended
- Scope: infrastructure, deployment, security
- Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Details

Requires
[Machine-Readable Policies](22-Ontology.Lexicon#lex-machine-readable-policies)

Reinforces
[Continuous Compliance](21-Ontology.Principles#arch-continuous-compliance)

Enables
[Automated Enforcement](22-Ontology.Lexicon#lex-automated-enforcement)

In tension with
[Policy Maintenance](22-Ontology.Lexicon#lex-policy-maintenance)

Conflicts with
[Document-Only Policy](22-Ontology.Lexicon#lex-document-only-policy), [Manual-Only Governance](21-Ontology.Principles#arch-manual-only-governance)

Referenced by
[Continuous Compliance](21-Ontology.Principles#arch-continuous-compliance)

Tensions
[Policy as Code Policy Maintenance](25-Ontology.Schema#tension-policy-as-code-policy-maintenance)

Violated by
manual policy checks not represented in code

Detected by
missing policy rule for known control

Measured by
automated policy coverage

Refactored by
Encode Policy, Add CI Gate

Enforced by
[policy engine](22-Ontology.Lexicon#lex-policy-engine)

Before

```typescript
document.write("Only foo-admin may delete Foo");
```

After

```typescript
const fooDeletePolicy = policy({
  action: "foo:delete",
  allow: (input) => input.subject.roles.includes("foo-admin"),
});
policyGate.enforce(fooDeletePolicy);
```

### Risk Management

- Kind: [activity](25-Ontology.Schema#kind-activity)
- Severity: contextual
- Scope: architecture, security, delivery
- Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Details

Requires
[Risk Identification](22-Ontology.Lexicon#lex-risk-identification), [Mitigation](22-Ontology.Lexicon#lex-mitigation)

Reinforces
[Compliance](21-Ontology.Principles#arch-compliance), [Security by Design](21-Ontology.Principles#arch-security-by-design)

Enables
[Priority-Based Controls](22-Ontology.Lexicon#lex-priority-based-controls)

In tension with
[Speed](22-Ontology.Lexicon#lex-speed)

Conflicts with
[Unknown/Unowned Risk](22-Ontology.Lexicon#lex-unknown-unowned-risk), [Unowned Risk](21-Ontology.Principles#arch-unowned-risk)

Referenced by
[Threat Modeling](21-Ontology.Principles#arch-threat-modeling), [Compliance](21-Ontology.Principles#arch-compliance)

Tensions
[Risk Management Speed](25-Ontology.Schema#tension-risk-management-speed)

Violated by
critical risk without owner/mitigation

Detected by
risk register gaps

Measured by
residual risk score

Refactored by
Add Mitigation, Reduce Exposure

Enforced by
review gates

Before

```typescript
shipFooFeature();
```

After

```typescript
const risk = assessRisk(fooFeature, {
  likelihood: 3,
  impact: 5,
  controls: ["rate-limit", "audit", "rollback"],
});
if (risk.residual > riskTolerance) throw new Error("risk not accepted");
shipFooFeature();
```

### Continuous Compliance

- Kind: [capability](25-Ontology.Schema#kind-capability)
- Severity: contextual
- Scope: CI/CD, infrastructure, codebase
- Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Details

Requires
[Policy as Code](21-Ontology.Principles#arch-policy-as-code), [Evidence Automation](22-Ontology.Lexicon#lex-evidence-automation)

Reinforces
[Compliance](21-Ontology.Principles#arch-compliance), [Auditability](21-Ontology.Principles#arch-auditability)

Enables
[Ongoing Assurance](22-Ontology.Lexicon#lex-ongoing-assurance)

In tension with
[Pipeline Complexity](22-Ontology.Lexicon#lex-pipeline-complexity)

Conflicts with
[Point-in-Time Audit Only](22-Ontology.Lexicon#lex-point-in-time-audit-only)

Referenced by
[Policy as Code](21-Ontology.Principles#arch-policy-as-code)

Tensions
[Continuous Compliance Pipeline Complexity](25-Ontology.Schema#tension-continuous-compliance-pipeline-complexity)

Violated by
compliance verified only manually/reactively

Detected by
missing automated compliance checks

Measured by
continuous control pass rate

Refactored by
Add Automated Evidence, Add Policy Gates

Enforced by
CI/CD controls

Before

```typescript
runComplianceAuditOncePerYear();
```

After

```typescript
pipeline.on("change", async (change) => {
  const result = await complianceScanner.evaluate(change);
  if (!result.compliant) throw new ComplianceGateError(result.violations);
});
```

### CSRF Protection

- Kind: [mechanism](25-Ontology.Schema#kind-mechanism)
- Severity: mandatory for public APIs
- Scope: service, web, security
- Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Details

Requires
[Request Origin Verification](22-Ontology.Lexicon#lex-request-origin-verification)

Reinforces
[Authentication](21-Ontology.Principles#arch-authentication), [Defense in Depth](21-Ontology.Principles#arch-defense-in-depth)

Enables
[Forged-Request Rejection](22-Ontology.Lexicon#lex-forged-request-rejection)

In tension with
[Client Complexity](22-Ontology.Lexicon#lex-client-complexity)

Conflicts with
[Ambient-Credential Trust](22-Ontology.Lexicon#lex-ambient-credential-trust)

Tensions
[CSRF Protection Client Complexity](25-Ontology.Schema#tension-client-complexity-csrf-protection)

Violated by
state-changing requests trusted on cookie presence alone

Detected by
no anti-forgery token on mutating endpoints

Measured by
unprotected state-changing endpoint count

Refactored by
Add CSRF Tokens / SameSite Enforcement

Enforced by
security review

Before

```typescript
app.post("/foo/delete", deleteFoo);
```

After

```typescript
app.post("/foo/delete", verifyCsrfToken(), requireSameSite(), deleteFoo);
```

### Parameterized Queries

- Kind: [mechanism](25-Ontology.Schema#kind-mechanism)
- Severity: mandatory
- Scope: service, database, security
- Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Details

Requires
[Query Parameter Binding](22-Ontology.Lexicon#lex-query-parameter-binding)

Reinforces
[Input Validation](21-Ontology.Principles#arch-input-validation), [Secure by Default](21-Ontology.Principles#arch-secure-by-default)

Enables
[Injection-Safe Data Access](22-Ontology.Lexicon#lex-injection-safe-data-access)

In tension with
[Dynamic Query Flexibility](22-Ontology.Lexicon#lex-dynamic-query-flexibility)

Conflicts with
[String-Concatenated SQL](22-Ontology.Lexicon#lex-string-concatenated-sql)

Tensions
[Parameterized Queries Dynamic Query Flexibility](25-Ontology.Schema#tension-dynamic-query-flexibility-parameterized-queries)

Violated by
SQL assembled by concatenating user input

Detected by
string interpolation into query text

Measured by
concatenated-query count

Refactored by
Use Parameterized Queries

Enforced by
security review

Before

```typescript
db.query(`select * from foos where id = '${id}'`);
```

After

```typescript
db.query("select * from foos where id = $1", [id]);
```

### Session Management

- Kind: [mechanism](25-Ontology.Schema#kind-mechanism)
- Severity: mandatory for sensitive systems
- Scope: service, authentication, security
- Layer: [Security Core](25-Ontology.Schema#layer-security-core)

Details

Requires
[Authentication](21-Ontology.Principles#arch-authentication)

Reinforces
[Access Control](21-Ontology.Principles#arch-access-control), [Least Privilege](21-Ontology.Principles#arch-least-privilege)

Enables
[Bounded Session Lifetime](22-Ontology.Lexicon#lex-bounded-session-lifetime), [Revocable Access](22-Ontology.Lexicon#lex-revocable-access)

In tension with
[User Convenience](22-Ontology.Lexicon#lex-user-convenience)

Conflicts with
[Immortal Client-Trusted Session](22-Ontology.Lexicon#lex-immortal-client-trusted-session)

Tensions
[Session Management User Convenience](25-Ontology.Schema#tension-session-management-user-convenience)

Violated by
client-supplied identity trusted without server-side session

Detected by
no expiry/rotation/revocation on sessions

Measured by
unbounded-session count

Refactored by
Introduce Server-Side Session Management

Enforced by
security review

Before

```typescript
res.cookie("userId", user.id);
```

After

```typescript
const session = await sessions.create(user.id, {
  ttlMs: 3_600_000,
  rotateOnAuth: true,
});
res.cookie("sid", session.id, {
  httpOnly: true,
  secure: true,
  sameSite: "strict",
});
```

## Self-Healing / Recovery / Deployment Safety

Every principle in this category is listed as a record. Each record carries its kind, its severity, the scopes it applies at and the layer it lives in, then the edge relations that join it to other records, the records that point back at it, the contracts that answer to it and the tensions it takes part in. The descriptors say how it is violated, detected, measured, repaired and enforced. Where the record carries one, an exemplar shows the shape before and after the principle is applied.

Relations diagram

The relations inside this category.

```mermaid
flowchart LR
n_self_healing_architecture["Self-Healing Architecture"]
n_autonomous_recovery["Autonomous Recovery"]
n_health_checks["Health Checks"]
n_failover["Failover"]
n_redundancy["Redundancy"]
n_replication["Replication"]
n_auto_scaling["Auto-Scaling"]
n_auto_remediation["Auto-Remediation"]
n_rollback["Rollback"]
n_blue_green_deployment["Blue-Green Deployment"]
n_canary_deployment["Canary Deployment"]
n_chaos_engineering["Chaos Engineering"]
n_graceful_shutdown["Graceful Shutdown"]
n_raid_redundancy["RAID Redundancy"]
n_self_healing_architecture --> n_health_checks
n_self_healing_architecture --> n_autonomous_recovery
n_failover --> n_redundancy
n_redundancy --> n_failover
n_replication --> n_failover
n_blue_green_deployment --> n_rollback
n_chaos_engineering --> n_self_healing_architecture
n_raid_redundancy --> n_redundancy
```

### Self-Healing Architecture

- Kind: [capability](25-Ontology.Schema#kind-capability)
- Severity: contextual
- Scope: system, infrastructure, runtime
- Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Details

Requires
[Observability](21-Ontology.Principles#arch-observability), [Health Checks](21-Ontology.Principles#arch-health-checks), [Automation](22-Ontology.Lexicon#lex-automation)

Reinforces
[Resilience](21-Ontology.Principles#arch-resilience)

Enables
[Autonomous Recovery](21-Ontology.Principles#arch-autonomous-recovery)

In tension with
[Automation Risk](22-Ontology.Lexicon#lex-automation-risk)

Conflicts with
[Manual-Only Recovery](22-Ontology.Lexicon#lex-manual-only-recovery)

Referenced by
[Chaos Engineering](21-Ontology.Principles#arch-chaos-engineering)

Tensions
[Self-Healing Architecture Automation Risk](25-Ontology.Schema#tension-automation-risk-self-healing-architecture)

Violated by
detectable failure without automated remediation

Detected by
recurring manual recovery steps

Measured by
MTTR, auto-recovery success

Refactored by
Add Health Checks, Add Restart/Remediation Policy

Enforced by
orchestration policy, runbooks

Before

```typescript
process.on("error", (error) => fooLog.record(error));
```

After

```typescript
supervisor.watch("foo-worker", {
  start: startFooWorker,
  health: fooWorkerHealth,
  restart: { maxAttempts: 5, backoffMs: 1000 },
});
```

### Autonomous Recovery

- Kind: [capability](25-Ontology.Schema#kind-capability)
- Severity: contextual
- Scope: service, infrastructure
- Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Details

Requires
[Health Signal](22-Ontology.Lexicon#lex-health-signal), [Remediation Action](22-Ontology.Lexicon#lex-remediation-action)

Reinforces
[Self-Healing](22-Ontology.Lexicon#lex-self-healing)

Enables
[Reduced Mean Time to Recovery](22-Ontology.Lexicon#lex-reduced-mean-time-to-recovery)

In tension with
[False Recovery Actions](22-Ontology.Lexicon#lex-false-recovery-actions)

Conflicts with
[Manual Intervention Dependency](22-Ontology.Lexicon#lex-manual-intervention-dependency)

Referenced by
[Self-Healing Architecture](21-Ontology.Principles#arch-self-healing-architecture)

Tensions
[Autonomous Recovery False Recovery Actions](25-Ontology.Schema#tension-autonomous-recovery-false-recovery-actions)

Violated by
known remediable failure requiring human action

Detected by
incidents resolved by repetitive manual restart/rollback

Measured by
auto-remediation success rate

Refactored by
Add Auto-Restart, Add Remediation Workflow

Enforced by
orchestration automation

Before

```typescript
if (fooProjection.failed) runbook.rebuildByHand(fooProjection);
```

After

```typescript
fooProjection.onFailure(async (checkpoint) => {
  await fooProjection.reset(checkpoint.lastValidOffset);
  await fooProjection.replay();
});
```

### Health Checks

- Kind: [mechanism](25-Ontology.Schema#kind-mechanism)
- Severity: mandatory for services
- Scope: service, deployment, runtime
- Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Details

Requires
[Observable Health Criteria](22-Ontology.Lexicon#lex-observable-health-criteria)

Reinforces
[Self-Healing](22-Ontology.Lexicon#lex-self-healing), [Load Balancing](21-Ontology.Principles#arch-load-balancing)

Enables
[Readiness/Liveness Routing](22-Ontology.Lexicon#lex-readiness-liveness-routing)

In tension with
[False Positives](22-Ontology.Lexicon#lex-false-positives)

Conflicts with
[Blind Routing](22-Ontology.Lexicon#lex-blind-routing)

Referenced by
[Service Discovery](21-Ontology.Principles#arch-service-discovery), [Load Balancing](21-Ontology.Principles#arch-load-balancing), [Self-Healing Architecture](21-Ontology.Principles#arch-self-healing-architecture)

Tensions
[Health Checks False Positives](25-Ontology.Schema#tension-false-positives-health-checks)

Violated by
traffic routed to unhealthy instance

Detected by
missing or shallow health endpoint

Measured by
health-check accuracy

Refactored by
Add Liveness/Readiness/Dependency Checks

Enforced by
deployment policy

Before

```typescript
app.get("/health", () => "ok");
```

After

```typescript
app.get("/health", async () => {
  const fooStoreOk = await fooStore.ping();
  const eventBusOk = await eventBus.ping();
  return {
    state: fooStoreOk && eventBusOk ? "ready" : "blocked",
    checks: { fooStore: fooStoreOk, eventBus: eventBusOk },
  };
});
```

### Failover

- Kind: [mechanism](25-Ontology.Schema#kind-mechanism)
- Severity: contextual
- Scope: service, infrastructure, data
- Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Details

Requires
[Redundancy](21-Ontology.Principles#arch-redundancy), [Health Detection](22-Ontology.Lexicon#lex-health-detection)

Reinforces
[Availability](22-Ontology.Lexicon#lex-availability)

Enables
[Continuity During Failure](22-Ontology.Lexicon#lex-continuity-during-failure)

In tension with
[Consistency](21-Ontology.Principles#arch-consistency)

Conflicts with
[Single Instance Dependency](22-Ontology.Lexicon#lex-single-instance-dependency)

Referenced by
[Service Discovery](21-Ontology.Principles#arch-service-discovery), [Redundancy](21-Ontology.Principles#arch-redundancy), [Replication](21-Ontology.Principles#arch-replication)

Tensions
[Failover Consistency](25-Ontology.Schema#tension-consistency-failover)

Violated by
no alternate instance/path for critical dependency

Detected by
single active dependency with no failover

Measured by
failover time, [availability](22-Ontology.Lexicon#lex-availability)

Refactored by
Add Replica, Add Failover Routing

Enforced by
disaster recovery tests

Before

```typescript
const foo = await primaryFooStore.find(id);
```

After

```typescript
const foo = await failover.read([primaryFooStore, secondaryFooStore], (store) =>
  store.find(id),
);
```

### Redundancy

- Kind: [mechanism](25-Ontology.Schema#kind-mechanism)
- Severity: contextual
- Scope: infrastructure, service, data
- Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Details

Requires
[Replication or Alternate Capacity](22-Ontology.Lexicon#lex-replication-or-alternate-capacity)

Reinforces
[Fault Tolerance](21-Ontology.Principles#arch-fault-tolerance)

Enables
[Failover](21-Ontology.Principles#arch-failover)

In tension with
[Cost](22-Ontology.Lexicon#lex-cost)

Conflicts with
[Single Point of Failure](22-Ontology.Lexicon#lex-single-point-of-failure)

Referenced by
[Fault Tolerance](21-Ontology.Principles#arch-fault-tolerance), [Failover](21-Ontology.Principles#arch-failover), [RAID Redundancy](21-Ontology.Principles#arch-raid-redundancy)

Tensions
[Redundancy Cost](25-Ontology.Schema#tension-cost-redundancy)

Violated by
critical singleton dependency

Detected by
SPOF analysis

Measured by
redundancy factor

Refactored by
Add Replica, Add Backup Path

Enforced by
[architecture review](21-Ontology.Principles#arch-architecture-review)

Before

```typescript
const fooService = deploy({ replicas: 1 });
```

After

```typescript
const fooService = deploy({
  replicas: 3,
  spreadAcross: ["zone-a", "zone-b", "zone-c"],
});
```

### Replication

- Kind: [mechanism](25-Ontology.Schema#kind-mechanism)
- Severity: contextual
- Scope: database, service, cache
- Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Details

Requires
[Consistency Policy](22-Ontology.Lexicon#lex-consistency-policy)

Reinforces
[Scalability](21-Ontology.Principles#arch-scalability), [Availability](22-Ontology.Lexicon#lex-availability)

Enables
[Read Scaling](22-Ontology.Lexicon#lex-read-scaling), [Failover](21-Ontology.Principles#arch-failover)

In tension with
[Consistency Lag](22-Ontology.Lexicon#lex-consistency-lag)

Conflicts with
[Single Copy State](22-Ontology.Lexicon#lex-single-copy-state)

Referenced by
[Read Replica](21-Ontology.Principles#arch-read-replica)

Tensions
[Replication Consistency Lag](25-Ontology.Schema#tension-consistency-lag-replication)

Violated by
unreplicated critical state

Detected by
SPOF data stores

Measured by
replication lag, replica count

Refactored by
Add Replica, Define Consistency Model

Enforced by
infrastructure policy

Before

```typescript
await primaryFooStore.save(foo);
```

After

```typescript
await replicatedFooStore.save(foo, { replicas: 3, writeQuorum: 2 });
```

### Auto-Scaling

- Kind: [capability](25-Ontology.Schema#kind-capability)
- Severity: contextual
- Scope: deployment, service, infrastructure
- Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Details

Requires
[Horizontal Scalability](22-Ontology.Lexicon#lex-horizontal-scalability), [Metrics](22-Ontology.Lexicon#lex-metrics)

Reinforces
[Elasticity](21-Ontology.Principles#arch-elasticity)

Enables
[Demand-Based Capacity](22-Ontology.Lexicon#lex-demand-based-capacity)

In tension with
[Cost/Cold Start](22-Ontology.Lexicon#lex-cost-cold-start), [Fixed Capacity](22-Ontology.Lexicon#lex-fixed-capacity)

Conflicts with
none

Referenced by
[Elasticity](21-Ontology.Principles#arch-elasticity), [Statelessness](21-Ontology.Principles#arch-statelessness)

Tensions
[Auto-Scaling Cost/Cold Start](25-Ontology.Schema#tension-auto-scaling-cost-cold-start), [Auto-Scaling Fixed Capacity](25-Ontology.Schema#tension-auto-scaling-fixed-capacity)

Violated by
manual-only scaling for variable load

Detected by
saturation under load without scale policy

Measured by
scaling latency, saturation rate

Refactored by
Add Scaling Policy, Make Service Stateless

Enforced by
infrastructure-as-code policy

Before

```typescript
deployFooWorkers({ replicas: 4 });
```

After

```typescript
deployFooWorkers({
  minReplicas: 2,
  maxReplicas: 20,
  scaleOn: { queueDepthPerWorker: 100 },
  scaleInCooldownSeconds: 300,
});
```

### Auto-Remediation

- Kind: [capability](25-Ontology.Schema#kind-capability)
- Severity: contextual
- Scope: runtime, infrastructure
- Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Details

Requires
[Detection Signal](22-Ontology.Lexicon#lex-detection-signal), [Remediation Workflow](22-Ontology.Lexicon#lex-remediation-workflow)

Reinforces
[Self-Healing](22-Ontology.Lexicon#lex-self-healing)

Enables
[Incident Reduction](22-Ontology.Lexicon#lex-incident-reduction)

In tension with
[Unsafe Automation](22-Ontology.Lexicon#lex-unsafe-automation), [Manual Remediation](22-Ontology.Lexicon#lex-manual-remediation)

Conflicts with
[Manual Runbook Dependency](21-Ontology.Principles#arch-manual-runbook-dependency)

Tensions
[Auto-Remediation Unsafe Automation](25-Ontology.Schema#tension-auto-remediation-unsafe-automation), [Auto-Remediation Manual Remediation](25-Ontology.Schema#tension-auto-remediation-manual-remediation)

Violated by
repeatable failure with no automated response

Detected by
repeated manual runbook actions

Measured by
remediation success, false action rate

Refactored by
Automate Runbook, Add Guardrails

Enforced by
operations policy

Before

```typescript
alert.on("FooDiskFull", pageOnCall);
```

After

```typescript
alert.on("FooDiskFull", async (event) => {
  await fooStorage.compact(event.volumeId);
  await fooStorage.verify(event.volumeId);
});
```

### Rollback

- Kind: [mechanism](25-Ontology.Schema#kind-mechanism)
- Severity: mandatory
- Scope: deployment, release
- Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Details

Requires
[Versioned Artifact](22-Ontology.Lexicon#lex-versioned-artifact), [Reversible Deployment](22-Ontology.Lexicon#lex-reversible-deployment)

Reinforces
[Resilience](21-Ontology.Principles#arch-resilience), [Recovery](22-Ontology.Lexicon#lex-recovery)

Enables
[Fast Failure Recovery](22-Ontology.Lexicon#lex-fast-failure-recovery)

In tension with
[Data Migration Compatibility](22-Ontology.Lexicon#lex-data-migration-compatibility)

Conflicts with
[Irreversible Deployment](22-Ontology.Lexicon#lex-irreversible-deployment), [Irreversible Migration](21-Ontology.Principles#arch-irreversible-migration)

Referenced by
[Blue-Green Deployment](21-Ontology.Principles#arch-blue-green-deployment)

Tensions
[Rollback Data Migration Compatibility](25-Ontology.Schema#tension-data-migration-compatibility-rollback)

Violated by
deployment cannot be reverted

Detected by
no rollback path

Measured by
rollback success time

Refactored by
Add Rollback Plan, Make Migration Backward-Compatible

Enforced by
release gates

Before

```typescript
deploy(fooVersion);
```

After

```typescript
const release = await deploy(fooVersion);
if (!(await release.verify())) await release.rollback(previousFooVersion);
```

### Blue-Green Deployment

- Kind: [pattern](25-Ontology.Schema#kind-pattern)
- Severity: contextual
- Scope: deployment, release
- Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Details

Requires
[Parallel Environments](22-Ontology.Lexicon#lex-parallel-environments)

Reinforces
[Rollback](21-Ontology.Principles#arch-rollback), [Availability](22-Ontology.Lexicon#lex-availability)

Enables
[Low-Risk Cutover](22-Ontology.Lexicon#lex-low-risk-cutover)

In tension with
[Infrastructure Cost](22-Ontology.Lexicon#lex-infrastructure-cost)

Conflicts with
[In-Place Mutation Only](22-Ontology.Lexicon#lex-in-place-mutation-only)

Tensions
[Blue-Green Deployment Infrastructure Cost](25-Ontology.Schema#tension-blue-green-deployment-infrastructure-cost)

Violated by
high-risk in-place production deploys

Detected by
no parallel release environment

Measured by
cutover failure rate

Refactored by
Add Blue/Green Environments

Enforced by
deployment pipeline

Before

```typescript
routeAllTraffic(deployFoo("v2"));
```

After

```typescript
const green = await deployFoo("v2");
await verify(green);
await router.switch({ from: "blue", to: "green" });
```

### Canary Deployment

- Kind: [pattern](25-Ontology.Schema#kind-pattern)
- Severity: contextual
- Scope: deployment, release
- Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Details

Requires
[Traffic Splitting](22-Ontology.Lexicon#lex-traffic-splitting), [Observability](21-Ontology.Principles#arch-observability)

Reinforces
[Progressive Delivery](22-Ontology.Lexicon#lex-progressive-delivery)

Enables
[Controlled Exposure](22-Ontology.Lexicon#lex-controlled-exposure)

In tension with
[Rollout Complexity](22-Ontology.Lexicon#lex-rollout-complexity)

Conflicts with
[Big-Bang Deployment](22-Ontology.Lexicon#lex-big-bang-deployment), [Big-Bang Release](21-Ontology.Principles#arch-big-bang-release)

Tensions
[Canary Deployment Rollout Complexity](25-Ontology.Schema#tension-canary-deployment-rollout-complexity)

Violated by
full rollout without health/error guard

Detected by
no staged traffic policy

Measured by
canary error budget, rollback trigger rate

Refactored by
Add Canary Stage, Add Automated Guardrails

Enforced by
deployment pipeline

Before

```typescript
await router.route("foo-v2", 100);
```

After

```typescript
await router.route("foo-v2", 5);
await verifyCanary({ errorRate: 0.01, latencyP95Ms: 200 });
await router.progressiveShift("foo-v2", [25, 50, 100]);
```

### Chaos Engineering

- Kind: [activity](25-Ontology.Schema#kind-activity)
- Severity: contextual
- Scope: system, resilience, operations
- Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Details

Requires
[Observability](21-Ontology.Principles#arch-observability)

Reinforces
[Self-Healing Architecture](21-Ontology.Principles#arch-self-healing-architecture), [Fault Tolerance](21-Ontology.Principles#arch-fault-tolerance)

Enables
[Empirical Resilience Verification](22-Ontology.Lexicon#lex-empirical-resilience-verification)

In tension with
[Production Risk](22-Ontology.Lexicon#lex-production-risk)

Conflicts with
[Untested Failure Assumptions](22-Ontology.Lexicon#lex-untested-failure-assumptions)

Tensions
[Chaos Engineering Production Risk](25-Ontology.Schema#tension-chaos-engineering-production-risk)

Violated by
resilience assumed but never exercised

Detected by
no fault-injection testing of recovery paths

Measured by
unverified failure-mode count

Refactored by
Introduce Controlled Fault Injection

Enforced by
resilience review

Before

```typescript
assumeFooSurvivesZoneLoss();
```

After

```typescript
chaos.experiment("foo-zone-loss", {
  inject: () => killZone("zone-a"),
  hypothesis: () => fooHealth.available(),
});
```

### Graceful Shutdown

- Kind: [mechanism](25-Ontology.Schema#kind-mechanism)
- Severity: mandatory for production systems
- Scope: service, runtime, resilience
- Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Details

Requires
[Lifecycle Signals](22-Ontology.Lexicon#lex-lifecycle-signals)

Reinforces
[Reliability](22-Ontology.Lexicon#lex-reliability), [Data Integrity](22-Ontology.Lexicon#lex-data-integrity)

Enables
[In-Flight Work Drain](22-Ontology.Lexicon#lex-in-flight-work-drain), [Connection Cleanup](22-Ontology.Lexicon#lex-connection-cleanup)

In tension with
[Shutdown Latency](22-Ontology.Lexicon#lex-shutdown-latency)

Conflicts with
[Hard Process Kill](22-Ontology.Lexicon#lex-hard-process-kill)

Tensions
[Graceful Shutdown Shutdown Latency](25-Ontology.Schema#tension-graceful-shutdown-shutdown-latency)

Violated by
processes terminated mid-request with no drain

Detected by
dropped in-flight work on deploy/restart

Measured by
requests lost per restart

Refactored by
Implement Graceful Drain on Shutdown

Enforced by
operations review

Before

```typescript
process.on("SIGTERM", () => process.exit(0));
```

After

```typescript
process.on("SIGTERM", async () => {
  server.stopAccepting();
  await fooQueue.drain();
  await server.close();
  process.exit(0);
});
```

### RAID Redundancy

- Kind: [technique](25-Ontology.Schema#kind-technique)
- Severity: mandatory for managed infrastructure
- Scope: storage, redundancy, infrastructure
- Layer: [Correctness Core](25-Ontology.Schema#layer-correctness-core)

Details

Requires
[Multiple Physical Disks](22-Ontology.Lexicon#lex-multiple-physical-disks)

Reinforces
[Redundancy](21-Ontology.Principles#arch-redundancy), [Fault Tolerance](21-Ontology.Principles#arch-fault-tolerance)

Enables
[Disk-Failure Survival](22-Ontology.Lexicon#lex-disk-failure-survival), [Parity-Based Recovery](22-Ontology.Lexicon#lex-parity-based-recovery)

In tension with
[Write Amplification](22-Ontology.Lexicon#lex-write-amplification)

Conflicts with
[Single-Disk Point of Failure](22-Ontology.Lexicon#lex-single-disk-point-of-failure)

Tensions
[RAID Redundancy Write Amplification](25-Ontology.Schema#tension-raid-redundancy-write-amplification)

Violated by
durable data written to a single disk with no physical redundancy

Detected by
total data loss when one drive fails

Measured by
tolerated simultaneous disk failures

Refactored by
Place data on a mirrored or parity RAID array (RAID 1/5/10)

Enforced by
storage architecture review

Before

```typescript
const store = new SingleDiskFooStore("/dev/sda");
```

After

```typescript
const store = new FooStore({
  volume: raidArray({
    level: 10,
    disks: ["/dev/sda", "/dev/sdb", "/dev/sdc", "/dev/sdd"],
  }),
});
```

## SOLID / Object-Oriented Design

Every principle in this category is listed as a record. Each record carries its kind, its severity, the scopes it applies at and the layer it lives in, then the edge relations that join it to other records, the records that point back at it, the contracts that answer to it and the tensions it takes part in. The descriptors say how it is violated, detected, measured, repaired and enforced. Where the record carries one, an exemplar shows the shape before and after the principle is applied.

Relations diagram

The relations inside this category.

```mermaid
flowchart LR
n_interface_segregation["Interface Segregation Principle (ISP)"]
n_dependency_inversion["Dependency Inversion Principle (DIP)"]
n_open_closed["Open/Closed Principle (OCP)"]
n_liskov_substitution["Liskov Substitution Principle (LSP)"]
n_polymorphism["Polymorphism"]
n_liskov_substitution --> n_polymorphism
n_polymorphism --> n_open_closed
```

### Interface Segregation Principle (ISP)

- Kind: [principle](25-Ontology.Schema#kind-principle)
- Severity: mandatory
- Scope: interface, service, module
- Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Details

Requires
[Role-Specific Interfaces](22-Ontology.Lexicon#lex-role-specific-interfaces)

Reinforces
[Single Responsibility Principle (SRP)](21-Ontology.Principles#arch-single-responsibility), [Low Coupling](21-Ontology.Principles#arch-low-coupling)

Enables
[Consumer-Specific Contracts](22-Ontology.Lexicon#lex-consumer-specific-contracts)

In tension with
[Interface Proliferation](22-Ontology.Lexicon#lex-interface-proliferation)

Conflicts with
[Fat Interface](22-Ontology.Lexicon#lex-fat-interface), [Repository Dump](21-Ontology.Principles#arch-repository-dump)

Tensions
[Interface Segregation Principle (ISP) Interface Proliferation](25-Ontology.Schema#tension-interface-proliferation-interface-segregation-principle-isp)

Violated by
clients depending on unused methods

Detected by
unused interface method implementations

Measured by
interface method usage ratio

Refactored by
Split Interface, Extract Role Interface

Enforced by
interface usage analysis, lint rules

Before

```typescript
interface FooWorker {
  load(id: FooId): Foo;
  save(foo: Foo): void;
  delete(id: FooId): void;
  export(): string;
}
class FooReader implements FooWorker {}
```

After

```typescript
interface FooReader {
  load(id: FooId): Foo;
}
interface FooWriter {
  save(foo: Foo): void;
}
interface FooRemover {
  delete(id: FooId): void;
}
class CachedFooReader implements FooReader {
  load(id: FooId) {
    return fooCache.get(id)!;
  }
}
```

### Dependency Inversion Principle (DIP)

- Kind: [principle](25-Ontology.Schema#kind-principle)
- Severity: mandatory
- Scope: module, component, layer
- Aliases: DIP
- Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Details

Requires
[Abstraction](21-Ontology.Principles#arch-abstraction), [Stable Interfaces](21-Ontology.Principles#arch-stable-interfaces)

Reinforces
[Low Coupling](21-Ontology.Principles#arch-low-coupling), [Clean Architecture](21-Ontology.Principles#arch-clean-architecture)

Enables
[Dependency Injection](21-Ontology.Principles#arch-dependency-injection), [Ports and Adapters](22-Ontology.Lexicon#lex-ports-and-adapters)

In tension with
[Runtime Indirection](22-Ontology.Lexicon#lex-runtime-indirection)

Conflicts with
[Concrete Dependency](22-Ontology.Lexicon#lex-concrete-dependency)

Referenced by
[Ports and Adapters Architecture](21-Ontology.Principles#arch-ports-and-adapters-architecture), [Clean Architecture](21-Ontology.Principles#arch-clean-architecture), [Interface-Based Design](21-Ontology.Principles#arch-interface-based-design), [Abstraction](21-Ontology.Principles#arch-abstraction), [Replaceability](21-Ontology.Principles#arch-replaceability), [Testability](21-Ontology.Principles#arch-testability), [Inversion of Control (IoC)](21-Ontology.Principles#arch-inversion-of-control), [Dependency Injection](21-Ontology.Principles#arch-dependency-injection), [Service Locator Pattern](21-Ontology.Principles#arch-service-locator-pattern)

Tensions
[Dependency Inversion Principle (DIP) Runtime Indirection](25-Ontology.Schema#tension-dependency-inversion-principle-dip-runtime-indirection)

Violated by
domain importing infrastructure

Detected by
dependency direction violations

Measured by
inward dependency ratio

Refactored by
Extract Interface, Introduce Port, Inject Dependency

Enforced by
dependency graph rules, architecture tests

Before

```typescript
class FooService {
  private readonly store = new SqlFooStore();
  save(foo: Foo) {
    return this.store.save(foo);
  }
}
```

After

```typescript
interface FooStore {
  save(foo: Foo): Promise<void>;
}
class FooService {
  constructor(private readonly store: FooStore) {}
  save(foo: Foo) {
    return this.store.save(foo);
  }
}
```

### Open/Closed Principle (OCP)

- Kind: [principle](25-Ontology.Schema#kind-principle)
- Severity: recommended
- Scope: class, module, component
- Aliases: OCP
- Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Details

Requires
[Abstraction](21-Ontology.Principles#arch-abstraction), [Extension Points](21-Ontology.Principles#arch-extension-points)

Reinforces
[Plugin Architecture](21-Ontology.Principles#arch-plugin-architecture), [Strategy Pattern](21-Ontology.Principles#arch-strategy-pattern)

Enables
[Feature Extension without Modification](22-Ontology.Lexicon#lex-feature-extension-without-modification)

In tension with
[Simplicity](22-Ontology.Lexicon#lex-simplicity)

Conflicts with
[Switch-Based Extension](22-Ontology.Lexicon#lex-switch-based-extension)

Referenced by
[Strategy Pattern](21-Ontology.Principles#arch-strategy-pattern), [Command Pattern](21-Ontology.Principles#arch-command-pattern), [State Pattern](21-Ontology.Principles#arch-state-pattern), [Chain of Responsibility Pattern](21-Ontology.Principles#arch-chain-of-responsibility-pattern), [Visitor Pattern](21-Ontology.Principles#arch-visitor-pattern), [Factory Pattern](21-Ontology.Principles#arch-factory-pattern), [Factory Method Pattern](21-Ontology.Principles#arch-factory-method-pattern), [Plugin Architecture](21-Ontology.Principles#arch-plugin-architecture), [Extension Points](21-Ontology.Principles#arch-extension-points), [Dynamic Dispatch](21-Ontology.Principles#arch-dynamic-dispatch), [Runtime Extensibility](21-Ontology.Principles#arch-runtime-extensibility), [Polymorphism](21-Ontology.Principles#arch-polymorphism), [Decorator Pattern](21-Ontology.Principles#arch-decorator-pattern), [Composite Pattern](21-Ontology.Principles#arch-composite-pattern)

Tensions
[Open/Closed Principle (OCP) Simplicity](25-Ontology.Schema#tension-open-closed-principle-ocp-simplicity)

Violated by
repeated modification of stable core for variants

Detected by
growing conditionals, repeated edits to central classes

Measured by
modification frequency of core modules

Refactored by
Extract Strategy, Add Extension Point, Introduce Plugin

Enforced by
extension policies, change analysis

Before

```typescript
function priceFoo(kind: string, value: number) {
  if (kind === "foo") return value;
  if (kind === "bar") return value * 2;
  throw new Error("unknown kind");
}
```

After

```typescript
interface FooPricing {
  price(value: number): number;
}
const registry = new Map<string, FooPricing>();
export function registerPricing(kind: string, pricing: FooPricing) {
  registry.set(kind, pricing);
}
export function priceFoo(kind: string, value: number) {
  const pricing = registry.get(kind);
  if (!pricing) throw new Error(`unknown kind ${kind}`);
  return pricing.price(value);
}
registerPricing("bar", { price: (value) => value * 2 });
```

### Liskov Substitution Principle (LSP)

- Kind: [principle](25-Ontology.Schema#kind-principle)
- Severity: mandatory
- Scope: class, interface, type hierarchy
- Aliases: LSP
- Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Details

Requires
[Contract Preservation](22-Ontology.Lexicon#lex-contract-preservation), [Preconditions](21-Ontology.Principles#arch-preconditions), [Postconditions](21-Ontology.Principles#arch-postconditions), [Invariants](21-Ontology.Principles#arch-invariants)

Reinforces
[Polymorphism](21-Ontology.Principles#arch-polymorphism), [Type Safety](21-Ontology.Principles#arch-type-safety)

Enables
[Safe Substitution](22-Ontology.Lexicon#lex-safe-substitution), [Substitutability](22-Ontology.Lexicon#lex-substitutability)

In tension with
[Narrow Specialized Behavior](22-Ontology.Lexicon#lex-narrow-specialized-behavior)

Conflicts with
[Broken Inheritance](22-Ontology.Lexicon#lex-broken-inheritance), [Incompatible Override](22-Ontology.Lexicon#lex-incompatible-override)

Referenced by
[Design by Contract](21-Ontology.Principles#arch-design-by-contract)

Tensions
[Liskov Substitution Principle (LSP) Narrow Specialized Behavior](25-Ontology.Schema#tension-liskov-substitution-principle-lsp-narrow-specialized-behavior)

Violated by
subclass weakening postconditions or strengthening preconditions

Detected by
overridden method contract divergence

Measured by
contract test pass rate across subtypes

Refactored by
Replace Inheritance, Extract Interface, Split Hierarchy

Enforced by
contract tests, type tests

Before

```typescript
class FooStore {
  save(foo: Foo): Promise<Receipt> {
    return persist(foo);
  }
}
class ReadOnlyFooStore extends FooStore {
  save(): Promise<Receipt> {
    throw new Error("not supported");
  }
}
```

After

```typescript
class FooStore {
  save(foo: Foo): Promise<Receipt> {
    return persist(foo);
  }
}
class AuditedFooStore extends FooStore {
  async save(foo: Foo): Promise<Receipt> {
    const receipt = await super.save(foo);
    audit.record(receipt);
    return receipt;
  }
}
```

### Polymorphism

- Kind: [mechanism](25-Ontology.Schema#kind-mechanism)
- Severity: recommended
- Scope: class, interface, runtime
- Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Details

Requires
[Abstraction](21-Ontology.Principles#arch-abstraction), [Substitutability](22-Ontology.Lexicon#lex-substitutability)

Reinforces
[Open/Closed Principle (OCP)](21-Ontology.Principles#arch-open-closed), [Strategy Pattern](21-Ontology.Principles#arch-strategy-pattern)

Enables
[Dynamic Dispatch](21-Ontology.Principles#arch-dynamic-dispatch), [Interchangeability](21-Ontology.Principles#arch-interchangeability)

In tension with
[Traceability](21-Ontology.Principles#arch-traceability)

Conflicts with
[Type Switching](22-Ontology.Lexicon#lex-type-switching)

Referenced by
[Strategy Pattern](21-Ontology.Principles#arch-strategy-pattern), [State Pattern](21-Ontology.Principles#arch-state-pattern), [Null Object Pattern](21-Ontology.Principles#arch-null-object-pattern), [Abstraction](21-Ontology.Principles#arch-abstraction), [Interchangeability](21-Ontology.Principles#arch-interchangeability), [Dynamic Binding](21-Ontology.Principles#arch-dynamic-binding), [Dynamic Dispatch](21-Ontology.Principles#arch-dynamic-dispatch), [Liskov Substitution Principle (LSP)](21-Ontology.Principles#arch-liskov-substitution)

Tensions
[Polymorphism Traceability](25-Ontology.Schema#tension-polymorphism-traceability)

Violated by
instanceof/switch dispatch over types

Detected by
conditional type checks, duplicated branching

Measured by
polymorphic dispatch ratio

Refactored by
[Replace Conditional with Polymorphism](22-Ontology.Lexicon#lex-replace-conditional-with-polymorphism)

Enforced by
[code review](21-Ontology.Principles#arch-code-review), static analysis rules

Before

```typescript
function renderFoo(kind: string, foo: Foo) {
  if (kind === "text") return foo.name;
  if (kind === "json") return JSON.stringify(foo);
  throw new Error("unknown renderer");
}
```

After

```typescript
interface FooRenderer {
  render(foo: Foo): string;
}
class TextFooRenderer implements FooRenderer {
  render(foo: Foo) {
    return foo.name;
  }
}
class JsonFooRenderer implements FooRenderer {
  render(foo: Foo) {
    return JSON.stringify(foo);
  }
}
function renderFoo(renderer: FooRenderer, foo: Foo) {
  return renderer.render(foo);
}
```

## Streaming / Pipeline / Dataflow Processing

Every principle in this category is listed as a record. Each record carries its kind, its severity, the scopes it applies at and the layer it lives in, then the edge relations that join it to other records, the records that point back at it, the contracts that answer to it and the tensions it takes part in. The descriptors say how it is violated, detected, measured, repaired and enforced. Where the record carries one, an exemplar shows the shape before and after the principle is applied.

Relations diagram

The relations inside this category.

```mermaid
flowchart LR
n_streaming_architecture["Streaming Architecture"]
n_single_pass_processing["Single-Pass Processing"]
n_pipeline_architecture["Pipeline Architecture"]
n_lazy_evaluation["Lazy Evaluation"]
n_sequential_access["Sequential Access"]
n_forward_only_processing["Forward-Only Processing"]
n_dataflow_architecture["Dataflow Architecture"]
n_stateless_processing["Stateless Processing"]
n_windowing["Windowing"]
n_fan_out_fan_in["Fan-out/Fan-in"]
n_batch_vs_stream["Batch-vs-Stream"]
n_streaming_architecture --> n_single_pass_processing
n_forward_only_processing --> n_single_pass_processing
n_dataflow_architecture --> n_pipeline_architecture
n_windowing --> n_streaming_architecture
```

### Streaming Architecture

- Kind: [style](25-Ontology.Schema#kind-style)
- Severity: contextual
- Scope: data processing, integration
- Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Details

Requires
[Event Stream](21-Ontology.Principles#arch-event-stream), [Backpressure](21-Ontology.Principles#arch-backpressure)

Reinforces
[Single-Pass Processing](21-Ontology.Principles#arch-single-pass-processing)

Enables
[Continuous Processing](22-Ontology.Lexicon#lex-continuous-processing)

In tension with
[Ordering/State](22-Ontology.Lexicon#lex-ordering-state), [Batch-Only Processing](22-Ontology.Lexicon#lex-batch-only-processing)

Conflicts with
none

Referenced by
[Event Stream](21-Ontology.Principles#arch-event-stream), [Windowing](21-Ontology.Principles#arch-windowing)

Tensions
[Streaming Architecture Ordering/State](25-Ontology.Schema#tension-ordering-state-streaming-architecture), [Streaming Architecture Batch-Only Processing](25-Ontology.Schema#tension-batch-only-processing-streaming-architecture)

Violated by
materializing unbounded streams

Detected by
unbounded collection over stream source

Measured by
lag, [throughput](21-Ontology.Principles#arch-throughput), memory usage

Refactored by
Use Stream Processor, Add Backpressure

Enforced by
load/memory tests

Before

```typescript
const foos = await source.readAll();
const results = foos.map(transformFoo);
await sink.writeAll(results);
```

After

```typescript
for await (const foo of source.stream()) {
  await sink.write(transformFoo(foo));
}
```

### Single-Pass Processing

- Kind: [principle](25-Ontology.Schema#kind-principle)
- Severity: contextual
- Scope: algorithm, stream, parser
- Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Details

Requires
[Forward-Only State Model](22-Ontology.Lexicon#lex-forward-only-state-model)

Reinforces
[Memory Efficiency](21-Ontology.Principles#arch-memory-efficiency)

Enables
[Large Input Handling](22-Ontology.Lexicon#lex-large-input-handling)

In tension with
[Global Optimization](22-Ontology.Lexicon#lex-global-optimization), [Multi-Pass Full Materialization](22-Ontology.Lexicon#lex-multi-pass-full-materialization)

Conflicts with
none

Referenced by
[Streaming Architecture](21-Ontology.Principles#arch-streaming-architecture), [Forward-Only Processing](21-Ontology.Principles#arch-forward-only-processing)

Tensions
[Single-Pass Processing Global Optimization](25-Ontology.Schema#tension-global-optimization-single-pass-processing), [Single-Pass Processing Multi-Pass Full Materialization](25-Ontology.Schema#tension-multi-pass-full-materialization-single-pass-processing)

Violated by
repeated scans over large data where avoidable

Detected by
multiple loops/materializations over same large input

Measured by
pass count, memory use

Refactored by
Fuse Passes, Use Iterator/Accumulator

Enforced by
performance review

Before

```typescript
const names = foos.map((foo) => foo.name);
const active = foos.filter((foo) => foo.active);
const total = foos.reduce((sum, foo) => sum + foo.count, 0);
```

After

```typescript
const names: string[] = [];
const active: Foo[] = [];
let total = 0;
for (const foo of foos) {
  names.push(foo.name);
  if (foo.active) active.push(foo);
  total += foo.count;
}
```

### Pipeline Architecture

- Kind: [pattern](25-Ontology.Schema#kind-pattern)
- Severity: recommended
- Scope: processing, dataflow, build
- Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Details

Requires
[Stage Contracts](22-Ontology.Lexicon#lex-stage-contracts)

Reinforces
[Composability](21-Ontology.Principles#arch-composability), [Streaming](22-Ontology.Lexicon#lex-streaming)

Enables
[Stepwise Transformation](22-Ontology.Lexicon#lex-stepwise-transformation)

In tension with
[Error Propagation/Debugging](22-Ontology.Lexicon#lex-error-propagation-debugging)

Conflicts with
[Monolithic Processing Function](22-Ontology.Lexicon#lex-monolithic-processing-function)

Referenced by
[Composability](21-Ontology.Principles#arch-composability), [Dataflow Architecture](21-Ontology.Principles#arch-dataflow-architecture)

Tensions
[Pipeline Architecture Error Propagation/Debugging](25-Ontology.Schema#tension-error-propagation-debugging-pipeline-architecture)

Violated by
one large processor handling all stages

Detected by
long procedural transformation chain

Measured by
stage cohesion, stage contract coverage

Refactored by
Split into Stages, Define Stage Contracts

Enforced by
pipeline tests

Before

```typescript
function processFoo(raw: string) {
  const parsed = JSON.parse(raw);
  const validated = validateFoo(parsed);
  const normalized = normalizeFoo(validated);
  return saveFoo(normalized);
}
```

After

```typescript
const fooPipeline = pipeline(
  parseJson,
  validateWith(FooSchema),
  normalizeFoo,
  saveFoo,
);
fooPipeline.run(raw);
```

### Lazy Evaluation

- Kind: [approach](25-Ontology.Schema#kind-approach)
- Severity: contextual
- Scope: computation, collection, stream
- Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Details

Requires
[Deferred Execution Semantics](22-Ontology.Lexicon#lex-deferred-execution-semantics)

Reinforces
[Memory Efficiency](21-Ontology.Principles#arch-memory-efficiency)

Enables
[Avoiding Unneeded Work](22-Ontology.Lexicon#lex-avoiding-unneeded-work)

In tension with
[Debuggability/Resource Lifetime](22-Ontology.Lexicon#lex-debuggability-resource-lifetime), [Eager Full Materialization](22-Ontology.Lexicon#lex-eager-full-materialization)

Conflicts with
none

Tensions
[Lazy Evaluation Debuggability/Resource Lifetime](25-Ontology.Schema#tension-debuggability-resource-lifetime-lazy-evaluation), [Lazy Evaluation Eager Full Materialization](25-Ontology.Schema#tension-eager-full-materialization-lazy-evaluation)

Violated by
computing/materializing unused results

Detected by
eager loading of large unused data

Measured by
avoided work, memory reduction

Refactored by
Use Iterator/Generator, Defer Computation

Enforced by
performance tests

Before

```typescript
const normalized = millionFoos.map(normalizeFoo);
const active = normalized.filter((foo) => foo.active);
const firstTen = active.slice(0, 10);
```

After

```typescript
const firstTen = sequence(millionFoos)
  .map(normalizeFoo)
  .filter((foo) => foo.active)
  .take(10)
  .toArray();
```

### Sequential Access

- Kind: [pattern](25-Ontology.Schema#kind-pattern)
- Severity: contextual
- Scope: file, stream, iterator
- Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Details

Requires
[Ordered Read Model](22-Ontology.Lexicon#lex-ordered-read-model)

Reinforces
[Memory Efficiency](21-Ontology.Principles#arch-memory-efficiency)

Enables
[Large Data Processing](22-Ontology.Lexicon#lex-large-data-processing)

In tension with
[Lookup Performance](22-Ontology.Lexicon#lex-lookup-performance), [Random Access Requirement](22-Ontology.Lexicon#lex-random-access-requirement)

Conflicts with
none

Tensions
[Sequential Access Lookup Performance](25-Ontology.Schema#tension-lookup-performance-sequential-access), [Sequential Access Random Access Requirement](25-Ontology.Schema#tension-random-access-requirement-sequential-access)

Violated by
random access over stream-only source

Detected by
seek/index assumptions on sequential source

Measured by
access pattern cost

Refactored by
Use Buffer/Index or Stream Sequentially

Enforced by
performance tests

Before

```typescript
for (const id of fooIds) await fooStore.randomRead(id);
```

After

```typescript
for await (const foo of fooStore.scan({ orderBy: "id" })) {
  processFoo(foo);
}
```

### Forward-Only Processing

- Kind: [constraint](25-Ontology.Schema#kind-constraint)
- Severity: contextual
- Scope: stream, parser, iterator
- Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Details

Requires
[No Backtracking Requirement](22-Ontology.Lexicon#lex-no-backtracking-requirement)

Reinforces
[Single-Pass Processing](21-Ontology.Principles#arch-single-pass-processing)

Enables
[Streaming Parsers](22-Ontology.Lexicon#lex-streaming-parsers)

In tension with
[Complex Grammar/Global State](22-Ontology.Lexicon#lex-complex-grammar-global-state), [Backtracking Algorithm](22-Ontology.Lexicon#lex-backtracking-algorithm)

Conflicts with
none

Tensions
[Forward-Only Processing Complex Grammar/Global State](25-Ontology.Schema#tension-complex-grammar-global-state-forward-only-processing), [Forward-Only Processing Backtracking Algorithm](25-Ontology.Schema#tension-backtracking-algorithm-forward-only-processing)

Violated by
requiring prior/future full data in stream path

Detected by
buffering full stream to look back

Measured by
buffer size, pass count

Refactored by
Add Rolling State, Redesign Parser

Enforced by
memory tests

Before

```typescript
const cursor = fooStream.cursor();
cursor.next();
cursor.previous();
cursor.seek(0);
```

After

```typescript
for await (const foo of fooStream) {
  await processFoo(foo);
}
```

### Dataflow Architecture

- Kind: [style](25-Ontology.Schema#kind-style)
- Severity: contextual
- Scope: processing, workflow, stream
- Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Details

Requires
[Data Dependencies](22-Ontology.Lexicon#lex-data-dependencies), [Stages](22-Ontology.Lexicon#lex-stages)

Reinforces
[Pipeline Architecture](21-Ontology.Principles#arch-pipeline-architecture)

Enables
[Parallel/Stream Processing](22-Ontology.Lexicon#lex-parallel-stream-processing)

In tension with
[State Coordination](22-Ontology.Lexicon#lex-state-coordination)

Conflicts with
[Control-Flow-Centric Monolith](22-Ontology.Lexicon#lex-control-flow-centric-monolith)

Tensions
[Dataflow Architecture State Coordination](25-Ontology.Schema#tension-dataflow-architecture-state-coordination)

Violated by
hidden data dependencies between stages

Detected by
implicit shared state in pipeline

Measured by
data dependency clarity

Refactored by
Make Data Edges Explicit, Split Stages

Enforced by
pipeline contracts

Before

```typescript
controller.runFoo();
controller.runBar();
controller.runBaz();
```

After

```typescript
const graph = dataflow()
  .source("foo", fooSource)
  .map("bar", "foo", toBar)
  .map("baz", "bar", toBaz)
  .sink("output", "baz", bazSink);
await graph.run();
```

### Stateless Processing

- Kind: [principle](25-Ontology.Schema#kind-principle)
- Severity: recommended
- Scope: function, stream processor, service
- Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Details

Requires
[Explicit Inputs](22-Ontology.Lexicon#lex-explicit-inputs), [No Hidden State](22-Ontology.Lexicon#lex-no-hidden-state)

Reinforces
[Scalability](21-Ontology.Principles#arch-scalability), [Testability](21-Ontology.Principles#arch-testability)

Enables
[Parallel Processing](22-Ontology.Lexicon#lex-parallel-processing)

In tension with
[Stateful Business Rules](22-Ontology.Lexicon#lex-stateful-business-rules)

Conflicts with
[Stateful Hidden Accumulation](22-Ontology.Lexicon#lex-stateful-hidden-accumulation)

Tensions
[Stateless Processing Stateful Business Rules](25-Ontology.Schema#tension-stateful-business-rules-stateless-processing)

Violated by
hidden mutable state in processor

Detected by
mutable state across records/requests

Measured by
stateful operator count

Refactored by
Externalize State, Pass State Explicitly

Enforced by
[code review](21-Ontology.Principles#arch-code-review), [tests](22-Ontology.Lexicon#lex-tests)

Before

```typescript
class FooProcessor {
  private previous?: Foo;
  process(foo: Foo) {
    const result = merge(this.previous, foo);
    this.previous = foo;
    return result;
  }
}
```

After

```typescript
function processFoo(foo: Foo, context: Readonly<FooContext>): FooResult {
  return deriveFooResult(foo, context);
}
```

### Windowing

- Kind: [mechanism](25-Ontology.Schema#kind-mechanism)
- Severity: contextual
- Scope: data processing, streaming, aggregation
- Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Details

Requires
[Event Time](22-Ontology.Lexicon#lex-event-time)

Reinforces
[Streaming Architecture](21-Ontology.Principles#arch-streaming-architecture), [Bounded State](22-Ontology.Lexicon#lex-bounded-state)

Enables
[Bounded Aggregation over Unbounded Streams](22-Ontology.Lexicon#lex-bounded-aggregation-over-unbounded-streams)

In tension with
[Late-Data Handling](22-Ontology.Lexicon#lex-late-data-handling)

Conflicts with
[Unbounded Accumulation](22-Ontology.Lexicon#lex-unbounded-accumulation)

Tensions
[Windowing Late-Data Handling](25-Ontology.Schema#tension-late-data-handling-windowing)

Violated by
aggregating an unbounded stream into ever-growing state

Detected by
unbounded accumulator over a stream

Measured by
aggregation state growth rate

Refactored by
Aggregate over Windows

Enforced by
streaming design review

Before

```typescript
const total = allFooEvents.reduce((sum, event) => sum + event.value, 0);
```

After

```typescript
for await (const window of fooStream.tumbling({ seconds: 60 })) {
  emit(
    window.start,
    window.events.reduce((sum, event) => sum + event.value, 0),
  );
}
```

### Fan-out/Fan-in

- Kind: [pattern](25-Ontology.Schema#kind-pattern)
- Severity: contextual
- Scope: data processing, parallelism, pipeline
- Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Details

Requires
[Independent Work Units](22-Ontology.Lexicon#lex-independent-work-units)

Reinforces
[Parallelism](21-Ontology.Principles#arch-parallelism), [Throughput](21-Ontology.Principles#arch-throughput)

Enables
[Parallel Branch Processing](22-Ontology.Lexicon#lex-parallel-branch-processing), [Result Aggregation](22-Ontology.Lexicon#lex-result-aggregation)

In tension with
[Coordination Overhead](22-Ontology.Lexicon#lex-coordination-overhead), [Serial Item Processing](22-Ontology.Lexicon#lex-serial-item-processing)

Conflicts with
none

Tensions
[Fan-out/Fan-in Coordination Overhead](25-Ontology.Schema#tension-coordination-overhead-fan-out-fan-in), [Fan-out/Fan-in Serial Item Processing](25-Ontology.Schema#tension-fan-out-fan-in-serial-item-processing)

Violated by
independent items processed strictly one at a time

Detected by
serial loop over parallelizable work

Measured by
parallelism utilization

Refactored by
Fan Out Work, Fan In Results

Enforced by
pipeline design review

Before

```typescript
const report = await buildFullFooReport(foos);
```

After

```typescript
const partials = await fanOut(partition(foos), buildPartialFooReport);
const report = fanIn(partials, mergeFooReports);
```

### Batch-vs-Stream

- Kind: [approach](25-Ontology.Schema#kind-approach)
- Severity: contextual
- Scope: data processing, latency, architecture
- Layer: [Execution Core](25-Ontology.Schema#layer-execution-core)

Details

Requires
[Latency Requirement Clarity](22-Ontology.Lexicon#lex-latency-requirement-clarity)

Reinforces
[Fitness for Purpose](22-Ontology.Lexicon#lex-fitness-for-purpose)

Enables
[Latency-Appropriate Processing Model](22-Ontology.Lexicon#lex-latency-appropriate-processing-model)

In tension with
[Operational Duplication](22-Ontology.Lexicon#lex-operational-duplication)

Conflicts with
[One-Size-Fits-All Processing](22-Ontology.Lexicon#lex-one-size-fits-all-processing)

Tensions
[Batch-vs-Stream Operational Duplication](25-Ontology.Schema#tension-batch-vs-stream-operational-duplication)

Violated by
low-latency needs served by periodic batch jobs

Detected by
batch cadence mismatched to freshness requirements

Measured by
data-freshness lag vs requirement

Refactored by
Choose Batch or Stream by Latency Need

Enforced by
data architecture review

Before

```typescript
schedule.daily(() => reprocessAllFoos());
```

After

```typescript
fooStream.subscribe((foo) => processFoo(foo));
```

## Structural Patterns

Every principle in this category is listed as a record. Each record carries its kind, its severity, the scopes it applies at and the layer it lives in, then the edge relations that join it to other records, the records that point back at it, the contracts that answer to it and the tensions it takes part in. The descriptors say how it is violated, detected, measured, repaired and enforced. Where the record carries one, an exemplar shows the shape before and after the principle is applied.

Relations diagram

The relations inside this category.

```mermaid
flowchart LR
n_adapter_pattern["Adapter Pattern"]
n_facade_pattern["Facade Pattern"]
n_proxy_pattern["Proxy Pattern"]
n_bridge_pattern["Bridge Pattern"]
n_decorator_pattern["Decorator Pattern"]
n_composite_pattern["Composite Pattern"]
n_flyweight_pattern["Flyweight Pattern"]
```

### Adapter Pattern

- Kind: [pattern](25-Ontology.Schema#kind-pattern)
- Severity: mandatory
- Scope: integration, boundary
- Layer: [Design Patterns Core](25-Ontology.Schema#layer-design-patterns-core)

Details

Requires
[Incompatible Interfaces](22-Ontology.Lexicon#lex-incompatible-interfaces)

Reinforces
[Anti-Corruption Layer](21-Ontology.Principles#arch-anti-corruption-layer), [Replaceability](21-Ontology.Principles#arch-replaceability)

Enables
[Interoperability](21-Ontology.Principles#arch-interoperability)

In tension with
[Mapping Overhead](22-Ontology.Lexicon#lex-mapping-overhead)

Conflicts with
[Direct External Coupling](22-Ontology.Lexicon#lex-direct-external-coupling)

Referenced by
[Interface-Based Design](21-Ontology.Principles#arch-interface-based-design)

Tensions
[Adapter Pattern Mapping Overhead](25-Ontology.Schema#tension-adapter-pattern-mapping-overhead)

Violated by
foreign model leaking into core

Detected by
external SDK types in domain/application

Measured by
external leakage count

Refactored by
Add Adapter, Add Translator

Enforced by
boundary import rules

Before

```typescript
function saveFoo(foo: Foo) {
  return legacyClient.put(foo.id, foo.name, foo.count);
}
```

After

```typescript
class LegacyFooAdapter implements FooStore {
  constructor(private readonly client: LegacyClient) {}
  save(foo: Foo) {
    return this.client.put(foo.id, foo.name, foo.count);
  }
}
```

### Facade Pattern

- Kind: [pattern](25-Ontology.Schema#kind-pattern)
- Severity: recommended
- Scope: module, subsystem, API
- Layer: [Design Patterns Core](25-Ontology.Schema#layer-design-patterns-core)

Details

Requires
[Subsystem Complexity](22-Ontology.Lexicon#lex-subsystem-complexity)

Reinforces
[Encapsulation](21-Ontology.Principles#arch-encapsulation), [Information Hiding](21-Ontology.Principles#arch-information-hiding)

Enables
[Simplified Access](22-Ontology.Lexicon#lex-simplified-access)

In tension with
[Over-Centralization](22-Ontology.Lexicon#lex-over-centralization)

Conflicts with
[Leaky Subsystem API](22-Ontology.Lexicon#lex-leaky-subsystem-api)

Tensions
[Facade Pattern Over-Centralization](25-Ontology.Schema#tension-facade-pattern-over-centralization)

Violated by
consumers depending on many subsystem internals

Detected by
broad dependency surface to subsystem

Measured by
consumer dependency count

Refactored by
Introduce Facade

Enforced by
API boundary rules

Before

```typescript
const foo = fooValidator.validate(fooParser.parse(raw));
await fooStore.save(foo);
await fooEvents.publish(foo);
```

After

```typescript
class FooFacade {
  async create(raw: string) {
    const foo = fooValidator.validate(fooParser.parse(raw));
    await fooStore.save(foo);
    await fooEvents.publish(foo);
  }
}
```

### Proxy Pattern

- Kind: [pattern](25-Ontology.Schema#kind-pattern)
- Severity: contextual
- Scope: access control, remote access, lazy loading
- Layer: [Design Patterns Core](25-Ontology.Schema#layer-design-patterns-core)

Details

Requires
[Controlled Access](22-Ontology.Lexicon#lex-controlled-access)

Reinforces
[Encapsulation](21-Ontology.Principles#arch-encapsulation), [Security](22-Ontology.Lexicon#lex-security)

Enables
[Lazy Load](22-Ontology.Lexicon#lex-lazy-load), [Authorization](21-Ontology.Principles#arch-authorization), [Remote Stub](22-Ontology.Lexicon#lex-remote-stub)

In tension with
[Transparency / Debugging](22-Ontology.Lexicon#lex-transparency-debugging)

Conflicts with
[Direct Access](22-Ontology.Lexicon#lex-direct-access)

Tensions
[Proxy Pattern Transparency / Debugging](25-Ontology.Schema#tension-proxy-pattern-transparency-debugging)

Violated by
uncontrolled direct resource access

Detected by
bypassed access wrapper

Measured by
proxy bypass count

Refactored by
Introduce Proxy

Enforced by
access rules

Before

```typescript
function loadFoo(id: FooId) {
  return remoteFooStore.find(id);
}
```

After

```typescript
class CachingFooStoreProxy implements FooStore {
  constructor(private readonly target: FooStore) {}
  async find(id: FooId) {
    const cached = fooCache.get(id);
    if (cached) return cached;
    const foo = await this.target.find(id);
    fooCache.set(id, foo);
    return foo;
  }
}
```

### Bridge Pattern

- Kind: [pattern](25-Ontology.Schema#kind-pattern)
- Severity: contextual
- Scope: abstraction, implementation variation
- Layer: [Design Patterns Core](25-Ontology.Schema#layer-design-patterns-core)

Details

Requires
[Independent Variation Axes](22-Ontology.Lexicon#lex-independent-variation-axes)

Reinforces
[Composition Over Inheritance](21-Ontology.Principles#arch-composition-over-inheritance)

Enables
[Implementation Swap](22-Ontology.Lexicon#lex-implementation-swap)

In tension with
[Indirection](22-Ontology.Lexicon#lex-indirection)

Conflicts with
[Cartesian Inheritance Explosion](22-Ontology.Lexicon#lex-cartesian-inheritance-explosion)

Tensions
[Bridge Pattern Indirection](25-Ontology.Schema#tension-bridge-pattern-indirection)

Violated by
subclass explosion for combinations

Detected by
parallel hierarchies / deep variant classes

Measured by
variant class count

Refactored by
Introduce Bridge

Enforced by
[design review](21-Ontology.Principles#arch-design-review)

Before

```typescript
class SqlJsonFooExporter {}
class SqlCsvFooExporter {}
class MemoryJsonFooExporter {}
class MemoryCsvFooExporter {}
```

After

```typescript
interface FooSource {
  read(): Promise<readonly Foo[]>;
}
interface FooFormat {
  encode(foos: readonly Foo[]): string;
}
class FooExporter {
  constructor(
    private readonly source: FooSource,
    private readonly format: FooFormat,
  ) {}
  async export() {
    return this.format.encode(await this.source.read());
  }
}
```

### Decorator Pattern

- Kind: [pattern](25-Ontology.Schema#kind-pattern)
- Severity: contextual
- Scope: behavior composition
- Layer: [Design Patterns Core](25-Ontology.Schema#layer-design-patterns-core)

Details

Requires
[Common Interface](22-Ontology.Lexicon#lex-common-interface)

Reinforces
[Open/Closed Principle (OCP)](21-Ontology.Principles#arch-open-closed), [Composability](21-Ontology.Principles#arch-composability)

Enables
[Runtime Behavior Extension](22-Ontology.Lexicon#lex-runtime-behavior-extension)

In tension with
[Stack Debugging](22-Ontology.Lexicon#lex-stack-debugging)

Conflicts with
[Subclass Explosion](22-Ontology.Lexicon#lex-subclass-explosion)

Referenced by
[Composition Over Inheritance](21-Ontology.Principles#arch-composition-over-inheritance)

Tensions
[Decorator Pattern Stack Debugging](25-Ontology.Schema#tension-decorator-pattern-stack-debugging)

Violated by
many subclasses for optional features

Detected by
repeated wrapper-like subclasses

Measured by
variant explosion count

Refactored by
Introduce Decorator

Enforced by
interface conformance tests

Before

```typescript
class LoggedSqlFooStore extends SqlFooStore {
  override save(foo: Foo) {
    logger.info("foo.saved", { fooId: foo.id });
    return super.save(foo);
  }
}
```

After

```typescript
class LoggedFooStore implements FooStore {
  constructor(
    private readonly inner: FooStore,
    private readonly log: Log,
  ) {}
  save(foo: Foo) {
    this.log.write(foo.id);
    return this.inner.save(foo);
  }
}
```

### Composite Pattern

- Kind: [pattern](25-Ontology.Schema#kind-pattern)
- Severity: recommended
- Scope: structure, tree, hierarchy
- Layer: [Design Patterns Core](25-Ontology.Schema#layer-design-patterns-core)

Details

Requires
[Uniform Component Interface](22-Ontology.Lexicon#lex-uniform-component-interface)

Reinforces
[Uniform Interface](21-Ontology.Principles#arch-uniform-interface), [Open/Closed Principle (OCP)](21-Ontology.Principles#arch-open-closed)

Enables
[Recursive Composition](22-Ontology.Lexicon#lex-recursive-composition), [Leaf/Composite Transparency](22-Ontology.Lexicon#lex-leaf-composite-transparency)

In tension with
[Type Safety](21-Ontology.Principles#arch-type-safety)

Conflicts with
[Leaf-vs-Container Special-Casing](22-Ontology.Lexicon#lex-leaf-vs-container-special-casing)

Tensions
[Composite Pattern Type Safety](25-Ontology.Schema#tension-composite-pattern-type-safety)

Violated by
callers branching on leaf-vs-container at every node

Detected by
isContainer/isLeaf conditionals during traversal

Measured by
node-kind conditional count

Refactored by
Unify Leaf and Composite behind one interface

Enforced by
[design review](21-Ontology.Principles#arch-design-review)

Before

```typescript
function totalFoo(item: Foo | FooGroup): number {
  if ("children" in item)
    return item.children.reduce((sum, child) => sum + totalFoo(child), 0);
  return item.value;
}
```

After

```typescript
interface FooComponent {
  total(): number;
}
class FooLeaf implements FooComponent {
  constructor(private readonly value: number) {}
  total() {
    return this.value;
  }
}
class FooGroup implements FooComponent {
  constructor(private readonly children: readonly FooComponent[]) {}
  total() {
    return this.children.reduce((sum, child) => sum + child.total(), 0);
  }
}
```

### Flyweight Pattern

- Kind: [pattern](25-Ontology.Schema#kind-pattern)
- Severity: contextual
- Scope: structure, memory, sharing
- Layer: [Design Patterns Core](25-Ontology.Schema#layer-design-patterns-core)

Details

Requires
[Separable Intrinsic State](22-Ontology.Lexicon#lex-separable-intrinsic-state)

Reinforces
[Memory Efficiency](21-Ontology.Principles#arch-memory-efficiency)

Enables
[Shared Immutable State](22-Ontology.Lexicon#lex-shared-immutable-state), [High-Cardinality Object Reuse](22-Ontology.Lexicon#lex-high-cardinality-object-reuse)

In tension with
[Complexity](22-Ontology.Lexicon#lex-complexity)

Conflicts with
[Per-Instance Duplicate State](22-Ontology.Lexicon#lex-per-instance-duplicate-state)

Tensions
[Flyweight Pattern Complexity](25-Ontology.Schema#tension-complexity-flyweight-pattern)

Violated by
identical heavy state duplicated across many instances

Detected by
repeated equal intrinsic state across objects

Measured by
duplicate-state memory footprint

Refactored by
Extract Flyweight, Share Intrinsic State

Enforced by
profiling review

Before

```typescript
const icons = foos.map(
  (foo) => new FooIcon(foo.position, loadSprite(foo.kind)),
);
```

After

```typescript
const spriteCache = new Map<string, Sprite>();
function fooSprite(kind: string) {
  const cached = spriteCache.get(kind);
  if (cached) return cached;
  const sprite = loadSprite(kind);
  spriteCache.set(kind, sprite);
  return sprite;
}
const icons = foos.map((foo) => ({
  position: foo.position,
  sprite: fooSprite(foo.kind),
}));
```

## Taxonomy / Classification / Naming

Every principle in this category is listed as a record. Each record carries its kind, its severity, the scopes it applies at and the layer it lives in, then the edge relations that join it to other records, the records that point back at it, the contracts that answer to it and the tensions it takes part in. The descriptors say how it is violated, detected, measured, repaired and enforced. Where the record carries one, an exemplar shows the shape before and after the principle is applied.

Relations diagram

The relations inside this category.

```mermaid
flowchart LR
n_closed_vocabulary["Closed Vocabulary"]
n_positional_slot_resolution["Positional Slot Resolution"]
n_concern_folder_correspondence["Concern-Folder Correspondence"]
n_glob_resolvable_tree["Glob-Resolvable Tree"]
n_declared_jurisdiction["Declared Jurisdiction"]
n_bounded_nesting_depth["Bounded Nesting Depth"]
n_sideways_overflow["Sideways Overflow"]
n_one_concern_per_file["One Concern Per File"]
n_narrowest_concern["Narrowest Concern"]
n_layer_spine_precedence["Layer Spine Precedence"]
n_agnostic_first_vocabulary["Agnostic-First Vocabulary"]
n_guided_vocabulary_refusal["Guided Vocabulary Refusal"]
n_derived_naming_registry["Derived Naming Registry"]
n_member_never_restates_the_set["Member Never Restates the Set"]
n_manual_identity_migration["Manual Identity Migration"]
n_closed_vocabulary --> n_concern_folder_correspondence
n_positional_slot_resolution --> n_closed_vocabulary
n_concern_folder_correspondence --> n_glob_resolvable_tree
n_glob_resolvable_tree --> n_concern_folder_correspondence
n_declared_jurisdiction --> n_bounded_nesting_depth
n_bounded_nesting_depth --> n_sideways_overflow
n_sideways_overflow --> n_bounded_nesting_depth
n_one_concern_per_file --> n_narrowest_concern
n_narrowest_concern --> n_layer_spine_precedence
n_layer_spine_precedence --> n_narrowest_concern
n_agnostic_first_vocabulary --> n_closed_vocabulary
n_guided_vocabulary_refusal --> n_closed_vocabulary
n_guided_vocabulary_refusal --> n_agnostic_first_vocabulary
n_derived_naming_registry --> n_declared_jurisdiction
```

### Closed Vocabulary

- Kind: [principle](25-Ontology.Schema#kind-principle)
- Severity: mandatory
- Scope: repository, folder, filename
- Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Details

Requires
[Vocabulary Admission](22-Ontology.Lexicon#lex-vocabulary-admission), [Rejection Table](22-Ontology.Lexicon#lex-rejection-table)

Reinforces
[Single Source of Truth](21-Ontology.Principles#arch-single-source-of-truth), [Ubiquitous Language](21-Ontology.Principles#arch-ubiquitous-language)

Enables
[Placement Predictability](22-Ontology.Lexicon#lex-placement-predictability), [Concern-Folder Correspondence](21-Ontology.Principles#arch-concern-folder-correspondence)

In tension with
[Naming Expressiveness](22-Ontology.Lexicon#lex-naming-expressiveness)

Conflicts with
[Vocabulary Inflation](22-Ontology.Lexicon#lex-vocabulary-inflation), [Nominalized Process Word](22-Ontology.Lexicon#lex-nominalized-process-word)

Referenced by
[Positional Slot Resolution](21-Ontology.Principles#arch-positional-slot-resolution), [Agnostic-First Vocabulary](21-Ontology.Principles#arch-agnostic-first-vocabulary), [Guided Vocabulary Refusal](21-Ontology.Principles#arch-guided-vocabulary-refusal)

Contracts
[Vocabulary Admission Gate](23-Ontology.Algorithms#algo-vocabulary-admission-gate), [Taxonomy Kernel](23-Ontology.Algorithms#algo-taxonomy-kernel)

Tensions
[Closed Vocabulary Naming Expressiveness](25-Ontology.Schema#tension-closed-vocabulary-naming-expressiveness)

Violated by
adding a word so a check passes

Detected by
a name slot holding a word absent from its declared array

Measured by
undeclared-word count per governed root

Refactored by
Rename to a Declared Word, Propose by Reasoning

Enforced by
registry-backed naming gate, developer approval

Before

```text
<container>/managers/foo.manager.ts -> neither "managers" nor "manager" is a declared word
```

After

```text
<container>/coordinators/foo.coordinator.ts -> the declared concern that already covers the role
```

### Positional Slot Resolution

- Kind: [mechanism](25-Ontology.Schema#kind-mechanism)
- Severity: mandatory
- Scope: filename
- Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Details

Requires
[Concern Tag](22-Ontology.Lexicon#lex-concern-tag), [Subject Slot](22-Ontology.Lexicon#lex-subject-slot)

Reinforces
[Closed Vocabulary](21-Ontology.Principles#arch-closed-vocabulary)

Enables
[Variant Slot](22-Ontology.Lexicon#lex-variant-slot), [Glob Resolvability](22-Ontology.Lexicon#lex-glob-resolvability)

In tension with
none

Conflicts with
[Concern-Swallowing Compound](22-Ontology.Lexicon#lex-concern-swallowing-compound)

Contracts
[Name Projection](23-Ontology.Algorithms#algo-name-projection)

Violated by
reading a word by which vocabulary declares it rather than by the slot it lands in

Detected by
a filename whose last segment before the extension is not a declared concern tag

Measured by
unparseable filename count

Refactored by
Split the Compound, Move the Tag to the Concern Slot

Enforced by
filename parser, naming gate

Before

```text
foo-registry.ts -> one fused word, so neither slot resolves
```

After

```text
foo.registry.ts -> subject "foo", concern "registry"; position decides, so a concern word is legal in the subject slot too
```

### Concern-Folder Correspondence

- Kind: [constraint](25-Ontology.Schema#kind-constraint)
- Severity: mandatory
- Scope: folder, filename
- Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Details

Requires
[Concern Folder](22-Ontology.Lexicon#lex-concern-folder), [Concern Tag](22-Ontology.Lexicon#lex-concern-tag)

Reinforces
[Glob Resolvability](22-Ontology.Lexicon#lex-glob-resolvability)

Enables
[Glob-Resolvable Tree](21-Ontology.Principles#arch-glob-resolvable-tree)

In tension with
none

Conflicts with
[Free-Form Folder Level](22-Ontology.Lexicon#lex-free-form-folder-level)

Referenced by
[Closed Vocabulary](21-Ontology.Principles#arch-closed-vocabulary), [Glob-Resolvable Tree](21-Ontology.Principles#arch-glob-resolvable-tree)

Contracts
[Taxonomy Completion](23-Ontology.Algorithms#algo-taxonomy-completion)

Violated by
a file whose concern tag differs from its parent folder's label

Detected by
tag/folder mismatch on a filesystem walk

Measured by
mismatched file count

Refactored by
Move to the Matching Concern Folder, Reclassify the File

Enforced by
placement gate, naming gate

Before

```text
<container>/caches/foo.store.ts -> the folder says cache, the tag says store
```

After

```text
<container>/stores/foo.store.ts -> the tag terminates the name and names the parent folder
```

### Glob-Resolvable Tree

- Kind: [mechanism](25-Ontology.Schema#kind-mechanism)
- Severity: mandatory
- Scope: repository
- Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Details

Requires
[Concern-Folder Correspondence](21-Ontology.Principles#arch-concern-folder-correspondence)

Reinforces
[Discoverability](22-Ontology.Lexicon#lex-discoverability), [Glob Resolvability](22-Ontology.Lexicon#lex-glob-resolvability)

Enables
[Shape-Discovered Surface](22-Ontology.Lexicon#lex-shape-discovered-surface)

In tension with
none

Conflicts with
[Concern-Swallowing Compound](22-Ontology.Lexicon#lex-concern-swallowing-compound)

Referenced by
[Concern-Folder Correspondence](21-Ontology.Principles#arch-concern-folder-correspondence)

Contracts
[Discovery Verification](23-Ontology.Algorithms#algo-discovery-verification)

Violated by
anchoring discovery to a depth, so a grouped set falls out of the pattern

Detected by
a pattern that must enumerate depths to collect one concern

Measured by
depth-anchored pattern count

Refactored by
Unanchor the Pattern, Restore the Terminating Tag

Enforced by
aggregator review, placement gate

Before

```text
<root>/*/validators/*.ts and <root>/*/*/validators/*.ts -> one pattern per depth, and a new grouping adds another
```

After

```text
**/*.validator.ts for the files, **/validators/ for the folders -> two unanchored patterns resolve the concern tree-wide
```

### Declared Jurisdiction

- Kind: [principle](25-Ontology.Schema#kind-principle)
- Severity: mandatory
- Scope: repository, root
- Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Details

Requires
[Governed Root](22-Ontology.Lexicon#lex-governed-root), [Container Level](22-Ontology.Lexicon#lex-container-level), [Flat Bucket](22-Ontology.Lexicon#lex-flat-bucket)

Reinforces
[Explicit Boundaries](21-Ontology.Principles#arch-explicit-boundaries)

Enables
[Bounded Nesting Depth](21-Ontology.Principles#arch-bounded-nesting-depth)

In tension with
none

Conflicts with
[Ignore-List Silencing](22-Ontology.Lexicon#lex-ignore-list-silencing), [Depth-Relief Container](22-Ontology.Lexicon#lex-depth-relief-container)

Referenced by
[Derived Naming Registry](21-Ontology.Principles#arch-derived-naming-registry)

Contracts
[Taxonomy Jurisdiction](23-Ontology.Algorithms#algo-taxonomy-jurisdiction)

Violated by
inferring jurisdiction from folder shape rather than reading a declaration

Detected by
a folder at a governed root that is in neither the container nor the bucket declaration

Measured by
undeclared root-level folder count

Refactored by
Declare the Root, Place the Folder Inside an Existing Container

Enforced by
jurisdiction gate

Before

```text
"a folder holding no folders is a bucket" -> inferred, so a container that loses its last folder silently reclassifies and its next loose file passes
```

After

```text
containers{<root>: [...]} + specialContainers{<root>: [...]} -> both kinds declared; a folder in neither is flagged
```

### Bounded Nesting Depth

- Kind: [constraint](25-Ontology.Schema#kind-constraint)
- Severity: mandatory
- Scope: folder, root
- Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Details

Requires
[Depth Cap](22-Ontology.Lexicon#lex-depth-cap), [Ordered Role Sequence](22-Ontology.Lexicon#lex-ordered-role-sequence)

Reinforces
[Placement Predictability](22-Ontology.Lexicon#lex-placement-predictability)

Enables
[Sideways Overflow](21-Ontology.Principles#arch-sideways-overflow)

In tension with
[Tree Compactness](22-Ontology.Lexicon#lex-tree-compactness)

Conflicts with
[Downward Nesting](22-Ontology.Lexicon#lex-downward-nesting)

Referenced by
[Declared Jurisdiction](21-Ontology.Principles#arch-declared-jurisdiction), [Sideways Overflow](21-Ontology.Principles#arch-sideways-overflow)

Contracts
[Path Role Walk](23-Ontology.Algorithms#algo-path-role-walk)

Tensions
[Bounded Nesting Depth Tree Compactness](25-Ontology.Schema#tension-bounded-nesting-depth-tree-compactness)

Violated by
adding a level to relieve collision or breadth pressure

Detected by
a path over the cap, or a role repeated or revisited along it

Measured by
over-cap path count

Refactored by
Take the Variant Slot, Add a Sibling Subject Folder

Enforced by
placement gate

Before

```text
<container>/foo/pools/lru/bar.pool.ts -> one folder past the cap, and the extra level resolves to no role at all
```

After

```text
<container>/foo/pools/bar.lru.pool.ts -> container, subject, concern, in order and at the cap; the discriminator moved into the variant slot
```

### Sideways Overflow

- Kind: [pattern](25-Ontology.Schema#kind-pattern)
- Severity: mandatory
- Scope: folder, filename
- Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Details

Requires
[Variant Slot](22-Ontology.Lexicon#lex-variant-slot), [Subject Folder](22-Ontology.Lexicon#lex-subject-folder)

Reinforces
[Bounded Nesting Depth](21-Ontology.Principles#arch-bounded-nesting-depth)

Enables
[Glob Resolvability](22-Ontology.Lexicon#lex-glob-resolvability)

In tension with
none

Conflicts with
[Downward Nesting](22-Ontology.Lexicon#lex-downward-nesting)

Referenced by
[Bounded Nesting Depth](21-Ontology.Principles#arch-bounded-nesting-depth)

Violated by
relieving pressure downward, by nesting, instead of sideways

Detected by
a folder level introduced where a variant or a sibling subject folder resolves the collision

Measured by
nesting-relief count

Refactored by
Insert a Declared Variant, Split into Sibling Subject Folders

Enforced by
placement gate, reshape review

Before

```text
<container>/caches/lru/foo.cache.ts beside <container>/caches/fifo/foo.cache.ts -> the collision was relieved by a new level
```

After

```text
<container>/caches/foo.lru.cache.ts beside <container>/caches/foo.fifo.cache.ts -> relieved by the variant slot, at the same depth
```

### One Concern Per File

- Kind: [principle](25-Ontology.Schema#kind-principle)
- Severity: mandatory
- Scope: file
- Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Details

Requires
[Classification Judgment](22-Ontology.Lexicon#lex-classification-judgment)

Reinforces
[Separation of Concerns](21-Ontology.Principles#arch-separation-of-concerns)

Enables
[Narrowest Concern](21-Ontology.Principles#arch-narrowest-concern)

In tension with
none

Conflicts with
[Multi-Role File](22-Ontology.Lexicon#lex-multi-role-file)

Violated by
forcing a two-role file under an arbitrary tag instead of splitting it

Detected by
a file that classifies equally well under two declared concerns

Measured by
split-candidate count

Refactored by
Split by Responsibility

Enforced by
classification review

Before

```text
foo.store.ts -> holds the state AND validates every write, so its concern is two words
```

After

```text
foo.store.ts + foo.validator.ts -> the ambiguity was the finding; the split is the fix
```

### Narrowest Concern

- Kind: [principle](25-Ontology.Schema#kind-principle)
- Severity: mandatory
- Scope: file
- Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Details

Requires
[Classification Judgment](22-Ontology.Lexicon#lex-classification-judgment)

Reinforces
[Placement Predictability](22-Ontology.Lexicon#lex-placement-predictability)

Enables
[Layer Spine Precedence](21-Ontology.Principles#arch-layer-spine-precedence)

In tension with
none

Conflicts with
[Saturated Role Tag](22-Ontology.Lexicon#lex-saturated-role-tag)

Referenced by
[One Concern Per File](21-Ontology.Principles#arch-one-concern-per-file), [Layer Spine Precedence](21-Ontology.Principles#arch-layer-spine-precedence)

Contracts
[Concern Classification](23-Ontology.Algorithms#algo-concern-classification)

Violated by
classifying to a saturated high-level label where a narrower accurate one fits

Detected by
one tag carrying files of several distinct roles

Measured by
files per tag, skew toward the broadest tags

Refactored by
Reclassify to the Narrower Role

Enforced by
classification review

Before

```text
foo.manager.ts -> names a stature, so it fits lifecycle owners, caches, registries and coordinators alike
```

After

```text
foo.coordinator.ts -> the narrowest declared role that is accurate; a file that cannot choose is doing both
```

### Layer Spine Precedence

- Kind: [mechanism](25-Ontology.Schema#kind-mechanism)
- Severity: contextual
- Scope: file
- Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Details

Requires
[Layer Spine](22-Ontology.Lexicon#lex-layer-spine)

Reinforces
[Narrowest Concern](21-Ontology.Principles#arch-narrowest-concern)

Enables
[Placement Predictability](22-Ontology.Lexicon#lex-placement-predictability)

In tension with
none

Conflicts with
[Multi-Role File](22-Ontology.Lexicon#lex-multi-role-file)

Referenced by
[Narrowest Concern](21-Ontology.Principles#arch-narrowest-concern)

Violated by
reading the spine as a dependency-direction rule rather than a classification tie-break

Detected by
an irreducible two-concern overlap resolved by preference rather than by layer

Measured by
unresolved overlap count

Refactored by
Apply the Domain-Ward Tie-Break

Enforced by
classification review

Before

```text
a file that is irreducibly both is tagged by whichever word came to mind first
```

After

```text
model (domain) beats schema (infrastructure) -> domain-ward wins, and only as a tie-break after the split test fails
```

### Agnostic-First Vocabulary

- Kind: [principle](25-Ontology.Schema#kind-principle)
- Severity: mandatory
- Scope: repository, vocabulary
- Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Details

Requires
[Is-A Test](22-Ontology.Lexicon#lex-is-a-test), [Rejection Table](22-Ontology.Lexicon#lex-rejection-table)

Reinforces
[Closed Vocabulary](21-Ontology.Principles#arch-closed-vocabulary)

Enables
[Discoverability](22-Ontology.Lexicon#lex-discoverability)

In tension with
none

Conflicts with
[Vocabulary Inflation](22-Ontology.Lexicon#lex-vocabulary-inflation), [Nominalized Process Word](22-Ontology.Lexicon#lex-nominalized-process-word)

Referenced by
[Guided Vocabulary Refusal](21-Ontology.Principles#arch-guided-vocabulary-refusal)

Violated by
restating an agnostic role in local domain dialect

Detected by
a domain tag whose role a declared agnostic concern already covers

Measured by
domain-tag share of the vocabulary

Refactored by
Classify to the Meta Concern

Enforced by
[rejection table](22-Ontology.Lexicon#lex-rejection-table), developer approval

Before

```text
<container>/managers/ and <container>/helpers/ -> two catch-all words for roles the agnostic set already names
```

After

```text
<container>/coordinators/ and <container>/predicates/ -> a domain tag is admitted only where no agnostic concern covers the role
```

### Guided Vocabulary Refusal

- Kind: [mechanism](25-Ontology.Schema#kind-mechanism)
- Severity: mandatory
- Scope: repository, vocabulary, tooling
- Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Details

Requires
[Rejection Table](22-Ontology.Lexicon#lex-rejection-table), [Covering Concern](22-Ontology.Lexicon#lex-covering-concern), [Reverse Coverage Resolution](22-Ontology.Lexicon#lex-reverse-coverage-resolution)

Reinforces
[Closed Vocabulary](21-Ontology.Principles#arch-closed-vocabulary), [Agnostic-First Vocabulary](21-Ontology.Principles#arch-agnostic-first-vocabulary)

Enables
[Vocabulary Admission](22-Ontology.Lexicon#lex-vocabulary-admission), [Discoverability](22-Ontology.Lexicon#lex-discoverability)

In tension with
none

Conflicts with
[Unguided Refusal](22-Ontology.Lexicon#lex-unguided-refusal), [Borrowed Synonymy](22-Ontology.Lexicon#lex-borrowed-synonymy)

Violated by
reporting that a word is undeclared without resolving the declared word that covers it

Detected by
a refusal message naming only the rejected word, and a rejection table readable by the developer but not by the gate

Measured by
share of refusals carrying a resolved replacement

Refactored by
Index the Rejection Table by Refused Word, Name the Covering Concern in the Refusal

Enforced by
registry-backed naming gate, rejection-table index drift-check

Before

```text
'foo.manager.ts' -> "'manager' is not a declared concern tag" -> the developer guesses again, and the table that already answered this sits in prose no gate reads
```

After

```text
refused word -> rejection-table index -> "'manager' is covered by 'coordinator'" -> foo.coordinator.ts; coverage is decided by the role a file plays, never by a general-language synonym set
```

### Derived Naming Registry

- Kind: [artifact](25-Ontology.Schema#kind-artifact)
- Severity: mandatory
- Scope: repository, tooling
- Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Details

Requires
[Single Source of Truth](21-Ontology.Principles#arch-single-source-of-truth)

Reinforces
[Convention over Configuration](21-Ontology.Principles#arch-convention-over-configuration), [Self-Describing Structures](21-Ontology.Principles#arch-self-describing-structures)

Enables
[Declared Jurisdiction](21-Ontology.Principles#arch-declared-jurisdiction), [Placement Predictability](22-Ontology.Lexicon#lex-placement-predictability)

In tension with
none

Conflicts with
[Reasoning in the Registry](22-Ontology.Lexicon#lex-reasoning-in-the-registry)

Contracts
[Taxonomy Ledger](23-Ontology.Algorithms#algo-taxonomy-ledger)

Violated by
keeping the vocabulary in prose the gate cannot read, or the reasoning in the file the gate does read

Detected by
a tag in the document and absent from the registry, or either way round

Measured by
document/registry drift count

Refactored by
Derive the Registry from the Document, Move Reasoning Back to the Document

Enforced by
registry/document cross-check

Before

```text
the vocabulary lives only in prose, so every gate re-reads it by hand and a rule written into the config is read by no gate
```

After

```text
document holds the reasoning -> registry holds the declarations -> one gate and one classifier read the registry; drift either way is a bug
```

### Member Never Restates the Set

- Kind: [constraint](25-Ontology.Schema#kind-constraint)
- Severity: mandatory
- Scope: filename
- Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Details

Requires
[Subject Folder](22-Ontology.Lexicon#lex-subject-folder)

Reinforces
[Naming Consistency](22-Ontology.Lexicon#lex-naming-consistency)

Enables
[Concise Naming](22-Ontology.Lexicon#lex-concise-naming)

In tension with
none

Conflicts with
[Restated Set Member](22-Ontology.Lexicon#lex-restated-set-member)

Violated by
repeating the grouping folder's subject in the filename

Detected by
a file subject equal to the subject folder above it

Measured by
restated-member count

Refactored by
Drop the Redundant Head

Enforced by
naming gate

Before

```text
<container>/foo/behaviors/foo-bar.behavior.ts -> restates what the folder already said
```

After

```text
<container>/foo/behaviors/bar.behavior.ts -> the folder names the set, the file names the member
```

### Manual Identity Migration

- Kind: [technique](25-Ontology.Schema#kind-technique)
- Severity: mandatory
- Scope: repository, refactor
- Layer: [Structural Core](25-Ontology.Schema#layer-structural-core)

Details

Requires
[Identity Migration](22-Ontology.Lexicon#lex-identity-migration), [Shape-Discovered Surface](22-Ontology.Lexicon#lex-shape-discovered-surface)

Reinforces
[Container-by-Container Reshape](22-Ontology.Lexicon#lex-container-by-container-reshape)

Enables
[Maintainability](22-Ontology.Lexicon#lex-maintainability)

In tension with
none

Conflicts with
[Automated Reshape](22-Ontology.Lexicon#lex-automated-reshape)

Contracts
[Reshape Risk Priority](23-Ontology.Algorithms#algo-reshape-risk-priority), [Container Reshape](23-Ontology.Algorithms#algo-container-reshape)

Violated by
renaming by tool across a tree whose aggregators resolve by pattern

Detected by
a shape-discovered surface whose collected count changed across a rename

Measured by
collected-member delta per aggregator

Refactored by
Re-point the Pattern, Verify the Collected Count

Enforced by
per-container reshape review, gate green between containers

Before

```text
a rename tool rewrites every literal path; **/*.validator.ts now collects nothing and the gate stays green because nothing is left to check
```

After

```text
one container -> rename -> update every importer -> re-point every pattern -> compare collected counts against the previous run -> gate green before the next container
```

## Transactions / State / Concurrency

Every principle in this category is listed as a record. Each record carries its kind, its severity, the scopes it applies at and the layer it lives in, then the edge relations that join it to other records, the records that point back at it, the contracts that answer to it and the tensions it takes part in. The descriptors say how it is violated, detected, measured, repaired and enforced. Where the record carries one, an exemplar shows the shape before and after the principle is applied.

Relations diagram

The relations inside this category.

```mermaid
flowchart LR
n_idempotency["Idempotency"]
n_atomicity["Atomicity"]
n_acid["ACID"]
n_transaction_boundary["Transaction Boundary"]
n_unit_of_work_pattern["Unit of Work Pattern"]
n_consistency["Consistency"]
n_isolation["Isolation"]
n_concurrency_control["Concurrency Control"]
n_optimistic_locking["Optimistic Locking"]
n_pessimistic_locking["Pessimistic Locking"]
n_state_isolation["State Isolation"]
n_controlled_side_effects["Controlled Side Effects"]
n_petri_nets["Petri Nets"]
n_atomicity --> n_transaction_boundary
n_atomicity --> n_consistency
n_acid --> n_atomicity
n_acid --> n_consistency
n_acid --> n_isolation
n_transaction_boundary --> n_atomicity
n_transaction_boundary --> n_unit_of_work_pattern
n_unit_of_work_pattern --> n_transaction_boundary
n_unit_of_work_pattern --> n_atomicity
n_unit_of_work_pattern --> n_consistency
n_isolation --> n_concurrency_control
n_concurrency_control --> n_isolation
n_optimistic_locking --> n_concurrency_control
n_pessimistic_locking --> n_isolation
```

### Idempotency

- Kind: [principle](25-Ontology.Schema#kind-principle)
- Severity: mandatory
- Scope: API, command, message handler
- Layer: [Atomic Boundary](25-Ontology.Schema#layer-atomic-boundary)

Details

Requires
[Idempotency Key or Deterministic Operation](22-Ontology.Lexicon#lex-idempotency-key-or-deterministic-operation)

Reinforces
[Retry Safety](22-Ontology.Lexicon#lex-retry-safety), [Event-Driven Architecture](21-Ontology.Principles#arch-event-driven-architecture)

Enables
[Safe Retries](22-Ontology.Lexicon#lex-safe-retries)

In tension with
[State Tracking](22-Ontology.Lexicon#lex-state-tracking)

Conflicts with
[Non-Repeatable Side Effects](22-Ontology.Lexicon#lex-non-repeatable-side-effects)

Referenced by
[Retry Pattern](21-Ontology.Principles#arch-retry-pattern), [Event-Driven Architecture](21-Ontology.Principles#arch-event-driven-architecture), [Eventual Consistency](21-Ontology.Principles#arch-eventual-consistency), [Saga Pattern](21-Ontology.Principles#arch-saga-pattern), [Canonicalization](21-Ontology.Principles#arch-canonicalization)

Tensions
[Idempotency State Tracking](25-Ontology.Schema#tension-idempotency-state-tracking)

Violated by
duplicate charges/orders/messages on retry

Detected by
side-effectful handlers without deduplication

Measured by
duplicate-effect defect rate

Refactored by
Add Idempotency Key, Add Dedup Store

Enforced by
retry tests, API policy

Before

```typescript
app.post("/foo", async (request) => fooStore.create(await request.json()));
```

After

```typescript
app.post("/foo", async (request) => {
  const key = requireHeader(request, "Idempotency-Key");
  const body = await request.json();
  return idempotency.execute(key, () => fooStore.create(body));
});
```

### Atomicity

- Kind: [principle](25-Ontology.Schema#kind-principle)
- Severity: mandatory
- Scope: transaction, operation, workflow
- Layer: [Atomic Boundary](25-Ontology.Schema#layer-atomic-boundary)

Details

Requires
[Transaction Boundary](21-Ontology.Principles#arch-transaction-boundary)

Reinforces
[Consistency](21-Ontology.Principles#arch-consistency), [Correctness](21-Ontology.Principles#arch-correctness)

Enables
[All-or-Nothing State Change](22-Ontology.Lexicon#lex-all-or-nothing-state-change)

In tension with
[Distributed Scalability](22-Ontology.Lexicon#lex-distributed-scalability)

Conflicts with
[Partial Commit](22-Ontology.Lexicon#lex-partial-commit)

Referenced by
[ACID](21-Ontology.Principles#arch-acid), [Transaction Boundary](21-Ontology.Principles#arch-transaction-boundary), [Unit of Work Pattern](21-Ontology.Principles#arch-unit-of-work-pattern)

Tensions
[Atomicity Distributed Scalability](25-Ontology.Schema#tension-atomicity-distributed-scalability)

Violated by
partial updates after failure

Detected by
multi-step writes without transaction/compensation

Measured by
partial failure rate

Refactored by
Add Transaction, Add Saga/Compensation

Enforced by
transaction tests

Before

```typescript
await fooStore.remove(from, foo.id);
await fooStore.add(to, foo.id);
```

After

```typescript
await database.transaction(async (tx) => {
  await tx.foos.remove(from, foo.id);
  await tx.foos.add(to, foo.id);
});
```

### ACID

- Kind: [model](25-Ontology.Schema#kind-model)
- Severity: contextual
- Scope: database, transaction
- Layer: [Atomic Boundary](25-Ontology.Schema#layer-atomic-boundary)

Details

Requires
[Atomicity](21-Ontology.Principles#arch-atomicity), [Consistency](21-Ontology.Principles#arch-consistency), [Isolation](21-Ontology.Principles#arch-isolation), [Durability](22-Ontology.Lexicon#lex-durability)

Reinforces
[Correctness](21-Ontology.Principles#arch-correctness)

Enables
[Strong Transactional Guarantees](22-Ontology.Lexicon#lex-strong-transactional-guarantees)

In tension with
[Distributed Availability](22-Ontology.Lexicon#lex-distributed-availability), [BASE/Eventual Consistency](22-Ontology.Lexicon#lex-base-eventual-consistency)

Conflicts with
none

Tensions
[ACID Distributed Availability](25-Ontology.Schema#tension-acid-distributed-availability), [ACID BASE/Eventual Consistency](25-Ontology.Schema#tension-acid-base-eventual-consistency)

Violated by
inconsistent transactional boundaries

Detected by
non-transactional multi-write invariants

Measured by
transactional invariant defects

Refactored by
Define Transaction Boundary, Add Constraints

Enforced by
DB transactions, isolation tests

Before

```typescript
await fooDb.write(foo);
await barDb.write(bar);
```

After

```typescript
await database.transaction({ isolation: "serializable" }, async (tx) => {
  await tx.foos.save(foo);
  await tx.bars.save(bar);
  assertInvariant(foo, bar);
});
```

### Transaction Boundary

- Kind: [constraint](25-Ontology.Schema#kind-constraint)
- Severity: mandatory
- Scope: unit of work, aggregate, service
- Layer: [Atomic Boundary](25-Ontology.Schema#layer-atomic-boundary)

Details

Requires
[Consistency Rules](22-Ontology.Lexicon#lex-consistency-rules)

Reinforces
[Atomicity](21-Ontology.Principles#arch-atomicity), [Unit of Work Pattern](21-Ontology.Principles#arch-unit-of-work-pattern)

Enables
[Safe State Mutation](22-Ontology.Lexicon#lex-safe-state-mutation)

In tension with
[Large Transaction Scope](22-Ontology.Lexicon#lex-large-transaction-scope)

Conflicts with
[Hidden Distributed Transaction](22-Ontology.Lexicon#lex-hidden-distributed-transaction)

Referenced by
[Atomicity](21-Ontology.Principles#arch-atomicity), [Unit of Work Pattern](21-Ontology.Principles#arch-unit-of-work-pattern)

Contracts
[Transaction Boundary](23-Ontology.Algorithms#algo-transaction-boundary)

Tensions
[Transaction Boundary Large Transaction Scope](25-Ontology.Schema#tension-large-transaction-scope-transaction-boundary)

Violated by
spanning transactions across service boundaries

Detected by
transaction scope leakage

Measured by
transaction size/duration

Refactored by
Shrink Boundary, Add Saga

Enforced by
transaction policy

Before

```typescript
await beginTransaction();
await controller.parse(request);
await service.validate(foo);
await repository.save(foo);
await commitTransaction();
```

After

```typescript
async function createFoo(input: CreateFoo) {
  const foo = validateFoo(input);
  return database.transaction((tx) => new FooRepository(tx).save(foo));
}
```

### Unit of Work Pattern

- Kind: [pattern](25-Ontology.Schema#kind-pattern)
- Severity: recommended
- Scope: application service, persistence
- Aliases: Unit of Work
- Layer: [Atomic Boundary](25-Ontology.Schema#layer-atomic-boundary)

Details

Requires
[Transaction Boundary](21-Ontology.Principles#arch-transaction-boundary)

Reinforces
[Atomicity](21-Ontology.Principles#arch-atomicity), [Consistency](21-Ontology.Principles#arch-consistency)

Enables
[Coordinated Persistence](22-Ontology.Lexicon#lex-coordinated-persistence)

In tension with
[Repository Complexity](22-Ontology.Lexicon#lex-repository-complexity)

Conflicts with
[Scattered Save Calls](22-Ontology.Lexicon#lex-scattered-save-calls)

Referenced by
[Transaction Boundary](21-Ontology.Principles#arch-transaction-boundary)

Tensions
[Unit of Work Pattern Repository Complexity](25-Ontology.Schema#tension-repository-complexity-unit-of-work-pattern)

Violated by
unmanaged partial persistence

Detected by
multiple independent saves in one use case

Measured by
save coordination defects

Refactored by
Introduce Unit of Work

Enforced by
persistence conventions

Before

```typescript
await fooRepository.save(foo);
await barRepository.save(bar);
await eventRepository.save(event);
```

After

```typescript
const uow = unitOfWork.begin();
uow.foos.save(foo);
uow.bars.save(bar);
uow.events.append(event);
await uow.commit();
```

### Consistency

- Kind: [quality-attribute](25-Ontology.Schema#kind-quality-attribute)
- Severity: mandatory
- Scope: data, transaction, distributed system
- Layer: [Atomic Boundary](25-Ontology.Schema#layer-atomic-boundary)

Details

Requires
[Invariants](21-Ontology.Principles#arch-invariants), [Validation](21-Ontology.Principles#arch-validation)

Reinforces
[Correctness](21-Ontology.Principles#arch-correctness)

Enables
[Reliable State](22-Ontology.Lexicon#lex-reliable-state)

In tension with
[Availability](22-Ontology.Lexicon#lex-availability), [Latency](21-Ontology.Principles#arch-latency)

Conflicts with
[Inconsistent Replicas/Models](22-Ontology.Lexicon#lex-inconsistent-replicas-models)

Referenced by
[Code Review](21-Ontology.Principles#arch-code-review), [Reference Architecture](21-Ontology.Principles#arch-reference-architecture), [Standardization](21-Ontology.Principles#arch-standardization), [Total-Order Broadcast](21-Ontology.Principles#arch-total-order-broadcast), [Microservices](21-Ontology.Principles#arch-microservices), [Space-Based Architecture](21-Ontology.Principles#arch-space-based-architecture), [Invariants](21-Ontology.Principles#arch-invariants), [Centralized Configuration](21-Ontology.Principles#arch-centralized-configuration), [Decentralization](21-Ontology.Principles#arch-decentralization), [Consensus](21-Ontology.Principles#arch-consensus), [Do Not Repeat Yourself (DRY)](21-Ontology.Principles#arch-duplicate-code), [Scalability](21-Ontology.Principles#arch-scalability), [Caching](21-Ontology.Principles#arch-caching), [Single Source of Truth](21-Ontology.Principles#arch-single-source-of-truth), [Normalization](21-Ontology.Principles#arch-normalization), [Governance](21-Ontology.Principles#arch-governance), [Failover](21-Ontology.Principles#arch-failover), [Atomicity](21-Ontology.Principles#arch-atomicity), [ACID](21-Ontology.Principles#arch-acid), [Unit of Work Pattern](21-Ontology.Principles#arch-unit-of-work-pattern)

Tensions
[Consistency Availability](25-Ontology.Schema#tension-availability-consistency), [Consistency Latency](25-Ontology.Schema#tension-consistency-latency)

Violated by
invariant-breaking writes

Detected by
data anomalies, failed invariant checks

Measured by
consistency violation count

Refactored by
Add Constraints, Add Transaction, Add Reconciliation

Enforced by
database constraints, invariant tests

Before

```typescript
foo.total = foo.items.reduce((sum, item) => sum + item.value, 0);
foo.itemCount = externalCount;
```

After

```typescript
function rebuildFoo(items: readonly FooItem[]): Foo {
  return { items, total: sum(items), itemCount: items.length };
}
const foo = rebuildFoo(items);
```

### Isolation

- Kind: [constraint](25-Ontology.Schema#kind-constraint)
- Severity: contextual
- Scope: database, transaction, concurrency
- Layer: [Atomic Boundary](25-Ontology.Schema#layer-atomic-boundary)

Details

Requires
[Concurrency Control](21-Ontology.Principles#arch-concurrency-control)

Reinforces
[Correctness](21-Ontology.Principles#arch-correctness)

Enables
[Safe Concurrent Operations](22-Ontology.Lexicon#lex-safe-concurrent-operations)

In tension with
[Throughput](21-Ontology.Principles#arch-throughput)

Conflicts with
[Dirty Reads/Writes](22-Ontology.Lexicon#lex-dirty-reads-writes)

Referenced by
[Partitioning](21-Ontology.Principles#arch-partitioning), [ACID](21-Ontology.Principles#arch-acid), [Concurrency Control](21-Ontology.Principles#arch-concurrency-control), [Pessimistic Locking](21-Ontology.Principles#arch-pessimistic-locking)

Tensions
[Isolation Throughput](25-Ontology.Schema#tension-isolation-throughput)

Violated by
race-condition state corruption

Detected by
concurrency tests, isolation anomalies

Measured by
anomaly rate, lock contention

Refactored by
Add Locking, Set Isolation Level

Enforced by
DB isolation, concurrency tests

Before

```typescript
const foo = await fooStore.find(id);
foo.count += 1;
await fooStore.save(foo);
```

After

```typescript
await database.transaction({ isolation: "serializable" }, async (tx) => {
  const foo = await tx.foos.lock(id);
  await tx.foos.save({ ...foo, count: foo.count + 1 });
});
```

### Concurrency Control

- Kind: [mechanism](25-Ontology.Schema#kind-mechanism)
- Severity: mandatory
- Scope: transaction, memory, distributed system
- Layer: [Atomic Boundary](25-Ontology.Schema#layer-atomic-boundary)

Details

Requires
[Shared State Identification](22-Ontology.Lexicon#lex-shared-state-identification)

Reinforces
[Isolation](21-Ontology.Principles#arch-isolation), [Correctness](21-Ontology.Principles#arch-correctness)

Enables
[Safe Parallel Mutation](22-Ontology.Lexicon#lex-safe-parallel-mutation)

In tension with
[Performance](22-Ontology.Lexicon#lex-performance)

Conflicts with
[Race Conditions](22-Ontology.Lexicon#lex-race-conditions), [Lost Update](21-Ontology.Principles#arch-lost-update)

Referenced by
[Concurrency](21-Ontology.Principles#arch-concurrency), [Isolation](21-Ontology.Principles#arch-isolation), [Optimistic Locking](21-Ontology.Principles#arch-optimistic-locking)

Tensions
[Concurrency Control Performance](25-Ontology.Schema#tension-concurrency-control-performance)

Violated by
unsynchronized shared mutation

Detected by
race detectors, flaky concurrent tests

Measured by
race count, contention

Refactored by
Add Locking, Use Immutable State, Add CAS

Enforced by
thread-safety analysis, [tests](22-Ontology.Lexicon#lex-tests)

Before

```typescript
const foo = await fooStore.find(id);
await fooStore.save({ ...foo, count: foo.count + 1 });
```

After

```typescript
await fooStore.update(
  id,
  (current) => ({
    ...current,
    count: current.count + 1,
  }),
  { expectedVersion: foo.version },
);
```

### Optimistic Locking

- Kind: [pattern](25-Ontology.Schema#kind-pattern)
- Severity: contextual
- Scope: persistence, transaction
- Layer: [Atomic Boundary](25-Ontology.Schema#layer-atomic-boundary)

Details

Requires
[Version Field](22-Ontology.Lexicon#lex-version-field)

Reinforces
[Concurrency Control](21-Ontology.Principles#arch-concurrency-control)

Enables
[Conflict Detection](22-Ontology.Lexicon#lex-conflict-detection)

In tension with
[Retry Complexity](22-Ontology.Lexicon#lex-retry-complexity)

Conflicts with
[Blind Overwrite](22-Ontology.Lexicon#lex-blind-overwrite)

Tensions
[Optimistic Locking Retry Complexity](25-Ontology.Schema#tension-optimistic-locking-retry-complexity)

Violated by
[lost update](21-Ontology.Principles#arch-lost-update)

Detected by
updates without version check

Measured by
conflict/retry rate

Refactored by
Add Version Column, Add Compare-And-Swap

Enforced by
repository rules, integration tests

Before

```typescript
await fooTable.update({ id: foo.id, name: foo.name });
```

After

```typescript
const updated = await fooTable.update({
  id: foo.id,
  expectedVersion: foo.version,
  next: { ...foo, version: foo.version + 1 },
});
if (!updated) throw new ConflictError(foo.id);
```

### Pessimistic Locking

- Kind: [pattern](25-Ontology.Schema#kind-pattern)
- Severity: contextual
- Scope: persistence, critical section
- Layer: [Atomic Boundary](25-Ontology.Schema#layer-atomic-boundary)

Details

Requires
[Lock Ownership](22-Ontology.Lexicon#lex-lock-ownership)

Reinforces
[Isolation](21-Ontology.Principles#arch-isolation)

Enables
[Strong Conflict Prevention](22-Ontology.Lexicon#lex-strong-conflict-prevention)

In tension with
[Deadlocks](22-Ontology.Lexicon#lex-deadlocks), [Latency](21-Ontology.Principles#arch-latency), [Lock-Free Throughput](22-Ontology.Lexicon#lex-lock-free-throughput)

Conflicts with
none

Tensions
[Pessimistic Locking Deadlocks](25-Ontology.Schema#tension-deadlocks-pessimistic-locking), [Pessimistic Locking Latency](25-Ontology.Schema#tension-latency-pessimistic-locking), [Pessimistic Locking Lock-Free Throughput](25-Ontology.Schema#tension-lock-free-throughput-pessimistic-locking)

Violated by
missing lock around critical mutation

Detected by
concurrent update conflicts

Measured by
lock wait/deadlock rate

Refactored by
Add Lock, Narrow Lock Scope

Enforced by
transactional tests

Before

```typescript
const foo = await fooTable.find(id);
await fooTable.save(change(foo));
```

After

```typescript
await database.transaction(async (tx) => {
  const foo = await tx.foos.findForUpdate(id);
  await tx.foos.save(change(foo));
});
```

### State Isolation

- Kind: [principle](25-Ontology.Schema#kind-principle)
- Severity: mandatory
- Scope: function, component, service
- Layer: [Atomic Boundary](25-Ontology.Schema#layer-atomic-boundary)

Details

Requires
[Encapsulation](21-Ontology.Principles#arch-encapsulation), [Ownership](22-Ontology.Lexicon#lex-ownership)

Reinforces
[Predictability](21-Ontology.Principles#arch-predictability), [Concurrency Safety](22-Ontology.Lexicon#lex-concurrency-safety)

Enables
[Testability](21-Ontology.Principles#arch-testability)

In tension with
[Data Sharing](22-Ontology.Lexicon#lex-data-sharing)

Conflicts with
[Shared Mutable State](21-Ontology.Principles#arch-shared-mutable-state)

Tensions
[State Isolation Data Sharing](25-Ontology.Schema#tension-data-sharing-state-isolation)

Violated by
[global mutable state](22-Ontology.Lexicon#lex-global-mutable-state)

Detected by
static mutable fields, shared caches without ownership

Measured by
global state count

Refactored by
Encapsulate State, Pass Explicit State, Use Immutable Data

Enforced by
lint rules, architecture tests

Before

```typescript
const globalFooState: Foo[] = [];
function addFoo(foo: Foo) {
  globalFooState.push(foo);
}
```

After

```typescript
class FooSession {
  #state: Foo[] = [];
  add(foo: Foo) {
    this.#state = [...this.#state, foo];
  }
  snapshot() {
    return [...this.#state];
  }
}
```

### Controlled Side Effects

- Kind: [principle](25-Ontology.Schema#kind-principle)
- Severity: recommended
- Scope: function, module, boundary
- Layer: [Atomic Boundary](25-Ontology.Schema#layer-atomic-boundary)

Details

Requires
[Effect Boundaries](22-Ontology.Lexicon#lex-effect-boundaries)

Reinforces
[Predictability](21-Ontology.Principles#arch-predictability), [Testability](21-Ontology.Principles#arch-testability)

Enables
[Pure Core / Imperative Shell](22-Ontology.Lexicon#lex-pure-core-imperative-shell)

In tension with
[Performance Optimization](22-Ontology.Lexicon#lex-performance-optimization)

Conflicts with
[Hidden Side Effects](22-Ontology.Lexicon#lex-hidden-side-effects), [Action at a Distance](21-Ontology.Principles#arch-action-at-a-distance), [Hidden Side Effect](21-Ontology.Principles#arch-hidden-side-effect)

Tensions
[Controlled Side Effects Performance Optimization](25-Ontology.Schema#tension-controlled-side-effects-performance-optimization)

Violated by
mutation/network/persistence hidden in pure-looking code

Detected by
side effects in domain/pure functions

Measured by
side-effect boundary violations

Refactored by
Move Side Effect to Boundary, Return Command/Event

Enforced by
effect linting, layer rules

Before

```typescript
function calculateFoo(foo: Foo) {
  foo.count += 1;
  fooLog.record(foo);
  fooDb.save(foo);
  return foo.count;
}
```

After

```typescript
function nextFoo(foo: Foo): Foo {
  return { ...foo, count: foo.count + 1 };
}
async function applyFoo(foo: Foo, store: FooStore, log: Log) {
  const next = nextFoo(foo);
  log.write(next);
  await store.save(next);
  return next;
}
```

### Petri Nets

- Kind: [model](25-Ontology.Schema#kind-model)
- Severity: contextual
- Scope: concurrency, workflow, verification
- Layer: [Atomic Boundary](25-Ontology.Schema#layer-atomic-boundary)

Details

Requires
[Places and Transitions](22-Ontology.Lexicon#lex-places-and-transitions)

Reinforces
[Concurrency Correctness](22-Ontology.Lexicon#lex-concurrency-correctness), [Deadlock Freedom](22-Ontology.Lexicon#lex-deadlock-freedom)

Enables
[Concurrent-Flow Modeling](22-Ontology.Lexicon#lex-concurrent-flow-modeling), [Reachability and Deadlock Analysis](22-Ontology.Lexicon#lex-reachability-and-deadlock-analysis)

In tension with
[Modeling Overhead](22-Ontology.Lexicon#lex-modeling-overhead)

Conflicts with
[Ad-Hoc Lock Ordering](22-Ontology.Lexicon#lex-ad-hoc-lock-ordering)

Contracts
[Petri Nets](23-Ontology.Algorithms#algo-petri-nets)

Tensions
[Petri Nets Modeling Overhead](25-Ontology.Schema#tension-modeling-overhead-petri-nets)

Violated by
concurrent resource flows coordinated by hand-reasoned lock ordering

Detected by
deadlocks or lost tokens found only at runtime

Measured by
unreachable or deadlock-prone markings

Refactored by
Model concurrent flow as a Petri net and analyze reachability

Enforced by
concurrency model review

Before

```typescript
acquire(a);
acquire(b);
work();
release(b);
release(a);
```

After

```typescript
const net = petriNet({
  places: { idle: 1, aHeld: 0, bHeld: 0 },
  transitions: [
    { name: "takeA", consume: { idle: 1 }, produce: { aHeld: 1 } },
    { name: "takeB", consume: { aHeld: 1 }, produce: { bHeld: 1 } },
  ],
});
assertNoDeadlock(reachableMarkings(net));
```

---

[Glossary](20-Architecture.Glossary) · [Lexicon](22-Ontology.Lexicon)

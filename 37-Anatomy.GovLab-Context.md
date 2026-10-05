# GovLab Context — Anatomy — Bane's Lab

> A member holding 291 files, 72984 lines of code, 1865 definitions and 798 call edges.

Canonical: https://banes-lab.com/anatomy/context

# The Anatomy

Source trees, walks and definitions

# GovLab Context

[View on GitHub](https://github.com/Varietyz/Disciplined-AI-Software-Development/tree/main/infrastructure/govlab.context)

## Files

- [root](#folder-context)

- [configuration](#folder-context-configuration)

- [algorithm](#folder-context-configuration-algorithm)

- [data](#folder-context-configuration-algorithm-data)

- [agent.generator.data.json](#file-context-configuration-algorithm-data-agent-generator-data-json)
- [agent.orchestration.data.json](#file-context-configuration-algorithm-data-agent-orchestration-data-json)
- [anti-pattern.data.json](#file-context-configuration-algorithm-data-anti-pattern-data-json)
- [architecture.data.json](#file-context-configuration-algorithm-data-architecture-data-json)
- [architecture.graph.data.json](#file-context-configuration-algorithm-data-architecture-graph-data-json)
- [architecture.layer.data.json](#file-context-configuration-algorithm-data-architecture-layer-data-json)
- [architecture.rule.data.json](#file-context-configuration-algorithm-data-architecture-rule-data-json)
- [automation.data.json](#file-context-configuration-algorithm-data-automation-data-json)
- [canon.data.json](#file-context-configuration-algorithm-data-canon-data-json)
- [checklist.data.json](#file-context-configuration-algorithm-data-checklist-data-json)
- [code.validation.data.json](#file-context-configuration-algorithm-data-code-validation-data-json)
- [context.validation.data.json](#file-context-configuration-algorithm-data-context-validation-data-json)
- [coordination.data.json](#file-context-configuration-algorithm-data-coordination-data-json)
- [coverage.data.json](#file-context-configuration-algorithm-data-coverage-data-json)
- [grammar.data.json](#file-context-configuration-algorithm-data-grammar-data-json)
- [pattern.data.json](#file-context-configuration-algorithm-data-pattern-data-json)
- [persona.data.json](#file-context-configuration-algorithm-data-persona-data-json)
- [plan.loop.data.json](#file-context-configuration-algorithm-data-plan-loop-data-json)
- [quality.data.json](#file-context-configuration-algorithm-data-quality-data-json)
- [response.data.json](#file-context-configuration-algorithm-data-response-data-json)
- [style.data.json](#file-context-configuration-algorithm-data-style-data-json)
- [taxonomy.data.json](#file-context-configuration-algorithm-data-taxonomy-data-json)
- [generated](#folder-context-configuration-algorithm-generated)

- [symbol.generated.json](#file-context-configuration-algorithm-generated-symbol-generated-json)
- [configs](#folder-context-configuration-configs)

- [invocation.config.ts](#file-context-configuration-configs-invocation-config-ts)
- [constants](#folder-context-configuration-constants)

- [algorithm.constants.ts](#file-context-configuration-constants-algorithm-constants-ts)
- [architecture.constants.ts](#file-context-configuration-constants-architecture-constants-ts)
- [check.constants.ts](#file-context-configuration-constants-check-constants-ts)
- [concept.constants.ts](#file-context-configuration-constants-concept-constants-ts)
- [document.constants.ts](#file-context-configuration-constants-document-constants-ts)
- [field.constants.ts](#file-context-configuration-constants-field-constants-ts)
- [grammar.constants.ts](#file-context-configuration-constants-grammar-constants-ts)
- [identifier.constants.ts](#file-context-configuration-constants-identifier-constants-ts)
- [invocation.constants.ts](#file-context-configuration-constants-invocation-constants-ts)
- [kind.constants.ts](#file-context-configuration-constants-kind-constants-ts)
- [layer.constants.ts](#file-context-configuration-constants-layer-constants-ts)
- [lexicon.constants.ts](#file-context-configuration-constants-lexicon-constants-ts)
- [ontology.constants.ts](#file-context-configuration-constants-ontology-constants-ts)
- [reason.constants.ts](#file-context-configuration-constants-reason-constants-ts)
- [record.constants.ts](#file-context-configuration-constants-record-constants-ts)
- [reference.constants.ts](#file-context-configuration-constants-reference-constants-ts)
- [template.constants.ts](#file-context-configuration-constants-template-constants-ts)
- [vocabulary.constants.ts](#file-context-configuration-constants-vocabulary-constants-ts)
- [grammar](#folder-context-configuration-grammar)

- [data](#folder-context-configuration-grammar-data)

- [bnf.data.json](#file-context-configuration-grammar-data-bnf-data-json)
- [document.kind.data.json](#file-context-configuration-grammar-data-document-kind-data-json)
- [keyword.data.json](#file-context-configuration-grammar-data-keyword-data-json)
- [template.agent.data.json](#file-context-configuration-grammar-data-template-agent-data-json)
- [template.audit.data.json](#file-context-configuration-grammar-data-template-audit-data-json)
- [template.checklist.data.json](#file-context-configuration-grammar-data-template-checklist-data-json)
- [template.composition.data.json](#file-context-configuration-grammar-data-template-composition-data-json)
- [template.debug.data.json](#file-context-configuration-grammar-data-template-debug-data-json)
- [template.distillation.data.json](#file-context-configuration-grammar-data-template-distillation-data-json)
- [template.translation.data.json](#file-context-configuration-grammar-data-template-translation-data-json)
- [template.verification.data.json](#file-context-configuration-grammar-data-template-verification-data-json)
- [template.workflow.data.json](#file-context-configuration-grammar-data-template-workflow-data-json)
- [layer](#folder-context-configuration-layer)

- [data](#folder-context-configuration-layer-data)

- [graph.data.json](#file-context-configuration-layer-data-graph-data-json)
- [index.data.json](#file-context-configuration-layer-data-index-data-json)
- [tension.data.json](#file-context-configuration-layer-data-tension-data-json)
- [lexicon](#folder-context-configuration-lexicon)

- [data](#folder-context-configuration-lexicon-data)

- [architecture.domain.data.json](#file-context-configuration-lexicon-data-architecture-domain-data-json)
- [binding.data.json](#file-context-configuration-lexicon-data-binding-data-json)
- [causality.data.json](#file-context-configuration-lexicon-data-causality-data-json)
- [check.data.json](#file-context-configuration-lexicon-data-check-data-json)
- [concern.application.data.json](#file-context-configuration-lexicon-data-concern-application-data-json)
- [concern.domain.data.json](#file-context-configuration-lexicon-data-concern-domain-data-json)
- [concern.infrastructure.data.json](#file-context-configuration-lexicon-data-concern-infrastructure-data-json)
- [concern.operations.data.json](#file-context-configuration-lexicon-data-concern-operations-data-json)
- [concern.processing.data.json](#file-context-configuration-lexicon-data-concern-processing-data-json)
- [concern.product.data.json](#file-context-configuration-lexicon-data-concern-product-data-json)
- [concern.refusal.data.json](#file-context-configuration-lexicon-data-concern-refusal-data-json)
- [concern.runtime.data.json](#file-context-configuration-lexicon-data-concern-runtime-data-json)
- [contract.data.json](#file-context-configuration-lexicon-data-contract-data-json)
- [coordination.data.json](#file-context-configuration-lexicon-data-coordination-data-json)
- [correctness.data.json](#file-context-configuration-lexicon-data-correctness-data-json)
- [deployment.data.json](#file-context-configuration-lexicon-data-deployment-data-json)
- [design.modular.data.json](#file-context-configuration-lexicon-data-design-modular-data-json)
- [design.solid.data.json](#file-context-configuration-lexicon-data-design-solid-data-json)
- [event.data.json](#file-context-configuration-lexicon-data-event-data-json)
- [failure.data.json](#file-context-configuration-lexicon-data-failure-data-json)
- [governance.review.data.json](#file-context-configuration-lexicon-data-governance-review-data-json)
- [metadata.data.json](#file-context-configuration-lexicon-data-metadata-data-json)
- [metaprogramming.data.json](#file-context-configuration-lexicon-data-metaprogramming-data-json)
- [model.data.json](#file-context-configuration-lexicon-data-model-data-json)
- [observability.data.json](#file-context-configuration-lexicon-data-observability-data-json)
- [pattern.behavioral.data.json](#file-context-configuration-lexicon-data-pattern-behavioral-data-json)
- [pattern.creational.data.json](#file-context-configuration-lexicon-data-pattern-creational-data-json)
- [pattern.structural.data.json](#file-context-configuration-lexicon-data-pattern-structural-data-json)
- [performance.data.json](#file-context-configuration-lexicon-data-performance-data-json)
- [pipeline.data.json](#file-context-configuration-lexicon-data-pipeline-data-json)
- [plugin.data.json](#file-context-configuration-lexicon-data-plugin-data-json)
- [quality.data.json](#file-context-configuration-lexicon-data-quality-data-json)
- [recovery.data.json](#file-context-configuration-lexicon-data-recovery-data-json)
- [schema.data.json](#file-context-configuration-lexicon-data-schema-data-json)
- [security.data.json](#file-context-configuration-lexicon-data-security-data-json)
- [style.architecture.data.json](#file-context-configuration-lexicon-data-style-architecture-data-json)
- [surface.coordination.data.json](#file-context-configuration-lexicon-data-surface-coordination-data-json)
- [taxonomy.data.json](#file-context-configuration-lexicon-data-taxonomy-data-json)
- [transaction.data.json](#file-context-configuration-lexicon-data-transaction-data-json)
- [vocabulary.data.json](#file-context-configuration-lexicon-data-vocabulary-data-json)
- [principle](#folder-context-configuration-principle)

- [data](#folder-context-configuration-principle-data)

- [anti-pattern.data.json](#file-context-configuration-principle-data-anti-pattern-data-json)
- [architecture.domain.data.json](#file-context-configuration-principle-data-architecture-domain-data-json)
- [binding.data.json](#file-context-configuration-principle-data-binding-data-json)
- [causality.data.json](#file-context-configuration-principle-data-causality-data-json)
- [contract.data.json](#file-context-configuration-principle-data-contract-data-json)
- [coordination.data.json](#file-context-configuration-principle-data-coordination-data-json)
- [correctness.data.json](#file-context-configuration-principle-data-correctness-data-json)
- [deployment.data.json](#file-context-configuration-principle-data-deployment-data-json)
- [design.modular.data.json](#file-context-configuration-principle-data-design-modular-data-json)
- [design.solid.data.json](#file-context-configuration-principle-data-design-solid-data-json)
- [event.data.json](#file-context-configuration-principle-data-event-data-json)
- [failure.data.json](#file-context-configuration-principle-data-failure-data-json)
- [governance.review.data.json](#file-context-configuration-principle-data-governance-review-data-json)
- [metadata.data.json](#file-context-configuration-principle-data-metadata-data-json)
- [metaprogramming.data.json](#file-context-configuration-principle-data-metaprogramming-data-json)
- [model.data.json](#file-context-configuration-principle-data-model-data-json)
- [observability.data.json](#file-context-configuration-principle-data-observability-data-json)
- [pattern.behavioral.data.json](#file-context-configuration-principle-data-pattern-behavioral-data-json)
- [pattern.creational.data.json](#file-context-configuration-principle-data-pattern-creational-data-json)
- [pattern.structural.data.json](#file-context-configuration-principle-data-pattern-structural-data-json)
- [performance.data.json](#file-context-configuration-principle-data-performance-data-json)
- [pipeline.data.json](#file-context-configuration-principle-data-pipeline-data-json)
- [plugin.data.json](#file-context-configuration-principle-data-plugin-data-json)
- [recovery.data.json](#file-context-configuration-principle-data-recovery-data-json)
- [schema.data.json](#file-context-configuration-principle-data-schema-data-json)
- [security.data.json](#file-context-configuration-principle-data-security-data-json)
- [style.architecture.data.json](#file-context-configuration-principle-data-style-architecture-data-json)
- [surface.coordination.data.json](#file-context-configuration-principle-data-surface-coordination-data-json)
- [taxonomy.data.json](#file-context-configuration-principle-data-taxonomy-data-json)
- [transaction.data.json](#file-context-configuration-principle-data-transaction-data-json)
- [reason](#folder-context-configuration-reason)

- [data](#folder-context-configuration-reason-data)

- [axis.data.json](#file-context-configuration-reason-data-axis-data-json)
- [axis.universal.data.json](#file-context-configuration-reason-data-axis-universal-data-json)
- [dimension.data.json](#file-context-configuration-reason-data-dimension-data-json)
- [failure.data.json](#file-context-configuration-reason-data-failure-data-json)
- [index.data.json](#file-context-configuration-reason-data-index-data-json)
- [invariant.data.json](#file-context-configuration-reason-data-invariant-data-json)
- [layer.data.json](#file-context-configuration-reason-data-layer-data-json)
- [lens.data.json](#file-context-configuration-reason-data-lens-data-json)
- [link.data.json](#file-context-configuration-reason-data-link-data-json)
- [loop.derivation.data.json](#file-context-configuration-reason-data-loop-derivation-data-json)
- [math.domain.data.json](#file-context-configuration-reason-data-math-domain-data-json)
- [math.kind.data.json](#file-context-configuration-reason-data-math-kind-data-json)
- [mode.data.json](#file-context-configuration-reason-data-mode-data-json)
- [model.data.json](#file-context-configuration-reason-data-model-data-json)
- [node.data.json](#file-context-configuration-reason-data-node-data-json)
- [pattern.kind.data.json](#file-context-configuration-reason-data-pattern-kind-data-json)
- [representation.data.json](#file-context-configuration-reason-data-representation-data-json)
- [substrate.data.json](#file-context-configuration-reason-data-substrate-data-json)
- [surface.data.json](#file-context-configuration-reason-data-surface-data-json)
- [technique.data.json](#file-context-configuration-reason-data-technique-data-json)
- [schemas](#folder-context-configuration-schemas)

- [algorithm.schema.ts](#file-context-configuration-schemas-algorithm-schema-ts)
- [architecture.schema.ts](#file-context-configuration-schemas-architecture-schema-ts)
- [grammar.schema.ts](#file-context-configuration-schemas-grammar-schema-ts)
- [lexicon.schema.ts](#file-context-configuration-schemas-lexicon-schema-ts)
- [ontology.schema.ts](#file-context-configuration-schemas-ontology-schema-ts)
- [reason.schema.ts](#file-context-configuration-schemas-reason-schema-ts)
- [strings](#folder-context-configuration-strings)

- [algorithm.strings.ts](#file-context-configuration-strings-algorithm-strings-ts)
- [architecture.strings.ts](#file-context-configuration-strings-architecture-strings-ts)
- [field.strings.ts](#file-context-configuration-strings-field-strings-ts)
- [grammar.strings.ts](#file-context-configuration-strings-grammar-strings-ts)
- [layer.strings.ts](#file-context-configuration-strings-layer-strings-ts)
- [lexicon.strings.ts](#file-context-configuration-strings-lexicon-strings-ts)
- [ontology.report.strings.ts](#file-context-configuration-strings-ontology-report-strings-ts)
- [ontology.strings.ts](#file-context-configuration-strings-ontology-strings-ts)
- [reason.strings.ts](#file-context-configuration-strings-reason-strings-ts)
- [validation.report.strings.ts](#file-context-configuration-strings-validation-report-strings-ts)
- [validation.strings.ts](#file-context-configuration-strings-validation-strings-ts)
- [core](#folder-context-core)

- [analyzers](#folder-context-core-analyzers)

- [algorithm.analyzer.ts](#file-context-core-analyzers-algorithm-analyzer-ts)
- [check.analyzer.ts](#file-context-core-analyzers-check-analyzer-ts)
- [template.analyzer.ts](#file-context-core-analyzers-template-analyzer-ts)
- [classifiers](#folder-context-core-classifiers)

- [vocabulary.classifier.ts](#file-context-core-classifiers-vocabulary-classifier-ts)
- [converters](#folder-context-core-converters)

- [algorithm.index.converter.ts](#file-context-core-converters-algorithm-index-converter-ts)
- [base.converter.ts](#file-context-core-converters-base-converter-ts)
- [check.converter.ts](#file-context-core-converters-check-converter-ts)
- [identifier.converter.ts](#file-context-core-converters-identifier-converter-ts)
- [text.converter.ts](#file-context-core-converters-text-converter-ts)
- [factories](#folder-context-core-factories)

- [algorithm.factory.ts](#file-context-core-factories-algorithm-factory-ts)
- [architecture.factory.ts](#file-context-core-factories-architecture-factory-ts)
- [check.factory.ts](#file-context-core-factories-check-factory-ts)
- [context.factory.ts](#file-context-core-factories-context-factory-ts)
- [field.factory.ts](#file-context-core-factories-field-factory-ts)
- [grammar.factory.ts](#file-context-core-factories-grammar-factory-ts)
- [layer.factory.ts](#file-context-core-factories-layer-factory-ts)
- [lexicon.factory.ts](#file-context-core-factories-lexicon-factory-ts)
- [ontology.factory.ts](#file-context-core-factories-ontology-factory-ts)
- [reason.factory.ts](#file-context-core-factories-reason-factory-ts)
- [formatters](#folder-context-core-formatters)

- [ontology.formatter.ts](#file-context-core-formatters-ontology-formatter-ts)
- [ontology.report.formatter.ts](#file-context-core-formatters-ontology-report-formatter-ts)
- [validation.formatter.ts](#file-context-core-formatters-validation-formatter-ts)
- [guards](#folder-context-core-guards)

- [context.guard.ts](#file-context-core-guards-context-guard-ts)
- [loaders](#folder-context-core-loaders)

- [algorithm.loader.ts](#file-context-core-loaders-algorithm-loader-ts)
- [architecture.loader.ts](#file-context-core-loaders-architecture-loader-ts)
- [check.loader.ts](#file-context-core-loaders-check-loader-ts)
- [document.loader.ts](#file-context-core-loaders-document-loader-ts)
- [grammar.loader.ts](#file-context-core-loaders-grammar-loader-ts)
- [layer.loader.ts](#file-context-core-loaders-layer-loader-ts)
- [lexicon.loader.ts](#file-context-core-loaders-lexicon-loader-ts)
- [ontology.loader.ts](#file-context-core-loaders-ontology-loader-ts)
- [reason.loader.ts](#file-context-core-loaders-reason-loader-ts)
- [matchers](#folder-context-core-matchers)

- [algorithm.matcher.ts](#file-context-core-matchers-algorithm-matcher-ts)
- [architecture.matcher.ts](#file-context-core-matchers-architecture-matcher-ts)
- [filename.matcher.ts](#file-context-core-matchers-filename-matcher-ts)
- [lexicon.matcher.ts](#file-context-core-matchers-lexicon-matcher-ts)
- [normalizers](#folder-context-core-normalizers)

- [algorithm.normalizer.ts](#file-context-core-normalizers-algorithm-normalizer-ts)
- [architecture.normalizer.ts](#file-context-core-normalizers-architecture-normalizer-ts)
- [field.normalizer.ts](#file-context-core-normalizers-field-normalizer-ts)
- [grammar.normalizer.ts](#file-context-core-normalizers-grammar-normalizer-ts)
- [layer.normalizer.ts](#file-context-core-normalizers-layer-normalizer-ts)
- [lexicon.normalizer.ts](#file-context-core-normalizers-lexicon-normalizer-ts)
- [reason.normalizer.ts](#file-context-core-normalizers-reason-normalizer-ts)
- [reason.surface.normalizer.ts](#file-context-core-normalizers-reason-surface-normalizer-ts)
- [vocabulary.normalizer.ts](#file-context-core-normalizers-vocabulary-normalizer-ts)
- [observers](#folder-context-core-observers)

- [record.observer.ts](#file-context-core-observers-record-observer-ts)
- [parsers](#folder-context-core-parsers)

- [check.parser.ts](#file-context-core-parsers-check-parser-ts)
- [document.parser.ts](#file-context-core-parsers-document-parser-ts)
- [invariant.parser.ts](#file-context-core-parsers-invariant-parser-ts)
- [metadata.parser.ts](#file-context-core-parsers-metadata-parser-ts)
- [node.parser.ts](#file-context-core-parsers-node-parser-ts)
- [predicates](#folder-context-core-predicates)

- [algorithm.predicate.ts](#file-context-core-predicates-algorithm-predicate-ts)
- [check.predicate.ts](#file-context-core-predicates-check-predicate-ts)
- [field.predicate.ts](#file-context-core-predicates-field-predicate-ts)
- [record.predicate.ts](#file-context-core-predicates-record-predicate-ts)
- [registries](#folder-context-core-registries)

- [context.registry.ts](#file-context-core-registries-context-registry-ts)
- [ontology.registry.ts](#file-context-core-registries-ontology-registry-ts)
- [reporters](#folder-context-core-reporters)

- [ontology.reporter.ts](#file-context-core-reporters-ontology-reporter-ts)
- [resolvers](#folder-context-core-resolvers)

- [layer.resolver.ts](#file-context-core-resolvers-layer-resolver-ts)
- [reason.resolver.ts](#file-context-core-resolvers-reason-resolver-ts)
- [reference.resolver.ts](#file-context-core-resolvers-reference-resolver-ts)
- [template.resolver.ts](#file-context-core-resolvers-template-resolver-ts)
- [selectors](#folder-context-core-selectors)

- [check.selector.ts](#file-context-core-selectors-check-selector-ts)
- [document.selector.ts](#file-context-core-selectors-document-selector-ts)
- [field.selector.ts](#file-context-core-selectors-field-selector-ts)
- [grammar.selector.ts](#file-context-core-selectors-grammar-selector-ts)
- [lexicon.selector.ts](#file-context-core-selectors-lexicon-selector-ts)
- [pattern.selector.ts](#file-context-core-selectors-pattern-selector-ts)
- [reason.selector.ts](#file-context-core-selectors-reason-selector-ts)
- [vocabulary.selector.ts](#file-context-core-selectors-vocabulary-selector-ts)
- [stores](#folder-context-core-stores)

- [algorithm.store.ts](#file-context-core-stores-algorithm-store-ts)
- [architecture.store.ts](#file-context-core-stores-architecture-store-ts)
- [check.store.ts](#file-context-core-stores-check-store-ts)
- [lexicon.store.ts](#file-context-core-stores-lexicon-store-ts)
- [ontology.store.ts](#file-context-core-stores-ontology-store-ts)
- [validators](#folder-context-core-validators)

- [algorithm.derivation.validator.ts](#file-context-core-validators-algorithm-derivation-validator-ts)
- [algorithm.reason.validator.ts](#file-context-core-validators-algorithm-reason-validator-ts)
- [algorithm.reference.validator.ts](#file-context-core-validators-algorithm-reference-validator-ts)
- [algorithm.validator.ts](#file-context-core-validators-algorithm-validator-ts)
- [alias.validator.ts](#file-context-core-validators-alias-validator-ts)
- [architecture.validator.ts](#file-context-core-validators-architecture-validator-ts)
- [check.validator.ts](#file-context-core-validators-check-validator-ts)
- [concept.validator.ts](#file-context-core-validators-concept-validator-ts)
- [document.validator.ts](#file-context-core-validators-document-validator-ts)
- [exemplar.validator.ts](#file-context-core-validators-exemplar-validator-ts)
- [field.validator.ts](#file-context-core-validators-field-validator-ts)
- [grammar.reference.validator.ts](#file-context-core-validators-grammar-reference-validator-ts)
- [grammar.validator.ts](#file-context-core-validators-grammar-validator-ts)
- [kind.validator.ts](#file-context-core-validators-kind-validator-ts)
- [lexicon.validator.ts](#file-context-core-validators-lexicon-validator-ts)
- [node.validator.ts](#file-context-core-validators-node-validator-ts)
- [ontology.validator.ts](#file-context-core-validators-ontology-validator-ts)
- [reason.reference.validator.ts](#file-context-core-validators-reason-reference-validator-ts)
- [reason.validator.ts](#file-context-core-validators-reason-validator-ts)
- [record.validator.ts](#file-context-core-validators-record-validator-ts)
- [repair.validator.ts](#file-context-core-validators-repair-validator-ts)
- [syntax.validator.ts](#file-context-core-validators-syntax-validator-ts)
- [tension.validator.ts](#file-context-core-validators-tension-validator-ts)
- [vocabulary.validator.ts](#file-context-core-validators-vocabulary-validator-ts)
- [runtime](#folder-context-runtime)

- [entrypoints](#folder-context-runtime-entrypoints)

- [algorithm.entrypoint.ts](#file-context-runtime-entrypoints-algorithm-entrypoint-ts)
- [grammar.entrypoint.ts](#file-context-runtime-entrypoints-grammar-entrypoint-ts)
- [ontology.entrypoint.ts](#file-context-runtime-entrypoints-ontology-entrypoint-ts)
- [types](#folder-context-types)

- [algorithm.types.ts](#file-context-types-algorithm-types-ts)
- [architecture.types.ts](#file-context-types-architecture-types-ts)
- [check.types.ts](#file-context-types-check-types-ts)
- [concept.types.ts](#file-context-types-concept-types-ts)
- [context.types.ts](#file-context-types-context-types-ts)
- [field.types.ts](#file-context-types-field-types-ts)
- [grammar.document.types.ts](#file-context-types-grammar-document-types-ts)
- [grammar.types.ts](#file-context-types-grammar-types-ts)
- [layer.types.ts](#file-context-types-layer-types-ts)
- [lexicon.types.ts](#file-context-types-lexicon-types-ts)
- [ontology.types.ts](#file-context-types-ontology-types-ts)
- [reason.concept.types.ts](#file-context-types-reason-concept-types-ts)
- [reason.node.types.ts](#file-context-types-reason-node-types-ts)
- [reason.surface.types.ts](#file-context-types-reason-surface-types-ts)
- [reason.types.ts](#file-context-types-reason-types-ts)
- [record.types.ts](#file-context-types-record-types-ts)
- [reference.types.ts](#file-context-types-reference-types-ts)
- [validation.types.ts](#file-context-types-validation-types-ts)
- [vocabulary.types.ts](#file-context-types-vocabulary-types-ts)
- [_manifest.json](#file-context-manifest-json)
- [index.ts](#file-context-index-ts)
- [package.json](#file-context-package-json)
- [README.md](#file-context-readme-md)
- [tsconfig.json](#file-context-tsconfig-json)
- [tsconfig.base.json](#file-context-tsconfig-base-json)

## root

A **member** holding **291** files, **72984** lines of code, **1865** definitions and **798** call edges.

### Stats

Files 291

Lines of code 72984

Blank lines 1312

Bytes 3395983

Definitions 1865

Exported 1206

Callable 653

Call edges 798

isolated flow 1345

leaf flow 233

relay flow 153

entry flow 134

Findings no anomalies

the folder's walk 146 steps

### Folders

[configuration](#folder-context-configuration)

A **container** holding **164** files, **64759** lines of code, **483** definitions and **4** call edges.

[core](#folder-context-core)

A **container** holding **99** files, **6280** lines of code, **1164** definitions and **794** call edges.

[runtime](#folder-context-runtime)

A **container** holding **3** files, **93** lines of code, **14** definitions and **0** call edges.

[types](#folder-context-types)

A **container** holding **19** files, **1376** lines of code, **204** definitions and **0** call edges.

### Files

[_manifest.json](#file-context-manifest-json)

- outside the naming grammar
- 136 lines of code
- 0 definitions
- 0 call edges

[index.ts](#file-context-index-ts)

- outside the naming grammar
- 53 lines of code
- 0 definitions
- 0 call edges

[package.json](#file-context-package-json)

- outside the naming grammar
- 29 lines of code
- 0 definitions
- 0 call edges

[README.md](#file-context-readme-md)

- outside the naming grammar
- generated on build
- boundary document
- 211 lines of code
- 0 definitions
- 0 call edges

[tsconfig.json](#file-context-tsconfig-json)

- outside the naming grammar
- 11 lines of code
- 0 definitions
- 0 call edges

[tsconfig.base.json](#file-context-tsconfig-base-json)

- outside the naming grammar
- inherited from above the member
- 36 lines of code
- 0 definitions
- 0 call edges

[root](#folder-context)

## _manifest.json

- outside the naming grammar

### Stats

Files 1

Lines of code 136

Blank lines 0

Bytes 22869

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.7a398e546dd5ee310b47d1da93dd77f5d97e51d008b982980bb7204b8ec6fe7d.generated.txt)

[root](#folder-context)

## index.ts

- outside the naming grammar

### Stats

Files 1

Lines of code 53

Blank lines 0

Bytes 3302

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

the file's walk 146 steps

### Syntax kinds

export_specifier 73

identifier 73

export_statement 42

export_clause 42

string 42

string_fragment 42

program 1

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.0dc489340d8e315265cebb5267b89aa907fcd0e92dbd94e881189614f21c2148.generated.txt)

[root](#folder-context)

## package.json

- outside the naming grammar

### Stats

Files 1

Lines of code 29

Blank lines 0

Bytes 933

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.900799264ece5c00bf0cb724287ec2bfb4e9b7b233759ed5a61d688436c71750.generated.txt)

[root](#folder-context)

## README.md

- outside the naming grammar
- generated on build
- boundary document

### Stats

Files 1

Lines of code 211

Blank lines 65

Bytes 26816

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

### Document

Headings 15

Mermaid blocks 0

Path references 29

Reference constructs 0

Frontmatter fields 0

spine:1
**spine** · document has no --- frontmatter header

bare-path:60
**conventions** · path in prose must be a code span — expected: `_code.info.generated/mermaid-charts.generated.md`

The source is served as text at [the document](https://banes-lab.com/static/source/generated/source.82843e99588acf393ff65c68e6b0592e101b66ce61fef12f3dd91cced22798df.generated.txt)

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.82843e99588acf393ff65c68e6b0592e101b66ce61fef12f3dd91cced22798df.generated.txt)

[root](#folder-context)

## tsconfig.json

- outside the naming grammar

### Stats

Files 1

Lines of code 11

Blank lines 0

Bytes 256

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.09b66f4997290088dd50bfd09d1e760bb17eb8068f4a92f0a2ed64d3cb67f248.generated.txt)

[root](#folder-context)

## tsconfig.base.json

- outside the naming grammar
- inherited from above the member

### Stats

Files 1

Lines of code 36

Blank lines 0

Bytes 1218

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.00151b1910aba049ec2b7f4abec0275996b93d456b095cf573e2d1fbfad87396.generated.txt)

[root](#folder-context)

## configuration

A **container** holding **164** files, **64759** lines of code, **483** definitions and **4** call edges.

### Stats

Files 164

Lines of code 64759

Blank lines 431

Bytes 3021213

Definitions 483

Exported 443

Callable 121

Call edges 4

isolated flow 393

leaf flow 86

relay flow 3

entry flow 1

Findings no anomalies

### Folders

[algorithm](#folder-context-configuration-algorithm)

A **subject** holding **23** files, **25168** lines of code, **0** definitions and **0** call edges.

[configs](#folder-context-configuration-configs)

A **concern** on the **infrastructure** layer holding **1** file, **35** lines of code, **5** definitions and **0** call edges.

[constants](#folder-context-configuration-constants)

A **concern** on the **infrastructure** layer holding **18** files, **716** lines of code, **276** definitions and **1** call edge.

[grammar](#folder-context-configuration-grammar)

A **subject** holding **12** files, **3317** lines of code, **0** definitions and **0** call edges.

[layer](#folder-context-configuration-layer)

A **subject** holding **3** files, **252** lines of code, **0** definitions and **0** call edges.

[lexicon](#folder-context-configuration-lexicon)

A **subject** holding **40** files, **12158** lines of code, **0** definitions and **0** call edges.

[principle](#folder-context-configuration-principle)

A **subject** holding **30** files, **19449** lines of code, **0** definitions and **0** call edges.

[reason](#folder-context-configuration-reason)

A **subject** holding **20** files, **2690** lines of code, **0** definitions and **0** call edges.

[schemas](#folder-context-configuration-schemas)

A **concern** on the **infrastructure** layer holding **6** files, **319** lines of code, **29** definitions and **0** call edges.

[strings](#folder-context-configuration-strings)

A **concern** on the **product** layer holding **11** files, **655** lines of code, **173** definitions and **3** call edges.

[root](#folder-context) [configuration](#folder-context-configuration)

## algorithm

A **subject** holding **23** files, **25168** lines of code, **0** definitions and **0** call edges.

### Stats

Files 23

Lines of code 25168

Blank lines 0

Bytes 1140850

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

### Folders

[data](#folder-context-configuration-algorithm-data)

A **concern** on the **domain** layer holding **22** files, **17129** lines of code, **0** definitions and **0** call edges.

[generated](#folder-context-configuration-algorithm-generated)

A **subject** holding **1** file, **8039** lines of code, **0** definitions and **0** call edges.

[root](#folder-context) [configuration](#folder-context-configuration) [algorithm](#folder-context-configuration-algorithm)

## data

A **concern** on the **domain** layer holding **22** files, **17129** lines of code, **0** definitions and **0** call edges.

### Stats

Files 22

Lines of code 17129

Blank lines 0

Bytes 860087

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

### Files

[agent.generator.data.json](#file-context-configuration-algorithm-data-agent-generator-data-json)

- Subject: agent
- Concern: data
- Variant: generator
- Layer: domain
- 1050 lines of code
- 0 definitions
- 0 call edges

[agent.orchestration.data.json](#file-context-configuration-algorithm-data-agent-orchestration-data-json)

- Subject: agent
- Concern: data
- Variant: orchestration
- Layer: domain
- 1127 lines of code
- 0 definitions
- 0 call edges

[anti-pattern.data.json](#file-context-configuration-algorithm-data-anti-pattern-data-json)

- Subject: anti-pattern
- Concern: data
- Layer: domain
- 293 lines of code
- 0 definitions
- 0 call edges

[architecture.data.json](#file-context-configuration-algorithm-data-architecture-data-json)

- Subject: architecture
- Concern: data
- Layer: domain
- 1647 lines of code
- 0 definitions
- 0 call edges

[architecture.graph.data.json](#file-context-configuration-algorithm-data-architecture-graph-data-json)

- Subject: architecture
- Concern: data
- Variant: graph
- Layer: domain
- 1444 lines of code
- 0 definitions
- 0 call edges

[architecture.layer.data.json](#file-context-configuration-algorithm-data-architecture-layer-data-json)

- Subject: architecture
- Concern: data
- Variant: layer
- Layer: domain
- 392 lines of code
- 0 definitions
- 0 call edges

[architecture.rule.data.json](#file-context-configuration-algorithm-data-architecture-rule-data-json)

- Subject: architecture
- Concern: data
- Variant: rule
- Layer: domain
- 1417 lines of code
- 0 definitions
- 0 call edges

[automation.data.json](#file-context-configuration-algorithm-data-automation-data-json)

- Subject: automation
- Concern: data
- Layer: domain
- 1026 lines of code
- 0 definitions
- 0 call edges

[canon.data.json](#file-context-configuration-algorithm-data-canon-data-json)

- Subject: canon
- Concern: data
- Layer: domain
- 972 lines of code
- 0 definitions
- 0 call edges

[checklist.data.json](#file-context-configuration-algorithm-data-checklist-data-json)

- Subject: checklist
- Concern: data
- Layer: domain
- 1537 lines of code
- 0 definitions
- 0 call edges

[code.validation.data.json](#file-context-configuration-algorithm-data-code-validation-data-json)

- Subject: code
- Concern: data
- Variant: validation
- Layer: domain
- 804 lines of code
- 0 definitions
- 0 call edges

[context.validation.data.json](#file-context-configuration-algorithm-data-context-validation-data-json)

- Subject: context
- Concern: data
- Variant: validation
- Layer: domain
- 721 lines of code
- 0 definitions
- 0 call edges

[coordination.data.json](#file-context-configuration-algorithm-data-coordination-data-json)

- Subject: coordination
- Concern: data
- Layer: domain
- 168 lines of code
- 0 definitions
- 0 call edges

[coverage.data.json](#file-context-configuration-algorithm-data-coverage-data-json)

- Subject: coverage
- Concern: data
- Layer: domain
- 400 lines of code
- 0 definitions
- 0 call edges

[grammar.data.json](#file-context-configuration-algorithm-data-grammar-data-json)

- Subject: grammar
- Concern: data
- Layer: domain
- 552 lines of code
- 0 definitions
- 0 call edges

[pattern.data.json](#file-context-configuration-algorithm-data-pattern-data-json)

- Subject: pattern
- Concern: data
- Layer: domain
- 1219 lines of code
- 0 definitions
- 0 call edges

[persona.data.json](#file-context-configuration-algorithm-data-persona-data-json)

- Subject: persona
- Concern: data
- Layer: domain
- 373 lines of code
- 0 definitions
- 0 call edges

[plan.loop.data.json](#file-context-configuration-algorithm-data-plan-loop-data-json)

- Subject: plan
- Concern: data
- Variant: loop
- Layer: domain
- 279 lines of code
- 0 definitions
- 0 call edges

[quality.data.json](#file-context-configuration-algorithm-data-quality-data-json)

- Subject: quality
- Concern: data
- Layer: domain
- 361 lines of code
- 0 definitions
- 0 call edges

[response.data.json](#file-context-configuration-algorithm-data-response-data-json)

- Subject: response
- Concern: data
- Layer: domain
- 232 lines of code
- 0 definitions
- 0 call edges

[style.data.json](#file-context-configuration-algorithm-data-style-data-json)

- Subject: style
- Concern: data
- Layer: domain
- 443 lines of code
- 0 definitions
- 0 call edges

[taxonomy.data.json](#file-context-configuration-algorithm-data-taxonomy-data-json)

- Subject: taxonomy
- Concern: data
- Layer: domain
- 672 lines of code
- 0 definitions
- 0 call edges

[root](#folder-context) [configuration](#folder-context-configuration) [algorithm](#folder-context-configuration-algorithm) [data](#folder-context-configuration-algorithm-data)

## agent.generator.data.json

- Subject: agent
- Concern: data
- Variant: generator
- Layer: domain

### Stats

Files 1

Lines of code 1050

Blank lines 0

Bytes 50824

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.4d9eee5911a6826d7532a60a20ba4c861dfff82e9a033206c6eef04f494d11f8.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [algorithm](#folder-context-configuration-algorithm) [data](#folder-context-configuration-algorithm-data)

## agent.orchestration.data.json

- Subject: agent
- Concern: data
- Variant: orchestration
- Layer: domain

### Stats

Files 1

Lines of code 1127

Blank lines 0

Bytes 56341

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.f4e58d9441434116c76bc398b5d3d4f983e9a5403b06ded66a4d5e22db1b62fc.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [algorithm](#folder-context-configuration-algorithm) [data](#folder-context-configuration-algorithm-data)

## anti-pattern.data.json

- Subject: anti-pattern
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 293

Blank lines 0

Bytes 16231

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.77d8359054e575b4320dc5da1fe5adefbaa552e50f1f4a9ee32c84c0ecc64c60.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [algorithm](#folder-context-configuration-algorithm) [data](#folder-context-configuration-algorithm-data)

## architecture.data.json

- Subject: architecture
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 1647

Blank lines 0

Bytes 78925

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.4e4c4c2487e9afe9f38475e7cbc714cf5db6ea0bf50dddc9dc0729f41d105b6b.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [algorithm](#folder-context-configuration-algorithm) [data](#folder-context-configuration-algorithm-data)

## architecture.graph.data.json

- Subject: architecture
- Concern: data
- Variant: graph
- Layer: domain

### Stats

Files 1

Lines of code 1444

Blank lines 0

Bytes 73707

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.cd3d82c798341ffd765c79b76866a54aa4c95485ee35ad2c1d957ec3503753fe.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [algorithm](#folder-context-configuration-algorithm) [data](#folder-context-configuration-algorithm-data)

## architecture.layer.data.json

- Subject: architecture
- Concern: data
- Variant: layer
- Layer: domain

### Stats

Files 1

Lines of code 392

Blank lines 0

Bytes 16622

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.f068e7a3b4b4365437d2d2f7eb36acf51e57ee769b496c5ea6d0e18e5ce59be8.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [algorithm](#folder-context-configuration-algorithm) [data](#folder-context-configuration-algorithm-data)

## architecture.rule.data.json

- Subject: architecture
- Concern: data
- Variant: rule
- Layer: domain

### Stats

Files 1

Lines of code 1417

Blank lines 0

Bytes 75074

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.103f6d1958169124d9f47386c84bbc5a4066446ade5156bb1ff5417ba4cc7bf1.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [algorithm](#folder-context-configuration-algorithm) [data](#folder-context-configuration-algorithm-data)

## automation.data.json

- Subject: automation
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 1026

Blank lines 0

Bytes 49425

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.1e08c18dcf8f66b05d98a1146c325c681618dc4106f05cd6c3ed81c51a8b134a.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [algorithm](#folder-context-configuration-algorithm) [data](#folder-context-configuration-algorithm-data)

## canon.data.json

- Subject: canon
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 972

Blank lines 0

Bytes 46802

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.63dea4e6f6f8f1771550be1da11d6083d20e4f5d9873d9dead8ae56d4a5345c1.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [algorithm](#folder-context-configuration-algorithm) [data](#folder-context-configuration-algorithm-data)

## checklist.data.json

- Subject: checklist
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 1537

Blank lines 0

Bytes 80619

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.12f8428d8a4a902b0c0157ff4f363a1f1f925e3d184afcb720a89d5845cddc30.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [algorithm](#folder-context-configuration-algorithm) [data](#folder-context-configuration-algorithm-data)

## code.validation.data.json

- Subject: code
- Concern: data
- Variant: validation
- Layer: domain

### Stats

Files 1

Lines of code 804

Blank lines 0

Bytes 36831

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.053201b18c70bfc0e60ee4b37e198305d86a5a1aa0f75ca4085334a15ddb2264.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [algorithm](#folder-context-configuration-algorithm) [data](#folder-context-configuration-algorithm-data)

## context.validation.data.json

- Subject: context
- Concern: data
- Variant: validation
- Layer: domain

### Stats

Files 1

Lines of code 721

Blank lines 0

Bytes 34195

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.c2da85a59a843b03f599e0376e2439f97184f42929c5e262d5f8ce18a2fe62cd.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [algorithm](#folder-context-configuration-algorithm) [data](#folder-context-configuration-algorithm-data)

## coordination.data.json

- Subject: coordination
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 168

Blank lines 0

Bytes 8965

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.0aa1ba8e2fd95a0a4a638798d9e141c9d5f74e4142d90de95b9e91b35d764b4c.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [algorithm](#folder-context-configuration-algorithm) [data](#folder-context-configuration-algorithm-data)

## coverage.data.json

- Subject: coverage
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 400

Blank lines 0

Bytes 20247

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.1b9a9666f6da7a06aa2ea8d8d54a2905cfba82a74e0bba6f8946d66ee6810d70.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [algorithm](#folder-context-configuration-algorithm) [data](#folder-context-configuration-algorithm-data)

## grammar.data.json

- Subject: grammar
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 552

Blank lines 0

Bytes 31227

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.bcd585eead7868412f6abf59dd8a714ab25a4123d0a097542bcc805c719bd365.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [algorithm](#folder-context-configuration-algorithm) [data](#folder-context-configuration-algorithm-data)

## pattern.data.json

- Subject: pattern
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 1219

Blank lines 0

Bytes 60474

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.5aa598186912c8ff98e1ced884e9204b232c0991a95250c4d70868f21a9ef61c.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [algorithm](#folder-context-configuration-algorithm) [data](#folder-context-configuration-algorithm-data)

## persona.data.json

- Subject: persona
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 373

Blank lines 0

Bytes 18746

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.4b2433a87543f6462ead0e0f18192ba7b2bcef152e466c2d9b69282b1c32eb1f.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [algorithm](#folder-context-configuration-algorithm) [data](#folder-context-configuration-algorithm-data)

## plan.loop.data.json

- Subject: plan
- Concern: data
- Variant: loop
- Layer: domain

### Stats

Files 1

Lines of code 279

Blank lines 0

Bytes 14027

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.c9c9b311cf1cdbc9882efd08306b00323bca8b84696dbd7619501b6e25fa3ab5.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [algorithm](#folder-context-configuration-algorithm) [data](#folder-context-configuration-algorithm-data)

## quality.data.json

- Subject: quality
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 361

Blank lines 0

Bytes 18281

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.11d7913d6105ec325a62f82e06ceb0ae477d0f373dd87ff2caa318033afd3c52.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [algorithm](#folder-context-configuration-algorithm) [data](#folder-context-configuration-algorithm-data)

## response.data.json

- Subject: response
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 232

Blank lines 0

Bytes 11879

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.e470695273237c97d409cd29305d2587c44ad77e37270559e7e45ccf9b10e32a.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [algorithm](#folder-context-configuration-algorithm) [data](#folder-context-configuration-algorithm-data)

## style.data.json

- Subject: style
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 443

Blank lines 0

Bytes 23912

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.2dafce25954093e74cab4f7cb5a1b0607c53d80e7bb2aee84745dbd0d0fb47fd.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [algorithm](#folder-context-configuration-algorithm) [data](#folder-context-configuration-algorithm-data)

## taxonomy.data.json

- Subject: taxonomy
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 672

Blank lines 0

Bytes 36733

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.ca01e03b97567bfa870e34b3d98d8adad813aa4a8bb680fbf979f5b991cb6b95.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [algorithm](#folder-context-configuration-algorithm)

## generated

A **subject** holding **1** file, **8039** lines of code, **0** definitions and **0** call edges.

### Stats

Files 1

Lines of code 8039

Blank lines 0

Bytes 280763

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

### Files

[symbol.generated.json](#file-context-configuration-algorithm-generated-symbol-generated-json)

- outside the naming grammar
- generated on build
- 8039 lines of code
- 0 definitions
- 0 call edges

[root](#folder-context) [configuration](#folder-context-configuration) [algorithm](#folder-context-configuration-algorithm) [generated](#folder-context-configuration-algorithm-generated)

## symbol.generated.json

- outside the naming grammar
- generated on build

### Stats

Files 1

Lines of code 8039

Blank lines 0

Bytes 280763

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-context) [configuration](#folder-context-configuration)

## configs

A **concern** on the **infrastructure** layer holding **1** file, **35** lines of code, **5** definitions and **0** call edges.

### Stats

Files 1

Lines of code 35

Blank lines 5

Bytes 1229

Definitions 5

Exported 3

Callable 1

Call edges 0

isolated flow 5

Findings no anomalies

the folder's walk 98 steps

### Files

[invocation.config.ts](#file-context-configuration-configs-invocation-config-ts)

- Subject: invocation
- Concern: config
- Layer: infrastructure
- 35 lines of code
- 5 definitions
- 0 call edges

[root](#folder-context) [configuration](#folder-context-configuration) [configs](#folder-context-configuration-configs)

## invocation.config.ts

- Subject: invocation
- Concern: config
- Layer: infrastructure

### Stats

Files 1

Lines of code 35

Blank lines 5

Bytes 1229

Definitions 5

Exported 3

Callable 1

Call edges 0

isolated flow 5

Findings no anomalies

entrypointOf:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

STRICT:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RESOLUTION_ARGV:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAG_ARGV:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SYMBOLS_ARGV:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 98 steps

### Syntax kinds

identifier 40

property_identifier 24

pair 18

import_specifier 11

call_expression 7

arguments 7

string_fragment 6

object 6

### Once only

program 1

function_expression 1

formal_parameters 1

required_parameter 1

statement_block 1

return_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.0ea6ce68c73274d3f59d1e7e58077810f4807b29b693eccb0635cc9056fe6661.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration)

## constants

A **concern** on the **infrastructure** layer holding **18** files, **716** lines of code, **276** definitions and **1** call edge.

### Stats

Files 18

Lines of code 716

Blank lines 243

Bytes 34359

Definitions 276

Exported 258

Callable 3

Call edges 1

isolated flow 274

entry flow 1

leaf flow 1

Findings no anomalies

the folder's walk 1711 steps

### Files

[algorithm.constants.ts](#file-context-configuration-constants-algorithm-constants-ts)

- Subject: algorithm
- Concern: constants
- Layer: infrastructure
- 28 lines of code
- 15 definitions
- 0 call edges

[architecture.constants.ts](#file-context-configuration-constants-architecture-constants-ts)

- Subject: architecture
- Concern: constants
- Layer: infrastructure
- 46 lines of code
- 16 definitions
- 0 call edges

[check.constants.ts](#file-context-configuration-constants-check-constants-ts)

- Subject: check
- Concern: constants
- Layer: infrastructure
- 12 lines of code
- 12 definitions
- 0 call edges

[concept.constants.ts](#file-context-configuration-constants-concept-constants-ts)

- Subject: concept
- Concern: constants
- Layer: infrastructure
- 132 lines of code
- 15 definitions
- 1 call edges

[document.constants.ts](#file-context-configuration-constants-document-constants-ts)

- Subject: document
- Concern: constants
- Layer: infrastructure
- 11 lines of code
- 8 definitions
- 0 call edges

[field.constants.ts](#file-context-configuration-constants-field-constants-ts)

- Subject: field
- Concern: constants
- Layer: infrastructure
- 21 lines of code
- 20 definitions
- 0 call edges

[grammar.constants.ts](#file-context-configuration-constants-grammar-constants-ts)

- Subject: grammar
- Concern: constants
- Layer: infrastructure
- 85 lines of code
- 75 definitions
- 0 call edges

[identifier.constants.ts](#file-context-configuration-constants-identifier-constants-ts)

- Subject: identifier
- Concern: constants
- Layer: infrastructure
- 5 lines of code
- 5 definitions
- 0 call edges

[invocation.constants.ts](#file-context-configuration-constants-invocation-constants-ts)

- Subject: invocation
- Concern: constants
- Layer: infrastructure
- 9 lines of code
- 5 definitions
- 0 call edges

[kind.constants.ts](#file-context-configuration-constants-kind-constants-ts)

- Subject: kind
- Concern: constants
- Layer: infrastructure
- 104 lines of code
- 3 definitions
- 0 call edges

[layer.constants.ts](#file-context-configuration-constants-layer-constants-ts)

- Subject: layer
- Concern: constants
- Layer: infrastructure
- 33 lines of code
- 11 definitions
- 0 call edges

[lexicon.constants.ts](#file-context-configuration-constants-lexicon-constants-ts)

- Subject: lexicon
- Concern: constants
- Layer: infrastructure
- 35 lines of code
- 19 definitions
- 0 call edges

[ontology.constants.ts](#file-context-configuration-constants-ontology-constants-ts)

- Subject: ontology
- Concern: constants
- Layer: infrastructure
- 16 lines of code
- 9 definitions
- 0 call edges

[reason.constants.ts](#file-context-configuration-constants-reason-constants-ts)

- Subject: reason
- Concern: constants
- Layer: infrastructure
- 73 lines of code
- 16 definitions
- 0 call edges

[record.constants.ts](#file-context-configuration-constants-record-constants-ts)

- Subject: record
- Concern: constants
- Layer: infrastructure
- 7 lines of code
- 7 definitions
- 0 call edges

[reference.constants.ts](#file-context-configuration-constants-reference-constants-ts)

- Subject: reference
- Concern: constants
- Layer: infrastructure
- 24 lines of code
- 11 definitions
- 0 call edges

[template.constants.ts](#file-context-configuration-constants-template-constants-ts)

- Subject: template
- Concern: constants
- Layer: infrastructure
- 31 lines of code
- 24 definitions
- 0 call edges

[vocabulary.constants.ts](#file-context-configuration-constants-vocabulary-constants-ts)

- Subject: vocabulary
- Concern: constants
- Layer: infrastructure
- 44 lines of code
- 5 definitions
- 0 call edges

[root](#folder-context) [configuration](#folder-context-configuration) [constants](#folder-context-configuration-constants)

## algorithm.constants.ts

- Subject: algorithm
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 28

Blank lines 15

Bytes 1393

Definitions 15

Exported 15

Callable 0

Call edges 0

isolated flow 15

Findings no anomalies

DOMAIN_TIER_VOCABULARY:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DOMAIN_TIER_VALUES:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DOMAIN_TIERS:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TYPED_TIERS:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ALGO_SUBJECT:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SYMBOLS_KEY:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TIER_KEY:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

COMPOSES_RELATION:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CORE_DEGREE:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SYMBOL_NAME_SEPARATOR:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MIN_QUOTED_LENGTH:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

QUOTE_PAIR_COUNT:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

QUOTE:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ALTERNATIVE_SEPARATOR:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NONTERMINAL_OPEN:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 78 steps

### Syntax kinds

identifier 23

string 19

string_fragment 19

export_statement 15

lexical_declaration 15

variable_declarator 15

property_identifier 13

pair 9

### Once only

program 1

call_expression 1

arrow_function 1

formal_parameters 1

required_parameter 1

predefined_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.69efb96be8988d07e4a3a71e7b5a0a79ec7f5e89dd936e41cfb5381dc11ebf8e.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [constants](#folder-context-configuration-constants)

## architecture.constants.ts

- Subject: architecture
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 46

Blank lines 16

Bytes 2334

Definitions 16

Exported 14

Callable 0

Call edges 0

isolated flow 16

Findings no anomalies

SEVERITY_TAXONOMY:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SEVERITY_LEVEL_VALUES:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SEVERITY_LEVELS:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CONDITIONAL_SEVERITY:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EDGE_RELATIONS:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NEGATIVE_KIND:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NON_NEGATIVE:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NEGATIVE_ONLY:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RELATION_RANGES:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REPAIR_RANGES:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REPAIR_FIELDS:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EDGE_FIELDS:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ARCH_SUBJECT:56
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PRINCIPLE_TYPE:58
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LABEL_EDGE_PREFIX:60
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ID_EDGE_PREFIX:62
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 131 steps

### Syntax kinds

identifier 43

string 32

string_fragment 32

property_identifier 22

lexical_declaration 16

variable_declarator 16

pair 16

type_identifier 15

### Once only

program 1

satisfies_expression 1

as_expression 1

binary_expression 1

object_type 1

parenthesized_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.ae1cecd4fe5685213561920fcec2bf2df8666d3f82e3fed6dc7c3c681ed7d575.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [constants](#folder-context-configuration-constants)

## check.constants.ts

- Subject: check
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 12

Blank lines 11

Bytes 725

Definitions 12

Exported 12

Callable 0

Call edges 0

isolated flow 12

Findings no anomalies

CHECK_QUESTIONS:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EVIDENCE_SIGNS:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EVIDENCE_QUESTION:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SIGN_SEPARATOR:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RECORD_KEY_SEPARATOR:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BY_QUESTION:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SHAPE_QUESTION:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DEPENDS_ON_QUESTION:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CHECKING_EDGE_FIELDS:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SECOND_CHECK_HOME:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

INVARIANT_KIND:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DECLARATION_FIELDS:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 36 steps

### Syntax kinds

string 24

string_fragment 24

export_statement 12

lexical_declaration 12

variable_declarator 12

identifier 12

as_expression 4

array 4

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.9a1d29d4b3debf3cb547bc411a860e455c735cec3301f74bda5f82670e65459a.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [constants](#folder-context-configuration-constants)

## concept.constants.ts

- Subject: concept
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 132

Blank lines 6

Bytes 5986

Definitions 15

Exported 2

Callable 3

Call edges 1

isolated flow 13

entry flow 1

leaf flow 1

Findings no anomalies

reason:14
**leaf** · `in 1` · `out 0`
calls: none
called by: [roles](37-Anatomy.GovLab-Context#file-context-configuration-constants-concept-constants-ts)

roles:22
**entry** · `in 0` · `out 1`
calls: [reason](37-Anatomy.GovLab-Context#file-context-configuration-constants-concept-constants-ts)
called by: none

AXIS:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DIMENSION:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LENS:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MATH_DOMAIN:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MATH_TYPE:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MODE:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PATTERN_TYPE:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REPRESENTATION:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SUBSTRATE_NODE:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

UNIVERSAL_AXIS:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

principle:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CONCEPTS:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

VARIANTS:109
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 402 steps

### Syntax kinds

identifier 185

string_fragment 171

string 168

property_identifier 100

pair 99

arguments 71

call_expression 70

array 65

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

member_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.7c38ae01a92cecc63c10edabdd4215f40ba37bb380cbd2cd45228c6636a2b393.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [constants](#folder-context-configuration-constants)

## document.constants.ts

- Subject: document
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 11

Blank lines 7

Bytes 395

Definitions 8

Exported 8

Callable 0

Call edges 0

isolated flow 8

Findings no anomalies

FENCE:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAG_FENCE_INFO:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DOCUMENT_EXTENSION:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LINE_BREAK:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FIRST_LINE:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PATH_SEPARATOR:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WINDOWS_SEPARATOR:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DOCUMENT_ROOTS:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 28 steps

### Syntax kinds

string 10

export_statement 8

lexical_declaration 8

variable_declarator 8

identifier 8

string_fragment 8

pair 4

property_identifier 4

### Once only

program 1

number 1

as_expression 1

array 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.9ead78db72dac26b2721451fe25dc2af0294426f531fdd5f710af43d86a31e97.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [constants](#folder-context-configuration-constants)

## field.constants.ts

- Subject: field
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 21

Blank lines 7

Bytes 1290

Definitions 20

Exported 20

Callable 0

Call edges 0

isolated flow 20

Findings no anomalies

ID:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TEXT:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

OPTIONAL_TEXT:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LABEL:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

OPTIONAL_LABEL:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LABELS:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

OPTIONAL_LABELS:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FLAG:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

OPTIONAL_FLAG:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CLOSED:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

OBJECT:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

OPTIONAL_OBJECT:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

OPTIONAL_RECORDS:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RECORDS:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PATH_MARK:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ID_FIELD:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NONE_WORD:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NONE_PREFIX:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

COMPOSITE_MEDIUM:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DEFAULT_EXEMPLAR_LANG:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 105 steps

### Syntax kinds

pair 28

property_identifier 28

identifier 22

string_fragment 21

string 20

export_statement 20

lexical_declaration 20

variable_declarator 20

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

template_string 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.a94193085c90426cd13d40e350bfd3b9d4473be086d67be74a8deb6faa1b7cfb.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [constants](#folder-context-configuration-constants)

## grammar.constants.ts

- Subject: grammar
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 85

Blank lines 74

Bytes 3769

Definitions 75

Exported 75

Callable 0

Call edges 0

isolated flow 75

Findings no anomalies

GATE_MIN_CONDITIONS:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GATE_MAX_CONDITIONS:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HEADER_PREFIX:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NODE_HEAD:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RETIRED_UNIT_HEADS:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DECLARATION_PREFIX:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

META_MARKER:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FRONTMATTER_FENCE:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GATE_MARKER:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RETIRED_GATE_MARKERS:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CHECK_MARKERS:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RETIRED_CHECK_MARKERS:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EVIDENCE_OPEN:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

POPULATION_MARKER:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MEASURED_MARKER:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REFUSAL_PREFIX:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

STANDING_PREFIX:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RESULT_PREFIX:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RESULT_ARROWS:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RESULT_PASS:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RESULT_REPAIR:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RESULT_OWNER_OPEN:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RESULT_UNKNOWN:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RESULT_BLOCKED:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

INVARIANT_BLOCK_HEAD:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

INVARIANT_PREFIX:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

INVARIANT_SET:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

INVARIANT_PARTIES:55
**isolated** · `in 0` · `out 0`
calls: none
called by: none

INVARIANT_OBJECTOR:57
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BARE_INVARIANT_HEADS:59
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REPORT_HEAD:61
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CONTRACT_HEAD:63
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CONTRACT_INPUT:65
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CONTRACT_TRANSFORM:67
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CONTRACT_FRESHNESS:69
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TAG_PURPOSE:71
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TAG_CUE:73
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TAG_GENESIS:75
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TAG_OPEN:77
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TAG_CLOSE:79
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TAG_SEPARATOR:81
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TAG_YIELDS:83
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NODE_TAG_SLOTS:85
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ARTIFACT_SHAPE:87
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WRITING_TOKENS:89
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SOURCE_TOKENS:91
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EM_DASH:93
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REPAIR_EDGE_HEAD:95
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HEAD_TOKEN_MIN:97
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DECL_META_TOKENS:99
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ARM_SEPARATOR:101
**isolated** · `in 0` · `out 0`
calls: none
called by: none

POPULATION_SLASH:103
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BULLET:105
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LOWERCASE_KEYWORDS:107
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NEEDS_COLON:109
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FOR_HEAD:111
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FOR_EACH_HEAD:113
**isolated** · `in 0` · `out 0`
calls: none
called by: none

VAGUE_TERMS:115
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DECLARING_PREFIXES:127
**isolated** · `in 0` · `out 0`
calls: none
called by: none

JURISDICTION_KEY:129
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NAME_TERMINATORS:131
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ZERO:133
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REQUIRED_SECTIONS:135
**isolated** · `in 0` · `out 0`
calls: none
called by: none

KEYWORDS_FILE:137
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DOCUMENT_TYPES_FILE:139
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PRODUCTIONS_FILE:141
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TEMPLATE_FILE_PREFIX:143
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TEMPLATES_SOURCE:145
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TERMINALS_KEY:147
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DOCUMENT_TYPE_CATEGORY:149
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DOCUMENT_VERB_CATEGORY:151
**isolated** · `in 0` · `out 0`
calls: none
called by: none

KEYWORD_SEPARATOR:153
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NONTERMINAL_CLOSE:155
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DEFAULT_SLOT_KIND:157
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAG_SUBJECT:159
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 231 steps

### Syntax kinds

string 115

string_fragment 115

identifier 78

export_statement 75

lexical_declaration 75

variable_declarator 75

array 14

number 5

### Once only

program 1

type_annotation 1

readonly_type 1

array_type 1

predefined_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.d9ce262c3cf229808b530bfc1998eb826ddb60229ebab4b904ad73918c9f0b8f.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [constants](#folder-context-configuration-constants)

## identifier.constants.ts

- Subject: identifier
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 5

Blank lines 4

Bytes 160

Definitions 5

Exported 5

Callable 0

Call edges 0

isolated flow 5

Findings no anomalies

DIGIT_START:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DIGIT_END:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LOWER_START:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LOWER_END:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SLUG_SEPARATOR:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 15 steps

### Syntax kinds

export_statement 5

lexical_declaration 5

variable_declarator 5

identifier 5

number 4

program 1

string 1

string_fragment 1

### Once only

program 1

string 1

string_fragment 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.8d4feee70ad637ba0183e54e0d29702781386925df1e51ecf3cf5508844085f8.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [constants](#folder-context-configuration-constants)

## invocation.constants.ts

- Subject: invocation
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 9

Blank lines 4

Bytes 346

Definitions 5

Exported 5

Callable 0

Call edges 0

isolated flow 5

Findings no anomalies

ENTRYPOINT_FILES:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FLAGS:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SAMPLE:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TRAIL_SAMPLE:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FAILURE_EXIT:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 21 steps

### Syntax kinds

pair 6

property_identifier 6

string 6

string_fragment 6

export_statement 5

lexical_declaration 5

variable_declarator 5

identifier 5

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.6f59e33c702f55763fdc8eca32b9a4fc78ad9765d110eb1e759ccbfac37db231.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [constants](#folder-context-configuration-constants)

## kind.constants.ts

- Subject: kind
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 104

Blank lines 3

Bytes 5257

Definitions 3

Exported 3

Callable 0

Call edges 0

isolated flow 3

Findings no anomalies

KIND_TAXONOMY:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

KIND_DECISION_ORDER:105
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CANONICAL_KINDS:107
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 80 steps

### Syntax kinds

string 79

string_fragment 79

property_identifier 58

pair 56

array 15

object 14

identifier 9

export_statement 3

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

call_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.9cbd369051b85c6dd01060ccef4296f0fb575dd415de0ad5f85fdc0e49dce984.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [constants](#folder-context-configuration-constants)

## layer.constants.ts

- Subject: layer
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 33

Blank lines 11

Bytes 1837

Definitions 11

Exported 11

Callable 0

Call edges 0

isolated flow 11

Findings no anomalies

LAYER_EDGE_KIND_VOCABULARY:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LAYER_EDGE_KIND_VALUES:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RESOLUTION_MECHANISM_VOCABULARY:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RESOLUTION_MECHANISM_VALUES:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GRAPH_FILE:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

INDEX_FILE:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TENSION_FILE:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EDGES_KEY:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MEMBERSHIP_KEY:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RESOLUTIONS_KEY:42
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAIR_SEPARATOR:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 73 steps

### Syntax kinds

string 23

string_fragment 23

identifier 20

property_identifier 18

pair 14

export_statement 11

lexical_declaration 11

variable_declarator 11

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.f2ce2a3fbd06764cef107887a420820ce16ac582ad5a57f33cce437339ff137a.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [constants](#folder-context-configuration-constants)

## lexicon.constants.ts

- Subject: lexicon
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 35

Blank lines 19

Bytes 1719

Definitions 19

Exported 19

Callable 0

Call edges 0

isolated flow 19

Findings no anomalies

EXAMPLE_SHAPE_VOCABULARY:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EXAMPLE_SHAPE_VALUES:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EXAMPLE_SHAPES:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LEX_SUBJECT:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

COLLECTION_CHECK_FILE:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ENFORCED_BY_KEY:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EXAMPLE_SHAPE_KEY:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FOLDER_SEPARATOR:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SEGMENT_SEPARATOR:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HYPHEN:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TAG_SUFFIX:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PLAIN_SEGMENTS:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

VARIANT_SEGMENTS:42
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FILED_OPENINGS:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FOLDER_CLOSE:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SAME_NAME_CLAUSES:48
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MIRRORED_CLAUSE:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REFUSAL_OPENING:52
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WORD_CHARS:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 82 steps

### Syntax kinds

identifier 25

string 24

string_fragment 24

export_statement 19

lexical_declaration 19

variable_declarator 19

property_identifier 8

pair 6

### Once only

program 1

call_expression 1

arrow_function 1

formal_parameters 1

required_parameter 1

new_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.24a04e573be4189858c404f94ffbb6bd0245ce5cb1a6dae83242edcfbd1e98ed.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [constants](#folder-context-configuration-constants)

## ontology.constants.ts

- Subject: ontology
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 16

Blank lines 8

Bytes 549

Definitions 9

Exported 9

Callable 0

Call edges 0

isolated flow 9

Findings no anomalies

DEBUG_NAMESPACE:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

JSON_EXTENSION:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CATEGORY_KEY:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CATEGORIES_SOURCE:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CHECK_KEY:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RECORDS_KEY:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

COLLECTIONS:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ALGORITHM_LABEL:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ARCHITECTURE_LABEL:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 33 steps

### Syntax kinds

string 14

string_fragment 14

export_statement 9

lexical_declaration 9

variable_declarator 9

identifier 9

pair 6

property_identifier 6

### Once only

program 1

as_expression 1

object 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.eece3a3bcf9c20a19a5ee2c0c957f234c77834cb245fa4aa41bdde2e17405c34.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [constants](#folder-context-configuration-constants)

## reason.constants.ts

- Subject: reason
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 73

Blank lines 16

Bytes 3809

Definitions 16

Exported 16

Callable 0

Call edges 0

isolated flow 16

Findings no anomalies

VERDICT_VOCABULARY:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PREDICATE_TYPE_VOCABULARY:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EVIDENCE_SOURCE_VOCABULARY:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

VERDICTS:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EVIDENCE_SOURCE_VALUES:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PREDICATE_TYPE_VALUES:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

VERDICT_DOMAIN:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EVIDENCE_SOURCES:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PREDICATE_TYPES:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FREE_STEP_KIND:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CONCEPT_COLLECTION_BY_AXIS:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REASON_SUBJECT:60
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REASON_COLLECTION:62
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CELL_SEPARATOR:64
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SHAPE_SEPARATOR:66
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REASON_FILES:68
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 151 steps

### Syntax kinds

string 62

string_fragment 62

property_identifier 52

pair 46

identifier 37

export_statement 16

lexical_declaration 16

variable_declarator 16

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.519b318beb02caba6661a15997b637222ce350f0e1704dc1d75fbfcca15fa685.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [constants](#folder-context-configuration-constants)

## record.constants.ts

- Subject: record
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 7

Blank lines 6

Bytes 300

Definitions 7

Exported 7

Callable 0

Call edges 0

isolated flow 7

Findings no anomalies

LIST_MARK:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WHOLE_RECORD:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ATTRIBUTION_KEY:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LABEL_KEYS:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PATH_JOINER:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SOURCE_JOINER:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

INDEX_MARK:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 21 steps

### Syntax kinds

string 12

string_fragment 12

export_statement 7

lexical_declaration 7

variable_declarator 7

identifier 7

program 1

as_expression 1

### Once only

program 1

as_expression 1

array 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.14580761db133b68ff026fd82f6374c1eda442eb6781120b45bb14bfaead0a43.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [constants](#folder-context-configuration-constants)

## reference.constants.ts

- Subject: reference
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 24

Blank lines 10

Bytes 892

Definitions 11

Exported 11

Callable 0

Call edges 0

isolated flow 11

Findings no anomalies

REASON_PREFIX:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAG_PREFIX:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REF_SEPARATOR:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REASON_COLLECTION_NAME:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAG_SUBCOLLECTIONS:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GATE_SUFFIX:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DOMAIN_CONCEPT_CATEGORIES:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAG_GROUNDING_EXEMPT:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAG_PRODUCTION_EXEMPT:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ID_LABEL_SEPARATORS:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LABEL_SPACE:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 47 steps

### Syntax kinds

string 22

string_fragment 22

identifier 14

export_statement 11

lexical_declaration 11

variable_declarator 11

pair 5

property_identifier 5

### Once only

program 1

object 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.2a400c05a3f09a814066442b336d2981edf51406d2076916b8ef6e10e74a1d29.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [constants](#folder-context-configuration-constants)

## template.constants.ts

- Subject: template
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 31

Blank lines 21

Bytes 1507

Definitions 24

Exported 21

Callable 0

Call edges 0

isolated flow 24

Findings no anomalies

DIMENSION:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NODE:2
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SUBSTRATE_NODE:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MATH_TYPE_KIND:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FIELD_KINDS_BY_ARRAY:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LIST_KINDS_BY_ARRAY:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FIELD_KINDS_ANYWHERE:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HEADER_KINDS:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SET_OPEN:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SET_ASSIGN:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ARRAY_CLOSE:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

QUOTE:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FIELD_OPEN:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NODE_HEADER:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HEADER_OPEN:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HEADER_SEPARATOR:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MATH_JOINER:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MATH_PLUS:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SPINE_HEAD:42
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SPINE_COLUMNS:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

COMMENT:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PLACEHOLDER_MARKS:48
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FIELD_BOUNDARIES:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ROW_DASH:52
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 105 steps

### Syntax kinds

identifier 42

string 42

string_fragment 42

array 27

lexical_declaration 24

variable_declarator 24

export_statement 21

new_expression 10

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.de503cc2aa24ee4b55ace21658e19e99f61d0c5461686ee753ed46d1f06bb084.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [constants](#folder-context-configuration-constants)

## vocabulary.constants.ts

- Subject: vocabulary
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 44

Blank lines 5

Bytes 2091

Definitions 5

Exported 5

Callable 0

Call edges 0

isolated flow 5

Findings no anomalies

CLOSED_VOCABULARIES:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CANONICAL_FORCES:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SPELLING_GAPS:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FORCE_JOINER:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ANTI_FORCE_MARK:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 72 steps

### Syntax kinds

string 45

string_fragment 45

identifier 24

pair 24

property_identifier 24

import_specifier 9

object 8

import_statement 6

### Once only

program 1

readonly_type 1

array_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.d46ca75fab4e14698257cc6d6b09094d27589d35d76a6bfa6dbfd2b905889b17.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration)

## grammar

A **subject** holding **12** files, **3317** lines of code, **0** definitions and **0** call edges.

### Stats

Files 12

Lines of code 3317

Blank lines 0

Bytes 227521

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

### Folders

[data](#folder-context-configuration-grammar-data)

A **concern** on the **domain** layer holding **12** files, **3317** lines of code, **0** definitions and **0** call edges.

[root](#folder-context) [configuration](#folder-context-configuration) [grammar](#folder-context-configuration-grammar)

## data

A **concern** on the **domain** layer holding **12** files, **3317** lines of code, **0** definitions and **0** call edges.

### Stats

Files 12

Lines of code 3317

Blank lines 0

Bytes 227521

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

### Files

[bnf.data.json](#file-context-configuration-grammar-data-bnf-data-json)

- Subject: bnf
- Concern: data
- Layer: domain
- 390 lines of code
- 0 definitions
- 0 call edges

[document.kind.data.json](#file-context-configuration-grammar-data-document-kind-data-json)

- Subject: document
- Concern: data
- Variant: kind
- Layer: domain
- 187 lines of code
- 0 definitions
- 0 call edges

[keyword.data.json](#file-context-configuration-grammar-data-keyword-data-json)

- Subject: keyword
- Concern: data
- Layer: domain
- 1970 lines of code
- 0 definitions
- 0 call edges

[template.agent.data.json](#file-context-configuration-grammar-data-template-agent-data-json)

- Subject: template
- Concern: data
- Variant: agent
- Layer: domain
- 66 lines of code
- 0 definitions
- 0 call edges

[template.audit.data.json](#file-context-configuration-grammar-data-template-audit-data-json)

- Subject: template
- Concern: data
- Variant: audit
- Layer: domain
- 98 lines of code
- 0 definitions
- 0 call edges

[template.checklist.data.json](#file-context-configuration-grammar-data-template-checklist-data-json)

- Subject: template
- Concern: data
- Variant: checklist
- Layer: domain
- 109 lines of code
- 0 definitions
- 0 call edges

[template.composition.data.json](#file-context-configuration-grammar-data-template-composition-data-json)

- Subject: template
- Concern: data
- Variant: composition
- Layer: domain
- 56 lines of code
- 0 definitions
- 0 call edges

[template.debug.data.json](#file-context-configuration-grammar-data-template-debug-data-json)

- Subject: template
- Concern: data
- Variant: debug
- Layer: domain
- 110 lines of code
- 0 definitions
- 0 call edges

[template.distillation.data.json](#file-context-configuration-grammar-data-template-distillation-data-json)

- Subject: template
- Concern: data
- Variant: distillation
- Layer: domain
- 88 lines of code
- 0 definitions
- 0 call edges

[template.translation.data.json](#file-context-configuration-grammar-data-template-translation-data-json)

- Subject: template
- Concern: data
- Variant: translation
- Layer: domain
- 93 lines of code
- 0 definitions
- 0 call edges

[template.verification.data.json](#file-context-configuration-grammar-data-template-verification-data-json)

- Subject: template
- Concern: data
- Variant: verification
- Layer: domain
- 70 lines of code
- 0 definitions
- 0 call edges

[template.workflow.data.json](#file-context-configuration-grammar-data-template-workflow-data-json)

- Subject: template
- Concern: data
- Variant: workflow
- Layer: domain
- 80 lines of code
- 0 definitions
- 0 call edges

[root](#folder-context) [configuration](#folder-context-configuration) [grammar](#folder-context-configuration-grammar) [data](#folder-context-configuration-grammar-data)

## bnf.data.json

- Subject: bnf
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 390

Blank lines 0

Bytes 15295

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.ba662f249542b46ea79f799a0a74adb3ab9e7ba87312e88af2492386757bc528.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [grammar](#folder-context-configuration-grammar) [data](#folder-context-configuration-grammar-data)

## document.kind.data.json

- Subject: document
- Concern: data
- Variant: kind
- Layer: domain

### Stats

Files 1

Lines of code 187

Blank lines 0

Bytes 6340

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.58a86743f067b7194b54a31f28bf7fc38a3c80ee664711b8e6aeb915d0feaf0b.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [grammar](#folder-context-configuration-grammar) [data](#folder-context-configuration-grammar-data)

## keyword.data.json

- Subject: keyword
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 1970

Blank lines 0

Bytes 75106

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.f6fbc1af3c97f0a3d66dcee69937f7f745e4b9dc0f8cd989352a5d1165dfe6f4.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [grammar](#folder-context-configuration-grammar) [data](#folder-context-configuration-grammar-data)

## template.agent.data.json

- Subject: template
- Concern: data
- Variant: agent
- Layer: domain

### Stats

Files 1

Lines of code 66

Blank lines 0

Bytes 6208

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.5d5a073c3ac88c6e1076df9f5a32c60dea13fa268f68f63382a9e671b00dd923.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [grammar](#folder-context-configuration-grammar) [data](#folder-context-configuration-grammar-data)

## template.audit.data.json

- Subject: template
- Concern: data
- Variant: audit
- Layer: domain

### Stats

Files 1

Lines of code 98

Blank lines 0

Bytes 16007

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.4bbf207366abec14b798a990cf4c169238a89903c48987fcd5c179637ae715bd.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [grammar](#folder-context-configuration-grammar) [data](#folder-context-configuration-grammar-data)

## template.checklist.data.json

- Subject: template
- Concern: data
- Variant: checklist
- Layer: domain

### Stats

Files 1

Lines of code 109

Blank lines 0

Bytes 24056

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.9a8506d6b14996db689d6b93bf76569f297d40536418dd65338500bfb71408c5.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [grammar](#folder-context-configuration-grammar) [data](#folder-context-configuration-grammar-data)

## template.composition.data.json

- Subject: template
- Concern: data
- Variant: composition
- Layer: domain

### Stats

Files 1

Lines of code 56

Blank lines 0

Bytes 13552

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.4abf857824b2e8ad77b9ce4c74ddd269b01339afef3a3d2d9b48fc9fe9c743ec.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [grammar](#folder-context-configuration-grammar) [data](#folder-context-configuration-grammar-data)

## template.debug.data.json

- Subject: template
- Concern: data
- Variant: debug
- Layer: domain

### Stats

Files 1

Lines of code 110

Blank lines 0

Bytes 16919

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.9ebe12644eb679815bf88bc9ce9e81e7ae3532cb7df351d0a8789314de48da37.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [grammar](#folder-context-configuration-grammar) [data](#folder-context-configuration-grammar-data)

## template.distillation.data.json

- Subject: template
- Concern: data
- Variant: distillation
- Layer: domain

### Stats

Files 1

Lines of code 88

Blank lines 0

Bytes 15961

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.6e1ccf99dadd9343036e5e8283f94c9599efafe79a4855a9d9b52e353b9ac695.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [grammar](#folder-context-configuration-grammar) [data](#folder-context-configuration-grammar-data)

## template.translation.data.json

- Subject: template
- Concern: data
- Variant: translation
- Layer: domain

### Stats

Files 1

Lines of code 93

Blank lines 0

Bytes 15894

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.6ea348d6c8d50bf9e48c027bf51bd7af31a5695d3a32448f0fb1c43bfcea5211.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [grammar](#folder-context-configuration-grammar) [data](#folder-context-configuration-grammar-data)

## template.verification.data.json

- Subject: template
- Concern: data
- Variant: verification
- Layer: domain

### Stats

Files 1

Lines of code 70

Blank lines 0

Bytes 15366

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.736a5aa93a156ed267ae24e7c99c1f71e544b447e011845001490f1f3036a717.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [grammar](#folder-context-configuration-grammar) [data](#folder-context-configuration-grammar-data)

## template.workflow.data.json

- Subject: template
- Concern: data
- Variant: workflow
- Layer: domain

### Stats

Files 1

Lines of code 80

Blank lines 0

Bytes 6817

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.f5a934dfbc8d8af6c373fb5485852c410fbfeccf972d49b3ca078201136ac2e7.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration)

## layer

A **subject** holding **3** files, **252** lines of code, **0** definitions and **0** call edges.

### Stats

Files 3

Lines of code 252

Blank lines 0

Bytes 10265

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

### Folders

[data](#folder-context-configuration-layer-data)

A **concern** on the **domain** layer holding **3** files, **252** lines of code, **0** definitions and **0** call edges.

[root](#folder-context) [configuration](#folder-context-configuration) [layer](#folder-context-configuration-layer)

## data

A **concern** on the **domain** layer holding **3** files, **252** lines of code, **0** definitions and **0** call edges.

### Stats

Files 3

Lines of code 252

Blank lines 0

Bytes 10265

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

### Files

[graph.data.json](#file-context-configuration-layer-data-graph-data-json)

- Subject: graph
- Concern: data
- Layer: domain
- 64 lines of code
- 0 definitions
- 0 call edges

[index.data.json](#file-context-configuration-layer-data-index-data-json)

- Subject: index
- Concern: data
- Layer: domain
- 152 lines of code
- 0 definitions
- 0 call edges

[tension.data.json](#file-context-configuration-layer-data-tension-data-json)

- Subject: tension
- Concern: data
- Layer: domain
- 36 lines of code
- 0 definitions
- 0 call edges

[root](#folder-context) [configuration](#folder-context-configuration) [layer](#folder-context-configuration-layer) [data](#folder-context-configuration-layer-data)

## graph.data.json

- Subject: graph
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 64

Blank lines 0

Bytes 2155

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.5ba71bcd3448c1d2847ae0464e65d5cab03a0c7fd07ed8f6a3f72f02dc464ca9.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [layer](#folder-context-configuration-layer) [data](#folder-context-configuration-layer-data)

## index.data.json

- Subject: index
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 152

Blank lines 0

Bytes 6202

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.4927967c109f97ee5b06ec9c775e36e430935438d435ed400f9e9e31fd2b8231.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [layer](#folder-context-configuration-layer) [data](#folder-context-configuration-layer-data)

## tension.data.json

- Subject: tension
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 36

Blank lines 0

Bytes 1908

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.1379412cfebad2836c9ad3471a65c5ca04c369864f9e307ef1ba8bf6b981567a.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration)

## lexicon

A **subject** holding **40** files, **12158** lines of code, **0** definitions and **0** call edges.

### Stats

Files 40

Lines of code 12158

Blank lines 0

Bytes 567263

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

### Folders

[data](#folder-context-configuration-lexicon-data)

A **concern** on the **domain** layer holding **40** files, **12158** lines of code, **0** definitions and **0** call edges.

[root](#folder-context) [configuration](#folder-context-configuration) [lexicon](#folder-context-configuration-lexicon)

## data

A **concern** on the **domain** layer holding **40** files, **12158** lines of code, **0** definitions and **0** call edges.

### Stats

Files 40

Lines of code 12158

Blank lines 0

Bytes 567263

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

### Files

[architecture.domain.data.json](#file-context-configuration-lexicon-data-architecture-domain-data-json)

- Subject: architecture
- Concern: data
- Variant: domain
- Layer: domain
- 203 lines of code
- 0 definitions
- 0 call edges

[binding.data.json](#file-context-configuration-lexicon-data-binding-data-json)

- Subject: binding
- Concern: data
- Layer: domain
- 83 lines of code
- 0 definitions
- 0 call edges

[causality.data.json](#file-context-configuration-lexicon-data-causality-data-json)

- Subject: causality
- Concern: data
- Layer: domain
- 267 lines of code
- 0 definitions
- 0 call edges

[check.data.json](#file-context-configuration-lexicon-data-check-data-json)

- Subject: check
- Concern: data
- Layer: domain
- 8 lines of code
- 0 definitions
- 0 call edges

[concern.application.data.json](#file-context-configuration-lexicon-data-concern-application-data-json)

- Subject: concern
- Concern: data
- Variant: application
- Layer: domain
- 275 lines of code
- 0 definitions
- 0 call edges

[concern.domain.data.json](#file-context-configuration-lexicon-data-concern-domain-data-json)

- Subject: concern
- Concern: data
- Variant: domain
- Layer: domain
- 243 lines of code
- 0 definitions
- 0 call edges

[concern.infrastructure.data.json](#file-context-configuration-lexicon-data-concern-infrastructure-data-json)

- Subject: concern
- Concern: data
- Variant: infrastructure
- Layer: domain
- 582 lines of code
- 0 definitions
- 0 call edges

[concern.operations.data.json](#file-context-configuration-lexicon-data-concern-operations-data-json)

- Subject: concern
- Concern: data
- Variant: operations
- Layer: domain
- 151 lines of code
- 0 definitions
- 0 call edges

[concern.processing.data.json](#file-context-configuration-lexicon-data-concern-processing-data-json)

- Subject: concern
- Concern: data
- Variant: processing
- Layer: domain
- 291 lines of code
- 0 definitions
- 0 call edges

[concern.product.data.json](#file-context-configuration-lexicon-data-concern-product-data-json)

- Subject: concern
- Concern: data
- Variant: product
- Layer: domain
- 259 lines of code
- 0 definitions
- 0 call edges

[concern.refusal.data.json](#file-context-configuration-lexicon-data-concern-refusal-data-json)

- Subject: concern
- Concern: data
- Variant: refusal
- Layer: domain
- 446 lines of code
- 0 definitions
- 0 call edges

[concern.runtime.data.json](#file-context-configuration-lexicon-data-concern-runtime-data-json)

- Subject: concern
- Concern: data
- Variant: runtime
- Layer: domain
- 280 lines of code
- 0 definitions
- 0 call edges

[contract.data.json](#file-context-configuration-lexicon-data-contract-data-json)

- Subject: contract
- Concern: data
- Layer: domain
- 357 lines of code
- 0 definitions
- 0 call edges

[coordination.data.json](#file-context-configuration-lexicon-data-coordination-data-json)

- Subject: coordination
- Concern: data
- Layer: domain
- 166 lines of code
- 0 definitions
- 0 call edges

[correctness.data.json](#file-context-configuration-lexicon-data-correctness-data-json)

- Subject: correctness
- Concern: data
- Layer: domain
- 328 lines of code
- 0 definitions
- 0 call edges

[deployment.data.json](#file-context-configuration-lexicon-data-deployment-data-json)

- Subject: deployment
- Concern: data
- Layer: domain
- 176 lines of code
- 0 definitions
- 0 call edges

[design.modular.data.json](#file-context-configuration-lexicon-data-design-modular-data-json)

- Subject: design
- Concern: data
- Variant: modular
- Layer: domain
- 371 lines of code
- 0 definitions
- 0 call edges

[design.solid.data.json](#file-context-configuration-lexicon-data-design-solid-data-json)

- Subject: design
- Concern: data
- Variant: solid
- Layer: domain
- 107 lines of code
- 0 definitions
- 0 call edges

[event.data.json](#file-context-configuration-lexicon-data-event-data-json)

- Subject: event
- Concern: data
- Layer: domain
- 440 lines of code
- 0 definitions
- 0 call edges

[failure.data.json](#file-context-configuration-lexicon-data-failure-data-json)

- Subject: failure
- Concern: data
- Layer: domain
- 293 lines of code
- 0 definitions
- 0 call edges

[governance.review.data.json](#file-context-configuration-lexicon-data-governance-review-data-json)

- Subject: governance
- Concern: data
- Variant: review
- Layer: domain
- 462 lines of code
- 0 definitions
- 0 call edges

[metadata.data.json](#file-context-configuration-lexicon-data-metadata-data-json)

- Subject: metadata
- Concern: data
- Layer: domain
- 161 lines of code
- 0 definitions
- 0 call edges

[metaprogramming.data.json](#file-context-configuration-lexicon-data-metaprogramming-data-json)

- Subject: metaprogramming
- Concern: data
- Layer: domain
- 195 lines of code
- 0 definitions
- 0 call edges

[model.data.json](#file-context-configuration-lexicon-data-model-data-json)

- Subject: model
- Concern: data
- Layer: domain
- 375 lines of code
- 0 definitions
- 0 call edges

[observability.data.json](#file-context-configuration-lexicon-data-observability-data-json)

- Subject: observability
- Concern: data
- Layer: domain
- 342 lines of code
- 0 definitions
- 0 call edges

[pattern.behavioral.data.json](#file-context-configuration-lexicon-data-pattern-behavioral-data-json)

- Subject: pattern
- Concern: data
- Variant: behavioral
- Layer: domain
- 279 lines of code
- 0 definitions
- 0 call edges

[pattern.creational.data.json](#file-context-configuration-lexicon-data-pattern-creational-data-json)

- Subject: pattern
- Concern: data
- Variant: creational
- Layer: domain
- 120 lines of code
- 0 definitions
- 0 call edges

[pattern.structural.data.json](#file-context-configuration-lexicon-data-pattern-structural-data-json)

- Subject: pattern
- Concern: data
- Variant: structural
- Layer: domain
- 147 lines of code
- 0 definitions
- 0 call edges

[performance.data.json](#file-context-configuration-lexicon-data-performance-data-json)

- Subject: performance
- Concern: data
- Layer: domain
- 539 lines of code
- 0 definitions
- 0 call edges

[pipeline.data.json](#file-context-configuration-lexicon-data-pipeline-data-json)

- Subject: pipeline
- Concern: data
- Layer: domain
- 252 lines of code
- 0 definitions
- 0 call edges

[plugin.data.json](#file-context-configuration-lexicon-data-plugin-data-json)

- Subject: plugin
- Concern: data
- Layer: domain
- 163 lines of code
- 0 definitions
- 0 call edges

[quality.data.json](#file-context-configuration-lexicon-data-quality-data-json)

- Subject: quality
- Concern: data
- Layer: domain
- 213 lines of code
- 0 definitions
- 0 call edges

[recovery.data.json](#file-context-configuration-lexicon-data-recovery-data-json)

- Subject: recovery
- Concern: data
- Layer: domain
- 305 lines of code
- 0 definitions
- 0 call edges

[schema.data.json](#file-context-configuration-lexicon-data-schema-data-json)

- Subject: schema
- Concern: data
- Layer: domain
- 277 lines of code
- 0 definitions
- 0 call edges

[security.data.json](#file-context-configuration-lexicon-data-security-data-json)

- Subject: security
- Concern: data
- Layer: domain
- 636 lines of code
- 0 definitions
- 0 call edges

[style.architecture.data.json](#file-context-configuration-lexicon-data-style-architecture-data-json)

- Subject: style
- Concern: data
- Variant: architecture
- Layer: domain
- 239 lines of code
- 0 definitions
- 0 call edges

[surface.coordination.data.json](#file-context-configuration-lexicon-data-surface-coordination-data-json)

- Subject: surface
- Concern: data
- Variant: coordination
- Layer: domain
- 570 lines of code
- 0 definitions
- 0 call edges

[taxonomy.data.json](#file-context-configuration-lexicon-data-taxonomy-data-json)

- Subject: taxonomy
- Concern: data
- Layer: domain
- 825 lines of code
- 0 definitions
- 0 call edges

[transaction.data.json](#file-context-configuration-lexicon-data-transaction-data-json)

- Subject: transaction
- Concern: data
- Layer: domain
- 280 lines of code
- 0 definitions
- 0 call edges

[vocabulary.data.json](#file-context-configuration-lexicon-data-vocabulary-data-json)

- Subject: vocabulary
- Concern: data
- Layer: domain
- 452 lines of code
- 0 definitions
- 0 call edges

[root](#folder-context) [configuration](#folder-context-configuration) [lexicon](#folder-context-configuration-lexicon) [data](#folder-context-configuration-lexicon-data)

## architecture.domain.data.json

- Subject: architecture
- Concern: data
- Variant: domain
- Layer: domain

### Stats

Files 1

Lines of code 203

Blank lines 0

Bytes 9075

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.1a3a1a05726207871f166970a9f1ae985025fabff2c24f843bcd7034e9fe9e60.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [lexicon](#folder-context-configuration-lexicon) [data](#folder-context-configuration-lexicon-data)

## binding.data.json

- Subject: binding
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 83

Blank lines 0

Bytes 3586

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.53d25183b1bc25da6c044be762bd20ebb70148b31bc830180ccec6ffc4501847.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [lexicon](#folder-context-configuration-lexicon) [data](#folder-context-configuration-lexicon-data)

## causality.data.json

- Subject: causality
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 267

Blank lines 0

Bytes 12372

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.3ccbbe16944a8b0dcc582d5fe0cb613b53f2125ca0424696b6e7f638aab9c990.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [lexicon](#folder-context-configuration-lexicon) [data](#folder-context-configuration-lexicon-data)

## check.data.json

- Subject: check
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 8

Blank lines 0

Bytes 659

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.788139896202115fbf14c2ac5603ec304a0918d98d76ae3231dbe94d16a81d25.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [lexicon](#folder-context-configuration-lexicon) [data](#folder-context-configuration-lexicon-data)

## concern.application.data.json

- Subject: concern
- Concern: data
- Variant: application
- Layer: domain

### Stats

Files 1

Lines of code 275

Blank lines 0

Bytes 14462

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.9206eb4255f3c579fe5e1a53f27bd13b37063b4f44b8041951e3c8f4499acc80.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [lexicon](#folder-context-configuration-lexicon) [data](#folder-context-configuration-lexicon-data)

## concern.domain.data.json

- Subject: concern
- Concern: data
- Variant: domain
- Layer: domain

### Stats

Files 1

Lines of code 243

Blank lines 0

Bytes 12728

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.afbda9582915cea166460c5b963bef10cb2e8690964a39c93c6d71290cbbd453.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [lexicon](#folder-context-configuration-lexicon) [data](#folder-context-configuration-lexicon-data)

## concern.infrastructure.data.json

- Subject: concern
- Concern: data
- Variant: infrastructure
- Layer: domain

### Stats

Files 1

Lines of code 582

Blank lines 0

Bytes 29941

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.8c43500126fd0e316939c4e27bab017a50c98d235ac587d82ea0fef915e78f2e.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [lexicon](#folder-context-configuration-lexicon) [data](#folder-context-configuration-lexicon-data)

## concern.operations.data.json

- Subject: concern
- Concern: data
- Variant: operations
- Layer: domain

### Stats

Files 1

Lines of code 151

Blank lines 0

Bytes 7971

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.681ae11b93794369a0222dbc4b205c43765949c201633cae6ee620fe5af01da3.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [lexicon](#folder-context-configuration-lexicon) [data](#folder-context-configuration-lexicon-data)

## concern.processing.data.json

- Subject: concern
- Concern: data
- Variant: processing
- Layer: domain

### Stats

Files 1

Lines of code 291

Blank lines 0

Bytes 14988

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.67a1d349024e08b7c6ca9bc6953c997588aeee7eca46d8e084e2c02e78ed2dba.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [lexicon](#folder-context-configuration-lexicon) [data](#folder-context-configuration-lexicon-data)

## concern.product.data.json

- Subject: concern
- Concern: data
- Variant: product
- Layer: domain

### Stats

Files 1

Lines of code 259

Blank lines 0

Bytes 13316

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.bf492bca8feb4dfdd596549b875925f0c5131e2e69a237f9c1c8e2dcef9ac596.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [lexicon](#folder-context-configuration-lexicon) [data](#folder-context-configuration-lexicon-data)

## concern.refusal.data.json

- Subject: concern
- Concern: data
- Variant: refusal
- Layer: domain

### Stats

Files 1

Lines of code 446

Blank lines 0

Bytes 18849

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.7e0362f25bee0927c4efc6cd5f1edd7dd3f1c37bdd34e20b25c3e7749935257c.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [lexicon](#folder-context-configuration-lexicon) [data](#folder-context-configuration-lexicon-data)

## concern.runtime.data.json

- Subject: concern
- Concern: data
- Variant: runtime
- Layer: domain

### Stats

Files 1

Lines of code 280

Blank lines 0

Bytes 14601

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.8f89bf003a19f4a18a89539862de0c5242d769768933e8eb14ed67b5ca3dd0d5.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [lexicon](#folder-context-configuration-lexicon) [data](#folder-context-configuration-lexicon-data)

## contract.data.json

- Subject: contract
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 357

Blank lines 0

Bytes 15847

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.bb3c3fe4b2bf68b8d9dd732eb99456bc7fb59a3b9df325058a0c9b96e7c99d7a.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [lexicon](#folder-context-configuration-lexicon) [data](#folder-context-configuration-lexicon-data)

## coordination.data.json

- Subject: coordination
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 166

Blank lines 0

Bytes 7292

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.436140d09491f888ddd12cfe67b4913c084738b33ddfed42363896603c8cf8ce.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [lexicon](#folder-context-configuration-lexicon) [data](#folder-context-configuration-lexicon-data)

## correctness.data.json

- Subject: correctness
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 328

Blank lines 0

Bytes 14486

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.6fc9c1c8cf784fa66a9482fbf91600182709318546b096e84e6d4f26232c984b.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [lexicon](#folder-context-configuration-lexicon) [data](#folder-context-configuration-lexicon-data)

## deployment.data.json

- Subject: deployment
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 176

Blank lines 0

Bytes 8098

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.108e8f74db42256990b34d0e49d188b67a471b47ed8d07f481aee3b19ba832d4.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [lexicon](#folder-context-configuration-lexicon) [data](#folder-context-configuration-lexicon-data)

## design.modular.data.json

- Subject: design
- Concern: data
- Variant: modular
- Layer: domain

### Stats

Files 1

Lines of code 371

Blank lines 0

Bytes 17192

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.2c1d1e66f85ec8d246aff221bd63f2dde30b5a9cf1d7af2b6c87f6184a2fc98a.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [lexicon](#folder-context-configuration-lexicon) [data](#folder-context-configuration-lexicon-data)

## design.solid.data.json

- Subject: design
- Concern: data
- Variant: solid
- Layer: domain

### Stats

Files 1

Lines of code 107

Blank lines 0

Bytes 5120

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.17b6fb3985c8c755d9f91688d97759064fa6a1781465c81ffee919f7b3260f13.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [lexicon](#folder-context-configuration-lexicon) [data](#folder-context-configuration-lexicon-data)

## event.data.json

- Subject: event
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 440

Blank lines 0

Bytes 19537

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.a1a720095d6881399a63e97f231faca070249cf7840625852176c4ed1da54d1d.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [lexicon](#folder-context-configuration-lexicon) [data](#folder-context-configuration-lexicon-data)

## failure.data.json

- Subject: failure
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 293

Blank lines 0

Bytes 12839

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.a1594250a501e44c39ee7075800b1afd09921ffc8520007920bf34b425d489f3.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [lexicon](#folder-context-configuration-lexicon) [data](#folder-context-configuration-lexicon-data)

## governance.review.data.json

- Subject: governance
- Concern: data
- Variant: review
- Layer: domain

### Stats

Files 1

Lines of code 462

Blank lines 0

Bytes 20793

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.691d0f66ab83bf33d332b8fb27e65e0aed5ee79178d48e181a65f8113f3e0223.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [lexicon](#folder-context-configuration-lexicon) [data](#folder-context-configuration-lexicon-data)

## metadata.data.json

- Subject: metadata
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 161

Blank lines 0

Bytes 6818

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.0b9744ac2896d4fe50519d5b0938468257b435c7840c053aa8031b82f7cd856a.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [lexicon](#folder-context-configuration-lexicon) [data](#folder-context-configuration-lexicon-data)

## metaprogramming.data.json

- Subject: metaprogramming
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 195

Blank lines 0

Bytes 8909

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.39f022a0aa2b0410b7b712b1ff19f6ab1f9217a10f1eeaad81a82ac0dccefb23.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [lexicon](#folder-context-configuration-lexicon) [data](#folder-context-configuration-lexicon-data)

## model.data.json

- Subject: model
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 375

Blank lines 0

Bytes 16189

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.d492b1fdd6d6c94d31e1ddcf4f1d8de72ef5a20186afe12d4311555a0b950a48.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [lexicon](#folder-context-configuration-lexicon) [data](#folder-context-configuration-lexicon-data)

## observability.data.json

- Subject: observability
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 342

Blank lines 0

Bytes 14841

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.8f787fb72076b076e463f7195ccf0fcfd3f6dfc2c81581c216904c0c729ea433.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [lexicon](#folder-context-configuration-lexicon) [data](#folder-context-configuration-lexicon-data)

## pattern.behavioral.data.json

- Subject: pattern
- Concern: data
- Variant: behavioral
- Layer: domain

### Stats

Files 1

Lines of code 279

Blank lines 0

Bytes 12465

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.b4511175c5d6b06e05986ad9b0ce2905309f8e5a9b16f062f82c98ca95676bdd.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [lexicon](#folder-context-configuration-lexicon) [data](#folder-context-configuration-lexicon-data)

## pattern.creational.data.json

- Subject: pattern
- Concern: data
- Variant: creational
- Layer: domain

### Stats

Files 1

Lines of code 120

Blank lines 0

Bytes 5254

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.686f4a768ed017a73e17be9b17c837b7b2a8c6430e3bb747bba988610d889f5d.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [lexicon](#folder-context-configuration-lexicon) [data](#folder-context-configuration-lexicon-data)

## pattern.structural.data.json

- Subject: pattern
- Concern: data
- Variant: structural
- Layer: domain

### Stats

Files 1

Lines of code 147

Blank lines 0

Bytes 6751

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.e03dd9830d36f34e064ee4c68e8efbd2df877a9ee4c1cb5b2225f27ffe8c955a.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [lexicon](#folder-context-configuration-lexicon) [data](#folder-context-configuration-lexicon-data)

## performance.data.json

- Subject: performance
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 539

Blank lines 0

Bytes 23634

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.5248e90e8780f3873a12a26bbbdaaeecd6fe63a0764136a30539dc440de43b95.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [lexicon](#folder-context-configuration-lexicon) [data](#folder-context-configuration-lexicon-data)

## pipeline.data.json

- Subject: pipeline
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 252

Blank lines 0

Bytes 11351

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.f4f7ce37d30695b40f99e055c72ef9254b9903b05a76dd2850f121cf9bd77e9c.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [lexicon](#folder-context-configuration-lexicon) [data](#folder-context-configuration-lexicon-data)

## plugin.data.json

- Subject: plugin
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 163

Blank lines 0

Bytes 7117

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.a9d2c52530b17331e6f550f3aefb65d0d97dce77e83148cce6cb8347d6c5d49c.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [lexicon](#folder-context-configuration-lexicon) [data](#folder-context-configuration-lexicon-data)

## quality.data.json

- Subject: quality
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 213

Blank lines 0

Bytes 9936

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.40fa84e8cecd011cf3957b3f3c7e1663d5cd6d409b90846a9e065543ef2b09e7.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [lexicon](#folder-context-configuration-lexicon) [data](#folder-context-configuration-lexicon-data)

## recovery.data.json

- Subject: recovery
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 305

Blank lines 0

Bytes 13783

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.412b63d3bb4ae04ad092dc23dc15261799f3959427520e7a92f4def0d197d5c9.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [lexicon](#folder-context-configuration-lexicon) [data](#folder-context-configuration-lexicon-data)

## schema.data.json

- Subject: schema
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 277

Blank lines 0

Bytes 13208

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.d1ae83ae589ec192b072c806d99f4e36b19de08e27c3fb1d345d1fe03b1b4896.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [lexicon](#folder-context-configuration-lexicon) [data](#folder-context-configuration-lexicon-data)

## security.data.json

- Subject: security
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 636

Blank lines 0

Bytes 29130

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.7ae5bb394854a1bcc7d7429d0de32d94e0006f39a95dbfd45a5ca78cd924aa1e.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [lexicon](#folder-context-configuration-lexicon) [data](#folder-context-configuration-lexicon-data)

## style.architecture.data.json

- Subject: style
- Concern: data
- Variant: architecture
- Layer: domain

### Stats

Files 1

Lines of code 239

Blank lines 0

Bytes 10572

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.e2f5bae5f69c3907f27216add3cfb632dbe70a1d11a8be54e820302e02881eb0.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [lexicon](#folder-context-configuration-lexicon) [data](#folder-context-configuration-lexicon-data)

## surface.coordination.data.json

- Subject: surface
- Concern: data
- Variant: coordination
- Layer: domain

### Stats

Files 1

Lines of code 570

Blank lines 0

Bytes 27683

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.514b4e0cd9a738ea621ac9a78accdab82c5bc796d5fbaeed96152a7a134405ab.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [lexicon](#folder-context-configuration-lexicon) [data](#folder-context-configuration-lexicon-data)

## taxonomy.data.json

- Subject: taxonomy
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 825

Blank lines 0

Bytes 42711

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.d8fc9ff956cd0cea0efa48cc09e8da15f87516f88bb50bedd4e78694f80f4555.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [lexicon](#folder-context-configuration-lexicon) [data](#folder-context-configuration-lexicon-data)

## transaction.data.json

- Subject: transaction
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 280

Blank lines 0

Bytes 12870

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.0ead4e7c798d3cffb6ab66565e25cd374674432ca942d6cf86ab38617991de8e.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [lexicon](#folder-context-configuration-lexicon) [data](#folder-context-configuration-lexicon-data)

## vocabulary.data.json

- Subject: vocabulary
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 452

Blank lines 0

Bytes 20289

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.66b21c59dd2c82efd5349a52f2a06d7f5ff7608f6ab74984ff3ac558cca4065e.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration)

## principle

A **subject** holding **30** files, **19449** lines of code, **0** definitions and **0** call edges.

### Stats

Files 30

Lines of code 19449

Blank lines 0

Bytes 885298

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

### Folders

[data](#folder-context-configuration-principle-data)

A **concern** on the **domain** layer holding **30** files, **19449** lines of code, **0** definitions and **0** call edges.

[root](#folder-context) [configuration](#folder-context-configuration) [principle](#folder-context-configuration-principle)

## data

A **concern** on the **domain** layer holding **30** files, **19449** lines of code, **0** definitions and **0** call edges.

### Stats

Files 30

Lines of code 19449

Blank lines 0

Bytes 885298

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

### Files

[anti-pattern.data.json](#file-context-configuration-principle-data-anti-pattern-data-json)

- Subject: anti-pattern
- Concern: data
- Layer: domain
- 3080 lines of code
- 0 definitions
- 0 call edges

[architecture.domain.data.json](#file-context-configuration-principle-data-architecture-domain-data-json)

- Subject: architecture
- Concern: data
- Variant: domain
- Layer: domain
- 472 lines of code
- 0 definitions
- 0 call edges

[binding.data.json](#file-context-configuration-principle-data-binding-data-json)

- Subject: binding
- Concern: data
- Layer: domain
- 285 lines of code
- 0 definitions
- 0 call edges

[causality.data.json](#file-context-configuration-principle-data-causality-data-json)

- Subject: causality
- Concern: data
- Layer: domain
- 484 lines of code
- 0 definitions
- 0 call edges

[contract.data.json](#file-context-configuration-principle-data-contract-data-json)

- Subject: contract
- Concern: data
- Layer: domain
- 970 lines of code
- 0 definitions
- 0 call edges

[coordination.data.json](#file-context-configuration-principle-data-coordination-data-json)

- Subject: coordination
- Concern: data
- Layer: domain
- 329 lines of code
- 0 definitions
- 0 call edges

[correctness.data.json](#file-context-configuration-principle-data-correctness-data-json)

- Subject: correctness
- Concern: data
- Layer: domain
- 720 lines of code
- 0 definitions
- 0 call edges

[deployment.data.json](#file-context-configuration-principle-data-deployment-data-json)

- Subject: deployment
- Concern: data
- Layer: domain
- 346 lines of code
- 0 definitions
- 0 call edges

[design.modular.data.json](#file-context-configuration-principle-data-design-modular-data-json)

- Subject: design
- Concern: data
- Variant: modular
- Layer: domain
- 1109 lines of code
- 0 definitions
- 0 call edges

[design.solid.data.json](#file-context-configuration-principle-data-design-solid-data-json)

- Subject: design
- Concern: data
- Variant: solid
- Layer: domain
- 268 lines of code
- 0 definitions
- 0 call edges

[event.data.json](#file-context-configuration-principle-data-event-data-json)

- Subject: event
- Concern: data
- Layer: domain
- 728 lines of code
- 0 definitions
- 0 call edges

[failure.data.json](#file-context-configuration-principle-data-failure-data-json)

- Subject: failure
- Concern: data
- Layer: domain
- 657 lines of code
- 0 definitions
- 0 call edges

[governance.review.data.json](#file-context-configuration-principle-data-governance-review-data-json)

- Subject: governance
- Concern: data
- Variant: review
- Layer: domain
- 605 lines of code
- 0 definitions
- 0 call edges

[metadata.data.json](#file-context-configuration-principle-data-metadata-data-json)

- Subject: metadata
- Concern: data
- Layer: domain
- 340 lines of code
- 0 definitions
- 0 call edges

[metaprogramming.data.json](#file-context-configuration-principle-data-metaprogramming-data-json)

- Subject: metaprogramming
- Concern: data
- Layer: domain
- 387 lines of code
- 0 definitions
- 0 call edges

[model.data.json](#file-context-configuration-principle-data-model-data-json)

- Subject: model
- Concern: data
- Layer: domain
- 569 lines of code
- 0 definitions
- 0 call edges

[observability.data.json](#file-context-configuration-principle-data-observability-data-json)

- Subject: observability
- Concern: data
- Layer: domain
- 516 lines of code
- 0 definitions
- 0 call edges

[pattern.behavioral.data.json](#file-context-configuration-principle-data-pattern-behavioral-data-json)

- Subject: pattern
- Concern: data
- Variant: behavioral
- Layer: domain
- 437 lines of code
- 0 definitions
- 0 call edges

[pattern.creational.data.json](#file-context-configuration-principle-data-pattern-creational-data-json)

- Subject: pattern
- Concern: data
- Variant: creational
- Layer: domain
- 181 lines of code
- 0 definitions
- 0 call edges

[pattern.structural.data.json](#file-context-configuration-principle-data-pattern-structural-data-json)

- Subject: pattern
- Concern: data
- Variant: structural
- Layer: domain
- 232 lines of code
- 0 definitions
- 0 call edges

[performance.data.json](#file-context-configuration-principle-data-performance-data-json)

- Subject: performance
- Concern: data
- Layer: domain
- 1067 lines of code
- 0 definitions
- 0 call edges

[pipeline.data.json](#file-context-configuration-principle-data-pipeline-data-json)

- Subject: pipeline
- Concern: data
- Layer: domain
- 381 lines of code
- 0 definitions
- 0 call edges

[plugin.data.json](#file-context-configuration-principle-data-plugin-data-json)

- Subject: plugin
- Concern: data
- Layer: domain
- 334 lines of code
- 0 definitions
- 0 call edges

[recovery.data.json](#file-context-configuration-principle-data-recovery-data-json)

- Subject: recovery
- Concern: data
- Layer: domain
- 510 lines of code
- 0 definitions
- 0 call edges

[schema.data.json](#file-context-configuration-principle-data-schema-data-json)

- Subject: schema
- Concern: data
- Layer: domain
- 585 lines of code
- 0 definitions
- 0 call edges

[security.data.json](#file-context-configuration-principle-data-security-data-json)

- Subject: security
- Concern: data
- Layer: domain
- 1054 lines of code
- 0 definitions
- 0 call edges

[style.architecture.data.json](#file-context-configuration-principle-data-style-architecture-data-json)

- Subject: style
- Concern: data
- Variant: architecture
- Layer: domain
- 399 lines of code
- 0 definitions
- 0 call edges

[surface.coordination.data.json](#file-context-configuration-principle-data-surface-coordination-data-json)

- Subject: surface
- Concern: data
- Variant: coordination
- Layer: domain
- 945 lines of code
- 0 definitions
- 0 call edges

[taxonomy.data.json](#file-context-configuration-principle-data-taxonomy-data-json)

- Subject: taxonomy
- Concern: data
- Layer: domain
- 903 lines of code
- 0 definitions
- 0 call edges

[transaction.data.json](#file-context-configuration-principle-data-transaction-data-json)

- Subject: transaction
- Concern: data
- Layer: domain
- 556 lines of code
- 0 definitions
- 0 call edges

[root](#folder-context) [configuration](#folder-context-configuration) [principle](#folder-context-configuration-principle) [data](#folder-context-configuration-principle-data)

## anti-pattern.data.json

- Subject: anti-pattern
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 3080

Blank lines 0

Bytes 138454

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.9f0ed23cd1ed1006c8b6460e0346791340410109f93601aa55eb272f0c4123fc.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [principle](#folder-context-configuration-principle) [data](#folder-context-configuration-principle-data)

## architecture.domain.data.json

- Subject: architecture
- Concern: data
- Variant: domain
- Layer: domain

### Stats

Files 1

Lines of code 472

Blank lines 0

Bytes 21533

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.000687a852c0963bbd8b83683c969da7b2f8e18eecb36cac52b5ff5b61abd87b.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [principle](#folder-context-configuration-principle) [data](#folder-context-configuration-principle-data)

## binding.data.json

- Subject: binding
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 285

Blank lines 0

Bytes 13158

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.1c623019e852f699ad4da4a9edcac761d79579ccd9a409a28be3b939e58988ea.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [principle](#folder-context-configuration-principle) [data](#folder-context-configuration-principle-data)

## causality.data.json

- Subject: causality
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 484

Blank lines 0

Bytes 22156

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.fac67e64e0ee5500963e4f9454eacef31a426390707a06e01995b64f2d1aa6ac.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [principle](#folder-context-configuration-principle) [data](#folder-context-configuration-principle-data)

## contract.data.json

- Subject: contract
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 970

Blank lines 0

Bytes 42113

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.450c6e70a147a53b8034aa31412170efa6d10679d30711cb5a8fcaf9ab1eb59f.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [principle](#folder-context-configuration-principle) [data](#folder-context-configuration-principle-data)

## coordination.data.json

- Subject: coordination
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 329

Blank lines 0

Bytes 15113

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.92a5f8ff33916281e25ba624d591aefd6ea630fa718f1ca9eec35701606b7b07.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [principle](#folder-context-configuration-principle) [data](#folder-context-configuration-principle-data)

## correctness.data.json

- Subject: correctness
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 720

Blank lines 0

Bytes 32180

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.6fe5c905d62b91d0d02a3c49fce2b0add2840234fd52dd0b0421e7b2780e4f59.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [principle](#folder-context-configuration-principle) [data](#folder-context-configuration-principle-data)

## deployment.data.json

- Subject: deployment
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 346

Blank lines 0

Bytes 15800

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.1f1e434d39fbb99c1977e252fa69fea8e615396692e34d9691dc6ac7b72a14cb.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [principle](#folder-context-configuration-principle) [data](#folder-context-configuration-principle-data)

## design.modular.data.json

- Subject: design
- Concern: data
- Variant: modular
- Layer: domain

### Stats

Files 1

Lines of code 1109

Blank lines 0

Bytes 47698

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.fc09f3c8d811e787118d4aacd6427ab7d799a705f79322737ab2972aa2471621.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [principle](#folder-context-configuration-principle) [data](#folder-context-configuration-principle-data)

## design.solid.data.json

- Subject: design
- Concern: data
- Variant: solid
- Layer: domain

### Stats

Files 1

Lines of code 268

Blank lines 0

Bytes 12374

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.7ffc80475ea489692c855599f7c39a0575a221d3b08c836bacf1810035d19f9d.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [principle](#folder-context-configuration-principle) [data](#folder-context-configuration-principle-data)

## event.data.json

- Subject: event
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 728

Blank lines 0

Bytes 32885

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.8f5eb5f2a4b648ebc3e4dbfbfccc424df8e8d497e96c249f05cf808375cbc224.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [principle](#folder-context-configuration-principle) [data](#folder-context-configuration-principle-data)

## failure.data.json

- Subject: failure
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 657

Blank lines 0

Bytes 28806

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.4c2a7275ca089ea036a9e7b82f6f7fbd1c4932d81abddd4c6629ae35222e6ea3.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [principle](#folder-context-configuration-principle) [data](#folder-context-configuration-principle-data)

## governance.review.data.json

- Subject: governance
- Concern: data
- Variant: review
- Layer: domain

### Stats

Files 1

Lines of code 605

Blank lines 0

Bytes 27719

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.86ab88c6be1017c87c68407f91085aed5453808539dd891dc2936c28e87fe1f1.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [principle](#folder-context-configuration-principle) [data](#folder-context-configuration-principle-data)

## metadata.data.json

- Subject: metadata
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 340

Blank lines 0

Bytes 14627

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.9b687fdccf2dc56468af58a359bf29c69a0ed2cfc813bb36e0ed856747f2a934.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [principle](#folder-context-configuration-principle) [data](#folder-context-configuration-principle-data)

## metaprogramming.data.json

- Subject: metaprogramming
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 387

Blank lines 0

Bytes 18213

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.86ba25b70e3752e608a3287edb567660a968461b24d1a25934d1e21a38f51505.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [principle](#folder-context-configuration-principle) [data](#folder-context-configuration-principle-data)

## model.data.json

- Subject: model
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 569

Blank lines 0

Bytes 25380

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.0e9e94e205e73a1e482c8f99724465df93391924acec92c6c5478f0aa4ef0676.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [principle](#folder-context-configuration-principle) [data](#folder-context-configuration-principle-data)

## observability.data.json

- Subject: observability
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 516

Blank lines 0

Bytes 22577

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.bac35aec24a557e058e8d702161970a161d278f586a3fbe6b25b3e3cbf7d4081.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [principle](#folder-context-configuration-principle) [data](#folder-context-configuration-principle-data)

## pattern.behavioral.data.json

- Subject: pattern
- Concern: data
- Variant: behavioral
- Layer: domain

### Stats

Files 1

Lines of code 437

Blank lines 0

Bytes 22559

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.bd303f50a1b1b117303a8f44dcf457cef388b03073f2ac1d6c76b329707c5d73.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [principle](#folder-context-configuration-principle) [data](#folder-context-configuration-principle-data)

## pattern.creational.data.json

- Subject: pattern
- Concern: data
- Variant: creational
- Layer: domain

### Stats

Files 1

Lines of code 181

Blank lines 0

Bytes 9241

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.79fbcb5cac0117237e81519ef89fd2297ffb472ca44494fc87d3af2354914618.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [principle](#folder-context-configuration-principle) [data](#folder-context-configuration-principle-data)

## pattern.structural.data.json

- Subject: pattern
- Concern: data
- Variant: structural
- Layer: domain

### Stats

Files 1

Lines of code 232

Blank lines 0

Bytes 12024

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.dece626858737a7ddf802ee81ca5b223b37bd54e9fe852cd88d643b544598645.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [principle](#folder-context-configuration-principle) [data](#folder-context-configuration-principle-data)

## performance.data.json

- Subject: performance
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 1067

Blank lines 0

Bytes 46982

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.dba609326370e7e2e511d7e486e3d98151d0fea7d6edcb04c6fca940fc24eac6.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [principle](#folder-context-configuration-principle) [data](#folder-context-configuration-principle-data)

## pipeline.data.json

- Subject: pipeline
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 381

Blank lines 0

Bytes 17048

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.ac28d8e89f387bb40c568f2ff35c0cad9ea326a73009913ee06b36a54fb0b0b0.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [principle](#folder-context-configuration-principle) [data](#folder-context-configuration-principle-data)

## plugin.data.json

- Subject: plugin
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 334

Blank lines 0

Bytes 15201

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.7ab43b1b1df249f58b3977d5c0cfdf9cfbcc97abfb1359a1fcca1a5c7bc13479.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [principle](#folder-context-configuration-principle) [data](#folder-context-configuration-principle-data)

## recovery.data.json

- Subject: recovery
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 510

Blank lines 0

Bytes 22077

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.d5a4b234db234a4ede9dd0bead6250fcdcffd2ebe1ddda0a057e3b4f15ae0f74.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [principle](#folder-context-configuration-principle) [data](#folder-context-configuration-principle-data)

## schema.data.json

- Subject: schema
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 585

Blank lines 0

Bytes 25178

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.d02907acf19a4e290125e5ec9512e5d702af32a01607bbb4f884d7c39cc0b38d.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [principle](#folder-context-configuration-principle) [data](#folder-context-configuration-principle-data)

## security.data.json

- Subject: security
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 1054

Blank lines 0

Bytes 47561

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.a69343b457733767a146364cb0f3e74f9a96adb5a9f690c91cd2ea40a6586e41.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [principle](#folder-context-configuration-principle) [data](#folder-context-configuration-principle-data)

## style.architecture.data.json

- Subject: style
- Concern: data
- Variant: architecture
- Layer: domain

### Stats

Files 1

Lines of code 399

Blank lines 0

Bytes 18019

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.79d450cb9aed790e5ee30b5d2683fb5de0c227706eae03473461572e633429c2.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [principle](#folder-context-configuration-principle) [data](#folder-context-configuration-principle-data)

## surface.coordination.data.json

- Subject: surface
- Concern: data
- Variant: coordination
- Layer: domain

### Stats

Files 1

Lines of code 945

Blank lines 0

Bytes 49330

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.d09e49126ffac7cac9942afd0a3d8673821ac2c5fe5cf520064c2414220c2fce.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [principle](#folder-context-configuration-principle) [data](#folder-context-configuration-principle-data)

## taxonomy.data.json

- Subject: taxonomy
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 903

Blank lines 0

Bytes 44167

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.a3d397f6d817b5483a01e9297d99578734444c358a4ad31534fe675ed6c86150.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [principle](#folder-context-configuration-principle) [data](#folder-context-configuration-principle-data)

## transaction.data.json

- Subject: transaction
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 556

Blank lines 0

Bytes 25125

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.14f23bf5a2cb9ddbc6fae29f8cb4f168384be2550aee8a6b7afe5eca04f904a5.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration)

## reason

A **subject** holding **20** files, **2690** lines of code, **0** definitions and **0** call edges.

### Stats

Files 20

Lines of code 2690

Blank lines 0

Bytes 105024

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

### Folders

[data](#folder-context-configuration-reason-data)

A **concern** on the **domain** layer holding **20** files, **2690** lines of code, **0** definitions and **0** call edges.

[root](#folder-context) [configuration](#folder-context-configuration) [reason](#folder-context-configuration-reason)

## data

A **concern** on the **domain** layer holding **20** files, **2690** lines of code, **0** definitions and **0** call edges.

### Stats

Files 20

Lines of code 2690

Blank lines 0

Bytes 105024

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

### Files

[axis.data.json](#file-context-configuration-reason-data-axis-data-json)

- Subject: axis
- Concern: data
- Layer: domain
- 77 lines of code
- 0 definitions
- 0 call edges

[axis.universal.data.json](#file-context-configuration-reason-data-axis-universal-data-json)

- Subject: axis
- Concern: data
- Variant: universal
- Layer: domain
- 46 lines of code
- 0 definitions
- 0 call edges

[dimension.data.json](#file-context-configuration-reason-data-dimension-data-json)

- Subject: dimension
- Concern: data
- Layer: domain
- 62 lines of code
- 0 definitions
- 0 call edges

[failure.data.json](#file-context-configuration-reason-data-failure-data-json)

- Subject: failure
- Concern: data
- Layer: domain
- 150 lines of code
- 0 definitions
- 0 call edges

[index.data.json](#file-context-configuration-reason-data-index-data-json)

- Subject: index
- Concern: data
- Layer: domain
- 57 lines of code
- 0 definitions
- 0 call edges

[invariant.data.json](#file-context-configuration-reason-data-invariant-data-json)

- Subject: invariant
- Concern: data
- Layer: domain
- 146 lines of code
- 0 definitions
- 0 call edges

[layer.data.json](#file-context-configuration-reason-data-layer-data-json)

- Subject: layer
- Concern: data
- Layer: domain
- 25 lines of code
- 0 definitions
- 0 call edges

[lens.data.json](#file-context-configuration-reason-data-lens-data-json)

- Subject: lens
- Concern: data
- Layer: domain
- 229 lines of code
- 0 definitions
- 0 call edges

[link.data.json](#file-context-configuration-reason-data-link-data-json)

- Subject: link
- Concern: data
- Layer: domain
- 12 lines of code
- 0 definitions
- 0 call edges

[loop.derivation.data.json](#file-context-configuration-reason-data-loop-derivation-data-json)

- Subject: loop
- Concern: data
- Variant: derivation
- Layer: domain
- 75 lines of code
- 0 definitions
- 0 call edges

[math.domain.data.json](#file-context-configuration-reason-data-math-domain-data-json)

- Subject: math
- Concern: data
- Variant: domain
- Layer: domain
- 55 lines of code
- 0 definitions
- 0 call edges

[math.kind.data.json](#file-context-configuration-reason-data-math-kind-data-json)

- Subject: math
- Concern: data
- Variant: kind
- Layer: domain
- 93 lines of code
- 0 definitions
- 0 call edges

[mode.data.json](#file-context-configuration-reason-data-mode-data-json)

- Subject: mode
- Concern: data
- Layer: domain
- 61 lines of code
- 0 definitions
- 0 call edges

[model.data.json](#file-context-configuration-reason-data-model-data-json)

- Subject: model
- Concern: data
- Layer: domain
- 90 lines of code
- 0 definitions
- 0 call edges

[node.data.json](#file-context-configuration-reason-data-node-data-json)

- Subject: node
- Concern: data
- Layer: domain
- 595 lines of code
- 0 definitions
- 0 call edges

[pattern.kind.data.json](#file-context-configuration-reason-data-pattern-kind-data-json)

- Subject: pattern
- Concern: data
- Variant: kind
- Layer: domain
- 51 lines of code
- 0 definitions
- 0 call edges

[representation.data.json](#file-context-configuration-reason-data-representation-data-json)

- Subject: representation
- Concern: data
- Layer: domain
- 55 lines of code
- 0 definitions
- 0 call edges

[substrate.data.json](#file-context-configuration-reason-data-substrate-data-json)

- Subject: substrate
- Concern: data
- Layer: domain
- 68 lines of code
- 0 definitions
- 0 call edges

[surface.data.json](#file-context-configuration-reason-data-surface-data-json)

- Subject: surface
- Concern: data
- Layer: domain
- 594 lines of code
- 0 definitions
- 0 call edges

[technique.data.json](#file-context-configuration-reason-data-technique-data-json)

- Subject: technique
- Concern: data
- Layer: domain
- 149 lines of code
- 0 definitions
- 0 call edges

[root](#folder-context) [configuration](#folder-context-configuration) [reason](#folder-context-configuration-reason) [data](#folder-context-configuration-reason-data)

## axis.data.json

- Subject: axis
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 77

Blank lines 0

Bytes 2861

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.7ddda5ba6202f856d204e7adc1a7a24c2cee37f5d0cac02e5deadb6fd2021095.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [reason](#folder-context-configuration-reason) [data](#folder-context-configuration-reason-data)

## axis.universal.data.json

- Subject: axis
- Concern: data
- Variant: universal
- Layer: domain

### Stats

Files 1

Lines of code 46

Blank lines 0

Bytes 1671

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.daa7e47cee9ffbb65eb641e84508553e5bdb0522b3163e5edd7f865c18dc5cc6.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [reason](#folder-context-configuration-reason) [data](#folder-context-configuration-reason-data)

## dimension.data.json

- Subject: dimension
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 62

Blank lines 0

Bytes 2726

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.e892adb118be33f16976af4dd594ffe8e7b2a05a41f7e314a4e248cb63cb0202.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [reason](#folder-context-configuration-reason) [data](#folder-context-configuration-reason-data)

## failure.data.json

- Subject: failure
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 150

Blank lines 0

Bytes 8173

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.ca5e57a224e98d22b1be586d0d6b7e09286d2f3d509a4c7dd67889faf29d9d5b.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [reason](#folder-context-configuration-reason) [data](#folder-context-configuration-reason-data)

## index.data.json

- Subject: index
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 57

Blank lines 0

Bytes 1273

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.d219abd4a10846333b36076f34f11b6dd6a4ea7caaac8e5623c3c4da7a578026.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [reason](#folder-context-configuration-reason) [data](#folder-context-configuration-reason-data)

## invariant.data.json

- Subject: invariant
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 146

Blank lines 0

Bytes 6185

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.dd06456d50e5f1465cad37b4f1a19a7197369dceeeac816d6821a75c06dbfcf8.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [reason](#folder-context-configuration-reason) [data](#folder-context-configuration-reason-data)

## layer.data.json

- Subject: layer
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 25

Blank lines 0

Bytes 1247

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.79406c05e1d1d4ec29f3f99a08d3a6bef608dc0e5aa2efe07f3a07ac4def3382.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [reason](#folder-context-configuration-reason) [data](#folder-context-configuration-reason-data)

## lens.data.json

- Subject: lens
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 229

Blank lines 0

Bytes 8328

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.afbbb71ac5cc08d6971e5bcd9c1c84ade13edfaf27a0427ca7f5db91ab34bf7b.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [reason](#folder-context-configuration-reason) [data](#folder-context-configuration-reason-data)

## link.data.json

- Subject: link
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 12

Blank lines 0

Bytes 391

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.32ead5e15cca261910b6c6241a5dbce9db0c69e4f3bf1af4767790fc98f1b3ca.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [reason](#folder-context-configuration-reason) [data](#folder-context-configuration-reason-data)

## loop.derivation.data.json

- Subject: loop
- Concern: data
- Variant: derivation
- Layer: domain

### Stats

Files 1

Lines of code 75

Blank lines 0

Bytes 2770

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.e9837f8c062c9fae9aa09a8baf23590f0b3a6398d592c248065d1da4b1bbef70.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [reason](#folder-context-configuration-reason) [data](#folder-context-configuration-reason-data)

## math.domain.data.json

- Subject: math
- Concern: data
- Variant: domain
- Layer: domain

### Stats

Files 1

Lines of code 55

Blank lines 0

Bytes 2499

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.2b5640f23cb16ce329d05a7623dfeb9aa185d968d1e49d0d049c64eb9ee51320.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [reason](#folder-context-configuration-reason) [data](#folder-context-configuration-reason-data)

## math.kind.data.json

- Subject: math
- Concern: data
- Variant: kind
- Layer: domain

### Stats

Files 1

Lines of code 93

Blank lines 0

Bytes 3862

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.9bd42a7165145c3bb46f223687d0f2e42993f926752bf0dbb04da92ea3cd6e89.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [reason](#folder-context-configuration-reason) [data](#folder-context-configuration-reason-data)

## mode.data.json

- Subject: mode
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 61

Blank lines 0

Bytes 2837

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.40fd2734bf2357229bc070bf636c89b89fc47fa3d11cfab26ebe2a8ebba1342a.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [reason](#folder-context-configuration-reason) [data](#folder-context-configuration-reason-data)

## model.data.json

- Subject: model
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 90

Blank lines 0

Bytes 3206

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.5cf653df428f1dad02ea11a9e7e6bd2748093814a5d11d916c2049cd21e77737.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [reason](#folder-context-configuration-reason) [data](#folder-context-configuration-reason-data)

## node.data.json

- Subject: node
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 595

Blank lines 0

Bytes 20101

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.eadd24dbc962a9773c738f343473790e231fb58c8db9167fb03a8c5b511beb38.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [reason](#folder-context-configuration-reason) [data](#folder-context-configuration-reason-data)

## pattern.kind.data.json

- Subject: pattern
- Concern: data
- Variant: kind
- Layer: domain

### Stats

Files 1

Lines of code 51

Blank lines 0

Bytes 2325

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.96ece4a1223866a08cdec09a5409f8e6e5cd42e16c96f79bf9b4d9800001b7ad.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [reason](#folder-context-configuration-reason) [data](#folder-context-configuration-reason-data)

## representation.data.json

- Subject: representation
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 55

Blank lines 0

Bytes 2486

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.502a6ddd23f366d56b58b2e5d269e2a395df78d9b5b02bad5b7c6c3839b96f7e.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [reason](#folder-context-configuration-reason) [data](#folder-context-configuration-reason-data)

## substrate.data.json

- Subject: substrate
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 68

Blank lines 0

Bytes 2673

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.e105947b11cf703afaf2c976e56b56d84e23e751d6415fe083512cc143cf8d46.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [reason](#folder-context-configuration-reason) [data](#folder-context-configuration-reason-data)

## surface.data.json

- Subject: surface
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 594

Blank lines 0

Bytes 22396

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.9a19bfdcc6a235aec38b41b5426e1957ee5fd2de01cf2809e2e17b37f8d7a7e8.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [reason](#folder-context-configuration-reason) [data](#folder-context-configuration-reason-data)

## technique.data.json

- Subject: technique
- Concern: data
- Layer: domain

### Stats

Files 1

Lines of code 149

Blank lines 0

Bytes 7014

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.4efe67dc98bde79e75d1646d17691af9b2089e6f8d9f461ee05b16b7f29221a0.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration)

## schemas

A **concern** on the **infrastructure** layer holding **6** files, **319** lines of code, **29** definitions and **0** call edges.

### Stats

Files 6

Lines of code 319

Blank lines 18

Bytes 10663

Definitions 29

Exported 10

Callable 1

Call edges 0

isolated flow 29

Findings no anomalies

the folder's walk 796 steps

### Files

[algorithm.schema.ts](#file-context-configuration-schemas-algorithm-schema-ts)

- Subject: algorithm
- Concern: schema
- Layer: infrastructure
- 39 lines of code
- 4 definitions
- 0 call edges

[architecture.schema.ts](#file-context-configuration-schemas-architecture-schema-ts)

- Subject: architecture
- Concern: schema
- Layer: infrastructure
- 42 lines of code
- 3 definitions
- 0 call edges

[grammar.schema.ts](#file-context-configuration-schemas-grammar-schema-ts)

- Subject: grammar
- Concern: schema
- Layer: infrastructure
- 61 lines of code
- 3 definitions
- 0 call edges

[lexicon.schema.ts](#file-context-configuration-schemas-lexicon-schema-ts)

- Subject: lexicon
- Concern: schema
- Layer: infrastructure
- 25 lines of code
- 2 definitions
- 0 call edges

[ontology.schema.ts](#file-context-configuration-schemas-ontology-schema-ts)

- Subject: ontology
- Concern: schema
- Layer: infrastructure
- 14 lines of code
- 1 definitions
- 0 call edges

[reason.schema.ts](#file-context-configuration-schemas-reason-schema-ts)

- Subject: reason
- Concern: schema
- Layer: infrastructure
- 138 lines of code
- 16 definitions
- 0 call edges

[root](#folder-context) [configuration](#folder-context-configuration) [schemas](#folder-context-configuration-schemas)

## algorithm.schema.ts

- Subject: algorithm
- Concern: schema
- Layer: infrastructure

### Stats

Files 1

Lines of code 39

Blank lines 3

Bytes 1381

Definitions 4

Exported 2

Callable 0

Call edges 0

isolated flow 4

Findings no anomalies

CONTRACT_KIND:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CONTRACTS:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CONTRACTS_TARGET:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ALGO_SCHEMA:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 103 steps

### Syntax kinds

identifier 47

pair 26

property_identifier 25

string 18

string_fragment 18

import_specifier 13

call_expression 9

arguments 9

### Once only

program 1

type_annotation 1

type_identifier 1

false 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.5a402fbd162d22c226a35064c2d27af344a11b7ed7be161821ac083f7a2ec25d.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [schemas](#folder-context-configuration-schemas)

## architecture.schema.ts

- Subject: architecture
- Concern: schema
- Layer: infrastructure

### Stats

Files 1

Lines of code 42

Blank lines 3

Bytes 1231

Definitions 3

Exported 2

Callable 0

Call edges 0

isolated flow 3

Findings no anomalies

PRINCIPLE_KIND:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RELATED:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ARCH_SCHEMA:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 92 steps

### Syntax kinds

identifier 44

pair 24

property_identifier 24

import_specifier 14

string 7

string_fragment 7

import_statement 4

import_clause 4

### Once only

program 1

type_annotation 1

type_identifier 1

object 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.cb6ee0abe96e13535d4c34f0ca803d16d8a37acd408b052dede2db80847e068d.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [schemas](#folder-context-configuration-schemas)

## grammar.schema.ts

- Subject: grammar
- Concern: schema
- Layer: infrastructure

### Stats

Files 1

Lines of code 61

Blank lines 3

Bytes 1676

Definitions 3

Exported 2

Callable 0

Call edges 0

isolated flow 3

Findings no anomalies

PAG_KINDS:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GROUNDS:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAG_SCHEMA:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 113 steps

### Syntax kinds

identifier 50

property_identifier 37

pair 33

import_specifier 12

string 10

string_fragment 10

object 5

array 5

### Once only

program 1

as_expression 1

generic_type 1

new_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.f47b7e51cb035befdbb7a42bc7ae06136bbb0d4012d44c6fefa155503da8f084.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [schemas](#folder-context-configuration-schemas)

## lexicon.schema.ts

- Subject: lexicon
- Concern: schema
- Layer: infrastructure

### Stats

Files 1

Lines of code 25

Blank lines 2

Bytes 682

Definitions 2

Exported 2

Callable 0

Call edges 0

isolated flow 2

Findings no anomalies

TERM_KIND:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LEX_SCHEMA:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 48 steps

### Syntax kinds

identifier 22

pair 11

property_identifier 11

import_specifier 9

string 5

string_fragment 5

import_statement 3

import_clause 3

### Once only

program 1

type_annotation 1

type_identifier 1

object 1

call_expression 1

arguments 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.c6ffad762e2cd2fef19de0339852d17ea4f3d1223ddb225807fe91de945063b6.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [schemas](#folder-context-configuration-schemas)

## ontology.schema.ts

- Subject: ontology
- Concern: schema
- Layer: infrastructure

### Stats

Files 1

Lines of code 14

Blank lines 1

Bytes 960

Definitions 1

Exported 1

Callable 0

Call edges 0

isolated flow 1

Findings no anomalies

ONTOLOGY_SCHEMA:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 54 steps

### Syntax kinds

identifier 29

string_fragment 12

import_specifier 10

array 8

import_statement 7

import_clause 7

named_imports 7

string 7

### Once only

program 1

export_statement 1

lexical_declaration 1

variable_declarator 1

generic_type 1

type_arguments 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.d9bd865de80eceb005c692d2070963a99324cf090c339114bece117183b1494e.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [schemas](#folder-context-configuration-schemas)

## reason.schema.ts

- Subject: reason
- Concern: schema
- Layer: infrastructure

### Stats

Files 1

Lines of code 138

Blank lines 6

Bytes 4733

Definitions 16

Exported 1

Callable 1

Call edges 0

isolated flow 16

Findings no anomalies

at:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SURFACES:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TECHNIQUES:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GROUNDS:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GROUNDED_BY:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

AXIS:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DIMENSION:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

INVARIANT:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LAYER:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MATH_DOMAIN:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MATH_TYPE:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MODE:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NODE:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

KIND_SCHEMAS:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

STRUCTURE_SCHEMAS:135
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REASON_SCHEMA:141
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 386 steps

### Syntax kinds

identifier 186

pair 103

property_identifier 98

string_fragment 54

string 53

arguments 39

call_expression 38

array 24

### Once only

program 1

function_expression 1

statement_block 1

return_statement 1

template_string 1

export_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.b49a5b2d8dc35e108ed923443bdebb11c52acf7c90d4b3aed5597f44fc46b86f.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration)

## strings

A **concern** on the **product** layer holding **11** files, **655** lines of code, **173** definitions and **3** call edges.

### Stats

Files 11

Lines of code 655

Blank lines 165

Bytes 38741

Definitions 173

Exported 172

Callable 116

Call edges 3

isolated flow 85

leaf flow 85

relay flow 3

Findings no anomalies

the folder's walk 1917 steps

### Files

[algorithm.strings.ts](#file-context-configuration-strings-algorithm-strings-ts)

- Subject: algorithm
- Concern: strings
- Layer: product
- 19 lines of code
- 6 definitions
- 0 call edges

[architecture.strings.ts](#file-context-configuration-strings-architecture-strings-ts)

- Subject: architecture
- Concern: strings
- Layer: product
- 3 lines of code
- 1 definitions
- 0 call edges

[field.strings.ts](#file-context-configuration-strings-field-strings-ts)

- Subject: field
- Concern: strings
- Layer: product
- 37 lines of code
- 7 definitions
- 0 call edges

[grammar.strings.ts](#file-context-configuration-strings-grammar-strings-ts)

- Subject: grammar
- Concern: strings
- Layer: product
- 12 lines of code
- 4 definitions
- 0 call edges

[layer.strings.ts](#file-context-configuration-strings-layer-strings-ts)

- Subject: layer
- Concern: strings
- Layer: product
- 13 lines of code
- 4 definitions
- 0 call edges

[lexicon.strings.ts](#file-context-configuration-strings-lexicon-strings-ts)

- Subject: lexicon
- Concern: strings
- Layer: product
- 31 lines of code
- 14 definitions
- 0 call edges

[ontology.report.strings.ts](#file-context-configuration-strings-ontology-report-strings-ts)

- Subject: ontology
- Concern: strings
- Variant: report
- Layer: product
- 258 lines of code
- 55 definitions
- 3 call edges

[ontology.strings.ts](#file-context-configuration-strings-ontology-strings-ts)

- Subject: ontology
- Concern: strings
- Layer: product
- 25 lines of code
- 8 definitions
- 0 call edges

[reason.strings.ts](#file-context-configuration-strings-reason-strings-ts)

- Subject: reason
- Concern: strings
- Layer: product
- 20 lines of code
- 10 definitions
- 0 call edges

[validation.report.strings.ts](#file-context-configuration-strings-validation-report-strings-ts)

- Subject: validation
- Concern: strings
- Variant: report
- Layer: product
- 160 lines of code
- 31 definitions
- 0 call edges

[validation.strings.ts](#file-context-configuration-strings-validation-strings-ts)

- Subject: validation
- Concern: strings
- Layer: product
- 77 lines of code
- 33 definitions
- 0 call edges

[root](#folder-context) [configuration](#folder-context-configuration) [strings](#folder-context-configuration-strings)

## algorithm.strings.ts

- Subject: algorithm
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 19

Blank lines 6

Bytes 1091

Definitions 6

Exported 6

Callable 6

Call edges 0

leaf flow 4

isolated flow 2

Findings no anomalies

derivationUnknownStage:7
**leaf** · `in 1` · `out 0`
calls: none
called by: [entryDefect](37-Anatomy.GovLab-Context#file-context-core-validators-algorithm-derivation-validator-ts)

derivationSelfMapped:11
**leaf** · `in 1` · `out 0`
calls: none
called by: [entryDefect](37-Anatomy.GovLab-Context#file-context-core-validators-algorithm-derivation-validator-ts)

derivationUnknownRecord:15
**leaf** · `in 1` · `out 0`
calls: none
called by: [entryDefect](37-Anatomy.GovLab-Context#file-context-core-validators-algorithm-derivation-validator-ts)

derivationUnstaged:19
**leaf** · `in 1` · `out 0`
calls: none
called by: [derivationMapDefect](37-Anatomy.GovLab-Context#file-context-core-validators-algorithm-derivation-validator-ts)

tierOf:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

unknownClosureId:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 59 steps

### Syntax kinds

identifier 26

string_fragment 13

type_annotation 12

predefined_type 12

template_substitution 7

export_statement 6

lexical_declaration 6

variable_declarator 6

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

readonly_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.944c2d2e5130e14610063c6b67067c199b4347234f0032c9debb2cf48274b02f.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [strings](#folder-context-configuration-strings)

## architecture.strings.ts

- Subject: architecture
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 3

Blank lines 0

Bytes 119

Definitions 1

Exported 1

Callable 1

Call edges 0

leaf flow 1

Findings no anomalies

severityOf:1
**leaf** · `in 1` · `out 0`
calls: none
called by: [normalizePrinciple](37-Anatomy.GovLab-Context#file-context-core-normalizers-architecture-normalizer-ts)

the file's walk 9 steps

### Syntax kinds

identifier 4

type_annotation 2

predefined_type 2

string_fragment 2

program 1

export_statement 1

lexical_declaration 1

variable_declarator 1

### Once only

program 1

export_statement 1

lexical_declaration 1

variable_declarator 1

function_expression 1

formal_parameters 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.50c71df848db0accf5f4fe69a2094042253248519c9b341a2e3283035e9b91d1.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [strings](#folder-context-configuration-strings)

## field.strings.ts

- Subject: field
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 37

Blank lines 7

Bytes 1296

Definitions 7

Exported 7

Callable 5

Call edges 0

leaf flow 5

isolated flow 2

Findings no anomalies

missingField:17
**leaf** · `in 1` · `out 0`
calls: none
called by: [fieldDefect](37-Anatomy.GovLab-Context#file-context-core-validators-field-validator-ts)

misshapenField:21
**leaf** · `in 1` · `out 0`
calls: none
called by: [fieldDefect](37-Anatomy.GovLab-Context#file-context-core-validators-field-validator-ts)

nonKebabId:25
**leaf** · `in 1` · `out 0`
calls: none
called by: [recordDefects](37-Anatomy.GovLab-Context#file-context-core-validators-field-validator-ts)

refusedRecord:29
**leaf** · `in 1` · `out 0`
calls: none
called by: [refuseRecord](37-Anatomy.GovLab-Context#file-context-core-validators-field-validator-ts)

outsideVocabulary:38
**leaf** · `in 1` · `out 0`
calls: none
called by: [asClosed](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts)

SHAPE_NAMES:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NO_ID:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 87 steps

### Syntax kinds

identifier 35

string_fragment 24

type_annotation 17

predefined_type 17

string 13

property_identifier 11

required_parameter 11

template_substitution 11

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

object 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.002644eb3741572f1f4005e8e4b32d896567116dd53037a2416384bb5eed4fe0.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [strings](#folder-context-configuration-strings)

## grammar.strings.ts

- Subject: grammar
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 12

Blank lines 3

Bytes 550

Definitions 4

Exported 4

Callable 4

Call edges 0

leaf flow 4

Findings no anomalies

undeclaredPagKind:1
**leaf** · `in 1` · `out 0`
calls: none
called by: [refused](37-Anatomy.GovLab-Context#file-context-core-normalizers-grammar-normalizer-ts)

missingRequiredSlot:5
**leaf** · `in 1` · `out 0`
calls: none
called by: [slotViolation](37-Anatomy.GovLab-Context#file-context-core-resolvers-template-resolver-ts)

enumViolation:9
**leaf** · `in 1` · `out 0`
calls: none
called by: [slotViolation](37-Anatomy.GovLab-Context#file-context-core-resolvers-template-resolver-ts)

unknownTemplateType:13
**leaf** · `in 1` · `out 0`
calls: none
called by: [assemble](37-Anatomy.GovLab-Context#file-context-core-factories-grammar-factory-ts)

the file's walk 36 steps

### Syntax kinds

identifier 16

type_annotation 8

predefined_type 8

string_fragment 5

export_statement 4

lexical_declaration 4

variable_declarator 4

function_expression 4

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.03f72f77f1377f6549f458485330a3ef880a98743761a3e973ff5e8fb4904262.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [strings](#folder-context-configuration-strings)

## layer.strings.ts

- Subject: layer
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 13

Blank lines 4

Bytes 1016

Definitions 4

Exported 4

Callable 4

Call edges 0

isolated flow 2

leaf flow 2

Findings no anomalies

scopeSeparationRule:11
**leaf** · `in 1` · `out 0`
calls: none
called by: [scopeSeparation](37-Anatomy.GovLab-Context#file-context-core-resolvers-layer-resolver-ts)

tradeoffRule:15
**leaf** · `in 1` · `out 0`
calls: none
called by: [irreducibleTradeoff](37-Anatomy.GovLab-Context#file-context-core-resolvers-layer-resolver-ts)

edgeKindOf:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

mechanismOf:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 62 steps

### Syntax kinds

identifier 28

string_fragment 16

template_substitution 13

type_annotation 10

member_expression 9

property_identifier 9

predefined_type 8

required_parameter 6

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

string 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.45c69a2515a1cf00ca8056b8f9f3fe7b618a12534338905a2d46a5f441ed9882.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [strings](#folder-context-configuration-strings)

## lexicon.strings.ts

- Subject: lexicon
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 31

Blank lines 13

Bytes 2118

Definitions 14

Exported 14

Callable 8

Call edges 0

leaf flow 8

isolated flow 6

Findings no anomalies

exampleShapeOf:1
**leaf** · `in 1` · `out 0`
calls: none
called by: [shapeOf](37-Anatomy.GovLab-Context#file-context-core-normalizers-lexicon-normalizer-ts)

misplacedExample:7
**leaf** · `in 1` · `out 0`
calls: none
called by: [placedDefects](37-Anatomy.GovLab-Context#file-context-core-validators-lexicon-validator-ts)

exampleTagMismatch:14
**leaf** · `in 1` · `out 0`
calls: none
called by: [placedDefects](37-Anatomy.GovLab-Context#file-context-core-validators-lexicon-validator-ts)

exampleFolderMismatch:18
**leaf** · `in 1` · `out 0`
calls: none
called by: [placedDefects](37-Anatomy.GovLab-Context#file-context-core-validators-lexicon-validator-ts)

renameFromDeclaredTag:28
**leaf** · `in 1` · `out 0`
calls: none
called by: [renameDefects](37-Anatomy.GovLab-Context#file-context-core-validators-lexicon-validator-ts)

renameUncovered:32
**leaf** · `in 1` · `out 0`
calls: none
called by: [renameDefects](37-Anatomy.GovLab-Context#file-context-core-validators-lexicon-validator-ts)

undeclaredPlacement:38
**leaf** · `in 1` · `out 0`
calls: none
called by: [undeclaredDefects](37-Anatomy.GovLab-Context#file-context-core-validators-lexicon-validator-ts)

undeclaredRefusal:42
**leaf** · `in 1` · `out 0`
calls: none
called by: [undeclaredDefects](37-Anatomy.GovLab-Context#file-context-core-validators-lexicon-validator-ts)

NO_EXAMPLE:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

UNNAMED_TAG:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NO_RENAME:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MALFORMED_RENAME:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SUBJECT_CHANGED:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

STRAY_EXAMPLE:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 99 steps

### Syntax kinds

identifier 44

string_fragment 24

type_annotation 19

predefined_type 19

export_statement 14

lexical_declaration 14

variable_declarator 14

required_parameter 11

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.430f2187856fc01e0fd154016a3456261eb1564fd46dc964315818cfca021971.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [strings](#folder-context-configuration-strings)

## ontology.report.strings.ts

- Subject: ontology
- Concern: strings
- Variant: report
- Layer: product

### Stats

Files 1

Lines of code 258

Blank lines 52

Bytes 16809

Definitions 55

Exported 54

Callable 30

Call edges 3

isolated flow 37

leaf flow 15

relay flow 3

Findings no anomalies

summaryRow:88
**relay** · `in 3` · `out 1`
calls: [noteSuffix](37-Anatomy.GovLab-Context#file-context-configuration-strings-ontology-report-strings-ts)
called by: [archEdgesRow](37-Anatomy.GovLab-Context#file-context-configuration-strings-ontology-report-strings-ts), [lexiconTermsRow](37-Anatomy.GovLab-Context#file-context-configuration-strings-ontology-report-strings-ts), [rowsOf](37-Anatomy.GovLab-Context#file-context-core-formatters-ontology-formatter-ts)

lexiconTermsRow:92
**relay** · `in 1` · `out 1`
calls: [summaryRow](37-Anatomy.GovLab-Context#file-context-configuration-strings-ontology-report-strings-ts)
called by: [summaryLines](37-Anatomy.GovLab-Context#file-context-core-formatters-ontology-formatter-ts)

archEdgesRow:96
**relay** · `in 1` · `out 1`
calls: [summaryRow](37-Anatomy.GovLab-Context#file-context-configuration-strings-ontology-report-strings-ts)
called by: [summaryLines](37-Anatomy.GovLab-Context#file-context-core-formatters-ontology-formatter-ts)

noteSuffix:84
**leaf** · `in 1` · `out 0`
calls: none
called by: [summaryRow](37-Anatomy.GovLab-Context#file-context-configuration-strings-ontology-report-strings-ts)

pagTemplateRow:100
**leaf** · `in 1` · `out 0`
calls: none
called by: [summaryLines](37-Anatomy.GovLab-Context#file-context-core-formatters-ontology-formatter-ts)

pagRecognitionRow:105
**leaf** · `in 1` · `out 0`
calls: none
called by: [summaryLines](37-Anatomy.GovLab-Context#file-context-core-formatters-ontology-formatter-ts)

pagBnfRow:109
**leaf** · `in 1` · `out 0`
calls: none
called by: [summaryLines](37-Anatomy.GovLab-Context#file-context-core-formatters-ontology-formatter-ts)

coverageRow:115
**leaf** · `in 1` · `out 0`
calls: none
called by: [coverageLines](37-Anatomy.GovLab-Context#file-context-core-formatters-ontology-formatter-ts)

coverageCell:119
**leaf** · `in 1` · `out 0`
calls: none
called by: [coverageLines](37-Anatomy.GovLab-Context#file-context-core-formatters-ontology-formatter-ts)

unreachedRow:124
**leaf** · `in 1` · `out 0`
calls: none
called by: [coverageLines](37-Anatomy.GovLab-Context#file-context-core-formatters-ontology-formatter-ts)

nativeBacklogRow:130
**leaf** · `in 1` · `out 0`
calls: none
called by: [nativeLines](37-Anatomy.GovLab-Context#file-context-core-formatters-ontology-formatter-ts)

nativeRow:150
**leaf** · `in 1` · `out 0`
calls: none
called by: [row](37-Anatomy.GovLab-Context#file-context-core-formatters-ontology-formatter-ts)

symbolStalenessRow:154
**leaf** · `in 1` · `out 0`
calls: none
called by: [nativeLines](37-Anatomy.GovLab-Context#file-context-core-formatters-ontology-formatter-ts)

nativeSubtotalRow:158
**leaf** · `in 1` · `out 0`
calls: none
called by: [nativeLines](37-Anatomy.GovLab-Context#file-context-core-formatters-ontology-formatter-ts)

totalRow:162
**leaf** · `in 1` · `out 0`
calls: none
called by: [nativeLines](37-Anatomy.GovLab-Context#file-context-core-formatters-ontology-formatter-ts)

moreTargets:187
**leaf** · `in 1` · `out 0`
calls: none
called by: [targetLines](37-Anatomy.GovLab-Context#file-context-core-formatters-ontology-report-formatter-ts)

divergentLine:200
**leaf** · `in 1` · `out 0`
calls: none
called by: [integrityLines](37-Anatomy.GovLab-Context#file-context-core-formatters-ontology-report-formatter-ts)

candidateLine:211
**leaf** · `in 1` · `out 0`
calls: none
called by: [integrityLines](37-Anatomy.GovLab-Context#file-context-core-formatters-ontology-report-formatter-ts)

REPORT_HEADING:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SUMMARY_ROWS:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[keywords = 0, slots = 0, verbless = 0, unknown = 0]: 101

**isolated** · `in 0` · `out 0`
calls: none
called by: none

COVERAGE_HEADING:113
**isolated** · `in 0` · `out 0`
calls: none
called by: none

declaredAbsent:120
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NATIVE_HEADING:128
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NATIVE_ROWS:134
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TARGETS_HEADING:166
**isolated** · `in 0` · `out 0`
calls: none
called by: none

targetLine:168
**isolated** · `in 0` · `out 0`
calls: none
called by: none

targetTrail:172
**isolated** · `in 0` · `out 0`
calls: none
called by: none

remediationLines:176
**isolated** · `in 0` · `out 0`
calls: none
called by: none

COMPOSES_HEADING:191
**isolated** · `in 0` · `out 0`
calls: none
called by: none

composesLine:193
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DIVERGENT_HEADING:197
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CANDIDATES_HEADING:208
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BACKLOG_HEADING:215
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NATIVE_LINES:218
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAG_LINES:235
**isolated** · `in 0` · `out 0`
calls: none
called by: none

missingCheckIndex:256
**isolated** · `in 0` · `out 0`
calls: none
called by: none

resolutionFailed:260
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RESOLUTION_CLEAN:264
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RESOLUTION_REPORT_ONLY:266
**isolated** · `in 0` · `out 0`
calls: none
called by: none

commandOf:268
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RESOLUTION_SUMMARY:272
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DEBUG_FLAG:275
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LIST_FLAG:277
**isolated** · `in 0` · `out 0`
calls: none
called by: none

STRICT_FLAG:279
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAG_SUMMARY:281
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAG_HEADING:284
**isolated** · `in 0` · `out 0`
calls: none
called by: none

documentRow:286
**isolated** · `in 0` · `out 0`
calls: none
called by: none

defectRow:290
**isolated** · `in 0` · `out 0`
calls: none
called by: none

documentsTotal:294
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pagFailed:298
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAG_CLEAN:302
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAG_REPORT_ONLY:304
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SYMBOLS_SUMMARY:306
**isolated** · `in 0` · `out 0`
calls: none
called by: none

symbolsGenerated:308
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 720 steps

### Syntax kinds

identifier 318

string_fragment 243

type_annotation 142

predefined_type 142

string 128

template_substitution 97

required_parameter 93

property_identifier 71

### Once only

program 1

array_pattern 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.035063b4f31ffd877602dd327600d7dfa80c1f6422cfe4b9e4e64d911491d509.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [strings](#folder-context-configuration-strings)

## ontology.strings.ts

- Subject: ontology
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 25

Blank lines 8

Bytes 1322

Definitions 8

Exported 8

Callable 8

Call edges 0

leaf flow 7

isolated flow 1

Findings no anomalies

debugLine:3
**leaf** · `in 1` · `out 0`
calls: none
called by: [debugLogger](37-Anatomy.GovLab-Context#file-context-core-reporters-ontology-reporter-ts)

duplicateRecordId:7
**leaf** · `in 1` · `out 0`
calls: none
called by: [buildIndex](37-Anatomy.GovLab-Context#file-context-core-factories-ontology-factory-ts)

emptyRecordId:11
**leaf** · `in 1` · `out 0`
calls: none
called by: [buildIndex](37-Anatomy.GovLab-Context#file-context-core-factories-ontology-factory-ts)

duplicateCollection:15
**leaf** · `in 1` · `out 0`
calls: none
called by: [defineOntologyFace](37-Anatomy.GovLab-Context#file-context-core-registries-ontology-registry-ts)

collectionCycle:19
**leaf** · `in 1` · `out 0`
calls: none
called by: [buildFace](37-Anatomy.GovLab-Context#file-context-core-registries-ontology-registry-ts)

unregisteredCollection:23
**leaf** · `in 1` · `out 0`
calls: none
called by: [buildFace](37-Anatomy.GovLab-Context#file-context-core-registries-ontology-registry-ts)

unbuiltCollection:27
**leaf** · `in 1` · `out 0`
calls: none
called by: [requireFace](37-Anatomy.GovLab-Context#file-context-core-guards-context-guard-ts)

missingDependency:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 81 steps

### Syntax kinds

identifier 38

type_annotation 18

predefined_type 18

string_fragment 16

template_substitution 11

required_parameter 10

export_statement 8

lexical_declaration 8

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

string 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.d4a7a01cdf8d641f3e81e4e54558a7f8b25c60592c1ad08b9319c5d40da62a10.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [strings](#folder-context-configuration-strings)

## reason.strings.ts

- Subject: reason
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 20

Blank lines 9

Bytes 1047

Definitions 10

Exported 10

Callable 5

Call edges 0

isolated flow 6

leaf flow 4

Findings no anomalies

undeclaredReasonKind:1
**leaf** · `in 1` · `out 0`
calls: none
called by: [schemaOf](37-Anatomy.GovLab-Context#file-context-core-selectors-reason-selector-ts)

predicateTypeOf:5
**leaf** · `in 1` · `out 0`
calls: none
called by: [normalizePredicate](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-surface-normalizer-ts)

evidenceSourceOf:9
**leaf** · `in 1` · `out 0`
calls: none
called by: [normalizeEvidence](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-surface-normalizer-ts)

undeclaredModel:27
**leaf** · `in 1` · `out 0`
calls: none
called by: [patternVocabularyOf](37-Anatomy.GovLab-Context#file-context-core-selectors-pattern-selector-ts)

verdictOf:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LOADED:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TRANSITION_FROM:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TRANSITION_TO:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TRANSITION_GATE:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EVERY_STEP:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 60 steps

### Syntax kinds

identifier 25

string_fragment 15

export_statement 10

lexical_declaration 10

variable_declarator 10

type_annotation 10

predefined_type 10

function_expression 5

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.9283b0a7f07b4a3266cfded819d1f32b6fd98fb8719d7b7ad9f4f9ec92766199.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [strings](#folder-context-configuration-strings)

## validation.report.strings.ts

- Subject: validation
- Concern: strings
- Variant: report
- Layer: product

### Stats

Files 1

Lines of code 160

Blank lines 30

Bytes 9138

Definitions 31

Exported 31

Callable 30

Call edges 0

leaf flow 27

isolated flow 4

Findings no anomalies

failedItem:5
**leaf** · `in 5` · `out 0`
calls: none
called by: [integrityLines](37-Anatomy.GovLab-Context#file-context-core-formatters-ontology-report-formatter-ts), [blockOf](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts), [defectLines](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts), [defectLines](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts), [defectLines](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts)

reasonedLine:84
**leaf** · `in 3` · `out 0`
calls: none
called by: [worklistLines](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts), [worklistLines](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts), [worklistLines](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts)

fieldLine:104
**leaf** · `in 3` · `out 0`
calls: none
called by: [worklistLines](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts), [worklistLines](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts), [worklistLines](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts)

blockHeading:1
**leaf** · `in 1` · `out 0`
calls: none
called by: [blockOf](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts)

listedItem:9
**leaf** · `in 1` · `out 0`
calls: none
called by: [integrityLines](37-Anatomy.GovLab-Context#file-context-core-formatters-ontology-report-formatter-ts)

moreItems:13
**leaf** · `in 1` · `out 0`
calls: none
called by: [sampledBlockOf](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts)

lexDefectLine:63
**leaf** · `in 1` · `out 0`
calls: none
called by: [defectLines](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts)

collisionLine:67
**leaf** · `in 1` · `out 0`
calls: none
called by: [defectLines](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts)

kindConflictLine:71
**leaf** · `in 1` · `out 0`
calls: none
called by: [defectLines](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts)

tensionLine:88
**leaf** · `in 1` · `out 0`
calls: none
called by: [worklistLines](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts)

misspelledLine:92
**leaf** · `in 1` · `out 0`
calls: none
called by: [worklistLines](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts)

deadSeedLine:96
**leaf** · `in 1` · `out 0`
calls: none
called by: [worklistLines](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts)

expressionLine:108
**leaf** · `in 1` · `out 0`
calls: none
called by: [worklistLines](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts)

pairLine:112
**leaf** · `in 1` · `out 0`
calls: none
called by: [worklistLines](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts)

distinctLine:116
**leaf** · `in 1` · `out 0`
calls: none
called by: [worklistLines](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts)

repairLine:120
**leaf** · `in 1` · `out 0`
calls: none
called by: [worklistLines](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts)

aliasLine:124
**leaf** · `in 1` · `out 0`
calls: none
called by: [worklistLines](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts)

shapeInstanceLine:128
**leaf** · `in 1` · `out 0`
calls: none
called by: [worklistLines](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts)

ambiguousLine:132
**leaf** · `in 1` · `out 0`
calls: none
called by: [worklistLines](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts)

edgeLabelLine:136
**leaf** · `in 1` · `out 0`
calls: none
called by: [worklistLines](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts)

checkRefLine:140
**leaf** · `in 1` · `out 0`
calls: none
called by: [worklistLines](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts)

declarationLine:144
**leaf** · `in 1` · `out 0`
calls: none
called by: [worklistLines](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts)

uncheckedLine:153
**leaf** · `in 1` · `out 0`
calls: none
called by: [worklistLines](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts)

unknownKeyLine:161
**leaf** · `in 1` · `out 0`
calls: none
called by: [worklistLines](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts)

lensLine:174
**leaf** · `in 1` · `out 0`
calls: none
called by: [worklistLines](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts)

groundLine:178
**leaf** · `in 1` · `out 0`
calls: none
called by: [worklistLines](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts)

relationLine:182
**leaf** · `in 1` · `out 0`
calls: none
called by: [worklistLines](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts)

BLOCK_HEADINGS:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

unreachableLine:80
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ungroundedGateLine:100
**isolated** · `in 0` · `out 0`
calls: none
called by: none

reasonEdgeLine:170
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 453 steps

### Syntax kinds

identifier 217

string_fragment 110

type_annotation 105

predefined_type 105

template_substitution 79

required_parameter 75

string 34

property_identifier 33

### Once only

program 1

as_expression 1

object 1

binary_expression 1

number 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.3c377a3149333a959ecd858355fb7aa8ae8866b7f413f7475f4dc464984a77d6.generated.txt)

[root](#folder-context) [configuration](#folder-context-configuration) [strings](#folder-context-configuration-strings)

## validation.strings.ts

- Subject: validation
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 77

Blank lines 33

Bytes 4235

Definitions 33

Exported 33

Callable 15

Call edges 0

isolated flow 25

leaf flow 8

Findings no anomalies

danglingConcept:7
**leaf** · `in 1` · `out 0`
calls: none
called by: [reasonDefectLines](37-Anatomy.GovLab-Context#file-context-core-validators-reason-reference-validator-ts)

collidingCell:31
**leaf** · `in 1` · `out 0`
calls: none
called by: [reasonDefectLines](37-Anatomy.GovLab-Context#file-context-core-validators-reason-reference-validator-ts)

scopeNotLayer:53
**leaf** · `in 1` · `out 0`
calls: none
called by: [tensionScopeGaps](37-Anatomy.GovLab-Context#file-context-core-validators-tension-validator-ts)

nonCanonicalKind:59
**leaf** · `in 1` · `out 0`
calls: none
called by: [termDefects](37-Anatomy.GovLab-Context#file-context-core-validators-kind-validator-ts)

conditionalSeverityNeeded:71
**leaf** · `in 1` · `out 0`
calls: none
called by: [invalidSeveritiesOf](37-Anatomy.GovLab-Context#file-context-core-validators-architecture-validator-ts)

repairWrongKind:98
**leaf** · `in 1` · `out 0`
calls: none
called by: [fieldDefects](37-Anatomy.GovLab-Context#file-context-core-validators-repair-validator-ts)

aliasCollides:102
**leaf** · `in 1` · `out 0`
calls: none
called by: [collisionOf](37-Anatomy.GovLab-Context#file-context-core-validators-alias-validator-ts)

siblingsUnder:106
**leaf** · `in 1` · `out 0`
calls: none
called by: [pairsWithin](37-Anatomy.GovLab-Context#file-context-core-validators-record-validator-ts)

duplicateReasonId:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

danglingReasonField:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

emptyReasonField:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

danglingTransition:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

danglingEdgeSource:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

answerShapeMismatch:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

unresolvedModelStep:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TENSION_WITHOUT_LAYER:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DEAD_SEED:57
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EMPTY_DEFINITION:63
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MISSING_EXEMPLAR:65
**isolated** · `in 0` · `out 0`
calls: none
called by: none

IDENTICAL_EXEMPLAR:67
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CODELESS_EXEMPLAR:69
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DISTINCT_SELF:75
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DISTINCT_UNKNOWN:77
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DISTINCT_UNREASONED:79
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DISTINCT_UNKNOWN_CONTRACT:81
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ALIAS_EMPTY:83
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ALIAS_REPEATS_NAME:85
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ALIAS_FOLDED:87
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REPAIR_NO_RECORD:90
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FORMED_BY_MISPLACED:92
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FORMED_BY_MISSING:94
**isolated** · `in 0` · `out 0`
calls: none
called by: none

VIOLATED_BY_MISSING:96
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TENSION_CHECK:110
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 251 steps

### Syntax kinds

identifier 99

string_fragment 59

type_annotation 46

predefined_type 41

export_statement 33

lexical_declaration 33

variable_declarator 33

property_identifier 32

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

type_identifier 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.8a429d96e11de238afc9de423f07673e3bbf79107404d3e3a48e3a5eb01d4a71.generated.txt)

[root](#folder-context)

## core

A **container** holding **99** files, **6280** lines of code, **1164** definitions and **794** call edges.

### Stats

Files 99

Lines of code 6280

Blank lines 609

Bytes 274797

Definitions 1164

Exported 559

Callable 532

Call edges 794

isolated flow 734

relay flow 150

leaf flow 147

entry flow 133

Findings no anomalies

### Folders

[analyzers](#folder-context-core-analyzers)

A **concern** on the **processing** layer holding **3** files, **379** lines of code, **79** definitions and **31** call edges.

[classifiers](#folder-context-core-classifiers)

A **concern** on the **application** layer holding **1** file, **11** lines of code, **1** definition and **0** call edges.

[converters](#folder-context-core-converters)

A **concern** on the **processing** layer holding **5** files, **165** lines of code, **40** definitions and **8** call edges.

[factories](#folder-context-core-factories)

A **concern** on the **infrastructure** layer holding **10** files, **410** lines of code, **70** definitions and **37** call edges.

[formatters](#folder-context-core-formatters)

A **concern** on the **processing** layer holding **3** files, **348** lines of code, **34** definitions and **93** call edges.

[guards](#folder-context-core-guards)

A **concern** on the **infrastructure** layer holding **1** file, **32** lines of code, **6** definitions and **6** call edges.

[loaders](#folder-context-core-loaders)

A **concern** on the **infrastructure** layer holding **9** files, **368** lines of code, **58** definitions and **47** call edges.

[matchers](#folder-context-core-matchers)

A **concern** on the **processing** layer holding **4** files, **111** lines of code, **26** definitions and **13** call edges.

[normalizers](#folder-context-core-normalizers)

A **concern** on the **processing** layer holding **9** files, **641** lines of code, **115** definitions and **205** call edges.

[observers](#folder-context-core-observers)

A **concern** on the **application** layer holding **1** file, **132** lines of code, **30** definitions and **5** call edges.

[parsers](#folder-context-core-parsers)

A **concern** on the **processing** layer holding **5** files, **543** lines of code, **124** definitions and **26** call edges.

[predicates](#folder-context-core-predicates)

A **concern** on the **infrastructure** layer holding **4** files, **46** lines of code, **11** definitions and **5** call edges.

[registries](#folder-context-core-registries)

A **concern** on the **infrastructure** layer holding **2** files, **68** lines of code, **11** definitions and **4** call edges.

[reporters](#folder-context-core-reporters)

A **concern** on the **operations** layer holding **1** file, **14** lines of code, **2** definitions and **1** call edge.

[resolvers](#folder-context-core-resolvers)

A **concern** on the **infrastructure** layer holding **4** files, **298** lines of code, **60** definitions and **44** call edges.

[selectors](#folder-context-core-selectors)

A **concern** on the **application** layer holding **8** files, **353** lines of code, **63** definitions and **30** call edges.

[stores](#folder-context-core-stores)

A **concern** on the **application** layer holding **5** files, **234** lines of code, **56** definitions and **13** call edges.

[validators](#folder-context-core-validators)

A **concern** on the **processing** layer holding **24** files, **2127** lines of code, **378** definitions and **226** call edges.

[root](#folder-context) [core](#folder-context-core)

## analyzers

A **concern** on the **processing** layer holding **3** files, **379** lines of code, **79** definitions and **31** call edges.

### Stats

Files 3

Lines of code 379

Blank lines 35

Bytes 15777

Definitions 79

Exported 21

Callable 31

Call edges 31

isolated flow 53

leaf flow 11

relay flow 9

entry flow 6

Findings no anomalies

the folder's walk 1701 steps

### Files

[algorithm.analyzer.ts](#file-context-core-analyzers-algorithm-analyzer-ts)

- Subject: algorithm
- Concern: analyzer
- Layer: processing
- 74 lines of code
- 15 definitions
- 5 call edges

[check.analyzer.ts](#file-context-core-analyzers-check-analyzer-ts)

- Subject: check
- Concern: analyzer
- Layer: processing
- 127 lines of code
- 15 definitions
- 16 call edges

[template.analyzer.ts](#file-context-core-analyzers-template-analyzer-ts)

- Subject: template
- Concern: analyzer
- Layer: processing
- 178 lines of code
- 49 definitions
- 10 call edges

[root](#folder-context) [core](#folder-context-core) [analyzers](#folder-context-core-analyzers)

## algorithm.analyzer.ts

- Subject: algorithm
- Concern: analyzer
- Layer: processing

### Stats

Files 1

Lines of code 74

Blank lines 7

Bytes 3080

Definitions 15

Exported 11

Callable 8

Call edges 5

isolated flow 9

entry flow 3

leaf flow 2

relay flow 1

Findings no anomalies

allForces:9
**leaf** · `in 2` · `out 0`
calls: none
called by: [clustersOf](37-Anatomy.GovLab-Context#file-context-core-analyzers-algorithm-analyzer-ts), [concernJoinOf](37-Anatomy.GovLab-Context#file-context-core-analyzers-algorithm-analyzer-ts)

neighborsOf:59
**relay** · `in 1` · `out 1`
calls: [slugify](37-Anatomy.GovLab-Context#file-context-core-converters-identifier-converter-ts)
called by: [traverseComposes](37-Anatomy.GovLab-Context#file-context-core-analyzers-algorithm-analyzer-ts)

isCore:29
**leaf** · `in 1` · `out 0`
calls: none
called by: [clustersOf](37-Anatomy.GovLab-Context#file-context-core-analyzers-algorithm-analyzer-ts)

clustersOf:25
**entry** · `in 0` · `out 2`
calls: [allForces](37-Anatomy.GovLab-Context#file-context-core-analyzers-algorithm-analyzer-ts), [isCore](37-Anatomy.GovLab-Context#file-context-core-analyzers-algorithm-analyzer-ts)
called by: none

concernJoinOf:44
**entry** · `in 0` · `out 1`
calls: [allForces](37-Anatomy.GovLab-Context#file-context-core-analyzers-algorithm-analyzer-ts)
called by: none

traverseComposes:65
**entry** · `in 0` · `out 1`
calls: [neighborsOf](37-Anatomy.GovLab-Context#file-context-core-analyzers-algorithm-analyzer-ts)
called by: none

byName:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

degreesOf:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

memberIds:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

members:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

degree:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

seen:69
**isolated** · `in 0` · `out 0`
calls: none
called by: none

order:70
**isolated** · `in 0` · `out 0`
calls: none
called by: none

queue:71
**isolated** · `in 0` · `out 0`
calls: none
called by: none

id:73
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 350 steps

### Syntax kinds

identifier 135

property_identifier 55

member_expression 50

arguments 47

call_expression 43

required_parameter 26

type_annotation 22

formal_parameters 21

### Once only

program 1

optional_chain 1

while_statement 1

if_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.331b4385c13b43a72260424566baa1370f1975185cde2dba3d00e31f8d2b35b8.generated.txt)

[root](#folder-context) [core](#folder-context-core) [analyzers](#folder-context-core-analyzers)

## check.analyzer.ts

- Subject: check
- Concern: analyzer
- Layer: processing

### Stats

Files 1

Lines of code 127

Blank lines 8

Bytes 5536

Definitions 15

Exported 5

Callable 8

Call edges 16

isolated flow 7

leaf flow 4

relay flow 4

Findings no anomalies

count:27
**leaf** · `in 5` · `out 0`
calls: none
called by: [coverageOf](37-Anatomy.GovLab-Context#file-context-core-analyzers-check-analyzer-ts), [coverageOf](37-Anatomy.GovLab-Context#file-context-core-analyzers-check-analyzer-ts), [coverageOf](37-Anatomy.GovLab-Context#file-context-core-analyzers-check-analyzer-ts), [coverageOf](37-Anatomy.GovLab-Context#file-context-core-analyzers-check-analyzer-ts), [coverageOf](37-Anatomy.GovLab-Context#file-context-core-analyzers-check-analyzer-ts)

isCollectionRef:48
**leaf** · `in 2` · `out 0`
calls: none
called by: [refsOf](37-Anatomy.GovLab-Context#file-context-core-analyzers-check-analyzer-ts), [refsOf](37-Anatomy.GovLab-Context#file-context-core-analyzers-check-analyzer-ts)

coverageOf:26
**relay** · `in 1` · `out 7`
calls: [count](37-Anatomy.GovLab-Context#file-context-core-analyzers-check-analyzer-ts), [count](37-Anatomy.GovLab-Context#file-context-core-analyzers-check-analyzer-ts), [count](37-Anatomy.GovLab-Context#file-context-core-analyzers-check-analyzer-ts), [count](37-Anatomy.GovLab-Context#file-context-core-analyzers-check-analyzer-ts), [count](37-Anatomy.GovLab-Context#file-context-core-analyzers-check-analyzer-ts), [answered](37-Anatomy.GovLab-Context#file-context-core-predicates-check-predicate-ts), [isDeclaredAbsent](37-Anatomy.GovLab-Context#file-context-core-predicates-check-predicate-ts)
called by: [checkGapsOf](37-Anatomy.GovLab-Context#file-context-core-analyzers-check-analyzer-ts)

checkGapsOf:105
**relay** · `in 1` · `out 6`
calls: [coverageOf](37-Anatomy.GovLab-Context#file-context-core-analyzers-check-analyzer-ts), [missingOf](37-Anatomy.GovLab-Context#file-context-core-analyzers-check-analyzer-ts), [refsOf](37-Anatomy.GovLab-Context#file-context-core-analyzers-check-analyzer-ts), [uncoveredCollectionsOf](37-Anatomy.GovLab-Context#file-context-core-analyzers-check-analyzer-ts), [unreachedByPropagationOf](37-Anatomy.GovLab-Context#file-context-core-analyzers-check-analyzer-ts), [checkDeclarationDefectsOf](37-Anatomy.GovLab-Context#file-context-core-validators-check-validator-ts)
called by: [checkGapsFor](37-Anatomy.GovLab-Context#file-context-core-validators-ontology-validator-ts)

refsOf:53
**relay** · `in 1` · `out 2`
calls: [isCollectionRef](37-Anatomy.GovLab-Context#file-context-core-analyzers-check-analyzer-ts), [isCollectionRef](37-Anatomy.GovLab-Context#file-context-core-analyzers-check-analyzer-ts)
called by: [checkGapsOf](37-Anatomy.GovLab-Context#file-context-core-analyzers-check-analyzer-ts)

missingOf:19
**relay** · `in 1` · `out 1`
calls: [answered](37-Anatomy.GovLab-Context#file-context-core-predicates-check-predicate-ts)
called by: [checkGapsOf](37-Anatomy.GovLab-Context#file-context-core-analyzers-check-analyzer-ts)

unreachedByPropagationOf:68
**leaf** · `in 1` · `out 0`
calls: none
called by: [checkGapsOf](37-Anatomy.GovLab-Context#file-context-core-analyzers-check-analyzer-ts)

uncoveredCollectionsOf:97
**leaf** · `in 1` · `out 0`
calls: none
called by: [checkGapsOf](37-Anatomy.GovLab-Context#file-context-core-analyzers-check-analyzer-ts)

LEX_PREFIX:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

separator:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

idByRef:69
**isolated** · `in 0` · `out 0`
calls: none
called by: none

targets:79
**isolated** · `in 0` · `out 0`
calls: none
called by: none

measured:101
**isolated** · `in 0` · `out 0`
calls: none
called by: none

records:111
**isolated** · `in 0` · `out 0`
calls: none
called by: none

collections:112
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 533 steps

### Syntax kinds

identifier 202

property_identifier 112

member_expression 79

arguments 58

call_expression 54

required_parameter 45

formal_parameters 37

pair 31

### Once only

program 1

function_type 1

object_type 1

tuple_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.cd3e7cc582299926b3fae93e5032bdc041b002d77e0f9ff4b531bf4c8b7feac3.generated.txt)

[root](#folder-context) [core](#folder-context-core) [analyzers](#folder-context-core-analyzers)

## template.analyzer.ts

- Subject: template
- Concern: analyzer
- Layer: processing

### Stats

Files 1

Lines of code 178

Blank lines 20

Bytes 7161

Definitions 49

Exported 5

Callable 15

Call edges 10

isolated flow 37

leaf flow 5

relay flow 4

entry flow 3

Findings no anomalies

fieldRefs:136
**relay** · `in 2` · `out 1`
calls: [fieldValues](37-Anatomy.GovLab-Context#file-context-core-analyzers-template-analyzer-ts)
called by: [arrayRefs](37-Anatomy.GovLab-Context#file-context-core-analyzers-template-analyzer-ts), [arrayRefs](37-Anatomy.GovLab-Context#file-context-core-analyzers-template-analyzer-ts)

arrayRefs:140
**relay** · `in 1` · `out 2`
calls: [fieldRefs](37-Anatomy.GovLab-Context#file-context-core-analyzers-template-analyzer-ts), [fieldRefs](37-Anatomy.GovLab-Context#file-context-core-analyzers-template-analyzer-ts)
called by: [scanLine](37-Anatomy.GovLab-Context#file-context-core-analyzers-template-analyzer-ts)

isSeparatorRow:127
**relay** · `in 1` · `out 1`
calls: [tokensOf](37-Anatomy.GovLab-Context#file-context-core-analyzers-template-analyzer-ts)
called by: [spineScan](37-Anatomy.GovLab-Context#file-context-core-analyzers-template-analyzer-ts)

templateRefsOf:182
**relay** · `in 1` · `out 1`
calls: [isPlaceholder](37-Anatomy.GovLab-Context#file-context-core-analyzers-template-analyzer-ts)
called by: [unresolvedTemplateRefsOf](37-Anatomy.GovLab-Context#file-context-core-analyzers-template-analyzer-ts)

isPlaceholder:47
**leaf** · `in 1` · `out 0`
calls: none
called by: [templateRefsOf](37-Anatomy.GovLab-Context#file-context-core-analyzers-template-analyzer-ts)

fieldValues:65
**leaf** · `in 1` · `out 0`
calls: none
called by: [fieldRefs](37-Anatomy.GovLab-Context#file-context-core-analyzers-template-analyzer-ts)

tokensOf:83
**leaf** · `in 1` · `out 0`
calls: none
called by: [isSeparatorRow](37-Anatomy.GovLab-Context#file-context-core-analyzers-template-analyzer-ts)

headerRefs:87
**leaf** · `in 1` · `out 0`
calls: none
called by: [scanLine](37-Anatomy.GovLab-Context#file-context-core-analyzers-template-analyzer-ts)

spineRefs:111
**leaf** · `in 1` · `out 0`
calls: none
called by: [spineScan](37-Anatomy.GovLab-Context#file-context-core-analyzers-template-analyzer-ts)

spineScan:153
**entry** · `in 0` · `out 2`
calls: [isSeparatorRow](37-Anatomy.GovLab-Context#file-context-core-analyzers-template-analyzer-ts), [spineRefs](37-Anatomy.GovLab-Context#file-context-core-analyzers-template-analyzer-ts)
called by: none

scanLine:167
**entry** · `in 0` · `out 2`
calls: [arrayRefs](37-Anatomy.GovLab-Context#file-context-core-analyzers-template-analyzer-ts), [headerRefs](37-Anatomy.GovLab-Context#file-context-core-analyzers-template-analyzer-ts)
called by: none

unresolvedTemplateRefsOf:193
**entry** · `in 0` · `out 1`
calls: [templateRefsOf](37-Anatomy.GovLab-Context#file-context-core-analyzers-template-analyzer-ts)
called by: none

KindMembers:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SpineIndexes:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ScanState:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LineScan:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LINE_FEED:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WORD_SEPARATOR:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

quotedStrings:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

marker:66
**isolated** · `in 0` · `out 0`
calls: none
called by: none

values:67
**isolated** · `in 0` · `out 0`
calls: none
called by: none

at:68
**isolated** · `in 0` · `out 0`
calls: none
called by: none

start:70
**isolated** · `in 0` · `out 0`
calls: none
called by: none

end:71
**isolated** · `in 0` · `out 0`
calls: none
called by: none

close:89
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[layer, axis, math]: 93

**isolated** · `in 0` · `out 0`
calls: none
called by: none

[layerKind, axisKind, mathKind]: 97

**isolated** · `in 0` · `out 0`
calls: none
called by: none

spineIndexes:105
**isolated** · `in 0` · `out 0`
calls: none
called by: none

columns:106
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[layer = -1, axis = -1, mathType = -1]: 107

**isolated** · `in 0` · `out 0`
calls: none
called by: none

tokens:112
**isolated** · `in 0` · `out 0`
calls: none
called by: none

layer:113
**isolated** · `in 0` · `out 0`
calls: none
called by: none

axis:114
**isolated** · `in 0` · `out 0`
calls: none
called by: none

math:115
**isolated** · `in 0` · `out 0`
calls: none
called by: none

second:119
**isolated** · `in 0` · `out 0`
calls: none
called by: none

arrayNameOf:131
**isolated** · `in 0` · `out 0`
calls: none
called by: none

listKind:141
**isolated** · `in 0` · `out 0`
calls: none
called by: none

assign:142
**isolated** · `in 0` · `out 0`
calls: none
called by: none

listText:143
**isolated** · `in 0` · `out 0`
calls: none
called by: none

listed:144
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fields:145
**isolated** · `in 0` · `out 0`
calls: none
called by: none

spine:168
**isolated** · `in 0` · `out 0`
calls: none
called by: none

open:172
**isolated** · `in 0` · `out 0`
calls: none
called by: none

opened:176
**isolated** · `in 0` · `out 0`
calls: none
called by: none

array:177
**isolated** · `in 0` · `out 0`
calls: none
called by: none

closes:178
**isolated** · `in 0` · `out 0`
calls: none
called by: none

state:183
**isolated** · `in 0` · `out 0`
calls: none
called by: none

refs:184
**isolated** · `in 0` · `out 0`
calls: none
called by: none

scan:186
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 818 steps

### Syntax kinds

identifier 344

property_identifier 110

member_expression 78

call_expression 74

arguments 74

type_annotation 54

binary_expression 52

lexical_declaration 51

### Once only

program 1

type_alias_declaration 1

escape_sequence 1

template_string 1

for_in_statement 1

object_pattern 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.5e41b7dc5ca6171f2bd2a229364c4cddf3e2f3c223a02e7c4f6aafee46f9f1c8.generated.txt)

[root](#folder-context) [core](#folder-context-core)

## classifiers

A **concern** on the **application** layer holding **1** file, **11** lines of code, **1** definition and **0** call edges.

### Stats

Files 1

Lines of code 11

Blank lines 1

Bytes 410

Definitions 1

Exported 1

Callable 1

Call edges 0

leaf flow 1

Findings no anomalies

the folder's walk 27 steps

### Files

[vocabulary.classifier.ts](#file-context-core-classifiers-vocabulary-classifier-ts)

- Subject: vocabulary
- Concern: classifier
- Layer: application
- 11 lines of code
- 1 definitions
- 0 call edges

[root](#folder-context) [core](#folder-context-core) [classifiers](#folder-context-core-classifiers)

## vocabulary.classifier.ts

- Subject: vocabulary
- Concern: classifier
- Layer: application

### Stats

Files 1

Lines of code 11

Blank lines 1

Bytes 410

Definitions 1

Exported 1

Callable 1

Call edges 0

leaf flow 1

Findings no anomalies

classifyForce:4
**leaf** · `in 1` · `out 0`
calls: none
called by: [crossValidateFaces](37-Anatomy.GovLab-Context#file-context-core-validators-vocabulary-validator-ts)

the file's walk 27 steps

### Syntax kinds

identifier 10

string 5

string_fragment 5

import_specifier 3

statement_block 3

return_statement 3

import_statement 2

import_clause 2

### Once only

program 1

export_statement 1

lexical_declaration 1

variable_declarator 1

function_expression 1

formal_parameters 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.67a7dc1f519f595d719266ac3d176370d385185702ca001d3551dfed7e3c7922.generated.txt)

[root](#folder-context) [core](#folder-context-core)

## converters

A **concern** on the **processing** layer holding **5** files, **165** lines of code, **40** definitions and **8** call edges.

### Stats

Files 5

Lines of code 165

Blank lines 20

Bytes 6537

Definitions 40

Exported 17

Callable 17

Call edges 8

isolated flow 27

leaf flow 7

relay flow 4

entry flow 2

Findings no anomalies

the folder's walk 684 steps

### Files

[algorithm.index.converter.ts](#file-context-core-converters-algorithm-index-converter-ts)

- Subject: algorithm
- Concern: converter
- Variant: index
- Layer: processing
- 63 lines of code
- 15 definitions
- 2 call edges

[base.converter.ts](#file-context-core-converters-base-converter-ts)

- Subject: base
- Concern: converter
- Layer: processing
- 9 lines of code
- 1 definitions
- 0 call edges

[check.converter.ts](#file-context-core-converters-check-converter-ts)

- Subject: check
- Concern: converter
- Layer: processing
- 36 lines of code
- 9 definitions
- 1 call edges

[identifier.converter.ts](#file-context-core-converters-identifier-converter-ts)

- Subject: identifier
- Concern: converter
- Layer: processing
- 46 lines of code
- 10 definitions
- 5 call edges

[text.converter.ts](#file-context-core-converters-text-converter-ts)

- Subject: text
- Concern: converter
- Layer: processing
- 11 lines of code
- 5 definitions
- 0 call edges

[root](#folder-context) [core](#folder-context-core) [converters](#folder-context-core-converters)

## algorithm.index.converter.ts

- Subject: algorithm
- Concern: converter
- Variant: index
- Layer: processing

### Stats

Files 1

Lines of code 63

Blank lines 6

Bytes 2727

Definitions 15

Exported 1

Callable 5

Call edges 2

isolated flow 12

leaf flow 2

entry flow 1

Findings no anomalies

accumulateSymbols:36
**leaf** · `in 1` · `out 0`
calls: none
called by: [buildSymbolIndex](37-Anatomy.GovLab-Context#file-context-core-converters-algorithm-index-converter-ts)

toSymbolEntry:56
**leaf** · `in 1` · `out 0`
calls: none
called by: [buildSymbolIndex](37-Anatomy.GovLab-Context#file-context-core-converters-algorithm-index-converter-ts)

buildSymbolIndex:65
**entry** · `in 0` · `out 2`
calls: [accumulateSymbols](37-Anatomy.GovLab-Context#file-context-core-converters-algorithm-index-converter-ts), [toSymbolEntry](37-Anatomy.GovLab-Context#file-context-core-converters-algorithm-index-converter-ts)
called by: none

SymbolAccumulator:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

isSingleQuotedLiteral:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

trimmed:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

quotes:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

enumValues:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parts:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

accumulators:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

key:42
**isolated** · `in 0` · `out 0`
calls: none
called by: none

entry:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[rhs = ""]: 57

**isolated** · `in 0` · `out 0`
calls: none
called by: none

definedIn:58
**isolated** · `in 0` · `out 0`
calls: none
called by: none

values:59
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 280 steps

### Syntax kinds

identifier 107

property_identifier 50

member_expression 40

arguments 29

call_expression 26

type_annotation 14

lexical_declaration 14

variable_declarator 14

### Once only

program 1

interface_declaration 1

interface_body 1

false 1

augmented_assignment_expression 1

union_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.ec69b7981af24aac898b3ba7edc5aa3c3ee310d373d870fcc6a6de26aa831b70.generated.txt)

[root](#folder-context) [core](#folder-context-core) [converters](#folder-context-core-converters)

## base.converter.ts

- Subject: base
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 9

Blank lines 0

Bytes 290

Definitions 1

Exported 1

Callable 1

Call edges 0

isolated flow 1

Findings no anomalies

deepFreeze:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 35 steps

### Syntax kinds

identifier 15

binary_expression 4

call_expression 4

arguments 4

type_identifier 3

statement_block 3

member_expression 3

property_identifier 3

### Once only

program 1

export_statement 1

lexical_declaration 1

variable_declarator 1

function_expression 1

type_parameters 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.dcb0f0d1a2ca902f52b4ab121d023960bc5f53451710a5f7c14df3f00902faa0.generated.txt)

[root](#folder-context) [core](#folder-context-core) [converters](#folder-context-core-converters)

## check.converter.ts

- Subject: check
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 36

Blank lines 4

Bytes 1409

Definitions 9

Exported 8

Callable 3

Call edges 1

isolated flow 6

leaf flow 2

entry flow 1

Findings no anomalies

evidenceSignOf:8
**leaf** · `in 1` · `out 0`
calls: none
called by: [answered](37-Anatomy.GovLab-Context#file-context-core-predicates-check-predicate-ts)

mergeCheck:35
**leaf** · `in 1` · `out 0`
calls: none
called by: [checkOf](37-Anatomy.GovLab-Context#file-context-core-stores-check-store-ts)

asCheck:17
**entry** · `in 0` · `out 1`
calls: [isObject](37-Anatomy.GovLab-Context#file-context-core-predicates-record-predicate-ts)
called by: none

SIGNS:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

separator:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sign:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

facet:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

by:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

answer:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 132 steps

### Syntax kinds

identifier 58

arguments 10

null 10

member_expression 10

property_identifier 10

lexical_declaration 9

variable_declarator 9

type_annotation 9

### Once only

program 1

generic_type 1

type_arguments 1

new_expression 1

for_in_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.8d95c0973f51730f69c23ea8afc1fd28c6efd8f2a6c4324a1e09454e4682e950.generated.txt)

[root](#folder-context) [core](#folder-context-core) [converters](#folder-context-core-converters)

## identifier.converter.ts

- Subject: identifier
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 46

Blank lines 7

Bytes 1644

Definitions 10

Exported 5

Callable 5

Call edges 5

isolated flow 5

relay flow 4

leaf flow 1

Findings no anomalies

slugify:38
**relay** · `in 26` · `out 1`
calls: [appended](37-Anatomy.GovLab-Context#file-context-core-converters-identifier-converter-ts)
called by: [neighborsOf](37-Anatomy.GovLab-Context#file-context-core-analyzers-algorithm-analyzer-ts), [nameKeyOf](37-Anatomy.GovLab-Context#file-context-core-converters-identifier-converter-ts), [baseContract](37-Anatomy.GovLab-Context#file-context-core-normalizers-algorithm-normalizer-ts), [normalizePrinciple](37-Anatomy.GovLab-Context#file-context-core-normalizers-architecture-normalizer-ts), [termNormalizer](37-Anatomy.GovLab-Context#file-context-core-normalizers-lexicon-normalizer-ts), [isKebabId](37-Anatomy.GovLab-Context#file-context-core-predicates-field-predicate-ts), [buildLayerByKey](37-Anatomy.GovLab-Context#file-context-core-resolvers-layer-resolver-ts), [buildRefMaps](37-Anatomy.GovLab-Context#file-context-core-resolvers-layer-resolver-ts), [buildRefMaps](37-Anatomy.GovLab-Context#file-context-core-resolvers-layer-resolver-ts), [buildRefMaps](37-Anatomy.GovLab-Context#file-context-core-resolvers-layer-resolver-ts), [canonId](37-Anatomy.GovLab-Context#file-context-core-resolvers-layer-resolver-ts), [canonId](37-Anatomy.GovLab-Context#file-context-core-resolvers-layer-resolver-ts), [isPrinciple](37-Anatomy.GovLab-Context#file-context-core-resolvers-layer-resolver-ts), [layerOf](37-Anatomy.GovLab-Context#file-context-core-resolvers-layer-resolver-ts), [layerOf](37-Anatomy.GovLab-Context#file-context-core-resolvers-layer-resolver-ts), [constructor](37-Anatomy.GovLab-Context#file-context-core-stores-architecture-store-ts), [constructor](37-Anatomy.GovLab-Context#file-context-core-stores-architecture-store-ts), [constructor](37-Anatomy.GovLab-Context#file-context-core-stores-lexicon-store-ts), [constructor](37-Anatomy.GovLab-Context#file-context-core-stores-lexicon-store-ts), [defectOf](37-Anatomy.GovLab-Context#file-context-core-validators-alias-validator-ts), [unreachableAntiPatternsOf](37-Anatomy.GovLab-Context#file-context-core-validators-architecture-validator-ts), [unreachableAntiPatternsOf](37-Anatomy.GovLab-Context#file-context-core-validators-architecture-validator-ts), [buildKindLookup](37-Anatomy.GovLab-Context#file-context-core-validators-kind-validator-ts), [registerKinds](37-Anatomy.GovLab-Context#file-context-core-validators-kind-validator-ts), [nameLookupOf](37-Anatomy.GovLab-Context#file-context-core-validators-record-validator-ts), [nameLookupOf](37-Anatomy.GovLab-Context#file-context-core-validators-record-validator-ts)

nameKeyOf:47
**relay** · `in 3` · `out 1`
calls: [slugify](37-Anatomy.GovLab-Context#file-context-core-converters-identifier-converter-ts)
called by: [defectOf](37-Anatomy.GovLab-Context#file-context-core-validators-alias-validator-ts), [defectOf](37-Anatomy.GovLab-Context#file-context-core-validators-alias-validator-ts), [scopedKey](37-Anatomy.GovLab-Context#file-context-core-validators-alias-validator-ts)

inRange:12
**leaf** · `in 2` · `out 0`
calls: none
called by: [isAlnum](37-Anatomy.GovLab-Context#file-context-core-converters-identifier-converter-ts), [isAlnum](37-Anatomy.GovLab-Context#file-context-core-converters-identifier-converter-ts)

isAlnum:16
**relay** · `in 1` · `out 2`
calls: [inRange](37-Anatomy.GovLab-Context#file-context-core-converters-identifier-converter-ts), [inRange](37-Anatomy.GovLab-Context#file-context-core-converters-identifier-converter-ts)
called by: [appended](37-Anatomy.GovLab-Context#file-context-core-converters-identifier-converter-ts)

appended:28
**relay** · `in 1` · `out 1`
calls: [isAlnum](37-Anatomy.GovLab-Context#file-context-core-converters-identifier-converter-ts)
called by: [slugify](37-Anatomy.GovLab-Context#file-context-core-converters-identifier-converter-ts)

SPACE:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SlugState:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lowered:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

state:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

at:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 182 steps

### Syntax kinds

identifier 75

property_identifier 28

member_expression 20

call_expression 17

arguments 17

type_annotation 16

predefined_type 13

required_parameter 10

### Once only

program 1

union_type 1

literal_type 1

undefined 1

interface_declaration 1

interface_body 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.f1698940c07e93ce15b7a97692ba22c82516b31182ab7e2923b39c2775744144.generated.txt)

[root](#folder-context) [core](#folder-context-core) [converters](#folder-context-core-converters)

## text.converter.ts

- Subject: text
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 11

Blank lines 3

Bytes 467

Definitions 5

Exported 2

Callable 3

Call edges 0

isolated flow 3

leaf flow 2

Findings no anomalies

valueAfter:12
**leaf** · `in 4` · `out 0`
calls: none
called by: [clauseOf](37-Anatomy.GovLab-Context#file-context-core-parsers-check-parser-ts), [clauseOf](37-Anatomy.GovLab-Context#file-context-core-parsers-check-parser-ts), [nodeFieldOf](37-Anatomy.GovLab-Context#file-context-core-parsers-node-parser-ts), [parseTag](37-Anatomy.GovLab-Context#file-context-core-parsers-node-parser-ts)

splitLines:8
**leaf** · `in 1` · `out 0`
calls: none
called by: [tokenDefects](37-Anatomy.GovLab-Context#file-context-core-validators-document-validator-ts)

LINE_FEED:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CARRIAGE_RETURN:2
**isolated** · `in 0` · `out 0`
calls: none
called by: none

withoutReturn:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 55 steps

### Syntax kinds

identifier 21

type_annotation 7

predefined_type 7

member_expression 7

property_identifier 7

call_expression 6

arguments 6

lexical_declaration 5

### Once only

program 1

ternary_expression 1

unary_expression 1

array_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.3f1f4aab857a2bedd793311b9c0c364b34ffa8a4a45a35da92be9f0aa7e6622c.generated.txt)

[root](#folder-context) [core](#folder-context-core)

## factories

A **concern** on the **infrastructure** layer holding **10** files, **410** lines of code, **70** definitions and **37** call edges.

### Stats

Files 10

Lines of code 410

Blank lines 35

Bytes 19697

Definitions 70

Exported 44

Callable 29

Call edges 37

isolated flow 49

entry flow 11

leaf flow 5

relay flow 5

Findings no anomalies

the folder's walk 1858 steps

### Files

[algorithm.factory.ts](#file-context-core-factories-algorithm-factory-ts)

- Subject: algorithm
- Concern: factory
- Layer: infrastructure
- 11 lines of code
- 2 definitions
- 0 call edges

[architecture.factory.ts](#file-context-core-factories-architecture-factory-ts)

- Subject: architecture
- Concern: factory
- Layer: infrastructure
- 11 lines of code
- 2 definitions
- 0 call edges

[check.factory.ts](#file-context-core-factories-check-factory-ts)

- Subject: check
- Concern: factory
- Layer: infrastructure
- 4 lines of code
- 1 definitions
- 0 call edges

[context.factory.ts](#file-context-core-factories-context-factory-ts)

- Subject: context
- Concern: factory
- Layer: infrastructure
- 56 lines of code
- 10 definitions
- 6 call edges

[field.factory.ts](#file-context-core-factories-field-factory-ts)

- Subject: field
- Concern: factory
- Layer: infrastructure
- 25 lines of code
- 8 definitions
- 4 call edges

[grammar.factory.ts](#file-context-core-factories-grammar-factory-ts)

- Subject: grammar
- Concern: factory
- Layer: infrastructure
- 79 lines of code
- 10 definitions
- 10 call edges

[layer.factory.ts](#file-context-core-factories-layer-factory-ts)

- Subject: layer
- Concern: factory
- Layer: infrastructure
- 63 lines of code
- 10 definitions
- 6 call edges

[lexicon.factory.ts](#file-context-core-factories-lexicon-factory-ts)

- Subject: lexicon
- Concern: factory
- Layer: infrastructure
- 11 lines of code
- 2 definitions
- 0 call edges

[ontology.factory.ts](#file-context-core-factories-ontology-factory-ts)

- Subject: ontology
- Concern: factory
- Layer: infrastructure
- 81 lines of code
- 15 definitions
- 5 call edges

[reason.factory.ts](#file-context-core-factories-reason-factory-ts)

- Subject: reason
- Concern: factory
- Layer: infrastructure
- 69 lines of code
- 10 definitions
- 6 call edges

[root](#folder-context) [core](#folder-context-core) [factories](#folder-context-core-factories)

## algorithm.factory.ts

- Subject: algorithm
- Concern: factory
- Layer: infrastructure

### Stats

Files 1

Lines of code 11

Blank lines 2

Bytes 613

Definitions 2

Exported 2

Callable 1

Call edges 0

isolated flow 2

Findings no anomalies

createAlgoGrammar:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ALGO_FACE:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 41 steps

### Syntax kinds

identifier 16

import_specifier 5

property_identifier 5

import_statement 4

import_clause 4

named_imports 4

string 4

string_fragment 4

### Once only

program 1

function_expression 1

statement_block 1

return_statement 1

call_expression 1

type_arguments 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.1f73cb4f1763076b519c96e3735810fee6b1d20e43486e20dffd1fc03d4c9a08.generated.txt)

[root](#folder-context) [core](#folder-context-core) [factories](#folder-context-core-factories)

## architecture.factory.ts

- Subject: architecture
- Concern: factory
- Layer: infrastructure

### Stats

Files 1

Lines of code 11

Blank lines 2

Bytes 684

Definitions 2

Exported 2

Callable 1

Call edges 0

isolated flow 2

Findings no anomalies

createArchRelations:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ARCH_FACE:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 44 steps

### Syntax kinds

identifier 17

property_identifier 7

import_specifier 5

import_statement 4

import_clause 4

named_imports 4

string 4

string_fragment 4

### Once only

program 1

function_expression 1

statement_block 1

return_statement 1

call_expression 1

type_arguments 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.1e60b03c1dd2f88a829fdf92ec40271da917260128d8de71a207d86ab7717e5f.generated.txt)

[root](#folder-context) [core](#folder-context-core) [factories](#folder-context-core-factories)

## check.factory.ts

- Subject: check
- Concern: factory
- Layer: infrastructure

### Stats

Files 1

Lines of code 4

Blank lines 1

Bytes 187

Definitions 1

Exported 1

Callable 1

Call edges 0

isolated flow 1

Findings no anomalies

defineCheck:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 13 steps

### Syntax kinds

identifier 5

type_annotation 2

type_identifier 2

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

string 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.28281fef0b2f7536b2dbf935f3629acb7f1e08e1614481e164dff6bb08a29d90.generated.txt)

[root](#folder-context) [core](#folder-context-core) [factories](#folder-context-core-factories)

## context.factory.ts

- Subject: context
- Concern: factory
- Layer: infrastructure

### Stats

Files 1

Lines of code 56

Blank lines 2

Bytes 3001

Definitions 10

Exported 9

Callable 2

Call edges 6

isolated flow 8

entry flow 1

relay flow 1

Findings no anomalies

assemble:22
**relay** · `in 1` · `out 5`
calls: [collectionRefResolver](37-Anatomy.GovLab-Context#file-context-core-resolvers-reference-resolver-ts), [checkedRecordsOf](37-Anatomy.GovLab-Context#file-context-core-selectors-check-selector-ts), [checkGapsFor](37-Anatomy.GovLab-Context#file-context-core-validators-ontology-validator-ts), [runValidation](37-Anatomy.GovLab-Context#file-context-core-validators-ontology-validator-ts), [crossValidateFaces](37-Anatomy.GovLab-Context#file-context-core-validators-vocabulary-validator-ts)
called by: [createGovlabContext](37-Anatomy.GovLab-Context#file-context-core-factories-context-factory-ts)

createGovlabContext:48
**entry** · `in 0` · `out 1`
calls: [assemble](37-Anatomy.GovLab-Context#file-context-core-factories-context-factory-ts)
called by: none

{ checks = [], logger, canonicalizeId }:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

built:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

arch:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

algo:52
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pag:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lex:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

reason:55
**isolated** · `in 0` · `out 0`
calls: none
called by: none

layerJoin:56
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 270 steps

### Syntax kinds

identifier 102

property_identifier 55

member_expression 36

call_expression 26

arguments 26

import_specifier 21

pair 19

formal_parameters 15

### Once only

program 1

readonly_type 1

array_type 1

export_statement 1

object_pattern 1

object_assignment_pattern 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.3279f1359d52286d02584f3254060bab4eb06161d6e2399865afab480c2aeefd.generated.txt)

[root](#folder-context) [core](#folder-context-core) [factories](#folder-context-core-factories)

## field.factory.ts

- Subject: field
- Concern: factory
- Layer: infrastructure

### Stats

Files 1

Lines of code 25

Blank lines 8

Bytes 1293

Definitions 8

Exported 7

Callable 8

Call edges 4

entry flow 4

isolated flow 3

leaf flow 1

Findings no anomalies

withInverse:3
**leaf** · `in 4` · `out 0`
calls: none
called by: [optionalRef](37-Anatomy.GovLab-Context#file-context-core-factories-field-factory-ts), [optionalRefs](37-Anatomy.GovLab-Context#file-context-core-factories-field-factory-ts), [ref](37-Anatomy.GovLab-Context#file-context-core-factories-field-factory-ts), [refs](37-Anatomy.GovLab-Context#file-context-core-factories-field-factory-ts)

ref:7
**entry** · `in 0` · `out 1`
calls: [withInverse](37-Anatomy.GovLab-Context#file-context-core-factories-field-factory-ts)
called by: none

optionalRef:11
**entry** · `in 0` · `out 1`
calls: [withInverse](37-Anatomy.GovLab-Context#file-context-core-factories-field-factory-ts)
called by: none

refs:15
**entry** · `in 0` · `out 1`
calls: [withInverse](37-Anatomy.GovLab-Context#file-context-core-factories-field-factory-ts)
called by: none

optionalRefs:19
**entry** · `in 0` · `out 1`
calls: [withInverse](37-Anatomy.GovLab-Context#file-context-core-factories-field-factory-ts)
called by: none

freeRefs:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

listedBy:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

kept:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 129 steps

### Syntax kinds

identifier 45

type_annotation 23

predefined_type 12

pair 12

property_identifier 12

required_parameter 11

type_identifier 11

lexical_declaration 8

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

union_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.a1cbfe40fd5df92d2654d5f618bc67571f8b7a72232bf63bac5172285098f109.generated.txt)

[root](#folder-context) [core](#folder-context-core) [factories](#folder-context-core-factories)

## grammar.factory.ts

- Subject: grammar
- Concern: factory
- Layer: infrastructure

### Stats

Files 1

Lines of code 79

Blank lines 4

Bytes 4109

Definitions 10

Exported 7

Callable 3

Call edges 10

isolated flow 7

entry flow 2

relay flow 1

Findings no anomalies

assemble:27
**relay** · `in 1` · `out 8`
calls: [unknownTemplateType](37-Anatomy.GovLab-Context#file-context-configuration-strings-grammar-strings-ts), [parse](37-Anatomy.GovLab-Context#file-context-core-parsers-document-parser-ts), [resolvePagTemplate](37-Anatomy.GovLab-Context#file-context-core-resolvers-template-resolver-ts), [categoriesOf](37-Anatomy.GovLab-Context#file-context-core-selectors-grammar-selector-ts), [contextFor](37-Anatomy.GovLab-Context#file-context-core-selectors-grammar-selector-ts), [hasRoleIn](37-Anatomy.GovLab-Context#file-context-core-selectors-grammar-selector-ts), [validate](37-Anatomy.GovLab-Context#file-context-core-validators-document-validator-ts), [grammarIssuesOf](37-Anatomy.GovLab-Context#file-context-core-validators-grammar-validator-ts)
called by: [createPagGrammar](37-Anatomy.GovLab-Context#file-context-core-factories-grammar-factory-ts)

buildIndexes:18
**entry** · `in 0` · `out 1`
calls: [keywordIdOf](37-Anatomy.GovLab-Context#file-context-core-selectors-grammar-selector-ts)
called by: none

createPagGrammar:58
**entry** · `in 0` · `out 1`
calls: [assemble](37-Anatomy.GovLab-Context#file-context-core-factories-grammar-factory-ts)
called by: none

template:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

audit:59
**isolated** · `in 0` · `out 0`
calls: none
called by: none

checks:60
**isolated** · `in 0` · `out 0`
calls: none
called by: none

data:61
**isolated** · `in 0` · `out 0`
calls: none
called by: none

indexes:62
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAG_FACE:71
**isolated** · `in 0` · `out 0`
calls: none
called by: none

algo:73
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 378 steps

### Syntax kinds

identifier 149

property_identifier 73

member_expression 43

arguments 39

call_expression 32

pair 30

formal_parameters 28

required_parameter 25

### Once only

program 1

generic_type 1

number 1

subscript_expression 1

if_statement 1

parenthesized_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.f44da2c6ceafe4e823838a36dfd37ebaa22b42206f57c9a6684162af7e5e159e.generated.txt)

[root](#folder-context) [core](#folder-context-core) [factories](#folder-context-core-factories)

## layer.factory.ts

- Subject: layer
- Concern: factory
- Layer: infrastructure

### Stats

Files 1

Lines of code 63

Blank lines 4

Bytes 2723

Definitions 10

Exported 3

Callable 3

Call edges 6

isolated flow 7

entry flow 2

leaf flow 1

Findings no anomalies

nodeIds:50
**leaf** · `in 1` · `out 0`
calls: none
called by: [createLayerJoin](37-Anatomy.GovLab-Context#file-context-core-factories-layer-factory-ts)

buildJoinState:33
**entry** · `in 0` · `out 3`
calls: [buildLayerByKey](37-Anatomy.GovLab-Context#file-context-core-resolvers-layer-resolver-ts), [buildLiveEdgePairs](37-Anatomy.GovLab-Context#file-context-core-resolvers-layer-resolver-ts), [buildResolutionByPair](37-Anatomy.GovLab-Context#file-context-core-resolvers-layer-resolver-ts)
called by: none

createLayerJoin:54
**entry** · `in 0` · `out 3`
calls: [nodeIds](37-Anatomy.GovLab-Context#file-context-core-factories-layer-factory-ts), [layerOf](37-Anatomy.GovLab-Context#file-context-core-resolvers-layer-resolver-ts), [resolveTension](37-Anatomy.GovLab-Context#file-context-core-resolvers-layer-resolver-ts)
called by: none

JoinSources:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

edges:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

membership:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

resolutionList:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

refs:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

audit:55
**isolated** · `in 0` · `out 0`
calls: none
called by: none

state:56
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 270 steps

### Syntax kinds

identifier 112

property_identifier 43

member_expression 27

import_specifier 25

arguments 24

call_expression 22

formal_parameters 16

required_parameter 14

### Once only

program 1

interface_declaration 1

interface_body 1

readonly_type 1

predefined_type 1

export_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.1c2ce5c961d89092e4eb6e5cd8584d2464d4115dbf296dc225a1eef6317433ae.generated.txt)

[root](#folder-context) [core](#folder-context-core) [factories](#folder-context-core-factories)

## lexicon.factory.ts

- Subject: lexicon
- Concern: factory
- Layer: infrastructure

### Stats

Files 1

Lines of code 11

Blank lines 2

Bytes 611

Definitions 2

Exported 2

Callable 1

Call edges 0

isolated flow 2

Findings no anomalies

createLexicon:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LEX_FACE:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 44 steps

### Syntax kinds

identifier 17

property_identifier 7

import_specifier 5

import_statement 4

import_clause 4

named_imports 4

string 4

string_fragment 4

### Once only

program 1

function_expression 1

statement_block 1

return_statement 1

call_expression 1

type_arguments 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.fa7970ff07f155816c6f6ffa4b7fb07b943289e9e89c2ef65859da816e472442.generated.txt)

[root](#folder-context) [core](#folder-context-core) [factories](#folder-context-core-factories)

## ontology.factory.ts

- Subject: ontology
- Concern: factory
- Layer: infrastructure

### Stats

Files 1

Lines of code 81

Blank lines 6

Bytes 3023

Definitions 15

Exported 5

Callable 7

Call edges 5

isolated flow 10

leaf flow 2

relay flow 2

entry flow 1

Findings no anomalies

makeValidate:60
**relay** · `in 1` · `out 2`
calls: [danglingFor](37-Anatomy.GovLab-Context#file-context-core-factories-ontology-factory-ts), [findDuplicateIds](37-Anatomy.GovLab-Context#file-context-core-factories-ontology-factory-ts)
called by: [createOntology](37-Anatomy.GovLab-Context#file-context-core-factories-ontology-factory-ts)

createOntology:74
**relay** · `in 1` · `out 1`
calls: [makeValidate](37-Anatomy.GovLab-Context#file-context-core-factories-ontology-factory-ts)
called by: [constructor](37-Anatomy.GovLab-Context#file-context-core-stores-ontology-store-ts)

findDuplicateIds:26
**leaf** · `in 1` · `out 0`
calls: none
called by: [makeValidate](37-Anatomy.GovLab-Context#file-context-core-factories-ontology-factory-ts)

danglingFor:40
**leaf** · `in 1` · `out 0`
calls: none
called by: [makeValidate](37-Anatomy.GovLab-Context#file-context-core-factories-ontology-factory-ts)

buildIndex:6
**entry** · `in 0` · `out 2`
calls: [duplicateRecordId](37-Anatomy.GovLab-Context#file-context-configuration-strings-ontology-strings-ts), [emptyRecordId](37-Anatomy.GovLab-Context#file-context-configuration-strings-ontology-strings-ts)
called by: none

seen:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

duplicates:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

id:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

out:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

identity:56
**isolated** · `in 0` · `out 0`
calls: none
called by: none

hasId:66
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ idOf, label }:75
**isolated** · `in 0` · `out 0`
calls: none
called by: none

logger:76
**isolated** · `in 0` · `out 0`
calls: none
called by: none

records:77
**isolated** · `in 0` · `out 0`
calls: none
called by: none

byId:78
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 354 steps

### Syntax kinds

identifier 132

property_identifier 36

type_annotation 32

arguments 31

call_expression 29

type_identifier 28

required_parameter 27

member_expression 24

### Once only

program 1

unary_expression 1

export_statement 1

null 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.c600a990066f588ec0360a411cfd2bb37bc083a5a51f45d684f553743649f928.generated.txt)

[root](#folder-context) [core](#folder-context-core) [factories](#folder-context-core-factories)

## reason.factory.ts

- Subject: reason
- Concern: factory
- Layer: infrastructure

### Stats

Files 1

Lines of code 69

Blank lines 4

Bytes 3453

Definitions 10

Exported 6

Callable 2

Call edges 6

isolated flow 7

entry flow 1

leaf flow 1

relay flow 1

Findings no anomalies

reasonPort:16
**relay** · `in 1` · `out 5`
calls: [resolveConcept](37-Anatomy.GovLab-Context#file-context-core-factories-reason-factory-ts), [collectIds](37-Anatomy.GovLab-Context#file-context-core-selectors-reason-selector-ts), [kindMembersOf](37-Anatomy.GovLab-Context#file-context-core-selectors-reason-selector-ts), [uncoveredCellsOf](37-Anatomy.GovLab-Context#file-context-core-selectors-reason-selector-ts), [validateReason](37-Anatomy.GovLab-Context#file-context-core-validators-reason-validator-ts)
called by: [createReason](37-Anatomy.GovLab-Context#file-context-core-factories-reason-factory-ts)

resolveConcept:17
**leaf** · `in 1` · `out 0`
calls: none
called by: [reasonPort](37-Anatomy.GovLab-Context#file-context-core-factories-reason-factory-ts)

createReason:57
**entry** · `in 0` · `out 1`
calls: [reasonPort](37-Anatomy.GovLab-Context#file-context-core-factories-reason-factory-ts)
called by: none

ReasonPort:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

node:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

logger:58
**isolated** · `in 0` · `out 0`
calls: none
called by: none

audit:59
**isolated** · `in 0` · `out 0`
calls: none
called by: none

checks:60
**isolated** · `in 0` · `out 0`
calls: none
called by: none

data:61
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REASON_FACE:70
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 315 steps

### Syntax kinds

identifier 116

property_identifier 78

member_expression 43

pair 35

formal_parameters 34

arrow_function 32

arguments 23

call_expression 21

### Once only

program 1

type_alias_declaration 1

generic_type 1

union_type 1

unary_expression 1

number 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.07949efa3e580239607b4f4b3f62b73c1bb9bbe7019ac1e9948654df62814515.generated.txt)

[root](#folder-context) [core](#folder-context-core)

## formatters

A **concern** on the **processing** layer holding **3** files, **348** lines of code, **34** definitions and **93** call edges.

### Stats

Files 3

Lines of code 348

Blank lines 20

Bytes 15402

Definitions 34

Exported 18

Callable 15

Call edges 93

isolated flow 20

entry flow 7

relay flow 5

leaf flow 2

Findings no anomalies

the folder's walk 1473 steps

### Files

[ontology.formatter.ts](#file-context-core-formatters-ontology-formatter-ts)

- Subject: ontology
- Concern: formatter
- Layer: processing
- 130 lines of code
- 11 definitions
- 23 call edges

[ontology.report.formatter.ts](#file-context-core-formatters-ontology-report-formatter-ts)

- Subject: ontology
- Concern: formatter
- Variant: report
- Layer: processing
- 106 lines of code
- 16 definitions
- 8 call edges

[validation.formatter.ts](#file-context-core-formatters-validation-formatter-ts)

- Subject: validation
- Concern: formatter
- Layer: processing
- 112 lines of code
- 7 definitions
- 62 call edges

[root](#folder-context) [core](#folder-context-core) [formatters](#folder-context-core-formatters)

## ontology.formatter.ts

- Subject: ontology
- Concern: formatter
- Layer: processing

### Stats

Files 1

Lines of code 130

Blank lines 8

Bytes 4692

Definitions 11

Exported 5

Callable 5

Call edges 23

isolated flow 6

entry flow 3

relay flow 2

Findings no anomalies

row:111
**relay** · `in 7` · `out 1`
calls: [nativeRow](37-Anatomy.GovLab-Context#file-context-configuration-strings-ontology-report-strings-ts)
called by: [nativeLines](37-Anatomy.GovLab-Context#file-context-core-formatters-ontology-formatter-ts), [nativeLines](37-Anatomy.GovLab-Context#file-context-core-formatters-ontology-formatter-ts), [nativeLines](37-Anatomy.GovLab-Context#file-context-core-formatters-ontology-formatter-ts), [nativeLines](37-Anatomy.GovLab-Context#file-context-core-formatters-ontology-formatter-ts), [nativeLines](37-Anatomy.GovLab-Context#file-context-core-formatters-ontology-formatter-ts), [nativeLines](37-Anatomy.GovLab-Context#file-context-core-formatters-ontology-formatter-ts), [nativeLines](37-Anatomy.GovLab-Context#file-context-core-formatters-ontology-formatter-ts)

rowsOf:72
**relay** · `in 2` · `out 1`
calls: [summaryRow](37-Anatomy.GovLab-Context#file-context-configuration-strings-ontology-report-strings-ts)
called by: [summaryLines](37-Anatomy.GovLab-Context#file-context-core-formatters-ontology-formatter-ts), [summaryLines](37-Anatomy.GovLab-Context#file-context-core-formatters-ontology-formatter-ts)

nativeLines:115
**entry** · `in 0` · `out 11`
calls: [nativeBacklogRow](37-Anatomy.GovLab-Context#file-context-configuration-strings-ontology-report-strings-ts), [nativeSubtotalRow](37-Anatomy.GovLab-Context#file-context-configuration-strings-ontology-report-strings-ts), [symbolStalenessRow](37-Anatomy.GovLab-Context#file-context-configuration-strings-ontology-report-strings-ts), [totalRow](37-Anatomy.GovLab-Context#file-context-configuration-strings-ontology-report-strings-ts), [row](37-Anatomy.GovLab-Context#file-context-core-formatters-ontology-formatter-ts), [row](37-Anatomy.GovLab-Context#file-context-core-formatters-ontology-formatter-ts), [row](37-Anatomy.GovLab-Context#file-context-core-formatters-ontology-formatter-ts), [row](37-Anatomy.GovLab-Context#file-context-core-formatters-ontology-formatter-ts), [row](37-Anatomy.GovLab-Context#file-context-core-formatters-ontology-formatter-ts), [row](37-Anatomy.GovLab-Context#file-context-core-formatters-ontology-formatter-ts), [row](37-Anatomy.GovLab-Context#file-context-core-formatters-ontology-formatter-ts)
called by: none

summaryLines:79
**entry** · `in 0` · `out 7`
calls: [archEdgesRow](37-Anatomy.GovLab-Context#file-context-configuration-strings-ontology-report-strings-ts), [lexiconTermsRow](37-Anatomy.GovLab-Context#file-context-configuration-strings-ontology-report-strings-ts), [pagBnfRow](37-Anatomy.GovLab-Context#file-context-configuration-strings-ontology-report-strings-ts), [pagRecognitionRow](37-Anatomy.GovLab-Context#file-context-configuration-strings-ontology-report-strings-ts), [pagTemplateRow](37-Anatomy.GovLab-Context#file-context-configuration-strings-ontology-report-strings-ts), [rowsOf](37-Anatomy.GovLab-Context#file-context-core-formatters-ontology-formatter-ts), [rowsOf](37-Anatomy.GovLab-Context#file-context-core-formatters-ontology-formatter-ts)
called by: none

coverageLines:97
**entry** · `in 0` · `out 3`
calls: [coverageCell](37-Anatomy.GovLab-Context#file-context-configuration-strings-ontology-report-strings-ts), [coverageRow](37-Anatomy.GovLab-Context#file-context-configuration-strings-ontology-report-strings-ts), [unreachedRow](37-Anatomy.GovLab-Context#file-context-configuration-strings-ontology-report-strings-ts)
called by: none

SummaryKey:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HEAD_KEYS:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TAIL_KEYS:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[label, note]: 74

**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ integrity, reasonNative }:116
**isolated** · `in 0` · `out 0`
calls: none
called by: none

coherence:117
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 315 steps

### Syntax kinds

identifier 137

member_expression 73

property_identifier 73

string 43

string_fragment 43

call_expression 27

arguments 27

import_specifier 21

### Once only

program 1

type_alias_declaration 1

index_type_query 1

type_query 1

array_pattern 1

tuple_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.8574e562ef06411595033abea10ad643bd2d7b50e5f82019c9516c4d0fe2f0a9.generated.txt)

[root](#folder-context) [core](#folder-context-core) [formatters](#folder-context-core-formatters)

## ontology.report.formatter.ts

- Subject: ontology
- Concern: formatter
- Variant: report
- Layer: processing

### Stats

Files 1

Lines of code 106

Blank lines 7

Bytes 5093

Definitions 16

Exported 10

Callable 6

Call edges 8

isolated flow 11

entry flow 2

leaf flow 2

relay flow 1

Findings no anomalies

integrityLines:58
**relay** · `in 1` · `out 4`
calls: [candidateLine](37-Anatomy.GovLab-Context#file-context-configuration-strings-ontology-report-strings-ts), [divergentLine](37-Anatomy.GovLab-Context#file-context-configuration-strings-ontology-report-strings-ts), [failedItem](37-Anatomy.GovLab-Context#file-context-configuration-strings-validation-report-strings-ts), [listedItem](37-Anatomy.GovLab-Context#file-context-configuration-strings-validation-report-strings-ts)
called by: [listDetailLines](37-Anatomy.GovLab-Context#file-context-core-formatters-ontology-report-formatter-ts)

nativeDetailLines:75
**leaf** · `in 1` · `out 0`
calls: none
called by: [listDetailLines](37-Anatomy.GovLab-Context#file-context-core-formatters-ontology-report-formatter-ts)

pagDetailLines:90
**leaf** · `in 1` · `out 0`
calls: none
called by: [listDetailLines](37-Anatomy.GovLab-Context#file-context-core-formatters-ontology-report-formatter-ts)

listDetailLines:106
**entry** · `in 0` · `out 3`
calls: [integrityLines](37-Anatomy.GovLab-Context#file-context-core-formatters-ontology-report-formatter-ts), [nativeDetailLines](37-Anatomy.GovLab-Context#file-context-core-formatters-ontology-report-formatter-ts), [pagDetailLines](37-Anatomy.GovLab-Context#file-context-core-formatters-ontology-report-formatter-ts)
called by: none

targetLines:36
**entry** · `in 0` · `out 1`
calls: [moreTargets](37-Anatomy.GovLab-Context#file-context-configuration-strings-ontology-report-strings-ts)
called by: none

TARGET_JOINER:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

targetsOf:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

byTarget:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ranked:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

shown:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lexDir:42
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lines:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

composes:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ integrity }:59
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rn:76
**isolated** · `in 0` · `out 0`
calls: none
called by: none

untyped:107
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 526 steps

### Syntax kinds

identifier 215

member_expression 129

property_identifier 129

arguments 59

call_expression 58

spread_element 36

required_parameter 24

formal_parameters 22

### Once only

program 1

tuple_type 1

new_expression 1

type_arguments 1

for_in_statement 1

expression_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.1635ac480e3b58387b8e1581891814142a529dfff726d83eb2d6b6aa84e1882d.generated.txt)

[root](#folder-context) [core](#folder-context-core) [formatters](#folder-context-core-formatters)

## validation.formatter.ts

- Subject: validation
- Concern: formatter
- Layer: processing

### Stats

Files 1

Lines of code 112

Blank lines 5

Bytes 5617

Definitions 7

Exported 3

Callable 4

Call edges 62

isolated flow 3

entry flow 2

relay flow 2

Findings no anomalies

blockOf:38
**relay** · `in 26` · `out 2`
calls: [blockHeading](37-Anatomy.GovLab-Context#file-context-configuration-strings-validation-report-strings-ts), [failedItem](37-Anatomy.GovLab-Context#file-context-configuration-strings-validation-report-strings-ts)
called by: [worklistLines](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts), [worklistLines](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts), [worklistLines](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts), [worklistLines](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts), [worklistLines](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts), [worklistLines](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts), [worklistLines](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts), [worklistLines](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts), [worklistLines](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts), [worklistLines](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts), [worklistLines](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts), [worklistLines](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts), [worklistLines](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts), [worklistLines](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts), [worklistLines](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts), [worklistLines](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts), [worklistLines](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts), [worklistLines](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts), [worklistLines](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts), [worklistLines](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts), [worklistLines](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts), [worklistLines](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts), [worklistLines](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts), [worklistLines](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts), [worklistLines](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts), [worklistLines](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts)

sampledBlockOf:44
**relay** · `in 3` · `out 1`
calls: [moreItems](37-Anatomy.GovLab-Context#file-context-configuration-strings-validation-report-strings-ts)
called by: [worklistLines](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts), [worklistLines](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts), [worklistLines](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts)

worklistLines:64
**entry** · `in 0` · `out 53`
calls: [aliasLine](37-Anatomy.GovLab-Context#file-context-configuration-strings-validation-report-strings-ts), [ambiguousLine](37-Anatomy.GovLab-Context#file-context-configuration-strings-validation-report-strings-ts), [checkRefLine](37-Anatomy.GovLab-Context#file-context-configuration-strings-validation-report-strings-ts), [deadSeedLine](37-Anatomy.GovLab-Context#file-context-configuration-strings-validation-report-strings-ts), [declarationLine](37-Anatomy.GovLab-Context#file-context-configuration-strings-validation-report-strings-ts), [distinctLine](37-Anatomy.GovLab-Context#file-context-configuration-strings-validation-report-strings-ts), [edgeLabelLine](37-Anatomy.GovLab-Context#file-context-configuration-strings-validation-report-strings-ts), [expressionLine](37-Anatomy.GovLab-Context#file-context-configuration-strings-validation-report-strings-ts), [fieldLine](37-Anatomy.GovLab-Context#file-context-configuration-strings-validation-report-strings-ts), [fieldLine](37-Anatomy.GovLab-Context#file-context-configuration-strings-validation-report-strings-ts), [fieldLine](37-Anatomy.GovLab-Context#file-context-configuration-strings-validation-report-strings-ts), [groundLine](37-Anatomy.GovLab-Context#file-context-configuration-strings-validation-report-strings-ts), [lensLine](37-Anatomy.GovLab-Context#file-context-configuration-strings-validation-report-strings-ts), [misspelledLine](37-Anatomy.GovLab-Context#file-context-configuration-strings-validation-report-strings-ts), [pairLine](37-Anatomy.GovLab-Context#file-context-configuration-strings-validation-report-strings-ts), [reasonedLine](37-Anatomy.GovLab-Context#file-context-configuration-strings-validation-report-strings-ts), [reasonedLine](37-Anatomy.GovLab-Context#file-context-configuration-strings-validation-report-strings-ts), [reasonedLine](37-Anatomy.GovLab-Context#file-context-configuration-strings-validation-report-strings-ts), [relationLine](37-Anatomy.GovLab-Context#file-context-configuration-strings-validation-report-strings-ts), [repairLine](37-Anatomy.GovLab-Context#file-context-configuration-strings-validation-report-strings-ts), [shapeInstanceLine](37-Anatomy.GovLab-Context#file-context-configuration-strings-validation-report-strings-ts), [tensionLine](37-Anatomy.GovLab-Context#file-context-configuration-strings-validation-report-strings-ts), [uncheckedLine](37-Anatomy.GovLab-Context#file-context-configuration-strings-validation-report-strings-ts), [unknownKeyLine](37-Anatomy.GovLab-Context#file-context-configuration-strings-validation-report-strings-ts), [blockOf](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts), [blockOf](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts), [blockOf](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts), [blockOf](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts), [blockOf](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts), [blockOf](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts), [blockOf](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts), [blockOf](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts), [blockOf](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts), [blockOf](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts), [blockOf](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts), [blockOf](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts), [blockOf](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts), [blockOf](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts), [blockOf](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts), [blockOf](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts), [blockOf](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts), [blockOf](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts), [blockOf](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts), [blockOf](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts), [blockOf](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts), [blockOf](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts), [blockOf](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts), [blockOf](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts), [blockOf](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts), [blockOf](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts), [sampledBlockOf](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts), [sampledBlockOf](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts), [sampledBlockOf](37-Anatomy.GovLab-Context#file-context-core-formatters-validation-formatter-ts)
called by: none

defectLines:54
**entry** · `in 0` · `out 6`
calls: [collisionLine](37-Anatomy.GovLab-Context#file-context-configuration-strings-validation-report-strings-ts), [failedItem](37-Anatomy.GovLab-Context#file-context-configuration-strings-validation-report-strings-ts), [failedItem](37-Anatomy.GovLab-Context#file-context-configuration-strings-validation-report-strings-ts), [failedItem](37-Anatomy.GovLab-Context#file-context-configuration-strings-validation-report-strings-ts), [kindConflictLine](37-Anatomy.GovLab-Context#file-context-configuration-strings-validation-report-strings-ts), [lexDefectLine](37-Anatomy.GovLab-Context#file-context-configuration-strings-validation-report-strings-ts)
called by: none

Heading:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lines:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

limit:65
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 632 steps

### Syntax kinds

identifier 290

member_expression 123

property_identifier 123

call_expression 74

arguments 74

required_parameter 42

formal_parameters 36

spread_element 34

### Once only

program 1

type_alias_declaration 1

index_type_query 1

type_query 1

subscript_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.e3fb8609f35e6445c69dc24e05e9132ed73224ee5986eb1039b6184ca94204fd.generated.txt)

[root](#folder-context) [core](#folder-context-core)

## guards

A **concern** on the **infrastructure** layer holding **1** file, **32** lines of code, **6** definitions and **6** call edges.

### Stats

Files 1

Lines of code 32

Blank lines 6

Bytes 1493

Definitions 6

Exported 6

Callable 6

Call edges 6

entry flow 6

Findings no anomalies

the folder's walk 117 steps

### Files

[context.guard.ts](#file-context-core-guards-context-guard-ts)

- Subject: context
- Concern: guard
- Layer: infrastructure
- 32 lines of code
- 6 definitions
- 6 call edges

[root](#folder-context) [core](#folder-context-core) [guards](#folder-context-core-guards)

## context.guard.ts

- Subject: context
- Concern: guard
- Layer: infrastructure

### Stats

Files 1

Lines of code 32

Blank lines 6

Bytes 1493

Definitions 6

Exported 6

Callable 6

Call edges 6

entry flow 6

Findings no anomalies

isArchRelations:9
**entry** · `in 0` · `out 1`
calls: [isObject](37-Anatomy.GovLab-Context#file-context-core-predicates-record-predicate-ts)
called by: none

isAlgoGrammar:13
**entry** · `in 0` · `out 1`
calls: [isObject](37-Anatomy.GovLab-Context#file-context-core-predicates-record-predicate-ts)
called by: none

isPagGrammar:17
**entry** · `in 0` · `out 1`
calls: [isObject](37-Anatomy.GovLab-Context#file-context-core-predicates-record-predicate-ts)
called by: none

isLexicon:21
**entry** · `in 0` · `out 1`
calls: [isObject](37-Anatomy.GovLab-Context#file-context-core-predicates-record-predicate-ts)
called by: none

isReasonOntology:25
**entry** · `in 0` · `out 1`
calls: [isObject](37-Anatomy.GovLab-Context#file-context-core-predicates-record-predicate-ts)
called by: none

requireFace:29
**entry** · `in 0` · `out 1`
calls: [unbuiltCollection](37-Anatomy.GovLab-Context#file-context-configuration-strings-ontology-strings-ts)
called by: none

the file's walk 117 steps

### Syntax kinds

identifier 57

string 14

string_fragment 14

binary_expression 14

type_annotation 10

required_parameter 9

predefined_type 8

type_identifier 8

### Once only

program 1

type_parameters 1

type_parameter 1

function_type 1

if_statement 1

throw_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.ad97424d10189f04199c961ef31862e722978080ba1cffbe6f6282c965b6f095.generated.txt)

[root](#folder-context) [core](#folder-context-core)

## loaders

A **concern** on the **infrastructure** layer holding **9** files, **368** lines of code, **58** definitions and **47** call edges.

### Stats

Files 9

Lines of code 368

Blank lines 28

Bytes 16025

Definitions 58

Exported 31

Callable 26

Call edges 47

isolated flow 33

relay flow 12

leaf flow 7

entry flow 6

Findings no anomalies

the folder's walk 1487 steps

### Files

[algorithm.loader.ts](#file-context-core-loaders-algorithm-loader-ts)

- Subject: algorithm
- Concern: loader
- Layer: infrastructure
- 24 lines of code
- 4 definitions
- 7 call edges

[architecture.loader.ts](#file-context-core-loaders-architecture-loader-ts)

- Subject: architecture
- Concern: loader
- Layer: infrastructure
- 10 lines of code
- 1 definitions
- 2 call edges

[check.loader.ts](#file-context-core-loaders-check-loader-ts)

- Subject: check
- Concern: loader
- Layer: infrastructure
- 19 lines of code
- 5 definitions
- 2 call edges

[document.loader.ts](#file-context-core-loaders-document-loader-ts)

- Subject: document
- Concern: loader
- Layer: infrastructure
- 34 lines of code
- 6 definitions
- 2 call edges

[grammar.loader.ts](#file-context-core-loaders-grammar-loader-ts)

- Subject: grammar
- Concern: loader
- Layer: infrastructure
- 89 lines of code
- 17 definitions
- 2 call edges

[layer.loader.ts](#file-context-core-loaders-layer-loader-ts)

- Subject: layer
- Concern: loader
- Layer: infrastructure
- 25 lines of code
- 3 definitions
- 1 call edges

[lexicon.loader.ts](#file-context-core-loaders-lexicon-loader-ts)

- Subject: lexicon
- Concern: loader
- Layer: infrastructure
- 16 lines of code
- 4 definitions
- 2 call edges

[ontology.loader.ts](#file-context-core-loaders-ontology-loader-ts)

- Subject: ontology
- Concern: loader
- Layer: infrastructure
- 48 lines of code
- 7 definitions
- 5 call edges

[reason.loader.ts](#file-context-core-loaders-reason-loader-ts)

- Subject: reason
- Concern: loader
- Layer: infrastructure
- 103 lines of code
- 11 definitions
- 24 call edges

[root](#folder-context) [core](#folder-context-core) [loaders](#folder-context-core-loaders)

## algorithm.loader.ts

- Subject: algorithm
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 24

Blank lines 4

Bytes 1310

Definitions 4

Exported 3

Callable 4

Call edges 7

relay flow 3

leaf flow 1

Findings no anomalies

loadBundledSymbols:26
**relay** · `in 1` · `out 3`
calls: [asSymbolEntries](37-Anatomy.GovLab-Context#file-context-core-loaders-algorithm-loader-ts), [symbolsPath](37-Anatomy.GovLab-Context#file-context-core-loaders-algorithm-loader-ts), [readJsonFile](37-Anatomy.GovLab-Context#file-context-core-loaders-ontology-loader-ts)
called by: [constructor](37-Anatomy.GovLab-Context#file-context-core-stores-algorithm-store-ts)

loadContracts:9
**relay** · `in 1` · `out 2`
calls: [foldCategories](37-Anatomy.GovLab-Context#file-context-core-loaders-ontology-loader-ts), [loadCategories](37-Anatomy.GovLab-Context#file-context-core-loaders-ontology-loader-ts)
called by: [constructor](37-Anatomy.GovLab-Context#file-context-core-stores-algorithm-store-ts)

asSymbolEntries:15
**relay** · `in 1` · `out 2`
calls: [isObject](37-Anatomy.GovLab-Context#file-context-core-predicates-record-predicate-ts), [isObject](37-Anatomy.GovLab-Context#file-context-core-predicates-record-predicate-ts)
called by: [loadBundledSymbols](37-Anatomy.GovLab-Context#file-context-core-loaders-algorithm-loader-ts)

symbolsPath:22
**leaf** · `in 1` · `out 0`
calls: none
called by: [loadBundledSymbols](37-Anatomy.GovLab-Context#file-context-core-loaders-algorithm-loader-ts)

the file's walk 100 steps

### Syntax kinds

identifier 46

import_specifier 11

call_expression 11

arguments 11

string 9

string_fragment 9

import_statement 7

import_clause 7

### Once only

program 1

optional_parameter 1

ternary_expression 1

if_statement 1

parenthesized_expression 1

binary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.78a06f4269d6e960d4c6bd5831d5b37167de435bcddbc43629ecfcfda1eadcdb.generated.txt)

[root](#folder-context) [core](#folder-context-core) [loaders](#folder-context-core-loaders)

## architecture.loader.ts

- Subject: architecture
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 10

Blank lines 1

Bytes 638

Definitions 1

Exported 1

Callable 1

Call edges 2

relay flow 1

Findings no anomalies

loadPrinciples:7
**relay** · `in 1` · `out 2`
calls: [foldCategories](37-Anatomy.GovLab-Context#file-context-core-loaders-ontology-loader-ts), [loadCategories](37-Anatomy.GovLab-Context#file-context-core-loaders-ontology-loader-ts)
called by: [constructor](37-Anatomy.GovLab-Context#file-context-core-stores-architecture-store-ts)

the file's walk 40 steps

### Syntax kinds

identifier 20

import_specifier 7

string 6

string_fragment 6

import_statement 5

import_clause 5

named_imports 5

type_annotation 3

### Once only

program 1

export_statement 1

lexical_declaration 1

variable_declarator 1

function_expression 1

formal_parameters 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.25639a0abbe4e9a4d8f271292d41af0eda8da1e00befafdbc5dcc78877529eb0.generated.txt)

[root](#folder-context) [core](#folder-context-core) [loaders](#folder-context-core-loaders)

## check.loader.ts

- Subject: check
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 19

Blank lines 3

Bytes 933

Definitions 5

Exported 2

Callable 3

Call edges 2

isolated flow 3

entry flow 1

leaf flow 1

Findings no anomalies

isStrings:4
**leaf** · `in 2` · `out 0`
calls: none
called by: [isDeclaredCheck](37-Anatomy.GovLab-Context#file-context-core-loaders-check-loader-ts), [isDeclaredCheck](37-Anatomy.GovLab-Context#file-context-core-loaders-check-loader-ts)

isDeclaredCheck:8
**entry** · `in 0` · `out 2`
calls: [isStrings](37-Anatomy.GovLab-Context#file-context-core-loaders-check-loader-ts), [isStrings](37-Anatomy.GovLab-Context#file-context-core-loaders-check-loader-ts)
called by: none

record:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

loadDeclaredChecks:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parsed:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 84 steps

### Syntax kinds

identifier 38

string 9

string_fragment 9

call_expression 9

arguments 9

binary_expression 8

predefined_type 7

type_annotation 6

### Once only

program 1

arrow_function 1

false 1

generic_type 1

type_arguments 1

object 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.48c8d3cb02aad1aac028b7658dd330f0e61c959300325a6cc47f3cb9187a86c6.generated.txt)

[root](#folder-context) [core](#folder-context-core) [loaders](#folder-context-core-loaders)

## document.loader.ts

- Subject: document
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 34

Blank lines 3

Bytes 1308

Definitions 6

Exported 1

Callable 3

Call edges 2

isolated flow 3

entry flow 1

leaf flow 1

relay flow 1

Findings no anomalies

sourcesOf:22
**relay** · `in 1` · `out 1`
calls: [documentsUnder](37-Anatomy.GovLab-Context#file-context-core-loaders-document-loader-ts)
called by: [executableDocuments](37-Anatomy.GovLab-Context#file-context-core-loaders-document-loader-ts)

documentsUnder:12
**leaf** · `in 1` · `out 0`
calls: none
called by: [sourcesOf](37-Anatomy.GovLab-Context#file-context-core-loaders-document-loader-ts)

executableDocuments:35
**entry** · `in 0` · `out 1`
calls: [sourcesOf](37-Anatomy.GovLab-Context#file-context-core-loaders-document-loader-ts)
called by: none

full:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

root:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

prefix:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 127 steps

### Syntax kinds

identifier 51

call_expression 15

arguments 15

property_identifier 13

member_expression 11

import_specifier 10

lexical_declaration 6

variable_declarator 6

### Once only

program 1

true 1

if_statement 1

ternary_expression 1

template_string 1

binary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.6da2371b28bc7f3af98b566735c73d94658bdd6f3a5ea8851830c00d816d719b.generated.txt)

[root](#folder-context) [core](#folder-context-core) [loaders](#folder-context-core-loaders)

## grammar.loader.ts

- Subject: grammar
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 89

Blank lines 5

Bytes 3637

Definitions 17

Exported 10

Callable 4

Call edges 2

isolated flow 14

entry flow 2

leaf flow 1

Findings no anomalies

terminalsOf:59
**leaf** · `in 1` · `out 0`
calls: none
called by: [loadBundledData](37-Anatomy.GovLab-Context#file-context-core-loaders-grammar-loader-ts)

fileOf:34
**entry** · `in 0` · `out 1`
calls: [isObject](37-Anatomy.GovLab-Context#file-context-core-predicates-record-predicate-ts)
called by: none

loadBundledData:64
**entry** · `in 0` · `out 1`
calls: [terminalsOf](37-Anatomy.GovLab-Context#file-context-core-loaders-grammar-loader-ts)
called by: none

GrammarLoad:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parsed:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tracked:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

declaredRecords:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

terminals:60
**isolated** · `in 0` · `out 0`
calls: none
called by: none

load:65
**isolated** · `in 0` · `out 0`
calls: none
called by: none

productionsFile:66
**isolated** · `in 0` · `out 0`
calls: none
called by: none

keywords:67
**isolated** · `in 0` · `out 0`
calls: none
called by: none

documentTypes:73
**isolated** · `in 0` · `out 0`
calls: none
called by: none

productions:79
**isolated** · `in 0` · `out 0`
calls: none
called by: none

template:85
**isolated** · `in 0` · `out 0`
calls: none
called by: none

raws:86
**isolated** · `in 0` · `out 0`
calls: none
called by: none

templates:87
**isolated** · `in 0` · `out 0`
calls: none
called by: none

record:89
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 361 steps

### Syntax kinds

identifier 155

property_identifier 47

member_expression 39

call_expression 33

arguments 33

import_specifier 25

type_annotation 20

type_identifier 17

### Once only

program 1

interface_declaration 1

interface_body 1

if_statement 1

parenthesized_expression 1

unary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.b396845f3d208b03f5b8b959a451fe97237b04bfdb4ac5e41e8a29f3485e9a61.generated.txt)

[root](#folder-context) [core](#folder-context-core) [loaders](#folder-context-core-loaders)

## layer.loader.ts

- Subject: layer
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 25

Blank lines 1

Bytes 856

Definitions 3

Exported 3

Callable 1

Call edges 1

isolated flow 2

entry flow 1

Findings no anomalies

readLayerList:7
**entry** · `in 0` · `out 1`
calls: [isObject](37-Anatomy.GovLab-Context#file-context-core-predicates-record-predicate-ts)
called by: none

raw:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

coerced:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 84 steps

### Syntax kinds

identifier 37

call_expression 10

arguments 10

string 6

string_fragment 6

required_parameter 6

type_annotation 6

import_statement 5

### Once only

program 1

export_statement 1

function_expression 1

type_parameters 1

type_parameter 1

function_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.9f5ca5363a83ee99591e9efcb571aec81d7e2ec8214df33a9a578ef53cb1fa20.generated.txt)

[root](#folder-context) [core](#folder-context-core) [loaders](#folder-context-core-loaders)

## lexicon.loader.ts

- Subject: lexicon
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 16

Blank lines 1

Bytes 981

Definitions 4

Exported 4

Callable 1

Call edges 2

isolated flow 2

leaf flow 1

relay flow 1

Findings no anomalies

normalize:13
**leaf** · `in 3` · `out 0`
calls: none
called by: [foldGroup](37-Anatomy.GovLab-Context#file-context-core-loaders-ontology-loader-ts), [refused](37-Anatomy.GovLab-Context#file-context-core-normalizers-grammar-normalizer-ts), [refused](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts)

loadTerms:10
**relay** · `in 1` · `out 2`
calls: [foldCategories](37-Anatomy.GovLab-Context#file-context-core-loaders-ontology-loader-ts), [loadCategories](37-Anatomy.GovLab-Context#file-context-core-loaders-ontology-loader-ts)
called by: [constructor](37-Anatomy.GovLab-Context#file-context-core-stores-lexicon-store-ts)

dir:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

collectionCheck:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 75 steps

### Syntax kinds

identifier 38

import_specifier 11

string 9

string_fragment 9

import_statement 8

import_clause 8

named_imports 8

call_expression 7

### Once only

program 1

export_statement 1

function_expression 1

optional_parameter 1

statement_block 1

return_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.7f2209dbb8e566984cac9f1a4406ba69a1d099ab8101b094a58aeef6d3c238c3.generated.txt)

[root](#folder-context) [core](#folder-context-core) [loaders](#folder-context-core-loaders)

## ontology.loader.ts

- Subject: ontology
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 48

Blank lines 5

Bytes 1950

Definitions 7

Exported 4

Callable 5

Call edges 5

relay flow 4

isolated flow 2

leaf flow 1

Findings no anomalies

foldCategories:38
**relay** · `in 4` · `out 1`
calls: [foldGroup](37-Anatomy.GovLab-Context#file-context-core-loaders-ontology-loader-ts)
called by: [loadContracts](37-Anatomy.GovLab-Context#file-context-core-loaders-algorithm-loader-ts), [loadPrinciples](37-Anatomy.GovLab-Context#file-context-core-loaders-architecture-loader-ts), [loadTerms](37-Anatomy.GovLab-Context#file-context-core-loaders-lexicon-loader-ts), [loadCategories](37-Anatomy.GovLab-Context#file-context-core-loaders-ontology-loader-ts)

loadCategories:46
**relay** · `in 3` · `out 2`
calls: [foldCategories](37-Anatomy.GovLab-Context#file-context-core-loaders-ontology-loader-ts), [readJsonDir](37-Anatomy.GovLab-Context#file-context-core-loaders-ontology-loader-ts)
called by: [loadContracts](37-Anatomy.GovLab-Context#file-context-core-loaders-algorithm-loader-ts), [loadPrinciples](37-Anatomy.GovLab-Context#file-context-core-loaders-architecture-loader-ts), [loadTerms](37-Anatomy.GovLab-Context#file-context-core-loaders-lexicon-loader-ts)

readJsonFile:14
**leaf** · `in 2` · `out 0`
calls: none
called by: [loadBundledSymbols](37-Anatomy.GovLab-Context#file-context-core-loaders-algorithm-loader-ts), [readJsonDir](37-Anatomy.GovLab-Context#file-context-core-loaders-ontology-loader-ts)

readJsonDir:18
**relay** · `in 1` · `out 1`
calls: [readJsonFile](37-Anatomy.GovLab-Context#file-context-core-loaders-ontology-loader-ts)
called by: [loadCategories](37-Anatomy.GovLab-Context#file-context-core-loaders-ontology-loader-ts)

foldGroup:27
**relay** · `in 1` · `out 1`
calls: [normalize](37-Anatomy.GovLab-Context#file-context-core-loaders-lexicon-loader-ts)
called by: [foldCategories](37-Anatomy.GovLab-Context#file-context-core-loaders-ontology-loader-ts)

category:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

declared:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 227 steps

### Syntax kinds

identifier 95

call_expression 24

arguments 24

required_parameter 21

type_annotation 18

type_identifier 18

member_expression 17

property_identifier 17

### Once only

program 1

binary_expression 1

expression_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.3e44a270a91d0cace20df91c801068a712c6fec1b2c9e0d0427906b93a115710.generated.txt)

[root](#folder-context) [core](#folder-context-core) [loaders](#folder-context-core-loaders)

## reason.loader.ts

- Subject: reason
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 103

Blank lines 5

Bytes 4412

Definitions 11

Exported 3

Callable 4

Call edges 24

isolated flow 7

relay flow 2

entry flow 1

leaf flow 1

Findings no anomalies

recordsOf:64
**relay** · `in 16` · `out 1`
calls: [declaredObject](37-Anatomy.GovLab-Context#file-context-core-loaders-reason-loader-ts)
called by: [loadBundledData](37-Anatomy.GovLab-Context#file-context-core-loaders-reason-loader-ts), [loadBundledData](37-Anatomy.GovLab-Context#file-context-core-loaders-reason-loader-ts), [loadBundledData](37-Anatomy.GovLab-Context#file-context-core-loaders-reason-loader-ts), [loadBundledData](37-Anatomy.GovLab-Context#file-context-core-loaders-reason-loader-ts), [loadBundledData](37-Anatomy.GovLab-Context#file-context-core-loaders-reason-loader-ts), [loadBundledData](37-Anatomy.GovLab-Context#file-context-core-loaders-reason-loader-ts), [loadBundledData](37-Anatomy.GovLab-Context#file-context-core-loaders-reason-loader-ts), [loadBundledData](37-Anatomy.GovLab-Context#file-context-core-loaders-reason-loader-ts), [loadBundledData](37-Anatomy.GovLab-Context#file-context-core-loaders-reason-loader-ts), [loadBundledData](37-Anatomy.GovLab-Context#file-context-core-loaders-reason-loader-ts), [loadBundledData](37-Anatomy.GovLab-Context#file-context-core-loaders-reason-loader-ts), [loadBundledData](37-Anatomy.GovLab-Context#file-context-core-loaders-reason-loader-ts), [loadBundledData](37-Anatomy.GovLab-Context#file-context-core-loaders-reason-loader-ts), [loadBundledData](37-Anatomy.GovLab-Context#file-context-core-loaders-reason-loader-ts), [loadBundledData](37-Anatomy.GovLab-Context#file-context-core-loaders-reason-loader-ts), [loadBundledData](37-Anatomy.GovLab-Context#file-context-core-loaders-reason-loader-ts)

declaredObject:52
**leaf** · `in 3` · `out 0`
calls: none
called by: [loadBundledData](37-Anatomy.GovLab-Context#file-context-core-loaders-reason-loader-ts), [loadBundledData](37-Anatomy.GovLab-Context#file-context-core-loaders-reason-loader-ts), [recordsOf](37-Anatomy.GovLab-Context#file-context-core-loaders-reason-loader-ts)

readObject:43
**relay** · `in 2` · `out 1`
calls: [isObject](37-Anatomy.GovLab-Context#file-context-core-predicates-record-predicate-ts)
called by: [loadBundledData](37-Anatomy.GovLab-Context#file-context-core-loaders-reason-loader-ts), [loadBundledData](37-Anatomy.GovLab-Context#file-context-core-loaders-reason-loader-ts)

loadBundledData:78
**entry** · `in 0` · `out 22`
calls: [declaredObject](37-Anatomy.GovLab-Context#file-context-core-loaders-reason-loader-ts), [declaredObject](37-Anatomy.GovLab-Context#file-context-core-loaders-reason-loader-ts), [readObject](37-Anatomy.GovLab-Context#file-context-core-loaders-reason-loader-ts), [readObject](37-Anatomy.GovLab-Context#file-context-core-loaders-reason-loader-ts), [recordsOf](37-Anatomy.GovLab-Context#file-context-core-loaders-reason-loader-ts), [recordsOf](37-Anatomy.GovLab-Context#file-context-core-loaders-reason-loader-ts), [recordsOf](37-Anatomy.GovLab-Context#file-context-core-loaders-reason-loader-ts), [recordsOf](37-Anatomy.GovLab-Context#file-context-core-loaders-reason-loader-ts), [recordsOf](37-Anatomy.GovLab-Context#file-context-core-loaders-reason-loader-ts), [recordsOf](37-Anatomy.GovLab-Context#file-context-core-loaders-reason-loader-ts), [recordsOf](37-Anatomy.GovLab-Context#file-context-core-loaders-reason-loader-ts), [recordsOf](37-Anatomy.GovLab-Context#file-context-core-loaders-reason-loader-ts), [recordsOf](37-Anatomy.GovLab-Context#file-context-core-loaders-reason-loader-ts), [recordsOf](37-Anatomy.GovLab-Context#file-context-core-loaders-reason-loader-ts), [recordsOf](37-Anatomy.GovLab-Context#file-context-core-loaders-reason-loader-ts), [recordsOf](37-Anatomy.GovLab-Context#file-context-core-loaders-reason-loader-ts), [recordsOf](37-Anatomy.GovLab-Context#file-context-core-loaders-reason-loader-ts), [recordsOf](37-Anatomy.GovLab-Context#file-context-core-loaders-reason-loader-ts), [recordsOf](37-Anatomy.GovLab-Context#file-context-core-loaders-reason-loader-ts), [recordsOf](37-Anatomy.GovLab-Context#file-context-core-loaders-reason-loader-ts), [normalizeMaps](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [normalizeSubstrate](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts)
called by: none

ReasonLoad:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parsed:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

object:57
**isolated** · `in 0` · `out 0`
calls: none
called by: none

checked:70
**isolated** · `in 0` · `out 0`
calls: none
called by: none

record:72
**isolated** · `in 0` · `out 0`
calls: none
called by: none

load:79
**isolated** · `in 0` · `out 0`
calls: none
called by: none

files:80
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 389 steps

### Syntax kinds

identifier 186

property_identifier 62

call_expression 41

arguments 41

member_expression 36

string 33

string_fragment 33

import_specifier 32

### Once only

program 1

interface_declaration 1

interface_body 1

if_statement 1

parenthesized_expression 1

readonly_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.d18acc48a9f270b32e9ce45740545eefce89f1a3e325bf3c66e7a62d61931731.generated.txt)

[root](#folder-context) [core](#folder-context-core)

## matchers

A **concern** on the **processing** layer holding **4** files, **111** lines of code, **26** definitions and **13** call edges.

### Stats

Files 4

Lines of code 111

Blank lines 16

Bytes 4920

Definitions 26

Exported 7

Callable 16

Call edges 13

isolated flow 12

leaf flow 7

entry flow 4

relay flow 3

Findings no anomalies

the folder's walk 489 steps

### Files

[algorithm.matcher.ts](#file-context-core-matchers-algorithm-matcher-ts)

- Subject: algorithm
- Concern: matcher
- Layer: processing
- 27 lines of code
- 9 definitions
- 4 call edges

[architecture.matcher.ts](#file-context-core-matchers-architecture-matcher-ts)

- Subject: architecture
- Concern: matcher
- Layer: processing
- 26 lines of code
- 5 definitions
- 4 call edges

[filename.matcher.ts](#file-context-core-matchers-filename-matcher-ts)

- Subject: filename
- Concern: matcher
- Layer: processing
- 45 lines of code
- 10 definitions
- 2 call edges

[lexicon.matcher.ts](#file-context-core-matchers-lexicon-matcher-ts)

- Subject: lexicon
- Concern: matcher
- Layer: processing
- 13 lines of code
- 2 definitions
- 3 call edges

[root](#folder-context) [core](#folder-context-core) [matchers](#folder-context-core-matchers)

## algorithm.matcher.ts

- Subject: algorithm
- Concern: matcher
- Layer: processing

### Stats

Files 1

Lines of code 27

Blank lines 6

Bytes 1345

Definitions 9

Exported 1

Callable 6

Call edges 4

isolated flow 4

leaf flow 4

entry flow 1

Findings no anomalies

matchesDomain:7
**leaf** · `in 1` · `out 0`
calls: none
called by: [matchesContract](37-Anatomy.GovLab-Context#file-context-core-matchers-algorithm-matcher-ts)

matchesForce:12
**leaf** · `in 1` · `out 0`
calls: none
called by: [matchesContract](37-Anatomy.GovLab-Context#file-context-core-matchers-algorithm-matcher-ts)

matchesComposes:17
**leaf** · `in 1` · `out 0`
calls: none
called by: [matchesContract](37-Anatomy.GovLab-Context#file-context-core-matchers-algorithm-matcher-ts)

matchesMeta:22
**leaf** · `in 1` · `out 0`
calls: none
called by: [matchesContract](37-Anatomy.GovLab-Context#file-context-core-matchers-algorithm-matcher-ts)

matchesContract:26
**entry** · `in 0` · `out 4`
calls: [matchesComposes](37-Anatomy.GovLab-Context#file-context-core-matchers-algorithm-matcher-ts), [matchesDomain](37-Anatomy.GovLab-Context#file-context-core-matchers-algorithm-matcher-ts), [matchesForce](37-Anatomy.GovLab-Context#file-context-core-matchers-algorithm-matcher-ts), [matchesMeta](37-Anatomy.GovLab-Context#file-context-core-matchers-algorithm-matcher-ts)
called by: none

wanted:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

domain:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

force:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

composes:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 138 steps

### Syntax kinds

identifier 62

type_annotation 17

binary_expression 16

member_expression 12

property_identifier 12

required_parameter 11

type_identifier 10

call_expression 10

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

undefined 1

ternary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.e3af28a824d3d476b74106543acfd090ff5ae14f0d9541744645017944867040.generated.txt)

[root](#folder-context) [core](#folder-context-core) [matchers](#folder-context-core-matchers)

## architecture.matcher.ts

- Subject: architecture
- Concern: matcher
- Layer: processing

### Stats

Files 1

Lines of code 26

Blank lines 4

Bytes 1358

Definitions 5

Exported 1

Callable 4

Call edges 4

relay flow 2

entry flow 1

isolated flow 1

leaf flow 1

Findings no anomalies

isWanted:3
**leaf** · `in 2` · `out 0`
calls: none
called by: [matchesLists](37-Anatomy.GovLab-Context#file-context-core-matchers-architecture-matcher-ts), [matchesScalars](37-Anatomy.GovLab-Context#file-context-core-matchers-architecture-matcher-ts)

matchesScalars:7
**relay** · `in 1` · `out 1`
calls: [isWanted](37-Anatomy.GovLab-Context#file-context-core-matchers-architecture-matcher-ts)
called by: [matchesPrinciple](37-Anatomy.GovLab-Context#file-context-core-matchers-architecture-matcher-ts)

matchesLists:16
**relay** · `in 1` · `out 1`
calls: [isWanted](37-Anatomy.GovLab-Context#file-context-core-matchers-architecture-matcher-ts)
called by: [matchesPrinciple](37-Anatomy.GovLab-Context#file-context-core-matchers-architecture-matcher-ts)

matchesPrinciple:28
**entry** · `in 0` · `out 2`
calls: [matchesLists](37-Anatomy.GovLab-Context#file-context-core-matchers-architecture-matcher-ts), [matchesScalars](37-Anatomy.GovLab-Context#file-context-core-matchers-architecture-matcher-ts)
called by: none

checks:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 128 steps

### Syntax kinds

identifier 60

member_expression 22

property_identifier 22

type_annotation 12

array 11

required_parameter 9

predefined_type 9

binary_expression 7

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

type_predicate_annotation 1

type_predicate 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.168cf376685ebcbc93fd042fac43f082c1d2e52668968d9f09f517b3f5037ecf.generated.txt)

[root](#folder-context) [core](#folder-context-core) [matchers](#folder-context-core-matchers)

## filename.matcher.ts

- Subject: filename
- Concern: matcher
- Layer: processing

### Stats

Files 1

Lines of code 45

Blank lines 4

Bytes 1637

Definitions 10

Exported 4

Callable 4

Call edges 2

isolated flow 7

entry flow 1

leaf flow 1

relay flow 1

Findings no anomalies

isWord:20
**relay** · `in 1` · `out 1`
calls: [holdsOnlyWordChars](37-Anatomy.GovLab-Context#file-context-core-matchers-filename-matcher-ts)
called by: [placedFileOf](37-Anatomy.GovLab-Context#file-context-core-matchers-filename-matcher-ts)

holdsOnlyWordChars:11
**leaf** · `in 1` · `out 0`
calls: none
called by: [isWord](37-Anatomy.GovLab-Context#file-context-core-matchers-filename-matcher-ts)

placedFileOf:41
**entry** · `in 0` · `out 1`
calls: [isWord](37-Anatomy.GovLab-Context#file-context-core-matchers-filename-matcher-ts)
called by: none

index:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fileParts:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

segments:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[subject = "", second = ""]: 32

**isolated** · `in 0` · `out 0`
calls: none
called by: none

cut:42
**isolated** · `in 0` · `out 0`
calls: none
called by: none

folder:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parts:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 165 steps

### Syntax kinds

identifier 70

property_identifier 22

binary_expression 19

member_expression 19

call_expression 15

arguments 15

lexical_declaration 10

variable_declarator 10

### Once only

program 1

for_statement 1

augmented_assignment_expression 1

false 1

true 1

generic_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.689f01aa388bd2f483e05cec90561494faaa3a866ee7d77ce96a7b29ada66f90.generated.txt)

[root](#folder-context) [core](#folder-context-core) [matchers](#folder-context-core-matchers)

## lexicon.matcher.ts

- Subject: lexicon
- Concern: matcher
- Layer: processing

### Stats

Files 1

Lines of code 13

Blank lines 2

Bytes 580

Definitions 2

Exported 1

Callable 2

Call edges 3

entry flow 1

leaf flow 1

Findings no anomalies

isWanted:3
**leaf** · `in 3` · `out 0`
calls: none
called by: [matchesTerm](37-Anatomy.GovLab-Context#file-context-core-matchers-lexicon-matcher-ts), [matchesTerm](37-Anatomy.GovLab-Context#file-context-core-matchers-lexicon-matcher-ts), [matchesTerm](37-Anatomy.GovLab-Context#file-context-core-matchers-lexicon-matcher-ts)

matchesTerm:7
**entry** · `in 0` · `out 3`
calls: [isWanted](37-Anatomy.GovLab-Context#file-context-core-matchers-lexicon-matcher-ts), [isWanted](37-Anatomy.GovLab-Context#file-context-core-matchers-lexicon-matcher-ts), [isWanted](37-Anatomy.GovLab-Context#file-context-core-matchers-lexicon-matcher-ts)
called by: none

the file's walk 58 steps

### Syntax kinds

identifier 24

member_expression 11

property_identifier 11

binary_expression 8

type_annotation 4

statement_block 4

return_statement 4

call_expression 4

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

union_type 1

literal_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.c40f60d994bd791b99c0fe2778634ed4e14ef53410418184cd08fcb811f24ed1.generated.txt)

[root](#folder-context) [core](#folder-context-core)

## normalizers

A **concern** on the **processing** layer holding **9** files, **641** lines of code, **115** definitions and **205** call edges.

### Stats

Files 9

Lines of code 641

Blank lines 60

Bytes 28303

Definitions 115

Exported 87

Callable 58

Call edges 205

isolated flow 57

entry flow 37

relay flow 15

leaf flow 6

Findings no anomalies

the folder's walk 2487 steps

### Files

[algorithm.normalizer.ts](#file-context-core-normalizers-algorithm-normalizer-ts)

- Subject: algorithm
- Concern: normalizer
- Layer: processing
- 91 lines of code
- 19 definitions
- 20 call edges

[architecture.normalizer.ts](#file-context-core-normalizers-architecture-normalizer-ts)

- Subject: architecture
- Concern: normalizer
- Layer: processing
- 52 lines of code
- 10 definitions
- 18 call edges

[field.normalizer.ts](#file-context-core-normalizers-field-normalizer-ts)

- Subject: field
- Concern: normalizer
- Layer: processing
- 56 lines of code
- 14 definitions
- 7 call edges

[grammar.normalizer.ts](#file-context-core-normalizers-grammar-normalizer-ts)

- Subject: grammar
- Concern: normalizer
- Layer: processing
- 92 lines of code
- 11 definitions
- 31 call edges

[layer.normalizer.ts](#file-context-core-normalizers-layer-normalizer-ts)

- Subject: layer
- Concern: normalizer
- Layer: processing
- 34 lines of code
- 14 definitions
- 3 call edges

[lexicon.normalizer.ts](#file-context-core-normalizers-lexicon-normalizer-ts)

- Subject: lexicon
- Concern: normalizer
- Layer: processing
- 50 lines of code
- 10 definitions
- 11 call edges

[reason.normalizer.ts](#file-context-core-normalizers-reason-normalizer-ts)

- Subject: reason
- Concern: normalizer
- Layer: processing
- 185 lines of code
- 27 definitions
- 84 call edges

[reason.surface.normalizer.ts](#file-context-core-normalizers-reason-surface-normalizer-ts)

- Subject: reason
- Concern: normalizer
- Variant: surface
- Layer: processing
- 73 lines of code
- 8 definitions
- 31 call edges

[vocabulary.normalizer.ts](#file-context-core-normalizers-vocabulary-normalizer-ts)

- Subject: vocabulary
- Concern: normalizer
- Layer: processing
- 8 lines of code
- 2 definitions
- 0 call edges

[root](#folder-context) [core](#folder-context-core) [normalizers](#folder-context-core-normalizers)

## algorithm.normalizer.ts

- Subject: algorithm
- Concern: normalizer
- Layer: processing

### Stats

Files 1

Lines of code 91

Blank lines 8

Bytes 3996

Definitions 19

Exported 6

Callable 6

Call edges 20

isolated flow 13

relay flow 3

entry flow 2

leaf flow 1

Findings no anomalies

baseContract:36
**relay** · `in 1` · `out 8`
calls: [slugify](37-Anatomy.GovLab-Context#file-context-core-converters-identifier-converter-ts), [asProductions](37-Anatomy.GovLab-Context#file-context-core-normalizers-algorithm-normalizer-ts), [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asStringArray](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asStringArray](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asStringArray](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts)
called by: [normalizeContract](37-Anatomy.GovLab-Context#file-context-core-normalizers-algorithm-normalizer-ts)

typedFieldsOf:53
**relay** · `in 1` · `out 4`
calls: [optionalString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [optionalString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [optionalString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [optionalString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts)
called by: [normalizeContract](37-Anatomy.GovLab-Context#file-context-core-normalizers-algorithm-normalizer-ts)

asProductions:19
**relay** · `in 1` · `out 2`
calls: [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts)
called by: [baseContract](37-Anatomy.GovLab-Context#file-context-core-normalizers-algorithm-normalizer-ts)

listFieldsOf:62
**leaf** · `in 1` · `out 0`
calls: none
called by: [normalizeContract](37-Anatomy.GovLab-Context#file-context-core-normalizers-algorithm-normalizer-ts)

normalizeContract:77
**entry** · `in 0` · `out 4`
calls: [baseContract](37-Anatomy.GovLab-Context#file-context-core-normalizers-algorithm-normalizer-ts), [listFieldsOf](37-Anatomy.GovLab-Context#file-context-core-normalizers-algorithm-normalizer-ts), [typedFieldsOf](37-Anatomy.GovLab-Context#file-context-core-normalizers-algorithm-normalizer-ts), [refuseRecord](37-Anatomy.GovLab-Context#file-context-core-validators-field-validator-ts)
called by: none

asDerivationMap:25
**entry** · `in 0` · `out 2`
calls: [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts)
called by: none

BaseContract:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TypedFields:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ListFields:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

grounds:63
**isolated** · `in 0` · `out 0`
calls: none
called by: none

derivationMap:64
**isolated** · `in 0` · `out 0`
calls: none
called by: none

distinctFrom:65
**isolated** · `in 0` · `out 0`
calls: none
called by: none

canon:66
**isolated** · `in 0` · `out 0`
calls: none
called by: none

aliases:67
**isolated** · `in 0` · `out 0`
calls: none
called by: none

title:84
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tier:85
**isolated** · `in 0` · `out 0`
calls: none
called by: none

check:86
**isolated** · `in 0` · `out 0`
calls: none
called by: none

principleRef:87
**isolated** · `in 0` · `out 0`
calls: none
called by: none

exemplar:88
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 331 steps

### Syntax kinds

identifier 144

string 53

string_fragment 53

call_expression 38

arguments 38

object 24

property_identifier 23

subscript_expression 22

### Once only

program 1

export_statement 1

null 1

expression_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.308801f3123a2552b37508c109372004548d0834168d1b34e0bbd9ad6bf2b094.generated.txt)

[root](#folder-context) [core](#folder-context-core) [normalizers](#folder-context-core-normalizers)

## architecture.normalizer.ts

- Subject: architecture
- Concern: normalizer
- Layer: processing

### Stats

Files 1

Lines of code 52

Blank lines 1

Bytes 2714

Definitions 10

Exported 10

Callable 1

Call edges 18

isolated flow 9

entry flow 1

Findings no anomalies

normalizePrinciple:11
**entry** · `in 0` · `out 18`
calls: [severityOf](37-Anatomy.GovLab-Context#file-context-configuration-strings-architecture-strings-ts), [slugify](37-Anatomy.GovLab-Context#file-context-core-converters-identifier-converter-ts), [asClosed](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asStringArray](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asStringArray](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asStringArray](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asStringArray](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asStringArray](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asStringArray](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asStringArray](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asStringArray](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asStringArray](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asStringArray](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asStringArray](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [refuseRecord](37-Anatomy.GovLab-Context#file-context-core-validators-field-validator-ts)
called by: none

name:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

exemplar:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

mandatoryFor:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

check:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

canon:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

distinctFrom:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

expressedBy:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

formedBy:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

violatedBy:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 209 steps

### Syntax kinds

identifier 100

string 33

string_fragment 33

call_expression 28

arguments 28

subscript_expression 24

property_identifier 21

object 17

### Once only

program 1

export_statement 1

function_expression 1

formal_parameters 1

generic_type 1

type_arguments 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.04266c026a2c21f131e8701d7e5e26ac6cd67353fd2630f2ab8cb9162eec5f54.generated.txt)

[root](#folder-context) [core](#folder-context-core) [normalizers](#folder-context-core-normalizers)

## field.normalizer.ts

- Subject: field
- Concern: normalizer
- Layer: processing

### Stats

Files 1

Lines of code 56

Blank lines 8

Bytes 2415

Definitions 14

Exported 14

Callable 8

Call edges 7

isolated flow 6

leaf flow 4

entry flow 2

relay flow 2

Findings no anomalies

asString:6
**leaf** · `in 96` · `out 0`
calls: none
called by: [asDerivationMap](37-Anatomy.GovLab-Context#file-context-core-normalizers-algorithm-normalizer-ts), [asDerivationMap](37-Anatomy.GovLab-Context#file-context-core-normalizers-algorithm-normalizer-ts), [asProductions](37-Anatomy.GovLab-Context#file-context-core-normalizers-algorithm-normalizer-ts), [asProductions](37-Anatomy.GovLab-Context#file-context-core-normalizers-algorithm-normalizer-ts), [baseContract](37-Anatomy.GovLab-Context#file-context-core-normalizers-algorithm-normalizer-ts), [baseContract](37-Anatomy.GovLab-Context#file-context-core-normalizers-algorithm-normalizer-ts), [baseContract](37-Anatomy.GovLab-Context#file-context-core-normalizers-algorithm-normalizer-ts), [normalizePrinciple](37-Anatomy.GovLab-Context#file-context-core-normalizers-architecture-normalizer-ts), [normalizePrinciple](37-Anatomy.GovLab-Context#file-context-core-normalizers-architecture-normalizer-ts), [normalizePrinciple](37-Anatomy.GovLab-Context#file-context-core-normalizers-architecture-normalizer-ts), [asDistinctFrom](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asDistinctFrom](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asExemplar](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [normalizeDocumentType](37-Anatomy.GovLab-Context#file-context-core-normalizers-grammar-normalizer-ts), [normalizeDocumentType](37-Anatomy.GovLab-Context#file-context-core-normalizers-grammar-normalizer-ts), [normalizeDocumentType](37-Anatomy.GovLab-Context#file-context-core-normalizers-grammar-normalizer-ts), [normalizeKeyword](37-Anatomy.GovLab-Context#file-context-core-normalizers-grammar-normalizer-ts), [normalizeProduction](37-Anatomy.GovLab-Context#file-context-core-normalizers-grammar-normalizer-ts), [normalizeProduction](37-Anatomy.GovLab-Context#file-context-core-normalizers-grammar-normalizer-ts), [normalizeProduction](37-Anatomy.GovLab-Context#file-context-core-normalizers-grammar-normalizer-ts), [normalizeRole](37-Anatomy.GovLab-Context#file-context-core-normalizers-grammar-normalizer-ts), [normalizeRole](37-Anatomy.GovLab-Context#file-context-core-normalizers-grammar-normalizer-ts), [normalizeRole](37-Anatomy.GovLab-Context#file-context-core-normalizers-grammar-normalizer-ts), [normalizeSlot](37-Anatomy.GovLab-Context#file-context-core-normalizers-grammar-normalizer-ts), [normalizeSlot](37-Anatomy.GovLab-Context#file-context-core-normalizers-grammar-normalizer-ts), [normalizeSlot](37-Anatomy.GovLab-Context#file-context-core-normalizers-grammar-normalizer-ts), [normalizeTemplate](37-Anatomy.GovLab-Context#file-context-core-normalizers-grammar-normalizer-ts), [normalizeTemplate](37-Anatomy.GovLab-Context#file-context-core-normalizers-grammar-normalizer-ts), [normalizeTemplate](37-Anatomy.GovLab-Context#file-context-core-normalizers-grammar-normalizer-ts), [termNormalizer](37-Anatomy.GovLab-Context#file-context-core-normalizers-lexicon-normalizer-ts), [termNormalizer](37-Anatomy.GovLab-Context#file-context-core-normalizers-lexicon-normalizer-ts), [termNormalizer](37-Anatomy.GovLab-Context#file-context-core-normalizers-lexicon-normalizer-ts), [normalizeAxis](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [normalizeAxis](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [normalizeAxis](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [normalizeAxis](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [normalizeAxis](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [normalizeDerivationLoop](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [normalizeDimension](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [normalizeDimension](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [normalizeDimension](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [normalizeEdge](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [normalizeLayer](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [normalizeLayer](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [normalizeLayer](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [normalizeLens](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [normalizeLens](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [normalizeLens](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [normalizeLens](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [normalizeMathDomain](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [normalizeMathDomain](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [normalizeMathDomain](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [normalizeMathType](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [normalizeMathType](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [normalizeMathType](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [normalizeMathType](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [normalizeMode](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [normalizeMode](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [normalizeNode](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [normalizeNode](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [normalizeNode](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [normalizeNode](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [normalizePatternType](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [normalizePatternType](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [normalizeRecursion](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [normalizeRecursion](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [normalizeRepresentation](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [normalizeRepresentation](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [normalizeStage](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [normalizeStage](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [normalizeSubstrateNode](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [normalizeSubstrateNode](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [normalizeSubstrateNode](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [normalizeSubstrateNode](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [normalizeTransition](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [normalizeTransition](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [normalizeTransition](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [normalizeUniversalAxis](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [normalizeUniversalAxis](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [normalizeFailureShape](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-surface-normalizer-ts), [normalizeFailureShape](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-surface-normalizer-ts), [normalizeFailureShape](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-surface-normalizer-ts), [normalizeFailureShape](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-surface-normalizer-ts), [normalizeFailureShape](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-surface-normalizer-ts), [normalizeInvariant](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-surface-normalizer-ts), [normalizeInvariant](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-surface-normalizer-ts), [normalizeInvariant](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-surface-normalizer-ts), [normalizePredicate](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-surface-normalizer-ts), [normalizeTechnique](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-surface-normalizer-ts), [normalizeTechnique](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-surface-normalizer-ts), [normalizeTechnique](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-surface-normalizer-ts), [normalizeTechnique](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-surface-normalizer-ts), [normalizeTestSurface](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-surface-normalizer-ts), [normalizeTestSurface](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-surface-normalizer-ts), [normalizeTestSurface](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-surface-normalizer-ts), [normalizeTestSurface](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-surface-normalizer-ts)

asStringArray:10
**leaf** · `in 33` · `out 0`
calls: none
called by: [baseContract](37-Anatomy.GovLab-Context#file-context-core-normalizers-algorithm-normalizer-ts), [baseContract](37-Anatomy.GovLab-Context#file-context-core-normalizers-algorithm-normalizer-ts), [baseContract](37-Anatomy.GovLab-Context#file-context-core-normalizers-algorithm-normalizer-ts), [normalizePrinciple](37-Anatomy.GovLab-Context#file-context-core-normalizers-architecture-normalizer-ts), [normalizePrinciple](37-Anatomy.GovLab-Context#file-context-core-normalizers-architecture-normalizer-ts), [normalizePrinciple](37-Anatomy.GovLab-Context#file-context-core-normalizers-architecture-normalizer-ts), [normalizePrinciple](37-Anatomy.GovLab-Context#file-context-core-normalizers-architecture-normalizer-ts), [normalizePrinciple](37-Anatomy.GovLab-Context#file-context-core-normalizers-architecture-normalizer-ts), [normalizePrinciple](37-Anatomy.GovLab-Context#file-context-core-normalizers-architecture-normalizer-ts), [normalizePrinciple](37-Anatomy.GovLab-Context#file-context-core-normalizers-architecture-normalizer-ts), [normalizePrinciple](37-Anatomy.GovLab-Context#file-context-core-normalizers-architecture-normalizer-ts), [normalizePrinciple](37-Anatomy.GovLab-Context#file-context-core-normalizers-architecture-normalizer-ts), [normalizePrinciple](37-Anatomy.GovLab-Context#file-context-core-normalizers-architecture-normalizer-ts), [normalizePrinciple](37-Anatomy.GovLab-Context#file-context-core-normalizers-architecture-normalizer-ts), [asClosedArray](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [normalizeDocumentType](37-Anatomy.GovLab-Context#file-context-core-normalizers-grammar-normalizer-ts), [normalizeTemplate](37-Anatomy.GovLab-Context#file-context-core-normalizers-grammar-normalizer-ts), [enforcedByOf](37-Anatomy.GovLab-Context#file-context-core-normalizers-lexicon-normalizer-ts), [termNormalizer](37-Anatomy.GovLab-Context#file-context-core-normalizers-lexicon-normalizer-ts), [termNormalizer](37-Anatomy.GovLab-Context#file-context-core-normalizers-lexicon-normalizer-ts), [normalizeDimension](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [normalizeLens](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [normalizeLens](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [normalizeMaps](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [normalizeMaps](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [normalizeMathType](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [normalizeSubstrate](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [normalizeUniversalAxis](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [stringListMap](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [normalizeFailureShape](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-surface-normalizer-ts), [normalizeFailureShape](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-surface-normalizer-ts), [normalizeTestSurface](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-surface-normalizer-ts), [normalizeTestSurface](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-surface-normalizer-ts)

optionalString:58
**leaf** · `in 21` · `out 0`
calls: none
called by: [typedFieldsOf](37-Anatomy.GovLab-Context#file-context-core-normalizers-algorithm-normalizer-ts), [typedFieldsOf](37-Anatomy.GovLab-Context#file-context-core-normalizers-algorithm-normalizer-ts), [typedFieldsOf](37-Anatomy.GovLab-Context#file-context-core-normalizers-algorithm-normalizer-ts), [typedFieldsOf](37-Anatomy.GovLab-Context#file-context-core-normalizers-algorithm-normalizer-ts), [normalizeDocumentType](37-Anatomy.GovLab-Context#file-context-core-normalizers-grammar-normalizer-ts), [normalizeDocumentType](37-Anatomy.GovLab-Context#file-context-core-normalizers-grammar-normalizer-ts), [normalizeEdge](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [normalizeEdge](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [normalizeLens](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [normalizeMode](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [normalizeNode](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [normalizeNode](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [normalizeNode](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [normalizeNode](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [normalizeNode](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [normalizePatternType](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [normalizeRepresentation](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [normalizeTransition](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [normalizeTransition](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [normalizeTransition](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [normalizeTechnique](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-surface-normalizer-ts)

optionalStrings:50
**leaf** · `in 12` · `out 0`
calls: none
called by: [normalizeDocumentType](37-Anatomy.GovLab-Context#file-context-core-normalizers-grammar-normalizer-ts), [normalizeDocumentType](37-Anatomy.GovLab-Context#file-context-core-normalizers-grammar-normalizer-ts), [normalizeKeyword](37-Anatomy.GovLab-Context#file-context-core-normalizers-grammar-normalizer-ts), [normalizeProduction](37-Anatomy.GovLab-Context#file-context-core-normalizers-grammar-normalizer-ts), [normalizeProduction](37-Anatomy.GovLab-Context#file-context-core-normalizers-grammar-normalizer-ts), [normalizeRole](37-Anatomy.GovLab-Context#file-context-core-normalizers-grammar-normalizer-ts), [normalizeTemplate](37-Anatomy.GovLab-Context#file-context-core-normalizers-grammar-normalizer-ts), [aliased](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [normalizeLens](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [normalizeLens](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [normalizeEvidence](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-surface-normalizer-ts), [normalizePredicate](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-surface-normalizer-ts)

asClosed:14
**relay** · `in 5` · `out 1`
calls: [outsideVocabulary](37-Anatomy.GovLab-Context#file-context-configuration-strings-field-strings-ts)
called by: [normalizePrinciple](37-Anatomy.GovLab-Context#file-context-core-normalizers-architecture-normalizer-ts), [asClosedArray](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [shapeOf](37-Anatomy.GovLab-Context#file-context-core-normalizers-lexicon-normalizer-ts), [normalizeEvidence](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-surface-normalizer-ts), [normalizePredicate](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-surface-normalizer-ts)

asClosedArray:23
**relay** · `in 1` · `out 2`
calls: [asClosed](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asStringArray](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts)
called by: [normalizeTestSurface](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-surface-normalizer-ts)

asDistinctFrom:31
**entry** · `in 0` · `out 2`
calls: [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts)
called by: none

asExemplar:37
**entry** · `in 0` · `out 2`
calls: [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [isObject](37-Anatomy.GovLab-Context#file-context-core-predicates-record-predicate-ts)
called by: none

text:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

found:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

before:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

after:42
**isolated** · `in 0` · `out 0`
calls: none
called by: none

medium:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

value:62
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 245 steps

### Syntax kinds

identifier 107

type_annotation 23

predefined_type 23

arguments 21

call_expression 20

required_parameter 18

string 15

lexical_declaration 15

### Once only

program 1

type_predicate_annotation 1

type_predicate 1

undefined 1

throw_statement 1

new_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.925afe654c830f08666d012c24bf493b90d678f06153cd47b7727791d0221135.generated.txt)

[root](#folder-context) [core](#folder-context-core) [normalizers](#folder-context-core-normalizers)

## grammar.normalizer.ts

- Subject: grammar
- Concern: normalizer
- Layer: processing

### Stats

Files 1

Lines of code 92

Blank lines 7

Bytes 3595

Definitions 11

Exported 8

Callable 7

Call edges 31

entry flow 6

isolated flow 4

relay flow 1

Findings no anomalies

normalizeRole:22
**relay** · `in 1` · `out 4`
calls: [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [optionalStrings](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts)
called by: [normalizeKeyword](37-Anatomy.GovLab-Context#file-context-core-normalizers-grammar-normalizer-ts)

normalizeDocumentType:42
**entry** · `in 0` · `out 8`
calls: [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asStringArray](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [optionalString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [optionalString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [optionalStrings](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [optionalStrings](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts)
called by: none

normalizeProduction:55
**entry** · `in 0` · `out 5`
calls: [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [optionalStrings](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [optionalStrings](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts)
called by: none

normalizeTemplate:76
**entry** · `in 0` · `out 5`
calls: [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asStringArray](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [optionalStrings](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts)
called by: none

normalizeKeyword:31
**entry** · `in 0` · `out 3`
calls: [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [optionalStrings](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [normalizeRole](37-Anatomy.GovLab-Context#file-context-core-normalizers-grammar-normalizer-ts)
called by: none

normalizeSlot:65
**entry** · `in 0` · `out 3`
calls: [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts)
called by: none

refused:87
**entry** · `in 0` · `out 3`
calls: [undeclaredPagKind](37-Anatomy.GovLab-Context#file-context-configuration-strings-grammar-strings-ts), [normalize](37-Anatomy.GovLab-Context#file-context-core-loaders-lexicon-loader-ts), [refuseRecord](37-Anatomy.GovLab-Context#file-context-core-validators-field-validator-ts)
called by: none

distinctFrom:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

further:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

choices:66
**isolated** · `in 0` · `out 0`
calls: none
called by: none

schema:92
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 304 steps

### Syntax kinds

identifier 137

string 43

string_fragment 43

arguments 42

call_expression 41

property_identifier 32

subscript_expression 27

pair 22

### Once only

program 1

shorthand_property_identifier 1

true 1

type_parameters 1

type_parameter 1

arrow_function 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.2ebddc8554f525af79dcf595f04f6c02c50961bdecb220a3c77a8ad2c5910de4.generated.txt)

[root](#folder-context) [core](#folder-context-core) [normalizers](#folder-context-core-normalizers)

## layer.normalizer.ts

- Subject: layer
- Concern: normalizer
- Layer: processing

### Stats

Files 1

Lines of code 34

Blank lines 3

Bytes 1623

Definitions 14

Exported 14

Callable 3

Call edges 3

isolated flow 11

entry flow 3

Findings no anomalies

asLayerEdge:7
**entry** · `in 0` · `out 1`
calls: [isObject](37-Anatomy.GovLab-Context#file-context-core-predicates-record-predicate-ts)
called by: none

asLayerMembership:17
**entry** · `in 0` · `out 1`
calls: [isObject](37-Anatomy.GovLab-Context#file-context-core-predicates-record-predicate-ts)
called by: none

asTensionResolution:26
**entry** · `in 0` · `out 1`
calls: [isObject](37-Anatomy.GovLab-Context#file-context-core-predicates-record-predicate-ts)
called by: none

from:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

to:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

kind:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

key:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

layer:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

a:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

b:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

mechanism:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rule:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

scopeA:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

scopeB:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 159 steps

### Syntax kinds

identifier 73

string 16

string_fragment 16

call_expression 16

arguments 16

lexical_declaration 14

variable_declarator 14

subscript_expression 11

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.ff40b133f5aad86fc76e7b14a3e94a366bf6d346361515b4985fc30adcfd1c80.generated.txt)

[root](#folder-context) [core](#folder-context-core) [normalizers](#folder-context-core-normalizers)

## lexicon.normalizer.ts

- Subject: lexicon
- Concern: normalizer
- Layer: processing

### Stats

Files 1

Lines of code 50

Blank lines 3

Bytes 2561

Definitions 10

Exported 7

Callable 3

Call edges 11

isolated flow 7

entry flow 2

relay flow 1

Findings no anomalies

enforcedByOf:17
**relay** · `in 1` · `out 1`
calls: [asStringArray](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts)
called by: [termNormalizer](37-Anatomy.GovLab-Context#file-context-core-normalizers-lexicon-normalizer-ts)

termNormalizer:28
**entry** · `in 0` · `out 8`
calls: [slugify](37-Anatomy.GovLab-Context#file-context-core-converters-identifier-converter-ts), [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asStringArray](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asStringArray](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [enforcedByOf](37-Anatomy.GovLab-Context#file-context-core-normalizers-lexicon-normalizer-ts), [refuseRecord](37-Anatomy.GovLab-Context#file-context-core-validators-field-validator-ts)
called by: none

shapeOf:22
**entry** · `in 0` · `out 2`
calls: [exampleShapeOf](37-Anatomy.GovLab-Context#file-context-configuration-strings-lexicon-strings-ts), [asClosed](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts)
called by: none

own:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

name:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

check:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

distinctFrom:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

exampleShape:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

example:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

exemplar:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 207 steps

### Syntax kinds

identifier 100

import_specifier 20

string 20

string_fragment 20

call_expression 20

arguments 20

subscript_expression 14

object 11

### Once only

program 1

array_type 1

undefined 1

export_statement 1

arrow_function 1

expression_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.9d1d54afa13676127047422d1e5481370f39e6d92faf772095d5872380d0aee9.generated.txt)

[root](#folder-context) [core](#folder-context-core) [normalizers](#folder-context-core-normalizers)

## reason.normalizer.ts

- Subject: reason
- Concern: normalizer
- Layer: processing

### Stats

Files 1

Lines of code 185

Blank lines 23

Bytes 8008

Definitions 27

Exported 21

Callable 23

Call edges 84

entry flow 17

relay flow 6

isolated flow 3

leaf flow 1

Findings no anomalies

normalizeRecursion:97
**relay** · `in 2` · `out 2`
calls: [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts)
called by: [normalizeModel](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [normalizeSubstrate](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts)

stringListMap:196
**relay** · `in 2` · `out 1`
calls: [asStringArray](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts)
called by: [normalizeMaps](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [normalizeMaps](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts)

normalizeMaps:201
**relay** · `in 1` · `out 4`
calls: [asStringArray](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asStringArray](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [stringListMap](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [stringListMap](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts)
called by: [loadBundledData](37-Anatomy.GovLab-Context#file-context-core-loaders-reason-loader-ts)

refused:31
**relay** · `in 1` · `out 3`
calls: [normalize](37-Anatomy.GovLab-Context#file-context-core-loaders-lexicon-loader-ts), [schemaOf](37-Anatomy.GovLab-Context#file-context-core-selectors-reason-selector-ts), [refuseRecord](37-Anatomy.GovLab-Context#file-context-core-validators-field-validator-ts)
called by: [normalizeDerivationLoop](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts)

normalizeSubstrate:174
**relay** · `in 1` · `out 3`
calls: [asStringArray](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [aliased](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [normalizeRecursion](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts)
called by: [loadBundledData](37-Anatomy.GovLab-Context#file-context-core-loaders-reason-loader-ts)

aliased:41
**relay** · `in 1` · `out 2`
calls: [optionalStrings](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [checked](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts)
called by: [normalizeSubstrate](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts)

checked:45
**leaf** · `in 1` · `out 0`
calls: none
called by: [aliased](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts)

normalizeNode:74
**entry** · `in 0` · `out 9`
calls: [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [optionalString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [optionalString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [optionalString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [optionalString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [optionalString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts)
called by: none

normalizeLens:130
**entry** · `in 0` · `out 9`
calls: [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asStringArray](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asStringArray](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [optionalString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [optionalStrings](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [optionalStrings](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts)
called by: none

normalizeTransition:106
**entry** · `in 0` · `out 6`
calls: [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [optionalString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [optionalString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [optionalString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts)
called by: none

normalizeMathType:53
**entry** · `in 0` · `out 5`
calls: [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asStringArray](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts)
called by: none

normalizeAxis:63
**entry** · `in 0` · `out 5`
calls: [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts)
called by: none

normalizeSubstrateNode:88
**entry** · `in 0` · `out 4`
calls: [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts)
called by: none

normalizeDimension:121
**entry** · `in 0` · `out 4`
calls: [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asStringArray](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts)
called by: none

normalizeLayer:49
**entry** · `in 0` · `out 3`
calls: [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts)
called by: none

normalizeEdge:117
**entry** · `in 0` · `out 3`
calls: [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [optionalString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [optionalString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts)
called by: none

normalizeMode:144
**entry** · `in 0` · `out 3`
calls: [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [optionalString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts)
called by: none

normalizeRepresentation:148
**entry** · `in 0` · `out 3`
calls: [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [optionalString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts)
called by: none

normalizeMathDomain:152
**entry** · `in 0` · `out 3`
calls: [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts)
called by: none

normalizePatternType:156
**entry** · `in 0` · `out 3`
calls: [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [optionalString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts)
called by: none

normalizeUniversalAxis:170
**entry** · `in 0` · `out 3`
calls: [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asStringArray](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts)
called by: none

normalizeStage:102
**entry** · `in 0` · `out 2`
calls: [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts)
called by: none

normalizeModel:160
**entry** · `in 0` · `out 2`
calls: [normalizeRecursion](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [isObject](37-Anatomy.GovLab-Context#file-context-core-predicates-record-predicate-ts)
called by: none

normalizeDerivationLoop:184
**entry** · `in 0` · `out 2`
calls: [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [refused](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts)
called by: none

base:161
**isolated** · `in 0` · `out 0`
calls: none
called by: none

raw:197
**isolated** · `in 0` · `out 0`
calls: none
called by: none

foundations:202
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 739 steps

### Syntax kinds

identifier 322

call_expression 104

arguments 104

string 99

string_fragment 99

property_identifier 81

subscript_expression 74

pair 68

### Once only

program 1

expression_statement 1

constraint 1

object_type 1

property_signature 1

binary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.cd8f4a37b3ea2cc0a71f23f72291244e74de5c14d7d36c887ed57e27984bd6f2.generated.txt)

[root](#folder-context) [core](#folder-context-core) [normalizers](#folder-context-core-normalizers)

## reason.surface.normalizer.ts

- Subject: reason
- Concern: normalizer
- Variant: surface
- Layer: processing

### Stats

Files 1

Lines of code 73

Blank lines 6

Bytes 2964

Definitions 8

Exported 5

Callable 6

Call edges 31

entry flow 4

isolated flow 2

relay flow 2

Findings no anomalies

normalizePredicate:21
**relay** · `in 1` · `out 4`
calls: [predicateTypeOf](37-Anatomy.GovLab-Context#file-context-configuration-strings-reason-strings-ts), [asClosed](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [optionalStrings](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts)
called by: [normalizeTestSurface](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-surface-normalizer-ts)

normalizeEvidence:30
**relay** · `in 1` · `out 3`
calls: [evidenceSourceOf](37-Anatomy.GovLab-Context#file-context-configuration-strings-reason-strings-ts), [asClosed](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [optionalStrings](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts)
called by: [normalizeTestSurface](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-surface-normalizer-ts)

normalizeTestSurface:39
**entry** · `in 0` · `out 9`
calls: [asClosedArray](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asStringArray](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asStringArray](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [normalizeEvidence](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-surface-normalizer-ts), [normalizePredicate](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-surface-normalizer-ts)
called by: none

normalizeFailureShape:69
**entry** · `in 0` · `out 7`
calls: [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asStringArray](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asStringArray](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts)
called by: none

normalizeTechnique:55
**entry** · `in 0` · `out 5`
calls: [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [optionalString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts)
called by: none

normalizeInvariant:65
**entry** · `in 0` · `out 3`
calls: [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asString](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts)
called by: none

raw:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

id:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 252 steps

### Syntax kinds

identifier 120

string 36

string_fragment 36

call_expression 35

arguments 35

subscript_expression 28

pair 27

property_identifier 27

### Once only

program 1

binary_expression 1

true 1

shorthand_property_identifier 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.d74c7d05a2711564221586d16328c0e6f2b156140b56d9d66008a6bb2fadedd9.generated.txt)

[root](#folder-context) [core](#folder-context-core) [normalizers](#folder-context-core-normalizers)

## vocabulary.normalizer.ts

- Subject: vocabulary
- Concern: normalizer
- Layer: processing

### Stats

Files 1

Lines of code 8

Blank lines 1

Bytes 427

Definitions 2

Exported 2

Callable 1

Call edges 0

isolated flow 2

Findings no anomalies

canonicalForceOf:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

folded:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 41 steps

### Syntax kinds

identifier 19

call_expression 4

member_expression 4

property_identifier 4

arguments 4

import_specifier 3

string 2

lexical_declaration 2

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

string_fragment 1

export_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.43cd2a93277cea4f4559f41cb8a610564ac8d480a51f95e9b94de7cf1ebbea26.generated.txt)

[root](#folder-context) [core](#folder-context-core)

## observers

A **concern** on the **application** layer holding **1** file, **132** lines of code, **30** definitions and **5** call edges.

### Stats

Files 1

Lines of code 132

Blank lines 16

Bytes 5412

Definitions 30

Exported 24

Callable 14

Call edges 5

isolated flow 24

entry flow 3

relay flow 2

leaf flow 1

Findings no anomalies

the folder's walk 529 steps

### Files

[record.observer.ts](#file-context-core-observers-record-observer-ts)

- Subject: record
- Concern: observer
- Layer: application
- 132 lines of code
- 30 definitions
- 5 call edges

[root](#folder-context) [core](#folder-context-core) [observers](#folder-context-core-observers)

## record.observer.ts

- Subject: record
- Concern: observer
- Layer: application

### Stats

Files 1

Lines of code 132

Blank lines 16

Bytes 5412

Definitions 30

Exported 24

Callable 14

Call edges 5

isolated flow 24

entry flow 3

relay flow 2

leaf flow 1

Findings no anomalies

childrenOf:13
**relay** · `in 1` · `out 1`
calls: [isPlainRecord](37-Anatomy.GovLab-Context#file-context-core-predicates-record-predicate-ts)
called by: [pathsUnder](37-Anatomy.GovLab-Context#file-context-core-observers-record-observer-ts)

pathsUnder:21
**relay** · `in 1` · `out 1`
calls: [childrenOf](37-Anatomy.GovLab-Context#file-context-core-observers-record-observer-ts)
called by: [presentPaths](37-Anatomy.GovLab-Context#file-context-core-observers-record-observer-ts)

labelOf:32
**leaf** · `in 1` · `out 0`
calls: none
called by: [reject](37-Anatomy.GovLab-Context#file-context-core-observers-record-observer-ts)

presentPaths:28
**entry** · `in 0` · `out 1`
calls: [pathsUnder](37-Anatomy.GovLab-Context#file-context-core-observers-record-observer-ts)
called by: none

records:80
**entry** · `in 0` · `out 1`
calls: [isPlainRecord](37-Anatomy.GovLab-Context#file-context-core-predicates-record-predicate-ts)
called by: none

reject:91
**entry** · `in 0` · `out 1`
calls: [labelOf](37-Anatomy.GovLab-Context#file-context-core-observers-record-observer-ts)
called by: none

elements:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

isUnread:42
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ReadAudit:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

#collection:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

#tracked:48
**isolated** · `in 0` · `out 0`
calls: none
called by: none

#dropped:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

#origins:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

#attributions:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

constructor:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

attribution:57
**isolated** · `in 0` · `out 0`
calls: none
called by: none

notice:58
**isolated** · `in 0` · `out 0`
calls: none
called by: none

attributions:64
**isolated** · `in 0` · `out 0`
calls: none
called by: none

track:68
**isolated** · `in 0` · `out 0`
calls: none
called by: none

entry:70
**isolated** · `in 0` · `out 0`
calls: none
called by: none

items:81
**isolated** · `in 0` · `out 0`
calls: none
called by: none

raw:92
**isolated** · `in 0` · `out 0`
calls: none
called by: none

unread:97
**isolated** · `in 0` · `out 0`
calls: none
called by: none

#release:110
**isolated** · `in 0` · `out 0`
calls: none
called by: none

origin:111
**isolated** · `in 0` · `out 0`
calls: none
called by: none

#drop:119
**isolated** · `in 0` · `out 0`
calls: none
called by: none

#wrap:123
**isolated** · `in 0` · `out 0`
calls: none
called by: none

proxy:124
**isolated** · `in 0` · `out 0`
calls: none
called by: none

path:129
**isolated** · `in 0` · `out 0`
calls: none
called by: none

value:131
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 529 steps

### Syntax kinds

identifier 203

predefined_type 55

member_expression 54

property_identifier 53

arguments 51

type_annotation 46

call_expression 45

required_parameter 36

### Once only

program 1

tuple_type 1

for_in_statement 1

export_statement 1

class_declaration 1

class_body 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.e77d4bd4d079989ad10b52bdecba887ff3026e16c1f204d880769981e1df24e5.generated.txt)

[root](#folder-context) [core](#folder-context-core)

## parsers

A **concern** on the **processing** layer holding **5** files, **543** lines of code, **124** definitions and **26** call edges.

### Stats

Files 5

Lines of code 543

Blank lines 54

Bytes 21747

Definitions 124

Exported 43

Callable 46

Call edges 26

isolated flow 95

leaf flow 13

entry flow 9

relay flow 7

Findings no anomalies

the folder's walk 2199 steps

### Files

[check.parser.ts](#file-context-core-parsers-check-parser-ts)

- Subject: check
- Concern: parser
- Layer: processing
- 167 lines of code
- 40 definitions
- 12 call edges

[document.parser.ts](#file-context-core-parsers-document-parser-ts)

- Subject: document
- Concern: parser
- Layer: processing
- 193 lines of code
- 35 definitions
- 4 call edges

[invariant.parser.ts](#file-context-core-parsers-invariant-parser-ts)

- Subject: invariant
- Concern: parser
- Layer: processing
- 37 lines of code
- 11 definitions
- 4 call edges

[metadata.parser.ts](#file-context-core-parsers-metadata-parser-ts)

- Subject: metadata
- Concern: parser
- Layer: processing
- 27 lines of code
- 11 definitions
- 0 call edges

[node.parser.ts](#file-context-core-parsers-node-parser-ts)

- Subject: node
- Concern: parser
- Layer: processing
- 119 lines of code
- 27 definitions
- 6 call edges

[root](#folder-context) [core](#folder-context-core) [parsers](#folder-context-core-parsers)

## check.parser.ts

- Subject: check
- Concern: parser
- Layer: processing

### Stats

Files 1

Lines of code 167

Blank lines 17

Bytes 6934

Definitions 40

Exported 14

Callable 16

Call edges 12

isolated flow 27

leaf flow 6

relay flow 4

entry flow 3

Findings no anomalies

withResultArms:145
**leaf** · `in 2` · `out 0`
calls: none
called by: [clauseOf](37-Anatomy.GovLab-Context#file-context-core-parsers-check-parser-ts), [parseResult](37-Anatomy.GovLab-Context#file-context-core-parsers-check-parser-ts)

parseCheck:85
**relay** · `in 1` · `out 3`
calls: [evidenceOf](37-Anatomy.GovLab-Context#file-context-core-parsers-check-parser-ts), [firstMarkerAt](37-Anatomy.GovLab-Context#file-context-core-parsers-check-parser-ts), [populationOf](37-Anatomy.GovLab-Context#file-context-core-parsers-check-parser-ts)
called by: [stepGate](37-Anatomy.GovLab-Context#file-context-core-parsers-check-parser-ts)

evidenceOf:77
**relay** · `in 1` · `out 1`
calls: [stripTrailingParen](37-Anatomy.GovLab-Context#file-context-core-parsers-check-parser-ts)
called by: [parseCheck](37-Anatomy.GovLab-Context#file-context-core-parsers-check-parser-ts)

failureOf:124
**relay** · `in 1` · `out 1`
calls: [ownerOf](37-Anatomy.GovLab-Context#file-context-core-parsers-check-parser-ts)
called by: [applyArm](37-Anatomy.GovLab-Context#file-context-core-parsers-check-parser-ts)

parseResult:149
**relay** · `in 1` · `out 1`
calls: [withResultArms](37-Anatomy.GovLab-Context#file-context-core-parsers-check-parser-ts)
called by: [clauseOf](37-Anatomy.GovLab-Context#file-context-core-parsers-check-parser-ts)

gateMarkerOf:33
**leaf** · `in 1` · `out 0`
calls: none
called by: [handleHeader](37-Anatomy.GovLab-Context#file-context-core-parsers-document-parser-ts)

populationOf:50
**leaf** · `in 1` · `out 0`
calls: none
called by: [parseCheck](37-Anatomy.GovLab-Context#file-context-core-parsers-check-parser-ts)

stripTrailingParen:67
**leaf** · `in 1` · `out 0`
calls: none
called by: [evidenceOf](37-Anatomy.GovLab-Context#file-context-core-parsers-check-parser-ts)

firstMarkerAt:72
**leaf** · `in 1` · `out 0`
calls: none
called by: [parseCheck](37-Anatomy.GovLab-Context#file-context-core-parsers-check-parser-ts)

ownerOf:98
**leaf** · `in 1` · `out 0`
calls: none
called by: [failureOf](37-Anatomy.GovLab-Context#file-context-core-parsers-check-parser-ts)

clauseOf:153
**entry** · `in 0` · `out 4`
calls: [valueAfter](37-Anatomy.GovLab-Context#file-context-core-converters-text-converter-ts), [valueAfter](37-Anatomy.GovLab-Context#file-context-core-converters-text-converter-ts), [parseResult](37-Anatomy.GovLab-Context#file-context-core-parsers-check-parser-ts), [withResultArms](37-Anatomy.GovLab-Context#file-context-core-parsers-check-parser-ts)
called by: none

applyArm:129
**entry** · `in 0` · `out 1`
calls: [failureOf](37-Anatomy.GovLab-Context#file-context-core-parsers-check-parser-ts)
called by: none

stepGate:169
**entry** · `in 0` · `out 1`
calls: [parseCheck](37-Anatomy.GovLab-Context#file-context-core-parsers-check-parser-ts)
called by: none

PAREN_CLOSE:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lower:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

checkMarkerOf:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

live:42
**isolated** · `in 0` · `out 0`
calls: none
called by: none

afterOver:55
**isolated** · `in 0` · `out 0`
calls: none
called by: none

measured:56
**isolated** · `in 0` · `out 0`
calls: none
called by: none

set:57
**isolated** · `in 0` · `out 0`
calls: none
called by: none

counts:58
**isolated** · `in 0` · `out 0`
calls: none
called by: none

slash:59
**isolated** · `in 0` · `out 0`
calls: none
called by: none

present:73
**isolated** · `in 0` · `out 0`
calls: none
called by: none

end:81
**isolated** · `in 0` · `out 0`
calls: none
called by: none

evidenceAt:87
**isolated** · `in 0` · `out 0`
calls: none
called by: none

over:88
**isolated** · `in 0` · `out 0`
calls: none
called by: none

open:99
**isolated** · `in 0` · `out 0`
calls: none
called by: none

close:103
**isolated** · `in 0` · `out 0`
calls: none
called by: none

firstArrowAt:107
**isolated** · `in 0` · `out 0`
calls: none
called by: none

hits:108
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rest]:111
**isolated** · `in 0` · `out 0`
calls: none
called by: none

targetAfter:115
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rest:119
**isolated** · `in 0` · `out 0`
calls: none
called by: none

arrow:125
**isolated** · `in 0` · `out 0`
calls: none
called by: none

trimmed:130
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pass:134
**isolated** · `in 0` · `out 0`
calls: none
called by: none

unknown:138
**isolated** · `in 0` · `out 0`
calls: none
called by: none

hit:170
**isolated** · `in 0` · `out 0`
calls: none
called by: none

retired:172
**isolated** · `in 0` · `out 0`
calls: none
called by: none

next:180
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 781 steps

### Syntax kinds

identifier 320

property_identifier 126

member_expression 85

call_expression 77

arguments 77

type_annotation 48

lexical_declaration 45

variable_declarator 45

### Once only

program 1

array_type 1

array_pattern 1

rest_pattern 1

as_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.21fe3016f785307865a72148354a7816f8748e8efceb3b78fe7c14c00d46bc6b.generated.txt)

[root](#folder-context) [core](#folder-context-core) [parsers](#folder-context-core-parsers)

## document.parser.ts

- Subject: document
- Concern: parser
- Layer: processing

### Stats

Files 1

Lines of code 193

Blank lines 19

Bytes 7297

Definitions 35

Exported 5

Callable 16

Call edges 4

isolated flow 30

entry flow 4

leaf flow 1

Findings no anomalies

parse:203
**leaf** · `in 1` · `out 0`
calls: none
called by: [assemble](37-Anatomy.GovLab-Context#file-context-core-factories-grammar-factory-ts)

flushInvariant:66
**entry** · `in 0` · `out 1`
calls: [parseInvariant](37-Anatomy.GovLab-Context#file-context-core-parsers-invariant-parser-ts)
called by: none

handleDeclaration:87
**entry** · `in 0` · `out 1`
calls: [parseDeclaration](37-Anatomy.GovLab-Context#file-context-core-parsers-metadata-parser-ts)
called by: none

handleHeader:95
**entry** · `in 0` · `out 1`
calls: [gateMarkerOf](37-Anatomy.GovLab-Context#file-context-core-parsers-check-parser-ts)
called by: none

openHeader:108
**entry** · `in 0` · `out 1`
calls: [nodeOf](37-Anatomy.GovLab-Context#file-context-core-parsers-node-parser-ts)
called by: none

WORD_SEPARATOR:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Mode:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ParseState:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

doc:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

node:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

gate:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

invariant:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

mode:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

inMeta:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

constructor:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

finish:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

consume:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

handlers:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

flushNode:57
**isolated** · `in 0` · `out 0`
calls: none
called by: none

handleMeta:73
**isolated** · `in 0` · `out 0`
calls: none
called by: none

header:99
**isolated** · `in 0` · `out 0`
calls: none
called by: none

handleBareHead:120
**isolated** · `in 0` · `out 0`
calls: none
called by: none

handleReportHead:130
**isolated** · `in 0` · `out 0`
calls: none
called by: none

handleMode:140
**isolated** · `in 0` · `out 0`
calls: none
called by: none

consumeInvariantLine:155
**isolated** · `in 0` · `out 0`
calls: none
called by: none

handleGateLine:166
**isolated** · `in 0` · `out 0`
calls: none
called by: none

marker:167
**isolated** · `in 0` · `out 0`
calls: none
called by: none

step:179
**isolated** · `in 0` · `out 0`
calls: none
called by: none

handleNodeLine:188
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ node }:189
**isolated** · `in 0` · `out 0`
calls: none
called by: none

field:193
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lines:204
**isolated** · `in 0` · `out 0`
calls: none
called by: none

front:205
**isolated** · `in 0` · `out 0`
calls: none
called by: none

state:206
**isolated** · `in 0` · `out 0`
calls: none
called by: none

index:207
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 630 steps

### Syntax kinds

property_identifier 178

identifier 173

member_expression 131

this 70

type_annotation 53

arguments 50

call_expression 49

predefined_type 46

### Once only

program 1

type_alias_declaration 1

class_declaration 1

class_body 1

object_type 1

shorthand_property_identifier 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.52e34dce33f4185a3fba64f9dcf2de9dd9d8268e4f431cfb6bd1c2ba1c5fcaf8.generated.txt)

[root](#folder-context) [core](#folder-context-core) [parsers](#folder-context-core-parsers)

## invariant.parser.ts

- Subject: invariant
- Concern: parser
- Layer: processing

### Stats

Files 1

Lines of code 37

Blank lines 4

Bytes 1608

Definitions 11

Exported 4

Callable 3

Call edges 4

isolated flow 8

leaf flow 2

relay flow 1

Findings no anomalies

clauseOf:12
**leaf** · `in 3` · `out 0`
calls: none
called by: [parseInvariant](37-Anatomy.GovLab-Context#file-context-core-parsers-invariant-parser-ts), [parseInvariant](37-Anatomy.GovLab-Context#file-context-core-parsers-invariant-parser-ts), [parseInvariant](37-Anatomy.GovLab-Context#file-context-core-parsers-invariant-parser-ts)

parseInvariant:29
**relay** · `in 1` · `out 4`
calls: [clauseOf](37-Anatomy.GovLab-Context#file-context-core-parsers-invariant-parser-ts), [clauseOf](37-Anatomy.GovLab-Context#file-context-core-parsers-invariant-parser-ts), [clauseOf](37-Anatomy.GovLab-Context#file-context-core-parsers-invariant-parser-ts), [propertyOf](37-Anatomy.GovLab-Context#file-context-core-parsers-invariant-parser-ts)
called by: [flushInvariant](37-Anatomy.GovLab-Context#file-context-core-parsers-document-parser-ts)

propertyOf:24
**leaf** · `in 1` · `out 0`
calls: none
called by: [parseInvariant](37-Anatomy.GovLab-Context#file-context-core-parsers-invariant-parser-ts)

CLAUSE_MARKERS:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NAME_END:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

at:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

start:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ends:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

body:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

colon:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

afterName:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 188 steps

### Syntax kinds

identifier 81

property_identifier 28

member_expression 23

call_expression 22

arguments 22

lexical_declaration 12

variable_declarator 12

number 11

### Once only

program 1

array 1

union_type 1

literal_type 1

if_statement 1

export_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.7332eedeb7bac6e2eb2951735f23062df9795b6206cdf7648e619ebaf29b78f4.generated.txt)

[root](#folder-context) [core](#folder-context-core) [parsers](#folder-context-core-parsers)

## metadata.parser.ts

- Subject: metadata
- Concern: parser
- Layer: processing

### Stats

Files 1

Lines of code 27

Blank lines 4

Bytes 1517

Definitions 11

Exported 8

Callable 3

Call edges 0

isolated flow 10

leaf flow 1

Findings no anomalies

parseDeclaration:8
**leaf** · `in 1` · `out 0`
calls: none
called by: [handleDeclaration](37-Anatomy.GovLab-Context#file-context-core-parsers-document-parser-ts)

FIELD_SEPARATOR:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WORD_SEPARATOR:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LINE_FEED:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tokens:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

readFrontmatter:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

start:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

close:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

end:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fieldOf:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

colon:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 165 steps

### Syntax kinds

identifier 66

property_identifier 31

member_expression 20

call_expression 17

arguments 17

binary_expression 16

lexical_declaration 11

variable_declarator 11

### Once only

program 1

escape_sequence 1

shorthand_property_identifier 1

array_type 1

if_statement 1

parenthesized_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.bba3303aadb9620a06ed01ba0aea6fc0b97865c495c7fd64076b0a34765f4e90.generated.txt)

[root](#folder-context) [core](#folder-context-core) [parsers](#folder-context-core-parsers)

## node.parser.ts

- Subject: node
- Concern: parser
- Layer: processing

### Stats

Files 1

Lines of code 119

Blank lines 10

Bytes 4391

Definitions 27

Exported 12

Callable 8

Call edges 6

isolated flow 20

leaf flow 3

entry flow 2

relay flow 2

Findings no anomalies

parseNodeHeader:60
**relay** · `in 1` · `out 2`
calls: [parseTag](37-Anatomy.GovLab-Context#file-context-core-parsers-node-parser-ts), [titleOf](37-Anatomy.GovLab-Context#file-context-core-parsers-node-parser-ts)
called by: [parseHeader](37-Anatomy.GovLab-Context#file-context-core-parsers-node-parser-ts)

parseTag:34
**relay** · `in 1` · `out 1`
calls: [valueAfter](37-Anatomy.GovLab-Context#file-context-core-converters-text-converter-ts)
called by: [parseNodeHeader](37-Anatomy.GovLab-Context#file-context-core-parsers-node-parser-ts)

titleOf:53
**leaf** · `in 1` · `out 0`
calls: none
called by: [parseNodeHeader](37-Anatomy.GovLab-Context#file-context-core-parsers-node-parser-ts)

parseRetiredHeader:67
**leaf** · `in 1` · `out 0`
calls: none
called by: [parseHeader](37-Anatomy.GovLab-Context#file-context-core-parsers-node-parser-ts)

nodeOf:112
**leaf** · `in 1` · `out 0`
calls: none
called by: [openHeader](37-Anatomy.GovLab-Context#file-context-core-parsers-document-parser-ts)

parseHeader:79
**entry** · `in 0` · `out 2`
calls: [parseNodeHeader](37-Anatomy.GovLab-Context#file-context-core-parsers-node-parser-ts), [parseRetiredHeader](37-Anatomy.GovLab-Context#file-context-core-parsers-node-parser-ts)
called by: none

nodeFieldOf:107
**entry** · `in 0` · `out 1`
calls: [valueAfter](37-Anatomy.GovLab-Context#file-context-core-converters-text-converter-ts)
called by: none

COMMENT:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WORD_SEPARATOR:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

COLON:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

slotsOf:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

close:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

slots:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

yields:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

dash:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

body:55
**isolated** · `in 0` · `out 0`
calls: none
called by: none

open:56
**isolated** · `in 0` · `out 0`
calls: none
called by: none

second:61
**isolated** · `in 0` · `out 0`
calls: none
called by: none

number:62
**isolated** · `in 0` · `out 0`
calls: none
called by: none

afterHead:63
**isolated** · `in 0` · `out 0`
calls: none
called by: none

colon:68
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rawNumber:69
**isolated** · `in 0` · `out 0`
calls: none
called by: none

trimmed:80
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tokens:87
**isolated** · `in 0` · `out 0`
calls: none
called by: none

head:88
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NODE_FIELDS:98
**isolated** · `in 0` · `out 0`
calls: none
called by: none

entry:108
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 435 steps

### Syntax kinds

identifier 185

property_identifier 73

pair 37

member_expression 36

call_expression 34

arguments 34

binary_expression 34

string 30

### Once only

program 1

readonly_type 1

tuple_type 1

array_pattern 1

undefined 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.17d3736f2eeb488b20e32c68c235d1bfc7f984c0c51e4a65ee68a8f78d4b0d89.generated.txt)

[root](#folder-context) [core](#folder-context-core)

## predicates

A **concern** on the **infrastructure** layer holding **4** files, **46** lines of code, **11** definitions and **5** call edges.

### Stats

Files 4

Lines of code 46

Blank lines 8

Bytes 2356

Definitions 11

Exported 11

Callable 9

Call edges 5

leaf flow 4

relay flow 4

isolated flow 3

Findings no anomalies

the folder's walk 198 steps

### Files

[algorithm.predicate.ts](#file-context-core-predicates-algorithm-predicate-ts)

- Subject: algorithm
- Concern: predicate
- Layer: infrastructure
- 7 lines of code
- 1 definitions
- 0 call edges

[check.predicate.ts](#file-context-core-predicates-check-predicate-ts)

- Subject: check
- Concern: predicate
- Layer: infrastructure
- 15 lines of code
- 3 definitions
- 2 call edges

[field.predicate.ts](#file-context-core-predicates-field-predicate-ts)

- Subject: field
- Concern: predicate
- Layer: infrastructure
- 15 lines of code
- 4 definitions
- 2 call edges

[record.predicate.ts](#file-context-core-predicates-record-predicate-ts)

- Subject: record
- Concern: predicate
- Layer: infrastructure
- 9 lines of code
- 3 definitions
- 1 call edges

[root](#folder-context) [core](#folder-context-core) [predicates](#folder-context-core-predicates)

## algorithm.predicate.ts

- Subject: algorithm
- Concern: predicate
- Layer: infrastructure

### Stats

Files 1

Lines of code 7

Blank lines 1

Bytes 285

Definitions 1

Exported 1

Callable 1

Call edges 0

isolated flow 1

Findings no anomalies

symbolIndexesMatch:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 22 steps

### Syntax kinds

identifier 9

type_annotation 3

required_parameter 2

readonly_type 2

array_type 2

type_identifier 2

call_expression 2

member_expression 2

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

string 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.2297a556ee88b06d9d4962064eef731991ca226080a732ade82e32a7b9456580.generated.txt)

[root](#folder-context) [core](#folder-context-core) [predicates](#folder-context-core-predicates)

## check.predicate.ts

- Subject: check
- Concern: predicate
- Layer: infrastructure

### Stats

Files 1

Lines of code 15

Blank lines 2

Bytes 849

Definitions 3

Exported 3

Callable 2

Call edges 2

isolated flow 1

leaf flow 1

relay flow 1

Findings no anomalies

answered:7
**relay** · `in 2` · `out 2`
calls: [evidenceSignOf](37-Anatomy.GovLab-Context#file-context-core-converters-check-converter-ts), [lacksValue](37-Anatomy.GovLab-Context#file-context-core-predicates-field-predicate-ts)
called by: [coverageOf](37-Anatomy.GovLab-Context#file-context-core-analyzers-check-analyzer-ts), [missingOf](37-Anatomy.GovLab-Context#file-context-core-analyzers-check-analyzer-ts)

isDeclaredAbsent:15
**leaf** · `in 1` · `out 0`
calls: none
called by: [coverageOf](37-Anatomy.GovLab-Context#file-context-core-analyzers-check-analyzer-ts)

answer:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 57 steps

### Syntax kinds

identifier 27

import_specifier 6

string 6

string_fragment 6

type_annotation 6

binary_expression 6

import_statement 5

import_clause 5

### Once only

program 1

if_statement 1

parenthesized_expression 1

unary_expression 1

member_expression 1

property_identifier 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.5a415653358932d86f6d6c049bbf3bc38c1ce81bbe05ac7c4440d3b9397e3ed9.generated.txt)

[root](#folder-context) [core](#folder-context-core) [predicates](#folder-context-core-predicates)

## field.predicate.ts

- Subject: field
- Concern: predicate
- Layer: infrastructure

### Stats

Files 1

Lines of code 15

Blank lines 3

Bytes 733

Definitions 4

Exported 4

Callable 3

Call edges 2

relay flow 2

isolated flow 1

leaf flow 1

Findings no anomalies

lacksValue:4
**leaf** · `in 3` · `out 0`
calls: none
called by: [answered](37-Anatomy.GovLab-Context#file-context-core-predicates-check-predicate-ts), [lacksEntry](37-Anatomy.GovLab-Context#file-context-core-predicates-field-predicate-ts), [statedRefs](37-Anatomy.GovLab-Context#file-context-core-selectors-check-selector-ts)

lacksEntry:12
**relay** · `in 1` · `out 1`
calls: [lacksValue](37-Anatomy.GovLab-Context#file-context-core-predicates-field-predicate-ts)
called by: [emptyFields](37-Anatomy.GovLab-Context#file-context-core-validators-field-validator-ts)

isKebabId:16
**relay** · `in 1` · `out 1`
calls: [slugify](37-Anatomy.GovLab-Context#file-context-core-converters-identifier-converter-ts)
called by: [recordDefects](37-Anatomy.GovLab-Context#file-context-core-validators-field-validator-ts)

text:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 70 steps

### Syntax kinds

identifier 31

binary_expression 13

member_expression 10

property_identifier 10

call_expression 7

arguments 7

type_annotation 6

predefined_type 6

### Once only

program 1

if_statement 1

true 1

unary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.020784281ceac75fa750e3176825e54862df39322f3de102ca764f4d8c78e8d2.generated.txt)

[root](#folder-context) [core](#folder-context-core) [predicates](#folder-context-core-predicates)

## record.predicate.ts

- Subject: record
- Concern: predicate
- Layer: infrastructure

### Stats

Files 1

Lines of code 9

Blank lines 2

Bytes 489

Definitions 3

Exported 3

Callable 3

Call edges 1

leaf flow 2

relay flow 1

Findings no anomalies

isObject:1
**leaf** · `in 17` · `out 0`
calls: none
called by: [asCheck](37-Anatomy.GovLab-Context#file-context-core-converters-check-converter-ts), [isAlgoGrammar](37-Anatomy.GovLab-Context#file-context-core-guards-context-guard-ts), [isArchRelations](37-Anatomy.GovLab-Context#file-context-core-guards-context-guard-ts), [isLexicon](37-Anatomy.GovLab-Context#file-context-core-guards-context-guard-ts), [isPagGrammar](37-Anatomy.GovLab-Context#file-context-core-guards-context-guard-ts), [isReasonOntology](37-Anatomy.GovLab-Context#file-context-core-guards-context-guard-ts), [asSymbolEntries](37-Anatomy.GovLab-Context#file-context-core-loaders-algorithm-loader-ts), [asSymbolEntries](37-Anatomy.GovLab-Context#file-context-core-loaders-algorithm-loader-ts), [fileOf](37-Anatomy.GovLab-Context#file-context-core-loaders-grammar-loader-ts), [readLayerList](37-Anatomy.GovLab-Context#file-context-core-loaders-layer-loader-ts), [readObject](37-Anatomy.GovLab-Context#file-context-core-loaders-reason-loader-ts), [asExemplar](37-Anatomy.GovLab-Context#file-context-core-normalizers-field-normalizer-ts), [asLayerEdge](37-Anatomy.GovLab-Context#file-context-core-normalizers-layer-normalizer-ts), [asLayerMembership](37-Anatomy.GovLab-Context#file-context-core-normalizers-layer-normalizer-ts), [asTensionResolution](37-Anatomy.GovLab-Context#file-context-core-normalizers-layer-normalizer-ts), [normalizeModel](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts), [isPlainRecord](37-Anatomy.GovLab-Context#file-context-core-predicates-record-predicate-ts)

isPlainRecord:5
**relay** · `in 4` · `out 1`
calls: [isObject](37-Anatomy.GovLab-Context#file-context-core-predicates-record-predicate-ts)
called by: [childrenOf](37-Anatomy.GovLab-Context#file-context-core-observers-record-observer-ts), [records](37-Anatomy.GovLab-Context#file-context-core-observers-record-observer-ts), [stepInto](37-Anatomy.GovLab-Context#file-context-core-selectors-field-selector-ts), [hasShape](37-Anatomy.GovLab-Context#file-context-core-validators-field-validator-ts)

isStringList:9
**leaf** · `in 2` · `out 0`
calls: none
called by: [valuesAt](37-Anatomy.GovLab-Context#file-context-core-selectors-field-selector-ts), [hasShape](37-Anatomy.GovLab-Context#file-context-core-validators-field-validator-ts)

the file's walk 49 steps

### Syntax kinds

identifier 23

predefined_type 8

binary_expression 6

formal_parameters 4

required_parameter 4

call_expression 4

arguments 4

export_statement 3

### Once only

program 1

null 1

array_type 1

arrow_function 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.3544c18e55f9787053bb0eced9250544a5e8de0a930e7a54862d76ae2985636c.generated.txt)

[root](#folder-context) [core](#folder-context-core)

## registries

A **concern** on the **infrastructure** layer holding **2** files, **68** lines of code, **11** definitions and **4** call edges.

### Stats

Files 2

Lines of code 68

Blank lines 6

Bytes 2631

Definitions 11

Exported 5

Callable 3

Call edges 4

isolated flow 8

entry flow 2

relay flow 1

Findings no anomalies

the folder's walk 234 steps

### Files

[context.registry.ts](#file-context-core-registries-context-registry-ts)

- Subject: context
- Concern: registry
- Layer: infrastructure
- 13 lines of code
- 1 definitions
- 0 call edges

[ontology.registry.ts](#file-context-core-registries-ontology-registry-ts)

- Subject: ontology
- Concern: registry
- Layer: infrastructure
- 55 lines of code
- 10 definitions
- 4 call edges

[root](#folder-context) [core](#folder-context-core) [registries](#folder-context-core-registries)

## context.registry.ts

- Subject: context
- Concern: registry
- Layer: infrastructure

### Stats

Files 1

Lines of code 13

Blank lines 1

Bytes 541

Definitions 1

Exported 1

Callable 0

Call edges 0

isolated flow 1

Findings no anomalies

ONTOLOGY_FACES:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 24 steps

### Syntax kinds

identifier 13

import_statement 6

import_clause 6

named_imports 6

import_specifier 6

string 6

string_fragment 6

program 1

### Once only

program 1

export_statement 1

lexical_declaration 1

variable_declarator 1

type_annotation 1

readonly_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.e679bdac5691036492055a8010ece3ae14542cc17ebf77449c2be8b920d6263d.generated.txt)

[root](#folder-context) [core](#folder-context-core) [registries](#folder-context-core-registries)

## ontology.registry.ts

- Subject: ontology
- Concern: registry
- Layer: infrastructure

### Stats

Files 1

Lines of code 55

Blank lines 5

Bytes 2090

Definitions 10

Exported 4

Callable 3

Call edges 4

isolated flow 7

entry flow 2

relay flow 1

Findings no anomalies

buildFace:24
**relay** · `in 1` · `out 2`
calls: [collectionCycle](37-Anatomy.GovLab-Context#file-context-configuration-strings-ontology-strings-ts), [unregisteredCollection](37-Anatomy.GovLab-Context#file-context-configuration-strings-ontology-strings-ts)
called by: [foldFaces](37-Anatomy.GovLab-Context#file-context-core-registries-ontology-registry-ts)

defineOntologyFace:6
**entry** · `in 0` · `out 1`
calls: [duplicateCollection](37-Anatomy.GovLab-Context#file-context-configuration-strings-ontology-strings-ts)
called by: none

foldFaces:46
**entry** · `in 0` · `out 1`
calls: [buildFace](37-Anatomy.GovLab-Context#file-context-core-registries-ontology-registry-ts)
called by: none

REGISTRY:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

frozen:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FoldState:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

definition:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

dependencies:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

port:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

state:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 210 steps

### Syntax kinds

identifier 82

property_identifier 37

member_expression 29

arguments 25

type_identifier 18

call_expression 18

predefined_type 14

type_annotation 14

### Once only

program 1

type_parameters 1

type_parameter 1

interface_declaration 1

interface_body 1

unary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.650e4181b8fa076f8e6bfaf9e4a1e6445fb8c97c6473a60c07d4cd11f4f9c3ab.generated.txt)

[root](#folder-context) [core](#folder-context-core)

## reporters

A **concern** on the **operations** layer holding **1** file, **14** lines of code, **2** definitions and **1** call edge.

### Stats

Files 1

Lines of code 14

Blank lines 2

Bytes 511

Definitions 2

Exported 2

Callable 1

Call edges 1

entry flow 1

isolated flow 1

Findings no anomalies

the folder's walk 41 steps

### Files

[ontology.reporter.ts](#file-context-core-reporters-ontology-reporter-ts)

- Subject: ontology
- Concern: reporter
- Layer: operations
- 14 lines of code
- 2 definitions
- 1 call edges

[root](#folder-context) [core](#folder-context-core) [reporters](#folder-context-core-reporters)

## ontology.reporter.ts

- Subject: ontology
- Concern: reporter
- Layer: operations

### Stats

Files 1

Lines of code 14

Blank lines 2

Bytes 511

Definitions 2

Exported 2

Callable 1

Call edges 1

entry flow 1

isolated flow 1

Findings no anomalies

debugLogger:7
**entry** · `in 0` · `out 1`
calls: [debugLine](37-Anatomy.GovLab-Context#file-context-configuration-strings-ontology-strings-ts)
called by: none

NOOP_LOGGER:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 41 steps

### Syntax kinds

identifier 16

property_identifier 5

string_fragment 4

statement_block 4

import_statement 3

import_clause 3

string 3

type_annotation 3

### Once only

program 1

function_expression 1

predefined_type 1

if_statement 1

parenthesized_expression 1

unary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.8b60640146991ef99f01e1382e224f30102baf59c7c2dc819a4dcd32fa7cb7c4.generated.txt)

[root](#folder-context) [core](#folder-context-core)

## resolvers

A **concern** on the **infrastructure** layer holding **4** files, **298** lines of code, **60** definitions and **44** call edges.

### Stats

Files 4

Lines of code 298

Blank lines 34

Bytes 13356

Definitions 60

Exported 39

Callable 31

Call edges 44

isolated flow 37

relay flow 12

leaf flow 7

entry flow 4

Findings no anomalies

the folder's walk 1376 steps

### Files

[layer.resolver.ts](#file-context-core-resolvers-layer-resolver-ts)

- Subject: layer
- Concern: resolver
- Layer: infrastructure
- 84 lines of code
- 22 definitions
- 19 call edges

[reason.resolver.ts](#file-context-core-resolvers-reason-resolver-ts)

- Subject: reason
- Concern: resolver
- Layer: infrastructure
- 95 lines of code
- 12 definitions
- 17 call edges

[reference.resolver.ts](#file-context-core-resolvers-reference-resolver-ts)

- Subject: reference
- Concern: resolver
- Layer: infrastructure
- 83 lines of code
- 16 definitions
- 3 call edges

[template.resolver.ts](#file-context-core-resolvers-template-resolver-ts)

- Subject: template
- Concern: resolver
- Layer: infrastructure
- 36 lines of code
- 10 definitions
- 5 call edges

[root](#folder-context) [core](#folder-context-core) [resolvers](#folder-context-core-resolvers)

## layer.resolver.ts

- Subject: layer
- Concern: resolver
- Layer: infrastructure

### Stats

Files 1

Lines of code 84

Blank lines 11

Bytes 4105

Definitions 22

Exported 17

Callable 11

Call edges 19

isolated flow 11

relay flow 10

entry flow 1

Findings no anomalies

canonId:8
**relay** · `in 2` · `out 2`
calls: [slugify](37-Anatomy.GovLab-Context#file-context-core-converters-identifier-converter-ts), [slugify](37-Anatomy.GovLab-Context#file-context-core-converters-identifier-converter-ts)
called by: [pairKey](37-Anatomy.GovLab-Context#file-context-core-resolvers-layer-resolver-ts), [pairKey](37-Anatomy.GovLab-Context#file-context-core-resolvers-layer-resolver-ts)

pairKey:12
**relay** · `in 2` · `out 2`
calls: [canonId](37-Anatomy.GovLab-Context#file-context-core-resolvers-layer-resolver-ts), [canonId](37-Anatomy.GovLab-Context#file-context-core-resolvers-layer-resolver-ts)
called by: [buildLiveEdgePairs](37-Anatomy.GovLab-Context#file-context-core-resolvers-layer-resolver-ts), [buildResolutionByPair](37-Anatomy.GovLab-Context#file-context-core-resolvers-layer-resolver-ts)

isPrinciple:18
**relay** · `in 2` · `out 1`
calls: [slugify](37-Anatomy.GovLab-Context#file-context-core-converters-identifier-converter-ts)
called by: [resolveTension](37-Anatomy.GovLab-Context#file-context-core-resolvers-layer-resolver-ts), [resolveTension](37-Anatomy.GovLab-Context#file-context-core-resolvers-layer-resolver-ts)

resolveTension:77
**relay** · `in 1` · `out 4`
calls: [irreducibleTradeoff](37-Anatomy.GovLab-Context#file-context-core-resolvers-layer-resolver-ts), [isPrinciple](37-Anatomy.GovLab-Context#file-context-core-resolvers-layer-resolver-ts), [isPrinciple](37-Anatomy.GovLab-Context#file-context-core-resolvers-layer-resolver-ts), [scopeSeparation](37-Anatomy.GovLab-Context#file-context-core-resolvers-layer-resolver-ts)
called by: [createLayerJoin](37-Anatomy.GovLab-Context#file-context-core-factories-layer-factory-ts)

layerOf:53
**relay** · `in 1` · `out 2`
calls: [slugify](37-Anatomy.GovLab-Context#file-context-core-converters-identifier-converter-ts), [slugify](37-Anatomy.GovLab-Context#file-context-core-converters-identifier-converter-ts)
called by: [createLayerJoin](37-Anatomy.GovLab-Context#file-context-core-factories-layer-factory-ts)

buildLayerByKey:36
**relay** · `in 1` · `out 1`
calls: [slugify](37-Anatomy.GovLab-Context#file-context-core-converters-identifier-converter-ts)
called by: [buildJoinState](37-Anatomy.GovLab-Context#file-context-core-factories-layer-factory-ts)

buildResolutionByPair:40
**relay** · `in 1` · `out 1`
calls: [pairKey](37-Anatomy.GovLab-Context#file-context-core-resolvers-layer-resolver-ts)
called by: [buildJoinState](37-Anatomy.GovLab-Context#file-context-core-factories-layer-factory-ts)

buildLiveEdgePairs:47
**relay** · `in 1` · `out 1`
calls: [pairKey](37-Anatomy.GovLab-Context#file-context-core-resolvers-layer-resolver-ts)
called by: [buildJoinState](37-Anatomy.GovLab-Context#file-context-core-factories-layer-factory-ts)

scopeSeparation:67
**relay** · `in 1` · `out 1`
calls: [scopeSeparationRule](37-Anatomy.GovLab-Context#file-context-configuration-strings-layer-strings-ts)
called by: [resolveTension](37-Anatomy.GovLab-Context#file-context-core-resolvers-layer-resolver-ts)

irreducibleTradeoff:72
**relay** · `in 1` · `out 1`
calls: [tradeoffRule](37-Anatomy.GovLab-Context#file-context-configuration-strings-layer-strings-ts)
called by: [resolveTension](37-Anatomy.GovLab-Context#file-context-core-resolvers-layer-resolver-ts)

buildRefMaps:22
**entry** · `in 0` · `out 3`
calls: [slugify](37-Anatomy.GovLab-Context#file-context-core-converters-identifier-converter-ts), [slugify](37-Anatomy.GovLab-Context#file-context-core-converters-identifier-converter-ts), [slugify](37-Anatomy.GovLab-Context#file-context-core-converters-identifier-converter-ts)
called by: none

categoryByRef:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

archIdByRef:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

archTypeByRef:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ref:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

direct:55
**isolated** · `in 0` · `out 0`
calls: none
called by: none

archCategory:59
**isolated** · `in 0` · `out 0`
calls: none
called by: none

termCategory:63
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ a, b, scopeA, scopeB }:73
**isolated** · `in 0` · `out 0`
calls: none
called by: none

explicit:82
**isolated** · `in 0` · `out 0`
calls: none
called by: none

scopeA:86
**isolated** · `in 0` · `out 0`
calls: none
called by: none

scopeB:87
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 443 steps

### Syntax kinds

identifier 176

arguments 49

property_identifier 47

call_expression 43

member_expression 43

type_annotation 31

required_parameter 26

lexical_declaration 23

### Once only

program 1

spread_element 1

ternary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.e63246ba01b21bda3cd4395640c09d4e9df6eaca0e77bcc2412d28dbe5156aa7.generated.txt)

[root](#folder-context) [core](#folder-context-core) [resolvers](#folder-context-core-resolvers)

## reason.resolver.ts

- Subject: reason
- Concern: resolver
- Layer: infrastructure

### Stats

Files 1

Lines of code 95

Blank lines 6

Bytes 3750

Definitions 12

Exported 7

Callable 6

Call edges 17

isolated flow 10

entry flow 1

leaf flow 1

Findings no anomalies

indexById:5
**leaf** · `in 17` · `out 0`
calls: none
called by: [buildIndexes](37-Anatomy.GovLab-Context#file-context-core-resolvers-reason-resolver-ts), [buildIndexes](37-Anatomy.GovLab-Context#file-context-core-resolvers-reason-resolver-ts), [buildIndexes](37-Anatomy.GovLab-Context#file-context-core-resolvers-reason-resolver-ts), [buildIndexes](37-Anatomy.GovLab-Context#file-context-core-resolvers-reason-resolver-ts), [buildIndexes](37-Anatomy.GovLab-Context#file-context-core-resolvers-reason-resolver-ts), [buildIndexes](37-Anatomy.GovLab-Context#file-context-core-resolvers-reason-resolver-ts), [buildIndexes](37-Anatomy.GovLab-Context#file-context-core-resolvers-reason-resolver-ts), [buildIndexes](37-Anatomy.GovLab-Context#file-context-core-resolvers-reason-resolver-ts), [buildIndexes](37-Anatomy.GovLab-Context#file-context-core-resolvers-reason-resolver-ts), [buildIndexes](37-Anatomy.GovLab-Context#file-context-core-resolvers-reason-resolver-ts), [buildIndexes](37-Anatomy.GovLab-Context#file-context-core-resolvers-reason-resolver-ts), [buildIndexes](37-Anatomy.GovLab-Context#file-context-core-resolvers-reason-resolver-ts), [buildIndexes](37-Anatomy.GovLab-Context#file-context-core-resolvers-reason-resolver-ts), [buildIndexes](37-Anatomy.GovLab-Context#file-context-core-resolvers-reason-resolver-ts), [buildIndexes](37-Anatomy.GovLab-Context#file-context-core-resolvers-reason-resolver-ts), [buildIndexes](37-Anatomy.GovLab-Context#file-context-core-resolvers-reason-resolver-ts), [buildIndexes](37-Anatomy.GovLab-Context#file-context-core-resolvers-reason-resolver-ts)

buildIndexes:15
**entry** · `in 0` · `out 17`
calls: [indexById](37-Anatomy.GovLab-Context#file-context-core-resolvers-reason-resolver-ts), [indexById](37-Anatomy.GovLab-Context#file-context-core-resolvers-reason-resolver-ts), [indexById](37-Anatomy.GovLab-Context#file-context-core-resolvers-reason-resolver-ts), [indexById](37-Anatomy.GovLab-Context#file-context-core-resolvers-reason-resolver-ts), [indexById](37-Anatomy.GovLab-Context#file-context-core-resolvers-reason-resolver-ts), [indexById](37-Anatomy.GovLab-Context#file-context-core-resolvers-reason-resolver-ts), [indexById](37-Anatomy.GovLab-Context#file-context-core-resolvers-reason-resolver-ts), [indexById](37-Anatomy.GovLab-Context#file-context-core-resolvers-reason-resolver-ts), [indexById](37-Anatomy.GovLab-Context#file-context-core-resolvers-reason-resolver-ts), [indexById](37-Anatomy.GovLab-Context#file-context-core-resolvers-reason-resolver-ts), [indexById](37-Anatomy.GovLab-Context#file-context-core-resolvers-reason-resolver-ts), [indexById](37-Anatomy.GovLab-Context#file-context-core-resolvers-reason-resolver-ts), [indexById](37-Anatomy.GovLab-Context#file-context-core-resolvers-reason-resolver-ts), [indexById](37-Anatomy.GovLab-Context#file-context-core-resolvers-reason-resolver-ts), [indexById](37-Anatomy.GovLab-Context#file-context-core-resolvers-reason-resolver-ts), [indexById](37-Anatomy.GovLab-Context#file-context-core-resolvers-reason-resolver-ts), [indexById](37-Anatomy.GovLab-Context#file-context-core-resolvers-reason-resolver-ts)
called by: none

map:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

conceptMap:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

byKind:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

conceptResolver:52
**isolated** · `in 0` · `out 0`
calls: none
called by: none

kind:59
**isolated** · `in 0` · `out 0`
calls: none
called by: none

record:60
**isolated** · `in 0` · `out 0`
calls: none
called by: none

resolveOrder:65
**isolated** · `in 0` · `out 0`
calls: none
called by: none

resolveId:89
**isolated** · `in 0` · `out 0`
calls: none
called by: none

order:93
**isolated** · `in 0` · `out 0`
calls: none
called by: none

hit:98
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 337 steps

### Syntax kinds

identifier 126

property_identifier 85

member_expression 58

arguments 27

call_expression 26

pair 26

type_identifier 23

string 22

### Once only

program 1

type_parameters 1

type_parameter 1

constraint 1

object_type 1

property_signature 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.72c0283143964e674587bc9afa329276dd80838e126ed487b04424390562a0e0.generated.txt)

[root](#folder-context) [core](#folder-context-core) [resolvers](#folder-context-core-resolvers)

## reference.resolver.ts

- Subject: reference
- Concern: resolver
- Layer: infrastructure

### Stats

Files 1

Lines of code 83

Blank lines 10

Bytes 3623

Definitions 16

Exported 10

Callable 7

Call edges 3

isolated flow 12

leaf flow 3

relay flow 1

Findings no anomalies

resolveTarget:50
**leaf** · `in 4` · `out 0`
calls: none
called by: [collectionRefResolver](37-Anatomy.GovLab-Context#file-context-core-resolvers-reference-resolver-ts), [unresolvedExpressionsOf](37-Anatomy.GovLab-Context#file-context-core-validators-architecture-validator-ts), [unresolvedLensDetectorsOf](37-Anatomy.GovLab-Context#file-context-core-validators-reason-reference-validator-ts), [unresolvedReasonEdgesOf](37-Anatomy.GovLab-Context#file-context-core-validators-reason-reference-validator-ts)

collectionRefResolver:80
**relay** · `in 3` · `out 3`
calls: [kindRefResolves](37-Anatomy.GovLab-Context#file-context-core-resolvers-reference-resolver-ts), [kindsHolding](37-Anatomy.GovLab-Context#file-context-core-resolvers-reference-resolver-ts), [resolveTarget](37-Anatomy.GovLab-Context#file-context-core-resolvers-reference-resolver-ts)
called by: [assemble](37-Anatomy.GovLab-Context#file-context-core-factories-context-factory-ts), [checkGapsFor](37-Anatomy.GovLab-Context#file-context-core-validators-ontology-validator-ts), [partsOf](37-Anatomy.GovLab-Context#file-context-core-validators-ontology-validator-ts)

kindRefResolves:67
**leaf** · `in 3` · `out 0`
calls: none
called by: [collectionRefResolver](37-Anatomy.GovLab-Context#file-context-core-resolvers-reference-resolver-ts), [unresolvedGrammarGroundsOf](37-Anatomy.GovLab-Context#file-context-core-validators-algorithm-reference-validator-ts), [unresolvedPagGroundsOf](37-Anatomy.GovLab-Context#file-context-core-validators-grammar-reference-validator-ts)

kindsHolding:72
**leaf** · `in 1` · `out 0`
calls: none
called by: [collectionRefResolver](37-Anatomy.GovLab-Context#file-context-core-resolvers-reference-resolver-ts)

resolvePagTarget:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sub:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

name:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TargetResolver:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TARGET_RESOLVERS:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REF_COLLECTIONS:48
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parseReasonRef:58
**isolated** · `in 0` · `out 0`
calls: none
called by: none

colon:63
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parsed:68
**isolated** · `in 0` · `out 0`
calls: none
called by: none

bareReasonId:76
**isolated** · `in 0` · `out 0`
calls: none
called by: none

kindMembers:83
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rest:88
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 385 steps

### Syntax kinds

identifier 158

property_identifier 57

member_expression 55

arguments 42

call_expression 40

binary_expression 28

required_parameter 25

type_annotation 23

### Once only

program 1

type_alias_declaration 1

union_type 1

literal_type 1

object 1

array_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.1a887e4b3456f94d31bbb21eca45250848d61796f5ea4db4945762b23dff4144.generated.txt)

[root](#folder-context) [core](#folder-context-core) [resolvers](#folder-context-core-resolvers)

## template.resolver.ts

- Subject: template
- Concern: resolver
- Layer: infrastructure

### Stats

Files 1

Lines of code 36

Blank lines 7

Bytes 1878

Definitions 10

Exported 5

Callable 7

Call edges 5

isolated flow 4

leaf flow 3

entry flow 2

relay flow 1

Findings no anomalies

slotMarkOf:5
**leaf** · `in 2` · `out 0`
calls: none
called by: [slotIsDangling](37-Anatomy.GovLab-Context#file-context-core-resolvers-template-resolver-ts), [substitute](37-Anatomy.GovLab-Context#file-context-core-resolvers-template-resolver-ts)

slotIsDangling:41
**relay** · `in 1` · `out 1`
calls: [slotMarkOf](37-Anatomy.GovLab-Context#file-context-core-resolvers-template-resolver-ts)
called by: [grammarIssuesOf](37-Anatomy.GovLab-Context#file-context-core-validators-grammar-validator-ts)

outOfEnum:13
**leaf** · `in 1` · `out 0`
calls: none
called by: [slotViolation](37-Anatomy.GovLab-Context#file-context-core-resolvers-template-resolver-ts)

resolvePagTemplate:31
**leaf** · `in 1` · `out 0`
calls: none
called by: [assemble](37-Anatomy.GovLab-Context#file-context-core-factories-grammar-factory-ts)

slotViolation:20
**entry** · `in 0` · `out 3`
calls: [enumViolation](37-Anatomy.GovLab-Context#file-context-configuration-strings-grammar-strings-ts), [missingRequiredSlot](37-Anatomy.GovLab-Context#file-context-configuration-strings-grammar-strings-ts), [outOfEnum](37-Anatomy.GovLab-Context#file-context-core-resolvers-template-resolver-ts)
called by: none

substitute:27
**entry** · `in 0` · `out 1`
calls: [slotMarkOf](37-Anatomy.GovLab-Context#file-context-core-resolvers-template-resolver-ts)
called by: none

suppliedValue:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

violations:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

text:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

unresolved:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 211 steps

### Syntax kinds

identifier 86

member_expression 26

property_identifier 26

type_annotation 20

call_expression 20

arguments 20

required_parameter 18

predefined_type 17

### Once only

program 1

template_string 1

template_substitution 1

subscript_expression 1

number 1

false 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.b62d96db72d4cb3b9a0d171665d7e0966679b7b6d362fb781690e67f8b219cf8.generated.txt)

[root](#folder-context) [core](#folder-context-core)

## selectors

A **concern** on the **application** layer holding **8** files, **353** lines of code, **63** definitions and **30** call edges.

### Stats

Files 8

Lines of code 353

Blank lines 40

Bytes 15674

Definitions 63

Exported 36

Callable 37

Call edges 30

isolated flow 29

leaf flow 19

relay flow 11

entry flow 4

Findings no anomalies

the folder's walk 1590 steps

### Files

[check.selector.ts](#file-context-core-selectors-check-selector-ts)

- Subject: check
- Concern: selector
- Layer: application
- 136 lines of code
- 19 definitions
- 14 call edges

[document.selector.ts](#file-context-core-selectors-document-selector-ts)

- Subject: document
- Concern: selector
- Layer: application
- 19 lines of code
- 7 definitions
- 1 call edges

[field.selector.ts](#file-context-core-selectors-field-selector-ts)

- Subject: field
- Concern: selector
- Layer: application
- 21 lines of code
- 4 definitions
- 2 call edges

[grammar.selector.ts](#file-context-core-selectors-grammar-selector-ts)

- Subject: grammar
- Concern: selector
- Layer: application
- 41 lines of code
- 8 definitions
- 2 call edges

[lexicon.selector.ts](#file-context-core-selectors-lexicon-selector-ts)

- Subject: lexicon
- Concern: selector
- Layer: application
- 37 lines of code
- 10 definitions
- 4 call edges

[pattern.selector.ts](#file-context-core-selectors-pattern-selector-ts)

- Subject: pattern
- Concern: selector
- Layer: application
- 20 lines of code
- 4 definitions
- 5 call edges

[reason.selector.ts](#file-context-core-selectors-reason-selector-ts)

- Subject: reason
- Concern: selector
- Layer: application
- 75 lines of code
- 10 definitions
- 2 call edges

[vocabulary.selector.ts](#file-context-core-selectors-vocabulary-selector-ts)

- Subject: vocabulary
- Concern: selector
- Layer: application
- 4 lines of code
- 1 definitions
- 0 call edges

[root](#folder-context) [core](#folder-context-core) [selectors](#folder-context-core-selectors)

## check.selector.ts

- Subject: check
- Concern: selector
- Layer: application

### Stats

Files 1

Lines of code 136

Blank lines 12

Bytes 5682

Definitions 19

Exported 2

Callable 11

Call edges 14

isolated flow 8

leaf flow 5

relay flow 5

entry flow 1

Findings no anomalies

add:37
**leaf** · `in 3` · `out 0`
calls: none
called by: [inboundChecksOf](37-Anatomy.GovLab-Context#file-context-core-selectors-check-selector-ts), [inboundChecksOf](37-Anatomy.GovLab-Context#file-context-core-selectors-check-selector-ts), [inboundChecksOf](37-Anatomy.GovLab-Context#file-context-core-selectors-check-selector-ts)

tabledRecord:94
**leaf** · `in 2` · `out 0`
calls: none
called by: [pagRecords](37-Anatomy.GovLab-Context#file-context-core-selectors-check-selector-ts), [reasonRecords](37-Anatomy.GovLab-Context#file-context-core-selectors-check-selector-ts)

keyOf:111
**leaf** · `in 2` · `out 0`
calls: none
called by: [pagRecords](37-Anatomy.GovLab-Context#file-context-core-selectors-check-selector-ts), [reasonRecords](37-Anatomy.GovLab-Context#file-context-core-selectors-check-selector-ts)

checkedRecordsOf:136
**relay** · `in 1` · `out 5`
calls: [algoRecords](37-Anatomy.GovLab-Context#file-context-core-selectors-check-selector-ts), [archRecords](37-Anatomy.GovLab-Context#file-context-core-selectors-check-selector-ts), [lexRecords](37-Anatomy.GovLab-Context#file-context-core-selectors-check-selector-ts), [pagRecords](37-Anatomy.GovLab-Context#file-context-core-selectors-check-selector-ts), [reasonRecords](37-Anatomy.GovLab-Context#file-context-core-selectors-check-selector-ts)
called by: [assemble](37-Anatomy.GovLab-Context#file-context-core-factories-context-factory-ts)

reasonRecords:115
**relay** · `in 1` · `out 2`
calls: [keyOf](37-Anatomy.GovLab-Context#file-context-core-selectors-check-selector-ts), [tabledRecord](37-Anatomy.GovLab-Context#file-context-core-selectors-check-selector-ts)
called by: [checkedRecordsOf](37-Anatomy.GovLab-Context#file-context-core-selectors-check-selector-ts)

pagRecords:123
**relay** · `in 1` · `out 2`
calls: [keyOf](37-Anatomy.GovLab-Context#file-context-core-selectors-check-selector-ts), [tabledRecord](37-Anatomy.GovLab-Context#file-context-core-selectors-check-selector-ts)
called by: [checkedRecordsOf](37-Anatomy.GovLab-Context#file-context-core-selectors-check-selector-ts)

statedRefs:15
**relay** · `in 1` · `out 1`
calls: [lacksValue](37-Anatomy.GovLab-Context#file-context-core-predicates-field-predicate-ts)
called by: [archRecords](37-Anatomy.GovLab-Context#file-context-core-selectors-check-selector-ts)

archRecords:21
**relay** · `in 1` · `out 1`
calls: [statedRefs](37-Anatomy.GovLab-Context#file-context-core-selectors-check-selector-ts)
called by: [checkedRecordsOf](37-Anatomy.GovLab-Context#file-context-core-selectors-check-selector-ts)

lexRecords:59
**leaf** · `in 1` · `out 0`
calls: none
called by: [checkedRecordsOf](37-Anatomy.GovLab-Context#file-context-core-selectors-check-selector-ts)

algoRecords:80
**leaf** · `in 1` · `out 0`
calls: none
called by: [checkedRecordsOf](37-Anatomy.GovLab-Context#file-context-core-selectors-check-selector-ts)

inboundChecksOf:35
**entry** · `in 0` · `out 3`
calls: [add](37-Anatomy.GovLab-Context#file-context-core-selectors-check-selector-ts), [add](37-Anatomy.GovLab-Context#file-context-core-selectors-check-selector-ts), [add](37-Anatomy.GovLab-Context#file-context-core-selectors-check-selector-ts)
called by: none

ARCH_PREFIX:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LEX_PREFIX:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Declaring:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

term:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

inbound:60
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ pag }:124
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ids:125
**isolated** · `in 0` · `out 0`
calls: none
called by: none

declaring:140
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 541 steps

### Syntax kinds

identifier 220

property_identifier 114

member_expression 88

arguments 52

call_expression 50

required_parameter 34

type_annotation 33

array 32

### Once only

program 1

unary_expression 1

type_alias_declaration 1

ternary_expression 1

union_type 1

literal_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.6400ad78b60a0193ebfa98c154a8f619def472e2d9f24ed7bde5543e0650e6b6.generated.txt)

[root](#folder-context) [core](#folder-context-core) [selectors](#folder-context-core-selectors)

## document.selector.ts

- Subject: document
- Concern: selector
- Layer: application

### Stats

Files 1

Lines of code 19

Blank lines 3

Bytes 1080

Definitions 7

Exported 6

Callable 3

Call edges 1

isolated flow 5

entry flow 1

leaf flow 1

Findings no anomalies

pagBlockOf:9
**leaf** · `in 1` · `out 0`
calls: none
called by: [pagTextOf](37-Anatomy.GovLab-Context#file-context-core-selectors-document-selector-ts)

pagTextOf:20
**entry** · `in 0` · `out 1`
calls: [pagBlockOf](37-Anatomy.GovLab-Context#file-context-core-selectors-document-selector-ts)
called by: none

isPagFenceOpen:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lines:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

open:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

close:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

body:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 121 steps

### Syntax kinds

identifier 51

property_identifier 14

call_expression 12

arguments 12

member_expression 11

binary_expression 8

import_specifier 7

lexical_declaration 7

### Once only

program 1

if_statement 1

parenthesized_expression 1

shorthand_property_identifier 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.acf8d49e03f44f45222ddbbb0ddcdc54a959f52157c22f801faad49658093c76.generated.txt)

[root](#folder-context) [core](#folder-context-core) [selectors](#folder-context-core-selectors)

## field.selector.ts

- Subject: field
- Concern: selector
- Layer: application

### Stats

Files 1

Lines of code 21

Blank lines 3

Bytes 872

Definitions 4

Exported 3

Callable 3

Call edges 2

entry flow 1

isolated flow 1

leaf flow 1

relay flow 1

Findings no anomalies

valuesAt:18
**relay** · `in 1` · `out 1`
calls: [isStringList](37-Anatomy.GovLab-Context#file-context-core-predicates-record-predicate-ts)
called by: [danglingFields](37-Anatomy.GovLab-Context#file-context-core-validators-field-validator-ts)

fieldValue:14
**leaf** · `in 1` · `out 0`
calls: none
called by: [emptyFields](37-Anatomy.GovLab-Context#file-context-core-validators-field-validator-ts)

stepInto:4
**entry** · `in 0` · `out 1`
calls: [isPlainRecord](37-Anatomy.GovLab-Context#file-context-core-predicates-record-predicate-ts)
called by: none

value:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 89 steps

### Syntax kinds

identifier 42

type_annotation 9

predefined_type 9

call_expression 8

arguments 8

required_parameter 7

statement_block 6

return_statement 6

### Once only

program 1

arrow_function 1

subscript_expression 1

array_type 1

unary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.6911d0fd9da19a146ad2758107627c1b27c9feba73a9a019a7b775c40625c8ec.generated.txt)

[root](#folder-context) [core](#folder-context-core) [selectors](#folder-context-core-selectors)

## grammar.selector.ts

- Subject: grammar
- Concern: selector
- Layer: application

### Stats

Files 1

Lines of code 41

Blank lines 6

Bytes 2175

Definitions 8

Exported 6

Callable 6

Call edges 2

leaf flow 5

isolated flow 2

relay flow 1

Findings no anomalies

roleIdOf:8
**leaf** · `in 2` · `out 0`
calls: none
called by: [groundedConstructs](37-Anatomy.GovLab-Context#file-context-core-validators-grammar-reference-validator-ts), [ungroundedPagConstructsOf](37-Anatomy.GovLab-Context#file-context-core-validators-grammar-reference-validator-ts)

hasRoleIn:12
**leaf** · `in 2` · `out 0`
calls: none
called by: [assemble](37-Anatomy.GovLab-Context#file-context-core-factories-grammar-factory-ts), [keywordValuesOf](37-Anatomy.GovLab-Context#file-context-core-validators-grammar-validator-ts)

categoriesOf:16
**leaf** · `in 2` · `out 0`
calls: none
called by: [assemble](37-Anatomy.GovLab-Context#file-context-core-factories-grammar-factory-ts), [contextFor](37-Anatomy.GovLab-Context#file-context-core-selectors-grammar-selector-ts)

contextFor:32
**relay** · `in 1` · `out 2`
calls: [categoriesOf](37-Anatomy.GovLab-Context#file-context-core-selectors-grammar-selector-ts), [constructGroundsOf](37-Anatomy.GovLab-Context#file-context-core-selectors-grammar-selector-ts)
called by: [assemble](37-Anatomy.GovLab-Context#file-context-core-factories-grammar-factory-ts)

keywordIdOf:4
**leaf** · `in 1` · `out 0`
calls: none
called by: [buildIndexes](37-Anatomy.GovLab-Context#file-context-core-factories-grammar-factory-ts)

constructGroundsOf:22
**leaf** · `in 1` · `out 0`
calls: none
called by: [contextFor](37-Anatomy.GovLab-Context#file-context-core-selectors-grammar-selector-ts)

byCategory:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

documentType:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 232 steps

### Syntax kinds

identifier 87

property_identifier 51

member_expression 40

arguments 20

required_parameter 18

call_expression 17

type_annotation 15

formal_parameters 13

### Once only

program 1

template_string 1

for_in_statement 1

expression_statement 1

array_pattern 1

shorthand_property_identifier 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.b18553427199b3c1a267045c3b36f9ddf309ce3deb8e93aa654e812be1acd529.generated.txt)

[root](#folder-context) [core](#folder-context-core) [selectors](#folder-context-core-selectors)

## lexicon.selector.ts

- Subject: lexicon
- Concern: selector
- Layer: application

### Stats

Files 1

Lines of code 37

Blank lines 6

Bytes 1536

Definitions 10

Exported 6

Callable 6

Call edges 4

isolated flow 5

leaf flow 3

relay flow 2

Findings no anomalies

folderOfTerm:25
**relay** · `in 2` · `out 1`
calls: [tagOfTerm](37-Anatomy.GovLab-Context#file-context-core-selectors-lexicon-selector-ts)
called by: [statesPlacement](37-Anatomy.GovLab-Context#file-context-core-selectors-lexicon-selector-ts), [expectedFolder](37-Anatomy.GovLab-Context#file-context-core-validators-lexicon-validator-ts)

tagOfTerm:11
**leaf** · `in 2` · `out 0`
calls: none
called by: [folderOfTerm](37-Anatomy.GovLab-Context#file-context-core-selectors-lexicon-selector-ts), [statesPlacement](37-Anatomy.GovLab-Context#file-context-core-selectors-lexicon-selector-ts)

isMirrored:33
**leaf** · `in 2` · `out 0`
calls: none
called by: [statesPlacement](37-Anatomy.GovLab-Context#file-context-core-selectors-lexicon-selector-ts), [expectedFolder](37-Anatomy.GovLab-Context#file-context-core-validators-lexicon-validator-ts)

statesPlacement:37
**relay** · `in 1` · `out 3`
calls: [folderOfTerm](37-Anatomy.GovLab-Context#file-context-core-selectors-lexicon-selector-ts), [isMirrored](37-Anatomy.GovLab-Context#file-context-core-selectors-lexicon-selector-ts), [tagOfTerm](37-Anatomy.GovLab-Context#file-context-core-selectors-lexicon-selector-ts)
called by: [undeclaredDefects](37-Anatomy.GovLab-Context#file-context-core-validators-lexicon-validator-ts)

statesRefusal:41
**leaf** · `in 1` · `out 0`
calls: none
called by: [undeclaredDefects](37-Anatomy.GovLab-Context#file-context-core-validators-lexicon-validator-ts)

filedFolderOf:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

opening:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rest:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

close:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

filed:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 165 steps

### Syntax kinds

identifier 67

member_expression 20

property_identifier 20

call_expression 17

arguments 17

type_annotation 12

lexical_declaration 10

variable_declarator 10

### Once only

program 1

unary_expression 1

undefined 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.a05be3e8d6f15f0fe8ee5d2e47dd5abeb0f90d97a8d59330ef3e5ffec6383a5a.generated.txt)

[root](#folder-context) [core](#folder-context-core) [selectors](#folder-context-core-selectors)

## pattern.selector.ts

- Subject: pattern
- Concern: selector
- Layer: application

### Stats

Files 1

Lines of code 20

Blank lines 3

Bytes 905

Definitions 4

Exported 2

Callable 2

Call edges 5

isolated flow 2

entry flow 1

leaf flow 1

Findings no anomalies

idsOf:7
**leaf** · `in 4` · `out 0`
calls: none
called by: [patternVocabularyOf](37-Anatomy.GovLab-Context#file-context-core-selectors-pattern-selector-ts), [patternVocabularyOf](37-Anatomy.GovLab-Context#file-context-core-selectors-pattern-selector-ts), [patternVocabularyOf](37-Anatomy.GovLab-Context#file-context-core-selectors-pattern-selector-ts), [patternVocabularyOf](37-Anatomy.GovLab-Context#file-context-core-selectors-pattern-selector-ts)

patternVocabularyOf:11
**entry** · `in 0` · `out 5`
calls: [undeclaredModel](37-Anatomy.GovLab-Context#file-context-configuration-strings-reason-strings-ts), [idsOf](37-Anatomy.GovLab-Context#file-context-core-selectors-pattern-selector-ts), [idsOf](37-Anatomy.GovLab-Context#file-context-core-selectors-pattern-selector-ts), [idsOf](37-Anatomy.GovLab-Context#file-context-core-selectors-pattern-selector-ts), [idsOf](37-Anatomy.GovLab-Context#file-context-core-selectors-pattern-selector-ts)
called by: none

REASONING_MODEL:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

model:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 84 steps

### Syntax kinds

identifier 31

property_identifier 16

arguments 13

call_expression 12

member_expression 10

type_annotation 5

pair 5

string 4

### Once only

program 1

readonly_type 1

object_type 1

property_signature 1

export_statement 1

if_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.d0cc79d55500699ed8e2e27bd7cba1fddfa19fbbcf3b6d67e2bacce478ed4502.generated.txt)

[root](#folder-context) [core](#folder-context-core) [selectors](#folder-context-core-selectors)

## reason.selector.ts

- Subject: reason
- Concern: selector
- Layer: application

### Stats

Files 1

Lines of code 75

Blank lines 6

Bytes 3192

Definitions 10

Exported 10

Callable 5

Call edges 2

isolated flow 5

leaf flow 3

relay flow 2

Findings no anomalies

schemaOf:38
**relay** · `in 1` · `out 1`
calls: [undeclaredReasonKind](37-Anatomy.GovLab-Context#file-context-configuration-strings-reason-strings-ts)
called by: [refused](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts)

uncoveredCellsOf:74
**relay** · `in 1` · `out 1`
calls: [cellOf](37-Anatomy.GovLab-Context#file-context-core-selectors-reason-selector-ts)
called by: [reasonPort](37-Anatomy.GovLab-Context#file-context-core-factories-reason-factory-ts)

kindMembersOf:32
**leaf** · `in 1` · `out 0`
calls: none
called by: [reasonPort](37-Anatomy.GovLab-Context#file-context-core-factories-reason-factory-ts)

collectIds:46
**leaf** · `in 1` · `out 0`
calls: none
called by: [reasonPort](37-Anatomy.GovLab-Context#file-context-core-factories-reason-factory-ts)

cellOf:70
**leaf** · `in 1` · `out 0`
calls: none
called by: [uncoveredCellsOf](37-Anatomy.GovLab-Context#file-context-core-selectors-reason-selector-ts)

REASON_KINDS:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

schema:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

groups:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ids:66
**isolated** · `in 0` · `out 0`
calls: none
called by: none

covered:75
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 334 steps

### Syntax kinds

identifier 131

property_identifier 71

member_expression 64

required_parameter 36

formal_parameters 34

arrow_function 27

array 26

string 24

### Once only

program 1

array_pattern 1

if_statement 1

binary_expression 1

undefined 1

throw_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.91a183cf053d62e21d41e2d605f1a127b67992057c8e3a517e7ddd0831190570.generated.txt)

[root](#folder-context) [core](#folder-context-core) [selectors](#folder-context-core-selectors)

## vocabulary.selector.ts

- Subject: vocabulary
- Concern: selector
- Layer: application

### Stats

Files 1

Lines of code 4

Blank lines 1

Bytes 232

Definitions 1

Exported 1

Callable 1

Call edges 0

isolated flow 1

Findings no anomalies

valuesOf:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 24 steps

### Syntax kinds

identifier 7

type_identifier 4

formal_parameters 2

required_parameter 2

type_annotation 2

readonly_type 2

array_type 2

member_expression 2

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

string 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.745633825d6ce87d0195c50a371376426b8f489870dca021ed68c27e65e66317.generated.txt)

[root](#folder-context) [core](#folder-context-core)

## stores

A **concern** on the **application** layer holding **5** files, **234** lines of code, **56** definitions and **13** call edges.

### Stats

Files 5

Lines of code 234

Blank lines 31

Bytes 10405

Definitions 56

Exported 51

Callable 19

Call edges 13

isolated flow 47

entry flow 6

leaf flow 3

Findings no anomalies

the folder's walk 930 steps

### Files

[algorithm.store.ts](#file-context-core-stores-algorithm-store-ts)

- Subject: algorithm
- Concern: store
- Layer: application
- 67 lines of code
- 15 definitions
- 2 call edges

[architecture.store.ts](#file-context-core-stores-architecture-store-ts)

- Subject: architecture
- Concern: store
- Layer: application
- 77 lines of code
- 15 definitions
- 5 call edges

[check.store.ts](#file-context-core-stores-check-store-ts)

- Subject: check
- Concern: store
- Layer: application
- 25 lines of code
- 7 definitions
- 1 call edges

[lexicon.store.ts](#file-context-core-stores-lexicon-store-ts)

- Subject: lexicon
- Concern: store
- Layer: application
- 28 lines of code
- 6 definitions
- 4 call edges

[ontology.store.ts](#file-context-core-stores-ontology-store-ts)

- Subject: ontology
- Concern: store
- Layer: application
- 37 lines of code
- 13 definitions
- 1 call edges

[root](#folder-context) [core](#folder-context-core) [stores](#folder-context-core-stores)

## algorithm.store.ts

- Subject: algorithm
- Concern: store
- Layer: application

### Stats

Files 1

Lines of code 67

Blank lines 8

Bytes 2928

Definitions 15

Exported 15

Callable 1

Call edges 2

isolated flow 14

entry flow 1

Findings no anomalies

constructor:28
**entry** · `in 0` · `out 2`
calls: [loadBundledSymbols](37-Anatomy.GovLab-Context#file-context-core-loaders-algorithm-loader-ts), [loadContracts](37-Anatomy.GovLab-Context#file-context-core-loaders-algorithm-loader-ts)
called by: none

AlgorithmStore:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

symbolIndex:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

logger:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

symbols:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

byForce:42
**isolated** · `in 0` · `out 0`
calls: none
called by: none

resolveClosure:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

byId:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

seed:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

order:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

contract:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

cluster:61
**isolated** · `in 0` · `out 0`
calls: none
called by: none

joinConcerns:63
**isolated** · `in 0` · `out 0`
calls: none
called by: none

validateOntology:65
**isolated** · `in 0` · `out 0`
calls: none
called by: none

base:66
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 248 steps

### Syntax kinds

identifier 77

property_identifier 44

member_expression 26

import_specifier 24

arguments 21

call_expression 20

type_identifier 14

formal_parameters 13

### Once only

program 1

export_statement 1

class_declaration 1

class_heritage 1

extends_clause 1

type_arguments 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.66995d33f7fce1f28287d051f7ff5d4622b81dfe4e469c13a0da082ef1b7c652.generated.txt)

[root](#folder-context) [core](#folder-context-core) [stores](#folder-context-core-stores)

## architecture.store.ts

- Subject: architecture
- Concern: store
- Layer: application

### Stats

Files 1

Lines of code 77

Blank lines 6

Bytes 3528

Definitions 15

Exported 10

Callable 5

Call edges 5

isolated flow 11

entry flow 2

leaf flow 2

Findings no anomalies

dedupeEdges:23
**leaf** · `in 1` · `out 0`
calls: none
called by: [flatEdge](37-Anatomy.GovLab-Context#file-context-core-stores-architecture-store-ts)

base:47
**leaf** · `in 1` · `out 0`
calls: none
called by: [constructor](37-Anatomy.GovLab-Context#file-context-core-stores-architecture-store-ts)

constructor:39
**entry** · `in 0` · `out 4`
calls: [slugify](37-Anatomy.GovLab-Context#file-context-core-converters-identifier-converter-ts), [slugify](37-Anatomy.GovLab-Context#file-context-core-converters-identifier-converter-ts), [loadPrinciples](37-Anatomy.GovLab-Context#file-context-core-loaders-architecture-loader-ts), [base](37-Anatomy.GovLab-Context#file-context-core-stores-architecture-store-ts)
called by: none

flatEdge:62
**entry** · `in 0` · `out 1`
calls: [dedupeEdges](37-Anatomy.GovLab-Context#file-context-core-stores-architecture-store-ts)
called by: none

edgesOf:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

seen:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

out:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

key:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ArchitectureStore:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

resolveId:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

aliasByKey:48
**isolated** · `in 0` · `out 0`
calls: none
called by: none

resolve:57
**isolated** · `in 0` · `out 0`
calls: none
called by: none

selected:58
**isolated** · `in 0` · `out 0`
calls: none
called by: none

resolveEdge:61
**isolated** · `in 0` · `out 0`
calls: none
called by: none

validateOntology:82
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 301 steps

### Syntax kinds

identifier 112

property_identifier 52

member_expression 31

arguments 30

call_expression 27

import_specifier 19

pair 17

type_annotation 16

### Once only

program 1

object_pattern 1

ternary_expression 1

if_statement 1

export_statement 1

class_declaration 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.3ed6825edfad260e67aa0219e412fd5ac63e9750aa3f8546c5107ed6623b3fb1.generated.txt)

[root](#folder-context) [core](#folder-context-core) [stores](#folder-context-core-stores)

## check.store.ts

- Subject: check
- Concern: store
- Layer: application

### Stats

Files 1

Lines of code 25

Blank lines 4

Bytes 999

Definitions 7

Exported 7

Callable 3

Call edges 1

isolated flow 6

entry flow 1

Findings no anomalies

checkOf:23
**entry** · `in 0` · `out 1`
calls: [mergeCheck](37-Anatomy.GovLab-Context#file-context-core-converters-check-converter-ts)
called by: none

CheckTable:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

#byKind:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

#byRecord:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

forKind:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

forRecord:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

facet:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 88 steps

### Syntax kinds

identifier 32

predefined_type 11

type_annotation 10

arguments 9

member_expression 8

property_identifier 7

required_parameter 7

call_expression 7

### Once only

program 1

export_statement 1

class_declaration 1

class_body 1

union_type 1

literal_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.90b7b580b9895208e003ef5d27077bb84be6008236e6c568e69195012834c5bb.generated.txt)

[root](#folder-context) [core](#folder-context-core) [stores](#folder-context-core-stores)

## lexicon.store.ts

- Subject: lexicon
- Concern: store
- Layer: application

### Stats

Files 1

Lines of code 28

Blank lines 3

Bytes 1404

Definitions 6

Exported 6

Callable 1

Call edges 4

isolated flow 4

entry flow 1

leaf flow 1

Findings no anomalies

base:20
**leaf** · `in 1` · `out 0`
calls: none
called by: [constructor](37-Anatomy.GovLab-Context#file-context-core-stores-lexicon-store-ts)

constructor:12
**entry** · `in 0` · `out 4`
calls: [slugify](37-Anatomy.GovLab-Context#file-context-core-converters-identifier-converter-ts), [slugify](37-Anatomy.GovLab-Context#file-context-core-converters-identifier-converter-ts), [loadTerms](37-Anatomy.GovLab-Context#file-context-core-loaders-lexicon-loader-ts), [base](37-Anatomy.GovLab-Context#file-context-core-stores-lexicon-store-ts)
called by: none

LexiconStore:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

resolveId:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

aliasByKey:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

resolve:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 119 steps

### Syntax kinds

identifier 44

property_identifier 21

member_expression 14

arguments 12

import_specifier 10

call_expression 10

import_statement 7

import_clause 7

### Once only

program 1

export_statement 1

class_declaration 1

class_heritage 1

extends_clause 1

implements_clause 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.5135941e95c1c7b1e0df3b50b1e07fcad98ee496e86993eb89f9f0b791276643.generated.txt)

[root](#folder-context) [core](#folder-context-core) [stores](#folder-context-core-stores)

## ontology.store.ts

- Subject: ontology
- Concern: store
- Layer: application

### Stats

Files 1

Lines of code 37

Blank lines 10

Bytes 1546

Definitions 13

Exported 13

Callable 9

Call edges 1

isolated flow 12

entry flow 1

Findings no anomalies

constructor:10
**entry** · `in 0` · `out 1`
calls: [createOntology](37-Anatomy.GovLab-Context#file-context-core-factories-ontology-factory-ts)
called by: none

BaseOntology:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ontology:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

matchesFilter:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

audit:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

attributions:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

unreadKeys:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

get:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

all:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ids:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

index:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

query:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

validateEdges:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 174 steps

### Syntax kinds

property_identifier 40

identifier 30

member_expression 25

type_identifier 23

type_annotation 21

formal_parameters 13

accessibility_modifier 12

this 12

### Once only

program 1

export_statement 1

abstract_class_declaration 1

type_parameters 1

constraint 1

class_body 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.e1d7a979dac621f87745b4ebaafd4f0e04c3c32a94b5fbcd1e06e17029a751c6.generated.txt)

[root](#folder-context) [core](#folder-context-core)

## validators

A **concern** on the **processing** layer holding **24** files, **2127** lines of code, **378** definitions and **226** call edges.

### Stats

Files 24

Lines of code 2127

Blank lines 197

Bytes 94141

Definitions 378

Exported 116

Callable 173

Call edges 226

isolated flow 239

relay flow 60

leaf flow 54

entry flow 25

Findings no anomalies

the folder's walk 9287 steps

### Files

[algorithm.derivation.validator.ts](#file-context-core-validators-algorithm-derivation-validator-ts)

- Subject: algorithm
- Concern: validator
- Variant: derivation
- Layer: processing
- 56 lines of code
- 13 definitions
- 4 call edges

[algorithm.reason.validator.ts](#file-context-core-validators-algorithm-reason-validator-ts)

- Subject: algorithm
- Concern: validator
- Variant: reason
- Layer: processing
- 140 lines of code
- 25 definitions
- 13 call edges

[algorithm.reference.validator.ts](#file-context-core-validators-algorithm-reference-validator-ts)

- Subject: algorithm
- Concern: validator
- Variant: reference
- Layer: processing
- 49 lines of code
- 7 definitions
- 1 call edges

[algorithm.validator.ts](#file-context-core-validators-algorithm-validator-ts)

- Subject: algorithm
- Concern: validator
- Layer: processing
- 126 lines of code
- 31 definitions
- 3 call edges

[alias.validator.ts](#file-context-core-validators-alias-validator-ts)

- Subject: alias
- Concern: validator
- Layer: processing
- 183 lines of code
- 20 definitions
- 39 call edges

[architecture.validator.ts](#file-context-core-validators-architecture-validator-ts)

- Subject: architecture
- Concern: validator
- Layer: processing
- 48 lines of code
- 7 definitions
- 4 call edges

[check.validator.ts](#file-context-core-validators-check-validator-ts)

- Subject: check
- Concern: validator
- Layer: processing
- 48 lines of code
- 12 definitions
- 0 call edges

[concept.validator.ts](#file-context-core-validators-concept-validator-ts)

- Subject: concept
- Concern: validator
- Layer: processing
- 17 lines of code
- 3 definitions
- 0 call edges

[document.validator.ts](#file-context-core-validators-document-validator-ts)

- Subject: document
- Concern: validator
- Layer: processing
- 104 lines of code
- 22 definitions
- 3 call edges

[exemplar.validator.ts](#file-context-core-validators-exemplar-validator-ts)

- Subject: exemplar
- Concern: validator
- Layer: processing
- 24 lines of code
- 5 definitions
- 1 call edges

[field.validator.ts](#file-context-core-validators-field-validator-ts)

- Subject: field
- Concern: validator
- Layer: processing
- 78 lines of code
- 11 definitions
- 11 call edges

[grammar.reference.validator.ts](#file-context-core-validators-grammar-reference-validator-ts)

- Subject: grammar
- Concern: validator
- Variant: reference
- Layer: processing
- 59 lines of code
- 9 definitions
- 6 call edges

[grammar.validator.ts](#file-context-core-validators-grammar-validator-ts)

- Subject: grammar
- Concern: validator
- Layer: processing
- 89 lines of code
- 17 definitions
- 5 call edges

[kind.validator.ts](#file-context-core-validators-kind-validator-ts)

- Subject: kind
- Concern: validator
- Layer: processing
- 104 lines of code
- 14 definitions
- 8 call edges

[lexicon.validator.ts](#file-context-core-validators-lexicon-validator-ts)

- Subject: lexicon
- Concern: validator
- Layer: processing
- 115 lines of code
- 20 definitions
- 28 call edges

[node.validator.ts](#file-context-core-validators-node-validator-ts)

- Subject: node
- Concern: validator
- Layer: processing
- 131 lines of code
- 28 definitions
- 12 call edges

[ontology.validator.ts](#file-context-core-validators-ontology-validator-ts)

- Subject: ontology
- Concern: validator
- Layer: processing
- 174 lines of code
- 19 definitions
- 42 call edges

[reason.reference.validator.ts](#file-context-core-validators-reason-reference-validator-ts)

- Subject: reason
- Concern: validator
- Variant: reference
- Layer: processing
- 73 lines of code
- 9 definitions
- 7 call edges

[reason.validator.ts](#file-context-core-validators-reason-validator-ts)

- Subject: reason
- Concern: validator
- Layer: processing
- 146 lines of code
- 30 definitions
- 4 call edges

[record.validator.ts](#file-context-core-validators-record-validator-ts)

- Subject: record
- Concern: validator
- Layer: processing
- 159 lines of code
- 33 definitions
- 11 call edges

[repair.validator.ts](#file-context-core-validators-repair-validator-ts)

- Subject: repair
- Concern: validator
- Layer: processing
- 62 lines of code
- 17 definitions
- 3 call edges

[syntax.validator.ts](#file-context-core-validators-syntax-validator-ts)

- Subject: syntax
- Concern: validator
- Layer: processing
- 79 lines of code
- 14 definitions
- 16 call edges

[tension.validator.ts](#file-context-core-validators-tension-validator-ts)

- Subject: tension
- Concern: validator
- Layer: processing
- 29 lines of code
- 5 definitions
- 3 call edges

[vocabulary.validator.ts](#file-context-core-validators-vocabulary-validator-ts)

- Subject: vocabulary
- Concern: validator
- Layer: processing
- 34 lines of code
- 7 definitions
- 2 call edges

[root](#folder-context) [core](#folder-context-core) [validators](#folder-context-core-validators)

## algorithm.derivation.validator.ts

- Subject: algorithm
- Concern: validator
- Variant: derivation
- Layer: processing

### Stats

Files 1

Lines of code 56

Blank lines 7

Bytes 2192

Definitions 13

Exported 3

Callable 4

Call edges 4

isolated flow 9

entry flow 2

leaf flow 2

Findings no anomalies

isKernelContract:50
**leaf** · `in 1` · `out 0`
calls: none
called by: [isStagedProcess](37-Anatomy.GovLab-Context#file-context-core-validators-algorithm-reason-validator-ts)

derivationMapDefectsOf:54
**leaf** · `in 1` · `out 0`
calls: none
called by: [gatherReasonNative](37-Anatomy.GovLab-Context#file-context-core-validators-algorithm-reason-validator-ts)

entryDefect:21
**entry** · `in 0` · `out 3`
calls: [derivationSelfMapped](37-Anatomy.GovLab-Context#file-context-configuration-strings-algorithm-strings-ts), [derivationUnknownRecord](37-Anatomy.GovLab-Context#file-context-configuration-strings-algorithm-strings-ts), [derivationUnknownStage](37-Anatomy.GovLab-Context#file-context-configuration-strings-algorithm-strings-ts)
called by: none

derivationMapDefect:31
**entry** · `in 0` · `out 1`
calls: [derivationUnstaged](37-Anatomy.GovLab-Context#file-context-configuration-strings-algorithm-strings-ts)
called by: none

DerivationFaces:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MapCheck:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MANDATORY_STAGES:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

map:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

check:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

first:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

covered:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

missing:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

defect:60
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 219 steps

### Syntax kinds

identifier 78

property_identifier 38

member_expression 28

type_annotation 22

arguments 16

required_parameter 15

call_expression 15

type_identifier 14

### Once only

program 1

function_type 1

undefined 1

new_expression 1

readonly_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.1763d1cbf972b43a52f43b97adbc9e9f786ce8d504164a3b949b1a9742e5d2d9.generated.txt)

[root](#folder-context) [core](#folder-context-core) [validators](#folder-context-core-validators)

## algorithm.reason.validator.ts

- Subject: algorithm
- Concern: validator
- Variant: reason
- Layer: processing

### Stats

Files 1

Lines of code 140

Blank lines 17

Bytes 6203

Definitions 25

Exported 3

Callable 14

Call edges 13

isolated flow 15

leaf flow 6

entry flow 2

relay flow 2

Findings no anomalies

idsWhere:109
**leaf** · `in 4` · `out 0`
calls: none
called by: [gatherReasonNative](37-Anatomy.GovLab-Context#file-context-core-validators-algorithm-reason-validator-ts), [gatherReasonNative](37-Anatomy.GovLab-Context#file-context-core-validators-algorithm-reason-validator-ts), [gatherReasonNative](37-Anatomy.GovLab-Context#file-context-core-validators-algorithm-reason-validator-ts), [gatherReasonNative](37-Anatomy.GovLab-Context#file-context-core-validators-algorithm-reason-validator-ts)

yieldsShapeMismatchOf:68
**relay** · `in 1` · `out 1`
calls: [tokenizeShape](37-Anatomy.GovLab-Context#file-context-core-validators-algorithm-reason-validator-ts)
called by: [gatherReasonNative](37-Anatomy.GovLab-Context#file-context-core-validators-algorithm-reason-validator-ts)

isStagedProcess:101
**relay** · `in 1` · `out 1`
calls: [isKernelContract](37-Anatomy.GovLab-Context#file-context-core-validators-algorithm-derivation-validator-ts)
called by: [isUnstaged](37-Anatomy.GovLab-Context#file-context-core-validators-algorithm-reason-validator-ts)

groundsDerivationLoop:25
**leaf** · `in 1` · `out 0`
calls: none
called by: [gatherReasonNative](37-Anatomy.GovLab-Context#file-context-core-validators-algorithm-reason-validator-ts)

duplicateLoopGroundingsOf:29
**leaf** · `in 1` · `out 0`
calls: none
called by: [gatherReasonNative](37-Anatomy.GovLab-Context#file-context-core-validators-algorithm-reason-validator-ts)

tokenizeShape:42
**leaf** · `in 1` · `out 0`
calls: none
called by: [yieldsShapeMismatchOf](37-Anatomy.GovLab-Context#file-context-core-validators-algorithm-reason-validator-ts)

stageAxisMismatchOf:55
**leaf** · `in 1` · `out 0`
calls: none
called by: [gatherReasonNative](37-Anatomy.GovLab-Context#file-context-core-validators-algorithm-reason-validator-ts)

lacksStageOrAxis:97
**leaf** · `in 1` · `out 0`
calls: none
called by: [isUnstaged](37-Anatomy.GovLab-Context#file-context-core-validators-algorithm-reason-validator-ts)

gatherReasonNative:119
**entry** · `in 0` · `out 9`
calls: [derivationMapDefectsOf](37-Anatomy.GovLab-Context#file-context-core-validators-algorithm-derivation-validator-ts), [duplicateLoopGroundingsOf](37-Anatomy.GovLab-Context#file-context-core-validators-algorithm-reason-validator-ts), [groundsDerivationLoop](37-Anatomy.GovLab-Context#file-context-core-validators-algorithm-reason-validator-ts), [idsWhere](37-Anatomy.GovLab-Context#file-context-core-validators-algorithm-reason-validator-ts), [idsWhere](37-Anatomy.GovLab-Context#file-context-core-validators-algorithm-reason-validator-ts), [idsWhere](37-Anatomy.GovLab-Context#file-context-core-validators-algorithm-reason-validator-ts), [idsWhere](37-Anatomy.GovLab-Context#file-context-core-validators-algorithm-reason-validator-ts), [stageAxisMismatchOf](37-Anatomy.GovLab-Context#file-context-core-validators-algorithm-reason-validator-ts), [yieldsShapeMismatchOf](37-Anatomy.GovLab-Context#file-context-core-validators-algorithm-reason-validator-ts)
called by: none

isUnstaged:105
**entry** · `in 0` · `out 2`
calls: [isStagedProcess](37-Anatomy.GovLab-Context#file-context-core-validators-algorithm-reason-validator-ts), [lacksStageOrAxis](37-Anatomy.GovLab-Context#file-context-core-validators-algorithm-reason-validator-ts)
called by: none

NativeReasonFaces:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NativeIssues:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DERIVATION_LOOP_GROUND:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

KERNEL_SUFFIX:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SHAPE_SEPARATOR:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

byName:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

byDomain:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

stageAxisMap:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

expected:62
**isolated** · `in 0` · `out 0`
calls: none
called by: none

mathType:72
**isolated** · `in 0` · `out 0`
calls: none
called by: none

allowed:76
**isolated** · `in 0` · `out 0`
calls: none
called by: none

isUntyped:89
**isolated** · `in 0` · `out 0`
calls: none
called by: none

reasonNativeIssuesOf:153
**isolated** · `in 0` · `out 0`
calls: none
called by: none

issues:154
**isolated** · `in 0` · `out 0`
calls: none
called by: none

subtotal:155
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 592 steps

### Syntax kinds

identifier 217

property_identifier 131

member_expression 95

arguments 56

call_expression 53

type_annotation 49

required_parameter 42

binary_expression 42

### Once only

program 1

interface_declaration 1

interface_body 1

union_type 1

type_alias_declaration 1

for_in_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.bbeea782287c115b1a28532213b1205bb308b93ec12910f72f4fefb59d486113.generated.txt)

[root](#folder-context) [core](#folder-context-core) [validators](#folder-context-core-validators)

## algorithm.reference.validator.ts

- Subject: algorithm
- Concern: validator
- Variant: reference
- Layer: processing

### Stats

Files 1

Lines of code 49

Blank lines 3

Bytes 2031

Definitions 7

Exported 7

Callable 3

Call edges 1

isolated flow 4

leaf flow 2

relay flow 1

Findings no anomalies

unresolvedGrammarGroundsOf:25
**relay** · `in 1` · `out 1`
calls: [kindRefResolves](37-Anatomy.GovLab-Context#file-context-core-resolvers-reference-resolver-ts)
called by: [partsOf](37-Anatomy.GovLab-Context#file-context-core-validators-ontology-validator-ts)

ungroundedGatesOf:10
**leaf** · `in 1` · `out 0`
calls: none
called by: [partsOf](37-Anatomy.GovLab-Context#file-context-core-validators-ontology-validator-ts)

ambiguousReasonRefsOf:41
**leaf** · `in 1` · `out 0`
calls: none
called by: [partsOf](37-Anatomy.GovLab-Context#file-context-core-validators-ontology-validator-ts)

id:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

kindMembers:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

bare:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

kinds:48
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 197 steps

### Syntax kinds

identifier 67

property_identifier 44

member_expression 35

call_expression 23

arguments 23

type_annotation 13

formal_parameters 12

required_parameter 12

### Once only

program 1

function_type 1

template_string 1

null 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.b3bede19eba8a518e7d715eda186b76255b3765fd2da6c22d579bddaea259590.generated.txt)

[root](#folder-context) [core](#folder-context-core) [validators](#folder-context-core-validators)

## algorithm.validator.ts

- Subject: algorithm
- Concern: validator
- Layer: processing

### Stats

Files 1

Lines of code 126

Blank lines 12

Bytes 5578

Definitions 31

Exported 8

Callable 9

Call edges 3

isolated flow 26

leaf flow 3

entry flow 2

Findings no anomalies

groupSymbolsByGrammar:39
**leaf** · `in 1` · `out 0`
calls: none
called by: [intraGrammarDivergentOf](37-Anatomy.GovLab-Context#file-context-core-validators-algorithm-validator-ts)

titleTokens:68
**leaf** · `in 1` · `out 0`
calls: none
called by: [crossCatalogRedundancyOf](37-Anatomy.GovLab-Context#file-context-core-validators-algorithm-validator-ts)

tokenOverlap:78
**leaf** · `in 1` · `out 0`
calls: none
called by: [crossCatalogRedundancyOf](37-Anatomy.GovLab-Context#file-context-core-validators-algorithm-validator-ts)

crossCatalogRedundancyOf:82
**entry** · `in 0` · `out 2`
calls: [titleTokens](37-Anatomy.GovLab-Context#file-context-core-validators-algorithm-validator-ts), [tokenOverlap](37-Anatomy.GovLab-Context#file-context-core-validators-algorithm-validator-ts)
called by: none

intraGrammarDivergentOf:56
**entry** · `in 0` · `out 1`
calls: [groupSymbolsByGrammar](37-Anatomy.GovLab-Context#file-context-core-validators-algorithm-validator-ts)
called by: none

IntegrityFaces:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GrammarSymbolSite:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CROSS_CATALOG_A:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CROSS_CATALOG_B:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TITLE_STOPWORDS:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TITLE_OVERLAP_MIN:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MIN_TOKEN_LENGTH:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WORD_SEPARATOR:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

byName:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

byGrammar:42
**isolated** · `in 0` · `out 0`
calls: none
called by: none

grammar:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

site:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

catalogA:83
**isolated** · `in 0` · `out 0`
calls: none
called by: none

catalogB:84
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tokensA:87
**isolated** · `in 0` · `out 0`
calls: none
called by: none

declaresDistinct:95
**isolated** · `in 0` · `out 0`
calls: none
called by: none

invalidDistinctDeclarationsOf:99
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ids:102
**isolated** · `in 0` · `out 0`
calls: none
called by: none

integrityIssuesOf:115
**isolated** · `in 0` · `out 0`
calls: none
called by: none

intraGrammarDivergentSymbols:116
**isolated** · `in 0` · `out 0`
calls: none
called by: none

byId:117
**isolated** · `in 0` · `out 0`
calls: none
called by: none

crossCatalogRedundancy:118
**isolated** · `in 0` · `out 0`
calls: none
called by: none

invalidDistinctDeclarations:121
**isolated** · `in 0` · `out 0`
calls: none
called by: none

generatedIndex:122
**isolated** · `in 0` · `out 0`
calls: none
called by: none

committedIndex:123
**isolated** · `in 0` · `out 0`
calls: none
called by: none

symbolIndexStale:124
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 571 steps

### Syntax kinds

identifier 196

property_identifier 129

member_expression 108

arguments 68

call_expression 60

required_parameter 33

formal_parameters 30

type_annotation 29

### Once only

program 1

union_type 1

undefined 1

optional_chain 1

if_statement 1

export_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.6446c19f9a63e12b44a575e20695ef7be35a23cc01bbe5f9a2e31081ac30acbe.generated.txt)

[root](#folder-context) [core](#folder-context-core) [validators](#folder-context-core-validators)

## alias.validator.ts

- Subject: alias
- Concern: validator
- Layer: processing

### Stats

Files 1

Lines of code 183

Blank lines 11

Bytes 7278

Definitions 20

Exported 4

Callable 12

Call edges 39

isolated flow 8

relay flow 7

leaf flow 3

entry flow 2

Findings no anomalies

kinded:32
**relay** · `in 17` · `out 1`
calls: [holder](37-Anatomy.GovLab-Context#file-context-core-validators-alias-validator-ts)
called by: [reasonHolders](37-Anatomy.GovLab-Context#file-context-core-validators-alias-validator-ts), [reasonHolders](37-Anatomy.GovLab-Context#file-context-core-validators-alias-validator-ts), [reasonHolders](37-Anatomy.GovLab-Context#file-context-core-validators-alias-validator-ts), [reasonHolders](37-Anatomy.GovLab-Context#file-context-core-validators-alias-validator-ts), [reasonHolders](37-Anatomy.GovLab-Context#file-context-core-validators-alias-validator-ts), [reasonHolders](37-Anatomy.GovLab-Context#file-context-core-validators-alias-validator-ts), [reasonHolders](37-Anatomy.GovLab-Context#file-context-core-validators-alias-validator-ts), [reasonHolders](37-Anatomy.GovLab-Context#file-context-core-validators-alias-validator-ts), [reasonHolders](37-Anatomy.GovLab-Context#file-context-core-validators-alias-validator-ts), [reasonHolders](37-Anatomy.GovLab-Context#file-context-core-validators-alias-validator-ts), [reasonHolders](37-Anatomy.GovLab-Context#file-context-core-validators-alias-validator-ts), [reasonHolders](37-Anatomy.GovLab-Context#file-context-core-validators-alias-validator-ts), [reasonHolders](37-Anatomy.GovLab-Context#file-context-core-validators-alias-validator-ts), [reasonHolders](37-Anatomy.GovLab-Context#file-context-core-validators-alias-validator-ts), [reasonHolders](37-Anatomy.GovLab-Context#file-context-core-validators-alias-validator-ts), [reasonHolders](37-Anatomy.GovLab-Context#file-context-core-validators-alias-validator-ts), [reasonHolders](37-Anatomy.GovLab-Context#file-context-core-validators-alias-validator-ts)

holder:14
**leaf** · `in 8` · `out 0`
calls: none
called by: [aliasHoldersOf](37-Anatomy.GovLab-Context#file-context-core-validators-alias-validator-ts), [aliasHoldersOf](37-Anatomy.GovLab-Context#file-context-core-validators-alias-validator-ts), [aliasHoldersOf](37-Anatomy.GovLab-Context#file-context-core-validators-alias-validator-ts), [kinded](37-Anatomy.GovLab-Context#file-context-core-validators-alias-validator-ts), [pagHolders](37-Anatomy.GovLab-Context#file-context-core-validators-alias-validator-ts), [pagHolders](37-Anatomy.GovLab-Context#file-context-core-validators-alias-validator-ts), [pagHolders](37-Anatomy.GovLab-Context#file-context-core-validators-alias-validator-ts), [pagHolders](37-Anatomy.GovLab-Context#file-context-core-validators-alias-validator-ts)

at:69
**leaf** · `in 4` · `out 0`
calls: none
called by: [pagHolders](37-Anatomy.GovLab-Context#file-context-core-validators-alias-validator-ts), [pagHolders](37-Anatomy.GovLab-Context#file-context-core-validators-alias-validator-ts), [pagHolders](37-Anatomy.GovLab-Context#file-context-core-validators-alias-validator-ts), [pagHolders](37-Anatomy.GovLab-Context#file-context-core-validators-alias-validator-ts)

reasonHolders:30
**relay** · `in 1` · `out 17`
calls: [kinded](37-Anatomy.GovLab-Context#file-context-core-validators-alias-validator-ts), [kinded](37-Anatomy.GovLab-Context#file-context-core-validators-alias-validator-ts), [kinded](37-Anatomy.GovLab-Context#file-context-core-validators-alias-validator-ts), [kinded](37-Anatomy.GovLab-Context#file-context-core-validators-alias-validator-ts), [kinded](37-Anatomy.GovLab-Context#file-context-core-validators-alias-validator-ts), [kinded](37-Anatomy.GovLab-Context#file-context-core-validators-alias-validator-ts), [kinded](37-Anatomy.GovLab-Context#file-context-core-validators-alias-validator-ts), [kinded](37-Anatomy.GovLab-Context#file-context-core-validators-alias-validator-ts), [kinded](37-Anatomy.GovLab-Context#file-context-core-validators-alias-validator-ts), [kinded](37-Anatomy.GovLab-Context#file-context-core-validators-alias-validator-ts), [kinded](37-Anatomy.GovLab-Context#file-context-core-validators-alias-validator-ts), [kinded](37-Anatomy.GovLab-Context#file-context-core-validators-alias-validator-ts), [kinded](37-Anatomy.GovLab-Context#file-context-core-validators-alias-validator-ts), [kinded](37-Anatomy.GovLab-Context#file-context-core-validators-alias-validator-ts), [kinded](37-Anatomy.GovLab-Context#file-context-core-validators-alias-validator-ts), [kinded](37-Anatomy.GovLab-Context#file-context-core-validators-alias-validator-ts), [kinded](37-Anatomy.GovLab-Context#file-context-core-validators-alias-validator-ts)
called by: [aliasHoldersOf](37-Anatomy.GovLab-Context#file-context-core-validators-alias-validator-ts)

pagHolders:67
**relay** · `in 1` · `out 8`
calls: [at](37-Anatomy.GovLab-Context#file-context-core-validators-alias-validator-ts), [at](37-Anatomy.GovLab-Context#file-context-core-validators-alias-validator-ts), [at](37-Anatomy.GovLab-Context#file-context-core-validators-alias-validator-ts), [at](37-Anatomy.GovLab-Context#file-context-core-validators-alias-validator-ts), [holder](37-Anatomy.GovLab-Context#file-context-core-validators-alias-validator-ts), [holder](37-Anatomy.GovLab-Context#file-context-core-validators-alias-validator-ts), [holder](37-Anatomy.GovLab-Context#file-context-core-validators-alias-validator-ts), [holder](37-Anatomy.GovLab-Context#file-context-core-validators-alias-validator-ts)
called by: [aliasHoldersOf](37-Anatomy.GovLab-Context#file-context-core-validators-alias-validator-ts)

aliasHoldersOf:92
**relay** · `in 1` · `out 5`
calls: [holder](37-Anatomy.GovLab-Context#file-context-core-validators-alias-validator-ts), [holder](37-Anatomy.GovLab-Context#file-context-core-validators-alias-validator-ts), [holder](37-Anatomy.GovLab-Context#file-context-core-validators-alias-validator-ts), [pagHolders](37-Anatomy.GovLab-Context#file-context-core-validators-alias-validator-ts), [reasonHolders](37-Anatomy.GovLab-Context#file-context-core-validators-alias-validator-ts)
called by: [partsOf](37-Anatomy.GovLab-Context#file-context-core-validators-ontology-validator-ts)

scopedKey:134
**relay** · `in 1` · `out 1`
calls: [nameKeyOf](37-Anatomy.GovLab-Context#file-context-core-converters-identifier-converter-ts)
called by: [keyedHolders](37-Anatomy.GovLab-Context#file-context-core-validators-alias-validator-ts)

collisionOf:148
**relay** · `in 1` · `out 1`
calls: [aliasCollides](37-Anatomy.GovLab-Context#file-context-configuration-strings-validation-strings-ts)
called by: [defectOf](37-Anatomy.GovLab-Context#file-context-core-validators-alias-validator-ts)

aliasDefectsOf:185
**relay** · `in 1` · `out 1`
calls: [nameDefectsOf](37-Anatomy.GovLab-Context#file-context-core-validators-alias-validator-ts)
called by: [partsOf](37-Anatomy.GovLab-Context#file-context-core-validators-ontology-validator-ts)

nameDefectsOf:177
**leaf** · `in 1` · `out 0`
calls: none
called by: [aliasDefectsOf](37-Anatomy.GovLab-Context#file-context-core-validators-alias-validator-ts)

defectOf:159
**entry** · `in 0` · `out 4`
calls: [nameKeyOf](37-Anatomy.GovLab-Context#file-context-core-converters-identifier-converter-ts), [nameKeyOf](37-Anatomy.GovLab-Context#file-context-core-converters-identifier-converter-ts), [slugify](37-Anatomy.GovLab-Context#file-context-core-converters-identifier-converter-ts), [collisionOf](37-Anatomy.GovLab-Context#file-context-core-validators-alias-validator-ts)
called by: none

keyedHolders:138
**entry** · `in 0` · `out 1`
calls: [scopedKey](37-Anatomy.GovLab-Context#file-context-core-validators-alias-validator-ts)
called by: none

KIND_SEPARATOR:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ reason }:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ pag }:68
**isolated** · `in 0` · `out 0`
calls: none
called by: none

others:153
**isolated** · `in 0` · `out 0`
calls: none
called by: none

slug:164
**isolated** · `in 0` · `out 0`
calls: none
called by: none

byKey:178
**isolated** · `in 0` · `out 0`
calls: none
called by: none

keyed:186
**isolated** · `in 0` · `out 0`
calls: none
called by: none

reason:190
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 730 steps

### Syntax kinds

identifier 290

property_identifier 121

member_expression 113

arguments 99

call_expression 95

required_parameter 53

formal_parameters 49

string_fragment 46

### Once only

program 1

parenthesized_type 1

type_predicate_annotation 1

type_predicate 1

type_parameters 1

type_parameter 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.97ff1d11b3b918926ee1a8d18a32fda58d4a47ea6e5763dea7d5bd894ac5c8d5.generated.txt)

[root](#folder-context) [core](#folder-context-core) [validators](#folder-context-core-validators)

## architecture.validator.ts

- Subject: architecture
- Concern: validator
- Layer: processing

### Stats

Files 1

Lines of code 48

Blank lines 5

Bytes 2437

Definitions 7

Exported 6

Callable 4

Call edges 4

isolated flow 3

relay flow 3

leaf flow 1

Findings no anomalies

unreachableAntiPatternsOf:25
**relay** · `in 1` · `out 2`
calls: [slugify](37-Anatomy.GovLab-Context#file-context-core-converters-identifier-converter-ts), [slugify](37-Anatomy.GovLab-Context#file-context-core-converters-identifier-converter-ts)
called by: [partsOf](37-Anatomy.GovLab-Context#file-context-core-validators-ontology-validator-ts)

unresolvedExpressionsOf:13
**relay** · `in 1` · `out 1`
calls: [resolveTarget](37-Anatomy.GovLab-Context#file-context-core-resolvers-reference-resolver-ts)
called by: [partsOf](37-Anatomy.GovLab-Context#file-context-core-validators-ontology-validator-ts)

invalidSeveritiesOf:48
**relay** · `in 1` · `out 1`
calls: [conditionalSeverityNeeded](37-Anatomy.GovLab-Context#file-context-configuration-strings-validation-strings-ts)
called by: [partsOf](37-Anatomy.GovLab-Context#file-context-core-validators-ontology-validator-ts)

crossFaceCollisions:43
**leaf** · `in 1` · `out 0`
calls: none
called by: [partsOf](37-Anatomy.GovLab-Context#file-context-core-validators-ontology-validator-ts)

ExpressionFaces:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

conflictsTargets:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

archIdSet:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 219 steps

### Syntax kinds

identifier 75

property_identifier 43

member_expression 34

arguments 30

call_expression 28

required_parameter 18

formal_parameters 17

type_annotation 15

### Once only

program 1

type_alias_declaration 1

intersection_type 1

function_type 1

readonly_type 1

array 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.5840d1c2757b6a265d3ca627d14e1d9c6202e9c95742f4bd6a465dbee588ff07.generated.txt)

[root](#folder-context) [core](#folder-context-core) [validators](#folder-context-core-validators)

## check.validator.ts

- Subject: check
- Concern: validator
- Layer: processing

### Stats

Files 1

Lines of code 48

Blank lines 6

Bytes 2445

Definitions 12

Exported 5

Callable 4

Call edges 0

isolated flow 11

leaf flow 1

Findings no anomalies

checkDeclarationDefectsOf:29
**leaf** · `in 1` · `out 0`
calls: none
called by: [checkGapsOf](37-Anatomy.GovLab-Context#file-context-core-analyzers-check-analyzer-ts)

ARCH_PREFIX:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LEX_PREFIX:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

INVARIANT_PREFIX:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

isAntiPattern:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

isPositive:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

record:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

OF_KIND:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

resolves:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

resolved:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

declaringChecksOf:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

declaring:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 220 steps

### Syntax kinds

identifier 94

property_identifier 28

member_expression 25

arguments 18

call_expression 17

type_annotation 14

required_parameter 13

lexical_declaration 12

### Once only

program 1

optional_chain 1

if_statement 1

function_type 1

ternary_expression 1

new_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.b14261fc9c6fed644839d0c1786584ddeeaa1988fa6547b7b3326cc730645773.generated.txt)

[root](#folder-context) [core](#folder-context-core) [validators](#folder-context-core-validators)

## concept.validator.ts

- Subject: concept
- Concern: validator
- Layer: processing

### Stats

Files 1

Lines of code 17

Blank lines 2

Bytes 831

Definitions 3

Exported 3

Callable 2

Call edges 0

leaf flow 2

isolated flow 1

Findings no anomalies

unresolvedConceptRefsOf:4
**leaf** · `in 1` · `out 0`
calls: none
called by: [partsOf](37-Anatomy.GovLab-Context#file-context-core-validators-ontology-validator-ts)

variantIdsOf:12
**leaf** · `in 1` · `out 0`
calls: none
called by: [partsOf](37-Anatomy.GovLab-Context#file-context-core-validators-ontology-validator-ts)

canonical:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 83 steps

### Syntax kinds

identifier 29

property_identifier 10

member_expression 9

formal_parameters 8

required_parameter 8

call_expression 7

arguments 7

type_annotation 5

### Once only

program 1

function_type 1

unary_expression 1

parenthesized_expression 1

pair 1

generic_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.3d2262c0c4f356e818414dadcfd8c9106acdd3710821c16768d34a8ae1f08b65.generated.txt)

[root](#folder-context) [core](#folder-context-core) [validators](#folder-context-core-validators)

## document.validator.ts

- Subject: document
- Concern: validator
- Layer: processing

### Stats

Files 1

Lines of code 104

Blank lines 10

Bytes 4745

Definitions 22

Exported 8

Callable 9

Call edges 3

isolated flow 18

entry flow 2

leaf flow 1

relay flow 1

Findings no anomalies

validate:78
**leaf** · `in 2` · `out 0`
calls: none
called by: [assemble](37-Anatomy.GovLab-Context#file-context-core-factories-grammar-factory-ts), [verdictOf](37-Anatomy.GovLab-Context#file-context-core-validators-document-validator-ts)

verdictOf:95
**relay** · `in 1` · `out 1`
calls: [validate](37-Anatomy.GovLab-Context#file-context-core-validators-document-validator-ts)
called by: [validateDocuments](37-Anatomy.GovLab-Context#file-context-core-validators-document-validator-ts)

tokenDefects:31
**entry** · `in 0` · `out 1`
calls: [splitLines](37-Anatomy.GovLab-Context#file-context-core-converters-text-converter-ts)
called by: none

validateDocuments:112
**entry** · `in 0` · `out 1`
calls: [verdictOf](37-Anatomy.GovLab-Context#file-context-core-validators-document-validator-ts)
called by: none

COLON:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DECLARATION_TOKEN:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lineDefect:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lower:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

needsColon:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

trimmed:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

defect:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

retiredDefects:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

invariantDefects:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

duplicateNodeDefects:61
**isolated** · `in 0` · `out 0`
calls: none
called by: none

seen:62
**isolated** · `in 0` · `out 0`
calls: none
called by: none

number:65
**isolated** · `in 0` · `out 0`
calls: none
called by: none

byLine:74
**isolated** · `in 0` · `out 0`
calls: none
called by: none

doc:79
**isolated** · `in 0` · `out 0`
calls: none
called by: none

declType:80
**isolated** · `in 0` · `out 0`
calls: none
called by: none

defects:81
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pag:96
**isolated** · `in 0` · `out 0`
calls: none
called by: none

offset:104
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 451 steps

### Syntax kinds

identifier 173

property_identifier 94

member_expression 58

arguments 36

pair 36

call_expression 35

string 30

binary_expression 29

### Once only

program 1

union_type 1

literal_type 1

new_expression 1

type_arguments 1

for_in_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.e90fce914093e1a62fe4f58ee6baa1f7db5642edda62b0e9a36da113d206ecbc.generated.txt)

[root](#folder-context) [core](#folder-context-core) [validators](#folder-context-core-validators)

## exemplar.validator.ts

- Subject: exemplar
- Concern: validator
- Layer: processing

### Stats

Files 1

Lines of code 24

Blank lines 3

Bytes 1160

Definitions 5

Exported 1

Callable 2

Call edges 1

isolated flow 3

leaf flow 1

relay flow 1

Findings no anomalies

exemplarGapsOf:22
**relay** · `in 1` · `out 1`
calls: [exemplarGap](37-Anatomy.GovLab-Context#file-context-core-validators-exemplar-validator-ts)
called by: [partsOf](37-Anatomy.GovLab-Context#file-context-core-validators-ontology-validator-ts)

exemplarGap:8
**leaf** · `in 1` · `out 0`
calls: none
called by: [exemplarGapsOf](37-Anatomy.GovLab-Context#file-context-core-validators-exemplar-validator-ts)

CODE_SYNTAX:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CODE_MEDIUM:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ exemplar }:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 112 steps

### Syntax kinds

identifier 38

property_identifier 25

member_expression 19

string 12

string_fragment 10

call_expression 10

arguments 10

binary_expression 9

### Once only

program 1

union_type 1

literal_type 1

object_pattern 1

shorthand_property_identifier_pattern 1

export_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.8021e45cab714319dff744896e44869f260a8c830f94d09dfdb97d97fce669fa.generated.txt)

[root](#folder-context) [core](#folder-context-core) [validators](#folder-context-core-validators)

## field.validator.ts

- Subject: field
- Concern: validator
- Layer: processing

### Stats

Files 1

Lines of code 78

Blank lines 6

Bytes 3114

Definitions 11

Exported 9

Callable 6

Call edges 11

isolated flow 5

relay flow 4

entry flow 2

Findings no anomalies

refuseRecord:53
**relay** · `in 5` · `out 1`
calls: [refusedRecord](37-Anatomy.GovLab-Context#file-context-configuration-strings-field-strings-ts)
called by: [normalizeContract](37-Anatomy.GovLab-Context#file-context-core-normalizers-algorithm-normalizer-ts), [normalizePrinciple](37-Anatomy.GovLab-Context#file-context-core-normalizers-architecture-normalizer-ts), [refused](37-Anatomy.GovLab-Context#file-context-core-normalizers-grammar-normalizer-ts), [termNormalizer](37-Anatomy.GovLab-Context#file-context-core-normalizers-lexicon-normalizer-ts), [refused](37-Anatomy.GovLab-Context#file-context-core-normalizers-reason-normalizer-ts)

emptyFields:38
**relay** · `in 2` · `out 2`
calls: [lacksEntry](37-Anatomy.GovLab-Context#file-context-core-predicates-field-predicate-ts), [fieldValue](37-Anatomy.GovLab-Context#file-context-core-selectors-field-selector-ts)
called by: [emptyFieldsOf](37-Anatomy.GovLab-Context#file-context-core-validators-ontology-validator-ts), [emptyFieldsIn](37-Anatomy.GovLab-Context#file-context-core-validators-reason-validator-ts)

hasShape:15
**relay** · `in 1` · `out 2`
calls: [isPlainRecord](37-Anatomy.GovLab-Context#file-context-core-predicates-record-predicate-ts), [isStringList](37-Anatomy.GovLab-Context#file-context-core-predicates-record-predicate-ts)
called by: [fieldDefect](37-Anatomy.GovLab-Context#file-context-core-validators-field-validator-ts)

danglingFields:66
**relay** · `in 1` · `out 1`
calls: [valuesAt](37-Anatomy.GovLab-Context#file-context-core-selectors-field-selector-ts)
called by: [danglingFieldsOf](37-Anatomy.GovLab-Context#file-context-core-validators-reason-validator-ts)

fieldDefect:31
**entry** · `in 0` · `out 3`
calls: [misshapenField](37-Anatomy.GovLab-Context#file-context-configuration-strings-field-strings-ts), [missingField](37-Anatomy.GovLab-Context#file-context-configuration-strings-field-strings-ts), [hasShape](37-Anatomy.GovLab-Context#file-context-core-validators-field-validator-ts)
called by: none

recordDefects:44
**entry** · `in 0` · `out 2`
calls: [nonKebabId](37-Anatomy.GovLab-Context#file-context-configuration-strings-field-strings-ts), [isKebabId](37-Anatomy.GovLab-Context#file-context-core-predicates-field-predicate-ts)
called by: none

defect:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

defects:59
**isolated** · `in 0` · `out 0`
calls: none
called by: none

id:61
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ target }:73
**isolated** · `in 0` · `out 0`
calls: none
called by: none

known:74
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 319 steps

### Syntax kinds

identifier 146

arguments 29

call_expression 28

required_parameter 25

type_annotation 25

property_identifier 21

binary_expression 20

predefined_type 19

### Once only

program 1

spread_element 1

number 1

throw_statement 1

new_expression 1

readonly_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.5830966020a2060eb399b9d46f065c78e5ecab95e5a078bb23da0c5ab5b94ff5.generated.txt)

[root](#folder-context) [core](#folder-context-core) [validators](#folder-context-core-validators)

## grammar.reference.validator.ts

- Subject: grammar
- Concern: validator
- Variant: reference
- Layer: processing

### Stats

Files 1

Lines of code 59

Blank lines 6

Bytes 2774

Definitions 9

Exported 6

Callable 6

Call edges 6

isolated flow 4

relay flow 4

leaf flow 1

Findings no anomalies

unresolvedRef:53
**leaf** · `in 2` · `out 0`
calls: none
called by: [doctypeModelAxisOf](37-Anatomy.GovLab-Context#file-context-core-validators-grammar-reference-validator-ts), [doctypeModelAxisOf](37-Anatomy.GovLab-Context#file-context-core-validators-grammar-reference-validator-ts)

unresolvedPagGroundsOf:24
**relay** · `in 1` · `out 2`
calls: [kindRefResolves](37-Anatomy.GovLab-Context#file-context-core-resolvers-reference-resolver-ts), [groundedConstructs](37-Anatomy.GovLab-Context#file-context-core-validators-grammar-reference-validator-ts)
called by: [partsOf](37-Anatomy.GovLab-Context#file-context-core-validators-ontology-validator-ts)

doctypeModelAxisOf:57
**relay** · `in 1` · `out 2`
calls: [unresolvedRef](37-Anatomy.GovLab-Context#file-context-core-validators-grammar-reference-validator-ts), [unresolvedRef](37-Anatomy.GovLab-Context#file-context-core-validators-grammar-reference-validator-ts)
called by: [partsOf](37-Anatomy.GovLab-Context#file-context-core-validators-ontology-validator-ts)

groundedConstructs:10
**relay** · `in 1` · `out 1`
calls: [roleIdOf](37-Anatomy.GovLab-Context#file-context-core-selectors-grammar-selector-ts)
called by: [unresolvedPagGroundsOf](37-Anatomy.GovLab-Context#file-context-core-validators-grammar-reference-validator-ts)

ungroundedPagConstructsOf:35
**relay** · `in 1` · `out 1`
calls: [roleIdOf](37-Anatomy.GovLab-Context#file-context-core-selectors-grammar-selector-ts)
called by: [partsOf](37-Anatomy.GovLab-Context#file-context-core-validators-ontology-validator-ts)

byName:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

kindMembers:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

models:58
**isolated** · `in 0` · `out 0`
calls: none
called by: none

axes:59
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 291 steps

### Syntax kinds

identifier 99

property_identifier 72

member_expression 61

arguments 39

call_expression 37

required_parameter 24

formal_parameters 22

type_annotation 18

### Once only

program 1

readonly_type 1

shorthand_property_identifier 1

generic_type 1

type_arguments 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.ac350d792aa5ec36af5a718bb422e67eedda0a935797f209ba7f1a52180b5626.generated.txt)

[root](#folder-context) [core](#folder-context-core) [validators](#folder-context-core-validators)

## grammar.validator.ts

- Subject: grammar
- Concern: validator
- Layer: processing

### Stats

Files 1

Lines of code 89

Blank lines 7

Bytes 3853

Definitions 17

Exported 1

Callable 7

Call edges 5

isolated flow 12

leaf flow 3

entry flow 1

relay flow 1

Findings no anomalies

grammarIssuesOf:76
**relay** · `in 1` · `out 4`
calls: [slotIsDangling](37-Anatomy.GovLab-Context#file-context-core-resolvers-template-resolver-ts), [duplicateKeywords](37-Anatomy.GovLab-Context#file-context-core-validators-grammar-validator-ts), [grammarSymbolsOf](37-Anatomy.GovLab-Context#file-context-core-validators-grammar-validator-ts), [recognitionGaps](37-Anatomy.GovLab-Context#file-context-core-validators-grammar-validator-ts)
called by: [assemble](37-Anatomy.GovLab-Context#file-context-core-factories-grammar-factory-ts)

duplicateKeywords:15
**leaf** · `in 1` · `out 0`
calls: none
called by: [grammarIssuesOf](37-Anatomy.GovLab-Context#file-context-core-validators-grammar-validator-ts)

grammarSymbolsOf:41
**leaf** · `in 1` · `out 0`
calls: none
called by: [grammarIssuesOf](37-Anatomy.GovLab-Context#file-context-core-validators-grammar-validator-ts)

recognitionGaps:60
**leaf** · `in 1` · `out 0`
calls: none
called by: [grammarIssuesOf](37-Anatomy.GovLab-Context#file-context-core-validators-grammar-validator-ts)

keywordValuesOf:56
**entry** · `in 0` · `out 1`
calls: [hasRoleIn](37-Anatomy.GovLab-Context#file-context-core-selectors-grammar-selector-ts)
called by: none

byName:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

seen:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

duplicates:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

nonterminalRefs:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

open:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

close:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

defined:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

terminals:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

refs:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

referenced:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

typeKeywords:63
**isolated** · `in 0` · `out 0`
calls: none
called by: none

verbKeywords:64
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 420 steps

### Syntax kinds

identifier 158

property_identifier 81

member_expression 69

arguments 51

call_expression 46

required_parameter 30

formal_parameters 27

arrow_function 20

### Once only

program 1

for_in_statement 1

while_statement 1

break_statement 1

assignment_expression 1

export_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.99a550f0f1042187668bbe798647469b3eed1d1f689765da8fc112c8115e25ec.generated.txt)

[root](#folder-context) [core](#folder-context-core) [validators](#folder-context-core-validators)

## kind.validator.ts

- Subject: kind
- Concern: validator
- Layer: processing

### Stats

Files 1

Lines of code 104

Blank lines 10

Bytes 4187

Definitions 14

Exported 4

Callable 8

Call edges 8

isolated flow 6

relay flow 4

entry flow 2

leaf flow 2

Findings no anomalies

registerKinds:23
**relay** · `in 2` · `out 1`
calls: [slugify](37-Anatomy.GovLab-Context#file-context-core-converters-identifier-converter-ts)
called by: [buildKindLookup](37-Anatomy.GovLab-Context#file-context-core-validators-kind-validator-ts), [buildKindLookup](37-Anatomy.GovLab-Context#file-context-core-validators-kind-validator-ts)

buildKindLookup:31
**relay** · `in 1` · `out 3`
calls: [slugify](37-Anatomy.GovLab-Context#file-context-core-converters-identifier-converter-ts), [registerKinds](37-Anatomy.GovLab-Context#file-context-core-validators-kind-validator-ts), [registerKinds](37-Anatomy.GovLab-Context#file-context-core-validators-kind-validator-ts)
called by: [partsOf](37-Anatomy.GovLab-Context#file-context-core-validators-ontology-validator-ts)

relationKindViolationsOf:62
**relay** · `in 1` · `out 1`
calls: [relationViolations](37-Anatomy.GovLab-Context#file-context-core-validators-kind-validator-ts)
called by: [partsOf](37-Anatomy.GovLab-Context#file-context-core-validators-ontology-validator-ts)

kindViolationsOf:93
**relay** · `in 1` · `out 1`
calls: [signatureViolations](37-Anatomy.GovLab-Context#file-context-core-validators-kind-validator-ts)
called by: [lexKindIssues](37-Anatomy.GovLab-Context#file-context-core-validators-kind-validator-ts)

relationViolations:48
**leaf** · `in 1` · `out 0`
calls: none
called by: [relationKindViolationsOf](37-Anatomy.GovLab-Context#file-context-core-validators-kind-validator-ts)

signatureViolations:78
**leaf** · `in 1` · `out 0`
calls: none
called by: [kindViolationsOf](37-Anatomy.GovLab-Context#file-context-core-validators-kind-validator-ts)

termDefects:71
**entry** · `in 0` · `out 1`
calls: [nonCanonicalKind](37-Anatomy.GovLab-Context#file-context-configuration-strings-validation-strings-ts)
called by: none

lexKindIssues:99
**entry** · `in 0` · `out 1`
calls: [kindViolationsOf](37-Anatomy.GovLab-Context#file-context-core-validators-kind-validator-ts)
called by: none

KindEntry:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DefinedRecord:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

kindByKey:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

range:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

kind:55
**isolated** · `in 0` · `out 0`
calls: none
called by: none

opening:82
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 381 steps

### Syntax kinds

identifier 137

property_identifier 80

member_expression 52

arguments 35

type_annotation 34

call_expression 34

required_parameter 27

type_identifier 21

### Once only

program 1

generic_type 1

new_expression 1

unary_expression 1

object_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.25fb5a581f30c621963536264d98256aa6d2f7ffcf3356319ec07faa77da652b.generated.txt)

[root](#folder-context) [core](#folder-context-core) [validators](#folder-context-core-validators)

## lexicon.validator.ts

- Subject: lexicon
- Concern: validator
- Layer: processing

### Stats

Files 1

Lines of code 115

Blank lines 9

Bytes 5021

Definitions 20

Exported 5

Callable 9

Call edges 28

isolated flow 13

relay flow 4

leaf flow 2

entry flow 1

Findings no anomalies

defect:22
**leaf** · `in 13` · `out 0`
calls: none
called by: [placedDefects](37-Anatomy.GovLab-Context#file-context-core-validators-lexicon-validator-ts), [placedDefects](37-Anatomy.GovLab-Context#file-context-core-validators-lexicon-validator-ts), [placedDefects](37-Anatomy.GovLab-Context#file-context-core-validators-lexicon-validator-ts), [placedDefects](37-Anatomy.GovLab-Context#file-context-core-validators-lexicon-validator-ts), [placedDefects](37-Anatomy.GovLab-Context#file-context-core-validators-lexicon-validator-ts), [renameDefects](37-Anatomy.GovLab-Context#file-context-core-validators-lexicon-validator-ts), [renameDefects](37-Anatomy.GovLab-Context#file-context-core-validators-lexicon-validator-ts), [renameDefects](37-Anatomy.GovLab-Context#file-context-core-validators-lexicon-validator-ts), [renameDefects](37-Anatomy.GovLab-Context#file-context-core-validators-lexicon-validator-ts), [renameDefects](37-Anatomy.GovLab-Context#file-context-core-validators-lexicon-validator-ts), [tagExampleDefectsOf](37-Anatomy.GovLab-Context#file-context-core-validators-lexicon-validator-ts), [undeclaredDefects](37-Anatomy.GovLab-Context#file-context-core-validators-lexicon-validator-ts), [undeclaredDefects](37-Anatomy.GovLab-Context#file-context-core-validators-lexicon-validator-ts)

placedDefects:37
**relay** · `in 1` · `out 8`
calls: [exampleFolderMismatch](37-Anatomy.GovLab-Context#file-context-configuration-strings-lexicon-strings-ts), [exampleTagMismatch](37-Anatomy.GovLab-Context#file-context-configuration-strings-lexicon-strings-ts), [misplacedExample](37-Anatomy.GovLab-Context#file-context-configuration-strings-lexicon-strings-ts), [defect](37-Anatomy.GovLab-Context#file-context-core-validators-lexicon-validator-ts), [defect](37-Anatomy.GovLab-Context#file-context-core-validators-lexicon-validator-ts), [defect](37-Anatomy.GovLab-Context#file-context-core-validators-lexicon-validator-ts), [defect](37-Anatomy.GovLab-Context#file-context-core-validators-lexicon-validator-ts), [defect](37-Anatomy.GovLab-Context#file-context-core-validators-lexicon-validator-ts)
called by: [tagExampleDefectsOf](37-Anatomy.GovLab-Context#file-context-core-validators-lexicon-validator-ts)

renameDefects:65
**relay** · `in 1` · `out 7`
calls: [renameFromDeclaredTag](37-Anatomy.GovLab-Context#file-context-configuration-strings-lexicon-strings-ts), [renameUncovered](37-Anatomy.GovLab-Context#file-context-configuration-strings-lexicon-strings-ts), [defect](37-Anatomy.GovLab-Context#file-context-core-validators-lexicon-validator-ts), [defect](37-Anatomy.GovLab-Context#file-context-core-validators-lexicon-validator-ts), [defect](37-Anatomy.GovLab-Context#file-context-core-validators-lexicon-validator-ts), [defect](37-Anatomy.GovLab-Context#file-context-core-validators-lexicon-validator-ts), [defect](37-Anatomy.GovLab-Context#file-context-core-validators-lexicon-validator-ts)
called by: [tagExampleDefectsOf](37-Anatomy.GovLab-Context#file-context-core-validators-lexicon-validator-ts)

undeclaredDefects:92
**relay** · `in 1` · `out 6`
calls: [undeclaredPlacement](37-Anatomy.GovLab-Context#file-context-configuration-strings-lexicon-strings-ts), [undeclaredRefusal](37-Anatomy.GovLab-Context#file-context-configuration-strings-lexicon-strings-ts), [statesPlacement](37-Anatomy.GovLab-Context#file-context-core-selectors-lexicon-selector-ts), [statesRefusal](37-Anatomy.GovLab-Context#file-context-core-selectors-lexicon-selector-ts), [defect](37-Anatomy.GovLab-Context#file-context-core-validators-lexicon-validator-ts), [defect](37-Anatomy.GovLab-Context#file-context-core-validators-lexicon-validator-ts)
called by: [tagExampleDefectsOf](37-Anatomy.GovLab-Context#file-context-core-validators-lexicon-validator-ts)

tagExampleDefectsOf:113
**relay** · `in 1` · `out 5`
calls: [carriesStray](37-Anatomy.GovLab-Context#file-context-core-validators-lexicon-validator-ts), [defect](37-Anatomy.GovLab-Context#file-context-core-validators-lexicon-validator-ts), [placedDefects](37-Anatomy.GovLab-Context#file-context-core-validators-lexicon-validator-ts), [renameDefects](37-Anatomy.GovLab-Context#file-context-core-validators-lexicon-validator-ts), [undeclaredDefects](37-Anatomy.GovLab-Context#file-context-core-validators-lexicon-validator-ts)
called by: [partsOf](37-Anatomy.GovLab-Context#file-context-core-validators-ontology-validator-ts)

carriesStray:82
**leaf** · `in 1` · `out 0`
calls: none
called by: [tagExampleDefectsOf](37-Anatomy.GovLab-Context#file-context-core-validators-lexicon-validator-ts)

expectedFolder:26
**entry** · `in 0` · `out 2`
calls: [folderOfTerm](37-Anatomy.GovLab-Context#file-context-core-selectors-lexicon-selector-ts), [isMirrored](37-Anatomy.GovLab-Context#file-context-core-selectors-lexicon-selector-ts)
called by: none

placed:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

coversOf:56
**isolated** · `in 0` · `out 0`
calls: none
called by: none

covering:58
**isolated** · `in 0` · `out 0`
calls: none
called by: none

before:69
**isolated** · `in 0` · `out 0`
calls: none
called by: none

after:70
**isolated** · `in 0` · `out 0`
calls: none
called by: none

covered:74
**isolated** · `in 0` · `out 0`
calls: none
called by: none

folderByTagOf:103
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tag:106
**isolated** · `in 0` · `out 0`
calls: none
called by: none

folder:107
**isolated** · `in 0` · `out 0`
calls: none
called by: none

terms:114
**isolated** · `in 0` · `out 0`
calls: none
called by: none

placedTerms:115
**isolated** · `in 0` · `out 0`
calls: none
called by: none

placedTags:116
**isolated** · `in 0` · `out 0`
calls: none
called by: none

folderByTag:117
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 520 steps

### Syntax kinds

identifier 234

property_identifier 59

member_expression 56

arguments 52

call_expression 50

binary_expression 40

array 33

type_annotation 28

### Once only

program 1

pair 1

union_type 1

literal_type 1

unary_expression 1

object_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.56aebc3d43389e1ce358ee1a96a64c526353002cc4aab0e214e3b8b4046d6fe1.generated.txt)

[root](#folder-context) [core](#folder-context-core) [validators](#folder-context-core-validators)

## node.validator.ts

- Subject: node
- Concern: validator
- Layer: processing

### Stats

Files 1

Lines of code 131

Blank lines 14

Bytes 5437

Definitions 28

Exported 6

Callable 14

Call edges 12

isolated flow 15

leaf flow 6

relay flow 5

entry flow 2

Findings no anomalies

tokenOf:73
**leaf** · `in 2` · `out 0`
calls: none
called by: [gateDefects](37-Anatomy.GovLab-Context#file-context-core-validators-node-validator-ts), [gateDefects](37-Anatomy.GovLab-Context#file-context-core-validators-node-validator-ts)

declaredNamesOf:35
**relay** · `in 1` · `out 1`
calls: [declaredNameOf](37-Anatomy.GovLab-Context#file-context-core-validators-node-validator-ts)
called by: [nodeDefects](37-Anatomy.GovLab-Context#file-context-core-validators-node-validator-ts)

inputHasSource:44
**relay** · `in 1` · `out 1`
calls: [inJurisdiction](37-Anatomy.GovLab-Context#file-context-core-validators-node-validator-ts)
called by: [nodeDefects](37-Anatomy.GovLab-Context#file-context-core-validators-node-validator-ts)

hasWord:57
**relay** · `in 1` · `out 1`
calls: [isWordChar](37-Anatomy.GovLab-Context#file-context-core-validators-node-validator-ts)
called by: [writes](37-Anatomy.GovLab-Context#file-context-core-validators-node-validator-ts)

writes:68
**relay** · `in 1` · `out 1`
calls: [hasWord](37-Anatomy.GovLab-Context#file-context-core-validators-node-validator-ts)
called by: [nodeDefects](37-Anatomy.GovLab-Context#file-context-core-validators-node-validator-ts)

checkDefects:108
**relay** · `in 1` · `out 1`
calls: [hasVagueCondition](37-Anatomy.GovLab-Context#file-context-core-validators-node-validator-ts)
called by: [gateDefects](37-Anatomy.GovLab-Context#file-context-core-validators-node-validator-ts)

hasVagueCondition:16
**leaf** · `in 1` · `out 0`
calls: none
called by: [checkDefects](37-Anatomy.GovLab-Context#file-context-core-validators-node-validator-ts)

declaredNameOf:21
**leaf** · `in 1` · `out 0`
calls: none
called by: [declaredNamesOf](37-Anatomy.GovLab-Context#file-context-core-validators-node-validator-ts)

inJurisdiction:39
**leaf** · `in 1` · `out 0`
calls: none
called by: [inputHasSource](37-Anatomy.GovLab-Context#file-context-core-validators-node-validator-ts)

isWordChar:53
**leaf** · `in 1` · `out 0`
calls: none
called by: [hasWord](37-Anatomy.GovLab-Context#file-context-core-validators-node-validator-ts)

resultDefects:122
**leaf** · `in 1` · `out 0`
calls: none
called by: [gateDefects](37-Anatomy.GovLab-Context#file-context-core-validators-node-validator-ts)

gateDefects:131
**entry** · `in 0` · `out 4`
calls: [checkDefects](37-Anatomy.GovLab-Context#file-context-core-validators-node-validator-ts), [resultDefects](37-Anatomy.GovLab-Context#file-context-core-validators-node-validator-ts), [tokenOf](37-Anatomy.GovLab-Context#file-context-core-validators-node-validator-ts), [tokenOf](37-Anatomy.GovLab-Context#file-context-core-validators-node-validator-ts)
called by: none

nodeDefects:77
**entry** · `in 0` · `out 3`
calls: [declaredNamesOf](37-Anatomy.GovLab-Context#file-context-core-validators-node-validator-ts), [inputHasSource](37-Anatomy.GovLab-Context#file-context-core-validators-node-validator-ts), [writes](37-Anatomy.GovLab-Context#file-context-core-validators-node-validator-ts)
called by: none

lower:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

prefix:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rest:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

end:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

name:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

jurisdiction:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

input:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

at:58
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lines:69
**isolated** · `in 0` · `out 0`
calls: none
called by: none

token:78
**isolated** · `in 0` · `out 0`
calls: none
called by: none

defects:79
**isolated** · `in 0` · `out 0`
calls: none
called by: none

countDefect:98
**isolated** · `in 0` · `out 0`
calls: none
called by: none

count:99
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ gate }:132
**isolated** · `in 0` · `out 0`
calls: none
called by: none

countIssue:136
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 586 steps

### Syntax kinds

identifier 228

property_identifier 118

member_expression 84

call_expression 47

arguments 47

binary_expression 42

type_annotation 37

pair 34

### Once only

program 1

undefined 1

augmented_assignment_expression 1

assignment_expression 1

false 1

object_pattern 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.0b713378d3ccec1bce0ccc96765f6b8fc50462c9dcba68cde80bc9cff10ec4fb.generated.txt)

[root](#folder-context) [core](#folder-context-core) [validators](#folder-context-core-validators)

## ontology.validator.ts

- Subject: ontology
- Concern: validator
- Layer: processing

### Stats

Files 1

Lines of code 174

Blank lines 8

Bytes 8431

Definitions 19

Exported 8

Callable 7

Call edges 42

isolated flow 12

leaf flow 3

relay flow 3

entry flow 1

Findings no anomalies

emptyFieldsOf:59
**relay** · `in 3` · `out 1`
calls: [emptyFields](37-Anatomy.GovLab-Context#file-context-core-validators-field-validator-ts)
called by: [partsOf](37-Anatomy.GovLab-Context#file-context-core-validators-ontology-validator-ts), [partsOf](37-Anatomy.GovLab-Context#file-context-core-validators-ontology-validator-ts), [partsOf](37-Anatomy.GovLab-Context#file-context-core-validators-ontology-validator-ts)

lengthSum:147
**leaf** · `in 3` · `out 0`
calls: none
called by: [runValidation](37-Anatomy.GovLab-Context#file-context-core-validators-ontology-validator-ts), [runValidation](37-Anatomy.GovLab-Context#file-context-core-validators-ontology-validator-ts), [runValidation](37-Anatomy.GovLab-Context#file-context-core-validators-ontology-validator-ts)

runValidation:151
**relay** · `in 1` · `out 3`
calls: [lengthSum](37-Anatomy.GovLab-Context#file-context-core-validators-ontology-validator-ts), [lengthSum](37-Anatomy.GovLab-Context#file-context-core-validators-ontology-validator-ts), [lengthSum](37-Anatomy.GovLab-Context#file-context-core-validators-ontology-validator-ts)
called by: [assemble](37-Anatomy.GovLab-Context#file-context-core-factories-context-factory-ts)

checkGapsFor:138
**relay** · `in 1` · `out 2`
calls: [checkGapsOf](37-Anatomy.GovLab-Context#file-context-core-analyzers-check-analyzer-ts), [collectionRefResolver](37-Anatomy.GovLab-Context#file-context-core-resolvers-reference-resolver-ts)
called by: [assemble](37-Anatomy.GovLab-Context#file-context-core-factories-context-factory-ts)

unknownRecordKeysOf:69
**leaf** · `in 1` · `out 0`
calls: none
called by: [partsOf](37-Anatomy.GovLab-Context#file-context-core-validators-ontology-validator-ts)

variantCollections:80
**leaf** · `in 1` · `out 0`
calls: none
called by: [partsOf](37-Anatomy.GovLab-Context#file-context-core-validators-ontology-validator-ts)

partsOf:91
**entry** · `in 0` · `out 36`
calls: [collectionRefResolver](37-Anatomy.GovLab-Context#file-context-core-resolvers-reference-resolver-ts), [ambiguousReasonRefsOf](37-Anatomy.GovLab-Context#file-context-core-validators-algorithm-reference-validator-ts), [ungroundedGatesOf](37-Anatomy.GovLab-Context#file-context-core-validators-algorithm-reference-validator-ts), [unresolvedGrammarGroundsOf](37-Anatomy.GovLab-Context#file-context-core-validators-algorithm-reference-validator-ts), [aliasDefectsOf](37-Anatomy.GovLab-Context#file-context-core-validators-alias-validator-ts), [aliasHoldersOf](37-Anatomy.GovLab-Context#file-context-core-validators-alias-validator-ts), [crossFaceCollisions](37-Anatomy.GovLab-Context#file-context-core-validators-architecture-validator-ts), [invalidSeveritiesOf](37-Anatomy.GovLab-Context#file-context-core-validators-architecture-validator-ts), [unreachableAntiPatternsOf](37-Anatomy.GovLab-Context#file-context-core-validators-architecture-validator-ts), [unresolvedExpressionsOf](37-Anatomy.GovLab-Context#file-context-core-validators-architecture-validator-ts), [unresolvedConceptRefsOf](37-Anatomy.GovLab-Context#file-context-core-validators-concept-validator-ts), [variantIdsOf](37-Anatomy.GovLab-Context#file-context-core-validators-concept-validator-ts), [exemplarGapsOf](37-Anatomy.GovLab-Context#file-context-core-validators-exemplar-validator-ts), [doctypeModelAxisOf](37-Anatomy.GovLab-Context#file-context-core-validators-grammar-reference-validator-ts), [ungroundedPagConstructsOf](37-Anatomy.GovLab-Context#file-context-core-validators-grammar-reference-validator-ts), [unresolvedPagGroundsOf](37-Anatomy.GovLab-Context#file-context-core-validators-grammar-reference-validator-ts), [buildKindLookup](37-Anatomy.GovLab-Context#file-context-core-validators-kind-validator-ts), [relationKindViolationsOf](37-Anatomy.GovLab-Context#file-context-core-validators-kind-validator-ts), [tagExampleDefectsOf](37-Anatomy.GovLab-Context#file-context-core-validators-lexicon-validator-ts), [emptyFieldsOf](37-Anatomy.GovLab-Context#file-context-core-validators-ontology-validator-ts), [emptyFieldsOf](37-Anatomy.GovLab-Context#file-context-core-validators-ontology-validator-ts), [emptyFieldsOf](37-Anatomy.GovLab-Context#file-context-core-validators-ontology-validator-ts), [unknownRecordKeysOf](37-Anatomy.GovLab-Context#file-context-core-validators-ontology-validator-ts), [variantCollections](37-Anatomy.GovLab-Context#file-context-core-validators-ontology-validator-ts), [idShapedEdgeLabelsOf](37-Anatomy.GovLab-Context#file-context-core-validators-reason-reference-validator-ts), [reasonDefectLines](37-Anatomy.GovLab-Context#file-context-core-validators-reason-reference-validator-ts), [unresolvedLensDetectorsOf](37-Anatomy.GovLab-Context#file-context-core-validators-reason-reference-validator-ts), [unresolvedReasonEdgesOf](37-Anatomy.GovLab-Context#file-context-core-validators-reason-reference-validator-ts), [unresolvedShapeInstancesOf](37-Anatomy.GovLab-Context#file-context-core-validators-reason-reference-validator-ts), [invalidRecordDistinctsOf](37-Anatomy.GovLab-Context#file-context-core-validators-record-validator-ts), [undeclaredAdjacentPairsOf](37-Anatomy.GovLab-Context#file-context-core-validators-record-validator-ts), [repairDefectsOf](37-Anatomy.GovLab-Context#file-context-core-validators-repair-validator-ts), [repairKindLookup](37-Anatomy.GovLab-Context#file-context-core-validators-repair-validator-ts), [asciiArrowsOf](37-Anatomy.GovLab-Context#file-context-core-validators-syntax-validator-ts), [deadSeedsOf](37-Anatomy.GovLab-Context#file-context-core-validators-tension-validator-ts), [tensionIssuesOf](37-Anatomy.GovLab-Context#file-context-core-validators-tension-validator-ts)
called by: none

CheckParts:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CrossParts:56
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ResolutionParts:57
**isolated** · `in 0` · `out 0`
calls: none
called by: none

archIssues:92
**isolated** · `in 0` · `out 0`
calls: none
called by: none

algoIssues:93
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lexKind:94
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parts:155
**isolated** · `in 0` · `out 0`
calls: none
called by: none

cross:156
**isolated** · `in 0` · `out 0`
calls: none
called by: none

reasonNative:157
**isolated** · `in 0` · `out 0`
calls: none
called by: none

integrity:158
**isolated** · `in 0` · `out 0`
calls: none
called by: none

gaps:159
**isolated** · `in 0` · `out 0`
calls: none
called by: none

checkParts:160
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 607 steps

### Syntax kinds

identifier 248

property_identifier 130

member_expression 83

arguments 77

call_expression 76

import_specifier 51

pair 46

string_fragment 41

### Once only

program 1

object_type 1

property_signature 1

parenthesized_expression 1

new_expression 1

array_pattern 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.f7e1b6351a965096702b75aa6cefa137f351eaf1fd6806ab83839cd16b215f37.generated.txt)

[root](#folder-context) [core](#folder-context-core) [validators](#folder-context-core-validators)

## reason.reference.validator.ts

- Subject: reason
- Concern: validator
- Variant: reference
- Layer: processing

### Stats

Files 1

Lines of code 73

Blank lines 8

Bytes 3456

Definitions 9

Exported 6

Callable 6

Call edges 7

relay flow 5

isolated flow 2

leaf flow 2

Findings no anomalies

resolve:73
**leaf** · `in 2` · `out 0`
calls: none
called by: [idShapedEdgeLabelsOf](37-Anatomy.GovLab-Context#file-context-core-validators-reason-reference-validator-ts), [unresolvedShapeInstancesOf](37-Anatomy.GovLab-Context#file-context-core-validators-reason-reference-validator-ts)

reasonDefectLines:29
**relay** · `in 1` · `out 2`
calls: [collidingCell](37-Anatomy.GovLab-Context#file-context-configuration-strings-validation-strings-ts), [danglingConcept](37-Anatomy.GovLab-Context#file-context-configuration-strings-validation-strings-ts)
called by: [partsOf](37-Anatomy.GovLab-Context#file-context-core-validators-ontology-validator-ts)

idShapedEdgeLabelsOf:70
**relay** · `in 1` · `out 2`
calls: [isIdShaped](37-Anatomy.GovLab-Context#file-context-core-validators-reason-reference-validator-ts), [resolve](37-Anatomy.GovLab-Context#file-context-core-validators-reason-reference-validator-ts)
called by: [partsOf](37-Anatomy.GovLab-Context#file-context-core-validators-ontology-validator-ts)

unresolvedReasonEdgesOf:21
**relay** · `in 1` · `out 1`
calls: [resolveTarget](37-Anatomy.GovLab-Context#file-context-core-resolvers-reference-resolver-ts)
called by: [partsOf](37-Anatomy.GovLab-Context#file-context-core-validators-ontology-validator-ts)

unresolvedLensDetectorsOf:43
**relay** · `in 1` · `out 1`
calls: [resolveTarget](37-Anatomy.GovLab-Context#file-context-core-resolvers-reference-resolver-ts)
called by: [partsOf](37-Anatomy.GovLab-Context#file-context-core-validators-ontology-validator-ts)

unresolvedShapeInstancesOf:55
**relay** · `in 1` · `out 1`
calls: [resolve](37-Anatomy.GovLab-Context#file-context-core-validators-reason-reference-validator-ts)
called by: [partsOf](37-Anatomy.GovLab-Context#file-context-core-validators-ontology-validator-ts)

isIdShaped:66
**leaf** · `in 1` · `out 0`
calls: none
called by: [idShapedEdgeLabelsOf](37-Anatomy.GovLab-Context#file-context-core-validators-reason-reference-validator-ts)

EdgeFaces:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LensFaces:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 320 steps

### Syntax kinds

identifier 108

property_identifier 81

member_expression 56

call_expression 36

arguments 36

type_annotation 33

formal_parameters 23

property_signature 21

### Once only

program 1

readonly_type 1

ternary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.32614d49f25f4b9a40cc95d96c094ccecf05b5d3ede42f31eebb2fd5eb064e5f.generated.txt)

[root](#folder-context) [core](#folder-context-core) [validators](#folder-context-core-validators)

## reason.validator.ts

- Subject: reason
- Concern: validator
- Layer: processing

### Stats

Files 1

Lines of code 146

Blank lines 15

Bytes 6844

Definitions 30

Exported 4

Callable 15

Call edges 4

isolated flow 23

entry flow 4

leaf flow 3

Findings no anomalies

resolves:66
**leaf** · `in 1` · `out 0`
calls: none
called by: [conceptDangling](37-Anatomy.GovLab-Context#file-context-core-validators-reason-validator-ts)

shapesOf:111
**leaf** · `in 1` · `out 0`
calls: none
called by: [answerShapeMismatches](37-Anatomy.GovLab-Context#file-context-core-validators-reason-validator-ts)

validateReason:146
**leaf** · `in 1` · `out 0`
calls: none
called by: [reasonPort](37-Anatomy.GovLab-Context#file-context-core-factories-reason-factory-ts)

danglingFieldsOf:38
**entry** · `in 0` · `out 1`
calls: [danglingFields](37-Anatomy.GovLab-Context#file-context-core-validators-field-validator-ts)
called by: none

emptyFieldsIn:48
**entry** · `in 0` · `out 1`
calls: [emptyFields](37-Anatomy.GovLab-Context#file-context-core-validators-field-validator-ts)
called by: none

conceptDangling:59
**entry** · `in 0` · `out 1`
calls: [resolves](37-Anatomy.GovLab-Context#file-context-core-validators-reason-validator-ts)
called by: none

answerShapeMismatches:120
**entry** · `in 0` · `out 1`
calls: [shapesOf](37-Anatomy.GovLab-Context#file-context-core-validators-reason-validator-ts)
called by: none

Issues:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TARGET_PREFIX:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

byName:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

idSet:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

duplicateIdsOf:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

seen:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

duplicate:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

membersOf:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

schema:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

concepts:60
**isolated** · `in 0` · `out 0`
calls: none
called by: none

transitionDangling:75
**isolated** · `in 0` · `out 0`
calls: none
called by: none

edgeSourceDangling:89
**isolated** · `in 0` · `out 0`
calls: none
called by: none

collidingSurfaceCells:100
**isolated** · `in 0` · `out 0`
calls: none
called by: none

byCell:101
**isolated** · `in 0` · `out 0`
calls: none
called by: none

cell:103
**isolated** · `in 0` · `out 0`
calls: none
called by: none

yields:121
**isolated** · `in 0` · `out 0`
calls: none
called by: none

allowed:123
**isolated** · `in 0` · `out 0`
calls: none
called by: none

unresolvedModelSteps:130
**isolated** · `in 0` · `out 0`
calls: none
called by: none

members:131
**isolated** · `in 0` · `out 0`
calls: none
called by: none

kind:136
**isolated** · `in 0` · `out 0`
calls: none
called by: none

nodeIds:147
**isolated** · `in 0` · `out 0`
calls: none
called by: none

stageIds:148
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parts:149
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 732 steps

### Syntax kinds

identifier 280

property_identifier 134

member_expression 110

arguments 81

call_expression 74

required_parameter 45

formal_parameters 39

type_annotation 37

### Once only

program 1

type_alias_declaration 1

readonly_type 1

object_type 1

property_signature 1

union_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.d058431cafb06db6e679d3cd119c6acc33f4cf61ed52c4d5de19ded469cd249f.generated.txt)

[root](#folder-context) [core](#folder-context-core) [validators](#folder-context-core-validators)

## record.validator.ts

- Subject: record
- Concern: validator
- Layer: processing

### Stats

Files 1

Lines of code 159

Blank lines 17

Bytes 6801

Definitions 33

Exported 7

Callable 14

Call edges 11

isolated flow 23

leaf flow 4

relay flow 4

entry flow 2

Findings no anomalies

linkTo:71
**leaf** · `in 2` · `out 0`
calls: none
called by: [linksOf](37-Anatomy.GovLab-Context#file-context-core-validators-record-validator-ts), [linksOf](37-Anatomy.GovLab-Context#file-context-core-validators-record-validator-ts)

declares:93
**leaf** · `in 2` · `out 0`
calls: none
called by: [undeclaredAdjacentPairsOf](37-Anatomy.GovLab-Context#file-context-core-validators-record-validator-ts), [undeclaredAdjacentPairsOf](37-Anatomy.GovLab-Context#file-context-core-validators-record-validator-ts)

undeclaredAdjacentPairsOf:134
**relay** · `in 1` · `out 4`
calls: [declares](37-Anatomy.GovLab-Context#file-context-core-validators-record-validator-ts), [declares](37-Anatomy.GovLab-Context#file-context-core-validators-record-validator-ts), [directPairs](37-Anatomy.GovLab-Context#file-context-core-validators-record-validator-ts), [siblingPairs](37-Anatomy.GovLab-Context#file-context-core-validators-record-validator-ts)
called by: [partsOf](37-Anatomy.GovLab-Context#file-context-core-validators-ontology-validator-ts)

pairsWithin:109
**relay** · `in 1` · `out 1`
calls: [siblingsUnder](37-Anatomy.GovLab-Context#file-context-configuration-strings-validation-strings-ts)
called by: [siblingPairs](37-Anatomy.GovLab-Context#file-context-core-validators-record-validator-ts)

siblingPairs:122
**relay** · `in 1` · `out 1`
calls: [pairsWithin](37-Anatomy.GovLab-Context#file-context-core-validators-record-validator-ts)
called by: [undeclaredAdjacentPairsOf](37-Anatomy.GovLab-Context#file-context-core-validators-record-validator-ts)

invalidRecordDistinctsOf:171
**relay** · `in 1` · `out 1`
calls: [invalidOf](37-Anatomy.GovLab-Context#file-context-core-validators-record-validator-ts)
called by: [partsOf](37-Anatomy.GovLab-Context#file-context-core-validators-ontology-validator-ts)

directPairs:102
**leaf** · `in 1` · `out 0`
calls: none
called by: [undeclaredAdjacentPairsOf](37-Anatomy.GovLab-Context#file-context-core-validators-record-validator-ts)

invalidOf:148
**leaf** · `in 1` · `out 0`
calls: none
called by: [invalidRecordDistinctsOf](37-Anatomy.GovLab-Context#file-context-core-validators-record-validator-ts)

nameLookupOf:48
**entry** · `in 0` · `out 2`
calls: [slugify](37-Anatomy.GovLab-Context#file-context-core-converters-identifier-converter-ts), [slugify](37-Anatomy.GovLab-Context#file-context-core-converters-identifier-converter-ts)
called by: none

linksOf:69
**entry** · `in 0` · `out 2`
calls: [linkTo](37-Anatomy.GovLab-Context#file-context-core-validators-record-validator-ts), [linkTo](37-Anatomy.GovLab-Context#file-context-core-validators-record-validator-ts)
called by: none

ARCH_PREFIX:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LEX_PREFIX:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

KEYWORD_PREFIX:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SEE_ALSO:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAIR_JOINER:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ARCH_RELATIONS:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RecordNode:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RecordLink:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DistinctFaces:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

nodesOf:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

byKey:70
**isolated** · `in 0` · `out 0`
calls: none
called by: none

to:72
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pairKey:89
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sameKind:97
**isolated** · `in 0` · `out 0`
calls: none
called by: none

kind:116
**isolated** · `in 0` · `out 0`
calls: none
called by: none

groups:126
**isolated** · `in 0` · `out 0`
calls: none
called by: none

links:136
**isolated** · `in 0` · `out 0`
calls: none
called by: none

seen:137
**isolated** · `in 0` · `out 0`
calls: none
called by: none

key:140
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fresh:141
**isolated** · `in 0` · `out 0`
calls: none
called by: none

keywordNodesOf:162
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ref:165
**isolated** · `in 0` · `out 0`
calls: none
called by: none

nodes:174
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 744 steps

### Syntax kinds

identifier 283

property_identifier 137

member_expression 110

arguments 71

call_expression 65

type_annotation 50

required_parameter 48

type_identifier 44

### Once only

program 1

as_expression 1

type_alias_declaration 1

subscript_expression 1

for_in_statement 1

array_pattern 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.369d1ff3f2a87f218f572074f1a13bee6437b6ca1ed3f3a4c97b5d462c396c7b.generated.txt)

[root](#folder-context) [core](#folder-context-core) [validators](#folder-context-core-validators)

## repair.validator.ts

- Subject: repair
- Concern: validator
- Layer: processing

### Stats

Files 1

Lines of code 62

Blank lines 6

Bytes 2774

Definitions 17

Exported 5

Callable 4

Call edges 3

isolated flow 13

leaf flow 2

relay flow 2

Findings no anomalies

repairDefectsOf:60
**relay** · `in 1` · `out 2`
calls: [fieldDefects](37-Anatomy.GovLab-Context#file-context-core-validators-repair-validator-ts), [shapeDefects](37-Anatomy.GovLab-Context#file-context-core-validators-repair-validator-ts)
called by: [partsOf](37-Anatomy.GovLab-Context#file-context-core-validators-ontology-validator-ts)

fieldDefects:32
**relay** · `in 1` · `out 1`
calls: [repairWrongKind](37-Anatomy.GovLab-Context#file-context-configuration-strings-validation-strings-ts)
called by: [repairDefectsOf](37-Anatomy.GovLab-Context#file-context-core-validators-repair-validator-ts)

repairKindLookup:20
**leaf** · `in 1` · `out 0`
calls: none
called by: [partsOf](37-Anatomy.GovLab-Context#file-context-core-validators-ontology-validator-ts)

shapeDefects:48
**leaf** · `in 1` · `out 0`
calls: none
called by: [repairDefectsOf](37-Anatomy.GovLab-Context#file-context-core-validators-repair-validator-ts)

REF_SEPARATOR:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FORMED_BY:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

VIOLATED_BY:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

KindLookup:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

at:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

collection:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

id:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

admitted:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

kind:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ref:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

negative:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

formed:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

violated:52
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 256 steps

### Syntax kinds

identifier 103

property_identifier 34

member_expression 23

lexical_declaration 17

variable_declarator 17

string 14

binary_expression 14

array 14

### Once only

program 1

type_alias_declaration 1

function_type 1

generic_type 1

type_arguments 1

undefined 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.414e0cf65143ed4a05f93289bea25516f0d8facec76b037742ed270074a96b2f.generated.txt)

[root](#folder-context) [core](#folder-context-core) [validators](#folder-context-core-validators)

## syntax.validator.ts

- Subject: syntax
- Concern: validator
- Layer: processing

### Stats

Files 1

Lines of code 79

Blank lines 8

Bytes 3352

Definitions 14

Exported 2

Callable 7

Call edges 16

isolated flow 7

relay flow 6

leaf flow 1

Findings no anomalies

recordsOf:35
**relay** · `in 9` · `out 1`
calls: [asciiArrowsIn](37-Anatomy.GovLab-Context#file-context-core-validators-syntax-validator-ts)
called by: [asciiArrowsOf](37-Anatomy.GovLab-Context#file-context-core-validators-syntax-validator-ts), [asciiArrowsOf](37-Anatomy.GovLab-Context#file-context-core-validators-syntax-validator-ts), [asciiArrowsOf](37-Anatomy.GovLab-Context#file-context-core-validators-syntax-validator-ts), [pagArrowsOf](37-Anatomy.GovLab-Context#file-context-core-validators-syntax-validator-ts), [pagArrowsOf](37-Anatomy.GovLab-Context#file-context-core-validators-syntax-validator-ts), [pagArrowsOf](37-Anatomy.GovLab-Context#file-context-core-validators-syntax-validator-ts), [pagArrowsOf](37-Anatomy.GovLab-Context#file-context-core-validators-syntax-validator-ts), [reasonArrowsOf](37-Anatomy.GovLab-Context#file-context-core-validators-syntax-validator-ts), [reasonArrowsOf](37-Anatomy.GovLab-Context#file-context-core-validators-syntax-validator-ts)

asciiArrowsIn:31
**relay** · `in 3` · `out 1`
calls: [arrowFieldsOf](37-Anatomy.GovLab-Context#file-context-core-validators-syntax-validator-ts)
called by: [reasonArrowsOf](37-Anatomy.GovLab-Context#file-context-core-validators-syntax-validator-ts), [reasonArrowsOf](37-Anatomy.GovLab-Context#file-context-core-validators-syntax-validator-ts), [recordsOf](37-Anatomy.GovLab-Context#file-context-core-validators-syntax-validator-ts)

asciiArrowsOf:79
**relay** · `in 1` · `out 5`
calls: [pagArrowsOf](37-Anatomy.GovLab-Context#file-context-core-validators-syntax-validator-ts), [reasonArrowsOf](37-Anatomy.GovLab-Context#file-context-core-validators-syntax-validator-ts), [recordsOf](37-Anatomy.GovLab-Context#file-context-core-validators-syntax-validator-ts), [recordsOf](37-Anatomy.GovLab-Context#file-context-core-validators-syntax-validator-ts), [recordsOf](37-Anatomy.GovLab-Context#file-context-core-validators-syntax-validator-ts)
called by: [partsOf](37-Anatomy.GovLab-Context#file-context-core-validators-ontology-validator-ts)

reasonArrowsOf:43
**relay** · `in 1` · `out 4`
calls: [asciiArrowsIn](37-Anatomy.GovLab-Context#file-context-core-validators-syntax-validator-ts), [asciiArrowsIn](37-Anatomy.GovLab-Context#file-context-core-validators-syntax-validator-ts), [recordsOf](37-Anatomy.GovLab-Context#file-context-core-validators-syntax-validator-ts), [recordsOf](37-Anatomy.GovLab-Context#file-context-core-validators-syntax-validator-ts)
called by: [asciiArrowsOf](37-Anatomy.GovLab-Context#file-context-core-validators-syntax-validator-ts)

pagArrowsOf:70
**relay** · `in 1` · `out 4`
calls: [recordsOf](37-Anatomy.GovLab-Context#file-context-core-validators-syntax-validator-ts), [recordsOf](37-Anatomy.GovLab-Context#file-context-core-validators-syntax-validator-ts), [recordsOf](37-Anatomy.GovLab-Context#file-context-core-validators-syntax-validator-ts), [recordsOf](37-Anatomy.GovLab-Context#file-context-core-validators-syntax-validator-ts)
called by: [asciiArrowsOf](37-Anatomy.GovLab-Context#file-context-core-validators-syntax-validator-ts)

arrowFieldsOf:16
**relay** · `in 1` · `out 1`
calls: [carriesAsciiArrow](37-Anatomy.GovLab-Context#file-context-core-validators-syntax-validator-ts)
called by: [asciiArrowsIn](37-Anatomy.GovLab-Context#file-context-core-validators-syntax-validator-ts)

carriesAsciiArrow:12
**leaf** · `in 1` · `out 0`
calls: none
called by: [arrowFieldsOf](37-Anatomy.GovLab-Context#file-context-core-validators-syntax-validator-ts)

ASCII_ARROW:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DECLARED_ALTERNATIVE:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PATH_JOINER:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EDGE_ID_PREFIX:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REASONING:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAG:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

withId:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 374 steps

### Syntax kinds

identifier 153

call_expression 55

arguments 55

member_expression 54

property_identifier 54

spread_element 29

required_parameter 28

formal_parameters 22

### Once only

program 1

null 1

array_pattern 1

object 1

type_parameters 1

type_parameter 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.f41236996332d821f812bc9551a978b4fe402fb93d8ec0766ece8934cd18e700.generated.txt)

[root](#folder-context) [core](#folder-context-core) [validators](#folder-context-core-validators)

## tension.validator.ts

- Subject: tension
- Concern: validator
- Layer: processing

### Stats

Files 1

Lines of code 29

Blank lines 4

Bytes 1479

Definitions 5

Exported 2

Callable 4

Call edges 3

leaf flow 2

relay flow 2

isolated flow 1

Findings no anomalies

tensionIssuesOf:27
**relay** · `in 1` · `out 2`
calls: [tensionEdgeGaps](37-Anatomy.GovLab-Context#file-context-core-validators-tension-validator-ts), [tensionScopeGaps](37-Anatomy.GovLab-Context#file-context-core-validators-tension-validator-ts)
called by: [partsOf](37-Anatomy.GovLab-Context#file-context-core-validators-ontology-validator-ts)

tensionScopeGaps:15
**relay** · `in 1` · `out 1`
calls: [scopeNotLayer](37-Anatomy.GovLab-Context#file-context-configuration-strings-validation-strings-ts)
called by: [tensionIssuesOf](37-Anatomy.GovLab-Context#file-context-core-validators-tension-validator-ts)

tensionEdgeGaps:5
**leaf** · `in 1` · `out 0`
calls: none
called by: [tensionIssuesOf](37-Anatomy.GovLab-Context#file-context-core-validators-tension-validator-ts)

deadSeedsOf:31
**leaf** · `in 1` · `out 0`
calls: none
called by: [partsOf](37-Anatomy.GovLab-Context#file-context-core-validators-ontology-validator-ts)

layerNodeIds:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 161 steps

### Syntax kinds

identifier 54

property_identifier 38

member_expression 30

arguments 18

call_expression 17

formal_parameters 11

required_parameter 11

type_annotation 8

### Once only

program 1

shorthand_property_identifier 1

new_expression 1

binary_expression 1

array 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.54f90225873a3058d68445cd7ba525d4ba8e16e05aef6db951c674006d67c713.generated.txt)

[root](#folder-context) [core](#folder-context-core) [validators](#folder-context-core-validators)

## vocabulary.validator.ts

- Subject: vocabulary
- Concern: validator
- Layer: processing

### Stats

Files 1

Lines of code 34

Blank lines 3

Bytes 1718

Definitions 7

Exported 3

Callable 3

Call edges 2

isolated flow 5

leaf flow 1

relay flow 1

Findings no anomalies

crossValidateFaces:21
**relay** · `in 1` · `out 2`
calls: [classifyForce](37-Anatomy.GovLab-Context#file-context-core-classifiers-vocabulary-classifier-ts), [misspelledForcesOf](37-Anatomy.GovLab-Context#file-context-core-validators-vocabulary-validator-ts)
called by: [assemble](37-Anatomy.GovLab-Context#file-context-core-factories-context-factory-ts)

misspelledForcesOf:10
**leaf** · `in 1` · `out 0`
calls: none
called by: [crossValidateFaces](37-Anatomy.GovLab-Context#file-context-core-validators-vocabulary-validator-ts)

byName:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tokens:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

canonical:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

archIds:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

forces:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 182 steps

### Syntax kinds

identifier 58

property_identifier 40

member_expression 35

arguments 24

call_expression 22

required_parameter 13

formal_parameters 12

arrow_function 9

### Once only

program 1

array_type 1

object_pattern 1

ternary_expression 1

null 1

export_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.bd6455af9f19b860555432e4f4b8447c2dcc700879d69231cb33d3426d874ba6.generated.txt)

[root](#folder-context)

## runtime

A **container** holding **3** files, **93** lines of code, **14** definitions and **0** call edges.

### Stats

Files 3

Lines of code 93

Blank lines 9

Bytes 4634

Definitions 14

Exported 0

Callable 0

Call edges 0

isolated flow 14

Findings no anomalies

the folder's walk 389 steps

### Folders

[entrypoints](#folder-context-runtime-entrypoints)

A **concern** on the **runtime** layer holding **3** files, **93** lines of code, **14** definitions and **0** call edges.

[root](#folder-context) [runtime](#folder-context-runtime)

## entrypoints

A **concern** on the **runtime** layer holding **3** files, **93** lines of code, **14** definitions and **0** call edges.

### Stats

Files 3

Lines of code 93

Blank lines 9

Bytes 4634

Definitions 14

Exported 0

Callable 0

Call edges 0

isolated flow 14

Findings no anomalies

### Files

[algorithm.entrypoint.ts](#file-context-runtime-entrypoints-algorithm-entrypoint-ts)

- Subject: algorithm
- Concern: entrypoint
- Layer: runtime
- 14 lines of code
- 2 definitions
- 0 call edges

[grammar.entrypoint.ts](#file-context-runtime-entrypoints-grammar-entrypoint-ts)

- Subject: grammar
- Concern: entrypoint
- Layer: runtime
- 34 lines of code
- 4 definitions
- 0 call edges

[ontology.entrypoint.ts](#file-context-runtime-entrypoints-ontology-entrypoint-ts)

- Subject: ontology
- Concern: entrypoint
- Layer: runtime
- 45 lines of code
- 8 definitions
- 0 call edges

[root](#folder-context) [runtime](#folder-context-runtime) [entrypoints](#folder-context-runtime-entrypoints)

## algorithm.entrypoint.ts

- Subject: algorithm
- Concern: entrypoint
- Layer: runtime

### Stats

Files 1

Lines of code 14

Blank lines 1

Bytes 902

Definitions 2

Exported 0

Callable 0

Call edges 0

isolated flow 2

Findings no anomalies

symbols:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

grammars:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 59 steps

### Syntax kinds

identifier 27

arguments 10

import_statement 9

import_clause 9

string 9

string_fragment 9

call_expression 9

named_imports 8

### Once only

program 1

array 1

await_expression 1

computed_property_name 1

new_expression 1

arrow_function 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.de47f97b8f4ae36be472e979746097b6382b670282b001e368c7133f500c2ca6.generated.txt)

[root](#folder-context) [runtime](#folder-context-runtime) [entrypoints](#folder-context-runtime-entrypoints)

## grammar.entrypoint.ts

- Subject: grammar
- Concern: entrypoint
- Layer: runtime

### Stats

Files 1

Lines of code 34

Blank lines 3

Bytes 1486

Definitions 4

Exported 0

Callable 0

Call edges 0

isolated flow 4

Findings no anomalies

strict:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

verdicts:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

total:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lines:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 140 steps

### Syntax kinds

identifier 62

property_identifier 29

member_expression 27

call_expression 17

arguments 17

import_specifier 15

string 10

string_fragment 9

### Once only

program 1

object 1

if_statement 1

parenthesized_expression 1

statement_block 1

ternary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.2825cbf7e250d18552ef08719f39287901d913b0e18eea784d0b0d8d2396668a.generated.txt)

[root](#folder-context) [runtime](#folder-context-runtime) [entrypoints](#folder-context-runtime-entrypoints)

## ontology.entrypoint.ts

- Subject: ontology
- Concern: entrypoint
- Layer: runtime

### Stats

Files 1

Lines of code 45

Blank lines 5

Bytes 2246

Definitions 8

Exported 0

Callable 0

Call edges 0

isolated flow 8

Findings no anomalies

argv:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

list:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

strict:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

checksFile:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

checks:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

context:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

issues:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lines:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 190 steps

### Syntax kinds

identifier 91

call_expression 30

arguments 30

property_identifier 26

import_specifier 23

member_expression 22

string 18

string_fragment 17

### Once only

program 1

null 1

number 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.7c9d0c3f2c40c5f433108fbbb850c761c4a1b130093f7c439299ac0058fc41a9.generated.txt)

[root](#folder-context)

## types

A **container** holding **19** files, **1376** lines of code, **204** definitions and **0** call edges.

### Stats

Files 19

Lines of code 1376

Blank lines 198

Bytes 39945

Definitions 204

Exported 204

Callable 0

Call edges 0

isolated flow 204

Findings no anomalies

the folder's walk 2232 steps

### Files

[algorithm.types.ts](#file-context-types-algorithm-types-ts)

- Subject: algorithm
- Concern: types
- Layer: infrastructure
- 111 lines of code
- 17 definitions
- 0 call edges

[architecture.types.ts](#file-context-types-architecture-types-ts)

- Subject: architecture
- Concern: types
- Layer: infrastructure
- 85 lines of code
- 12 definitions
- 0 call edges

[check.types.ts](#file-context-types-check-types-ts)

- Subject: check
- Concern: types
- Layer: infrastructure
- 68 lines of code
- 15 definitions
- 0 call edges

[concept.types.ts](#file-context-types-concept-types-ts)

- Subject: concept
- Concern: types
- Layer: infrastructure
- 21 lines of code
- 4 definitions
- 0 call edges

[context.types.ts](#file-context-types-context-types-ts)

- Subject: context
- Concern: types
- Layer: infrastructure
- 42 lines of code
- 3 definitions
- 0 call edges

[field.types.ts](#file-context-types-field-types-ts)

- Subject: field
- Concern: types
- Layer: infrastructure
- 28 lines of code
- 7 definitions
- 0 call edges

[grammar.document.types.ts](#file-context-types-grammar-document-types-ts)

- Subject: grammar
- Concern: types
- Variant: document
- Layer: infrastructure
- 165 lines of code
- 28 definitions
- 0 call edges

[grammar.types.ts](#file-context-types-grammar-types-ts)

- Subject: grammar
- Concern: types
- Layer: infrastructure
- 121 lines of code
- 16 definitions
- 0 call edges

[layer.types.ts](#file-context-types-layer-types-ts)

- Subject: layer
- Concern: types
- Layer: infrastructure
- 63 lines of code
- 11 definitions
- 0 call edges

[lexicon.types.ts](#file-context-types-lexicon-types-ts)

- Subject: lexicon
- Concern: types
- Layer: infrastructure
- 59 lines of code
- 8 definitions
- 0 call edges

[ontology.types.ts](#file-context-types-ontology-types-ts)

- Subject: ontology
- Concern: types
- Layer: infrastructure
- 57 lines of code
- 11 definitions
- 0 call edges

[reason.concept.types.ts](#file-context-types-reason-concept-types-ts)

- Subject: reason
- Concern: types
- Variant: concept
- Layer: infrastructure
- 63 lines of code
- 9 definitions
- 0 call edges

[reason.node.types.ts](#file-context-types-reason-node-types-ts)

- Subject: reason
- Concern: types
- Variant: node
- Layer: infrastructure
- 73 lines of code
- 11 definitions
- 0 call edges

[reason.surface.types.ts](#file-context-types-reason-surface-types-ts)

- Subject: reason
- Concern: types
- Variant: surface
- Layer: infrastructure
- 55 lines of code
- 9 definitions
- 0 call edges

[reason.types.ts](#file-context-types-reason-types-ts)

- Subject: reason
- Concern: types
- Layer: infrastructure
- 142 lines of code
- 8 definitions
- 0 call edges

[record.types.ts](#file-context-types-record-types-ts)

- Subject: record
- Concern: types
- Layer: infrastructure
- 18 lines of code
- 4 definitions
- 0 call edges

[reference.types.ts](#file-context-types-reference-types-ts)

- Subject: reference
- Concern: types
- Layer: infrastructure
- 34 lines of code
- 10 definitions
- 0 call edges

[validation.types.ts](#file-context-types-validation-types-ts)

- Subject: validation
- Concern: types
- Layer: infrastructure
- 161 lines of code
- 18 definitions
- 0 call edges

[vocabulary.types.ts](#file-context-types-vocabulary-types-ts)

- Subject: vocabulary
- Concern: types
- Layer: infrastructure
- 10 lines of code
- 3 definitions
- 0 call edges

[root](#folder-context) [types](#folder-context-types)

## algorithm.types.ts

- Subject: algorithm
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 111

Blank lines 17

Bytes 3046

Definitions 17

Exported 17

Callable 0

Call edges 0

isolated flow 17

Findings no anomalies

DomainTier:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Production:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DerivationMapEntry:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ContractRecord:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ContractCategory:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Contract:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SymbolEntry:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SymbolFile:63
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ContractSymbolView:67
**isolated** · `in 0` · `out 0`
calls: none
called by: none

AlgoGrammarOptions:73
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ContractFilter:79
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ClosureResult:86
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Cluster:92
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ConcernJoinRow:98
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ConcernResolvers:105
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ContractIssues:110
**isolated** · `in 0` · `out 0`
calls: none
called by: none

AlgoGrammar:115
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 178 steps

### Syntax kinds

type_annotation 84

property_signature 77

property_identifier 77

predefined_type 57

type_identifier 43

array_type 38

export_statement 17

interface_declaration 16

### Once only

program 1

type_alias_declaration 1

parenthesized_type 1

type_query 1

extends_type_clause 1

readonly_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.3636c2348ac314636f81555f9338f5cea87f0ae4fbab2f41ed13366ff0e14864.generated.txt)

[root](#folder-context) [types](#folder-context-types)

## architecture.types.ts

- Subject: architecture
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 85

Blank lines 12

Bytes 2721

Definitions 12

Exported 12

Callable 0

Call edges 0

isolated flow 12

Findings no anomalies

SeverityLevel:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EdgeRelation:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RepairField:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PrincipleRecord:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PrincipleCategory:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Principle:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ArchRelationsOptions:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PrincipleFilter:56
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PrincipleEdge:68
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ResolveResult:70
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ArchRelations:82
**isolated** · `in 0` · `out 0`
calls: none
called by: none

KindDefinition:92
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 140 steps

### Syntax kinds

type_annotation 67

property_signature 63

property_identifier 63

predefined_type 47

type_identifier 34

array_type 33

string 13

string_fragment 13

### Once only

program 1

type_query 1

extends_type_clause 1

null 1

optional_parameter 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.9341381d01a48f3a18f2c085ff57bb875a1682e29912caac7470bda2427b6c15.generated.txt)

[root](#folder-context) [types](#folder-context-types)

## check.types.ts

- Subject: check
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 68

Blank lines 15

Bytes 1900

Definitions 15

Exported 15

Callable 0

Call edges 0

isolated flow 15

Findings no anomalies

CheckQuestion:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CheckAnswers:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CheckFacet:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CheckedRecord:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

UncheckedRecord:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

UnresolvedCheckRef:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SecondCheckHome:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

QuestionCoverage:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CollectionCoverage:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CheckDeclaration:52
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DeclaredCheck:57
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DeclarationField:61
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CheckDeclarationDefect:63
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CheckGaps:70
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CheckResolver:80
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 91 steps

### Syntax kinds

type_annotation 41

property_signature 40

property_identifier 40

predefined_type 35

type_identifier 30

array_type 16

export_statement 15

interface_declaration 12

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

string 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.c1ebbb0fea501f4e9be5ce1249b284a3e54b7ce9bd28a4f9e11b9b4dc24a8c42.generated.txt)

[root](#folder-context) [types](#folder-context-types)

## concept.types.ts

- Subject: concept
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 21

Blank lines 3

Bytes 556

Definitions 4

Exported 4

Callable 0

Call edges 0

isolated flow 4

Findings no anomalies

Concept:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

UnresolvedConceptRef:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

VariantId:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PatternVocabulary:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 21 steps

### Syntax kinds

property_signature 13

property_identifier 13

type_annotation 13

predefined_type 13

readonly_type 6

array_type 6

export_statement 4

interface_declaration 4

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.c673d31fcab8a7f74e9f8d9c3b6a264495589af0e0d7090d1c4b4b6102ee2bf4.generated.txt)

[root](#folder-context) [types](#folder-context-types)

## context.types.ts

- Subject: context
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 42

Blank lines 3

Bytes 1704

Definitions 3

Exported 3

Callable 0

Call edges 0

isolated flow 3

Findings no anomalies

GovlabContextOptions:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Faces:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GovlabContext:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 116 steps

### Syntax kinds

type_annotation 33

property_signature 27

property_identifier 27

type_identifier 26

identifier 23

import_specifier 17

function_type 14

formal_parameters 14

### Once only

program 1

parenthesized_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.a2c1fb5544284d1ddf35b0e3b62a229dac843e186a2b235570b00e389e8bed5e.generated.txt)

[root](#folder-context) [types](#folder-context-types)

## field.types.ts

- Subject: field
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 28

Blank lines 6

Bytes 811

Definitions 7

Exported 7

Callable 0

Call edges 0

isolated flow 7

Findings no anomalies

FieldType:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FieldSpec:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

KindSchema:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DanglingField:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ExemplarMedium:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Exemplar:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DistinctDeclaration:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 36 steps

### Syntax kinds

property_signature 17

property_identifier 17

type_annotation 17

predefined_type 16

type_identifier 12

literal_type 11

string 11

string_fragment 11

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.f05ebb9cc5462040cb3dac86840a5a34db2824d6dc83eece6f0b9d5194f7d5ff.generated.txt)

[root](#folder-context) [types](#folder-context-types)

## grammar.document.types.ts

- Subject: grammar
- Concern: types
- Variant: document
- Layer: infrastructure

### Stats

Files 1

Lines of code 165

Blank lines 27

Bytes 4041

Definitions 28

Exported 28

Callable 0

Call edges 0

isolated flow 28

Findings no anomalies

PagPopulation:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PagCheck:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PagFailureArm:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PagResult:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PagGate:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PagNodeTag:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PagNode:42
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PagNodeField:59
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PagNodeFieldValue:61
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PagDeclaration:66
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PagInvariant:73
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PagReport:82
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PagRetiredKind:87
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PagRetired:89
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PagDocument:95
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PagDefectCode:105
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PagDefect:131
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ValidateResult:137
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TemplateResolveResult:142
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MarkerHit:148
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GateStep:153
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FrontmatterRead:160
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HeaderKind:165
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ParsedHeader:167
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DocumentKind:175
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DocumentSource:177
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PagText:183
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DocumentVerdict:188
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 170 steps

### Syntax kinds

property_signature 90

property_identifier 90

type_annotation 90

predefined_type 70

literal_type 68

union_type 64

type_identifier 52

string 41

### Once only

program 1

readonly_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.4d653cb6c35f5dd8f6798937a49500f1cbfe78aa14c9857150f0ce7e6a09cb82.generated.txt)

[root](#folder-context) [types](#folder-context-types)

## grammar.types.ts

- Subject: grammar
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 121

Blank lines 16

Bytes 3836

Definitions 16

Exported 16

Callable 0

Call edges 0

isolated flow 16

Findings no anomalies

KeywordRole:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

KeywordRecord:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DocumentTypeRecord:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ProductionRecord:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TemplateSlot:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TemplateRecord:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PagData:56
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ContractResolver:64
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PagGrammarOptions:68
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ContextForResult:73
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GrammarIssues:83
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PagGrammar:94
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GrammarIndexes:114
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GrammarContext:121
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GrammarFile:127
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TemplateRef:133
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 225 steps

### Syntax kinds

type_annotation 109

property_signature 96

property_identifier 96

predefined_type 78

type_identifier 57

array_type 39

identifier 19

function_type 18

### Once only

program 1

tuple_type 1

rest_type 1

optional_parameter 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.31740219b09f22dd70cc3aa0b4b108c3ace1a148016804b1ca42b95b95ebce1d.generated.txt)

[root](#folder-context) [types](#folder-context-types)

## layer.types.ts

- Subject: layer
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 63

Blank lines 11

Bytes 1775

Definitions 11

Exported 11

Callable 0

Call edges 0

isolated flow 11

Findings no anomalies

Layer:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LayerEdgeKind:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ResolutionMechanism:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LayerEdge:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LayerMembership:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TensionResolution:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TensionGap:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TensionPair:42
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LayerJoin:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RefMaps:59
**isolated** · `in 0` · `out 0`
calls: none
called by: none

JoinState:65
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 105 steps

### Syntax kinds

type_annotation 43

property_signature 38

property_identifier 38

predefined_type 38

type_identifier 29

export_statement 11

identifier 10

interface_declaration 9

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.6b98a1e9740ad38addb4dd090834e82df48ef3606337254ec833be3afc33a92b.generated.txt)

[root](#folder-context) [types](#folder-context-types)

## lexicon.types.ts

- Subject: lexicon
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 59

Blank lines 8

Bytes 1747

Definitions 8

Exported 8

Callable 0

Call edges 0

isolated flow 8

Findings no anomalies

ExampleShape:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TermRecord:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TermCategory:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Term:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LexiconOptions:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TermFilter:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Lexicon:52
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PlacedFile:61
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 99 steps

### Syntax kinds

type_annotation 43

property_signature 39

property_identifier 39

predefined_type 29

type_identifier 24

array_type 14

identifier 11

export_statement 8

### Once only

program 1

type_alias_declaration 1

type_query 1

extends_type_clause 1

optional_parameter 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.9f40957a15be59a86fac5e1f9d77748e161ceec85bc4085aaddd9b639584ac2c.generated.txt)

[root](#folder-context) [types](#folder-context-types)

## ontology.types.ts

- Subject: ontology
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 57

Blank lines 11

Bytes 1778

Definitions 11

Exported 11

Callable 0

Call edges 0

isolated flow 11

Findings no anomalies

Logger:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

OntologyIssues:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Edge:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Ontology:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

OntologyOptions:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

OntologyAudit:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BaseFaceConfig:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FaceContext:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

OntologyFaceDefinition:52
**isolated** · `in 0` · `out 0`
calls: none
called by: none

JsonDirOptions:58
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Normalizer:63
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 165 steps

### Syntax kinds

type_annotation 54

type_identifier 43

predefined_type 37

property_signature 32

property_identifier 32

identifier 24

function_type 20

formal_parameters 20

### Once only

program 1

object_type 1

parenthesized_type 1

default_type 1

type_alias_declaration 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.463bd8fef0f34408a41240dd6c345577536b8063560d3c258d3b42ebc320bc62.generated.txt)

[root](#folder-context) [types](#folder-context-types)

## reason.concept.types.ts

- Subject: reason
- Concern: types
- Variant: concept
- Layer: infrastructure

### Stats

Files 1

Lines of code 63

Blank lines 9

Bytes 1409

Definitions 9

Exported 9

Callable 0

Call edges 0

isolated flow 9

Findings no anomalies

Dimension:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Lens:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Mode:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Representation:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MathDomain:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PatternType:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Model:52
**isolated** · `in 0` · `out 0`
calls: none
called by: none

UniversalAxis:61
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ReasonMaps:68
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 69 steps

### Syntax kinds

property_signature 46

property_identifier 46

type_annotation 46

predefined_type 46

array_type 19

type_identifier 12

export_statement 9

interface_declaration 9

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

identifier 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.aa61ff4063cebf9911bf54083cfa92aeada0c311d0ffe281cd1f7deef22724e7.generated.txt)

[root](#folder-context) [types](#folder-context-types)

## reason.node.types.ts

- Subject: reason
- Concern: types
- Variant: node
- Layer: infrastructure

### Stats

Files 1

Lines of code 73

Blank lines 10

Bytes 1452

Definitions 11

Exported 11

Callable 0

Call edges 0

isolated flow 11

Findings no anomalies

ReasonLayer:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MathType:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Axis:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ReasonNode:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SubstrateNode:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CycleRecursion:48
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Substrate:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LoopStage:59
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LoopTransition:64
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DerivationLoop:73
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ReasonEdge:79
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 77 steps

### Syntax kinds

property_signature 51

property_identifier 51

type_annotation 51

predefined_type 47

type_identifier 15

export_statement 11

interface_declaration 11

interface_body 11

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.cd579c7161015e6802de068ba0e34fd8c130169c49db4e5a234dea47b172b495.generated.txt)

[root](#folder-context) [types](#folder-context-types)

## reason.surface.types.ts

- Subject: reason
- Concern: types
- Variant: surface
- Layer: infrastructure

### Stats

Files 1

Lines of code 55

Blank lines 9

Bytes 1399

Definitions 9

Exported 9

Callable 0

Call edges 0

isolated flow 9

Findings no anomalies

Verdict:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EvidenceSource:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PredicateType:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TestSurfacePredicate:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TestSurfaceEvidence:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TestSurface:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Technique:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Invariant:48
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FailureShape:55
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 67 steps

### Syntax kinds

property_signature 35

property_identifier 35

type_annotation 35

predefined_type 33

type_identifier 14

array_type 11

export_statement 9

identifier 6

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.5fc4eda66c8f159c2d36183cc950007f9d8dc2dc8fc8e6a272b7ff45aab295cc.generated.txt)

[root](#folder-context) [types](#folder-context-types)

## reason.types.ts

- Subject: reason
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 142

Blank lines 8

Bytes 4442

Definitions 8

Exported 8

Callable 0

Call edges 0

isolated flow 8

Findings no anomalies

ReasonData:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CollectionKind:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ReasonResolution:71
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ReasonOntologyIssues:76
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ConceptIndexes:89
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ReasonIndexes:96
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ReasonOntologyOptions:113
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ReasonOntology:118
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 303 steps

### Syntax kinds

type_annotation 109

property_signature 101

property_identifier 101

type_identifier 97

predefined_type 50

array_type 47

identifier 33

function_type 31

### Once only

program 1

type_alias_declaration 1

undefined 1

optional_parameter 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.9f94a585a34064e16b515af4c02321c5ad21eb4e27f51105fde1574bc5d39987.generated.txt)

[root](#folder-context) [types](#folder-context-types)

## record.types.ts

- Subject: record
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 18

Blank lines 3

Bytes 445

Definitions 4

Exported 4

Callable 0

Call edges 0

isolated flow 4

Findings no anomalies

UnreadReason:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

UnreadKey:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TrackedRecord:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RecordOrigin:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 25 steps

### Syntax kinds

property_signature 11

property_identifier 11

type_annotation 11

predefined_type 11

type_identifier 10

export_statement 4

generic_type 4

type_arguments 4

### Once only

program 1

type_alias_declaration 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.3ee9febb47ff228300f0504f4c787d5269eb4b6c533d51c3f5bee09c2c0a9c5c.generated.txt)

[root](#folder-context) [types](#folder-context-types)

## reference.types.ts

- Subject: reference
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 34

Blank lines 10

Bytes 1230

Definitions 10

Exported 10

Callable 0

Call edges 0

isolated flow 10

Findings no anomalies

KindMembers:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PagTargets:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TargetResolverFaces:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

IdRecord:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

AlgoContractView:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ReasonKindFaces:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CollectionRefFaces:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PagGroundingFaces:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GrammarGroundingFaces:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ReasonRef:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 82 steps

### Syntax kinds

type_annotation 30

type_identifier 25

property_signature 25

property_identifier 25

predefined_type 18

export_statement 10

function_type 10

formal_parameters 10

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

readonly_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.f393898129456f32b66dbb58ca3bbd65a2cf86831db9a6e0eb5d8af7f650c783.generated.txt)

[root](#folder-context) [types](#folder-context-types)

## validation.types.ts

- Subject: validation
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 161

Blank lines 18

Bytes 5327

Definitions 18

Exported 18

Callable 0

Call edges 0

isolated flow 18

Findings no anomalies

MisspelledForce:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CrossFaceIssues:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

UnresolvedEdge:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RelationKindViolation:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LexDefect:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

KindConsistencyViolation:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ExemplarGap:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EmptyRequiredField:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

InvalidSeverity:55
**isolated** · `in 0` · `out 0`
calls: none
called by: none

AsciiArrow:60
**isolated** · `in 0` · `out 0`
calls: none
called by: none

AdjacentPair:66
**isolated** · `in 0` · `out 0`
calls: none
called by: none

InvalidDistinct:73
**isolated** · `in 0` · `out 0`
calls: none
called by: none

AliasDefect:79
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RepairDefect:85
**isolated** · `in 0` · `out 0`
calls: none
called by: none

AliasHolder:92
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ReasonNativeIssues:100
**isolated** · `in 0` · `out 0`
calls: none
called by: none

IntegrityIssues:115
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ResolutionIssues:125
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 247 steps

### Syntax kinds

property_signature 167

property_identifier 167

type_annotation 167

predefined_type 120

array_type 73

type_identifier 46

object_type 20

export_statement 18

### Once only

program 1

generic_type 1

type_arguments 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.326f69c2ee588332c93b1350f3a8cecf9c52e37f8b07c8f32725621e0e1982de.generated.txt)

[root](#folder-context) [types](#folder-context-types)

## vocabulary.types.ts

- Subject: vocabulary
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 10

Blank lines 2

Bytes 326

Definitions 3

Exported 3

Callable 0

Call edges 0

isolated flow 3

Findings no anomalies

VocabularyEntry:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ClosedVocabulary:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ForceKind:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 16 steps

### Syntax kinds

type_identifier 6

predefined_type 5

property_signature 5

property_identifier 5

type_annotation 5

export_statement 3

literal_type 3

string 3

### Once only

program 1

type_parameters 1

type_parameter 1

constraint 1

default_type 1

readonly_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.7a20699646372da182dc9a5c3a67eb8950937e17ac329c4db542ae0652acbea5.generated.txt)

---

[GovLab Constants](36-Anatomy.GovLab-Constants) · [GovLab Docs](38-Anatomy.GovLab-Docs)

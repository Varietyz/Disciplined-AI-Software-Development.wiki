# Bane's Lab Build Scripts — Anatomy — Bane's Lab

> A member holding 325 files, 17976 lines of code, 3944 definitions and 1149 call edges.

Canonical: https://banes-lab.com/anatomy/build-scripts

# The Anatomy

Source trees, walks and definitions

# Bane's Lab Build Scripts

[View on GitHub](https://github.com/Varietyz/Disciplined-AI-Software-Development/tree/main/infrastructure/banes-lab.build.scripts)

## Files

- [root](#folder-build-scripts)

- [configuration](#folder-build-scripts-configuration)

- [constants](#folder-build-scripts-configuration-constants)

- [anatomy.constants.ts](#file-build-scripts-configuration-constants-anatomy-constants-ts)
- [asset.constants.ts](#file-build-scripts-configuration-constants-asset-constants-ts)
- [binding.constants.ts](#file-build-scripts-configuration-constants-binding-constants-ts)
- [browser.constants.ts](#file-build-scripts-configuration-constants-browser-constants-ts)
- [catalog.constants.ts](#file-build-scripts-configuration-constants-catalog-constants-ts)
- [config.constants.ts](#file-build-scripts-configuration-constants-config-constants-ts)
- [diagram.constants.ts](#file-build-scripts-configuration-constants-diagram-constants-ts)
- [exclusion.constants.ts](#file-build-scripts-configuration-constants-exclusion-constants-ts)
- [filter.constants.ts](#file-build-scripts-configuration-constants-filter-constants-ts)
- [graph.constants.ts](#file-build-scripts-configuration-constants-graph-constants-ts)
- [icons.constants.ts](#file-build-scripts-configuration-constants-icons-constants-ts)
- [learning.constants.ts](#file-build-scripts-configuration-constants-learning-constants-ts)
- [loader.constants.ts](#file-build-scripts-configuration-constants-loader-constants-ts)
- [ontology.constants.ts](#file-build-scripts-configuration-constants-ontology-constants-ts)
- [reference.constants.ts](#file-build-scripts-configuration-constants-reference-constants-ts)
- [server.constants.ts](#file-build-scripts-configuration-constants-server-constants-ts)
- [site.constants.ts](#file-build-scripts-configuration-constants-site-constants-ts)
- [surface.constants.ts](#file-build-scripts-configuration-constants-surface-constants-ts)
- [tree.constants.ts](#file-build-scripts-configuration-constants-tree-constants-ts)
- [strings](#folder-build-scripts-configuration-strings)

- [anatomy.strings.ts](#file-build-scripts-configuration-strings-anatomy-strings-ts)
- [asset.strings.ts](#file-build-scripts-configuration-strings-asset-strings-ts)
- [browser.strings.ts](#file-build-scripts-configuration-strings-browser-strings-ts)
- [catalog.strings.ts](#file-build-scripts-configuration-strings-catalog-strings-ts)
- [chapter.strings.ts](#file-build-scripts-configuration-strings-chapter-strings-ts)
- [coordination.strings.ts](#file-build-scripts-configuration-strings-coordination-strings-ts)
- [definition.strings.ts](#file-build-scripts-configuration-strings-definition-strings-ts)
- [diagram.strings.ts](#file-build-scripts-configuration-strings-diagram-strings-ts)
- [element.strings.ts](#file-build-scripts-configuration-strings-element-strings-ts)
- [folder.strings.ts](#file-build-scripts-configuration-strings-folder-strings-ts)
- [graph.strings.ts](#file-build-scripts-configuration-strings-graph-strings-ts)
- [icons.strings.ts](#file-build-scripts-configuration-strings-icons-strings-ts)
- [link.strings.ts](#file-build-scripts-configuration-strings-link-strings-ts)
- [metric.strings.ts](#file-build-scripts-configuration-strings-metric-strings-ts)
- [ontology.strings.ts](#file-build-scripts-configuration-strings-ontology-strings-ts)
- [page.strings.ts](#file-build-scripts-configuration-strings-page-strings-ts)
- [payload.strings.ts](#file-build-scripts-configuration-strings-payload-strings-ts)
- [route.strings.ts](#file-build-scripts-configuration-strings-route-strings-ts)
- [server.strings.ts](#file-build-scripts-configuration-strings-server-strings-ts)
- [site.strings.ts](#file-build-scripts-configuration-strings-site-strings-ts)
- [surface.strings.ts](#file-build-scripts-configuration-strings-surface-strings-ts)
- [text.strings.ts](#file-build-scripts-configuration-strings-text-strings-ts)
- [validation.strings.ts](#file-build-scripts-configuration-strings-validation-strings-ts)
- [core](#folder-build-scripts-core)

- [adapters](#folder-build-scripts-core-adapters)

- [browser.adapter.ts](#file-build-scripts-core-adapters-browser-adapter-ts)
- [diagram.adapter.ts](#file-build-scripts-core-adapters-diagram-adapter-ts)
- [document.adapter.ts](#file-build-scripts-core-adapters-document-adapter-ts)
- [server.adapter.ts](#file-build-scripts-core-adapters-server-adapter-ts)
- [surface.adapter.ts](#file-build-scripts-core-adapters-surface-adapter-ts)
- [analyzers](#folder-build-scripts-core-analyzers)

- [asset.analyzer.ts](#file-build-scripts-core-analyzers-asset-analyzer-ts)
- [graph.analyzer.ts](#file-build-scripts-core-analyzers-graph-analyzer-ts)
- [learning.analyzer.ts](#file-build-scripts-core-analyzers-learning-analyzer-ts)
- [converters](#folder-build-scripts-core-converters)

- [anatomy.converter.ts](#file-build-scripts-core-converters-anatomy-converter-ts)
- [anatomy.index.converter.ts](#file-build-scripts-core-converters-anatomy-index-converter-ts)
- [architecture.index.converter.ts](#file-build-scripts-core-converters-architecture-index-converter-ts)
- [base.converter.ts](#file-build-scripts-core-converters-base-converter-ts)
- [baseline.converter.ts](#file-build-scripts-core-converters-baseline-converter-ts)
- [browser.converter.ts](#file-build-scripts-core-converters-browser-converter-ts)
- [build.converter.ts](#file-build-scripts-core-converters-build-converter-ts)
- [catalog.converter.ts](#file-build-scripts-core-converters-catalog-converter-ts)
- [catalog.grammar.converter.ts](#file-build-scripts-core-converters-catalog-grammar-converter-ts)
- [check.converter.ts](#file-build-scripts-core-converters-check-converter-ts)
- [company.converter.ts](#file-build-scripts-core-converters-company-converter-ts)
- [config.converter.ts](#file-build-scripts-core-converters-config-converter-ts)
- [diagram.converter.ts](#file-build-scripts-core-converters-diagram-converter-ts)
- [document.converter.ts](#file-build-scripts-core-converters-document-converter-ts)
- [figure.converter.ts](#file-build-scripts-core-converters-figure-converter-ts)
- [filter.converter.ts](#file-build-scripts-core-converters-filter-converter-ts)
- [folder.converter.ts](#file-build-scripts-core-converters-folder-converter-ts)
- [grammar.converter.ts](#file-build-scripts-core-converters-grammar-converter-ts)
- [grammar.reference.converter.ts](#file-build-scripts-core-converters-grammar-reference-converter-ts)
- [graph.code.converter.ts](#file-build-scripts-core-converters-graph-code-converter-ts)
- [graph.concept.converter.ts](#file-build-scripts-core-converters-graph-concept-converter-ts)
- [graph.concern.converter.ts](#file-build-scripts-core-converters-graph-concern-converter-ts)
- [graph.converter.ts](#file-build-scripts-core-converters-graph-converter-ts)
- [graph.link.converter.ts](#file-build-scripts-core-converters-graph-link-converter-ts)
- [graph.ontology.converter.ts](#file-build-scripts-core-converters-graph-ontology-converter-ts)
- [graph.segment.converter.ts](#file-build-scripts-core-converters-graph-segment-converter-ts)
- [graph.site.converter.ts](#file-build-scripts-core-converters-graph-site-converter-ts)
- [graph.source.converter.ts](#file-build-scripts-core-converters-graph-source-converter-ts)
- [identifier.converter.ts](#file-build-scripts-core-converters-identifier-converter-ts)
- [index.converter.ts](#file-build-scripts-core-converters-index-converter-ts)
- [index.filter.converter.ts](#file-build-scripts-core-converters-index-filter-converter-ts)
- [index.page.converter.ts](#file-build-scripts-core-converters-index-page-converter-ts)
- [index.source.converter.ts](#file-build-scripts-core-converters-index-source-converter-ts)
- [journal.converter.ts](#file-build-scripts-core-converters-journal-converter-ts)
- [layer.converter.ts](#file-build-scripts-core-converters-layer-converter-ts)
- [layer.reference.converter.ts](#file-build-scripts-core-converters-layer-reference-converter-ts)
- [learning.catalog.converter.ts](#file-build-scripts-core-converters-learning-catalog-converter-ts)
- [learning.converter.ts](#file-build-scripts-core-converters-learning-converter-ts)
- [lexicon.converter.ts](#file-build-scripts-core-converters-lexicon-converter-ts)
- [link.converter.ts](#file-build-scripts-core-converters-link-converter-ts)
- [location.converter.ts](#file-build-scripts-core-converters-location-converter-ts)
- [markup.converter.ts](#file-build-scripts-core-converters-markup-converter-ts)
- [metric.converter.ts](#file-build-scripts-core-converters-metric-converter-ts)
- [ontology.converter.ts](#file-build-scripts-core-converters-ontology-converter-ts)
- [ontology.index.converter.ts](#file-build-scripts-core-converters-ontology-index-converter-ts)
- [ontology.reference.converter.ts](#file-build-scripts-core-converters-ontology-reference-converter-ts)
- [ontology.vocabulary.converter.ts](#file-build-scripts-core-converters-ontology-vocabulary-converter-ts)
- [page.converter.ts](#file-build-scripts-core-converters-page-converter-ts)
- [payload.converter.ts](#file-build-scripts-core-converters-payload-converter-ts)
- [reason.catalog.converter.ts](#file-build-scripts-core-converters-reason-catalog-converter-ts)
- [reason.converter.ts](#file-build-scripts-core-converters-reason-converter-ts)
- [reason.index.converter.ts](#file-build-scripts-core-converters-reason-index-converter-ts)
- [reason.loop.converter.ts](#file-build-scripts-core-converters-reason-loop-converter-ts)
- [reason.reference.converter.ts](#file-build-scripts-core-converters-reason-reference-converter-ts)
- [record.converter.ts](#file-build-scripts-core-converters-record-converter-ts)
- [reference.converter.ts](#file-build-scripts-core-converters-reference-converter-ts)
- [reference.field.converter.ts](#file-build-scripts-core-converters-reference-field-converter-ts)
- [report.converter.ts](#file-build-scripts-core-converters-report-converter-ts)
- [route.converter.ts](#file-build-scripts-core-converters-route-converter-ts)
- [schema.converter.ts](#file-build-scripts-core-converters-schema-converter-ts)
- [search.converter.ts](#file-build-scripts-core-converters-search-converter-ts)
- [search.index.converter.ts](#file-build-scripts-core-converters-search-index-converter-ts)
- [section.converter.ts](#file-build-scripts-core-converters-section-converter-ts)
- [section.segment.converter.ts](#file-build-scripts-core-converters-section-segment-converter-ts)
- [site.converter.ts](#file-build-scripts-core-converters-site-converter-ts)
- [snapshot.converter.ts](#file-build-scripts-core-converters-snapshot-converter-ts)
- [source.converter.ts](#file-build-scripts-core-converters-source-converter-ts)
- [source.route.converter.ts](#file-build-scripts-core-converters-source-route-converter-ts)
- [specifier.converter.ts](#file-build-scripts-core-converters-specifier-converter-ts)
- [structure.converter.ts](#file-build-scripts-core-converters-structure-converter-ts)
- [style.converter.ts](#file-build-scripts-core-converters-style-converter-ts)
- [surface.converter.ts](#file-build-scripts-core-converters-surface-converter-ts)
- [tab.converter.ts](#file-build-scripts-core-converters-tab-converter-ts)
- [view.converter.ts](#file-build-scripts-core-converters-view-converter-ts)
- [vocabulary.converter.ts](#file-build-scripts-core-converters-vocabulary-converter-ts)
- [walk.converter.ts](#file-build-scripts-core-converters-walk-converter-ts)
- [coordinators](#folder-build-scripts-core-coordinators)

- [anatomy.coordinator.ts](#file-build-scripts-core-coordinators-anatomy-coordinator-ts)
- [catalog.coordinator.ts](#file-build-scripts-core-coordinators-catalog-coordinator-ts)
- [catalog.index.coordinator.ts](#file-build-scripts-core-coordinators-catalog-index-coordinator-ts)
- [chapter.coordinator.ts](#file-build-scripts-core-coordinators-chapter-coordinator-ts)
- [config.coordinator.ts](#file-build-scripts-core-coordinators-config-coordinator-ts)
- [diagram.coordinator.ts](#file-build-scripts-core-coordinators-diagram-coordinator-ts)
- [graph.coordinator.ts](#file-build-scripts-core-coordinators-graph-coordinator-ts)
- [icons.coordinator.ts](#file-build-scripts-core-coordinators-icons-coordinator-ts)
- [learning.coordinator.ts](#file-build-scripts-core-coordinators-learning-coordinator-ts)
- [link.coordinator.ts](#file-build-scripts-core-coordinators-link-coordinator-ts)
- [metric.coordinator.ts](#file-build-scripts-core-coordinators-metric-coordinator-ts)
- [ontology.coordinator.ts](#file-build-scripts-core-coordinators-ontology-coordinator-ts)
- [page.coordinator.ts](#file-build-scripts-core-coordinators-page-coordinator-ts)
- [payload.coordinator.ts](#file-build-scripts-core-coordinators-payload-coordinator-ts)
- [server.coordinator.ts](#file-build-scripts-core-coordinators-server-coordinator-ts)
- [surface.coordinator.ts](#file-build-scripts-core-coordinators-surface-coordinator-ts)
- [validation.coordinator.ts](#file-build-scripts-core-coordinators-validation-coordinator-ts)
- [counters](#folder-build-scripts-core-counters)

- [metric.counter.ts](#file-build-scripts-core-counters-metric-counter-ts)
- [factories](#folder-build-scripts-core-factories)

- [browser.factory.ts](#file-build-scripts-core-factories-browser-factory-ts)
- [certificate.factory.ts](#file-build-scripts-core-factories-certificate-factory-ts)
- [graph.factory.ts](#file-build-scripts-core-factories-graph-factory-ts)
- [producer.factory.ts](#file-build-scripts-core-factories-producer-factory-ts)
- [reference.factory.ts](#file-build-scripts-core-factories-reference-factory-ts)
- [server.factory.ts](#file-build-scripts-core-factories-server-factory-ts)
- [step.factory.ts](#file-build-scripts-core-factories-step-factory-ts)
- [walk.factory.ts](#file-build-scripts-core-factories-walk-factory-ts)
- [formatters](#folder-build-scripts-core-formatters)

- [anatomy.formatter.ts](#file-build-scripts-core-formatters-anatomy-formatter-ts)
- [catalog.formatter.ts](#file-build-scripts-core-formatters-catalog-formatter-ts)
- [company.formatter.ts](#file-build-scripts-core-formatters-company-formatter-ts)
- [data.formatter.ts](#file-build-scripts-core-formatters-data-formatter-ts)
- [diagram.formatter.ts](#file-build-scripts-core-formatters-diagram-formatter-ts)
- [graph.formatter.ts](#file-build-scripts-core-formatters-graph-formatter-ts)
- [icons.formatter.ts](#file-build-scripts-core-formatters-icons-formatter-ts)
- [index.formatter.ts](#file-build-scripts-core-formatters-index-formatter-ts)
- [learning.formatter.ts](#file-build-scripts-core-formatters-learning-formatter-ts)
- [link.formatter.ts](#file-build-scripts-core-formatters-link-formatter-ts)
- [markdown.formatter.ts](#file-build-scripts-core-formatters-markdown-formatter-ts)
- [metric.formatter.ts](#file-build-scripts-core-formatters-metric-formatter-ts)
- [ontology.formatter.ts](#file-build-scripts-core-formatters-ontology-formatter-ts)
- [page.formatter.ts](#file-build-scripts-core-formatters-page-formatter-ts)
- [record.formatter.ts](#file-build-scripts-core-formatters-record-formatter-ts)
- [reference.formatter.ts](#file-build-scripts-core-formatters-reference-formatter-ts)
- [route.formatter.ts](#file-build-scripts-core-formatters-route-formatter-ts)
- [search.formatter.ts](#file-build-scripts-core-formatters-search-formatter-ts)
- [section.formatter.ts](#file-build-scripts-core-formatters-section-formatter-ts)
- [server.formatter.ts](#file-build-scripts-core-formatters-server-formatter-ts)
- [site.formatter.ts](#file-build-scripts-core-formatters-site-formatter-ts)
- [source.formatter.ts](#file-build-scripts-core-formatters-source-formatter-ts)
- [tab.formatter.ts](#file-build-scripts-core-formatters-tab-formatter-ts)
- [tree.formatter.ts](#file-build-scripts-core-formatters-tree-formatter-ts)
- [validation.formatter.ts](#file-build-scripts-core-formatters-validation-formatter-ts)
- [vocabulary.formatter.ts](#file-build-scripts-core-formatters-vocabulary-formatter-ts)
- [guards](#folder-build-scripts-core-guards)

- [catalog.guard.ts](#file-build-scripts-core-guards-catalog-guard-ts)
- [site.guard.ts](#file-build-scripts-core-guards-site-guard-ts)
- [ids](#folder-build-scripts-core-ids)

- [element.ids.ts](#file-build-scripts-core-ids-element-ids-ts)
- [loaders](#folder-build-scripts-core-loaders)

- [asset.loader.ts](#file-build-scripts-core-loaders-asset-loader-ts)
- [build.loader.ts](#file-build-scripts-core-loaders-build-loader-ts)
- [catalog.loader.ts](#file-build-scripts-core-loaders-catalog-loader-ts)
- [coordination.loader.ts](#file-build-scripts-core-loaders-coordination-loader-ts)
- [diagram.loader.ts](#file-build-scripts-core-loaders-diagram-loader-ts)
- [folder.loader.ts](#file-build-scripts-core-loaders-folder-loader-ts)
- [graph.loader.ts](#file-build-scripts-core-loaders-graph-loader-ts)
- [heritage.loader.ts](#file-build-scripts-core-loaders-heritage-loader-ts)
- [icons.loader.ts](#file-build-scripts-core-loaders-icons-loader-ts)
- [manifest.loader.ts](#file-build-scripts-core-loaders-manifest-loader-ts)
- [metric.loader.ts](#file-build-scripts-core-loaders-metric-loader-ts)
- [reference.loader.ts](#file-build-scripts-core-loaders-reference-loader-ts)
- [search.loader.ts](#file-build-scripts-core-loaders-search-loader-ts)
- [site.loader.ts](#file-build-scripts-core-loaders-site-loader-ts)
- [source.loader.ts](#file-build-scripts-core-loaders-source-loader-ts)
- [structure.loader.ts](#file-build-scripts-core-loaders-structure-loader-ts)
- [surface.loader.ts](#file-build-scripts-core-loaders-surface-loader-ts)
- [tree.loader.ts](#file-build-scripts-core-loaders-tree-loader-ts)
- [persistence](#folder-build-scripts-core-persistence)

- [asset.persistence.ts](#file-build-scripts-core-persistence-asset-persistence-ts)
- [baseline.persistence.ts](#file-build-scripts-core-persistence-baseline-persistence-ts)
- [catalog.persistence.ts](#file-build-scripts-core-persistence-catalog-persistence-ts)
- [coordination.persistence.ts](#file-build-scripts-core-persistence-coordination-persistence-ts)
- [diagram.persistence.ts](#file-build-scripts-core-persistence-diagram-persistence-ts)
- [folder.persistence.ts](#file-build-scripts-core-persistence-folder-persistence-ts)
- [graph.persistence.ts](#file-build-scripts-core-persistence-graph-persistence-ts)
- [icons.persistence.ts](#file-build-scripts-core-persistence-icons-persistence-ts)
- [journal.persistence.ts](#file-build-scripts-core-persistence-journal-persistence-ts)
- [page.persistence.ts](#file-build-scripts-core-persistence-page-persistence-ts)
- [route.persistence.ts](#file-build-scripts-core-persistence-route-persistence-ts)
- [tab.persistence.ts](#file-build-scripts-core-persistence-tab-persistence-ts)
- [text.persistence.ts](#file-build-scripts-core-persistence-text-persistence-ts)
- [tree.persistence.ts](#file-build-scripts-core-persistence-tree-persistence-ts)
- [pipelines](#folder-build-scripts-core-pipelines)

- [site.pipeline.ts](#file-build-scripts-core-pipelines-site-pipeline-ts)
- [plugins](#folder-build-scripts-core-plugins)

- [server.plugin.ts](#file-build-scripts-core-plugins-server-plugin-ts)
- [site.plugin.ts](#file-build-scripts-core-plugins-site-plugin-ts)
- [predicates](#folder-build-scripts-core-predicates)

- [asset.predicate.ts](#file-build-scripts-core-predicates-asset-predicate-ts)
- [exclusion.predicate.ts](#file-build-scripts-core-predicates-exclusion-predicate-ts)
- [folder.predicate.ts](#file-build-scripts-core-predicates-folder-predicate-ts)
- [graph.predicate.ts](#file-build-scripts-core-predicates-graph-predicate-ts)
- [route.predicate.ts](#file-build-scripts-core-predicates-route-predicate-ts)
- [producers](#folder-build-scripts-core-producers)

- [check.producer.ts](#file-build-scripts-core-producers-check-producer-ts)
- [concept.producer.ts](#file-build-scripts-core-producers-concept-producer-ts)
- [concern.producer.ts](#file-build-scripts-core-producers-concern-producer-ts)
- [evidence.producer.ts](#file-build-scripts-core-producers-evidence-producer-ts)
- [governance.producer.ts](#file-build-scripts-core-producers-governance-producer-ts)
- [layer.producer.ts](#file-build-scripts-core-producers-layer-producer-ts)
- [link.producer.ts](#file-build-scripts-core-producers-link-producer-ts)
- [ontology.producer.ts](#file-build-scripts-core-producers-ontology-producer-ts)
- [page.producer.ts](#file-build-scripts-core-producers-page-producer-ts)
- [reference.producer.ts](#file-build-scripts-core-producers-reference-producer-ts)
- [route.producer.ts](#file-build-scripts-core-producers-route-producer-ts)
- [section.producer.ts](#file-build-scripts-core-producers-section-producer-ts)
- [source.producer.ts](#file-build-scripts-core-producers-source-producer-ts)
- [registries](#folder-build-scripts-core-registries)

- [producer.registry.ts](#file-build-scripts-core-registries-producer-registry-ts)
- [step.registry.ts](#file-build-scripts-core-registries-step-registry-ts)
- [resolvers](#folder-build-scripts-core-resolvers)

- [asset.resolver.ts](#file-build-scripts-core-resolvers-asset-resolver-ts)
- [binding.resolver.ts](#file-build-scripts-core-resolvers-binding-resolver-ts)
- [browser.resolver.ts](#file-build-scripts-core-resolvers-browser-resolver-ts)
- [catalog.resolver.ts](#file-build-scripts-core-resolvers-catalog-resolver-ts)
- [diagram.resolver.ts](#file-build-scripts-core-resolvers-diagram-resolver-ts)
- [evidence.resolver.ts](#file-build-scripts-core-resolvers-evidence-resolver-ts)
- [graph.resolver.ts](#file-build-scripts-core-resolvers-graph-resolver-ts)
- [icons.resolver.ts](#file-build-scripts-core-resolvers-icons-resolver-ts)
- [link.resolver.ts](#file-build-scripts-core-resolvers-link-resolver-ts)
- [ontology.resolver.ts](#file-build-scripts-core-resolvers-ontology-resolver-ts)
- [page.resolver.ts](#file-build-scripts-core-resolvers-page-resolver-ts)
- [payload.resolver.ts](#file-build-scripts-core-resolvers-payload-resolver-ts)
- [reference.resolver.ts](#file-build-scripts-core-resolvers-reference-resolver-ts)
- [route.resolver.ts](#file-build-scripts-core-resolvers-route-resolver-ts)
- [rule.resolver.ts](#file-build-scripts-core-resolvers-rule-resolver-ts)
- [selectors](#folder-build-scripts-core-selectors)

- [base.selector.ts](#file-build-scripts-core-selectors-base-selector-ts)
- [catalog.selector.ts](#file-build-scripts-core-selectors-catalog-selector-ts)
- [markup.selector.ts](#file-build-scripts-core-selectors-markup-selector-ts)
- [page.selector.ts](#file-build-scripts-core-selectors-page-selector-ts)
- [site.selector.ts](#file-build-scripts-core-selectors-site-selector-ts)
- [steps](#folder-build-scripts-core-steps)

- [asset.step.ts](#file-build-scripts-core-steps-asset-step-ts)
- [chapter.step.ts](#file-build-scripts-core-steps-chapter-step-ts)
- [diagram.step.ts](#file-build-scripts-core-steps-diagram-step-ts)
- [graph.step.ts](#file-build-scripts-core-steps-graph-step-ts)
- [icons.step.ts](#file-build-scripts-core-steps-icons-step-ts)
- [link.step.ts](#file-build-scripts-core-steps-link-step-ts)
- [metric.step.ts](#file-build-scripts-core-steps-metric-step-ts)
- [ontology.step.ts](#file-build-scripts-core-steps-ontology-step-ts)
- [page.step.ts](#file-build-scripts-core-steps-page-step-ts)
- [surface.step.ts](#file-build-scripts-core-steps-surface-step-ts)
- [text.step.ts](#file-build-scripts-core-steps-text-step-ts)
- [tree.step.ts](#file-build-scripts-core-steps-tree-step-ts)
- [stores](#folder-build-scripts-core-stores)

- [catalog.store.ts](#file-build-scripts-core-stores-catalog-store-ts)
- [timers](#folder-build-scripts-core-timers)

- [base.timer.ts](#file-build-scripts-core-timers-base-timer-ts)
- [validators](#folder-build-scripts-core-validators)

- [asset.validator.ts](#file-build-scripts-core-validators-asset-validator-ts)
- [build.validator.ts](#file-build-scripts-core-validators-build-validator-ts)
- [catalog.grammar.validator.ts](#file-build-scripts-core-validators-catalog-grammar-validator-ts)
- [catalog.kind.validator.ts](#file-build-scripts-core-validators-catalog-kind-validator-ts)
- [catalog.location.validator.ts](#file-build-scripts-core-validators-catalog-location-validator-ts)
- [catalog.validator.ts](#file-build-scripts-core-validators-catalog-validator-ts)
- [catalog.walk.validator.ts](#file-build-scripts-core-validators-catalog-walk-validator-ts)
- [definition.validator.ts](#file-build-scripts-core-validators-definition-validator-ts)
- [element.validator.ts](#file-build-scripts-core-validators-element-validator-ts)
- [figure.validator.ts](#file-build-scripts-core-validators-figure-validator-ts)
- [graph.validator.ts](#file-build-scripts-core-validators-graph-validator-ts)
- [link.validator.ts](#file-build-scripts-core-validators-link-validator-ts)
- [payload.validator.ts](#file-build-scripts-core-validators-payload-validator-ts)
- [schema.validator.ts](#file-build-scripts-core-validators-schema-validator-ts)
- [site.validator.ts](#file-build-scripts-core-validators-site-validator-ts)
- [source.page.validator.ts](#file-build-scripts-core-validators-source-page-validator-ts)
- [runtime](#folder-build-scripts-runtime)

- [entrypoints](#folder-build-scripts-runtime-entrypoints)

- [server.entrypoint.ts](#file-build-scripts-runtime-entrypoints-server-entrypoint-ts)
- [tree.entrypoint.ts](#file-build-scripts-runtime-entrypoints-tree-entrypoint-ts)
- [validation.entrypoint.ts](#file-build-scripts-runtime-entrypoints-validation-entrypoint-ts)
- [types](#folder-build-scripts-types)

- [anatomy.types.ts](#file-build-scripts-types-anatomy-types-ts)
- [browser.types.ts](#file-build-scripts-types-browser-types-ts)
- [catalog.types.ts](#file-build-scripts-types-catalog-types-ts)
- [certificate.types.ts](#file-build-scripts-types-certificate-types-ts)
- [config.types.ts](#file-build-scripts-types-config-types-ts)
- [diagram.types.ts](#file-build-scripts-types-diagram-types-ts)
- [filter.types.ts](#file-build-scripts-types-filter-types-ts)
- [folder.types.ts](#file-build-scripts-types-folder-types-ts)
- [graph.types.ts](#file-build-scripts-types-graph-types-ts)
- [index.types.ts](#file-build-scripts-types-index-types-ts)
- [journal.types.ts](#file-build-scripts-types-journal-types-ts)
- [learning.types.ts](#file-build-scripts-types-learning-types-ts)
- [loader.types.ts](#file-build-scripts-types-loader-types-ts)
- [markup.types.ts](#file-build-scripts-types-markup-types-ts)
- [metric.types.ts](#file-build-scripts-types-metric-types-ts)
- [ontology.types.ts](#file-build-scripts-types-ontology-types-ts)
- [page.types.ts](#file-build-scripts-types-page-types-ts)
- [payload.types.ts](#file-build-scripts-types-payload-types-ts)
- [record.types.ts](#file-build-scripts-types-record-types-ts)
- [route.types.ts](#file-build-scripts-types-route-types-ts)
- [schema.types.ts](#file-build-scripts-types-schema-types-ts)
- [search.types.ts](#file-build-scripts-types-search-types-ts)
- [section.types.ts](#file-build-scripts-types-section-types-ts)
- [server.types.ts](#file-build-scripts-types-server-types-ts)
- [site.types.ts](#file-build-scripts-types-site-types-ts)
- [source.types.ts](#file-build-scripts-types-source-types-ts)
- [structure.types.ts](#file-build-scripts-types-structure-types-ts)
- [surface.types.ts](#file-build-scripts-types-surface-types-ts)
- [tab.types.ts](#file-build-scripts-types-tab-types-ts)
- [text.types.ts](#file-build-scripts-types-text-types-ts)
- [validation.types.ts](#file-build-scripts-types-validation-types-ts)
- [_manifest.json](#file-build-scripts-manifest-json)
- [package.json](#file-build-scripts-package-json)
- [README.md](#file-build-scripts-readme-md)
- [tsconfig.json](#file-build-scripts-tsconfig-json)
- [tsconfig.base.json](#file-build-scripts-tsconfig-base-json)

## root

A **member** holding **325** files, **17976** lines of code, **3944** definitions and **1149** call edges.

### Stats

Files 325

Lines of code 17976

Blank lines 1892

Bytes 786758

Definitions 3944

Exported 2298

Callable 1316

Call edges 1149

isolated flow 2942

leaf flow 454

relay flow 294

entry flow 254

Findings no anomalies

### Folders

[configuration](#folder-build-scripts-configuration)

A **container** holding **42** files, **1493** lines of code, **492** definitions and **5** call edges.

[core](#folder-build-scripts-core)

A **container** holding **244** files, **14883** lines of code, **3232** definitions and **1144** call edges.

[runtime](#folder-build-scripts-runtime)

A **container** holding **3** files, **32** lines of code, **4** definitions and **0** call edges.

[types](#folder-build-scripts-types)

A **container** holding **31** files, **1255** lines of code, **216** definitions and **0** call edges.

### Files

[_manifest.json](#file-build-scripts-manifest-json)

- outside the naming grammar
- 115 lines of code
- 0 definitions
- 0 call edges

[package.json](#file-build-scripts-package-json)

- outside the naming grammar
- 37 lines of code
- 0 definitions
- 0 call edges

[README.md](#file-build-scripts-readme-md)

- outside the naming grammar
- generated on build
- boundary document
- 109 lines of code
- 0 definitions
- 0 call edges

[tsconfig.json](#file-build-scripts-tsconfig-json)

- outside the naming grammar
- 16 lines of code
- 0 definitions
- 0 call edges

[tsconfig.base.json](#file-build-scripts-tsconfig-base-json)

- outside the naming grammar
- inherited from above the member
- 36 lines of code
- 0 definitions
- 0 call edges

[root](#folder-build-scripts)

## _manifest.json

- outside the naming grammar

### Stats

Files 1

Lines of code 115

Blank lines 0

Bytes 7774

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.7f119617d86fb602eb6e7eb29a7b2eb4d2708c77abdd9dc54aefaf6f07e1ba47.generated.txt)

[root](#folder-build-scripts)

## package.json

- outside the naming grammar

### Stats

Files 1

Lines of code 37

Blank lines 0

Bytes 1047

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.8603e68cc0f686539e676cabe8dfe72f25a01c34a0cd74d27fac48ab14b8eb6a.generated.txt)

[root](#folder-build-scripts)

## README.md

- outside the naming grammar
- generated on build
- boundary document

### Stats

Files 1

Lines of code 109

Blank lines 54

Bytes 7511

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

### Document

Headings 14

Mermaid blocks 0

Path references 20

Reference constructs 0

Frontmatter fields 0

spine:1
**spine** · document has no --- frontmatter header

bare-path:32
**conventions** · path in prose must be a code span — expected: `_code.info.generated/mermaid-charts.generated.md`

The source is served as text at [the document](https://banes-lab.com/static/source/generated/source.c1a4ef5083e0bccff8de7483739c007c6dc7fe377b154d98457a9253306639bf.generated.txt)

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.c1a4ef5083e0bccff8de7483739c007c6dc7fe377b154d98457a9253306639bf.generated.txt)

[root](#folder-build-scripts)

## tsconfig.json

- outside the naming grammar

### Stats

Files 1

Lines of code 16

Blank lines 0

Bytes 386

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.2a71d574026d2c4accc3fecb637a7cf5c42829cda259dd463bf9fcab46125e4e.generated.txt)

[root](#folder-build-scripts)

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

[root](#folder-build-scripts)

## configuration

A **container** holding **42** files, **1493** lines of code, **492** definitions and **5** call edges.

### Stats

Files 42

Lines of code 1493

Blank lines 311

Bytes 80513

Definitions 492

Exported 473

Callable 171

Call edges 5

isolated flow 357

leaf flow 132

entry flow 3

Findings no anomalies

### Folders

[constants](#folder-build-scripts-configuration-constants)

A **concern** on the **infrastructure** layer holding **19** files, **743** lines of code, **241** definitions and **3** call edges.

[strings](#folder-build-scripts-configuration-strings)

A **concern** on the **product** layer holding **23** files, **750** lines of code, **251** definitions and **2** call edges.

[root](#folder-build-scripts) [configuration](#folder-build-scripts-configuration)

## constants

A **concern** on the **infrastructure** layer holding **19** files, **743** lines of code, **241** definitions and **3** call edges.

### Stats

Files 19

Lines of code 743

Blank lines 98

Bytes 30230

Definitions 241

Exported 224

Callable 7

Call edges 3

isolated flow 239

entry flow 1

leaf flow 1

Findings no anomalies

the folder's walk 1734 steps

### Files

[anatomy.constants.ts](#file-build-scripts-configuration-constants-anatomy-constants-ts)

- Subject: anatomy
- Concern: constants
- Layer: infrastructure
- 19 lines of code
- 2 definitions
- 0 call edges

[asset.constants.ts](#file-build-scripts-configuration-constants-asset-constants-ts)

- Subject: asset
- Concern: constants
- Layer: infrastructure
- 53 lines of code
- 12 definitions
- 0 call edges

[binding.constants.ts](#file-build-scripts-configuration-constants-binding-constants-ts)

- Subject: binding
- Concern: constants
- Layer: infrastructure
- 1 lines of code
- 1 definitions
- 0 call edges

[browser.constants.ts](#file-build-scripts-configuration-constants-browser-constants-ts)

- Subject: browser
- Concern: constants
- Layer: infrastructure
- 15 lines of code
- 7 definitions
- 0 call edges

[catalog.constants.ts](#file-build-scripts-configuration-constants-catalog-constants-ts)

- Subject: catalog
- Concern: constants
- Layer: infrastructure
- 61 lines of code
- 46 definitions
- 0 call edges

[config.constants.ts](#file-build-scripts-configuration-constants-config-constants-ts)

- Subject: config
- Concern: constants
- Layer: infrastructure
- 1 lines of code
- 1 definitions
- 0 call edges

[diagram.constants.ts](#file-build-scripts-configuration-constants-diagram-constants-ts)

- Subject: diagram
- Concern: constants
- Layer: infrastructure
- 41 lines of code
- 13 definitions
- 0 call edges

[exclusion.constants.ts](#file-build-scripts-configuration-constants-exclusion-constants-ts)

- Subject: exclusion
- Concern: constants
- Layer: infrastructure
- 24 lines of code
- 4 definitions
- 0 call edges

[filter.constants.ts](#file-build-scripts-configuration-constants-filter-constants-ts)

- Subject: filter
- Concern: constants
- Layer: infrastructure
- 70 lines of code
- 5 definitions
- 0 call edges

[graph.constants.ts](#file-build-scripts-configuration-constants-graph-constants-ts)

- Subject: graph
- Concern: constants
- Layer: infrastructure
- 94 lines of code
- 37 definitions
- 3 call edges

[icons.constants.ts](#file-build-scripts-configuration-constants-icons-constants-ts)

- Subject: icons
- Concern: constants
- Layer: infrastructure
- 11 lines of code
- 11 definitions
- 0 call edges

[learning.constants.ts](#file-build-scripts-configuration-constants-learning-constants-ts)

- Subject: learning
- Concern: constants
- Layer: infrastructure
- 21 lines of code
- 6 definitions
- 0 call edges

[loader.constants.ts](#file-build-scripts-configuration-constants-loader-constants-ts)

- Subject: loader
- Concern: constants
- Layer: infrastructure
- 71 lines of code
- 5 definitions
- 0 call edges

[ontology.constants.ts](#file-build-scripts-configuration-constants-ontology-constants-ts)

- Subject: ontology
- Concern: constants
- Layer: infrastructure
- 27 lines of code
- 27 definitions
- 0 call edges

[reference.constants.ts](#file-build-scripts-configuration-constants-reference-constants-ts)

- Subject: reference
- Concern: constants
- Layer: infrastructure
- 5 lines of code
- 5 definitions
- 0 call edges

[server.constants.ts](#file-build-scripts-configuration-constants-server-constants-ts)

- Subject: server
- Concern: constants
- Layer: infrastructure
- 3 lines of code
- 1 definitions
- 0 call edges

[site.constants.ts](#file-build-scripts-configuration-constants-site-constants-ts)

- Subject: site
- Concern: constants
- Layer: infrastructure
- 90 lines of code
- 20 definitions
- 0 call edges

[surface.constants.ts](#file-build-scripts-configuration-constants-surface-constants-ts)

- Subject: surface
- Concern: constants
- Layer: infrastructure
- 111 lines of code
- 22 definitions
- 0 call edges

[tree.constants.ts](#file-build-scripts-configuration-constants-tree-constants-ts)

- Subject: tree
- Concern: constants
- Layer: infrastructure
- 25 lines of code
- 16 definitions
- 0 call edges

[root](#folder-build-scripts) [configuration](#folder-build-scripts-configuration) [constants](#folder-build-scripts-configuration-constants)

## anatomy.constants.ts

- Subject: anatomy
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 19

Blank lines 2

Bytes 494

Definitions 2

Exported 2

Callable 0

Call edges 0

isolated flow 2

Findings no anomalies

UNQUALIFIED:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EMPTY_STATS:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 34 steps

### Syntax kinds

pair 16

property_identifier 16

number 9

identifier 7

object 5

null 3

import_statement 2

import_clause 2

### Once only

program 1

arrow_function 1

formal_parameters 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.c81347db91a74c6b9a547e940030e4a6fc86aad3d64ea7e429ab02ea861b2b26.generated.txt)

[root](#folder-build-scripts) [configuration](#folder-build-scripts-configuration) [constants](#folder-build-scripts-configuration-constants)

## asset.constants.ts

- Subject: asset
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 53

Blank lines 12

Bytes 1339

Definitions 12

Exported 12

Callable 0

Call edges 0

isolated flow 12

Findings no anomalies

TEXT_EXTENSIONS:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REFERENCE_DELIMITERS:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REFERENCE_ENDS:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAGE_EXTENSION:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BROTLI_EXTENSION:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BROTLI_THRESHOLD:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BROTLI_CACHE:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PRECOMPRESSED_EXTENSIONS:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SERVED_ROOT_FILES:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SERVED_EXTENSIONS:61
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SERVED_ROUTES:63
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ASSET_KEYS:65
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 68 steps

### Syntax kinds

string 45

string_fragment 42

identifier 26

export_statement 12

lexical_declaration 12

variable_declarator 12

type_annotation 8

predefined_type 8

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

call_expression 1

member_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.78e1cd96e1d0f7e99d024951a18980162bd09126ac6258bb4381ff5787bcba25.generated.txt)

[root](#folder-build-scripts) [configuration](#folder-build-scripts-configuration) [constants](#folder-build-scripts-configuration-constants)

## binding.constants.ts

- Subject: binding
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 1

Blank lines 0

Bytes 117

Definitions 1

Exported 1

Callable 0

Call edges 0

isolated flow 1

Findings no anomalies

CODE_EXTENSIONS:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 6 steps

### Syntax kinds

string 8

string_fragment 8

identifier 2

program 1

export_statement 1

lexical_declaration 1

variable_declarator 1

type_annotation 1

### Once only

program 1

export_statement 1

lexical_declaration 1

variable_declarator 1

type_annotation 1

generic_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.51eaa6a33f002621410f60eb0358b53e87a8985e3a9395c387a642a6725adb55.generated.txt)

[root](#folder-build-scripts) [configuration](#folder-build-scripts-configuration) [constants](#folder-build-scripts-configuration-constants)

## browser.constants.ts

- Subject: browser
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 15

Blank lines 6

Bytes 804

Definitions 7

Exported 7

Callable 0

Call edges 0

isolated flow 7

Findings no anomalies

PROFILE_PREFIX:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ACTIVE_PORT_FILE:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LOCKED_FILE_CODES:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EXIT_WAIT_MS:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PROFILE_REMOVE_RETRIES:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PROFILE_RETRY_DELAY_MS:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BROWSER_CANDIDATES:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 36 steps

### Syntax kinds

string_fragment 32

escape_sequence 20

identifier 12

string 8

export_statement 7

lexical_declaration 7

variable_declarator 7

call_expression 4

### Once only

program 1

generic_type 1

type_identifier 1

type_arguments 1

new_expression 1

arguments 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.441295cc957a9008459eadcc5567162f9dbfdfa91cb63d33c1cb3a1bf0c1b370.generated.txt)

[root](#folder-build-scripts) [configuration](#folder-build-scripts-configuration) [constants](#folder-build-scripts-configuration-constants)

## catalog.constants.ts

- Subject: catalog
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 61

Blank lines 1

Bytes 2751

Definitions 46

Exported 46

Callable 0

Call edges 0

isolated flow 46

Findings no anomalies

API_SEGMENT:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAGES_SEGMENT:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RECORDS_SEGMENT:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FACETS_SEGMENT:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SOURCE_SEGMENT:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RESOLVE_SEGMENT:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CLOSURE_SEGMENT:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ROUTE_SEGMENT:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NUMBERS_SEGMENT:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

IDS_SEGMENT:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SEARCH_SEGMENT:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SEARCH_KIND:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CONTACT_SEGMENT:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SCHEMA_SEGMENT:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MOVED_SEGMENT:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

QUERY_SEGMENT:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

QUERY_ENDPOINT:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

QUERY_LIMITS:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

QUERY_FUZZY:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SCHEMA_DIALECT:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SCHEMA_KIND:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MAP_KEY_THRESHOLD:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SLUGS_SEGMENT:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TEXT_EXTENSION:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CATALOG_VERSION:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PATH_PLACEHOLDER:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FOLDER_PLACEHOLDER:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SPANNING_PLACEHOLDERS:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CATALOG_FILE_BUDGET:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

INDEX_PART_BUDGET:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

INDEX_PART_MARK:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

INDEX_PART_KIND:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SLUG_CHARACTERS:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SLUG_SEPARATOR:42
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LEADING_ARTICLES:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RESOLVE_FIRST:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RESOLVE_LAST:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SECTION_SEARCH:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RECORD_SEARCH:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FILE_SEARCH:48
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RESOLVE_REF:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RESOLVE_PREFIX:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

INDEX_KIND:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

API_PREFIX:52
**isolated** · `in 0` · `out 0`
calls: none
called by: none

QUERY_REFS:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RESERVED_SEGMENTS:62
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 184 steps

### Syntax kinds

identifier 70

string_fragment 58

string 57

export_statement 46

lexical_declaration 46

variable_declarator 46

number 10

import_specifier 7

### Once only

program 1

satisfies_expression 1

template_string 1

template_substitution 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.c2f6fc200d1909d36ed6023d50bb9a959b56f06281ba7d0b0b8ab18d9a3f30ab.generated.txt)

[root](#folder-build-scripts) [configuration](#folder-build-scripts-configuration) [constants](#folder-build-scripts-configuration-constants)

## config.constants.ts

- Subject: config
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 1

Blank lines 0

Bytes 53

Definitions 1

Exported 1

Callable 0

Call edges 0

isolated flow 1

Findings no anomalies

CONFIG_FILE_SUFFIX:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 3 steps

### Syntax kinds

program 1

export_statement 1

lexical_declaration 1

variable_declarator 1

identifier 1

string 1

string_fragment 1

### Once only

program 1

export_statement 1

lexical_declaration 1

variable_declarator 1

identifier 1

string 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.a06781df4db2f38fdd139eb9c621db85ec49d5b9c784d7e8dde38385f13208c3.generated.txt)

[root](#folder-build-scripts) [configuration](#folder-build-scripts-configuration) [constants](#folder-build-scripts-configuration-constants)

## diagram.constants.ts

- Subject: diagram
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 41

Blank lines 3

Bytes 1821

Definitions 13

Exported 13

Callable 0

Call edges 0

isolated flow 13

Findings no anomalies

MERMAID_PACKAGE:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ELK_PACKAGE:2
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MERMAID_BUNDLE:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ELK_BUNDLE:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MERMAID_ROUTE:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ELK_ROUTE:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FONT_ROUTE:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

STYLESHEET_FILE:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DIAGRAM_FILE_PREFIX:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DIAGRAM_FILE_SUFFIX:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MEDIA_TYPES:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FONT_FACES:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

THEME_TOKENS:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 42 steps

### Syntax kinds

string 63

string_fragment 63

array 28

identifier 14

export_statement 13

lexical_declaration 13

variable_declarator 13

predefined_type 7

### Once only

program 1

generic_type 1

type_identifier 1

type_arguments 1

new_expression 1

arguments 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.95337aead7ac2c4f25081f30b0caa6e4b0eaceb3d6999986b4f9ef84553b24b7.generated.txt)

[root](#folder-build-scripts) [configuration](#folder-build-scripts-configuration) [constants](#folder-build-scripts-configuration-constants)

## exclusion.constants.ts

- Subject: exclusion
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 24

Blank lines 3

Bytes 482

Definitions 4

Exported 4

Callable 0

Call edges 0

isolated flow 4

Findings no anomalies

MEDIA_EXTENSIONS:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BINARY_EXTENSIONS:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BACKUP_MARK:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

THIRD_PARTY_KEYS:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 18 steps

### Syntax kinds

string 20

string_fragment 20

identifier 6

export_statement 4

lexical_declaration 4

variable_declarator 4

type_annotation 3

predefined_type 3

### Once only

program 1

readonly_type 1

array_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.d970ff78d6f52387d313cdd285738b91fc121f267cbb0c831d655136318326d2.generated.txt)

[root](#folder-build-scripts) [configuration](#folder-build-scripts-configuration) [constants](#folder-build-scripts-configuration-constants)

## filter.constants.ts

- Subject: filter
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 70

Blank lines 4

Bytes 2794

Definitions 5

Exported 2

Callable 1

Call edges 0

isolated flow 5

Findings no anomalies

TRUE:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FALSE:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

idsOf:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

KIND_FIELD:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FACET_FIELDS:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 362 steps

### Syntax kinds

identifier 117

property_identifier 113

member_expression 62

pair 50

required_parameter 42

call_expression 41

arguments 41

formal_parameters 32

### Once only

program 1

function_expression 1

object_type 1

property_signature 1

statement_block 1

return_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.ac72abb421df9bfb5bcab3f0fd32940ab0476745766d3cd95915a58a910b4127.generated.txt)

[root](#folder-build-scripts) [configuration](#folder-build-scripts-configuration) [constants](#folder-build-scripts-configuration-constants)

## graph.constants.ts

- Subject: graph
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 94

Blank lines 13

Bytes 3890

Definitions 37

Exported 29

Callable 5

Call edges 3

isolated flow 35

entry flow 1

leaf flow 1

Findings no anomalies

relationOf:72
**leaf** · `in 3` · `out 0`
calls: none
called by: [schemaRules](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-constants-graph-constants-ts), [schemaRules](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-constants-graph-constants-ts), [schemaRules](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-constants-graph-constants-ts)

schemaRules:76
**entry** · `in 0` · `out 3`
calls: [relationOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-constants-graph-constants-ts), [relationOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-constants-graph-constants-ts), [relationOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-constants-graph-constants-ts)
called by: none

CHUNK_STEM:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CHUNK_JOINER:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GENERATED_TAG:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CHUNK_SUFFIX:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PRODUCER_SUFFIX:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ANATOMY_PREFIX:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CHECK_RELATIONS:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ASSET_SPECIFIER:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SITE_LAYER:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ONTOLOGY_LAYER:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SECTION_KIND:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PART_KIND:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAGE_KIND:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TAB_KIND:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CHAPTER_PREFIX:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ROUTE_PREFIX:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SOURCE_FACET:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ONTOLOGY_FACET:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RECORDS_POPULATION:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

COVERED_KINDS:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EXPECTED_ABSENCES:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

AXES_RELATION:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LENSES_RELATION:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NODES_RELATION:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TEST_SURFACES_RELATION:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SURFACES_RELATION:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TECHNIQUES_RELATION:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REVERSE_SUFFIX:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GRAPH_VOCABULARY:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

flipped:57
**isolated** · `in 0` · `out 0`
calls: none
called by: none

kept:61
**isolated** · `in 0` · `out 0`
calls: none
called by: none

inverseOnly:65
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PATH_MARK:69
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SNAKE_MARK:70
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GRAPH_FIELD_RULES:94
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 282 steps

### Syntax kinds

identifier 108

string_fragment 54

string 51

lexical_declaration 37

variable_declarator 37

property_identifier 30

export_statement 29

arguments 26

### Once only

program 1

null 1

array_type 1

parenthesized_type 1

readonly_type 1

tuple_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.08ea927d17bf1d58872f2685c4cf1d85237d3b48c94d17c85ae657238bd56c52.generated.txt)

[root](#folder-build-scripts) [configuration](#folder-build-scripts-configuration) [constants](#folder-build-scripts-configuration-constants)

## icons.constants.ts

- Subject: icons
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 11

Blank lines 0

Bytes 509

Definitions 11

Exported 11

Callable 0

Call edges 0

isolated flow 11

Findings no anomalies

ICONS_CONCERN:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ICONS_SUFFIX:2
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ICON_PREFIX:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ICON_BASE:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FONT_FAMILY:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FONT_FILE:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SUBSET_FILE:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FONT_FORMAT:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CODEPOINTS_SPECIFIER:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FONT_FOLDER:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FONT_ROUTE:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 33 steps

### Syntax kinds

export_statement 11

lexical_declaration 11

variable_declarator 11

identifier 11

string 11

string_fragment 11

program 1

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.eae141946254c1c449699cd480476bb76a2c26091ae115646202595b83d32b95.generated.txt)

[root](#folder-build-scripts) [configuration](#folder-build-scripts-configuration) [constants](#folder-build-scripts-configuration-constants)

## learning.constants.ts

- Subject: learning
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 21

Blank lines 5

Bytes 786

Definitions 6

Exported 6

Callable 0

Call edges 0

isolated flow 6

Findings no anomalies

SPINE:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SITE_PAGES:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ROUTE_SECTIONS_POPULATION:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ROUTE_SECTION_PARTS:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

UNSAFE_LABEL_CHARACTERS:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FOLDED_CHARACTERS:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 30 steps

### Syntax kinds

string 34

string_fragment 34

array 11

identifier 9

export_statement 6

lexical_declaration 6

variable_declarator 6

pair 5

### Once only

program 1

readonly_type 1

array_type 1

as_expression 1

object 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.eaa3b6ad5397a887df781a99719b89ecee7b8f72a3a6a8c86e7b3f3f995c0a4a.generated.txt)

[root](#folder-build-scripts) [configuration](#folder-build-scripts-configuration) [constants](#folder-build-scripts-configuration-constants)

## loader.constants.ts

- Subject: loader
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 71

Blank lines 5

Bytes 4187

Definitions 5

Exported 4

Callable 0

Call edges 0

isolated flow 5

Findings no anomalies

WEB:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WHOLE:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MODULE_MANIFEST_NAME:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PACKAGE_MANIFEST_NAME:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RUNNER_MODULES:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 159 steps

### Syntax kinds

pair 102

property_identifier 102

string_fragment 93

string 59

identifier 43

object 35

template_string 34

template_substitution 34

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

satisfies_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.bcc173097f6d84f06444be25ff0fe20c7e259b1ffa859f2fc4de02a4e3df0298.generated.txt)

[root](#folder-build-scripts) [configuration](#folder-build-scripts-configuration) [constants](#folder-build-scripts-configuration-constants)

## ontology.constants.ts

- Subject: ontology
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 27

Blank lines 0

Bytes 1222

Definitions 27

Exported 27

Callable 0

Call edges 0

isolated flow 27

Findings no anomalies

LOOP_KIND:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NODE_KIND:2
**isolated** · `in 0` · `out 0`
calls: none
called by: none

AXIS_KIND:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REASON_LAYER_KIND:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MATH_TYPE_KIND:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SUBSTRATE_NODE_KIND:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DIMENSION_KIND:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LENS_KIND:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MODE_KIND:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REPRESENTATION_KIND:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MATH_DOMAIN_KIND:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PATTERN_TYPE_KIND:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MODEL_KIND:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

UNIVERSAL_AXIS_KIND:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TEST_SURFACE_KIND:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TECHNIQUE_KIND:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

INVARIANT_KIND:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FAILURE_SHAPE_KIND:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

STAGE_KIND:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SEVERITY_VOCABULARY:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TIER_VOCABULARY:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

VERDICT_VOCABULARY:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PREDICATE_VOCABULARY:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EVIDENCE_VOCABULARY:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MECHANISM_VOCABULARY:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EDGE_KIND_VOCABULARY:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EXAMPLE_SHAPE_VOCABULARY:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 81 steps

### Syntax kinds

export_statement 27

lexical_declaration 27

variable_declarator 27

identifier 27

string 27

string_fragment 27

program 1

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.d95924f30ad4fd9ca0c42915c562b847cee23b71b2bb56ad2d7d699e7366a492.generated.txt)

[root](#folder-build-scripts) [configuration](#folder-build-scripts-configuration) [constants](#folder-build-scripts-configuration-constants)

## reference.constants.ts

- Subject: reference
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 5

Blank lines 0

Bytes 224

Definitions 5

Exported 5

Callable 0

Call edges 0

isolated flow 5

Findings no anomalies

REFERENCE_STEM:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FACE_JOINER:2
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GENERATED_TAG:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REFERENCE_SUFFIX:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ASSET_SPECIFIER:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 16 steps

### Syntax kinds

identifier 6

export_statement 5

lexical_declaration 5

variable_declarator 5

string_fragment 5

string 4

program 1

template_string 1

### Once only

program 1

template_string 1

template_substitution 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.1b27b534947c294bf8f69d9038d792b1b2c399eea4164a962f0e1743c2a4de11.generated.txt)

[root](#folder-build-scripts) [configuration](#folder-build-scripts-configuration) [constants](#folder-build-scripts-configuration-constants)

## server.constants.ts

- Subject: server
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 3

Blank lines 1

Bytes 211

Definitions 1

Exported 1

Callable 0

Call edges 0

isolated flow 1

Findings no anomalies

DEV_ARGV:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 12 steps

### Syntax kinds

identifier 4

string 3

string_fragment 3

pair 3

property_identifier 3

import_statement 2

import_clause 2

named_imports 2

### Once only

program 1

export_statement 1

lexical_declaration 1

variable_declarator 1

type_annotation 1

type_identifier 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.b45e3effce025be65dd54a542095a9b6af0a60889f65407b892949e18349f02f.generated.txt)

[root](#folder-build-scripts) [configuration](#folder-build-scripts-configuration) [constants](#folder-build-scripts-configuration-constants)

## site.constants.ts

- Subject: site
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 90

Blank lines 5

Bytes 3204

Definitions 20

Exported 20

Callable 0

Call edges 0

isolated flow 20

Findings no anomalies

JSON_ROUTE:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FILE_ROUTES:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FULL_TEXT_ROUTE:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FULL_TEXT_FOLDER:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FULL_TEXT_EXTENSION:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REFERENCE_PAGES:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SITEMAP_ROUTE:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CATALOG_SITEMAP_ROUTE:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAGE_SITEMAP_ROUTE:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SOURCE_SITEMAP_ROUTE:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SITEMAP_PART_PREFIX:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SITEMAP_EXTENSION:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SITEMAP_PART_JOIN:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SITEMAP_URL_CAP:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SITEMAP_BYTE_CAP:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MARKDOWN_EXTENSION:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SCHEMA_FIELDS:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SCHEMA_KEYWORDS:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SCHEMA_PROPERTIES:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

AI_AGENTS:76
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 107 steps

### Syntax kinds

string 123

string_fragment 123

identifier 42

array 36

export_statement 20

lexical_declaration 20

variable_declarator 20

new_expression 18

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.9d9a0c64c9970a139dfc9abb286a85dc2c2cb59e7897cf7bc2a60b8431ce44ad.generated.txt)

[root](#folder-build-scripts) [configuration](#folder-build-scripts-configuration) [constants](#folder-build-scripts-configuration-constants)

## surface.constants.ts

- Subject: surface
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 111

Blank lines 22

Bytes 4285

Definitions 22

Exported 17

Callable 1

Call edges 0

isolated flow 22

Findings no anomalies

VENUE_PLACEHOLDER:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

INSTALL_FOLDER:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TEMPORARY_PREFIX:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RECORD_OPEN:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RECORD_CLOSE:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SECTION_BANNER:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CODE_FENCE:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ROSTER_LINES:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

STEP_TIMEOUT_MS:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WAIT_SETTLE_MS:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WAIT_POLL_MS:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WAIT_LIMIT_MS:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HASHED_FOLDERS:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RECORDER_FOLDERS:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RECORDER_SUBJECT:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SCRIPT_RUNNER:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[FOO, BAR, BAZ]: 43

**isolated** · `in 0` · `out 0`
calls: none
called by: none

ESTABLISHES_FILE:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

POSITION_A_FILE:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

POSITION_B_FILE:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

setup:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SCENARIO:55
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 195 steps

### Syntax kinds

string 126

string_fragment 126

identifier 74

property_identifier 43

pair 42

array 30

lexical_declaration 22

variable_declarator 22

### Once only

program 1

array_pattern 1

function_expression 1

statement_block 1

return_statement 1

spread_element 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.1a9c9bb36a8f7013b0ef53d45cbaa7febcaf4b69763a18868f62e3aa2d9b025b.generated.txt)

[root](#folder-build-scripts) [configuration](#folder-build-scripts-configuration) [constants](#folder-build-scripts-configuration-constants)

## tree.constants.ts

- Subject: tree
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 25

Blank lines 16

Bytes 1057

Definitions 16

Exported 16

Callable 0

Call edges 0

isolated flow 16

Findings no anomalies

TREE_PREFIXES:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TAB_OVERRIDES:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RETIRED_TABS:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SITE_EXPORT:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EXPORT_SUFFIX:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NAME_JOIN:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TAB_JOIN:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EXPORT_JOIN:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FOLDER_SEPARATOR:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MANIFEST_LABEL_KEY:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PACKAGE_LICENSE_KEY:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PACKAGE_NAME_KEY:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PACKAGE_EXPORTS_KEY:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

METHODOLOGY_BRANCH:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

INFRASTRUCTURE_BRANCH:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CONFIG_TREE:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 66 steps

### Syntax kinds

identifier 22

string 22

string_fragment 22

export_statement 16

lexical_declaration 16

variable_declarator 16

pair 7

predefined_type 5

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

readonly_type 1

array_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.396b4ce4b2f283e35daff3984a23479e752a58f6e23fd5bf20d6c342f37a1392.generated.txt)

[root](#folder-build-scripts) [configuration](#folder-build-scripts-configuration)

## strings

A **concern** on the **product** layer holding **23** files, **750** lines of code, **251** definitions and **2** call edges.

### Stats

Files 23

Lines of code 750

Blank lines 213

Bytes 50283

Definitions 251

Exported 249

Callable 164

Call edges 2

leaf flow 131

isolated flow 118

entry flow 2

Findings no anomalies

the folder's walk 2575 steps

### Files

[anatomy.strings.ts](#file-build-scripts-configuration-strings-anatomy-strings-ts)

- Subject: anatomy
- Concern: strings
- Layer: product
- 33 lines of code
- 11 definitions
- 0 call edges

[asset.strings.ts](#file-build-scripts-configuration-strings-asset-strings-ts)

- Subject: asset
- Concern: strings
- Layer: product
- 15 lines of code
- 5 definitions
- 0 call edges

[browser.strings.ts](#file-build-scripts-configuration-strings-browser-strings-ts)

- Subject: browser
- Concern: strings
- Layer: product
- 21 lines of code
- 8 definitions
- 0 call edges

[catalog.strings.ts](#file-build-scripts-configuration-strings-catalog-strings-ts)

- Subject: catalog
- Concern: strings
- Layer: product
- 245 lines of code
- 74 definitions
- 2 call edges

[chapter.strings.ts](#file-build-scripts-configuration-strings-chapter-strings-ts)

- Subject: chapter
- Concern: strings
- Layer: product
- 11 lines of code
- 2 definitions
- 0 call edges

[coordination.strings.ts](#file-build-scripts-configuration-strings-coordination-strings-ts)

- Subject: coordination
- Concern: strings
- Layer: product
- 3 lines of code
- 1 definitions
- 0 call edges

[definition.strings.ts](#file-build-scripts-configuration-strings-definition-strings-ts)

- Subject: definition
- Concern: strings
- Layer: product
- 6 lines of code
- 2 definitions
- 0 call edges

[diagram.strings.ts](#file-build-scripts-configuration-strings-diagram-strings-ts)

- Subject: diagram
- Concern: strings
- Layer: product
- 30 lines of code
- 12 definitions
- 0 call edges

[element.strings.ts](#file-build-scripts-configuration-strings-element-strings-ts)

- Subject: element
- Concern: strings
- Layer: product
- 6 lines of code
- 2 definitions
- 0 call edges

[folder.strings.ts](#file-build-scripts-configuration-strings-folder-strings-ts)

- Subject: folder
- Concern: strings
- Layer: product
- 4 lines of code
- 1 definitions
- 0 call edges

[graph.strings.ts](#file-build-scripts-configuration-strings-graph-strings-ts)

- Subject: graph
- Concern: strings
- Layer: product
- 84 lines of code
- 25 definitions
- 0 call edges

[icons.strings.ts](#file-build-scripts-configuration-strings-icons-strings-ts)

- Subject: icons
- Concern: strings
- Layer: product
- 6 lines of code
- 2 definitions
- 0 call edges

[link.strings.ts](#file-build-scripts-configuration-strings-link-strings-ts)

- Subject: link
- Concern: strings
- Layer: product
- 30 lines of code
- 11 definitions
- 0 call edges

[metric.strings.ts](#file-build-scripts-configuration-strings-metric-strings-ts)

- Subject: metric
- Concern: strings
- Layer: product
- 6 lines of code
- 2 definitions
- 0 call edges

[ontology.strings.ts](#file-build-scripts-configuration-strings-ontology-strings-ts)

- Subject: ontology
- Concern: strings
- Layer: product
- 21 lines of code
- 10 definitions
- 0 call edges

[page.strings.ts](#file-build-scripts-configuration-strings-page-strings-ts)

- Subject: page
- Concern: strings
- Layer: product
- 41 lines of code
- 11 definitions
- 0 call edges

[payload.strings.ts](#file-build-scripts-configuration-strings-payload-strings-ts)

- Subject: payload
- Concern: strings
- Layer: product
- 19 lines of code
- 9 definitions
- 0 call edges

[route.strings.ts](#file-build-scripts-configuration-strings-route-strings-ts)

- Subject: route
- Concern: strings
- Layer: product
- 6 lines of code
- 2 definitions
- 0 call edges

[server.strings.ts](#file-build-scripts-configuration-strings-server-strings-ts)

- Subject: server
- Concern: strings
- Layer: product
- 22 lines of code
- 9 definitions
- 0 call edges

[site.strings.ts](#file-build-scripts-configuration-strings-site-strings-ts)

- Subject: site
- Concern: strings
- Layer: product
- 82 lines of code
- 34 definitions
- 0 call edges

[surface.strings.ts](#file-build-scripts-configuration-strings-surface-strings-ts)

- Subject: surface
- Concern: strings
- Layer: product
- 47 lines of code
- 12 definitions
- 0 call edges

[text.strings.ts](#file-build-scripts-configuration-strings-text-strings-ts)

- Subject: text
- Concern: strings
- Layer: product
- 4 lines of code
- 1 definitions
- 0 call edges

[validation.strings.ts](#file-build-scripts-configuration-strings-validation-strings-ts)

- Subject: validation
- Concern: strings
- Layer: product
- 8 lines of code
- 5 definitions
- 0 call edges

[root](#folder-build-scripts) [configuration](#folder-build-scripts-configuration) [strings](#folder-build-scripts-configuration-strings)

## anatomy.strings.ts

- Subject: anatomy
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 33

Blank lines 9

Bytes 2204

Definitions 11

Exported 11

Callable 8

Call edges 0

isolated flow 6

leaf flow 5

Findings no anomalies

anatomyLine:5
**leaf** · `in 1` · `out 0`
calls: none
called by: [deriveAnatomy](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-anatomy-coordinator-ts)

unpublishedFiles:13
**leaf** · `in 1` · `out 0`
calls: none
called by: [publishTree](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-tree-persistence-ts)

unlicensedTree:17
**leaf** · `in 1` · `out 0`
calls: none
called by: [declarationOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-loaders-tree-loader-ts)

lostReferencesLine:35
**leaf** · `in 1` · `out 0`
calls: none
called by: [buildAnatomy](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-anatomy-coordinator-ts)

treeSummaryLine:39
**leaf** · `in 1` · `out 0`
calls: none
called by: [deriveAnatomy](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-anatomy-coordinator-ts)

ANATOMY_TREE_LABEL:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

treesLine:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

unlabeledTree:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lostReference:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

now:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ snapshot }:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 152 steps

### Syntax kinds

identifier 66

string_fragment 31

type_annotation 24

predefined_type 22

template_substitution 21

required_parameter 16

member_expression 16

property_identifier 16

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

ternary_expression 1

binary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.006c93b615dd55c208a62ba7a4eba74cbf319e8e147fa01461e750f6521df58c.generated.txt)

[root](#folder-build-scripts) [configuration](#folder-build-scripts-configuration) [strings](#folder-build-scripts-configuration-strings)

## asset.strings.ts

- Subject: asset
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 15

Blank lines 4

Bytes 770

Definitions 5

Exported 5

Callable 5

Call edges 0

isolated flow 3

leaf flow 2

Findings no anomalies

pruneLine:1
**leaf** · `in 1` · `out 0`
calls: none
called by: [run](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-steps-asset-step-ts)

missingVector:5
**leaf** · `in 1` · `out 0`
calls: none
called by: [checkDiagrams](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-asset-validator-ts)

missingWalk:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

missingRecording:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

missingSource:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 52 steps

### Syntax kinds

identifier 24

type_annotation 11

predefined_type 11

string_fragment 11

required_parameter 6

template_substitution 6

export_statement 5

lexical_declaration 5

### Once only

program 1

escape_sequence 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.43cd7a5439787d51d953276ce1518e4d928c37dd70e7d4c284761db2ab02b49d.generated.txt)

[root](#folder-build-scripts) [configuration](#folder-build-scripts-configuration) [strings](#folder-build-scripts-configuration-strings)

## browser.strings.ts

- Subject: browser
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 21

Blank lines 7

Bytes 1207

Definitions 8

Exported 8

Callable 6

Call edges 0

leaf flow 5

isolated flow 3

Findings no anomalies

protocolFailed:6
**leaf** · `in 1` · `out 0`
calls: none
called by: [protocolError](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-adapters-browser-adapter-ts)

socketClosed:10
**leaf** · `in 1` · `out 0`
calls: none
called by: [failPending](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-adapters-browser-adapter-ts)

notObjectMessage:14
**leaf** · `in 1` · `out 0`
calls: none
called by: [parsedMessage](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-adapters-browser-adapter-ts)

browserStartFailed:22
**leaf** · `in 1` · `out 0`
calls: none
called by: [launchBrowser](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-factories-browser-factory-ts)

consoleEcho:26
**leaf** · `in 1` · `out 0`
calls: none
called by: [openSession](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-adapters-browser-adapter-ts)

SOCKET_FAILED:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NOT_TEXT_MESSAGE:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

noReply:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 71 steps

### Syntax kinds

identifier 33

type_annotation 15

predefined_type 15

string_fragment 13

required_parameter 9

template_substitution 9

export_statement 8

lexical_declaration 8

### Once only

program 1

call_expression 1

arguments 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.e0dce0d25dc1ef970577918cfb6f74ca082127928b6ac3a8ebdea90ec67525b4.generated.txt)

[root](#folder-build-scripts) [configuration](#folder-build-scripts-configuration) [strings](#folder-build-scripts-configuration-strings)

## catalog.strings.ts

- Subject: catalog
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 245

Blank lines 72

Bytes 16213

Definitions 74

Exported 72

Callable 40

Call edges 2

isolated flow 42

leaf flow 30

entry flow 2

Findings no anomalies

searchKindLabel:87
**leaf** · `in 2` · `out 0`
calls: none
called by: [searchKindTitle](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-catalog-strings-ts), [searchShardTitle](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-catalog-strings-ts)

unknownAddress:14
**leaf** · `in 1` · `out 0`
calls: none
called by: [kindOfAddress](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-catalog-grammar-converter-ts)

overBudget:22
**leaf** · `in 1` · `out 0`
calls: none
called by: [budgetFindings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-catalog-validator-ts)

versionLine:29
**leaf** · `in 1` · `out 0`
calls: none
called by: [renderSiteIndex](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-index-formatter-ts)

markdownMissing:109
**leaf** · `in 1` · `out 0`
calls: none
called by: [literalFindings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-catalog-grammar-validator-ts)

unmatchedAddress:113
**leaf** · `in 1` · `out 0`
calls: none
called by: [kindFindings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-catalog-grammar-validator-ts)

unexampledRow:117
**leaf** · `in 1` · `out 0`
calls: none
called by: [grammarFindings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-catalog-grammar-validator-ts)

unslugged:121
**leaf** · `in 1` · `out 0`
calls: none
called by: [slugFindings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-catalog-grammar-validator-ts)

driftedLiteral:125
**leaf** · `in 1` · `out 0`
calls: none
called by: [literalFindings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-catalog-grammar-validator-ts)

schemaTypeDefect:133
**leaf** · `in 1` · `out 0`
calls: none
called by: [instanceDefects](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-schema-validator-ts)

noMarkdownForm:149
**leaf** · `in 1` · `out 0`
calls: none
called by: [markdownFormFindings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-catalog-grammar-validator-ts)

emptyIndex:153
**leaf** · `in 1` · `out 0`
calls: none
called by: [indexLeaves](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-index-converter-ts)

missingLeaf:235
**leaf** · `in 1` · `out 0`
calls: none
called by: [rowFindings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-catalog-validator-ts)

staleLeaf:239
**leaf** · `in 1` · `out 0`
calls: none
called by: [rowFindings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-catalog-validator-ts)

missingMarkdownLeaf:243
**leaf** · `in 1` · `out 0`
calls: none
called by: [rowFindings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-catalog-validator-ts)

unservedAddress:247
**leaf** · `in 1` · `out 0`
calls: none
called by: [danglingIn](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-catalog-validator-ts)

unlistedInSitemap:251
**leaf** · `in 1` · `out 0`
calls: none
called by: [sitemapFindings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-catalog-location-validator-ts)

strayInSitemap:255
**leaf** · `in 1` · `out 0`
calls: none
called by: [sitemapFindings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-catalog-location-validator-ts)

duplicateAddress:259
**leaf** · `in 1` · `out 0`
calls: none
called by: [put](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-stores-catalog-store-ts)

duplicateRef:263
**leaf** · `in 1` · `out 0`
calls: none
called by: [addOne](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-stores-catalog-store-ts)

reservedPageId:267
**leaf** · `in 1` · `out 0`
calls: none
called by: [guardPages](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-guards-catalog-guard-ts)

unsafeSegment:271
**leaf** · `in 1` · `out 0`
calls: none
called by: [joined](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts)

untitledGroup:275
**leaf** · `in 1` · `out 0`
calls: none
called by: [groupNameOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-catalog-converter-ts)

untitledCollection:279
**leaf** · `in 1` · `out 0`
calls: none
called by: [collectionTitle](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-index-filter-converter-ts)

nonStringValue:285
**leaf** · `in 1` · `out 0`
calls: none
called by: [field](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-company-converter-ts)

noReverse:289
**leaf** · `in 1` · `out 0`
calls: none
called by: [inboundRelations](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-graph-converter-ts)

noRoute:293
**leaf** · `in 1` · `out 0`
calls: none
called by: [routePath](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-section-converter-ts)

sharedSlug:297
**leaf** · `in 1` · `out 0`
calls: none
called by: [facetGroups](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-filter-converter-ts)

journalFieldNotObject:306
**leaf** · `in 1` · `out 0`
calls: none
called by: [recordOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-journal-converter-ts)

malformedJournal:310
**leaf** · `in 1` · `out 0`
calls: none
called by: [recordOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-journal-converter-ts)

searchKindTitle:95
**entry** · `in 0` · `out 1`
calls: [searchKindLabel](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-catalog-strings-ts)
called by: none

searchShardTitle:99
**entry** · `in 0` · `out 1`
calls: [searchKindLabel](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-catalog-strings-ts)
called by: none

NAME_LOOKUP_TITLE:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SEARCH_INDEX_TITLE:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

closureTitle:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SCHEMA_DESCRIPTION:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

indexPartTitle:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CANONICAL_FORM:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

date:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAGES_INDEX_TITLE:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RECORDS_INDEX_TITLE:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SOURCES_INDEX_TITLE:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FACETS_INDEX_TITLE:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GRAMMAR_LEVELS:42
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SEARCH_KIND_LABELS:81
**isolated** · `in 0` · `out 0`
calls: none
called by: none

label:88
**isolated** · `in 0` · `out 0`
calls: none
called by: none

IDS_TITLE:103
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CONTACT_TITLE:105
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MOVED_TITLE:107
**isolated** · `in 0` · `out 0`
calls: none
called by: none

schemaShapeDefect:129
**isolated** · `in 0` · `out 0`
calls: none
called by: none

schemaUnrequired:141
**isolated** · `in 0` · `out 0`
calls: none
called by: none

schemaUndeclared:145
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NOT_A_SCHEMA:157
**isolated** · `in 0` · `out 0`
calls: none
called by: none

missingSchema:160
**isolated** · `in 0` · `out 0`
calls: none
called by: none

QUERY_TITLE:164
**isolated** · `in 0` · `out 0`
calls: none
called by: none

undeclaredRelation:166
**isolated** · `in 0` · `out 0`
calls: none
called by: none

queryParametersOf:170
**isolated** · `in 0` · `out 0`
calls: none
called by: none

QUERY_MESSAGES:191
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CATALOG_SITEMAP_LABEL:208
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SOURCE_SITEMAP_LABEL:210
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ROUTE_TITLE:212
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NUMBERS_TITLE:214
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GRAMMAR_REPOSITORY_LABEL:216
**isolated** · `in 0` · `out 0`
calls: none
called by: none

METHODOLOGY_REPOSITORY_LABEL:218
**isolated** · `in 0` · `out 0`
calls: none
called by: none

QUERY_HEADING:220
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DOCUMENTS_HEADING:222
**isolated** · `in 0` · `out 0`
calls: none
called by: none

QUERY_INTRO:224
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CONTACT_DESCRIPTION:227
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NO_ID_MANIFEST:229
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NO_CATALOG_SITEMAP:231
**isolated** · `in 0` · `out 0`
calls: none
called by: none

UNLISTED_LEAF:233
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NO_MANIFEST_HEAD:283
**isolated** · `in 0` · `out 0`
calls: none
called by: none

JOURNAL_SHAPE:314
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SITE_INDEX_INTRO:316
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 633 steps

### Syntax kinds

identifier 258

string_fragment 187

predefined_type 103

type_annotation 102

string 91

lexical_declaration 74

variable_declarator 74

export_statement 71

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

union_type 1

literal_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.0e71c4fcccd84fd9d24ba59b6f07fc90b8a58e4377f162c9538a340b817157b4.generated.txt)

[root](#folder-build-scripts) [configuration](#folder-build-scripts-configuration) [strings](#folder-build-scripts-configuration-strings)

## chapter.strings.ts

- Subject: chapter
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 11

Blank lines 1

Bytes 428

Definitions 2

Exported 2

Callable 2

Call edges 0

leaf flow 2

Findings no anomalies

chapterRefused:1
**leaf** · `in 1` · `out 0`
calls: none
called by: [renderShape](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-chapter-coordinator-ts)

chaptersLine:5
**leaf** · `in 1` · `out 0`
calls: none
called by: [renderShape](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-chapter-coordinator-ts)

the file's walk 34 steps

### Syntax kinds

identifier 18

type_annotation 8

predefined_type 8

required_parameter 6

string_fragment 6

template_substitution 6

export_statement 2

lexical_declaration 2

### Once only

program 1

escape_sequence 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.4120d73d4b8ab6f3bbefd3bc0c8b7065ce2cc058dfd6349a2c7f16913565fa5e.generated.txt)

[root](#folder-build-scripts) [configuration](#folder-build-scripts-configuration) [strings](#folder-build-scripts-configuration-strings)

## coordination.strings.ts

- Subject: coordination
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 3

Blank lines 0

Bytes 180

Definitions 1

Exported 1

Callable 1

Call edges 0

leaf flow 1

Findings no anomalies

memberMissing:1
**leaf** · `in 1` · `out 0`
calls: none
called by: [supplyCoordination](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-coordination-persistence-ts)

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

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.78914d81df170bd8db7aff65cec21e4f52352e5792471f913c47b2647e23a4e9.generated.txt)

[root](#folder-build-scripts) [configuration](#folder-build-scripts-configuration) [strings](#folder-build-scripts-configuration-strings)

## definition.strings.ts

- Subject: definition
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 6

Blank lines 1

Bytes 397

Definitions 2

Exported 2

Callable 2

Call edges 0

isolated flow 2

Findings no anomalies

unresolvedPanel:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

unresolvedCitation:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 21 steps

### Syntax kinds

identifier 10

type_annotation 5

predefined_type 5

string_fragment 5

required_parameter 3

template_substitution 3

export_statement 2

lexical_declaration 2

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.8c6780bbe47497088a98e57a26f24f2affd4dfef9438a477dc973f6c5f3e7ee6.generated.txt)

[root](#folder-build-scripts) [configuration](#folder-build-scripts-configuration) [strings](#folder-build-scripts-configuration-strings)

## diagram.strings.ts

- Subject: diagram
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 30

Blank lines 10

Bytes 2113

Definitions 12

Exported 12

Callable 8

Call edges 0

leaf flow 8

isolated flow 4

Findings no anomalies

noEndpoint:1
**leaf** · `in 1` · `out 0`
calls: none
called by: [renderThrough](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-diagram-coordinator-ts)

stageThrew:6
**leaf** · `in 1` · `out 0`
calls: none
called by: [replyValue](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-diagram-coordinator-ts)

diagramFailed:13
**leaf** · `in 1` · `out 0`
calls: none
called by: [markupOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-diagram-coordinator-ts)

diagramStalled:17
**leaf** · `in 1` · `out 0`
calls: none
called by: [renderFrom](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-diagram-coordinator-ts)

diagramRelaunch:21
**leaf** · `in 1` · `out 0`
calls: none
called by: [renderFrom](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-diagram-coordinator-ts)

noMarkup:25
**leaf** · `in 1` · `out 0`
calls: none
called by: [renderOne](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-diagram-coordinator-ts)

undeclaredToken:34
**leaf** · `in 1` · `out 0`
calls: none
called by: [themeVariables](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-diagram-converter-ts)

diagramsLine:38
**leaf** · `in 1` · `out 0`
calls: none
called by: [run](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-steps-diagram-step-ts)

state:2
**isolated** · `in 0` · `out 0`
calls: none
called by: none

STAGE_NOT_READY:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NO_BROWSER:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NO_STAGE_PORT:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 125 steps

### Syntax kinds

identifier 61

string_fragment 26

type_annotation 24

predefined_type 24

template_substitution 17

required_parameter 16

lexical_declaration 12

variable_declarator 12

### Once only

program 1

union_type 1

literal_type 1

ternary_expression 1

binary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.0454b90df06d0f38dd92b947230ca68eee14613c3230af8bbf3fbb7c2d71cd7d.generated.txt)

[root](#folder-build-scripts) [configuration](#folder-build-scripts-configuration) [strings](#folder-build-scripts-configuration-strings)

## element.strings.ts

- Subject: element
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 6

Blank lines 1

Bytes 401

Definitions 2

Exported 2

Callable 2

Call edges 0

leaf flow 2

Findings no anomalies

namelessLink:1
**leaf** · `in 1` · `out 0`
calls: none
called by: [findingOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-element-validator-ts)

genericLink:5
**leaf** · `in 1` · `out 0`
calls: none
called by: [findingOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-element-validator-ts)

the file's walk 21 steps

### Syntax kinds

identifier 10

type_annotation 5

predefined_type 5

string_fragment 5

required_parameter 3

template_substitution 3

export_statement 2

lexical_declaration 2

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.a29cf2407e68156f8c1843412b461d6561d404429ebd51ae395b417e50d8bcdc.generated.txt)

[root](#folder-build-scripts) [configuration](#folder-build-scripts-configuration) [strings](#folder-build-scripts-configuration-strings)

## folder.strings.ts

- Subject: folder
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 4

Blank lines 1

Bytes 251

Definitions 1

Exported 1

Callable 1

Call edges 0

isolated flow 1

Findings no anomalies

syncedLine:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 22 steps

### Syntax kinds

identifier 10

string_fragment 3

type_annotation 3

template_substitution 3

required_parameter 2

predefined_type 2

call_expression 2

arguments 2

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

string 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.694194e3731d75111d018759fd24c1a4ac8f7d251e52f255eb14b8941cfffd6b.generated.txt)

[root](#folder-build-scripts) [configuration](#folder-build-scripts-configuration) [strings](#folder-build-scripts-configuration-strings)

## graph.strings.ts

- Subject: graph
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 84

Blank lines 22

Bytes 6384

Definitions 25

Exported 25

Callable 20

Call edges 0

leaf flow 13

isolated flow 12

Findings no anomalies

graphLines:5
**leaf** · `in 1` · `out 0`
calls: none
called by: [deriveGraph](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-graph-coordinator-ts)

missingPopulation:26
**leaf** · `in 1` · `out 0`
calls: none
called by: [deriveGraph](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-graph-coordinator-ts)

graphReportMissing:30
**leaf** · `in 1` · `out 0`
calls: none
called by: [readGraphReport](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-loaders-graph-loader-ts)

graphReportEmpty:34
**leaf** · `in 1` · `out 0`
calls: none
called by: [readGraphReport](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-loaders-graph-loader-ts)

missingReportList:38
**leaf** · `in 1` · `out 0`
calls: none
called by: [reportCheck](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-graph-validator-ts)

malformedReportEntries:42
**leaf** · `in 1` · `out 0`
calls: none
called by: [reportCheck](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-graph-validator-ts)

sharedNumber:46
**leaf** · `in 1` · `out 0`
calls: none
called by: [duplicateNumbers](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-graph-validator-ts)

undeclaredAbsence:50
**leaf** · `in 1` · `out 0`
calls: none
called by: [absenceFindings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-graph-validator-ts)

emptyPopulation:59
**leaf** · `in 1` · `out 0`
calls: none
called by: [populationFindings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-graph-validator-ts)

unbalancedPopulation:63
**leaf** · `in 1` · `out 0`
calls: none
called by: [populationFindings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-graph-validator-ts)

unresolvedEvidence:83
**leaf** · `in 1` · `out 0`
calls: none
called by: [evidenceEdges](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-graph-link-converter-ts)

unknownTargetKind:88
**leaf** · `in 1` · `out 0`
calls: none
called by: [codeTargetRefOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-evidence-resolver-ts)

duplicateProducer:92
**leaf** · `in 1` · `out 0`
calls: none
called by: [registerProducer](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-registries-producer-registry-ts)

{ report, search }:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ positions }:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

POPULATION_NOUNS:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NO_GRAPH_REPORT:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

undeclaredRelation:67
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ambiguousRelation:71
**isolated** · `in 0` · `out 0`
calls: none
called by: none

unresolvedTarget:75
**isolated** · `in 0` · `out 0`
calls: none
called by: none

duplicateNode:79
**isolated** · `in 0` · `out 0`
calls: none
called by: none

named:84
**isolated** · `in 0` · `out 0`
calls: none
called by: none

uncoveredSection:96
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tooltipGap:100
**isolated** · `in 0` · `out 0`
calls: none
called by: none

danglingEdge:104
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 388 steps

### Syntax kinds

identifier 171

string_fragment 89

template_substitution 61

type_annotation 56

member_expression 51

property_identifier 51

predefined_type 50

required_parameter 35

### Once only

program 1

escape_sequence 1

generic_type 1

type_arguments 1

new_expression 1

ternary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.06e8253c73644a21a8297aedb0bbc5616de4d63e2bcc7461286f480f436e8d1a.generated.txt)

[root](#folder-build-scripts) [configuration](#folder-build-scripts-configuration) [strings](#folder-build-scripts-configuration-strings)

## icons.strings.ts

- Subject: icons
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 6

Blank lines 1

Bytes 335

Definitions 2

Exported 2

Callable 2

Call edges 0

leaf flow 2

Findings no anomalies

iconsLine:1
**leaf** · `in 1` · `out 0`
calls: none
called by: [run](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-steps-icons-step-ts)

unknownGlyph:5
**leaf** · `in 1` · `out 0`
calls: none
called by: [codepointOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-icons-resolver-ts)

the file's walk 23 steps

### Syntax kinds

identifier 11

type_annotation 5

predefined_type 5

string_fragment 4

required_parameter 3

template_substitution 3

export_statement 2

lexical_declaration 2

### Once only

program 1

call_expression 1

arguments 1

escape_sequence 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.5657348f83c6857888970e58c8fa23058eb1ae5d5163b5cb3a207869486fa27b.generated.txt)

[root](#folder-build-scripts) [configuration](#folder-build-scripts-configuration) [strings](#folder-build-scripts-configuration-strings)

## link.strings.ts

- Subject: link
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 30

Blank lines 11

Bytes 2375

Definitions 11

Exported 11

Callable 7

Call edges 0

isolated flow 8

leaf flow 3

Findings no anomalies

linksLine:5
**leaf** · `in 1` · `out 0`
calls: none
called by: [run](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-steps-link-step-ts)

unresolvedLink:13
**leaf** · `in 1` · `out 0`
calls: none
called by: [closureFindings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-link-validator-ts)

missingReverse:39
**leaf** · `in 1` · `out 0`
calls: none
called by: [recordFindings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-link-validator-ts)

NO_CLOSURE_REPORT:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EVIDENCE_IN_BOTH:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EVIDENCE_IN_NEITHER:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

missingBacklink:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

missingGround:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

missingUsedBy:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LEAF_REVERSE_MESSAGES:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

noLeafReverseMessage:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 108 steps

### Syntax kinds

identifier 54

string_fragment 24

predefined_type 20

type_annotation 19

template_substitution 14

export_statement 11

lexical_declaration 11

variable_declarator 11

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

call_expression 1

escape_sequence 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.297b0cb579d6a20029e7afdda2caac8784cb8f9764591a51301b3032b1e7d609.generated.txt)

[root](#folder-build-scripts) [configuration](#folder-build-scripts-configuration) [strings](#folder-build-scripts-configuration-strings)

## metric.strings.ts

- Subject: metric
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 6

Blank lines 2

Bytes 511

Definitions 2

Exported 2

Callable 1

Call edges 0

isolated flow 1

leaf flow 1

Findings no anomalies

metricsLine:3
**leaf** · `in 1` · `out 0`
calls: none
called by: [run](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-steps-metric-step-ts)

NO_METRIC_GROUPS:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 33 steps

### Syntax kinds

identifier 15

string_fragment 7

template_substitution 5

call_expression 4

arguments 4

member_expression 4

property_identifier 4

type_annotation 3

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

function_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.07138a2d7806b52844cd21a2af53908c679f62bc8c12a7a13d2ca6af25cb480f.generated.txt)

[root](#folder-build-scripts) [configuration](#folder-build-scripts-configuration) [strings](#folder-build-scripts-configuration-strings)

## ontology.strings.ts

- Subject: ontology
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 21

Blank lines 5

Bytes 1807

Definitions 10

Exported 10

Callable 5

Call edges 0

isolated flow 5

leaf flow 5

Findings no anomalies

unresolvableTarget:3
**leaf** · `in 1` · `out 0`
calls: none
called by: [targetOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-index-converter-ts)

unreadKind:7
**leaf** · `in 1` · `out 0`
calls: none
called by: [recordsFor](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-index-converter-ts)

unregisteredVocabulary:11
**leaf** · `in 1` · `out 0`
calls: none
called by: [vocabulary](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-ontology-resolver-ts)

unknownSnapshotVocabulary:15
**leaf** · `in 1` · `out 0`
calls: none
called by: [relationOfVocabulary](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-reference-converter-ts)

ontologyLine:19
**leaf** · `in 1` · `out 0`
calls: none
called by: [run](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-steps-ontology-step-ts)

{ ontology, phrases, references }:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ snapshot }:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

principles:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

terms:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

contracts:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 137 steps

### Syntax kinds

identifier 57

string_fragment 18

member_expression 18

property_identifier 18

template_substitution 13

required_parameter 12

type_annotation 11

lexical_declaration 10

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

string 1

escape_sequence 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.b7e4d60bebfed25ac7cc1ab13fbc1ae55a36fce9b0f04245fa1ce508a6731561.generated.txt)

[root](#folder-build-scripts) [configuration](#folder-build-scripts-configuration) [strings](#folder-build-scripts-configuration-strings)

## page.strings.ts

- Subject: page
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 41

Blank lines 10

Bytes 2468

Definitions 11

Exported 11

Callable 11

Call edges 0

leaf flow 10

isolated flow 1

Findings no anomalies

prerenderLine:1
**leaf** · `in 1` · `out 0`
calls: none
called by: [run](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-steps-page-step-ts)

unregisteredPage:5
**leaf** · `in 1` · `out 0`
calls: none
called by: [definitionOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-selectors-page-selector-ts)

missingSectionElement:9
**leaf** · `in 1` · `out 0`
calls: none
called by: [sectionTexts](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-loaders-site-loader-ts)

emptyFigure:13
**leaf** · `in 1` · `out 0`
calls: none
called by: [assertFiguresFilled](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-figure-validator-ts)

noSectionText:17
**leaf** · `in 1` · `out 0`
calls: none
called by: [sectionReader](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-loaders-site-loader-ts)

sourceFileDescription:21
**leaf** · `in 1` · `out 0`
calls: none
called by: [fileRoute](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-source-route-converter-ts)

sourceFolderDescription:29
**leaf** · `in 1` · `out 0`
calls: none
called by: [folderRoute](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-source-route-converter-ts)

sourcePagesLine:37
**leaf** · `in 1` · `out 0`
calls: none
called by: [run](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-steps-page-step-ts)

oversizeSitemap:41
**leaf** · `in 1` · `out 0`
calls: none
called by: [renderSitemapParts](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-site-formatter-ts)

missingAlternate:45
**leaf** · `in 1` · `out 0`
calls: none
called by: [alternatesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-source-route-converter-ts)

unstampedRoute:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 148 steps

### Syntax kinds

identifier 74

type_annotation 33

predefined_type 33

string_fragment 31

template_substitution 23

required_parameter 22

export_statement 11

lexical_declaration 11

### Once only

program 1

ternary_expression 1

binary_expression 1

number 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.043fca222e6cdff28407ee682ff95c62421e276794ef24522781e7a028b62fcf.generated.txt)

[root](#folder-build-scripts) [configuration](#folder-build-scripts-configuration) [strings](#folder-build-scripts-configuration-strings)

## payload.strings.ts

- Subject: payload
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 19

Blank lines 8

Bytes 1142

Definitions 9

Exported 9

Callable 5

Call edges 0

leaf flow 5

isolated flow 4

Findings no anomalies

inlineTag:9
**leaf** · `in 1` · `out 0`
calls: none
called by: [checkPayloadContent](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-payload-validator-ts)

wrongPayloadId:13
**leaf** · `in 1` · `out 0`
calls: none
called by: [checkPayload](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-payload-validator-ts)

wrongPayloadTab:17
**leaf** · `in 1` · `out 0`
calls: none
called by: [checkPayload](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-payload-validator-ts)

untitledAlternate:21
**leaf** · `in 1` · `out 0`
calls: none
called by: [checkMarkdown](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-payload-validator-ts)

unanchoredAlternate:25
**leaf** · `in 1` · `out 0`
calls: none
called by: [checkMarkdown](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-payload-validator-ts)

MISSING_PAGE_ERROR:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EMPTY_PAYLOAD:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MALFORMED_PAYLOAD:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BODILESS_ALTERNATE:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 60 steps

### Syntax kinds

identifier 26

string_fragment 15

type_annotation 11

predefined_type 11

export_statement 9

lexical_declaration 9

variable_declarator 9

required_parameter 6

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.d5949f00713755d99da93edd3231cac108d9746aa3e4720e7ef12d032a37a142.generated.txt)

[root](#folder-build-scripts) [configuration](#folder-build-scripts-configuration) [strings](#folder-build-scripts-configuration-strings)

## route.strings.ts

- Subject: route
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 6

Blank lines 1

Bytes 377

Definitions 2

Exported 2

Callable 2

Call edges 0

leaf flow 2

Findings no anomalies

ledgerNotObject:1
**leaf** · `in 1` · `out 0`
calls: none
called by: [parseLedger](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-route-converter-ts)

malformedStamps:5
**leaf** · `in 1` · `out 0`
calls: none
called by: [parseLedger](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-route-converter-ts)

the file's walk 20 steps

### Syntax kinds

identifier 8

type_annotation 4

predefined_type 4

string_fragment 4

export_statement 2

lexical_declaration 2

variable_declarator 2

function_expression 2

### Once only

program 1

readonly_type 1

array_type 1

call_expression 1

member_expression 1

property_identifier 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.f4995a3847750edd4411b38932df4a52b971da3e01423e24527f2aa85d49cfcd.generated.txt)

[root](#folder-build-scripts) [configuration](#folder-build-scripts-configuration) [strings](#folder-build-scripts-configuration-strings)

## server.strings.ts

- Subject: server
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 22

Blank lines 8

Bytes 1498

Definitions 9

Exported 9

Callable 6

Call edges 0

leaf flow 6

isolated flow 3

Findings no anomalies

commandFailed:4
**leaf** · `in 1` · `out 0`
calls: none
called by: [commandOutput](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-adapters-server-adapter-ts)

signalFailed:8
**leaf** · `in 1` · `out 0`
calls: none
called by: [signaled](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-adapters-server-adapter-ts)

probeFailed:12
**leaf** · `in 1` · `out 0`
calls: none
called by: [alive](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-adapters-server-adapter-ts)

serverExitLine:20
**leaf** · `in 1` · `out 0`
calls: none
called by: [superviseServers](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-server-coordinator-ts)

portHeldLine:24
**leaf** · `in 1` · `out 0`
calls: none
called by: [freePort](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-adapters-server-adapter-ts)

portReleasedLine:28
**leaf** · `in 1` · `out 0`
calls: none
called by: [freePort](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-adapters-server-adapter-ts)

DEV_SUMMARY:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SITE_SERVER_LABEL:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SOCIAL_SERVER_LABEL:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 82 steps

### Syntax kinds

identifier 38

string_fragment 17

type_annotation 15

predefined_type 15

export_statement 9

lexical_declaration 9

variable_declarator 9

required_parameter 9

### Once only

program 1

union_type 1

literal_type 1

null 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.201cd07d537c1ae0f46b6f384c6eed5661e0b04522117814c477350e1dad0f28.generated.txt)

[root](#folder-build-scripts) [configuration](#folder-build-scripts-configuration) [strings](#folder-build-scripts-configuration-strings)

## site.strings.ts

- Subject: site
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 82

Blank lines 23

Bytes 5948

Definitions 34

Exported 34

Callable 22

Call edges 0

leaf flow 21

isolated flow 13

Findings no anomalies

trainingConsent:1
**leaf** · `in 2` · `out 0`
calls: none
called by: [renderLlms](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-site-formatter-ts), [renderRobots](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-site-formatter-ts)

stepLine:15
**leaf** · `in 1` · `out 0`
calls: none
called by: [runWave](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-pipelines-site-pipeline-ts)

missingNeed:19
**leaf** · `in 1` · `out 0`
calls: none
called by: [refuseMissing](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-pipelines-site-pipeline-ts)

duplicateStep:23
**leaf** · `in 1` · `out 0`
calls: none
called by: [registerStep](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-registries-step-registry-ts)

duplicateGiver:27
**leaf** · `in 1` · `out 0`
calls: none
called by: [refuseDuplicateGivers](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-pipelines-site-pipeline-ts)

stuckSteps:31
**leaf** · `in 1` · `out 0`
calls: none
called by: [wavesFrom](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-pipelines-site-pipeline-ts)

cachedGive:39
**leaf** · `in 1` · `out 0`
calls: none
called by: [refuseCachedGives](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-pipelines-site-pipeline-ts)

undeclaredGive:43
**leaf** · `in 1` · `out 0`
calls: none
called by: [refuseUndeclared](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-pipelines-site-pipeline-ts)

missingOntology:47
**leaf** · `in 1` · `out 0`
calls: none
called by: [ontologyOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-guards-site-guard-ts)

missingWebPage:59
**leaf** · `in 1` · `out 0`
calls: none
called by: [checkSchema](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-site-validator-ts)

unknownSchemaProperty:63
**leaf** · `in 1` · `out 0`
calls: none
called by: [foreignPropertiesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-site-validator-ts)

unknownSchemaType:67
**leaf** · `in 1` · `out 0`
calls: none
called by: [foreignPropertiesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-site-validator-ts)

missingSchemaField:71
**leaf** · `in 1` · `out 0`
calls: none
called by: [missingFieldsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-site-validator-ts)

wrongAlternate:75
**leaf** · `in 1` · `out 0`
calls: none
called by: [checkAlternates](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-site-validator-ts)

weakTitle:79
**leaf** · `in 1` · `out 0`
calls: none
called by: [checkPage](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-site-validator-ts)

wrongCanonical:83
**leaf** · `in 1` · `out 0`
calls: none
called by: [checkPage](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-site-validator-ts)

unlistedRoute:87
**leaf** · `in 1` · `out 0`
calls: none
called by: [checkSitemap](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-site-validator-ts)

strayRoute:91
**leaf** · `in 1` · `out 0`
calls: none
called by: [checkSitemap](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-site-validator-ts)

missingText:95
**leaf** · `in 1` · `out 0`
calls: none
called by: [checkText](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-site-validator-ts)

unservedLink:99
**leaf** · `in 1` · `out 0`
calls: none
called by: [checkLinks](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-site-validator-ts)

unservedEncoding:103
**leaf** · `in 1` · `out 0`
calls: none
called by: [checkEncodings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-site-validator-ts)

LLMS_PAGES_HEADING:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LLMS_MARKDOWN_HEADING:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LLMS_MARKDOWN_INTRO:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LLMS_FULL_TEXT_LABEL:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LLMS_JSON_HEADING:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LLMS_JSON_INTRO:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LLMS_USE_HEADING:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

skippedLine:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NO_ORGANIZATION:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EXCLUDED_ROUTE:52
**isolated** · `in 0` · `out 0`
calls: none
called by: none

INDEXED_ERROR_PAGE:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EMPTY_MAIN:56
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WEAK_DESCRIPTION:57
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 298 steps

### Syntax kinds

identifier 142

string_fragment 80

type_annotation 58

predefined_type 58

template_substitution 46

required_parameter 36

export_statement 34

lexical_declaration 34

### Once only

program 1

readonly_type 1

array_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.2a166f6293b9b5a951c593361f582ffb2fe4f541a0e89da4a8ef72f3cb7b135c.generated.txt)

[root](#folder-build-scripts) [configuration](#folder-build-scripts-configuration) [strings](#folder-build-scripts-configuration-strings)

## surface.strings.ts

- Subject: surface
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 47

Blank lines 11

Bytes 2409

Definitions 12

Exported 12

Callable 6

Call edges 0

isolated flow 6

leaf flow 6

Findings no anomalies

stepFailed:35
**leaf** · `in 2` · `out 0`
calls: none
called by: [runTool](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-adapters-surface-adapter-ts), [runWait](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-adapters-surface-adapter-ts)

surfacesLine:29
**leaf** · `in 1` · `out 0`
calls: none
called by: [run](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-steps-surface-step-ts)

waitUnresolved:44
**leaf** · `in 1` · `out 0`
calls: none
called by: [runWait](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-adapters-surface-adapter-ts)

venueMissing:48
**leaf** · `in 1` · `out 0`
calls: none
called by: [runWrite](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-adapters-surface-adapter-ts)

slotsUnreadable:52
**leaf** · `in 1` · `out 0`
calls: none
called by: [raiseBoard](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-surface-coordinator-ts)

scriptMissing:56
**leaf** · `in 1` · `out 0`
calls: none
called by: [scriptsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-surface-coordinator-ts)

SAMPLE_ROLES:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SAMPLE_INVARIANT:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SAMPLE_ESTABLISHES:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SAMPLE_POSITION_A:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SAMPLE_POSITION_B:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SAMPLE_OWNER_ENTRY:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 96 steps

### Syntax kinds

identifier 42

string_fragment 35

string 24

type_annotation 15

predefined_type 15

export_statement 12

lexical_declaration 12

variable_declarator 12

### Once only

program 1

as_expression 1

ternary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.c26ddb9e6188278dabfdc7d94c7b6ed8f98564563d21a2695bdee32c15545ef7.generated.txt)

[root](#folder-build-scripts) [configuration](#folder-build-scripts-configuration) [strings](#folder-build-scripts-configuration-strings)

## text.strings.ts

- Subject: text
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 4

Blank lines 1

Bytes 305

Definitions 1

Exported 1

Callable 1

Call edges 0

leaf flow 1

Findings no anomalies

compressedLine:3
**leaf** · `in 1` · `out 0`
calls: none
called by: [run](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-steps-text-step-ts)

the file's walk 19 steps

### Syntax kinds

identifier 8

string_fragment 4

type_annotation 2

template_substitution 2

call_expression 2

arguments 2

member_expression 2

property_identifier 2

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

string 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.3509362fa6f61105757b103394a6d8bceaabd460e7d2df52f503df87d1b26a87.generated.txt)

[root](#folder-build-scripts) [configuration](#folder-build-scripts-configuration) [strings](#folder-build-scripts-configuration-strings)

## validation.strings.ts

- Subject: validation
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 8

Blank lines 4

Bytes 560

Definitions 5

Exported 5

Callable 1

Call edges 0

isolated flow 4

leaf flow 1

Findings no anomalies

discoveryFindingsHeading:4
**leaf** · `in 1` · `out 0`
calls: none
called by: [reportOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-validation-formatter-ts)

DISCOVERY_CLEAN:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MISSING_BUILD_FILE:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EMPTY_MISSING_PAGE:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

UNREFERENCED_FILE:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 23 steps

### Syntax kinds

identifier 9

string_fragment 6

export_statement 5

lexical_declaration 5

variable_declarator 5

string 4

type_annotation 2

predefined_type 2

### Once only

program 1

escape_sequence 1

function_expression 1

formal_parameters 1

required_parameter 1

statement_block 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.0a0557b5f85b8a4c680da612554dd0029001b7ff0ceceb47b405cfab77145231.generated.txt)

[root](#folder-build-scripts)

## core

A **container** holding **244** files, **14883** lines of code, **3232** definitions and **1144** call edges.

### Stats

Files 244

Lines of code 14883

Blank lines 1318

Bytes 642917

Definitions 3232

Exported 1609

Callable 1145

Call edges 1144

isolated flow 2365

leaf flow 322

relay flow 294

entry flow 251

Findings no anomalies

### Folders

[adapters](#folder-build-scripts-core-adapters)

A **concern** on the **infrastructure** layer holding **5** files, **622** lines of code, **151** definitions and **43** call edges.

[analyzers](#folder-build-scripts-core-analyzers)

A **concern** on the **processing** layer holding **3** files, **285** lines of code, **75** definitions and **17** call edges.

[converters](#folder-build-scripts-core-converters)

A **concern** on the **processing** layer holding **76** files, **6899** lines of code, **1418** definitions and **494** call edges.

[coordinators](#folder-build-scripts-core-coordinators)

A **concern** on the **application** layer holding **17** files, **1579** lines of code, **348** definitions and **164** call edges.

[counters](#folder-build-scripts-core-counters)

A **concern** on the **operations** layer holding **1** file, **30** lines of code, **5** definitions and **1** call edge.

[factories](#folder-build-scripts-core-factories)

A **concern** on the **infrastructure** layer holding **8** files, **193** lines of code, **36** definitions and **10** call edges.

[formatters](#folder-build-scripts-core-formatters)

A **concern** on the **processing** layer holding **26** files, **871** lines of code, **176** definitions and **55** call edges.

[guards](#folder-build-scripts-core-guards)

A **concern** on the **infrastructure** layer holding **2** files, **19** lines of code, **2** definitions and **2** call edges.

[ids](#folder-build-scripts-core-ids)

A **concern** on the **infrastructure** layer holding **1** file, **5** lines of code, **5** definitions and **0** call edges.

[loaders](#folder-build-scripts-core-loaders)

A **concern** on the **infrastructure** layer holding **18** files, **719** lines of code, **186** definitions and **32** call edges.

[persistence](#folder-build-scripts-core-persistence)

A **concern** on the **infrastructure** layer holding **14** files, **512** lines of code, **104** definitions and **52** call edges.

[pipelines](#folder-build-scripts-core-pipelines)

A **concern** on the **processing** layer holding **1** file, **153** lines of code, **39** definitions and **17** call edges.

[plugins](#folder-build-scripts-core-plugins)

A **concern** on the **infrastructure** layer holding **2** files, **110** lines of code, **18** definitions and **15** call edges.

[predicates](#folder-build-scripts-core-predicates)

A **concern** on the **infrastructure** layer holding **5** files, **61** lines of code, **11** definitions and **1** call edge.

[producers](#folder-build-scripts-core-producers)

A **concern** on the **application** layer holding **13** files, **173** lines of code, **24** definitions and **0** call edges.

[registries](#folder-build-scripts-core-registries)

A **concern** on the **infrastructure** layer holding **2** files, **24** lines of code, **6** definitions and **2** call edges.

[resolvers](#folder-build-scripts-core-resolvers)

A **concern** on the **infrastructure** layer holding **15** files, **809** lines of code, **241** definitions and **80** call edges.

[selectors](#folder-build-scripts-core-selectors)

A **concern** on the **application** layer holding **5** files, **120** lines of code, **24** definitions and **13** call edges.

[steps](#folder-build-scripts-core-steps)

A **concern** on the **application** layer holding **12** files, **203** lines of code, **25** definitions and **19** call edges.

[stores](#folder-build-scripts-core-stores)

A **concern** on the **application** layer holding **1** file, **105** lines of code, **27** definitions and **8** call edges.

[timers](#folder-build-scripts-core-timers)

A **concern** on the **runtime** layer holding **1** file, **5** lines of code, **1** definition and **0** call edges.

[validators](#folder-build-scripts-core-validators)

A **concern** on the **processing** layer holding **16** files, **1386** lines of code, **310** definitions and **119** call edges.

[root](#folder-build-scripts) [core](#folder-build-scripts-core)

## adapters

A **concern** on the **infrastructure** layer holding **5** files, **622** lines of code, **151** definitions and **43** call edges.

### Stats

Files 5

Lines of code 622

Blank lines 69

Bytes 23862

Definitions 151

Exported 66

Callable 57

Call edges 43

isolated flow 114

relay flow 15

entry flow 14

leaf flow 8

Findings no anomalies

the folder's walk 2378 steps

### Files

[browser.adapter.ts](#file-build-scripts-core-adapters-browser-adapter-ts)

- Subject: browser
- Concern: adapter
- Layer: infrastructure
- 169 lines of code
- 39 definitions
- 14 call edges

[diagram.adapter.ts](#file-build-scripts-core-adapters-diagram-adapter-ts)

- Subject: diagram
- Concern: adapter
- Layer: infrastructure
- 89 lines of code
- 18 definitions
- 1 call edges

[document.adapter.ts](#file-build-scripts-core-adapters-document-adapter-ts)

- Subject: document
- Concern: adapter
- Layer: infrastructure
- 70 lines of code
- 16 definitions
- 5 call edges

[server.adapter.ts](#file-build-scripts-core-adapters-server-adapter-ts)

- Subject: server
- Concern: adapter
- Layer: infrastructure
- 140 lines of code
- 36 definitions
- 16 call edges

[surface.adapter.ts](#file-build-scripts-core-adapters-surface-adapter-ts)

- Subject: surface
- Concern: adapter
- Layer: infrastructure
- 154 lines of code
- 42 definitions
- 7 call edges

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [adapters](#folder-build-scripts-core-adapters)

## browser.adapter.ts

- Subject: browser
- Concern: adapter
- Layer: infrastructure

### Stats

Files 1

Lines of code 169

Blank lines 16

Bytes 6674

Definitions 39

Exported 14

Callable 14

Call edges 14

isolated flow 27

entry flow 6

leaf flow 3

relay flow 3

Findings no anomalies

protocolError:92
**relay** · `in 1` · `out 2`
calls: [protocolFailed](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-browser-strings-ts), [textAt](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-catalog-validator-ts)
called by: [settleReply](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-adapters-browser-adapter-ts)

settleReply:96
**relay** · `in 1` · `out 2`
calls: [protocolError](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-adapters-browser-adapter-ts), [recordAt](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-selectors-base-selector-ts)
called by: [openSession](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-adapters-browser-adapter-ts)

failPending:112
**relay** · `in 1` · `out 1`
calls: [socketClosed](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-browser-strings-ts)
called by: [openSession](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-adapters-browser-adapter-ts)

socketUrl:25
**leaf** · `in 1` · `out 0`
calls: none
called by: [devtoolsEndpoint](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-adapters-browser-adapter-ts)

isLockedFile:33
**leaf** · `in 1` · `out 0`
calls: none
called by: [readWhenUnlocked](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-adapters-browser-adapter-ts)

opened:74
**leaf** · `in 1` · `out 0`
calls: none
called by: [openSession](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-adapters-browser-adapter-ts)

openSession:131
**entry** · `in 0` · `out 4`
calls: [consoleEcho](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-browser-strings-ts), [failPending](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-adapters-browser-adapter-ts), [opened](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-adapters-browser-adapter-ts), [settleReply](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-adapters-browser-adapter-ts)
called by: none

readWhenUnlocked:37
**entry** · `in 0` · `out 1`
calls: [isLockedFile](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-adapters-browser-adapter-ts)
called by: none

pageIdOf:58
**entry** · `in 0` · `out 1`
calls: [textAt](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-catalog-validator-ts)
called by: none

pollForPort:65
**entry** · `in 0` · `out 1`
calls: [wait](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-timers-base-timer-ts)
called by: none

parsedMessage:120
**entry** · `in 0` · `out 1`
calls: [notObjectMessage](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-browser-strings-ts)
called by: none

devtoolsEndpoint:172
**entry** · `in 0` · `out 1`
calls: [socketUrl](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-adapters-browser-adapter-ts)
called by: none

POLL_INTERVAL_MS:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SEND_TIMEOUT_MS:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAGE_TYPE:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SOCKET_ROOT:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAGE_TARGET:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

targetOf:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

activePortOf:48
**isolated** · `in 0` · `out 0`
calls: none
called by: none

file:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

text:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[port = "", path = ""]: 54

**isolated** · `in 0` · `out 0`
calls: none
called by: none

infos:59
**isolated** · `in 0` · `out 0`
calls: none
called by: none

records:60
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PendingCall:85
**isolated** · `in 0` · `out 0`
calls: none
called by: none

call:98
**isolated** · `in 0` · `out 0`
calls: none
called by: none

error:104
**isolated** · `in 0` · `out 0`
calls: none
called by: none

socket:132
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pending:133
**isolated** · `in 0` · `out 0`
calls: none
called by: none

collected:134
**isolated** · `in 0` · `out 0`
calls: none
called by: none

nextId:135
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parsed:141
**isolated** · `in 0` · `out 0`
calls: none
called by: none

record:142
**isolated** · `in 0` · `out 0`
calls: none
called by: none

id:159
**isolated** · `in 0` · `out 0`
calls: none
called by: none

timer:161
**isolated** · `in 0` · `out 0`
calls: none
called by: none

active:176
**isolated** · `in 0` · `out 0`
calls: none
called by: none

browser:180
**isolated** · `in 0` · `out 0`
calls: none
called by: none

targets:181
**isolated** · `in 0` · `out 0`
calls: none
called by: none

page:183
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 675 steps

### Syntax kinds

identifier 286

arguments 85

call_expression 75

property_identifier 57

member_expression 50

type_annotation 48

predefined_type 45

lexical_declaration 42

### Once only

program 1

template_string 1

try_statement 1

catch_clause 1

array_pattern 1

escape_sequence 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.eb44a341f565b9d994f12043775b74601aa823aca27fc6c522489ce67a4ab565.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [adapters](#folder-build-scripts-core-adapters)

## diagram.adapter.ts

- Subject: diagram
- Concern: adapter
- Layer: infrastructure

### Stats

Files 1

Lines of code 89

Blank lines 7

Bytes 3368

Definitions 18

Exported 5

Callable 6

Call edges 1

isolated flow 16

entry flow 1

leaf flow 1

Findings no anomalies

serveFile:31
**leaf** · `in 1` · `out 0`
calls: none
called by: [handler](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-adapters-diagram-adapter-ts)

handler:52
**entry** · `in 0` · `out 1`
calls: [serveFile](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-adapters-diagram-adapter-ts)
called by: none

LOOPBACK:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NOT_FOUND:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

OK:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

packageDist:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

clean:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

routeOf:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

url:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

file:61
**isolated** · `in 0` · `out 0`
calls: none
called by: none

listening:71
**isolated** · `in 0` · `out 0`
calls: none
called by: none

bound:72
**isolated** · `in 0` · `out 0`
calls: none
called by: none

address:74
**isolated** · `in 0` · `out 0`
calls: none
called by: none

openStage:81
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tokens:82
**isolated** · `in 0` · `out 0`
calls: none
called by: none

roots:83
**isolated** · `in 0` · `out 0`
calls: none
called by: none

server:88
**isolated** · `in 0` · `out 0`
calls: none
called by: none

port:89
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 306 steps

### Syntax kinds

identifier 139

arguments 38

call_expression 36

string_fragment 28

string 27

import_specifier 24

property_identifier 23

member_expression 21

### Once only

program 1

meta_property 1

union_type 1

literal_type 1

for_in_statement 1

array_pattern 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.069f33a4d779fd7d596d1ca0117952c6e9c6a8759ae397ea851768d7fe50380f.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [adapters](#folder-build-scripts-core-adapters)

## document.adapter.ts

- Subject: document
- Concern: adapter
- Layer: infrastructure

### Stats

Files 1

Lines of code 70

Blank lines 10

Bytes 2295

Definitions 16

Exported 7

Callable 9

Call edges 5

isolated flow 10

relay flow 4

leaf flow 2

Findings no anomalies

release:18
**relay** · `in 3` · `out 1`
calls: [clearSelectorCache](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-adapters-document-adapter-ts)
called by: [readDocument](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-adapters-document-adapter-ts), [rewriteDocument](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-adapters-document-adapter-ts), [rewriteEach](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-adapters-document-adapter-ts)

readDocument:25
**relay** · `in 2` · `out 1`
calls: [release](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-adapters-document-adapter-ts)
called by: [readArtifact](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-build-converter-ts), [checkLinkNames](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-element-validator-ts)

rewriteEach:44
**relay** · `in 1` · `out 2`
calls: [release](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-adapters-document-adapter-ts), [write](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-plugins-site-plugin-ts)
called by: [writeSourcePages](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-page-persistence-ts)

rewriteDocument:34
**relay** · `in 1` · `out 1`
calls: [release](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-adapters-document-adapter-ts)
called by: [renderPageHtml](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-page-formatter-ts)

clearSelectorCache:14
**leaf** · `in 1` · `out 0`
calls: none
called by: [release](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-adapters-document-adapter-ts)

installDocument:61
**leaf** · `in 1` · `out 0`
calls: none
called by: [writeLinkedPages](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-link-coordinator-ts)

SLASH:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ROOT_SELECTOR:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

IdleObserver:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

observe:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

unobserve:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

disconnect:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ document }:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

dom:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ window }:62
**isolated** · `in 0` · `out 0`
calls: none
called by: none

globals:63
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 242 steps

### Syntax kinds

identifier 94

type_annotation 30

property_identifier 27

member_expression 23

predefined_type 21

arguments 21

required_parameter 20

statement_block 18

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

class_declaration 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.961d80cd3f70e75d684961d8ed8f6f7dc521297cf69be2bc3de62bb0a5a0a325.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [adapters](#folder-build-scripts-core-adapters)

## server.adapter.ts

- Subject: server
- Concern: adapter
- Layer: infrastructure

### Stats

Files 1

Lines of code 140

Blank lines 16

Bytes 4810

Definitions 36

Exported 7

Callable 13

Call edges 16

isolated flow 25

relay flow 8

entry flow 2

leaf flow 1

Findings no anomalies

terminateTree:121
**relay** · `in 2` · `out 2`
calls: [killTaskTree](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-adapters-server-adapter-ts), [signaled](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-adapters-server-adapter-ts)
called by: [stopAll](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-server-coordinator-ts), [stopped](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-factories-browser-factory-ts)

signaled:54
**relay** · `in 2` · `out 1`
calls: [signalFailed](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-server-strings-ts)
called by: [terminate](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-adapters-server-adapter-ts), [terminateTree](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-adapters-server-adapter-ts)

killTaskTree:109
**relay** · `in 2` · `out 1`
calls: [alive](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-adapters-server-adapter-ts)
called by: [terminate](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-adapters-server-adapter-ts), [terminateTree](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-adapters-server-adapter-ts)

holdersOf:93
**relay** · `in 1` · `out 2`
calls: [posixHolders](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-adapters-server-adapter-ts), [windowsHolders](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-adapters-server-adapter-ts)
called by: [awaitRelease](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-adapters-server-adapter-ts)

terminate:125
**relay** · `in 1` · `out 2`
calls: [killTaskTree](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-adapters-server-adapter-ts), [signaled](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-adapters-server-adapter-ts)
called by: [freePort](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-adapters-server-adapter-ts)

commandOutput:38
**relay** · `in 1` · `out 1`
calls: [commandFailed](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-server-strings-ts)
called by: [windowsHolders](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-adapters-server-adapter-ts)

windowsHolders:66
**relay** · `in 1` · `out 1`
calls: [commandOutput](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-adapters-server-adapter-ts)
called by: [holdersOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-adapters-server-adapter-ts)

alive:97
**relay** · `in 1` · `out 1`
calls: [probeFailed](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-server-strings-ts)
called by: [killTaskTree](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-adapters-server-adapter-ts)

posixHolders:81
**leaf** · `in 1` · `out 0`
calls: none
called by: [holdersOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-adapters-server-adapter-ts)

freePort:140
**entry** · `in 0` · `out 3`
calls: [portHeldLine](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-server-strings-ts), [portReleasedLine](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-server-strings-ts), [terminate](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-adapters-server-adapter-ts)
called by: none

awaitRelease:129
**entry** · `in 0` · `out 2`
calls: [holdersOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-adapters-server-adapter-ts), [wait](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-timers-base-timer-ts)
called by: none

WINDOWS:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LISTENING:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SYSTEM_PIDS:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RELEASE_ATTEMPTS:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RELEASE_INTERVAL_MS:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LOCAL_ADDRESS_COLUMN:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

STATE_COLUMN:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PID_COLUMN:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NO_MATCH_STATUS:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TASK_GONE_STATUS:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PROCESS_GONE:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tokensOf:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

exitStatusOf:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

status:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

suffix:67
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pids:68
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tokens:70
**isolated** · `in 0` · `out 0`
calls: none
called by: none

local:71
**isolated** · `in 0` · `out 0`
calls: none
called by: none

state:72
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pid:73
**isolated** · `in 0` · `out 0`
calls: none
called by: none

listed:82
**isolated** · `in 0` · `out 0`
calls: none
called by: none

output:111
**isolated** · `in 0` · `out 0`
calls: none
called by: none

held:141
**isolated** · `in 0` · `out 0`
calls: none
called by: none

released:148
**isolated** · `in 0` · `out 0`
calls: none
called by: none

label:149
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 478 steps

### Syntax kinds

identifier 215

arguments 61

call_expression 52

string 38

lexical_declaration 36

variable_declarator 36

property_identifier 36

string_fragment 34

### Once only

program 1

null 1

readonly_type 1

for_in_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.5b847e0a13109e9f332abb229f9f5efa7bb2cd97abf6a615b601ad70fd5288d5.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [adapters](#folder-build-scripts-core-adapters)

## surface.adapter.ts

- Subject: surface
- Concern: adapter
- Layer: infrastructure

### Stats

Files 1

Lines of code 154

Blank lines 20

Bytes 6715

Definitions 42

Exported 33

Callable 15

Call edges 7

isolated flow 36

entry flow 5

leaf flow 1

Findings no anomalies

pause:28
**leaf** · `in 1` · `out 0`
calls: none
called by: [settled](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-adapters-surface-adapter-ts)

runWait:131
**entry** · `in 0` · `out 2`
calls: [stepFailed](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-surface-strings-ts), [waitUnresolved](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-surface-strings-ts)
called by: none

runWrite:164
**entry** · `in 0` · `out 2`
calls: [venueMissing](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-surface-strings-ts), [appendLine](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-surface-converter-ts)
called by: none

settled:34
**entry** · `in 0` · `out 1`
calls: [pause](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-adapters-surface-adapter-ts)
called by: none

venueLines:94
**entry** · `in 0` · `out 1`
calls: [venueView](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-surface-converter-ts)
called by: none

runTool:110
**entry** · `in 0` · `out 1`
calls: [stepFailed](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-surface-strings-ts)
called by: none

UTF8:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LINE_BREAK:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Shown:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

now:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

quiet:42
**isolated** · `in 0` · `out 0`
calls: none
called by: none

exitWithin:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

expired:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ScenarioPlayer:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

install:52
**isolated** · `in 0` · `out 0`
calls: none
called by: none

scripts:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

frames:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

venue:55
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lastRegion:56
**isolated** · `in 0` · `out 0`
calls: none
called by: none

constructor:58
**isolated** · `in 0` · `out 0`
calls: none
called by: none

play:63
**isolated** · `in 0` · `out 0`
calls: none
called by: none

playFrom:68
**isolated** · `in 0` · `out 0`
calls: none
called by: none

step:69
**isolated** · `in 0` · `out 0`
calls: none
called by: none

taken:73
**isolated** · `in 0` · `out 0`
calls: none
called by: none

take:77
**isolated** · `in 0` · `out 0`
calls: none
called by: none

resolved:90
**isolated** · `in 0` · `out 0`
calls: none
called by: none

discoverVenue:100
**isolated** · `in 0` · `out 0`
calls: none
called by: none

show:104
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lines:105
**isolated** · `in 0` · `out 0`
calls: none
called by: none

frame:106
**isolated** · `in 0` · `out 0`
calls: none
called by: none

result:114
**isolated** · `in 0` · `out 0`
calls: none
called by: none

delivered:126
**isolated** · `in 0` · `out 0`
calls: none
called by: none

args:132
**isolated** · `in 0` · `out 0`
calls: none
called by: none

command:133
**isolated** · `in 0` · `out 0`
calls: none
called by: none

child:134
**isolated** · `in 0` · `out 0`
calls: none
called by: none

output:135
**isolated** · `in 0` · `out 0`
calls: none
called by: none

collect:136
**isolated** · `in 0` · `out 0`
calls: none
called by: none

closed:141
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parked:147
**isolated** · `in 0` · `out 0`
calls: none
called by: none

code:153
**isolated** · `in 0` · `out 0`
calls: none
called by: none

before:168
**isolated** · `in 0` · `out 0`
calls: none
called by: none

own:170
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 677 steps

### Syntax kinds

identifier 237

property_identifier 133

member_expression 96

arguments 71

call_expression 65

this 46

type_annotation 45

predefined_type 36

### Once only

program 1

escape_sequence 1

interface_declaration 1

interface_body 1

function_type 1

export_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.6cf6423a0a1953cf3a8aa2130aa7a12577e3f883ffcd81971138f77903869441.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core)

## analyzers

A **concern** on the **processing** layer holding **3** files, **285** lines of code, **75** definitions and **17** call edges.

### Stats

Files 3

Lines of code 285

Blank lines 27

Bytes 12027

Definitions 75

Exported 34

Callable 24

Call edges 17

isolated flow 55

leaf flow 10

relay flow 8

entry flow 2

Findings no anomalies

the folder's walk 1377 steps

### Files

[asset.analyzer.ts](#file-build-scripts-core-analyzers-asset-analyzer-ts)

- Subject: asset
- Concern: analyzer
- Layer: processing
- 123 lines of code
- 40 definitions
- 9 call edges

[graph.analyzer.ts](#file-build-scripts-core-analyzers-graph-analyzer-ts)

- Subject: graph
- Concern: analyzer
- Layer: processing
- 116 lines of code
- 22 definitions
- 5 call edges

[learning.analyzer.ts](#file-build-scripts-core-analyzers-learning-analyzer-ts)

- Subject: learning
- Concern: analyzer
- Layer: processing
- 46 lines of code
- 13 definitions
- 3 call edges

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [analyzers](#folder-build-scripts-core-analyzers)

## asset.analyzer.ts

- Subject: asset
- Concern: analyzer
- Layer: processing

### Stats

Files 1

Lines of code 123

Blank lines 15

Bytes 5057

Definitions 40

Exported 9

Callable 12

Call edges 9

isolated flow 32

relay flow 4

leaf flow 3

entry flow 1

Findings no anomalies

isIn:26
**leaf** · `in 2` · `out 0`
calls: none
called by: [extended](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-analyzers-asset-analyzer-ts), [referencesIn](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-analyzers-asset-analyzer-ts)

referencesIn:82
**relay** · `in 1` · `out 4`
calls: [extended](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-analyzers-asset-analyzer-ts), [isIn](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-analyzers-asset-analyzer-ts), [tokenFrom](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-analyzers-asset-analyzer-ts), [tokenReferences](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-analyzers-asset-analyzer-ts)
called by: [reachable](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-analyzers-asset-analyzer-ts)

tokenReferences:56
**relay** · `in 1` · `out 1`
calls: [referencesPath](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-analyzers-asset-analyzer-ts)
called by: [referencesIn](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-analyzers-asset-analyzer-ts)

extended:72
**relay** · `in 1` · `out 1`
calls: [isIn](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-analyzers-asset-analyzer-ts)
called by: [referencesIn](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-analyzers-asset-analyzer-ts)

unreferencedFiles:134
**relay** · `in 1` · `out 1`
calls: [stripCompression](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-asset-resolver-ts)
called by: [validateDiscovery](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-validation-coordinator-ts)

referencesPath:34
**leaf** · `in 1` · `out 0`
calls: none
called by: [tokenReferences](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-analyzers-asset-analyzer-ts)

tokenFrom:48
**leaf** · `in 1` · `out 0`
calls: none
called by: [referencesIn](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-analyzers-asset-analyzer-ts)

reachable:113
**entry** · `in 0` · `out 2`
calls: [referencesIn](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-analyzers-asset-analyzer-ts), [extensionOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-asset-resolver-ts)
called by: none

SLASH:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SIBLING_STEP:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PARENT_STEP:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ASCII:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TEXT_END:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

codeTable:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

table:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DELIMITERS:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ENDS:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SLASH_CODE:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

nameOf:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

bare:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Token:42
**isolated** · `in 0` · `out 0`
calls: none
called by: none

codeAt:52
**isolated** · `in 0` · `out 0`
calls: none
called by: none

end:62
**isolated** · `in 0` · `out 0`
calls: none
called by: none

nameStart:63
**isolated** · `in 0` · `out 0`
calls: none
called by: none

candidates:64
**isolated** · `in 0` · `out 0`
calls: none
called by: none

path:68
**isolated** · `in 0` · `out 0`
calls: none
called by: none

found:87
**isolated** · `in 0` · `out 0`
calls: none
called by: none

target:88
**isolated** · `in 0` · `out 0`
calls: none
called by: none

token:89
**isolated** · `in 0` · `out 0`
calls: none
called by: none

index:90
**isolated** · `in 0` · `out 0`
calls: none
called by: none

code:91
**isolated** · `in 0` · `out 0`
calls: none
called by: none

namesOf:104
**isolated** · `in 0` · `out 0`
calls: none
called by: none

name:107
**isolated** · `in 0` · `out 0`
calls: none
called by: none

plain:114
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pending:116
**isolated** · `in 0` · `out 0`
calls: none
called by: none

byName:117
**isolated** · `in 0` · `out 0`
calls: none
called by: none

queue:118
**isolated** · `in 0` · `out 0`
calls: none
called by: none

file:120
**isolated** · `in 0` · `out 0`
calls: none
called by: none

files:135
**isolated** · `in 0` · `out 0`
calls: none
called by: none

kept:136
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 580 steps

### Syntax kinds

identifier 268

arguments 60

property_identifier 57

call_expression 54

member_expression 48

lexical_declaration 41

variable_declarator 41

type_annotation 41

### Once only

program 1

interface_declaration 1

interface_body 1

object_type 1

for_statement 1

augmented_assignment_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.ff18cb332da146ddb4209ec13ba2941248cf452dc36b83690492c2529fb58dc9.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [analyzers](#folder-build-scripts-core-analyzers)

## graph.analyzer.ts

- Subject: graph
- Concern: analyzer
- Layer: processing

### Stats

Files 1

Lines of code 116

Blank lines 9

Bytes 4799

Definitions 22

Exported 18

Callable 9

Call edges 5

isolated flow 13

leaf flow 6

relay flow 3

Findings no anomalies

presence:15
**leaf** · `in 3` · `out 0`
calls: none
called by: [coverage](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-analyzers-graph-analyzer-ts), [buildGraph](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-graph-coordinator-ts), [buildGraph](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-graph-coordinator-ts)

coverage:50
**relay** · `in 1` · `out 3`
calls: [facetOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-analyzers-graph-analyzer-ts), [presence](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-analyzers-graph-analyzer-ts), [reaches](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-analyzers-graph-analyzer-ts)
called by: [buildGraph](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-graph-coordinator-ts)

uncoveredSections:76
**relay** · `in 1` · `out 1`
calls: [linksOntology](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-analyzers-graph-analyzer-ts)
called by: [buildGraph](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-graph-coordinator-ts)

tooltipGaps:103
**relay** · `in 1` · `out 1`
calls: [carries](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-analyzers-graph-analyzer-ts)
called by: [buildGraph](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-graph-coordinator-ts)

facetOf:32
**leaf** · `in 1` · `out 0`
calls: none
called by: [coverage](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-analyzers-graph-analyzer-ts)

reaches:36
**leaf** · `in 1` · `out 0`
calls: none
called by: [coverage](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-analyzers-graph-analyzer-ts)

layerPopulation:68
**leaf** · `in 1` · `out 0`
calls: none
called by: [buildGraph](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-graph-coordinator-ts)

linksOntology:82
**leaf** · `in 1` · `out 0`
calls: none
called by: [uncoveredSections](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-analyzers-graph-analyzer-ts)

carries:93
**leaf** · `in 1` · `out 0`
calls: none
called by: [tooltipGaps](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-analyzers-graph-analyzer-ts)

stateOf:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

key:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

layerOf:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

reached:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

facets:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parts:69
**isolated** · `in 0` · `out 0`
calls: none
called by: none

byRef:83
**isolated** · `in 0` · `out 0`
calls: none
called by: none

node:88
**isolated** · `in 0` · `out 0`
calls: none
called by: none

held:99
**isolated** · `in 0` · `out 0`
calls: none
called by: none

nodes:108
**isolated** · `in 0` · `out 0`
calls: none
called by: none

expected:109
**isolated** · `in 0` · `out 0`
calls: none
called by: none

reverse:112
**isolated** · `in 0` · `out 0`
calls: none
called by: none

target:120
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 571 steps

### Syntax kinds

identifier 226

property_identifier 105

member_expression 94

arguments 58

call_expression 52

required_parameter 47

type_annotation 35

formal_parameters 33

### Once only

program 1

shorthand_property_identifier 1

union_type 1

literal_type 1

subscript_expression 1

true 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.99e7d715fc2722ebd85c4946af42c030247a669d02c4abd4239c092a877113b1.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [analyzers](#folder-build-scripts-core-analyzers)

## learning.analyzer.ts

- Subject: learning
- Concern: analyzer
- Layer: processing

### Stats

Files 1

Lines of code 46

Blank lines 3

Bytes 2171

Definitions 13

Exported 7

Callable 3

Call edges 3

isolated flow 10

entry flow 1

leaf flow 1

relay flow 1

Findings no anomalies

tabParts:16
**relay** · `in 1` · `out 1`
calls: [textOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-learning-converter-ts)
called by: [routeSections](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-analyzers-learning-analyzer-ts)

entriesIn:11
**leaf** · `in 1` · `out 0`
calls: none
called by: [routeSections](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-analyzers-learning-analyzer-ts)

routeSections:33
**entry** · `in 0` · `out 2`
calls: [entriesIn](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-analyzers-learning-analyzer-ts), [tabParts](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-analyzers-learning-analyzer-ts)
called by: none

sections:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

titled:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

untitled:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

held:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

byPage:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parts:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

whole:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

graph:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tabs:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

routed:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 226 steps

### Syntax kinds

identifier 105

property_identifier 27

member_expression 25

arguments 21

call_expression 18

lexical_declaration 13

variable_declarator 13

import_specifier 11

### Once only

program 1

union_type 1

literal_type 1

generic_type 1

parenthesized_type 1

unary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.f1bf88de46e6bee4b2f85d9d2aab9eed137372d5f24f37db6155040c10133acb.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core)

## converters

A **concern** on the **processing** layer holding **76** files, **6899** lines of code, **1418** definitions and **494** call edges.

### Stats

Files 76

Lines of code 6899

Blank lines 555

Bytes 295738

Definitions 1418

Exported 682

Callable 488

Call edges 494

isolated flow 1052

leaf flow 147

relay flow 118

entry flow 101

Findings no anomalies

the folder's walk 30601 steps

### Files

[anatomy.converter.ts](#file-build-scripts-core-converters-anatomy-converter-ts)

- Subject: anatomy
- Concern: converter
- Layer: processing
- 155 lines of code
- 25 definitions
- 17 call edges

[anatomy.index.converter.ts](#file-build-scripts-core-converters-anatomy-index-converter-ts)

- Subject: anatomy
- Concern: converter
- Variant: index
- Layer: processing
- 47 lines of code
- 8 definitions
- 4 call edges

[architecture.index.converter.ts](#file-build-scripts-core-converters-architecture-index-converter-ts)

- Subject: architecture
- Concern: converter
- Variant: index
- Layer: processing
- 17 lines of code
- 4 definitions
- 0 call edges

[base.converter.ts](#file-build-scripts-core-converters-base-converter-ts)

- Subject: base
- Concern: converter
- Layer: processing
- 19 lines of code
- 5 definitions
- 0 call edges

[baseline.converter.ts](#file-build-scripts-core-converters-baseline-converter-ts)

- Subject: baseline
- Concern: converter
- Layer: processing
- 80 lines of code
- 18 definitions
- 5 call edges

[browser.converter.ts](#file-build-scripts-core-converters-browser-converter-ts)

- Subject: browser
- Concern: converter
- Layer: processing
- 66 lines of code
- 20 definitions
- 14 call edges

[build.converter.ts](#file-build-scripts-core-converters-build-converter-ts)

- Subject: build
- Concern: converter
- Layer: processing
- 67 lines of code
- 22 definitions
- 2 call edges

[catalog.converter.ts](#file-build-scripts-core-converters-catalog-converter-ts)

- Subject: catalog
- Concern: converter
- Layer: processing
- 129 lines of code
- 32 definitions
- 4 call edges

[catalog.grammar.converter.ts](#file-build-scripts-core-converters-catalog-grammar-converter-ts)

- Subject: catalog
- Concern: converter
- Variant: grammar
- Layer: processing
- 187 lines of code
- 46 definitions
- 4 call edges

[check.converter.ts](#file-build-scripts-core-converters-check-converter-ts)

- Subject: check
- Concern: converter
- Layer: processing
- 95 lines of code
- 23 definitions
- 12 call edges

[company.converter.ts](#file-build-scripts-core-converters-company-converter-ts)

- Subject: company
- Concern: converter
- Layer: processing
- 50 lines of code
- 8 definitions
- 16 call edges

[config.converter.ts](#file-build-scripts-core-converters-config-converter-ts)

- Subject: config
- Concern: converter
- Layer: processing
- 54 lines of code
- 9 definitions
- 4 call edges

[diagram.converter.ts](#file-build-scripts-core-converters-diagram-converter-ts)

- Subject: diagram
- Concern: converter
- Layer: processing
- 40 lines of code
- 15 definitions
- 1 call edges

[document.converter.ts](#file-build-scripts-core-converters-document-converter-ts)

- Subject: document
- Concern: converter
- Layer: processing
- 55 lines of code
- 11 definitions
- 3 call edges

[figure.converter.ts](#file-build-scripts-core-converters-figure-converter-ts)

- Subject: figure
- Concern: converter
- Layer: processing
- 32 lines of code
- 9 definitions
- 1 call edges

[filter.converter.ts](#file-build-scripts-core-converters-filter-converter-ts)

- Subject: filter
- Concern: converter
- Layer: processing
- 50 lines of code
- 8 definitions
- 3 call edges

[folder.converter.ts](#file-build-scripts-core-converters-folder-converter-ts)

- Subject: folder
- Concern: converter
- Layer: processing
- 39 lines of code
- 6 definitions
- 3 call edges

[grammar.converter.ts](#file-build-scripts-core-converters-grammar-converter-ts)

- Subject: grammar
- Concern: converter
- Layer: processing
- 99 lines of code
- 11 definitions
- 15 call edges

[grammar.reference.converter.ts](#file-build-scripts-core-converters-grammar-reference-converter-ts)

- Subject: grammar
- Concern: converter
- Variant: reference
- Layer: processing
- 51 lines of code
- 3 definitions
- 0 call edges

[graph.code.converter.ts](#file-build-scripts-core-converters-graph-code-converter-ts)

- Subject: graph
- Concern: converter
- Variant: code
- Layer: processing
- 95 lines of code
- 23 definitions
- 4 call edges

[graph.concept.converter.ts](#file-build-scripts-core-converters-graph-concept-converter-ts)

- Subject: graph
- Concern: converter
- Variant: concept
- Layer: processing
- 19 lines of code
- 3 definitions
- 0 call edges

[graph.concern.converter.ts](#file-build-scripts-core-converters-graph-concern-converter-ts)

- Subject: graph
- Concern: converter
- Variant: concern
- Layer: processing
- 49 lines of code
- 10 definitions
- 2 call edges

[graph.converter.ts](#file-build-scripts-core-converters-graph-converter-ts)

- Subject: graph
- Concern: converter
- Layer: processing
- 127 lines of code
- 29 definitions
- 9 call edges

[graph.link.converter.ts](#file-build-scripts-core-converters-graph-link-converter-ts)

- Subject: graph
- Concern: converter
- Variant: link
- Layer: processing
- 50 lines of code
- 10 definitions
- 2 call edges

[graph.ontology.converter.ts](#file-build-scripts-core-converters-graph-ontology-converter-ts)

- Subject: graph
- Concern: converter
- Variant: ontology
- Layer: processing
- 159 lines of code
- 27 definitions
- 14 call edges

[graph.segment.converter.ts](#file-build-scripts-core-converters-graph-segment-converter-ts)

- Subject: graph
- Concern: converter
- Variant: segment
- Layer: processing
- 51 lines of code
- 15 definitions
- 4 call edges

[graph.site.converter.ts](#file-build-scripts-core-converters-graph-site-converter-ts)

- Subject: graph
- Concern: converter
- Variant: site
- Layer: processing
- 121 lines of code
- 28 definitions
- 2 call edges

[graph.source.converter.ts](#file-build-scripts-core-converters-graph-source-converter-ts)

- Subject: graph
- Concern: converter
- Variant: source
- Layer: processing
- 71 lines of code
- 16 definitions
- 2 call edges

[identifier.converter.ts](#file-build-scripts-core-converters-identifier-converter-ts)

- Subject: identifier
- Concern: converter
- Layer: processing
- 140 lines of code
- 35 definitions
- 2 call edges

[index.converter.ts](#file-build-scripts-core-converters-index-converter-ts)

- Subject: index
- Concern: converter
- Layer: processing
- 89 lines of code
- 20 definitions
- 8 call edges

[index.filter.converter.ts](#file-build-scripts-core-converters-index-filter-converter-ts)

- Subject: index
- Concern: converter
- Variant: filter
- Layer: processing
- 127 lines of code
- 22 definitions
- 11 call edges

[index.page.converter.ts](#file-build-scripts-core-converters-index-page-converter-ts)

- Subject: index
- Concern: converter
- Variant: page
- Layer: processing
- 87 lines of code
- 14 definitions
- 9 call edges

[index.source.converter.ts](#file-build-scripts-core-converters-index-source-converter-ts)

- Subject: index
- Concern: converter
- Variant: source
- Layer: processing
- 57 lines of code
- 14 definitions
- 2 call edges

[journal.converter.ts](#file-build-scripts-core-converters-journal-converter-ts)

- Subject: journal
- Concern: converter
- Layer: processing
- 132 lines of code
- 30 definitions
- 8 call edges

[layer.converter.ts](#file-build-scripts-core-converters-layer-converter-ts)

- Subject: layer
- Concern: converter
- Layer: processing
- 145 lines of code
- 30 definitions
- 2 call edges

[layer.reference.converter.ts](#file-build-scripts-core-converters-layer-reference-converter-ts)

- Subject: layer
- Concern: converter
- Variant: reference
- Layer: processing
- 37 lines of code
- 6 definitions
- 2 call edges

[learning.catalog.converter.ts](#file-build-scripts-core-converters-learning-catalog-converter-ts)

- Subject: learning
- Concern: converter
- Variant: catalog
- Layer: processing
- 174 lines of code
- 36 definitions
- 10 call edges

[learning.converter.ts](#file-build-scripts-core-converters-learning-converter-ts)

- Subject: learning
- Concern: converter
- Layer: processing
- 184 lines of code
- 46 definitions
- 13 call edges

[lexicon.converter.ts](#file-build-scripts-core-converters-lexicon-converter-ts)

- Subject: lexicon
- Concern: converter
- Layer: processing
- 59 lines of code
- 8 definitions
- 4 call edges

[link.converter.ts](#file-build-scripts-core-converters-link-converter-ts)

- Subject: link
- Concern: converter
- Layer: processing
- 64 lines of code
- 20 definitions
- 2 call edges

[location.converter.ts](#file-build-scripts-core-converters-location-converter-ts)

- Subject: location
- Concern: converter
- Layer: processing
- 35 lines of code
- 9 definitions
- 0 call edges

[markup.converter.ts](#file-build-scripts-core-converters-markup-converter-ts)

- Subject: markup
- Concern: converter
- Layer: processing
- 121 lines of code
- 36 definitions
- 4 call edges

[metric.converter.ts](#file-build-scripts-core-converters-metric-converter-ts)

- Subject: metric
- Concern: converter
- Layer: processing
- 40 lines of code
- 6 definitions
- 7 call edges

[ontology.converter.ts](#file-build-scripts-core-converters-ontology-converter-ts)

- Subject: ontology
- Concern: converter
- Layer: processing
- 183 lines of code
- 21 definitions
- 25 call edges

[ontology.index.converter.ts](#file-build-scripts-core-converters-ontology-index-converter-ts)

- Subject: ontology
- Concern: converter
- Variant: index
- Layer: processing
- 165 lines of code
- 23 definitions
- 9 call edges

[ontology.reference.converter.ts](#file-build-scripts-core-converters-ontology-reference-converter-ts)

- Subject: ontology
- Concern: converter
- Variant: reference
- Layer: processing
- 183 lines of code
- 24 definitions
- 14 call edges

[ontology.vocabulary.converter.ts](#file-build-scripts-core-converters-ontology-vocabulary-converter-ts)

- Subject: ontology
- Concern: converter
- Variant: vocabulary
- Layer: processing
- 57 lines of code
- 7 definitions
- 0 call edges

[page.converter.ts](#file-build-scripts-core-converters-page-converter-ts)

- Subject: page
- Concern: converter
- Layer: processing
- 17 lines of code
- 4 definitions
- 0 call edges

[payload.converter.ts](#file-build-scripts-core-converters-payload-converter-ts)

- Subject: payload
- Concern: converter
- Layer: processing
- 13 lines of code
- 1 definitions
- 0 call edges

[reason.catalog.converter.ts](#file-build-scripts-core-converters-reason-catalog-converter-ts)

- Subject: reason
- Concern: converter
- Variant: catalog
- Layer: processing
- 110 lines of code
- 13 definitions
- 3 call edges

[reason.converter.ts](#file-build-scripts-core-converters-reason-converter-ts)

- Subject: reason
- Concern: converter
- Layer: processing
- 162 lines of code
- 13 definitions
- 26 call edges

[reason.index.converter.ts](#file-build-scripts-core-converters-reason-index-converter-ts)

- Subject: reason
- Concern: converter
- Variant: index
- Layer: processing
- 50 lines of code
- 3 definitions
- 0 call edges

[reason.loop.converter.ts](#file-build-scripts-core-converters-reason-loop-converter-ts)

- Subject: reason
- Concern: converter
- Variant: loop
- Layer: processing
- 89 lines of code
- 13 definitions
- 1 call edges

[reason.reference.converter.ts](#file-build-scripts-core-converters-reason-reference-converter-ts)

- Subject: reason
- Concern: converter
- Variant: reference
- Layer: processing
- 141 lines of code
- 29 definitions
- 2 call edges

[record.converter.ts](#file-build-scripts-core-converters-record-converter-ts)

- Subject: record
- Concern: converter
- Layer: processing
- 147 lines of code
- 26 definitions
- 6 call edges

[reference.converter.ts](#file-build-scripts-core-converters-reference-converter-ts)

- Subject: reference
- Concern: converter
- Layer: processing
- 178 lines of code
- 24 definitions
- 28 call edges

[reference.field.converter.ts](#file-build-scripts-core-converters-reference-field-converter-ts)

- Subject: reference
- Concern: converter
- Variant: field
- Layer: processing
- 76 lines of code
- 20 definitions
- 8 call edges

[report.converter.ts](#file-build-scripts-core-converters-report-converter-ts)

- Subject: report
- Concern: converter
- Layer: processing
- 86 lines of code
- 14 definitions
- 5 call edges

[route.converter.ts](#file-build-scripts-core-converters-route-converter-ts)

- Subject: route
- Concern: converter
- Layer: processing
- 49 lines of code
- 16 definitions
- 6 call edges

[schema.converter.ts](#file-build-scripts-core-converters-schema-converter-ts)

- Subject: schema
- Concern: converter
- Layer: processing
- 99 lines of code
- 24 definitions
- 7 call edges

[search.converter.ts](#file-build-scripts-core-converters-search-converter-ts)

- Subject: search
- Concern: converter
- Layer: processing
- 111 lines of code
- 16 definitions
- 1 call edges

[search.index.converter.ts](#file-build-scripts-core-converters-search-index-converter-ts)

- Subject: search
- Concern: converter
- Variant: index
- Layer: processing
- 112 lines of code
- 27 definitions
- 4 call edges

[section.converter.ts](#file-build-scripts-core-converters-section-converter-ts)

- Subject: section
- Concern: converter
- Layer: processing
- 172 lines of code
- 39 definitions
- 8 call edges

[section.segment.converter.ts](#file-build-scripts-core-converters-section-segment-converter-ts)

- Subject: section
- Concern: converter
- Variant: segment
- Layer: processing
- 52 lines of code
- 15 definitions
- 2 call edges

[site.converter.ts](#file-build-scripts-core-converters-site-converter-ts)

- Subject: site
- Concern: converter
- Layer: processing
- 82 lines of code
- 17 definitions
- 12 call edges

[snapshot.converter.ts](#file-build-scripts-core-converters-snapshot-converter-ts)

- Subject: snapshot
- Concern: converter
- Layer: processing
- 54 lines of code
- 7 definitions
- 19 call edges

[source.converter.ts](#file-build-scripts-core-converters-source-converter-ts)

- Subject: source
- Concern: converter
- Layer: processing
- 160 lines of code
- 31 definitions
- 7 call edges

[source.route.converter.ts](#file-build-scripts-core-converters-source-route-converter-ts)

- Subject: source
- Concern: converter
- Variant: route
- Layer: processing
- 95 lines of code
- 17 definitions
- 15 call edges

[specifier.converter.ts](#file-build-scripts-core-converters-specifier-converter-ts)

- Subject: specifier
- Concern: converter
- Layer: processing
- 37 lines of code
- 14 definitions
- 1 call edges

[structure.converter.ts](#file-build-scripts-core-converters-structure-converter-ts)

- Subject: structure
- Concern: converter
- Layer: processing
- 60 lines of code
- 16 definitions
- 9 call edges

[style.converter.ts](#file-build-scripts-core-converters-style-converter-ts)

- Subject: style
- Concern: converter
- Layer: processing
- 191 lines of code
- 70 definitions
- 10 call edges

[surface.converter.ts](#file-build-scripts-core-converters-surface-converter-ts)

- Subject: surface
- Concern: converter
- Layer: processing
- 88 lines of code
- 21 definitions
- 1 call edges

[tab.converter.ts](#file-build-scripts-core-converters-tab-converter-ts)

- Subject: tab
- Concern: converter
- Layer: processing
- 10 lines of code
- 2 definitions
- 0 call edges

[view.converter.ts](#file-build-scripts-core-converters-view-converter-ts)

- Subject: view
- Concern: converter
- Layer: processing
- 28 lines of code
- 8 definitions
- 0 call edges

[vocabulary.converter.ts](#file-build-scripts-core-converters-vocabulary-converter-ts)

- Subject: vocabulary
- Concern: converter
- Layer: processing
- 186 lines of code
- 37 definitions
- 29 call edges

[walk.converter.ts](#file-build-scripts-core-converters-walk-converter-ts)

- Subject: walk
- Concern: converter
- Layer: processing
- 91 lines of code
- 30 definitions
- 5 call edges

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [converters](#folder-build-scripts-core-converters)

## anatomy.converter.ts

- Subject: anatomy
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 155

Blank lines 13

Bytes 6729

Definitions 25

Exported 7

Callable 11

Call edges 17

isolated flow 15

entry flow 5

relay flow 3

leaf flow 2

Findings no anomalies

recordedTrees:134
**relay** · `in 2` · `out 1`
calls: [withRecords](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-anatomy-converter-ts)
called by: [referencedTrees](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-anatomy-converter-ts), [referencedTrees](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-anatomy-converter-ts)

repositoryPath:84
**leaf** · `in 2` · `out 0`
calls: none
called by: [withRepository](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-anatomy-converter-ts), [withRepository](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-anatomy-converter-ts)

folderOf:54
**relay** · `in 1` · `out 3`
calls: [folderLayerOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-structure-converter-ts), [sumStats](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-structure-converter-ts), [folderWalkOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-walk-converter-ts)
called by: [convertAnatomy](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-anatomy-converter-ts)

withRecords:125
**relay** · `in 1` · `out 2`
calls: [recordsAssetOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-walk-converter-ts), [recordsAssetOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-walk-converter-ts)
called by: [recordedTrees](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-anatomy-converter-ts)

countFolders:166
**leaf** · `in 1` · `out 0`
calls: none
called by: [deriveAnatomy](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-anatomy-coordinator-ts)

fileOf:30
**entry** · `in 0` · `out 4`
calls: [fileStatsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-report-converter-ts), [fileLayerOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-structure-converter-ts), [fileWalkOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-walk-converter-ts), [sourceOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-walk-converter-ts)
called by: none

withRepository:88
**entry** · `in 0` · `out 3`
calls: [repositoryPath](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-anatomy-converter-ts), [repositoryPath](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-anatomy-converter-ts), [isPublished](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-predicates-exclusion-predicate-ts)
called by: none

referencedTrees:149
**entry** · `in 0` · `out 2`
calls: [recordedTrees](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-anatomy-converter-ts), [recordedTrees](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-anatomy-converter-ts)
called by: none

convertAnatomy:71
**entry** · `in 0` · `out 1`
calls: [folderOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-anatomy-converter-ts)
called by: none

withReferences:109
**entry** · `in 0` · `out 1`
calls: [referencesAssetOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-walk-converter-ts)
called by: none

PATH_SEPARATOR:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

isHiddenSource:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ definitions, entry, findings }:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

slots:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

document:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

hidden:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

folders:55
**isolated** · `in 0` · `out 0`
calls: none
called by: none

files:56
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lookups:72
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ReferenceScope:103
**isolated** · `in 0` · `out 0`
calls: none
called by: none

text:113
**isolated** · `in 0` · `out 0`
calls: none
called by: none

references:117
**isolated** · `in 0` · `out 0`
calls: none
called by: none

read:142
**isolated** · `in 0` · `out 0`
calls: none
called by: none

scope:158
**isolated** · `in 0` · `out 0`
calls: none
called by: none

referenced:159
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 731 steps

### Syntax kinds

identifier 292

property_identifier 156

member_expression 108

call_expression 57

arguments 57

required_parameter 46

pair 45

type_annotation 42

### Once only

program 1

union_type 1

unary_expression 1

optional_parameter 1

object_pattern 1

true 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.84942d39a40f0adfa201e38a18fa0020cf2bc35797c74220863a9519e77a3373.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [converters](#folder-build-scripts-core-converters)

## anatomy.index.converter.ts

- Subject: anatomy
- Concern: converter
- Variant: index
- Layer: processing

### Stats

Files 1

Lines of code 47

Blank lines 6

Bytes 2131

Definitions 8

Exported 2

Callable 4

Call edges 4

isolated flow 5

leaf flow 2

entry flow 1

Findings no anomalies

groupBy:15
**leaf** · `in 1` · `out 0`
calls: none
called by: [lookupsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-anatomy-index-converter-ts)

countBy:23
**leaf** · `in 1` · `out 0`
calls: none
called by: [lookupsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-anatomy-index-converter-ts)

lookupsOf:31
**entry** · `in 0` · `out 4`
calls: [countBy](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-anatomy-index-converter-ts), [groupBy](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-anatomy-index-converter-ts), [definitionsByFile](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-report-converter-ts), [flaggedOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-report-converter-ts)
called by: none

ParsedParts:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

UNPARSED:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

groups:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

counts:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parsedPartsOf:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 224 steps

### Syntax kinds

identifier 79

property_identifier 43

member_expression 28

type_identifier 21

arguments 20

type_annotation 18

call_expression 17

required_parameter 13

### Once only

program 1

interface_declaration 1

interface_body 1

union_type 1

literal_type 1

spread_element 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.e5b85e9b2aa150768e5f6054ec5d416c059705f6e85174c5ccddddf029347f40.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [converters](#folder-build-scripts-core-converters)

## architecture.index.converter.ts

- Subject: architecture
- Concern: converter
- Variant: index
- Layer: processing

### Stats

Files 1

Lines of code 17

Blank lines 2

Bytes 766

Definitions 4

Exported 4

Callable 2

Call edges 0

isolated flow 4

Findings no anomalies

archIndexOf:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

index:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

categoryLabelsOf:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

labels:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 76 steps

### Syntax kinds

identifier 31

member_expression 11

property_identifier 11

arguments 8

type_identifier 6

predefined_type 6

call_expression 6

statement_block 5

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

string 1

string_fragment 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.1e05c2b17f260c38a55aa95f95081ef267c8b56da2fa51d222c240c1c124fb6d.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [converters](#folder-build-scripts-core-converters)

## base.converter.ts

- Subject: base
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 19

Blank lines 1

Bytes 657

Definitions 5

Exported 5

Callable 2

Call edges 0

isolated flow 5

Findings no anomalies

groupedBy:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

groups:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

key:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

held:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

orNull:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 82 steps

### Syntax kinds

identifier 33

arguments 9

call_expression 7

member_expression 7

property_identifier 7

type_identifier 6

type_annotation 6

lexical_declaration 5

### Once only

program 1

type_parameters 1

type_parameter 1

readonly_type 1

function_type 1

generic_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.c65bd87bea9de41df8315ccf4c5b2e8d3107fe337ea9bfacd0bb062816dc404d.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [converters](#folder-build-scripts-core-converters)

## baseline.converter.ts

- Subject: baseline
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 80

Blank lines 11

Bytes 3423

Definitions 18

Exported 7

Callable 10

Call edges 5

isolated flow 10

leaf flow 5

entry flow 2

relay flow 1

Findings no anomalies

isExact:10
**leaf** · `in 2` · `out 0`
calls: none
called by: [exactReferencesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-baseline-converter-ts), [lostReferences](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-baseline-converter-ts)

exactReferencesOf:22
**relay** · `in 1` · `out 1`
calls: [isExact](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-baseline-converter-ts)
called by: [buildAnatomy](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-anatomy-coordinator-ts)

stillWritten:36
**leaf** · `in 1` · `out 0`
calls: none
called by: [lostReferences](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-baseline-converter-ts)

targetOf:43
**leaf** · `in 1` · `out 0`
calls: none
called by: [lostReferences](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-baseline-converter-ts)

isChannel:75
**leaf** · `in 1` · `out 0`
calls: none
called by: [isEntry](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-baseline-converter-ts)

parseBaseline:88
**leaf** · `in 1` · `out 0`
calls: none
called by: [readBaseline](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-baseline-persistence-ts)

lostReferences:48
**entry** · `in 0` · `out 3`
calls: [isExact](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-baseline-converter-ts), [stillWritten](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-baseline-converter-ts), [targetOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-baseline-converter-ts)
called by: none

isEntry:79
**entry** · `in 0` · `out 1`
calls: [isChannel](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-baseline-converter-ts)
called by: none

CHANNELS:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EXACT_KINDS:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

STRINGS_CHANNEL:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

QUOTES:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

byEntry:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

targets:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

currentCandidates:61
**isolated** · `in 0` · `out 0`
calls: none
called by: none

site:65
**isolated** · `in 0` · `out 0`
calls: none
called by: none

target:66
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parsed:89
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 342 steps

### Syntax kinds

identifier 133

member_expression 46

property_identifier 46

arguments 31

call_expression 30

type_annotation 28

type_identifier 24

required_parameter 23

### Once only

program 1

lookup_type 1

new_expression 1

spread_element 1

object 1

false 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.d33d38b0bd7949e9ce0862f488d9a846f35cecc9ce2cf939435135ad06b132a0.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [converters](#folder-build-scripts-core-converters)

## browser.converter.ts

- Subject: browser
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 66

Blank lines 9

Bytes 3009

Definitions 20

Exported 11

Callable 7

Call edges 14

isolated flow 14

entry flow 2

leaf flow 2

relay flow 2

Findings no anomalies

locationOf:13
**leaf** · `in 2` · `out 0`
calls: none
called by: [consoleRecord](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-browser-converter-ts), [exceptionRecord](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-browser-converter-ts)

exceptionRecord:53
**relay** · `in 1` · `out 6`
calls: [locationOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-browser-converter-ts), [numberAt](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-selectors-base-selector-ts), [numberAt](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-selectors-base-selector-ts), [textAt](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-catalog-validator-ts), [textAt](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-catalog-validator-ts), [textAt](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-catalog-validator-ts)
called by: [eventRecord](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-browser-converter-ts)

consoleRecord:40
**relay** · `in 1` · `out 4`
calls: [locationOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-browser-converter-ts), [numberAt](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-selectors-base-selector-ts), [textAt](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-catalog-validator-ts), [textAt](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-catalog-validator-ts)
called by: [eventRecord](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-browser-converter-ts)

firstLine:9
**leaf** · `in 1` · `out 0`
calls: none
called by: [argText](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-browser-converter-ts)

argText:20
**entry** · `in 0` · `out 2`
calls: [firstLine](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-browser-converter-ts), [textAt](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-catalog-validator-ts)
called by: none

eventRecord:67
**entry** · `in 0` · `out 2`
calls: [consoleRecord](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-browser-converter-ts), [exceptionRecord](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-browser-converter-ts)
called by: none

CONSOLE_METHOD:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EXCEPTION_METHOD:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EVENT_METHODS:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ value }:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

firstCallFrame:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

trace:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[frame]: 36

**isolated** · `in 0` · `out 0`
calls: none
called by: none

args:42
**isolated** · `in 0` · `out 0`
calls: none
called by: none

thrown:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

described:55
**isolated** · `in 0` · `out 0`
calls: none
called by: none

frame:56
**isolated** · `in 0` · `out 0`
calls: none
called by: none

method:68
**isolated** · `in 0` · `out 0`
calls: none
called by: none

params:69
**isolated** · `in 0` · `out 0`
calls: none
called by: none

details:73
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 277 steps

### Syntax kinds

identifier 129

string 34

arguments 33

call_expression 32

binary_expression 31

null 29

string_fragment 28

lexical_declaration 21

### Once only

program 1

new_expression 1

subscript_expression 1

escape_sequence 1

template_string 1

object_pattern 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.c8cc364e43107282a64c4f8cb2e3df8727bedcde0f5244196750d428db41fe22.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [converters](#folder-build-scripts-core-converters)

## build.converter.ts

- Subject: build
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 67

Blank lines 6

Bytes 3232

Definitions 22

Exported 11

Callable 5

Call edges 2

isolated flow 20

entry flow 2

Findings no anomalies

readArtifact:35
**entry** · `in 0` · `out 1`
calls: [readDocument](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-adapters-document-adapter-ts)
called by: none

tabIdsOf:54
**entry** · `in 0` · `out 1`
calls: [tabsIn](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-site-converter-ts)
called by: none

MAIN_SELECTOR:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CANONICAL_SELECTOR:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MARKDOWN_ALTERNATE_SELECTOR:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

JSON_ALTERNATE_SELECTOR:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DESCRIPTION_SELECTOR:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ROBOTS_SELECTOR:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SCHEMA_SELECTOR:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LINK_SELECTOR:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LOC_OPEN:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LOC_CLOSE:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

artifactOf:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

locationsOf:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

found:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

cursor:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

start:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

end:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

id:56
**isolated** · `in 0` · `out 0`
calls: none
called by: none

buildRoutesOf:61
**isolated** · `in 0` · `out 0`
calls: none
called by: none

payload:66
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tabs:67
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 287 steps

### Syntax kinds

identifier 115

property_identifier 43

call_expression 34

arguments 34

member_expression 30

lexical_declaration 22

variable_declarator 22

string 18

### Once only

program 1

while_statement 1

if_statement 1

break_statement 1

assignment_expression 1

readonly_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.60cfaf8e61a9d9121d71aafb7a8232e74e036fec67a20c4442783bfc77051323.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [converters](#folder-build-scripts-core-converters)

## catalog.converter.ts

- Subject: catalog
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 129

Blank lines 9

Bytes 5351

Definitions 32

Exported 11

Callable 7

Call edges 4

isolated flow 29

entry flow 2

relay flow 1

Findings no anomalies

siteLeaf:116
**relay** · `in 1` · `out 1`
calls: [renderSiteIndex](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-index-formatter-ts)
called by: [closeCatalog](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-catalog-index-coordinator-ts)

siteBuildOf:99
**entry** · `in 0` · `out 2`
calls: [latestStamp](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-route-converter-ts), [localAddress](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts)
called by: none

groupNameOf:32
**entry** · `in 0` · `out 1`
calls: [untitledGroup](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-catalog-strings-ts)
called by: none

SITE_REF:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

IDS_REF:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

IDS_SHARD_PREFIX:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PART_REF_MARK:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REF_SEPARATOR:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ID_COLUMNS:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

groupOf:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

collection:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

name:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rowOf:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

IdsShard:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

groupShards:60
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parts:61
**isolated** · `in 0` · `out 0`
calls: none
called by: none

groupTitle:62
**isolated** · `in 0` · `out 0`
calls: none
called by: none

single:64
**isolated** · `in 0` · `out 0`
calls: none
called by: none

part:65
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ref:66
**isolated** · `in 0` · `out 0`
calls: none
called by: none

title:67
**isolated** · `in 0` · `out 0`
calls: none
called by: none

address:68
**isolated** · `in 0` · `out 0`
calls: none
called by: none

leaf:69
**isolated** · `in 0` · `out 0`
calls: none
called by: none

idsLeaves:78
**isolated** · `in 0` · `out 0`
calls: none
called by: none

grouped:79
**isolated** · `in 0` · `out 0`
calls: none
called by: none

shards:82
**isolated** · `in 0` · `out 0`
calls: none
called by: none

listed:83
**isolated** · `in 0` · `out 0`
calls: none
called by: none

kinds:84
**isolated** · `in 0` · `out 0`
calls: none
called by: none

head:104
**isolated** · `in 0` · `out 0`
calls: none
called by: none

stamp }:117
**isolated** · `in 0` · `out 0`
calls: none
called by: none

identity:118
**isolated** · `in 0` · `out 0`
calls: none
called by: none

data:126
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 532 steps

### Syntax kinds

identifier 214

property_identifier 96

member_expression 50

pair 43

arguments 39

call_expression 36

lexical_declaration 32

variable_declarator 32

### Once only

program 1

as_expression 1

interface_declaration 1

interface_body 1

array_pattern 1

rest_pattern 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.29b23b66eb48a2255b7a7278ebd621328fc41fb85834c6682dfa9e2e20dfb35b.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [converters](#folder-build-scripts-core-converters)

## catalog.grammar.converter.ts

- Subject: catalog
- Concern: converter
- Variant: grammar
- Layer: processing

### Stats

Files 1

Lines of code 187

Blank lines 12

Bytes 7334

Definitions 46

Exported 12

Callable 9

Call edges 4

isolated flow 40

entry flow 2

leaf flow 2

relay flow 2

Findings no anomalies

segmentsMatch:121
**relay** · `in 1` · `out 1`
calls: [segmentMatches](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-catalog-grammar-converter-ts)
called by: [matchesTemplate](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-catalog-grammar-converter-ts)

matchesTemplate:143
**relay** · `in 1` · `out 1`
calls: [segmentsMatch](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-catalog-grammar-converter-ts)
called by: [grammarRows](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-catalog-grammar-converter-ts)

segmentMatches:106
**leaf** · `in 1` · `out 0`
calls: none
called by: [segmentsMatch](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-catalog-grammar-converter-ts)

kindOrNull:165
**leaf** · `in 1` · `out 0`
calls: none
called by: [kindFindings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-catalog-grammar-validator-ts)

kindOfAddress:175
**entry** · `in 0` · `out 1`
calls: [unknownAddress](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-catalog-strings-ts)
called by: none

grammarRows:183
**entry** · `in 0` · `out 1`
calls: [matchesTemplate](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-catalog-grammar-converter-ts)
called by: none

PLACEHOLDER:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PLACEHOLDER_CLOSE:48
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SLASH:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAGE:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TAB:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

COLLECTION:52
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FIELD:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TREE:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SECTION:55
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ID:56
**isolated** · `in 0` · `out 0`
calls: none
called by: none

VALUE:57
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SLUG:58
**isolated** · `in 0` · `out 0`
calls: none
called by: none

KIND:59
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LETTER:60
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PART:61
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GROUP:62
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PART_KIND:63
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PARTS_KEEP_KIND:64
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TEXT_ADDRESS:66
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GRAMMAR:68
**isolated** · `in 0` · `out 0`
calls: none
called by: none

prefix:111
**isolated** · `in 0` · `out 0`
calls: none
called by: none

suffix:112
**isolated** · `in 0` · `out 0`
calls: none
called by: none

spans:116
**isolated** · `in 0` · `out 0`
calls: none
called by: none

open:117
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pattern:129
**isolated** · `in 0` · `out 0`
calls: none
called by: none

end:131
**isolated** · `in 0` · `out 0`
calls: none
called by: none

consumed:132
**isolated** · `in 0` · `out 0`
calls: none
called by: none

literalLength:147
**isolated** · `in 0` · `out 0`
calls: none
called by: none

length:148
**isolated** · `in 0` · `out 0`
calls: none
called by: none

inside:149
**isolated** · `in 0` · `out 0`
calls: none
called by: none

closestKind:157
**isolated** · `in 0` · `out 0`
calls: none
called by: none

matching:158
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ranked:159
**isolated** · `in 0` · `out 0`
calls: none
called by: none

last:166
**isolated** · `in 0` · `out 0`
calls: none
called by: none

base:167
**isolated** · `in 0` · `out 0`
calls: none
called by: none

kind:176
**isolated** · `in 0` · `out 0`
calls: none
called by: none

served:184
**isolated** · `in 0` · `out 0`
calls: none
called by: none

template:186
**isolated** · `in 0` · `out 0`
calls: none
called by: none

schema:187
**isolated** · `in 0` · `out 0`
calls: none
called by: none

described:188
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 776 steps

### Syntax kinds

identifier 333

property_identifier 147

pair 82

arguments 81

call_expression 78

member_expression 63

string 55

string_fragment 54

### Once only

program 1

generic_type 1

type_arguments 1

object_type 1

for_statement 1

true 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.f88b77c9f57fb3af32010aed60f065360430c130ae85f08eb511cfbfd62ac0c0.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [converters](#folder-build-scripts-core-converters)

## check.converter.ts

- Subject: check
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 95

Blank lines 10

Bytes 4468

Definitions 23

Exported 14

Callable 9

Call edges 12

isolated flow 15

leaf flow 4

relay flow 3

entry flow 1

Findings no anomalies

answerOf:24
**leaf** · `in 6` · `out 0`
calls: none
called by: [answersOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-check-converter-ts), [answersOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-check-converter-ts), [answersOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-check-converter-ts), [answersOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-check-converter-ts), [answersOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-check-converter-ts), [answersOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-check-converter-ts)

within:58
**leaf** · `in 2` · `out 0`
calls: none
called by: [entryOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-check-converter-ts), [entryOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-check-converter-ts)

resolutionOf:77
**relay** · `in 1` · `out 3`
calls: [coverageOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-check-converter-ts), [entryOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-check-converter-ts), [recordRefOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-check-converter-ts)
called by: [snapshotOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-converter-ts)

entryOf:57
**relay** · `in 1` · `out 2`
calls: [within](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-check-converter-ts), [within](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-check-converter-ts)
called by: [resolutionOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-check-converter-ts)

recordRefOf:15
**relay** · `in 1` · `out 1`
calls: [anchorOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-check-converter-ts)
called by: [resolutionOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-check-converter-ts)

anchorOf:16
**leaf** · `in 1` · `out 0`
calls: none
called by: [recordRefOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-check-converter-ts)

coverageOf:63
**leaf** · `in 1` · `out 0`
calls: none
called by: [resolutionOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-check-converter-ts)

answersOf:28
**entry** · `in 0` · `out 6`
calls: [answerOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-check-converter-ts), [answerOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-check-converter-ts), [answerOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-check-converter-ts), [answerOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-check-converter-ts), [answerOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-check-converter-ts), [answerOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-check-converter-ts)
called by: none

ANCHORED:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

untypedResolvers:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

isTyped:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

at:48
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CheckRefs:52
**isolated** · `in 0` · `out 0`
calls: none
called by: none

records:78
**isolated** · `in 0` · `out 0`
calls: none
called by: none

collections:79
**isolated** · `in 0` · `out 0`
calls: none
called by: none

untyped:80
**isolated** · `in 0` · `out 0`
calls: none
called by: none

refs:81
**isolated** · `in 0` · `out 0`
calls: none
called by: none

answers:88
**isolated** · `in 0` · `out 0`
calls: none
called by: none

slots:89
**isolated** · `in 0` · `out 0`
calls: none
called by: none

byRecord:90
**isolated** · `in 0` · `out 0`
calls: none
called by: none

view:92
**isolated** · `in 0` · `out 0`
calls: none
called by: none

key:93
**isolated** · `in 0` · `out 0`
calls: none
called by: none

slot:94
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 476 steps

### Syntax kinds

identifier 193

property_identifier 79

member_expression 53

arguments 49

call_expression 45

type_annotation 37

required_parameter 28

type_identifier 24

### Once only

program 1

if_statement 1

interface_declaration 1

interface_body 1

for_in_statement 1

assignment_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.5acaf9f1d0c6bacfda723be1ec41529326c50473a27ccf990e98cf3277328f6c.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [converters](#folder-build-scripts-core-converters)

## company.converter.ts

- Subject: company
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 50

Blank lines 4

Bytes 2138

Definitions 8

Exported 5

Callable 3

Call edges 16

isolated flow 5

entry flow 2

relay flow 1

Findings no anomalies

field:15
**relay** · `in 14` · `out 1`
calls: [nonStringValue](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-catalog-strings-ts)
called by: [contactOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-company-converter-ts), [contactOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-company-converter-ts), [contactOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-company-converter-ts), [contactOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-company-converter-ts), [contactOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-company-converter-ts), [contactOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-company-converter-ts), [contactOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-company-converter-ts), [contactOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-company-converter-ts), [contactOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-company-converter-ts), [contactOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-company-converter-ts), [contactOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-company-converter-ts), [contactOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-company-converter-ts), [contactOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-company-converter-ts), [contactOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-company-converter-ts)

contactOf:23
**entry** · `in 0` · `out 14`
calls: [field](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-company-converter-ts), [field](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-company-converter-ts), [field](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-company-converter-ts), [field](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-company-converter-ts), [field](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-company-converter-ts), [field](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-company-converter-ts), [field](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-company-converter-ts), [field](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-company-converter-ts), [field](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-company-converter-ts), [field](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-company-converter-ts), [field](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-company-converter-ts), [field](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-company-converter-ts), [field](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-company-converter-ts), [field](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-company-converter-ts)
called by: none

contactLeaf:43
**entry** · `in 0` · `out 1`
calls: [renderContact](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-company-formatter-ts)
called by: none

CONTACT_REF:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

value:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ company, links }:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

identity:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

data:52
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 165 steps

### Syntax kinds

identifier 75

string 24

string_fragment 24

pair 22

property_identifier 20

arguments 18

call_expression 17

import_specifier 11

### Once only

program 1

subscript_expression 1

if_statement 1

parenthesized_expression 1

binary_expression 1

unary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.db22132b7bbd4542a4a2f61a80d435b4222db4af77da90aa269a2f3161dafbe7.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [converters](#folder-build-scripts-core-converters)

## config.converter.ts

- Subject: config
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 54

Blank lines 5

Bytes 2157

Definitions 9

Exported 5

Callable 4

Call edges 4

isolated flow 5

entry flow 2

leaf flow 1

relay flow 1

Findings no anomalies

isPlain:5
**leaf** · `in 3` · `out 0`
calls: none
called by: [eslintScopes](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-config-converter-ts), [jsonSafe](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-config-converter-ts), [neutralized](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-config-converter-ts)

jsonSafe:13
**relay** · `in 1` · `out 1`
calls: [isPlain](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-config-converter-ts)
called by: [eslintScopes](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-config-converter-ts)

eslintScopes:33
**entry** · `in 0` · `out 2`
calls: [isPlain](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-config-converter-ts), [jsonSafe](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-config-converter-ts)
called by: none

neutralized:43
**entry** · `in 0` · `out 1`
calls: [isPlain](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-config-converter-ts)
called by: none

ESLINT_KEPT_FIELDS:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PLUGINS_FIELD:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

prototype:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

plugins:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

kept:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 229 steps

### Syntax kinds

identifier 105

call_expression 31

arguments 31

member_expression 23

property_identifier 23

binary_expression 17

predefined_type 15

required_parameter 15

### Once only

program 1

type_predicate_annotation 1

type_predicate 1

generic_type 1

type_identifier 1

type_arguments 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.6fbafd92ec744d1a5da4852e7229c672f9c5c97d9df3bf71fd9cafed46bcd85c.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [converters](#folder-build-scripts-core-converters)

## diagram.converter.ts

- Subject: diagram
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 40

Blank lines 4

Bytes 1693

Definitions 15

Exported 11

Callable 3

Call edges 1

isolated flow 14

entry flow 1

Findings no anomalies

themeVariables:24
**entry** · `in 0` · `out 1`
calls: [undeclaredToken](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-diagram-strings-ts)
called by: none

TOKEN_PREFIX:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DECLARATION_END:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ASSIGN:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SVG_OPEN:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tokenValues:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

values:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

line:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

assign:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

variables:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

value:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

withWalk:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

order:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

at:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

end:42
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 167 steps

### Syntax kinds

identifier 73

property_identifier 20

member_expression 19

arguments 18

call_expression 16

lexical_declaration 15

variable_declarator 15

predefined_type 13

### Once only

program 1

escape_sequence 1

continue_statement 1

object 1

pair 1

array_pattern 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.13730c0660d24007d63ee40eca7c67b1c4647d5cdaf24a201d843f560be77d30.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [converters](#folder-build-scripts-core-converters)

## document.converter.ts

- Subject: document
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 55

Blank lines 6

Bytes 2091

Definitions 11

Exported 6

Callable 5

Call edges 3

isolated flow 7

leaf flow 2

entry flow 1

relay flow 1

Findings no anomalies

documentOf:35
**relay** · `in 1` · `out 1`
calls: [headingCount](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-document-converter-ts)
called by: [documentsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-document-converter-ts)

headingCount:25
**leaf** · `in 1` · `out 0`
calls: none
called by: [documentOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-document-converter-ts)

filesOf:31
**leaf** · `in 1` · `out 0`
calls: none
called by: [documentsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-document-converter-ts)

documentsOf:51
**entry** · `in 0` · `out 2`
calls: [documentOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-document-converter-ts), [filesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-document-converter-ts)
called by: none

DOCUMENT_SUFFIX:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HEADING_MARK:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

isDocument:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lines:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

mask:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

meta:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

findings:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 231 steps

### Syntax kinds

identifier 95

property_identifier 40

member_expression 32

arguments 23

call_expression 22

import_specifier 15

type_annotation 14

required_parameter 12

### Once only

program 1

unary_expression 1

subscript_expression 1

lookup_type 1

literal_type 1

object 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.9ff712a24c68e6787b2904093793b2d346ef0852b42280bada95cd7814c42dd2.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [converters](#folder-build-scripts-core-converters)

## figure.converter.ts

- Subject: figure
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 32

Blank lines 3

Bytes 1518

Definitions 9

Exported 6

Callable 3

Call edges 1

isolated flow 7

entry flow 1

leaf flow 1

Findings no anomalies

chartView:8
**leaf** · `in 1` · `out 0`
calls: none
called by: [chartsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-figure-converter-ts)

chartsOf:21
**entry** · `in 0` · `out 1`
calls: [chartView](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-figure-converter-ts)
called by: none

EXCLUDED_CHARTS:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parts:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

context:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

scoped:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

member:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

relabel:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rendered:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 164 steps

### Syntax kinds

identifier 65

property_identifier 25

member_expression 19

arguments 15

call_expression 14

type_annotation 13

required_parameter 11

lexical_declaration 9

### Once only

program 1

new_expression 1

function_type 1

number 1

export_statement 1

array_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.5cb7b91019ba3aa3419b54238b4a9adc39b4f65c47a38531e311c33cd02e5ef1.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [converters](#folder-build-scripts-core-converters)

## filter.converter.ts

- Subject: filter
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 50

Blank lines 3

Bytes 2206

Definitions 8

Exported 7

Callable 3

Call edges 3

isolated flow 5

entry flow 2

leaf flow 1

Findings no anomalies

distinct:8
**leaf** · `in 2` · `out 0`
calls: none
called by: [facetGroups](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-filter-converter-ts), [kindFacetGroups](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-filter-converter-ts)

facetGroups:34
**entry** · `in 0` · `out 2`
calls: [sharedSlug](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-catalog-strings-ts), [distinct](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-filter-converter-ts)
called by: none

kindFacetGroups:12
**entry** · `in 0` · `out 1`
calls: [distinct](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-filter-converter-ts)
called by: none

declared:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

byKind:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

seen:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

slug:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

held:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 216 steps

### Syntax kinds

identifier 86

property_identifier 36

arguments 31

member_expression 29

call_expression 26

required_parameter 11

formal_parameters 10

statement_block 9

### Once only

program 1

for_in_statement 1

ternary_expression 1

undefined 1

throw_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.2245520b07df23d492d3a5e7a60f883e3a4cd8e9ff44b9b4680ab07b523f438f.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [converters](#folder-build-scripts-core-converters)

## folder.converter.ts

- Subject: folder
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 39

Blank lines 2

Bytes 1831

Definitions 6

Exported 5

Callable 3

Call edges 3

isolated flow 2

leaf flow 2

entry flow 1

relay flow 1

Findings no anomalies

linkTo:6
**leaf** · `in 2` · `out 0`
calls: none
called by: [visit](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-folder-converter-ts), [visit](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-folder-converter-ts)

visit:16
**relay** · `in 1` · `out 2`
calls: [linkTo](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-folder-converter-ts), [linkTo](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-folder-converter-ts)
called by: [folderRelations](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-folder-converter-ts)

self:17
**leaf** · `in 1` · `out 0`
calls: none
called by: [kindOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-index-converter-ts)

folderRelations:10
**entry** · `in 0` · `out 1`
calls: [visit](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-folder-converter-ts)
called by: none

relations:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

files:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 184 steps

### Syntax kinds

identifier 75

property_identifier 34

member_expression 30

arguments 19

call_expression 18

type_identifier 11

required_parameter 10

type_annotation 10

### Once only

program 1

export_statement 1

generic_type 1

new_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.337489eb90ac1d7b5667c64c1a15fb6c9748b2244933eec9a9509772d4e49bde.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [converters](#folder-build-scripts-core-converters)

## grammar.converter.ts

- Subject: grammar
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 99

Blank lines 7

Bytes 4285

Definitions 11

Exported 1

Callable 8

Call edges 15

relay flow 6

isolated flow 3

leaf flow 2

Findings no anomalies

groundsOf:25
**leaf** · `in 3` · `out 0`
calls: none
called by: [documentTypesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-grammar-converter-ts), [groupsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-grammar-converter-ts), [roleView](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-grammar-converter-ts)

groupKeys:16
**leaf** · `in 2` · `out 0`
calls: none
called by: [categoriesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-grammar-converter-ts), [groupsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-grammar-converter-ts)

categoriesOf:29
**relay** · `in 1` · `out 4`
calls: [groupKeys](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-grammar-converter-ts), [roleView](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-grammar-converter-ts), [distinctsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-view-converter-ts), [pagAnchor](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-ontology-resolver-ts)
called by: [grammarOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-grammar-converter-ts)

grammarOf:99
**relay** · `in 1` · `out 4`
calls: [categoriesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-grammar-converter-ts), [documentTypesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-grammar-converter-ts), [groupsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-grammar-converter-ts), [templatesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-grammar-converter-ts)
called by: [snapshotOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-converter-ts)

groupsOf:50
**relay** · `in 1` · `out 3`
calls: [groundsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-grammar-converter-ts), [groupKeys](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-grammar-converter-ts), [pagAnchor](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-ontology-resolver-ts)
called by: [grammarOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-grammar-converter-ts)

documentTypesOf:62
**relay** · `in 1` · `out 2`
calls: [groundsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-grammar-converter-ts), [pagAnchor](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-ontology-resolver-ts)
called by: [grammarOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-grammar-converter-ts)

roleView:33
**relay** · `in 1` · `out 1`
calls: [groundsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-grammar-converter-ts)
called by: [categoriesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-grammar-converter-ts)

templatesOf:80
**relay** · `in 1` · `out 1`
calls: [pagAnchor](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-ontology-resolver-ts)
called by: [grammarOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-grammar-converter-ts)

groups:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

key:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

further]:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 411 steps

### Syntax kinds

identifier 155

property_identifier 101

member_expression 64

arguments 37

pair 37

call_expression 36

required_parameter 25

type_annotation 23

### Once only

program 1

type_parameters 1

type_parameter 1

function_type 1

tuple_type 1

new_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.84c9c63b421de7a8f77bddb865a1de60f89117775af0eb12877a1fd255116672.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [converters](#folder-build-scripts-core-converters)

## grammar.reference.converter.ts

- Subject: grammar
- Concern: converter
- Variant: reference
- Layer: processing

### Stats

Files 1

Lines of code 51

Blank lines 2

Bytes 2153

Definitions 3

Exported 2

Callable 2

Call edges 0

isolated flow 2

leaf flow 1

Findings no anomalies

pagReferencesOf:24
**leaf** · `in 1` · `out 0`
calls: none
called by: [referencesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reference-converter-ts)

recordOf:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

entries:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 173 steps

### Syntax kinds

identifier 67

property_identifier 40

member_expression 35

call_expression 16

arguments 16

required_parameter 12

type_annotation 12

formal_parameters 9

### Once only

program 1

union_type 1

literal_type 1

readonly_type 1

ternary_expression 1

binary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.d8d311fc823899144f15a933d11a349739c7a06613571a7680f2ba0717d79383.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [converters](#folder-build-scripts-core-converters)

## graph.code.converter.ts

- Subject: graph
- Concern: converter
- Variant: code
- Layer: processing

### Stats

Files 1

Lines of code 95

Blank lines 6

Bytes 3748

Definitions 23

Exported 16

Callable 5

Call edges 4

isolated flow 19

entry flow 2

leaf flow 2

Findings no anomalies

numbersIn:11
**leaf** · `in 1` · `out 0`
calls: none
called by: [buildCatalog](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-catalog-coordinator-ts)

citationOf:93
**leaf** · `in 1` · `out 0`
calls: none
called by: [siteNodes](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-graph-site-converter-ts)

tabOrder:40
**entry** · `in 0` · `out 3`
calls: [chunkCode](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-learning-converter-ts), [chunkCode](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-learning-converter-ts), [chunkCode](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-learning-converter-ts)
called by: none

siteCodes:71
**entry** · `in 0` · `out 1`
calls: [chunkCode](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-learning-converter-ts)
called by: none

PAGE_LETTERS:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

graph:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

nodes:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sectionNumbers:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

onRoute:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

numbers:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

position:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tabOf:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

codes:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tab:48
**isolated** · `in 0` · `out 0`
calls: none
called by: none

taken:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

next:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

unrouted:55
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tabs:76
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pageOfTab:77
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ordered:81
**isolated** · `in 0` · `out 0`
calls: none
called by: none

page:84
**isolated** · `in 0` · `out 0`
calls: none
called by: none

number:98
**isolated** · `in 0` · `out 0`
calls: none
called by: none

code:99
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 406 steps

### Syntax kinds

identifier 170

property_identifier 58

member_expression 57

arguments 46

call_expression 36

lexical_declaration 24

variable_declarator 24

required_parameter 24

### Once only

program 1

while_statement 1

object 1

pair 1

shorthand_property_identifier 1

union_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.6914cf998d41ddbe221104b9d976613b48ee1c9bdab5eb6f92c4c4ddf806615e.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [converters](#folder-build-scripts-core-converters)

## graph.concept.converter.ts

- Subject: graph
- Concern: converter
- Variant: concept
- Layer: processing

### Stats

Files 1

Lines of code 19

Blank lines 1

Bytes 691

Definitions 3

Exported 3

Callable 1

Call edges 0

isolated flow 3

Findings no anomalies

conceptEdges:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

home:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

from:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 62 steps

### Syntax kinds

identifier 21

property_identifier 9

member_expression 8

required_parameter 5

type_annotation 4

statement_block 4

return_statement 4

call_expression 4

### Once only

program 1

export_statement 1

function_expression 1

predefined_type 1

if_statement 1

parenthesized_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.ad24f46b3429a589086beafd11c7da1ab3787a808d922062a046a4e2afd42f96.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [converters](#folder-build-scripts-core-converters)

## graph.concern.converter.ts

- Subject: graph
- Concern: converter
- Variant: concern
- Layer: processing

### Stats

Files 1

Lines of code 49

Blank lines 6

Bytes 2409

Definitions 10

Exported 3

Callable 6

Call edges 2

isolated flow 7

entry flow 2

leaf flow 1

Findings no anomalies

edgesOf:31
**leaf** · `in 2` · `out 0`
calls: none
called by: [concernEdges](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-graph-concern-converter-ts), [concernLayerEdges](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-graph-concern-converter-ts)

concernEdges:44
**entry** · `in 0` · `out 1`
calls: [edgesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-graph-concern-converter-ts)
called by: none

concernLayerEdges:48
**entry** · `in 0` · `out 1`
calls: [edgesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-graph-concern-converter-ts)
called by: none

concernScopeOf:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

filesOf:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

termsByTag:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tag:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

byTag:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

term:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

to:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 252 steps

### Syntax kinds

identifier 97

property_identifier 39

member_expression 34

required_parameter 21

type_annotation 19

arguments 18

type_identifier 16

call_expression 16

### Once only

program 1

generic_type 1

type_arguments 1

as_expression 1

function_type 1

union_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.1b398386767d8d219a01079a9738d24f567f6798559de6c87cc4c5f8368f5672.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [converters](#folder-build-scripts-core-converters)

## graph.converter.ts

- Subject: graph
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 127

Blank lines 9

Bytes 5922

Definitions 29

Exported 26

Callable 10

Call edges 9

isolated flow 21

leaf flow 5

entry flow 3

Findings no anomalies

indexKey:60
**leaf** · `in 4` · `out 0`
calls: none
called by: [edgeIndexOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-graph-converter-ts), [edgeIndexOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-graph-converter-ts), [edgeIndexOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-graph-converter-ts), [edgeIndexOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-graph-converter-ts)

add:68
**leaf** · `in 2` · `out 0`
calls: none
called by: [edgeIndexOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-graph-converter-ts), [edgeIndexOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-graph-converter-ts)

edgeKey:103
**leaf** · `in 1` · `out 0`
calls: none
called by: [mergeGraphs](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-graph-converter-ts)

isDuplicate:107
**leaf** · `in 1` · `out 0`
calls: none
called by: [mergeGraphs](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-graph-converter-ts)

danglingEdges:133
**leaf** · `in 1` · `out 0`
calls: none
called by: [buildGraph](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-graph-coordinator-ts)

edgeIndexOf:64
**entry** · `in 0` · `out 6`
calls: [add](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-graph-converter-ts), [add](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-graph-converter-ts), [indexKey](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-graph-converter-ts), [indexKey](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-graph-converter-ts), [indexKey](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-graph-converter-ts), [indexKey](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-graph-converter-ts)
called by: none

mergeGraphs:111
**entry** · `in 0` · `out 2`
calls: [edgeKey](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-graph-converter-ts), [isDuplicate](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-graph-converter-ts)
called by: none

inboundRelations:8
**entry** · `in 0` · `out 1`
calls: [noReverse](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-catalog-strings-ts)
called by: none

reverses:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

inbound:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

reverse:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

outboundRelations:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

outbound:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

byRelation:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

targets:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

titles:65
**isolated** · `in 0` · `out 0`
calls: none
called by: none

outgoing:66
**isolated** · `in 0` · `out 0`
calls: none
called by: none

incoming:67
**isolated** · `in 0` · `out 0`
calls: none
called by: none

groundingSources:81
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sharingHref:86
**isolated** · `in 0` · `out 0`
calls: none
called by: none

href:93
**isolated** · `in 0` · `out 0`
calls: none
called by: none

aliases:94
**isolated** · `in 0` · `out 0`
calls: none
called by: none

held:95
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sources:96
**isolated** · `in 0` · `out 0`
calls: none
called by: none

nodes:112
**isolated** · `in 0` · `out 0`
calls: none
called by: none

edges:113
**isolated** · `in 0` · `out 0`
calls: none
called by: none

duplicates:114
**isolated** · `in 0` · `out 0`
calls: none
called by: none

first:117
**isolated** · `in 0` · `out 0`
calls: none
called by: none

refs:134
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 701 steps

### Syntax kinds

identifier 282

property_identifier 123

member_expression 113

arguments 84

call_expression 64

required_parameter 41

predefined_type 38

lexical_declaration 33

### Once only

program 1

throw_statement 1

union_type 1

literal_type 1

ternary_expression 1

parenthesized_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.80a05e6475409fddd3c8f92f57eead72193b956d036e8545af6b59accf5910cb.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [converters](#folder-build-scripts-core-converters)

## graph.link.converter.ts

- Subject: graph
- Concern: converter
- Variant: link
- Layer: processing

### Stats

Files 1

Lines of code 50

Blank lines 5

Bytes 2656

Definitions 10

Exported 8

Callable 4

Call edges 2

isolated flow 7

entry flow 2

leaf flow 1

Findings no anomalies

refsOf:13
**leaf** · `in 1` · `out 0`
calls: none
called by: [linkEdges](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-graph-link-converter-ts)

linkEdges:17
**entry** · `in 0` · `out 1`
calls: [refsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-graph-link-converter-ts)
called by: none

evidenceEdges:23
**entry** · `in 0` · `out 1`
calls: [unresolvedEvidence](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-graph-strings-ts)
called by: none

FACE_MARK:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ outgoing }:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

to:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

routeEdges:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pathOf:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

relation:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

required:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 258 steps

### Syntax kinds

identifier 90

property_identifier 40

member_expression 30

arguments 23

call_expression 21

required_parameter 19

formal_parameters 17

string 14

### Once only

program 1

object_type 1

property_signature 1

spread_element 1

array_pattern 1

function_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.af283d013127b056cc847aa80c7908510a4155f3f6f6086035dc995a351fd383.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [converters](#folder-build-scripts-core-converters)

## graph.ontology.converter.ts

- Subject: graph
- Concern: converter
- Variant: ontology
- Layer: processing

### Stats

Files 1

Lines of code 159

Blank lines 16

Bytes 6738

Definitions 27

Exported 5

Callable 10

Call edges 14

isolated flow 19

leaf flow 5

entry flow 2

relay flow 1

Findings no anomalies

rulingOf:39
**leaf** · `in 3` · `out 0`
calls: none
called by: [overrideFor](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-graph-ontology-converter-ts), [ruleFor](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-graph-ontology-converter-ts), [ruleFor](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-graph-ontology-converter-ts)

tally:95
**leaf** · `in 3` · `out 0`
calls: none
called by: [ontologyGraph](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-graph-ontology-converter-ts), [ontologyGraph](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-graph-ontology-converter-ts), [ontologyGraph](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-graph-ontology-converter-ts)

uniqueBy:100
**leaf** · `in 3` · `out 0`
calls: none
called by: [ontologyGraph](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-graph-ontology-converter-ts), [ontologyGraph](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-graph-ontology-converter-ts), [ontologyGraph](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-graph-ontology-converter-ts)

named:121
**leaf** · `in 2` · `out 0`
calls: none
called by: [ontologyGraph](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-graph-ontology-converter-ts), [ontologyGraph](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-graph-ontology-converter-ts)

overrideFor:43
**relay** · `in 1` · `out 1`
calls: [rulingOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-graph-ontology-converter-ts)
called by: [ruleFor](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-graph-ontology-converter-ts)

edgeOf:88
**leaf** · `in 1` · `out 0`
calls: none
called by: [ontologyGraph](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-graph-ontology-converter-ts)

ontologyGraph:104
**entry** · `in 0` · `out 10`
calls: [edgeOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-graph-ontology-converter-ts), [named](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-graph-ontology-converter-ts), [named](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-graph-ontology-converter-ts), [tally](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-graph-ontology-converter-ts), [tally](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-graph-ontology-converter-ts), [tally](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-graph-ontology-converter-ts), [uniqueBy](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-graph-ontology-converter-ts), [uniqueBy](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-graph-ontology-converter-ts), [uniqueBy](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-graph-ontology-converter-ts), [graphNode](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-factories-graph-factory-ts)
called by: none

ruleFor:48
**entry** · `in 0` · `out 3`
calls: [overrideFor](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-graph-ontology-converter-ts), [rulingOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-graph-ontology-converter-ts), [rulingOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-graph-ontology-converter-ts)
called by: none

Source:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FieldOutcome:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Ruling:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

UNDECLARED:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

AMBIGUOUS:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TargetOutcome:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Ruled:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Rules:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

declared:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

override:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

reversed:58
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ruledFields:65
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ruling:71
**isolated** · `in 0` · `out 0`
calls: none
called by: none

targetOutcome:81
**isolated** · `in 0` · `out 0`
calls: none
called by: none

forward:89
**isolated** · `in 0` · `out 0`
calls: none
called by: none

counts:96
**isolated** · `in 0` · `out 0`
calls: none
called by: none

records:109
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fields:112
**isolated** · `in 0` · `out 0`
calls: none
called by: none

targets:118
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 632 steps

### Syntax kinds

identifier 200

property_identifier 152

member_expression 100

type_annotation 45

arguments 45

call_expression 44

string_fragment 43

type_identifier 43

### Once only

program 1

undefined 1

false 1

subscript_expression 1

type_parameters 1

type_parameter 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.def21e8e6053adb74284e43e68969fc9b7377b7298af410b80edb0b5d43b4bbf.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [converters](#folder-build-scripts-core-converters)

## graph.segment.converter.ts

- Subject: graph
- Concern: converter
- Variant: segment
- Layer: processing

### Stats

Files 1

Lines of code 51

Blank lines 3

Bytes 2422

Definitions 15

Exported 13

Callable 4

Call edges 4

isolated flow 12

entry flow 1

leaf flow 1

relay flow 1

Findings no anomalies

add:18
**relay** · `in 3` · `out 1`
calls: [targetOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-graph-segment-converter-ts)
called by: [chunksOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-graph-segment-converter-ts), [chunksOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-graph-segment-converter-ts), [chunksOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-graph-segment-converter-ts)

targetOf:4
**leaf** · `in 1` · `out 0`
calls: none
called by: [add](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-graph-segment-converter-ts)

chunksOf:14
**entry** · `in 0` · `out 3`
calls: [add](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-graph-segment-converter-ts), [add](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-graph-segment-converter-ts), [add](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-graph-segment-converter-ts)
called by: none

containersOf:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

nodes:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

containers:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

relations:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

target:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

held:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

reverse:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

container:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

chunks:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

node:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

key:42
**isolated** · `in 0` · `out 0`
calls: none
called by: none

chunk:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 295 steps

### Syntax kinds

identifier 123

property_identifier 55

member_expression 48

arguments 30

call_expression 25

lexical_declaration 15

variable_declarator 15

required_parameter 14

### Once only

program 1

as_expression 1

export_statement 1

optional_chain 1

assignment_expression 1

subscript_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.cfde3279748dd552f158ef2b5eb27f2eb6cd8493cf0ef44b8a231dc4789bb04e.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [converters](#folder-build-scripts-core-converters)

## graph.site.converter.ts

- Subject: graph
- Concern: converter
- Variant: site
- Layer: processing

### Stats

Files 1

Lines of code 121

Blank lines 8

Bytes 4659

Definitions 28

Exported 17

Callable 7

Call edges 2

isolated flow 25

entry flow 2

leaf flow 1

Findings no anomalies

captionsOf:38
**leaf** · `in 1` · `out 0`
calls: none
called by: [partGraph](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-graph-site-converter-ts)

siteNodes:81
**entry** · `in 0` · `out 1`
calls: [citationOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-graph-code-converter-ts)
called by: none

partGraph:99
**entry** · `in 0` · `out 1`
calls: [captionsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-graph-site-converter-ts)
called by: none

PART_PREFIX:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PART_MARK:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NUMBER_MARK:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

KIND_KEY:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CAPTION_KEY:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

listOf:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

held:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

captionOf:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

kind:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tag:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

blocks:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

caption:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

refOf:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

routeGraph:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pages:59
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tabs:71
**isolated** · `in 0` · `out 0`
calls: none
called by: none

page:72
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sections:77
**isolated** · `in 0` · `out 0`
calls: none
called by: none

nodes:105
**isolated** · `in 0` · `out 0`
calls: none
called by: none

edges:106
**isolated** · `in 0` · `out 0`
calls: none
called by: none

section:108
**isolated** · `in 0` · `out 0`
calls: none
called by: none

number:109
**isolated** · `in 0` · `out 0`
calls: none
called by: none

citation:110
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ordinal:112
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ref:113
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 477 steps

### Syntax kinds

identifier 195

property_identifier 91

member_expression 55

pair 36

arguments 34

call_expression 33

lexical_declaration 29

variable_declarator 29

### Once only

program 1

union_type 1

literal_type 1

if_statement 1

new_expression 1

undefined 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.26ce39ae8f808d6289b67c8b99a763c40a5fc9523cf3317e1a993e94dc9524b5.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [converters](#folder-build-scripts-core-converters)

## graph.source.converter.ts

- Subject: graph
- Concern: converter
- Variant: source
- Layer: processing

### Stats

Files 1

Lines of code 71

Blank lines 5

Bytes 3105

Definitions 16

Exported 2

Callable 3

Call edges 2

isolated flow 14

entry flow 2

Findings no anomalies

fileGraph:19
**entry** · `in 0` · `out 1`
calls: [graphNode](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-factories-graph-factory-ts)
called by: none

folderGraph:43
**entry** · `in 0` · `out 1`
calls: [graphNode](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-factories-graph-factory-ts)
called by: none

FOLDER_KIND:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FILE_KIND:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DEFINITION_KIND:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SOURCE_LAYER:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Scope:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ ids, layer, vocabulary }:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fileRef:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

definitions:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

calls:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ref:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

files:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

children:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sourceGraph:67
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parts:72
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 343 steps

### Syntax kinds

identifier 128

property_identifier 87

member_expression 61

call_expression 27

arguments 27

pair 23

required_parameter 22

formal_parameters 17

### Once only

program 1

interface_declaration 1

interface_body 1

lookup_type 1

literal_type 1

predefined_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.a37a7dd2b9cf552cf9dc31e3a195345f12cc77ee7eb13b9ae8a4d69655bed08a.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [converters](#folder-build-scripts-core-converters)

## identifier.converter.ts

- Subject: identifier
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 140

Blank lines 9

Bytes 5438

Definitions 35

Exported 20

Callable 9

Call edges 2

isolated flow 33

entry flow 1

leaf flow 1

Findings no anomalies

rankOf:57
**leaf** · `in 2` · `out 0`
calls: none
called by: [resolveTable](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-identifier-converter-ts), [resolveTable](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-identifier-converter-ts)

resolveTable:66
**entry** · `in 0` · `out 2`
calls: [rankOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-identifier-converter-ts), [rankOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-identifier-converter-ts)
called by: none

RESOLVE_KIND:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SLUGS_PREFIX:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PATH_SEPARATOR:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SPACE:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ACRONYM_OPEN:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ACRONYM_CLOSE:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

baseName:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

withoutArticle:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

space:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

acronymOf:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

open:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

close:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

identityPhrases:42
**isolated** · `in 0` · `out 0`
calls: none
called by: none

id:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ title }:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

own:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

definitionPhrases:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

collection:58
**isolated** · `in 0` · `out 0`
calls: none
called by: none

first:59
**isolated** · `in 0` · `out 0`
calls: none
called by: none

table:67
**isolated** · `in 0` · `out 0`
calls: none
called by: none

slug:69
**isolated** · `in 0` · `out 0`
calls: none
called by: none

held:73
**isolated** · `in 0` · `out 0`
calls: none
called by: none

resolveLeaves:86
**isolated** · `in 0` · `out 0`
calls: none
called by: none

answer:90
**isolated** · `in 0` · `out 0`
calls: none
called by: none

identity:91
**isolated** · `in 0` · `out 0`
calls: none
called by: none

leaves:98
**isolated** · `in 0` · `out 0`
calls: none
called by: none

address:99
**isolated** · `in 0` · `out 0`
calls: none
called by: none

prefixes:113
**isolated** · `in 0` · `out 0`
calls: none
called by: none

shards:114
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ref:115
**isolated** · `in 0` · `out 0`
calls: none
called by: none

title:116
**isolated** · `in 0` · `out 0`
calls: none
called by: none

map:117
**isolated** · `in 0` · `out 0`
calls: none
called by: none

head:124
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 535 steps

### Syntax kinds

identifier 210

property_identifier 95

member_expression 56

arguments 54

call_expression 52

pair 39

lexical_declaration 35

variable_declarator 35

### Once only

program 1

union_type 1

literal_type 1

for_in_statement 1

continue_statement 1

expression_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.e0b1c650078470861635f1291eb9beedf6e8ae35cc6ea7d77224830dd439b4a1.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [converters](#folder-build-scripts-core-converters)

## index.converter.ts

- Subject: index
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 89

Blank lines 6

Bytes 4286

Definitions 20

Exported 10

Callable 5

Call edges 8

isolated flow 17

relay flow 2

entry flow 1

Findings no anomalies

indexLeaves:75
**relay** · `in 6` · `out 4`
calls: [emptyIndex](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-catalog-strings-ts), [partLeaves](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-index-converter-ts), [renderIndex](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-index-formatter-ts), [serialize](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-stores-catalog-store-ts)
called by: [addIndexes](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-catalog-index-coordinator-ts), [addIndexes](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-catalog-index-coordinator-ts), [addIndexes](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-catalog-index-coordinator-ts), [addIndexes](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-catalog-index-coordinator-ts), [addIndexes](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-catalog-index-coordinator-ts), [addIndexes](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-catalog-index-coordinator-ts)

partLeaves:48
**relay** · `in 1` · `out 1`
calls: [renderIndex](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-index-formatter-ts)
called by: [indexLeaves](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-index-converter-ts)

indexPlansOf:20
**entry** · `in 0` · `out 3`
calls: [facetIndexPlans](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-index-filter-converter-ts), [levelIndexPlans](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-index-filter-converter-ts), [tabIndexPlans](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-index-page-converter-ts)
called by: none

PART_REF_MARK:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

collectionRefs:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

collections:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pages:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

source:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

facetLevels:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

entriesOf:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

entry:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parts:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

leaves:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

part:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

title:52
**isolated** · `in 0` · `out 0`
calls: none
called by: none

identity:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

summaries:64
**isolated** · `in 0` · `out 0`
calls: none
called by: none

listed:81
**isolated** · `in 0` · `out 0`
calls: none
called by: none

data:85
**isolated** · `in 0` · `out 0`
calls: none
called by: none

isIndexHead:93
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 437 steps

### Syntax kinds

identifier 176

property_identifier 93

member_expression 63

arguments 32

call_expression 30

pair 30

import_specifier 25

lexical_declaration 22

### Once only

program 1

array_pattern 1

undefined 1

unary_expression 1

throw_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.2d068edbff91a76c7d609d58f0a14d19a25f953e488e5b1c0ebeb7523cb1467d.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [converters](#folder-build-scripts-core-converters)

## index.filter.converter.ts

- Subject: index
- Concern: converter
- Variant: filter
- Layer: processing

### Stats

Files 1

Lines of code 127

Blank lines 8

Bytes 5372

Definitions 22

Exported 14

Callable 7

Call edges 11

isolated flow 17

leaf flow 2

relay flow 2

entry flow 1

Findings no anomalies

levelPlan:100
**leaf** · `in 4` · `out 0`
calls: none
called by: [levelIndexPlans](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-index-filter-converter-ts), [levelIndexPlans](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-index-filter-converter-ts), [levelIndexPlans](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-index-filter-converter-ts), [levelIndexPlans](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-index-filter-converter-ts)

levelIndexPlans:111
**relay** · `in 1` · `out 8`
calls: [levelPlan](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-index-filter-converter-ts), [levelPlan](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-index-filter-converter-ts), [levelPlan](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-index-filter-converter-ts), [levelPlan](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-index-filter-converter-ts), [facetsIndex](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts), [pagesIndex](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts), [recordsIndex](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts), [sourcesIndex](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts)
called by: [indexPlansOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-index-converter-ts)

collectionTitle:38
**relay** · `in 1` · `out 1`
calls: [untitledCollection](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-catalog-strings-ts)
called by: [facetIdentity](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-index-filter-converter-ts)

facetIndexPlans:57
**leaf** · `in 1` · `out 0`
calls: none
called by: [indexPlansOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-index-converter-ts)

facetIdentity:46
**entry** · `in 0` · `out 2`
calls: [collectionTitle](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-index-filter-converter-ts), [facetLeaf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts)
called by: none

SLASH:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RECORDS_PATH:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FACETS_PATH:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SOURCE_PATH:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAGES_PATH:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

collectionIndexPlans:71
**isolated** · `in 0` · `out 0`
calls: none
called by: none

facets:77
**isolated** · `in 0` · `out 0`
calls: none
called by: none

identity:106
**isolated** · `in 0` · `out 0`
calls: none
called by: none

data:107
**isolated** · `in 0` · `out 0`
calls: none
called by: none

facetLevelPlans:120
**isolated** · `in 0` · `out 0`
calls: none
called by: none

byCollection:121
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fields:122
**isolated** · `in 0` · `out 0`
calls: none
called by: none

collections:123
**isolated** · `in 0` · `out 0`
calls: none
called by: none

title:124
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fieldPlans:125
**isolated** · `in 0` · `out 0`
calls: none
called by: none

plan:127
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ref:131
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 525 steps

### Syntax kinds

identifier 217

property_identifier 89

member_expression 58

arguments 49

call_expression 48

pair 31

import_specifier 28

lexical_declaration 28

### Once only

program 1

if_statement 1

undefined 1

throw_statement 1

new_expression 1

generic_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.84a0d6e069e42f7eb35caec0df315756b304b1b108b1c2a370bd673bc31a5fea.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [converters](#folder-build-scripts-core-converters)

## index.page.converter.ts

- Subject: index
- Concern: converter
- Variant: page
- Layer: processing

### Stats

Files 1

Lines of code 87

Blank lines 8

Bytes 3725

Definitions 14

Exported 7

Callable 7

Call edges 9

isolated flow 8

entry flow 3

leaf flow 2

relay flow 1

Findings no anomalies

pageRef:17
**leaf** · `in 2` · `out 0`
calls: none
called by: [pageRefsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-index-page-converter-ts), [pageRefsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-index-page-converter-ts)

sectionRefs:21
**leaf** · `in 2` · `out 0`
calls: none
called by: [pageRefsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-index-page-converter-ts), [tabIndexPlans](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-index-page-converter-ts)

tabIndexPlans:29
**relay** · `in 1` · `out 2`
calls: [sectionRefs](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-index-page-converter-ts), [tabsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-section-converter-ts)
called by: [indexPlansOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-index-converter-ts)

pageRefsOf:59
**entry** · `in 0` · `out 4`
calls: [pageRef](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-index-page-converter-ts), [pageRef](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-index-page-converter-ts), [sectionRefs](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-index-page-converter-ts), [tabsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-section-converter-ts)
called by: none

alternateOf:13
**entry** · `in 0` · `out 2`
calls: [jsonPath](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-route-resolver-ts), [markdownPathOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-route-resolver-ts)
called by: none

isTabbed:25
**entry** · `in 0` · `out 1`
calls: [tabsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-section-converter-ts)
called by: none

SLASH:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TITLE_JOINER:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

route:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pageIndexPlans:71
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tabbed:76
**isolated** · `in 0` · `out 0`
calls: none
called by: none

identity:77
**isolated** · `in 0` · `out 0`
calls: none
called by: none

refs:85
**isolated** · `in 0` · `out 0`
calls: none
called by: none

data:86
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 391 steps

### Syntax kinds

identifier 158

property_identifier 79

member_expression 55

required_parameter 27

call_expression 27

arguments 27

type_annotation 26

pair 24

### Once only

program 1

optional_chain 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.55b802369bcbecb9440c8eb663439d6c594297aca31e9c80b288d8afe15f131c.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [converters](#folder-build-scripts-core-converters)

## index.source.converter.ts

- Subject: index
- Concern: converter
- Variant: source
- Layer: processing

### Stats

Files 1

Lines of code 57

Blank lines 3

Bytes 2633

Definitions 14

Exported 11

Callable 4

Call edges 2

isolated flow 11

entry flow 1

leaf flow 1

relay flow 1

Findings no anomalies

refsOf:24
**relay** · `in 1` · `out 1`
calls: [folderRef](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-index-source-converter-ts)
called by: [visit](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-index-source-converter-ts)

folderRef:12
**leaf** · `in 1` · `out 0`
calls: none
called by: [refsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-index-source-converter-ts)

visit:31
**entry** · `in 0` · `out 1`
calls: [refsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-index-source-converter-ts)
called by: none

SLASH:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SOURCE_PATH:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sourceIndexPlans:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

trees:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fileRefs:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

folders:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

treePlans:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ref:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

path:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

identity:48
**isolated** · `in 0` · `out 0`
calls: none
called by: none

data:56
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 265 steps

### Syntax kinds

identifier 101

property_identifier 59

member_expression 38

arguments 22

pair 21

call_expression 20

lexical_declaration 16

variable_declarator 16

### Once only

program 1

export_statement 1

function_type 1

ternary_expression 1

undefined 1

for_in_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.d67814f6bf4575d01bf70fd43016409ae0491c185fc3cd84e76ed84215afce75.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [converters](#folder-build-scripts-core-converters)

## journal.converter.ts

- Subject: journal
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 132

Blank lines 13

Bytes 5467

Definitions 30

Exported 14

Callable 10

Call edges 8

isolated flow 23

relay flow 3

entry flow 2

leaf flow 2

Findings no anomalies

recordOf:32
**relay** · `in 2` · `out 2`
calls: [journalFieldNotObject](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-catalog-strings-ts), [malformedJournal](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-catalog-strings-ts)
called by: [parseJournal](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-journal-converter-ts), [parseJournal](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-journal-converter-ts)

isText:20
**leaf** · `in 2` · `out 0`
calls: none
called by: [isTombstone](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-journal-converter-ts), [isTombstone](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-journal-converter-ts)

parseJournal:52
**relay** · `in 1` · `out 2`
calls: [recordOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-journal-converter-ts), [recordOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-journal-converter-ts)
called by: [readJournal](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-journal-persistence-ts)

movedLeaf:125
**relay** · `in 1` · `out 1`
calls: [movedIndex](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts)
called by: [closeCatalog](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-catalog-index-coordinator-ts)

retabbedOf:68
**leaf** · `in 1` · `out 0`
calls: none
called by: [settledOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-journal-converter-ts)

isTombstone:28
**entry** · `in 0` · `out 2`
calls: [isText](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-journal-converter-ts), [isText](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-journal-converter-ts)
called by: none

settledOf:88
**entry** · `in 0` · `out 1`
calls: [retabbedOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-journal-converter-ts)
called by: none

MOVED_REF:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MOVED_COLUMNS:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TITLE_SEPARATOR:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EMPTY_JOURNAL:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

isJournalRef:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

bad:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parsed:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CurrentRefs:63
**isolated** · `in 0` · `out 0`
calls: none
called by: none

json:70
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ref:71
**isolated** · `in 0` · `out 0`
calls: none
called by: none

replacementOf:79
**isolated** · `in 0` · `out 0`
calls: none
called by: none

retabbed:80
**isolated** · `in 0` · `out 0`
calls: none
called by: none

candidates:84
**isolated** · `in 0` · `out 0`
calls: none
called by: none

updateJournal:92
**isolated** · `in 0` · `out 0`
calls: none
called by: none

refs:97
**isolated** · `in 0` · `out 0`
calls: none
called by: none

byTitle:108
**isolated** · `in 0` · `out 0`
calls: none
called by: none

byJson:109
**isolated** · `in 0` · `out 0`
calls: none
called by: none

key:111
**isolated** · `in 0` · `out 0`
calls: none
called by: none

kept:116
**isolated** · `in 0` · `out 0`
calls: none
called by: none

vanished:119
**isolated** · `in 0` · `out 0`
calls: none
called by: none

current:126
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rows:127
**isolated** · `in 0` · `out 0`
calls: none
called by: none

to:130
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 567 steps

### Syntax kinds

identifier 240

property_identifier 86

member_expression 58

arguments 55

call_expression 49

type_annotation 34

lexical_declaration 30

variable_declarator 30

### Once only

program 1

as_expression 1

escape_sequence 1

type_parameters 1

type_parameter 1

function_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.1442aa187fa28f4148c150dac41bf6c0caf369b05713ce1fb3e3b54d96784979.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [converters](#folder-build-scripts-core-converters)

## layer.converter.ts

- Subject: layer
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 145

Blank lines 11

Bytes 6373

Definitions 30

Exported 8

Callable 11

Call edges 2

isolated flow 24

leaf flow 5

entry flow 1

Findings no anomalies

resolutionsOf:53
**leaf** · `in 1` · `out 0`
calls: none
called by: [layersOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-layer-converter-ts)

nodesOf:81
**leaf** · `in 1` · `out 0`
calls: none
called by: [layersOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-layer-converter-ts)

kindsOf:117
**leaf** · `in 1` · `out 0`
calls: none
called by: [snapshotOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-converter-ts)

rangesOf:128
**leaf** · `in 1` · `out 0`
calls: none
called by: [snapshotOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-converter-ts)

forcesOf:144
**leaf** · `in 1` · `out 0`
calls: none
called by: [snapshotOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-converter-ts)

layersOf:100
**entry** · `in 0` · `out 2`
calls: [nodesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-layer-converter-ts), [resolutionsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-layer-converter-ts)
called by: none

ANTI_FORCE_MARK:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAIR_SEPARATOR:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

groupBy:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

groups:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

membershipOf:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

layerRef:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

layer:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fromArch:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

archCategories:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fromLex:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

first:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pairKey:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

explicit:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

seen:55
**isolated** · `in 0` · `out 0`
calls: none
called by: none

out:56
**isolated** · `in 0` · `out 0`
calls: none
called by: none

key:59
**isolated** · `in 0` · `out 0`
calls: none
called by: none

resolution:60
**isolated** · `in 0` · `out 0`
calls: none
called by: none

a:63
**isolated** · `in 0` · `out 0`
calls: none
called by: none

b:64
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ ref }:88
**isolated** · `in 0` · `out 0`
calls: none
called by: none

membership:101
**isolated** · `in 0` · `out 0`
calls: none
called by: none

topology:102
**isolated** · `in 0` · `out 0`
calls: none
called by: none

forceNames:135
**isolated** · `in 0` · `out 0`
calls: none
called by: none

known:145
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 746 steps

### Syntax kinds

identifier 276

property_identifier 156

member_expression 121

arguments 88

call_expression 83

required_parameter 47

formal_parameters 37

pair 35

### Once only

program 1

type_parameters 1

type_parameter 1

function_type 1

tuple_type 1

union_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.922cdabaf896f71593273c3bd5e7698ab6d1bd9b6223e715d3968122986bc235.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [converters](#folder-build-scripts-core-converters)

## layer.reference.converter.ts

- Subject: layer
- Concern: converter
- Variant: reference
- Layer: processing

### Stats

Files 1

Lines of code 37

Blank lines 3

Bytes 1402

Definitions 6

Exported 2

Callable 2

Call edges 2

isolated flow 4

relay flow 2

Findings no anomalies

layerRecord:11
**relay** · `in 1` · `out 1`
calls: [singleRelation](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-factories-reference-factory-ts)
called by: [referencesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reference-converter-ts)

tensionRecord:28
**relay** · `in 1` · `out 1`
calls: [singleRelation](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-factories-reference-factory-ts)
called by: [referencesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reference-converter-ts)

PAIR_JOINER:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TENSION_KIND:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LAYER_KIND:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MECHANISM_RELATION:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 104 steps

### Syntax kinds

identifier 40

property_identifier 28

pair 14

member_expression 14

string 9

import_specifier 8

string_fragment 8

lexical_declaration 6

### Once only

program 1

generic_type 1

type_arguments 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.b0eb81c7ce6877a5c69552801ec75b2694624eb2e2c7b684e39ded597a06804d.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [converters](#folder-build-scripts-core-converters)

## learning.catalog.converter.ts

- Subject: learning
- Concern: converter
- Variant: catalog
- Layer: processing

### Stats

Files 1

Lines of code 174

Blank lines 9

Bytes 7324

Definitions 36

Exported 25

Callable 9

Call edges 10

isolated flow 29

entry flow 4

leaf flow 2

relay flow 1

Findings no anomalies

stopLink:46
**leaf** · `in 2` · `out 0`
calls: none
called by: [navigationOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-learning-catalog-converter-ts), [navigationOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-learning-catalog-converter-ts)

navigationOf:50
**relay** · `in 1` · `out 2`
calls: [stopLink](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-learning-catalog-converter-ts), [stopLink](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-learning-catalog-converter-ts)
called by: [buildCatalog](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-catalog-coordinator-ts)

routeLinkOf:75
**leaf** · `in 1` · `out 0`
calls: none
called by: [rowOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-learning-catalog-converter-ts)

numberPart:120
**entry** · `in 0` · `out 3`
calls: [renderNumbers](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-route-formatter-ts), [indexPart](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts), [numbersIndex](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts)
called by: none

numbersLeaves:137
**entry** · `in 0` · `out 3`
calls: [renderIndex](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-index-formatter-ts), [renderNumbers](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-route-formatter-ts), [serialize](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-stores-catalog-store-ts)
called by: none

rowOf:98
**entry** · `in 0` · `out 1`
calls: [routeLinkOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-learning-catalog-converter-ts)
called by: none

routeLeaf:169
**entry** · `in 0` · `out 1`
calls: [renderRoute](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-route-formatter-ts)
called by: none

ROUTE_REF:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ROUTE_KIND:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NUMBERS_REF:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NUMBERS_KIND:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PART_REF_MARK:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ROUTE_KINDS:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

routeStops:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

byPath:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

byId:55
**isolated** · `in 0` · `out 0`
calls: none
called by: none

stop:57
**isolated** · `in 0` · `out 0`
calls: none
called by: none

found:66
**isolated** · `in 0` · `out 0`
calls: none
called by: none

numberRows:86
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parents:91
**isolated** · `in 0` · `out 0`
calls: none
called by: none

routeOf:96
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ordinals:97
**isolated** · `in 0` · `out 0`
calls: none
called by: none

route:99
**isolated** · `in 0` · `out 0`
calls: none
called by: none

section:106
**isolated** · `in 0` · `out 0`
calls: none
called by: none

part:110
**isolated** · `in 0` · `out 0`
calls: none
called by: none

row:115
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ref:121
**isolated** · `in 0` · `out 0`
calls: none
called by: none

partTitle:122
**isolated** · `in 0` · `out 0`
calls: none
called by: none

identity:144
**isolated** · `in 0` · `out 0`
calls: none
called by: none

whole:152
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parts:156
**isolated** · `in 0` · `out 0`
calls: none
called by: none

leaves:157
**isolated** · `in 0` · `out 0`
calls: none
called by: none

summaries:158
**isolated** · `in 0` · `out 0`
calls: none
called by: none

data:165
**isolated** · `in 0` · `out 0`
calls: none
called by: none

entries:170
**isolated** · `in 0` · `out 0`
calls: none
called by: none

address:177
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 790 steps

### Syntax kinds

identifier 313

property_identifier 169

member_expression 99

pair 70

arguments 55

call_expression 49

required_parameter 45

lexical_declaration 37

### Once only

program 1

generic_type 1

object_pattern 1

function_type 1

as_expression 1

expression_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.704ef54a53a97b520a518b6a6e307eab59286edd61946238b8cd611e1d3d3a47.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [converters](#folder-build-scripts-core-converters)

## learning.converter.ts

- Subject: learning
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 184

Blank lines 14

Bytes 7045

Definitions 46

Exported 34

Callable 15

Call edges 13

isolated flow 35

leaf flow 5

entry flow 4

relay flow 2

Findings no anomalies

chunkCode:29
**leaf** · `in 6` · `out 0`
calls: none
called by: [siteCodes](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-graph-code-converter-ts), [tabOrder](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-graph-code-converter-ts), [tabOrder](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-graph-code-converter-ts), [tabOrder](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-graph-code-converter-ts), [draftsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-learning-converter-ts), [draftsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-learning-converter-ts)

textOf:35
**leaf** · `in 5` · `out 0`
calls: none
called by: [tabParts](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-analyzers-learning-analyzer-ts), [draftsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-learning-converter-ts), [sectionsIn](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-learning-converter-ts), [unitsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-learning-converter-ts), [unitsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-learning-converter-ts)

emit:103
**leaf** · `in 3` · `out 0`
calls: none
called by: [drain](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-learning-converter-ts), [orderUnits](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-learning-converter-ts), [orderUnits](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-learning-converter-ts)

unitsOf:73
**relay** · `in 1` · `out 2`
calls: [textOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-learning-converter-ts), [textOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-learning-converter-ts)
called by: [unitsFor](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-learning-converter-ts)

drain:109
**relay** · `in 1` · `out 1`
calls: [emit](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-learning-converter-ts)
called by: [orderUnits](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-learning-converter-ts)

safeLabel:47
**leaf** · `in 1` · `out 0`
calls: none
called by: [draftsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-learning-converter-ts)

ordinal:58
**leaf** · `in 1` · `out 0`
calls: none
called by: [draftsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-learning-converter-ts)

draftsOf:134
**entry** · `in 0` · `out 5`
calls: [chunkCode](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-learning-converter-ts), [chunkCode](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-learning-converter-ts), [ordinal](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-learning-converter-ts), [safeLabel](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-learning-converter-ts), [textOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-learning-converter-ts)
called by: none

orderUnits:99
**entry** · `in 0` · `out 3`
calls: [drain](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-learning-converter-ts), [emit](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-learning-converter-ts), [emit](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-learning-converter-ts)
called by: none

sectionsIn:39
**entry** · `in 0` · `out 1`
calls: [textOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-learning-converter-ts)
called by: none

unitsFor:170
**entry** · `in 0` · `out 1`
calls: [unitsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-learning-converter-ts)
called by: none

FRAGMENT:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SUBSTITUTE:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SEPARATOR:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LOWEST:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HIGHEST:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TWO_DIGITS:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ALPHABET:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

first:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

second:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

code:52
**isolated** · `in 0` · `out 0`
calls: none
called by: none

heldIn:62
**isolated** · `in 0` · `out 0`
calls: none
called by: none

byId:66
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sections:79
**isolated** · `in 0` · `out 0`
calls: none
called by: none

teaches:81
**isolated** · `in 0` · `out 0`
calls: none
called by: none

inside:85
**isolated** · `in 0` · `out 0`
calls: none
called by: none

external:86
**isolated** · `in 0` · `out 0`
calls: none
called by: none

readyIn:95
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ordered:100
**isolated** · `in 0` · `out 0`
calls: none
called by: none

taught:101
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pending:102
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ready:110
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Draft:128
**isolated** · `in 0` · `out 0`
calls: none
called by: none

number:144
**isolated** · `in 0` · `out 0`
calls: none
called by: none

teachingRoute:164
**isolated** · `in 0` · `out 0`
calls: none
called by: none

byPage:169
**isolated** · `in 0` · `out 0`
calls: none
called by: none

graph:171
**isolated** · `in 0` · `out 0`
calls: none
called by: none

others:174
**isolated** · `in 0` · `out 0`
calls: none
called by: none

drafts:175
**isolated** · `in 0` · `out 0`
calls: none
called by: none

teachers:176
**isolated** · `in 0` · `out 0`
calls: none
called by: none

idOf:177
**isolated** · `in 0` · `out 0`
calls: none
called by: none

required:179
**isolated** · `in 0` · `out 0`
calls: none
called by: none

id:180
**isolated** · `in 0` · `out 0`
calls: none
called by: none

teachingBlocks:187
**isolated** · `in 0` · `out 0`
calls: none
called by: none

blocks:188
**isolated** · `in 0` · `out 0`
calls: none
called by: none

held:189
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 812 steps

### Syntax kinds

identifier 330

property_identifier 125

member_expression 97

arguments 83

call_expression 74

lexical_declaration 51

variable_declarator 51

type_annotation 51

### Once only

program 1

interface_declaration 1

interface_body 1

array_pattern 1

object_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.40b2d85eed504eabcad454359d38b2d5bf26a22e56a77d94ddbe023a6b7a3307.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [converters](#folder-build-scripts-core-converters)

## lexicon.converter.ts

- Subject: lexicon
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 59

Blank lines 3

Bytes 2805

Definitions 8

Exported 3

Callable 3

Call edges 4

isolated flow 6

entry flow 1

relay flow 1

Findings no anomalies

termView:24
**relay** · `in 1` · `out 3`
calls: [lookup](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-index-converter-ts), [distinctsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-view-converter-ts), [exemplarOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-view-converter-ts)
called by: [termsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-lexicon-converter-ts)

termsOf:48
**entry** · `in 0` · `out 1`
calls: [termView](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-lexicon-converter-ts)
called by: none

twinsOf:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

term:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ resolve }:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

contract:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

twins:52
**isolated** · `in 0` · `out 0`
calls: none
called by: none

shape:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 269 steps

### Syntax kinds

identifier 105

property_identifier 65

member_expression 44

arguments 24

call_expression 23

pair 21

import_specifier 18

required_parameter 12

### Once only

program 1

new_expression 1

as_expression 1

object_pattern 1

shorthand_property_identifier_pattern 1

export_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.4ca403d97369f4c6805529a6bf978ed73558eea8d57c985a197d27ca8df0f409.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [converters](#folder-build-scripts-core-converters)

## link.converter.ts

- Subject: link
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 64

Blank lines 6

Bytes 2574

Definitions 20

Exported 9

Callable 5

Call edges 2

isolated flow 15

leaf flow 3

relay flow 2

Findings no anomalies

relationGroups:43
**relay** · `in 2` · `out 1`
calls: [linkKey](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-link-converter-ts)
called by: [sectionRelations](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-section-converter-ts), [relationsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-source-converter-ts)

rewriteTargets:25
**relay** · `in 1` · `out 1`
calls: [rewriteLine](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-link-converter-ts)
called by: [relink](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-link-resolver-ts)

rewriteLine:10
**leaf** · `in 1` · `out 0`
calls: none
called by: [rewriteTargets](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-link-converter-ts)

linkKey:39
**leaf** · `in 1` · `out 0`
calls: none
called by: [relationGroups](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-link-converter-ts)

nodeLinks:55
**leaf** · `in 1` · `out 0`
calls: none
called by: [evidence](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-catalog-coordinator-ts)

FENCE:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LINE_END:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TARGET_OPEN:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TARGET_CLOSE:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

out:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

cursor:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

open:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

close:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

start:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fenced:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

merged:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

held:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

seen:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

href:61
**isolated** · `in 0` · `out 0`
calls: none
called by: none

identity:62
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 300 steps

### Syntax kinds

identifier 122

property_identifier 45

member_expression 40

arguments 27

call_expression 25

lexical_declaration 20

variable_declarator 20

required_parameter 16

### Once only

program 1

escape_sequence 1

for_statement 1

augmented_assignment_expression 1

false 1

for_in_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.9ab3fd78e49cdd4b00b93f2a28f5e3143e328ddba9eb8ae683292797bffb3933.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [converters](#folder-build-scripts-core-converters)

## location.converter.ts

- Subject: location
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 35

Blank lines 3

Bytes 1605

Definitions 9

Exported 8

Callable 3

Call edges 0

isolated flow 9

Findings no anomalies

placedOf:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

neighborAt:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

placementsOf:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

known:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

placements:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

up:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

members:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

member:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

siblings:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 179 steps

### Syntax kinds

identifier 75

property_identifier 23

member_expression 19

required_parameter 14

arguments 14

call_expression 12

lexical_declaration 10

variable_declarator 10

### Once only

program 1

generic_type 1

for_in_statement 1

if_statement 1

parenthesized_expression 1

unary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.563fc54d9cf7ef8658dd72cb236028e30041082f055564dd52b2745642484b3d.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [converters](#folder-build-scripts-core-converters)

## markup.converter.ts

- Subject: markup
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 121

Blank lines 12

Bytes 4495

Definitions 36

Exported 17

Callable 10

Call edges 4

isolated flow 29

leaf flow 3

entry flow 2

relay flow 2

Findings no anomalies

nextQuote:42
**leaf** · `in 2` · `out 0`
calls: none
called by: [tagEnd](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-markup-converter-ts), [splitDeclarations](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-style-converter-ts)

readWhile:61
**relay** · `in 1` · `out 1`
calls: [admits](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-schema-validator-ts)
called by: [readAttribute](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-markup-converter-ts)

readAttribute:77
**relay** · `in 1` · `out 1`
calls: [readWhile](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-markup-converter-ts)
called by: [readToken](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-markup-converter-ts)

parseTag:109
**leaf** · `in 1` · `out 0`
calls: none
called by: [rootIdOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-style-converter-ts)

serializeTag:126
**leaf** · `in 1` · `out 0`
calls: none
called by: [liftAttributes](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-style-converter-ts)

tagEnd:49
**entry** · `in 0` · `out 1`
calls: [nextQuote](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-markup-converter-ts)
called by: none

readToken:99
**entry** · `in 0` · `out 1`
calls: [readAttribute](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-markup-converter-ts)
called by: none

TAG_OPEN:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TAG_CLOSE:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ASSIGN:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SLASH:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SPACE:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ENTITY_OPEN:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ENTITY_CLOSE:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

QUOTES:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WHITESPACE:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ENTITIES:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Token:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

decodeEntities:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

out:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

open:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

close:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

decoded:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

char:52
**isolated** · `in 0` · `out 0`
calls: none
called by: none

isSpace:69
**isolated** · `in 0` · `out 0`
calls: none
called by: none

isNameChar:73
**isolated** · `in 0` · `out 0`
calls: none
called by: none

quote:85
**isolated** · `in 0` · `out 0`
calls: none
called by: none

bareEnd:87
**isolated** · `in 0` · `out 0`
calls: none
called by: none

valueEnd:94
**isolated** · `in 0` · `out 0`
calls: none
called by: none

end:95
**isolated** · `in 0` · `out 0`
calls: none
called by: none

nameEnd:110
**isolated** · `in 0` · `out 0`
calls: none
called by: none

name:111
**isolated** · `in 0` · `out 0`
calls: none
called by: none

selfClosing:113
**isolated** · `in 0` · `out 0`
calls: none
called by: none

at:114
**isolated** · `in 0` · `out 0`
calls: none
called by: none

token:116
**isolated** · `in 0` · `out 0`
calls: none
called by: none

attributes:127
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 515 steps

### Syntax kinds

identifier 233

property_identifier 66

binary_expression 45

lexical_declaration 43

variable_declarator 43

member_expression 43

arguments 37

string 34

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

generic_type 1

type_arguments 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.9ba608c21c9ea6f5f4fdf92528487c9c690d9f09a42e2d074fe295683b1c545f.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [converters](#folder-build-scripts-core-converters)

## metric.converter.ts

- Subject: metric
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 40

Blank lines 2

Bytes 1798

Definitions 6

Exported 2

Callable 3

Call edges 7

isolated flow 3

entry flow 1

leaf flow 1

relay flow 1

Findings no anomalies

total:8
**leaf** · `in 3` · `out 0`
calls: none
called by: [summed](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-metric-converter-ts), [summed](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-metric-converter-ts), [summed](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-metric-converter-ts)

summed:7
**relay** · `in 1` · `out 5`
calls: [total](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-metric-converter-ts), [total](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-metric-converter-ts), [total](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-metric-converter-ts), [tallyOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-structure-converter-ts), [tallyOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-structure-converter-ts)
called by: [anatomyMeasures](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-metric-converter-ts)

anatomyMeasures:27
**entry** · `in 0` · `out 2`
calls: [summed](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-metric-converter-ts), [sumStats](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-structure-converter-ts)
called by: none

edges:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

unresolvedCalls:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

measured:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 211 steps

### Syntax kinds

identifier 78

property_identifier 43

member_expression 28

call_expression 22

arguments 22

required_parameter 20

formal_parameters 18

pair 15

### Once only

program 1

binary_expression 1

export_statement 1

parenthesized_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.324743d57db2acb10d4fcca046608ec98f355fdade346b1e33e6ed0443645d48.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [converters](#folder-build-scripts-core-converters)

## ontology.converter.ts

- Subject: ontology
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 183

Blank lines 8

Bytes 8643

Definitions 21

Exported 8

Callable 8

Call edges 25

isolated flow 13

entry flow 3

leaf flow 3

relay flow 2

Findings no anomalies

edgeRefs:35
**leaf** · `in 5` · `out 0`
calls: none
called by: [principleView](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-converter-ts), [principleView](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-converter-ts), [principleView](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-converter-ts), [principleView](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-converter-ts), [principleView](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-converter-ts)

principleView:68
**relay** · `in 1` · `out 11`
calls: [edgeRefs](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-converter-ts), [edgeRefs](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-converter-ts), [edgeRefs](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-converter-ts), [edgeRefs](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-converter-ts), [edgeRefs](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-converter-ts), [tensionsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-converter-ts), [termTwin](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-converter-ts), [lookup](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-index-converter-ts), [lookup](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-index-converter-ts), [distinctsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-view-converter-ts), [exemplarOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-view-converter-ts)
called by: [principlesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-converter-ts)

contractView:113
**relay** · `in 1` · `out 6`
calls: [lookup](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-index-converter-ts), [lookup](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-index-converter-ts), [lookup](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-index-converter-ts), [lookup](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-index-converter-ts), [distinctsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-view-converter-ts), [exemplarOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-view-converter-ts)
called by: [contractsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-converter-ts)

tensionsOf:49
**leaf** · `in 1` · `out 0`
calls: none
called by: [principleView](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-converter-ts)

termTwin:58
**leaf** · `in 1` · `out 0`
calls: none
called by: [principleView](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-converter-ts)

snapshotOf:158
**entry** · `in 0` · `out 6`
calls: [resolutionOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-check-converter-ts), [grammarOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-grammar-converter-ts), [forcesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-layer-converter-ts), [kindsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-layer-converter-ts), [rangesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-layer-converter-ts), [vocabulariesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-vocabulary-converter-ts)
called by: none

principlesOf:105
**entry** · `in 0` · `out 1`
calls: [principleView](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-converter-ts)
called by: none

contractsOf:150
**entry** · `in 0` · `out 1`
calls: [contractView](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-converter-ts)
called by: none

resolution:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

term:60
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ resolve }:69
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ index, resolve }:114
**isolated** · `in 0` · `out 0`
calls: none
called by: none

principle:115
**isolated** · `in 0` · `out 0`
calls: none
called by: none

isLayer:116
**isolated** · `in 0` · `out 0`
calls: none
called by: none

resolve:159
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sources:160
**isolated** · `in 0` · `out 0`
calls: none
called by: none

contracts:166
**isolated** · `in 0` · `out 0`
calls: none
called by: none

layers:167
**isolated** · `in 0` · `out 0`
calls: none
called by: none

principles:168
**isolated** · `in 0` · `out 0`
calls: none
called by: none

reason:169
**isolated** · `in 0` · `out 0`
calls: none
called by: none

terms:170
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 867 steps

### Syntax kinds

identifier 347

property_identifier 226

member_expression 144

call_expression 92

arguments 92

pair 82

import_specifier 44

required_parameter 32

### Once only

program 1

subscript_expression 1

unary_expression 1

union_type 1

literal_type 1

for_in_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.8aab60e7560b081c13ded9d962057314be89384c5424a661246c55547f3c56ff.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [converters](#folder-build-scripts-core-converters)

## ontology.index.converter.ts

- Subject: ontology
- Concern: converter
- Variant: index
- Layer: processing

### Stats

Files 1

Lines of code 165

Blank lines 16

Bytes 6824

Definitions 23

Exported 6

Callable 10

Call edges 9

isolated flow 13

leaf flow 4

entry flow 3

relay flow 3

Findings no anomalies

lookup:40
**leaf** · `in 12` · `out 0`
calls: none
called by: [termView](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-lexicon-converter-ts), [contractView](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-converter-ts), [contractView](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-converter-ts), [contractView](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-converter-ts), [contractView](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-converter-ts), [principleView](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-converter-ts), [principleView](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-converter-ts), [reverseOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reason-catalog-converter-ts), [axesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reason-converter-ts), [axesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reason-converter-ts), [lensView](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reason-converter-ts), [nodeView](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reason-converter-ts)

kindOf:49
**relay** · `in 1` · `out 2`
calls: [self](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-folder-converter-ts), [records](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-index-converter-ts)
called by: [reasonKind](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-index-converter-ts)

targetOf:124
**relay** · `in 1` · `out 2`
calls: [unresolvableTarget](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-ontology-strings-ts), [resolveIn](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-index-converter-ts)
called by: [indexRecord](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-index-converter-ts)

indexRecord:155
**relay** · `in 1` · `out 2`
calls: [push](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-index-converter-ts), [targetOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-index-converter-ts)
called by: [createReverseIndex](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-index-converter-ts)

push:30
**leaf** · `in 1` · `out 0`
calls: none
called by: [indexRecord](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-index-converter-ts)

resolveIn:131
**leaf** · `in 1` · `out 0`
calls: none
called by: [targetOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-index-converter-ts)

records:175
**leaf** · `in 1` · `out 0`
calls: none
called by: [kindOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-index-converter-ts)

reasonKind:56
**entry** · `in 0` · `out 1`
calls: [kindOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-index-converter-ts)
called by: none

recordsFor:147
**entry** · `in 0` · `out 1`
calls: [unreadKind](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-ontology-strings-ts)
called by: none

createReverseIndex:170
**entry** · `in 0` · `out 1`
calls: [indexRecord](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-index-converter-ts)
called by: none

Indexed:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Scope:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

KindRecords:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REASON_PREFIX:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pagSelf:63
**isolated** · `in 0` · `out 0`
calls: none
called by: none

KIND_RECORDS:67
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TARGETS:117
**isolated** · `in 0` · `out 0`
calls: none
called by: none

inverseFields:138
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ inverse }:142
**isolated** · `in 0` · `out 0`
calls: none
called by: none

held:162
**isolated** · `in 0` · `out 0`
calls: none
called by: none

scope:171
**isolated** · `in 0` · `out 0`
calls: none
called by: none

index:172
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fields:174
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 765 steps

### Syntax kinds

identifier 325

property_identifier 91

member_expression 82

arguments 73

required_parameter 72

call_expression 66

type_annotation 61

type_identifier 57

### Once only

program 1

type_alias_declaration 1

unary_expression 1

optional_chain 1

constraint 1

parenthesized_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.ea82798a237f45c4396ccefe7ab1d1c427b462a23239d327d53fe50bf4a3c67b.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [converters](#folder-build-scripts-core-converters)

## ontology.reference.converter.ts

- Subject: ontology
- Concern: converter
- Variant: reference
- Layer: processing

### Stats

Files 1

Lines of code 183

Blank lines 14

Bytes 6929

Definitions 24

Exported 1

Callable 11

Call edges 14

isolated flow 13

relay flow 7

leaf flow 3

entry flow 1

Findings no anomalies

indexOf:65
**relay** · `in 3` · `out 1`
calls: [groupRecord](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-reference-converter-ts)
called by: [algoDomains](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-reference-converter-ts), [archCategories](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-reference-converter-ts), [lexCategories](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-reference-converter-ts)

groupReferencesOf:185
**relay** · `in 1` · `out 7`
calls: [algoDomains](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-reference-converter-ts), [archCategories](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-reference-converter-ts), [forces](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-reference-converter-ts), [kinds](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-reference-converter-ts), [lexCategories](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-reference-converter-ts), [relations](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-reference-converter-ts), [vocabularies](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-reference-converter-ts)
called by: [referencesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reference-converter-ts)

archCategories:69
**relay** · `in 1` · `out 1`
calls: [indexOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-reference-converter-ts)
called by: [groupReferencesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-reference-converter-ts)

lexCategories:86
**relay** · `in 1` · `out 1`
calls: [indexOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-reference-converter-ts)
called by: [groupReferencesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-reference-converter-ts)

algoDomains:100
**relay** · `in 1` · `out 1`
calls: [indexOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-reference-converter-ts)
called by: [groupReferencesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-reference-converter-ts)

relations:142
**relay** · `in 1` · `out 1`
calls: [hyphenatedOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reference-field-converter-ts)
called by: [groupReferencesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-reference-converter-ts)

vocabularies:166
**relay** · `in 1` · `out 1`
calls: [vocabularyAnchor](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-ontology-resolver-ts)
called by: [groupReferencesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-reference-converter-ts)

groupRecord:54
**leaf** · `in 1` · `out 0`
calls: none
called by: [indexOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-reference-converter-ts)

forces:114
**leaf** · `in 1` · `out 0`
calls: none
called by: [groupReferencesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-reference-converter-ts)

kinds:133
**leaf** · `in 1` · `out 0`
calls: none
called by: [groupReferencesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-reference-converter-ts)

relationOfVocabulary:158
**entry** · `in 0` · `out 1`
calls: [unknownSnapshotVocabulary](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-ontology-strings-ts)
called by: none

LIST_JOINER:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FORCE_KIND:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

KIND_KIND:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RELATION_KIND:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CATEGORY_KIND:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DOMAIN_KIND:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TERMS_RELATION:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

KINDS_RELATION:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REVERSE_SUFFIX:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SummaryArguments:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Grouped:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

held:159
**isolated** · `in 0` · `out 0`
calls: none
called by: none

relation:169
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 613 steps

### Syntax kinds

identifier 236

property_identifier 153

member_expression 86

pair 59

arguments 54

call_expression 52

type_annotation 31

import_specifier 30

### Once only

program 1

type_alias_declaration 1

type_query 1

interface_declaration 1

interface_body 1

object_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.59b9ac4edcc435c3af64fd359f41933ddded0226317f243434577259a3f34eb0.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [converters](#folder-build-scripts-core-converters)

## ontology.vocabulary.converter.ts

- Subject: ontology
- Concern: converter
- Variant: vocabulary
- Layer: processing

### Stats

Files 1

Lines of code 57

Blank lines 4

Bytes 2606

Definitions 7

Exported 3

Callable 2

Call edges 0

isolated flow 6

leaf flow 1

Findings no anomalies

vocabulariesOf:48
**leaf** · `in 1` · `out 0`
calls: none
called by: [snapshotOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-converter-ts)

PAIR_JOINER:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FLOW_JOINER:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Use:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

usesOf:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

uses:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ref:52
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 262 steps

### Syntax kinds

identifier 94

property_identifier 77

member_expression 60

call_expression 21

arguments 21

pair 17

formal_parameters 15

required_parameter 15

### Once only

program 1

type_alias_declaration 1

tuple_type 1

union_type 1

predefined_type 1

literal_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.6c94846a3e982ebe2de15fc2522491f610e964b73a0cda5b254112dbc57521f4.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [converters](#folder-build-scripts-core-converters)

## page.converter.ts

- Subject: page
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 17

Blank lines 2

Bytes 728

Definitions 4

Exported 3

Callable 1

Call edges 0

isolated flow 3

leaf flow 1

Findings no anomalies

routesOf:7
**leaf** · `in 1` · `out 0`
calls: none
called by: [writePages](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-page-persistence-ts)

SLASH:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pages:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tabs:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 83 steps

### Syntax kinds

identifier 30

property_identifier 17

member_expression 14

string 8

string_fragment 7

call_expression 7

arguments 7

required_parameter 6

### Once only

program 1

export_statement 1

function_expression 1

generic_type 1

type_arguments 1

array_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.121c61fd68ff164e4bf0b55abf051ac6ec6a78ede0e8b1b343e66a927541a643.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [converters](#folder-build-scripts-core-converters)

## payload.converter.ts

- Subject: payload
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 13

Blank lines 1

Bytes 519

Definitions 1

Exported 1

Callable 1

Call edges 0

isolated flow 1

Findings no anomalies

textualize:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 58 steps

### Syntax kinds

identifier 27

call_expression 8

arguments 8

member_expression 5

property_identifier 5

required_parameter 4

type_annotation 4

statement_block 4

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

export_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.e4a8c8a2faaaa6ff19b714153c2ba52063df6106fb965de7e17bb3c0dd03b770.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [converters](#folder-build-scripts-core-converters)

## reason.catalog.converter.ts

- Subject: reason
- Concern: converter
- Variant: catalog
- Layer: processing

### Stats

Files 1

Lines of code 110

Blank lines 4

Bytes 4488

Definitions 13

Exported 8

Callable 3

Call edges 3

isolated flow 10

relay flow 2

leaf flow 1

Findings no anomalies

reverseOf:39
**relay** · `in 1` · `out 2`
calls: [lookup](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-index-converter-ts), [reasonAnchor](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-ontology-resolver-ts)
called by: [checks](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-catalog-coordinator-ts)

catalogsOf:69
**relay** · `in 1` · `out 1`
calls: [surfaceCatalogs](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reason-catalog-converter-ts)
called by: [reasonOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reason-converter-ts)

surfaceCatalogs:48
**leaf** · `in 1` · `out 0`
calls: none
called by: [catalogsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reason-catalog-converter-ts)

Catalogs:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

dimensions:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

invariants:58
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ context, resolve }:70
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ reason }:71
**isolated** · `in 0` · `out 0`
calls: none
called by: none

layers:72
**isolated** · `in 0` · `out 0`
calls: none
called by: none

mathTypes:79
**isolated** · `in 0` · `out 0`
calls: none
called by: none

modes:87
**isolated** · `in 0` · `out 0`
calls: none
called by: none

techniques:96
**isolated** · `in 0` · `out 0`
calls: none
called by: none

universalAxes:105
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 394 steps

### Syntax kinds

identifier 165

property_identifier 72

member_expression 49

call_expression 41

arguments 41

import_specifier 28

pair 23

string 18

### Once only

program 1

type_alias_declaration 1

readonly_type 1

export_statement 1

ternary_expression 1

binary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.0a21c1d0b255835cc40269ad10c31d13e95de85acbcaae4599b32bae849c7d4d.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [converters](#folder-build-scripts-core-converters)

## reason.converter.ts

- Subject: reason
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 162

Blank lines 7

Bytes 7624

Definitions 13

Exported 3

Callable 6

Call edges 26

isolated flow 7

relay flow 5

entry flow 1

Findings no anomalies

axesOf:53
**relay** · `in 1` · `out 5`
calls: [lookup](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-index-converter-ts), [lookup](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-index-converter-ts), [reasonAnchor](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-ontology-resolver-ts), [reasonAnchor](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-ontology-resolver-ts), [reasonAnchor](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-ontology-resolver-ts)
called by: [reasonOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reason-converter-ts)

nodeView:35
**relay** · `in 1` · `out 3`
calls: [lookup](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-index-converter-ts), [reasonAnchor](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-ontology-resolver-ts), [reasonAnchor](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-ontology-resolver-ts)
called by: [reasonOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reason-converter-ts)

lensView:70
**relay** · `in 1` · `out 3`
calls: [lookup](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-index-converter-ts), [reasonAnchor](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-ontology-resolver-ts), [reasonAnchor](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-ontology-resolver-ts)
called by: [reasonOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reason-converter-ts)

surfaceView:86
**relay** · `in 1` · `out 1`
calls: [reasonAnchor](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-ontology-resolver-ts)
called by: [reasonOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reason-converter-ts)

modelsOf:106
**relay** · `in 1` · `out 1`
calls: [reasonAnchor](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-ontology-resolver-ts)
called by: [reasonOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reason-converter-ts)

reasonOf:124
**entry** · `in 0` · `out 13`
calls: [catalogsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reason-catalog-converter-ts), [axesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reason-converter-ts), [lensView](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reason-converter-ts), [modelsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reason-converter-ts), [nodeView](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reason-converter-ts), [surfaceView](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reason-converter-ts), [loopOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reason-loop-converter-ts), [mapsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reason-loop-converter-ts), [substrateOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reason-loop-converter-ts), [reasonAnchor](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-ontology-resolver-ts), [reasonAnchor](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-ontology-resolver-ts), [reasonAnchor](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-ontology-resolver-ts), [reasonAnchor](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-ontology-resolver-ts)
called by: none

LABEL_STEP_KIND:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

concept:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ context, index, resolve }:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ resolve }:71
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ context, resolve }:107
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sources:125
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ reason }:126
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 754 steps

### Syntax kinds

identifier 295

property_identifier 214

member_expression 135

call_expression 82

arguments 82

pair 79

import_specifier 43

required_parameter 29

### Once only

program 1

undefined 1

readonly_type 1

array_type 1

lookup_type 1

literal_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.d424ec70ce9d20f69d1ee29c7f788c048944275fab2c81c5d4750371ac1b2667.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [converters](#folder-build-scripts-core-converters)

## reason.index.converter.ts

- Subject: reason
- Concern: converter
- Variant: index
- Layer: processing

### Stats

Files 1

Lines of code 50

Blank lines 1

Bytes 1721

Definitions 3

Exported 3

Callable 1

Call edges 0

isolated flow 3

Findings no anomalies

reasonIndexOf:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ reason }:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

collections:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 149 steps

### Syntax kinds

identifier 68

property_identifier 25

member_expression 23

array 21

arguments 21

call_expression 19

import_specifier 18

predefined_type 6

### Once only

program 1

export_statement 1

function_expression 1

statement_block 1

object_pattern 1

shorthand_property_identifier_pattern 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.ee86aad397a57ced62e746d9f524537e576f175f0ffcf471d539ebc748ebaf4d.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [converters](#folder-build-scripts-core-converters)

## reason.loop.converter.ts

- Subject: reason
- Concern: converter
- Variant: loop
- Layer: processing

### Stats

Files 1

Lines of code 89

Blank lines 4

Bytes 3854

Definitions 13

Exported 13

Callable 4

Call edges 1

isolated flow 10

leaf flow 2

relay flow 1

Findings no anomalies

loopOf:40
**relay** · `in 1` · `out 1`
calls: [reasonAnchor](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-ontology-resolver-ts)
called by: [reasonOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reason-converter-ts)

substrateOf:22
**leaf** · `in 1` · `out 0`
calls: none
called by: [reasonOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reason-converter-ts)

mapsOf:68
**leaf** · `in 1` · `out 0`
calls: none
called by: [reasonOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reason-converter-ts)

{ context, resolve }:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

substrate:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

nodes:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ context, index, resolve }:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

loop:42
**isolated** · `in 0` · `out 0`
calls: none
called by: none

edges:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

stages:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

maps:69
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ resolve }:70
**isolated** · `in 0` · `out 0`
calls: none
called by: none

edgesOf:85
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 403 steps

### Syntax kinds

identifier 143

property_identifier 114

member_expression 83

call_expression 43

arguments 43

pair 31

import_specifier 18

formal_parameters 17

### Once only

program 1

readonly_type 1

ternary_expression 1

null 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.cfe8ed3a11506ddce9310f503a1a85b0556f29b65983f2185a42240a2d5a429c.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [converters](#folder-build-scripts-core-converters)

## reason.reference.converter.ts

- Subject: reason
- Concern: converter
- Variant: reference
- Layer: processing

### Stats

Files 1

Lines of code 141

Blank lines 11

Bytes 6027

Definitions 29

Exported 11

Callable 9

Call edges 2

isolated flow 24

leaf flow 4

entry flow 1

Findings no anomalies

describedNode:59
**leaf** · `in 1` · `out 0`
calls: none
called by: [describedRecords](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reason-reference-converter-ts)

describedLoop:68
**leaf** · `in 1` · `out 0`
calls: none
called by: [describedRecords](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reason-reference-converter-ts)

reasonReferencesOf:115
**leaf** · `in 1` · `out 0`
calls: none
called by: [referencesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reference-converter-ts)

stageReferencesOf:143
**leaf** · `in 1` · `out 0`
calls: none
called by: [referencesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reference-converter-ts)

describedRecords:82
**entry** · `in 0` · `out 2`
calls: [describedLoop](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reason-reference-converter-ts), [describedNode](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reason-reference-converter-ts)
called by: none

HYPHEN:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MODEL_KIND:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

STAGES_RELATION:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

STAGE_KIND:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Anchored:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

kindOfAnchor:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

reasonCollections:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

inboundOf:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

targets:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

stages:69
**isolated** · `in 0` · `out 0`
calls: none
called by: none

nodes:86
**isolated** · `in 0` · `out 0`
calls: none
called by: none

loopRef:87
**isolated** · `in 0` · `out 0`
calls: none
called by: none

node:90
**isolated** · `in 0` · `out 0`
calls: none
called by: none

describeSubstrate:99
**isolated** · `in 0` · `out 0`
calls: none
called by: none

models:107
**isolated** · `in 0` · `out 0`
calls: none
called by: none

built:116
**isolated** · `in 0` · `out 0`
calls: none
called by: none

outbound:124
**isolated** · `in 0` · `out 0`
calls: none
called by: none

inbound:125
**isolated** · `in 0` · `out 0`
calls: none
called by: none

substrate:126
**isolated** · `in 0` · `out 0`
calls: none
called by: none

referencedBy:129
**isolated** · `in 0` · `out 0`
calls: none
called by: none

index:144
**isolated** · `in 0` · `out 0`
calls: none
called by: none

questions:145
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ref:147
**isolated** · `in 0` · `out 0`
calls: none
called by: none

summary:148
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 599 steps

### Syntax kinds

identifier 252

property_identifier 109

member_expression 96

arguments 50

call_expression 44

type_identifier 33

lexical_declaration 32

variable_declarator 32

### Once only

program 1

interface_declaration 1

interface_body 1

parenthesized_type 1

undefined 1

optional_chain 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.ed04d717db437587f9da414af4e0b7cca430bf12c93afd8ec0289370fd76f073.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [converters](#folder-build-scripts-core-converters)

## record.converter.ts

- Subject: record
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 147

Blank lines 10

Bytes 6668

Definitions 26

Exported 12

Callable 9

Call edges 6

isolated flow 18

leaf flow 4

entry flow 3

relay flow 1

Findings no anomalies

recordLeaves:99
**relay** · `in 1` · `out 1`
calls: [renderRecordLeaf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-record-formatter-ts)
called by: [buildCatalog](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-catalog-coordinator-ts)

titleOf:18
**leaf** · `in 1` · `out 0`
calls: none
called by: [recordIdentities](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-record-converter-ts)

withInbound:38
**leaf** · `in 1` · `out 0`
calls: none
called by: [relationNamesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-record-converter-ts)

archExtras:75
**leaf** · `in 1` · `out 0`
calls: none
called by: [extrasOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-record-converter-ts)

closureLeaves:137
**leaf** · `in 1` · `out 0`
calls: none
called by: [buildCatalog](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-catalog-coordinator-ts)

recordIdentities:22
**entry** · `in 0` · `out 2`
calls: [titleOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-record-converter-ts), [recordLeaf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts)
called by: none

extrasOf:89
**entry** · `in 0` · `out 2`
calls: [archExtras](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-record-converter-ts), [closureLeaf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts)
called by: none

relationNamesOf:60
**entry** · `in 0` · `out 1`
calls: [withInbound](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-record-converter-ts)
called by: none

CLOSURE_KIND:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

stored:42
**isolated** · `in 0` · `out 0`
calls: none
called by: none

listed:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fresh:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

unlisted:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

merged:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

names:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

added:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

linksOf:71
**isolated** · `in 0` · `out 0`
calls: none
called by: none

principle:76
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ linker }:103
**isolated** · `in 0` · `out 0`
calls: none
called by: none

relations:110
**isolated** · `in 0` · `out 0`
calls: none
called by: none

data:118
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ref:139
**isolated** · `in 0` · `out 0`
calls: none
called by: none

closure:140
**isolated** · `in 0` · `out 0`
calls: none
called by: none

order:141
**isolated** · `in 0` · `out 0`
calls: none
called by: none

title:142
**isolated** · `in 0` · `out 0`
calls: none
called by: none

identity:143
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 674 steps

### Syntax kinds

identifier 260

property_identifier 141

member_expression 105

arguments 68

call_expression 65

required_parameter 38

pair 36

type_annotation 30

### Once only

program 1

function_type 1

union_type 1

type_arguments 1

for_in_statement 1

expression_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.52ad3ac63b470fae5fcbb1d5ab891af108affaacb064f867f66cc1583ade415a.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [converters](#folder-build-scripts-core-converters)

## reference.converter.ts

- Subject: reference
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 178

Blank lines 8

Bytes 7308

Definitions 24

Exported 8

Callable 7

Call edges 28

isolated flow 16

leaf flow 4

relay flow 4

Findings no anomalies

withChecks:136
**leaf** · `in 5` · `out 0`
calls: none
called by: [referencesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reference-converter-ts), [referencesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reference-converter-ts), [referencesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reference-converter-ts), [referencesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reference-converter-ts), [referencesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reference-converter-ts)

codeOf:59
**leaf** · `in 2` · `out 0`
calls: none
called by: [principleRecord](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reference-converter-ts), [termRecord](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reference-converter-ts)

plainOf:65
**leaf** · `in 2` · `out 0`
calls: none
called by: [principleRecord](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reference-converter-ts), [termRecord](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reference-converter-ts)

check:139
**leaf** · `in 2` · `out 0`
calls: none
called by: [checkFile](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-build-validator-ts), [graphFindings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-graph-validator-ts)

referencesOf:145
**relay** · `in 1` · `out 14`
calls: [pagReferencesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-grammar-reference-converter-ts), [layerRecord](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-layer-reference-converter-ts), [tensionRecord](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-layer-reference-converter-ts), [groupReferencesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-reference-converter-ts), [reasonReferencesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reason-reference-converter-ts), [stageReferencesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reason-reference-converter-ts), [contractRecord](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reference-converter-ts), [principleRecord](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reference-converter-ts), [termRecord](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reference-converter-ts), [withChecks](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reference-converter-ts), [withChecks](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reference-converter-ts), [withChecks](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reference-converter-ts), [withChecks](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reference-converter-ts), [withChecks](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reference-converter-ts)
called by: [composeOntology](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-ontology-coordinator-ts)

termRecord:96
**relay** · `in 1` · `out 5`
calls: [codeOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reference-converter-ts), [plainOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reference-converter-ts), [singleRelation](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-factories-reference-factory-ts), [singleRelation](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-factories-reference-factory-ts), [singleRelation](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-factories-reference-factory-ts)
called by: [referencesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reference-converter-ts)

contractRecord:112
**relay** · `in 1` · `out 5`
calls: [singleRelation](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-factories-reference-factory-ts), [singleRelation](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-factories-reference-factory-ts), [singleRelation](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-factories-reference-factory-ts), [singleRelation](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-factories-reference-factory-ts), [singleRelation](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-factories-reference-factory-ts)
called by: [referencesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reference-converter-ts)

principleRecord:71
**relay** · `in 1` · `out 4`
calls: [codeOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reference-converter-ts), [plainOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reference-converter-ts), [singleRelation](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-factories-reference-factory-ts), [singleRelation](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-factories-reference-factory-ts)
called by: [referencesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reference-converter-ts)

PAREN_OPEN:52
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAREN_CLOSE:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ALGORITHM_KIND:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DOMAIN_RELATION:55
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SEVERITY_RELATION:56
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TIER_RELATION:57
**isolated** · `in 0` · `out 0`
calls: none
called by: none

open:66
**isolated** · `in 0` · `out 0`
calls: none
called by: none

close:67
**isolated** · `in 0` · `out 0`
calls: none
called by: none

domainId:113
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lex:146
**isolated** · `in 0` · `out 0`
calls: none
called by: none

algo:147
**isolated** · `in 0` · `out 0`
calls: none
called by: none

arch:148
**isolated** · `in 0` · `out 0`
calls: none
called by: none

layer:149
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tension:150
**isolated** · `in 0` · `out 0`
calls: none
called by: none

intents:151
**isolated** · `in 0` · `out 0`
calls: none
called by: none

checks:174
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 664 steps

### Syntax kinds

identifier 321

property_identifier 106

member_expression 87

arguments 71

call_expression 69

import_specifier 51

spread_element 31

lexical_declaration 26

### Once only

program 1

union_type 1

literal_type 1

parenthesized_expression 1

arrow_function 1

array_pattern 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.406d598684e815eadd003cfb8cbf0b390a9d9cf5b25dd8c0cf0ab5b671df2474.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [converters](#folder-build-scripts-core-converters)

## reference.field.converter.ts

- Subject: reference
- Concern: converter
- Variant: field
- Layer: processing

### Stats

Files 1

Lines of code 76

Blank lines 11

Bytes 2831

Definitions 20

Exported 6

Callable 10

Call edges 8

isolated flow 10

leaf flow 7

entry flow 2

relay flow 1

Findings no anomalies

kebabOf:34
**leaf** · `in 2` · `out 0`
calls: none
called by: [relationsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reference-field-converter-ts), [relationsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reference-field-converter-ts)

relationsOf:68
**relay** · `in 1` · `out 5`
calls: [fieldsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reference-field-converter-ts), [isEdgeList](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reference-field-converter-ts), [isEdgeRef](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reference-field-converter-ts), [kebabOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reference-field-converter-ts), [kebabOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reference-field-converter-ts)
called by: [recordOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reference-field-converter-ts)

isEdgeRef:26
**leaf** · `in 1` · `out 0`
calls: none
called by: [relationsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reference-field-converter-ts)

isEdgeList:30
**leaf** · `in 1` · `out 0`
calls: none
called by: [relationsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reference-field-converter-ts)

fieldsOf:42
**leaf** · `in 1` · `out 0`
calls: none
called by: [relationsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reference-field-converter-ts)

summaryOf:46
**leaf** · `in 1` · `out 0`
calls: none
called by: [recordOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reference-field-converter-ts)

hyphenatedOf:57
**leaf** · `in 1` · `out 0`
calls: none
called by: [relations](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-reference-converter-ts)

titleOf:61
**leaf** · `in 1` · `out 0`
calls: none
called by: [nameOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reference-field-converter-ts)

recordOf:85
**entry** · `in 0` · `out 2`
calls: [relationsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reference-field-converter-ts), [summaryOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reference-field-converter-ts)
called by: none

nameOf:80
**entry** · `in 0` · `out 1`
calls: [titleOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reference-field-converter-ts)
called by: none

HYPHEN:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

UNDERSCORE:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SPACE:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

UPPER:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SKIPPED_FIELDS:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SUMMARY_FIELDS:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

out:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

held:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

value:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

name:81
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 277 steps

### Syntax kinds

identifier 117

arguments 31

string 29

string_fragment 28

call_expression 28

property_identifier 28

type_annotation 23

predefined_type 22

### Once only

program 1

generic_type 1

type_arguments 1

subscript_expression 1

expression_statement 1

augmented_assignment_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.bcfafd6324bd64bd3ccef9c4e83667a0db63dc593f277b0a4ff5246d2694ea20.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [converters](#folder-build-scripts-core-converters)

## report.converter.ts

- Subject: report
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 86

Blank lines 9

Bytes 3303

Definitions 14

Exported 7

Callable 8

Call edges 5

isolated flow 8

relay flow 4

leaf flow 2

Findings no anomalies

definitionKey:8
**leaf** · `in 2` · `out 0`
calls: none
called by: [definitionView](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-report-converter-ts), [flaggedOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-report-converter-ts)

tally:70
**leaf** · `in 2` · `out 0`
calls: none
called by: [fileStatsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-report-converter-ts), [fileStatsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-report-converter-ts)

fileStatsOf:78
**relay** · `in 1` · `out 2`
calls: [tally](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-report-converter-ts), [tally](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-report-converter-ts)
called by: [fileOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-anatomy-converter-ts)

definitionView:17
**relay** · `in 1` · `out 1`
calls: [definitionKey](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-report-converter-ts)
called by: [definitionsByFile](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-report-converter-ts)

definitionsByFile:35
**relay** · `in 1` · `out 1`
calls: [definitionView](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-report-converter-ts)
called by: [lookupsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-anatomy-index-converter-ts)

flaggedOf:56
**relay** · `in 1` · `out 1`
calls: [definitionKey](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-report-converter-ts)
called by: [lookupsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-anatomy-index-converter-ts)

KEY_SEPARATOR:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CYCLE_KIND:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

refOf:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

cut:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

byFile:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

findingView:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

flagged:57
**isolated** · `in 0` · `out 0`
calls: none
called by: none

counts:71
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 330 steps

### Syntax kinds

identifier 128

property_identifier 86

member_expression 54

pair 32

type_annotation 21

arguments 20

call_expression 18

type_identifier 17

### Once only

program 1

spread_element 1

if_statement 1

else_clause 1

assignment_expression 1

shorthand_property_identifier 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.61afc4377dd7a7edbc572b2547d91372529ec24b8a683d2322c20b9efd9d7be6.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [converters](#folder-build-scripts-core-converters)

## route.converter.ts

- Subject: route
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 49

Blank lines 7

Bytes 2579

Definitions 16

Exported 13

Callable 6

Call edges 6

isolated flow 10

leaf flow 3

relay flow 2

entry flow 1

Findings no anomalies

hasText:9
**leaf** · `in 2` · `out 0`
calls: none
called by: [isStamp](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-route-converter-ts), [isStamp](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-route-converter-ts)

latestStamp:31
**leaf** · `in 2` · `out 0`
calls: none
called by: [siteBuildOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-catalog-converter-ts), [writeDiscovery](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-page-persistence-ts)

fingerprint:49
**leaf** · `in 2` · `out 0`
calls: none
called by: [surfacesKey](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-chapter-coordinator-ts), [surfacesKey](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-chapter-coordinator-ts)

parseLedger:17
**relay** · `in 1` · `out 3`
calls: [ledgerNotObject](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-route-strings-ts), [malformedStamps](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-route-strings-ts), [isStamp](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-route-converter-ts)
called by: [readLedger](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-route-persistence-ts)

isStamp:13
**relay** · `in 1` · `out 2`
calls: [hasText](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-route-converter-ts), [hasText](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-route-converter-ts)
called by: [parseLedger](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-route-converter-ts)

routeFingerprint:36
**entry** · `in 0` · `out 1`
calls: [renderRoutePayload](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-site-formatter-ts)
called by: none

SAMPLE_LENGTH:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parsed:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

malformed:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

dates:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

stampRoutes:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

today:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

next:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

stamps:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

held:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lastmod:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 275 steps

### Syntax kinds

identifier 119

property_identifier 30

arguments 29

member_expression 27

call_expression 26

type_annotation 19

lexical_declaration 16

variable_declarator 16

### Once only

program 1

array_pattern 1

tuple_type 1

union_type 1

literal_type 1

undefined 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.0d92a4f2b69685c6fe696864fd5fec3e86326560d6fd12ea0988816191734e43.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [converters](#folder-build-scripts-core-converters)

## schema.converter.ts

- Subject: schema
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 99

Blank lines 9

Bytes 4267

Definitions 24

Exported 16

Callable 9

Call edges 7

isolated flow 16

leaf flow 4

relay flow 4

Findings no anomalies

isObjectValue:48
**leaf** · `in 4` · `out 0`
calls: none
called by: [fieldBlock](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-data-formatter-ts), [itemText](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-data-formatter-ts), [schemaOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-catalog-kind-validator-ts), [instanceDefects](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-schema-validator-ts)

add:72
**relay** · `in 2` · `out 2`
calls: [data](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-schema-converter-ts), [data](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-schema-converter-ts)
called by: [samplesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-schema-converter-ts), [samplesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-schema-converter-ts)

data:98
**leaf** · `in 2` · `out 0`
calls: none
called by: [add](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-schema-converter-ts), [add](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-schema-converter-ts)

inferSchema:52
**relay** · `in 1` · `out 2`
calls: [objectSchema](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-schema-converter-ts), [typesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-schema-converter-ts)
called by: [objectSchema](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-schema-converter-ts)

samplesOf:70
**relay** · `in 1` · `out 2`
calls: [add](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-schema-converter-ts), [add](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-schema-converter-ts)
called by: [closeCatalog](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-catalog-index-coordinator-ts)

objectSchema:34
**relay** · `in 1` · `out 1`
calls: [inferSchema](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-schema-converter-ts)
called by: [inferSchema](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-schema-converter-ts)

typesOf:25
**leaf** · `in 1` · `out 0`
calls: none
called by: [inferSchema](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-schema-converter-ts)

schemaLeaves:93
**leaf** · `in 1` · `out 0`
calls: none
called by: [closeCatalog](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-catalog-index-coordinator-ts)

SCHEMA_REF:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

typeOf:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

types:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sorted:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

keys:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

properties:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

required:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

objects:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

arrays:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

inferredKindOf:62
**isolated** · `in 0` · `out 0`
calls: none
called by: none

samples:71
**isolated** · `in 0` · `out 0`
calls: none
called by: none

kind:73
**isolated** · `in 0` · `out 0`
calls: none
called by: none

held:77
**isolated** · `in 0` · `out 0`
calls: none
called by: none

address:95
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ref:96
**isolated** · `in 0` · `out 0`
calls: none
called by: none

title:97
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 442 steps

### Syntax kinds

identifier 181

property_identifier 51

arguments 48

call_expression 45

member_expression 40

lexical_declaration 25

variable_declarator 25

required_parameter 25

### Once only

program 1

literal_type 1

function_type 1

undefined 1

else_clause 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.0451e44b7c20447d0ad4e3db7647f387eec053842109be2d670f8a9443ffb610.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [converters](#folder-build-scripts-core-converters)

## search.converter.ts

- Subject: search
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 111

Blank lines 10

Bytes 4535

Definitions 16

Exported 12

Callable 8

Call edges 1

isolated flow 15

entry flow 1

Findings no anomalies

queryLeaf:102
**entry** · `in 0` · `out 1`
calls: [queryIndex](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts)
called by: none

QUERY_REF:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Words:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

searchSections:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

index:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

searchRulesOf:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

byPosition:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sectionEntries:58
**isolated** · `in 0` · `out 0`
calls: none
called by: none

identity:64
**isolated** · `in 0` · `out 0`
calls: none
called by: none

position:65
**isolated** · `in 0` · `out 0`
calls: none
called by: none

recordEntries:71
**isolated** · `in 0` · `out 0`
calls: none
called by: none

aliases:76
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fileEntries:88
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sortedUnique:98
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ref:103
**isolated** · `in 0` · `out 0`
calls: none
called by: none

data:104
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 420 steps

### Syntax kinds

identifier 151

property_identifier 92

member_expression 59

pair 33

arguments 30

call_expression 29

required_parameter 28

import_specifier 26

### Once only

program 1

type_alias_declaration 1

function_type 1

await_expression 1

object_pattern 1

new_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.97070c50a79ec6100657d94410ca108a1e764604eab00284f7ef9f8de112f4b9.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [converters](#folder-build-scripts-core-converters)

## search.index.converter.ts

- Subject: search
- Concern: converter
- Variant: index
- Layer: processing

### Stats

Files 1

Lines of code 112

Blank lines 7

Bytes 4874

Definitions 27

Exported 4

Callable 6

Call edges 4

isolated flow 23

entry flow 3

leaf flow 1

Findings no anomalies

kindLeaves:79
**leaf** · `in 1` · `out 0`
calls: none
called by: [searchLeaves](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-search-index-converter-ts)

rowParts:58
**entry** · `in 0` · `out 2`
calls: [indexPart](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts), [searchKindIndex](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts)
called by: none

shardLeaf:43
**entry** · `in 0` · `out 1`
calls: [searchShard](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts)
called by: none

searchLeaves:101
**entry** · `in 0` · `out 1`
calls: [kindLeaves](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-search-index-converter-ts)
called by: none

SEARCH_REF:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

KIND_REF:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REF_SEPARATOR:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

COLUMNS:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

POSTING:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

postingsOf:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

counts:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rowOf:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

postings:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

number:61
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ entries, kind }:80
**isolated** · `in 0` · `out 0`
calls: none
called by: none

prefixes:81
**isolated** · `in 0` · `out 0`
calls: none
called by: none

shards:82
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ref:83
**isolated** · `in 0` · `out 0`
calls: none
called by: none

addresses:85
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rows:88
**isolated** · `in 0` · `out 0`
calls: none
called by: none

whole:89
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parted:90
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parts:91
**isolated** · `in 0` · `out 0`
calls: none
called by: none

data:92
**isolated** · `in 0` · `out 0`
calls: none
called by: none

indexes:106
**isolated** · `in 0` · `out 0`
calls: none
called by: none

title:112
**isolated** · `in 0` · `out 0`
calls: none
called by: none

head:113
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 513 steps

### Syntax kinds

identifier 211

property_identifier 80

arguments 43

call_expression 41

pair 41

member_expression 39

lexical_declaration 35

variable_declarator 35

### Once only

program 1

generic_type 1

export_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.58b3cb8d7e31bcc99f250207be0259de242e1fd54f4f01f01790b79d933540f4.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [converters](#folder-build-scripts-core-converters)

## section.converter.ts

- Subject: section
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 172

Blank lines 14

Bytes 8065

Definitions 39

Exported 25

Callable 13

Call edges 8

isolated flow 30

entry flow 4

relay flow 3

leaf flow 2

Findings no anomalies

tabsOf:46
**relay** · `in 5` · `out 2`
calls: [routePath](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-section-converter-ts), [sectionList](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-section-converter-ts)
called by: [isTabbed](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-index-page-converter-ts), [pageRefsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-index-page-converter-ts), [tabIndexPlans](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-index-page-converter-ts), [documentPages](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-section-converter-ts), [sectionPlans](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-section-converter-ts)

routePath:38
**relay** · `in 1` · `out 1`
calls: [noRoute](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-catalog-strings-ts)
called by: [tabsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-section-converter-ts)

sectionLeaves:147
**relay** · `in 1` · `out 1`
calls: [partedSection](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-section-segment-converter-ts)
called by: [buildCatalog](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-catalog-coordinator-ts)

sectionList:34
**leaf** · `in 1` · `out 0`
calls: none
called by: [tabsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-section-converter-ts)

targetsOf:98
**leaf** · `in 1` · `out 0`
calls: none
called by: [linksOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-section-converter-ts)

documentPages:65
**entry** · `in 0` · `out 1`
calls: [tabsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-section-converter-ts)
called by: none

sectionPlans:69
**entry** · `in 0` · `out 1`
calls: [tabsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-section-converter-ts)
called by: none

linksOf:102
**entry** · `in 0` · `out 1`
calls: [targetsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-section-converter-ts)
called by: none

sectionRelations:131
**entry** · `in 0` · `out 1`
calls: [relationGroups](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-link-converter-ts)
called by: none

FRAGMENT:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SECTION_KIND:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HEADING_MARK:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LINE_END:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

isSection:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

route:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ content }:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

id:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

label:52
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sections:61
**isolated** · `in 0` · `out 0`
calls: none
called by: none

withoutHeading:91
**isolated** · `in 0` · `out 0`
calls: none
called by: none

trimmed:92
**isolated** · `in 0` · `out 0`
calls: none
called by: none

end:93
**isolated** · `in 0` · `out 0`
calls: none
called by: none

first:94
**isolated** · `in 0` · `out 0`
calls: none
called by: none

identity:106
**isolated** · `in 0` · `out 0`
calls: none
called by: none

graphOf:114
**isolated** · `in 0` · `out 0`
calls: none
called by: none

graph:115
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sectionEdges:119
**isolated** · `in 0` · `out 0`
calls: none
called by: none

outgoing:120
**isolated** · `in 0` · `out 0`
calls: none
called by: none

incoming:121
**isolated** · `in 0` · `out 0`
calls: none
called by: none

held:124
**isolated** · `in 0` · `out 0`
calls: none
called by: none

folder:136
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tabs:151
**isolated** · `in 0` · `out 0`
calls: none
called by: none

bodies:152
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ identity }:164
**isolated** · `in 0` · `out 0`
calls: none
called by: none

href:165
**isolated** · `in 0` · `out 0`
calls: none
called by: none

data:166
**isolated** · `in 0` · `out 0`
calls: none
called by: none

at:181
**isolated** · `in 0` · `out 0`
calls: none
called by: none

body:182
**isolated** · `in 0` · `out 0`
calls: none
called by: none

leaf:183
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 835 steps

### Syntax kinds

identifier 332

property_identifier 170

member_expression 135

arguments 75

call_expression 69

lexical_declaration 44

variable_declarator 44

required_parameter 38

### Once only

program 1

escape_sequence 1

type_predicate_annotation 1

type_predicate 1

throw_statement 1

function_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.894c851ee83dc6e4ddfe7bd17d32b0cca3dff3ff253f4b2b4b2e75e317548919.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [converters](#folder-build-scripts-core-converters)

## section.segment.converter.ts

- Subject: section
- Concern: converter
- Variant: segment
- Layer: processing

### Stats

Files 1

Lines of code 52

Blank lines 5

Bytes 2806

Definitions 15

Exported 6

Callable 4

Call edges 2

isolated flow 13

entry flow 1

relay flow 1

Findings no anomalies

partedSection:39
**relay** · `in 1` · `out 1`
calls: [serialize](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-stores-catalog-store-ts)
called by: [sectionLeaves](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-section-converter-ts)

subsectionPart:22
**entry** · `in 0` · `out 1`
calls: [renderSectionPart](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-section-formatter-ts)
called by: none

SUBSECTIONS_KEY:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PART_REF_MARK:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

subsectionTitle:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

withoutSubsections:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

title:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ref:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

address:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

whole:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

listed:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parts:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

leaves:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

summaries:48
**isolated** · `in 0` · `out 0`
calls: none
called by: none

data:55
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 291 steps

### Syntax kinds

identifier 123

property_identifier 58

member_expression 40

call_expression 24

arguments 24

pair 18

string 15

lexical_declaration 15

### Once only

program 1

array_pattern 1

export_statement 1

if_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.7d31e57aaf2457897055b86867ba657a2e45e3b13f5825a89b1c02987125ea20.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [converters](#folder-build-scripts-core-converters)

## site.converter.ts

- Subject: site
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 82

Blank lines 11

Bytes 3628

Definitions 17

Exported 6

Callable 10

Call edges 12

isolated flow 7

relay flow 5

leaf flow 3

entry flow 2

Findings no anomalies

tabsIn:21
**relay** · `in 4` · `out 1`
calls: [isTab](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-site-converter-ts)
called by: [tabIdsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-build-converter-ts), [secondaryTabs](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-site-converter-ts), [sectionIdsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-site-converter-ts), [tabsFromDiscovery](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-site-converter-ts)

hasString:13
**leaf** · `in 3` · `out 0`
calls: none
called by: [idsIn](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-site-converter-ts), [isTab](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-site-converter-ts), [isTab](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-site-converter-ts)

idsIn:33
**relay** · `in 2` · `out 2`
calls: [hasSections](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-site-converter-ts), [hasString](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-site-converter-ts)
called by: [sectionIdsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-site-converter-ts), [sectionIdsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-site-converter-ts)

sectionIdsOf:44
**relay** · `in 1` · `out 3`
calls: [idsIn](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-site-converter-ts), [idsIn](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-site-converter-ts), [tabsIn](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-site-converter-ts)
called by: [tabRoutes](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-site-converter-ts)

isTab:17
**relay** · `in 1` · `out 2`
calls: [hasString](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-site-converter-ts), [hasString](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-site-converter-ts)
called by: [tabsIn](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-site-converter-ts)

secondaryTabs:25
**relay** · `in 1` · `out 1`
calls: [tabsIn](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-site-converter-ts)
called by: [tabRoutes](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-site-converter-ts)

hasSections:29
**leaf** · `in 1` · `out 0`
calls: none
called by: [idsIn](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-site-converter-ts)

discover:69
**leaf** · `in 1` · `out 0`
calls: none
called by: [current](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-plugins-site-plugin-ts)

tabRoutes:52
**entry** · `in 0` · `out 2`
calls: [secondaryTabs](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-site-converter-ts), [sectionIdsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-site-converter-ts)
called by: none

tabsFromDiscovery:65
**entry** · `in 0` · `out 1`
calls: [tabsIn](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-site-converter-ts)
called by: none

NamedTab:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tabs:48
**isolated** · `in 0` · `out 0`
calls: none
called by: none

path:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pages:70
**isolated** · `in 0` · `out 0`
calls: none
called by: none

definition:71
**isolated** · `in 0` · `out 0`
calls: none
called by: none

head:72
**isolated** · `in 0` · `out 0`
calls: none
called by: none

routes:83
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 373 steps

### Syntax kinds

identifier 156

property_identifier 66

member_expression 49

call_expression 36

arguments 36

type_annotation 25

binary_expression 23

required_parameter 21

### Once only

program 1

interface_declaration 1

interface_body 1

object_type 1

union_type 1

literal_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.5966b1f88a274e2246acfed155e157e3c5eda05548fdccf4b6d8b6829a3589ff.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [converters](#folder-build-scripts-core-converters)

## snapshot.converter.ts

- Subject: snapshot
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 54

Blank lines 7

Bytes 2240

Definitions 7

Exported 1

Callable 6

Call edges 19

relay flow 6

isolated flow 1

Findings no anomalies

qualifiedFinding:26
**relay** · `in 3` · `out 1`
calls: [qualify](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-anatomy-coordinator-ts)
called by: [qualifiedFile](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-snapshot-converter-ts), [qualifiedFolder](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-snapshot-converter-ts), [qualifiedSnapshot](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-snapshot-converter-ts)

qualifiedRef:12
**relay** · `in 2` · `out 2`
calls: [qualify](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-anatomy-coordinator-ts), [qualify](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-anatomy-coordinator-ts)
called by: [qualifiedDefinition](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-snapshot-converter-ts), [qualifiedDefinition](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-snapshot-converter-ts)

qualifiedDefinition:16
**relay** · `in 1` · `out 4`
calls: [qualifiedRef](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-snapshot-converter-ts), [qualifiedRef](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-snapshot-converter-ts), [qualify](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-anatomy-coordinator-ts), [qualify](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-anatomy-coordinator-ts)
called by: [qualifiedFile](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-snapshot-converter-ts)

qualifiedFile:30
**relay** · `in 1` · `out 4`
calls: [qualifiedDefinition](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-snapshot-converter-ts), [qualifiedFinding](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-snapshot-converter-ts), [qualify](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-anatomy-coordinator-ts), [qualify](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-anatomy-coordinator-ts)
called by: [qualifiedFolder](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-snapshot-converter-ts)

qualifiedFolder:40
**relay** · `in 1` · `out 4`
calls: [qualifiedFile](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-snapshot-converter-ts), [qualifiedFinding](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-snapshot-converter-ts), [qualify](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-anatomy-coordinator-ts), [qualify](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-anatomy-coordinator-ts)
called by: [qualifiedSnapshot](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-snapshot-converter-ts)

qualifiedSnapshot:51
**relay** · `in 1` · `out 4`
calls: [qualifiedFinding](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-snapshot-converter-ts), [qualifiedFolder](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-snapshot-converter-ts), [qualify](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-anatomy-coordinator-ts), [qualify](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-anatomy-coordinator-ts)
called by: [deriveTree](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-anatomy-coordinator-ts)

Qualify:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 267 steps

### Syntax kinds

identifier 105

property_identifier 51

member_expression 30

call_expression 29

arguments 29

required_parameter 22

pair 21

type_identifier 19

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

string 1

string_fragment 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.7d5af4b9937f9212358662ffde1b5be97caafd312d962d90f95111ffa0db92f8.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [converters](#folder-build-scripts-core-converters)

## source.converter.ts

- Subject: source
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 160

Blank lines 11

Bytes 7341

Definitions 31

Exported 17

Callable 11

Call edges 7

isolated flow 23

leaf flow 5

entry flow 3

Findings no anomalies

fileLinks:79
**leaf** · `in 2` · `out 0`
calls: none
called by: [relationsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-source-converter-ts), [relationsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-source-converter-ts)

filesOf:50
**leaf** · `in 1` · `out 0`
calls: none
called by: [sourceFiles](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-source-converter-ts)

summaryOf:54
**leaf** · `in 1` · `out 0`
calls: none
called by: [sourceFiles](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-source-converter-ts)

signatureAt:90
**leaf** · `in 1` · `out 0`
calls: none
called by: [definitionsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-source-converter-ts)

sourceLeaves:135
**leaf** · `in 1` · `out 0`
calls: none
called by: [buildCatalog](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-catalog-coordinator-ts)

sourceFiles:59
**entry** · `in 0` · `out 3`
calls: [filesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-source-converter-ts), [summaryOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-source-converter-ts), [sourceLeaf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts)
called by: none

relationsOf:118
**entry** · `in 0` · `out 3`
calls: [relationGroups](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-link-converter-ts), [fileLinks](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-source-converter-ts), [fileLinks](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-source-converter-ts)
called by: none

definitionsOf:95
**entry** · `in 0` · `out 1`
calls: [signatureAt](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-source-converter-ts)
called by: none

LINE_END:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FILE_KIND:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FRAGMENT:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

toolsOf:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

canonicalOf:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

local:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

cut:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

infix:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

anchor:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

definitions:55
**isolated** · `in 0` · `out 0`
calls: none
called by: none

files:84
**isolated** · `in 0` · `out 0`
calls: none
called by: none

held:91
**isolated** · `in 0` · `out 0`
calls: none
called by: none

named:100
**isolated** · `in 0` · `out 0`
calls: none
called by: none

callees:122
**isolated** · `in 0` · `out 0`
calls: none
called by: none

callers:123
**isolated** · `in 0` · `out 0`
calls: none
called by: none

containedIn:124
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ file, identity, tree }:141
**isolated** · `in 0` · `out 0`
calls: none
called by: none

path:142
**isolated** · `in 0` · `out 0`
calls: none
called by: none

text:143
**isolated** · `in 0` · `out 0`
calls: none
called by: none

textAddress:144
**isolated** · `in 0` · `out 0`
calls: none
called by: none

relations:145
**isolated** · `in 0` · `out 0`
calls: none
called by: none

data:146
**isolated** · `in 0` · `out 0`
calls: none
called by: none

markdown:165
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 747 steps

### Syntax kinds

identifier 278

property_identifier 195

member_expression 142

arguments 64

call_expression 63

pair 53

required_parameter 34

type_annotation 32

### Once only

program 1

escape_sequence 1

function_type 1

if_statement 1

template_string 1

new_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.14842a5877c45f019340e4bc7d4332ed1634b91eef769f16da1c86951534a33d.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [converters](#folder-build-scripts-core-converters)

## source.route.converter.ts

- Subject: source
- Concern: converter
- Variant: route
- Layer: processing

### Stats

Files 1

Lines of code 95

Blank lines 9

Bytes 4337

Definitions 17

Exported 3

Callable 8

Call edges 15

isolated flow 9

relay flow 7

leaf flow 1

Findings no anomalies

nameOf:22
**leaf** · `in 3` · `out 0`
calls: none
called by: [folderRoute](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-source-route-converter-ts), [linkOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-source-route-converter-ts), [subjectBase](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-source-route-converter-ts)

alternatesOf:15
**relay** · `in 2` · `out 1`
calls: [missingAlternate](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-page-strings-ts)
called by: [fileRoute](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-source-route-converter-ts), [folderRoute](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-source-route-converter-ts)

subjectBase:31
**relay** · `in 2` · `out 1`
calls: [nameOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-source-route-converter-ts)
called by: [fileRoute](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-source-route-converter-ts), [folderRoute](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-source-route-converter-ts)

folderRoute:64
**relay** · `in 1` · `out 5`
calls: [sourceFolderDescription](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-page-strings-ts), [alternatesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-source-route-converter-ts), [linkOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-source-route-converter-ts), [nameOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-source-route-converter-ts), [subjectBase](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-source-route-converter-ts)
called by: [routesIn](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-source-route-converter-ts)

fileRoute:47
**relay** · `in 1` · `out 4`
calls: [sourceFileDescription](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-page-strings-ts), [alternatesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-source-route-converter-ts), [subjectBase](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-source-route-converter-ts), [sourceLeaf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts)
called by: [routesIn](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-source-route-converter-ts)

routesIn:86
**relay** · `in 1` · `out 2`
calls: [fileRoute](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-source-route-converter-ts), [folderRoute](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-source-route-converter-ts)
called by: [sourceRoutes](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-source-route-converter-ts)

linkOf:27
**relay** · `in 1` · `out 1`
calls: [nameOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-source-route-converter-ts)
called by: [folderRoute](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-source-route-converter-ts)

sourceRoutes:95
**relay** · `in 1` · `out 1`
calls: [routesIn](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-source-route-converter-ts)
called by: [sourceRoutesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-page-coordinator-ts)

TreeScope:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ tab }:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

local:65
**isolated** · `in 0` · `out 0`
calls: none
called by: none

path:66
**isolated** · `in 0` · `out 0`
calls: none
called by: none

address:67
**isolated** · `in 0` · `out 0`
calls: none
called by: none

files:68
**isolated** · `in 0` · `out 0`
calls: none
called by: none

own:87
**isolated** · `in 0` · `out 0`
calls: none
called by: none

scope:100
**isolated** · `in 0` · `out 0`
calls: none
called by: none

top:101
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 473 steps

### Syntax kinds

identifier 180

property_identifier 107

member_expression 79

arguments 42

call_expression 41

type_annotation 30

type_identifier 27

required_parameter 27

### Once only

program 1

interface_declaration 1

interface_body 1

if_statement 1

throw_statement 1

new_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.2ebe3391bf407b579fa3551fc9f7805cf91972cabd055c96ac1613bf4f7988db.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [converters](#folder-build-scripts-core-converters)

## specifier.converter.ts

- Subject: specifier
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 37

Blank lines 5

Bytes 1831

Definitions 14

Exported 4

Callable 4

Call edges 1

isolated flow 12

entry flow 1

leaf flow 1

Findings no anomalies

edgeOf:24
**leaf** · `in 1` · `out 0`
calls: none
called by: [importEdgesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-specifier-converter-ts)

importEdgesOf:29
**entry** · `in 0` · `out 1`
calls: [edgeOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-specifier-converter-ts)
called by: none

KEY_SEPARATOR:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PATH_SEPARATOR:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

containerOfPath:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fileEdges:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

from:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

bindings:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

target:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

to:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

cut:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

resolve:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

counts:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

keys:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 226 steps

### Syntax kinds

identifier 93

property_identifier 30

member_expression 28

arguments 26

call_expression 24

lexical_declaration 15

variable_declarator 15

required_parameter 14

### Once only

program 1

unary_expression 1

null 1

object 1

shorthand_property_identifier 1

export_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.d3524572cb0507be74e42255e1710a9883583f10d39f3bcdc4420d5da847d537.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [converters](#folder-build-scripts-core-converters)

## structure.converter.ts

- Subject: structure
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 60

Blank lines 6

Bytes 2647

Definitions 16

Exported 13

Callable 6

Call edges 9

isolated flow 11

leaf flow 4

relay flow 1

Findings no anomalies

total:48
**leaf** · `in 9` · `out 0`
calls: none
called by: [sumStats](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-structure-converter-ts), [sumStats](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-structure-converter-ts), [sumStats](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-structure-converter-ts), [sumStats](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-structure-converter-ts), [sumStats](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-structure-converter-ts), [sumStats](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-structure-converter-ts), [sumStats](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-structure-converter-ts), [sumStats](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-structure-converter-ts), [sumStats](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-structure-converter-ts)

sumStats:45
**relay** · `in 2` · `out 9`
calls: [total](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-structure-converter-ts), [total](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-structure-converter-ts), [total](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-structure-converter-ts), [total](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-structure-converter-ts), [total](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-structure-converter-ts), [total](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-structure-converter-ts), [total](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-structure-converter-ts), [total](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-structure-converter-ts), [total](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-structure-converter-ts)
called by: [folderOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-anatomy-converter-ts), [anatomyMeasures](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-metric-converter-ts)

tallyOf:35
**leaf** · `in 2` · `out 0`
calls: none
called by: [summed](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-metric-converter-ts), [summed](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-metric-converter-ts)

fileLayerOf:23
**leaf** · `in 1` · `out 0`
calls: none
called by: [fileOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-anatomy-converter-ts)

folderLayerOf:27
**leaf** · `in 1` · `out 0`
calls: none
called by: [folderOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-anatomy-converter-ts)

NAME_SEPARATOR:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MIN_SLOT_SEGMENTS:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ROLE_CONCERN:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

slotsOf:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

segments:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

concern:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

subject:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

middle:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tag:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

flows:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

findings:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 301 steps

### Syntax kinds

identifier 122

property_identifier 40

member_expression 29

call_expression 25

arguments 25

required_parameter 20

formal_parameters 19

lexical_declaration 17

### Once only

program 1

undefined 1

array_pattern 1

expression_statement 1

assignment_expression 1

function_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.52c83b08098a405b31a5d4e812e883de21465785c7ef46700aaa0324aa264a01.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [converters](#folder-build-scripts-core-converters)

## style.converter.ts

- Subject: style
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 191

Blank lines 16

Bytes 7646

Definitions 70

Exported 13

Callable 14

Call edges 10

isolated flow 60

relay flow 4

entry flow 3

leaf flow 3

Findings no anomalies

hoistTag:135
**relay** · `in 1` · `out 2`
calls: [prioritize](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-style-converter-ts), [withClass](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-style-converter-ts)
called by: [liftAttributes](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-style-converter-ts)

liftAttributes:172
**relay** · `in 1` · `out 2`
calls: [serializeTag](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-markup-converter-ts), [hoistTag](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-style-converter-ts)
called by: [hoistStyles](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-style-converter-ts)

splitDeclarations:94
**relay** · `in 1` · `out 1`
calls: [nextQuote](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-markup-converter-ts)
called by: [prioritize](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-style-converter-ts)

prioritize:117
**relay** · `in 1` · `out 1`
calls: [splitDeclarations](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-style-converter-ts)
called by: [hoistTag](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-style-converter-ts)

render:46
**leaf** · `in 1` · `out 0`
calls: none
called by: [addOne](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-stores-catalog-store-ts)

renameDerived:86
**leaf** · `in 1` · `out 0`
calls: none
called by: [liftBlocks](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-style-converter-ts)

withClass:123
**leaf** · `in 1` · `out 0`
calls: none
called by: [hoistTag](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-style-converter-ts)

rootIdOf:143
**entry** · `in 0` · `out 2`
calls: [parseTag](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-markup-converter-ts), [attributeOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-selectors-markup-selector-ts)
called by: none

liftBlocks:149
**entry** · `in 0` · `out 1`
calls: [renameDerived](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-style-converter-ts)
called by: none

hoistStyles:199
**entry** · `in 0` · `out 1`
calls: [liftAttributes](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-style-converter-ts)
called by: none

TAG_OPEN:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

STYLE_OPEN:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

STYLE_CLOSE:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

STYLE_ATTRIBUTE:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CLASS_ATTRIBUTE:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ID_ATTRIBUTE:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ROOT_TAG:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

VECTOR_CLASS:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RULE_CLASS_PREFIX:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ID_MARK:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CLASS_MARK:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SPACE:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LINE_END:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DECLARATION_END:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

IMPORTANT:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RULE_OPEN:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RULE_CLOSE:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GROUP_OPEN:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GROUP_CLOSE:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NON_ELEMENT_OPENERS:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

IDENTIFIER_CHARS:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Sheet:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

blocks:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

classes:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

addBlock:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

classFor:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

known:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

created:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rules:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

identifierEnd:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rescope:62
**isolated** · `in 0` · `out 0`
calls: none
called by: none

needle:63
**isolated** · `in 0` · `out 0`
calls: none
called by: none

found:71
**isolated** · `in 0` · `out 0`
calls: none
called by: none

end:75
**isolated** · `in 0` · `out 0`
calls: none
called by: none

suffix:76
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parts:95
**isolated** · `in 0` · `out 0`
calls: none
called by: none

depth:96
**isolated** · `in 0` · `out 0`
calls: none
called by: none

quote:97
**isolated** · `in 0` · `out 0`
calls: none
called by: none

start:98
**isolated** · `in 0` · `out 0`
calls: none
called by: none

char:100
**isolated** · `in 0` · `out 0`
calls: none
called by: none

wasQuoted:101
**isolated** · `in 0` · `out 0`
calls: none
called by: none

present:124
**isolated** · `in 0` · `out 0`
calls: none
called by: none

attributes:125
**isolated** · `in 0` · `out 0`
calls: none
called by: none

style:136
**isolated** · `in 0` · `out 0`
calls: none
called by: none

stripped:137
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rooted:138
**isolated** · `in 0` · `out 0`
calls: none
called by: none

declarations:139
**isolated** · `in 0` · `out 0`
calls: none
called by: none

derived:150
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rescoped:161
**isolated** · `in 0` · `out 0`
calls: none
called by: none

out:173
**isolated** · `in 0` · `out 0`
calls: none
called by: none

at:174
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rootSeen:175
**isolated** · `in 0` · `out 0`
calls: none
called by: none

open:177
**isolated** · `in 0` · `out 0`
calls: none
called by: none

close:181
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tag:187
**isolated** · `in 0` · `out 0`
calls: none
called by: none

isRoot:188
**isolated** · `in 0` · `out 0`
calls: none
called by: none

touched:190
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sheet:200
**isolated** · `in 0` · `out 0`
calls: none
called by: none

vectors:201
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lifted:203
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 882 steps

### Syntax kinds

identifier 401

property_identifier 95

arguments 82

member_expression 82

lexical_declaration 76

variable_declarator 76

call_expression 74

binary_expression 70

### Once only

program 1

escape_sequence 1

class_declaration 1

class_body 1

for_statement 1

false 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.9d8c82925bb9ccaac66360c77c24866f3488215f9bfe69d94c143ac9c38082b9.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [converters](#folder-build-scripts-core-converters)

## surface.converter.ts

- Subject: surface
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 88

Blank lines 11

Bytes 3336

Definitions 21

Exported 16

Callable 8

Call edges 1

isolated flow 18

leaf flow 2

relay flow 1

Findings no anomalies

venueView:51
**relay** · `in 1` · `out 1`
calls: [isViewLine](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-surface-converter-ts)
called by: [venueLines](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-adapters-surface-adapter-ts)

isViewLine:41
**leaf** · `in 1` · `out 0`
calls: none
called by: [venueView](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-surface-converter-ts)

appendLine:84
**leaf** · `in 1` · `out 0`
calls: none
called by: [runWrite](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-adapters-surface-adapter-ts)

QUOTE:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SPACE:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

changedRegion:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

shorter:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

prefix:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

suffix:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

to:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ViewPlace:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tail:52
**isolated** · `in 0` · `out 0`
calls: none
called by: none

kept:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fenced:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

inRecord:55
**isolated** · `in 0` · `out 0`
calls: none
called by: none

afterKept:56
**isolated** · `in 0` · `out 0`
calls: none
called by: none

markedLines:69
**isolated** · `in 0` · `out 0`
calls: none
called by: none

quoted:76
**isolated** · `in 0` · `out 0`
calls: none
called by: none

commandLine:80
**isolated** · `in 0` · `out 0`
calls: none
called by: none

recordingsOf:88
**isolated** · `in 0` · `out 0`
calls: none
called by: none

grouped:92
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 349 steps

### Syntax kinds

identifier 155

property_identifier 46

member_expression 36

binary_expression 31

type_annotation 27

required_parameter 21

arguments 21

lexical_declaration 20

### Once only

program 1

interface_declaration 1

interface_body 1

true 1

for_in_statement 1

generic_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.1316b79d0d78b53f75e6619ab98cc0bbb33800c556abc9250503b631cea5d28c.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [converters](#folder-build-scripts-core-converters)

## tab.converter.ts

- Subject: tab
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 10

Blank lines 1

Bytes 584

Definitions 2

Exported 2

Callable 1

Call edges 0

isolated flow 2

Findings no anomalies

pageTabsOf:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tabs:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 75 steps

### Syntax kinds

identifier 28

property_identifier 13

member_expression 10

call_expression 8

arguments 8

required_parameter 7

import_specifier 4

formal_parameters 4

### Once only

program 1

export_statement 1

function_expression 1

predefined_type 1

statement_block 1

spread_element 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.22470603709a21d9927037ad6a34aebe1d2369c06201ddb4eb2a92f14c84200f.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [converters](#folder-build-scripts-core-converters)

## view.converter.ts

- Subject: view
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 28

Blank lines 5

Bytes 1423

Definitions 8

Exported 8

Callable 5

Call edges 0

isolated flow 6

leaf flow 2

Findings no anomalies

distinctsOf:28
**leaf** · `in 4` · `out 0`
calls: none
called by: [categoriesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-grammar-converter-ts), [termView](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-lexicon-converter-ts), [contractView](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-converter-ts), [principleView](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-converter-ts)

exemplarOf:10
**leaf** · `in 3` · `out 0`
calls: none
called by: [termView](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-lexicon-converter-ts), [contractView](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-converter-ts), [principleView](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-converter-ts)

orNull:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

groupBy:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

groups:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

key:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

layerRef:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

layer:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 140 steps

### Syntax kinds

identifier 54

type_annotation 17

property_identifier 15

member_expression 11

type_identifier 11

predefined_type 9

required_parameter 9

arguments 9

### Once only

program 1

number 1

type_parameters 1

type_parameter 1

tuple_type 1

new_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.cc392ca85eab8dd2f9dccf001b138f9a447db9d04d0919e9423b32fffb96c2bd.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [converters](#folder-build-scripts-core-converters)

## vocabulary.converter.ts

- Subject: vocabulary
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 186

Blank lines 16

Bytes 7710

Definitions 37

Exported 9

Callable 16

Call edges 29

isolated flow 23

leaf flow 6

relay flow 5

entry flow 3

Findings no anomalies

phrasesOf:109
**leaf** · `in 8` · `out 0`
calls: none
called by: [aliasPhrasesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-vocabulary-converter-ts), [aliasPhrasesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-vocabulary-converter-ts), [aliasPhrasesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-vocabulary-converter-ts), [pagPhrases](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-vocabulary-converter-ts), [pagPhrases](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-vocabulary-converter-ts), [pagPhrases](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-vocabulary-converter-ts), [pagPhrases](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-vocabulary-converter-ts), [reasonPhrases](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-vocabulary-converter-ts)

pagRef:138
**relay** · `in 4` · `out 1`
calls: [pagAnchor](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-ontology-resolver-ts)
called by: [pagPhrases](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-vocabulary-converter-ts), [pagPhrases](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-vocabulary-converter-ts), [pagPhrases](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-vocabulary-converter-ts), [pagPhrases](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-vocabulary-converter-ts)

admit:168
**leaf** · `in 4` · `out 0`
calls: none
called by: [vocabularyOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-vocabulary-converter-ts), [vocabularyOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-vocabulary-converter-ts), [vocabularyOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-vocabulary-converter-ts), [vocabularyOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-vocabulary-converter-ts)

reasonEntry:89
**relay** · `in 2` · `out 1`
calls: [reasonAnchor](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-ontology-resolver-ts)
called by: [reasonEntries](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-vocabulary-converter-ts), [reasonEntries](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-vocabulary-converter-ts)

layerOf:174
**leaf** · `in 2` · `out 0`
calls: none
called by: [vocabularyOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-vocabulary-converter-ts), [vocabularyOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-vocabulary-converter-ts)

pagPhrases:142
**relay** · `in 1` · `out 8`
calls: [pagRef](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-vocabulary-converter-ts), [pagRef](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-vocabulary-converter-ts), [pagRef](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-vocabulary-converter-ts), [pagRef](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-vocabulary-converter-ts), [phrasesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-vocabulary-converter-ts), [phrasesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-vocabulary-converter-ts), [phrasesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-vocabulary-converter-ts), [phrasesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-vocabulary-converter-ts)
called by: [aliasPhrasesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-vocabulary-converter-ts)

reasonEntries:100
**relay** · `in 1` · `out 2`
calls: [reasonEntry](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-vocabulary-converter-ts), [reasonEntry](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-vocabulary-converter-ts)
called by: [vocabularyOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-vocabulary-converter-ts)

reasonPhrases:113
**relay** · `in 1` · `out 2`
calls: [phrasesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-vocabulary-converter-ts), [reasonAnchor](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-ontology-resolver-ts)
called by: [aliasPhrasesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-vocabulary-converter-ts)

isCode:33
**leaf** · `in 1` · `out 0`
calls: none
called by: [splitName](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-vocabulary-converter-ts)

principleEntries:72
**leaf** · `in 1` · `out 0`
calls: none
called by: [vocabularyOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-vocabulary-converter-ts)

termEntries:83
**leaf** · `in 1` · `out 0`
calls: none
called by: [vocabularyOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-vocabulary-converter-ts)

vocabularyOf:165
**entry** · `in 0` · `out 9`
calls: [admit](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-vocabulary-converter-ts), [admit](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-vocabulary-converter-ts), [admit](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-vocabulary-converter-ts), [admit](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-vocabulary-converter-ts), [layerOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-vocabulary-converter-ts), [layerOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-vocabulary-converter-ts), [principleEntries](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-vocabulary-converter-ts), [reasonEntries](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-vocabulary-converter-ts), [termEntries](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-vocabulary-converter-ts)
called by: none

aliasPhrasesOf:155
**entry** · `in 0` · `out 5`
calls: [pagPhrases](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-vocabulary-converter-ts), [phrasesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-vocabulary-converter-ts), [phrasesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-vocabulary-converter-ts), [phrasesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-vocabulary-converter-ts), [reasonPhrases](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-vocabulary-converter-ts)
called by: none

splitName:46
**entry** · `in 0` · `out 1`
calls: [isCode](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-vocabulary-converter-ts)
called by: none

PAREN_OPEN:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAREN_CLOSE:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SPACE:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CODE_LIMIT:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

UPPER:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

KEY_SAFE:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

capitals:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

open:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

close:48
**isolated** · `in 0` · `out 0`
calls: none
called by: none

inner:52
**isolated** · `in 0` · `out 0`
calls: none
called by: none

plain:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

keyOf:57
**isolated** · `in 0` · `out 0`
calls: none
called by: none

layerLabels:68
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ref:77
**isolated** · `in 0` · `out 0`
calls: none
called by: none

phrases:79
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ code, plain }:84
**isolated** · `in 0` · `out 0`
calls: none
called by: none

base:85
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Aliased:107
**isolated** · `in 0` · `out 0`
calls: none
called by: none

kinds:114
**isolated** · `in 0` · `out 0`
calls: none
called by: none

labels:166
**isolated** · `in 0` · `out 0`
calls: none
called by: none

held:167
**isolated** · `in 0` · `out 0`
calls: none
called by: none

key:169
**isolated** · `in 0` · `out 0`
calls: none
called by: none

layerId:175
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 857 steps

### Syntax kinds

identifier 350

property_identifier 140

member_expression 117

arguments 111

call_expression 109

type_annotation 43

lexical_declaration 39

variable_declarator 39

### Once only

program 1

generic_type 1

type_alias_declaration 1

undefined 1

parenthesized_type 1

tuple_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.099def6c5b52fcd163cec565d48957343cf146a1f7686446bfb3368256c52bd1.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [converters](#folder-build-scripts-core-converters)

## walk.converter.ts

- Subject: walk
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 91

Blank lines 11

Bytes 3952

Definitions 30

Exported 12

Callable 10

Call edges 5

isolated flow 21

relay flow 5

leaf flow 4

Findings no anomalies

walkRefOf:24
**relay** · `in 2` · `out 1`
calls: [writeCells](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-walk-converter-ts)
called by: [fileWalkOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-walk-converter-ts), [folderWalkOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-walk-converter-ts)

writeCells:19
**leaf** · `in 2` · `out 0`
calls: none
called by: [qualifyCells](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-walk-converter-ts), [walkRefOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-walk-converter-ts)

recordsAssetOf:97
**leaf** · `in 2` · `out 0`
calls: none
called by: [withRecords](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-anatomy-converter-ts), [withRecords](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-anatomy-converter-ts)

folderWalkOf:37
**relay** · `in 1` · `out 1`
calls: [walkRefOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-walk-converter-ts)
called by: [folderOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-anatomy-converter-ts)

fileWalkOf:49
**relay** · `in 1` · `out 1`
calls: [walkRefOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-walk-converter-ts)
called by: [fileOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-anatomy-converter-ts)

qualifyCells:66
**relay** · `in 1` · `out 1`
calls: [writeCells](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-walk-converter-ts)
called by: [qualifyWalks](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-walk-converter-ts)

qualifyWalks:75
**relay** · `in 1` · `out 1`
calls: [qualifyCells](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-walk-converter-ts)
called by: [deriveTree](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-anatomy-coordinator-ts)

sourceOf:60
**leaf** · `in 1` · `out 0`
calls: none
called by: [fileOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-anatomy-converter-ts)

referencesAssetOf:90
**leaf** · `in 1` · `out 0`
calls: none
called by: [withReferences](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-anatomy-converter-ts)

WALK_PREFIX:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

VECTOR_SUFFIX:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CELLS_SUFFIX:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SOURCE_PREFIX:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SOURCE_SUFFIX:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REFERENCES_PREFIX:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RECORDS_PREFIX:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAGE_SEPARATOR:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PATH_SEPARATOR:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ROOT_PAGE:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

stem:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

vectorName:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

cellsName:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pageIdOf:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

id:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

vector:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

walk:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

held:67
**isolated** · `in 0` · `out 0`
calls: none
called by: none

cells:71
**isolated** · `in 0` · `out 0`
calls: none
called by: none

text:98
**isolated** · `in 0` · `out 0`
calls: none
called by: none

name:99
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 428 steps

### Syntax kinds

identifier 192

property_identifier 43

type_annotation 38

member_expression 38

lexical_declaration 33

variable_declarator 33

call_expression 31

arguments 31

### Once only

program 1

shorthand_property_identifier 1

array 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.42eb710e45227e8b1414b059e5a635d9c39a2e88d5fbe1e1b2391dd4c817e635.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core)

## coordinators

A **concern** on the **application** layer holding **17** files, **1579** lines of code, **348** definitions and **164** call edges.

### Stats

Files 17

Lines of code 1579

Blank lines 93

Bytes 73499

Definitions 348

Exported 196

Callable 83

Call edges 164

isolated flow 278

relay flow 29

entry flow 25

leaf flow 16

Findings no anomalies

the folder's walk 6711 steps

### Files

[anatomy.coordinator.ts](#file-build-scripts-core-coordinators-anatomy-coordinator-ts)

- Subject: anatomy
- Concern: coordinator
- Layer: application
- 129 lines of code
- 24 definitions
- 14 call edges

[catalog.coordinator.ts](#file-build-scripts-core-coordinators-catalog-coordinator-ts)

- Subject: catalog
- Concern: coordinator
- Layer: application
- 175 lines of code
- 43 definitions
- 12 call edges

[catalog.index.coordinator.ts](#file-build-scripts-core-coordinators-catalog-index-coordinator-ts)

- Subject: catalog
- Concern: coordinator
- Variant: index
- Layer: application
- 75 lines of code
- 27 definitions
- 11 call edges

[chapter.coordinator.ts](#file-build-scripts-core-coordinators-chapter-coordinator-ts)

- Subject: chapter
- Concern: coordinator
- Layer: application
- 26 lines of code
- 7 definitions
- 5 call edges

[config.coordinator.ts](#file-build-scripts-core-coordinators-config-coordinator-ts)

- Subject: config
- Concern: coordinator
- Layer: application
- 71 lines of code
- 13 definitions
- 0 call edges

[diagram.coordinator.ts](#file-build-scripts-core-coordinators-diagram-coordinator-ts)

- Subject: diagram
- Concern: coordinator
- Layer: application
- 171 lines of code
- 40 definitions
- 17 call edges

[graph.coordinator.ts](#file-build-scripts-core-coordinators-graph-coordinator-ts)

- Subject: graph
- Concern: coordinator
- Layer: application
- 169 lines of code
- 32 definitions
- 13 call edges

[icons.coordinator.ts](#file-build-scripts-core-coordinators-icons-coordinator-ts)

- Subject: icons
- Concern: coordinator
- Layer: application
- 14 lines of code
- 2 definitions
- 3 call edges

[learning.coordinator.ts](#file-build-scripts-core-coordinators-learning-coordinator-ts)

- Subject: learning
- Concern: coordinator
- Layer: application
- 14 lines of code
- 2 definitions
- 1 call edges

[link.coordinator.ts](#file-build-scripts-core-coordinators-link-coordinator-ts)

- Subject: link
- Concern: coordinator
- Layer: application
- 94 lines of code
- 22 definitions
- 6 call edges

[metric.coordinator.ts](#file-build-scripts-core-coordinators-metric-coordinator-ts)

- Subject: metric
- Concern: coordinator
- Layer: application
- 17 lines of code
- 3 definitions
- 1 call edges

[ontology.coordinator.ts](#file-build-scripts-core-coordinators-ontology-coordinator-ts)

- Subject: ontology
- Concern: coordinator
- Layer: application
- 37 lines of code
- 13 definitions
- 5 call edges

[page.coordinator.ts](#file-build-scripts-core-coordinators-page-coordinator-ts)

- Subject: page
- Concern: coordinator
- Layer: application
- 85 lines of code
- 17 definitions
- 6 call edges

[payload.coordinator.ts](#file-build-scripts-core-coordinators-payload-coordinator-ts)

- Subject: payload
- Concern: coordinator
- Layer: application
- 134 lines of code
- 28 definitions
- 16 call edges

[server.coordinator.ts](#file-build-scripts-core-coordinators-server-coordinator-ts)

- Subject: server
- Concern: coordinator
- Layer: application
- 73 lines of code
- 13 definitions
- 6 call edges

[surface.coordinator.ts](#file-build-scripts-core-coordinators-surface-coordinator-ts)

- Subject: surface
- Concern: coordinator
- Layer: application
- 118 lines of code
- 31 definitions
- 12 call edges

[validation.coordinator.ts](#file-build-scripts-core-coordinators-validation-coordinator-ts)

- Subject: validation
- Concern: coordinator
- Layer: application
- 177 lines of code
- 31 definitions
- 36 call edges

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [coordinators](#folder-build-scripts-core-coordinators)

## anatomy.coordinator.ts

- Subject: anatomy
- Concern: coordinator
- Layer: application

### Stats

Files 1

Lines of code 129

Blank lines 3

Bytes 6242

Definitions 24

Exported 16

Callable 4

Call edges 14

isolated flow 20

entry flow 3

leaf flow 1

Findings no anomalies

qualify:68
**leaf** · `in 11` · `out 0`
calls: none
called by: [qualifiedDefinition](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-snapshot-converter-ts), [qualifiedDefinition](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-snapshot-converter-ts), [qualifiedFile](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-snapshot-converter-ts), [qualifiedFile](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-snapshot-converter-ts), [qualifiedFinding](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-snapshot-converter-ts), [qualifiedFolder](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-snapshot-converter-ts), [qualifiedFolder](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-snapshot-converter-ts), [qualifiedRef](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-snapshot-converter-ts), [qualifiedRef](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-snapshot-converter-ts), [qualifiedSnapshot](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-snapshot-converter-ts), [qualifiedSnapshot](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-snapshot-converter-ts)

buildAnatomy:75
**entry** · `in 0` · `out 9`
calls: [lostReferencesLine](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-anatomy-strings-ts), [exactReferencesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-baseline-converter-ts), [extractConfigs](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-config-coordinator-ts), [renderAnatomy](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-anatomy-formatter-ts), [renderAnatomyMeasures](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-anatomy-formatter-ts), [replaceFolderFiles](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-asset-persistence-ts), [replaceFolderFiles](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-asset-persistence-ts), [persistBaseline](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-baseline-persistence-ts), [persistTreeDeclarations](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-tree-persistence-ts)
called by: none

deriveAnatomy:120
**entry** · `in 0` · `out 3`
calls: [anatomyLine](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-anatomy-strings-ts), [treeSummaryLine](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-anatomy-strings-ts), [countFolders](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-anatomy-converter-ts)
called by: none

deriveTree:37
**entry** · `in 0` · `out 2`
calls: [qualifiedSnapshot](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-snapshot-converter-ts), [qualifyWalks](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-walk-converter-ts)
called by: none

moduleDir:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

report:42
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ built, entries }:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tree:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ repository, tab }:60
**isolated** · `in 0` · `out 0`
calls: none
called by: none

linked:61
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pruned:79
**isolated** · `in 0` · `out 0`
calls: none
called by: none

scope:80
**isolated** · `in 0` · `out 0`
calls: none
called by: none

declarations:87
**isolated** · `in 0` · `out 0`
calls: none
called by: none

derived:89
**isolated** · `in 0` · `out 0`
calls: none
called by: none

done:90
**isolated** · `in 0` · `out 0`
calls: none
called by: none

snapshot:91
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sites:94
**isolated** · `in 0` · `out 0`
calls: none
called by: none

baselineFile:96
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lost:97
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lines:99
**isolated** · `in 0` · `out 0`
calls: none
called by: none

labels:106
**isolated** · `in 0` · `out 0`
calls: none
called by: none

measures:107
**isolated** · `in 0` · `out 0`
calls: none
called by: none

label:108
**isolated** · `in 0` · `out 0`
calls: none
called by: none

trees:121
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 518 steps

### Syntax kinds

identifier 237

property_identifier 64

arguments 61

call_expression 57

import_specifier 49

member_expression 45

string 36

string_fragment 36

### Once only

program 1

number 1

undefined 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.e1955aa6325ad71c64a97a1b6a7302d5f2ee661129f905e1fcf470f2061eecb3.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [coordinators](#folder-build-scripts-core-coordinators)

## catalog.coordinator.ts

- Subject: catalog
- Concern: coordinator
- Layer: application

### Stats

Files 1

Lines of code 175

Blank lines 1

Bytes 9002

Definitions 43

Exported 43

Callable 12

Call edges 12

isolated flow 37

relay flow 3

entry flow 2

leaf flow 1

Findings no anomalies

buildCatalog:57
**relay** · `in 1` · `out 8`
calls: [numbersIn](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-graph-code-converter-ts), [navigationOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-learning-catalog-converter-ts), [closureLeaves](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-record-converter-ts), [recordLeaves](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-record-converter-ts), [sectionLeaves](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-section-converter-ts), [sourceLeaves](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-source-converter-ts), [evidence](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-catalog-coordinator-ts), [guardPages](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-guards-catalog-guard-ts)
called by: [configureServer](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-plugins-site-plugin-ts)

evidence:102
**relay** · `in 1` · `out 1`
calls: [nodeLinks](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-link-converter-ts)
called by: [buildCatalog](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-catalog-coordinator-ts)

groundsOf:109
**relay** · `in 1` · `out 1`
calls: [sourcesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-catalog-coordinator-ts)
called by: [grounds](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-catalog-coordinator-ts)

sourcesOf:108
**leaf** · `in 1` · `out 0`
calls: none
called by: [groundsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-catalog-coordinator-ts)

grounds:137
**entry** · `in 0` · `out 1`
calls: [groundsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-catalog-coordinator-ts)
called by: none

checks:138
**entry** · `in 0` · `out 1`
calls: [reverseOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reason-catalog-converter-ts)
called by: none

web:64
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ site }:65
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ collections, context }:66
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tools:67
**isolated** · `in 0` · `out 0`
calls: none
called by: none

summarize:68
**isolated** · `in 0` · `out 0`
calls: none
called by: none

plans:70
**isolated** · `in 0` · `out 0`
calls: none
called by: none

records:71
**isolated** · `in 0` · `out 0`
calls: none
called by: none

trees:72
**isolated** · `in 0` · `out 0`
calls: none
called by: none

files:73
**isolated** · `in 0` · `out 0`
calls: none
called by: none

identities:74
**isolated** · `in 0` · `out 0`
calls: none
called by: none

routes:75
**isolated** · `in 0` · `out 0`
calls: none
called by: none

linker:76
**isolated** · `in 0` · `out 0`
calls: none
called by: none

store:77
**isolated** · `in 0` · `out 0`
calls: none
called by: none

stops:78
**isolated** · `in 0` · `out 0`
calls: none
called by: none

groups:79
**isolated** · `in 0` · `out 0`
calls: none
called by: none

indexes:80
**isolated** · `in 0` · `out 0`
calls: none
called by: none

placements:89
**isolated** · `in 0` · `out 0`
calls: none
called by: none

placement:94
**isolated** · `in 0` · `out 0`
calls: none
called by: none

folders:95
**isolated** · `in 0` · `out 0`
calls: none
called by: none

folder:96
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ graph, report }:97
**isolated** · `in 0` · `out 0`
calls: none
called by: none

edges:98
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ontologyRefs:99
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ontologyEdges:100
**isolated** · `in 0` · `out 0`
calls: none
called by: none

nodes:101
**isolated** · `in 0` · `out 0`
calls: none
called by: none

linkedBy:104
**isolated** · `in 0` · `out 0`
calls: none
called by: none

links:106
**isolated** · `in 0` · `out 0`
calls: none
called by: none

checkEdges:126
**isolated** · `in 0` · `out 0`
calls: none
called by: none

inbound:129
**isolated** · `in 0` · `out 0`
calls: none
called by: none

outbound:130
**isolated** · `in 0` · `out 0`
calls: none
called by: none

recordInbound:131
**isolated** · `in 0` · `out 0`
calls: none
called by: none

aliases:155
**isolated** · `in 0` · `out 0`
calls: none
called by: none

phrases:156
**isolated** · `in 0` · `out 0`
calls: none
called by: none

words:157
**isolated** · `in 0` · `out 0`
calls: none
called by: none

searched:158
**isolated** · `in 0` · `out 0`
calls: none
called by: none

queries:163
**isolated** · `in 0` · `out 0`
calls: none
called by: none

journal:174
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 870 steps

### Syntax kinds

identifier 377

property_identifier 124

arguments 99

member_expression 98

call_expression 96

import_specifier 73

lexical_declaration 43

variable_declarator 43

### Once only

program 1

export_statement 1

function_expression 1

statement_block 1

optional_chain 1

unary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.17165b13620ae9222ff19cc21725b61fb9fef39f8a9935bed3c3fe22b7da1349.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [coordinators](#folder-build-scripts-core-coordinators)

## catalog.index.coordinator.ts

- Subject: catalog
- Concern: coordinator
- Variant: index
- Layer: application

### Stats

Files 1

Lines of code 75

Blank lines 4

Bytes 4435

Definitions 27

Exported 17

Callable 5

Call edges 11

isolated flow 24

entry flow 2

leaf flow 1

Findings no anomalies

parts:62
**leaf** · `in 1` · `out 0`
calls: none
called by: [closeCatalog](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-catalog-index-coordinator-ts)

addIndexes:21
**entry** · `in 0` · `out 6`
calls: [indexLeaves](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-index-converter-ts), [indexLeaves](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-index-converter-ts), [indexLeaves](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-index-converter-ts), [indexLeaves](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-index-converter-ts), [indexLeaves](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-index-converter-ts), [indexLeaves](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-index-converter-ts)
called by: none

closeCatalog:55
**entry** · `in 0` · `out 5`
calls: [siteLeaf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-catalog-converter-ts), [movedLeaf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-journal-converter-ts), [samplesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-schema-converter-ts), [schemaLeaves](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-schema-converter-ts), [parts](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-catalog-index-coordinator-ts)
called by: none

DOCUMENT_REF_PREFIX:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

isListed:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ indexes }:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pageRefs:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

listsPages:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pages:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

collections:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

trees:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

documentRefs:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ discovery }:56
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ site }:57
**isolated** · `in 0` · `out 0`
calls: none
called by: none

listed:58
**isolated** · `in 0` · `out 0`
calls: none
called by: none

journal:59
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ledger:61
**isolated** · `in 0` · `out 0`
calls: none
called by: none

draftIds:66
**isolated** · `in 0` · `out 0`
calls: none
called by: none

entryAddresses:67
**isolated** · `in 0` · `out 0`
calls: none
called by: none

idsAddresses:68
**isolated** · `in 0` · `out 0`
calls: none
called by: none

kinds:69
**isolated** · `in 0` · `out 0`
calls: none
called by: none

schemaAddresses:70
**isolated** · `in 0` · `out 0`
calls: none
called by: none

published:71
**isolated** · `in 0` · `out 0`
calls: none
called by: none

draftBuild:72
**isolated** · `in 0` · `out 0`
calls: none
called by: none

drafts:73
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ids:75
**isolated** · `in 0` · `out 0`
calls: none
called by: none

build:76
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 529 steps

### Syntax kinds

identifier 222

property_identifier 94

member_expression 88

arguments 76

call_expression 73

lexical_declaration 28

variable_declarator 28

import_specifier 26

### Once only

program 1

generic_type 1

type_arguments 1

literal_type 1

for_in_statement 1

export_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.e1f795e8a385acd883dd4fd62225046fdf6302c4797a3ef7488c22b5de69df47.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [coordinators](#folder-build-scripts-core-coordinators)

## chapter.coordinator.ts

- Subject: chapter
- Concern: coordinator
- Layer: application

### Stats

Files 1

Lines of code 26

Blank lines 4

Bytes 1538

Definitions 7

Exported 4

Callable 3

Call edges 5

isolated flow 4

relay flow 2

entry flow 1

Findings no anomalies

renderShape:17
**relay** · `in 1` · `out 2`
calls: [chapterRefused](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-chapter-strings-ts), [chaptersLine](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-chapter-strings-ts)
called by: [renderSurfaces](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-chapter-coordinator-ts)

renderSurfaces:25
**relay** · `in 1` · `out 1`
calls: [renderShape](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-chapter-coordinator-ts)
called by: [run](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-steps-chapter-step-ts)

surfacesKey:11
**entry** · `in 0` · `out 2`
calls: [fingerprint](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-route-converter-ts), [fingerprint](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-route-converter-ts)
called by: none

SOURCE_EXTENSION:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

inputs:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

code:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

result:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 127 steps

### Syntax kinds

identifier 56

arguments 17

call_expression 15

property_identifier 13

member_expression 12

import_specifier 11

string 10

string_fragment 9

### Once only

program 1

spread_element 1

object 1

pair 1

if_statement 1

unary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.6fd81d1fff1f3c2a52e268918b1cf72aeeb4180d772a8cb06b1368ecd385b3b5.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [coordinators](#folder-build-scripts-core-coordinators)

## config.coordinator.ts

- Subject: config
- Concern: coordinator
- Layer: application

### Stats

Files 1

Lines of code 71

Blank lines 7

Bytes 2982

Definitions 13

Exported 4

Callable 3

Call edges 0

isolated flow 12

leaf flow 1

Findings no anomalies

extractConfigs:59
**leaf** · `in 2` · `out 0`
calls: none
called by: [buildAnatomy](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-anatomy-coordinator-ts), [run](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-steps-tree-step-ts)

POSIX_SEPARATOR:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WINDOWS_SEPARATOR:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ROOT_TOKEN:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

taxonomyOf:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

loaded:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EXTRACTS:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pathTokens:48
**isolated** · `in 0` · `out 0`
calls: none
called by: none

posixRoot:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

appRoot:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

folder:60
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tokens:61
**isolated** · `in 0` · `out 0`
calls: none
called by: none

files:62
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 249 steps

### Syntax kinds

identifier 111

property_identifier 35

arguments 30

call_expression 29

string 27

string_fragment 27

import_specifier 25

pair 24

### Once only

program 1

escape_sequence 1

import 1

null 1

parenthesized_type 1

template_string 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.14638e21f64aa49bf97dcd82cdaedd92708767bd74155c2f602f380f98854cb4.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [coordinators](#folder-build-scripts-core-coordinators)

## diagram.coordinator.ts

- Subject: diagram
- Concern: coordinator
- Layer: application

### Stats

Files 1

Lines of code 171

Blank lines 14

Bytes 6856

Definitions 40

Exported 7

Callable 12

Call edges 17

isolated flow 29

relay flow 5

entry flow 4

leaf flow 2

Findings no anomalies

replyValue:33
**relay** · `in 2` · `out 1`
calls: [stageThrew](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-diagram-strings-ts)
called by: [evaluate](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-diagram-coordinator-ts), [markupOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-diagram-coordinator-ts)

headOf:61
**leaf** · `in 2` · `out 0`
calls: none
called by: [markupOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-diagram-coordinator-ts), [renderFrom](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-diagram-coordinator-ts)

renderFrom:143
**relay** · `in 1` · `out 3`
calls: [diagramRelaunch](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-diagram-strings-ts), [diagramStalled](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-diagram-strings-ts), [headOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-diagram-coordinator-ts)
called by: [renderDiagrams](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-diagram-coordinator-ts)

awaitReady:48
**relay** · `in 1` · `out 2`
calls: [evaluate](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-diagram-coordinator-ts), [wait](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-timers-base-timer-ts)
called by: [renderThrough](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-diagram-coordinator-ts)

evaluate:44
**relay** · `in 1` · `out 1`
calls: [replyValue](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-diagram-coordinator-ts)
called by: [awaitReady](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-diagram-coordinator-ts)

buildDiagrams:179
**relay** · `in 1` · `out 1`
calls: [writeAssets](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-diagram-persistence-ts)
called by: [run](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-steps-diagram-step-ts)

messageOf:66
**leaf** · `in 1` · `out 0`
calls: none
called by: [markupOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-diagram-coordinator-ts)

markupOf:70
**entry** · `in 0` · `out 4`
calls: [diagramFailed](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-diagram-strings-ts), [headOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-diagram-coordinator-ts), [messageOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-diagram-coordinator-ts), [replyValue](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-diagram-coordinator-ts)
called by: none

renderThrough:114
**entry** · `in 0` · `out 3`
calls: [noEndpoint](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-diagram-strings-ts), [awaitReady](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-diagram-coordinator-ts), [settleBrowser](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-factories-browser-factory-ts)
called by: none

renderOne:78
**entry** · `in 0` · `out 1`
calls: [noMarkup](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-diagram-strings-ts)
called by: none

renderDiagrams:161
**entry** · `in 0` · `out 1`
calls: [renderFrom](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-diagram-coordinator-ts)
called by: none

STAGE_WIDTH:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

STAGE_HEIGHT:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BROWSER_TIMEOUT_MS:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

READY_POLL_MS:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

READY_ATTEMPTS:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DIAGRAM_ID:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RENDER_LAUNCHES:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

details:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

thrown:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

text:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ result }:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LINE_END:59
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[first = ""]: 62

**isolated** · `in 0` · `out 0`
calls: none
called by: none

id:79
**isolated** · `in 0` · `out 0`
calls: none
called by: none

call:80
**isolated** · `in 0` · `out 0`
calls: none
called by: none

reply:81
**isolated** · `in 0` · `out 0`
calls: none
called by: none

renderAll:94
**isolated** · `in 0` · `out 0`
calls: none
called by: none

source:100
**isolated** · `in 0` · `out 0`
calls: none
called by: none

markup:107
**isolated** · `in 0` · `out 0`
calls: none
called by: none

profile:120
**isolated** · `in 0` · `out 0`
calls: none
called by: none

child:121
**isolated** · `in 0` · `out 0`
calls: none
called by: none

endpoint:128
**isolated** · `in 0` · `out 0`
calls: none
called by: none

session:132
**isolated** · `in 0` · `out 0`
calls: none
called by: none

progress:150
**isolated** · `in 0` · `out 0`
calls: none
called by: none

binary:167
**isolated** · `in 0` · `out 0`
calls: none
called by: none

stage:171
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sources:180
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rendered:181
**isolated** · `in 0` · `out 0`
calls: none
called by: none

walked:182
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 637 steps

### Syntax kinds

identifier 297

arguments 72

call_expression 60

property_identifier 49

lexical_declaration 42

variable_declarator 42

type_annotation 39

predefined_type 39

### Once only

program 1

object_pattern 1

shorthand_property_identifier_pattern 1

shorthand_property_identifier 1

escape_sequence 1

assignment_pattern 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.eb21f8b1290b209a7752ec5ac51171284d3e77512ed1c8dad12b28f0180e22a0.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [coordinators](#folder-build-scripts-core-coordinators)

## graph.coordinator.ts

- Subject: graph
- Concern: coordinator
- Layer: application

### Stats

Files 1

Lines of code 169

Blank lines 2

Bytes 7926

Definitions 32

Exported 32

Callable 2

Call edges 13

isolated flow 30

entry flow 1

relay flow 1

Findings no anomalies

deriveGraph:132
**relay** · `in 1` · `out 5`
calls: [graphLines](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-graph-strings-ts), [missingPopulation](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-graph-strings-ts), [renderSearchAsset](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-search-formatter-ts), [writeGraphChunks](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-graph-persistence-ts), [writeGraphReport](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-graph-persistence-ts)
called by: [run](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-steps-graph-step-ts)

buildGraph:49
**entry** · `in 0` · `out 8`
calls: [coverage](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-analyzers-graph-analyzer-ts), [layerPopulation](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-analyzers-graph-analyzer-ts), [presence](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-analyzers-graph-analyzer-ts), [presence](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-analyzers-graph-analyzer-ts), [tooltipGaps](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-analyzers-graph-analyzer-ts), [uncoveredSections](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-analyzers-graph-analyzer-ts), [danglingEdges](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-graph-converter-ts), [importFolder](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-loaders-folder-loader-ts)
called by: none

web:55
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tools:56
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ collections }:57
**isolated** · `in 0` · `out 0`
calls: none
called by: none

trees:58
**isolated** · `in 0` · `out 0`
calls: none
called by: none

plans:59
**isolated** · `in 0` · `out 0`
calls: none
called by: none

identities:61
**isolated** · `in 0` · `out 0`
calls: none
called by: none

linker:66
**isolated** · `in 0` · `out 0`
calls: none
called by: none

vocabulary:67
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ontology:68
**isolated** · `in 0` · `out 0`
calls: none
called by: none

route:69
**isolated** · `in 0` · `out 0`
calls: none
called by: none

roots:70
**isolated** · `in 0` · `out 0`
calls: none
called by: none

context:71
**isolated** · `in 0` · `out 0`
calls: none
called by: none

merged:91
**isolated** · `in 0` · `out 0`
calls: none
called by: none

graph:92
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rules:98
**isolated** · `in 0` · `out 0`
calls: none
called by: none

chunks:106
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sections:107
**isolated** · `in 0` · `out 0`
calls: none
called by: none

teaching:108
**isolated** · `in 0` · `out 0`
calls: none
called by: none

server:133
**isolated** · `in 0` · `out 0`
calls: none
called by: none

loaded:135
**isolated** · `in 0` · `out 0`
calls: none
called by: none

discovery:136
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tabs:137
**isolated** · `in 0` · `out 0`
calls: none
called by: none

blocks:138
**isolated** · `in 0` · `out 0`
calls: none
called by: none

routes:139
**isolated** · `in 0` · `out 0`
calls: none
called by: none

stops:140
**isolated** · `in 0` · `out 0`
calls: none
called by: none

built:141
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ chunks }:142
**isolated** · `in 0` · `out 0`
calls: none
called by: none

report:143
**isolated** · `in 0` · `out 0`
calls: none
called by: none

search:147
**isolated** · `in 0` · `out 0`
calls: none
called by: none

records:152
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 652 steps

### Syntax kinds

identifier 279

property_identifier 111

member_expression 74

arguments 67

call_expression 65

import_specifier 58

string 45

string_fragment 45

### Once only

program 1

readonly_type 1

array_type 1

ternary_expression 1

array_pattern 1

try_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.28ae687ba3448d14ba7fe95e43e1e55640931369f6310e452b30d9fa8219b4ae.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [coordinators](#folder-build-scripts-core-coordinators)

## icons.coordinator.ts

- Subject: icons
- Concern: coordinator
- Layer: application

### Stats

Files 1

Lines of code 14

Blank lines 1

Bytes 686

Definitions 2

Exported 2

Callable 1

Call edges 3

isolated flow 1

relay flow 1

Findings no anomalies

buildIcons:7
**relay** · `in 1` · `out 3`
calls: [renderGlyphs](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-icons-formatter-ts), [renderStylesheet](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-icons-formatter-ts), [writeFontSubset](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-icons-persistence-ts)
called by: [run](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-steps-icons-step-ts)

names:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 46 steps

### Syntax kinds

identifier 22

call_expression 9

arguments 9

string 7

string_fragment 7

import_specifier 6

import_statement 5

import_clause 5

### Once only

program 1

export_statement 1

function_expression 1

formal_parameters 1

type_annotation 1

generic_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.fa357e99bd2e0a85311400f1679e2aa233b6d9a7cec3cc011660f814e0db2b46.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [coordinators](#folder-build-scripts-core-coordinators)

## learning.coordinator.ts

- Subject: learning
- Concern: coordinator
- Layer: application

### Stats

Files 1

Lines of code 14

Blank lines 1

Bytes 773

Definitions 2

Exported 2

Callable 1

Call edges 1

entry flow 1

isolated flow 1

Findings no anomalies

buildLearningMap:8
**entry** · `in 0` · `out 1`
calls: [renderLearning](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-learning-formatter-ts)
called by: none

blocks:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 51 steps

### Syntax kinds

identifier 24

import_specifier 9

string 7

string_fragment 7

import_statement 6

import_clause 6

named_imports 6

call_expression 6

### Once only

program 1

export_statement 1

function_expression 1

formal_parameters 1

generic_type 1

type_arguments 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.339bb99dbef8834e98733cadc23cb9f8898d807119eea3a0f2ea160a1e42c70f.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [coordinators](#folder-build-scripts-core-coordinators)

## link.coordinator.ts

- Subject: link
- Concern: coordinator
- Layer: application

### Stats

Files 1

Lines of code 94

Blank lines 9

Bytes 4091

Definitions 22

Exported 11

Callable 5

Call edges 6

isolated flow 18

leaf flow 2

entry flow 1

relay flow 1

Findings no anomalies

writeLinkedPages:58
**relay** · `in 2` · `out 4`
calls: [installDocument](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-adapters-document-adapter-ts), [byStem](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-link-coordinator-ts), [renderAnatomyIndex](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-anatomy-formatter-ts), [renderBakedTabs](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-tab-formatter-ts)
called by: [createRelinker](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-link-coordinator-ts), [run](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-steps-link-step-ts)

byStem:50
**leaf** · `in 1` · `out 0`
calls: none
called by: [writeLinkedPages](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-link-coordinator-ts)

isSourceOf:80
**leaf** · `in 1` · `out 0`
calls: none
called by: [createRelinker](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-link-coordinator-ts)

createRelinker:85
**entry** · `in 0` · `out 2`
calls: [isSourceOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-link-coordinator-ts), [writeLinkedPages](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-link-coordinator-ts)
called by: none

GENERATED_MARK:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GENERATED_EXTENSION:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

INDEX_STEM:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PARENT:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SiteContent:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Linking:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Baked:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

bakedTabsOf:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[site, vocabulary, linking]: 41

**isolated** · `in 0` · `out 0`
calls: none
called by: none

linked:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

grouped:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

server:59
**isolated** · `in 0` · `out 0`
calls: none
called by: none

runner:61
**isolated** · `in 0` · `out 0`
calls: none
called by: none

links:62
**isolated** · `in 0` · `out 0`
calls: none
called by: none

baked:64
**isolated** · `in 0` · `out 0`
calls: none
called by: none

local:81
**isolated** · `in 0` · `out 0`
calls: none
called by: none

running:89
**isolated** · `in 0` · `out 0`
calls: none
called by: none

queued:90
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 333 steps

### Syntax kinds

identifier 130

property_identifier 52

member_expression 39

arguments 32

call_expression 31

type_annotation 28

type_identifier 25

lexical_declaration 19

### Once only

program 1

object 1

new_expression 1

for_in_statement 1

try_statement 1

finally_clause 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.abcd806a5e557cabec48ca82a34d8a42dcfb550921ef9c671bc605c31e86cb77.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [coordinators](#folder-build-scripts-core-coordinators)

## metric.coordinator.ts

- Subject: metric
- Concern: coordinator
- Layer: application

### Stats

Files 1

Lines of code 17

Blank lines 1

Bytes 876

Definitions 3

Exported 3

Callable 1

Call edges 1

isolated flow 2

relay flow 1

Findings no anomalies

buildMetrics:8
**relay** · `in 1` · `out 1`
calls: [renderMetrics](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-metric-formatter-ts)
called by: [run](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-steps-metric-step-ts)

snapshot:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

metrics:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 67 steps

### Syntax kinds

identifier 28

import_specifier 8

call_expression 8

arguments 8

property_identifier 8

string 7

string_fragment 7

import_statement 6

### Once only

program 1

export_statement 1

function_expression 1

generic_type 1

type_arguments 1

statement_block 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.8417143ab3c1d330e11074f2480d41b038019b7ebe1c45e5ba1d0cf6a33a3c51.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [coordinators](#folder-build-scripts-core-coordinators)

## ontology.coordinator.ts

- Subject: ontology
- Concern: coordinator
- Layer: application

### Stats

Files 1

Lines of code 37

Blank lines 2

Bytes 2107

Definitions 13

Exported 13

Callable 2

Call edges 5

isolated flow 11

entry flow 1

relay flow 1

Findings no anomalies

composeOntology:14
**relay** · `in 1` · `out 1`
calls: [referencesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reference-converter-ts)
called by: [configureServer](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-plugins-site-plugin-ts)

buildOntology:20
**entry** · `in 0` · `out 4`
calls: [renderSnapshot](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-ontology-formatter-ts), [renderReferenceFace](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-reference-formatter-ts), [renderReferenceLoader](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-reference-formatter-ts), [renderVocabulary](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-vocabulary-formatter-ts)
called by: none

context:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

snapshot:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ontology:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ context, snapshot }:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

vocabulary:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

references:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

loaderPath:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

faces:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

collections:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

file:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

records:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 175 steps

### Syntax kinds

identifier 77

call_expression 25

arguments 25

import_specifier 15

string 15

string_fragment 15

lexical_declaration 13

variable_declarator 13

### Once only

program 1

generic_type 1

type_arguments 1

object_pattern 1

expression_statement 1

await_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.bb89312a3d208af627820b8518b98aa0dff663225d6a65409b2893d9d6b4fd6a.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [coordinators](#folder-build-scripts-core-coordinators)

## page.coordinator.ts

- Subject: page
- Concern: coordinator
- Layer: application

### Stats

Files 1

Lines of code 85

Blank lines 3

Bytes 4092

Definitions 17

Exported 12

Callable 2

Call edges 6

isolated flow 15

entry flow 2

Findings no anomalies

prerenderSite:44
**entry** · `in 0` · `out 5`
calls: [persistJournal](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-journal-persistence-ts), [writePages](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-page-persistence-ts), [writeSitemapIndex](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-page-persistence-ts), [closureReport](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts), [closureReport](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts)
called by: none

sourceRoutesOf:30
**entry** · `in 0` · `out 1`
calls: [sourceRoutes](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-source-route-converter-ts)
called by: none

JSON_INDENT:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

web:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

licenses:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

trees:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

server:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

loaded:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

discovery:52
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pageSitemap:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ files, journal, unresolved }:55
**isolated** · `in 0` · `out 0`
calls: none
called by: none

catalog:61
**isolated** · `in 0` · `out 0`
calls: none
called by: none

leaves:65
**isolated** · `in 0` · `out 0`
calls: none
called by: none

catalogSitemaps:68
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sources:73
**isolated** · `in 0` · `out 0`
calls: none
called by: none

body:74
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sourceSitemaps:75
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 338 steps

### Syntax kinds

identifier 144

property_identifier 58

member_expression 45

arguments 36

call_expression 35

import_specifier 28

import_statement 20

import_clause 20

### Once only

program 1

number 1

array_type 1

new_expression 1

parenthesized_expression 1

export_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.2e8529f0e774244e941611b643086e845c796130b9692fe0c456c3f4c6cd1f8d.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [coordinators](#folder-build-scripts-core-coordinators)

## payload.coordinator.ts

- Subject: payload
- Concern: coordinator
- Layer: application

### Stats

Files 1

Lines of code 134

Blank lines 13

Bytes 5216

Definitions 28

Exported 6

Callable 10

Call edges 16

isolated flow 18

relay flow 6

leaf flow 3

entry flow 1

Findings no anomalies

answer:35
**leaf** · `in 5` · `out 0`
calls: none
called by: [respondCatalog](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-payload-coordinator-ts), [respondJson](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-payload-coordinator-ts), [respondJson](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-payload-coordinator-ts), [respondMarkdown](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-payload-coordinator-ts), [respondMarkdown](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-payload-coordinator-ts)

respondJson:44
**relay** · `in 1` · `out 4`
calls: [answer](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-payload-coordinator-ts), [answer](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-payload-coordinator-ts), [renderMissing](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-payload-coordinator-ts), [renderRoutePayload](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-site-formatter-ts)
called by: [payloadMiddleware](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-payload-coordinator-ts)

respondMarkdown:70
**relay** · `in 1` · `out 3`
calls: [answer](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-payload-coordinator-ts), [answer](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-payload-coordinator-ts), [renderMarkdownPage](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-page-formatter-ts)
called by: [payloadMiddleware](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-payload-coordinator-ts)

respondCatalog:99
**relay** · `in 1` · `out 2`
calls: [answer](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-payload-coordinator-ts), [isRoutePath](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-payload-coordinator-ts)
called by: [catalogMiddleware](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-payload-coordinator-ts)

payloadMiddleware:132
**relay** · `in 1` · `out 2`
calls: [respondJson](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-payload-coordinator-ts), [respondMarkdown](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-payload-coordinator-ts)
called by: [configureServer](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-plugins-site-plugin-ts)

isRoutePath:90
**relay** · `in 1` · `out 1`
calls: [isFullTextPath](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-payload-coordinator-ts)
called by: [respondCatalog](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-payload-coordinator-ts)

catalogMiddleware:118
**relay** · `in 1` · `out 1`
calls: [respondCatalog](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-payload-coordinator-ts)
called by: [configureServer](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-plugins-site-plugin-ts)

renderMissing:31
**leaf** · `in 1` · `out 0`
calls: none
called by: [respondJson](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-payload-coordinator-ts)

isFullTextPath:66
**leaf** · `in 1` · `out 0`
calls: none
called by: [isRoutePath](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-payload-coordinator-ts)

fullTextOf:58
**entry** · `in 0` · `out 3`
calls: [renderFullText](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-page-formatter-ts), [renderFullText](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-page-formatter-ts), [fullTextRoutes](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-selectors-site-selector-ts)
called by: none

Next:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Handler:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

JSON_TYPE:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MARKDOWN_TYPE:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SLASH:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NOT_FOUND:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

OK:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

JSON_INDENT:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HEADERS:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

part:62
**isolated** · `in 0` · `out 0`
calls: none
called by: none

discovery:76
**isolated** · `in 0` · `out 0`
calls: none
called by: none

full:77
**isolated** · `in 0` · `out 0`
calls: none
called by: none

route:82
**isolated** · `in 0` · `out 0`
calls: none
called by: none

body:110
**isolated** · `in 0` · `out 0`
calls: none
called by: none

path:123
**isolated** · `in 0` · `out 0`
calls: none
called by: none

url:134
**isolated** · `in 0` · `out 0`
calls: none
called by: none

address:135
**isolated** · `in 0` · `out 0`
calls: none
called by: none

markdown:140
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 514 steps

### Syntax kinds

identifier 243

call_expression 49

arguments 49

type_annotation 41

required_parameter 37

lexical_declaration 30

variable_declarator 30

property_identifier 28

### Once only

program 1

array_type 1

parenthesized_type 1

tuple_type 1

template_string 1

template_substitution 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.00df58a17951ed99191f8d92aaac977b67b1f6fab374088bc3ac2cab6d7a5ef8.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [coordinators](#folder-build-scripts-core-coordinators)

## server.coordinator.ts

- Subject: server
- Concern: coordinator
- Layer: application

### Stats

Files 1

Lines of code 73

Blank lines 7

Bytes 2686

Definitions 13

Exported 8

Callable 6

Call edges 6

isolated flow 7

entry flow 3

relay flow 2

leaf flow 1

Findings no anomalies

relay:12
**leaf** · `in 2` · `out 0`
calls: none
called by: [pipeLabeled](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-server-coordinator-ts), [pipeLabeled](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-server-coordinator-ts)

pipeLabeled:23
**relay** · `in 1` · `out 2`
calls: [relay](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-server-coordinator-ts), [relay](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-server-coordinator-ts)
called by: [startServer](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-server-coordinator-ts)

stopAll:37
**relay** · `in 1` · `out 1`
calls: [terminateTree](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-adapters-server-adapter-ts)
called by: [createSupervisor](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-server-coordinator-ts)

startServer:28
**entry** · `in 0` · `out 1`
calls: [pipeLabeled](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-server-coordinator-ts)
called by: none

createSupervisor:45
**entry** · `in 0` · `out 1`
calls: [stopAll](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-server-coordinator-ts)
called by: none

superviseServers:63
**entry** · `in 0` · `out 1`
calls: [serverExitLine](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-server-strings-ts)
called by: none

WINDOWS:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

carry:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

prefixed:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

child:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

state:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

started:64
**isolated** · `in 0` · `out 0`
calls: none
called by: none

supervisor:65
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 249 steps

### Syntax kinds

identifier 104

property_identifier 32

member_expression 26

call_expression 20

arguments 20

string 18

type_annotation 18

string_fragment 17

### Once only

program 1

union_type 1

literal_type 1

optional_chain 1

spread_element 1

undefined 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.36a300d2e93549bf8f35389644408d6666eb3b2b0c21d5f714f9d7d7e8916275.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [coordinators](#folder-build-scripts-core-coordinators)

## surface.coordinator.ts

- Subject: surface
- Concern: coordinator
- Layer: application

### Stats

Files 1

Lines of code 118

Blank lines 15

Bytes 5585

Definitions 31

Exported 5

Callable 9

Call edges 12

isolated flow 23

leaf flow 3

relay flow 3

entry flow 2

Findings no anomalies

figureNames:70
**leaf** · `in 2` · `out 0`
calls: none
called by: [recordSurfaces](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-surface-coordinator-ts), [reusable](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-surface-coordinator-ts)

read:98
**leaf** · `in 2` · `out 0`
calls: none
called by: [raiseBoard](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-surface-coordinator-ts), [raiseBoard](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-surface-coordinator-ts)

raiseBoard:96
**relay** · `in 1` · `out 4`
calls: [slotsUnreadable](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-surface-strings-ts), [isSlotText](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-surface-coordinator-ts), [read](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-surface-coordinator-ts), [read](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-surface-coordinator-ts)
called by: [record](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-surface-coordinator-ts)

reusable:74
**relay** · `in 1` · `out 1`
calls: [figureNames](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-surface-coordinator-ts)
called by: [recordSurfaces](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-surface-coordinator-ts)

scriptsOf:82
**relay** · `in 1` · `out 1`
calls: [scriptMissing](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-surface-strings-ts)
called by: [record](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-surface-coordinator-ts)

isSlotText:38
**leaf** · `in 1` · `out 0`
calls: none
called by: [raiseBoard](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-surface-coordinator-ts)

record:105
**entry** · `in 0` · `out 3`
calls: [raiseBoard](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-surface-coordinator-ts), [scriptsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-surface-coordinator-ts), [supplyCoordination](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-coordination-persistence-ts)
called by: none

recordSurfaces:120
**entry** · `in 0` · `out 3`
calls: [figureNames](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-surface-coordinator-ts), [reusable](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-surface-coordinator-ts), [replaceFolderFiles](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-asset-persistence-ts)
called by: none

UTF8:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LINE_BREAK:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HASH:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HEX:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TOOLS:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SlotText:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

filesUnder:42
**isolated** · `in 0` · `out 0`
calls: none
called by: none

base:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

inputsHash:52
**isolated** · `in 0` · `out 0`
calls: none
called by: none

hash:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

build:60
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sources:61
**isolated** · `in 0` · `out 0`
calls: none
called by: none

path:76
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parsed:83
**isolated** · `in 0` · `out 0`
calls: none
called by: none

scripts:84
**isolated** · `in 0` · `out 0`
calls: none
called by: none

script:87
**isolated** · `in 0` · `out 0`
calls: none
called by: none

loaded:97
**isolated** · `in 0` · `out 0`
calls: none
called by: none

host:106
**isolated** · `in 0` · `out 0`
calls: none
called by: none

install:107
**isolated** · `in 0` · `out 0`
calls: none
called by: none

member:121
**isolated** · `in 0` · `out 0`
calls: none
called by: none

inputs:122
**isolated** · `in 0` · `out 0`
calls: none
called by: none

recordings:126
**isolated** · `in 0` · `out 0`
calls: none
called by: none

files:127
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 576 steps

### Syntax kinds

identifier 259

arguments 92

call_expression 86

property_identifier 49

string 40

string_fragment 39

member_expression 39

import_specifier 33

### Once only

program 1

type_alias_declaration 1

function_type 1

type_predicate_annotation 1

type_predicate 1

import 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.ac6c08d07faf674a154ec09df1eab278f79ac0535d32fd5163e636013363eb19.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [coordinators](#folder-build-scripts-core-coordinators)

## validation.coordinator.ts

- Subject: validation
- Concern: coordinator
- Layer: application

### Stats

Files 1

Lines of code 177

Blank lines 6

Bytes 8406

Definitions 31

Exported 11

Callable 5

Call edges 36

isolated flow 26

relay flow 3

entry flow 1

leaf flow 1

Findings no anomalies

fullTextFindings:105
**relay** · `in 1` · `out 5`
calls: [fullTextPages](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-validation-coordinator-ts), [checkFile](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-build-validator-ts), [checkFile](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-build-validator-ts), [checkText](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-site-validator-ts), [checkText](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-site-validator-ts)
called by: [validateDiscovery](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-validation-coordinator-ts)

checkRoute:59
**relay** · `in 1` · `out 4`
calls: [checkAssets](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-asset-validator-ts), [checkDiagrams](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-asset-validator-ts), [checkFile](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-build-validator-ts), [checkPayload](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-payload-validator-ts)
called by: [validateDiscovery](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-validation-coordinator-ts)

missingPageFindings:91
**relay** · `in 1` · `out 2`
calls: [checkFile](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-build-validator-ts), [checkIndexable](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-site-validator-ts)
called by: [validateDiscovery](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-validation-coordinator-ts)

fullTextPages:101
**leaf** · `in 1` · `out 0`
calls: none
called by: [fullTextFindings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-validation-coordinator-ts)

validateDiscovery:122
**entry** · `in 0` · `out 25`
calls: [unreferencedFiles](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-analyzers-asset-analyzer-ts), [checkRoute](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-validation-coordinator-ts), [fullTextFindings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-validation-coordinator-ts), [missingPageFindings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-validation-coordinator-ts), [closureReport](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts), [graphReport](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts), [checkFile](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-build-validator-ts), [checkFile](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-build-validator-ts), [checkFile](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-build-validator-ts), [checkFile](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-build-validator-ts), [grammarFindings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-catalog-grammar-validator-ts), [literalFindings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-catalog-grammar-validator-ts), [markdownFormFindings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-catalog-grammar-validator-ts), [slugFindings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-catalog-grammar-validator-ts), [schemaFindings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-catalog-kind-validator-ts), [catalogFindings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-catalog-validator-ts), [citationFindings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-definition-validator-ts), [graphFindings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-graph-validator-ts), [closureFindings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-link-validator-ts), [lookbackFindings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-link-validator-ts), [checkSitemap](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-site-validator-ts), [checkText](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-site-validator-ts), [checkText](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-site-validator-ts), [checkText](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-site-validator-ts), [sourcePageFindings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-source-page-validator-ts)
called by: none

MISSING_FILE:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ROBOTS_FILE:52
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SITEMAP_FILE:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAGE_SITEMAP_FILE:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LLMS_FILE:55
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SLASH:56
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RECORD_KIND:57
**isolated** · `in 0` · `out 0`
calls: none
called by: none

address:61
**isolated** · `in 0` · `out 0`
calls: none
called by: none

page:62
**isolated** · `in 0` · `out 0`
calls: none
called by: none

json:80
**isolated** · `in 0` · `out 0`
calls: none
called by: none

artifact:93
**isolated** · `in 0` · `out 0`
calls: none
called by: none

teaching:106
**isolated** · `in 0` · `out 0`
calls: none
called by: none

file:110
**isolated** · `in 0` · `out 0`
calls: none
called by: none

own:111
**isolated** · `in 0` · `out 0`
calls: none
called by: none

bytes:113
**isolated** · `in 0` · `out 0`
calls: none
called by: none

over:114
**isolated** · `in 0` · `out 0`
calls: none
called by: none

outDir:123
**isolated** · `in 0` · `out 0`
calls: none
called by: none

routes:124
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sources:125
**isolated** · `in 0` · `out 0`
calls: none
called by: none

served:126
**isolated** · `in 0` · `out 0`
calls: none
called by: none

addresses:135
**isolated** · `in 0` · `out 0`
calls: none
called by: none

seen:136
**isolated** · `in 0` · `out 0`
calls: none
called by: none

listed:137
**isolated** · `in 0` · `out 0`
calls: none
called by: none

routeFiles:148
**isolated** · `in 0` · `out 0`
calls: none
called by: none

absent:152
**isolated** · `in 0` · `out 0`
calls: none
called by: none

catalog:155
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 780 steps

### Syntax kinds

identifier 392

arguments 104

call_expression 97

property_identifier 67

import_specifier 60

member_expression 59

spread_element 49

string 35

### Once only

program 1

true 1

false 1

export_statement 1

null 1

template_string 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.5411c4afa0706b67b8776fd0bb57c6f37f96d61a9ff8c89b2cb892e32c2625de.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core)

## counters

A **concern** on the **operations** layer holding **1** file, **30** lines of code, **5** definitions and **1** call edge.

### Stats

Files 1

Lines of code 30

Blank lines 5

Bytes 1258

Definitions 5

Exported 4

Callable 4

Call edges 1

isolated flow 3

entry flow 1

leaf flow 1

Findings no anomalies

the folder's walk 105 steps

### Files

[metric.counter.ts](#file-build-scripts-core-counters-metric-counter-ts)

- Subject: metric
- Concern: counter
- Layer: operations
- 30 lines of code
- 5 definitions
- 1 call edges

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [counters](#folder-build-scripts-core-counters)

## metric.counter.ts

- Subject: metric
- Concern: counter
- Layer: operations

### Stats

Files 1

Lines of code 30

Blank lines 5

Bytes 1258

Definitions 5

Exported 4

Callable 4

Call edges 1

isolated flow 3

entry flow 1

leaf flow 1

Findings no anomalies

countedSteps:12
**leaf** · `in 1` · `out 0`
calls: none
called by: [gateSteps](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-counters-metric-counter-ts)

gateSteps:19
**entry** · `in 0` · `out 1`
calls: [countedSteps](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-counters-metric-counter-ts)
called by: none

EMPTY_OPTION:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

countedRules:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

countedGroups:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 105 steps

### Syntax kinds

identifier 42

property_identifier 15

member_expression 11

required_parameter 10

formal_parameters 8

type_annotation 8

arguments 8

call_expression 7

### Once only

program 1

object 1

new_expression 1

type_arguments 1

function_type 1

union_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.61fd6202882f1b3b8b703dd4f94d551253d764bed3fc31937eacb5a568acd32f.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core)

## factories

A **concern** on the **infrastructure** layer holding **8** files, **193** lines of code, **36** definitions and **10** call edges.

### Stats

Files 8

Lines of code 193

Blank lines 24

Bytes 7973

Definitions 36

Exported 18

Callable 18

Call edges 10

isolated flow 25

leaf flow 5

entry flow 3

relay flow 3

Findings no anomalies

the folder's walk 621 steps

### Files

[browser.factory.ts](#file-build-scripts-core-factories-browser-factory-ts)

- Subject: browser
- Concern: factory
- Layer: infrastructure
- 88 lines of code
- 15 definitions
- 7 call edges

[certificate.factory.ts](#file-build-scripts-core-factories-certificate-factory-ts)

- Subject: certificate
- Concern: factory
- Layer: infrastructure
- 30 lines of code
- 10 definitions
- 1 call edges

[graph.factory.ts](#file-build-scripts-core-factories-graph-factory-ts)

- Subject: graph
- Concern: factory
- Layer: infrastructure
- 9 lines of code
- 1 definitions
- 0 call edges

[producer.factory.ts](#file-build-scripts-core-factories-producer-factory-ts)

- Subject: producer
- Concern: factory
- Layer: infrastructure
- 6 lines of code
- 1 definitions
- 1 call edges

[reference.factory.ts](#file-build-scripts-core-factories-reference-factory-ts)

- Subject: reference
- Concern: factory
- Layer: infrastructure
- 8 lines of code
- 2 definitions
- 0 call edges

[server.factory.ts](#file-build-scripts-core-factories-server-factory-ts)

- Subject: server
- Concern: factory
- Layer: infrastructure
- 32 lines of code
- 3 definitions
- 0 call edges

[step.factory.ts](#file-build-scripts-core-factories-step-factory-ts)

- Subject: step
- Concern: factory
- Layer: infrastructure
- 16 lines of code
- 3 definitions
- 1 call edges

[walk.factory.ts](#file-build-scripts-core-factories-walk-factory-ts)

- Subject: walk
- Concern: factory
- Layer: infrastructure
- 4 lines of code
- 1 definitions
- 0 call edges

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [factories](#folder-build-scripts-core-factories)

## browser.factory.ts

- Subject: browser
- Concern: factory
- Layer: infrastructure

### Stats

Files 1

Lines of code 88

Blank lines 10

Bytes 3592

Definitions 15

Exported 8

Callable 7

Call edges 7

isolated flow 10

leaf flow 2

relay flow 2

entry flow 1

Findings no anomalies

asError:58
**leaf** · `in 2` · `out 0`
calls: none
called by: [settleBrowser](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-factories-browser-factory-ts), [settleBrowser](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-factories-browser-factory-ts)

stopped:49
**relay** · `in 1` · `out 3`
calls: [terminateTree](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-adapters-server-adapter-ts), [isRunning](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-factories-browser-factory-ts), [wait](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-timers-base-timer-ts)
called by: [launchBrowser](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-factories-browser-factory-ts)

settleBrowser:62
**relay** · `in 1` · `out 2`
calls: [asError](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-factories-browser-factory-ts), [asError](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-factories-browser-factory-ts)
called by: [renderThrough](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-diagram-coordinator-ts)

isRunning:45
**leaf** · `in 1` · `out 0`
calls: none
called by: [stopped](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-factories-browser-factory-ts)

launchBrowser:81
**entry** · `in 0` · `out 2`
calls: [browserStartFailed](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-browser-strings-ts), [stopped](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-factories-browser-factory-ts)
called by: none

freshProfile:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WINDOWS:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

softwareFlags:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

hardwareFlags:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

browserArguments:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

exit:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[outcome]: 66

**isolated** · `in 0` · `out 0`
calls: none
called by: none

[closing]: 67

**isolated** · `in 0` · `out 0`
calls: none
called by: none

primary:74
**isolated** · `in 0` · `out 0`
calls: none
called by: none

child:82
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 284 steps

### Syntax kinds

identifier 121

property_identifier 37

string_fragment 33

string 30

member_expression 28

arguments 27

call_expression 25

type_annotation 22

### Once only

program 1

spread_element 1

unary_expression 1

type_parameters 1

type_parameter 1

function_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.c95aa19f83528f4859ae603b4817c8d364d49d6c12af6b5b28787c5887404904.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [factories](#folder-build-scripts-core-factories)

## certificate.factory.ts

- Subject: certificate
- Concern: factory
- Layer: infrastructure

### Stats

Files 1

Lines of code 30

Blank lines 4

Bytes 1319

Definitions 10

Exported 1

Callable 3

Call edges 1

isolated flow 8

leaf flow 1

relay flow 1

Findings no anomalies

devCertificate:29
**relay** · `in 1` · `out 1`
calls: [writeCertificate](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-factories-certificate-factory-ts)
called by: [devPortPlugin](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-plugins-server-plugin-ts)

writeCertificate:19
**leaf** · `in 1` · `out 0`
calls: none
called by: [devCertificate](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-factories-certificate-factory-ts)

CERTIFICATE_DIR:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

KEY_FILE:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CERT_FILE:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

VALIDITY_DAYS:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MS_PER_DAY:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

KEY_BITS:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

expiry:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pems:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 113 steps

### Syntax kinds

identifier 50

arguments 15

call_expression 14

string 13

string_fragment 13

lexical_declaration 10

variable_declarator 10

property_identifier 10

### Once only

program 1

new_expression 1

predefined_type 1

array 1

true 1

export_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.587dee8404c6053db26ae23d52a3a411d640b4d2e7f2e52ca8d6bdec53c7bc04.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [factories](#folder-build-scripts-core-factories)

## graph.factory.ts

- Subject: graph
- Concern: factory
- Layer: infrastructure

### Stats

Files 1

Lines of code 9

Blank lines 1

Bytes 328

Definitions 1

Exported 1

Callable 1

Call edges 0

leaf flow 1

Findings no anomalies

graphNode:3
**leaf** · `in 3` · `out 0`
calls: none
called by: [ontologyGraph](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-graph-ontology-converter-ts), [fileGraph](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-graph-source-converter-ts), [folderGraph](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-graph-source-converter-ts)

the file's walk 27 steps

### Syntax kinds

identifier 7

type_annotation 5

pair 5

property_identifier 5

required_parameter 4

null 4

shorthand_property_identifier 4

predefined_type 3

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

export_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.ea56165ed54593600ece50498910e407a2c75914a796991b2af18d02f1def894.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [factories](#folder-build-scripts-core-factories)

## producer.factory.ts

- Subject: producer
- Concern: factory
- Layer: infrastructure

### Stats

Files 1

Lines of code 6

Blank lines 1

Bytes 281

Definitions 1

Exported 1

Callable 1

Call edges 1

entry flow 1

Findings no anomalies

defineProducer:4
**entry** · `in 0` · `out 1`
calls: [registerProducer](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-registries-producer-registry-ts)
called by: none

the file's walk 18 steps

### Syntax kinds

identifier 8

import_statement 2

import_clause 2

named_imports 2

import_specifier 2

string 2

string_fragment 2

type_annotation 2

### Once only

program 1

export_statement 1

lexical_declaration 1

variable_declarator 1

function_expression 1

formal_parameters 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.0ad97716b3752aaba30dc050b116f897a6b3f8268b8e560df459df36c1b77466.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [factories](#folder-build-scripts-core-factories)

## reference.factory.ts

- Subject: reference
- Concern: factory
- Layer: infrastructure

### Stats

Files 1

Lines of code 8

Blank lines 2

Bytes 525

Definitions 2

Exported 2

Callable 2

Call edges 0

isolated flow 1

leaf flow 1

Findings no anomalies

singleRelation:8
**leaf** · `in 12` · `out 0`
calls: none
called by: [layerRecord](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-layer-reference-converter-ts), [tensionRecord](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-layer-reference-converter-ts), [contractRecord](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reference-converter-ts), [contractRecord](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reference-converter-ts), [contractRecord](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reference-converter-ts), [contractRecord](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reference-converter-ts), [contractRecord](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reference-converter-ts), [principleRecord](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reference-converter-ts), [principleRecord](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reference-converter-ts), [termRecord](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reference-converter-ts), [termRecord](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reference-converter-ts), [termRecord](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reference-converter-ts)

relationOf:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 40 steps

### Syntax kinds

identifier 15

type_annotation 6

array 5

required_parameter 4

type_identifier 4

property_identifier 4

readonly_type 3

array_type 3

### Once only

program 1

member_expression 1

number 1

shorthand_property_identifier 1

union_type 1

literal_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.08aa92ff8d21307a35d637481f77c9caeccd811ea11eb237202a027e203781e0.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [factories](#folder-build-scripts-core-factories)

## server.factory.ts

- Subject: server
- Concern: factory
- Layer: infrastructure

### Stats

Files 1

Lines of code 32

Blank lines 3

Bytes 1155

Definitions 3

Exported 2

Callable 2

Call edges 0

isolated flow 3

Findings no anomalies

VITE_CONFIG:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

devServers:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

moduleServer:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 67 steps

### Syntax kinds

identifier 23

pair 16

property_identifier 16

string 14

string_fragment 14

import_specifier 7

call_expression 6

arguments 6

### Once only

program 1

readonly_type 1

array_type 1

required_parameter 1

predefined_type 1

generic_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.af0bffe8308939e8542fd666d9747352ceae3775ad33f36b87b88d06d44f0c40.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [factories](#folder-build-scripts-core-factories)

## step.factory.ts

- Subject: step
- Concern: factory
- Layer: infrastructure

### Stats

Files 1

Lines of code 16

Blank lines 2

Bytes 568

Definitions 3

Exported 2

Callable 1

Call edges 1

isolated flow 2

entry flow 1

Findings no anomalies

defineStep:6
**entry** · `in 0` · `out 1`
calls: [registerStep](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-registries-step-registry-ts)
called by: none

EVERY_MODE:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

step:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 54 steps

### Syntax kinds

identifier 21

property_identifier 15

member_expression 8

pair 7

import_specifier 4

string 4

string_fragment 4

type_annotation 4

### Once only

program 1

readonly_type 1

array_type 1

export_statement 1

function_expression 1

formal_parameters 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.35dc63822eca4d9ea1e7dddcddeb93a05a1d18c86c9a6be149c8248c75069e28.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [factories](#folder-build-scripts-core-factories)

## walk.factory.ts

- Subject: walk
- Concern: factory
- Layer: infrastructure

### Stats

Files 1

Lines of code 4

Blank lines 1

Bytes 205

Definitions 1

Exported 1

Callable 1

Call edges 0

isolated flow 1

Findings no anomalies

createWalkAssets:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 18 steps

### Syntax kinds

identifier 6

pair 3

property_identifier 3

new_expression 3

arguments 3

program 1

import_statement 1

import_clause 1

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

string 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.166662f227d09854112e88ade714fad745e89a3327888361a975c54aa6511d6b.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core)

## formatters

A **concern** on the **processing** layer holding **26** files, **871** lines of code, **176** definitions and **55** call edges.

### Stats

Files 26

Lines of code 871

Blank lines 84

Bytes 37566

Definitions 176

Exported 104

Callable 75

Call edges 55

isolated flow 115

leaf flow 35

relay flow 19

entry flow 7

Findings no anomalies

the folder's walk 3087 steps

### Files

[anatomy.formatter.ts](#file-build-scripts-core-formatters-anatomy-formatter-ts)

- Subject: anatomy
- Concern: formatter
- Layer: processing
- 33 lines of code
- 3 definitions
- 0 call edges

[catalog.formatter.ts](#file-build-scripts-core-formatters-catalog-formatter-ts)

- Subject: catalog
- Concern: formatter
- Layer: processing
- 41 lines of code
- 6 definitions
- 0 call edges

[company.formatter.ts](#file-build-scripts-core-formatters-company-formatter-ts)

- Subject: company
- Concern: formatter
- Layer: processing
- 21 lines of code
- 1 definitions
- 1 call edges

[data.formatter.ts](#file-build-scripts-core-formatters-data-formatter-ts)

- Subject: data
- Concern: formatter
- Layer: processing
- 80 lines of code
- 25 definitions
- 11 call edges

[diagram.formatter.ts](#file-build-scripts-core-formatters-diagram-formatter-ts)

- Subject: diagram
- Concern: formatter
- Layer: processing
- 44 lines of code
- 4 definitions
- 2 call edges

[graph.formatter.ts](#file-build-scripts-core-formatters-graph-formatter-ts)

- Subject: graph
- Concern: formatter
- Layer: processing
- 29 lines of code
- 3 definitions
- 0 call edges

[icons.formatter.ts](#file-build-scripts-core-formatters-icons-formatter-ts)

- Subject: icons
- Concern: formatter
- Layer: processing
- 41 lines of code
- 8 definitions
- 1 call edges

[index.formatter.ts](#file-build-scripts-core-formatters-index-formatter-ts)

- Subject: index
- Concern: formatter
- Layer: processing
- 65 lines of code
- 14 definitions
- 5 call edges

[learning.formatter.ts](#file-build-scripts-core-formatters-learning-formatter-ts)

- Subject: learning
- Concern: formatter
- Layer: processing
- 9 lines of code
- 1 definitions
- 0 call edges

[link.formatter.ts](#file-build-scripts-core-formatters-link-formatter-ts)

- Subject: link
- Concern: formatter
- Layer: processing
- 33 lines of code
- 10 definitions
- 5 call edges

[markdown.formatter.ts](#file-build-scripts-core-formatters-markdown-formatter-ts)

- Subject: markdown
- Concern: formatter
- Layer: processing
- 37 lines of code
- 19 definitions
- 0 call edges

[metric.formatter.ts](#file-build-scripts-core-formatters-metric-formatter-ts)

- Subject: metric
- Concern: formatter
- Layer: processing
- 9 lines of code
- 1 definitions
- 0 call edges

[ontology.formatter.ts](#file-build-scripts-core-formatters-ontology-formatter-ts)

- Subject: ontology
- Concern: formatter
- Layer: processing
- 9 lines of code
- 1 definitions
- 0 call edges

[page.formatter.ts](#file-build-scripts-core-formatters-page-formatter-ts)

- Subject: page
- Concern: formatter
- Layer: processing
- 39 lines of code
- 15 definitions
- 3 call edges

[record.formatter.ts](#file-build-scripts-core-formatters-record-formatter-ts)

- Subject: record
- Concern: formatter
- Layer: processing
- 31 lines of code
- 4 definitions
- 9 call edges

[reference.formatter.ts](#file-build-scripts-core-formatters-reference-formatter-ts)

- Subject: reference
- Concern: formatter
- Layer: processing
- 34 lines of code
- 3 definitions
- 0 call edges

[route.formatter.ts](#file-build-scripts-core-formatters-route-formatter-ts)

- Subject: route
- Concern: formatter
- Layer: processing
- 16 lines of code
- 7 definitions
- 1 call edges

[search.formatter.ts](#file-build-scripts-core-formatters-search-formatter-ts)

- Subject: search
- Concern: formatter
- Layer: processing
- 9 lines of code
- 1 definitions
- 0 call edges

[section.formatter.ts](#file-build-scripts-core-formatters-section-formatter-ts)

- Subject: section
- Concern: formatter
- Layer: processing
- 53 lines of code
- 4 definitions
- 5 call edges

[server.formatter.ts](#file-build-scripts-core-formatters-server-formatter-ts)

- Subject: server
- Concern: formatter
- Layer: processing
- 7 lines of code
- 4 definitions
- 0 call edges

[site.formatter.ts](#file-build-scripts-core-formatters-site-formatter-ts)

- Subject: site
- Concern: formatter
- Layer: processing
- 151 lines of code
- 33 definitions
- 8 call edges

[source.formatter.ts](#file-build-scripts-core-formatters-source-formatter-ts)

- Subject: source
- Concern: formatter
- Layer: processing
- 28 lines of code
- 3 definitions
- 3 call edges

[tab.formatter.ts](#file-build-scripts-core-formatters-tab-formatter-ts)

- Subject: tab
- Concern: formatter
- Layer: processing
- 20 lines of code
- 2 definitions
- 0 call edges

[tree.formatter.ts](#file-build-scripts-core-formatters-tree-formatter-ts)

- Subject: tree
- Concern: formatter
- Layer: processing
- 12 lines of code
- 2 definitions
- 0 call edges

[validation.formatter.ts](#file-build-scripts-core-formatters-validation-formatter-ts)

- Subject: validation
- Concern: formatter
- Layer: processing
- 11 lines of code
- 1 definitions
- 1 call edges

[vocabulary.formatter.ts](#file-build-scripts-core-formatters-vocabulary-formatter-ts)

- Subject: vocabulary
- Concern: formatter
- Layer: processing
- 9 lines of code
- 1 definitions
- 0 call edges

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [formatters](#folder-build-scripts-core-formatters)

## anatomy.formatter.ts

- Subject: anatomy
- Concern: formatter
- Layer: processing

### Stats

Files 1

Lines of code 33

Blank lines 3

Bytes 1502

Definitions 3

Exported 3

Callable 3

Call edges 0

leaf flow 3

Findings no anomalies

renderAnatomyMeasures:5
**leaf** · `in 1` · `out 0`
calls: none
called by: [buildAnatomy](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-anatomy-coordinator-ts)

renderAnatomyIndex:14
**leaf** · `in 1` · `out 0`
calls: none
called by: [writeLinkedPages](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-link-coordinator-ts)

renderAnatomy:23
**leaf** · `in 1` · `out 0`
calls: none
called by: [buildAnatomy](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-anatomy-coordinator-ts)

the file's walk 82 steps

### Syntax kinds

identifier 29

string 18

string_fragment 18

member_expression 16

property_identifier 16

call_expression 12

arguments 12

type_annotation 6

### Once only

program 1

readonly_type 1

array_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.1668a1a4e66a9793335bb5178fd8964524a7666c0242f2b3801999e8cb95942c.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [formatters](#folder-build-scripts-core-formatters)

## catalog.formatter.ts

- Subject: catalog
- Concern: formatter
- Layer: processing

### Stats

Files 1

Lines of code 41

Blank lines 1

Bytes 1554

Definitions 6

Exported 6

Callable 1

Call edges 0

isolated flow 6

Findings no anomalies

llmsAppendix:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ site }:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

grammar:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

markdown:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pages:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

contact:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 112 steps

### Syntax kinds

identifier 56

string_fragment 20

template_substitution 20

import_specifier 14

member_expression 14

property_identifier 14

string 11

lexical_declaration 6

### Once only

program 1

export_statement 1

function_expression 1

predefined_type 1

object_pattern 1

shorthand_property_identifier_pattern 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.5fc2e06db0fd038a97d1f3fe34c669d5ccba3d70c57ad37210306b141452c3ed.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [formatters](#folder-build-scripts-core-formatters)

## company.formatter.ts

- Subject: company
- Concern: formatter
- Layer: processing

### Stats

Files 1

Lines of code 21

Blank lines 1

Bytes 774

Definitions 1

Exported 1

Callable 1

Call edges 1

relay flow 1

Findings no anomalies

renderContact:4
**relay** · `in 1` · `out 1`
calls: [addressLines](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-markdown-formatter-ts)
called by: [contactLeaf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-company-converter-ts)

the file's walk 63 steps

### Syntax kinds

identifier 30

string_fragment 13

member_expression 11

property_identifier 11

string 10

array 9

call_expression 7

arguments 7

### Once only

program 1

export_statement 1

lexical_declaration 1

variable_declarator 1

function_expression 1

type_identifier 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.292b25d50f0fadfbd64a81a95da1ff7dfcadb5b3a44df022e3f7e1f9b4dccbcc.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [formatters](#folder-build-scripts-core-formatters)

## data.formatter.ts

- Subject: data
- Concern: formatter
- Layer: processing

### Stats

Files 1

Lines of code 80

Blank lines 7

Bytes 3337

Definitions 25

Exported 4

Callable 7

Call edges 11

isolated flow 19

relay flow 3

leaf flow 2

entry flow 1

Findings no anomalies

line:49
**leaf** · `in 3` · `out 0`
calls: none
called by: [tableOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-data-formatter-ts), [tableOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-data-formatter-ts), [tableOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-data-formatter-ts)

itemText:33
**relay** · `in 2` · `out 2`
calls: [isObjectValue](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-schema-converter-ts), [valueText](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-data-formatter-ts)
called by: [fieldBlock](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-data-formatter-ts), [renderDataLeaf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-data-formatter-ts)

tableOf:44
**relay** · `in 1` · `out 3`
calls: [line](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-data-formatter-ts), [line](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-data-formatter-ts), [line](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-data-formatter-ts)
called by: [renderDataLeaf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-data-formatter-ts)

fieldBlock:57
**relay** · `in 1` · `out 2`
calls: [isObjectValue](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-schema-converter-ts), [itemText](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-data-formatter-ts)
called by: [renderDataLeaf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-data-formatter-ts)

valueText:18
**leaf** · `in 1` · `out 0`
calls: none
called by: [itemText](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-data-formatter-ts)

renderDataLeaf:70
**entry** · `in 0` · `out 4`
calls: [fieldBlock](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-data-formatter-ts), [itemText](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-data-formatter-ts), [tableOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-data-formatter-ts), [addressLines](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-markdown-formatter-ts)
called by: none

TABLE_KEYS:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NAMING_KEYS:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CELL_SEPARATOR:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ROW_OPEN:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ROW_CLOSE:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RULE_CELL:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PIPE:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ESCAPED_PIPE:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LINE_END:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SPACE:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LIST_SEPARATOR:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ENTRY_JOINER:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

cellText:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

text:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

target:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ columns, rows }:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fields:71
**isolated** · `in 0` · `out 0`
calls: none
called by: none

scalars:72
**isolated** · `in 0` · `out 0`
calls: none
called by: none

record:73
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 374 steps

### Syntax kinds

identifier 169

arguments 51

call_expression 50

member_expression 34

property_identifier 34

string_fragment 31

string 30

binary_expression 27

### Once only

program 1

object_pattern 1

number 1

array_type 1

export_statement 1

object 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.989543142c6bd429d14553529f23ab59e7d4cc8efb5d9c1231d4444448d5aab7.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [formatters](#folder-build-scripts-core-formatters)

## diagram.formatter.ts

- Subject: diagram
- Concern: formatter
- Layer: processing

### Stats

Files 1

Lines of code 44

Blank lines 3

Bytes 1822

Definitions 4

Exported 2

Callable 3

Call edges 2

leaf flow 2

entry flow 1

isolated flow 1

Findings no anomalies

fontFaceRules:11
**leaf** · `in 1` · `out 0`
calls: none
called by: [stageMarkup](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-diagram-formatter-ts)

fontLoads:18
**leaf** · `in 1` · `out 0`
calls: none
called by: [stageMarkup](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-diagram-formatter-ts)

stageMarkup:22
**entry** · `in 0` · `out 2`
calls: [fontFaceRules](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-diagram-formatter-ts), [fontLoads](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-diagram-formatter-ts)
called by: none

config:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 96 steps

### Syntax kinds

identifier 39

string_fragment 33

property_identifier 20

string 18

template_substitution 13

pair 13

call_expression 10

arguments 10

### Once only

program 1

export_statement 1

generic_type 1

type_identifier 1

type_arguments 1

number 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.33a0106c9f66b96fca553a2a08ddeaf3fafe5eca799f2202927aed973e7c6778.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [formatters](#folder-build-scripts-core-formatters)

## graph.formatter.ts

- Subject: graph
- Concern: formatter
- Layer: processing

### Stats

Files 1

Lines of code 29

Blank lines 2

Bytes 1352

Definitions 3

Exported 3

Callable 2

Call edges 0

leaf flow 2

isolated flow 1

Findings no anomalies

renderGraphChunk:4
**leaf** · `in 1` · `out 0`
calls: none
called by: [writeGraphChunks](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-graph-persistence-ts)

renderGraphLoader:13
**leaf** · `in 1` · `out 0`
calls: none
called by: [writeGraphChunks](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-graph-persistence-ts)

entries:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 60 steps

### Syntax kinds

identifier 26

string 17

string_fragment 15

call_expression 7

member_expression 7

property_identifier 7

arguments 7

import_specifier 5

### Once only

program 1

type_identifier 1

readonly_type 1

array_type 1

arrow_function 1

spread_element 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.b14cf01b0ec7549dad5770d279d409f8f2e1c6487b5243e3bdc27daa63418d0a.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [formatters](#folder-build-scripts-core-formatters)

## icons.formatter.ts

- Subject: icons
- Concern: formatter
- Layer: processing

### Stats

Files 1

Lines of code 41

Blank lines 4

Bytes 1837

Definitions 8

Exported 7

Callable 3

Call edges 1

isolated flow 5

leaf flow 2

entry flow 1

Findings no anomalies

renderStylesheet:6
**leaf** · `in 1` · `out 0`
calls: none
called by: [buildIcons](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-icons-coordinator-ts)

renderGlyphs:36
**leaf** · `in 1` · `out 0`
calls: none
called by: [buildIcons](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-icons-coordinator-ts)

glyphTextOf:43
**entry** · `in 0` · `out 1`
calls: [codepointOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-icons-resolver-ts)
called by: none

HEX:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

face:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

base:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

glyphs:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

entries:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 115 steps

### Syntax kinds

identifier 51

string_fragment 37

string 23

call_expression 15

arguments 15

template_substitution 14

member_expression 12

property_identifier 12

### Once only

program 1

number 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.3917c1c5a958a70bc1dfde8790f9dad19d5c6dfaeae6a8599e69a22e79e1e8ec.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [formatters](#folder-build-scripts-core-formatters)

## index.formatter.ts

- Subject: index
- Concern: formatter
- Layer: processing

### Stats

Files 1

Lines of code 65

Blank lines 7

Bytes 3109

Definitions 14

Exported 3

Callable 6

Call edges 5

isolated flow 11

relay flow 2

leaf flow 1

Findings no anomalies

renderIndex:29
**relay** · `in 3` · `out 2`
calls: [facetsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-index-formatter-ts), [addressLines](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-markdown-formatter-ts)
called by: [indexLeaves](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-index-converter-ts), [partLeaves](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-index-converter-ts), [numbersLeaves](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-learning-catalog-converter-ts)

renderSiteIndex:56
**relay** · `in 1` · `out 3`
calls: [versionLine](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-catalog-strings-ts), [addressLines](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-markdown-formatter-ts), [siteIndex](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts)
called by: [siteLeaf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-catalog-converter-ts)

facetsOf:20
**leaf** · `in 1` · `out 0`
calls: none
called by: [renderIndex](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-index-formatter-ts)

SEPARATOR:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SUMMARY_JOINER:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

entryLine:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

target:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

summary:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

partLine:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fields:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

line:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

alternate:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

grammarLine:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

markdown:52
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 318 steps

### Syntax kinds

identifier 142

member_expression 57

property_identifier 57

arguments 39

call_expression 38

string_fragment 37

string 23

template_substitution 17

### Once only

program 1

new_expression 1

type_arguments 1

for_in_statement 1

expression_statement 1

arrow_function 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.3367c4c8796464aaa33037c798664927d0724cd3abc6a5b9b8b52b8585cec714.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [formatters](#folder-build-scripts-core-formatters)

## learning.formatter.ts

- Subject: learning
- Concern: formatter
- Layer: processing

### Stats

Files 1

Lines of code 9

Blank lines 1

Bytes 388

Definitions 1

Exported 1

Callable 1

Call edges 0

leaf flow 1

Findings no anomalies

renderLearning:3
**leaf** · `in 1` · `out 0`
calls: none
called by: [buildLearningMap](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-learning-coordinator-ts)

the file's walk 20 steps

### Syntax kinds

identifier 7

string 5

string_fragment 4

call_expression 3

member_expression 3

property_identifier 3

arguments 3

type_annotation 2

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

export_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.a1f08095351cc737b5a5ec5e5b2a7b3191dd8c5c4a17945e75de2989e8256260.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [formatters](#folder-build-scripts-core-formatters)

## link.formatter.ts

- Subject: link
- Concern: formatter
- Layer: processing

### Stats

Files 1

Lines of code 33

Blank lines 7

Bytes 1582

Definitions 10

Exported 7

Callable 6

Call edges 5

isolated flow 5

leaf flow 3

relay flow 2

Findings no anomalies

linkText:8
**leaf** · `in 5` · `out 0`
calls: none
called by: [placementLine](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-link-formatter-ts), [placementLine](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-link-formatter-ts), [placementLine](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-link-formatter-ts), [renderRecordLeaf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-record-formatter-ts), [renderNumbers](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-route-formatter-ts)

placementLine:30
**relay** · `in 3` · `out 3`
calls: [linkText](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-link-formatter-ts), [linkText](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-link-formatter-ts), [linkText](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-link-formatter-ts)
called by: [renderRecordLeaf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-record-formatter-ts), [renderSectionLeaf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-section-formatter-ts), [renderSourceLeaf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-source-formatter-ts)

relationSections:26
**relay** · `in 3` · `out 2`
calls: [headingOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-link-formatter-ts), [linkSection](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-link-formatter-ts)
called by: [renderRecordLeaf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-record-formatter-ts), [renderSectionLeaf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-section-formatter-ts), [renderSourceLeaf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-source-formatter-ts)

linkSection:17
**leaf** · `in 1` · `out 0`
calls: none
called by: [relationSections](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-link-formatter-ts)

headingOf:21
**leaf** · `in 1` · `out 0`
calls: none
called by: [relationSections](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-link-formatter-ts)

SEPARATOR:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

target:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

linkList:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

label:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ next, previous }:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 156 steps

### Syntax kinds

identifier 63

property_identifier 19

member_expression 17

call_expression 15

arguments 15

type_annotation 13

null 12

lexical_declaration 10

### Once only

program 1

template_string 1

parenthesized_type 1

arrow_function 1

if_statement 1

parenthesized_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.4824ca0d3ad7a4ed24c57fcbf355b2708dfca50217b65e274c6c22c2de77768b.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [formatters](#folder-build-scripts-core-formatters)

## markdown.formatter.ts

- Subject: markdown
- Concern: formatter
- Layer: processing

### Stats

Files 1

Lines of code 37

Blank lines 7

Bytes 1643

Definitions 19

Exported 11

Callable 7

Call edges 0

isolated flow 18

leaf flow 1

Findings no anomalies

addressLines:26
**leaf** · `in 8` · `out 0`
calls: none
called by: [renderContact](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-company-formatter-ts), [renderDataLeaf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-data-formatter-ts), [renderIndex](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-index-formatter-ts), [renderSiteIndex](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-index-formatter-ts), [renderRecordLeaf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-record-formatter-ts), [renderSectionLeaf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-section-formatter-ts), [renderSectionPart](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-section-formatter-ts), [renderSourceLeaf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-source-formatter-ts)

BLANK:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LINE_END:2
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BULLET:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HEADING:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SUBHEADING:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

QUOTE:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TICK:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FENCE_MINIMUM:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

blocks:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

heading:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

quote:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

section:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

held:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

code:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fenced:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

longest:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

run:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fence:42
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 193 steps

### Syntax kinds

identifier 91

binary_expression 26

predefined_type 20

lexical_declaration 19

variable_declarator 19

type_annotation 16

member_expression 15

property_identifier 15

### Once only

program 1

subscript_expression 1

array_pattern 1

template_string 1

for_in_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.9ec59c63bfab1fd47b6f259053d27aa024c114b73bec823ad63a2be8488aba3c.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [formatters](#folder-build-scripts-core-formatters)

## metric.formatter.ts

- Subject: metric
- Concern: formatter
- Layer: processing

### Stats

Files 1

Lines of code 9

Blank lines 1

Bytes 374

Definitions 1

Exported 1

Callable 1

Call edges 0

leaf flow 1

Findings no anomalies

renderMetrics:3
**leaf** · `in 1` · `out 0`
calls: none
called by: [buildMetrics](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-metric-coordinator-ts)

the file's walk 20 steps

### Syntax kinds

identifier 7

string 5

string_fragment 4

call_expression 3

member_expression 3

property_identifier 3

arguments 3

type_annotation 2

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

export_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.011cdbf911bef3eff5b322abe70912471ca2799c6cafa1d4a57aeb1718f6e0bb.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [formatters](#folder-build-scripts-core-formatters)

## ontology.formatter.ts

- Subject: ontology
- Concern: formatter
- Layer: processing

### Stats

Files 1

Lines of code 9

Blank lines 1

Bytes 415

Definitions 1

Exported 1

Callable 1

Call edges 0

leaf flow 1

Findings no anomalies

renderSnapshot:3
**leaf** · `in 1` · `out 0`
calls: none
called by: [buildOntology](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-ontology-coordinator-ts)

the file's walk 20 steps

### Syntax kinds

identifier 7

string 5

string_fragment 4

call_expression 3

member_expression 3

property_identifier 3

arguments 3

type_annotation 2

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

export_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.6186e3c5a4e4594d9b2a1ce550d239177e747d50b167d70ccda05c7ac28edcc8.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [formatters](#folder-build-scripts-core-formatters)

## page.formatter.ts

- Subject: page
- Concern: formatter
- Layer: processing

### Stats

Files 1

Lines of code 39

Blank lines 5

Bytes 1910

Definitions 15

Exported 8

Callable 4

Call edges 3

isolated flow 10

relay flow 3

leaf flow 2

Findings no anomalies

renderFullText:24
**relay** · `in 4` · `out 1`
calls: [withLineEnd](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-page-formatter-ts)
called by: [fullTextOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-payload-coordinator-ts), [fullTextOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-payload-coordinator-ts), [writeDiscovery](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-page-persistence-ts), [writeDiscovery](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-page-persistence-ts)

canonical:20
**leaf** · `in 3` · `out 0`
calls: none
called by: [createLinker](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-link-resolver-ts), [createLinker](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-link-resolver-ts), [createLinker](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-link-resolver-ts)

renderMarkdownPage:17
**relay** · `in 2` · `out 1`
calls: [withLineEnd](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-page-formatter-ts)
called by: [respondMarkdown](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-payload-coordinator-ts), [writeDiscovery](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-page-persistence-ts)

renderPageHtml:35
**relay** · `in 2` · `out 1`
calls: [rewriteDocument](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-adapters-document-adapter-ts)
called by: [writePages](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-page-persistence-ts), [writePages](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-page-persistence-ts)

withLineEnd:13
**leaf** · `in 2` · `out 0`
calls: none
called by: [renderFullText](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-page-formatter-ts), [renderMarkdownPage](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-page-formatter-ts)

SEPARATOR:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BLANK:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LINE_END:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HEADING_MARK:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

QUOTE_MARK:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CANONICAL_LABEL:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pages:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

heading:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

summary:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

consent:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 198 steps

### Syntax kinds

identifier 87

member_expression 30

property_identifier 30

lexical_declaration 17

variable_declarator 17

call_expression 15

arguments 15

type_annotation 13

### Once only

program 1

optional_chain 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.08ed6b68e961b40ce26cf72453daafef8342fd9676a708802e4333065e38a693.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [formatters](#folder-build-scripts-core-formatters)

## record.formatter.ts

- Subject: record
- Concern: formatter
- Layer: processing

### Stats

Files 1

Lines of code 31

Blank lines 3

Bytes 1398

Definitions 4

Exported 1

Callable 2

Call edges 9

isolated flow 2

leaf flow 1

relay flow 1

Findings no anomalies

textField:8
**leaf** · `in 5` · `out 0`
calls: none
called by: [renderRecordLeaf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-record-formatter-ts), [renderRecordLeaf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-record-formatter-ts), [renderRecordLeaf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-record-formatter-ts), [renderRecordLeaf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-record-formatter-ts), [renderRecordLeaf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-record-formatter-ts)

renderRecordLeaf:16
**relay** · `in 1` · `out 9`
calls: [linkText](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-link-formatter-ts), [placementLine](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-link-formatter-ts), [relationSections](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-link-formatter-ts), [addressLines](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-markdown-formatter-ts), [textField](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-record-formatter-ts), [textField](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-record-formatter-ts), [textField](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-record-formatter-ts), [textField](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-record-formatter-ts), [textField](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-record-formatter-ts)
called by: [recordLeaves](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-record-converter-ts)

SEPARATOR:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

value:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 118 steps

### Syntax kinds

identifier 58

string 19

string_fragment 19

call_expression 16

arguments 16

member_expression 13

property_identifier 13

array 11

### Once only

program 1

union_type 1

literal_type 1

if_statement 1

parenthesized_expression 1

unary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.4065b0e274cdedb7b248ebeec7e10531c7bd4973cffa643a0f36c3c81ba868a9.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [formatters](#folder-build-scripts-core-formatters)

## reference.formatter.ts

- Subject: reference
- Concern: formatter
- Layer: processing

### Stats

Files 1

Lines of code 34

Blank lines 2

Bytes 1428

Definitions 3

Exported 3

Callable 2

Call edges 0

leaf flow 2

isolated flow 1

Findings no anomalies

renderReferenceFace:9
**leaf** · `in 1` · `out 0`
calls: none
called by: [buildOntology](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-ontology-coordinator-ts)

renderReferenceLoader:18
**leaf** · `in 1` · `out 0`
calls: none
called by: [buildOntology](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-ontology-coordinator-ts)

entries:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 60 steps

### Syntax kinds

identifier 26

string 17

string_fragment 15

call_expression 7

member_expression 7

property_identifier 7

arguments 7

import_specifier 5

### Once only

program 1

type_identifier 1

readonly_type 1

array_type 1

arrow_function 1

spread_element 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.97db4885c2b86020a49c20621c25fbb40118060f44cea163d812db3884f267e2.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [formatters](#folder-build-scripts-core-formatters)

## route.formatter.ts

- Subject: route
- Concern: formatter
- Layer: processing

### Stats

Files 1

Lines of code 16

Blank lines 3

Bytes 943

Definitions 7

Exported 5

Callable 2

Call edges 1

isolated flow 5

leaf flow 1

relay flow 1

Findings no anomalies

renderNumbers:8
**relay** · `in 2` · `out 1`
calls: [linkText](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-link-formatter-ts)
called by: [numberPart](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-learning-catalog-converter-ts), [numbersLeaves](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-learning-catalog-converter-ts)

renderRoute:12
**leaf** · `in 1` · `out 0`
calls: none
called by: [routeLeaf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-learning-catalog-converter-ts)

SEPARATOR:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ITEM:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lines:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

requires:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

after:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 112 steps

### Syntax kinds

identifier 47

call_expression 14

arguments 14

member_expression 14

property_identifier 14

string_fragment 10

string 8

template_substitution 8

### Once only

program 1

type_predicate_annotation 1

type_predicate 1

null 1

ternary_expression 1

number 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.5f5ae61e09d9ab735e5d2fb1edcd832e38046cb97e52787c3c00bff1b095edcd.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [formatters](#folder-build-scripts-core-formatters)

## search.formatter.ts

- Subject: search
- Concern: formatter
- Layer: processing

### Stats

Files 1

Lines of code 9

Blank lines 1

Bytes 389

Definitions 1

Exported 1

Callable 1

Call edges 0

leaf flow 1

Findings no anomalies

renderSearchAsset:3
**leaf** · `in 1` · `out 0`
calls: none
called by: [deriveGraph](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-graph-coordinator-ts)

the file's walk 20 steps

### Syntax kinds

identifier 7

string 5

string_fragment 4

call_expression 3

member_expression 3

property_identifier 3

arguments 3

type_annotation 2

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

export_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.e025cc1f9bc7c2b801ad914339191e9bd112a063ee8b2d4d463008bdd558a1fd.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [formatters](#folder-build-scripts-core-formatters)

## section.formatter.ts

- Subject: section
- Concern: formatter
- Layer: processing

### Stats

Files 1

Lines of code 53

Blank lines 3

Bytes 1822

Definitions 4

Exported 2

Callable 3

Call edges 5

entry flow 1

isolated flow 1

leaf flow 1

relay flow 1

Findings no anomalies

renderSectionPart:22
**relay** · `in 1` · `out 1`
calls: [addressLines](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-markdown-formatter-ts)
called by: [subsectionPart](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-section-segment-converter-ts)

routeLines:6
**leaf** · `in 1` · `out 0`
calls: none
called by: [renderSectionLeaf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-section-formatter-ts)

renderSectionLeaf:38
**entry** · `in 0` · `out 4`
calls: [placementLine](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-link-formatter-ts), [relationSections](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-link-formatter-ts), [addressLines](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-markdown-formatter-ts), [routeLines](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-section-formatter-ts)
called by: none

steps:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 150 steps

### Syntax kinds

identifier 72

call_expression 17

arguments 17

member_expression 16

property_identifier 16

string_fragment 13

import_specifier 12

type_annotation 12

### Once only

program 1

if_statement 1

parenthesized_expression 1

number 1

arrow_function 1

type_predicate_annotation 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.9528a64b6bd331259110bf6ff3d7abd66603e2d06c68fd77ff62bc9fa49d2a58.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [formatters](#folder-build-scripts-core-formatters)

## server.formatter.ts

- Subject: server
- Concern: formatter
- Layer: processing

### Stats

Files 1

Lines of code 7

Blank lines 2

Bytes 362

Definitions 4

Exported 3

Callable 1

Call edges 0

isolated flow 4

Findings no anomalies

LINE_END:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

prefixLines:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parts:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rest:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 44 steps

### Syntax kinds

identifier 19

property_identifier 5

lexical_declaration 4

variable_declarator 4

required_parameter 4

type_annotation 4

string 3

string_fragment 3

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

escape_sequence 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.64f043bb2ae670cb180e403ea5ac4fa809c352d10d56f45ed73f256266338311.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [formatters](#folder-build-scripts-core-formatters)

## site.formatter.ts

- Subject: site
- Concern: formatter
- Layer: processing

### Stats

Files 1

Lines of code 151

Blank lines 12

Bytes 6136

Definitions 33

Exported 25

Callable 11

Call edges 8

isolated flow 23

relay flow 5

leaf flow 4

entry flow 1

Findings no anomalies

renderRoutePayload:59
**relay** · `in 3` · `out 2`
calls: [renderPayload](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-site-formatter-ts), [routeContentOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-selectors-site-selector-ts)
called by: [routeFingerprint](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-route-converter-ts), [respondJson](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-payload-coordinator-ts), [writeDiscovery](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-page-persistence-ts)

renderLlms:126
**relay** · `in 1` · `out 2`
calls: [trainingConsent](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-site-strings-ts), [fullTextParts](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-selectors-site-selector-ts)
called by: [writeDiscovery](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-page-persistence-ts)

urlEntry:63
**relay** · `in 1` · `out 1`
calls: [escapeXml](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-site-formatter-ts)
called by: [renderUrlSet](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-site-formatter-ts)

renderSitemapParts:94
**relay** · `in 1` · `out 1`
calls: [oversizeSitemap](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-page-strings-ts)
called by: [writeSitemapParts](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-page-persistence-ts)

renderRobots:111
**relay** · `in 1` · `out 1`
calls: [trainingConsent](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-site-strings-ts)
called by: [writeDiscovery](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-page-persistence-ts)

escapeXml:34
**leaf** · `in 1` · `out 0`
calls: none
called by: [urlEntry](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-site-formatter-ts)

renderPayload:46
**leaf** · `in 1` · `out 0`
calls: none
called by: [renderRoutePayload](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-site-formatter-ts)

renderSitemap:68
**leaf** · `in 1` · `out 0`
calls: none
called by: [writeDiscovery](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-page-persistence-ts)

renderSitemapIndex:79
**leaf** · `in 1` · `out 0`
calls: none
called by: [writeSitemapIndex](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-page-persistence-ts)

renderUrlSet:90
**entry** · `in 0` · `out 1`
calls: [urlEntry](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-site-formatter-ts)
called by: none

SLASH:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

JSON_INDENT:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SITEMAP_OPEN:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SITEMAP_CLOSE:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SITEMAP_INDEX_OPEN:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SITEMAP_INDEX_CLOSE:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

XML_ESCAPES:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

out:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

isoDate:42
**isolated** · `in 0` · `out 0`
calls: none
called by: none

payload:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

stamp:70
**isolated** · `in 0` · `out 0`
calls: none
called by: none

entries:83
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lastmod:84
**isolated** · `in 0` · `out 0`
calls: none
called by: none

count:98
**isolated** · `in 0` · `out 0`
calls: none
called by: none

listed:100
**isolated** · `in 0` · `out 0`
calls: none
called by: none

body:101
**isolated** · `in 0` · `out 0`
calls: none
called by: none

partRoute:102
**isolated** · `in 0` · `out 0`
calls: none
called by: none

bytes:103
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ author, consent, site }:112
**isolated** · `in 0` · `out 0`
calls: none
called by: none

agents:113
**isolated** · `in 0` · `out 0`
calls: none
called by: none

links:127
**isolated** · `in 0` · `out 0`
calls: none
called by: none

texts:130
**isolated** · `in 0` · `out 0`
calls: none
called by: none

payloads:131
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 528 steps

### Syntax kinds

identifier 238

property_identifier 68

string_fragment 61

member_expression 60

string 50

arguments 42

call_expression 39

lexical_declaration 35

### Once only

program 1

for_in_statement 1

expression_statement 1

augmented_assignment_expression 1

undefined 1

parenthesized_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.749394b93e3da50c22ceba3d05d7ae6e761e862238ab1548efc69c03eb6c64ad.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [formatters](#folder-build-scripts-core-formatters)

## source.formatter.ts

- Subject: source
- Concern: formatter
- Layer: processing

### Stats

Files 1

Lines of code 28

Blank lines 2

Bytes 1198

Definitions 3

Exported 1

Callable 2

Call edges 3

isolated flow 2

entry flow 1

Findings no anomalies

renderSourceLeaf:10
**entry** · `in 0` · `out 3`
calls: [placementLine](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-link-formatter-ts), [relationSections](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-link-formatter-ts), [addressLines](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-markdown-formatter-ts)
called by: none

definitionLine:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

exported:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 103 steps

### Syntax kinds

identifier 49

string_fragment 14

member_expression 14

property_identifier 14

import_specifier 11

string 11

call_expression 11

arguments 11

### Once only

program 1

export_statement 1

union_type 1

literal_type 1

spread_element 1

binary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.5bcc6c8271ba2d880cd5003dc91f43620517827c888158c8e22859d6718a76ca.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [formatters](#folder-build-scripts-core-formatters)

## tab.formatter.ts

- Subject: tab
- Concern: formatter
- Layer: processing

### Stats

Files 1

Lines of code 20

Blank lines 2

Bytes 832

Definitions 2

Exported 2

Callable 2

Call edges 0

leaf flow 2

Findings no anomalies

renderTabs:4
**leaf** · `in 1` · `out 0`
calls: none
called by: [buildTabs](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-tab-persistence-ts)

renderBakedTabs:13
**leaf** · `in 1` · `out 0`
calls: none
called by: [writeLinkedPages](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-link-coordinator-ts)

the file's walk 49 steps

### Syntax kinds

identifier 17

string 10

string_fragment 9

member_expression 9

property_identifier 9

call_expression 7

arguments 7

type_annotation 4

### Once only

program 1

spread_element 1

arrow_function 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.ae2ae6a5cb01571f71622950b44ae1827330f77b1b6a4a4085cf2e752fec1993.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [formatters](#folder-build-scripts-core-formatters)

## tree.formatter.ts

- Subject: tree
- Concern: formatter
- Layer: processing

### Stats

Files 1

Lines of code 12

Blank lines 2

Bytes 512

Definitions 2

Exported 1

Callable 1

Call edges 0

isolated flow 1

leaf flow 1

Findings no anomalies

renderTreeDeclarations:5
**leaf** · `in 1` · `out 0`
calls: none
called by: [persistTreeDeclarations](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-tree-persistence-ts)

INDENT:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 21 steps

### Syntax kinds

identifier 8

string 5

string_fragment 4

lexical_declaration 2

variable_declarator 2

type_annotation 2

call_expression 2

member_expression 2

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

number 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.0640f2990af0569352ebce984a447bc3b33cc137dc7c74a777a81d732f400de1.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [formatters](#folder-build-scripts-core-formatters)

## validation.formatter.ts

- Subject: validation
- Concern: formatter
- Layer: processing

### Stats

Files 1

Lines of code 11

Blank lines 1

Bytes 500

Definitions 1

Exported 1

Callable 1

Call edges 1

entry flow 1

Findings no anomalies

reportOf:4
**entry** · `in 0` · `out 1`
calls: [discoveryFindingsHeading](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-validation-strings-ts)
called by: none

the file's walk 35 steps

### Syntax kinds

identifier 14

member_expression 6

property_identifier 6

string 4

string_fragment 4

import_specifier 3

call_expression 3

arguments 3

### Once only

program 1

export_statement 1

lexical_declaration 1

variable_declarator 1

function_expression 1

readonly_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.63c939a26f853fcda690034345d219ce4a007f4b8aedc9d25ef95323c14a90d7.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [formatters](#folder-build-scripts-core-formatters)

## vocabulary.formatter.ts

- Subject: vocabulary
- Concern: formatter
- Layer: processing

### Stats

Files 1

Lines of code 9

Blank lines 1

Bytes 447

Definitions 1

Exported 1

Callable 1

Call edges 0

leaf flow 1

Findings no anomalies

renderVocabulary:3
**leaf** · `in 1` · `out 0`
calls: none
called by: [buildOntology](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-ontology-coordinator-ts)

the file's walk 20 steps

### Syntax kinds

identifier 7

string 5

string_fragment 4

call_expression 3

member_expression 3

property_identifier 3

arguments 3

type_annotation 2

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

export_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.2287e26afe678840423f80d8a6fefc7ac34ea951c84eec800a30154a6ce5c430.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core)

## guards

A **concern** on the **infrastructure** layer holding **2** files, **19** lines of code, **2** definitions and **2** call edges.

### Stats

Files 2

Lines of code 19

Blank lines 2

Bytes 841

Definitions 2

Exported 2

Callable 2

Call edges 2

relay flow 2

Findings no anomalies

the folder's walk 58 steps

### Files

[catalog.guard.ts](#file-build-scripts-core-guards-catalog-guard-ts)

- Subject: catalog
- Concern: guard
- Layer: infrastructure
- 10 lines of code
- 1 definitions
- 1 call edges

[site.guard.ts](#file-build-scripts-core-guards-site-guard-ts)

- Subject: site
- Concern: guard
- Layer: infrastructure
- 9 lines of code
- 1 definitions
- 1 call edges

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [guards](#folder-build-scripts-core-guards)

## catalog.guard.ts

- Subject: catalog
- Concern: guard
- Layer: infrastructure

### Stats

Files 1

Lines of code 10

Blank lines 1

Bytes 443

Definitions 1

Exported 1

Callable 1

Call edges 1

relay flow 1

Findings no anomalies

guardPages:5
**relay** · `in 1` · `out 1`
calls: [reservedPageId](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-catalog-strings-ts)
called by: [buildCatalog](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-catalog-coordinator-ts)

the file's walk 30 steps

### Syntax kinds

identifier 13

member_expression 4

property_identifier 4

import_statement 3

import_clause 3

named_imports 3

import_specifier 3

string 3

### Once only

program 1

export_statement 1

lexical_declaration 1

variable_declarator 1

function_expression 1

formal_parameters 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.0d6e1c51a388d3a8a73810d8fa90f0e115dd615c23738305d891e4972245d621.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [guards](#folder-build-scripts-core-guards)

## site.guard.ts

- Subject: site
- Concern: guard
- Layer: infrastructure

### Stats

Files 1

Lines of code 9

Blank lines 1

Bytes 398

Definitions 1

Exported 1

Callable 1

Call edges 1

relay flow 1

Findings no anomalies

ontologyOf:5
**relay** · `in 1` · `out 1`
calls: [missingOntology](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-site-strings-ts)
called by: [run](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-steps-graph-step-ts)

the file's walk 28 steps

### Syntax kinds

identifier 12

import_statement 3

import_clause 3

named_imports 3

import_specifier 3

string 3

string_fragment 3

type_annotation 3

### Once only

program 1

export_statement 1

lexical_declaration 1

variable_declarator 1

function_expression 1

formal_parameters 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.33a3377db9a2d8cb734cfc9fc3e1530e1da5aa31445050938f6d0b41edef54c9.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core)

## ids

A **concern** on the **infrastructure** layer holding **1** file, **5** lines of code, **5** definitions and **0** call edges.

### Stats

Files 1

Lines of code 5

Blank lines 0

Bytes 208

Definitions 5

Exported 5

Callable 0

Call edges 0

isolated flow 5

Findings no anomalies

the folder's walk 15 steps

### Files

[element.ids.ts](#file-build-scripts-core-ids-element-ids-ts)

- Subject: element
- Concern: ids
- Layer: infrastructure
- 5 lines of code
- 5 definitions
- 0 call edges

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [ids](#folder-build-scripts-core-ids)

## element.ids.ts

- Subject: element
- Concern: ids
- Layer: infrastructure

### Stats

Files 1

Lines of code 5

Blank lines 0

Bytes 208

Definitions 5

Exported 5

Callable 0

Call edges 0

isolated flow 5

Findings no anomalies

HREF_ATTRIBUTE:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CONTENT_ATTRIBUTE:2
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ALT_ATTRIBUTE:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ARIA_LABEL_ATTRIBUTE:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TITLE_ATTRIBUTE:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 15 steps

### Syntax kinds

export_statement 5

lexical_declaration 5

variable_declarator 5

identifier 5

string 5

string_fragment 5

program 1

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.45e864362b3ac5b0ca5bbad2ce2442bc9bfd1f5a01c11fcf2809b5312f340f30.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core)

## loaders

A **concern** on the **infrastructure** layer holding **18** files, **719** lines of code, **186** definitions and **32** call edges.

### Stats

Files 18

Lines of code 719

Blank lines 78

Bytes 32668

Definitions 186

Exported 90

Callable 63

Call edges 32

isolated flow 149

leaf flow 18

entry flow 10

relay flow 9

Findings no anomalies

the folder's walk 3205 steps

### Files

[asset.loader.ts](#file-build-scripts-core-loaders-asset-loader-ts)

- Subject: asset
- Concern: loader
- Layer: infrastructure
- 9 lines of code
- 2 definitions
- 1 call edges

[build.loader.ts](#file-build-scripts-core-loaders-build-loader-ts)

- Subject: build
- Concern: loader
- Layer: infrastructure
- 30 lines of code
- 9 definitions
- 0 call edges

[catalog.loader.ts](#file-build-scripts-core-loaders-catalog-loader-ts)

- Subject: catalog
- Concern: loader
- Layer: infrastructure
- 58 lines of code
- 5 definitions
- 0 call edges

[coordination.loader.ts](#file-build-scripts-core-loaders-coordination-loader-ts)

- Subject: coordination
- Concern: loader
- Layer: infrastructure
- 19 lines of code
- 7 definitions
- 1 call edges

[diagram.loader.ts](#file-build-scripts-core-loaders-diagram-loader-ts)

- Subject: diagram
- Concern: loader
- Layer: infrastructure
- 55 lines of code
- 16 definitions
- 1 call edges

[folder.loader.ts](#file-build-scripts-core-loaders-folder-loader-ts)

- Subject: folder
- Concern: loader
- Layer: infrastructure
- 15 lines of code
- 3 definitions
- 0 call edges

[graph.loader.ts](#file-build-scripts-core-loaders-graph-loader-ts)

- Subject: graph
- Concern: loader
- Layer: infrastructure
- 22 lines of code
- 6 definitions
- 3 call edges

[heritage.loader.ts](#file-build-scripts-core-loaders-heritage-loader-ts)

- Subject: heritage
- Concern: loader
- Layer: infrastructure
- 43 lines of code
- 16 definitions
- 2 call edges

[icons.loader.ts](#file-build-scripts-core-loaders-icons-loader-ts)

- Subject: icons
- Concern: loader
- Layer: infrastructure
- 36 lines of code
- 7 definitions
- 0 call edges

[manifest.loader.ts](#file-build-scripts-core-loaders-manifest-loader-ts)

- Subject: manifest
- Concern: loader
- Layer: infrastructure
- 21 lines of code
- 10 definitions
- 0 call edges

[metric.loader.ts](#file-build-scripts-core-loaders-metric-loader-ts)

- Subject: metric
- Concern: loader
- Layer: infrastructure
- 19 lines of code
- 7 definitions
- 3 call edges

[reference.loader.ts](#file-build-scripts-core-loaders-reference-loader-ts)

- Subject: reference
- Concern: loader
- Layer: infrastructure
- 19 lines of code
- 6 definitions
- 1 call edges

[search.loader.ts](#file-build-scripts-core-loaders-search-loader-ts)

- Subject: search
- Concern: loader
- Layer: infrastructure
- 24 lines of code
- 2 definitions
- 0 call edges

[site.loader.ts](#file-build-scripts-core-loaders-site-loader-ts)

- Subject: site
- Concern: loader
- Layer: infrastructure
- 104 lines of code
- 22 definitions
- 8 call edges

[source.loader.ts](#file-build-scripts-core-loaders-source-loader-ts)

- Subject: source
- Concern: loader
- Layer: infrastructure
- 7 lines of code
- 2 definitions
- 0 call edges

[structure.loader.ts](#file-build-scripts-core-loaders-structure-loader-ts)

- Subject: structure
- Concern: loader
- Layer: infrastructure
- 80 lines of code
- 27 definitions
- 4 call edges

[surface.loader.ts](#file-build-scripts-core-loaders-surface-loader-ts)

- Subject: surface
- Concern: loader
- Layer: infrastructure
- 11 lines of code
- 4 definitions
- 0 call edges

[tree.loader.ts](#file-build-scripts-core-loaders-tree-loader-ts)

- Subject: tree
- Concern: loader
- Layer: infrastructure
- 147 lines of code
- 35 definitions
- 8 call edges

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [loaders](#folder-build-scripts-core-loaders)

## asset.loader.ts

- Subject: asset
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 9

Blank lines 1

Bytes 445

Definitions 2

Exported 2

Callable 1

Call edges 1

entry flow 1

isolated flow 1

Findings no anomalies

walk:5
**entry** · `in 0` · `out 1`
calls: [toPosix](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-asset-resolver-ts)
called by: none

target:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 50 steps

### Syntax kinds

identifier 23

call_expression 7

arguments 7

import_specifier 4

property_identifier 4

import_statement 3

import_clause 3

named_imports 3

### Once only

program 1

export_statement 1

function_expression 1

array_type 1

object 1

pair 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.88be9934f54945e9b050831e3a236b277315eb321c53ac63ff7fa469e18a5693.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [loaders](#folder-build-scripts-core-loaders)

## build.loader.ts

- Subject: build
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 30

Blank lines 5

Bytes 1423

Definitions 9

Exported 8

Callable 4

Call edges 0

isolated flow 7

leaf flow 2

Findings no anomalies

readOrNull:13
**leaf** · `in 2` · `out 0`
calls: none
called by: [isServedUrl](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-build-validator-ts), [sourcePageFindings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-source-page-validator-ts)

buildOutput:9
**leaf** · `in 1` · `out 0`
calls: none
called by: [checkDiagrams](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-asset-validator-ts)

SLASH:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

target:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sourcePagePaths:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

root:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

file:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pageIds:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ids:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 145 steps

### Syntax kinds

identifier 60

call_expression 22

arguments 22

property_identifier 15

member_expression 13

string 9

string_fragment 9

lexical_declaration 9

### Once only

program 1

union_type 1

literal_type 1

ternary_expression 1

if_statement 1

parenthesized_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.a382a6f340e0dd578e1403f06661d140a6896d290f2473650f6f612d5d0313b7.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [loaders](#folder-build-scripts-core-loaders)

## catalog.loader.ts

- Subject: catalog
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 58

Blank lines 2

Bytes 1895

Definitions 5

Exported 4

Callable 2

Call edges 0

isolated flow 5

Findings no anomalies

load:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

loadWebModules:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[analyzer, anatomy, company, corpus, evidence, folder, learning, links]: 12

**isolated** · `in 0` · `out 0`
calls: none
called by: none

[markup, matcher, ontology, reference, search, searchConstants, source, vocabulary]: 22

**isolated** · `in 0` · `out 0`
calls: none
called by: none

[anatomyConstants, anatomyIds, definition, evidenceConstants]: 32

**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 159 steps

### Syntax kinds

identifier 76

call_expression 24

arguments 24

string 22

string_fragment 22

shorthand_property_identifier 20

type_identifier 12

lexical_declaration 5

### Once only

program 1

type_parameters 1

type_parameter 1

constraint 1

index_type_query 1

subscript_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.aebd7024bd53b7df0d255d85417e6982d0f6fbc30f2e4b71b150d6e4b39c8d9d.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [loaders](#folder-build-scripts-core-loaders)

## coordination.loader.ts

- Subject: coordination
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 19

Blank lines 3

Bytes 794

Definitions 7

Exported 3

Callable 2

Call edges 1

isolated flow 5

entry flow 1

leaf flow 1

Findings no anomalies

listedFiles:7
**leaf** · `in 1` · `out 0`
calls: none
called by: [shippedEntries](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-loaders-coordination-loader-ts)

shippedEntries:15
**entry** · `in 0` · `out 1`
calls: [listedFiles](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-loaders-coordination-loader-ts)
called by: none

MANIFEST:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FILES_KEY:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

listed:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

manifest:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parsed:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 77 steps

### Syntax kinds

identifier 37

string 7

string_fragment 7

lexical_declaration 7

variable_declarator 7

predefined_type 7

call_expression 7

arguments 7

### Once only

program 1

null 1

subscript_expression 1

ternary_expression 1

arrow_function 1

type_predicate_annotation 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.b6b6e469fa38eac0a3b92d85139a521434d7a7819192ac800b40f6137360491f.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [loaders](#folder-build-scripts-core-loaders)

## diagram.loader.ts

- Subject: diagram
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 55

Blank lines 6

Bytes 2312

Definitions 16

Exported 4

Callable 5

Call edges 1

isolated flow 14

entry flow 1

leaf flow 1

Findings no anomalies

collectSources:18
**leaf** · `in 1` · `out 0`
calls: none
called by: [discoverSources](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-loaders-diagram-loader-ts)

discoverSources:53
**entry** · `in 0` · `out 1`
calls: [collectSources](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-loaders-diagram-loader-ts)
called by: none

STRINGS_CONCERN:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

STRINGS_SUFFIX:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DIAGRAM_KIND:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

KIND_SLOT:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TEXT_SLOT:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MEMBER:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MEMBER_BELOW_ROOT:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

text:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

stringsFiles:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

byCodePoint:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

loadModule:48
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sources:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

seen:55
**isolated** · `in 0` · `out 0`
calls: none
called by: none

loaded:56
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 242 steps

### Syntax kinds

identifier 105

arguments 35

call_expression 33

member_expression 22

property_identifier 22

string_fragment 18

string 17

lexical_declaration 17

### Once only

program 1

template_string 1

template_substitution 1

number 1

import 1

export_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.1f5fbbc6377aca537d6568c5f63d0cb28aac328df7eff63437f32a0da62cbc63.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [loaders](#folder-build-scripts-core-loaders)

## folder.loader.ts

- Subject: folder
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 15

Blank lines 1

Bytes 597

Definitions 3

Exported 3

Callable 1

Call edges 0

isolated flow 2

leaf flow 1

Findings no anomalies

importFolder:6
**leaf** · `in 2` · `out 0`
calls: none
called by: [buildGraph](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-graph-coordinator-ts), [discoverSteps](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-pipelines-site-pipeline-ts)

folder:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

files:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 67 steps

### Syntax kinds

identifier 28

call_expression 11

arguments 11

member_expression 7

property_identifier 7

required_parameter 6

import_statement 4

import_clause 4

### Once only

program 1

export_statement 1

function_expression 1

generic_type 1

type_identifier 1

type_arguments 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.3a78ddae41e797ee2c9655f07f239c01794e6cf822f20b3804bedfb9815ed980.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [loaders](#folder-build-scripts-core-loaders)

## graph.loader.ts

- Subject: graph
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 22

Blank lines 3

Bytes 1097

Definitions 6

Exported 4

Callable 2

Call edges 3

isolated flow 4

entry flow 1

leaf flow 1

Findings no anomalies

isGraph:10
**leaf** · `in 1` · `out 0`
calls: none
called by: [readGraphReport](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-loaders-graph-loader-ts)

readGraphReport:14
**entry** · `in 0` · `out 3`
calls: [graphReportEmpty](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-graph-strings-ts), [graphReportMissing](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-graph-strings-ts), [isGraph](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-loaders-graph-loader-ts)
called by: none

REPORT_KEY:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

path:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

report:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

graph:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 95 steps

### Syntax kinds

identifier 43

arguments 15

call_expression 13

string 11

string_fragment 11

import_specifier 8

import_statement 6

import_clause 6

### Once only

program 1

required_parameter 1

type_predicate_annotation 1

type_predicate 1

export_statement 1

object_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.ec160281ef3c3993341a6fec9c7ff706467cd4050860f32ee90ccdd492c23be9.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [loaders](#folder-build-scripts-core-loaders)

## heritage.loader.ts

- Subject: heritage
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 43

Blank lines 8

Bytes 2022

Definitions 16

Exported 4

Callable 6

Call edges 2

isolated flow 13

entry flow 1

leaf flow 1

relay flow 1

Findings no anomalies

chainFrom:20
**relay** · `in 1` · `out 1`
calls: [isInside](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-loaders-heritage-loader-ts)
called by: [inheritedFiles](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-loaders-heritage-loader-ts)

isInside:16
**leaf** · `in 1` · `out 0`
calls: none
called by: [chainFrom](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-loaders-heritage-loader-ts)

inheritedFiles:41
**entry** · `in 0` · `out 1`
calls: [chainFrom](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-loaders-heritage-loader-ts)
called by: none

EXTENDS_KEY:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RELATIVE_MARK:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

extendsOf:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parsed:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

target:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

absolute:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

name:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

next:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

JSON_SUFFIX:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

isConfigFile:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

seen:42
**isolated** · `in 0` · `out 0`
calls: none
called by: none

withInherited:48
**isolated** · `in 0` · `out 0`
calls: none
called by: none

inherited:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 229 steps

### Syntax kinds

identifier 107

arguments 22

call_expression 21

type_annotation 19

lexical_declaration 17

variable_declarator 17

property_identifier 16

member_expression 15

### Once only

program 1

union_type 1

literal_type 1

subscript_expression 1

generic_type 1

expression_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.eb750614a6e213721fdc68dc81d89599429c7f604be8762b24d813fa5c5f7487.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [loaders](#folder-build-scripts-core-loaders)

## icons.loader.ts

- Subject: icons
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 36

Blank lines 5

Bytes 1801

Definitions 7

Exported 2

Callable 4

Call edges 0

isolated flow 7

Findings no anomalies

MEMBER:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MEMBER_BELOW_ROOT:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

iconFiles:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

loadModule:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

iconNamesOf:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

discoverIcons:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

loaded:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 189 steps

### Syntax kinds

identifier 75

arguments 31

call_expression 30

member_expression 23

property_identifier 23

string_fragment 13

formal_parameters 13

required_parameter 13

### Once only

program 1

template_string 1

template_substitution 1

number 1

import 1

if_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.2ad8052d83d5a3a4af50dd224ab92ef612058d6369e7b8f116cfe7044bc00314.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [loaders](#folder-build-scripts-core-loaders)

## manifest.loader.ts

- Subject: manifest
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 21

Blank lines 4

Bytes 1250

Definitions 10

Exported 7

Callable 3

Call edges 0

isolated flow 10

Findings no anomalies

SELF_GOVERNED_KEY:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GOVERNED_PATH_KEY:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parsedAt:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

principlesOf:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

governance:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

principles:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

selfGovernedPathOf:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parsed:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

governed:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

path:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 123 steps

### Syntax kinds

identifier 59

call_expression 13

arguments 13

string 11

string_fragment 11

lexical_declaration 11

variable_declarator 11

predefined_type 8

### Once only

program 1

readonly_type 1

array_type 1

number 1

arrow_function 1

type_predicate_annotation 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.c8490a3123a624a11d75169c58c8d60200989bbb63fde81d69ef8f7ab4f2e929.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [loaders](#folder-build-scripts-core-loaders)

## metric.loader.ts

- Subject: metric
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 19

Blank lines 4

Bytes 975

Definitions 7

Exported 3

Callable 3

Call edges 3

isolated flow 4

entry flow 1

leaf flow 1

relay flow 1

Findings no anomalies

isGroupList:8
**leaf** · `in 2` · `out 0`
calls: none
called by: [isMetricSnapshot](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-loaders-metric-loader-ts), [isMetricSnapshot](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-loaders-metric-loader-ts)

isMetricSnapshot:12
**relay** · `in 1` · `out 2`
calls: [isGroupList](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-loaders-metric-loader-ts), [isGroupList](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-loaders-metric-loader-ts)
called by: [loadMetricSnapshot](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-loaders-metric-loader-ts)

loadMetricSnapshot:16
**entry** · `in 0` · `out 1`
calls: [isMetricSnapshot](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-loaders-metric-loader-ts)
called by: none

ONTOLOGY_MODULE:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ONTOLOGY_EXPORT:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

loaded:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ontology:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 77 steps

### Syntax kinds

identifier 36

arguments 9

call_expression 8

string 7

string_fragment 7

lexical_declaration 7

variable_declarator 7

type_annotation 5

### Once only

program 1

type_predicate_annotation 1

type_predicate 1

export_statement 1

generic_type 1

type_arguments 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.a0e20775be38f3a79e5bfe429c5d5ca5180238ef42fe4b392445c27155c3afb5.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [loaders](#folder-build-scripts-core-loaders)

## reference.loader.ts

- Subject: reference
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 19

Blank lines 3

Bytes 953

Definitions 6

Exported 4

Callable 2

Call edges 1

isolated flow 4

entry flow 1

leaf flow 1

Findings no anomalies

targetsIn:7
**leaf** · `in 1` · `out 0`
calls: none
called by: [referenceTargetsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-loaders-reference-loader-ts)

referenceTargetsOf:11
**entry** · `in 0` · `out 1`
calls: [targetsIn](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-loaders-reference-loader-ts)
called by: none

CHANNELS:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parsed:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

listed:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

bound:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 100 steps

### Syntax kinds

identifier 43

call_expression 13

arguments 13

string 8

string_fragment 8

lexical_declaration 6

variable_declarator 6

array 6

### Once only

program 1

as_expression 1

export_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.cb86ee95c4fdc241b0400ea85343223011b70d6fb4b87a7fbef00d035a7a7870.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [loaders](#folder-build-scripts-core-loaders)

## search.loader.ts

- Subject: search
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 24

Blank lines 1

Bytes 1336

Definitions 2

Exported 2

Callable 1

Call edges 0

isolated flow 2

Findings no anomalies

searchAssetOf:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[pages, positions, evidence, definitions]: 11

**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 93 steps

### Syntax kinds

identifier 30

property_identifier 25

member_expression 17

type_identifier 9

import_specifier 8

type_annotation 8

call_expression 8

arguments 8

### Once only

program 1

export_statement 1

function_expression 1

predefined_type 1

statement_block 1

array_pattern 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.999941beb247f962268a2852d5623f067560e9413e21c1f3bd8de935f68a561d.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [loaders](#folder-build-scripts-core-loaders)

## site.loader.ts

- Subject: site
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 104

Blank lines 4

Bytes 4452

Definitions 22

Exported 15

Callable 4

Call edges 8

isolated flow 17

relay flow 4

leaf flow 1

Findings no anomalies

exporter:34
**relay** · `in 1` · `out 4`
calls: [sectionTexts](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-loaders-site-loader-ts), [visit](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-loaders-site-loader-ts), [loadRecordings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-loaders-surface-loader-ts), [assertFiguresFilled](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-figure-validator-ts)
called by: [loadFrom](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-loaders-site-loader-ts)

loadFrom:66
**relay** · `in 1` · `out 2`
calls: [exporter](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-loaders-site-loader-ts), [sectionReader](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-loaders-site-loader-ts)
called by: [current](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-plugins-site-plugin-ts)

sectionTexts:19
**relay** · `in 1` · `out 1`
calls: [missingSectionElement](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-page-strings-ts)
called by: [exporter](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-loaders-site-loader-ts)

sectionReader:56
**relay** · `in 1` · `out 1`
calls: [noSectionText](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-page-strings-ts)
called by: [loadFrom](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-loaders-site-loader-ts)

visit:69
**leaf** · `in 1` · `out 0`
calls: none
called by: [exporter](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-loaders-site-loader-ts)

element:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

recordings:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

content:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

held:58
**isolated** · `in 0` · `out 0`
calls: none
called by: none

runner:67
**isolated** · `in 0` · `out 0`
calls: none
called by: none

links:68
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ids:71
**isolated** · `in 0` · `out 0`
calls: none
called by: none

registry:72
**isolated** · `in 0` · `out 0`
calls: none
called by: none

site:78
**isolated** · `in 0` · `out 0`
calls: none
called by: none

strings:79
**isolated** · `in 0` · `out 0`
calls: none
called by: none

company:82
**isolated** · `in 0` · `out 0`
calls: none
called by: none

terms:83
**isolated** · `in 0` · `out 0`
calls: none
called by: none

renderer:87
**isolated** · `in 0` · `out 0`
calls: none
called by: none

markup:88
**isolated** · `in 0` · `out 0`
calls: none
called by: none

text:89
**isolated** · `in 0` · `out 0`
calls: none
called by: none

surface:90
**isolated** · `in 0` · `out 0`
calls: none
called by: none

exported:91
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 413 steps

### Syntax kinds

identifier 161

property_identifier 82

member_expression 66

arguments 42

call_expression 39

type_annotation 23

lexical_declaration 22

variable_declarator 22

### Once only

program 1

function_type 1

intersection_type 1

union_type 1

literal_type 1

number 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.1cd57ef27701bbd74d370c84942b30e81440f5b36a708e7c67f70d343d0aff89.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [loaders](#folder-build-scripts-core-loaders)

## source.loader.ts

- Subject: source
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 7

Blank lines 1

Bytes 338

Definitions 2

Exported 2

Callable 1

Call edges 0

isolated flow 2

Findings no anomalies

sourceTextOf:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

file:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 31 steps

### Syntax kinds

identifier 15

string 5

string_fragment 5

import_specifier 4

call_expression 4

arguments 4

import_statement 3

import_clause 3

### Once only

program 1

export_statement 1

function_expression 1

formal_parameters 1

required_parameter 1

union_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.1ce7d4bee348f2bc5f09fd5bb1497b9d5e856c7ff4eefa7e57f3bc2215433a9e.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [loaders](#folder-build-scripts-core-loaders)

## structure.loader.ts

- Subject: structure
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 80

Blank lines 10

Bytes 3973

Definitions 27

Exported 9

Callable 9

Call edges 4

isolated flow 21

leaf flow 4

entry flow 1

relay flow 1

Findings no anomalies

readTree:75
**relay** · `in 1` · `out 2`
calls: [governingRoot](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-loaders-structure-loader-ts), [roleOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-loaders-structure-loader-ts)
called by: [readDeclaredTree](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-loaders-tree-loader-ts)

readDiskFile:26
**leaf** · `in 1` · `out 0`
calls: none
called by: [fileOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-loaders-structure-loader-ts)

excludedFile:38
**leaf** · `in 1` · `out 0`
calls: none
called by: [fileOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-loaders-structure-loader-ts)

governingRoot:57
**leaf** · `in 1` · `out 0`
calls: none
called by: [readTree](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-loaders-structure-loader-ts)

roleOf:62
**leaf** · `in 1` · `out 0`
calls: none
called by: [readTree](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-loaders-structure-loader-ts)

fileOf:48
**entry** · `in 0` · `out 2`
calls: [excludedFile](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-loaders-structure-loader-ts), [readDiskFile](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-loaders-structure-loader-ts)
called by: none

PATH_SEPARATOR:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HIDDEN_MARK:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

UTF8:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ROLE_MEMBER:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ROLE_CONTAINER:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ROLE_SUBJECT:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ROLE_CONCERN:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

byName:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

joinPath:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

text:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

generated:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

bytes:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

reason:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

isHidden:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

root:66
**isolated** · `in 0` · `out 0`
calls: none
called by: none

full:67
**isolated** · `in 0` · `out 0`
calls: none
called by: none

below:68
**isolated** · `in 0` · `out 0`
calls: none
called by: none

absolute:76
**isolated** · `in 0` · `out 0`
calls: none
called by: none

entries:77
**isolated** · `in 0` · `out 0`
calls: none
called by: none

folders:81
**isolated** · `in 0` · `out 0`
calls: none
called by: none

files:85
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 461 steps

### Syntax kinds

identifier 204

property_identifier 48

call_expression 42

arguments 42

type_annotation 39

member_expression 37

required_parameter 32

lexical_declaration 29

### Once only

program 1

null 1

number 1

spread_element 1

true 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.40feeb61f3e9b926a84a3162fdccd3228e9b5377c702ffec7edb66497261bb03.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [loaders](#folder-build-scripts-core-loaders)

## surface.loader.ts

- Subject: surface
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 11

Blank lines 3

Bytes 494

Definitions 4

Exported 2

Callable 1

Call edges 0

isolated flow 3

leaf flow 1

Findings no anomalies

loadRecordings:9
**leaf** · `in 1` · `out 0`
calls: none
called by: [exporter](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-loaders-site-loader-ts)

UTF8:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RECORDING_SUFFIX:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

folder:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 52 steps

### Syntax kinds

identifier 22

call_expression 8

arguments 8

string 6

string_fragment 6

import_specifier 4

lexical_declaration 4

variable_declarator 4

### Once only

program 1

export_statement 1

function_expression 1

readonly_type 1

array_type 1

statement_block 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.0d04eaabe1eff2189b9ee6f9fa71325cb2184cc0bdd6446f96b9059864fdeff8.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [loaders](#folder-build-scripts-core-loaders)

## tree.loader.ts

- Subject: tree
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 147

Blank lines 14

Bytes 6511

Definitions 35

Exported 12

Callable 12

Call edges 8

isolated flow 28

leaf flow 3

entry flow 2

relay flow 2

Findings no anomalies

readDeclaredTree:122
**relay** · `in 1` · `out 1`
calls: [readTree](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-loaders-structure-loader-ts)
called by: [publishedPaths](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-loaders-tree-loader-ts)

publishedIn:131
**relay** · `in 1` · `out 1`
calls: [isPublished](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-predicates-exclusion-predicate-ts)
called by: [publishedPaths](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-loaders-tree-loader-ts)

textIn:41
**leaf** · `in 1` · `out 0`
calls: none
called by: [declarationOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-loaders-tree-loader-ts)

exportsIn:46
**leaf** · `in 1` · `out 0`
calls: none
called by: [declarationOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-loaders-tree-loader-ts)

exportNameOf:66
**leaf** · `in 1` · `out 0`
calls: none
called by: [declarationOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-loaders-tree-loader-ts)

declarationOf:101
**entry** · `in 0` · `out 4`
calls: [unlicensedTree](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-anatomy-strings-ts), [exportNameOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-loaders-tree-loader-ts), [exportsIn](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-loaders-tree-loader-ts), [textIn](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-loaders-tree-loader-ts)
called by: none

publishedPaths:138
**entry** · `in 0` · `out 2`
calls: [publishedIn](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-loaders-tree-loader-ts), [readDeclaredTree](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-loaders-tree-loader-ts)
called by: none

manifestOf:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

file:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parsed:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

value:42
**isolated** · `in 0` · `out 0`
calls: none
called by: none

map:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

overrides:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tabOf:56
**isolated** · `in 0` · `out 0`
calls: none
called by: none

override:57
**isolated** · `in 0` · `out 0`
calls: none
called by: none

name:61
**isolated** · `in 0` · `out 0`
calls: none
called by: none

prefix:62
**isolated** · `in 0` · `out 0`
calls: none
called by: none

publishedKeyOf:70
**isolated** · `in 0` · `out 0`
calls: none
called by: none

branch:71
**isolated** · `in 0` · `out 0`
calls: none
called by: none

nested:78
**isolated** · `in 0` · `out 0`
calls: none
called by: none

repositoryOf:84
**isolated** · `in 0` · `out 0`
calls: none
called by: none

key:85
**isolated** · `in 0` · `out 0`
calls: none
called by: none

root:89
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TreeFacts:93
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ folder, generatedSources, label, licenseFolder, tab }:102
**isolated** · `in 0` · `out 0`
calls: none
called by: none

repository:103
**isolated** · `in 0` · `out 0`
calls: none
called by: none

license:104
**isolated** · `in 0` · `out 0`
calls: none
called by: none

own:108
**isolated** · `in 0` · `out 0`
calls: none
called by: none

moduleDir:126
**isolated** · `in 0` · `out 0`
calls: none
called by: none

shipped:127
**isolated** · `in 0` · `out 0`
calls: none
called by: none

treeDeclarations:145
**isolated** · `in 0` · `out 0`
calls: none
called by: none

members:146
**isolated** · `in 0` · `out 0`
calls: none
called by: none

label:147
**isolated** · `in 0` · `out 0`
calls: none
called by: none

configs:152
**isolated** · `in 0` · `out 0`
calls: none
called by: none

site:159
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 602 steps

### Syntax kinds

identifier 264

arguments 61

call_expression 58

property_identifier 58

member_expression 40

import_specifier 36

type_annotation 36

lexical_declaration 34

### Once only

program 1

undefined 1

interface_declaration 1

interface_body 1

object_pattern 1

throw_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.47a680edac02dbbb301e5c70b1553cb728d20936c66249ac1cb3250420ea16b3.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core)

## persistence

A **concern** on the **infrastructure** layer holding **14** files, **512** lines of code, **104** definitions and **52** call edges.

### Stats

Files 14

Lines of code 512

Blank lines 42

Bytes 22419

Definitions 104

Exported 65

Callable 36

Call edges 52

isolated flow 76

leaf flow 11

relay flow 9

entry flow 8

Findings no anomalies

the folder's walk 2140 steps

### Files

[asset.persistence.ts](#file-build-scripts-core-persistence-asset-persistence-ts)

- Subject: asset
- Concern: persistence
- Layer: infrastructure
- 28 lines of code
- 5 definitions
- 0 call edges

[baseline.persistence.ts](#file-build-scripts-core-persistence-baseline-persistence-ts)

- Subject: baseline
- Concern: persistence
- Layer: infrastructure
- 13 lines of code
- 2 definitions
- 1 call edges

[catalog.persistence.ts](#file-build-scripts-core-persistence-catalog-persistence-ts)

- Subject: catalog
- Concern: persistence
- Layer: infrastructure
- 12 lines of code
- 2 definitions
- 0 call edges

[coordination.persistence.ts](#file-build-scripts-core-persistence-coordination-persistence-ts)

- Subject: coordination
- Concern: persistence
- Layer: infrastructure
- 15 lines of code
- 2 definitions
- 2 call edges

[diagram.persistence.ts](#file-build-scripts-core-persistence-diagram-persistence-ts)

- Subject: diagram
- Concern: persistence
- Layer: infrastructure
- 9 lines of code
- 3 definitions
- 1 call edges

[folder.persistence.ts](#file-build-scripts-core-persistence-folder-persistence-ts)

- Subject: folder
- Concern: persistence
- Layer: infrastructure
- 89 lines of code
- 23 definitions
- 2 call edges

[graph.persistence.ts](#file-build-scripts-core-persistence-graph-persistence-ts)

- Subject: graph
- Concern: persistence
- Layer: infrastructure
- 32 lines of code
- 6 definitions
- 5 call edges

[icons.persistence.ts](#file-build-scripts-core-persistence-icons-persistence-ts)

- Subject: icons
- Concern: persistence
- Layer: infrastructure
- 16 lines of code
- 2 definitions
- 0 call edges

[journal.persistence.ts](#file-build-scripts-core-persistence-journal-persistence-ts)

- Subject: journal
- Concern: persistence
- Layer: infrastructure
- 14 lines of code
- 2 definitions
- 1 call edges

[page.persistence.ts](#file-build-scripts-core-persistence-page-persistence-ts)

- Subject: page
- Concern: persistence
- Layer: infrastructure
- 126 lines of code
- 20 definitions
- 35 call edges

[route.persistence.ts](#file-build-scripts-core-persistence-route-persistence-ts)

- Subject: route
- Concern: persistence
- Layer: infrastructure
- 10 lines of code
- 2 definitions
- 1 call edges

[tab.persistence.ts](#file-build-scripts-core-persistence-tab-persistence-ts)

- Subject: tab
- Concern: persistence
- Layer: infrastructure
- 16 lines of code
- 2 definitions
- 1 call edges

[text.persistence.ts](#file-build-scripts-core-persistence-text-persistence-ts)

- Subject: text
- Concern: persistence
- Layer: infrastructure
- 88 lines of code
- 23 definitions
- 1 call edges

[tree.persistence.ts](#file-build-scripts-core-persistence-tree-persistence-ts)

- Subject: tree
- Concern: persistence
- Layer: infrastructure
- 44 lines of code
- 10 definitions
- 2 call edges

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [persistence](#folder-build-scripts-core-persistence)

## asset.persistence.ts

- Subject: asset
- Concern: persistence
- Layer: infrastructure

### Stats

Files 1

Lines of code 28

Blank lines 2

Bytes 1083

Definitions 5

Exported 5

Callable 2

Call edges 0

isolated flow 4

leaf flow 1

Findings no anomalies

replaceFolderFiles:6
**leaf** · `in 4` · `out 0`
calls: none
called by: [buildAnatomy](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-anatomy-coordinator-ts), [buildAnatomy](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-anatomy-coordinator-ts), [recordSurfaces](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-surface-coordinator-ts), [writeAssets](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-diagram-persistence-ts)

pruneOutput:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

unreferenced:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

bytes:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

target:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 102 steps

### Syntax kinds

identifier 50

call_expression 11

arguments 11

property_identifier 10

import_specifier 8

type_annotation 7

predefined_type 7

statement_block 6

### Once only

program 1

generic_type 1

type_identifier 1

type_arguments 1

if_statement 1

parenthesized_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.8e2b8920b7b55eabfde5abec4c6f34b1a0eaac54472b9e525b4bca78871fcd60.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [persistence](#folder-build-scripts-core-persistence)

## baseline.persistence.ts

- Subject: baseline
- Concern: persistence
- Layer: infrastructure

### Stats

Files 1

Lines of code 13

Blank lines 2

Bytes 609

Definitions 2

Exported 2

Callable 2

Call edges 1

entry flow 1

leaf flow 1

Findings no anomalies

persistBaseline:10
**leaf** · `in 1` · `out 0`
calls: none
called by: [buildAnatomy](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-anatomy-coordinator-ts)

readBaseline:6
**entry** · `in 0` · `out 1`
calls: [parseBaseline](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-baseline-converter-ts)
called by: none

the file's walk 43 steps

### Syntax kinds

identifier 20

import_specifier 5

string 5

string_fragment 5

type_annotation 5

import_statement 4

import_clause 4

named_imports 4

### Once only

program 1

return_statement 1

ternary_expression 1

array 1

generic_type 1

type_arguments 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.241859283c7db2df343d4988a26922a6086755d138e0a20dd7617619777af13b.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [persistence](#folder-build-scripts-core-persistence)

## catalog.persistence.ts

- Subject: catalog
- Concern: persistence
- Layer: infrastructure

### Stats

Files 1

Lines of code 12

Blank lines 1

Bytes 546

Definitions 2

Exported 2

Callable 1

Call edges 0

isolated flow 2

Findings no anomalies

writeCatalog:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

target:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 46 steps

### Syntax kinds

identifier 24

import_specifier 5

call_expression 5

arguments 5

import_statement 4

import_clause 4

named_imports 4

string 4

### Once only

program 1

export_statement 1

function_expression 1

formal_parameters 1

generic_type 1

type_identifier 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.3ab76a53e382ddb30f6911074a8c09a3a730b33473f5596037c66a48442fff30.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [persistence](#folder-build-scripts-core-persistence)

## coordination.persistence.ts

- Subject: coordination
- Concern: persistence
- Layer: infrastructure

### Stats

Files 1

Lines of code 15

Blank lines 1

Bytes 758

Definitions 2

Exported 2

Callable 1

Call edges 2

isolated flow 1

relay flow 1

Findings no anomalies

supplyCoordination:8
**relay** · `in 1` · `out 2`
calls: [memberMissing](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-coordination-strings-ts), [syncFolder](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-folder-persistence-ts)
called by: [record](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-surface-coordinator-ts)

shipped:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 70 steps

### Syntax kinds

identifier 34

arguments 9

call_expression 8

import_specifier 7

import_statement 6

import_clause 6

named_imports 6

string 6

### Once only

program 1

export_statement 1

function_expression 1

generic_type 1

type_arguments 1

if_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.7368bdc0942653cee2be0b5a6ef4baad628728482b3a21a020ed7984bc3ac2a3.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [persistence](#folder-build-scripts-core-persistence)

## diagram.persistence.ts

- Subject: diagram
- Concern: persistence
- Layer: infrastructure

### Stats

Files 1

Lines of code 9

Blank lines 1

Bytes 657

Definitions 3

Exported 3

Callable 1

Call edges 1

isolated flow 2

relay flow 1

Findings no anomalies

writeAssets:6
**relay** · `in 1` · `out 1`
calls: [replaceFolderFiles](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-asset-persistence-ts)
called by: [buildDiagrams](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-diagram-coordinator-ts)

hoisted:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

vectors:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 48 steps

### Syntax kinds

identifier 24

arguments 5

import_statement 4

import_clause 4

named_imports 4

import_specifier 4

string 4

string_fragment 4

### Once only

program 1

export_statement 1

function_expression 1

generic_type 1

type_identifier 1

type_arguments 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.14797f9cd936696ac4b7874de145c2334a00c9598ddfd22997007dddebac6a37.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [persistence](#folder-build-scripts-core-persistence)

## folder.persistence.ts

- Subject: folder
- Concern: persistence
- Layer: infrastructure

### Stats

Files 1

Lines of code 89

Blank lines 7

Bytes 3355

Definitions 23

Exported 8

Callable 6

Call edges 2

isolated flow 20

leaf flow 2

relay flow 1

Findings no anomalies

syncFolder:69
**relay** · `in 1` · `out 2`
calls: [inBatches](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-folder-persistence-ts), [pruneEmptyFolders](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-folder-persistence-ts)
called by: [supplyCoordination](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-coordination-persistence-ts)

inBatches:42
**leaf** · `in 1` · `out 0`
calls: none
called by: [syncFolder](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-folder-persistence-ts)

pruneEmptyFolders:56
**leaf** · `in 1` · `out 0`
calls: none
called by: [syncFolder](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-folder-persistence-ts)

BATCH:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

admitAll:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

filesUnder:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

nested:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

differs:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[from, to]: 34

**isolated** · `in 0` · `out 0`
calls: none
called by: none

[left, right]: 38

**isolated** · `in 0` · `out 0`
calls: none
called by: none

batches:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

done:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

results:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

entries:57
**isolated** · `in 0` · `out 0`
calls: none
called by: none

emptied:58
**isolated** · `in 0` · `out 0`
calls: none
called by: none

left:61
**isolated** · `in 0` · `out 0`
calls: none
called by: none

wanted:74
**isolated** · `in 0` · `out 0`
calls: none
called by: none

kept:75
**isolated** · `in 0` · `out 0`
calls: none
called by: none

present:76
**isolated** · `in 0` · `out 0`
calls: none
called by: none

copied:77
**isolated** · `in 0` · `out 0`
calls: none
called by: none

source:78
**isolated** · `in 0` · `out 0`
calls: none
called by: none

target:79
**isolated** · `in 0` · `out 0`
calls: none
called by: none

stale:87
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 419 steps

### Syntax kinds

identifier 181

arguments 55

call_expression 54

property_identifier 40

member_expression 33

required_parameter 26

lexical_declaration 24

variable_declarator 24

### Once only

program 1

type_parameters 1

type_parameter 1

readonly_type 1

export_statement 1

new_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.d17877139c01d76a9389c3876836a7db4e111d651734e8271d22d20d3d25d872.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [persistence](#folder-build-scripts-core-persistence)

## graph.persistence.ts

- Subject: graph
- Concern: persistence
- Layer: infrastructure

### Stats

Files 1

Lines of code 32

Blank lines 3

Bytes 1600

Definitions 6

Exported 5

Callable 2

Call edges 5

isolated flow 4

relay flow 2

Findings no anomalies

writeGraphChunks:19
**relay** · `in 1` · `out 4`
calls: [renderGraphChunk](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-graph-formatter-ts), [renderGraphLoader](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-graph-formatter-ts), [isChunkFile](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-predicates-graph-predicate-ts), [chunkFileOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-graph-resolver-ts)
called by: [deriveGraph](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-graph-coordinator-ts)

writeGraphReport:14
**relay** · `in 1` · `out 1`
calls: [graphReport](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts)
called by: [deriveGraph](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-graph-coordinator-ts)

JSON_INDENT:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

folder:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

written:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

keys:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 146 steps

### Syntax kinds

identifier 70

arguments 25

call_expression 24

import_specifier 15

string 11

string_fragment 11

import_statement 10

import_clause 10

### Once only

program 1

number 1

object 1

pair 1

true 1

null 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.1fb46bf6ea5cd9479b38ae82fdeb7f4618fc03936b5438db11d229798dd3f344.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [persistence](#folder-build-scripts-core-persistence)

## icons.persistence.ts

- Subject: icons
- Concern: persistence
- Layer: infrastructure

### Stats

Files 1

Lines of code 16

Blank lines 1

Bytes 807

Definitions 2

Exported 2

Callable 1

Call edges 0

isolated flow 1

leaf flow 1

Findings no anomalies

writeFontSubset:10
**leaf** · `in 1` · `out 0`
calls: none
called by: [buildIcons](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-icons-coordinator-ts)

subset:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 56 steps

### Syntax kinds

identifier 29

import_specifier 9

string 9

string_fragment 9

import_statement 8

import_clause 8

call_expression 8

arguments 8

### Once only

program 1

export_statement 1

function_expression 1

formal_parameters 1

readonly_type 1

array_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.e8d0386d76bd8941af418be85107f48b11a3dd078f2d15cc5706f1c52b007c00.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [persistence](#folder-build-scripts-core-persistence)

## journal.persistence.ts

- Subject: journal
- Concern: persistence
- Layer: infrastructure

### Stats

Files 1

Lines of code 14

Blank lines 2

Bytes 671

Definitions 2

Exported 2

Callable 2

Call edges 1

entry flow 1

leaf flow 1

Findings no anomalies

persistJournal:11
**leaf** · `in 1` · `out 0`
calls: none
called by: [prerenderSite](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-page-coordinator-ts)

readJournal:7
**entry** · `in 0` · `out 1`
calls: [parseJournal](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-journal-converter-ts)
called by: none

the file's walk 52 steps

### Syntax kinds

identifier 25

string 8

string_fragment 8

import_specifier 7

call_expression 6

arguments 6

import_statement 5

import_clause 5

### Once only

program 1

return_statement 1

ternary_expression 1

generic_type 1

type_arguments 1

predefined_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.c2a544b6b737872cea795ae12f80f8693b493aae951cf3f428197ef2f79e0789.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [persistence](#folder-build-scripts-core-persistence)

## page.persistence.ts

- Subject: page
- Concern: persistence
- Layer: infrastructure

### Stats

Files 1

Lines of code 126

Blank lines 8

Bytes 5435

Definitions 20

Exported 11

Callable 7

Call edges 35

isolated flow 13

relay flow 3

entry flow 2

leaf flow 2

Findings no anomalies

writeText:89
**leaf** · `in 9` · `out 0`
calls: none
called by: [writeDiscovery](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-page-persistence-ts), [writeDiscovery](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-page-persistence-ts), [writeDiscovery](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-page-persistence-ts), [writeDiscovery](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-page-persistence-ts), [writeDiscovery](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-page-persistence-ts), [writeDiscovery](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-page-persistence-ts), [writeDiscovery](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-page-persistence-ts), [writeSitemapIndex](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-page-persistence-ts), [writeSitemapParts](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-page-persistence-ts)

writePage:42
**leaf** · `in 3` · `out 0`
calls: none
called by: [writePages](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-page-persistence-ts), [writePages](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-page-persistence-ts), [writeSourcePages](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-page-persistence-ts)

writePages:51
**relay** · `in 1` · `out 6`
calls: [routesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-page-converter-ts), [renderPageHtml](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-page-formatter-ts), [renderPageHtml](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-page-formatter-ts), [writePage](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-page-persistence-ts), [writePage](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-page-persistence-ts), [fileForPath](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-page-resolver-ts)
called by: [prerenderSite](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-page-coordinator-ts)

writeSitemapParts:95
**relay** · `in 1` · `out 2`
calls: [renderSitemapParts](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-site-formatter-ts), [writeText](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-page-persistence-ts)
called by: [writeSourcePages](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-page-persistence-ts)

writeSitemapIndex:106
**relay** · `in 1` · `out 2`
calls: [renderSitemapIndex](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-site-formatter-ts), [writeText](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-page-persistence-ts)
called by: [prerenderSite](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-page-coordinator-ts)

writeDiscovery:114
**entry** · `in 0` · `out 21`
calls: [latestStamp](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-route-converter-ts), [renderFullText](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-page-formatter-ts), [renderFullText](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-page-formatter-ts), [renderMarkdownPage](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-page-formatter-ts), [renderLlms](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-site-formatter-ts), [renderRobots](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-site-formatter-ts), [renderRoutePayload](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-site-formatter-ts), [renderSitemap](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-site-formatter-ts), [writeText](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-page-persistence-ts), [writeText](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-page-persistence-ts), [writeText](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-page-persistence-ts), [writeText](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-page-persistence-ts), [writeText](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-page-persistence-ts), [writeText](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-page-persistence-ts), [writeText](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-page-persistence-ts), [persistLedger](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-route-persistence-ts), [jsonPath](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-route-resolver-ts), [ledgerFile](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-route-resolver-ts), [markdownFileOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-route-resolver-ts), [fullTextParts](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-selectors-site-selector-ts), [fullTextRoutes](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-selectors-site-selector-ts)
called by: none

writeSourcePages:67
**entry** · `in 0` · `out 4`
calls: [rewriteEach](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-adapters-document-adapter-ts), [writePage](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-page-persistence-ts), [writeSitemapParts](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-page-persistence-ts), [fileForPath](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-page-resolver-ts)
called by: none

INDEX_FILE:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MISSING_FILE:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MISSING_PAGE:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ROBOTS_FILE:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LLMS_FILE:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

JSON_EXTENSION:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PRECOMPRESSED_EXTENSIONS:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SLASH:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

text:78
**isolated** · `in 0` · `out 0`
calls: none
called by: none

locations:85
**isolated** · `in 0` · `out 0`
calls: none
called by: none

target:90
**isolated** · `in 0` · `out 0`
calls: none
called by: none

stamped:127
**isolated** · `in 0` · `out 0`
calls: none
called by: none

appendix:131
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 497 steps

### Syntax kinds

identifier 256

arguments 64

call_expression 63

import_specifier 39

property_identifier 39

member_expression 34

string 31

string_fragment 31

### Once only

program 1

intersection_type 1

ternary_expression 1

optional_chain 1

parenthesized_type 1

new_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.c07059c0e2bd9fa33d2f44a500f45f2a9cd2d13c99600541ecdbc17a9ddf0630.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [persistence](#folder-build-scripts-core-persistence)

## route.persistence.ts

- Subject: route
- Concern: persistence
- Layer: infrastructure

### Stats

Files 1

Lines of code 10

Blank lines 2

Bytes 546

Definitions 2

Exported 2

Callable 2

Call edges 1

entry flow 1

leaf flow 1

Findings no anomalies

persistLedger:10
**leaf** · `in 1` · `out 0`
calls: none
called by: [writeDiscovery](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-page-persistence-ts)

readLedger:6
**entry** · `in 0` · `out 1`
calls: [parseLedger](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-route-converter-ts)
called by: none

the file's walk 43 steps

### Syntax kinds

identifier 20

import_specifier 5

string 5

string_fragment 5

type_annotation 5

import_statement 4

import_clause 4

named_imports 4

### Once only

program 1

return_statement 1

ternary_expression 1

object 1

generic_type 1

type_arguments 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.0fcda630d4d19990be54a7c5923f0f393dc05469655eb51c4b9f011b315dfc0b.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [persistence](#folder-build-scripts-core-persistence)

## tab.persistence.ts

- Subject: tab
- Concern: persistence
- Layer: infrastructure

### Stats

Files 1

Lines of code 16

Blank lines 1

Bytes 770

Definitions 2

Exported 2

Callable 1

Call edges 1

entry flow 1

isolated flow 1

Findings no anomalies

buildTabs:9
**entry** · `in 0` · `out 1`
calls: [renderTabs](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-tab-formatter-ts)
called by: none

pages:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 63 steps

### Syntax kinds

identifier 29

string 8

string_fragment 8

import_statement 7

import_clause 7

named_imports 7

import_specifier 7

required_parameter 6

### Once only

program 1

export_statement 1

function_expression 1

generic_type 1

type_arguments 1

predefined_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.2856e2ec31fd823f0605cc8264421401316993d61e245ef21c0529a090736bec.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [persistence](#folder-build-scripts-core-persistence)

## text.persistence.ts

- Subject: text
- Concern: persistence
- Layer: infrastructure

### Stats

Files 1

Lines of code 88

Blank lines 7

Bytes 3732

Definitions 23

Exported 12

Callable 5

Call edges 1

isolated flow 20

leaf flow 2

entry flow 1

Findings no anomalies

compress:17
**leaf** · `in 1` · `out 0`
calls: none
called by: [brotliOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-text-persistence-ts)

precompressText:72
**leaf** · `in 1` · `out 0`
calls: none
called by: [run](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-steps-text-step-ts)

brotliOf:24
**entry** · `in 0` · `out 1`
calls: [compress](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-text-persistence-ts)
called by: none

BATCH:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

isPrecompressible:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

extension:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Outcome:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ensureCached:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

held:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

job:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

siblingOf:56
**isolated** · `in 0` · `out 0`
calls: none
called by: none

bytes:62
**isolated** · `in 0` · `out 0`
calls: none
called by: none

cached:66
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fresh:67
**isolated** · `in 0` · `out 0`
calls: none
called by: none

files:74
**isolated** · `in 0` · `out 0`
calls: none
called by: none

present:75
**isolated** · `in 0` · `out 0`
calls: none
called by: none

targets:76
**isolated** · `in 0` · `out 0`
calls: none
called by: none

prepared:77
**isolated** · `in 0` · `out 0`
calls: none
called by: none

batches:78
**isolated** · `in 0` · `out 0`
calls: none
called by: none

counts:81
**isolated** · `in 0` · `out 0`
calls: none
called by: none

done:83
**isolated** · `in 0` · `out 0`
calls: none
called by: none

outcomes:84
**isolated** · `in 0` · `out 0`
calls: none
called by: none

stale:92
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 394 steps

### Syntax kinds

identifier 176

arguments 43

call_expression 41

property_identifier 41

member_expression 33

required_parameter 24

lexical_declaration 22

variable_declarator 22

### Once only

program 1

type_alias_declaration 1

undefined 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.d6e7316ef666e6ce7af1149f488b7d9ca440e70e6f06c1738b172e964462f57a.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [persistence](#folder-build-scripts-core-persistence)

## tree.persistence.ts

- Subject: tree
- Concern: persistence
- Layer: infrastructure

### Stats

Files 1

Lines of code 44

Blank lines 4

Bytes 1850

Definitions 10

Exported 7

Callable 3

Call edges 2

isolated flow 8

entry flow 1

relay flow 1

Findings no anomalies

persistTreeDeclarations:14
**relay** · `in 1` · `out 1`
calls: [renderTreeDeclarations](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-tree-formatter-ts)
called by: [buildAnatomy](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-anatomy-coordinator-ts)

publishTree:32
**entry** · `in 0` · `out 1`
calls: [unpublishedFiles](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-anatomy-strings-ts)
called by: none

FOLDER_SEPARATOR:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

foldersOf:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

end:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

files:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

folders:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sync:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

path:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

missing:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 161 steps

### Syntax kinds

identifier 76

arguments 20

call_expression 17

string 12

string_fragment 12

import_specifier 11

lexical_declaration 11

variable_declarator 11

### Once only

program 1

for_in_statement 1

while_statement 1

assignment_expression 1

unary_expression 1

if_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.33a70b1a9e867979febef19e4fb2e69085d5a1d5682a4e495c6e489733aa3d6f.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core)

## pipelines

A **concern** on the **processing** layer holding **1** file, **153** lines of code, **39** definitions and **17** call edges.

### Stats

Files 1

Lines of code 153

Blank lines 16

Bytes 6293

Definitions 39

Exported 9

Callable 13

Call edges 17

isolated flow 28

relay flow 10

entry flow 1

Findings no anomalies

the folder's walk 742 steps

### Files

[site.pipeline.ts](#file-build-scripts-core-pipelines-site-pipeline-ts)

- Subject: site
- Concern: pipeline
- Layer: processing
- 153 lines of code
- 39 definitions
- 17 call edges

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [pipelines](#folder-build-scripts-core-pipelines)

## site.pipeline.ts

- Subject: site
- Concern: pipeline
- Layer: processing

### Stats

Files 1

Lines of code 153

Blank lines 16

Bytes 6293

Definitions 39

Exported 9

Callable 13

Call edges 17

isolated flow 28

relay flow 10

entry flow 1

Findings no anomalies

wavesOf:84
**relay** · `in 1` · `out 3`
calls: [refuseDuplicateGivers](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-pipelines-site-pipeline-ts), [refuseMissing](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-pipelines-site-pipeline-ts), [wavesFrom](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-pipelines-site-pipeline-ts)
called by: [runPhase](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-pipelines-site-pipeline-ts)

discoverSteps:33
**relay** · `in 1` · `out 2`
calls: [importFolder](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-loaders-folder-loader-ts), [registeredSteps](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-registries-step-registry-ts)
called by: [configResolved](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-plugins-site-plugin-ts)

runWave:137
**relay** · `in 1` · `out 2`
calls: [stepLine](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-site-strings-ts), [write](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-plugins-site-plugin-ts)
called by: [runWaves](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-pipelines-site-pipeline-ts)

runPhase:162
**relay** · `in 1` · `out 2`
calls: [runWaves](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-pipelines-site-pipeline-ts), [wavesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-pipelines-site-pipeline-ts)
called by: [phase](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-plugins-site-plugin-ts)

refuseDuplicateGivers:38
**relay** · `in 1` · `out 1`
calls: [duplicateGiver](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-site-strings-ts)
called by: [wavesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-pipelines-site-pipeline-ts)

refuseMissing:55
**relay** · `in 1` · `out 1`
calls: [missingNeed](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-site-strings-ts)
called by: [wavesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-pipelines-site-pipeline-ts)

wavesFrom:65
**relay** · `in 1` · `out 1`
calls: [stuckSteps](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-site-strings-ts)
called by: [wavesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-pipelines-site-pipeline-ts)

refuseUndeclared:93
**relay** · `in 1` · `out 1`
calls: [undeclaredGive](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-site-strings-ts)
called by: [finish](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-pipelines-site-pipeline-ts)

refuseCachedGives:101
**relay** · `in 1` · `out 1`
calls: [cachedGive](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-site-strings-ts)
called by: [finish](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-pipelines-site-pipeline-ts)

runWaves:154
**relay** · `in 1` · `out 1`
calls: [runWave](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-pipelines-site-pipeline-ts)
called by: [runPhase](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-pipelines-site-pipeline-ts)

finish:121
**entry** · `in 0` · `out 2`
calls: [refuseCachedGives](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-pipelines-site-pipeline-ts), [refuseUndeclared](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-pipelines-site-pipeline-ts)
called by: none

STEP_SUFFIX:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MEGABYTE:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

START_PHASE:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LEDGER_NAME:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Waves:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Finished:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

givers:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

first:42
**isolated** · `in 0` · `out 0`
calls: none
called by: none

inMode:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

missing:58
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ready:69
**isolated** · `in 0` · `out 0`
calls: none
called by: none

next:73
**isolated** · `in 0` · `out 0`
calls: none
called by: none

wave:74
**isolated** · `in 0` · `out 0`
calls: none
called by: none

earlier:86
**isolated** · `in 0` · `out 0`
calls: none
called by: none

known:87
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pending:88
**isolated** · `in 0` · `out 0`
calls: none
called by: none

declared:94
**isolated** · `in 0` · `out 0`
calls: none
called by: none

extra:95
**isolated** · `in 0` · `out 0`
calls: none
called by: none

cacheDecision:108
**isolated** · `in 0` · `out 0`
calls: none
called by: none

key:116
**isolated** · `in 0` · `out 0`
calls: none
called by: none

present:117
**isolated** · `in 0` · `out 0`
calls: none
called by: none

started:122
**isolated** · `in 0` · `out 0`
calls: none
called by: none

decision:123
**isolated** · `in 0` · `out 0`
calls: none
called by: none

skipped:125
**isolated** · `in 0` · `out 0`
calls: none
called by: none

outcome:128
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ledger:142
**isolated** · `in 0` · `out 0`
calls: none
called by: none

finished:143
**isolated** · `in 0` · `out 0`
calls: none
called by: none

given:150
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 742 steps

### Syntax kinds

identifier 304

property_identifier 95

member_expression 83

arguments 78

call_expression 68

required_parameter 53

type_annotation 51

type_identifier 48

### Once only

program 1

type_alias_declaration 1

parenthesized_type 1

interface_declaration 1

interface_body 1

ternary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.c626418feedf528407f6316ed0577c65f256178c9f934562c4dd45ddf41572ca.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core)

## plugins

A **concern** on the **infrastructure** layer holding **2** files, **110** lines of code, **18** definitions and **15** call edges.

### Stats

Files 2

Lines of code 110

Blank lines 7

Bytes 4452

Definitions 18

Exported 12

Callable 10

Call edges 15

isolated flow 8

entry flow 5

leaf flow 3

relay flow 2

Findings no anomalies

the folder's walk 337 steps

### Files

[server.plugin.ts](#file-build-scripts-core-plugins-server-plugin-ts)

- Subject: server
- Concern: plugin
- Layer: infrastructure
- 14 lines of code
- 3 definitions
- 1 call edges

[site.plugin.ts](#file-build-scripts-core-plugins-site-plugin-ts)

- Subject: site
- Concern: plugin
- Layer: infrastructure
- 96 lines of code
- 15 definitions
- 14 call edges

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [plugins](#folder-build-scripts-core-plugins)

## server.plugin.ts

- Subject: server
- Concern: plugin
- Layer: infrastructure

### Stats

Files 1

Lines of code 14

Blank lines 2

Bytes 584

Definitions 3

Exported 1

Callable 1

Call edges 1

isolated flow 2

entry flow 1

Findings no anomalies

devPortPlugin:8
**entry** · `in 0` · `out 1`
calls: [devCertificate](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-factories-certificate-factory-ts)
called by: none

PLUGIN_NAME:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SERVE_COMMAND:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 45 steps

### Syntax kinds

identifier 17

property_identifier 7

pair 6

string 5

string_fragment 5

import_specifier 4

import_statement 3

import_clause 3

### Once only

program 1

export_statement 1

function_expression 1

statement_block 1

return_statement 1

arrow_function 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.362620a20f306af714d6642bba5bc3c4e84854297a374fad43b8dc16589b397c.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [plugins](#folder-build-scripts-core-plugins)

## site.plugin.ts

- Subject: site
- Concern: plugin
- Layer: infrastructure

### Stats

Files 1

Lines of code 96

Blank lines 5

Bytes 3868

Definitions 15

Exported 11

Callable 9

Call edges 14

isolated flow 6

entry flow 4

leaf flow 3

relay flow 2

Findings no anomalies

current:76
**relay** · `in 2` · `out 2`
calls: [discover](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-site-converter-ts), [loadFrom](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-loaders-site-loader-ts)
called by: [configureServer](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-plugins-site-plugin-ts), [discovery](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-plugins-site-plugin-ts)

phase:38
**relay** · `in 2` · `out 1`
calls: [runPhase](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-pipelines-site-pipeline-ts)
called by: [handler](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-plugins-site-plugin-ts), [handler](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-plugins-site-plugin-ts)

write:26
**leaf** · `in 2` · `out 0`
calls: none
called by: [rewriteEach](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-adapters-document-adapter-ts), [runWave](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-pipelines-site-pipeline-ts)

initialState:16
**leaf** · `in 1` · `out 0`
calls: none
called by: [handler](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-plugins-site-plugin-ts)

relink:68
**leaf** · `in 1` · `out 0`
calls: none
called by: [configureServer](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-plugins-site-plugin-ts)

configureServer:65
**entry** · `in 0` · `out 6`
calls: [buildCatalog](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-catalog-coordinator-ts), [composeOntology](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-ontology-coordinator-ts), [catalogMiddleware](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-payload-coordinator-ts), [payloadMiddleware](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-payload-coordinator-ts), [current](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-plugins-site-plugin-ts), [relink](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-plugins-site-plugin-ts)
called by: none

handler:54
**entry** · `in 0` · `out 3`
calls: [initialState](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-plugins-site-plugin-ts), [phase](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-plugins-site-plugin-ts), [phase](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-plugins-site-plugin-ts)
called by: none

configResolved:61
**entry** · `in 0` · `out 1`
calls: [discoverSteps](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-pipelines-site-pipeline-ts)
called by: none

discovery:80
**entry** · `in 0` · `out 1`
calls: [current](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-plugins-site-plugin-ts)
called by: none

BUILD_COMMAND:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Held:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sitePlugin:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

held:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

state:66
**isolated** · `in 0` · `out 0`
calls: none
called by: none

catalog:67
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 292 steps

### Syntax kinds

identifier 102

property_identifier 56

member_expression 35

call_expression 24

arguments 24

type_identifier 21

string 20

string_fragment 20

### Once only

program 1

ternary_expression 1

interface_declaration 1

interface_body 1

readonly_type 1

array_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.7e99318f5a447116753b9e97b59e94ee99e05567c0af1e95da0d414671523ba2.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core)

## predicates

A **concern** on the **infrastructure** layer holding **5** files, **61** lines of code, **11** definitions and **1** call edge.

### Stats

Files 5

Lines of code 61

Blank lines 9

Bytes 2710

Definitions 11

Exported 8

Callable 6

Call edges 1

isolated flow 7

leaf flow 3

relay flow 1

Findings no anomalies

the folder's walk 244 steps

### Files

[asset.predicate.ts](#file-build-scripts-core-predicates-asset-predicate-ts)

- Subject: asset
- Concern: predicate
- Layer: infrastructure
- 21 lines of code
- 3 definitions
- 1 call edges

[exclusion.predicate.ts](#file-build-scripts-core-predicates-exclusion-predicate-ts)

- Subject: exclusion
- Concern: predicate
- Layer: infrastructure
- 27 lines of code
- 4 definitions
- 0 call edges

[folder.predicate.ts](#file-build-scripts-core-predicates-folder-predicate-ts)

- Subject: folder
- Concern: predicate
- Layer: infrastructure
- 4 lines of code
- 1 definitions
- 0 call edges

[graph.predicate.ts](#file-build-scripts-core-predicates-graph-predicate-ts)

- Subject: graph
- Concern: predicate
- Layer: infrastructure
- 5 lines of code
- 2 definitions
- 0 call edges

[route.predicate.ts](#file-build-scripts-core-predicates-route-predicate-ts)

- Subject: route
- Concern: predicate
- Layer: infrastructure
- 4 lines of code
- 1 definitions
- 0 call edges

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [predicates](#folder-build-scripts-core-predicates)

## asset.predicate.ts

- Subject: asset
- Concern: predicate
- Layer: infrastructure

### Stats

Files 1

Lines of code 21

Blank lines 3

Bytes 769

Definitions 3

Exported 1

Callable 1

Call edges 1

isolated flow 2

relay flow 1

Findings no anomalies

isServed:17
**relay** · `in 1` · `out 1`
calls: [extensionOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-asset-resolver-ts)
called by: [checkEncodings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-site-validator-ts)

SLASH:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ASSET_ROUTES:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 76 steps

### Syntax kinds

identifier 34

call_expression 12

arguments 12

import_specifier 8

member_expression 7

property_identifier 7

string 6

string_fragment 6

### Once only

program 1

readonly_type 1

array_type 1

export_statement 1

function_expression 1

statement_block 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.0890e54ffbf16c6af02bd6d3f9da0acfa3b1bac802d70a9939e8d266b31fd5de.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [predicates](#folder-build-scripts-core-predicates)

## exclusion.predicate.ts

- Subject: exclusion
- Concern: predicate
- Layer: infrastructure

### Stats

Files 1

Lines of code 27

Blank lines 3

Bytes 1128

Definitions 4

Exported 3

Callable 2

Call edges 0

isolated flow 3

leaf flow 1

Findings no anomalies

isPublished:28
**leaf** · `in 2` · `out 0`
calls: none
called by: [withRepository](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-anatomy-converter-ts), [publishedIn](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-loaders-tree-loader-ts)

thirdPartyFolders:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

exclusionOf:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

extension:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 96 steps

### Syntax kinds

identifier 39

call_expression 10

member_expression 10

property_identifier 10

arguments 10

import_specifier 9

string 9

string_fragment 9

### Once only

program 1

union_type 1

literal_type 1

ternary_expression 1

undefined 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.556f9506d2bfb7757a125633ada374f2f51e3708c742a0ff21a794633b90d8fe.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [predicates](#folder-build-scripts-core-predicates)

## folder.predicate.ts

- Subject: folder
- Concern: predicate
- Layer: infrastructure

### Stats

Files 1

Lines of code 4

Blank lines 1

Bytes 231

Definitions 1

Exported 1

Callable 1

Call edges 0

isolated flow 1

Findings no anomalies

holdsFiles:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 19 steps

### Syntax kinds

identifier 7

member_expression 4

property_identifier 4

type_annotation 2

binary_expression 2

program 1

import_statement 1

import_clause 1

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

string 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.565cda8aea954ee2a40aa5f9d9e829013015dc1d49aedb8a7a1ee4d9119558c3.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [predicates](#folder-build-scripts-core-predicates)

## graph.predicate.ts

- Subject: graph
- Concern: predicate
- Layer: infrastructure

### Stats

Files 1

Lines of code 5

Blank lines 1

Bytes 364

Definitions 2

Exported 2

Callable 1

Call edges 0

isolated flow 1

leaf flow 1

Findings no anomalies

isChunkFile:3
**leaf** · `in 1` · `out 0`
calls: none
called by: [writeGraphChunks](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-graph-persistence-ts)

collection:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 33 steps

### Syntax kinds

identifier 17

binary_expression 6

member_expression 4

property_identifier 4

import_specifier 3

lexical_declaration 2

variable_declarator 2

type_annotation 2

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

string 1

string_fragment 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.720aac9072c94100d963914ea4d7140023c37230d939535c80da9e2de98d726e.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [predicates](#folder-build-scripts-core-predicates)

## route.predicate.ts

- Subject: route
- Concern: predicate
- Layer: infrastructure

### Stats

Files 1

Lines of code 4

Blank lines 1

Bytes 218

Definitions 1

Exported 1

Callable 1

Call edges 0

leaf flow 1

Findings no anomalies

isFileRoute:3
**leaf** · `in 3` · `out 0`
calls: none
called by: [isCatalogFile](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-catalog-validator-ts), [targetFile](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-catalog-validator-ts), [isPageLink](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-site-validator-ts)

the file's walk 20 steps

### Syntax kinds

identifier 8

formal_parameters 2

required_parameter 2

type_annotation 2

predefined_type 2

call_expression 2

member_expression 2

property_identifier 2

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

string 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.3bcc575776780c0dfb7a2be164c42dd58375c592a5f4f71ce35acbd78c52ad49.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core)

## producers

A **concern** on the **application** layer holding **13** files, **173** lines of code, **24** definitions and **0** call edges.

### Stats

Files 13

Lines of code 173

Blank lines 19

Bytes 8868

Definitions 24

Exported 17

Callable 4

Call edges 0

isolated flow 24

Findings no anomalies

the folder's walk 682 steps

### Files

[check.producer.ts](#file-build-scripts-core-producers-check-producer-ts)

- Subject: check
- Concern: producer
- Layer: application
- 42 lines of code
- 8 definitions
- 0 call edges

[concept.producer.ts](#file-build-scripts-core-producers-concept-producer-ts)

- Subject: concept
- Concern: producer
- Layer: application
- 12 lines of code
- 0 definitions
- 0 call edges

[concern.producer.ts](#file-build-scripts-core-producers-concern-producer-ts)

- Subject: concern
- Concern: producer
- Layer: application
- 7 lines of code
- 0 definitions
- 0 call edges

[evidence.producer.ts](#file-build-scripts-core-producers-evidence-producer-ts)

- Subject: evidence
- Concern: producer
- Layer: application
- 9 lines of code
- 0 definitions
- 0 call edges

[governance.producer.ts](#file-build-scripts-core-producers-governance-producer-ts)

- Subject: governance
- Concern: producer
- Layer: application
- 31 lines of code
- 6 definitions
- 0 call edges

[layer.producer.ts](#file-build-scripts-core-producers-layer-producer-ts)

- Subject: layer
- Concern: producer
- Layer: application
- 7 lines of code
- 0 definitions
- 0 call edges

[link.producer.ts](#file-build-scripts-core-producers-link-producer-ts)

- Subject: link
- Concern: producer
- Layer: application
- 3 lines of code
- 0 definitions
- 0 call edges

[ontology.producer.ts](#file-build-scripts-core-producers-ontology-producer-ts)

- Subject: ontology
- Concern: producer
- Layer: application
- 5 lines of code
- 0 definitions
- 0 call edges

[page.producer.ts](#file-build-scripts-core-producers-page-producer-ts)

- Subject: page
- Concern: producer
- Layer: application
- 7 lines of code
- 0 definitions
- 0 call edges

[reference.producer.ts](#file-build-scripts-core-producers-reference-producer-ts)

- Subject: reference
- Concern: producer
- Layer: application
- 32 lines of code
- 8 definitions
- 0 call edges

[route.producer.ts](#file-build-scripts-core-producers-route-producer-ts)

- Subject: route
- Concern: producer
- Layer: application
- 2 lines of code
- 0 definitions
- 0 call edges

[section.producer.ts](#file-build-scripts-core-producers-section-producer-ts)

- Subject: section
- Concern: producer
- Layer: application
- 10 lines of code
- 2 definitions
- 0 call edges

[source.producer.ts](#file-build-scripts-core-producers-source-producer-ts)

- Subject: source
- Concern: producer
- Layer: application
- 6 lines of code
- 0 definitions
- 0 call edges

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [producers](#folder-build-scripts-core-producers)

## check.producer.ts

- Subject: check
- Concern: producer
- Layer: application

### Stats

Files 1

Lines of code 42

Blank lines 4

Bytes 2095

Definitions 8

Exported 4

Callable 2

Call edges 0

isolated flow 8

Findings no anomalies

PATH_MARK:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

filesOf:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

treePathOf:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

prefix:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

files:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

edges:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

path:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

to:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 167 steps

### Syntax kinds

identifier 62

property_identifier 28

member_expression 23

arguments 17

call_expression 16

string 12

string_fragment 12

import_specifier 11

### Once only

program 1

union_type 1

literal_type 1

for_in_statement 1

export_statement 1

new_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.8c090adacbd94e110db3415def62a2e007443fc36578e412b52d04d3a0c7b86a.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [producers](#folder-build-scripts-core-producers)

## concept.producer.ts

- Subject: concept
- Concern: producer
- Layer: application

### Stats

Files 1

Lines of code 12

Blank lines 1

Bytes 539

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

the file's walk 28 steps

### Syntax kinds

identifier 12

string 6

string_fragment 6

property_identifier 6

import_statement 5

import_clause 5

named_imports 5

import_specifier 5

### Once only

program 1

export_statement 1

arrow_function 1

formal_parameters 1

required_parameter 1

parenthesized_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.6e0fca579ebdf6c56f5e0c45be897ae75981baf46300abe1c794aea140064c4c.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [producers](#folder-build-scripts-core-producers)

## concern.producer.ts

- Subject: concern
- Concern: producer
- Layer: application

### Stats

Files 1

Lines of code 7

Blank lines 1

Bytes 398

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

the file's walk 23 steps

### Syntax kinds

identifier 10

import_specifier 4

string 4

string_fragment 4

pair 4

property_identifier 4

import_statement 3

import_clause 3

### Once only

program 1

export_statement 1

arrow_function 1

formal_parameters 1

required_parameter 1

parenthesized_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.feb67c11ad9cf638529a22e30a75f24875cc98bb71ace8c508fd75ab3ae02028.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [producers](#folder-build-scripts-core-producers)

## evidence.producer.ts

- Subject: evidence
- Concern: producer
- Layer: application

### Stats

Files 1

Lines of code 9

Blank lines 1

Bytes 352

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

the file's walk 22 steps

### Syntax kinds

identifier 8

property_identifier 8

pair 4

member_expression 4

string 3

string_fragment 3

import_statement 2

import_clause 2

### Once only

program 1

export_statement 1

arrow_function 1

formal_parameters 1

required_parameter 1

parenthesized_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.1a76a1ab5393ce2fca63f3e14d9ede906e81ca5829c217086c6ed9278852b626.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [producers](#folder-build-scripts-core-producers)

## governance.producer.ts

- Subject: governance
- Concern: producer
- Layer: application

### Stats

Files 1

Lines of code 31

Blank lines 3

Bytes 1652

Definitions 6

Exported 4

Callable 1

Call edges 0

isolated flow 6

Findings no anomalies

FACE_MARK:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

filesOf:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

records:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

folder:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

edges:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

from:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 143 steps

### Syntax kinds

identifier 52

property_identifier 27

member_expression 23

arguments 15

call_expression 14

string 13

string_fragment 12

import_specifier 10

### Once only

program 1

function_expression 1

export_statement 1

new_expression 1

null 1

parenthesized_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.da90f26dbfc87f83686fc647fcaa9d71679a73e20edcfaa711ca76c0206efb04.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [producers](#folder-build-scripts-core-producers)

## layer.producer.ts

- Subject: layer
- Concern: producer
- Layer: application

### Stats

Files 1

Lines of code 7

Blank lines 1

Bytes 418

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

the file's walk 23 steps

### Syntax kinds

identifier 10

import_specifier 4

string 4

string_fragment 4

pair 4

property_identifier 4

import_statement 3

import_clause 3

### Once only

program 1

export_statement 1

arrow_function 1

formal_parameters 1

required_parameter 1

parenthesized_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.53f7f0085a2c9b875b10848e58cc01cf12d9feb7a0c114ba050a87e83d439dad.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [producers](#folder-build-scripts-core-producers)

## link.producer.ts

- Subject: link
- Concern: producer
- Layer: application

### Stats

Files 1

Lines of code 3

Blank lines 1

Bytes 256

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

the file's walk 17 steps

### Syntax kinds

identifier 6

property_identifier 5

pair 4

string 3

string_fragment 3

import_statement 2

import_clause 2

named_imports 2

### Once only

program 1

export_statement 1

arrow_function 1

formal_parameters 1

required_parameter 1

parenthesized_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.053c694d9a00223f60e48326a9355ae1c97cf774bf332d73fa5e1c572e6d286a.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [producers](#folder-build-scripts-core-producers)

## ontology.producer.ts

- Subject: ontology
- Concern: producer
- Layer: application

### Stats

Files 1

Lines of code 5

Blank lines 1

Bytes 220

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

the file's walk 17 steps

### Syntax kinds

property_identifier 8

identifier 5

pair 4

member_expression 4

string 2

string_fragment 2

object 2

program 1

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

export_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.28568c65ed6e4717851894ede13519bd4974db50fcd5c8ac12534180c9e0f269.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [producers](#folder-build-scripts-core-producers)

## page.producer.ts

- Subject: page
- Concern: producer
- Layer: application

### Stats

Files 1

Lines of code 7

Blank lines 1

Bytes 327

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

the file's walk 24 steps

### Syntax kinds

identifier 9

property_identifier 9

member_expression 7

string 3

string_fragment 3

import_statement 2

import_clause 2

named_imports 2

### Once only

program 1

export_statement 1

object 1

arrow_function 1

formal_parameters 1

required_parameter 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.6036f57412aa619c320cb6e94d1fc6587826be0ed40b30fc4bbe0e5020f740f9.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [producers](#folder-build-scripts-core-producers)

## reference.producer.ts

- Subject: reference
- Concern: producer
- Layer: application

### Stats

Files 1

Lines of code 32

Blank lines 2

Bytes 1647

Definitions 8

Exported 7

Callable 1

Call edges 0

isolated flow 8

Findings no anomalies

filesOf:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

roots:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

refOf:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

folder:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

edges:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

from:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

targets:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

to:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 140 steps

### Syntax kinds

identifier 54

property_identifier 21

member_expression 17

arguments 14

call_expression 13

string 11

string_fragment 11

import_specifier 10

### Once only

program 1

function_expression 1

export_statement 1

if_statement 1

undefined 1

ternary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.257d7d085b3cee0cfc46acdeebcbc077a2d3d48233e4b9b156753e7aad954332.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [producers](#folder-build-scripts-core-producers)

## route.producer.ts

- Subject: route
- Concern: producer
- Layer: application

### Stats

Files 1

Lines of code 2

Blank lines 1

Bytes 185

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

the file's walk 14 steps

### Syntax kinds

property_identifier 6

identifier 4

pair 4

string 2

string_fragment 2

object 2

member_expression 2

program 1

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

export_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.81ceb63f21e707e1b899e3a2e83875dfc7583cfa7676ea0c1f034df7414ef7e1.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [producers](#folder-build-scripts-core-producers)

## section.producer.ts

- Subject: section
- Concern: producer
- Layer: application

### Stats

Files 1

Lines of code 10

Blank lines 1

Bytes 497

Definitions 2

Exported 2

Callable 0

Call edges 0

isolated flow 2

Findings no anomalies

{ plans }:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parts:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 45 steps

### Syntax kinds

identifier 18

property_identifier 13

member_expression 9

pair 4

import_specifier 3

string 3

string_fragment 3

call_expression 3

### Once only

program 1

export_statement 1

arrow_function 1

formal_parameters 1

required_parameter 1

statement_block 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.9786489a1917df1a33b9c06fe3342be931c70c9141097c0e681e94d33256dfcc.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [producers](#folder-build-scripts-core-producers)

## source.producer.ts

- Subject: source
- Concern: producer
- Layer: application

### Stats

Files 1

Lines of code 6

Blank lines 1

Bytes 282

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

the file's walk 19 steps

### Syntax kinds

identifier 8

property_identifier 5

string 3

string_fragment 3

member_expression 3

import_statement 2

import_clause 2

named_imports 2

### Once only

program 1

export_statement 1

object 1

arrow_function 1

formal_parameters 1

required_parameter 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.2940ef379045f90af89a31f2296e406a732cee4b4c3751ec60437395e6a69eab.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core)

## registries

A **concern** on the **infrastructure** layer holding **2** files, **24** lines of code, **6** definitions and **2** call edges.

### Stats

Files 2

Lines of code 24

Blank lines 6

Bytes 1042

Definitions 6

Exported 4

Callable 4

Call edges 2

isolated flow 3

relay flow 2

leaf flow 1

Findings no anomalies

the folder's walk 92 steps

### Files

[producer.registry.ts](#file-build-scripts-core-registries-producer-registry-ts)

- Subject: producer
- Concern: registry
- Layer: infrastructure
- 12 lines of code
- 3 definitions
- 1 call edges

[step.registry.ts](#file-build-scripts-core-registries-step-registry-ts)

- Subject: step
- Concern: registry
- Layer: infrastructure
- 12 lines of code
- 3 definitions
- 1 call edges

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [registries](#folder-build-scripts-core-registries)

## producer.registry.ts

- Subject: producer
- Concern: registry
- Layer: infrastructure

### Stats

Files 1

Lines of code 12

Blank lines 3

Bytes 562

Definitions 3

Exported 2

Callable 2

Call edges 1

isolated flow 2

relay flow 1

Findings no anomalies

registerProducer:6
**relay** · `in 1` · `out 1`
calls: [duplicateProducer](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-graph-strings-ts)
called by: [defineProducer](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-factories-producer-factory-ts)

producers:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

registeredProducers:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 46 steps

### Syntax kinds

identifier 18

arguments 6

member_expression 6

property_identifier 6

call_expression 4

lexical_declaration 3

variable_declarator 3

type_identifier 3

### Once only

program 1

type_arguments 1

required_parameter 1

if_statement 1

parenthesized_expression 1

throw_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.92b677d017a04fb67d28e17bfd5ff6b743ad8bed6724a56ebcbf71b6d61da870.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [registries](#folder-build-scripts-core-registries)

## step.registry.ts

- Subject: step
- Concern: registry
- Layer: infrastructure

### Stats

Files 1

Lines of code 12

Blank lines 3

Bytes 480

Definitions 3

Exported 2

Callable 2

Call edges 1

isolated flow 1

leaf flow 1

relay flow 1

Findings no anomalies

registerStep:6
**relay** · `in 1` · `out 1`
calls: [duplicateStep](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-site-strings-ts)
called by: [defineStep](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-factories-step-factory-ts)

registeredSteps:13
**leaf** · `in 1` · `out 0`
calls: none
called by: [discoverSteps](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-pipelines-site-pipeline-ts)

steps:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 46 steps

### Syntax kinds

identifier 18

arguments 6

member_expression 6

property_identifier 6

call_expression 4

lexical_declaration 3

variable_declarator 3

type_identifier 3

### Once only

program 1

type_arguments 1

required_parameter 1

if_statement 1

parenthesized_expression 1

throw_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.3a1cc1dd3996e8f69fbab6a8a777cfc3e375dcd05f0c4b6b283b5c331991f90b.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core)

## resolvers

A **concern** on the **infrastructure** layer holding **15** files, **809** lines of code, **241** definitions and **80** call edges.

### Stats

Files 15

Lines of code 809

Blank lines 111

Bytes 35703

Definitions 241

Exported 159

Callable 116

Call edges 80

isolated flow 149

entry flow 41

leaf flow 26

relay flow 25

Findings no anomalies

the folder's walk 3749 steps

### Files

[asset.resolver.ts](#file-build-scripts-core-resolvers-asset-resolver-ts)

- Subject: asset
- Concern: resolver
- Layer: infrastructure
- 24 lines of code
- 12 definitions
- 1 call edges

[binding.resolver.ts](#file-build-scripts-core-resolvers-binding-resolver-ts)

- Subject: binding
- Concern: resolver
- Layer: infrastructure
- 106 lines of code
- 40 definitions
- 3 call edges

[browser.resolver.ts](#file-build-scripts-core-resolvers-browser-resolver-ts)

- Subject: browser
- Concern: resolver
- Layer: infrastructure
- 11 lines of code
- 2 definitions
- 0 call edges

[catalog.resolver.ts](#file-build-scripts-core-resolvers-catalog-resolver-ts)

- Subject: catalog
- Concern: resolver
- Layer: infrastructure
- 193 lines of code
- 60 definitions
- 37 call edges

[diagram.resolver.ts](#file-build-scripts-core-resolvers-diagram-resolver-ts)

- Subject: diagram
- Concern: resolver
- Layer: infrastructure
- 8 lines of code
- 2 definitions
- 2 call edges

[evidence.resolver.ts](#file-build-scripts-core-resolvers-evidence-resolver-ts)

- Subject: evidence
- Concern: resolver
- Layer: infrastructure
- 80 lines of code
- 13 definitions
- 2 call edges

[graph.resolver.ts](#file-build-scripts-core-resolvers-graph-resolver-ts)

- Subject: graph
- Concern: resolver
- Layer: infrastructure
- 4 lines of code
- 1 definitions
- 0 call edges

[icons.resolver.ts](#file-build-scripts-core-resolvers-icons-resolver-ts)

- Subject: icons
- Concern: resolver
- Layer: infrastructure
- 15 lines of code
- 4 definitions
- 1 call edges

[link.resolver.ts](#file-build-scripts-core-resolvers-link-resolver-ts)

- Subject: link
- Concern: resolver
- Layer: infrastructure
- 73 lines of code
- 18 definitions
- 5 call edges

[ontology.resolver.ts](#file-build-scripts-core-resolvers-ontology-resolver-ts)

- Subject: ontology
- Concern: resolver
- Layer: infrastructure
- 178 lines of code
- 50 definitions
- 24 call edges

[page.resolver.ts](#file-build-scripts-core-resolvers-page-resolver-ts)

- Subject: page
- Concern: resolver
- Layer: infrastructure
- 11 lines of code
- 6 definitions
- 1 call edges

[payload.resolver.ts](#file-build-scripts-core-resolvers-payload-resolver-ts)

- Subject: payload
- Concern: resolver
- Layer: infrastructure
- 28 lines of code
- 12 definitions
- 0 call edges

[reference.resolver.ts](#file-build-scripts-core-resolvers-reference-resolver-ts)

- Subject: reference
- Concern: resolver
- Layer: infrastructure
- 4 lines of code
- 1 definitions
- 0 call edges

[route.resolver.ts](#file-build-scripts-core-resolvers-route-resolver-ts)

- Subject: route
- Concern: resolver
- Layer: infrastructure
- 43 lines of code
- 13 definitions
- 4 call edges

[rule.resolver.ts](#file-build-scripts-core-resolvers-rule-resolver-ts)

- Subject: rule
- Concern: resolver
- Layer: infrastructure
- 31 lines of code
- 7 definitions
- 0 call edges

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [resolvers](#folder-build-scripts-core-resolvers)

## asset.resolver.ts

- Subject: asset
- Concern: resolver
- Layer: infrastructure

### Stats

Files 1

Lines of code 24

Blank lines 6

Bytes 1076

Definitions 12

Exported 7

Callable 5

Call edges 1

isolated flow 7

leaf flow 4

relay flow 1

Findings no anomalies

digestOf:10
**leaf** · `in 3` · `out 0`
calls: none
called by: [digestedFileName](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-asset-resolver-ts), [diagramDigest](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-diagram-resolver-ts), [rowFindings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-catalog-validator-ts)

extensionOf:22
**leaf** · `in 2` · `out 0`
calls: none
called by: [reachable](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-analyzers-asset-analyzer-ts), [isServed](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-predicates-asset-predicate-ts)

digestedFileName:14
**relay** · `in 1` · `out 1`
calls: [digestOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-asset-resolver-ts)
called by: [diagramFileName](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-diagram-resolver-ts)

toPosix:18
**leaf** · `in 1` · `out 0`
calls: none
called by: [walk](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-loaders-asset-loader-ts)

stripCompression:27
**leaf** · `in 1` · `out 0`
calls: none
called by: [unreferencedFiles](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-analyzers-asset-analyzer-ts)

DIGEST_ALGORITHM:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DIGEST_ENCODING:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SLASH:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BACKSLASH:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DOT:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

dot:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

extension:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 115 steps

### Syntax kinds

identifier 49

lexical_declaration 12

variable_declarator 12

type_annotation 12

predefined_type 12

call_expression 11

arguments 11

member_expression 9

### Once only

program 1

escape_sequence 1

union_type 1

type_identifier 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.d4c71596cc94df784ee362cf8a67ef8fa9ac58e4a20de99d2083c5b3bbd059d1.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [resolvers](#folder-build-scripts-core-resolvers)

## binding.resolver.ts

- Subject: binding
- Concern: resolver
- Layer: infrastructure

### Stats

Files 1

Lines of code 106

Blank lines 13

Bytes 5037

Definitions 40

Exported 9

Callable 11

Call edges 3

isolated flow 36

relay flow 2

entry flow 1

leaf flow 1

Findings no anomalies

bindingsIn:89
**relay** · `in 1` · `out 1`
calls: [visit](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-binding-resolver-ts)
called by: [bindingResolverOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-binding-resolver-ts)

visit:91
**relay** · `in 1` · `out 1`
calls: [isModuleSpecifier](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-binding-resolver-ts)
called by: [bindingsIn](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-binding-resolver-ts)

isModuleSpecifier:45
**leaf** · `in 1` · `out 0`
calls: none
called by: [visit](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-binding-resolver-ts)

bindingResolverOf:104
**entry** · `in 0` · `out 1`
calls: [bindingsIn](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-binding-resolver-ts)
called by: none

WINDOWS_SEPARATOR:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PATH_SEPARATOR:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EXTENSION_SEPARATOR:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

keyOf:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

slashed:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

isCode:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

optionsOf:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

read:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parsed:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

isDynamicImport:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

isImportType:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SPECIFIER_PARENTS:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

symbolAt:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

shorthand:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Scope:58
**isolated** · `in 0` · `out 0`
calls: none
called by: none

bindingAt:63
**isolated** · `in 0` · `out 0`
calls: none
called by: none

symbol:64
**isolated** · `in 0` · `out 0`
calls: none
called by: none

declaration:65
**isolated** · `in 0` · `out 0`
calls: none
called by: none

home:69
**isolated** · `in 0` · `out 0`
calls: none
called by: none

file:70
**isolated** · `in 0` · `out 0`
calls: none
called by: none

start:74
**isolated** · `in 0` · `out 0`
calls: none
called by: none

here:75
**isolated** · `in 0` · `out 0`
calls: none
called by: none

at:76
**isolated** · `in 0` · `out 0`
calls: none
called by: none

name:80
**isolated** · `in 0` · `out 0`
calls: none
called by: none

nameStart:81
**isolated** · `in 0` · `out 0`
calls: none
called by: none

target:85
**isolated** · `in 0` · `out 0`
calls: none
called by: none

found:90
**isolated** · `in 0` · `out 0`
calls: none
called by: none

binding:93
**isolated** · `in 0` · `out 0`
calls: none
called by: none

code:108
**isolated** · `in 0` · `out 0`
calls: none
called by: none

program:109
**isolated** · `in 0` · `out 0`
calls: none
called by: none

paths:110
**isolated** · `in 0` · `out 0`
calls: none
called by: none

byPath:111
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sources:112
**isolated** · `in 0` · `out 0`
calls: none
called by: none

scope:113
**isolated** · `in 0` · `out 0`
calls: none
called by: none

key:115
**isolated** · `in 0` · `out 0`
calls: none
called by: none

source:116
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 605 steps

### Syntax kinds

identifier 243

property_identifier 98

member_expression 82

arguments 60

call_expression 57

lexical_declaration 41

variable_declarator 41

type_annotation 34

### Once only

program 1

escape_sequence 1

parenthesized_type 1

interface_declaration 1

interface_body 1

generic_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.3b1c1c4a603a5d14720ab76711ce53f742859735f64154c49817d5b571da044e.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [resolvers](#folder-build-scripts-core-resolvers)

## browser.resolver.ts

- Subject: browser
- Concern: resolver
- Layer: infrastructure

### Stats

Files 1

Lines of code 11

Blank lines 2

Bytes 505

Definitions 2

Exported 2

Callable 2

Call edges 0

isolated flow 2

Findings no anomalies

browserCandidates:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

findBrowser:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 35 steps

### Syntax kinds

identifier 16

null 4

formal_parameters 3

type_annotation 3

predefined_type 3

statement_block 3

return_statement 3

binary_expression 3

### Once only

program 1

readonly_type 1

array_type 1

if_statement 1

parenthesized_expression 1

member_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.7a5f151d533ba5b4782a96d929a7e474d38b91491191a674b2c45d98bc0f910a.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [resolvers](#folder-build-scripts-core-resolvers)

## catalog.resolver.ts

- Subject: catalog
- Concern: resolver
- Layer: infrastructure

### Stats

Files 1

Lines of code 193

Blank lines 45

Bytes 8546

Definitions 60

Exported 43

Callable 43

Call edges 37

entry flow 19

isolated flow 18

relay flow 16

leaf flow 7

Findings no anomalies

address:63
**leaf** · `in 32` · `out 0`
calls: none
called by: [closureLeaf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts), [collectionIndex](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts), [contactIndex](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts), [facetCollectionIndex](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts), [facetFieldIndex](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts), [facetLeaf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts), [facetsIndex](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts), [folderIndex](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts), [idsIndex](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts), [idsShard](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts), [movedIndex](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts), [numbersIndex](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts), [pageIndex](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts), [pagesIndex](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts), [queryIndex](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts), [recordLeaf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts), [recordsIndex](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts), [resolveLeaf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts), [resolveMap](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts), [routeIndex](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts), [schemaLeaf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts), [searchIndex](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts), [searchKindIndex](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts), [searchShard](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts), [sectionLeaf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts), [siteIndex](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts), [slugShard](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts), [sourceLeaf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts), [sourcesIndex](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts), [treeAddressRoots](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts), [treeAddressRoots](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts), [treeIndex](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts)

fileOfAddress:236
**leaf** · `in 6` · `out 0`
calls: none
called by: [shardFilesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-selectors-catalog-selector-ts), [isServedUrl](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-build-validator-ts), [linkedStrings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-catalog-validator-ts), [targetFile](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-catalog-validator-ts), [textsNamedIn](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-catalog-validator-ts), [targetOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-link-validator-ts)

localAddress:224
**leaf** · `in 4` · `out 0`
calls: none
called by: [siteBuildOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-catalog-converter-ts), [shardFilesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-selectors-catalog-selector-ts), [isServedUrl](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-build-validator-ts), [targetOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-link-validator-ts)

closureReport:228
**leaf** · `in 3` · `out 0`
calls: none
called by: [prerenderSite](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-page-coordinator-ts), [prerenderSite](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-page-coordinator-ts), [validateDiscovery](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-validation-coordinator-ts)

isSafeSegment:49
**relay** · `in 2` · `out 1`
calls: [isSafeText](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts)
called by: [joined](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts), [safeSegmentOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts)

sourceLeaf:143
**relay** · `in 2` · `out 1`
calls: [address](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts)
called by: [sourceFiles](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-source-converter-ts), [fileRoute](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-source-route-converter-ts)

movedIndex:212
**relay** · `in 2` · `out 1`
calls: [address](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts)
called by: [movedLeaf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-journal-converter-ts), [linkedStrings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-catalog-validator-ts)

indexPart:187
**leaf** · `in 2` · `out 0`
calls: none
called by: [numberPart](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-learning-catalog-converter-ts), [rowParts](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-search-index-converter-ts)

graphReport:232
**leaf** · `in 2` · `out 0`
calls: none
called by: [validateDiscovery](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-validation-coordinator-ts), [writeGraphReport](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-graph-persistence-ts)

joined:54
**relay** · `in 1` · `out 2`
calls: [unsafeSegment](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-catalog-strings-ts), [isSafeSegment](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts)
called by: [sourceText](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts)

siteIndex:68
**relay** · `in 1` · `out 1`
calls: [address](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts)
called by: [renderSiteIndex](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-index-formatter-ts)

recordLeaf:84
**relay** · `in 1` · `out 1`
calls: [address](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts)
called by: [recordIdentities](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-record-converter-ts)

closureLeaf:88
**relay** · `in 1` · `out 1`
calls: [address](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts)
called by: [extrasOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-record-converter-ts)

facetLeaf:92
**relay** · `in 1` · `out 1`
calls: [address](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts)
called by: [facetIdentity](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-index-filter-converter-ts)

pagesIndex:108
**relay** · `in 1` · `out 1`
calls: [address](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts)
called by: [levelIndexPlans](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-index-filter-converter-ts)

recordsIndex:112
**relay** · `in 1` · `out 1`
calls: [address](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts)
called by: [levelIndexPlans](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-index-filter-converter-ts)

sourcesIndex:116
**relay** · `in 1` · `out 1`
calls: [address](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts)
called by: [levelIndexPlans](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-index-filter-converter-ts)

facetsIndex:120
**relay** · `in 1` · `out 1`
calls: [address](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts)
called by: [levelIndexPlans](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-index-filter-converter-ts)

numbersIndex:171
**relay** · `in 1` · `out 1`
calls: [address](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts)
called by: [numberPart](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-learning-catalog-converter-ts)

searchKindIndex:196
**relay** · `in 1` · `out 1`
calls: [address](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts)
called by: [rowParts](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-search-index-converter-ts)

searchShard:200
**relay** · `in 1` · `out 1`
calls: [address](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts)
called by: [shardLeaf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-search-index-converter-ts)

queryIndex:208
**relay** · `in 1` · `out 1`
calls: [address](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts)
called by: [queryLeaf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-search-converter-ts)

isSafeText:37
**leaf** · `in 1` · `out 0`
calls: none
called by: [isSafeSegment](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts)

treeAddressRoots:151
**entry** · `in 0` · `out 2`
calls: [address](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts), [address](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts)
called by: none

pageIndex:72
**entry** · `in 0` · `out 1`
calls: [address](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts)
called by: none

sectionLeaf:76
**entry** · `in 0` · `out 1`
calls: [address](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts)
called by: none

collectionIndex:80
**entry** · `in 0` · `out 1`
calls: [address](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts)
called by: none

resolveMap:96
**entry** · `in 0` · `out 1`
calls: [address](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts)
called by: none

resolveLeaf:100
**entry** · `in 0` · `out 1`
calls: [address](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts)
called by: none

treeIndex:104
**entry** · `in 0` · `out 1`
calls: [address](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts)
called by: none

facetCollectionIndex:124
**entry** · `in 0` · `out 1`
calls: [address](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts)
called by: none

facetFieldIndex:128
**entry** · `in 0` · `out 1`
calls: [address](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts)
called by: none

safeSegmentOf:132
**entry** · `in 0` · `out 1`
calls: [isSafeSegment](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts)
called by: none

folderIndex:147
**entry** · `in 0` · `out 1`
calls: [address](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts)
called by: none

sourceText:163
**entry** · `in 0` · `out 1`
calls: [joined](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts)
called by: none

routeIndex:167
**entry** · `in 0` · `out 1`
calls: [address](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts)
called by: none

idsIndex:175
**entry** · `in 0` · `out 1`
calls: [address](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts)
called by: none

searchIndex:179
**entry** · `in 0` · `out 1`
calls: [address](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts)
called by: none

idsShard:183
**entry** · `in 0` · `out 1`
calls: [address](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts)
called by: none

slugShard:204
**entry** · `in 0` · `out 1`
calls: [address](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts)
called by: none

schemaLeaf:216
**entry** · `in 0` · `out 1`
calls: [address](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts)
called by: none

contactIndex:220
**entry** · `in 0` · `out 1`
calls: [address](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts)
called by: none

SLASH:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

JSON_EXTENSION:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LOWER:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

UPPER:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DIGITS:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SEGMENT_MARKS:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SAFE:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PLACEHOLDER_OPEN:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PLACEHOLDER_CLOSE:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

placeholder:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

path:64
**isolated** · `in 0` · `out 0`
calls: none
called by: none

kept:136
**isolated** · `in 0` · `out 0`
calls: none
called by: none

at:137
**isolated** · `in 0` · `out 0`
calls: none
called by: none

retabbedAddress:155
**isolated** · `in 0` · `out 0`
calls: none
called by: none

targets:156
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pair:157
**isolated** · `in 0` · `out 0`
calls: none
called by: none

segment:188
**isolated** · `in 0` · `out 0`
calls: none
called by: none

markdown:189
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 854 steps

### Syntax kinds

identifier 400

type_annotation 88

arguments 70

call_expression 69

lexical_declaration 61

variable_declarator 61

predefined_type 55

statement_block 50

### Once only

program 1

for_in_statement 1

throw_statement 1

new_expression 1

expression_statement 1

object_pattern 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.2d4727ec31c8930cd984b7f13dfe44aa7118e78e2743d6017c3b27e364098cc0.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [resolvers](#folder-build-scripts-core-resolvers)

## diagram.resolver.ts

- Subject: diagram
- Concern: resolver
- Layer: infrastructure

### Stats

Files 1

Lines of code 8

Blank lines 2

Bytes 456

Definitions 2

Exported 2

Callable 2

Call edges 2

entry flow 2

Findings no anomalies

diagramDigest:4
**entry** · `in 0` · `out 1`
calls: [digestOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-asset-resolver-ts)
called by: none

diagramFileName:8
**entry** · `in 0` · `out 1`
calls: [digestedFileName](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-asset-resolver-ts)
called by: none

the file's walk 32 steps

### Syntax kinds

identifier 16

import_specifier 4

type_annotation 4

predefined_type 4

import_statement 2

import_clause 2

named_imports 2

string 2

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.cebc57c01f8e22c467f44ad99181eedd91a97783b148bf8cfab751f5781efdb6.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [resolvers](#folder-build-scripts-core-resolvers)

## evidence.resolver.ts

- Subject: evidence
- Concern: resolver
- Layer: infrastructure

### Stats

Files 1

Lines of code 80

Blank lines 6

Bytes 3380

Definitions 13

Exported 8

Callable 5

Call edges 2

isolated flow 10

entry flow 2

leaf flow 1

Findings no anomalies

definitionKey:16
**leaf** · `in 1` · `out 0`
calls: none
called by: [definitionIdsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-evidence-resolver-ts)

definitionIdsOf:20
**entry** · `in 0` · `out 1`
calls: [definitionKey](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-evidence-resolver-ts)
called by: none

codeTargetRefOf:33
**entry** · `in 0` · `out 1`
calls: [unknownTargetKind](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-graph-strings-ts)
called by: none

KEY_JOINER:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PATH_SEPARATOR:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

filesOf:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ file, line, name }:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

evidenceTargetOf:64
**isolated** · `in 0` · `out 0`
calls: none
called by: none

definitions:69
**isolated** · `in 0` · `out 0`
calls: none
called by: none

location:72
**isolated** · `in 0` · `out 0`
calls: none
called by: none

id:73
**isolated** · `in 0` · `out 0`
calls: none
called by: none

path:80
**isolated** · `in 0` · `out 0`
calls: none
called by: none

folder:83
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 283 steps

### Syntax kinds

identifier 112

member_expression 37

property_identifier 37

arguments 25

call_expression 23

string 20

string_fragment 19

type_annotation 17

### Once only

program 1

escape_sequence 1

as_expression 1

switch_statement 1

switch_body 1

object_pattern 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.dd8ac89ce822ea2795fe96764953bbfa2ebc74387c9932fcccab02e9b90bed1b.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [resolvers](#folder-build-scripts-core-resolvers)

## graph.resolver.ts

- Subject: graph
- Concern: resolver
- Layer: infrastructure

### Stats

Files 1

Lines of code 4

Blank lines 1

Bytes 247

Definitions 1

Exported 1

Callable 1

Call edges 0

leaf flow 1

Findings no anomalies

chunkFileOf:3
**leaf** · `in 1` · `out 0`
calls: none
called by: [writeGraphChunks](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-graph-persistence-ts)

the file's walk 18 steps

### Syntax kinds

identifier 10

import_specifier 3

binary_expression 3

type_annotation 2

predefined_type 2

program 1

import_statement 1

import_clause 1

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

string 1

string_fragment 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.8d1699debf392ecb761aadc62f75b976acb0fbc58b65764da7bd998d12eb715e.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [resolvers](#folder-build-scripts-core-resolvers)

## icons.resolver.ts

- Subject: icons
- Concern: resolver
- Layer: infrastructure

### Stats

Files 1

Lines of code 15

Blank lines 2

Bytes 775

Definitions 4

Exported 4

Callable 2

Call edges 1

isolated flow 3

relay flow 1

Findings no anomalies

codepointOf:6
**relay** · `in 1` · `out 1`
calls: [unknownGlyph](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-icons-strings-ts)
called by: [glyphTextOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-icons-formatter-ts)

value:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fontSource:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fonts:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 60 steps

### Syntax kinds

identifier 30

arguments 7

import_specifier 6

string 6

string_fragment 6

import_statement 4

import_clause 4

lexical_declaration 4

### Once only

program 1

import_attribute 1

object 1

pair 1

required_parameter 1

if_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.d759c650f50fe70ed348b8971cec119ff005dfcacbf086d26978238b3de08c5a.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [resolvers](#folder-build-scripts-core-resolvers)

## link.resolver.ts

- Subject: link
- Concern: resolver
- Layer: infrastructure

### Stats

Files 1

Lines of code 73

Blank lines 5

Bytes 2985

Definitions 18

Exported 13

Callable 6

Call edges 5

isolated flow 14

entry flow 3

leaf flow 1

Findings no anomalies

linkOf:19
**leaf** · `in 1` · `out 0`
calls: none
called by: [link](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-link-resolver-ts)

createLinker:30
**entry** · `in 0` · `out 3`
calls: [canonical](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-page-formatter-ts), [canonical](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-page-formatter-ts), [canonical](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-page-formatter-ts)
called by: none

link:44
**entry** · `in 0` · `out 1`
calls: [linkOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-link-resolver-ts)
called by: none

relink:54
**entry** · `in 0` · `out 1`
calls: [rewriteTargets](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-link-converter-ts)
called by: none

ROOT:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FRAGMENT:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EXTENSION_MARK:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

isPageLink:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

absoluteOf:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ address, href }:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

byRef:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

byHref:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

missed:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

href:56
**isolated** · `in 0` · `out 0`
calls: none
called by: none

identity:60
**isolated** · `in 0` · `out 0`
calls: none
called by: none

leaf:61
**isolated** · `in 0` · `out 0`
calls: none
called by: none

crossPage:62
**isolated** · `in 0` · `out 0`
calls: none
called by: none

unrouted:63
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 320 steps

### Syntax kinds

identifier 136

property_identifier 44

member_expression 29

binary_expression 27

arguments 27

call_expression 25

type_annotation 21

null 20

### Once only

program 1

object_pattern 1

readonly_type 1

generic_type 1

for_in_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.8ab92d0994c2abdbddec8b488333505ef9227a9a4b16fd2c494554cdf500b058.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [resolvers](#folder-build-scripts-core-resolvers)

## ontology.resolver.ts

- Subject: ontology
- Concern: resolver
- Layer: infrastructure

### Stats

Files 1

Lines of code 178

Blank lines 11

Bytes 7886

Definitions 50

Exported 42

Callable 24

Call edges 24

isolated flow 29

entry flow 12

leaf flow 6

relay flow 3

Findings no anomalies

reasonAnchor:41
**leaf** · `in 18` · `out 0`
calls: none
called by: [reverseOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reason-catalog-converter-ts), [axesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reason-converter-ts), [axesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reason-converter-ts), [axesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reason-converter-ts), [lensView](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reason-converter-ts), [lensView](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reason-converter-ts), [modelsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reason-converter-ts), [nodeView](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reason-converter-ts), [nodeView](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reason-converter-ts), [reasonOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reason-converter-ts), [reasonOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reason-converter-ts), [reasonOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reason-converter-ts), [reasonOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reason-converter-ts), [surfaceView](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reason-converter-ts), [loopOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reason-loop-converter-ts), [reasonEntry](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-vocabulary-converter-ts), [reasonPhrases](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-vocabulary-converter-ts), [reasonAs](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-ontology-resolver-ts)

refOf:29
**leaf** · `in 13` · `out 0`
calls: none
called by: [algo](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-ontology-resolver-ts), [archRef](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-ontology-resolver-ts), [createResolver](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-ontology-resolver-ts), [createResolver](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-ontology-resolver-ts), [createResolver](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-ontology-resolver-ts), [createResolver](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-ontology-resolver-ts), [createResolver](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-ontology-resolver-ts), [lex](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-ontology-resolver-ts), [pag](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-ontology-resolver-ts), [reasonAs](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-ontology-resolver-ts), [stage](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-ontology-resolver-ts), [tension](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-ontology-resolver-ts), [vocabulary](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-ontology-resolver-ts)

pagAnchor:58
**leaf** · `in 6` · `out 0`
calls: none
called by: [categoriesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-grammar-converter-ts), [documentTypesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-grammar-converter-ts), [groupsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-grammar-converter-ts), [templatesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-grammar-converter-ts), [pagRef](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-vocabulary-converter-ts), [pagAnchorsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-ontology-resolver-ts)

archRef:86
**relay** · `in 2` · `out 1`
calls: [refOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-ontology-resolver-ts)
called by: [arch](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-ontology-resolver-ts), [archExact](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-ontology-resolver-ts)

vocabularyAnchor:45
**leaf** · `in 2` · `out 0`
calls: none
called by: [vocabularies](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-ontology-reference-converter-ts), [vocabulary](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-ontology-resolver-ts)

bare:145
**leaf** · `in 2` · `out 0`
calls: none
called by: [labels](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-ontology-resolver-ts), [target](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-ontology-resolver-ts)

reasonAs:102
**relay** · `in 1` · `out 2`
calls: [reasonAnchor](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-ontology-resolver-ts), [refOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-ontology-resolver-ts)
called by: [reason](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-ontology-resolver-ts)

lex:89
**relay** · `in 1` · `out 1`
calls: [refOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-ontology-resolver-ts)
called by: [arch](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-ontology-resolver-ts)

titleCase:74
**leaf** · `in 1` · `out 0`
calls: none
called by: [createResolver](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-ontology-resolver-ts)

createResolver:81
**entry** · `in 0` · `out 6`
calls: [refOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-ontology-resolver-ts), [refOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-ontology-resolver-ts), [refOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-ontology-resolver-ts), [refOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-ontology-resolver-ts), [refOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-ontology-resolver-ts), [titleCase](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-ontology-resolver-ts)
called by: none

vocabulary:49
**entry** · `in 0` · `out 3`
calls: [unregisteredVocabulary](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-ontology-strings-ts), [refOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-ontology-resolver-ts), [vocabularyAnchor](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-ontology-resolver-ts)
called by: none

arch:93
**entry** · `in 0` · `out 2`
calls: [archRef](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-ontology-resolver-ts), [lex](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-ontology-resolver-ts)
called by: none

pagAnchorsOf:62
**entry** · `in 0` · `out 1`
calls: [pagAnchor](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-ontology-resolver-ts)
called by: none

algo:97
**entry** · `in 0` · `out 1`
calls: [refOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-ontology-resolver-ts)
called by: none

reason:107
**entry** · `in 0` · `out 1`
calls: [reasonAs](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-ontology-resolver-ts)
called by: none

stage:117
**entry** · `in 0` · `out 1`
calls: [refOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-ontology-resolver-ts)
called by: none

archExact:120
**entry** · `in 0` · `out 1`
calls: [archRef](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-ontology-resolver-ts)
called by: none

pag:125
**entry** · `in 0` · `out 1`
calls: [refOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-ontology-resolver-ts)
called by: none

target:149
**entry** · `in 0` · `out 1`
calls: [bare](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-ontology-resolver-ts)
called by: none

labels:160
**entry** · `in 0` · `out 1`
calls: [bare](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-ontology-resolver-ts)
called by: none

tension:163
**entry** · `in 0` · `out 1`
calls: [refOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-ontology-resolver-ts)
called by: none

SPACE:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HYPHEN:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAIR_JOINER:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

faceOf:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

idOf:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

held:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

known:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

archIndex:82
**isolated** · `in 0` · `out 0`
calls: none
called by: none

categoryLabels:83
**isolated** · `in 0` · `out 0`
calls: none
called by: none

reasonIndex:84
**isolated** · `in 0` · `out 0`
calls: none
called by: none

stages:85
**isolated** · `in 0` · `out 0`
calls: none
called by: none

term:90
**isolated** · `in 0` · `out 0`
calls: none
called by: none

contract:99
**isolated** · `in 0` · `out 0`
calls: none
called by: none

label:104
**isolated** · `in 0` · `out 0`
calls: none
called by: none

typed:108
**isolated** · `in 0` · `out 0`
calls: none
called by: none

kinded:110
**isolated** · `in 0` · `out 0`
calls: none
called by: none

local:113
**isolated** · `in 0` · `out 0`
calls: none
called by: none

resolution:114
**isolated** · `in 0` · `out 0`
calls: none
called by: none

principle:121
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pagAnchors:124
**isolated** · `in 0` · `out 0`
calls: none
called by: none

at:126
**isolated** · `in 0` · `out 0`
calls: none
called by: none

id:127
**isolated** · `in 0` · `out 0`
calls: none
called by: none

anchor:128
**isolated** · `in 0` · `out 0`
calls: none
called by: none

byFace:131
**isolated** · `in 0` · `out 0`
calls: none
called by: none

edgeSource:139
**isolated** · `in 0` · `out 0`
calls: none
called by: none

found:146
**isolated** · `in 0` · `out 0`
calls: none
called by: none

resolveIn:153
**isolated** · `in 0` · `out 0`
calls: none
called by: none

resolved:157
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pair:164
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 952 steps

### Syntax kinds

identifier 412

property_identifier 131

arguments 101

call_expression 97

member_expression 84

type_annotation 57

lexical_declaration 55

variable_declarator 55

### Once only

program 1

throw_statement 1

true 1

function_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.76db55975cd232df915b8c2eb79d09e8cc2604be595fadfc7d290ee6917ae676.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [resolvers](#folder-build-scripts-core-resolvers)

## page.resolver.ts

- Subject: page
- Concern: resolver
- Layer: infrastructure

### Stats

Files 1

Lines of code 11

Blank lines 3

Bytes 481

Definitions 6

Exported 2

Callable 2

Call edges 1

isolated flow 4

entry flow 1

leaf flow 1

Findings no anomalies

fileForPath:8
**leaf** · `in 2` · `out 0`
calls: none
called by: [writePages](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-page-persistence-ts), [writeSourcePages](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-page-persistence-ts)

jsonFileOf:12
**entry** · `in 0` · `out 1`
calls: [jsonPathOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-route-resolver-ts)
called by: none

INDEX_FILE:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HTML_EXTENSION:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

JSON_EXTENSION:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SLASH:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 47 steps

### Syntax kinds

identifier 21

lexical_declaration 6

variable_declarator 6

string 5

string_fragment 5

type_annotation 5

predefined_type 5

required_parameter 3

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

ternary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.02bfd4274ff2df96190c8d2c511c0040fead40faf478d3ac1b7e7d40a2e1f4c4.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [resolvers](#folder-build-scripts-core-resolvers)

## payload.resolver.ts

- Subject: payload
- Concern: resolver
- Layer: infrastructure

### Stats

Files 1

Lines of code 28

Blank lines 4

Bytes 1148

Definitions 12

Exported 8

Callable 3

Call edges 0

isolated flow 12

Findings no anomalies

JSON_EXTENSION:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

QUERY_MARK:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SLASH:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HOME_STEM:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pathOf:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pageIdOf:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tail:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parts:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tab:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

markdownRouteOf:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

path:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

stem:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 129 steps

### Syntax kinds

identifier 53

property_identifier 16

lexical_declaration 14

variable_declarator 14

member_expression 14

call_expression 12

arguments 12

string 8

### Once only

program 1

subscript_expression 1

type_identifier 1

object 1

undefined 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.7da8d098f14cc880b1d948e0f7b41db5a79966a48a4d4e0f3c95d268bc204aad.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [resolvers](#folder-build-scripts-core-resolvers)

## reference.resolver.ts

- Subject: reference
- Concern: resolver
- Layer: infrastructure

### Stats

Files 1

Lines of code 4

Blank lines 1

Bytes 261

Definitions 1

Exported 1

Callable 1

Call edges 0

isolated flow 1

Findings no anomalies

referenceFileOf:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 18 steps

### Syntax kinds

identifier 10

import_specifier 3

binary_expression 3

type_annotation 2

predefined_type 2

program 1

import_statement 1

import_clause 1

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

string 1

string_fragment 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.8dce97880614a7e01c488a048df6734b0ed7404c16fa84d2db63301d98a627dd.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [resolvers](#folder-build-scripts-core-resolvers)

## route.resolver.ts

- Subject: route
- Concern: resolver
- Layer: infrastructure

### Stats

Files 1

Lines of code 43

Blank lines 8

Bytes 1630

Definitions 13

Exported 10

Callable 7

Call edges 4

isolated flow 6

leaf flow 4

relay flow 2

entry flow 1

Findings no anomalies

jsonPath:18
**relay** · `in 2` · `out 1`
calls: [jsonPathOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-route-resolver-ts)
called by: [alternateOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-index-page-converter-ts), [writeDiscovery](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-page-persistence-ts)

jsonPathOf:14
**leaf** · `in 2` · `out 0`
calls: none
called by: [jsonFileOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-page-resolver-ts), [jsonPath](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-route-resolver-ts)

markdownPathOf:22
**leaf** · `in 2` · `out 0`
calls: none
called by: [alternateOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-index-page-converter-ts), [markdownFileOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-route-resolver-ts)

sitemapPartRoute:30
**leaf** · `in 2` · `out 0`
calls: none
called by: [sitemapPartFiles](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-route-resolver-ts), [sitemapPartFiles](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-route-resolver-ts)

markdownFileOf:26
**relay** · `in 1` · `out 1`
calls: [markdownPathOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-route-resolver-ts)
called by: [writeDiscovery](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-page-persistence-ts)

ledgerFile:49
**leaf** · `in 1` · `out 0`
calls: none
called by: [writeDiscovery](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-page-persistence-ts)

sitemapPartFiles:38
**entry** · `in 0` · `out 2`
calls: [sitemapPartRoute](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-route-resolver-ts), [sitemapPartRoute](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-route-resolver-ts)
called by: none

SLASH:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HOME_PATH:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HOME_STEM:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

stem:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

files:42
**isolated** · `in 0` · `out 0`
calls: none
called by: none

part:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 157 steps

### Syntax kinds

identifier 73

type_annotation 18

predefined_type 17

lexical_declaration 13

variable_declarator 13

binary_expression 12

call_expression 12

arguments 12

### Once only

program 1

union_type 1

literal_type 1

type_identifier 1

if_statement 1

unary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.8b9c2682fcc2eaa9a9ac21c8110ada70a8655c02e43b72fde466ff2db845977c.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [resolvers](#folder-build-scripts-core-resolvers)

## rule.resolver.ts

- Subject: rule
- Concern: resolver
- Layer: infrastructure

### Stats

Files 1

Lines of code 31

Blank lines 2

Bytes 1290

Definitions 7

Exported 7

Callable 2

Call edges 0

isolated flow 7

Findings no anomalies

ruleRecordsOf:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

concepts:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

held:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

refs:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

only:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

catalogRuleRecord:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

resolved:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 124 steps

### Syntax kinds

identifier 53

arguments 16

member_expression 13

property_identifier 13

call_expression 12

predefined_type 11

lexical_declaration 8

variable_declarator 8

### Once only

program 1

readonly_type 1

array_type 1

array_pattern 1

number 1

if_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.ffb73f17d58d4898b88b8b83054e8941a5be3c2bdd0fe06abf05c3690d663d8d.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core)

## selectors

A **concern** on the **application** layer holding **5** files, **120** lines of code, **24** definitions and **13** call edges.

### Stats

Files 5

Lines of code 120

Blank lines 19

Bytes 5690

Definitions 24

Exported 22

Callable 17

Call edges 13

isolated flow 9

leaf flow 9

entry flow 3

relay flow 3

Findings no anomalies

the folder's walk 568 steps

### Files

[base.selector.ts](#file-build-scripts-core-selectors-base-selector-ts)

- Subject: base
- Concern: selector
- Layer: application
- 17 lines of code
- 4 definitions
- 0 call edges

[catalog.selector.ts](#file-build-scripts-core-selectors-catalog-selector-ts)

- Subject: catalog
- Concern: selector
- Layer: application
- 46 lines of code
- 7 definitions
- 8 call edges

[markup.selector.ts](#file-build-scripts-core-selectors-markup-selector-ts)

- Subject: markup
- Concern: selector
- Layer: application
- 4 lines of code
- 1 definitions
- 0 call edges

[page.selector.ts](#file-build-scripts-core-selectors-page-selector-ts)

- Subject: page
- Concern: selector
- Layer: application
- 12 lines of code
- 2 definitions
- 1 call edges

[site.selector.ts](#file-build-scripts-core-selectors-site-selector-ts)

- Subject: site
- Concern: selector
- Layer: application
- 41 lines of code
- 10 definitions
- 4 call edges

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [selectors](#folder-build-scripts-core-selectors)

## base.selector.ts

- Subject: base
- Concern: selector
- Layer: application

### Stats

Files 1

Lines of code 17

Blank lines 4

Bytes 761

Definitions 4

Exported 4

Callable 3

Call edges 0

isolated flow 2

leaf flow 2

Findings no anomalies

numberAt:5
**leaf** · `in 3` · `out 0`
calls: none
called by: [consoleRecord](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-browser-converter-ts), [exceptionRecord](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-browser-converter-ts), [exceptionRecord](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-browser-converter-ts)

recordAt:10
**leaf** · `in 1` · `out 0`
calls: none
called by: [settleReply](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-adapters-browser-adapter-ts)

entriesAt:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

value:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 69 steps

### Syntax kinds

identifier 32

predefined_type 13

type_annotation 9

lexical_declaration 6

variable_declarator 6

required_parameter 6

export_statement 4

generic_type 4

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

export_clause 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.a4fdcfb0f9d71ae6b37c80708250c1009497e03968b9b464ae6f9ab7182c41b6.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [selectors](#folder-build-scripts-core-selectors)

## catalog.selector.ts

- Subject: catalog
- Concern: selector
- Layer: application

### Stats

Files 1

Lines of code 46

Blank lines 4

Bytes 2120

Definitions 7

Exported 7

Callable 4

Call edges 8

isolated flow 3

entry flow 2

leaf flow 2

Findings no anomalies

at:38
**leaf** · `in 6` · `out 0`
calls: none
called by: [rowsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-selectors-catalog-selector-ts), [rowsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-selectors-catalog-selector-ts), [rowsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-selectors-catalog-selector-ts), [rowsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-selectors-catalog-selector-ts), [rowsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-selectors-catalog-selector-ts), [rowsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-selectors-catalog-selector-ts)

columnValues:33
**leaf** · `in 1` · `out 0`
calls: none
called by: [linkedStrings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-catalog-validator-ts)

rowsOf:15
**entry** · `in 0` · `out 6`
calls: [at](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-selectors-catalog-selector-ts), [at](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-selectors-catalog-selector-ts), [at](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-selectors-catalog-selector-ts), [at](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-selectors-catalog-selector-ts), [at](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-selectors-catalog-selector-ts), [at](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-selectors-catalog-selector-ts)
called by: none

shardFilesOf:42
**entry** · `in 0` · `out 2`
calls: [fileOfAddress](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts), [localAddress](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts)
called by: none

stringsIn:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

columns:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parsed:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 222 steps

### Syntax kinds

identifier 98

call_expression 37

arguments 37

property_identifier 26

string 24

string_fragment 24

member_expression 21

type_annotation 19

### Once only

program 1

type_identifier 1

object 1

null 1

number 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.d1ea37c27efa1c24507274525fb45d79e40f29d39460254c9e67d7cf9fc08f4a.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [selectors](#folder-build-scripts-core-selectors)

## markup.selector.ts

- Subject: markup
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

leaf flow 1

Findings no anomalies

attributeOf:3
**leaf** · `in 1` · `out 0`
calls: none
called by: [rootIdOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-style-converter-ts)

the file's walk 26 steps

### Syntax kinds

identifier 10

required_parameter 3

type_annotation 3

member_expression 3

property_identifier 3

import_specifier 2

formal_parameters 2

type_identifier 2

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

string 1

string_fragment 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.f70f488f82d37d2218fa8db601ca300af0d38dcf6245accb444bfead09cfb4a4.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [selectors](#folder-build-scripts-core-selectors)

## page.selector.ts

- Subject: page
- Concern: selector
- Layer: application

### Stats

Files 1

Lines of code 12

Blank lines 1

Bytes 476

Definitions 2

Exported 2

Callable 1

Call edges 1

entry flow 1

isolated flow 1

Findings no anomalies

definitionOf:4
**entry** · `in 0` · `out 1`
calls: [unregisteredPage](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-page-strings-ts)
called by: none

definition:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 36 steps

### Syntax kinds

identifier 15

type_annotation 4

import_specifier 3

string 3

string_fragment 3

property_identifier 3

type_identifier 3

arguments 3

### Once only

program 1

export_statement 1

function_expression 1

formal_parameters 1

object_type 1

property_signature 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.0dedd677c2b8ce4cbe2d6ee0dd601561179a26d376b1a39a8491b58af0c49eb5.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [selectors](#folder-build-scripts-core-selectors)

## site.selector.ts

- Subject: site
- Concern: selector
- Layer: application

### Stats

Files 1

Lines of code 41

Blank lines 9

Bytes 2101

Definitions 10

Exported 8

Callable 8

Call edges 4

leaf flow 4

isolated flow 3

relay flow 3

Findings no anomalies

fullTextParts:18
**relay** · `in 2` · `out 2`
calls: [fullTextFileOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-selectors-site-selector-ts), [isFullTextRoute](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-selectors-site-selector-ts)
called by: [renderLlms](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-site-formatter-ts), [writeDiscovery](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-page-persistence-ts)

fullTextRoutes:14
**leaf** · `in 2` · `out 0`
calls: none
called by: [fullTextOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-payload-coordinator-ts), [writeDiscovery](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-page-persistence-ts)

tabContentOf:32
**relay** · `in 1` · `out 1`
calls: [isTab](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-selectors-site-selector-ts)
called by: [routeContentOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-selectors-site-selector-ts)

routeContentOf:47
**relay** · `in 1` · `out 1`
calls: [tabContentOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-selectors-site-selector-ts)
called by: [renderRoutePayload](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-formatters-site-formatter-ts)

isFullTextRoute:6
**leaf** · `in 1` · `out 0`
calls: none
called by: [fullTextParts](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-selectors-site-selector-ts)

fullTextFileOf:10
**leaf** · `in 1` · `out 0`
calls: none
called by: [fullTextParts](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-selectors-site-selector-ts)

isTab:28
**leaf** · `in 1` · `out 0`
calls: none
called by: [tabContentOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-selectors-site-selector-ts)

SLASH:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

routeOf:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

page:48
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 215 steps

### Syntax kinds

identifier 87

property_identifier 38

member_expression 32

binary_expression 24

type_annotation 22

required_parameter 18

formal_parameters 14

predefined_type 13

### Once only

program 1

type_predicate_annotation 1

type_predicate 1

if_statement 1

ternary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.efe659f5963a7151de7eabaa6b09778a7e4a50eedabda3934b2c744ad7108530.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core)

## steps

A **concern** on the **application** layer holding **12** files, **203** lines of code, **25** definitions and **19** call edges.

### Stats

Files 12

Lines of code 203

Blank lines 14

Bytes 7622

Definitions 25

Exported 0

Callable 12

Call edges 19

isolated flow 13

entry flow 12

Findings no anomalies

the folder's walk 494 steps

### Files

[asset.step.ts](#file-build-scripts-core-steps-asset-step-ts)

- Subject: asset
- Concern: step
- Layer: application
- 15 lines of code
- 2 definitions
- 1 call edges

[chapter.step.ts](#file-build-scripts-core-steps-chapter-step-ts)

- Subject: chapter
- Concern: step
- Layer: application
- 12 lines of code
- 1 definitions
- 1 call edges

[diagram.step.ts](#file-build-scripts-core-steps-diagram-step-ts)

- Subject: diagram
- Concern: step
- Layer: application
- 14 lines of code
- 1 definitions
- 2 call edges

[graph.step.ts](#file-build-scripts-core-steps-graph-step-ts)

- Subject: graph
- Concern: step
- Layer: application
- 14 lines of code
- 2 definitions
- 2 call edges

[icons.step.ts](#file-build-scripts-core-steps-icons-step-ts)

- Subject: icons
- Concern: step
- Layer: application
- 13 lines of code
- 1 definitions
- 2 call edges

[link.step.ts](#file-build-scripts-core-steps-link-step-ts)

- Subject: link
- Concern: step
- Layer: application
- 16 lines of code
- 1 definitions
- 2 call edges

[metric.step.ts](#file-build-scripts-core-steps-metric-step-ts)

- Subject: metric
- Concern: step
- Layer: application
- 13 lines of code
- 1 definitions
- 2 call edges

[ontology.step.ts](#file-build-scripts-core-steps-ontology-step-ts)

- Subject: ontology
- Concern: step
- Layer: application
- 18 lines of code
- 3 definitions
- 1 call edges

[page.step.ts](#file-build-scripts-core-steps-page-step-ts)

- Subject: page
- Concern: step
- Layer: application
- 21 lines of code
- 3 definitions
- 2 call edges

[surface.step.ts](#file-build-scripts-core-steps-surface-step-ts)

- Subject: surface
- Concern: step
- Layer: application
- 13 lines of code
- 2 definitions
- 1 call edges

[text.step.ts](#file-build-scripts-core-steps-text-step-ts)

- Subject: text
- Concern: step
- Layer: application
- 17 lines of code
- 2 definitions
- 2 call edges

[tree.step.ts](#file-build-scripts-core-steps-tree-step-ts)

- Subject: tree
- Concern: step
- Layer: application
- 37 lines of code
- 6 definitions
- 1 call edges

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [steps](#folder-build-scripts-core-steps)

## asset.step.ts

- Subject: asset
- Concern: step
- Layer: application

### Stats

Files 1

Lines of code 15

Blank lines 1

Bytes 498

Definitions 2

Exported 0

Callable 1

Call edges 1

entry flow 1

isolated flow 1

Findings no anomalies

run:11
**entry** · `in 0` · `out 1`
calls: [pruneLine](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-asset-strings-ts)
called by: none

{ bytes, count }:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 36 steps

### Syntax kinds

identifier 11

property_identifier 10

string 7

string_fragment 7

pair 7

call_expression 4

arguments 4

import_statement 3

### Once only

program 1

null 1

method_definition 1

formal_parameters 1

required_parameter 1

statement_block 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.47bb3f9d53441963ed7dc5e55c98e704ba1c787a0a00876e481a72ed1b45f4ad.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [steps](#folder-build-scripts-core-steps)

## chapter.step.ts

- Subject: chapter
- Concern: step
- Layer: application

### Stats

Files 1

Lines of code 12

Blank lines 1

Bytes 413

Definitions 1

Exported 0

Callable 1

Call edges 1

entry flow 1

Findings no anomalies

run:10
**entry** · `in 0` · `out 1`
calls: [renderSurfaces](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-chapter-coordinator-ts)
called by: none

the file's walk 24 steps

### Syntax kinds

property_identifier 10

pair 9

string 8

string_fragment 8

identifier 6

object 4

import_specifier 3

array 3

### Once only

program 1

expression_statement 1

method_definition 1

formal_parameters 1

statement_block 1

return_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.fe9283e1a37c03c6b6e275fc5cfe9e5d95f83e7cd7971a1f595ca9b786892913.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [steps](#folder-build-scripts-core-steps)

## diagram.step.ts

- Subject: diagram
- Concern: step
- Layer: application

### Stats

Files 1

Lines of code 14

Blank lines 1

Bytes 516

Definitions 1

Exported 0

Callable 1

Call edges 2

entry flow 1

Findings no anomalies

run:12
**entry** · `in 0` · `out 2`
calls: [diagramsLine](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-diagram-strings-ts), [buildDiagrams](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-diagram-coordinator-ts)
called by: none

the file's walk 31 steps

### Syntax kinds

identifier 10

string 9

string_fragment 9

property_identifier 9

pair 7

import_statement 4

import_clause 4

named_imports 4

### Once only

program 1

expression_statement 1

null 1

method_definition 1

formal_parameters 1

required_parameter 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.8e04b64f9c17d0fcf04f114140684884f83daea85b01776a47a28a1c8d6cbd23.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [steps](#folder-build-scripts-core-steps)

## graph.step.ts

- Subject: graph
- Concern: step
- Layer: application

### Stats

Files 1

Lines of code 14

Blank lines 2

Bytes 505

Definitions 2

Exported 0

Callable 1

Call edges 2

entry flow 1

isolated flow 1

Findings no anomalies

run:13
**entry** · `in 0` · `out 2`
calls: [deriveGraph](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-graph-coordinator-ts), [ontologyOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-guards-site-guard-ts)
called by: none

GRAPH:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 34 steps

### Syntax kinds

identifier 13

string 10

string_fragment 10

property_identifier 7

pair 6

import_statement 4

import_clause 4

named_imports 4

### Once only

program 1

lexical_declaration 1

variable_declarator 1

expression_statement 1

null 1

array 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.8c82af8139078c74b3aaeab1b9c8b2d392c46401a53d5cf48ed8ff05f3ca4cb1.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [steps](#folder-build-scripts-core-steps)

## icons.step.ts

- Subject: icons
- Concern: step
- Layer: application

### Stats

Files 1

Lines of code 13

Blank lines 1

Bytes 453

Definitions 1

Exported 0

Callable 1

Call edges 2

entry flow 1

Findings no anomalies

run:11
**entry** · `in 0` · `out 2`
calls: [iconsLine](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-icons-strings-ts), [buildIcons](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-icons-coordinator-ts)
called by: none

the file's walk 26 steps

### Syntax kinds

identifier 8

string 8

string_fragment 8

property_identifier 7

pair 6

import_statement 4

import_clause 4

named_imports 4

### Once only

program 1

expression_statement 1

null 1

array 1

method_definition 1

formal_parameters 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.d0ec314ab45b675adaecea939a1a2427e474ad4c00a60fbfdd20b631d6c9868e.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [steps](#folder-build-scripts-core-steps)

## link.step.ts

- Subject: link
- Concern: step
- Layer: application

### Stats

Files 1

Lines of code 16

Blank lines 1

Bytes 537

Definitions 1

Exported 0

Callable 1

Call edges 2

entry flow 1

Findings no anomalies

run:11
**entry** · `in 0` · `out 2`
calls: [linksLine](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-link-strings-ts), [writeLinkedPages](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-link-coordinator-ts)
called by: none

the file's walk 30 steps

### Syntax kinds

identifier 10

string 9

string_fragment 9

property_identifier 7

pair 6

import_specifier 5

call_expression 5

arguments 5

### Once only

program 1

expression_statement 1

null 1

array 1

method_definition 1

formal_parameters 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.e2af474bee7927e393572deb0768b289900155b75b5259abe1cca1a83aa1b7cc.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [steps](#folder-build-scripts-core-steps)

## metric.step.ts

- Subject: metric
- Concern: step
- Layer: application

### Stats

Files 1

Lines of code 13

Blank lines 1

Bytes 467

Definitions 1

Exported 0

Callable 1

Call edges 2

entry flow 1

Findings no anomalies

run:11
**entry** · `in 0` · `out 2`
calls: [metricsLine](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-metric-strings-ts), [buildMetrics](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-metric-coordinator-ts)
called by: none

the file's walk 26 steps

### Syntax kinds

identifier 8

string 8

string_fragment 8

property_identifier 7

pair 6

import_statement 4

import_clause 4

named_imports 4

### Once only

program 1

expression_statement 1

null 1

array 1

method_definition 1

formal_parameters 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.422136ee2fa0650f60eef56c8a7fc93f6e0fce4ea6e624f071380730c5960df0.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [steps](#folder-build-scripts-core-steps)

## ontology.step.ts

- Subject: ontology
- Concern: step
- Layer: application

### Stats

Files 1

Lines of code 18

Blank lines 1

Bytes 682

Definitions 3

Exported 0

Callable 1

Call edges 1

isolated flow 2

entry flow 1

Findings no anomalies

run:10
**entry** · `in 0` · `out 1`
calls: [ontologyLine](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-ontology-strings-ts)
called by: none

built:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

files:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 43 steps

### Syntax kinds

identifier 15

property_identifier 11

string 9

string_fragment 9

pair 9

call_expression 6

arguments 6

import_statement 4

### Once only

program 1

expression_statement 1

null 1

method_definition 1

formal_parameters 1

statement_block 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.9b58fb3c898e6781e74bccdcf4f0a4d15d6027b7bfc2ccf466bdfd145831bab2.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [steps](#folder-build-scripts-core-steps)

## page.step.ts

- Subject: page
- Concern: step
- Layer: application

### Stats

Files 1

Lines of code 21

Blank lines 2

Bytes 849

Definitions 3

Exported 0

Callable 1

Call edges 2

isolated flow 2

entry flow 1

Findings no anomalies

run:15
**entry** · `in 0` · `out 2`
calls: [prerenderLine](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-page-strings-ts), [sourcePagesLine](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-page-strings-ts)
called by: none

PRERENDER:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ catalog, routes, sources }:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 54 steps

### Syntax kinds

identifier 22

string 12

string_fragment 12

property_identifier 10

pair 7

import_specifier 6

import_statement 5

import_clause 5

### Once only

program 1

expression_statement 1

null 1

method_definition 1

formal_parameters 1

required_parameter 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.a0bdd3f30524f4ca5a57e985cceb2a648bb830f84f29e86ab208306b5ee3c230.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [steps](#folder-build-scripts-core-steps)

## surface.step.ts

- Subject: surface
- Concern: step
- Layer: application

### Stats

Files 1

Lines of code 13

Blank lines 1

Bytes 513

Definitions 2

Exported 0

Callable 1

Call edges 1

entry flow 1

isolated flow 1

Findings no anomalies

run:10
**entry** · `in 0` · `out 1`
calls: [surfacesLine](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-surface-strings-ts)
called by: none

recorded:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 32 steps

### Syntax kinds

identifier 11

property_identifier 8

string 7

string_fragment 7

pair 5

import_statement 4

import_clause 4

named_imports 4

### Once only

program 1

expression_statement 1

null 1

method_definition 1

formal_parameters 1

statement_block 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.86d4e7feea6e11f956da117eb917c424ec7e747197114b63117b8be39e4e0ae0.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [steps](#folder-build-scripts-core-steps)

## text.step.ts

- Subject: text
- Concern: step
- Layer: application

### Stats

Files 1

Lines of code 17

Blank lines 1

Bytes 695

Definitions 2

Exported 0

Callable 1

Call edges 2

entry flow 1

isolated flow 1

Findings no anomalies

run:14
**entry** · `in 0` · `out 2`
calls: [compressedLine](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-text-strings-ts), [precompressText](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-persistence-text-persistence-ts)
called by: none

cache:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 47 steps

### Syntax kinds

identifier 19

string 10

string_fragment 10

property_identifier 9

import_specifier 7

pair 7

import_statement 6

import_clause 6

### Once only

program 1

expression_statement 1

null 1

method_definition 1

formal_parameters 1

required_parameter 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.66da9b392244ba8e88b9da724a5266b013069118d4ac032341e4f94fa0d614ff.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [steps](#folder-build-scripts-core-steps)

## tree.step.ts

- Subject: tree
- Concern: step
- Layer: application

### Stats

Files 1

Lines of code 37

Blank lines 1

Bytes 1494

Definitions 6

Exported 0

Callable 1

Call edges 1

isolated flow 5

entry flow 1

Findings no anomalies

run:17
**entry** · `in 0` · `out 1`
calls: [extractConfigs](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-config-coordinator-ts)
called by: none

pruned:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

published:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

key:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lines:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sync:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 111 steps

### Syntax kinds

identifier 43

call_expression 16

arguments 16

string 15

property_identifier 15

string_fragment 14

import_specifier 12

import_statement 9

### Once only

program 1

method_definition 1

if_statement 1

parenthesized_expression 1

unary_expression 1

ternary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.92bccf47fee5325439a1eaf4292a0b29bce358ac9232a13251be786957a421d8.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core)

## stores

A **concern** on the **application** layer holding **1** file, **105** lines of code, **27** definitions and **8** call edges.

### Stats

Files 1

Lines of code 105

Blank lines 7

Bytes 4188

Definitions 27

Exported 17

Callable 8

Call edges 8

isolated flow 21

leaf flow 3

entry flow 2

relay flow 1

Findings no anomalies

the folder's walk 464 steps

### Files

[catalog.store.ts](#file-build-scripts-core-stores-catalog-store-ts)

- Subject: catalog
- Concern: store
- Layer: application
- 105 lines of code
- 27 definitions
- 8 call edges

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [stores](#folder-build-scripts-core-stores)

## catalog.store.ts

- Subject: catalog
- Concern: store
- Layer: application

### Stats

Files 1

Lines of code 105

Blank lines 7

Bytes 4188

Definitions 27

Exported 17

Callable 8

Call edges 8

isolated flow 21

leaf flow 3

entry flow 2

relay flow 1

Findings no anomalies

put:77
**relay** · `in 3` · `out 1`
calls: [duplicateAddress](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-catalog-strings-ts)
called by: [addOne](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-stores-catalog-store-ts), [addOne](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-stores-catalog-store-ts), [addOne](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-stores-catalog-store-ts)

serialize:9
**leaf** · `in 3` · `out 0`
calls: none
called by: [indexLeaves](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-index-converter-ts), [numbersLeaves](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-learning-catalog-converter-ts), [partedSection](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-section-segment-converter-ts)

groupBy:33
**leaf** · `in 1` · `out 0`
calls: none
called by: [prefixShards](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-stores-catalog-store-ts)

splitGroup:45
**leaf** · `in 1` · `out 0`
calls: none
called by: [prefixShards](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-stores-catalog-store-ts)

addOne:83
**entry** · `in 0` · `out 5`
calls: [duplicateRef](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-catalog-strings-ts), [render](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-style-converter-ts), [put](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-stores-catalog-store-ts), [put](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-stores-catalog-store-ts), [put](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-stores-catalog-store-ts)
called by: none

prefixShards:62
**entry** · `in 0` · `out 2`
calls: [groupBy](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-stores-catalog-store-ts), [splitGroup](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-stores-catalog-store-ts)
called by: none

JSON_INDENT:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LINE_END:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

packedParts:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parts:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

current:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

bytes:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

size:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

groups:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

prefix:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fits:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

longer:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

own:55
**isolated** · `in 0` · `out 0`
calls: none
called by: none

deeper:56
**isolated** · `in 0` · `out 0`
calls: none
called by: none

nonEmpty:66
**isolated** · `in 0` · `out 0`
calls: none
called by: none

createStore:74
**isolated** · `in 0` · `out 0`
calls: none
called by: none

files:75
**isolated** · `in 0` · `out 0`
calls: none
called by: none

entries:76
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ identity }:84
**isolated** · `in 0` · `out 0`
calls: none
called by: none

json:88
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ markdown }:90
**isolated** · `in 0` · `out 0`
calls: none
called by: none

entry:97
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 464 steps

### Syntax kinds

identifier 196

property_identifier 66

member_expression 56

arguments 44

call_expression 38

lexical_declaration 27

variable_declarator 27

type_annotation 26

### Once only

program 1

escape_sequence 1

constraint 1

augmented_assignment_expression 1

subscript_expression 1

undefined 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.94fb677f9f4fbae04ad291575c3747f9a18a64e1e356bb08cc9c53188b9be3fa.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core)

## timers

A **concern** on the **runtime** layer holding **1** file, **5** lines of code, **1** definition and **0** call edges.

### Stats

Files 1

Lines of code 5

Blank lines 0

Bytes 149

Definitions 1

Exported 1

Callable 1

Call edges 0

leaf flow 1

Findings no anomalies

the folder's walk 18 steps

### Files

[base.timer.ts](#file-build-scripts-core-timers-base-timer-ts)

- Subject: base
- Concern: timer
- Layer: runtime
- 5 lines of code
- 1 definitions
- 0 call edges

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [timers](#folder-build-scripts-core-timers)

## base.timer.ts

- Subject: base
- Concern: timer
- Layer: runtime

### Stats

Files 1

Lines of code 5

Blank lines 0

Bytes 149

Definitions 1

Exported 1

Callable 1

Call edges 0

leaf flow 1

Findings no anomalies

wait:1
**leaf** · `in 4` · `out 0`
calls: none
called by: [pollForPort](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-adapters-browser-adapter-ts), [awaitRelease](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-adapters-server-adapter-ts), [awaitReady](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-diagram-coordinator-ts), [stopped](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-factories-browser-factory-ts)

the file's walk 18 steps

### Syntax kinds

identifier 8

formal_parameters 2

required_parameter 2

type_annotation 2

predefined_type 2

statement_block 2

arguments 2

program 1

### Once only

program 1

export_statement 1

lexical_declaration 1

variable_declarator 1

function_expression 1

generic_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.05f309ce640fad54f686b85b04881990f7b8234c91eb552cc6ed04f2dfa95b87.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core)

## validators

A **concern** on the **processing** layer holding **16** files, **1386** lines of code, **310** definitions and **119** call edges.

### Stats

Files 16

Lines of code 1386

Blank lines 131

Bytes 58141

Definitions 310

Exported 94

Callable 104

Call edges 119

isolated flow 231

relay flow 38

leaf flow 25

entry flow 16

Findings no anomalies

the folder's walk 5935 steps

### Files

[asset.validator.ts](#file-build-scripts-core-validators-asset-validator-ts)

- Subject: asset
- Concern: validator
- Layer: processing
- 84 lines of code
- 24 definitions
- 3 call edges

[build.validator.ts](#file-build-scripts-core-validators-build-validator-ts)

- Subject: build
- Concern: validator
- Layer: processing
- 12 lines of code
- 3 definitions
- 4 call edges

[catalog.grammar.validator.ts](#file-build-scripts-core-validators-catalog-grammar-validator-ts)

- Subject: catalog
- Concern: validator
- Variant: grammar
- Layer: processing
- 70 lines of code
- 19 definitions
- 9 call edges

[catalog.kind.validator.ts](#file-build-scripts-core-validators-catalog-kind-validator-ts)

- Subject: catalog
- Concern: validator
- Variant: kind
- Layer: processing
- 68 lines of code
- 19 definitions
- 2 call edges

[catalog.location.validator.ts](#file-build-scripts-core-validators-catalog-location-validator-ts)

- Subject: catalog
- Concern: validator
- Variant: location
- Layer: processing
- 29 lines of code
- 6 definitions
- 2 call edges

[catalog.validator.ts](#file-build-scripts-core-validators-catalog-validator-ts)

- Subject: catalog
- Concern: validator
- Layer: processing
- 162 lines of code
- 35 definitions
- 24 call edges

[catalog.walk.validator.ts](#file-build-scripts-core-validators-catalog-walk-validator-ts)

- Subject: catalog
- Concern: validator
- Variant: walk
- Layer: processing
- 42 lines of code
- 12 definitions
- 2 call edges

[definition.validator.ts](#file-build-scripts-core-validators-definition-validator-ts)

- Subject: definition
- Concern: validator
- Layer: processing
- 93 lines of code
- 30 definitions
- 0 call edges

[element.validator.ts](#file-build-scripts-core-validators-element-validator-ts)

- Subject: element
- Concern: validator
- Layer: processing
- 39 lines of code
- 8 definitions
- 5 call edges

[figure.validator.ts](#file-build-scripts-core-validators-figure-validator-ts)

- Subject: figure
- Concern: validator
- Layer: processing
- 27 lines of code
- 8 definitions
- 3 call edges

[graph.validator.ts](#file-build-scripts-core-validators-graph-validator-ts)

- Subject: graph
- Concern: validator
- Layer: processing
- 168 lines of code
- 32 definitions
- 12 call edges

[link.validator.ts](#file-build-scripts-core-validators-link-validator-ts)

- Subject: link
- Concern: validator
- Layer: processing
- 174 lines of code
- 30 definitions
- 12 call edges

[payload.validator.ts](#file-build-scripts-core-validators-payload-validator-ts)

- Subject: payload
- Concern: validator
- Layer: processing
- 101 lines of code
- 19 definitions
- 6 call edges

[schema.validator.ts](#file-build-scripts-core-validators-schema-validator-ts)

- Subject: schema
- Concern: validator
- Layer: processing
- 78 lines of code
- 20 definitions
- 5 call edges

[site.validator.ts](#file-build-scripts-core-validators-site-validator-ts)

- Subject: site
- Concern: validator
- Layer: processing
- 194 lines of code
- 37 definitions
- 20 call edges

[source.page.validator.ts](#file-build-scripts-core-validators-source-page-validator-ts)

- Subject: source
- Concern: validator
- Variant: page
- Layer: processing
- 45 lines of code
- 8 definitions
- 10 call edges

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [validators](#folder-build-scripts-core-validators)

## asset.validator.ts

- Subject: asset
- Concern: validator
- Layer: processing

### Stats

Files 1

Lines of code 84

Blank lines 6

Bytes 3854

Definitions 24

Exported 6

Callable 5

Call edges 3

isolated flow 21

leaf flow 2

relay flow 1

Findings no anomalies

checkDiagrams:37
**relay** · `in 1` · `out 3`
calls: [missingVector](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-asset-strings-ts), [buildOutput](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-loaders-build-loader-ts), [diagramSourcesIn](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-asset-validator-ts)
called by: [checkRoute](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-validation-coordinator-ts)

diagramSourcesIn:25
**leaf** · `in 1` · `out 0`
calls: none
called by: [checkDiagrams](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-asset-validator-ts)

checkAssets:74
**leaf** · `in 1` · `out 0`
calls: none
called by: [checkRoute](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-validation-coordinator-ts)

DIAGRAM_KIND:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

KIND_KEY:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TEXT_KEY:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WALK_KIND:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WALK_KEY:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WALK_VECTOR_KEY:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WALK_CELLS_KEY:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SOURCE_KIND:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MARKDOWN_KIND:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SOURCE_KEY:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SURFACE_KIND:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FIGURE_KEY:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

text:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

assetNamesIn:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

walkRefsIn:59
**isolated** · `in 0` · `out 0`
calls: none
called by: none

walk:66
**isolated** · `in 0` · `out 0`
calls: none
called by: none

own:67
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parsed:75
**isolated** · `in 0` · `out 0`
calls: none
called by: none

walks:76
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sources:79
**isolated** · `in 0` · `out 0`
calls: none
called by: none

recordings:85
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 414 steps

### Syntax kinds

identifier 187

call_expression 58

arguments 58

property_identifier 35

member_expression 31

lexical_declaration 27

variable_declarator 27

string 25

### Once only

program 1

readonly_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.b43e4cc2c5dec86991f544e46159287116fc769d51e597302739508517560530.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [validators](#folder-build-scripts-core-validators)

## build.validator.ts

- Subject: build
- Concern: validator
- Layer: processing

### Stats

Files 1

Lines of code 12

Blank lines 2

Bytes 751

Definitions 3

Exported 3

Callable 2

Call edges 4

entry flow 1

isolated flow 1

relay flow 1

Findings no anomalies

checkFile:11
**relay** · `in 10` · `out 1`
calls: [check](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reference-converter-ts)
called by: [checkRoute](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-validation-coordinator-ts), [fullTextFindings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-validation-coordinator-ts), [fullTextFindings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-validation-coordinator-ts), [missingPageFindings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-validation-coordinator-ts), [validateDiscovery](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-validation-coordinator-ts), [validateDiscovery](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-validation-coordinator-ts), [validateDiscovery](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-validation-coordinator-ts), [validateDiscovery](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-validation-coordinator-ts), [sourcePageFinding](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-source-page-validator-ts), [sourcePageFindings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-source-page-validator-ts)

isServedUrl:7
**entry** · `in 0` · `out 3`
calls: [readOrNull](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-loaders-build-loader-ts), [fileOfAddress](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts), [localAddress](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts)
called by: none

text:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 61 steps

### Syntax kinds

identifier 28

import_specifier 6

type_annotation 6

call_expression 6

arguments 6

import_statement 5

import_clause 5

named_imports 5

### Once only

program 1

member_expression 1

function_type 1

ternary_expression 1

array 1

object 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.942061cd264855bb4bc5bec34de52dc9d4187629266b7ec7b5b173ee2554cdb2.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [validators](#folder-build-scripts-core-validators)

## catalog.grammar.validator.ts

- Subject: catalog
- Concern: validator
- Variant: grammar
- Layer: processing

### Stats

Files 1

Lines of code 70

Blank lines 8

Bytes 3575

Definitions 19

Exported 12

Callable 7

Call edges 9

isolated flow 13

relay flow 4

entry flow 1

leaf flow 1

Findings no anomalies

addressOf:33
**leaf** · `in 2` · `out 0`
calls: none
called by: [kindFindings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-catalog-grammar-validator-ts), [kindFindings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-catalog-grammar-validator-ts)

literalFindings:75
**relay** · `in 1` · `out 2`
calls: [driftedLiteral](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-catalog-strings-ts), [markdownMissing](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-catalog-strings-ts)
called by: [validateDiscovery](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-validation-coordinator-ts)

markdownFormFindings:27
**relay** · `in 1` · `out 1`
calls: [noMarkdownForm](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-catalog-strings-ts)
called by: [validateDiscovery](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-validation-coordinator-ts)

grammarFindings:51
**relay** · `in 1` · `out 1`
calls: [unexampledRow](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-catalog-strings-ts)
called by: [validateDiscovery](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-validation-coordinator-ts)

slugFindings:65
**relay** · `in 1` · `out 1`
calls: [unslugged](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-catalog-strings-ts)
called by: [validateDiscovery](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-validation-coordinator-ts)

kindFindings:37
**entry** · `in 0` · `out 4`
calls: [unmatchedAddress](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-catalog-strings-ts), [kindOrNull](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-catalog-grammar-converter-ts), [addressOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-catalog-grammar-validator-ts), [addressOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-catalog-grammar-validator-ts)
called by: none

JSON_EXTENSION:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PLACEHOLDER:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SLASH:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SLUG_FOLDER:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TEXT_KIND:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

catalogFiles:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

files:42
**isolated** · `in 0` · `out 0`
calls: none
called by: none

jsonFiles:52
**isolated** · `in 0` · `out 0`
calls: none
called by: none

addresses:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

unexampled:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parsed:69
**isolated** · `in 0` · `out 0`
calls: none
called by: none

slugs:70
**isolated** · `in 0` · `out 0`
calls: none
called by: none

text:76
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 386 steps

### Syntax kinds

identifier 158

property_identifier 54

call_expression 46

arguments 46

member_expression 45

import_specifier 24

string 22

string_fragment 22

### Once only

program 1

template_string 1

generic_type 1

type_arguments 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.73c0b6cce727f093558f8f86cca079b8268646fcb638ba461e65bd519444c522.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [validators](#folder-build-scripts-core-validators)

## catalog.kind.validator.ts

- Subject: catalog
- Concern: validator
- Variant: kind
- Layer: processing

### Stats

Files 1

Lines of code 68

Blank lines 6

Bytes 2941

Definitions 19

Exported 9

Callable 7

Call edges 2

isolated flow 15

leaf flow 2

entry flow 1

relay flow 1

Findings no anomalies

findingsOf:58
**relay** · `in 1` · `out 1`
calls: [shapeFindings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-catalog-kind-validator-ts)
called by: [reportCheck](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-graph-validator-ts)

shapeFindings:33
**leaf** · `in 1` · `out 0`
calls: none
called by: [findingsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-catalog-kind-validator-ts)

schemaFindings:39
**leaf** · `in 1` · `out 0`
calls: none
called by: [validateDiscovery](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-validation-coordinator-ts)

schemaOf:24
**entry** · `in 0` · `out 1`
calls: [isObjectValue](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-schema-converter-ts)
called by: none

JSON_EXTENSION:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SLASH:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ROOT_PATH:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

jsonAt:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

addressOf:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

file:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parsed:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

shape:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

schemas:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

schemaFor:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

schema:52
**isolated** · `in 0` · `out 0`
calls: none
called by: none

found:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

kind:59
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ found, schema }:66
**isolated** · `in 0` · `out 0`
calls: none
called by: none

defects:67
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 283 steps

### Syntax kinds

identifier 123

arguments 29

call_expression 28

type_annotation 22

lexical_declaration 20

variable_declarator 20

property_identifier 18

predefined_type 16

### Once only

program 1

number 1

export_statement 1

readonly_type 1

new_expression 1

object_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.f1649828b99cad207ed4dbb5e19dd79d146c387979eeaa91bc59632d20cf8b98.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [validators](#folder-build-scripts-core-validators)

## catalog.location.validator.ts

- Subject: catalog
- Concern: validator
- Variant: location
- Layer: processing

### Stats

Files 1

Lines of code 29

Blank lines 1

Bytes 1484

Definitions 6

Exported 6

Callable 1

Call edges 2

isolated flow 5

relay flow 1

Findings no anomalies

sitemapFindings:10
**relay** · `in 1` · `out 2`
calls: [strayInSitemap](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-catalog-strings-ts), [unlistedInSitemap](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-catalog-strings-ts)
called by: [catalogFindings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-catalog-validator-ts)

file:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parts:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

locations:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

listed:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

leaves:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 146 steps

### Syntax kinds

identifier 61

arguments 21

call_expression 19

property_identifier 14

import_specifier 11

required_parameter 11

member_expression 11

string 9

### Once only

program 1

export_statement 1

function_expression 1

readonly_type 1

generic_type 1

type_arguments 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.b41020c47b6f898ea1b8a734cfe9fb9e6c94c65e65ec38ca7b9419da95c60b67.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [validators](#folder-build-scripts-core-validators)

## catalog.validator.ts

- Subject: catalog
- Concern: validator
- Layer: processing

### Stats

Files 1

Lines of code 162

Blank lines 14

Bytes 6949

Definitions 35

Exported 11

Callable 12

Call edges 24

isolated flow 24

relay flow 6

entry flow 3

leaf flow 2

Findings no anomalies

textAt:43
**leaf** · `in 10` · `out 0`
calls: none
called by: [pageIdOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-adapters-browser-adapter-ts), [protocolError](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-adapters-browser-adapter-ts), [argText](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-browser-converter-ts), [consoleRecord](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-browser-converter-ts), [consoleRecord](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-browser-converter-ts), [exceptionRecord](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-browser-converter-ts), [exceptionRecord](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-browser-converter-ts), [exceptionRecord](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-browser-converter-ts), [jsonAt](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-catalog-validator-ts), [linkedStrings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-catalog-validator-ts)

jsonAt:47
**relay** · `in 2` · `out 1`
calls: [textAt](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-catalog-validator-ts)
called by: [linkedStrings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-catalog-validator-ts), [textsNamedIn](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-catalog-validator-ts)

linkedStrings:85
**relay** · `in 1` · `out 5`
calls: [fileOfAddress](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts), [movedIndex](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts), [columnValues](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-selectors-catalog-selector-ts), [jsonAt](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-catalog-validator-ts), [textAt](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-catalog-validator-ts)
called by: [danglingIn](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-catalog-validator-ts)

catalogFindings:138
**relay** · `in 1` · `out 5`
calls: [sitemapFindings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-catalog-location-validator-ts), [budgetFindings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-catalog-validator-ts), [danglingIn](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-catalog-validator-ts), [rowFindings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-catalog-validator-ts), [walkFindings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-catalog-walk-validator-ts)
called by: [validateDiscovery](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-validation-coordinator-ts)

rowFindings:61
**relay** · `in 1` · `out 4`
calls: [missingLeaf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-catalog-strings-ts), [missingMarkdownLeaf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-catalog-strings-ts), [staleLeaf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-catalog-strings-ts), [digestOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-asset-resolver-ts)
called by: [catalogFindings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-catalog-validator-ts)

danglingIn:92
**relay** · `in 1` · `out 2`
calls: [unservedAddress](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-catalog-strings-ts), [linkedStrings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-catalog-validator-ts)
called by: [catalogFindings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-catalog-validator-ts)

budgetFindings:131
**relay** · `in 1` · `out 1`
calls: [overBudget](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-catalog-strings-ts)
called by: [catalogFindings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-catalog-validator-ts)

isSourceText:118
**leaf** · `in 1` · `out 0`
calls: none
called by: [isCatalogFile](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-catalog-validator-ts)

targetFile:51
**entry** · `in 0` · `out 2`
calls: [isFileRoute](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-predicates-route-predicate-ts), [fileOfAddress](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts)
called by: none

isCatalogFile:110
**entry** · `in 0` · `out 2`
calls: [isFileRoute](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-predicates-route-predicate-ts), [isSourceText](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-catalog-validator-ts)
called by: none

textsNamedIn:122
**entry** · `in 0` · `out 2`
calls: [fileOfAddress](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts), [jsonAt](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-catalog-validator-ts)
called by: none

FRAGMENT:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SLASH:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

JSON_EXTENSION:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RESOLVE_FOLDERS:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

file:67
**isolated** · `in 0` · `out 0`
calls: none
called by: none

text:71
**isolated** · `in 0` · `out 0`
calls: none
called by: none

findings:72
**isolated** · `in 0` · `out 0`
calls: none
called by: none

markdown:76
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MOVED_TARGET_COLUMN:83
**isolated** · `in 0` · `out 0`
calls: none
called by: none

target:101
**isolated** · `in 0` · `out 0`
calls: none
called by: none

markdownTwin:106
**isolated** · `in 0` · `out 0`
calls: none
called by: none

payload:114
**isolated** · `in 0` · `out 0`
calls: none
called by: none

local:125
**isolated** · `in 0` · `out 0`
calls: none
called by: none

bytes:133
**isolated** · `in 0` · `out 0`
calls: none
called by: none

present:143
**isolated** · `in 0` · `out 0`
calls: none
called by: none

idsFile:144
**isolated** · `in 0` · `out 0`
calls: none
called by: none

shardFiles:148
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rows:149
**isolated** · `in 0` · `out 0`
calls: none
called by: none

heads:150
**isolated** · `in 0` · `out 0`
calls: none
called by: none

listed:151
**isolated** · `in 0` · `out 0`
calls: none
called by: none

catalog:162
**isolated** · `in 0` · `out 0`
calls: none
called by: none

orphans:163
**isolated** · `in 0` · `out 0`
calls: none
called by: none

jsonLeaves:166
**isolated** · `in 0` · `out 0`
calls: none
called by: none

markdownLeaves:167
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 786 steps

### Syntax kinds

identifier 359

arguments 112

call_expression 110

property_identifier 81

member_expression 72

required_parameter 47

type_annotation 39

import_specifier 35

### Once only

program 1

union_type 1

literal_type 1

false 1

export_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.7075a726fc803f0e5a97dc68329add49235917ab871198fd7f4c22791d811ff3.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [validators](#folder-build-scripts-core-validators)

## catalog.walk.validator.ts

- Subject: catalog
- Concern: validator
- Variant: walk
- Layer: processing

### Stats

Files 1

Lines of code 42

Blank lines 5

Bytes 1854

Definitions 12

Exported 2

Callable 4

Call edges 2

isolated flow 9

leaf flow 2

relay flow 1

Findings no anomalies

walkFindings:36
**relay** · `in 1` · `out 2`
calls: [jsonAt](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-catalog-walk-validator-ts), [relationNamesIn](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-catalog-walk-validator-ts)
called by: [catalogFindings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-catalog-validator-ts)

jsonAt:11
**leaf** · `in 1` · `out 0`
calls: none
called by: [walkFindings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-catalog-walk-validator-ts)

relationNamesIn:15
**leaf** · `in 1` · `out 0`
calls: none
called by: [walkFindings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-catalog-walk-validator-ts)

RELATIONS_KEY:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RELATION_KEY:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

groups:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

name:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

declaredRelations:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

queryFile:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

contract:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

listed:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

declared:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 190 steps

### Syntax kinds

identifier 83

arguments 24

call_expression 22

type_annotation 14

required_parameter 13

predefined_type 13

lexical_declaration 12

variable_declarator 12

### Once only

program 1

if_statement 1

null 1

export_statement 1

spread_element 1

object 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.61ce0e113255b0f872de13f0c9e38950929034b76c6459222391ce101e1bfe3a.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [validators](#folder-build-scripts-core-validators)

## definition.validator.ts

- Subject: definition
- Concern: validator
- Layer: processing

### Stats

Files 1

Lines of code 93

Blank lines 8

Bytes 3775

Definitions 30

Exported 4

Callable 6

Call edges 0

isolated flow 29

leaf flow 1

Findings no anomalies

citationFindings:90
**leaf** · `in 1` · `out 0`
calls: none
called by: [validateDiscovery](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-validation-coordinator-ts)

KIND_KEY:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DEFINITION_KIND:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DEFINITION_NAME_KEY:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DEFINITION_FILE_KEY:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DEFINITION_LINE_KEY:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DEFINITION_TITLE_KEY:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FRAGMENT_MARK:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FRAGMENT_ENDS:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Citation:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

citationsIn:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

name:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

file:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

line:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

title:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

own:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fragmentEnd:48
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fragmentsIn:56
**isolated** · `in 0` · `out 0`
calls: none
called by: none

at:58
**isolated** · `in 0` · `out 0`
calls: none
called by: none

end:60
**isolated** · `in 0` · `out 0`
calls: none
called by: none

stringsIn:67
**isolated** · `in 0` · `out 0`
calls: none
called by: none

checkCitations:77
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parsed:78
**isolated** · `in 0` · `out 0`
calls: none
called by: none

loader:79
**isolated** · `in 0` · `out 0`
calls: none
called by: none

anchors:80
**isolated** · `in 0` · `out 0`
calls: none
called by: none

panels:81
**isolated** · `in 0` · `out 0`
calls: none
called by: none

links:84
**isolated** · `in 0` · `out 0`
calls: none
called by: none

found:93
**isolated** · `in 0` · `out 0`
calls: none
called by: none

json:95
**isolated** · `in 0` · `out 0`
calls: none
called by: none

raw:96
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 365 steps

### Syntax kinds

identifier 156

property_identifier 41

arguments 38

call_expression 37

member_expression 32

lexical_declaration 31

variable_declarator 31

string 26

### Once only

program 1

as_expression 1

new_expression 1

escape_sequence 1

interface_declaration 1

interface_body 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.5ef7b969e4812973ca59307be1dc25f1b858ff5771cf234aa3b3290e30e4fcd4.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [validators](#folder-build-scripts-core-validators)

## element.validator.ts

- Subject: element
- Concern: validator
- Layer: processing

### Stats

Files 1

Lines of code 39

Blank lines 5

Bytes 1784

Definitions 8

Exported 1

Callable 4

Call edges 5

isolated flow 5

entry flow 1

leaf flow 1

relay flow 1

Findings no anomalies

findingOf:26
**relay** · `in 1` · `out 3`
calls: [genericLink](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-element-strings-ts), [namelessLink](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-element-strings-ts), [accessibleName](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-element-validator-ts)
called by: [checkLinkNames](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-element-validator-ts)

accessibleName:16
**leaf** · `in 1` · `out 0`
calls: none
called by: [findingOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-element-validator-ts)

checkLinkNames:38
**entry** · `in 0` · `out 2`
calls: [readDocument](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-adapters-document-adapter-ts), [findingOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-element-validator-ts)
called by: none

SPACE:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

imageNames:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

candidates:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

href:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

text:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 180 steps

### Syntax kinds

identifier 69

call_expression 23

property_identifier 23

arguments 23

member_expression 21

string 13

required_parameter 13

formal_parameters 11

### Once only

program 1

optional_chain 1

union_type 1

literal_type 1

export_statement 1

array_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.cc194ef3aa5d5ecac6f4b8732de2cf1707d1222036a98d90bd1dd0ed01ea171c.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [validators](#folder-build-scripts-core-validators)

## figure.validator.ts

- Subject: figure
- Concern: validator
- Layer: processing

### Stats

Files 1

Lines of code 27

Blank lines 6

Bytes 1110

Definitions 8

Exported 1

Callable 3

Call edges 3

isolated flow 5

leaf flow 2

relay flow 1

Findings no anomalies

assertFiguresFilled:27
**relay** · `in 1` · `out 3`
calls: [emptyFigure](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-page-strings-ts), [bodyText](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-figure-validator-ts), [captionText](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-figure-validator-ts)
called by: [exporter](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-loaders-site-loader-ts)

bodyText:9
**leaf** · `in 1` · `out 0`
calls: none
called by: [assertFiguresFilled](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-figure-validator-ts)

captionText:17
**leaf** · `in 1` · `out 0`
calls: none
called by: [assertFiguresFilled](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-figure-validator-ts)

FIGURE_SELECTOR:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CAPTION_SELECTOR:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CAPTION_TAG:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

caption:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parts:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 121 steps

### Syntax kinds

identifier 43

member_expression 20

property_identifier 20

arguments 16

call_expression 15

required_parameter 9

lexical_declaration 8

variable_declarator 8

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

ternary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.1aea435ed9ef375ac124feb24d5a520c0c63ff8e82b6b6a5e097692547660a30.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [validators](#folder-build-scripts-core-validators)

## graph.validator.ts

- Subject: graph
- Concern: validator
- Layer: processing

### Stats

Files 1

Lines of code 168

Blank lines 18

Bytes 7086

Definitions 32

Exported 2

Callable 13

Call edges 12

isolated flow 24

entry flow 4

leaf flow 2

relay flow 2

Findings no anomalies

isNode:74
**leaf** · `in 2` · `out 0`
calls: none
called by: [isDuplicate](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-graph-validator-ts), [isDuplicate](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-graph-validator-ts)

absenceFindings:128
**relay** · `in 1` · `out 2`
calls: [undeclaredAbsence](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-graph-strings-ts), [countsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-graph-validator-ts)
called by: [populationFindings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-graph-validator-ts)

graphFindings:180
**relay** · `in 1` · `out 1`
calls: [check](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-reference-converter-ts)
called by: [validateDiscovery](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-validation-coordinator-ts)

countsOf:124
**leaf** · `in 1` · `out 0`
calls: none
called by: [absenceFindings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-graph-validator-ts)

reportCheck:89
**entry** · `in 0` · `out 3`
calls: [malformedReportEntries](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-graph-strings-ts), [missingReportList](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-graph-strings-ts), [findingsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-catalog-kind-validator-ts)
called by: none

populationFindings:142
**entry** · `in 0` · `out 3`
calls: [emptyPopulation](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-graph-strings-ts), [unbalancedPopulation](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-graph-strings-ts), [absenceFindings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-graph-validator-ts)
called by: none

isDuplicate:83
**entry** · `in 0` · `out 2`
calls: [isNode](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-graph-validator-ts), [isNode](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-graph-validator-ts)
called by: none

duplicateNumbers:109
**entry** · `in 0` · `out 1`
calls: [sharedNumber](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-graph-strings-ts)
called by: none

ABSENT_MARK:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PART_SEPARATOR:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Numbered:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Duplicate:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

isText:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

isEdge:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

isUndeclared:52
**isolated** · `in 0` · `out 0`
calls: none
called by: none

isPopulation:56
**isolated** · `in 0` · `out 0`
calls: none
called by: none

isTarget:65
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ReportCheck:87
**isolated** · `in 0` · `out 0`
calls: none
called by: none

key:94
**isolated** · `in 0` · `out 0`
calls: none
called by: none

list:96
**isolated** · `in 0` · `out 0`
calls: none
called by: none

kept:100
**isolated** · `in 0` · `out 0`
calls: none
called by: none

dropped:101
**isolated** · `in 0` · `out 0`
calls: none
called by: none

first:110
**isolated** · `in 0` · `out 0`
calls: none
called by: none

findings:111
**isolated** · `in 0` · `out 0`
calls: none
called by: none

numbered:112
**isolated** · `in 0` · `out 0`
calls: none
called by: none

held:114
**isolated** · `in 0` · `out 0`
calls: none
called by: none

noun:129
**isolated** · `in 0` · `out 0`
calls: none
called by: none

declared:133
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[state = "", layer = "", kind = ""]: 135

**isolated** · `in 0` · `out 0`
calls: none
called by: none

sum:143
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REPORT_CHECKS:153
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parsed:184
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 702 steps

### Syntax kinds

identifier 310

property_identifier 87

arguments 67

call_expression 66

string 56

member_expression 55

string_fragment 53

required_parameter 49

### Once only

program 1

type_alias_declaration 1

type_parameters 1

type_parameter 1

new_expression 1

intersection_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.7cf38271b461c684797433c7e9f231fc80bfb645b3e1af06006dafc5a4c82685.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [validators](#folder-build-scripts-core-validators)

## link.validator.ts

- Subject: link
- Concern: validator
- Layer: processing

### Stats

Files 1

Lines of code 174

Blank lines 19

Bytes 6900

Definitions 30

Exported 5

Callable 12

Call edges 12

isolated flow 19

relay flow 6

leaf flow 3

entry flow 2

Findings no anomalies

relationsIn:108
**relay** · `in 2` · `out 1`
calls: [edgesIn](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-link-validator-ts)
called by: [groupOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-link-validator-ts), [recordFindings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-link-validator-ts)

lookbackFindings:182
**relay** · `in 1` · `out 3`
calls: [groundingFindings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-link-validator-ts), [recordFindings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-link-validator-ts), [reverseFindings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-link-validator-ts)
called by: [validateDiscovery](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-validation-coordinator-ts)

recordFindings:143
**relay** · `in 1` · `out 2`
calls: [missingReverse](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-link-strings-ts), [relationsIn](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-link-validator-ts)
called by: [lookbackFindings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-link-validator-ts)

closureFindings:69
**relay** · `in 1` · `out 1`
calls: [unresolvedLink](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-link-strings-ts)
called by: [validateDiscovery](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-validation-coordinator-ts)

groupOf:119
**relay** · `in 1` · `out 1`
calls: [relationsIn](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-link-validator-ts)
called by: [reverseFindings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-link-validator-ts)

reverseFindings:125
**relay** · `in 1` · `out 1`
calls: [groupOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-link-validator-ts)
called by: [lookbackFindings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-link-validator-ts)

isNullableText:56
**leaf** · `in 1` · `out 0`
calls: none
called by: [isUnresolved](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-link-validator-ts)

edgesIn:78
**leaf** · `in 1` · `out 0`
calls: none
called by: [relationsIn](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-link-validator-ts)

groundingFindings:166
**leaf** · `in 1` · `out 0`
calls: none
called by: [lookbackFindings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-link-validator-ts)

targetOf:104
**entry** · `in 0` · `out 2`
calls: [fileOfAddress](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts), [localAddress](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-resolvers-catalog-resolver-ts)
called by: none

isUnresolved:60
**entry** · `in 0` · `out 1`
calls: [isNullableText](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-link-validator-ts)
called by: none

JSON_EXTENSION:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Edge:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Reverse:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REVERSES:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

message:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LEAF_PAIRED:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HeldRelation:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Leaves:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rows:74
**isolated** · `in 0` · `out 0`
calls: none
called by: none

leavesOf:89
**isolated** · `in 0` · `out 0`
calls: none
called by: none

folder:90
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parsed:98
**isolated** · `in 0` · `out 0`
calls: none
called by: none

target:153
**isolated** · `in 0` · `out 0`
calls: none
called by: none

back:157
**isolated** · `in 0` · `out 0`
calls: none
called by: none

label:160
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ref:171
**isolated** · `in 0` · `out 0`
calls: none
called by: none

grounded:172
**isolated** · `in 0` · `out 0`
calls: none
called by: none

named:176
**isolated** · `in 0` · `out 0`
calls: none
called by: none

leaves:187
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 671 steps

### Syntax kinds

identifier 277

property_identifier 87

arguments 73

call_expression 69

member_expression 66

type_annotation 48

required_parameter 45

string 43

### Once only

program 1

function_type 1

throw_statement 1

type_alias_declaration 1

type_predicate_annotation 1

type_predicate 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.8b1fe466f2c5ca4522fd38773bc5b39a8af43b85ee597fdb0e56b14b28215781.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [validators](#folder-build-scripts-core-validators)

## payload.validator.ts

- Subject: payload
- Concern: validator
- Layer: processing

### Stats

Files 1

Lines of code 101

Blank lines 8

Bytes 3405

Definitions 19

Exported 8

Callable 6

Call edges 6

isolated flow 16

relay flow 2

entry flow 1

Findings no anomalies

checkPayload:72
**relay** · `in 1` · `out 3`
calls: [wrongPayloadId](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-payload-strings-ts), [wrongPayloadTab](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-payload-strings-ts), [checkPayloadContent](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-payload-validator-ts)
called by: [checkRoute](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-validation-coordinator-ts)

checkPayloadContent:64
**relay** · `in 1` · `out 1`
calls: [inlineTag](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-payload-strings-ts)
called by: [checkPayload](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-payload-validator-ts)

checkMarkdown:92
**entry** · `in 0` · `out 2`
calls: [unanchoredAlternate](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-payload-strings-ts), [untitledAlternate](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-payload-strings-ts)
called by: none

INLINE_TAG_OPEN:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

INLINE_TAG_STOPS:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

INLINE_TAGS:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MIN_MARKDOWN_LINES:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Payload:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tagAt:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

end:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

inlineMarkupIn:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

open:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tag:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

found:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parsePayload:56
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parsed:57
**isolated** · `in 0` · `out 0`
calls: none
called by: none

markup:68
**isolated** · `in 0` · `out 0`
calls: none
called by: none

payload:78
**isolated** · `in 0` · `out 0`
calls: none
called by: none

findings:98
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 322 steps

### Syntax kinds

identifier 137

property_identifier 38

arguments 33

call_expression 31

type_annotation 26

member_expression 24

string 23

string_fragment 23

### Once only

program 1

interface_declaration 1

interface_body 1

augmented_assignment_expression 1

assignment_expression 1

for_in_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.e38fb69d093a78309417838c5384d875a183319e74396d5815de7c8cd94f8b94.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [validators](#folder-build-scripts-core-validators)

## schema.validator.ts

- Subject: schema
- Concern: validator
- Layer: processing

### Stats

Files 1

Lines of code 78

Blank lines 6

Bytes 3189

Definitions 20

Exported 6

Callable 5

Call edges 5

isolated flow 16

leaf flow 3

entry flow 1

Findings no anomalies

admits:25
**leaf** · `in 2` · `out 0`
calls: none
called by: [readWhile](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-markup-converter-ts), [instanceDefects](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-schema-validator-ts)

typesOf:18
**leaf** · `in 1` · `out 0`
calls: none
called by: [instanceDefects](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-schema-validator-ts)

objectDefects:51
**leaf** · `in 1` · `out 0`
calls: none
called by: [instanceDefects](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-schema-validator-ts)

instanceDefects:67
**entry** · `in 0` · `out 5`
calls: [schemaTypeDefect](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-catalog-strings-ts), [isObjectValue](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-converters-schema-converter-ts), [admits](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-schema-validator-ts), [objectDefects](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-schema-validator-ts), [typesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-schema-validator-ts)
called by: none

OBJECT_TYPE:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ARRAY_TYPE:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NUMBER_TYPE:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

INTEGER_TYPE:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PATH_SEPARATOR:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ITEM_MARK:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

OBJECT_KEYS:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

types:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

schemaShapeDefects:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

own:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

nested:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

missing:56
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fields:57
**isolated** · `in 0` · `out 0`
calls: none
called by: none

declared:58
**isolated** · `in 0` · `out 0`
calls: none
called by: none

type:72
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ items }:80
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 314 steps

### Syntax kinds

identifier 151

call_expression 30

arguments 30

binary_expression 29

member_expression 28

property_identifier 28

lexical_declaration 20

variable_declarator 20

### Once only

program 1

as_expression 1

number 1

object 1

generic_type 1

type_arguments 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.32d3b9326c2dfafe89f058dadfadaf43e2349006c86a99b2cc3d5b4f769db53f.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [validators](#folder-build-scripts-core-validators)

## site.validator.ts

- Subject: site
- Concern: validator
- Layer: processing

### Stats

Files 1

Lines of code 194

Blank lines 16

Bytes 7550

Definitions 37

Exported 15

Callable 15

Call edges 20

isolated flow 23

relay flow 9

leaf flow 4

entry flow 1

Findings no anomalies

checkText:183
**relay** · `in 5` · `out 1`
calls: [missingText](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-site-strings-ts)
called by: [fullTextFindings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-validation-coordinator-ts), [fullTextFindings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-validation-coordinator-ts), [validateDiscovery](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-validation-coordinator-ts), [validateDiscovery](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-validation-coordinator-ts), [validateDiscovery](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-validation-coordinator-ts)

checkSitemap:170
**relay** · `in 2` · `out 2`
calls: [strayRoute](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-site-strings-ts), [unlistedRoute](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-site-strings-ts)
called by: [validateDiscovery](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-validation-coordinator-ts), [sourcePageFindings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-source-page-validator-ts)

checkIndexable:128
**leaf** · `in 2` · `out 0`
calls: none
called by: [missingPageFindings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-validation-coordinator-ts), [sourcePageFinding](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-source-page-validator-ts)

checkSchema:77
**relay** · `in 1` · `out 4`
calls: [missingWebPage](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-site-strings-ts), [foreignPropertiesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-site-validator-ts), [missingFieldsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-site-validator-ts), [typedEntitiesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-site-validator-ts)
called by: [sourcePageFinding](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-source-page-validator-ts)

checkEncodings:104
**relay** · `in 1` · `out 4`
calls: [unservedEncoding](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-site-strings-ts), [isServed](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-predicates-asset-predicate-ts), [contentUrlsOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-site-validator-ts), [entitiesOf](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-site-validator-ts)
called by: [sourcePageFinding](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-source-page-validator-ts)

foreignPropertiesOf:66
**relay** · `in 1` · `out 2`
calls: [unknownSchemaProperty](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-site-strings-ts), [unknownSchemaType](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-site-strings-ts)
called by: [checkSchema](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-site-validator-ts)

checkPage:140
**relay** · `in 1` · `out 2`
calls: [weakTitle](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-site-strings-ts), [wrongCanonical](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-site-strings-ts)
called by: [sourcePageFinding](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-source-page-validator-ts)

checkLinks:198
**relay** · `in 1` · `out 2`
calls: [unservedLink](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-site-strings-ts), [isPageLink](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-site-validator-ts)
called by: [sourcePageFinding](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-source-page-validator-ts)

missingFieldsOf:47
**relay** · `in 1` · `out 1`
calls: [missingSchemaField](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-site-strings-ts)
called by: [checkSchema](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-site-validator-ts)

isPageLink:194
**relay** · `in 1` · `out 1`
calls: [isFileRoute](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-predicates-route-predicate-ts)
called by: [checkLinks](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-site-validator-ts)

entitiesOf:36
**leaf** · `in 1` · `out 0`
calls: none
called by: [checkEncodings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-site-validator-ts)

typedEntitiesOf:55
**leaf** · `in 1` · `out 0`
calls: none
called by: [checkSchema](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-site-validator-ts)

contentUrlsOf:93
**leaf** · `in 1` · `out 0`
calls: none
called by: [checkEncodings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-site-validator-ts)

checkAlternates:114
**entry** · `in 0` · `out 1`
calls: [wrongAlternate](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-configuration-strings-site-strings-ts)
called by: none

NOINDEX:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GRAPH_KEY:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TYPE_KEY:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WEB_PAGE_TYPE:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ORGANIZATION_TYPE:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CONTENT_URL_KEY:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FRAGMENT:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

QUERY:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SLASH:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parsed:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fields:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

type:67
**isolated** · `in 0` · `out 0`
calls: none
called by: none

allowed:68
**isolated** · `in 0` · `out 0`
calls: none
called by: none

entities:78
**isolated** · `in 0` · `out 0`
calls: none
called by: none

own:100
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pairs:119
**isolated** · `in 0` · `out 0`
calls: none
called by: none

excluded:133
**isolated** · `in 0` · `out 0`
calls: none
called by: none

findings:146
**isolated** · `in 0` · `out 0`
calls: none
called by: none

listed:171
**isolated** · `in 0` · `out 0`
calls: none
called by: none

registered:172
**isolated** · `in 0` · `out 0`
calls: none
called by: none

routeOf:189
**isolated** · `in 0` · `out 0`
calls: none
called by: none

stops:190
**isolated** · `in 0` · `out 0`
calls: none
called by: none

route:206
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 824 steps

### Syntax kinds

identifier 338

property_identifier 106

arguments 92

call_expression 90

member_expression 90

required_parameter 57

type_annotation 54

lexical_declaration 40

### Once only

program 1

function_type 1

parenthesized_type 1

tuple_type 1

optional_chain 1

false 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.b2052c7ee8b22520b0175398bbc541ca168a4dfbe4a4a1977cb51649e870de7b.generated.txt)

[root](#folder-build-scripts) [core](#folder-build-scripts-core) [validators](#folder-build-scripts-core-validators)

## source.page.validator.ts

- Subject: source
- Concern: validator
- Variant: page
- Layer: processing

### Stats

Files 1

Lines of code 45

Blank lines 3

Bytes 1934

Definitions 8

Exported 3

Callable 2

Call edges 10

isolated flow 6

relay flow 2

Findings no anomalies

sourcePageFinding:20
**relay** · `in 1` · `out 6`
calls: [checkFile](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-build-validator-ts), [checkEncodings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-site-validator-ts), [checkIndexable](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-site-validator-ts), [checkLinks](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-site-validator-ts), [checkPage](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-site-validator-ts), [checkSchema](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-site-validator-ts)
called by: [sourcePageFindings](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-source-page-validator-ts)

sourcePageFindings:35
**relay** · `in 1` · `out 4`
calls: [readOrNull](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-loaders-build-loader-ts), [checkFile](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-build-validator-ts), [checkSitemap](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-site-validator-ts), [sourcePageFinding](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-validators-source-page-validator-ts)
called by: [validateDiscovery](29-Anatomy.Bane's-Lab-Build-Scripts#file-build-scripts-core-coordinators-validation-coordinator-ts)

SOURCE_SITEMAP_FILE:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

file:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

artifact:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

address:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

listed:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parts:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 170 steps

### Syntax kinds

identifier 86

call_expression 19

arguments 19

import_specifier 16

string 11

required_parameter 11

import_statement 9

import_clause 9

### Once only

program 1

number 1

true 1

export_statement 1

readonly_type 1

null 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.b4ba3f05fd4cfabeb85c443d8ab0fc10b2bf8bb3d53773132ca09662465fe125.generated.txt)

[root](#folder-build-scripts)

## runtime

A **container** holding **3** files, **32** lines of code, **4** definitions and **0** call edges.

### Stats

Files 3

Lines of code 32

Blank lines 6

Bytes 1546

Definitions 4

Exported 0

Callable 0

Call edges 0

isolated flow 4

Findings no anomalies

the folder's walk 108 steps

### Folders

[entrypoints](#folder-build-scripts-runtime-entrypoints)

A **concern** on the **runtime** layer holding **3** files, **32** lines of code, **4** definitions and **0** call edges.

[root](#folder-build-scripts) [runtime](#folder-build-scripts-runtime)

## entrypoints

A **concern** on the **runtime** layer holding **3** files, **32** lines of code, **4** definitions and **0** call edges.

### Stats

Files 3

Lines of code 32

Blank lines 6

Bytes 1546

Definitions 4

Exported 0

Callable 0

Call edges 0

isolated flow 4

Findings no anomalies

### Files

[server.entrypoint.ts](#file-build-scripts-runtime-entrypoints-server-entrypoint-ts)

- Subject: server
- Concern: entrypoint
- Layer: runtime
- 16 lines of code
- 2 definitions
- 0 call edges

[tree.entrypoint.ts](#file-build-scripts-runtime-entrypoints-tree-entrypoint-ts)

- Subject: tree
- Concern: entrypoint
- Layer: runtime
- 8 lines of code
- 1 definitions
- 0 call edges

[validation.entrypoint.ts](#file-build-scripts-runtime-entrypoints-validation-entrypoint-ts)

- Subject: validation
- Concern: entrypoint
- Layer: runtime
- 8 lines of code
- 1 definitions
- 0 call edges

[root](#folder-build-scripts) [runtime](#folder-build-scripts-runtime) [entrypoints](#folder-build-scripts-runtime-entrypoints)

## server.entrypoint.ts

- Subject: server
- Concern: entrypoint
- Layer: runtime

### Stats

Files 1

Lines of code 16

Blank lines 3

Bytes 633

Definitions 2

Exported 0

Callable 0

Call edges 0

isolated flow 2

Findings no anomalies

servers:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

supervisor:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 52 steps

### Syntax kinds

identifier 22

call_expression 10

arguments 10

string 8

string_fragment 8

member_expression 7

property_identifier 7

import_statement 6

### Once only

program 1

await_expression 1

required_parameter 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.92916c2f9aaf635daa13cf76e06936761e826d1d196948e8a054c47e0e32911d.generated.txt)

[root](#folder-build-scripts) [runtime](#folder-build-scripts-runtime) [entrypoints](#folder-build-scripts-runtime-entrypoints)

## tree.entrypoint.ts

- Subject: tree
- Concern: entrypoint
- Layer: runtime

### Stats

Files 1

Lines of code 8

Blank lines 1

Bytes 463

Definitions 1

Exported 0

Callable 0

Call edges 0

isolated flow 1

Findings no anomalies

declarations:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 27 steps

### Syntax kinds

identifier 13

string 6

string_fragment 6

import_statement 5

import_clause 5

call_expression 5

arguments 5

named_imports 4

### Once only

program 1

lexical_declaration 1

variable_declarator 1

await_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.daaf779f74c33da7c1c52f5ba2b99ac27a81348d1c713b31505ea5f1c5173397.generated.txt)

[root](#folder-build-scripts) [runtime](#folder-build-scripts-runtime) [entrypoints](#folder-build-scripts-runtime-entrypoints)

## validation.entrypoint.ts

- Subject: validation
- Concern: entrypoint
- Layer: runtime

### Stats

Files 1

Lines of code 8

Blank lines 2

Bytes 450

Definitions 1

Exported 0

Callable 0

Call edges 0

isolated flow 1

Findings no anomalies

findings:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 29 steps

### Syntax kinds

identifier 12

property_identifier 6

string 5

string_fragment 5

import_statement 4

import_clause 4

call_expression 4

arguments 4

### Once only

program 1

object 1

lexical_declaration 1

variable_declarator 1

await_expression 1

assignment_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.f007b28c7b38a49e19d91d73c4fbe51a91357ae6683202d6a56b8889a037b840.generated.txt)

[root](#folder-build-scripts)

## types

A **container** holding **31** files, **1255** lines of code, **216** definitions and **0** call edges.

### Stats

Files 31

Lines of code 1255

Blank lines 203

Bytes 43846

Definitions 216

Exported 216

Callable 0

Call edges 0

isolated flow 216

Findings no anomalies

the folder's walk 2336 steps

### Files

[anatomy.types.ts](#file-build-scripts-types-anatomy-types-ts)

- Subject: anatomy
- Concern: types
- Layer: infrastructure
- 82 lines of code
- 14 definitions
- 0 call edges

[browser.types.ts](#file-build-scripts-types-browser-types-ts)

- Subject: browser
- Concern: types
- Layer: infrastructure
- 24 lines of code
- 5 definitions
- 0 call edges

[catalog.types.ts](#file-build-scripts-types-catalog-types-ts)

- Subject: catalog
- Concern: types
- Layer: infrastructure
- 167 lines of code
- 31 definitions
- 0 call edges

[certificate.types.ts](#file-build-scripts-types-certificate-types-ts)

- Subject: certificate
- Concern: types
- Layer: infrastructure
- 4 lines of code
- 1 definitions
- 0 call edges

[config.types.ts](#file-build-scripts-types-config-types-ts)

- Subject: config
- Concern: types
- Layer: infrastructure
- 4 lines of code
- 1 definitions
- 0 call edges

[diagram.types.ts](#file-build-scripts-types-diagram-types-ts)

- Subject: diagram
- Concern: types
- Layer: infrastructure
- 22 lines of code
- 5 definitions
- 0 call edges

[filter.types.ts](#file-build-scripts-types-filter-types-ts)

- Subject: filter
- Concern: types
- Layer: infrastructure
- 14 lines of code
- 2 definitions
- 0 call edges

[folder.types.ts](#file-build-scripts-types-folder-types-ts)

- Subject: folder
- Concern: types
- Layer: infrastructure
- 4 lines of code
- 1 definitions
- 0 call edges

[graph.types.ts](#file-build-scripts-types-graph-types-ts)

- Subject: graph
- Concern: types
- Layer: infrastructure
- 147 lines of code
- 23 definitions
- 0 call edges

[index.types.ts](#file-build-scripts-types-index-types-ts)

- Subject: index
- Concern: types
- Layer: infrastructure
- 77 lines of code
- 12 definitions
- 0 call edges

[journal.types.ts](#file-build-scripts-types-journal-types-ts)

- Subject: journal
- Concern: types
- Layer: infrastructure
- 14 lines of code
- 3 definitions
- 0 call edges

[learning.types.ts](#file-build-scripts-types-learning-types-ts)

- Subject: learning
- Concern: types
- Layer: infrastructure
- 53 lines of code
- 9 definitions
- 0 call edges

[loader.types.ts](#file-build-scripts-types-loader-types-ts)

- Subject: loader
- Concern: types
- Layer: infrastructure
- 57 lines of code
- 3 definitions
- 0 call edges

[markup.types.ts](#file-build-scripts-types-markup-types-ts)

- Subject: markup
- Concern: types
- Layer: infrastructure
- 10 lines of code
- 2 definitions
- 0 call edges

[metric.types.ts](#file-build-scripts-types-metric-types-ts)

- Subject: metric
- Concern: types
- Layer: infrastructure
- 14 lines of code
- 3 definitions
- 0 call edges

[ontology.types.ts](#file-build-scripts-types-ontology-types-ts)

- Subject: ontology
- Concern: types
- Layer: infrastructure
- 68 lines of code
- 10 definitions
- 0 call edges

[page.types.ts](#file-build-scripts-types-page-types-ts)

- Subject: page
- Concern: types
- Layer: infrastructure
- 86 lines of code
- 16 definitions
- 0 call edges

[payload.types.ts](#file-build-scripts-types-payload-types-ts)

- Subject: payload
- Concern: types
- Layer: infrastructure
- 7 lines of code
- 3 definitions
- 0 call edges

[record.types.ts](#file-build-scripts-types-record-types-ts)

- Subject: record
- Concern: types
- Layer: infrastructure
- 20 lines of code
- 2 definitions
- 0 call edges

[route.types.ts](#file-build-scripts-types-route-types-ts)

- Subject: route
- Concern: types
- Layer: infrastructure
- 6 lines of code
- 3 definitions
- 0 call edges

[schema.types.ts](#file-build-scripts-types-schema-types-ts)

- Subject: schema
- Concern: types
- Layer: infrastructure
- 9 lines of code
- 2 definitions
- 0 call edges

[search.types.ts](#file-build-scripts-types-search-types-ts)

- Subject: search
- Concern: types
- Layer: infrastructure
- 31 lines of code
- 5 definitions
- 0 call edges

[section.types.ts](#file-build-scripts-types-section-types-ts)

- Subject: section
- Concern: types
- Layer: infrastructure
- 57 lines of code
- 9 definitions
- 0 call edges

[server.types.ts](#file-build-scripts-types-server-types-ts)

- Subject: server
- Concern: types
- Layer: infrastructure
- 14 lines of code
- 3 definitions
- 0 call edges

[site.types.ts](#file-build-scripts-types-site-types-ts)

- Subject: site
- Concern: types
- Layer: infrastructure
- 73 lines of code
- 14 definitions
- 0 call edges

[source.types.ts](#file-build-scripts-types-source-types-ts)

- Subject: source
- Concern: types
- Layer: infrastructure
- 72 lines of code
- 11 definitions
- 0 call edges

[structure.types.ts](#file-build-scripts-types-structure-types-ts)

- Subject: structure
- Concern: types
- Layer: infrastructure
- 32 lines of code
- 4 definitions
- 0 call edges

[surface.types.ts](#file-build-scripts-types-surface-types-ts)

- Subject: surface
- Concern: types
- Layer: infrastructure
- 43 lines of code
- 10 definitions
- 0 call edges

[tab.types.ts](#file-build-scripts-types-tab-types-ts)

- Subject: tab
- Concern: types
- Layer: infrastructure
- 13 lines of code
- 3 definitions
- 0 call edges

[text.types.ts](#file-build-scripts-types-text-types-ts)

- Subject: text
- Concern: types
- Layer: infrastructure
- 4 lines of code
- 1 definitions
- 0 call edges

[validation.types.ts](#file-build-scripts-types-validation-types-ts)

- Subject: validation
- Concern: types
- Layer: infrastructure
- 27 lines of code
- 5 definitions
- 0 call edges

[root](#folder-build-scripts) [types](#folder-build-scripts-types)

## anatomy.types.ts

- Subject: anatomy
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 82

Blank lines 14

Bytes 3271

Definitions 14

Exported 14

Callable 0

Call edges 0

isolated flow 14

Findings no anomalies

WalkAssets:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

AnatomyInputs:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

AnatomyLookups:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ReferenceReader:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ReferenceChannel:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CatalogRule:48
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ReferenceSite:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ExactReference:58
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RecordReader:64
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SpecifierResolver:69
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TreeOptions:71
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DerivedTree:78
**isolated** · `in 0` · `out 0`
calls: none
called by: none

AnatomyFiles:84
**isolated** · `in 0` · `out 0`
calls: none
called by: none

AnatomyScope:90
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 183 steps

### Syntax kinds

type_identifier 61

type_annotation 57

property_signature 44

property_identifier 44

predefined_type 40

identifier 28

generic_type 16

type_arguments 16

### Once only

program 1

index_type_query 1

undefined 1

type_query 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.20b2ae79221988d09ebe83ba3ddc1c452a516dfe11ab146a8d97e0e10d858685.generated.txt)

[root](#folder-build-scripts) [types](#folder-build-scripts-types)

## browser.types.ts

- Subject: browser
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 24

Blank lines 4

Bytes 708

Definitions 5

Exported 5

Callable 0

Call edges 0

isolated flow 5

Findings no anomalies

BrowserWindow:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ActivePort:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BrowserHandle:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ConsoleRecord:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Session:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 38 steps

### Syntax kinds

predefined_type 17

type_annotation 16

property_signature 14

property_identifier 14

type_identifier 10

export_statement 5

interface_declaration 5

interface_body 5

### Once only

program 1

union_type 1

literal_type 1

null 1

required_parameter 1

optional_parameter 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.31651c2cdf4adb863f52ed6ccd7395ebf8e016571be2cc78da0bdf3a106ecef4.generated.txt)

[root](#folder-build-scripts) [types](#folder-build-scripts-types)

## catalog.types.ts

- Subject: catalog
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 167

Blank lines 31

Bytes 5046

Definitions 31

Exported 31

Callable 0

Call edges 0

isolated flow 31

Findings no anomalies

Address:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Identity:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Link:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Entry:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ManifestRow:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CatalogFiles:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LeafText:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Leaf:56
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Written:63
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Relation:68
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Unresolved:73
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Population:79
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Linker:85
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Canonical:94
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Placement:96
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Placed:101
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PlacementOf:106
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DataRenderer:108
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CatalogStore:110
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Catalog:116
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GrammarKind:122
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GrammarRow:124
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GrammarData:129
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SiteParts:139
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SiteStamp:147
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SiteBuild:153
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SiteData:157
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ContactData:165
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NumberRow:177
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RouteRow:184
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Navigation:191
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 254 steps

### Syntax kinds

type_annotation 121

property_signature 109

property_identifier 109

predefined_type 93

type_identifier 76

export_statement 31

literal_type 30

union_type 29

### Once only

program 1

object_type 1

lookup_type 1

index_type_query 1

type_query 1

parenthesized_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.1b77797529149bc6d75c7b8325aff5fa3f52da379b4b365f533e3a41abe8a11b.generated.txt)

[root](#folder-build-scripts) [types](#folder-build-scripts-types)

## certificate.types.ts

- Subject: certificate
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 4

Blank lines 0

Bytes 89

Definitions 1

Exported 1

Callable 0

Call edges 0

isolated flow 1

Findings no anomalies

DevCertificate:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 4 steps

### Syntax kinds

property_signature 2

property_identifier 2

type_annotation 2

predefined_type 2

program 1

export_statement 1

interface_declaration 1

type_identifier 1

### Once only

program 1

export_statement 1

interface_declaration 1

type_identifier 1

interface_body 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.a08798f6c6c2b9614b4d8ec3636085f5e820c9841a61af7efaa7a25354438d6c.generated.txt)

[root](#folder-build-scripts) [types](#folder-build-scripts-types)

## config.types.ts

- Subject: config
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 4

Blank lines 0

Bytes 117

Definitions 1

Exported 1

Callable 0

Call edges 0

isolated flow 1

Findings no anomalies

ConfigExtract:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 8 steps

### Syntax kinds

type_annotation 3

predefined_type 3

type_identifier 2

property_signature 2

property_identifier 2

program 1

export_statement 1

interface_declaration 1

### Once only

program 1

export_statement 1

interface_declaration 1

interface_body 1

function_type 1

formal_parameters 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.58eb85eb1fbf5e905ead416298d332b15e90bbc5703b84a99d139b7cb5afd87b.generated.txt)

[root](#folder-build-scripts) [types](#folder-build-scripts-types)

## diagram.types.ts

- Subject: diagram
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 22

Blank lines 5

Bytes 634

Definitions 5

Exported 5

Callable 0

Call edges 0

isolated flow 5

Findings no anomalies

DiagramWalk:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Stage:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Hoisted:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DiagramProgress:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Rescoped:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 33 steps

### Syntax kinds

predefined_type 13

property_identifier 12

type_annotation 12

property_signature 11

type_identifier 9

export_statement 5

interface_declaration 5

interface_body 5

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

string 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.a0a3ee3b6ab9d9d2ddfdcde7a9931ef0879f924933e496471dee7fb310bb6c88.generated.txt)

[root](#folder-build-scripts) [types](#folder-build-scripts-types)

## filter.types.ts

- Subject: filter
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 14

Blank lines 2

Bytes 486

Definitions 2

Exported 2

Callable 0

Call edges 0

isolated flow 2

Findings no anomalies

FacetGroup:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FacetField:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 25 steps

### Syntax kinds

type_annotation 12

predefined_type 10

property_signature 9

property_identifier 9

identifier 4

type_identifier 4

readonly_type 3

array_type 3

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

string 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.e0c01359e750ef10586143fcf8e2a153e3c3f78ea0053af1717ae36ef4294388.generated.txt)

[root](#folder-build-scripts) [types](#folder-build-scripts-types)

## folder.types.ts

- Subject: folder
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 4

Blank lines 0

Bytes 91

Definitions 1

Exported 1

Callable 0

Call edges 0

isolated flow 1

Findings no anomalies

FolderSync:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 4 steps

### Syntax kinds

property_signature 2

property_identifier 2

type_annotation 2

predefined_type 2

program 1

export_statement 1

interface_declaration 1

type_identifier 1

### Once only

program 1

export_statement 1

interface_declaration 1

type_identifier 1

interface_body 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.d8e261b1f1430c084f8e4f06d8d1a5afcf3f69b42f7e2faa372ea8ab05916e52.generated.txt)

[root](#folder-build-scripts) [types](#folder-build-scripts-types)

## graph.types.ts

- Subject: graph
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 147

Blank lines 23

Bytes 5428

Definitions 23

Exported 23

Callable 0

Call edges 0

isolated flow 23

Findings no anomalies

SiteScope:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ChunkRules:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Graph:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Undeclared:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SourceIds:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Vocabulary:48
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FieldRule:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FieldUse:59
**isolated** · `in 0` · `out 0`
calls: none
called by: none

UnresolvedTarget:64
**isolated** · `in 0` · `out 0`
calls: none
called by: none

OntologyGraph:70
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Merged:78
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EdgeIndex:82
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TooltipGap:87
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GraphReport:93
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GraphLines:106
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GraphFiles:115
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RouteEdges:123
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GraphContext:128
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ConcernSource:143
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ConcernScope:150
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GraphProducer:157
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GraphBuild:162
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SiteCodes:167
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 280 steps

### Syntax kinds

type_annotation 112

property_signature 97

property_identifier 97

type_identifier 85

predefined_type 60

readonly_type 32

identifier 31

array_type 31

### Once only

program 1

parenthesized_type 1

tuple_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.bb7e2ea4dc7937b5705f1274f9cd0d7d2a4eb01679639adcf57c1ed7d9c7f6ab.generated.txt)

[root](#folder-build-scripts) [types](#folder-build-scripts-types)

## index.types.ts

- Subject: index
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 77

Blank lines 12

Bytes 2602

Definitions 12

Exported 12

Callable 0

Call edges 0

isolated flow 12

Findings no anomalies

IndexScope:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Entries:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Alternate:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FacetSummary:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

IndexPart:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

IndexData:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

IndexPlan:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SourcePlans:55
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LevelMembers:60
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FacetLevels:67
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CatalogClose:72
**isolated** · `in 0` · `out 0`
calls: none
called by: none

IndexPlans:79
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 123 steps

### Syntax kinds

type_annotation 48

property_signature 47

property_identifier 47

type_identifier 45

readonly_type 24

array_type 24

predefined_type 18

export_statement 12

### Once only

program 1

function_type 1

formal_parameters 1

required_parameter 1

type_alias_declaration 1

generic_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.75f7be02c1909b37e0ace7d29e4e915d70262dfd497a38cdd14408beeea88d6b.generated.txt)

[root](#folder-build-scripts) [types](#folder-build-scripts-types)

## journal.types.ts

- Subject: journal
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 14

Blank lines 2

Bytes 383

Definitions 3

Exported 3

Callable 0

Call edges 0

isolated flow 3

Findings no anomalies

JournalRef:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Tombstone:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Journal:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 20 steps

### Syntax kinds

type_identifier 9

property_signature 8

property_identifier 8

type_annotation 8

predefined_type 8

generic_type 4

type_arguments 4

export_statement 3

### Once only

program 1

union_type 1

literal_type 1

null 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.eadd9b88c42b7df8838e22529397fe1724f14746276d7164e3d6d3cef1578b6d.generated.txt)

[root](#folder-build-scripts) [types](#folder-build-scripts-types)

## learning.types.ts

- Subject: learning
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 53

Blank lines 8

Bytes 1490

Definitions 9

Exported 9

Callable 0

Call edges 0

isolated flow 9

Findings no anomalies

Stop:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LearningRouter:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SectionRecord:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TabRecord:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TabsFor:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Unit:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BlockStop:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Block:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RouteStop:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 70 steps

### Syntax kinds

type_annotation 41

predefined_type 39

property_signature 36

property_identifier 36

type_identifier 12

export_statement 9

interface_declaration 8

interface_body 8

### Once only

program 1

optional_parameter 1

type_alias_declaration 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.abee009f5fd87b39319e03af05d4c9f090514a878031e7b58a58264fd14f05bb.generated.txt)

[root](#folder-build-scripts) [types](#folder-build-scripts-types)

## loader.types.ts

- Subject: loader
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 57

Blank lines 3

Bytes 3184

Definitions 3

Exported 3

Callable 0

Call edges 0

isolated flow 3

Findings no anomalies

WebModules:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RunnerModule:55
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ModuleImporter:60
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 174 steps

### Syntax kinds

type_annotation 77

property_signature 51

property_identifier 51

predefined_type 46

identifier 37

type_identifier 26

required_parameter 26

function_type 20

### Once only

program 1

type_alias_declaration 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.f9e31af188088e3abb73bce3c8cc84422da5815f7c757c31f0f7790898f72844.generated.txt)

[root](#folder-build-scripts) [types](#folder-build-scripts-types)

## markup.types.ts

- Subject: markup
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 10

Blank lines 1

Bytes 256

Definitions 2

Exported 2

Callable 0

Call edges 0

isolated flow 2

Findings no anomalies

Attribute:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Tag:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 11 steps

### Syntax kinds

property_signature 6

property_identifier 6

type_annotation 6

predefined_type 5

type_identifier 3

export_statement 2

interface_declaration 2

interface_body 2

### Once only

program 1

union_type 1

literal_type 1

null 1

readonly_type 1

array_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.2f8f2804db463e9245945282e8f645a485ec1a022a227c6b54507f0592e1dbd6.generated.txt)

[root](#folder-build-scripts) [types](#folder-build-scripts-types)

## metric.types.ts

- Subject: metric
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 14

Blank lines 2

Bytes 407

Definitions 3

Exported 3

Callable 0

Call edges 0

isolated flow 3

Findings no anomalies

SiteMetrics:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CategoryGroup:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MetricSnapshot:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 16 steps

### Syntax kinds

property_signature 8

property_identifier 8

type_annotation 8

predefined_type 6

type_identifier 5

readonly_type 4

array_type 4

export_statement 3

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.e9269c6019fb8cebe4a18f7102af7656bb454f96f35f9bb349443bd27464d767.generated.txt)

[root](#folder-build-scripts) [types](#folder-build-scripts-types)

## ontology.types.ts

- Subject: ontology
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 68

Blank lines 10

Bytes 2696

Definitions 10

Exported 10

Callable 0

Call edges 0

isolated flow 10

Findings no anomalies

RefIndex:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ReasonSources:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ReverseIndex:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Resolver:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ReferenceFaces:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

OntologySources:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

OntologyFiles:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BuiltOntology:59
**isolated** · `in 0` · `out 0`
calls: none
called by: none

VocabularyUsers:65
**isolated** · `in 0` · `out 0`
calls: none
called by: none

OntologyBuild:74
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 181 steps

### Syntax kinds

type_annotation 60

type_identifier 53

property_signature 39

property_identifier 39

identifier 31

predefined_type 28

required_parameter 21

function_type 17

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.97bd2f23333f102b685b98328a4b7919c1ad255b783203ced7770d2334ed122a.generated.txt)

[root](#folder-build-scripts) [types](#folder-build-scripts-types)

## page.types.ts

- Subject: page
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 86

Blank lines 16

Bytes 3300

Definitions 16

Exported 16

Callable 0

Call edges 0

isolated flow 16

Findings no anomalies

PageHead:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PageDefinition:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PageRegistry:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PageRenderer:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Links:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RouteExporter:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Loaded:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SiteSource:58
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PageSource:64
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SourceBodyRenderer:69
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SourcePageSource:73
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TextConverter:80
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TranscriptRenderer:84
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PageRoute:88
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Prerendered:93
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DevState:99
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 197 steps

### Syntax kinds

type_annotation 74

type_identifier 58

property_signature 51

property_identifier 51

predefined_type 45

identifier 29

string 23

string_fragment 23

### Once only

program 1

null 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.e1e207616287ea69f79bfd5574a47db637d67de980fbf265bf1b7c04db8ba768.generated.txt)

[root](#folder-build-scripts) [types](#folder-build-scripts-types)

## payload.types.ts

- Subject: payload
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 7

Blank lines 3

Bytes 279

Definitions 3

Exported 3

Callable 0

Call edges 0

isolated flow 3

Findings no anomalies

DiscoverySource:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CatalogSource:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PayloadAddress:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 16 steps

### Syntax kinds

type_identifier 7

predefined_type 4

export_statement 3

generic_type 3

type_arguments 3

type_alias_declaration 2

function_type 2

formal_parameters 2

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

identifier 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.a0a94263c3ea0e298a1e1fc0ee3f72a79fc69a949d4dffb1dce3aa25f14dd850.generated.txt)

[root](#folder-build-scripts) [types](#folder-build-scripts-types)

## record.types.ts

- Subject: record
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 20

Blank lines 2

Bytes 824

Definitions 2

Exported 2

Callable 0

Call edges 0

isolated flow 2

Findings no anomalies

RecordSources:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RecordData:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 49 steps

### Syntax kinds

type_annotation 16

property_signature 13

property_identifier 13

type_identifier 11

identifier 10

predefined_type 8

import_specifier 7

readonly_type 4

### Once only

program 1

extends_type_clause 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.c0a0280b22e60af6103bf17e0cbd3d6cdb0382dad6003ba46e15f725cde46f3b.generated.txt)

[root](#folder-build-scripts) [types](#folder-build-scripts-types)

## route.types.ts

- Subject: route
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 6

Blank lines 2

Bytes 226

Definitions 3

Exported 3

Callable 0

Call edges 0

isolated flow 3

Findings no anomalies

RouteStamp:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RouteLedger:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RouteStamps:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 13 steps

### Syntax kinds

type_identifier 8

predefined_type 5

generic_type 4

type_arguments 4

export_statement 3

property_signature 2

property_identifier 2

type_annotation 2

### Once only

program 1

interface_declaration 1

interface_body 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.7982ddca71fc85843101b2589c57673cd2ad74c8758f233ff4af02365a9db4b8.generated.txt)

[root](#folder-build-scripts) [types](#folder-build-scripts-types)

## schema.types.ts

- Subject: schema
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 9

Blank lines 2

Bytes 399

Definitions 2

Exported 2

Callable 0

Call edges 0

isolated flow 2

Findings no anomalies

JsonSchema:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

KindSamples:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 18 steps

### Syntax kinds

type_identifier 9

property_signature 5

property_identifier 5

type_annotation 5

predefined_type 5

generic_type 3

type_arguments 3

readonly_type 3

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

identifier 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.1e83567c7981868bfb58d6b7da00991307abcd5db8b9fae6fe5333f952178109.generated.txt)

[root](#folder-build-scripts) [types](#folder-build-scripts-types)

## search.types.ts

- Subject: search
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 31

Blank lines 5

Bytes 1012

Definitions 5

Exported 5

Callable 0

Call edges 0

isolated flow 5

Findings no anomalies

SearchSection:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SearchEntry:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SearchKind:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SearchRules:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Phrase:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 38 steps

### Syntax kinds

predefined_type 21

property_signature 20

property_identifier 20

type_annotation 20

type_identifier 11

readonly_type 7

array_type 6

export_statement 5

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

identifier 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.b71d0f55d275d87ac36fe602603d65a12784bed5bd8ac49f6552d41ec6c91196.generated.txt)

[root](#folder-build-scripts) [types](#folder-build-scripts-types)

## section.types.ts

- Subject: section
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 57

Blank lines 9

Bytes 2112

Definitions 9

Exported 9

Callable 0

Call edges 0

isolated flow 9

Findings no anomalies

SectionShape:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TabShape:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SectionPlan:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SectionExporter:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SectionSources:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SectionPartAt:42
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SectionEdges:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SectionRoute:52
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SectionData:60
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 123 steps

### Syntax kinds

type_annotation 44

property_signature 36

property_identifier 36

type_identifier 35

predefined_type 26

identifier 18

readonly_type 12

array_type 12

### Once only

program 1

type_alias_declaration 1

extends_type_clause 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.374e59a27e360521ec991ed0db218384b44ff074382b8bea83e5cc27fe9823d4.generated.txt)

[root](#folder-build-scripts) [types](#folder-build-scripts-types)

## server.types.ts

- Subject: server
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 14

Blank lines 2

Bytes 364

Definitions 3

Exported 3

Callable 0

Call edges 0

isolated flow 3

Findings no anomalies

DevServer:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Prefixed:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Supervisor:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 18 steps

### Syntax kinds

type_annotation 9

predefined_type 9

property_signature 8

property_identifier 8

export_statement 3

interface_declaration 3

type_identifier 3

interface_body 3

### Once only

program 1

required_parameter 1

identifier 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.1aa4c2e66578ab645cffba5fc16f90f6fb61c3be27335584f6ee858b7a762c33.generated.txt)

[root](#folder-build-scripts) [types](#folder-build-scripts-types)

## site.types.ts

- Subject: site
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 73

Blank lines 14

Bytes 2252

Definitions 14

Exported 14

Callable 0

Call edges 0

isolated flow 14

Findings no anomalies

DiscoveredRoute:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DiscoveredPage:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SitemapPart:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Discovery:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FullTextPart:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Inline:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SiteMode:42
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SiteState:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SitePhase:52
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SiteOutcome:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CacheDecision:59
**isolated** · `in 0` · `out 0`
calls: none
called by: none

StepCache:64
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SiteStep:69
**isolated** · `in 0` · `out 0`
calls: none
called by: none

StepSpec:79
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 112 steps

### Syntax kinds

type_annotation 50

property_signature 46

property_identifier 46

type_identifier 36

predefined_type 33

export_statement 14

interface_declaration 11

interface_body 11

### Once only

program 1

extends_type_clause 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.0d8b77f41e893db90d151f96c2f7ca0e9ac57bd031de30517265d8ee17fa60ff.generated.txt)

[root](#folder-build-scripts) [types](#folder-build-scripts-types)

## source.types.ts

- Subject: source
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 72

Blank lines 11

Bytes 2675

Definitions 11

Exported 11

Callable 0

Call edges 0

isolated flow 11

Findings no anomalies

SourceTree:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SourceTools:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SourceFile:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NamedSource:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SourceSources:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DefinitionData:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SourceData:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SourceRouteTools:62
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SourceRoute:71
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FolderTools:75
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FolderRelations:80
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 164 steps

### Syntax kinds

type_annotation 65

predefined_type 48

property_signature 46

property_identifier 46

type_identifier 34

identifier 28

required_parameter 19

function_type 17

### Once only

program 1

intersection_type 1

object_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.2d63300c7018223256b49376768274f3620ce60450e131875926dd76691c9fc1.generated.txt)

[root](#folder-build-scripts) [types](#folder-build-scripts-types)

## structure.types.ts

- Subject: structure
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 32

Blank lines 4

Bytes 1044

Definitions 4

Exported 4

Callable 0

Call edges 0

isolated flow 4

Findings no anomalies

DiskFile:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PublishedFacts:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DiskFolder:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TreeScope:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 49 steps

### Syntax kinds

type_annotation 24

property_signature 22

property_identifier 22

predefined_type 18

type_identifier 11

identifier 5

export_statement 4

interface_declaration 4

### Once only

program 1

union_type 1

literal_type 1

null 1

generic_type 1

type_arguments 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.1934705f378246036a950a1a91b0fcae8fc824e383a462bc500d2eb6bea53a7b.generated.txt)

[root](#folder-build-scripts) [types](#folder-build-scripts-types)

## surface.types.ts

- Subject: surface
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 43

Blank lines 10

Bytes 1297

Definitions 10

Exported 10

Callable 0

Call edges 0

isolated flow 10

Findings no anomalies

ScenarioTool:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ToolStep:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WaitStep:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WriteStep:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ScenarioStep:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SampleFile:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Scenario:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Region:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FigureFrame:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SurfaceRecord:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 59 steps

### Syntax kinds

property_signature 24

property_identifier 24

type_annotation 24

type_identifier 21

predefined_type 13

export_statement 10

interface_declaration 8

interface_body 8

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

null 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.0e8d0428e99c6f9ea08c88eb57f3ddd83011be7f49c882d65810ff773b208a8c.generated.txt)

[root](#folder-build-scripts) [types](#folder-build-scripts-types)

## tab.types.ts

- Subject: tab
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 13

Blank lines 2

Bytes 350

Definitions 3

Exported 3

Callable 0

Call edges 0

isolated flow 3

Findings no anomalies

TabEntry:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PageTabs:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TabRouter:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 22 steps

### Syntax kinds

type_annotation 10

predefined_type 9

property_signature 7

property_identifier 7

type_identifier 4

export_statement 3

interface_declaration 3

interface_body 3

### Once only

program 1

readonly_type 1

array_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.73e7b09cb69abd46b43f3e056e105fb6c823aeaabaceb94db3eba30eabe4aa4d.generated.txt)

[root](#folder-build-scripts) [types](#folder-build-scripts-types)

## text.types.ts

- Subject: text
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 4

Blank lines 0

Bytes 99

Definitions 1

Exported 1

Callable 0

Call edges 0

isolated flow 1

Findings no anomalies

TextCompression:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 4 steps

### Syntax kinds

property_signature 2

property_identifier 2

type_annotation 2

predefined_type 2

program 1

export_statement 1

interface_declaration 1

type_identifier 1

### Once only

program 1

export_statement 1

interface_declaration 1

type_identifier 1

interface_body 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.77abddd47b28f6afa2a7eca3bce3ae698c6d928dcaa737085a2f3ded45232496.generated.txt)

[root](#folder-build-scripts) [types](#folder-build-scripts-types)

## validation.types.ts

- Subject: validation
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 27

Blank lines 4

Bytes 725

Definitions 5

Exported 5

Callable 0

Call edges 0

isolated flow 5

Findings no anomalies

Finding:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Twins:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PageArtifact:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ValidationRoute:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Seen:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 30 steps

### Syntax kinds

property_signature 17

property_identifier 17

type_annotation 17

predefined_type 16

type_identifier 8

union_type 7

literal_type 7

null 7

### Once only

program 1

readonly_type 1

array_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.2134b575dee127114e480ba1cce9079fc3de4b2b6cb1cb09b7e61ab1fd93d07d.generated.txt)

---

[GovLab Extension Host](28-Anatomy.GovLab-Extension-Host) · [Bane's Lab Content](30-Anatomy.Bane's-Lab-Content)

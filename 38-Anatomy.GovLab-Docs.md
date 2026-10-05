# GovLab Docs — Anatomy — Bane's Lab

> A member holding 234 files, 13849 lines of code, 3166 definitions and 907 call edges.

Canonical: https://banes-lab.com/anatomy/docs

# The Anatomy

Source trees, walks and definitions

# GovLab Docs

[View on GitHub](https://github.com/Varietyz/Disciplined-AI-Software-Development/tree/main/infrastructure/govlab.docs)

## Files

- [root](#folder-docs)

- [configuration](#folder-docs-configuration)

- [configs](#folder-docs-configuration-configs)

- [invocation.config.ts](#file-docs-configuration-configs-invocation-config-ts)
- [constants](#folder-docs-configuration-constants)

- [code.go.constants.ts](#file-docs-configuration-constants-code-go-constants-ts)
- [code.typescript.constants.ts](#file-docs-configuration-constants-code-typescript-constants-ts)
- [concern.constants.ts](#file-docs-configuration-constants-concern-constants-ts)
- [document.constants.ts](#file-docs-configuration-constants-document-constants-ts)
- [figure.constants.ts](#file-docs-configuration-constants-figure-constants-ts)
- [finding.constants.ts](#file-docs-configuration-constants-finding-constants-ts)
- [form.constants.ts](#file-docs-configuration-constants-form-constants-ts)
- [graph.constants.ts](#file-docs-configuration-constants-graph-constants-ts)
- [invocation.constants.ts](#file-docs-configuration-constants-invocation-constants-ts)
- [layer.constants.ts](#file-docs-configuration-constants-layer-constants-ts)
- [manifest.constants.ts](#file-docs-configuration-constants-manifest-constants-ts)
- [program.constants.ts](#file-docs-configuration-constants-program-constants-ts)
- [taxonomy.domain.constants.ts](#file-docs-configuration-constants-taxonomy-domain-constants-ts)
- [vcs.constants.ts](#file-docs-configuration-constants-vcs-constants-ts)
- [verb.constants.ts](#file-docs-configuration-constants-verb-constants-ts)
- [vocabulary.constants.ts](#file-docs-configuration-constants-vocabulary-constants-ts)
- [schemas](#folder-docs-configuration-schemas)

- [agent.schema.ts](#file-docs-configuration-schemas-agent-schema-ts)
- [document.schema.ts](#file-docs-configuration-schemas-document-schema-ts)
- [readme.schema.ts](#file-docs-configuration-schemas-readme-schema-ts)
- [strings](#folder-docs-configuration-strings)

- [catalog.strings.ts](#file-docs-configuration-strings-catalog-strings-ts)
- [code.strings.ts](#file-docs-configuration-strings-code-strings-ts)
- [coverage.strings.ts](#file-docs-configuration-strings-coverage-strings-ts)
- [diagram.strings.ts](#file-docs-configuration-strings-diagram-strings-ts)
- [document.strings.ts](#file-docs-configuration-strings-document-strings-ts)
- [drift.strings.ts](#file-docs-configuration-strings-drift-strings-ts)
- [figure.strings.ts](#file-docs-configuration-strings-figure-strings-ts)
- [finding.strings.ts](#file-docs-configuration-strings-finding-strings-ts)
- [governance.strings.ts](#file-docs-configuration-strings-governance-strings-ts)
- [graph.strings.ts](#file-docs-configuration-strings-graph-strings-ts)
- [index.strings.ts](#file-docs-configuration-strings-index-strings-ts)
- [invocation.strings.ts](#file-docs-configuration-strings-invocation-strings-ts)
- [location.strings.ts](#file-docs-configuration-strings-location-strings-ts)
- [manifest.strings.ts](#file-docs-configuration-strings-manifest-strings-ts)
- [package.strings.ts](#file-docs-configuration-strings-package-strings-ts)
- [readme.strings.ts](#file-docs-configuration-strings-readme-strings-ts)
- [reference.strings.ts](#file-docs-configuration-strings-reference-strings-ts)
- [system.strings.ts](#file-docs-configuration-strings-system-strings-ts)
- [template.strings.ts](#file-docs-configuration-strings-template-strings-ts)
- [core](#folder-docs-core)

- [adapters](#folder-docs-core-adapters)

- [diagram.adapter.ts](#file-docs-core-adapters-diagram-adapter-ts)
- [markdown.adapter.ts](#file-docs-core-adapters-markdown-adapter-ts)
- [shell.adapter.ts](#file-docs-core-adapters-shell-adapter-ts)
- [vcs.adapter.ts](#file-docs-core-adapters-vcs-adapter-ts)
- [analyzers](#folder-docs-core-analyzers)

- [code.go.analyzer.ts](#file-docs-core-analyzers-code-go-analyzer-ts)
- [definition.analyzer.ts](#file-docs-core-analyzers-definition-analyzer-ts)
- [diagram.analyzer.ts](#file-docs-core-analyzers-diagram-analyzer-ts)
- [document.analyzer.ts](#file-docs-core-analyzers-document-analyzer-ts)
- [drift.analyzer.ts](#file-docs-core-analyzers-drift-analyzer-ts)
- [graph.analyzer.ts](#file-docs-core-analyzers-graph-analyzer-ts)
- [invocation.analyzer.ts](#file-docs-core-analyzers-invocation-analyzer-ts)
- [location.analyzer.ts](#file-docs-core-analyzers-location-analyzer-ts)
- [machine.analyzer.ts](#file-docs-core-analyzers-machine-analyzer-ts)
- [markdown.analyzer.ts](#file-docs-core-analyzers-markdown-analyzer-ts)
- [orchestration.analyzer.ts](#file-docs-core-analyzers-orchestration-analyzer-ts)
- [package.analyzer.ts](#file-docs-core-analyzers-package-analyzer-ts)
- [reference.analyzer.ts](#file-docs-core-analyzers-reference-analyzer-ts)
- [surface.analyzer.ts](#file-docs-core-analyzers-surface-analyzer-ts)
- [text.analyzer.ts](#file-docs-core-analyzers-text-analyzer-ts)
- [vocabulary.analyzer.ts](#file-docs-core-analyzers-vocabulary-analyzer-ts)
- [caches](#folder-docs-core-caches)

- [readme.cache.ts](#file-docs-core-caches-readme-cache-ts)
- [classifiers](#folder-docs-core-classifiers)

- [package.classifier.ts](#file-docs-core-classifiers-package-classifier-ts)
- [converters](#folder-docs-core-converters)

- [catalog.converter.ts](#file-docs-core-converters-catalog-converter-ts)
- [dependency.converter.ts](#file-docs-core-converters-dependency-converter-ts)
- [diagram.converter.ts](#file-docs-core-converters-diagram-converter-ts)
- [document.converter.ts](#file-docs-core-converters-document-converter-ts)
- [graph.converter.ts](#file-docs-core-converters-graph-converter-ts)
- [layer.converter.ts](#file-docs-core-converters-layer-converter-ts)
- [markdown.converter.ts](#file-docs-core-converters-markdown-converter-ts)
- [package.converter.ts](#file-docs-core-converters-package-converter-ts)
- [system.converter.ts](#file-docs-core-converters-system-converter-ts)
- [coordinators](#folder-docs-core-coordinators)

- [catalog.coordinator.ts](#file-docs-core-coordinators-catalog-coordinator-ts)
- [code.coordinator.ts](#file-docs-core-coordinators-code-coordinator-ts)
- [dependency.coordinator.ts](#file-docs-core-coordinators-dependency-coordinator-ts)
- [document.coordinator.ts](#file-docs-core-coordinators-document-coordinator-ts)
- [drift.coordinator.ts](#file-docs-core-coordinators-drift-coordinator-ts)
- [figure.coordinator.ts](#file-docs-core-coordinators-figure-coordinator-ts)
- [index.coordinator.ts](#file-docs-core-coordinators-index-coordinator-ts)
- [markdown.coordinator.ts](#file-docs-core-coordinators-markdown-coordinator-ts)
- [system.coordinator.ts](#file-docs-core-coordinators-system-coordinator-ts)
- [template.coordinator.ts](#file-docs-core-coordinators-template-coordinator-ts)
- [validation.coordinator.ts](#file-docs-core-coordinators-validation-coordinator-ts)
- [counters](#folder-docs-core-counters)

- [finding.counter.ts](#file-docs-core-counters-finding-counter-ts)
- [source.counter.ts](#file-docs-core-counters-source-counter-ts)
- [factories](#folder-docs-core-factories)

- [code.typescript.factory.ts](#file-docs-core-factories-code-typescript-factory-ts)
- [diagram.factory.ts](#file-docs-core-factories-diagram-factory-ts)
- [document.factory.ts](#file-docs-core-factories-document-factory-ts)
- [document.output.factory.ts](#file-docs-core-factories-document-output-factory-ts)
- [environment.factory.ts](#file-docs-core-factories-environment-factory-ts)
- [graph.typescript.factory.ts](#file-docs-core-factories-graph-typescript-factory-ts)
- [registry.factory.ts](#file-docs-core-factories-registry-factory-ts)
- [seed.factory.ts](#file-docs-core-factories-seed-factory-ts)
- [formatters](#folder-docs-core-formatters)

- [catalog.formatter.ts](#file-docs-core-formatters-catalog-formatter-ts)
- [coverage.formatter.ts](#file-docs-core-formatters-coverage-formatter-ts)
- [diagram.formatter.ts](#file-docs-core-formatters-diagram-formatter-ts)
- [diagram.machine.formatter.ts](#file-docs-core-formatters-diagram-machine-formatter-ts)
- [diagram.sequence.formatter.ts](#file-docs-core-formatters-diagram-sequence-formatter-ts)
- [diagram.structure.formatter.ts](#file-docs-core-formatters-diagram-structure-formatter-ts)
- [document.formatter.ts](#file-docs-core-formatters-document-formatter-ts)
- [figure.formatter.ts](#file-docs-core-formatters-figure-formatter-ts)
- [finding.formatter.ts](#file-docs-core-formatters-finding-formatter-ts)
- [index.formatter.ts](#file-docs-core-formatters-index-formatter-ts)
- [markdown.formatter.ts](#file-docs-core-formatters-markdown-formatter-ts)
- [readme.formatter.ts](#file-docs-core-formatters-readme-formatter-ts)
- [readme.section.formatter.ts](#file-docs-core-formatters-readme-section-formatter-ts)
- [system.formatter.ts](#file-docs-core-formatters-system-formatter-ts)
- [template.formatter.ts](#file-docs-core-formatters-template-formatter-ts)
- [lexers](#folder-docs-core-lexers)

- [code.go.lexer.ts](#file-docs-core-lexers-code-go-lexer-ts)
- [shell.lexer.ts](#file-docs-core-lexers-shell-lexer-ts)
- [loaders](#folder-docs-core-loaders)

- [base.loader.ts](#file-docs-core-loaders-base-loader-ts)
- [code.loader.ts](#file-docs-core-loaders-code-loader-ts)
- [diagram.loader.ts](#file-docs-core-loaders-diagram-loader-ts)
- [manifest.loader.ts](#file-docs-core-loaders-manifest-loader-ts)
- [package.loader.ts](#file-docs-core-loaders-package-loader-ts)
- [plugin.loader.ts](#file-docs-core-loaders-plugin-loader-ts)
- [quality.loader.ts](#file-docs-core-loaders-quality-loader-ts)
- [registry.loader.ts](#file-docs-core-loaders-registry-loader-ts)
- [section.loader.ts](#file-docs-core-loaders-section-loader-ts)
- [syntax.loader.ts](#file-docs-core-loaders-syntax-loader-ts)
- [system.loader.ts](#file-docs-core-loaders-system-loader-ts)
- [matchers](#folder-docs-core-matchers)

- [segment.matcher.ts](#file-docs-core-matchers-segment-matcher-ts)
- [normalizers](#folder-docs-core-normalizers)

- [diagram.normalizer.ts](#file-docs-core-normalizers-diagram-normalizer-ts)
- [reference.normalizer.ts](#file-docs-core-normalizers-reference-normalizer-ts)
- [parsers](#folder-docs-core-parsers)

- [binding.parser.ts](#file-docs-core-parsers-binding-parser-ts)
- [code.go.parser.ts](#file-docs-core-parsers-code-go-parser-ts)
- [diagram.parser.ts](#file-docs-core-parsers-diagram-parser-ts)
- [export.parser.ts](#file-docs-core-parsers-export-parser-ts)
- [layer.parser.ts](#file-docs-core-parsers-layer-parser-ts)
- [location.parser.ts](#file-docs-core-parsers-location-parser-ts)
- [markdown.parser.ts](#file-docs-core-parsers-markdown-parser-ts)
- [metadata.parser.ts](#file-docs-core-parsers-metadata-parser-ts)
- [ontology.parser.ts](#file-docs-core-parsers-ontology-parser-ts)
- [reference.parser.ts](#file-docs-core-parsers-reference-parser-ts)
- [persistence](#folder-docs-core-persistence)

- [catalog.persistence.ts](#file-docs-core-persistence-catalog-persistence-ts)
- [document.persistence.ts](#file-docs-core-persistence-document-persistence-ts)
- [plugins](#folder-docs-core-plugins)

- [code.go.plugin.ts](#file-docs-core-plugins-code-go-plugin-ts)
- [code.typescript.plugin.ts](#file-docs-core-plugins-code-typescript-plugin-ts)
- [diagram.definition.plugin.ts](#file-docs-core-plugins-diagram-definition-plugin-ts)
- [diagram.dependency.plugin.ts](#file-docs-core-plugins-diagram-dependency-plugin-ts)
- [diagram.invocation.plugin.ts](#file-docs-core-plugins-diagram-invocation-plugin-ts)
- [diagram.machine.plugin.ts](#file-docs-core-plugins-diagram-machine-plugin-ts)
- [diagram.package.plugin.ts](#file-docs-core-plugins-diagram-package-plugin-ts)
- [diagram.sequence.plugin.ts](#file-docs-core-plugins-diagram-sequence-plugin-ts)
- [diagram.shell.plugin.ts](#file-docs-core-plugins-diagram-shell-plugin-ts)
- [diagram.structure.plugin.ts](#file-docs-core-plugins-diagram-structure-plugin-ts)
- [manifest.agent.plugin.ts](#file-docs-core-plugins-manifest-agent-plugin-ts)
- [manifest.catalog.plugin.ts](#file-docs-core-plugins-manifest-catalog-plugin-ts)
- [manifest.document.plugin.ts](#file-docs-core-plugins-manifest-document-plugin-ts)
- [manifest.domain.plugin.ts](#file-docs-core-plugins-manifest-domain-plugin-ts)
- [manifest.governance.plugin.ts](#file-docs-core-plugins-manifest-governance-plugin-ts)
- [manifest.grammar.plugin.ts](#file-docs-core-plugins-manifest-grammar-plugin-ts)
- [manifest.metric.plugin.ts](#file-docs-core-plugins-manifest-metric-plugin-ts)
- [manifest.package.plugin.ts](#file-docs-core-plugins-manifest-package-plugin-ts)
- [manifest.principle.plugin.ts](#file-docs-core-plugins-manifest-principle-plugin-ts)
- [manifest.quality.plugin.ts](#file-docs-core-plugins-manifest-quality-plugin-ts)
- [manifest.readme.plugin.ts](#file-docs-core-plugins-manifest-readme-plugin-ts)
- [manifest.scope.plugin.ts](#file-docs-core-plugins-manifest-scope-plugin-ts)
- [manifest.surface.plugin.ts](#file-docs-core-plugins-manifest-surface-plugin-ts)
- [syntax.branch.plugin.ts](#file-docs-core-plugins-syntax-branch-plugin-ts)
- [syntax.event.plugin.ts](#file-docs-core-plugins-syntax-event-plugin-ts)
- [syntax.failure.plugin.ts](#file-docs-core-plugins-syntax-failure-plugin-ts)
- [syntax.field.plugin.ts](#file-docs-core-plugins-syntax-field-plugin-ts)
- [syntax.registrar.plugin.ts](#file-docs-core-plugins-syntax-registrar-plugin-ts)
- [syntax.release.plugin.ts](#file-docs-core-plugins-syntax-release-plugin-ts)
- [predicates](#folder-docs-core-predicates)

- [character.predicate.ts](#file-docs-core-predicates-character-predicate-ts)
- [code.typescript.predicate.ts](#file-docs-core-predicates-code-typescript-predicate-ts)
- [document.predicate.ts](#file-docs-core-predicates-document-predicate-ts)
- [program.predicate.ts](#file-docs-core-predicates-program-predicate-ts)
- [readme.predicate.ts](#file-docs-core-predicates-readme-predicate-ts)
- [record.predicate.ts](#file-docs-core-predicates-record-predicate-ts)
- [reference.predicate.ts](#file-docs-core-predicates-reference-predicate-ts)
- [source.predicate.ts](#file-docs-core-predicates-source-predicate-ts)
- [taxonomy.domain.predicate.ts](#file-docs-core-predicates-taxonomy-domain-predicate-ts)
- [registries](#folder-docs-core-registries)

- [manifest.registry.ts](#file-docs-core-registries-manifest-registry-ts)
- [reporters](#folder-docs-core-reporters)

- [base.reporter.ts](#file-docs-core-reporters-base-reporter-ts)
- [finding.reporter.ts](#file-docs-core-reporters-finding-reporter-ts)
- [resolvers](#folder-docs-core-resolvers)

- [barrel.resolver.ts](#file-docs-core-resolvers-barrel-resolver-ts)
- [location.resolver.ts](#file-docs-core-resolvers-location-resolver-ts)
- [program.resolver.ts](#file-docs-core-resolvers-program-resolver-ts)
- [source.resolver.ts](#file-docs-core-resolvers-source-resolver-ts)
- [sanitizers](#folder-docs-core-sanitizers)

- [code.go.sanitizer.ts](#file-docs-core-sanitizers-code-go-sanitizer-ts)
- [schedulers](#folder-docs-core-schedulers)

- [base.scheduler.ts](#file-docs-core-schedulers-base-scheduler-ts)
- [selectors](#folder-docs-core-selectors)

- [base.selector.ts](#file-docs-core-selectors-base-selector-ts)
- [code.typescript.selector.ts](#file-docs-core-selectors-code-typescript-selector-ts)
- [markdown.selector.ts](#file-docs-core-selectors-markdown-selector-ts)
- [metadata.selector.ts](#file-docs-core-selectors-metadata-selector-ts)
- [program.selector.ts](#file-docs-core-selectors-program-selector-ts)
- [record.selector.ts](#file-docs-core-selectors-record-selector-ts)
- [surface.selector.ts](#file-docs-core-selectors-surface-selector-ts)
- [stores](#folder-docs-core-stores)

- [graph.store.ts](#file-docs-core-stores-graph-store-ts)
- [validators](#folder-docs-core-validators)

- [barrel.validator.ts](#file-docs-core-validators-barrel-validator-ts)
- [diagram.validator.ts](#file-docs-core-validators-diagram-validator-ts)
- [document.validator.ts](#file-docs-core-validators-document-validator-ts)
- [figure.validator.ts](#file-docs-core-validators-figure-validator-ts)
- [filename.validator.ts](#file-docs-core-validators-filename-validator-ts)
- [governance.validator.ts](#file-docs-core-validators-governance-validator-ts)
- [location.validator.ts](#file-docs-core-validators-location-validator-ts)
- [manifest.prose.validator.ts](#file-docs-core-validators-manifest-prose-validator-ts)
- [manifest.validator.ts](#file-docs-core-validators-manifest-validator-ts)
- [metadata.validator.ts](#file-docs-core-validators-metadata-validator-ts)
- [package.validator.ts](#file-docs-core-validators-package-validator-ts)
- [readme.validator.ts](#file-docs-core-validators-readme-validator-ts)
- [reference.validator.ts](#file-docs-core-validators-reference-validator-ts)
- [section.validator.ts](#file-docs-core-validators-section-validator-ts)
- [visitors](#folder-docs-core-visitors)

- [code.typescript.visitor.ts](#file-docs-core-visitors-code-typescript-visitor-ts)
- [runtime](#folder-docs-runtime)

- [entrypoints](#folder-docs-runtime-entrypoints)

- [coverage.entrypoint.ts](#file-docs-runtime-entrypoints-coverage-entrypoint-ts)
- [document.entrypoint.ts](#file-docs-runtime-entrypoints-document-entrypoint-ts)
- [index.entrypoint.ts](#file-docs-runtime-entrypoints-index-entrypoint-ts)
- [invocation.entrypoint.ts](#file-docs-runtime-entrypoints-invocation-entrypoint-ts)
- [manifest.entrypoint.ts](#file-docs-runtime-entrypoints-manifest-entrypoint-ts)
- [package.entrypoint.ts](#file-docs-runtime-entrypoints-package-entrypoint-ts)
- [readme.entrypoint.ts](#file-docs-runtime-entrypoints-readme-entrypoint-ts)
- [system.entrypoint.ts](#file-docs-runtime-entrypoints-system-entrypoint-ts)
- [types](#folder-docs-types)

- [code.types.ts](#file-docs-types-code-types-ts)
- [diagram.types.ts](#file-docs-types-diagram-types-ts)
- [document.output.types.ts](#file-docs-types-document-output-types-ts)
- [document.types.ts](#file-docs-types-document-types-ts)
- [environment.types.ts](#file-docs-types-environment-types-ts)
- [figure.types.ts](#file-docs-types-figure-types-ts)
- [finding.types.ts](#file-docs-types-finding-types-ts)
- [graph.types.ts](#file-docs-types-graph-types-ts)
- [index.types.ts](#file-docs-types-index-types-ts)
- [location.types.ts](#file-docs-types-location-types-ts)
- [manifest.types.ts](#file-docs-types-manifest-types-ts)
- [markdown.types.ts](#file-docs-types-markdown-types-ts)
- [metadata.types.ts](#file-docs-types-metadata-types-ts)
- [readme.types.ts](#file-docs-types-readme-types-ts)
- [reference.types.ts](#file-docs-types-reference-types-ts)
- [system.types.ts](#file-docs-types-system-types-ts)
- [_manifest.json](#file-docs-manifest-json)
- [index.ts](#file-docs-index-ts)
- [package.json](#file-docs-package-json)
- [README.md](#file-docs-readme-md)
- [tsconfig.json](#file-docs-tsconfig-json)
- [tsconfig.base.json](#file-docs-tsconfig-base-json)

## root

A **member** holding **234** files, **13849** lines of code, **3166** definitions and **907** call edges.

### Stats

Files 234

Lines of code 13849

Blank lines 1745

Bytes 571273

Definitions 3166

Exported 1593

Callable 1173

Call edges 907

isolated flow 2314

leaf flow 381

entry flow 251

relay flow 220

Findings no anomalies

the folder's walk 60 steps

### Folders

[configuration](#folder-docs-configuration)

A **container** holding **39** files, **1849** lines of code, **373** definitions and **0** call edges.

[core](#folder-docs-core)

A **container** holding **165** files, **9846** lines of code, **2456** definitions and **882** call edges.

[runtime](#folder-docs-runtime)

A **container** holding **8** files, **438** lines of code, **69** definitions and **25** call edges.

[types](#folder-docs-types)

A **container** holding **16** files, **1384** lines of code, **268** definitions and **0** call edges.

### Files

[_manifest.json](#file-docs-manifest-json)

- outside the naming grammar
- 105 lines of code
- 0 definitions
- 0 call edges

[index.ts](#file-docs-index-ts)

- outside the naming grammar
- 21 lines of code
- 0 definitions
- 0 call edges

[package.json](#file-docs-package-json)

- outside the naming grammar
- 31 lines of code
- 0 definitions
- 0 call edges

[README.md](#file-docs-readme-md)

- outside the naming grammar
- generated on build
- boundary document
- 125 lines of code
- 0 definitions
- 0 call edges

[tsconfig.json](#file-docs-tsconfig-json)

- outside the naming grammar
- 14 lines of code
- 0 definitions
- 0 call edges

[tsconfig.base.json](#file-docs-tsconfig-base-json)

- outside the naming grammar
- inherited from above the member
- 36 lines of code
- 0 definitions
- 0 call edges

[root](#folder-docs)

## _manifest.json

- outside the naming grammar

### Stats

Files 1

Lines of code 105

Blank lines 0

Bytes 10519

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.534973bf6b33cf92f199e4f3fd8c845b78cdfdf035108063e227b12023be38ba.generated.txt)

[root](#folder-docs)

## index.ts

- outside the naming grammar

### Stats

Files 1

Lines of code 21

Blank lines 0

Bytes 1508

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

the file's walk 60 steps

### Syntax kinds

export_specifier 30

identifier 30

export_statement 21

export_clause 21

string 21

string_fragment 21

program 1

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.a3f26b41ca0b342787c109025fafa58cb74600c51e326dda46ecc6c058ff9f26.generated.txt)

[root](#folder-docs)

## package.json

- outside the naming grammar

### Stats

Files 1

Lines of code 31

Blank lines 0

Bytes 1066

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.577740f65691200e07042b8f9a89fa4aa7fb5344df2a06b8f6582cb4dc352a7c.generated.txt)

[root](#folder-docs)

## README.md

- outside the naming grammar
- generated on build
- boundary document

### Stats

Files 1

Lines of code 125

Blank lines 57

Bytes 11292

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

### Document

Headings 14

Mermaid blocks 0

Path references 14

Reference constructs 0

Frontmatter fields 0

spine:1
**spine** · document has no --- frontmatter header

bare-path:39
**conventions** · path in prose must be a code span — expected: `_code.info.generated/mermaid-charts.generated.md`

The source is served as text at [the document](https://banes-lab.com/static/source/generated/source.c0b928d60d30f1803dca9221a318cedc74a14e40fd264fe86c5364193f42dad0.generated.txt)

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.c0b928d60d30f1803dca9221a318cedc74a14e40fd264fe86c5364193f42dad0.generated.txt)

[root](#folder-docs)

## tsconfig.json

- outside the naming grammar

### Stats

Files 1

Lines of code 14

Blank lines 0

Bytes 297

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.2c2e5cba9b29d282e038620f39302cfb2eac38f6b7e84be7d82cdda3481b4788.generated.txt)

[root](#folder-docs)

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

[root](#folder-docs)

## configuration

A **container** holding **39** files, **1849** lines of code, **373** definitions and **0** call edges.

### Stats

Files 39

Lines of code 1849

Blank lines 303

Bytes 73851

Definitions 373

Exported 358

Callable 201

Call edges 0

isolated flow 223

leaf flow 150

Findings no anomalies

### Folders

[configs](#folder-docs-configuration-configs)

A **concern** on the **infrastructure** layer holding **1** file, **63** lines of code, **12** definitions and **0** call edges.

[constants](#folder-docs-configuration-constants)

A **concern** on the **infrastructure** layer holding **16** files, **779** lines of code, **111** definitions and **0** call edges.

[schemas](#folder-docs-configuration-schemas)

A **concern** on the **infrastructure** layer holding **3** files, **44** lines of code, **5** definitions and **0** call edges.

[strings](#folder-docs-configuration-strings)

A **concern** on the **product** layer holding **19** files, **963** lines of code, **245** definitions and **0** call edges.

[root](#folder-docs) [configuration](#folder-docs-configuration)

## configs

A **concern** on the **infrastructure** layer holding **1** file, **63** lines of code, **12** definitions and **0** call edges.

### Stats

Files 1

Lines of code 63

Blank lines 12

Bytes 2671

Definitions 12

Exported 8

Callable 3

Call edges 0

isolated flow 12

Findings no anomalies

the folder's walk 231 steps

### Files

[invocation.config.ts](#file-docs-configuration-configs-invocation-config-ts)

- Subject: invocation
- Concern: config
- Layer: infrastructure
- 63 lines of code
- 12 definitions
- 0 call edges

[root](#folder-docs) [configuration](#folder-docs-configuration) [configs](#folder-docs-configuration-configs)

## invocation.config.ts

- Subject: invocation
- Concern: config
- Layer: infrastructure

### Stats

Files 1

Lines of code 63

Blank lines 12

Bytes 2671

Definitions 12

Exported 8

Callable 3

Call edges 0

isolated flow 12

Findings no anomalies

commandOf:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

toggle:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

valued:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TEMPLATE_FLAGS:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

INVOCATION_ARGV:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DOCUMENT_ARGV:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

README_ARGV:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PACKAGE_ARGV:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SYSTEM_ARGV:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

INDEX_ARGV:59
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MANIFEST_ARGV:65
**isolated** · `in 0` · `out 0`
calls: none
called by: none

COVERAGE_ARGV:71
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 231 steps

### Syntax kinds

identifier 92

property_identifier 51

pair 34

call_expression 33

arguments 33

string_fragment 30

string 28

member_expression 17

### Once only

program 1

template_string 1

false 1

readonly_type 1

array_type 1

arrow_function 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.476f40821d1714718572fd8853fd443f100a3a89fde018375a269004092d4f27.generated.txt)

[root](#folder-docs) [configuration](#folder-docs-configuration)

## constants

A **concern** on the **infrastructure** layer holding **16** files, **779** lines of code, **111** definitions and **0** call edges.

### Stats

Files 16

Lines of code 779

Blank lines 60

Bytes 20426

Definitions 111

Exported 103

Callable 0

Call edges 0

isolated flow 111

Findings no anomalies

the folder's walk 680 steps

### Files

[code.go.constants.ts](#file-docs-configuration-constants-code-go-constants-ts)

- Subject: code
- Concern: constants
- Variant: go
- Layer: infrastructure
- 71 lines of code
- 7 definitions
- 0 call edges

[code.typescript.constants.ts](#file-docs-configuration-constants-code-typescript-constants-ts)

- Subject: code
- Concern: constants
- Variant: typescript
- Layer: infrastructure
- 95 lines of code
- 4 definitions
- 0 call edges

[concern.constants.ts](#file-docs-configuration-constants-concern-constants-ts)

- Subject: concern
- Concern: constants
- Layer: infrastructure
- 27 lines of code
- 2 definitions
- 0 call edges

[document.constants.ts](#file-docs-configuration-constants-document-constants-ts)

- Subject: document
- Concern: constants
- Layer: infrastructure
- 60 lines of code
- 21 definitions
- 0 call edges

[figure.constants.ts](#file-docs-configuration-constants-figure-constants-ts)

- Subject: figure
- Concern: constants
- Layer: infrastructure
- 10 lines of code
- 5 definitions
- 0 call edges

[finding.constants.ts](#file-docs-configuration-constants-finding-constants-ts)

- Subject: finding
- Concern: constants
- Layer: infrastructure
- 37 lines of code
- 4 definitions
- 0 call edges

[form.constants.ts](#file-docs-configuration-constants-form-constants-ts)

- Subject: form
- Concern: constants
- Layer: infrastructure
- 124 lines of code
- 2 definitions
- 0 call edges

[graph.constants.ts](#file-docs-configuration-constants-graph-constants-ts)

- Subject: graph
- Concern: constants
- Layer: infrastructure
- 57 lines of code
- 10 definitions
- 0 call edges

[invocation.constants.ts](#file-docs-configuration-constants-invocation-constants-ts)

- Subject: invocation
- Concern: constants
- Layer: infrastructure
- 55 lines of code
- 16 definitions
- 0 call edges

[layer.constants.ts](#file-docs-configuration-constants-layer-constants-ts)

- Subject: layer
- Concern: constants
- Layer: infrastructure
- 5 lines of code
- 5 definitions
- 0 call edges

[manifest.constants.ts](#file-docs-configuration-constants-manifest-constants-ts)

- Subject: manifest
- Concern: constants
- Layer: infrastructure
- 34 lines of code
- 12 definitions
- 0 call edges

[program.constants.ts](#file-docs-configuration-constants-program-constants-ts)

- Subject: program
- Concern: constants
- Layer: infrastructure
- 13 lines of code
- 4 definitions
- 0 call edges

[taxonomy.domain.constants.ts](#file-docs-configuration-constants-taxonomy-domain-constants-ts)

- Subject: taxonomy
- Concern: constants
- Variant: domain
- Layer: infrastructure
- 105 lines of code
- 2 definitions
- 0 call edges

[vcs.constants.ts](#file-docs-configuration-constants-vcs-constants-ts)

- Subject: vcs
- Concern: constants
- Layer: infrastructure
- 15 lines of code
- 6 definitions
- 0 call edges

[verb.constants.ts](#file-docs-configuration-constants-verb-constants-ts)

- Subject: verb
- Concern: constants
- Layer: infrastructure
- 44 lines of code
- 10 definitions
- 0 call edges

[vocabulary.constants.ts](#file-docs-configuration-constants-vocabulary-constants-ts)

- Subject: vocabulary
- Concern: constants
- Layer: infrastructure
- 27 lines of code
- 1 definitions
- 0 call edges

[root](#folder-docs) [configuration](#folder-docs-configuration) [constants](#folder-docs-configuration-constants)

## code.go.constants.ts

- Subject: code
- Concern: constants
- Variant: go
- Layer: infrastructure

### Stats

Files 1

Lines of code 71

Blank lines 3

Bytes 1129

Definitions 7

Exported 7

Callable 0

Call edges 0

isolated flow 7

Findings no anomalies

GO_KEYWORDS:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GO_BUILTINS:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GO_STDLIB_NOISE:48
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GO_MODULE_FILE:71
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GO_SOURCE_SUFFIX:72
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GO_TEST_SUFFIX:73
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GO_ENTRY:74
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 30 steps

### Syntax kinds

string 65

string_fragment 65

identifier 10

export_statement 7

lexical_declaration 7

variable_declarator 7

type_annotation 3

generic_type 3

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.afedc5c4c53ece56e9e0da84aa8d1de9e9671e4534bd3d09cea2ea8623b9129b.generated.txt)

[root](#folder-docs) [configuration](#folder-docs-configuration) [constants](#folder-docs-configuration-constants)

## code.typescript.constants.ts

- Subject: code
- Concern: constants
- Variant: typescript
- Layer: infrastructure

### Stats

Files 1

Lines of code 95

Blank lines 3

Bytes 1586

Definitions 4

Exported 4

Callable 0

Call edges 0

isolated flow 4

Findings no anomalies

LIB_OBJECTS:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BUILTIN_METHODS:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

STATE_NAME_HINTS:86
**isolated** · `in 0` · `out 0`
calls: none
called by: none

INITIAL_HINTS:88
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 21 steps

### Syntax kinds

string 95

string_fragment 95

identifier 7

export_statement 4

lexical_declaration 4

variable_declarator 4

type_annotation 4

predefined_type 4

### Once only

program 1

readonly_type 1

array_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.836f2202f93c8437fd42addab6d451c55e5e1de6d9dd3caaa9fc5aaff8d39d6b.generated.txt)

[root](#folder-docs) [configuration](#folder-docs-configuration) [constants](#folder-docs-configuration-constants)

## concern.constants.ts

- Subject: concern
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 27

Blank lines 1

Bytes 534

Definitions 2

Exported 2

Callable 0

Call edges 0

isolated flow 2

Findings no anomalies

DOC_CONCERNS:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ACTIVITY_VERBS:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 13 steps

### Syntax kinds

string 23

string_fragment 23

pair 5

property_identifier 5

predefined_type 3

export_statement 2

lexical_declaration 2

variable_declarator 2

### Once only

program 1

readonly_type 1

array_type 1

array 1

object 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.c518d6494b8ca9f6c3168b7d257528216ee602c688d51454937c7ba6f5ce9df0.generated.txt)

[root](#folder-docs) [configuration](#folder-docs-configuration) [constants](#folder-docs-configuration-constants)

## document.constants.ts

- Subject: document
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 60

Blank lines 10

Bytes 1775

Definitions 21

Exported 21

Callable 0

Call edges 0

isolated flow 21

Findings no anomalies

DEFAULT_ROOT_PREFIX:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HOW_TO_PREFIX:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MARKDOWN_SUFFIX:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GENERATED_MARKER:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

INSTALL_ARTIFACT_SUFFIX:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

README_FILE:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MANIFEST_FILE:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PACKAGE_FILE:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FRONTMATTER_FENCE:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MODULE_BARREL_KEY:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CATALOG_FILE:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BARREL_SUFFIX:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DOC_BOUNDARY_FILENAMES:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SPINE_KEYS:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REFERENCE_EXTENSIONS:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DRIFT_CODES:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WORKSPACE_MAP_DOC:57
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DOC_STATUSES:64
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GENERATED_DOC_MARKS:66
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GENERATED_SCAN_LINES:68
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GENERATED_SCAN_CLOSE_OFFSET:70
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 78 steps

### Syntax kinds

string_fragment 57

string 56

identifier 24

export_statement 21

lexical_declaration 21

variable_declarator 21

pair 8

property_identifier 8

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

template_string 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.1447420c97b4042c222e413792182306302d387fbaf65f50ef0deae241899a88.generated.txt)

[root](#folder-docs) [configuration](#folder-docs-configuration) [constants](#folder-docs-configuration-constants)

## figure.constants.ts

- Subject: figure
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 10

Blank lines 5

Bytes 609

Definitions 5

Exported 5

Callable 0

Call edges 0

isolated flow 5

Findings no anomalies

FRAMEWORK_SIBLING_THRESHOLD:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FULL_STACK_SEGMENT:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FULL_STACK_EXPORTS:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LAYOUT_BY_SHAPE:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MISSING_MATURITY:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 37 steps

### Syntax kinds

pair 15

property_identifier 14

string 9

string_fragment 9

identifier 7

export_statement 5

lexical_declaration 5

variable_declarator 5

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

readonly_type 1

array_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.6ea62d2d58b6f931804b16ae9b94d61b2bdb38ec5f793a9f4ab3001a03ab20a6.generated.txt)

[root](#folder-docs) [configuration](#folder-docs-configuration) [constants](#folder-docs-configuration-constants)

## finding.constants.ts

- Subject: finding
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 37

Blank lines 3

Bytes 724

Definitions 4

Exported 4

Callable 0

Call edges 0

isolated flow 4

Findings no anomalies

FINDING_CATEGORIES:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PINNED_LINE_CATEGORIES:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SUMMARY_ORDER:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FIRST_POSITION:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 15 steps

### Syntax kinds

string 33

string_fragment 33

identifier 5

export_statement 4

lexical_declaration 4

variable_declarator 4

array 3

type_annotation 2

### Once only

program 1

readonly_type 1

array_type 1

generic_type 1

type_identifier 1

type_arguments 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.5ada21a996e907f313ab0d4beaa7fabae0e1811fedf903d311cfdc33e72624b2.generated.txt)

[root](#folder-docs) [configuration](#folder-docs-configuration) [constants](#folder-docs-configuration-constants)

## form.constants.ts

- Subject: form
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 124

Blank lines 2

Bytes 3161

Definitions 2

Exported 1

Callable 0

Call edges 0

isolated flow 2

Findings no anomalies

AI_CONTEXT_FORM:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DOC_FORMS:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 136 steps

### Syntax kinds

pair 122

property_identifier 122

string 91

string_fragment 89

object 17

false 14

identifier 5

type_identifier 4

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

export_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.01e3c6fe334abfd41e69f013d5c392f389eabeabb93d9400c29cd42d18acac81.generated.txt)

[root](#folder-docs) [configuration](#folder-docs-configuration) [constants](#folder-docs-configuration-constants)

## graph.constants.ts

- Subject: graph
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 57

Blank lines 10

Bytes 1567

Definitions 10

Exported 10

Callable 0

Call edges 0

isolated flow 10

Findings no anomalies

NODE_KINDS:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EDGE_KINDS:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RECOGNIZER_NODE_KINDS:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RECOGNIZER_EDGE_KINDS:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CLASS_BY_KIND:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DEFAULT_CLASS:52
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CLASS_DEFS:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EDGE_BUDGET:63
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MODULE_ID:65
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DEFAULT_LABEL:67
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 52 steps

### Syntax kinds

string 64

string_fragment 64

array 15

identifier 13

pair 12

property_identifier 12

export_statement 10

lexical_declaration 10

### Once only

program 1

generic_type 1

new_expression 1

arguments 1

number 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.6217511277cf0b501e39b230bcc6b239d2df6024b550a6a3c37eb78173d9de75.generated.txt)

[root](#folder-docs) [configuration](#folder-docs-configuration) [constants](#folder-docs-configuration-constants)

## invocation.constants.ts

- Subject: invocation
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 55

Blank lines 3

Bytes 1578

Definitions 16

Exported 16

Callable 0

Call edges 0

isolated flow 16

Findings no anomalies

ENTRYPOINT_FILES:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FLAG_NAMES:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TEMPLATE_FLAG_KEYS:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NO_CACHE_ENV:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NO_CACHE_ON:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LIST_SEPARATOR:48
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FAILURE_EXIT:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RESERVED_SLOTS:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MIN_CONCURRENCY:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MAX_CONCURRENCY:52
**isolated** · `in 0` · `out 0`
calls: none
called by: none

JOB_TIMEOUT_MS:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LIST_TIMEOUT_MS:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ERROR_PREVIEW_LEN:55
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WORKSPACE_MAP_ID:56
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DOC_HEAL_ATTEMPTS:57
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DOCS_CACHE_NAME:58
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 77 steps

### Syntax kinds

string 41

string_fragment 41

pair 28

property_identifier 28

identifier 17

export_statement 16

lexical_declaration 16

variable_declarator 16

### Once only

program 1

satisfies_expression 1

array 1

readonly_type 1

array_type 1

parenthesized_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.58770ac58330243117171190313fa3daf73d77e147fc3514ef6f06f43a5f49fb.generated.txt)

[root](#folder-docs) [configuration](#folder-docs-configuration) [constants](#folder-docs-configuration-constants)

## layer.constants.ts

- Subject: layer
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 5

Blank lines 0

Bytes 231

Definitions 5

Exported 5

Callable 0

Call edges 0

isolated flow 5

Findings no anomalies

LAYER_OPEN_PREFIX:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LAYER_CLOSE_PREFIX:2
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LAYER_MARKER_END:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REPO_METRICS_LAYER:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

METRICS_LAYER:5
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

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.801a226749204c57b4be55a6a53bce6627e4a36e736f543cd0ecc384ca112dfa.generated.txt)

[root](#folder-docs) [configuration](#folder-docs-configuration) [constants](#folder-docs-configuration-constants)

## manifest.constants.ts

- Subject: manifest
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 34

Blank lines 4

Bytes 1140

Definitions 12

Exported 12

Callable 0

Call edges 0

isolated flow 12

Findings no anomalies

MATURITY:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CORE_KEYS:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

COMPUTED_KEYS:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RELATIONSHIP_KEYS:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

VISIBILITY_FLAGS:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PACKAGE_SCOPE:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DEFAULT_ECOSYSTEM:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DEFAULT_MATURITY:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SELF_GOVERNED_KEY:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DELIVERY_MODES:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DEFAULT_DELIVERY:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ECOSYSTEM_MARKERS:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 48 steps

### Syntax kinds

string 37

string_fragment 37

identifier 16

export_statement 12

lexical_declaration 12

variable_declarator 12

array 10

predefined_type 8

### Once only

program 1

parenthesized_type 1

tuple_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.19c7b5b13f741b3913d96f5fa9b7be5023740f020112b48134cc6f29483f089f.generated.txt)

[root](#folder-docs) [configuration](#folder-docs-configuration) [constants](#folder-docs-configuration-constants)

## program.constants.ts

- Subject: program
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 13

Blank lines 4

Bytes 540

Definitions 4

Exported 4

Callable 0

Call edges 0

isolated flow 4

Findings no anomalies

PROGRAM_OPTIONS:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PROGRAM_OVERRIDES:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FLAG_PARITY:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CODE_EXTENSIONS:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 37 steps

### Syntax kinds

property_identifier 15

identifier 10

pair 9

string 6

string_fragment 6

member_expression 6

export_statement 4

lexical_declaration 4

### Once only

program 1

import_statement 1

import_clause 1

false 1

number 1

readonly_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.308f2ed6637b1384bf39c385943125f3bbf9679fc8ae0208644897fa7eee08f9.generated.txt)

[root](#folder-docs) [configuration](#folder-docs-configuration) [constants](#folder-docs-configuration-constants)

## taxonomy.domain.constants.ts

- Subject: taxonomy
- Concern: constants
- Variant: domain
- Layer: infrastructure

### Stats

Files 1

Lines of code 105

Blank lines 1

Bytes 3269

Definitions 2

Exported 1

Callable 0

Call edges 0

isolated flow 2

Findings no anomalies

DOMAIN_ENTRIES:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DOMAIN_TAXONOMY:106
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 12 steps

### Syntax kinds

string 131

string_fragment 131

array 33

identifier 4

readonly_type 4

predefined_type 4

array_type 3

lexical_declaration 2

### Once only

program 1

parenthesized_type 1

tuple_type 1

export_statement 1

call_expression 1

member_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.f923a794a5a1b903f6b8e1a2e3e9b747e58b1e414c04b49349ce4d9adc2a5ca6.generated.txt)

[root](#folder-docs) [configuration](#folder-docs-configuration) [constants](#folder-docs-configuration-constants)

## vcs.constants.ts

- Subject: vcs
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 15

Blank lines 5

Bytes 597

Definitions 6

Exported 6

Callable 0

Call edges 0

isolated flow 6

Findings no anomalies

VCS_BINARY:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

VCS_DIRECTORY:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

INSIDE_WORK_TREE:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TOP_LANGUAGES:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NO_EXTENSION:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

VCS_QUERIES:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 26 steps

### Syntax kinds

string 24

string_fragment 24

pair 8

property_identifier 8

array 8

export_statement 6

lexical_declaration 6

variable_declarator 6

### Once only

program 1

number 1

as_expression 1

object 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.61407f8aa4660ed6760ef1265347e1a5d71c42cb6f446067fab7ea62f50afaa0.generated.txt)

[root](#folder-docs) [configuration](#folder-docs-configuration) [constants](#folder-docs-configuration-constants)

## verb.constants.ts

- Subject: verb
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 44

Blank lines 6

Bytes 1445

Definitions 10

Exported 4

Callable 0

Call edges 0

isolated flow 10

Findings no anomalies

PATHS:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

IDENTIFIERS:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PATH_EXISTS:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PATH_ONLY:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EXPORTED:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DECLARED:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REF_CLAIMS:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DOC_VERBS:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EXPORT_FORMS:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DECLARE_FORMS:42
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 80 steps

### Syntax kinds

identifier 37

string 32

string_fragment 32

pair 23

property_identifier 16

array 13

lexical_declaration 10

variable_declarator 10

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.9095bf53c0fa72b38a0954eb4c43aa634bdc4b6a85adc55caca7215608e731b9.generated.txt)

[root](#folder-docs) [configuration](#folder-docs-configuration) [constants](#folder-docs-configuration-constants)

## vocabulary.constants.ts

- Subject: vocabulary
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 27

Blank lines 0

Bytes 541

Definitions 1

Exported 1

Callable 0

Call edges 0

isolated flow 1

Findings no anomalies

BANNED_TERMS:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 3 steps

### Syntax kinds

string 25

string_fragment 25

program 1

export_statement 1

lexical_declaration 1

variable_declarator 1

identifier 1

type_annotation 1

### Once only

program 1

export_statement 1

lexical_declaration 1

variable_declarator 1

identifier 1

type_annotation 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.6f5e24c6dacdade687f7c4e12421ac890761f6de85b072893f5954dc4d9695f7.generated.txt)

[root](#folder-docs) [configuration](#folder-docs-configuration)

## schemas

A **concern** on the **infrastructure** layer holding **3** files, **44** lines of code, **5** definitions and **0** call edges.

### Stats

Files 3

Lines of code 44

Blank lines 5

Bytes 2465

Definitions 5

Exported 3

Callable 0

Call edges 0

isolated flow 5

Findings no anomalies

the folder's walk 139 steps

### Files

[agent.schema.ts](#file-docs-configuration-schemas-agent-schema-ts)

- Subject: agent
- Concern: schema
- Layer: infrastructure
- 15 lines of code
- 1 definitions
- 0 call edges

[document.schema.ts](#file-docs-configuration-schemas-document-schema-ts)

- Subject: document
- Concern: schema
- Layer: infrastructure
- 7 lines of code
- 1 definitions
- 0 call edges

[readme.schema.ts](#file-docs-configuration-schemas-readme-schema-ts)

- Subject: readme
- Concern: schema
- Layer: infrastructure
- 22 lines of code
- 3 definitions
- 0 call edges

[root](#folder-docs) [configuration](#folder-docs-configuration) [schemas](#folder-docs-configuration-schemas)

## agent.schema.ts

- Subject: agent
- Concern: schema
- Layer: infrastructure

### Stats

Files 1

Lines of code 15

Blank lines 1

Bytes 740

Definitions 1

Exported 1

Callable 0

Call edges 0

isolated flow 1

Findings no anomalies

AGENT_FRONTMATTER_SCHEMA:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 26 steps

### Syntax kinds

string 33

string_fragment 33

pair 20

property_identifier 20

object 11

array 7

identifier 2

program 1

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

export_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.c16d2d25d5f5a5383d6fa7189634682fdba1dd1f07775f4e13f0e0d58a588a2b.generated.txt)

[root](#folder-docs) [configuration](#folder-docs-configuration) [schemas](#folder-docs-configuration-schemas)

## document.schema.ts

- Subject: document
- Concern: schema
- Layer: infrastructure

### Stats

Files 1

Lines of code 7

Blank lines 1

Bytes 386

Definitions 1

Exported 1

Callable 0

Call edges 0

isolated flow 1

Findings no anomalies

DOC_ARCH_FRONTMATTER_SCHEMA:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 18 steps

### Syntax kinds

identifier 6

pair 6

property_identifier 6

string 4

string_fragment 4

object 4

import_statement 3

import_clause 3

### Once only

program 1

export_statement 1

lexical_declaration 1

variable_declarator 1

type_annotation 1

type_identifier 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.af4faaf63a3acca4a45c3852a980349f3a9310a84c6596fe03f23680e33aabe4.generated.txt)

[root](#folder-docs) [configuration](#folder-docs-configuration) [schemas](#folder-docs-configuration-schemas)

## readme.schema.ts

- Subject: readme
- Concern: schema
- Layer: infrastructure

### Stats

Files 1

Lines of code 22

Blank lines 3

Bytes 1339

Definitions 3

Exported 1

Callable 0

Call edges 0

isolated flow 3

Findings no anomalies

README_CONCERNS:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

README_SECTIONS:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DOC_TYPE_SCHEMAS:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 95 steps

### Syntax kinds

property_identifier 47

identifier 30

pair 26

member_expression 19

object 12

type_annotation 5

import_specifier 4

array 4

### Once only

program 1

object_type 1

call_expression 1

arguments 1

arrow_function 1

formal_parameters 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.7f3c214ca2fc5cae45603429fe85e44257a3d7dacfd4432ed8067f192564fd61.generated.txt)

[root](#folder-docs) [configuration](#folder-docs-configuration)

## strings

A **concern** on the **product** layer holding **19** files, **963** lines of code, **245** definitions and **0** call edges.

### Stats

Files 19

Lines of code 963

Blank lines 226

Bytes 48289

Definitions 245

Exported 244

Callable 198

Call edges 0

leaf flow 150

isolated flow 95

Findings no anomalies

the folder's walk 2570 steps

### Files

[catalog.strings.ts](#file-docs-configuration-strings-catalog-strings-ts)

- Subject: catalog
- Concern: strings
- Layer: product
- 21 lines of code
- 5 definitions
- 0 call edges

[code.strings.ts](#file-docs-configuration-strings-code-strings-ts)

- Subject: code
- Concern: strings
- Layer: product
- 6 lines of code
- 2 definitions
- 0 call edges

[coverage.strings.ts](#file-docs-configuration-strings-coverage-strings-ts)

- Subject: coverage
- Concern: strings
- Layer: product
- 24 lines of code
- 8 definitions
- 0 call edges

[diagram.strings.ts](#file-docs-configuration-strings-diagram-strings-ts)

- Subject: diagram
- Concern: strings
- Layer: product
- 27 lines of code
- 9 definitions
- 0 call edges

[document.strings.ts](#file-docs-configuration-strings-document-strings-ts)

- Subject: document
- Concern: strings
- Layer: product
- 66 lines of code
- 20 definitions
- 0 call edges

[drift.strings.ts](#file-docs-configuration-strings-drift-strings-ts)

- Subject: drift
- Concern: strings
- Layer: product
- 25 lines of code
- 7 definitions
- 0 call edges

[figure.strings.ts](#file-docs-configuration-strings-figure-strings-ts)

- Subject: figure
- Concern: strings
- Layer: product
- 73 lines of code
- 18 definitions
- 0 call edges

[finding.strings.ts](#file-docs-configuration-strings-finding-strings-ts)

- Subject: finding
- Concern: strings
- Layer: product
- 66 lines of code
- 15 definitions
- 0 call edges

[governance.strings.ts](#file-docs-configuration-strings-governance-strings-ts)

- Subject: governance
- Concern: strings
- Layer: product
- 19 lines of code
- 7 definitions
- 0 call edges

[graph.strings.ts](#file-docs-configuration-strings-graph-strings-ts)

- Subject: graph
- Concern: strings
- Layer: product
- 10 lines of code
- 2 definitions
- 0 call edges

[index.strings.ts](#file-docs-configuration-strings-index-strings-ts)

- Subject: index
- Concern: strings
- Layer: product
- 77 lines of code
- 16 definitions
- 0 call edges

[invocation.strings.ts](#file-docs-configuration-strings-invocation-strings-ts)

- Subject: invocation
- Concern: strings
- Layer: product
- 79 lines of code
- 14 definitions
- 0 call edges

[location.strings.ts](#file-docs-configuration-strings-location-strings-ts)

- Subject: location
- Concern: strings
- Layer: product
- 42 lines of code
- 14 definitions
- 0 call edges

[manifest.strings.ts](#file-docs-configuration-strings-manifest-strings-ts)

- Subject: manifest
- Concern: strings
- Layer: product
- 138 lines of code
- 38 definitions
- 0 call edges

[package.strings.ts](#file-docs-configuration-strings-package-strings-ts)

- Subject: package
- Concern: strings
- Layer: product
- 79 lines of code
- 20 definitions
- 0 call edges

[readme.strings.ts](#file-docs-configuration-strings-readme-strings-ts)

- Subject: readme
- Concern: strings
- Layer: product
- 72 lines of code
- 9 definitions
- 0 call edges

[reference.strings.ts](#file-docs-configuration-strings-reference-strings-ts)

- Subject: reference
- Concern: strings
- Layer: product
- 45 lines of code
- 15 definitions
- 0 call edges

[system.strings.ts](#file-docs-configuration-strings-system-strings-ts)

- Subject: system
- Concern: strings
- Layer: product
- 63 lines of code
- 14 definitions
- 0 call edges

[template.strings.ts](#file-docs-configuration-strings-template-strings-ts)

- Subject: template
- Concern: strings
- Layer: product
- 31 lines of code
- 12 definitions
- 0 call edges

[root](#folder-docs) [configuration](#folder-docs-configuration) [strings](#folder-docs-configuration-strings)

## catalog.strings.ts

- Subject: catalog
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 21

Blank lines 4

Bytes 944

Definitions 5

Exported 5

Callable 4

Call edges 0

leaf flow 3

isolated flow 2

Findings no anomalies

barrelHeading:1
**leaf** · `in 1` · `out 0`
calls: none
called by: [renderConcernBarrel](38-Anatomy.GovLab-Docs#file-docs-core-formatters-catalog-formatter-ts)

barrelSection:5
**leaf** · `in 1` · `out 0`
calls: none
called by: [sectionLines](38-Anatomy.GovLab-Docs#file-docs-core-formatters-catalog-formatter-ts)

catalogSummary:15
**leaf** · `in 1` · `out 0`
calls: none
called by: [runCatalog](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-catalog-coordinator-ts)

barrelEntry:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SUPERSEDED_MARKER:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 68 steps

### Syntax kinds

identifier 29

type_annotation 18

predefined_type 17

string_fragment 15

property_identifier 14

template_substitution 13

required_parameter 7

property_signature 7

### Once only

program 1

string 1

object_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.02fe45fc3cecab8de3612caa05b67f036c317598d7fac76fbc892dfba86f7b40.generated.txt)

[root](#folder-docs) [configuration](#folder-docs-configuration) [strings](#folder-docs-configuration-strings)

## code.strings.ts

- Subject: code
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 6

Blank lines 1

Bytes 327

Definitions 2

Exported 2

Callable 2

Call edges 0

leaf flow 2

Findings no anomalies

goSummary:1
**leaf** · `in 1` · `out 0`
calls: none
called by: [analyze](38-Anatomy.GovLab-Docs#file-docs-core-plugins-code-go-plugin-ts)

unresolvedCalls:5
**leaf** · `in 1` · `out 0`
calls: none
called by: [buildGraph](38-Anatomy.GovLab-Docs#file-docs-core-plugins-code-typescript-plugin-ts)

the file's walk 27 steps

### Syntax kinds

identifier 14

type_annotation 7

predefined_type 7

required_parameter 5

template_substitution 5

string_fragment 5

export_statement 2

lexical_declaration 2

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.02a402bbb463d36f4c5a81f04a036909d226fb8c74ada23ee502da27bafb17c2.generated.txt)

[root](#folder-docs) [configuration](#folder-docs-configuration) [strings](#folder-docs-configuration-strings)

## coverage.strings.ts

- Subject: coverage
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 24

Blank lines 7

Bytes 1206

Definitions 8

Exported 8

Callable 6

Call edges 0

leaf flow 6

isolated flow 2

Findings no anomalies

coverageHeading:7
**leaf** · `in 1` · `out 0`
calls: none
called by: [renderCoverage](38-Anatomy.GovLab-Docs#file-docs-core-formatters-coverage-formatter-ts)

missingCapabilities:11
**leaf** · `in 1` · `out 0`
calls: none
called by: [renderCoverage](38-Anatomy.GovLab-Docs#file-docs-core-formatters-coverage-formatter-ts)

missingAiContext:15
**leaf** · `in 1` · `out 0`
calls: none
called by: [renderCoverage](38-Anatomy.GovLab-Docs#file-docs-core-formatters-coverage-formatter-ts)

withoutRelationships:19
**leaf** · `in 1` · `out 0`
calls: none
called by: [renderCoverage](38-Anatomy.GovLab-Docs#file-docs-core-formatters-coverage-formatter-ts)

rankedRow:23
**leaf** · `in 1` · `out 0`
calls: none
called by: [renderCoverage](38-Anatomy.GovLab-Docs#file-docs-core-formatters-coverage-formatter-ts)

coverageGaps:29
**leaf** · `in 1` · `out 0`
calls: none
called by: [renderCoverage](38-Anatomy.GovLab-Docs#file-docs-core-formatters-coverage-formatter-ts)

COVERAGE_GAPS:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

COVERAGE_COMPLETE:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 70 steps

### Syntax kinds

identifier 30

string_fragment 14

type_annotation 14

predefined_type 14

export_statement 8

lexical_declaration 8

variable_declarator 8

required_parameter 8

### Once only

program 1

as_expression 1

object 1

ternary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.396ecf8a3abf63b64043f0a8630a629d0cc3cbe82c950e4780b670aebeae8b43.generated.txt)

[root](#folder-docs) [configuration](#folder-docs-configuration) [strings](#folder-docs-configuration-strings)

## diagram.strings.ts

- Subject: diagram
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 27

Blank lines 8

Bytes 1669

Definitions 9

Exported 8

Callable 7

Call edges 0

leaf flow 5

isolated flow 4

Findings no anomalies

nonAsciiDetail:9
**leaf** · `in 1` · `out 0`
calls: none
called by: [scanChar](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-diagram-analyzer-ts)

parenDetail:13
**leaf** · `in 1` · `out 0`
calls: none
called by: [scanPlain](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-diagram-analyzer-ts)

reservedDetail:17
**leaf** · `in 1` · `out 0`
calls: none
called by: [scanPlain](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-diagram-analyzer-ts)

hardeningAbort:21
**leaf** · `in 1` · `out 0`
calls: none
called by: [writeHardened](38-Anatomy.GovLab-Docs#file-docs-core-persistence-document-persistence-ts)

parserUnavailable:33
**leaf** · `in 1` · `out 0`
calls: none
called by: [check](38-Anatomy.GovLab-Docs#file-docs-core-validators-diagram-validator-ts)

HEX_RADIX:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HARDENING_DETAILS:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

hardeningLine:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

hardeningMessage:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 89 steps

### Syntax kinds

identifier 39

type_annotation 18

predefined_type 18

string_fragment 17

required_parameter 11

template_substitution 11

lexical_declaration 9

variable_declarator 9

### Once only

program 1

number 1

as_expression 1

object 1

escape_sequence 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.46ddb5c5a41516d0ab12b532a1e64ae964289833dfd93a3af9031a3f95555244.generated.txt)

[root](#folder-docs) [configuration](#folder-docs-configuration) [strings](#folder-docs-configuration-strings)

## document.strings.ts

- Subject: document
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 66

Blank lines 19

Bytes 3491

Definitions 20

Exported 20

Callable 19

Call edges 0

leaf flow 16

isolated flow 4

Findings no anomalies

missingSection:27
**leaf** · `in 2` · `out 0`
calls: none
called by: [missingDefect](38-Anatomy.GovLab-Docs#file-docs-core-validators-section-validator-ts), [orderedDefect](38-Anatomy.GovLab-Docs#file-docs-core-validators-section-validator-ts)

nonActivityConcern:1
**leaf** · `in 1` · `out 0`
calls: none
called by: [directiveCheck](38-Anatomy.GovLab-Docs#file-docs-core-validators-filename-validator-ts)

missingSubject:14
**leaf** · `in 1` · `out 0`
calls: none
called by: [docName](38-Anatomy.GovLab-Docs#file-docs-core-validators-filename-validator-ts)

missingFrontmatterField:23
**leaf** · `in 1` · `out 0`
calls: none
called by: [missingFields](38-Anatomy.GovLab-Docs#file-docs-core-validators-document-validator-ts)

sectionOutOfOrder:31
**leaf** · `in 1` · `out 0`
calls: none
called by: [orderedDefect](38-Anatomy.GovLab-Docs#file-docs-core-validators-section-validator-ts)

invalidInteger:39
**leaf** · `in 1` · `out 0`
calls: none
called by: [typeDefect](38-Anatomy.GovLab-Docs#file-docs-core-validators-metadata-validator-ts)

invalidBoolean:43
**leaf** · `in 1` · `out 0`
calls: none
called by: [typeDefect](38-Anatomy.GovLab-Docs#file-docs-core-validators-metadata-validator-ts)

invalidKebab:47
**leaf** · `in 1` · `out 0`
calls: none
called by: [typeDefect](38-Anatomy.GovLab-Docs#file-docs-core-validators-metadata-validator-ts)

invalidList:51
**leaf** · `in 1` · `out 0`
calls: none
called by: [itemsDefects](38-Anatomy.GovLab-Docs#file-docs-core-validators-metadata-validator-ts)

invalidListEntry:55
**leaf** · `in 1` · `out 0`
calls: none
called by: [itemsDefects](38-Anatomy.GovLab-Docs#file-docs-core-validators-metadata-validator-ts)

deadGovernsEdge:63
**leaf** · `in 1` · `out 0`
calls: none
called by: [emitGoverns](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-validation-coordinator-ts)

deadNameEdge:67
**leaf** · `in 1` · `out 0`
calls: none
called by: [emitGraph](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-validation-coordinator-ts)

dependsOnCycle:71
**leaf** · `in 1` · `out 0`
calls: none
called by: [emitGraph](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-validation-coordinator-ts)

duplicateDocName:75
**leaf** · `in 1` · `out 0`
calls: none
called by: [emitGraph](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-validation-coordinator-ts)

docNameFinding:79
**leaf** · `in 1` · `out 0`
calls: none
called by: [emitNames](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-validation-coordinator-ts)

expectedSuffix:83
**leaf** · `in 1` · `out 0`
calls: none
called by: [expectedText](38-Anatomy.GovLab-Docs#file-docs-core-formatters-finding-formatter-ts)

missingConcernVerb:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SPINE_DETAILS:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

missingRequiredField:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

invalidEnum:59
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 230 steps

### Syntax kinds

identifier 113

type_annotation 56

predefined_type 56

string_fragment 52

required_parameter 37

template_substitution 37

export_statement 20

lexical_declaration 20

### Once only

program 1

as_expression 1

object 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.2186ef2727175216db911d58de583403b0c9b28d16903483f0289adc4e17bb53.generated.txt)

[root](#folder-docs) [configuration](#folder-docs-configuration) [strings](#folder-docs-configuration-strings)

## drift.strings.ts

- Subject: drift
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 25

Blank lines 6

Bytes 1139

Definitions 7

Exported 7

Callable 7

Call edges 0

leaf flow 6

isolated flow 1

Findings no anomalies

driftFinding:13
**leaf** · `in 2` · `out 0`
calls: none
called by: [workspaceMapDrift](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-document-coordinator-ts), [checkSpec](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-drift-coordinator-ts)

gateFinding:1
**leaf** · `in 1` · `out 0`
calls: none
called by: [gateErrors](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-drift-coordinator-ts)

unstableRegeneration:5
**leaf** · `in 1` · `out 0`
calls: none
called by: [resolveHeal](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-drift-coordinator-ts)

selfHealed:17
**leaf** · `in 1` · `out 0`
calls: none
called by: [resolveHeal](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-drift-coordinator-ts)

regenerated:21
**leaf** · `in 1` · `out 0`
calls: none
called by: [resolveHeal](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-drift-coordinator-ts)

workspaceMapHardening:29
**leaf** · `in 1` · `out 0`
calls: none
called by: [workspaceMapTargetFor](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-dependency-coordinator-ts)

healed:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 87 steps

### Syntax kinds

identifier 44

type_annotation 22

predefined_type 22

string_fragment 17

required_parameter 15

template_substitution 15

export_statement 7

lexical_declaration 7

### Once only

program 1

escape_sequence 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.a405ec934d6a01ee5026fd3e96c56ee072903d2cc4ad3f6ce43aa2896d039ef6.generated.txt)

[root](#folder-docs) [configuration](#folder-docs-configuration) [strings](#folder-docs-configuration-strings)

## figure.strings.ts

- Subject: figure
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 73

Blank lines 17

Bytes 3422

Definitions 18

Exported 18

Callable 11

Call edges 0

isolated flow 12

leaf flow 6

Findings no anomalies

dataFlowTitle:42
**leaf** · `in 1` · `out 0`
calls: none
called by: [buildModel](38-Anatomy.GovLab-Docs#file-docs-core-plugins-diagram-dependency-plugin-ts)

lifecycleTitle:50
**leaf** · `in 1` · `out 0`
calls: none
called by: [render](38-Anatomy.GovLab-Docs#file-docs-core-plugins-diagram-shell-plugin-ts)

typeRelationshipTitle:66
**leaf** · `in 1` · `out 0`
calls: none
called by: [buildModel](38-Anatomy.GovLab-Docs#file-docs-core-plugins-diagram-definition-plugin-ts)

moreNodes:74
**leaf** · `in 1` · `out 0`
calls: none
called by: [modelNodes](38-Anatomy.GovLab-Docs#file-docs-core-plugins-diagram-invocation-plugin-ts)

chartsHeading:78
**leaf** · `in 1` · `out 0`
calls: none
called by: [renderCharts](38-Anatomy.GovLab-Docs#file-docs-core-formatters-figure-formatter-ts)

legendLine:82
**leaf** · `in 1` · `out 0`
calls: none
called by: [legendBlock](38-Anatomy.GovLab-Docs#file-docs-core-formatters-figure-formatter-ts)

KIND_LEGEND:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DIAGRAM_TITLES:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DIAGRAM_LEGENDS:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DIAGRAM_DESCRIPTIONS:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

flowTitle:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

orchestrationTitle:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

stateTitle:58
**isolated** · `in 0` · `out 0`
calls: none
called by: none

structureTitle:62
**isolated** · `in 0` · `out 0`
calls: none
called by: none

truncationNote:70
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SOURCES_SUMMARY:86
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SOURCES_TABLE_HEAD:88
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SOURCES_CLOSE:90
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 149 steps

### Syntax kinds

identifier 55

string_fragment 55

string 40

type_annotation 26

predefined_type 26

property_identifier 22

pair 21

export_statement 18

### Once only

program 1

call_expression 1

member_expression 1

arguments 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.35c662ee4988d9d2bf791125b434dfc2cccbae8a78ee73194923b26134b78f6d.generated.txt)

[root](#folder-docs) [configuration](#folder-docs-configuration) [strings](#folder-docs-configuration-strings)

## finding.strings.ts

- Subject: finding
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 66

Blank lines 14

Bytes 2930

Definitions 15

Exported 15

Callable 13

Call edges 0

leaf flow 10

isolated flow 5

Findings no anomalies

barePathFix:1
**leaf** · `in 1` · `out 0`
calls: none
called by: [conventionFix](38-Anatomy.GovLab-Docs#file-docs-core-formatters-finding-formatter-ts)

unlabeledFenceFix:8
**leaf** · `in 1` · `out 0`
calls: none
called by: [conventionFix](38-Anatomy.GovLab-Docs#file-docs-core-formatters-finding-formatter-ts)

findingLine:12
**leaf** · `in 1` · `out 0`
calls: none
called by: [formatFinding](38-Anatomy.GovLab-Docs#file-docs-core-formatters-finding-formatter-ts)

pathCollision:26
**leaf** · `in 1` · `out 0`
calls: none
called by: [emitCollisions](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-validation-coordinator-ts)

scriptSummary:34
**leaf** · `in 1` · `out 0`
calls: none
called by: [checkScripts](38-Anatomy.GovLab-Docs#file-docs-runtime-entrypoints-document-entrypoint-ts)

fixedDocument:38
**leaf** · `in 1` · `out 0`
calls: none
called by: [fixDocument](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-markdown-coordinator-ts)

fixSummary:42
**leaf** · `in 1` · `out 0`
calls: none
called by: [runFix](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-markdown-coordinator-ts)

deadScriptsFailure:46
**leaf** · `in 1` · `out 0`
calls: none
called by: [runValidate](38-Anatomy.GovLab-Docs#file-docs-runtime-entrypoints-document-entrypoint-ts)

strictFailure:50
**leaf** · `in 1` · `out 0`
calls: none
called by: [runValidate](38-Anatomy.GovLab-Docs#file-docs-runtime-entrypoints-document-entrypoint-ts)

validateSummary:54
**leaf** · `in 1` · `out 0`
calls: none
called by: [summaryLine](38-Anatomy.GovLab-Docs#file-docs-core-formatters-finding-formatter-ts)

UNTAGGED_FENCE_FIX:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

brokenPathText:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

deadScriptPath:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tallyPart:58
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SUMMARY_LABELS:62
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 177 steps

### Syntax kinds

identifier 79

string_fragment 51

type_annotation 38

predefined_type 38

template_substitution 26

required_parameter 25

string 18

pair 17

### Once only

program 1

as_expression 1

object 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.4ed3389b3e25c86caa9ccdb25919fcda48412baf7a667ccc2a52d6e1536644f5.generated.txt)

[root](#folder-docs) [configuration](#folder-docs-configuration) [strings](#folder-docs-configuration-strings)

## governance.strings.ts

- Subject: governance
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 19

Blank lines 6

Bytes 978

Definitions 7

Exported 7

Callable 6

Call edges 0

leaf flow 5

isolated flow 2

Findings no anomalies

historySmell:3
**leaf** · `in 1` · `out 0`
calls: none
called by: [textFindings](38-Anatomy.GovLab-Docs#file-docs-core-validators-manifest-prose-validator-ts)

hardcodedCount:7
**leaf** · `in 1` · `out 0`
calls: none
called by: [sectionFindings](38-Anatomy.GovLab-Docs#file-docs-core-validators-manifest-prose-validator-ts)

unresolvedPrinciple:11
**leaf** · `in 1` · `out 0`
calls: none
called by: [principleFindings](38-Anatomy.GovLab-Docs#file-docs-core-validators-governance-validator-ts)

conflictingPrinciples:15
**leaf** · `in 1` · `out 0`
calls: none
called by: [principleFindings](38-Anatomy.GovLab-Docs#file-docs-core-validators-governance-validator-ts)

unresolvedConcept:23
**leaf** · `in 1` · `out 0`
calls: none
called by: [governConcepts](38-Anatomy.GovLab-Docs#file-docs-core-validators-governance-validator-ts)

LEAD_HEADING:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ambiguousPrinciple:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 60 steps

### Syntax kinds

identifier 27

string_fragment 14

type_annotation 13

predefined_type 13

export_statement 7

lexical_declaration 7

variable_declarator 7

required_parameter 7

### Once only

program 1

string 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.e2ef54a51ec73a1e2f23b7da41a19c0c84cc8959ad63cd0faeaf4d7296b42d30.generated.txt)

[root](#folder-docs) [configuration](#folder-docs-configuration) [strings](#folder-docs-configuration-strings)

## graph.strings.ts

- Subject: graph
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 10

Blank lines 1

Bytes 248

Definitions 2

Exported 2

Callable 1

Call edges 0

isolated flow 1

leaf flow 1

Findings no anomalies

hookLabel:9
**leaf** · `in 1` · `out 0`
calls: none
called by: [classify](38-Anatomy.GovLab-Docs#file-docs-core-plugins-syntax-event-plugin-ts)

GRAPH_LABELS:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 17 steps

### Syntax kinds

string_fragment 6

identifier 5

pair 5

property_identifier 5

string 5

export_statement 2

lexical_declaration 2

variable_declarator 2

### Once only

program 1

as_expression 1

object 1

function_expression 1

formal_parameters 1

required_parameter 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.a752d6e1a5572003ad31f12356ff877cbe0251ba9781905177b740d0652986ac.generated.txt)

[root](#folder-docs) [configuration](#folder-docs-configuration) [strings](#folder-docs-configuration-strings)

## index.strings.ts

- Subject: index
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 77

Blank lines 15

Bytes 3733

Definitions 16

Exported 16

Callable 12

Call edges 0

leaf flow 9

isolated flow 7

Findings no anomalies

wroteFile:86
**leaf** · `in 2` · `out 0`
calls: none
called by: [runIndex](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-index-coordinator-ts), [runIndex](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-index-coordinator-ts)

reproduceNote:33
**leaf** · `in 1` · `out 0`
calls: none
called by: [renderIndexMarkdown](38-Anatomy.GovLab-Docs#file-docs-core-formatters-index-formatter-ts)

concernRow:52
**leaf** · `in 1` · `out 0`
calls: none
called by: [renderConcerns](38-Anatomy.GovLab-Docs#file-docs-core-formatters-index-formatter-ts)

indexSummary:60
**leaf** · `in 1` · `out 0`
calls: none
called by: [summaryOf](38-Anatomy.GovLab-Docs#file-docs-core-formatters-index-formatter-ts)

composeLine:70
**leaf** · `in 1` · `out 0`
calls: none
called by: [compositionLines](38-Anatomy.GovLab-Docs#file-docs-core-formatters-index-formatter-ts)

standaloneLine:74
**leaf** · `in 1` · `out 0`
calls: none
called by: [compositionLines](38-Anatomy.GovLab-Docs#file-docs-core-formatters-index-formatter-ts)

regeneratedIndex:78
**leaf** · `in 1` · `out 0`
calls: none
called by: [runIndex](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-index-coordinator-ts)

upToDate:82
**leaf** · `in 1` · `out 0`
calls: none
called by: [runIndex](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-index-coordinator-ts)

indexedCount:90
**leaf** · `in 1` · `out 0`
calls: none
called by: [runIndex](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-index-coordinator-ts)

GROUP_ROLES:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

INDEX_HEADINGS:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

INDEX_TEXT:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

INDEX_TABLES:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

composesPeers:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

inventoryRow:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

groupRow:56
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 191 steps

### Syntax kinds

identifier 75

string_fragment 71

type_annotation 42

property_identifier 41

predefined_type 40

template_substitution 28

escape_sequence 26

string 22

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.5574bc3d5035b0c3ad133ef98dc5a49cd9e45cbb76dfc3cf8cd4ab81230dcb25.generated.txt)

[root](#folder-docs) [configuration](#folder-docs-configuration) [strings](#folder-docs-configuration-strings)

## invocation.strings.ts

- Subject: invocation
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 79

Blank lines 13

Bytes 4059

Definitions 14

Exported 14

Callable 7

Call edges 0

isolated flow 12

leaf flow 2

Findings no anomalies

jobFailed:5
**leaf** · `in 1` · `out 0`
calls: none
called by: [superviseJob](38-Anatomy.GovLab-Docs#file-docs-core-adapters-shell-adapter-ts)

listFailed:9
**leaf** · `in 1` · `out 0`
calls: none
called by: [listModules](38-Anatomy.GovLab-Docs#file-docs-runtime-entrypoints-readme-entrypoint-ts)

jobTimedOut:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WORKSPACE_MAP_SUFFIX:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

chunkLabel:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parallelPlan:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parallelSummary:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DOCUMENT_USAGE:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

INVOCATION_USAGE:42
**isolated** · `in 0` · `out 0`
calls: none
called by: none

modeBanner:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

VERB_LABELS:48
**isolated** · `in 0` · `out 0`
calls: none
called by: none

INVOCATION_SUMMARIES:58
**isolated** · `in 0` · `out 0`
calls: none
called by: none

INVOCATION_FLAGS:69
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MODULE_POSITIONAL:92
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 156 steps

### Syntax kinds

string_fragment 58

property_identifier 55

identifier 49

string 39

pair 35

type_annotation 27

predefined_type 25

template_substitution 18

### Once only

program 1

binary_expression 1

number 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.97f471b6604639e5c6e6f38fb9d4d671b8d143970c6e6c70a10fb089104a4462.generated.txt)

[root](#folder-docs) [configuration](#folder-docs-configuration) [strings](#folder-docs-configuration-strings)

## location.strings.ts

- Subject: location
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 42

Blank lines 13

Bytes 2273

Definitions 14

Exported 14

Callable 14

Call edges 0

leaf flow 13

isolated flow 1

Findings no anomalies

unmarkedMember:1
**leaf** · `in 1` · `out 0`
calls: none
called by: [memberDefect](38-Anatomy.GovLab-Docs#file-docs-core-resolvers-location-resolver-ts)

unknownMember:5
**leaf** · `in 1` · `out 0`
calls: none
called by: [memberDefect](38-Anatomy.GovLab-Docs#file-docs-core-resolvers-location-resolver-ts)

missingConcern:9
**leaf** · `in 1` · `out 0`
calls: none
called by: [concernOwned](38-Anatomy.GovLab-Docs#file-docs-core-resolvers-location-resolver-ts)

unknownConcern:13
**leaf** · `in 1` · `out 0`
calls: none
called by: [concernOwned](38-Anatomy.GovLab-Docs#file-docs-core-resolvers-location-resolver-ts)

moduleConcern:17
**leaf** · `in 1` · `out 0`
calls: none
called by: [moduleOwned](38-Anatomy.GovLab-Docs#file-docs-core-resolvers-location-resolver-ts)

unresolvedOwner:21
**leaf** · `in 1` · `out 0`
calls: none
called by: [moduleOwned](38-Anatomy.GovLab-Docs#file-docs-core-resolvers-location-resolver-ts)

noConcernForm:25
**leaf** · `in 1` · `out 0`
calls: none
called by: [resolveForOwner](38-Anatomy.GovLab-Docs#file-docs-core-resolvers-location-resolver-ts)

boundaryForm:29
**leaf** · `in 1` · `out 0`
calls: none
called by: [formDefect](38-Anatomy.GovLab-Docs#file-docs-core-resolvers-location-resolver-ts)

notAuthored:33
**leaf** · `in 1` · `out 0`
calls: none
called by: [formDefect](38-Anatomy.GovLab-Docs#file-docs-core-resolvers-location-resolver-ts)

badName:37
**leaf** · `in 1` · `out 0`
calls: none
called by: [formDefect](38-Anatomy.GovLab-Docs#file-docs-core-resolvers-location-resolver-ts)

boundaryMisplaced:45
**leaf** · `in 1` · `out 0`
calls: none
called by: [docLocation](38-Anatomy.GovLab-Docs#file-docs-core-validators-location-validator-ts)

offLocation:49
**leaf** · `in 1` · `out 0`
calls: none
called by: [locationDefects](38-Anatomy.GovLab-Docs#file-docs-core-validators-location-validator-ts)

declaredDocFailure:53
**leaf** · `in 1` · `out 0`
calls: none
called by: [declaredDocLocation](38-Anatomy.GovLab-Docs#file-docs-core-resolvers-location-resolver-ts)

unknownForm:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 141 steps

### Syntax kinds

identifier 66

type_annotation 33

predefined_type 33

string_fragment 30

required_parameter 19

template_substitution 19

export_statement 14

lexical_declaration 14

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.48a91ec738e95e77e22b47e9d1a3b65624c5c4f9b3f37373de7ee1e9c0a8fe15.generated.txt)

[root](#folder-docs) [configuration](#folder-docs-configuration) [strings](#folder-docs-configuration-strings)

## manifest.strings.ts

- Subject: manifest
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 138

Blank lines 37

Bytes 7753

Definitions 38

Exported 38

Callable 36

Call edges 0

leaf flow 24

isolated flow 14

Findings no anomalies

computedField:49
**leaf** · `in 1` · `out 0`
calls: none
called by: [keyErrors](38-Anatomy.GovLab-Docs#file-docs-core-validators-manifest-validator-ts)

unknownKey:53
**leaf** · `in 1` · `out 0`
calls: none
called by: [keyErrors](38-Anatomy.GovLab-Docs#file-docs-core-validators-manifest-validator-ts)

deliverMode:77
**leaf** · `in 1` · `out 0`
calls: none
called by: [validate](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-package-plugin-ts)

missingDocsField:81
**leaf** · `in 1` · `out 0`
calls: none
called by: [coreErrors](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-readme-plugin-ts)

customDocsField:85
**leaf** · `in 1` · `out 0`
calls: none
called by: [extraError](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-readme-plugin-ts)

documentType:89
**leaf** · `in 1` · `out 0`
calls: none
called by: [typeErrors](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-document-plugin-ts)

documentConcern:93
**leaf** · `in 1` · `out 0`
calls: none
called by: [typeErrors](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-document-plugin-ts)

documentMember:97
**leaf** · `in 1` · `out 0`
calls: none
called by: [memberErrors](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-document-plugin-ts)

sectionHeading:101
**leaf** · `in 1` · `out 0`
calls: none
called by: [sectionErrors](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-document-plugin-ts)

sectionContent:105
**leaf** · `in 1` · `out 0`
calls: none
called by: [sectionErrors](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-document-plugin-ts)

documentBody:109
**leaf** · `in 1` · `out 0`
calls: none
called by: [bodyErrors](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-document-plugin-ts)

documentObject:113
**leaf** · `in 1` · `out 0`
calls: none
called by: [entryErrors](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-document-plugin-ts)

documentName:117
**leaf** · `in 1` · `out 0`
calls: none
called by: [entryErrors](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-document-plugin-ts)

documentSummary:121
**leaf** · `in 1` · `out 0`
calls: none
called by: [entryErrors](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-document-plugin-ts)

documentTitle:125
**leaf** · `in 1` · `out 0`
calls: none
called by: [optionalErrors](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-document-plugin-ts)

documentLead:129
**leaf** · `in 1` · `out 0`
calls: none
called by: [optionalErrors](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-document-plugin-ts)

duplicateDocument:133
**leaf** · `in 1` · `out 0`
calls: none
called by: [duplicateErrors](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-document-plugin-ts)

domainObject:137
**leaf** · `in 1` · `out 0`
calls: none
called by: [entryErrors](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-domain-plugin-ts)

unknownDomainMeta:141
**leaf** · `in 1` · `out 0`
calls: none
called by: [entryErrors](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-domain-plugin-ts)

unknownDomainSub:145
**leaf** · `in 1` · `out 0`
calls: none
called by: [entryErrors](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-domain-plugin-ts)

duplicateDomain:149
**leaf** · `in 1` · `out 0`
calls: none
called by: [duplicateErrors](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-domain-plugin-ts)

selfGovernedShape:153
**leaf** · `in 1` · `out 0`
calls: none
called by: [validate](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-governance-plugin-ts)

selfGovernedField:157
**leaf** · `in 1` · `out 0`
calls: none
called by: [validate](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-governance-plugin-ts)

moduleError:161
**leaf** · `in 1` · `out 0`
calls: none
called by: [validateAll](38-Anatomy.GovLab-Docs#file-docs-core-registries-manifest-registry-ts)

MANIFEST_ERRORS:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DOCS_FIELD_ERRORS:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

nonEmptyField:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

visibilityFlag:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

unknownVisibilityKey:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

relationshipShape:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

unknownSectionKey:57
**isolated** · `in 0` · `out 0`
calls: none
called by: none

unknownContract:61
**isolated** · `in 0` · `out 0`
calls: none
called by: none

unknownPrinciple:65
**isolated** · `in 0` · `out 0`
calls: none
called by: none

unknownSurface:69
**isolated** · `in 0` · `out 0`
calls: none
called by: none

unknownConcept:73
**isolated** · `in 0` · `out 0`
calls: none
called by: none

manifestErrorCount:165
**isolated** · `in 0` · `out 0`
calls: none
called by: none

manifestsValid:169
**isolated** · `in 0` · `out 0`
calls: none
called by: none

indentedError:173
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 398 steps

### Syntax kinds

identifier 174

string_fragment 93

type_annotation 86

predefined_type 86

required_parameter 50

template_substitution 50

export_statement 38

lexical_declaration 38

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.68a5d6f898bc63d04ba9293c8dc4f3766e84a853b5fb8261510d2036b2b586cd.generated.txt)

[root](#folder-docs) [configuration](#folder-docs-configuration) [strings](#folder-docs-configuration-strings)

## package.strings.ts

- Subject: package
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 79

Blank lines 19

Bytes 3938

Definitions 20

Exported 20

Callable 18

Call edges 0

leaf flow 14

isolated flow 6

Findings no anomalies

writtenLabel:66
**leaf** · `in 2` · `out 0`
calls: none
called by: [generateAll](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-document-coordinator-ts), [writeSpecs](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-document-coordinator-ts)

principleFinding:7
**leaf** · `in 1` · `out 0`
calls: none
called by: [ontologyMessages](38-Anatomy.GovLab-Docs#file-docs-core-validators-readme-validator-ts)

conceptFinding:11
**leaf** · `in 1` · `out 0`
calls: none
called by: [ontologyMessages](38-Anatomy.GovLab-Docs#file-docs-core-validators-readme-validator-ts)

declaredDocFinding:15
**leaf** · `in 1` · `out 0`
calls: none
called by: [ontologyMessages](38-Anatomy.GovLab-Docs#file-docs-core-validators-readme-validator-ts)

docsFieldFinding:25
**leaf** · `in 1` · `out 0`
calls: none
called by: [docsMessages](38-Anatomy.GovLab-Docs#file-docs-core-validators-readme-validator-ts)

docsIncomplete:34
**leaf** · `in 1` · `out 0`
calls: none
called by: [docsMessages](38-Anatomy.GovLab-Docs#file-docs-core-validators-readme-validator-ts)

entryUndeclared:42
**leaf** · `in 1` · `out 0`
calls: none
called by: [analyzabilityMessages](38-Anatomy.GovLab-Docs#file-docs-core-validators-barrel-validator-ts)

chartsStale:46
**leaf** · `in 1` · `out 0`
calls: none
called by: [staleChartsMessages](38-Anatomy.GovLab-Docs#file-docs-core-validators-figure-validator-ts)

noManifest:58
**leaf** · `in 1` · `out 0`
calls: none
called by: [writeOne](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-document-coordinator-ts)

noDocsBlock:62
**leaf** · `in 1` · `out 0`
calls: none
called by: [writeOne](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-document-coordinator-ts)

checkSummary:70
**leaf** · `in 1` · `out 0`
calls: none
called by: [reportChecks](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-document-coordinator-ts)

healedCount:74
**leaf** · `in 1` · `out 0`
calls: none
called by: [reportChecks](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-document-coordinator-ts)

generateSummary:78
**leaf** · `in 1` · `out 0`
calls: none
called by: [generateAll](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-document-coordinator-ts)

mermaidFence:96
**leaf** · `in 1` · `out 0`
calls: none
called by: [workspaceMapDoc](38-Anatomy.GovLab-Docs#file-docs-core-converters-dependency-converter-ts)

PACKAGE_TEXT:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

entryUnresolved:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

manifestMissing:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

duplicatePrinciple:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WORKSPACE_MAP:82
**isolated** · `in 0` · `out 0`
calls: none
called by: none

inventoryRow:92
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 227 steps

### Syntax kinds

identifier 108

string_fragment 53

type_annotation 53

predefined_type 53

required_parameter 35

template_substitution 35

export_statement 20

lexical_declaration 20

### Once only

program 1

array 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.fcad435479378d0e731305f2e0c69e88b1be6dd79be7ecbf9a1d7452a6166c6a.generated.txt)

[root](#folder-docs) [configuration](#folder-docs-configuration) [strings](#folder-docs-configuration-strings)

## readme.strings.ts

- Subject: readme
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 72

Blank lines 8

Bytes 3121

Definitions 9

Exported 9

Callable 4

Call edges 0

isolated flow 7

leaf flow 2

Findings no anomalies

chartsNote:61
**leaf** · `in 1` · `out 0`
calls: none
called by: [chartsLayer](38-Anatomy.GovLab-Docs#file-docs-core-formatters-readme-formatter-ts)

exampleLabel:78
**leaf** · `in 1` · `out 0`
calls: none
called by: [quickStartBlock](38-Anatomy.GovLab-Docs#file-docs-core-formatters-markdown-formatter-ts)

README_HEADINGS:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

README_SECTION_ALIASES:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

README_TEXT:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REPO_LABELS:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RELATION_LABELS:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

defaultInstall:65
**isolated** · `in 0` · `out 0`
calls: none
called by: none

metricsLine:69
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 104 steps

### Syntax kinds

string_fragment 55

string 44

pair 41

property_identifier 41

identifier 29

type_annotation 11

predefined_type 11

export_statement 9

### Once only

program 1

array_type 1

ternary_expression 1

binary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.ddbb4f2cd5bf032575fc142ce9d9a4acbf5bbc9fd7d5ad537480fb60b312dcc7.generated.txt)

[root](#folder-docs) [configuration](#folder-docs-configuration) [strings](#folder-docs-configuration-strings)

## reference.strings.ts

- Subject: reference
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 45

Blank lines 14

Bytes 2350

Definitions 15

Exported 15

Callable 15

Call edges 0

leaf flow 13

isolated flow 2

Findings no anomalies

unknownVerb:1
**leaf** · `in 1` · `out 0`
calls: none
called by: [unknownVerbAt](38-Anatomy.GovLab-Docs#file-docs-core-parsers-reference-parser-ts)

unsatisfiedClaim:9
**leaf** · `in 1` · `out 0`
calls: none
called by: [claimDefect](38-Anatomy.GovLab-Docs#file-docs-core-validators-reference-validator-ts)

unknownVerbResolved:13
**leaf** · `in 1` · `out 0`
calls: none
called by: [constructFindings](38-Anatomy.GovLab-Docs#file-docs-core-validators-reference-validator-ts)

missingPath:17
**leaf** · `in 1` · `out 0`
calls: none
called by: [detailFor](38-Anatomy.GovLab-Docs#file-docs-core-validators-reference-validator-ts)

emptyDirectory:21
**leaf** · `in 1` · `out 0`
calls: none
called by: [emptyDefect](38-Anatomy.GovLab-Docs#file-docs-core-validators-reference-validator-ts)

emptyFile:25
**leaf** · `in 1` · `out 0`
calls: none
called by: [emptyDefect](38-Anatomy.GovLab-Docs#file-docs-core-validators-reference-validator-ts)

notExported:29
**leaf** · `in 1` · `out 0`
calls: none
called by: [identDetail](38-Anatomy.GovLab-Docs#file-docs-core-validators-reference-validator-ts)

notDeclared:33
**leaf** · `in 1` · `out 0`
calls: none
called by: [identDetail](38-Anatomy.GovLab-Docs#file-docs-core-validators-reference-validator-ts)

notReferenced:37
**leaf** · `in 1` · `out 0`
calls: none
called by: [identDetail](38-Anatomy.GovLab-Docs#file-docs-core-validators-reference-validator-ts)

unresolvedOntologyRef:41
**leaf** · `in 1` · `out 0`
calls: none
called by: [ontologyFindings](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-validation-coordinator-ts)

unboundSlot:45
**leaf** · `in 1` · `out 0`
calls: none
called by: [slotFindings](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-validation-coordinator-ts)

missingTarget:49
**leaf** · `in 1` · `out 0`
calls: none
called by: [pathFindings](38-Anatomy.GovLab-Docs#file-docs-core-validators-manifest-prose-validator-ts)

symbolDrift:53
**leaf** · `in 1` · `out 0`
calls: none
called by: [pathFindings](38-Anatomy.GovLab-Docs#file-docs-core-validators-manifest-prose-validator-ts)

unknownClaim:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

hostCoupling:57
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 151 steps

### Syntax kinds

identifier 71

type_annotation 35

predefined_type 35

string_fragment 30

escape_sequence 22

template_substitution 21

required_parameter 20

export_statement 15

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.6a651c362c0fd599abe1b60c495a933392a2a99d80cbba167c4950d8ae233cb4.generated.txt)

[root](#folder-docs) [configuration](#folder-docs-configuration) [strings](#folder-docs-configuration-strings)

## system.strings.ts

- Subject: system
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 63

Blank lines 13

Bytes 3095

Definitions 14

Exported 14

Callable 7

Call edges 0

isolated flow 8

leaf flow 6

Findings no anomalies

viewTitle:40
**leaf** · `in 6` · `out 0`
calls: none
called by: [dataEntityDiagram](38-Anatomy.GovLab-Docs#file-docs-core-formatters-system-formatter-ts), [deploymentDiagram](38-Anatomy.GovLab-Docs#file-docs-core-formatters-system-formatter-ts), [dispatchDiagram](38-Anatomy.GovLab-Docs#file-docs-core-formatters-system-formatter-ts), [messageContractDiagram](38-Anatomy.GovLab-Docs#file-docs-core-formatters-system-formatter-ts), [securityDiagram](38-Anatomy.GovLab-Docs#file-docs-core-formatters-system-formatter-ts), [systemContextDiagram](38-Anatomy.GovLab-Docs#file-docs-core-formatters-system-formatter-ts)

systemTitle:36
**leaf** · `in 1` · `out 0`
calls: none
called by: [systemDoc](38-Anatomy.GovLab-Docs#file-docs-core-converters-system-converter-ts)

systemHardening:57
**leaf** · `in 1` · `out 0`
calls: none
called by: [renderSystem](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-system-coordinator-ts)

systemRegenerated:66
**leaf** · `in 1` · `out 0`
calls: none
called by: [runSystem](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-system-coordinator-ts)

systemUpToDate:70
**leaf** · `in 1` · `out 0`
calls: none
called by: [runSystem](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-system-coordinator-ts)

systemWrote:74
**leaf** · `in 1` · `out 0`
calls: none
called by: [runSystem](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-system-coordinator-ts)

SYSTEM_HEADINGS:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SYSTEM_DESCRIPTIONS:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SYSTEM_DOC:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RUNTIME_DEFERRED:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DISPATCH_TABLE:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ENFORCED_BY:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

securityLabel:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SYSTEM_VIEWS:48
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 120 steps

### Syntax kinds

identifier 45

string_fragment 37

string 26

pair 21

property_identifier 21

type_annotation 20

predefined_type 20

export_statement 14

### Once only

program 1

readonly_type 1

array_type 1

array 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.07b8684b5f9e56fef3dd1628d187303cbe8950ed440674f4e6ab7d2b65c2b0be.generated.txt)

[root](#folder-docs) [configuration](#folder-docs-configuration) [strings](#folder-docs-configuration-strings)

## template.strings.ts

- Subject: template
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 31

Blank lines 11

Bytes 1613

Definitions 12

Exported 12

Callable 9

Call edges 0

leaf flow 7

isolated flow 5

Findings no anomalies

notActivity:8
**leaf** · `in 1` · `out 0`
calls: none
called by: [composedName](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-template-coordinator-ts)

brokenName:12
**leaf** · `in 1` · `out 0`
calls: none
called by: [assertName](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-template-coordinator-ts)

unplaceable:16
**leaf** · `in 1` · `out 0`
calls: none
called by: [locate](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-template-coordinator-ts)

concernHint:20
**leaf** · `in 1` · `out 0`
calls: none
called by: [hintFor](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-template-coordinator-ts)

memberHint:24
**leaf** · `in 1` · `out 0`
calls: none
called by: [hintFor](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-template-coordinator-ts)

alreadyExists:28
**leaf** · `in 1` · `out 0`
calls: none
called by: [runNew](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-template-coordinator-ts)

created:32
**leaf** · `in 1` · `out 0`
calls: none
called by: [runNew](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-template-coordinator-ts)

unknownForm:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MISSING_SUBJECT:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

placeholderSummary:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MODULE_BODY:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DEFAULT_BODY:42
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 108 steps

### Syntax kinds

identifier 51

type_annotation 24

predefined_type 24

string_fragment 22

required_parameter 15

template_substitution 15

export_statement 12

lexical_declaration 12

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.6592707fa12e8bd7e91717957f4a4b83c3b9c605a436695d3708307ff30934d1.generated.txt)

[root](#folder-docs)

## core

A **container** holding **165** files, **9846** lines of code, **2456** definitions and **882** call edges.

### Stats

Files 165

Lines of code 9846

Blank lines 1086

Bytes 417352

Definitions 2456

Exported 967

Callable 961

Call edges 882

isolated flow 1764

entry flow 245

leaf flow 229

relay flow 218

Findings no anomalies

### Folders

[adapters](#folder-docs-core-adapters)

A **concern** on the **infrastructure** layer holding **4** files, **178** lines of code, **54** definitions and **22** call edges.

[analyzers](#folder-docs-core-analyzers)

A **concern** on the **processing** layer holding **16** files, **1375** lines of code, **370** definitions and **109** call edges.

[caches](#folder-docs-core-caches)

A **concern** on the **infrastructure** layer holding **1** file, **95** lines of code, **23** definitions and **6** call edges.

[classifiers](#folder-docs-core-classifiers)

A **concern** on the **application** layer holding **1** file, **21** lines of code, **5** definitions and **1** call edge.

[converters](#folder-docs-core-converters)

A **concern** on the **processing** layer holding **9** files, **507** lines of code, **126** definitions and **29** call edges.

[coordinators](#folder-docs-core-coordinators)

A **concern** on the **application** layer holding **11** files, **775** lines of code, **177** definitions and **103** call edges.

[counters](#folder-docs-core-counters)

A **concern** on the **operations** layer holding **2** files, **50** lines of code, **18** definitions and **2** call edges.

[factories](#folder-docs-core-factories)

A **concern** on the **infrastructure** layer holding **8** files, **679** lines of code, **156** definitions and **53** call edges.

[formatters](#folder-docs-core-formatters)

A **concern** on the **processing** layer holding **15** files, **1097** lines of code, **259** definitions and **123** call edges.

[lexers](#folder-docs-core-lexers)

A **concern** on the **processing** layer holding **2** files, **127** lines of code, **32** definitions and **6** call edges.

[loaders](#folder-docs-core-loaders)

A **concern** on the **infrastructure** layer holding **11** files, **460** lines of code, **136** definitions and **44** call edges.

[matchers](#folder-docs-core-matchers)

A **concern** on the **processing** layer holding **1** file, **25** lines of code, **8** definitions and **1** call edge.

[normalizers](#folder-docs-core-normalizers)

A **concern** on the **processing** layer holding **2** files, **129** lines of code, **47** definitions and **10** call edges.

[parsers](#folder-docs-core-parsers)

A **concern** on the **processing** layer holding **10** files, **859** lines of code, **240** definitions and **68** call edges.

[persistence](#folder-docs-core-persistence)

A **concern** on the **infrastructure** layer holding **2** files, **79** lines of code, **17** definitions and **6** call edges.

[plugins](#folder-docs-core-plugins)

A **concern** on the **infrastructure** layer holding **29** files, **1355** lines of code, **300** definitions and **118** call edges.

[predicates](#folder-docs-core-predicates)

A **concern** on the **infrastructure** layer holding **9** files, **151** lines of code, **40** definitions and **9** call edges.

[registries](#folder-docs-core-registries)

A **concern** on the **infrastructure** layer holding **1** file, **100** lines of code, **30** definitions and **10** call edges.

[reporters](#folder-docs-core-reporters)

A **concern** on the **operations** layer holding **2** files, **16** lines of code, **4** definitions and **3** call edges.

[resolvers](#folder-docs-core-resolvers)

A **concern** on the **infrastructure** layer holding **4** files, **347** lines of code, **86** definitions and **26** call edges.

[sanitizers](#folder-docs-core-sanitizers)

A **concern** on the **processing** layer holding **1** file, **81** lines of code, **23** definitions and **2** call edges.

[schedulers](#folder-docs-core-schedulers)

A **concern** on the **runtime** layer holding **1** file, **28** lines of code, **9** definitions and **0** call edges.

[selectors](#folder-docs-core-selectors)

A **concern** on the **application** layer holding **7** files, **312** lines of code, **83** definitions and **17** call edges.

[stores](#folder-docs-core-stores)

A **concern** on the **application** layer holding **1** file, **30** lines of code, **12** definitions and **0** call edges.

[validators](#folder-docs-core-validators)

A **concern** on the **processing** layer holding **14** files, **835** lines of code, **171** definitions and **109** call edges.

[visitors](#folder-docs-core-visitors)

A **concern** on the **processing** layer holding **1** file, **135** lines of code, **30** definitions and **5** call edges.

[root](#folder-docs) [core](#folder-docs-core)

## adapters

A **concern** on the **infrastructure** layer holding **4** files, **178** lines of code, **54** definitions and **22** call edges.

### Stats

Files 4

Lines of code 178

Blank lines 25

Bytes 8109

Definitions 54

Exported 15

Callable 22

Call edges 22

isolated flow 39

leaf flow 8

relay flow 4

entry flow 3

Findings no anomalies

the folder's walk 795 steps

### Files

[diagram.adapter.ts](#file-docs-core-adapters-diagram-adapter-ts)

- Subject: diagram
- Concern: adapter
- Layer: infrastructure
- 58 lines of code
- 16 definitions
- 5 call edges

[markdown.adapter.ts](#file-docs-core-adapters-markdown-adapter-ts)

- Subject: markdown
- Concern: adapter
- Layer: infrastructure
- 14 lines of code
- 7 definitions
- 0 call edges

[shell.adapter.ts](#file-docs-core-adapters-shell-adapter-ts)

- Subject: shell
- Concern: adapter
- Layer: infrastructure
- 44 lines of code
- 12 definitions
- 3 call edges

[vcs.adapter.ts](#file-docs-core-adapters-vcs-adapter-ts)

- Subject: vcs
- Concern: adapter
- Layer: infrastructure
- 62 lines of code
- 19 definitions
- 14 call edges

[root](#folder-docs) [core](#folder-docs-core) [adapters](#folder-docs-core-adapters)

## diagram.adapter.ts

- Subject: diagram
- Concern: adapter
- Layer: infrastructure

### Stats

Files 1

Lines of code 58

Blank lines 8

Bytes 2486

Definitions 16

Exported 3

Callable 7

Call edges 5

isolated flow 10

leaf flow 3

relay flow 2

entry flow 1

Findings no anomalies

messageOf:44
**leaf** · `in 2` · `out 0`
calls: none
called by: [createMermaidParser](38-Anatomy.GovLab-Docs#file-docs-core-adapters-diagram-adapter-ts), [parse](38-Anatomy.GovLab-Docs#file-docs-core-adapters-diagram-adapter-ts)

createMermaidParser:48
**relay** · `in 1` · `out 2`
calls: [loadParser](38-Anatomy.GovLab-Docs#file-docs-core-adapters-diagram-adapter-ts), [messageOf](38-Anatomy.GovLab-Docs#file-docs-core-adapters-diagram-adapter-ts)
called by: [check](38-Anatomy.GovLab-Docs#file-docs-core-validators-diagram-validator-ts)

loadParser:30
**relay** · `in 1` · `out 1`
calls: [installGlobals](38-Anatomy.GovLab-Docs#file-docs-core-adapters-diagram-adapter-ts)
called by: [createMermaidParser](38-Anatomy.GovLab-Docs#file-docs-core-adapters-diagram-adapter-ts)

installGlobals:15
**leaf** · `in 1` · `out 0`
calls: none
called by: [loadParser](38-Anatomy.GovLab-Docs#file-docs-core-adapters-diagram-adapter-ts)

firstLine:39
**leaf** · `in 1` · `out 0`
calls: none
called by: [parse](38-Anatomy.GovLab-Docs#file-docs-core-adapters-diagram-adapter-ts)

parse:54
**entry** · `in 0` · `out 2`
calls: [firstLine](38-Anatomy.GovLab-Docs#file-docs-core-adapters-diagram-adapter-ts), [messageOf](38-Anatomy.GovLab-Docs#file-docs-core-adapters-diagram-adapter-ts)
called by: none

GLOBAL_KEYS:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BLANK_PAGE:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LINE_BREAK:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

loaded:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

noop:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

view:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ default: mermaid }:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ default: elkLayouts }:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lineBreak:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

mermaid:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 220 steps

### Syntax kinds

identifier 86

property_identifier 36

arguments 26

call_expression 25

string 21

member_expression 21

string_fragment 20

lexical_declaration 15

### Once only

program 1

readonly_type 1

array_type 1

array 1

escape_sequence 1

object_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.21e33c48ba50ebd665bfa263b90be0ec99f2969f57802b02c24b13907203dca1.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [adapters](#folder-docs-core-adapters)

## markdown.adapter.ts

- Subject: markdown
- Concern: adapter
- Layer: infrastructure

### Stats

Files 1

Lines of code 14

Blank lines 4

Bytes 689

Definitions 7

Exported 1

Callable 2

Call edges 0

isolated flow 7

Findings no anomalies

OVERRIDES_KEY:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MARKDOWN_PARSER:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

resolveOptions:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

resolved:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

base:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

OPTIONS:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

formatMarkdown:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 66 steps

### Syntax kinds

identifier 28

lexical_declaration 7

variable_declarator 7

call_expression 6

arguments 6

string 5

string_fragment 5

property_identifier 5

### Once only

program 1

nested_type_identifier 1

arrow_function 1

array_pattern 1

binary_expression 1

object 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.e5b1d7bbf1f607eb5c7d8b670df19b133bc36172da643c008b8ef05f5b94a708.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [adapters](#folder-docs-core-adapters)

## shell.adapter.ts

- Subject: shell
- Concern: adapter
- Layer: infrastructure

### Stats

Files 1

Lines of code 44

Blank lines 3

Bytes 1900

Definitions 12

Exported 9

Callable 4

Call edges 3

isolated flow 10

leaf flow 1

relay flow 1

Findings no anomalies

settle:23
**leaf** · `in 2` · `out 0`
calls: none
called by: [superviseJob](38-Anatomy.GovLab-Docs#file-docs-core-adapters-shell-adapter-ts), [superviseJob](38-Anatomy.GovLab-Docs#file-docs-core-adapters-shell-adapter-ts)

superviseJob:15
**relay** · `in 1` · `out 3`
calls: [jobFailed](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-invocation-strings-ts), [settle](38-Anatomy.GovLab-Docs#file-docs-core-adapters-shell-adapter-ts), [settle](38-Anatomy.GovLab-Docs#file-docs-core-adapters-shell-adapter-ts)
called by: [runPackageJob](38-Anatomy.GovLab-Docs#file-docs-runtime-entrypoints-readme-entrypoint-ts)

TIMEOUT_CODE:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FAILURE_CODE:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

KILL_SIGNAL:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

runInherited:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

outcome:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

child:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

chunks:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

state:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

collect:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

timer:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 190 steps

### Syntax kinds

identifier 76

property_identifier 35

member_expression 27

arguments 21

call_expression 20

string 15

expression_statement 15

string_fragment 14

### Once only

program 1

readonly_type 1

spread_element 1

generic_type 1

type_arguments 1

new_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.eeb0a0f3c02be0c2520ebb1a0a1053453cc650157fb72cecba18e1f1a0045d06.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [adapters](#folder-docs-core-adapters)

## vcs.adapter.ts

- Subject: vcs
- Concern: adapter
- Layer: infrastructure

### Stats

Files 1

Lines of code 62

Blank lines 10

Bytes 3034

Definitions 19

Exported 2

Callable 9

Call edges 14

isolated flow 12

leaf flow 4

entry flow 2

relay flow 1

Findings no anomalies

vcsQuery:15
**leaf** · `in 6` · `out 0`
calls: none
called by: [deriveRepoMetrics](38-Anatomy.GovLab-Docs#file-docs-core-adapters-vcs-adapter-ts), [gitMetrics](38-Anatomy.GovLab-Docs#file-docs-core-adapters-vcs-adapter-ts), [gitMetrics](38-Anatomy.GovLab-Docs#file-docs-core-adapters-vcs-adapter-ts), [gitMetrics](38-Anatomy.GovLab-Docs#file-docs-core-adapters-vcs-adapter-ts), [gitMetrics](38-Anatomy.GovLab-Docs#file-docs-core-adapters-vcs-adapter-ts), [gitMetrics](38-Anatomy.GovLab-Docs#file-docs-core-adapters-vcs-adapter-ts)

optionalField:44
**leaf** · `in 4` · `out 0`
calls: none
called by: [gitMetrics](38-Anatomy.GovLab-Docs#file-docs-core-adapters-vcs-adapter-ts), [gitMetrics](38-Anatomy.GovLab-Docs#file-docs-core-adapters-vcs-adapter-ts), [gitMetrics](38-Anatomy.GovLab-Docs#file-docs-core-adapters-vcs-adapter-ts), [gitMetrics](38-Anatomy.GovLab-Docs#file-docs-core-adapters-vcs-adapter-ts)

linesOf:20
**leaf** · `in 2` · `out 0`
calls: none
called by: [gitMetrics](38-Anatomy.GovLab-Docs#file-docs-core-adapters-vcs-adapter-ts), [gitMetrics](38-Anatomy.GovLab-Docs#file-docs-core-adapters-vcs-adapter-ts)

fileMetrics:48
**relay** · `in 1` · `out 1`
calls: [languageBuckets](38-Anatomy.GovLab-Docs#file-docs-core-adapters-vcs-adapter-ts)
called by: [gitMetrics](38-Anatomy.GovLab-Docs#file-docs-core-adapters-vcs-adapter-ts)

languageBuckets:34
**leaf** · `in 1` · `out 0`
calls: none
called by: [fileMetrics](38-Anatomy.GovLab-Docs#file-docs-core-adapters-vcs-adapter-ts)

gitMetrics:52
**entry** · `in 0` · `out 12`
calls: [fileMetrics](38-Anatomy.GovLab-Docs#file-docs-core-adapters-vcs-adapter-ts), [linesOf](38-Anatomy.GovLab-Docs#file-docs-core-adapters-vcs-adapter-ts), [linesOf](38-Anatomy.GovLab-Docs#file-docs-core-adapters-vcs-adapter-ts), [optionalField](38-Anatomy.GovLab-Docs#file-docs-core-adapters-vcs-adapter-ts), [optionalField](38-Anatomy.GovLab-Docs#file-docs-core-adapters-vcs-adapter-ts), [optionalField](38-Anatomy.GovLab-Docs#file-docs-core-adapters-vcs-adapter-ts), [optionalField](38-Anatomy.GovLab-Docs#file-docs-core-adapters-vcs-adapter-ts), [vcsQuery](38-Anatomy.GovLab-Docs#file-docs-core-adapters-vcs-adapter-ts), [vcsQuery](38-Anatomy.GovLab-Docs#file-docs-core-adapters-vcs-adapter-ts), [vcsQuery](38-Anatomy.GovLab-Docs#file-docs-core-adapters-vcs-adapter-ts), [vcsQuery](38-Anatomy.GovLab-Docs#file-docs-core-adapters-vcs-adapter-ts), [vcsQuery](38-Anatomy.GovLab-Docs#file-docs-core-adapters-vcs-adapter-ts)
called by: none

deriveRepoMetrics:66
**entry** · `in 0` · `out 1`
calls: [vcsQuery](38-Anatomy.GovLab-Docs#file-docs-core-adapters-vcs-adapter-ts)
called by: none

LINE_BREAK:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EXTENSION_OFFSET:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

result:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

extensionOf:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

byCountThenName:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

byCount:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

counts:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

extension:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

top:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

authors:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

commits:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

metrics:70
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 319 steps

### Syntax kinds

identifier 143

arguments 38

property_identifier 38

call_expression 36

member_expression 32

type_annotation 21

lexical_declaration 20

variable_declarator 20

### Once only

program 1

escape_sequence 1

shorthand_property_identifier 1

type_arguments 1

for_in_statement 1

expression_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.6e13e0a43f4506e96acbb48fd56a3a9b1063cdd03f214b66c6610baf805c3913.generated.txt)

[root](#folder-docs) [core](#folder-docs-core)

## analyzers

A **concern** on the **processing** layer holding **16** files, **1375** lines of code, **370** definitions and **109** call edges.

### Stats

Files 16

Lines of code 1375

Blank lines 149

Bytes 58256

Definitions 370

Exported 86

Callable 129

Call edges 109

isolated flow 282

leaf flow 32

relay flow 30

entry flow 26

Findings no anomalies

the folder's walk 6124 steps

### Files

[code.go.analyzer.ts](#file-docs-core-analyzers-code-go-analyzer-ts)

- Subject: code
- Concern: analyzer
- Variant: go
- Layer: processing
- 101 lines of code
- 27 definitions
- 10 call edges

[definition.analyzer.ts](#file-docs-core-analyzers-definition-analyzer-ts)

- Subject: definition
- Concern: analyzer
- Layer: processing
- 146 lines of code
- 35 definitions
- 10 call edges

[diagram.analyzer.ts](#file-docs-core-analyzers-diagram-analyzer-ts)

- Subject: diagram
- Concern: analyzer
- Layer: processing
- 84 lines of code
- 27 definitions
- 5 call edges

[document.analyzer.ts](#file-docs-core-analyzers-document-analyzer-ts)

- Subject: document
- Concern: analyzer
- Layer: processing
- 138 lines of code
- 28 definitions
- 22 call edges

[drift.analyzer.ts](#file-docs-core-analyzers-drift-analyzer-ts)

- Subject: drift
- Concern: analyzer
- Layer: processing
- 38 lines of code
- 10 definitions
- 4 call edges

[graph.analyzer.ts](#file-docs-core-analyzers-graph-analyzer-ts)

- Subject: graph
- Concern: analyzer
- Layer: processing
- 89 lines of code
- 25 definitions
- 0 call edges

[invocation.analyzer.ts](#file-docs-core-analyzers-invocation-analyzer-ts)

- Subject: invocation
- Concern: analyzer
- Layer: processing
- 62 lines of code
- 16 definitions
- 0 call edges

[location.analyzer.ts](#file-docs-core-analyzers-location-analyzer-ts)

- Subject: location
- Concern: analyzer
- Layer: processing
- 16 lines of code
- 3 definitions
- 0 call edges

[machine.analyzer.ts](#file-docs-core-analyzers-machine-analyzer-ts)

- Subject: machine
- Concern: analyzer
- Layer: processing
- 77 lines of code
- 18 definitions
- 2 call edges

[markdown.analyzer.ts](#file-docs-core-analyzers-markdown-analyzer-ts)

- Subject: markdown
- Concern: analyzer
- Layer: processing
- 75 lines of code
- 31 definitions
- 5 call edges

[orchestration.analyzer.ts](#file-docs-core-analyzers-orchestration-analyzer-ts)

- Subject: orchestration
- Concern: analyzer
- Layer: processing
- 137 lines of code
- 36 definitions
- 5 call edges

[package.analyzer.ts](#file-docs-core-analyzers-package-analyzer-ts)

- Subject: package
- Concern: analyzer
- Layer: processing
- 79 lines of code
- 23 definitions
- 12 call edges

[reference.analyzer.ts](#file-docs-core-analyzers-reference-analyzer-ts)

- Subject: reference
- Concern: analyzer
- Layer: processing
- 116 lines of code
- 32 definitions
- 17 call edges

[surface.analyzer.ts](#file-docs-core-analyzers-surface-analyzer-ts)

- Subject: surface
- Concern: analyzer
- Layer: processing
- 133 lines of code
- 35 definitions
- 9 call edges

[text.analyzer.ts](#file-docs-core-analyzers-text-analyzer-ts)

- Subject: text
- Concern: analyzer
- Layer: processing
- 30 lines of code
- 9 definitions
- 2 call edges

[vocabulary.analyzer.ts](#file-docs-core-analyzers-vocabulary-analyzer-ts)

- Subject: vocabulary
- Concern: analyzer
- Layer: processing
- 54 lines of code
- 15 definitions
- 6 call edges

[root](#folder-docs) [core](#folder-docs-core) [analyzers](#folder-docs-core-analyzers)

## code.go.analyzer.ts

- Subject: code
- Concern: analyzer
- Variant: go
- Layer: processing

### Stats

Files 1

Lines of code 101

Blank lines 15

Bytes 4238

Definitions 27

Exported 7

Callable 13

Call edges 10

isolated flow 17

entry flow 6

leaf flow 2

relay flow 2

Findings no anomalies

funcId:12
**relay** · `in 3` · `out 1`
calls: [nodeId](38-Anatomy.GovLab-Docs#file-docs-core-normalizers-diagram-normalizer-ts)
called by: [#collaborator](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-code-go-analyzer-ts), [#internalCall](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-code-go-analyzer-ts), [#internalCall](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-code-go-analyzer-ts)

seedFuncs:103
**relay** · `in 1` · `out 1`
calls: [isUpperStart](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-code-go-analyzer-ts)
called by: [buildGoGraph](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-code-go-analyzer-ts)

labelOf:16
**leaf** · `in 1` · `out 0`
calls: none
called by: [seed](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-code-go-analyzer-ts)

isUpperStart:98
**leaf** · `in 1` · `out 0`
calls: none
called by: [seedFuncs](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-code-go-analyzer-ts)

#internalCall:69
**entry** · `in 0` · `out 2`
calls: [funcId](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-code-go-analyzer-ts), [funcId](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-code-go-analyzer-ts)
called by: none

indexGoFiles:83
**entry** · `in 0` · `out 2`
calls: [lineAt](38-Anatomy.GovLab-Docs#file-docs-core-lexers-code-go-lexer-ts), [parseFuncs](38-Anatomy.GovLab-Docs#file-docs-core-parsers-code-go-parser-ts)
called by: none

seed:27
**entry** · `in 0` · `out 1`
calls: [labelOf](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-code-go-analyzer-ts)
called by: none

#walk:42
**entry** · `in 0` · `out 1`
calls: [callsIn](38-Anatomy.GovLab-Docs#file-docs-core-parsers-code-go-parser-ts)
called by: none

#collaborator:60
**entry** · `in 0` · `out 1`
calls: [funcId](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-code-go-analyzer-ts)
called by: none

buildGoGraph:109
**entry** · `in 0` · `out 1`
calls: [seedFuncs](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-code-go-analyzer-ts)
called by: none

MIN_QUALIFIER_LEN:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GoGraphBuilder:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

#context:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

constructor:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

id:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

#sourceOf:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

#handleCall:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

target:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

cid:64
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ store }:70
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tid:71
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fileSrc:84
**isolated** · `in 0` · `out 0`
calls: none
called by: none

funcMap:85
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sanitized:87
**isolated** · `in 0` · `out 0`
calls: none
called by: none

first:99
**isolated** · `in 0` · `out 0`
calls: none
called by: none

store:110
**isolated** · `in 0` · `out 0`
calls: none
called by: none

builder:111
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 474 steps

### Syntax kinds

identifier 168

property_identifier 80

member_expression 68

arguments 50

call_expression 46

type_annotation 34

pair 24

statement_block 23

### Once only

program 1

ternary_expression 1

class_declaration 1

class_body 1

public_field_definition 1

assignment_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.79cc12fc38397848ee9b2b7ae2254c74ca1470f615b1fb787546a605d30086a2.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [analyzers](#folder-docs-core-analyzers)

## definition.analyzer.ts

- Subject: definition
- Concern: analyzer
- Layer: processing

### Stats

Files 1

Lines of code 146

Blank lines 17

Bytes 6525

Definitions 35

Exported 8

Callable 16

Call edges 10

isolated flow 26

leaf flow 4

entry flow 3

relay flow 2

Findings no anomalies

declName:36
**leaf** · `in 3` · `out 0`
calls: none
called by: [declId](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-definition-analyzer-ts), [exportedTypeDecls](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-definition-analyzer-ts), [nodeForDecl](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-definition-analyzer-ts)

declId:40
**relay** · `in 1` · `out 2`
calls: [declName](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-definition-analyzer-ts), [nodeId](38-Anatomy.GovLab-Docs#file-docs-core-normalizers-diagram-normalizer-ts)
called by: [collectTypeDecls](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-definition-analyzer-ts)

exportedTypeDecls:117
**relay** · `in 1` · `out 1`
calls: [declName](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-definition-analyzer-ts)
called by: [collectTypeDecls](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-definition-analyzer-ts)

kindOfDecl:12
**leaf** · `in 1` · `out 0`
calls: none
called by: [nodeForDecl](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-definition-analyzer-ts)

memberNames:44
**leaf** · `in 1` · `out 0`
calls: none
called by: [nodeForDecl](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-definition-analyzer-ts)

clauseEdges:66
**leaf** · `in 1` · `out 0`
calls: none
called by: [heritageEdges](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-definition-analyzer-ts)

nodeForDecl:105
**entry** · `in 0` · `out 4`
calls: [declName](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-definition-analyzer-ts), [kindOfDecl](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-definition-analyzer-ts), [memberNames](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-definition-analyzer-ts), [relFromModules](38-Anatomy.GovLab-Docs#file-docs-core-resolvers-source-resolver-ts)
called by: none

collectTypeDecls:133
**entry** · `in 0` · `out 2`
calls: [declId](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-definition-analyzer-ts), [exportedTypeDecls](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-definition-analyzer-ts)
called by: none

heritageEdges:74
**entry** · `in 0` · `out 1`
calls: [clauseEdges](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-definition-analyzer-ts)
called by: none

EMPTY:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

isTypeDecl:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

typeDeclOf:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

target:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

collectRefs:52
**isolated** · `in 0` · `out 0`
calls: none
called by: none

out:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

targetIdFor:60
**isolated** · `in 0` · `out 0`
calls: none
called by: none

symbol:61
**isolated** · `in 0` · `out 0`
calls: none
called by: none

to:69
**isolated** · `in 0` · `out 0`
calls: none
called by: none

referenceRoots:81
**isolated** · `in 0` · `out 0`
calls: none
called by: none

members:88
**isolated** · `in 0` · `out 0`
calls: none
called by: none

referenceEdges:94
**isolated** · `in 0` · `out 0`
calls: none
called by: none

kind:95
**isolated** · `in 0` · `out 0`
calls: none
called by: none

targets:96
**isolated** · `in 0` · `out 0`
calls: none
called by: none

position:107
**isolated** · `in 0` · `out 0`
calls: none
called by: none

file:122
**isolated** · `in 0` · `out 0`
calls: none
called by: none

moduleSymbol:123
**isolated** · `in 0` · `out 0`
calls: none
called by: none

decl:128
**isolated** · `in 0` · `out 0`
calls: none
called by: none

deriveTypeGraph:149
**isolated** · `in 0` · `out 0`
calls: none
called by: none

barrels:150
**isolated** · `in 0` · `out 0`
calls: none
called by: none

program:154
**isolated** · `in 0` · `out 0`
calls: none
called by: none

checker:155
**isolated** · `in 0` · `out 0`
calls: none
called by: none

decls:156
**isolated** · `in 0` · `out 0`
calls: none
called by: none

nodes:157
**isolated** · `in 0` · `out 0`
calls: none
called by: none

edges:158
**isolated** · `in 0` · `out 0`
calls: none
called by: none

context:159
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 754 steps

### Syntax kinds

identifier 299

property_identifier 99

member_expression 85

arguments 76

call_expression 74

type_annotation 48

type_identifier 44

lexical_declaration 41

### Once only

program 1

template_string 1

undefined 1

generic_type 1

object_pattern 1

shorthand_property_identifier_pattern 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.2b5f862904d846bc65b0baa9a342a57e6c86928be0476f9d4e35cba27c9c26e1.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [analyzers](#folder-docs-core-analyzers)

## diagram.analyzer.ts

- Subject: diagram
- Concern: analyzer
- Layer: processing

### Stats

Files 1

Lines of code 84

Blank lines 11

Bytes 3425

Definitions 27

Exported 1

Callable 9

Call edges 5

isolated flow 22

entry flow 3

leaf flow 1

relay flow 1

Findings no anomalies

mermaidHardening:91
**relay** · `in 1` · `out 1`
calls: [mermaidBlocks](38-Anatomy.GovLab-Docs#file-docs-core-parsers-diagram-parser-ts)
called by: [analyzeSync](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-document-analyzer-ts)

trailingHasContent:16
**leaf** · `in 1` · `out 0`
calls: none
called by: [isStatementSeparator](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-diagram-analyzer-ts)

scanPlain:68
**entry** · `in 0` · `out 2`
calls: [parenDetail](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-diagram-strings-ts), [reservedDetail](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-diagram-strings-ts)
called by: none

isStatementSeparator:50
**entry** · `in 0` · `out 1`
calls: [trailingHasContent](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-diagram-analyzer-ts)
called by: none

scanChar:54
**entry** · `in 0` · `out 1`
calls: [nonAsciiDetail](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-diagram-strings-ts)
called by: none

RESERVED_IN_LABEL:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PARENS:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TRAILING_BLANKS:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DIRECTION_WORD:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BREAK_TAG:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MAX_ASCII:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BR_END_OFFSET:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

QUOTE:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

OPEN_ANGLE:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SEMICOLON:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MermaidLineScanner:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

hits:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

inQuote:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

line:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lineNo:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

constructor:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

scan:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

at:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

isHtmlBreak:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

char:55
**isolated** · `in 0` · `out 0`
calls: none
called by: none

code:56
**isolated** · `in 0` · `out 0`
calls: none
called by: none

push:86
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 330 steps

### Syntax kinds

identifier 107

property_identifier 61

member_expression 48

arguments 35

call_expression 31

type_annotation 29

string 27

predefined_type 25

### Once only

program 1

true 1

class_declaration 1

class_body 1

object 1

export_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.06f1c4c5aeac630e0c4dd156584d76c95b4ad6afcac0e14e8dee20f3a6dda1bf.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [analyzers](#folder-docs-core-analyzers)

## document.analyzer.ts

- Subject: document
- Concern: analyzer
- Layer: processing

### Stats

Files 1

Lines of code 138

Blank lines 12

Bytes 6777

Definitions 28

Exported 12

Callable 11

Call edges 22

isolated flow 18

relay flow 5

entry flow 4

leaf flow 1

Findings no anomalies

refScanOf:75
**relay** · `in 2` · `out 1`
calls: [refConstructs](38-Anatomy.GovLab-Docs#file-docs-core-validators-reference-validator-ts)
called by: [analyzeSync](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-document-analyzer-ts), [refFindings](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-validation-coordinator-ts)

structuralFindings:94
**relay** · `in 1` · `out 5`
calls: [agentSchemaFindings](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-document-analyzer-ts), [locationFindings](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-document-analyzer-ts), [sectionFindings](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-document-analyzer-ts), [spineFindings](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-document-analyzer-ts), [frontmatterSchema](38-Anatomy.GovLab-Docs#file-docs-core-validators-metadata-validator-ts)
called by: [analyzeSync](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-document-analyzer-ts)

sectionFindings:67
**relay** · `in 1` · `out 1`
calls: [offSchema](38-Anatomy.GovLab-Docs#file-docs-core-validators-section-validator-ts)
called by: [structuralFindings](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-document-analyzer-ts)

agentSchemaFindings:79
**relay** · `in 1` · `out 1`
calls: [frontmatterSchema](38-Anatomy.GovLab-Docs#file-docs-core-validators-metadata-validator-ts)
called by: [structuralFindings](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-document-analyzer-ts)

spineFindings:86
**relay** · `in 1` · `out 1`
calls: [validateSpine](38-Anatomy.GovLab-Docs#file-docs-core-validators-document-validator-ts)
called by: [structuralFindings](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-document-analyzer-ts)

locationFindings:53
**leaf** · `in 1` · `out 0`
calls: none
called by: [structuralFindings](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-document-analyzer-ts)

analyzeSync:109
**entry** · `in 0` · `out 7`
calls: [mermaidHardening](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-diagram-analyzer-ts), [refScanOf](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-document-analyzer-ts), [structuralFindings](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-document-analyzer-ts), [conventionHits](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-markdown-analyzer-ts), [brokenPaths](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-reference-analyzer-ts), [frontmatterFileRefs](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-reference-analyzer-ts), [bannedLanguage](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-vocabulary-analyzer-ts)
called by: none

locationEntryOf:123
**entry** · `in 0` · `out 3`
calls: [isBoundaryFilename](38-Anatomy.GovLab-Docs#file-docs-core-predicates-document-predicate-ts), [docStem](38-Anatomy.GovLab-Docs#file-docs-core-selectors-metadata-selector-ts), [stemParts](38-Anatomy.GovLab-Docs#file-docs-core-selectors-metadata-selector-ts)
called by: none

docMeta:35
**entry** · `in 0` · `out 2`
calls: [isHarnessOwned](38-Anatomy.GovLab-Docs#file-docs-core-predicates-document-predicate-ts), [isHostBoundary](38-Anatomy.GovLab-Docs#file-docs-core-predicates-document-predicate-ts)
called by: none

docNodeFor:136
**entry** · `in 0` · `out 1`
calls: [docNodeOf](38-Anatomy.GovLab-Docs#file-docs-core-converters-document-converter-ts)
called by: none

README_TYPE:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NAME_FIELD:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TYPE_FIELD:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CONCERN_FIELD:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MEMBER_DOT:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

POSIX_SEPARATOR:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GENERATED_SEGMENT:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

README_SUFFIX:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

relDoc:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ fields }:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

docFilename:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

schema:68
**isolated** · `in 0` · `out 0`
calls: none
called by: none

agentDir:80
**isolated** · `in 0` · `out 0`
calls: none
called by: none

profile:87
**isolated** · `in 0` · `out 0`
calls: none
called by: none

nameFindingFor:142
**isolated** · `in 0` · `out 0`
calls: none
called by: none

form:143
**isolated** · `in 0` · `out 0`
calls: none
called by: none

name:144
**isolated** · `in 0` · `out 0`
calls: none
called by: none

names:148
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 578 steps

### Syntax kinds

identifier 232

property_identifier 114

member_expression 79

call_expression 36

arguments 36

string 35

pair 35

import_specifier 34

### Once only

program 1

object_pattern 1

shorthand_property_identifier_pattern 1

arrow_function 1

optional_chain 1

number 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.a8d4e43502da3c2973980defb21d275f1cb360edd2f5685026a3089690b10105.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [analyzers](#folder-docs-core-analyzers)

## drift.analyzer.ts

- Subject: drift
- Concern: analyzer
- Layer: processing

### Stats

Files 1

Lines of code 38

Blank lines 4

Bytes 1635

Definitions 10

Exported 2

Callable 3

Call edges 4

isolated flow 7

entry flow 2

relay flow 1

Findings no anomalies

symbolDriftIn:33
**relay** · `in 1` · `out 1`
calls: [pathReferences](38-Anatomy.GovLab-Docs#file-docs-core-parsers-location-parser-ts)
called by: [pathFindings](38-Anatomy.GovLab-Docs#file-docs-core-validators-manifest-prose-validator-ts)

parseSymbolRef:11
**entry** · `in 0` · `out 2`
calls: [isExternalTarget](38-Anatomy.GovLab-Docs#file-docs-core-predicates-reference-predicate-ts), [isCodeFile](38-Anatomy.GovLab-Docs#file-docs-core-predicates-source-predicate-ts)
called by: none

driftForRef:21
**entry** · `in 0` · `out 1`
calls: [exportedNames](38-Anatomy.GovLab-Docs#file-docs-core-parsers-export-parser-ts)
called by: none

SYMBOL_SEPARATOR:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

hash:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

file:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

symbol:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parsed:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

resolved:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

hit:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 144 steps

### Syntax kinds

identifier 64

call_expression 13

arguments 13

member_expression 11

property_identifier 11

lexical_declaration 10

variable_declarator 10

type_annotation 10

### Once only

program 1

unary_expression 1

object 1

template_string 1

export_statement 1

array_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.76e1cab564dab69f28caf59c4d5bfc51f5b4f159f1c0d1a486c85825a5bdaae1.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [analyzers](#folder-docs-core-analyzers)

## graph.analyzer.ts

- Subject: graph
- Concern: analyzer
- Layer: processing

### Stats

Files 1

Lines of code 89

Blank lines 9

Bytes 3209

Definitions 25

Exported 4

Callable 6

Call edges 0

isolated flow 25

Findings no anomalies

VISITING:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DONE:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CYCLE_KEY_SEPARATOR:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NAME_EDGE_FIELDS:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CycleDetector:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

cycles:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

state:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

stack:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

seenCycle:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

constructor:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

visit:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

mark:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

recordCycle:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

cycle:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

key:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

resolveNodeEdges:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

dead:58
**isolated** · `in 0` · `out 0`
calls: none
called by: none

superseded:63
**isolated** · `in 0` · `out 0`
calls: none
called by: none

indexNodes:67
**isolated** · `in 0` · `out 0`
calls: none
called by: none

byName:71
**isolated** · `in 0` · `out 0`
calls: none
called by: none

duplicates:72
**isolated** · `in 0` · `out 0`
calls: none
called by: none

buildDocGraph:83
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ byName, duplicateNames }:84
**isolated** · `in 0` · `out 0`
calls: none
called by: none

edges:85
**isolated** · `in 0` · `out 0`
calls: none
called by: none

detector:86
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 349 steps

### Syntax kinds

identifier 108

property_identifier 74

member_expression 52

arguments 35

call_expression 30

type_identifier 20

type_annotation 19

lexical_declaration 17

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

class_declaration 1

class_body 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.fe03fa65cad7de3918a364d9428f97290cca683cfaefec928cdd6c4e9a5b0c5a.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [analyzers](#folder-docs-core-analyzers)

## invocation.analyzer.ts

- Subject: invocation
- Concern: analyzer
- Layer: processing

### Stats

Files 1

Lines of code 62

Blank lines 6

Bytes 2142

Definitions 16

Exported 14

Callable 6

Call edges 0

isolated flow 15

leaf flow 1

Findings no anomalies

adjacencyOf:7
**leaf** · `in 1` · `out 0`
calls: none
called by: [scopeOf](38-Anatomy.GovLab-Docs#file-docs-core-plugins-diagram-invocation-plugin-ts)

byId:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

adjacency:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

reachableFrom:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

order:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

visited:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

stack:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

id:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

incidentKeptEdges:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

selectWithinEdgeBudget:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

kept:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

edgeCount:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

added:48
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rootIds:58
**isolated** · `in 0` · `out 0`
calls: none
called by: none

roots:59
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[first]: 66

**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 256 steps

### Syntax kinds

identifier 107

member_expression 38

property_identifier 38

arguments 25

call_expression 22

predefined_type 21

type_annotation 19

required_parameter 17

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

while_statement 1

undefined 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.eb78da579c7eedb44d831720be861f19f1047cfad1ad991f5427874d361d7387.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [analyzers](#folder-docs-core-analyzers)

## location.analyzer.ts

- Subject: location
- Concern: analyzer
- Layer: processing

### Stats

Files 1

Lines of code 16

Blank lines 1

Bytes 741

Definitions 3

Exported 3

Callable 1

Call edges 0

isolated flow 3

Findings no anomalies

collidePaths:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

byPath:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

result:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 73 steps

### Syntax kinds

identifier 28

member_expression 9

property_identifier 9

arguments 6

import_specifier 5

required_parameter 5

call_expression 5

type_annotation 4

### Once only

program 1

export_statement 1

function_expression 1

readonly_type 1

new_expression 1

type_arguments 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.125b2a8b41badeecbf63a2db4b63ecb7fd87eb2ccce739fd3f2d9dd3994d994a.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [analyzers](#folder-docs-core-analyzers)

## machine.analyzer.ts

- Subject: machine
- Concern: analyzer
- Layer: processing

### Stats

Files 1

Lines of code 77

Blank lines 7

Bytes 3274

Definitions 18

Exported 5

Callable 7

Call edges 2

isolated flow 15

leaf flow 2

relay flow 1

Findings no anomalies

detectState:71
**relay** · `in 1` · `out 2`
calls: [initialState](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-machine-analyzer-ts), [transitionsIn](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-machine-analyzer-ts)
called by: [analyze](38-Anatomy.GovLab-Docs#file-docs-core-plugins-code-typescript-plugin-ts)

initialState:34
**leaf** · `in 1` · `out 0`
calls: none
called by: [detectState](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-machine-analyzer-ts)

transitionsIn:51
**leaf** · `in 1` · `out 0`
calls: none
called by: [detectState](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-machine-analyzer-ts)

compareCandidates:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

keyTextOf:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

transitionOf:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

from:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

value:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

stateTypes:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

members:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

name:42
**isolated** · `in 0` · `out 0`
calls: none
called by: none

out:56
**isolated** · `in 0` · `out 0`
calls: none
called by: none

props:57
**isolated** · `in 0` · `out 0`
calls: none
called by: none

transition:59
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sources:72
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[first]: 73

**isolated** · `in 0` · `out 0`
calls: none
called by: none

states:77
**isolated** · `in 0` · `out 0`
calls: none
called by: none

seen:78
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 359 steps

### Syntax kinds

identifier 144

property_identifier 60

member_expression 52

arguments 36

call_expression 34

type_annotation 20

lexical_declaration 19

variable_declarator 19

### Once only

program 1

template_string 1

readonly_type 1

for_in_statement 1

export_statement 1

array_pattern 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.7ae3226db44faec29d23d67c803a6bdcdf58a6b6a73d29463aa1d738b6800202.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [analyzers](#folder-docs-core-analyzers)

## markdown.analyzer.ts

- Subject: markdown
- Concern: analyzer
- Layer: processing

### Stats

Files 1

Lines of code 75

Blank lines 8

Bytes 3204

Definitions 31

Exported 6

Callable 6

Call edges 5

isolated flow 26

entry flow 2

leaf flow 2

relay flow 1

Findings no anomalies

conventionHits:74
**leaf** · `in 2` · `out 0`
calls: none
called by: [analyzeSync](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-document-analyzer-ts), [textFindings](38-Anatomy.GovLab-Docs#file-docs-core-validators-manifest-prose-validator-ts)

barePathHits:42
**relay** · `in 1` · `out 1`
calls: [isProsePath](38-Anatomy.GovLab-Docs#file-docs-core-selectors-markdown-selector-ts)
called by: [feed](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-markdown-analyzer-ts)

langLabelHit:22
**leaf** · `in 1` · `out 0`
calls: none
called by: [fenceHit](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-markdown-analyzer-ts)

feed:60
**entry** · `in 0` · `out 3`
calls: [barePathHits](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-markdown-analyzer-ts), [blankMarkup](38-Anatomy.GovLab-Docs#file-docs-core-converters-markdown-converter-ts), [stepFence](38-Anatomy.GovLab-Docs#file-docs-core-parsers-markdown-parser-ts)
called by: none

fenceHit:34
**entry** · `in 0` · `out 1`
calls: [langLabelHit](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-markdown-analyzer-ts)
called by: none

CODE_LANGS:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FENCE_INTENTS:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BARE_FENCE:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LABEL_SEPARATOR:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fenceRunLength:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

char:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

run:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

space:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lang:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rest:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

colon:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

intent:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

info:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

span:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

token:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ConventionScanner:56
**isolated** · `in 0` · `out 0`
calls: none
called by: none

hits:57
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fence:58
**isolated** · `in 0` · `out 0`
calls: none
called by: none

trimmed:61
**isolated** · `in 0` · `out 0`
calls: none
called by: none

wasOpen:62
**isolated** · `in 0` · `out 0`
calls: none
called by: none

opened:64
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lines:75
**isolated** · `in 0` · `out 0`
calls: none
called by: none

start:76
**isolated** · `in 0` · `out 0`
calls: none
called by: none

mask:77
**isolated** · `in 0` · `out 0`
calls: none
called by: none

scanner:78
**isolated** · `in 0` · `out 0`
calls: none
called by: none

at:79
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 359 steps

### Syntax kinds

identifier 145

property_identifier 51

member_expression 37

arguments 35

call_expression 32

lexical_declaration 29

variable_declarator 29

type_annotation 22

### Once only

program 1

shorthand_property_identifier 1

class_declaration 1

class_body 1

method_definition 1

spread_element 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.acb4b3d20db0c3e9cb5e6541636b506184ebae0863ae430ad99c166562758dfc.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [analyzers](#folder-docs-core-analyzers)

## orchestration.analyzer.ts

- Subject: orchestration
- Concern: analyzer
- Layer: processing

### Stats

Files 1

Lines of code 137

Blank lines 17

Bytes 5848

Definitions 36

Exported 2

Callable 16

Call edges 5

isolated flow 29

leaf flow 4

entry flow 2

relay flow 1

Findings no anomalies

detectProtocol:148
**relay** · `in 1` · `out 1`
calls: [inPackageSources](38-Anatomy.GovLab-Docs#file-docs-core-selectors-program-selector-ts)
called by: [analyze](38-Anatomy.GovLab-Docs#file-docs-core-plugins-code-typescript-plugin-ts)

isNamedBinding:34
**leaf** · `in 1` · `out 0`
calls: none
called by: [functionBodyOf](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-orchestration-analyzer-ts)

boundFunction:38
**leaf** · `in 1` · `out 0`
calls: none
called by: [functionBodyOf](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-orchestration-analyzer-ts)

isTopLevelVariable:58
**leaf** · `in 1` · `out 0`
calls: none
called by: [#keepIdentifierCallee](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-orchestration-analyzer-ts)

isCallableDeclaration:62
**leaf** · `in 1` · `out 0`
calls: none
called by: [#keepIdentifierCallee](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-orchestration-analyzer-ts)

functionBodyOf:48
**entry** · `in 0` · `out 2`
calls: [boundFunction](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-orchestration-analyzer-ts), [isNamedBinding](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-orchestration-analyzer-ts)
called by: none

#keepIdentifierCallee:138
**entry** · `in 0` · `out 2`
calls: [isCallableDeclaration](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-orchestration-analyzer-ts), [isTopLevelVariable](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-orchestration-analyzer-ts)
called by: none

MAX_MESSAGES:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MIN_PARTICIPANT_LEN:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MIN_ORCH_PARTICIPANTS:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MIN_ORCH_MESSAGES:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

THIS:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

foldTarget:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

key:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

skip:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

init:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ProtocolDetector:71
**isolated** · `in 0` · `out 0`
calls: none
called by: none

#checker:72
**isolated** · `in 0` · `out 0`
calls: none
called by: none

constructor:74
**isolated** · `in 0` · `out 0`
calls: none
called by: none

bestIn:78
**isolated** · `in 0` · `out 0`
calls: none
called by: none

current:79
**isolated** · `in 0` · `out 0`
calls: none
called by: none

#consider:86
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fn:87
**isolated** · `in 0` · `out 0`
calls: none
called by: none

found:91
**isolated** · `in 0` · `out 0`
calls: none
called by: none

#orchestrationOf:95
**isolated** · `in 0` · `out 0`
calls: none
called by: none

seed:96
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fold:97
**isolated** · `in 0` · `out 0`
calls: none
called by: none

#awaitTargets:103
**isolated** · `in 0` · `out 0`
calls: none
called by: none

out:104
**isolated** · `in 0` · `out 0`
calls: none
called by: none

visit:105
**isolated** · `in 0` · `out 0`
calls: none
called by: none

target:106
**isolated** · `in 0` · `out 0`
calls: none
called by: none

#targetOf:116
**isolated** · `in 0` · `out 0`
calls: none
called by: none

#awaitTarget:123
**isolated** · `in 0` · `out 0`
calls: none
called by: none

symbol:139
**isolated** · `in 0` · `out 0`
calls: none
called by: none

decl:140
**isolated** · `in 0` · `out 0`
calls: none
called by: none

detector:149
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 627 steps

### Syntax kinds

identifier 234

property_identifier 115

member_expression 100

arguments 51

call_expression 46

type_annotation 38

type_identifier 37

binary_expression 33

### Once only

program 1

template_string 1

type_predicate_annotation 1

type_predicate 1

class_declaration 1

class_body 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.d8d1fdefd50f6b9f17bfb01aacaa2941349b2d3fd7db04b965d122679e8f1b04.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [analyzers](#folder-docs-core-analyzers)

## package.analyzer.ts

- Subject: package
- Concern: analyzer
- Layer: processing

### Stats

Files 1

Lines of code 79

Blank lines 7

Bytes 3714

Definitions 23

Exported 6

Callable 6

Call edges 12

isolated flow 16

leaf flow 4

relay flow 2

entry flow 1

Findings no anomalies

barrelCount:26
**relay** · `in 2` · `out 1`
calls: [exportedNames](38-Anatomy.GovLab-Docs#file-docs-core-parsers-export-parser-ts)
called by: [collectBarrelExports](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-package-analyzer-ts), [collectBarrelExports](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-package-analyzer-ts)

stringOr:22
**leaf** · `in 2` · `out 0`
calls: none
called by: [inspectPackage](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-package-analyzer-ts), [inspectPackage](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-package-analyzer-ts)

scopedDeps:56
**leaf** · `in 2` · `out 0`
calls: none
called by: [inspectPackage](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-package-analyzer-ts), [inspectPackage](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-package-analyzer-ts)

collectBarrelExports:30
**relay** · `in 1` · `out 4`
calls: [barrelCount](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-package-analyzer-ts), [barrelCount](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-package-analyzer-ts), [isExcluded](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-package-analyzer-ts), [readDirSafe](38-Anatomy.GovLab-Docs#file-docs-core-loaders-base-loader-ts)
called by: [inspectPackage](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-package-analyzer-ts)

isExcluded:20
**leaf** · `in 1` · `out 0`
calls: none
called by: [collectBarrelExports](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-package-analyzer-ts)

extractPurpose:42
**leaf** · `in 1` · `out 0`
calls: none
called by: [inspectPackage](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-package-analyzer-ts)

inspectPackage:62
**entry** · `in 0` · `out 7`
calls: [collectBarrelExports](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-package-analyzer-ts), [extractPurpose](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-package-analyzer-ts), [scopedDeps](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-package-analyzer-ts), [scopedDeps](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-package-analyzer-ts), [stringOr](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-package-analyzer-ts), [stringOr](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-package-analyzer-ts), [isPlainRecord](38-Anatomy.GovLab-Docs#file-docs-core-predicates-record-predicate-ts)
called by: none

BARREL_FILE:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PURPOSE_HEADING:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NEXT_HEADING:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LINE_BREAK:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WORD_JOIN:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

POSIX_SEPARATOR:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DEFAULT_VERSION:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rootBarrel:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

at:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

after:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

next:48
**isolated** · `in 0` · `out 0`
calls: none
called by: none

manifest:63
**isolated** · `in 0` · `out 0`
calls: none
called by: none

readme:67
**isolated** · `in 0` · `out 0`
calls: none
called by: none

stats:68
**isolated** · `in 0` · `out 0`
calls: none
called by: none

declared:69
**isolated** · `in 0` · `out 0`
calls: none
called by: none

dependencies:70
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 365 steps

### Syntax kinds

identifier 159

call_expression 47

arguments 47

property_identifier 44

member_expression 31

string 26

string_fragment 24

lexical_declaration 23

### Once only

program 1

await_expression 1

array_type 1

export_statement 1

false 1

true 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.1a37ab87b116509083de01dbed01a8c1626229fa41e9b7120209716bb5231535.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [analyzers](#folder-docs-core-analyzers)

## reference.analyzer.ts

- Subject: reference
- Concern: analyzer
- Layer: processing

### Stats

Files 1

Lines of code 116

Blank lines 13

Bytes 4837

Definitions 32

Exported 5

Callable 12

Call edges 17

isolated flow 20

relay flow 7

leaf flow 4

entry flow 1

Findings no anomalies

extensionOf:19
**leaf** · `in 2` · `out 0`
calls: none
called by: [isCheckable](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-reference-analyzer-ts), [lineFileRefs](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-reference-analyzer-ts)

firstSegment:24
**leaf** · `in 2` · `out 0`
calls: none
called by: [isCheckable](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-reference-analyzer-ts), [isOutOfScope](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-reference-analyzer-ts)

existsBySuffix:29
**leaf** · `in 2` · `out 0`
calls: none
called by: [targetFound](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-reference-analyzer-ts), [tokenFound](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-reference-analyzer-ts)

existsFromAncestors:35
**leaf** · `in 2` · `out 0`
calls: none
called by: [targetFound](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-reference-analyzer-ts), [tokenFound](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-reference-analyzer-ts)

isCheckable:56
**relay** · `in 1` · `out 4`
calls: [extensionOf](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-reference-analyzer-ts), [firstSegment](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-reference-analyzer-ts), [isOutOfScope](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-reference-analyzer-ts), [isRelativeTarget](38-Anatomy.GovLab-Docs#file-docs-core-predicates-reference-predicate-ts)
called by: [brokenRef](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-reference-analyzer-ts)

targetFound:66
**relay** · `in 1` · `out 3`
calls: [existsBySuffix](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-reference-analyzer-ts), [existsFromAncestors](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-reference-analyzer-ts), [isRelativeTarget](38-Anatomy.GovLab-Docs#file-docs-core-predicates-reference-predicate-ts)
called by: [brokenRef](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-reference-analyzer-ts)

lineFileRefs:96
**relay** · `in 1` · `out 3`
calls: [extensionOf](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-reference-analyzer-ts), [tokenFound](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-reference-analyzer-ts), [fileTokens](38-Anatomy.GovLab-Docs#file-docs-core-parsers-metadata-parser-ts)
called by: [frontmatterFileRefs](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-reference-analyzer-ts)

tokenFound:88
**relay** · `in 1` · `out 2`
calls: [existsBySuffix](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-reference-analyzer-ts), [existsFromAncestors](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-reference-analyzer-ts)
called by: [lineFileRefs](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-reference-analyzer-ts)

isOutOfScope:49
**relay** · `in 1` · `out 1`
calls: [firstSegment](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-reference-analyzer-ts)
called by: [isCheckable](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-reference-analyzer-ts)

brokenPaths:81
**relay** · `in 1` · `out 1`
calls: [pathReferences](38-Anatomy.GovLab-Docs#file-docs-core-parsers-location-parser-ts)
called by: [analyzeSync](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-document-analyzer-ts)

frontmatterFileRefs:112
**relay** · `in 1` · `out 1`
calls: [lineFileRefs](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-reference-analyzer-ts)
called by: [analyzeSync](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-document-analyzer-ts)

brokenRef:73
**entry** · `in 0` · `out 2`
calls: [isCheckable](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-reference-analyzer-ts), [targetFound](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-reference-analyzer-ts)
called by: none

FM_LINE_OFFSET:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FENCE:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FENCE_CLOSE:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

KEY_SEPARATOR:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WILDCARD:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HOME_MARK:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ROOT_MARK:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DEPENDENCY_DIR:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FM_PROSE_FIELDS:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

dot:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

slash:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

suffix:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

candidates:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

dir:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parent:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

target:74
**isolated** · `in 0` · `out 0`
calls: none
called by: none

broken:83
**isolated** · `in 0` · `out 0`
calls: none
called by: none

colon:102
**isolated** · `in 0` · `out 0`
calls: none
called by: none

firstBreak:120
**isolated** · `in 0` · `out 0`
calls: none
called by: none

end:121
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 535 steps

### Syntax kinds

identifier 236

arguments 64

call_expression 63

property_identifier 50

type_annotation 44

member_expression 44

required_parameter 39

lexical_declaration 32

### Once only

program 1

new_expression 1

template_string 1

template_substitution 1

for_statement 1

expression_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.d7df983a7015e96e1deb4dc14e63e3b6b5d926bcb3b3595476af0e677a9390e2.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [analyzers](#folder-docs-core-analyzers)

## surface.analyzer.ts

- Subject: surface
- Concern: analyzer
- Layer: processing

### Stats

Files 1

Lines of code 133

Blank lines 12

Bytes 5386

Definitions 35

Exported 6

Callable 9

Call edges 9

isolated flow 27

leaf flow 4

relay flow 3

entry flow 1

Findings no anomalies

readable:71
**relay** · `in 3` · `out 2`
calls: [collapseBraces](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-surface-analyzer-ts), [collapseWhitespace](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-surface-analyzer-ts)
called by: [valueKind](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-surface-analyzer-ts), [valueKind](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-surface-analyzer-ts), [valueKind](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-surface-analyzer-ts)

valueKind:80
**relay** · `in 1` · `out 4`
calls: [readable](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-surface-analyzer-ts), [readable](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-surface-analyzer-ts), [readable](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-surface-analyzer-ts), [hasSymbolFlag](38-Anatomy.GovLab-Docs#file-docs-core-predicates-program-predicate-ts)
called by: [resolveMember](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-surface-analyzer-ts)

resolveMember:104
**relay** · `in 1` · `out 2`
calls: [namedKind](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-surface-analyzer-ts), [valueKind](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-surface-analyzer-ts)
called by: [exportsOf](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-surface-analyzer-ts)

collapseWhitespace:27
**leaf** · `in 1` · `out 0`
calls: none
called by: [readable](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-surface-analyzer-ts)

collapseBraces:55
**leaf** · `in 1` · `out 0`
calls: none
called by: [readable](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-surface-analyzer-ts)

namedKind:75
**leaf** · `in 1` · `out 0`
calls: none
called by: [resolveMember](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-surface-analyzer-ts)

readPublicSurface:129
**leaf** · `in 1` · `out 0`
calls: none
called by: [buildContext](38-Anatomy.GovLab-Docs#file-docs-core-factories-document-factory-ts)

exportsOf:118
**entry** · `in 0` · `out 1`
calls: [resolveMember](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-surface-analyzer-ts)
called by: none

SIGNATURE_FLAGS:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TYPE_BODY_MAX:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DEFAULT_EXPORT:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

COLLAPSED_BODY:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WHITESPACE:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NAMED_KINDS:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

inSpace:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

isSpace:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

braceEnd:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

depth:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

out:56
**isolated** · `in 0` · `out 0`
calls: none
called by: none

at:57
**isolated** · `in 0` · `out 0`
calls: none
called by: none

end:59
**isolated** · `in 0` · `out 0`
calls: none
called by: none

hit:76
**isolated** · `in 0` · `out 0`
calls: none
called by: none

aliasType:87
**isolated** · `in 0` · `out 0`
calls: none
called by: none

type:93
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[callSignature]: 94

**isolated** · `in 0` · `out 0`
calls: none
called by: none

name:109
**isolated** · `in 0` · `out 0`
calls: none
called by: none

target:113
**isolated** · `in 0` · `out 0`
calls: none
called by: none

targetDecl:114
**isolated** · `in 0` · `out 0`
calls: none
called by: none

moduleSymbol:119
**isolated** · `in 0` · `out 0`
calls: none
called by: none

decl:124
**isolated** · `in 0` · `out 0`
calls: none
called by: none

barrels:130
**isolated** · `in 0` · `out 0`
calls: none
called by: none

program:134
**isolated** · `in 0` · `out 0`
calls: none
called by: none

checker:135
**isolated** · `in 0` · `out 0`
calls: none
called by: none

surface:136
**isolated** · `in 0` · `out 0`
calls: none
called by: none

file:137
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 559 steps

### Syntax kinds

identifier 238

property_identifier 79

member_expression 64

arguments 48

call_expression 47

lexical_declaration 37

variable_declarator 37

string_fragment 34

### Once only

program 1

generic_type 1

type_arguments 1

new_expression 1

parenthesized_type 1

tuple_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.1e5b2cb88e2436e6a0f568724f7fbf15c00f5dbf7c2827dfe18c83d04a4d021e.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [analyzers](#folder-docs-core-analyzers)

## text.analyzer.ts

- Subject: text
- Concern: analyzer
- Layer: processing

### Stats

Files 1

Lines of code 30

Blank lines 4

Bytes 1038

Definitions 9

Exported 3

Callable 3

Call edges 2

isolated flow 6

leaf flow 2

relay flow 1

Findings no anomalies

hardcodedCounts:26
**relay** · `in 1` · `out 2`
calls: [countStart](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-text-analyzer-ts), [isThousandsComma](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-text-analyzer-ts)
called by: [sectionFindings](38-Anatomy.GovLab-Docs#file-docs-core-validators-manifest-prose-validator-ts)

isThousandsComma:6
**leaf** · `in 1` · `out 0`
calls: none
called by: [hardcodedCounts](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-text-analyzer-ts)

countStart:18
**leaf** · `in 1` · `out 0`
calls: none
called by: [hardcodedCounts](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-text-analyzer-ts)

COUNT_DIGITS:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

THOUSANDS_SEPARATOR:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

offset:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

start:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

hits:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

at:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 114 steps

### Syntax kinds

identifier 54

binary_expression 13

arguments 12

number 11

call_expression 11

lexical_declaration 9

variable_declarator 9

predefined_type 9

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

true 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.58ec1700be84fbcfd6517c08557893b2ca82b9171304a853414f8d6f5b671ead.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [analyzers](#folder-docs-core-analyzers)

## vocabulary.analyzer.ts

- Subject: vocabulary
- Concern: analyzer
- Layer: processing

### Stats

Files 1

Lines of code 54

Blank lines 6

Bytes 2263

Definitions 15

Exported 2

Callable 5

Call edges 6

isolated flow 10

relay flow 3

entry flow 1

leaf flow 1

Findings no anomalies

bannedLanguage:50
**relay** · `in 2` · `out 2`
calls: [termHits](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-vocabulary-analyzer-ts), [proseLines](38-Anatomy.GovLab-Docs#file-docs-core-parsers-markdown-parser-ts)
called by: [analyzeSync](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-document-analyzer-ts), [textFindings](38-Anatomy.GovLab-Docs#file-docs-core-validators-manifest-prose-validator-ts)

isStandalone:13
**relay** · `in 1` · `out 2`
calls: [isAsciiAlnum](38-Anatomy.GovLab-Docs#file-docs-core-predicates-character-predicate-ts), [isAsciiAlnum](38-Anatomy.GovLab-Docs#file-docs-core-predicates-character-predicate-ts)
called by: [termHits](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-vocabulary-analyzer-ts)

termHits:19
**relay** · `in 1` · `out 1`
calls: [isStandalone](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-vocabulary-analyzer-ts)
called by: [bannedLanguage](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-vocabulary-analyzer-ts)

blankPair:31
**leaf** · `in 1` · `out 0`
calls: none
called by: [stripQuotedText](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-vocabulary-analyzer-ts)

stripQuotedText:46
**entry** · `in 0` · `out 1`
calls: [blankPair](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-vocabulary-analyzer-ts)
called by: none

BLOCKQUOTE_MARK:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

QUOTE_PAIRS:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

before:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

after:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

hits:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

out:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

from:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

start:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

end:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

prose:57
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 248 steps

### Syntax kinds

identifier 112

call_expression 25

property_identifier 25

arguments 25

member_expression 23

type_annotation 19

predefined_type 17

required_parameter 17

### Once only

program 1

parenthesized_type 1

tuple_type 1

object 1

shorthand_property_identifier 1

augmented_assignment_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.63ec5418b8e5f5f0371aa3e132f648b5d447744b5d5504714f9e1af92f8e48c0.generated.txt)

[root](#folder-docs) [core](#folder-docs-core)

## caches

A **concern** on the **infrastructure** layer holding **1** file, **95** lines of code, **23** definitions and **6** call edges.

### Stats

Files 1

Lines of code 95

Blank lines 14

Bytes 4348

Definitions 23

Exported 6

Callable 12

Call edges 6

isolated flow 18

entry flow 3

relay flow 2

Findings no anomalies

the folder's walk 417 steps

### Files

[readme.cache.ts](#file-docs-core-caches-readme-cache-ts)

- Subject: readme
- Concern: cache
- Layer: infrastructure
- 95 lines of code
- 23 definitions
- 6 call edges

[root](#folder-docs) [core](#folder-docs-core) [caches](#folder-docs-core-caches)

## readme.cache.ts

- Subject: readme
- Concern: cache
- Layer: infrastructure

### Stats

Files 1

Lines of code 95

Blank lines 14

Bytes 4348

Definitions 23

Exported 6

Callable 12

Call edges 6

isolated flow 18

entry flow 3

relay flow 2

Findings no anomalies

hasDocsBlock:94
**relay** · `in 1` · `out 2`
calls: [isPlainRecord](38-Anatomy.GovLab-Docs#file-docs-core-predicates-record-predicate-ts), [isPlainRecord](38-Anatomy.GovLab-Docs#file-docs-core-predicates-record-predicate-ts)
called by: [selectStaleModules](38-Anatomy.GovLab-Docs#file-docs-core-caches-readme-cache-ts)

dependencyNamesOf:52
**relay** · `in 1` · `out 1`
calls: [isPlainRecord](38-Anatomy.GovLab-Docs#file-docs-core-predicates-record-predicate-ts)
called by: [dependencyClosure](38-Anatomy.GovLab-Docs#file-docs-core-caches-readme-cache-ts)

packageAt:47
**entry** · `in 0` · `out 1`
calls: [isPlainRecord](38-Anatomy.GovLab-Docs#file-docs-core-predicates-record-predicate-ts)
called by: none

dependencyClosure:66
**entry** · `in 0` · `out 1`
calls: [dependencyNamesOf](38-Anatomy.GovLab-Docs#file-docs-core-caches-readme-cache-ts)
called by: none

selectStaleModules:99
**entry** · `in 0` · `out 1`
calls: [hasDocsBlock](38-Anatomy.GovLab-Docs#file-docs-core-caches-readme-cache-ts)
called by: none

GENERATED_MARK:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TEST_MARKERS:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

isExcluded:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

isSharedInput:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

inputsUnder:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SHARED_HASH:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

cacheForced:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ dependencies }:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

membersByName:57
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ name }:60
**isolated** · `in 0` · `out 0`
calls: none
called by: none

reached:67
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pending:68
**isolated** · `in 0` · `out 0`
calls: none
called by: none

next:69
**isolated** · `in 0` · `out 0`
calls: none
called by: none

moduleKey:80
**isolated** · `in 0` · `out 0`
calls: none
called by: none

workspaceMapKey:85
**isolated** · `in 0` · `out 0`
calls: none
called by: none

inputs:86
**isolated** · `in 0` · `out 0`
calls: none
called by: none

createDocIndex:90
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parsed:95
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 417 steps

### Syntax kinds

identifier 193

arguments 57

call_expression 55

predefined_type 32

type_annotation 29

lexical_declaration 25

variable_declarator 25

required_parameter 24

### Once only

program 1

await_expression 1

union_type 1

literal_type 1

subscript_expression 1

as_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.0be8554ca41b0f39956e58998051c61d56adeb97597c40603e8c2cc99bb31717.generated.txt)

[root](#folder-docs) [core](#folder-docs-core)

## classifiers

A **concern** on the **application** layer holding **1** file, **21** lines of code, **5** definitions and **1** call edge.

### Stats

Files 1

Lines of code 21

Blank lines 2

Bytes 1051

Definitions 5

Exported 4

Callable 2

Call edges 1

isolated flow 4

entry flow 1

Findings no anomalies

the folder's walk 96 steps

### Files

[package.classifier.ts](#file-docs-core-classifiers-package-classifier-ts)

- Subject: package
- Concern: classifier
- Layer: application
- 21 lines of code
- 5 definitions
- 1 call edges

[root](#folder-docs) [core](#folder-docs-core) [classifiers](#folder-docs-core-classifiers)

## package.classifier.ts

- Subject: package
- Concern: classifier
- Layer: application

### Stats

Files 1

Lines of code 21

Blank lines 2

Bytes 1051

Definitions 5

Exported 4

Callable 2

Call edges 1

isolated flow 4

entry flow 1

Findings no anomalies

keysOf:11
**entry** · `in 0` · `out 1`
calls: [isPlainRecord](38-Anatomy.GovLab-Docs#file-docs-core-predicates-record-predicate-ts)
called by: none

shapeOf:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

exported:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

inFullStack:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

siblings:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 96 steps

### Syntax kinds

identifier 41

arguments 12

call_expression 11

string 10

string_fragment 10

import_specifier 8

member_expression 8

property_identifier 8

### Once only

program 1

array_type 1

array 1

export_statement 1

generic_type 1

type_arguments 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.2c1cef008cdc10d6d0c9f10befa9d1c818c3e05db680d3637dcf850c26540652.generated.txt)

[root](#folder-docs) [core](#folder-docs-core)

## converters

A **concern** on the **processing** layer holding **9** files, **507** lines of code, **126** definitions and **29** call edges.

### Stats

Files 9

Lines of code 507

Blank lines 58

Bytes 21491

Definitions 126

Exported 44

Callable 50

Call edges 29

isolated flow 97

leaf flow 11

relay flow 11

entry flow 7

Findings no anomalies

the folder's walk 2177 steps

### Files

[catalog.converter.ts](#file-docs-core-converters-catalog-converter-ts)

- Subject: catalog
- Concern: converter
- Layer: processing
- 70 lines of code
- 13 definitions
- 7 call edges

[dependency.converter.ts](#file-docs-core-converters-dependency-converter-ts)

- Subject: dependency
- Concern: converter
- Layer: processing
- 50 lines of code
- 11 definitions
- 3 call edges

[diagram.converter.ts](#file-docs-core-converters-diagram-converter-ts)

- Subject: diagram
- Concern: converter
- Layer: processing
- 43 lines of code
- 9 definitions
- 0 call edges

[document.converter.ts](#file-docs-core-converters-document-converter-ts)

- Subject: document
- Concern: converter
- Layer: processing
- 20 lines of code
- 3 definitions
- 5 call edges

[graph.converter.ts](#file-docs-core-converters-graph-converter-ts)

- Subject: graph
- Concern: converter
- Layer: processing
- 53 lines of code
- 19 definitions
- 1 call edges

[layer.converter.ts](#file-docs-core-converters-layer-converter-ts)

- Subject: layer
- Concern: converter
- Layer: processing
- 26 lines of code
- 9 definitions
- 3 call edges

[markdown.converter.ts](#file-docs-core-converters-markdown-converter-ts)

- Subject: markdown
- Concern: converter
- Layer: processing
- 97 lines of code
- 27 definitions
- 7 call edges

[package.converter.ts](#file-docs-core-converters-package-converter-ts)

- Subject: package
- Concern: converter
- Layer: processing
- 101 lines of code
- 28 definitions
- 0 call edges

[system.converter.ts](#file-docs-core-converters-system-converter-ts)

- Subject: system
- Concern: converter
- Layer: processing
- 47 lines of code
- 7 definitions
- 3 call edges

[root](#folder-docs) [core](#folder-docs-core) [converters](#folder-docs-core-converters)

## catalog.converter.ts

- Subject: catalog
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 70

Blank lines 7

Bytes 2818

Definitions 13

Exported 6

Callable 6

Call edges 7

isolated flow 8

entry flow 2

relay flow 2

leaf flow 1

Findings no anomalies

indexBy:40
**relay** · `in 3` · `out 2`
calls: [key](38-Anatomy.GovLab-Docs#file-docs-core-converters-catalog-converter-ts), [key](38-Anatomy.GovLab-Docs#file-docs-core-converters-catalog-converter-ts)
called by: [catalogPayload](38-Anatomy.GovLab-Docs#file-docs-core-converters-catalog-converter-ts), [catalogPayload](38-Anatomy.GovLab-Docs#file-docs-core-converters-catalog-converter-ts), [catalogPayload](38-Anatomy.GovLab-Docs#file-docs-core-converters-catalog-converter-ts)

key:73
**leaf** · `in 2` · `out 0`
calls: none
called by: [indexBy](38-Anatomy.GovLab-Docs#file-docs-core-converters-catalog-converter-ts), [indexBy](38-Anatomy.GovLab-Docs#file-docs-core-converters-catalog-converter-ts)

nodeOf:11
**relay** · `in 1` · `out 1`
calls: [docNodeOf](38-Anatomy.GovLab-Docs#file-docs-core-converters-document-converter-ts)
called by: [catalogNodes](38-Anatomy.GovLab-Docs#file-docs-core-converters-catalog-converter-ts)

catalogPayload:51
**entry** · `in 0` · `out 3`
calls: [indexBy](38-Anatomy.GovLab-Docs#file-docs-core-converters-catalog-converter-ts), [indexBy](38-Anatomy.GovLab-Docs#file-docs-core-converters-catalog-converter-ts), [indexBy](38-Anatomy.GovLab-Docs#file-docs-core-converters-catalog-converter-ts)
called by: none

catalogNodes:20
**entry** · `in 0` · `out 1`
calls: [nodeOf](38-Anatomy.GovLab-Docs#file-docs-core-converters-catalog-converter-ts)
called by: none

NAME_FIELD:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

relDoc:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ fields }:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

entryOf:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

index:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

docs:55
**isolated** · `in 0` · `out 0`
calls: none
called by: none

concernGroups:70
**isolated** · `in 0` · `out 0`
calls: none
called by: none

groups:71
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 288 steps

### Syntax kinds

identifier 114

property_identifier 55

member_expression 37

arguments 20

call_expression 19

required_parameter 18

type_annotation 18

type_identifier 18

### Once only

program 1

if_statement 1

object_pattern 1

shorthand_property_identifier_pattern 1

readonly_type 1

function_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.a64db2c3d93aa3cb9a33961f05ca7f0cd9e72e739d60aeb1c815f1dea9b70710.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [converters](#folder-docs-core-converters)

## dependency.converter.ts

- Subject: dependency
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 50

Blank lines 6

Bytes 2504

Definitions 11

Exported 7

Callable 5

Call edges 3

isolated flow 8

entry flow 2

relay flow 1

Findings no anomalies

scopedDepNames:15
**relay** · `in 1` · `out 1`
calls: [isPlainRecord](38-Anatomy.GovLab-Docs#file-docs-core-predicates-record-predicate-ts)
called by: [rowOf](38-Anatomy.GovLab-Docs#file-docs-core-converters-dependency-converter-ts)

rowOf:19
**entry** · `in 0` · `out 1`
calls: [scopedDepNames](38-Anatomy.GovLab-Docs#file-docs-core-converters-dependency-converter-ts)
called by: none

workspaceMapDoc:38
**entry** · `in 0` · `out 1`
calls: [mermaidFence](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-package-strings-ts)
called by: none

LINE_BREAK:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ maturity }:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ name }:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

workspaceRows:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

moduleDepsOf:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rows:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

graph:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

table:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 217 steps

### Syntax kinds

identifier 84

property_identifier 44

member_expression 29

call_expression 17

arguments 17

string 15

pair 15

string_fragment 14

### Once only

program 1

escape_sequence 1

subscript_expression 1

parenthesized_expression 1

true 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.4648575e6a226c9b91c9320138749504e84b9cba6993f99f0209cc3dc0d2d7ec.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [converters](#folder-docs-core-converters)

## diagram.converter.ts

- Subject: diagram
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 43

Blank lines 5

Bytes 1739

Definitions 9

Exported 6

Callable 4

Call edges 0

isolated flow 5

leaf flow 4

Findings no anomalies

shapeForKind:9
**leaf** · `in 2` · `out 0`
calls: none
called by: [modelNodes](38-Anatomy.GovLab-Docs#file-docs-core-plugins-diagram-dependency-plugin-ts), [graphNodeOf](38-Anatomy.GovLab-Docs#file-docs-core-plugins-diagram-invocation-plugin-ts)

weightForKind:22
**leaf** · `in 2` · `out 0`
calls: none
called by: [modelEdges](38-Anatomy.GovLab-Docs#file-docs-core-plugins-diagram-dependency-plugin-ts), [modelEdges](38-Anatomy.GovLab-Docs#file-docs-core-plugins-diagram-invocation-plugin-ts)

classForKind:35
**leaf** · `in 2` · `out 0`
calls: none
called by: [modelNodes](38-Anatomy.GovLab-Docs#file-docs-core-plugins-diagram-dependency-plugin-ts), [graphNodeOf](38-Anatomy.GovLab-Docs#file-docs-core-plugins-diagram-invocation-plugin-ts)

dedupEdges:39
**leaf** · `in 2` · `out 0`
calls: none
called by: [modelEdges](38-Anatomy.GovLab-Docs#file-docs-core-plugins-diagram-dependency-plugin-ts), [modelEdges](38-Anatomy.GovLab-Docs#file-docs-core-plugins-diagram-invocation-plugin-ts)

ENDPOINT_KINDS:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DECISION_KINDS:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DEPENDENCY_KINDS:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

byKey:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

key:42
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 146 steps

### Syntax kinds

identifier 54

string_fragment 28

string 27

type_identifier 17

statement_block 12

type_annotation 11

arguments 11

member_expression 11

### Once only

program 1

readonly_type 1

for_in_statement 1

template_string 1

unary_expression 1

expression_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.3608ea8b07cde38442123caf6d10128c2bb2ae0496f9d3e8e3873fcfa161b678.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [converters](#folder-docs-core-converters)

## document.converter.ts

- Subject: document
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 20

Blank lines 2

Bytes 857

Definitions 3

Exported 1

Callable 2

Call edges 5

relay flow 2

isolated flow 1

Findings no anomalies

edgeList:4
**relay** · `in 4` · `out 1`
calls: [fileTokens](38-Anatomy.GovLab-Docs#file-docs-core-parsers-metadata-parser-ts)
called by: [docNodeOf](38-Anatomy.GovLab-Docs#file-docs-core-converters-document-converter-ts), [docNodeOf](38-Anatomy.GovLab-Docs#file-docs-core-converters-document-converter-ts), [docNodeOf](38-Anatomy.GovLab-Docs#file-docs-core-converters-document-converter-ts), [docNodeOf](38-Anatomy.GovLab-Docs#file-docs-core-converters-document-converter-ts)

docNodeOf:9
**relay** · `in 2` · `out 4`
calls: [edgeList](38-Anatomy.GovLab-Docs#file-docs-core-converters-document-converter-ts), [edgeList](38-Anatomy.GovLab-Docs#file-docs-core-converters-document-converter-ts), [edgeList](38-Anatomy.GovLab-Docs#file-docs-core-converters-document-converter-ts), [edgeList](38-Anatomy.GovLab-Docs#file-docs-core-converters-document-converter-ts)
called by: [docNodeFor](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-document-analyzer-ts), [nodeOf](38-Anatomy.GovLab-Docs#file-docs-core-converters-catalog-converter-ts)

raw:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 67 steps

### Syntax kinds

identifier 30

string 17

string_fragment 12

pair 10

property_identifier 10

predefined_type 7

type_annotation 6

subscript_expression 6

### Once only

program 1

array_type 1

ternary_expression 1

unary_expression 1

array 1

export_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.b15860995a886105e0fcc3b05c185b4a50cfb0e8b46ccde981573d285013ac59.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [converters](#folder-docs-core-converters)

## graph.converter.ts

- Subject: graph
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 53

Blank lines 6

Bytes 2594

Definitions 19

Exported 7

Callable 6

Call edges 1

isolated flow 16

leaf flow 2

entry flow 1

Findings no anomalies

dedupeEdges:20
**leaf** · `in 1` · `out 0`
calls: none
called by: [collapseByLabel](38-Anatomy.GovLab-Docs#file-docs-core-converters-graph-converter-ts)

depGraphOf:51
**leaf** · `in 1` · `out 0`
calls: none
called by: [appliesTo](38-Anatomy.GovLab-Docs#file-docs-core-plugins-diagram-package-plugin-ts)

collapseByLabel:33
**entry** · `in 0` · `out 1`
calls: [dedupeEdges](38-Anatomy.GovLab-Docs#file-docs-core-converters-graph-converter-ts)
called by: none

canonicalizeNodes:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

canon:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

idMap:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

existing:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

byKey:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

from:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

to:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

key:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ idMap, nodes }:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

shortName:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

slash:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

presentEdges:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

present:52
**isolated** · `in 0` · `out 0`
calls: none
called by: none

edges:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

connected:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

nodes:55
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 332 steps

### Syntax kinds

identifier 127

property_identifier 57

member_expression 47

arguments 31

call_expression 26

lexical_declaration 21

variable_declarator 21

required_parameter 18

### Once only

program 1

undefined 1

spread_element 1

object_pattern 1

ternary_expression 1

as_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.46029168a16d33792d9d45abae644f8d979407f0e1e0a428d725667b3843c216.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [converters](#folder-docs-core-converters)

## layer.converter.ts

- Subject: layer
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 26

Blank lines 5

Bytes 1138

Definitions 9

Exported 6

Callable 5

Call edges 3

isolated flow 4

leaf flow 3

relay flow 2

Findings no anomalies

wrapLayer:11
**relay** · `in 3` · `out 2`
calls: [closeMarker](38-Anatomy.GovLab-Docs#file-docs-core-converters-layer-converter-ts), [openMarker](38-Anatomy.GovLab-Docs#file-docs-core-converters-layer-converter-ts)
called by: [coreLayers](38-Anatomy.GovLab-Docs#file-docs-core-formatters-readme-formatter-ts), [customLayers](38-Anatomy.GovLab-Docs#file-docs-core-formatters-readme-formatter-ts), [repoLayer](38-Anatomy.GovLab-Docs#file-docs-core-formatters-readme-formatter-ts)

stripConcern:22
**relay** · `in 1` · `out 1`
calls: [joinAround](38-Anatomy.GovLab-Docs#file-docs-core-converters-layer-converter-ts)
called by: [withoutRepoMetrics](38-Anatomy.GovLab-Docs#file-docs-core-factories-document-output-factory-ts)

openMarker:3
**leaf** · `in 1` · `out 0`
calls: none
called by: [wrapLayer](38-Anatomy.GovLab-Docs#file-docs-core-converters-layer-converter-ts)

closeMarker:7
**leaf** · `in 1` · `out 0`
calls: none
called by: [wrapLayer](38-Anatomy.GovLab-Docs#file-docs-core-converters-layer-converter-ts)

joinAround:15
**leaf** · `in 1` · `out 0`
calls: none
called by: [stripConcern](38-Anatomy.GovLab-Docs#file-docs-core-converters-layer-converter-ts)

open:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

close:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

start:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

closeAt:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 123 steps

### Syntax kinds

identifier 60

type_annotation 13

predefined_type 13

template_substitution 12

call_expression 11

arguments 11

lexical_declaration 9

variable_declarator 9

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.9cebeece90a530d44c7c0468f53e40a52b2cd01c7c753b53b5c8d547a8140e48.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [converters](#folder-docs-core-converters)

## markdown.converter.ts

- Subject: markdown
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 97

Blank lines 11

Bytes 3609

Definitions 27

Exported 9

Callable 10

Call edges 7

isolated flow 22

relay flow 3

entry flow 1

leaf flow 1

Findings no anomalies

blankMarkup:83
**relay** · `in 2` · `out 2`
calls: [blankSpans](38-Anatomy.GovLab-Docs#file-docs-core-converters-markdown-converter-ts), [blankSpans](38-Anatomy.GovLab-Docs#file-docs-core-converters-markdown-converter-ts)
called by: [feed](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-markdown-analyzer-ts), [wrapLinePaths](38-Anatomy.GovLab-Docs#file-docs-core-converters-markdown-converter-ts)

wrapLinePaths:87
**relay** · `in 2` · `out 2`
calls: [blankMarkup](38-Anatomy.GovLab-Docs#file-docs-core-converters-markdown-converter-ts), [pathSpans](38-Anatomy.GovLab-Docs#file-docs-core-selectors-markdown-selector-ts)
called by: [wrapLineKeepingReturn](38-Anatomy.GovLab-Docs#file-docs-core-converters-markdown-converter-ts), [wrapLineKeepingReturn](38-Anatomy.GovLab-Docs#file-docs-core-converters-markdown-converter-ts)

blankSpans:72
**leaf** · `in 2` · `out 0`
calls: none
called by: [blankMarkup](38-Anatomy.GovLab-Docs#file-docs-core-converters-markdown-converter-ts), [blankMarkup](38-Anatomy.GovLab-Docs#file-docs-core-converters-markdown-converter-ts)

wrapLineKeepingReturn:96
**relay** · `in 1` · `out 2`
calls: [wrapLinePaths](38-Anatomy.GovLab-Docs#file-docs-core-converters-markdown-converter-ts), [wrapLinePaths](38-Anatomy.GovLab-Docs#file-docs-core-converters-markdown-converter-ts)
called by: [backtickBarePaths](38-Anatomy.GovLab-Docs#file-docs-core-converters-markdown-converter-ts)

backtickBarePaths:103
**entry** · `in 0` · `out 1`
calls: [wrapLineKeepingReturn](38-Anatomy.GovLab-Docs#file-docs-core-converters-markdown-converter-ts)
called by: none

TICK:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CARRIAGE_RETURN:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BACKTICK_DELIMS:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LINK_DELIMS:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

runLength:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

findCloseEnd:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

closeRun:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

codeSpanAt:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

run:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

closeEnd:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

spanEnd:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

stripInlineCode:42
**isolated** · `in 0` · `out 0`
calls: none
called by: none

nextBlankSpan:58
**isolated** · `in 0` · `out 0`
calls: none
called by: none

before:63
**isolated** · `in 0` · `out 0`
calls: none
called by: none

end:64
**isolated** · `in 0` · `out 0`
calls: none
called by: none

stop:68
**isolated** · `in 0` · `out 0`
calls: none
called by: none

out:73
**isolated** · `in 0` · `out 0`
calls: none
called by: none

at:74
**isolated** · `in 0` · `out 0`
calls: none
called by: none

span:76
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lines:104
**isolated** · `in 0` · `out 0`
calls: none
called by: none

start:105
**isolated** · `in 0` · `out 0`
calls: none
called by: none

mask:106
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 434 steps

### Syntax kinds

identifier 204

property_identifier 50

member_expression 38

call_expression 35

arguments 35

lexical_declaration 33

variable_declarator 33

type_annotation 29

### Once only

program 1

continue_statement 1

else_clause 1

array_pattern 1

template_string 1

subscript_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.d78fc1865b91291893fb3472dc9ddad1a7bc467b8ed1c67708478133c031286a.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [converters](#folder-docs-core-converters)

## package.converter.ts

- Subject: package
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 101

Blank lines 12

Bytes 4239

Definitions 28

Exported 1

Callable 10

Call edges 0

isolated flow 28

Findings no anomalies

OPERATORS:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RUN_ALL:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PACKAGE_RUNNERS:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FILE_RUNNERS:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RUN_WORD:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FLAG_PREFIX:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RUN_REF_OFFSET:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ScriptGraphBuilder:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

nodes:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

edges:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

build:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

addNode:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

link:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

id:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

key:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

scan:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

words:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

at:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

scanWord:52
**isolated** · `in 0` · `out 0`
calls: none
called by: none

word:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tryPackageRun:69
**isolated** · `in 0` · `out 0`
calls: none
called by: none

isRun:70
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tryRunAll:78
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tryFileRun:93
**isolated** · `in 0` · `out 0`
calls: none
called by: none

next:94
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tryTool:102
**isolated** · `in 0` · `out 0`
calls: none
called by: none

head:103
**isolated** · `in 0` · `out 0`
calls: none
called by: none

scriptLifecycle:111
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 418 steps

### Syntax kinds

identifier 165

property_identifier 65

member_expression 50

arguments 43

string 39

type_annotation 39

predefined_type 39

string_fragment 38

### Once only

program 1

class_declaration 1

class_body 1

array_pattern 1

while_statement 1

assignment_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.50b4c995a77e008a0086ccc8fe2af9b6cd5909ec514ba189b9d9ef4f8f0c4df9.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [converters](#folder-docs-core-converters)

## system.converter.ts

- Subject: system
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 47

Blank lines 4

Bytes 1993

Definitions 7

Exported 1

Callable 2

Call edges 3

isolated flow 5

entry flow 1

relay flow 1

Findings no anomalies

systemBody:31
**relay** · `in 1` · `out 1`
calls: [bullets](38-Anatomy.GovLab-Docs#file-docs-core-formatters-markdown-formatter-ts)
called by: [systemDoc](38-Anatomy.GovLab-Docs#file-docs-core-converters-system-converter-ts)

systemDoc:42
**entry** · `in 0` · `out 2`
calls: [systemTitle](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-system-strings-ts), [systemBody](38-Anatomy.GovLab-Docs#file-docs-core-converters-system-converter-ts)
called by: none

SYSTEM_DOC_ID:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SECTIONS:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

diagrams:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

mermaid:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

deferred:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 152 steps

### Syntax kinds

identifier 60

property_identifier 40

pair 25

import_specifier 15

member_expression 15

string 10

string_fragment 10

object 10

### Once only

program 1

as_expression 1

readonly_type 1

arrow_function 1

null 1

number 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.029e006cb0a61293cc5af39c3eefef2574169541884acd88dfaf91ba6ac549d4.generated.txt)

[root](#folder-docs) [core](#folder-docs-core)

## coordinators

A **concern** on the **application** layer holding **11** files, **775** lines of code, **177** definitions and **103** call edges.

### Stats

Files 11

Lines of code 775

Blank lines 61

Bytes 34280

Definitions 177

Exported 115

Callable 53

Call edges 103

isolated flow 131

entry flow 31

relay flow 10

leaf flow 5

Findings no anomalies

the folder's walk 3189 steps

### Files

[catalog.coordinator.ts](#file-docs-core-coordinators-catalog-coordinator-ts)

- Subject: catalog
- Concern: coordinator
- Layer: application
- 30 lines of code
- 8 definitions
- 2 call edges

[code.coordinator.ts](#file-docs-core-coordinators-code-coordinator-ts)

- Subject: code
- Concern: coordinator
- Layer: application
- 19 lines of code
- 4 definitions
- 2 call edges

[dependency.coordinator.ts](#file-docs-core-coordinators-dependency-coordinator-ts)

- Subject: dependency
- Concern: coordinator
- Layer: application
- 27 lines of code
- 8 definitions
- 1 call edges

[document.coordinator.ts](#file-docs-core-coordinators-document-coordinator-ts)

- Subject: document
- Concern: coordinator
- Layer: application
- 163 lines of code
- 39 definitions
- 23 call edges

[drift.coordinator.ts](#file-docs-core-coordinators-drift-coordinator-ts)

- Subject: drift
- Concern: coordinator
- Layer: application
- 66 lines of code
- 11 definitions
- 9 call edges

[figure.coordinator.ts](#file-docs-core-coordinators-figure-coordinator-ts)

- Subject: figure
- Concern: coordinator
- Layer: application
- 42 lines of code
- 7 definitions
- 5 call edges

[index.coordinator.ts](#file-docs-core-coordinators-index-coordinator-ts)

- Subject: index
- Concern: coordinator
- Layer: application
- 87 lines of code
- 18 definitions
- 12 call edges

[markdown.coordinator.ts](#file-docs-core-coordinators-markdown-coordinator-ts)

- Subject: markdown
- Concern: coordinator
- Layer: application
- 22 lines of code
- 5 definitions
- 5 call edges

[system.coordinator.ts](#file-docs-core-coordinators-system-coordinator-ts)

- Subject: system
- Concern: coordinator
- Layer: application
- 27 lines of code
- 6 definitions
- 6 call edges

[template.coordinator.ts](#file-docs-core-coordinators-template-coordinator-ts)

- Subject: template
- Concern: coordinator
- Layer: application
- 110 lines of code
- 25 definitions
- 12 call edges

[validation.coordinator.ts](#file-docs-core-coordinators-validation-coordinator-ts)

- Subject: validation
- Concern: coordinator
- Layer: application
- 182 lines of code
- 46 definitions
- 26 call edges

[root](#folder-docs) [core](#folder-docs-core) [coordinators](#folder-docs-core-coordinators)

## catalog.coordinator.ts

- Subject: catalog
- Concern: coordinator
- Layer: application

### Stats

Files 1

Lines of code 30

Blank lines 1

Bytes 1634

Definitions 8

Exported 8

Callable 1

Call edges 2

isolated flow 7

relay flow 1

Findings no anomalies

runCatalog:10
**relay** · `in 1` · `out 2`
calls: [catalogSummary](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-catalog-strings-ts), [print](38-Anatomy.GovLab-Docs#file-docs-core-reporters-base-reporter-ts)
called by: [run](38-Anatomy.GovLab-Docs#file-docs-runtime-entrypoints-document-entrypoint-ts)

graph:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

superseded:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

jsonHealed:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

groups:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

barrelContext:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

barrelsHealed:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pruned:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 134 steps

### Syntax kinds

identifier 60

property_identifier 21

arguments 15

member_expression 14

call_expression 13

import_specifier 12

import_statement 8

import_clause 8

### Once only

program 1

export_statement 1

function_expression 1

generic_type 1

type_arguments 1

statement_block 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.05916241890e66a57e63ca8df4ca8c21f8f6a6e8460e226466819878859755d7.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [coordinators](#folder-docs-core-coordinators)

## code.coordinator.ts

- Subject: code
- Concern: coordinator
- Layer: application

### Stats

Files 1

Lines of code 19

Blank lines 2

Bytes 911

Definitions 4

Exported 3

Callable 1

Call edges 2

isolated flow 3

entry flow 1

Findings no anomalies

deriveCodeGraph:8
**entry** · `in 0` · `out 2`
calls: [loadAnalyzers](38-Anatomy.GovLab-Docs#file-docs-core-loaders-code-loader-ts), [loadRecognizers](38-Anatomy.GovLab-Docs#file-docs-core-loaders-syntax-loader-ts)
called by: none

loaded:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

analyzer:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

recognizers:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 79 steps

### Syntax kinds

identifier 27

property_identifier 9

type_annotation 8

type_identifier 7

member_expression 7

import_specifier 5

predefined_type 5

call_expression 5

### Once only

program 1

object_type 1

export_statement 1

function_expression 1

optional_parameter 1

function_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.4f3938d415648ea3ba344e746088c1e2b4e1c83a5c7a0063ada3d4f3c9c2295b.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [coordinators](#folder-docs-core-coordinators)

## dependency.coordinator.ts

- Subject: dependency
- Concern: coordinator
- Layer: application

### Stats

Files 1

Lines of code 27

Blank lines 1

Bytes 1329

Definitions 8

Exported 8

Callable 1

Call edges 1

isolated flow 7

entry flow 1

Findings no anomalies

workspaceMapTargetFor:9
**entry** · `in 0` · `out 1`
calls: [workspaceMapHardening](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-drift-strings-ts)
called by: none

modules:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

doc:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rel:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

path:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rendered:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

content:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[first]: 22

**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 105 steps

### Syntax kinds

identifier 44

arguments 12

call_expression 10

import_specifier 8

string 8

lexical_declaration 8

variable_declarator 8

member_expression 8

### Once only

program 1

export_statement 1

required_parameter 1

function_type 1

number 1

await_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.3bdea0915321d8828b662fdd7344bb0428ee5ff406f468f37c0fa9b336a30ed6.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [coordinators](#folder-docs-core-coordinators)

## document.coordinator.ts

- Subject: document
- Concern: coordinator
- Layer: application

### Stats

Files 1

Lines of code 163

Blank lines 15

Bytes 7224

Definitions 39

Exported 33

Callable 13

Call edges 23

isolated flow 28

entry flow 8

leaf flow 2

relay flow 1

Findings no anomalies

reportChecks:39
**relay** · `in 1` · `out 5`
calls: [checkSummary](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-package-strings-ts), [healedCount](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-package-strings-ts), [print](38-Anatomy.GovLab-Docs#file-docs-core-reporters-base-reporter-ts), [print](38-Anatomy.GovLab-Docs#file-docs-core-reporters-base-reporter-ts), [printErr](38-Anatomy.GovLab-Docs#file-docs-core-reporters-base-reporter-ts)
called by: [checkModules](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-document-coordinator-ts)

merge:64
**leaf** · `in 1` · `out 0`
calls: none
called by: [workspaceMapCheck](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-document-coordinator-ts)

writeSpec:74
**leaf** · `in 1` · `out 0`
calls: none
called by: [resolveHeal](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-drift-coordinator-ts)

generateAll:97
**entry** · `in 0` · `out 4`
calls: [generateSummary](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-package-strings-ts), [writtenLabel](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-package-strings-ts), [print](38-Anatomy.GovLab-Docs#file-docs-core-reporters-base-reporter-ts), [print](38-Anatomy.GovLab-Docs#file-docs-core-reporters-base-reporter-ts)
called by: none

writeOne:111
**entry** · `in 0` · `out 3`
calls: [noDocsBlock](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-package-strings-ts), [noManifest](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-package-strings-ts), [isPlainRecord](38-Anatomy.GovLab-Docs#file-docs-core-predicates-record-predicate-ts)
called by: none

workspaceMapDrift:152
**entry** · `in 0` · `out 3`
calls: [driftFinding](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-drift-strings-ts), [readTextSafe](38-Anatomy.GovLab-Docs#file-docs-core-loaders-base-loader-ts), [persistWorkspaceMap](38-Anatomy.GovLab-Docs#file-docs-core-persistence-document-persistence-ts)
called by: none

writeSpecs:169
**entry** · `in 0` · `out 3`
calls: [writtenLabel](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-package-strings-ts), [readTextSafe](38-Anatomy.GovLab-Docs#file-docs-core-loaders-base-loader-ts), [print](38-Anatomy.GovLab-Docs#file-docs-core-reporters-base-reporter-ts)
called by: none

checkOneModule:124
**entry** · `in 0` · `out 2`
calls: [analyzabilityMessages](38-Anatomy.GovLab-Docs#file-docs-core-validators-barrel-validator-ts), [staleChartsMessages](38-Anatomy.GovLab-Docs#file-docs-core-validators-figure-validator-ts)
called by: none

checkModules:85
**entry** · `in 0` · `out 1`
calls: [reportChecks](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-document-coordinator-ts)
called by: none

writeWorkspaceMap:143
**entry** · `in 0` · `out 1`
calls: [persistWorkspaceMap](38-Anatomy.GovLab-Docs#file-docs-core-persistence-document-persistence-ts)
called by: none

workspaceMapCheck:164
**entry** · `in 0` · `out 1`
calls: [merge](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-document-coordinator-ts)
called by: none

EMPTY_RESULT:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

selectModules:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ only }:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

includesWorkspaceMap:60
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DocChecks:68
**isolated** · `in 0` · `out 0`
calls: none
called by: none

discoverAll:69
**isolated** · `in 0` · `out 0`
calls: none
called by: none

engine:70
**isolated** · `in 0` · `out 0`
calls: none
called by: none

generatedPrefix:71
**isolated** · `in 0` · `out 0`
calls: none
called by: none

moduleOutputs:72
**isolated** · `in 0` · `out 0`
calls: none
called by: none

workspaceMapTarget:73
**isolated** · `in 0` · `out 0`
calls: none
called by: none

constructor:76
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ fix }:86
**isolated** · `in 0` · `out 0`
calls: none
called by: none

perModule:87
**isolated** · `in 0` · `out 0`
calls: none
called by: none

mapResult:90
**isolated** · `in 0` · `out 0`
calls: none
called by: none

coverage:91
**isolated** · `in 0` · `out 0`
calls: none
called by: none

result:92
**isolated** · `in 0` · `out 0`
calls: none
called by: none

counts:98
**isolated** · `in 0` · `out 0`
calls: none
called by: none

mapRel:103
**isolated** · `in 0` · `out 0`
calls: none
called by: none

total:107
**isolated** · `in 0` · `out 0`
calls: none
called by: none

dir:112
**isolated** · `in 0` · `out 0`
calls: none
called by: none

manifest:113
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ specs }:120
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ specs, shared }:125
**isolated** · `in 0` · `out 0`
calls: none
called by: none

onDiskReadme:126
**isolated** · `in 0` · `out 0`
calls: none
called by: none

specResults:127
**isolated** · `in 0` · `out 0`
calls: none
called by: none

governance:128
**isolated** · `in 0` · `out 0`
calls: none
called by: none

map:153
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ontology:165
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 660 steps

### Syntax kinds

identifier 232

property_identifier 111

member_expression 79

arguments 72

call_expression 70

type_annotation 37

import_specifier 36

type_identifier 33

### Once only

program 1

export_statement 1

class_declaration 1

class_body 1

undefined 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.d815d0e20a1594355a4eea73bc056fbae222181185f069a92d1a64734cb576a2.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [coordinators](#folder-docs-core-coordinators)

## drift.coordinator.ts

- Subject: drift
- Concern: coordinator
- Layer: application

### Stats

Files 1

Lines of code 66

Blank lines 4

Bytes 2737

Definitions 11

Exported 4

Callable 4

Call edges 9

isolated flow 8

relay flow 2

entry flow 1

Findings no anomalies

gateErrors:13
**relay** · `in 2` · `out 1`
calls: [gateFinding](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-drift-strings-ts)
called by: [checkSpec](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-drift-coordinator-ts), [checkSpec](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-drift-coordinator-ts)

resolveHeal:36
**relay** · `in 1` · `out 4`
calls: [regenerated](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-drift-strings-ts), [selfHealed](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-drift-strings-ts), [unstableRegeneration](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-drift-strings-ts), [writeSpec](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-document-coordinator-ts)
called by: [checkSpec](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-drift-coordinator-ts)

checkSpec:55
**entry** · `in 0` · `out 4`
calls: [driftFinding](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-drift-strings-ts), [gateErrors](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-drift-coordinator-ts), [gateErrors](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-drift-coordinator-ts), [resolveHeal](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-drift-coordinator-ts)
called by: none

{ findings }:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

healSpec:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fresh:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

normalized:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

errors:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

onDisk:60
**isolated** · `in 0` · `out 0`
calls: none
called by: none

content:61
**isolated** · `in 0` · `out 0`
calls: none
called by: none

result:68
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 282 steps

### Syntax kinds

identifier 114

property_identifier 51

member_expression 30

call_expression 22

arguments 22

pair 21

type_annotation 19

required_parameter 16

### Once only

program 1

array_type 1

undefined 1

object_pattern 1

shorthand_property_identifier_pattern 1

arrow_function 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.637e51e1fa77c0e714fb47a46a5b78b0ad295d36b08294e9d3d2b8c5791d8ce7.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [coordinators](#folder-docs-core-coordinators)

## figure.coordinator.ts

- Subject: figure
- Concern: coordinator
- Layer: application

### Stats

Files 1

Lines of code 42

Blank lines 4

Bytes 1834

Definitions 7

Exported 2

Callable 4

Call edges 5

isolated flow 3

relay flow 2

entry flow 1

leaf flow 1

Findings no anomalies

chartsAt:14
**relay** · `in 2` · `out 1`
calls: [chartsPath](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-figure-coordinator-ts)
called by: [aggregateCharts](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-figure-coordinator-ts), [renderChartsFor](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-figure-coordinator-ts)

aggregateCharts:18
**relay** · `in 1` · `out 1`
calls: [chartsAt](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-figure-coordinator-ts)
called by: [renderChartsFor](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-figure-coordinator-ts)

chartsPath:10
**leaf** · `in 1` · `out 0`
calls: none
called by: [chartsAt](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-figure-coordinator-ts)

renderChartsFor:36
**entry** · `in 0` · `out 3`
calls: [aggregateCharts](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-figure-coordinator-ts), [chartsAt](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-figure-coordinator-ts), [renderCharts](38-Anatomy.GovLab-Docs#file-docs-core-formatters-figure-formatter-ts)
called by: none

pkg:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

content:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

context:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 150 steps

### Syntax kinds

identifier 70

call_expression 16

arguments 16

import_specifier 13

type_annotation 13

string 9

string_fragment 9

required_parameter 9

### Once only

program 1

shorthand_property_identifier 1

true 1

export_statement 1

generic_type 1

type_arguments 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.2c739abdf7c4b2b80ccab2e00b263f32629a66dab31631047e46f00d8abb1448.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [coordinators](#folder-docs-core-coordinators)

## index.coordinator.ts

- Subject: index
- Concern: coordinator
- Layer: application

### Stats

Files 1

Lines of code 87

Blank lines 6

Bytes 3777

Definitions 18

Exported 5

Callable 5

Call edges 12

isolated flow 15

entry flow 3

Findings no anomalies

runIndex:81
**entry** · `in 0` · `out 9`
calls: [indexedCount](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-index-strings-ts), [regeneratedIndex](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-index-strings-ts), [upToDate](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-index-strings-ts), [wroteFile](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-index-strings-ts), [wroteFile](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-index-strings-ts), [print](38-Anatomy.GovLab-Docs#file-docs-core-reporters-base-reporter-ts), [print](38-Anatomy.GovLab-Docs#file-docs-core-reporters-base-reporter-ts), [print](38-Anatomy.GovLab-Docs#file-docs-core-reporters-base-reporter-ts), [print](38-Anatomy.GovLab-Docs#file-docs-core-reporters-base-reporter-ts)
called by: none

renderIndex:55
**entry** · `in 0` · `out 2`
calls: [renderIndexMarkdown](38-Anatomy.GovLab-Docs#file-docs-core-formatters-index-formatter-ts), [readTextSafe](38-Anatomy.GovLab-Docs#file-docs-core-loaders-base-loader-ts)
called by: none

payloadOf:41
**entry** · `in 0` · `out 1`
calls: [roleOf](38-Anatomy.GovLab-Docs#file-docs-core-formatters-index-formatter-ts)
called by: none

POSIX_SEPARATOR:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NAME_DOT:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

groupOf:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

cut:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

bare:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

byGroupOf:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

packages:56
**isolated** · `in 0` · `out 0`
calls: none
called by: none

info:58
**isolated** · `in 0` · `out 0`
calls: none
called by: none

byGroup:66
**isolated** · `in 0` · `out 0`
calls: none
called by: none

base:67
**isolated** · `in 0` · `out 0`
calls: none
called by: none

payload:68
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rendered:82
**isolated** · `in 0` · `out 0`
calls: none
called by: none

markdownHealed:83
**isolated** · `in 0` · `out 0`
calls: none
called by: none

jsonHealed:84
**isolated** · `in 0` · `out 0`
calls: none
called by: none

healed:86
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 380 steps

### Syntax kinds

identifier 161

property_identifier 66

member_expression 53

arguments 44

call_expression 43

import_specifier 19

lexical_declaration 19

variable_declarator 19

### Once only

program 1

unary_expression 1

for_in_statement 1

assignment_expression 1

shorthand_property_identifier 1

new_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.6202d678143e5c5af555a9475d7fee1ad162e51640928026622272a587aaf941.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [coordinators](#folder-docs-core-coordinators)

## markdown.coordinator.ts

- Subject: markdown
- Concern: coordinator
- Layer: application

### Stats

Files 1

Lines of code 22

Blank lines 2

Bytes 1081

Definitions 5

Exported 2

Callable 2

Call edges 5

isolated flow 3

entry flow 1

relay flow 1

Findings no anomalies

runFix:21
**relay** · `in 1` · `out 2`
calls: [fixSummary](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-finding-strings-ts), [print](38-Anatomy.GovLab-Docs#file-docs-core-reporters-base-reporter-ts)
called by: [run](38-Anatomy.GovLab-Docs#file-docs-runtime-entrypoints-document-entrypoint-ts)

fixDocument:10
**entry** · `in 0` · `out 3`
calls: [fixedDocument](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-finding-strings-ts), [isGeneratedDoc](38-Anatomy.GovLab-Docs#file-docs-core-predicates-document-predicate-ts), [print](38-Anatomy.GovLab-Docs#file-docs-core-reporters-base-reporter-ts)
called by: none

source:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

next:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fixed:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 92 steps

### Syntax kinds

identifier 44

call_expression 12

arguments 12

import_specifier 9

string 9

import_statement 8

import_clause 8

named_imports 8

### Once only

program 1

if_statement 1

parenthesized_expression 1

false 1

true 1

export_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.381ed9257fb84d2075a87de4a453b4aa3d2c490b2b770591db8c5861dcf7a7ec.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [coordinators](#folder-docs-core-coordinators)

## system.coordinator.ts

- Subject: system
- Concern: coordinator
- Layer: application

### Stats

Files 1

Lines of code 27

Blank lines 2

Bytes 1441

Definitions 6

Exported 2

Callable 2

Call edges 6

isolated flow 4

entry flow 2

Findings no anomalies

runSystem:22
**entry** · `in 0` · `out 5`
calls: [systemRegenerated](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-system-strings-ts), [systemUpToDate](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-system-strings-ts), [systemWrote](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-system-strings-ts), [print](38-Anatomy.GovLab-Docs#file-docs-core-reporters-base-reporter-ts), [print](38-Anatomy.GovLab-Docs#file-docs-core-reporters-base-reporter-ts)
called by: none

renderSystem:12
**entry** · `in 0` · `out 1`
calls: [systemHardening](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-system-strings-ts)
called by: none

doc:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

markdown:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[first]: 15

**isolated** · `in 0` · `out 0`
calls: none
called by: none

healed:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 118 steps

### Syntax kinds

identifier 56

arguments 16

call_expression 14

import_specifier 13

string 11

import_statement 10

import_clause 10

named_imports 10

### Once only

program 1

array_pattern 1

undefined 1

throw_statement 1

export_statement 1

ternary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.7a132d428f32b8b94abaab3dbb0f5bdff175b4693d7e95cd4bb078a40f185dae.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [coordinators](#folder-docs-core-coordinators)

## template.coordinator.ts

- Subject: template
- Concern: coordinator
- Layer: application

### Stats

Files 1

Lines of code 110

Blank lines 8

Bytes 4410

Definitions 25

Exported 6

Callable 7

Call edges 12

isolated flow 19

relay flow 3

entry flow 2

leaf flow 1

Findings no anomalies

runNew:95
**relay** · `in 1` · `out 6`
calls: [alreadyExists](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-template-strings-ts), [created](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-template-strings-ts), [assertName](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-template-coordinator-ts), [statusFor](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-template-coordinator-ts), [renderTemplate](38-Anatomy.GovLab-Docs#file-docs-core-formatters-template-formatter-ts), [print](38-Anatomy.GovLab-Docs#file-docs-core-reporters-base-reporter-ts)
called by: [newDocument](38-Anatomy.GovLab-Docs#file-docs-runtime-entrypoints-document-entrypoint-ts)

hintFor:66
**relay** · `in 1` · `out 2`
calls: [concernHint](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-template-strings-ts), [memberHint](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-template-strings-ts)
called by: [locate](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-template-coordinator-ts)

assertName:59
**relay** · `in 1` · `out 1`
calls: [brokenName](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-template-strings-ts)
called by: [runNew](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-template-coordinator-ts)

statusFor:88
**leaf** · `in 1` · `out 0`
calls: none
called by: [runNew](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-template-coordinator-ts)

locate:73
**entry** · `in 0` · `out 2`
calls: [unplaceable](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-template-strings-ts), [hintFor](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-template-coordinator-ts)
called by: none

composedName:41
**entry** · `in 0` · `out 1`
calls: [notActivity](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-template-strings-ts)
called by: none

LIST_SEPARATOR:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

VERB_JOIN:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DIRECTIVE_MOOD:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MODULE_AXIS:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CURRENT_STATUS:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PLANNED_STATUS:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CONCERN_REASONS:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MEMBER_REASONS:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

resolveForm:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

valid:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

verb:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

activities:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[defect]: 60

**isolated** · `in 0` · `out 0`
calls: none
called by: none

result:74
**isolated** · `in 0` · `out 0`
calls: none
called by: none

def:96
**isolated** · `in 0` · `out 0`
calls: none
called by: none

name:97
**isolated** · `in 0` · `out 0`
calls: none
called by: none

path:99
**isolated** · `in 0` · `out 0`
calls: none
called by: none

absolute:100
**isolated** · `in 0` · `out 0`
calls: none
called by: none

summary:104
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 451 steps

### Syntax kinds

identifier 194

property_identifier 70

member_expression 59

arguments 42

call_expression 34

type_annotation 27

lexical_declaration 26

variable_declarator 26

### Once only

program 1

arrow_function 1

unary_expression 1

export_statement 1

true 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.c0964fdd6584bd90136942032302d9d838de7d4b682f17115103d7a017d003c8.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [coordinators](#folder-docs-core-coordinators)

## validation.coordinator.ts

- Subject: validation
- Concern: coordinator
- Layer: application

### Stats

Files 1

Lines of code 182

Blank lines 16

Bytes 7902

Definitions 46

Exported 42

Callable 13

Call edges 26

isolated flow 34

entry flow 11

leaf flow 1

Findings no anomalies

resolves:98
**leaf** · `in 1` · `out 0`
calls: none
called by: [ontologyFindings](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-validation-coordinator-ts)

emitGraph:175
**entry** · `in 0` · `out 6`
calls: [deadNameEdge](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-document-strings-ts), [dependsOnCycle](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-document-strings-ts), [duplicateDocName](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-document-strings-ts), [printErr](38-Anatomy.GovLab-Docs#file-docs-core-reporters-base-reporter-ts), [printErr](38-Anatomy.GovLab-Docs#file-docs-core-reporters-base-reporter-ts), [printErr](38-Anatomy.GovLab-Docs#file-docs-core-reporters-base-reporter-ts)
called by: none

report:141
**entry** · `in 0` · `out 3`
calls: [summaryLine](38-Anatomy.GovLab-Docs#file-docs-core-formatters-finding-formatter-ts), [print](38-Anatomy.GovLab-Docs#file-docs-core-reporters-base-reporter-ts), [emitFindings](38-Anatomy.GovLab-Docs#file-docs-core-reporters-finding-reporter-ts)
called by: none

emitNames:189
**entry** · `in 0` · `out 3`
calls: [docNameFinding](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-document-strings-ts), [expectedText](38-Anatomy.GovLab-Docs#file-docs-core-formatters-finding-formatter-ts), [printErr](38-Anatomy.GovLab-Docs#file-docs-core-reporters-base-reporter-ts)
called by: none

analyze:68
**entry** · `in 0` · `out 2`
calls: [countFindings](38-Anatomy.GovLab-Docs#file-docs-core-counters-finding-counter-ts), [isGeneratedDoc](38-Anatomy.GovLab-Docs#file-docs-core-predicates-document-predicate-ts)
called by: none

refFindings:85
**entry** · `in 0` · `out 2`
calls: [refScanOf](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-document-analyzer-ts), [resolveRefs](38-Anatomy.GovLab-Docs#file-docs-core-validators-reference-validator-ts)
called by: none

ontologyFindings:92
**entry** · `in 0` · `out 2`
calls: [unresolvedOntologyRef](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-reference-strings-ts), [resolves](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-validation-coordinator-ts)
called by: none

slotFindings:116
**entry** · `in 0` · `out 2`
calls: [unboundSlot](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-reference-strings-ts), [slotRefs](38-Anatomy.GovLab-Docs#file-docs-core-parsers-binding-parser-ts)
called by: none

emitCollisions:155
**entry** · `in 0` · `out 2`
calls: [pathCollision](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-finding-strings-ts), [printErr](38-Anatomy.GovLab-Docs#file-docs-core-reporters-base-reporter-ts)
called by: none

emitGoverns:163
**entry** · `in 0` · `out 2`
calls: [deadGovernsEdge](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-document-strings-ts), [printErr](38-Anatomy.GovLab-Docs#file-docs-core-reporters-base-reporter-ts)
called by: none

constructor:57
**entry** · `in 0` · `out 1`
calls: [createMermaidChecker](38-Anatomy.GovLab-Docs#file-docs-core-validators-diagram-validator-ts)
called by: none

slotTable:104
**entry** · `in 0` · `out 1`
calls: [slotFamiliesOf](38-Anatomy.GovLab-Docs#file-docs-core-parsers-binding-parser-ts)
called by: none

POSIX_SEPARATOR:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CYCLE_JOIN:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SOURCE_JOIN:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SlotTable:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DocValidator:48
**isolated** · `in 0` · `out 0`
calls: none
called by: none

context:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

docNodes:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

locationEntries:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

mermaid:52
**isolated** · `in 0` · `out 0`
calls: none
called by: none

nameFindings:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

resolveRef:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

slots:55
**isolated** · `in 0` · `out 0`
calls: none
called by: none

run:62
**isolated** · `in 0` · `out 0`
calls: none
called by: none

entries:63
**isolated** · `in 0` · `out 0`
calls: none
called by: none

perDoc:64
**isolated** · `in 0` · `out 0`
calls: none
called by: none

source:69
**isolated** · `in 0` · `out 0`
calls: none
called by: none

meta:73
**isolated** · `in 0` · `out 0`
calls: none
called by: none

all:75
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[segment = ""]: 86

**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ root }:87
**isolated** · `in 0` · `out 0`
calls: none
called by: none

roots:88
**isolated** · `in 0` · `out 0`
calls: none
called by: none

refs:93
**isolated** · `in 0` · `out 0`
calls: none
called by: none

adapter:105
**isolated** · `in 0` · `out 0`
calls: none
called by: none

declared:110
**isolated** · `in 0` · `out 0`
calls: none
called by: none

table:117
**isolated** · `in 0` · `out 0`
calls: none
called by: none

register:126
**isolated** · `in 0` · `out 0`
calls: none
called by: none

entry:127
**isolated** · `in 0` · `out 0`
calls: none
called by: none

node:131
**isolated** · `in 0` · `out 0`
calls: none
called by: none

names:135
**isolated** · `in 0` · `out 0`
calls: none
called by: none

totals:145
**isolated** · `in 0` · `out 0`
calls: none
called by: none

collisions:156
**isolated** · `in 0` · `out 0`
calls: none
called by: none

dead:164
**isolated** · `in 0` · `out 0`
calls: none
called by: none

graph:176
**isolated** · `in 0` · `out 0`
calls: none
called by: none

flat:190
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 738 steps

### Syntax kinds

identifier 245

property_identifier 156

member_expression 117

call_expression 76

arguments 76

import_specifier 45

this 39

type_annotation 34

### Once only

program 1

interface_declaration 1

interface_body 1

export_statement 1

class_declaration 1

class_body 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.fb02c33fcfbef7aafa1d61c02e7690e33d2023b4abf55b8851568a21c01e0f92.generated.txt)

[root](#folder-docs) [core](#folder-docs-core)

## counters

A **concern** on the **operations** layer holding **2** files, **50** lines of code, **18** definitions and **2** call edges.

### Stats

Files 2

Lines of code 50

Blank lines 8

Bytes 2513

Definitions 18

Exported 6

Callable 7

Call edges 2

isolated flow 15

leaf flow 2

entry flow 1

Findings no anomalies

the folder's walk 255 steps

### Files

[finding.counter.ts](#file-docs-core-counters-finding-counter-ts)

- Subject: finding
- Concern: counter
- Layer: operations
- 10 lines of code
- 2 definitions
- 0 call edges

[source.counter.ts](#file-docs-core-counters-source-counter-ts)

- Subject: source
- Concern: counter
- Layer: operations
- 40 lines of code
- 16 definitions
- 2 call edges

[root](#folder-docs) [core](#folder-docs-core) [counters](#folder-docs-core-counters)

## finding.counter.ts

- Subject: finding
- Concern: counter
- Layer: operations

### Stats

Files 1

Lines of code 10

Blank lines 2

Bytes 590

Definitions 2

Exported 2

Callable 2

Call edges 0

isolated flow 1

leaf flow 1

Findings no anomalies

countFindings:4
**leaf** · `in 1` · `out 0`
calls: none
called by: [analyze](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-validation-coordinator-ts)

sumCategories:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 60 steps

### Syntax kinds

identifier 25

required_parameter 7

member_expression 7

property_identifier 7

formal_parameters 5

type_annotation 4

call_expression 4

arguments 4

### Once only

program 1

readonly_type 1

array_type 1

generic_type 1

type_arguments 1

array 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.7f76cbe489925cb792daf4c33e91e5f3ca7b03d548244ec425d75ac3f919019b.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [counters](#folder-docs-core-counters)

## source.counter.ts

- Subject: source
- Concern: counter
- Layer: operations

### Stats

Files 1

Lines of code 40

Blank lines 6

Bytes 1923

Definitions 16

Exported 4

Callable 5

Call edges 2

isolated flow 14

entry flow 1

leaf flow 1

Findings no anomalies

isSourceFile:16
**leaf** · `in 1` · `out 0`
calls: none
called by: [countSourceFiles](38-Anatomy.GovLab-Docs#file-docs-core-counters-source-counter-ts)

countSourceFiles:20
**entry** · `in 0` · `out 2`
calls: [isSourceFile](38-Anatomy.GovLab-Docs#file-docs-core-counters-source-counter-ts), [walkFiles](38-Anatomy.GovLab-Docs#file-docs-core-loaders-base-loader-ts)
called by: none

SOURCE_SUFFIXES:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

COUNTABLE_SUFFIXES:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CONFIG_SUFFIXES:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BARREL_FILE:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GENERATED_MARK:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LINE_COMMENT:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

isExcluded:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

isCountableSource:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

base:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

countLoc:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

trimmed:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

collectSourceStats:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

files:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

loc:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 195 steps

### Syntax kinds

identifier 79

call_expression 22

arguments 22

string 21

property_identifier 21

string_fragment 20

member_expression 20

lexical_declaration 16

### Once only

program 1

await_expression 1

if_statement 1

parenthesized_expression 1

false 1

escape_sequence 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.1200a3ba741ef16400fe1251e1dc23fd06753895ad55c2b6102a50d281563771.generated.txt)

[root](#folder-docs) [core](#folder-docs-core)

## factories

A **concern** on the **infrastructure** layer holding **8** files, **679** lines of code, **156** definitions and **53** call edges.

### Stats

Files 8

Lines of code 679

Blank lines 72

Bytes 30000

Definitions 156

Exported 109

Callable 67

Call edges 53

isolated flow 115

entry flow 21

leaf flow 13

relay flow 7

Findings no anomalies

the folder's walk 2759 steps

### Files

[code.typescript.factory.ts](#file-docs-core-factories-code-typescript-factory-ts)

- Subject: code
- Concern: factory
- Variant: typescript
- Layer: infrastructure
- 16 lines of code
- 5 definitions
- 3 call edges

[diagram.factory.ts](#file-docs-core-factories-diagram-factory-ts)

- Subject: diagram
- Concern: factory
- Layer: infrastructure
- 55 lines of code
- 16 definitions
- 3 call edges

[document.factory.ts](#file-docs-core-factories-document-factory-ts)

- Subject: document
- Concern: factory
- Layer: infrastructure
- 96 lines of code
- 18 definitions
- 13 call edges

[document.output.factory.ts](#file-docs-core-factories-document-output-factory-ts)

- Subject: document
- Concern: factory
- Variant: output
- Layer: infrastructure
- 116 lines of code
- 24 definitions
- 1 call edges

[environment.factory.ts](#file-docs-core-factories-environment-factory-ts)

- Subject: environment
- Concern: factory
- Layer: infrastructure
- 117 lines of code
- 26 definitions
- 10 call edges

[graph.typescript.factory.ts](#file-docs-core-factories-graph-typescript-factory-ts)

- Subject: graph
- Concern: factory
- Variant: typescript
- Layer: infrastructure
- 178 lines of code
- 42 definitions
- 8 call edges

[registry.factory.ts](#file-docs-core-factories-registry-factory-ts)

- Subject: registry
- Concern: factory
- Layer: infrastructure
- 80 lines of code
- 20 definitions
- 11 call edges

[seed.factory.ts](#file-docs-core-factories-seed-factory-ts)

- Subject: seed
- Concern: factory
- Layer: infrastructure
- 21 lines of code
- 5 definitions
- 4 call edges

[root](#folder-docs) [core](#folder-docs-core) [factories](#folder-docs-core-factories)

## code.typescript.factory.ts

- Subject: code
- Concern: factory
- Variant: typescript
- Layer: infrastructure

### Stats

Files 1

Lines of code 16

Blank lines 3

Bytes 862

Definitions 5

Exported 5

Callable 3

Call edges 3

entry flow 2

isolated flow 2

relay flow 1

Findings no anomalies

mkNodeId:13
**relay** · `in 1` · `out 1`
calls: [nodeId](38-Anatomy.GovLab-Docs#file-docs-core-normalizers-diagram-normalizer-ts)
called by: [#handleIdentifierCall](38-Anatomy.GovLab-Docs#file-docs-core-visitors-code-typescript-visitor-ts)

sourceOf:7
**entry** · `in 0` · `out 1`
calls: [relFromModules](38-Anatomy.GovLab-Docs#file-docs-core-resolvers-source-resolver-ts)
called by: none

declId:17
**entry** · `in 0` · `out 1`
calls: [nodeId](38-Anatomy.GovLab-Docs#file-docs-core-normalizers-diagram-normalizer-ts)
called by: none

file:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

position:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 87 steps

### Syntax kinds

identifier 33

property_identifier 13

call_expression 11

member_expression 11

arguments 11

string_fragment 8

type_annotation 6

import_statement 5

### Once only

program 1

object 1

binary_expression 1

number 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.460ff46de4c7438313e5b1860fb0c47fa2009f7b836ca209500724533ba28ad0.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [factories](#folder-docs-core-factories)

## diagram.factory.ts

- Subject: diagram
- Concern: factory
- Layer: infrastructure

### Stats

Files 1

Lines of code 55

Blank lines 6

Bytes 2680

Definitions 16

Exported 14

Callable 6

Call edges 3

isolated flow 12

entry flow 2

leaf flow 2

Findings no anomalies

shapedContext:31
**leaf** · `in 1` · `out 0`
calls: none
called by: [diagramContextFor](38-Anatomy.GovLab-Docs#file-docs-core-factories-diagram-factory-ts)

moduleDepsFor:35
**leaf** · `in 1` · `out 0`
calls: none
called by: [diagramContextFor](38-Anatomy.GovLab-Docs#file-docs-core-factories-diagram-factory-ts)

diagramContextFor:40
**entry** · `in 0` · `out 2`
calls: [moduleDepsFor](38-Anatomy.GovLab-Docs#file-docs-core-factories-diagram-factory-ts), [shapedContext](38-Anatomy.GovLab-Docs#file-docs-core-factories-diagram-factory-ts)
called by: none

loadPackage:13
**entry** · `in 0` · `out 1`
calls: [isPlainRecord](38-Anatomy.GovLab-Docs#file-docs-core-predicates-record-predicate-ts)
called by: none

parsed:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

packageName:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ name }:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

scriptsOf:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

declared:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

entries:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

deps:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pkg:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

name:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

codeGraph:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

typeGraph:48
**isolated** · `in 0` · `out 0`
calls: none
called by: none

scripts:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 223 steps

### Syntax kinds

identifier 98

predefined_type 19

string 17

string_fragment 17

type_annotation 17

call_expression 17

arguments 17

lexical_declaration 16

### Once only

program 1

object_pattern 1

shorthand_property_identifier_pattern 1

object_type 1

property_signature 1

type_predicate_annotation 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.04a7ed66cfff0dfd9aebb7a9b949b4e032707b8cbcad86dd8f26f9f434b85a7e.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [factories](#folder-docs-core-factories)

## document.factory.ts

- Subject: document
- Concern: factory
- Layer: infrastructure

### Stats

Files 1

Lines of code 96

Blank lines 6

Bytes 4709

Definitions 18

Exported 6

Callable 5

Call edges 13

isolated flow 12

leaf flow 3

relay flow 2

entry flow 1

Findings no anomalies

buildContext:55
**relay** · `in 1` · `out 4`
calls: [readPublicSurface](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-surface-analyzer-ts), [repoMetricsFor](38-Anatomy.GovLab-Docs#file-docs-core-factories-document-factory-ts), [resolveConcepts](38-Anatomy.GovLab-Docs#file-docs-core-factories-document-factory-ts), [resolvePrinciples](38-Anatomy.GovLab-Docs#file-docs-core-factories-document-factory-ts)
called by: [createModuleDocs](38-Anatomy.GovLab-Docs#file-docs-core-factories-document-factory-ts)

repoMetricsFor:43
**relay** · `in 1` · `out 1`
calls: [derive](38-Anatomy.GovLab-Docs#file-docs-core-factories-document-factory-ts)
called by: [buildContext](38-Anatomy.GovLab-Docs#file-docs-core-factories-document-factory-ts)

resolvePrinciples:29
**leaf** · `in 1` · `out 0`
calls: none
called by: [buildContext](38-Anatomy.GovLab-Docs#file-docs-core-factories-document-factory-ts)

resolveConcepts:34
**leaf** · `in 1` · `out 0`
calls: none
called by: [buildContext](38-Anatomy.GovLab-Docs#file-docs-core-factories-document-factory-ts)

derive:48
**leaf** · `in 1` · `out 0`
calls: none
called by: [repoMetricsFor](38-Anatomy.GovLab-Docs#file-docs-core-factories-document-factory-ts)

createModuleDocs:76
**entry** · `in 0` · `out 8`
calls: [buildContext](38-Anatomy.GovLab-Docs#file-docs-core-factories-document-factory-ts), [generateModuleDoc](38-Anatomy.GovLab-Docs#file-docs-core-formatters-readme-formatter-ts), [declaredDocLocation](38-Anatomy.GovLab-Docs#file-docs-core-resolvers-location-resolver-ts), [governConcepts](38-Anatomy.GovLab-Docs#file-docs-core-validators-governance-validator-ts), [governPrinciples](38-Anatomy.GovLab-Docs#file-docs-core-validators-governance-validator-ts), [ontologyDuplicateFindings](38-Anatomy.GovLab-Docs#file-docs-core-validators-governance-validator-ts), [governDeclaredDocs](38-Anatomy.GovLab-Docs#file-docs-core-validators-manifest-prose-validator-ts), [governManifest](38-Anatomy.GovLab-Docs#file-docs-core-validators-manifest-prose-validator-ts)
called by: none

REPO_METRICS_KEY:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

declared:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ids:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

concept:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

manifest:56
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pkg:57
**isolated** · `in 0` · `out 0`
calls: none
called by: none

name:58
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ archRelations, conceptMap, consumerRoot, hostTokens }:77
**isolated** · `in 0` · `out 0`
calls: none
called by: none

registries:78
**isolated** · `in 0` · `out 0`
calls: none
called by: none

locationOptions:83
**isolated** · `in 0` · `out 0`
calls: none
called by: none

declaredContext:84
**isolated** · `in 0` · `out 0`
calls: none
called by: none

contextDeps:85
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 390 steps

### Syntax kinds

identifier 165

property_identifier 57

member_expression 32

import_specifier 29

call_expression 25

arguments 25

pair 25

string 21

### Once only

program 1

optional_chain 1

union_type 1

literal_type 1

if_statement 1

parenthesized_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.de5164d1b8aad79ec9267e5699eacd8084cb2bb3293a0edc29018fd7012dba5e.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [factories](#folder-docs-core-factories)

## document.output.factory.ts

- Subject: document
- Concern: factory
- Variant: output
- Layer: infrastructure

### Stats

Files 1

Lines of code 116

Blank lines 13

Bytes 4913

Definitions 24

Exported 19

Callable 11

Call edges 1

isolated flow 23

entry flow 1

Findings no anomalies

withoutRepoMetrics:16
**entry** · `in 0` · `out 1`
calls: [stripConcern](38-Anatomy.GovLab-Docs#file-docs-core-converters-layer-converter-ts)
called by: none

LABEL_SEPARATOR:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

unchanged:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

membersBelow:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

prefix:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SpecOutputs:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

discoverAll:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

engine:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

formatMarkdown:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

root:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

constructor:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

moduleOutputs:42
**isolated** · `in 0` · `out 0`
calls: none
called by: none

members:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

charts:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

hasCharts:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

composeReadme:56
**isolated** · `in 0` · `out 0`
calls: none
called by: none

body:57
**isolated** · `in 0` · `out 0`
calls: none
called by: none

readmeSpecs:61
**isolated** · `in 0` · `out 0`
calls: none
called by: none

docLocation:76
**isolated** · `in 0` · `out 0`
calls: none
called by: none

documentSpec:87
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rel:88
**isolated** · `in 0` · `out 0`
calls: none
called by: none

documentSpecs:105
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ documents }:106
**isolated** · `in 0` · `out 0`
calls: none
called by: none

chartSpecs:110
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 405 steps

### Syntax kinds

identifier 134

property_identifier 84

member_expression 49

arguments 33

type_annotation 31

call_expression 30

pair 23

required_parameter 22

### Once only

program 1

readonly_type 1

export_statement 1

class_declaration 1

class_body 1

number 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.26074f54c9e5e2377b25eb3d0e3cab7b9492e031ad13edd1fabe1e0c2e38c26e.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [factories](#folder-docs-core-factories)

## environment.factory.ts

- Subject: environment
- Concern: factory
- Layer: infrastructure

### Stats

Files 1

Lines of code 117

Blank lines 8

Bytes 4868

Definitions 26

Exported 14

Callable 9

Call edges 10

isolated flow 17

entry flow 5

leaf flow 3

relay flow 1

Findings no anomalies

excluded:85
**leaf** · `in 4` · `out 0`
calls: none
called by: [indexPaths](38-Anatomy.GovLab-Docs#file-docs-core-factories-environment-factory-ts), [indexPaths](38-Anatomy.GovLab-Docs#file-docs-core-factories-environment-factory-ts), [walk](38-Anatomy.GovLab-Docs#file-docs-core-factories-environment-factory-ts), [walkFiles](38-Anatomy.GovLab-Docs#file-docs-core-loaders-base-loader-ts)

indexPaths:27
**relay** · `in 1` · `out 3`
calls: [excluded](38-Anatomy.GovLab-Docs#file-docs-core-factories-environment-factory-ts), [excluded](38-Anatomy.GovLab-Docs#file-docs-core-factories-environment-factory-ts), [readDirSafe](38-Anatomy.GovLab-Docs#file-docs-core-loaders-base-loader-ts)
called by: [fileIndexOf](38-Anatomy.GovLab-Docs#file-docs-core-factories-environment-factory-ts)

posixRelative:23
**leaf** · `in 1` · `out 0`
calls: none
called by: [toRelative](38-Anatomy.GovLab-Docs#file-docs-core-factories-environment-factory-ts)

walker:57
**leaf** · `in 1` · `out 0`
calls: none
called by: [docsHostFor](38-Anatomy.GovLab-Docs#file-docs-core-factories-environment-factory-ts)

delegatedRoots:51
**entry** · `in 0` · `out 2`
calls: [discoverManifests](38-Anatomy.GovLab-Docs#file-docs-core-loaders-manifest-loader-ts), [isPlainRecord](38-Anatomy.GovLab-Docs#file-docs-core-predicates-record-predicate-ts)
called by: none

walk:58
**entry** · `in 0` · `out 2`
calls: [excluded](38-Anatomy.GovLab-Docs#file-docs-core-factories-environment-factory-ts), [readDirSafe](38-Anatomy.GovLab-Docs#file-docs-core-loaders-base-loader-ts)
called by: none

fileIndexOf:45
**entry** · `in 0` · `out 1`
calls: [indexPaths](38-Anatomy.GovLab-Docs#file-docs-core-factories-environment-factory-ts)
called by: none

docsHostFor:74
**entry** · `in 0` · `out 1`
calls: [walker](38-Anatomy.GovLab-Docs#file-docs-core-factories-environment-factory-ts)
called by: none

toRelative:91
**entry** · `in 0` · `out 1`
calls: [posixRelative](38-Anatomy.GovLab-Docs#file-docs-core-factories-environment-factory-ts)
called by: none

DOCS_TOOL:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

POSIX_SEPARATOR:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

relPath:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

folder:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

index:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

full:60
**isolated** · `in 0` · `out 0`
calls: none
called by: none

underHarness:70
**isolated** · `in 0` · `out 0`
calls: none
called by: none

root:75
**isolated** · `in 0` · `out 0`
calls: none
called by: none

config:76
**isolated** · `in 0` · `out 0`
calls: none
called by: none

docs:77
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ harness }:78
**isolated** · `in 0` · `out 0`
calls: none
called by: none

harnessRoot:79
**isolated** · `in 0` · `out 0`
calls: none
called by: none

userReg:80
**isolated** · `in 0` · `out 0`
calls: none
called by: none

topLevel:86
**isolated** · `in 0` · `out 0`
calls: none
called by: none

registries:92
**isolated** · `in 0` · `out 0`
calls: none
called by: none

locationOptions:93
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ctx:94
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 445 steps

### Syntax kinds

identifier 195

property_identifier 59

arguments 43

call_expression 40

member_expression 36

lexical_declaration 26

variable_declarator 26

type_annotation 26

### Once only

program 1

for_in_statement 1

subscript_expression 1

template_string 1

lookup_type 1

object_pattern 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.6d0cd96457ad8474da3d0571b642e4000f8d8eb4182537ff275349441e3f67c4.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [factories](#folder-docs-core-factories)

## graph.typescript.factory.ts

- Subject: graph
- Concern: factory
- Variant: typescript
- Layer: infrastructure

### Stats

Files 1

Lines of code 178

Blank lines 21

Bytes 7559

Definitions 42

Exported 37

Callable 20

Call edges 8

isolated flow 35

entry flow 5

leaf flow 1

relay flow 1

Findings no anomalies

seedableMember:20
**relay** · `in 1` · `out 2`
calls: [isPrivate](38-Anatomy.GovLab-Docs#file-docs-core-factories-graph-typescript-factory-ts), [memberName](38-Anatomy.GovLab-Docs#file-docs-core-selectors-code-typescript-selector-ts)
called by: [#seedMember](38-Anatomy.GovLab-Docs#file-docs-core-factories-graph-typescript-factory-ts)

isPrivate:15
**leaf** · `in 1` · `out 0`
calls: none
called by: [seedableMember](38-Anatomy.GovLab-Docs#file-docs-core-factories-graph-typescript-factory-ts)

#seedMember:62
**entry** · `in 0` · `out 2`
calls: [seedableMember](38-Anatomy.GovLab-Docs#file-docs-core-factories-graph-typescript-factory-ts), [memberName](38-Anatomy.GovLab-Docs#file-docs-core-selectors-code-typescript-selector-ts)
called by: none

#newClassIn:89
**entry** · `in 0` · `out 1`
calls: [inPackage](38-Anatomy.GovLab-Docs#file-docs-core-predicates-code-typescript-predicate-ts)
called by: none

visit:118
**entry** · `in 0` · `out 1`
calls: [isFunctionLike](38-Anatomy.GovLab-Docs#file-docs-core-predicates-code-typescript-predicate-ts)
called by: none

#exportedDecl:159
**entry** · `in 0` · `out 1`
calls: [firstDeclaration](38-Anatomy.GovLab-Docs#file-docs-core-selectors-code-typescript-selector-ts)
called by: none

#walkFunctionBody:176
**entry** · `in 0` · `out 1`
calls: [collectReturnedApi](38-Anatomy.GovLab-Docs#file-docs-core-selectors-surface-selector-ts)
called by: none

SeedableMember:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

modifiers:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

callable:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TsGraphBuilder:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

#checker:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

#dirPosix:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

#program:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

#store:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

#visitor:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

constructor:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

unresolved:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

result:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

seedAll:48
**isolated** · `in 0` · `out 0`
calls: none
called by: none

#visitOnce:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ body }:66
**isolated** · `in 0` · `out 0`
calls: none
called by: none

#seedClassMethods:75
**isolated** · `in 0` · `out 0`
calls: none
called by: none

#seedClass:81
**isolated** · `in 0` · `out 0`
calls: none
called by: none

inner:90
**isolated** · `in 0` · `out 0`
calls: none
called by: none

symbol:94
**isolated** · `in 0` · `out 0`
calls: none
called by: none

#returnedClasses:108
**isolated** · `in 0` · `out 0`
calls: none
called by: none

seen:109
**isolated** · `in 0` · `out 0`
calls: none
called by: none

#returnedClassesInBlock:116
**isolated** · `in 0` · `out 0`
calls: none
called by: none

out:117
**isolated** · `in 0` · `out 0`
calls: none
called by: none

#seedOne:131
**isolated** · `in 0` · `out 0`
calls: none
called by: none

file:132
**isolated** · `in 0` · `out 0`
calls: none
called by: none

decl:140
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fn:141
**isolated** · `in 0` · `out 0`
calls: none
called by: none

#seedModule:151
**isolated** · `in 0` · `out 0`
calls: none
called by: none

moduleSymbol:160
**isolated** · `in 0` · `out 0`
calls: none
called by: none

exported:161
**isolated** · `in 0` · `out 0`
calls: none
called by: none

#seedFunction:167
**isolated** · `in 0` · `out 0`
calls: none
called by: none

id:168
**isolated** · `in 0` · `out 0`
calls: none
called by: none

kind:170
**isolated** · `in 0` · `out 0`
calls: none
called by: none

#seedApi:189
**isolated** · `in 0` · `out 0`
calls: none
called by: none

mid:190
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 793 steps

### Syntax kinds

identifier 276

member_expression 125

property_identifier 104

arguments 81

call_expression 80

private_property_identifier 65

type_annotation 56

this 47

### Once only

program 1

type_alias_declaration 1

type_predicate_annotation 1

type_predicate 1

export_statement 1

class_declaration 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.54247c8daaa05d2f1e3c947a599ea9f1406d76c1c046e7e308a2f58442adde9b.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [factories](#folder-docs-core-factories)

## registry.factory.ts

- Subject: registry
- Concern: factory
- Layer: infrastructure

### Stats

Files 1

Lines of code 80

Blank lines 12

Bytes 3293

Definitions 20

Exported 12

Callable 10

Call edges 11

isolated flow 12

entry flow 4

leaf flow 2

relay flow 2

Findings no anomalies

hasText:9
**leaf** · `in 4` · `out 0`
calls: none
called by: [addConcern](38-Anatomy.GovLab-Docs#file-docs-core-factories-registry-factory-ts), [concernOf](38-Anatomy.GovLab-Docs#file-docs-core-factories-registry-factory-ts), [isValidForm](38-Anatomy.GovLab-Docs#file-docs-core-factories-registry-factory-ts), [isValidForm](38-Anatomy.GovLab-Docs#file-docs-core-factories-registry-factory-ts)

isValidForm:22
**relay** · `in 1` · `out 4`
calls: [hasFormAxes](38-Anatomy.GovLab-Docs#file-docs-core-factories-registry-factory-ts), [hasText](38-Anatomy.GovLab-Docs#file-docs-core-factories-registry-factory-ts), [hasText](38-Anatomy.GovLab-Docs#file-docs-core-factories-registry-factory-ts), [isRecord](38-Anatomy.GovLab-Docs#file-docs-core-predicates-record-predicate-ts)
called by: [addForm](38-Anatomy.GovLab-Docs#file-docs-core-factories-registry-factory-ts)

isValidRefVerb:36
**relay** · `in 1` · `out 1`
calls: [isRecord](38-Anatomy.GovLab-Docs#file-docs-core-predicates-record-predicate-ts)
called by: [addRefVerb](38-Anatomy.GovLab-Docs#file-docs-core-factories-registry-factory-ts)

hasFormAxes:14
**leaf** · `in 1` · `out 0`
calls: none
called by: [isValidForm](38-Anatomy.GovLab-Docs#file-docs-core-factories-registry-factory-ts)

concernOf:29
**entry** · `in 0` · `out 2`
calls: [hasText](38-Anatomy.GovLab-Docs#file-docs-core-factories-registry-factory-ts), [isRecord](38-Anatomy.GovLab-Docs#file-docs-core-predicates-record-predicate-ts)
called by: none

addConcern:73
**entry** · `in 0` · `out 2`
calls: [hasText](38-Anatomy.GovLab-Docs#file-docs-core-factories-registry-factory-ts), [isRecord](38-Anatomy.GovLab-Docs#file-docs-core-predicates-record-predicate-ts)
called by: none

addRefVerb:60
**entry** · `in 0` · `out 1`
calls: [isValidRefVerb](38-Anatomy.GovLab-Docs#file-docs-core-factories-registry-factory-ts)
called by: none

addForm:66
**entry** · `in 0` · `out 1`
calls: [isValidForm](38-Anatomy.GovLab-Docs#file-docs-core-factories-registry-factory-ts)
called by: none

VERB_KEY:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CONCERN_KEY:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

value:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RegistryBuilder:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

#forms:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

#concerns:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

#activityVerbs:48
**isolated** · `in 0` · `out 0`
calls: none
called by: none

#refVerbs:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

#usedFolders:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

constructor:52
**isolated** · `in 0` · `out 0`
calls: none
called by: none

concern:74
**isolated** · `in 0` · `out 0`
calls: none
called by: none

frozen:84
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 303 steps

### Syntax kinds

identifier 109

member_expression 47

property_identifier 41

arguments 30

call_expression 29

predefined_type 25

type_annotation 24

binary_expression 23

### Once only

program 1

false 1

union_type 1

literal_type 1

intersection_type 1

object_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.7d3a45472cfabce47eac4d264e338c24159001565dcd4bbc216ba644f93953c4.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [factories](#folder-docs-core-factories)

## seed.factory.ts

- Subject: seed
- Concern: factory
- Layer: infrastructure

### Stats

Files 1

Lines of code 21

Blank lines 3

Bytes 1116

Definitions 5

Exported 2

Callable 3

Call edges 4

isolated flow 2

leaf flow 2

entry flow 1

Findings no anomalies

seedKey:7
**leaf** · `in 2` · `out 0`
calls: none
called by: [entrySeeds](38-Anatomy.GovLab-Docs#file-docs-core-factories-seed-factory-ts), [entrySeeds](38-Anatomy.GovLab-Docs#file-docs-core-factories-seed-factory-ts)

seedsForBarrel:11
**leaf** · `in 1` · `out 0`
calls: none
called by: [entrySeeds](38-Anatomy.GovLab-Docs#file-docs-core-factories-seed-factory-ts)

entrySeeds:19
**entry** · `in 0` · `out 4`
calls: [seedKey](38-Anatomy.GovLab-Docs#file-docs-core-factories-seed-factory-ts), [seedKey](38-Anatomy.GovLab-Docs#file-docs-core-factories-seed-factory-ts), [seedsForBarrel](38-Anatomy.GovLab-Docs#file-docs-core-factories-seed-factory-ts), [resolveSourceBarrels](38-Anatomy.GovLab-Docs#file-docs-core-resolvers-barrel-resolver-ts)
called by: none

exported:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

appLabel:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 113 steps

### Syntax kinds

identifier 43

required_parameter 10

call_expression 10

arguments 10

type_annotation 9

property_identifier 9

member_expression 7

import_specifier 6

### Once only

program 1

template_string 1

if_statement 1

binary_expression 1

number 1

array 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.9865b520e635fb665d49dfbd454f680602fb61ad670ed3b055695c5a2f6a13e5.generated.txt)

[root](#folder-docs) [core](#folder-docs-core)

## formatters

A **concern** on the **processing** layer holding **15** files, **1097** lines of code, **259** definitions and **123** call edges.

### Stats

Files 15

Lines of code 1097

Blank lines 128

Bytes 48559

Definitions 259

Exported 73

Callable 112

Call edges 123

isolated flow 177

relay flow 30

entry flow 29

leaf flow 23

Findings no anomalies

the folder's walk 4911 steps

### Files

[catalog.formatter.ts](#file-docs-core-formatters-catalog-formatter-ts)

- Subject: catalog
- Concern: formatter
- Layer: processing
- 27 lines of code
- 7 definitions
- 4 call edges

[coverage.formatter.ts](#file-docs-core-formatters-coverage-formatter-ts)

- Subject: coverage
- Concern: formatter
- Layer: processing
- 50 lines of code
- 13 definitions
- 13 call edges

[diagram.formatter.ts](#file-docs-core-formatters-diagram-formatter-ts)

- Subject: diagram
- Concern: formatter
- Layer: processing
- 99 lines of code
- 27 definitions
- 15 call edges

[diagram.machine.formatter.ts](#file-docs-core-formatters-diagram-machine-formatter-ts)

- Subject: diagram
- Concern: formatter
- Variant: machine
- Layer: processing
- 24 lines of code
- 6 definitions
- 5 call edges

[diagram.sequence.formatter.ts](#file-docs-core-formatters-diagram-sequence-formatter-ts)

- Subject: diagram
- Concern: formatter
- Variant: sequence
- Layer: processing
- 30 lines of code
- 5 definitions
- 5 call edges

[diagram.structure.formatter.ts](#file-docs-core-formatters-diagram-structure-formatter-ts)

- Subject: diagram
- Concern: formatter
- Variant: structure
- Layer: processing
- 34 lines of code
- 11 definitions
- 3 call edges

[document.formatter.ts](#file-docs-core-formatters-document-formatter-ts)

- Subject: document
- Concern: formatter
- Layer: processing
- 18 lines of code
- 9 definitions
- 0 call edges

[figure.formatter.ts](#file-docs-core-formatters-figure-formatter-ts)

- Subject: figure
- Concern: formatter
- Layer: processing
- 55 lines of code
- 11 definitions
- 7 call edges

[finding.formatter.ts](#file-docs-core-formatters-finding-formatter-ts)

- Subject: finding
- Concern: formatter
- Layer: processing
- 76 lines of code
- 14 definitions
- 6 call edges

[index.formatter.ts](#file-docs-core-formatters-index-formatter-ts)

- Subject: index
- Concern: formatter
- Layer: processing
- 168 lines of code
- 40 definitions
- 19 call edges

[markdown.formatter.ts](#file-docs-core-formatters-markdown-formatter-ts)

- Subject: markdown
- Concern: formatter
- Layer: processing
- 80 lines of code
- 34 definitions
- 11 call edges

[readme.formatter.ts](#file-docs-core-formatters-readme-formatter-ts)

- Subject: readme
- Concern: formatter
- Layer: processing
- 110 lines of code
- 16 definitions
- 15 call edges

[readme.section.formatter.ts](#file-docs-core-formatters-readme-section-formatter-ts)

- Subject: readme
- Concern: formatter
- Variant: section
- Layer: processing
- 134 lines of code
- 33 definitions
- 4 call edges

[system.formatter.ts](#file-docs-core-formatters-system-formatter-ts)

- Subject: system
- Concern: formatter
- Layer: processing
- 168 lines of code
- 27 definitions
- 15 call edges

[template.formatter.ts](#file-docs-core-formatters-template-formatter-ts)

- Subject: template
- Concern: formatter
- Layer: processing
- 24 lines of code
- 6 definitions
- 1 call edges

[root](#folder-docs) [core](#folder-docs-core) [formatters](#folder-docs-core-formatters)

## catalog.formatter.ts

- Subject: catalog
- Concern: formatter
- Layer: processing

### Stats

Files 1

Lines of code 27

Blank lines 4

Bytes 1294

Definitions 7

Exported 4

Callable 3

Call edges 4

isolated flow 5

entry flow 2

Findings no anomalies

sectionLines:11
**entry** · `in 0` · `out 2`
calls: [barrelSection](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-catalog-strings-ts), [titleCase](38-Anatomy.GovLab-Docs#file-docs-core-formatters-markdown-formatter-ts)
called by: none

renderConcernBarrel:15
**entry** · `in 0` · `out 2`
calls: [barrelHeading](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-catalog-strings-ts), [titleCase](38-Anatomy.GovLab-Docs#file-docs-core-formatters-markdown-formatter-ts)
called by: none

LINE_BREAK:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

byTypeThenName:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sorted:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lines:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

entry:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 132 steps

### Syntax kinds

identifier 54

property_identifier 23

member_expression 21

call_expression 13

arguments 13

type_annotation 11

string 9

required_parameter 8

### Once only

program 1

escape_sequence 1

export_statement 1

readonly_type 1

object_type 1

generic_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.86e08535e41268f80d8e451824abc62b33240accde12951d5fb6c2fadb21b158.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [formatters](#folder-docs-core-formatters)

## coverage.formatter.ts

- Subject: coverage
- Concern: formatter
- Layer: processing

### Stats

Files 1

Lines of code 50

Blank lines 7

Bytes 2552

Definitions 13

Exported 6

Callable 6

Call edges 13

isolated flow 8

entry flow 3

leaf flow 1

relay flow 1

Findings no anomalies

withGap:34
**leaf** · `in 5` · `out 0`
calls: none
called by: [blockingGaps](38-Anatomy.GovLab-Docs#file-docs-core-formatters-coverage-formatter-ts), [blockingGaps](38-Anatomy.GovLab-Docs#file-docs-core-formatters-coverage-formatter-ts), [renderCoverage](38-Anatomy.GovLab-Docs#file-docs-core-formatters-coverage-formatter-ts), [renderCoverage](38-Anatomy.GovLab-Docs#file-docs-core-formatters-coverage-formatter-ts), [renderCoverage](38-Anatomy.GovLab-Docs#file-docs-core-formatters-coverage-formatter-ts)

gapsOf:18
**relay** · `in 1` · `out 1`
calls: [arrayField](38-Anatomy.GovLab-Docs#file-docs-core-selectors-record-selector-ts)
called by: [coverageRow](38-Anatomy.GovLab-Docs#file-docs-core-formatters-coverage-formatter-ts)

renderCoverage:46
**entry** · `in 0` · `out 9`
calls: [coverageGaps](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-coverage-strings-ts), [coverageHeading](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-coverage-strings-ts), [missingAiContext](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-coverage-strings-ts), [missingCapabilities](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-coverage-strings-ts), [rankedRow](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-coverage-strings-ts), [withoutRelationships](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-coverage-strings-ts), [withGap](38-Anatomy.GovLab-Docs#file-docs-core-formatters-coverage-formatter-ts), [withGap](38-Anatomy.GovLab-Docs#file-docs-core-formatters-coverage-formatter-ts), [withGap](38-Anatomy.GovLab-Docs#file-docs-core-formatters-coverage-formatter-ts)
called by: none

blockingGaps:42
**entry** · `in 0` · `out 2`
calls: [withGap](38-Anatomy.GovLab-Docs#file-docs-core-formatters-coverage-formatter-ts), [withGap](38-Anatomy.GovLab-Docs#file-docs-core-formatters-coverage-formatter-ts)
called by: none

coverageRow:29
**entry** · `in 0` · `out 1`
calls: [gapsOf](38-Anatomy.GovLab-Docs#file-docs-core-formatters-coverage-formatter-ts)
called by: none

GAP_JOIN:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ manifest }:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

relationships:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

hasAiContext:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

isPrivate:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

byGapsThenSlug:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

blocking:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ranked:48
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 255 steps

### Syntax kinds

identifier 110

property_identifier 36

member_expression 34

call_expression 26

arguments 26

type_annotation 15

required_parameter 14

import_specifier 13

### Once only

program 1

object_pattern 1

shorthand_property_identifier_pattern 1

true 1

object 1

shorthand_property_identifier 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.2e8fbafdb2ce33ff13b558a42a3f5137bb9a595408f3d4d24cb8006ebe3b4639.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [formatters](#folder-docs-core-formatters)

## diagram.formatter.ts

- Subject: diagram
- Concern: formatter
- Layer: processing

### Stats

Files 1

Lines of code 99

Blank lines 13

Bytes 4474

Definitions 27

Exported 4

Callable 11

Call edges 15

isolated flow 17

leaf flow 4

relay flow 4

entry flow 2

Findings no anomalies

accLines:23
**leaf** · `in 4` · `out 0`
calls: none
called by: [emitGraph](38-Anatomy.GovLab-Docs#file-docs-core-formatters-diagram-formatter-ts), [emitStateDiagram](38-Anatomy.GovLab-Docs#file-docs-core-formatters-diagram-machine-formatter-ts), [emitSequence](38-Anatomy.GovLab-Docs#file-docs-core-formatters-diagram-sequence-formatter-ts), [emitClassDiagram](38-Anatomy.GovLab-Docs#file-docs-core-formatters-diagram-structure-formatter-ts)

wrapNode:30
**leaf** · `in 2` · `out 0`
calls: none
called by: [looseNodeLines](38-Anatomy.GovLab-Docs#file-docs-core-formatters-diagram-formatter-ts), [subgraphLines](38-Anatomy.GovLab-Docs#file-docs-core-formatters-diagram-formatter-ts)

subgraphLines:59
**relay** · `in 1` · `out 2`
calls: [wrapNode](38-Anatomy.GovLab-Docs#file-docs-core-formatters-diagram-formatter-ts), [idSanitize](38-Anatomy.GovLab-Docs#file-docs-core-normalizers-diagram-normalizer-ts)
called by: [emitGraph](38-Anatomy.GovLab-Docs#file-docs-core-formatters-diagram-formatter-ts)

classMemberLines:84
**relay** · `in 1` · `out 2`
calls: [idSanitize](38-Anatomy.GovLab-Docs#file-docs-core-normalizers-diagram-normalizer-ts), [idSanitize](38-Anatomy.GovLab-Docs#file-docs-core-normalizers-diagram-normalizer-ts)
called by: [emitGraph](38-Anatomy.GovLab-Docs#file-docs-core-formatters-diagram-formatter-ts)

looseNodeLines:55
**relay** · `in 1` · `out 1`
calls: [wrapNode](38-Anatomy.GovLab-Docs#file-docs-core-formatters-diagram-formatter-ts)
called by: [emitGraph](38-Anatomy.GovLab-Docs#file-docs-core-formatters-diagram-formatter-ts)

classDefLines:78
**relay** · `in 1` · `out 1`
calls: [idSanitize](38-Anatomy.GovLab-Docs#file-docs-core-normalizers-diagram-normalizer-ts)
called by: [emitGraph](38-Anatomy.GovLab-Docs#file-docs-core-formatters-diagram-formatter-ts)

edgeArrow:46
**leaf** · `in 1` · `out 0`
calls: none
called by: [edgeLine](38-Anatomy.GovLab-Docs#file-docs-core-formatters-diagram-formatter-ts)

subgraphMembers:51
**leaf** · `in 1` · `out 0`
calls: none
called by: [emitGraph](38-Anatomy.GovLab-Docs#file-docs-core-formatters-diagram-formatter-ts)

emitGraph:99
**entry** · `in 0` · `out 6`
calls: [accLines](38-Anatomy.GovLab-Docs#file-docs-core-formatters-diagram-formatter-ts), [classDefLines](38-Anatomy.GovLab-Docs#file-docs-core-formatters-diagram-formatter-ts), [classMemberLines](38-Anatomy.GovLab-Docs#file-docs-core-formatters-diagram-formatter-ts), [looseNodeLines](38-Anatomy.GovLab-Docs#file-docs-core-formatters-diagram-formatter-ts), [subgraphLines](38-Anatomy.GovLab-Docs#file-docs-core-formatters-diagram-formatter-ts), [subgraphMembers](38-Anatomy.GovLab-Docs#file-docs-core-formatters-diagram-formatter-ts)
called by: none

edgeLine:73
**entry** · `in 0` · `out 3`
calls: [edgeArrow](38-Anatomy.GovLab-Docs#file-docs-core-formatters-diagram-formatter-ts), [idSanitize](38-Anatomy.GovLab-Docs#file-docs-core-normalizers-diagram-normalizer-ts), [idSanitize](38-Anatomy.GovLab-Docs#file-docs-core-normalizers-diagram-normalizer-ts)
called by: none

INDENT:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NESTED_INDENT:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ELK_HEADER:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DASHED_WEIGHTS:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

byId:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

byEndpoints:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

bySubgraphId:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

byClassName:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

id:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

text:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

arrowBody:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

body:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

caption:74
**isolated** · `in 0` · `out 0`
calls: none
called by: none

members:85
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ids:94
**isolated** · `in 0` · `out 0`
calls: none
called by: none

nodes:100
**isolated** · `in 0` · `out 0`
calls: none
called by: none

subgraphs:101
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 493 steps

### Syntax kinds

identifier 205

member_expression 65

property_identifier 65

arguments 56

call_expression 52

string_fragment 48

template_substitution 36

required_parameter 30

### Once only

program 1

number 1

for_in_statement 1

expression_statement 1

escape_sequence 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.f21b02aefce438105ef5988af06ef6a4c923e67242779563500c22fd2356a636.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [formatters](#folder-docs-core-formatters)

## diagram.machine.formatter.ts

- Subject: diagram
- Concern: formatter
- Variant: machine
- Layer: processing

### Stats

Files 1

Lines of code 24

Blank lines 4

Bytes 1284

Definitions 6

Exported 1

Callable 2

Call edges 5

isolated flow 4

entry flow 1

relay flow 1

Findings no anomalies

emitStateDiagram:18
**relay** · `in 1` · `out 3`
calls: [accLines](38-Anatomy.GovLab-Docs#file-docs-core-formatters-diagram-formatter-ts), [idSanitize](38-Anatomy.GovLab-Docs#file-docs-core-normalizers-diagram-normalizer-ts), [idSanitize](38-Anatomy.GovLab-Docs#file-docs-core-normalizers-diagram-normalizer-ts)
called by: [render](38-Anatomy.GovLab-Docs#file-docs-core-plugins-diagram-machine-plugin-ts)

transitionLine:13
**entry** · `in 0` · `out 2`
calls: [idSanitize](38-Anatomy.GovLab-Docs#file-docs-core-normalizers-diagram-normalizer-ts), [idSanitize](38-Anatomy.GovLab-Docs#file-docs-core-normalizers-diagram-normalizer-ts)
called by: none

INDENT:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

byNodeId:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

byTransition:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

suffix:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 121 steps

### Syntax kinds

identifier 51

member_expression 19

property_identifier 19

string_fragment 15

call_expression 14

arguments 14

template_substitution 13

string 11

### Once only

program 1

export_statement 1

parenthesized_expression 1

escape_sequence 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.47efa61ee2460790f643777167e3bb079464373db91a25a8f0c2111d9093215f.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [formatters](#folder-docs-core-formatters)

## diagram.sequence.formatter.ts

- Subject: diagram
- Concern: formatter
- Variant: sequence
- Layer: processing

### Stats

Files 1

Lines of code 30

Blank lines 4

Bytes 1238

Definitions 5

Exported 1

Callable 3

Call edges 5

isolated flow 2

entry flow 1

leaf flow 1

relay flow 1

Findings no anomalies

emitSequence:24
**relay** · `in 1` · `out 2`
calls: [accLines](38-Anatomy.GovLab-Docs#file-docs-core-formatters-diagram-formatter-ts), [idSanitize](38-Anatomy.GovLab-Docs#file-docs-core-normalizers-diagram-normalizer-ts)
called by: [render](38-Anatomy.GovLab-Docs#file-docs-core-plugins-diagram-sequence-plugin-ts)

arrow:7
**leaf** · `in 1` · `out 0`
calls: none
called by: [stepLine](38-Anatomy.GovLab-Docs#file-docs-core-formatters-diagram-sequence-formatter-ts)

stepLine:11
**entry** · `in 0` · `out 3`
calls: [arrow](38-Anatomy.GovLab-Docs#file-docs-core-formatters-diagram-sequence-formatter-ts), [idSanitize](38-Anatomy.GovLab-Docs#file-docs-core-normalizers-diagram-normalizer-ts), [idSanitize](38-Anatomy.GovLab-Docs#file-docs-core-normalizers-diagram-normalizer-ts)
called by: none

INDENT:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ message }:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 117 steps

### Syntax kinds

identifier 47

member_expression 20

property_identifier 20

string_fragment 15

call_expression 13

arguments 13

template_substitution 12

string 10

### Once only

program 1

array_type 1

object_pattern 1

shorthand_property_identifier_pattern 1

export_statement 1

true 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.fc8ca168b685a4358483a14479e9dec6ad6f7b8bb90f93920a6a7585161968ed.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [formatters](#folder-docs-core-formatters)

## diagram.structure.formatter.ts

- Subject: diagram
- Concern: formatter
- Variant: structure
- Layer: processing

### Stats

Files 1

Lines of code 34

Blank lines 6

Bytes 1712

Definitions 11

Exported 1

Callable 3

Call edges 3

isolated flow 9

entry flow 1

relay flow 1

Findings no anomalies

emitClassDiagram:33
**relay** · `in 3` · `out 1`
calls: [accLines](38-Anatomy.GovLab-Docs#file-docs-core-formatters-diagram-formatter-ts)
called by: [dataEntityDiagram](38-Anatomy.GovLab-Docs#file-docs-core-formatters-system-formatter-ts), [render](38-Anatomy.GovLab-Docs#file-docs-core-plugins-diagram-definition-plugin-ts), [render](38-Anatomy.GovLab-Docs#file-docs-core-plugins-diagram-structure-plugin-ts)

relationLine:27
**entry** · `in 0` · `out 2`
calls: [idSanitize](38-Anatomy.GovLab-Docs#file-docs-core-normalizers-diagram-normalizer-ts), [idSanitize](38-Anatomy.GovLab-Docs#file-docs-core-normalizers-diagram-normalizer-ts)
called by: none

INDENT:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RELATION_SYMBOLS:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

byBoxId:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

byMemberName:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

byRelation:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

memberLines:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

id:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

suffix:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

symbol:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 172 steps

### Syntax kinds

identifier 71

string_fragment 24

member_expression 24

property_identifier 24

arguments 19

string 18

call_expression 18

template_substitution 15

### Once only

program 1

generic_type 1

new_expression 1

array_type 1

ternary_expression 1

unary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.8e832e1fc0a3a06de886b4f09f0cfddd789dd4a59f49c5b25dd2e2c0cdaf5855.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [formatters](#folder-docs-core-formatters)

## document.formatter.ts

- Subject: document
- Concern: formatter
- Layer: processing

### Stats

Files 1

Lines of code 18

Blank lines 3

Bytes 1286

Definitions 9

Exported 5

Callable 3

Call edges 0

isolated flow 9

Findings no anomalies

isLead:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

frontmatterLines:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

concern:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

status:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

renderDeclaredDoc:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

heading:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lead:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sections:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

frontmatter:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 123 steps

### Syntax kinds

identifier 53

member_expression 22

property_identifier 22

string_fragment 14

template_substitution 12

escape_sequence 12

string 10

lexical_declaration 9

### Once only

program 1

lookup_type 1

literal_type 1

array_type 1

export_statement 1

arrow_function 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.27e643614c7ffa58525699bfbed68e04dabd5cbb2ec972cb99accb73b46228d9.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [formatters](#folder-docs-core-formatters)

## figure.formatter.ts

- Subject: figure
- Concern: formatter
- Layer: processing

### Stats

Files 1

Lines of code 55

Blank lines 7

Bytes 2050

Definitions 11

Exported 2

Callable 6

Call edges 7

isolated flow 5

relay flow 3

leaf flow 2

entry flow 1

Findings no anomalies

mermaidBlock:14
**leaf** · `in 2` · `out 0`
calls: none
called by: [partBlocks](38-Anatomy.GovLab-Docs#file-docs-core-formatters-figure-formatter-ts), [partBlocks](38-Anatomy.GovLab-Docs#file-docs-core-formatters-figure-formatter-ts)

partBlocks:18
**relay** · `in 1` · `out 2`
calls: [mermaidBlock](38-Anatomy.GovLab-Docs#file-docs-core-formatters-figure-formatter-ts), [mermaidBlock](38-Anatomy.GovLab-Docs#file-docs-core-formatters-figure-formatter-ts)
called by: [chartBlock](38-Anatomy.GovLab-Docs#file-docs-core-formatters-figure-formatter-ts)

legendBlock:26
**relay** · `in 1` · `out 1`
calls: [legendLine](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-figure-strings-ts)
called by: [chartBlock](38-Anatomy.GovLab-Docs#file-docs-core-formatters-figure-formatter-ts)

renderCharts:56
**relay** · `in 1` · `out 1`
calls: [chartsHeading](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-figure-strings-ts)
called by: [renderChartsFor](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-figure-coordinator-ts)

sourcesBlock:30
**leaf** · `in 1` · `out 0`
calls: none
called by: [chartBlock](38-Anatomy.GovLab-Docs#file-docs-core-formatters-figure-formatter-ts)

chartBlock:44
**entry** · `in 0` · `out 3`
calls: [legendBlock](38-Anatomy.GovLab-Docs#file-docs-core-formatters-figure-formatter-ts), [partBlocks](38-Anatomy.GovLab-Docs#file-docs-core-formatters-figure-formatter-ts), [sourcesBlock](38-Anatomy.GovLab-Docs#file-docs-core-formatters-figure-formatter-ts)
called by: none

MERMAID_OPEN:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FENCE_CLOSE:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parts:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rendered:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

blocks:57
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 189 steps

### Syntax kinds

identifier 78

member_expression 24

property_identifier 24

call_expression 15

arguments 15

string 13

type_annotation 13

string_fragment 11

### Once only

program 1

export_statement 1

union_type 1

literal_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.9e227822133ac2d0db93d980b34d8966903828e94b30b89894fe4238775b2a29.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [formatters](#folder-docs-core-formatters)

## finding.formatter.ts

- Subject: finding
- Concern: formatter
- Layer: processing

### Stats

Files 1

Lines of code 76

Blank lines 9

Bytes 3879

Definitions 14

Exported 6

Callable 11

Call edges 6

isolated flow 8

relay flow 4

entry flow 1

leaf flow 1

Findings no anomalies

expectedText:18
**relay** · `in 1` · `out 1`
calls: [expectedSuffix](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-document-strings-ts)
called by: [emitNames](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-validation-coordinator-ts)

describeFindings:70
**relay** · `in 1` · `out 1`
calls: [describeWith](38-Anatomy.GovLab-Docs#file-docs-core-formatters-finding-formatter-ts)
called by: [emitFindings](38-Anatomy.GovLab-Docs#file-docs-core-reporters-finding-reporter-ts)

formatFinding:74
**relay** · `in 1` · `out 1`
calls: [findingLine](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-finding-strings-ts)
called by: [emitFindings](38-Anatomy.GovLab-Docs#file-docs-core-reporters-finding-reporter-ts)

summaryLine:78
**relay** · `in 1` · `out 1`
calls: [validateSummary](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-finding-strings-ts)
called by: [report](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-validation-coordinator-ts)

describeWith:60
**leaf** · `in 1` · `out 0`
calls: none
called by: [describeFindings](38-Anatomy.GovLab-Docs#file-docs-core-formatters-finding-formatter-ts)

conventionFix:22
**entry** · `in 0` · `out 2`
calls: [barePathFix](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-finding-strings-ts), [unlabeledFenceFix](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-finding-strings-ts)
called by: none

PART_SEPARATOR:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

firstColumn:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ownCode:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

detailOf:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

columnOf:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fixed:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FINDING_SPECS:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parts:83
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 397 steps

### Syntax kinds

identifier 162

property_identifier 88

pair 61

string 42

string_fragment 33

call_expression 30

arguments 30

type_annotation 28

### Once only

program 1

unary_expression 1

if_statement 1

parenthesized_type 1

function_type 1

readonly_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.95f80cee8878df1e6b5ef466bd98d9815a4c6fc16a0f3d1e56999dc8a20e5bfe.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [formatters](#folder-docs-core-formatters)

## index.formatter.ts

- Subject: index
- Concern: formatter
- Layer: processing

### Stats

Files 1

Lines of code 168

Blank lines 17

Bytes 6494

Definitions 40

Exported 3

Callable 16

Call edges 19

isolated flow 26

relay flow 8

leaf flow 6

Findings no anomalies

branchAt:42
**leaf** · `in 2` · `out 0`
calls: none
called by: [groupTree](38-Anatomy.GovLab-Docs#file-docs-core-formatters-index-formatter-ts), [treeLine](38-Anatomy.GovLab-Docs#file-docs-core-formatters-index-formatter-ts)

firstSentence:46
**leaf** · `in 2` · `out 0`
calls: none
called by: [compositionLines](38-Anatomy.GovLab-Docs#file-docs-core-formatters-index-formatter-ts), [concernOf](38-Anatomy.GovLab-Docs#file-docs-core-formatters-index-formatter-ts)

renderIndexMarkdown:142
**relay** · `in 1` · `out 8`
calls: [reproduceNote](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-index-strings-ts), [compositionLines](38-Anatomy.GovLab-Docs#file-docs-core-formatters-index-formatter-ts), [renderConcerns](38-Anatomy.GovLab-Docs#file-docs-core-formatters-index-formatter-ts), [renderDependencies](38-Anatomy.GovLab-Docs#file-docs-core-formatters-index-formatter-ts), [renderGroups](38-Anatomy.GovLab-Docs#file-docs-core-formatters-index-formatter-ts), [renderInventory](38-Anatomy.GovLab-Docs#file-docs-core-formatters-index-formatter-ts), [renderTree](38-Anatomy.GovLab-Docs#file-docs-core-formatters-index-formatter-ts), [summaryOf](38-Anatomy.GovLab-Docs#file-docs-core-formatters-index-formatter-ts)
called by: [renderIndex](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-index-coordinator-ts)

compositionLines:124
**relay** · `in 1` · `out 3`
calls: [composeLine](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-index-strings-ts), [standaloneLine](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-index-strings-ts), [firstSentence](38-Anatomy.GovLab-Docs#file-docs-core-formatters-index-formatter-ts)
called by: [renderIndexMarkdown](38-Anatomy.GovLab-Docs#file-docs-core-formatters-index-formatter-ts)

groupTree:61
**relay** · `in 1` · `out 2`
calls: [branchAt](38-Anatomy.GovLab-Docs#file-docs-core-formatters-index-formatter-ts), [treeLine](38-Anatomy.GovLab-Docs#file-docs-core-formatters-index-formatter-ts)
called by: [renderTree](38-Anatomy.GovLab-Docs#file-docs-core-formatters-index-formatter-ts)

renderConcerns:105
**relay** · `in 1` · `out 2`
calls: [concernRow](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-index-strings-ts), [concernOf](38-Anatomy.GovLab-Docs#file-docs-core-formatters-index-formatter-ts)
called by: [renderIndexMarkdown](38-Anatomy.GovLab-Docs#file-docs-core-formatters-index-formatter-ts)

treeLine:54
**relay** · `in 1` · `out 1`
calls: [branchAt](38-Anatomy.GovLab-Docs#file-docs-core-formatters-index-formatter-ts)
called by: [groupTree](38-Anatomy.GovLab-Docs#file-docs-core-formatters-index-formatter-ts)

renderTree:69
**relay** · `in 1` · `out 1`
calls: [groupTree](38-Anatomy.GovLab-Docs#file-docs-core-formatters-index-formatter-ts)
called by: [renderIndexMarkdown](38-Anatomy.GovLab-Docs#file-docs-core-formatters-index-formatter-ts)

concernOf:101
**relay** · `in 1` · `out 1`
calls: [firstSentence](38-Anatomy.GovLab-Docs#file-docs-core-formatters-index-formatter-ts)
called by: [renderConcerns](38-Anatomy.GovLab-Docs#file-docs-core-formatters-index-formatter-ts)

summaryOf:114
**relay** · `in 1` · `out 1`
calls: [indexSummary](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-index-strings-ts)
called by: [renderIndexMarkdown](38-Anatomy.GovLab-Docs#file-docs-core-formatters-index-formatter-ts)

roleOf:35
**leaf** · `in 1` · `out 0`
calls: none
called by: [payloadOf](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-index-coordinator-ts)

renderDependencies:82
**leaf** · `in 1` · `out 0`
calls: none
called by: [renderIndexMarkdown](38-Anatomy.GovLab-Docs#file-docs-core-formatters-index-formatter-ts)

renderInventory:87
**leaf** · `in 1` · `out 0`
calls: none
called by: [renderIndexMarkdown](38-Anatomy.GovLab-Docs#file-docs-core-formatters-index-formatter-ts)

renderGroups:109
**leaf** · `in 1` · `out 0`
calls: none
called by: [renderIndexMarkdown](38-Anatomy.GovLab-Docs#file-docs-core-formatters-index-formatter-ts)

MIN_COMPOSER_DEPS:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PURPOSE_TREE_MAX:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CONCERN_MAX:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LINE_BREAK:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BLOCK_BREAK:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FENCE:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SENTENCE_END:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PEER_JOIN:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NO_SIBLINGS:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BRANCH:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LAST_BRANCH:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PIPE_INDENT:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BLANK_INDENT:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FOLDER_MARK:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PURPOSE_JOIN:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sortedGroups:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tag:55
**isolated** · `in 0` · `out 0`
calls: none
called by: none

purpose:56
**isolated** · `in 0` · `out 0`
calls: none
called by: none

prefix:62
**isolated** · `in 0` · `out 0`
calls: none
called by: none

groups:70
**isolated** · `in 0` · `out 0`
calls: none
called by: none

dependencyBlock:77
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lines:78
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rows:110
**isolated** · `in 0` · `out 0`
calls: none
called by: none

composers:125
**isolated** · `in 0` · `out 0`
calls: none
called by: none

leaves:126
**isolated** · `in 0` · `out 0`
calls: none
called by: none

entrypoint:146
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 678 steps

### Syntax kinds

identifier 289

property_identifier 111

member_expression 100

call_expression 62

arguments 62

required_parameter 43

string 42

lexical_declaration 42

### Once only

program 1

if_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.0f2a131fe4756c247b7542a5ebb572a98bd715ddb7e9c3dd5be2a1d3f9a7ea88.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [formatters](#folder-docs-core-formatters)

## markdown.formatter.ts

- Subject: markdown
- Concern: formatter
- Layer: processing

### Stats

Files 1

Lines of code 80

Blank lines 11

Bytes 3431

Definitions 34

Exported 6

Callable 10

Call edges 11

isolated flow 25

entry flow 3

leaf flow 3

relay flow 3

Findings no anomalies

renderRenderable:40
**relay** · `in 5` · `out 2`
calls: [bullets](38-Anatomy.GovLab-Docs#file-docs-core-formatters-markdown-formatter-ts), [isRecordArray](38-Anatomy.GovLab-Docs#file-docs-core-predicates-record-predicate-ts)
called by: [renderConfiguration](38-Anatomy.GovLab-Docs#file-docs-core-formatters-markdown-formatter-ts), [renderFieldFragment](38-Anatomy.GovLab-Docs#file-docs-core-formatters-markdown-formatter-ts), [renderQuickStart](38-Anatomy.GovLab-Docs#file-docs-core-formatters-markdown-formatter-ts), [customLayers](38-Anatomy.GovLab-Docs#file-docs-core-formatters-readme-formatter-ts), [useLayer](38-Anatomy.GovLab-Docs#file-docs-core-formatters-readme-formatter-ts)

titleCase:27
**leaf** · `in 5` · `out 0`
calls: none
called by: [renderConcernBarrel](38-Anatomy.GovLab-Docs#file-docs-core-formatters-catalog-formatter-ts), [sectionLines](38-Anatomy.GovLab-Docs#file-docs-core-formatters-catalog-formatter-ts), [customLayers](38-Anatomy.GovLab-Docs#file-docs-core-formatters-readme-formatter-ts), [axisBlock](38-Anatomy.GovLab-Docs#file-docs-core-formatters-readme-section-formatter-ts), [renderTemplate](38-Anatomy.GovLab-Docs#file-docs-core-formatters-template-formatter-ts)

bullets:23
**leaf** · `in 3` · `out 0`
calls: none
called by: [systemBody](38-Anatomy.GovLab-Docs#file-docs-core-converters-system-converter-ts), [renderRenderable](38-Anatomy.GovLab-Docs#file-docs-core-formatters-markdown-formatter-ts), [renderDeps](38-Anatomy.GovLab-Docs#file-docs-core-formatters-readme-section-formatter-ts)

renderQuickStart:55
**relay** · `in 2` · `out 2`
calls: [renderRenderable](38-Anatomy.GovLab-Docs#file-docs-core-formatters-markdown-formatter-ts), [isRecordArray](38-Anatomy.GovLab-Docs#file-docs-core-predicates-record-predicate-ts)
called by: [renderFieldFragment](38-Anatomy.GovLab-Docs#file-docs-core-formatters-markdown-formatter-ts), [installLayer](38-Anatomy.GovLab-Docs#file-docs-core-formatters-readme-formatter-ts)

renderConfiguration:73
**relay** · `in 1` · `out 2`
calls: [renderRenderable](38-Anatomy.GovLab-Docs#file-docs-core-formatters-markdown-formatter-ts), [isRecordArray](38-Anatomy.GovLab-Docs#file-docs-core-predicates-record-predicate-ts)
called by: [renderFieldFragment](38-Anatomy.GovLab-Docs#file-docs-core-formatters-markdown-formatter-ts)

optionSpans:59
**leaf** · `in 1` · `out 0`
calls: none
called by: [configurationLine](38-Anatomy.GovLab-Docs#file-docs-core-formatters-markdown-formatter-ts)

renderFieldFragment:77
**entry** · `in 0` · `out 3`
calls: [renderConfiguration](38-Anatomy.GovLab-Docs#file-docs-core-formatters-markdown-formatter-ts), [renderQuickStart](38-Anatomy.GovLab-Docs#file-docs-core-formatters-markdown-formatter-ts), [renderRenderable](38-Anatomy.GovLab-Docs#file-docs-core-formatters-markdown-formatter-ts)
called by: none

quickStartBlock:50
**entry** · `in 0` · `out 1`
calls: [exampleLabel](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-readme-strings-ts)
called by: none

configurationLine:65
**entry** · `in 0` · `out 1`
calls: [optionSpans](38-Anatomy.GovLab-Docs#file-docs-core-formatters-markdown-formatter-ts)
called by: none

WORD_JOIN:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DEFAULT_LANG:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FENCE:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RECORD_SEPARATOR:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DEFAULT_KEY:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NOTE_KEY:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LANG_KEY:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

INTENT_KEY:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CODE_KEY:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

OPTION_KEY:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

QUICK_START_FIELD:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CONFIGURATION_FIELD:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

API_NOTES_FIELD:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NOTE_JOIN:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

OPTION_SEPARATOR:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LIST_JOIN:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LAST_JOIN:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

recordLines:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lang:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

spans:60
**isolated** · `in 0` · `out 0`
calls: none
called by: none

last:61
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fallback:66
**isolated** · `in 0` · `out 0`
calls: none
called by: none

defaulted:67
**isolated** · `in 0` · `out 0`
calls: none
called by: none

note:68
**isolated** · `in 0` · `out 0`
calls: none
called by: none

noted:69
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 357 steps

### Syntax kinds

identifier 153

call_expression 38

arguments 38

string 36

lexical_declaration 34

variable_declarator 34

member_expression 29

property_identifier 29

### Once only

program 1

readonly_type 1

array_type 1

array_pattern 1

undefined 1

array 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.e2a02ab8160ca62a64f49d957e3949e67228abb0ccdf334ebe8c77082902bbf8.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [formatters](#folder-docs-core-formatters)

## readme.formatter.ts

- Subject: readme
- Concern: formatter
- Layer: processing

### Stats

Files 1

Lines of code 110

Blank lines 12

Bytes 4819

Definitions 16

Exported 3

Callable 10

Call edges 15

entry flow 7

isolated flow 7

leaf flow 2

Findings no anomalies

section:35
**leaf** · `in 6` · `out 0`
calls: none
called by: [apiLayer](38-Anatomy.GovLab-Docs#file-docs-core-formatters-readme-formatter-ts), [apiLayer](38-Anatomy.GovLab-Docs#file-docs-core-formatters-readme-formatter-ts), [chartsLayer](38-Anatomy.GovLab-Docs#file-docs-core-formatters-readme-formatter-ts), [customLayers](38-Anatomy.GovLab-Docs#file-docs-core-formatters-readme-formatter-ts), [installLayer](38-Anatomy.GovLab-Docs#file-docs-core-formatters-readme-formatter-ts), [useLayer](38-Anatomy.GovLab-Docs#file-docs-core-formatters-readme-formatter-ts)

generateModuleDoc:113
**leaf** · `in 1` · `out 0`
calls: none
called by: [createModuleDocs](38-Anatomy.GovLab-Docs#file-docs-core-factories-document-factory-ts)

customLayers:102
**entry** · `in 0` · `out 4`
calls: [wrapLayer](38-Anatomy.GovLab-Docs#file-docs-core-converters-layer-converter-ts), [renderRenderable](38-Anatomy.GovLab-Docs#file-docs-core-formatters-markdown-formatter-ts), [titleCase](38-Anatomy.GovLab-Docs#file-docs-core-formatters-markdown-formatter-ts), [section](38-Anatomy.GovLab-Docs#file-docs-core-formatters-readme-formatter-ts)
called by: none

apiLayer:51
**entry** · `in 0` · `out 3`
calls: [section](38-Anatomy.GovLab-Docs#file-docs-core-formatters-readme-formatter-ts), [section](38-Anatomy.GovLab-Docs#file-docs-core-formatters-readme-formatter-ts), [renderApi](38-Anatomy.GovLab-Docs#file-docs-core-formatters-readme-section-formatter-ts)
called by: none

installLayer:43
**entry** · `in 0` · `out 2`
calls: [renderQuickStart](38-Anatomy.GovLab-Docs#file-docs-core-formatters-markdown-formatter-ts), [section](38-Anatomy.GovLab-Docs#file-docs-core-formatters-readme-formatter-ts)
called by: none

useLayer:59
**entry** · `in 0` · `out 2`
calls: [renderRenderable](38-Anatomy.GovLab-Docs#file-docs-core-formatters-markdown-formatter-ts), [section](38-Anatomy.GovLab-Docs#file-docs-core-formatters-readme-formatter-ts)
called by: none

chartsLayer:64
**entry** · `in 0` · `out 2`
calls: [chartsNote](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-readme-strings-ts), [section](38-Anatomy.GovLab-Docs#file-docs-core-formatters-readme-formatter-ts)
called by: none

coreLayers:95
**entry** · `in 0` · `out 1`
calls: [wrapLayer](38-Anatomy.GovLab-Docs#file-docs-core-converters-layer-converter-ts)
called by: none

repoLayer:108
**entry** · `in 0` · `out 1`
calls: [wrapLayer](38-Anatomy.GovLab-Docs#file-docs-core-converters-layer-converter-ts)
called by: none

CORE_FIELDS:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

isRenderableSlot:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

install:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

toUse:60
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LAYERS:68
**isolated** · `in 0` · `out 0`
calls: none
called by: none

body:109
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parts:114
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 469 steps

### Syntax kinds

identifier 192

property_identifier 90

member_expression 66

arguments 53

call_expression 52

string 36

string_fragment 33

pair 24

### Once only

program 1

generic_type 1

type_arguments 1

new_expression 1

if_statement 1

union_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.36cdd78031ef98e78aebcacf837e8420d774de818b13d28e5b0d9d69ad95ba10.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [formatters](#folder-docs-core-formatters)

## readme.section.formatter.ts

- Subject: readme
- Concern: formatter
- Variant: section
- Layer: processing

### Stats

Files 1

Lines of code 134

Blank lines 16

Bytes 6096

Definitions 33

Exported 14

Callable 15

Call edges 4

isolated flow 29

relay flow 2

entry flow 1

leaf flow 1

Findings no anomalies

renderApi:49
**relay** · `in 1` · `out 2`
calls: [axisBlock](38-Anatomy.GovLab-Docs#file-docs-core-formatters-readme-section-formatter-ts), [surfaceLine](38-Anatomy.GovLab-Docs#file-docs-core-formatters-readme-section-formatter-ts)
called by: [apiLayer](38-Anatomy.GovLab-Docs#file-docs-core-formatters-readme-formatter-ts)

axisBlock:40
**relay** · `in 1` · `out 1`
calls: [titleCase](38-Anatomy.GovLab-Docs#file-docs-core-formatters-markdown-formatter-ts)
called by: [renderApi](38-Anatomy.GovLab-Docs#file-docs-core-formatters-readme-section-formatter-ts)

surfaceLine:31
**leaf** · `in 1` · `out 0`
calls: none
called by: [renderApi](38-Anatomy.GovLab-Docs#file-docs-core-formatters-readme-section-formatter-ts)

renderDeps:58
**entry** · `in 0` · `out 1`
calls: [bullets](38-Anatomy.GovLab-Docs#file-docs-core-formatters-markdown-formatter-ts)
called by: none

METRIC_SEPARATOR:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LIST_SEPARATOR:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NOTE_JOIN:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RULE:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TICK:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

byText:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

head:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

note:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

notes:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

axes:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

relationClause:66
**isolated** · `in 0` · `out 0`
calls: none
called by: none

principleLine:70
**isolated** · `in 0` · `out 0`
calls: none
called by: none

relations:71
**isolated** · `in 0` · `out 0`
calls: none
called by: none

renderPrinciples:80
**isolated** · `in 0` · `out 0`
calls: none
called by: none

renderConcepts:84
**isolated** · `in 0` · `out 0`
calls: none
called by: none

renderDomains:91
**isolated** · `in 0` · `out 0`
calls: none
called by: none

byMeta:92
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lines:96
**isolated** · `in 0` · `out 0`
calls: none
called by: none

textRow:102
**isolated** · `in 0` · `out 0`
calls: none
called by: none

shown:106
**isolated** · `in 0` · `out 0`
calls: none
called by: none

numberRow:110
**isolated** · `in 0` · `out 0`
calls: none
called by: none

languageRow:114
**isolated** · `in 0` · `out 0`
calls: none
called by: none

entries:115
**isolated** · `in 0` · `out 0`
calls: none
called by: none

counts:119
**isolated** · `in 0` · `out 0`
calls: none
called by: none

renderRepoMetrics:123
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rows:127
**isolated** · `in 0` · `out 0`
calls: none
called by: none

renderMetrics:143
**isolated** · `in 0` · `out 0`
calls: none
called by: none

deps:144
**isolated** · `in 0` · `out 0`
calls: none
called by: none

stats:145
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 648 steps

### Syntax kinds

identifier 275

member_expression 112

property_identifier 112

arguments 59

call_expression 56

template_substitution 40

type_annotation 39

required_parameter 37

### Once only

program 1

optional_parameter 1

for_in_statement 1

expression_statement 1

null 1

unary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.93fd18e6184fda14bd825250410781ea7908e824effacad98462d44678b57641.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [formatters](#folder-docs-core-formatters)

## system.formatter.ts

- Subject: system
- Concern: formatter
- Layer: processing

### Stats

Files 1

Lines of code 168

Blank lines 12

Bytes 6920

Definitions 27

Exported 14

Callable 11

Call edges 15

isolated flow 18

entry flow 6

leaf flow 2

relay flow 1

Findings no anomalies

flowchart:40
**relay** · `in 5` · `out 1`
calls: [dedupe](38-Anatomy.GovLab-Docs#file-docs-core-formatters-system-formatter-ts)
called by: [deploymentDiagram](38-Anatomy.GovLab-Docs#file-docs-core-formatters-system-formatter-ts), [dispatchDiagram](38-Anatomy.GovLab-Docs#file-docs-core-formatters-system-formatter-ts), [messageContractDiagram](38-Anatomy.GovLab-Docs#file-docs-core-formatters-system-formatter-ts), [securityDiagram](38-Anatomy.GovLab-Docs#file-docs-core-formatters-system-formatter-ts), [systemContextDiagram](38-Anatomy.GovLab-Docs#file-docs-core-formatters-system-formatter-ts)

shapeOf:19
**leaf** · `in 2` · `out 0`
calls: none
called by: [deploymentDiagram](38-Anatomy.GovLab-Docs#file-docs-core-formatters-system-formatter-ts), [systemContextDiagram](38-Anatomy.GovLab-Docs#file-docs-core-formatters-system-formatter-ts)

dedupe:29
**leaf** · `in 1` · `out 0`
calls: none
called by: [flowchart](38-Anatomy.GovLab-Docs#file-docs-core-formatters-system-formatter-ts)

systemContextDiagram:52
**entry** · `in 0` · `out 3`
calls: [viewTitle](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-system-strings-ts), [flowchart](38-Anatomy.GovLab-Docs#file-docs-core-formatters-system-formatter-ts), [shapeOf](38-Anatomy.GovLab-Docs#file-docs-core-formatters-system-formatter-ts)
called by: none

deploymentDiagram:96
**entry** · `in 0` · `out 3`
calls: [viewTitle](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-system-strings-ts), [flowchart](38-Anatomy.GovLab-Docs#file-docs-core-formatters-system-formatter-ts), [shapeOf](38-Anatomy.GovLab-Docs#file-docs-core-formatters-system-formatter-ts)
called by: none

dataEntityDiagram:74
**entry** · `in 0` · `out 2`
calls: [viewTitle](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-system-strings-ts), [emitClassDiagram](38-Anatomy.GovLab-Docs#file-docs-core-formatters-diagram-structure-formatter-ts)
called by: none

dispatchDiagram:115
**entry** · `in 0` · `out 2`
calls: [viewTitle](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-system-strings-ts), [flowchart](38-Anatomy.GovLab-Docs#file-docs-core-formatters-system-formatter-ts)
called by: none

securityDiagram:145
**entry** · `in 0` · `out 2`
calls: [viewTitle](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-system-strings-ts), [flowchart](38-Anatomy.GovLab-Docs#file-docs-core-formatters-system-formatter-ts)
called by: none

messageContractDiagram:162
**entry** · `in 0` · `out 2`
calls: [viewTitle](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-system-strings-ts), [flowchart](38-Anatomy.GovLab-Docs#file-docs-core-formatters-system-formatter-ts)
called by: none

STORE_KINDS:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EXTERNAL_KIND:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DECISION_KIND:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GATE_CLASS:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DIRECTION:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

byKey:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

key:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

components:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

entities:75
**isolated** · `in 0` · `out 0`
calls: none
called by: none

services:97
**isolated** · `in 0` · `out 0`
calls: none
called by: none

dispatch:116
**isolated** · `in 0` · `out 0`
calls: none
called by: none

enforcerOf:132
**isolated** · `in 0` · `out 0`
calls: none
called by: none

securityEntries:136
**isolated** · `in 0` · `out 0`
calls: none
called by: none

gate:137
**isolated** · `in 0` · `out 0`
calls: none
called by: none

points:146
**isolated** · `in 0` · `out 0`
calls: none
called by: none

enforcer:155
**isolated** · `in 0` · `out 0`
calls: none
called by: none

messages:163
**isolated** · `in 0` · `out 0`
calls: none
called by: none

labelById:167
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 677 steps

### Syntax kinds

identifier 244

property_identifier 209

member_expression 121

pair 88

arguments 47

call_expression 43

array 31

binary_expression 30

### Once only

program 1

readonly_type 1

for_in_statement 1

expression_statement 1

intersection_type 1

tuple_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.30220dbd309e5afd5b63b23420c2c767dd70e2bd684a99ff84bc729c1d8034ac.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [formatters](#folder-docs-core-formatters)

## template.formatter.ts

- Subject: template
- Concern: formatter
- Layer: processing

### Stats

Files 1

Lines of code 24

Blank lines 3

Bytes 1030

Definitions 6

Exported 3

Callable 2

Call edges 1

isolated flow 5

relay flow 1

Findings no anomalies

renderTemplate:13
**relay** · `in 1` · `out 1`
calls: [titleCase](38-Anatomy.GovLab-Docs#file-docs-core-formatters-markdown-formatter-ts)
called by: [runNew](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-template-coordinator-ts)

LINE_BREAK:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MODULE_AXIS:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

field:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

isModule:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

frontmatter:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 83 steps

### Syntax kinds

identifier 40

string 14

string_fragment 12

member_expression 9

property_identifier 9

call_expression 7

arguments 7

lexical_declaration 6

### Once only

program 1

escape_sequence 1

export_statement 1

type_identifier 1

binary_expression 1

parenthesized_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.d2fdada44f215eb57aa87bd1ce38958bf8bbe8feb65e8293a2b4958e35de5423.generated.txt)

[root](#folder-docs) [core](#folder-docs-core)

## lexers

A **concern** on the **processing** layer holding **2** files, **127** lines of code, **32** definitions and **6** call edges.

### Stats

Files 2

Lines of code 127

Blank lines 19

Bytes 3870

Definitions 32

Exported 19

Callable 16

Call edges 6

isolated flow 20

leaf flow 6

entry flow 3

relay flow 3

Findings no anomalies

the folder's walk 400 steps

### Files

[code.go.lexer.ts](#file-docs-core-lexers-code-go-lexer-ts)

- Subject: code
- Concern: lexer
- Variant: go
- Layer: processing
- 82 lines of code
- 21 definitions
- 6 call edges

[shell.lexer.ts](#file-docs-core-lexers-shell-lexer-ts)

- Subject: shell
- Concern: lexer
- Layer: processing
- 45 lines of code
- 11 definitions
- 0 call edges

[root](#folder-docs) [core](#folder-docs-core) [lexers](#folder-docs-core-lexers)

## code.go.lexer.ts

- Subject: code
- Concern: lexer
- Variant: go
- Layer: processing

### Stats

Files 1

Lines of code 82

Blank lines 13

Bytes 2625

Definitions 21

Exported 18

Callable 11

Call edges 6

isolated flow 10

leaf flow 5

entry flow 3

relay flow 3

Findings no anomalies

isIdentPart:12
**leaf** · `in 6` · `out 0`
calls: none
called by: [lastIdent](38-Anatomy.GovLab-Docs#file-docs-core-lexers-code-go-lexer-ts), [skipIdent](38-Anatomy.GovLab-Docs#file-docs-core-lexers-code-go-lexer-ts), [skipIdentBack](38-Anatomy.GovLab-Docs#file-docs-core-lexers-code-go-lexer-ts), [isFuncKeyword](38-Anatomy.GovLab-Docs#file-docs-core-parsers-code-go-parser-ts), [isFuncKeyword](38-Anatomy.GovLab-Docs#file-docs-core-parsers-code-go-parser-ts), [stepCalls](38-Anatomy.GovLab-Docs#file-docs-core-parsers-code-go-parser-ts)

skipSpaces:20
**relay** · `in 2` · `out 1`
calls: [isSpace](38-Anatomy.GovLab-Docs#file-docs-core-lexers-code-go-lexer-ts)
called by: [isCallName](38-Anatomy.GovLab-Docs#file-docs-core-parsers-code-go-parser-ts), [receiverAt](38-Anatomy.GovLab-Docs#file-docs-core-parsers-code-go-parser-ts)

isIdentStart:8
**leaf** · `in 2` · `out 0`
calls: none
called by: [funcAt](38-Anatomy.GovLab-Docs#file-docs-core-parsers-code-go-parser-ts), [stepCalls](38-Anatomy.GovLab-Docs#file-docs-core-parsers-code-go-parser-ts)

isSpace:16
**leaf** · `in 2` · `out 0`
calls: none
called by: [skipSpaces](38-Anatomy.GovLab-Docs#file-docs-core-lexers-code-go-lexer-ts), [skipSpacesBack](38-Anatomy.GovLab-Docs#file-docs-core-lexers-code-go-lexer-ts)

lastIdent:52
**relay** · `in 1` · `out 1`
calls: [isIdentPart](38-Anatomy.GovLab-Docs#file-docs-core-lexers-code-go-lexer-ts)
called by: [receiverAt](38-Anatomy.GovLab-Docs#file-docs-core-parsers-code-go-parser-ts)

skipBalanced:75
**relay** · `in 1` · `out 1`
calls: [depthDelta](38-Anatomy.GovLab-Docs#file-docs-core-lexers-code-go-lexer-ts)
called by: [signatureEnd](38-Anatomy.GovLab-Docs#file-docs-core-parsers-code-go-parser-ts)

depthDelta:68
**leaf** · `in 1` · `out 0`
calls: none
called by: [skipBalanced](38-Anatomy.GovLab-Docs#file-docs-core-lexers-code-go-lexer-ts)

lineAt:87
**leaf** · `in 1` · `out 0`
calls: none
called by: [indexGoFiles](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-code-go-analyzer-ts)

skipIdent:28
**entry** · `in 0` · `out 1`
calls: [isIdentPart](38-Anatomy.GovLab-Docs#file-docs-core-lexers-code-go-lexer-ts)
called by: none

skipSpacesBack:36
**entry** · `in 0` · `out 1`
calls: [isSpace](38-Anatomy.GovLab-Docs#file-docs-core-lexers-code-go-lexer-ts)
called by: none

skipIdentBack:44
**entry** · `in 0` · `out 1`
calls: [isIdentPart](38-Anatomy.GovLab-Docs#file-docs-core-lexers-code-go-lexer-ts)
called by: none

FUNC:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

UNDERSCORE:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LINE_BREAK:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

last:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

current:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

open:76
**isolated** · `in 0` · `out 0`
calls: none
called by: none

close:77
**isolated** · `in 0` · `out 0`
calls: none
called by: none

depth:78
**isolated** · `in 0` · `out 0`
calls: none
called by: none

line:88
**isolated** · `in 0` · `out 0`
calls: none
called by: none

at:89
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 289 steps

### Syntax kinds

identifier 148

type_annotation 36

predefined_type 36

binary_expression 28

lexical_declaration 26

variable_declarator 26

statement_block 22

required_parameter 21

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

escape_sequence 1

for_in_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.2546c2d1eb6d7afc9560bc1580ceee4edd9df5e42079b453adfb5dd59a274e39.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [lexers](#folder-docs-core-lexers)

## shell.lexer.ts

- Subject: shell
- Concern: lexer
- Layer: processing

### Stats

Files 1

Lines of code 45

Blank lines 6

Bytes 1245

Definitions 11

Exported 1

Callable 5

Call edges 0

isolated flow 10

leaf flow 1

Findings no anomalies

tokenizeCommand:49
**leaf** · `in 1` · `out 0`
calls: none
called by: [scriptTokens](38-Anatomy.GovLab-Docs#file-docs-core-validators-package-validator-ts)

QUOTES:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WHITESPACE:2
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Tokenizer:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

words:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

current:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

quote:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tokenize:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

feed:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

inQuote:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

flush:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 111 steps

### Syntax kinds

property_identifier 26

identifier 24

member_expression 19

this 15

type_annotation 12

predefined_type 12

string 12

arguments 11

### Once only

program 1

class_declaration 1

class_body 1

for_in_statement 1

export_statement 1

function_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.e2b89f271ad45bc747d8880770c9d4afe370ba1fe9baa80268274e228c998822.generated.txt)

[root](#folder-docs) [core](#folder-docs-core)

## loaders

A **concern** on the **infrastructure** layer holding **11** files, **460** lines of code, **136** definitions and **44** call edges.

### Stats

Files 11

Lines of code 460

Blank lines 68

Bytes 21605

Definitions 136

Exported 57

Callable 56

Call edges 44

isolated flow 91

leaf flow 16

entry flow 15

relay flow 14

Findings no anomalies

the folder's walk 2110 steps

### Files

[base.loader.ts](#file-docs-core-loaders-base-loader-ts)

- Subject: base
- Concern: loader
- Layer: infrastructure
- 40 lines of code
- 8 definitions
- 4 call edges

[code.loader.ts](#file-docs-core-loaders-code-loader-ts)

- Subject: code
- Concern: loader
- Layer: infrastructure
- 12 lines of code
- 4 definitions
- 1 call edges

[diagram.loader.ts](#file-docs-core-loaders-diagram-loader-ts)

- Subject: diagram
- Concern: loader
- Layer: infrastructure
- 13 lines of code
- 5 definitions
- 1 call edges

[manifest.loader.ts](#file-docs-core-loaders-manifest-loader-ts)

- Subject: manifest
- Concern: loader
- Layer: infrastructure
- 109 lines of code
- 31 definitions
- 15 call edges

[package.loader.ts](#file-docs-core-loaders-package-loader-ts)

- Subject: package
- Concern: loader
- Layer: infrastructure
- 38 lines of code
- 15 definitions
- 6 call edges

[plugin.loader.ts](#file-docs-core-loaders-plugin-loader-ts)

- Subject: plugin
- Concern: loader
- Layer: infrastructure
- 27 lines of code
- 8 definitions
- 0 call edges

[quality.loader.ts](#file-docs-core-loaders-quality-loader-ts)

- Subject: quality
- Concern: loader
- Layer: infrastructure
- 60 lines of code
- 17 definitions
- 4 call edges

[registry.loader.ts](#file-docs-core-loaders-registry-loader-ts)

- Subject: registry
- Concern: loader
- Layer: infrastructure
- 48 lines of code
- 13 definitions
- 1 call edges

[section.loader.ts](#file-docs-core-loaders-section-loader-ts)

- Subject: section
- Concern: loader
- Layer: infrastructure
- 29 lines of code
- 8 definitions
- 1 call edges

[syntax.loader.ts](#file-docs-core-loaders-syntax-loader-ts)

- Subject: syntax
- Concern: loader
- Layer: infrastructure
- 12 lines of code
- 4 definitions
- 1 call edges

[system.loader.ts](#file-docs-core-loaders-system-loader-ts)

- Subject: system
- Concern: loader
- Layer: infrastructure
- 72 lines of code
- 23 definitions
- 10 call edges

[root](#folder-docs) [core](#folder-docs-core) [loaders](#folder-docs-core-loaders)

## base.loader.ts

- Subject: base
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 40

Blank lines 6

Bytes 1566

Definitions 8

Exported 8

Callable 6

Call edges 4

leaf flow 3

relay flow 3

isolated flow 2

Findings no anomalies

readDirSafe:28
**relay** · `in 7` · `out 1`
calls: [isDirectory](38-Anatomy.GovLab-Docs#file-docs-core-loaders-base-loader-ts)
called by: [collectBarrelExports](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-package-analyzer-ts), [indexPaths](38-Anatomy.GovLab-Docs#file-docs-core-factories-environment-factory-ts), [walk](38-Anatomy.GovLab-Docs#file-docs-core-factories-environment-factory-ts), [sortedNames](38-Anatomy.GovLab-Docs#file-docs-core-loaders-base-loader-ts), [walkFiles](38-Anatomy.GovLab-Docs#file-docs-core-loaders-base-loader-ts), [walk](38-Anatomy.GovLab-Docs#file-docs-core-loaders-manifest-loader-ts), [expandWorkspace](38-Anatomy.GovLab-Docs#file-docs-core-loaders-package-loader-ts)

readTextSafe:5
**leaf** · `in 5` · `out 0`
calls: none
called by: [workspaceMapDrift](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-document-coordinator-ts), [writeSpecs](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-document-coordinator-ts), [renderIndex](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-index-coordinator-ts), [healFile](38-Anatomy.GovLab-Docs#file-docs-core-persistence-document-persistence-ts), [healMarkdown](38-Anatomy.GovLab-Docs#file-docs-core-persistence-document-persistence-ts)

isDirectory:24
**leaf** · `in 3` · `out 0`
calls: none
called by: [readDirSafe](38-Anatomy.GovLab-Docs#file-docs-core-loaders-base-loader-ts), [expandGlob](38-Anatomy.GovLab-Docs#file-docs-core-matchers-segment-matcher-ts), [wildcardRoot](38-Anatomy.GovLab-Docs#file-docs-core-resolvers-barrel-resolver-ts)

walkFiles:38
**relay** · `in 1` · `out 2`
calls: [excluded](38-Anatomy.GovLab-Docs#file-docs-core-factories-environment-factory-ts), [readDirSafe](38-Anatomy.GovLab-Docs#file-docs-core-loaders-base-loader-ts)
called by: [countSourceFiles](38-Anatomy.GovLab-Docs#file-docs-core-counters-source-counter-ts)

sortedNames:32
**relay** · `in 1` · `out 1`
calls: [readDirSafe](38-Anatomy.GovLab-Docs#file-docs-core-loaders-base-loader-ts)
called by: [entryFilesIn](38-Anatomy.GovLab-Docs#file-docs-core-resolvers-barrel-resolver-ts)

readJsonSafe:9
**leaf** · `in 1` · `out 0`
calls: none
called by: [componentsOf](38-Anatomy.GovLab-Docs#file-docs-core-loaders-system-loader-ts)

text:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

full:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 171 steps

### Syntax kinds

identifier 73

call_expression 22

arguments 22

type_annotation 14

predefined_type 12

statement_block 12

property_identifier 12

required_parameter 11

### Once only

program 1

union_type 1

literal_type 1

try_statement 1

catch_clause 1

unary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.8eb9c31b104ccd157756142bb6a48bb7671fc29a498a553e771f19972cb0cd14.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [loaders](#folder-docs-core-loaders)

## code.loader.ts

- Subject: code
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 12

Blank lines 3

Bytes 682

Definitions 4

Exported 2

Callable 2

Call edges 1

isolated flow 2

entry flow 1

leaf flow 1

Findings no anomalies

loadAnalyzers:12
**leaf** · `in 1` · `out 0`
calls: none
called by: [deriveCodeGraph](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-code-coordinator-ts)

isAnalyzer:8
**entry** · `in 0` · `out 1`
calls: [isRecord](38-Anatomy.GovLab-Docs#file-docs-core-predicates-record-predicate-ts)
called by: none

EXPORT_KEY:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

analyzers:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 56 steps

### Syntax kinds

identifier 24

string 8

string_fragment 8

call_expression 5

arguments 5

import_statement 4

import_clause 4

named_imports 4

### Once only

program 1

predefined_type 1

type_predicate_annotation 1

type_predicate 1

unary_expression 1

subscript_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.62be7dd2a4541701d2b592f786ef2aa52355c6afc4733279c29bdf71f9c371c0.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [loaders](#folder-docs-core-loaders)

## diagram.loader.ts

- Subject: diagram
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 13

Blank lines 4

Bytes 817

Definitions 5

Exported 1

Callable 2

Call edges 1

isolated flow 4

entry flow 1

Findings no anomalies

isDiagramKind:8
**entry** · `in 0` · `out 1`
calls: [isRecord](38-Anatomy.GovLab-Docs#file-docs-core-predicates-record-predicate-ts)
called by: none

EXPORT_KEY:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

loadDiagramKinds:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

kinds:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DIAGRAM_KINDS:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 67 steps

### Syntax kinds

identifier 29

string 10

string_fragment 10

binary_expression 6

call_expression 6

arguments 6

member_expression 6

property_identifier 6

### Once only

program 1

predefined_type 1

type_predicate_annotation 1

type_predicate 1

generic_type 1

type_arguments 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.95ef6f3670d86b420a8d5885adbdecc833f7b982eeac9d8b6c99529bfebf62d0.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [loaders](#folder-docs-core-loaders)

## manifest.loader.ts

- Subject: manifest
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 109

Blank lines 13

Bytes 4987

Definitions 31

Exported 18

Callable 13

Call edges 15

isolated flow 17

entry flow 6

leaf flow 4

relay flow 4

Findings no anomalies

discoverManifests:75
**relay** · `in 3` · `out 1`
calls: [walk](38-Anatomy.GovLab-Docs#file-docs-core-loaders-manifest-loader-ts)
called by: [delegatedRoots](38-Anatomy.GovLab-Docs#file-docs-core-factories-environment-factory-ts), [discoverModules](38-Anatomy.GovLab-Docs#file-docs-core-loaders-manifest-loader-ts), [discoverAll](38-Anatomy.GovLab-Docs#file-docs-runtime-entrypoints-package-entrypoint-ts)

declaredEntries:108
**leaf** · `in 3` · `out 0`
calls: none
called by: [manifestBarrels](38-Anatomy.GovLab-Docs#file-docs-core-loaders-manifest-loader-ts), [unresolvedEntryPatterns](38-Anatomy.GovLab-Docs#file-docs-core-loaders-manifest-loader-ts), [analyzabilityMessages](38-Anatomy.GovLab-Docs#file-docs-core-validators-barrel-validator-ts)

recordAt:26
**relay** · `in 2` · `out 1`
calls: [isPlainRecord](38-Anatomy.GovLab-Docs#file-docs-core-predicates-record-predicate-ts)
called by: [moduleAt](38-Anatomy.GovLab-Docs#file-docs-core-loaders-manifest-loader-ts), [readManifest](38-Anatomy.GovLab-Docs#file-docs-core-loaders-manifest-loader-ts)

walk:83
**relay** · `in 1` · `out 2`
calls: [readDirSafe](38-Anatomy.GovLab-Docs#file-docs-core-loaders-base-loader-ts), [isExcluded](38-Anatomy.GovLab-Docs#file-docs-core-loaders-manifest-loader-ts)
called by: [discoverManifests](38-Anatomy.GovLab-Docs#file-docs-core-loaders-manifest-loader-ts)

discoverModules:104
**relay** · `in 1` · `out 2`
calls: [discoverManifests](38-Anatomy.GovLab-Docs#file-docs-core-loaders-manifest-loader-ts), [ecosystemOf](38-Anatomy.GovLab-Docs#file-docs-core-loaders-manifest-loader-ts)
called by: [create](38-Anatomy.GovLab-Docs#file-docs-core-registries-manifest-registry-ts)

isExcluded:13
**leaf** · `in 1` · `out 0`
calls: none
called by: [walk](38-Anatomy.GovLab-Docs#file-docs-core-loaders-manifest-loader-ts)

isShaped:80
**leaf** · `in 1` · `out 0`
calls: none
called by: [moduleAt](38-Anatomy.GovLab-Docs#file-docs-core-loaders-manifest-loader-ts)

ecosystemOf:99
**leaf** · `in 1` · `out 0`
calls: none
called by: [discoverModules](38-Anatomy.GovLab-Docs#file-docs-core-loaders-manifest-loader-ts)

moduleAt:53
**entry** · `in 0` · `out 2`
calls: [isShaped](38-Anatomy.GovLab-Docs#file-docs-core-loaders-manifest-loader-ts), [recordAt](38-Anatomy.GovLab-Docs#file-docs-core-loaders-manifest-loader-ts)
called by: none

manifestBarrels:114
**entry** · `in 0` · `out 2`
calls: [declaredEntries](38-Anatomy.GovLab-Docs#file-docs-core-loaders-manifest-loader-ts), [expandGlob](38-Anatomy.GovLab-Docs#file-docs-core-matchers-segment-matcher-ts)
called by: none

unresolvedEntryPatterns:118
**entry** · `in 0` · `out 2`
calls: [declaredEntries](38-Anatomy.GovLab-Docs#file-docs-core-loaders-manifest-loader-ts), [expandGlob](38-Anatomy.GovLab-Docs#file-docs-core-matchers-segment-matcher-ts)
called by: none

isDocsManifest:18
**entry** · `in 0` · `out 1`
calls: [isRecord](38-Anatomy.GovLab-Docs#file-docs-core-predicates-record-predicate-ts)
called by: none

readManifest:31
**entry** · `in 0` · `out 1`
calls: [recordAt](38-Anatomy.GovLab-Docs#file-docs-core-loaders-manifest-loader-ts)
called by: none

readPackageJson:39
**entry** · `in 0` · `out 1`
calls: [isPlainRecord](38-Anatomy.GovLab-Docs#file-docs-core-predicates-record-predicate-ts)
called by: none

DEFAULT_DOT_ALLOW:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ROOT_REL:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ENTRIES_KEY:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parsed:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

isTextEntry:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

record:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ dependencies, exports, main, name, types }:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rel:62
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parts:63
**isolated** · `in 0` · `out 0`
calls: none
called by: none

allowDot:79
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rootAbs:81
**isolated** · `in 0` · `out 0`
calls: none
called by: none

modules:82
**isolated** · `in 0` · `out 0`
calls: none
called by: none

module:84
**isolated** · `in 0` · `out 0`
calls: none
called by: none

child:89
**isolated** · `in 0` · `out 0`
calls: none
called by: none

marker:100
**isolated** · `in 0` · `out 0`
calls: none
called by: none

manifest:109
**isolated** · `in 0` · `out 0`
calls: none
called by: none

entries:110
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 486 steps

### Syntax kinds

identifier 215

arguments 55

call_expression 54

property_identifier 37

lexical_declaration 32

variable_declarator 32

type_annotation 30

member_expression 30

### Once only

program 1

await_expression 1

generic_type 1

new_expression 1

object_pattern 1

function_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.03bc4be9f28498f0f5df9b97a7ae7538cef5b15f2aacfe155c0c41069008071e.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [loaders](#folder-docs-core-loaders)

## package.loader.ts

- Subject: package
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 38

Blank lines 6

Bytes 2033

Definitions 15

Exported 2

Callable 5

Call edges 6

isolated flow 10

leaf flow 2

relay flow 2

entry flow 1

Findings no anomalies

memberFile:31
**leaf** · `in 2` · `out 0`
calls: none
called by: [membersWithoutManifest](38-Anatomy.GovLab-Docs#file-docs-core-loaders-package-loader-ts), [workspaceMembers](38-Anatomy.GovLab-Docs#file-docs-core-loaders-package-loader-ts)

workspaceMembers:35
**relay** · `in 1` · `out 3`
calls: [declaredGlobs](38-Anatomy.GovLab-Docs#file-docs-core-loaders-package-loader-ts), [expandWorkspace](38-Anatomy.GovLab-Docs#file-docs-core-loaders-package-loader-ts), [memberFile](38-Anatomy.GovLab-Docs#file-docs-core-loaders-package-loader-ts)
called by: [membersWithoutManifest](38-Anatomy.GovLab-Docs#file-docs-core-loaders-package-loader-ts)

expandWorkspace:17
**relay** · `in 1` · `out 1`
calls: [readDirSafe](38-Anatomy.GovLab-Docs#file-docs-core-loaders-base-loader-ts)
called by: [workspaceMembers](38-Anatomy.GovLab-Docs#file-docs-core-loaders-package-loader-ts)

declaredGlobs:11
**leaf** · `in 1` · `out 0`
calls: none
called by: [workspaceMembers](38-Anatomy.GovLab-Docs#file-docs-core-loaders-package-loader-ts)

membersWithoutManifest:42
**entry** · `in 0` · `out 2`
calls: [memberFile](38-Anatomy.GovLab-Docs#file-docs-core-loaders-package-loader-ts), [workspaceMembers](38-Anatomy.GovLab-Docs#file-docs-core-loaders-package-loader-ts)
called by: none

WILDCARD:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SEPARATOR:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WORKSPACES_KEY:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

manifest:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

globs:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

cut:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parent:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

leaf:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

prefix:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parentDir:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 240 steps

### Syntax kinds

identifier 109

call_expression 32

arguments 32

member_expression 22

property_identifier 22

required_parameter 16

lexical_declaration 15

variable_declarator 15

### Once only

program 1

subscript_expression 1

undefined 1

type_predicate_annotation 1

type_predicate 1

if_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.168cd499ce3c79fb7cae86c2d4d68ebfef3d833e89cd06f2058fc6d02638027c.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [loaders](#folder-docs-core-loaders)

## plugin.loader.ts

- Subject: plugin
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 27

Blank lines 4

Bytes 1241

Definitions 8

Exported 4

Callable 3

Call edges 0

isolated flow 8

Findings no anomalies

MODULE_SUFFIXES:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DECLARATION_SUFFIX:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

isModuleFile:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

importModule:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

loadExports:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

files:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

modules:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

candidate:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 143 steps

### Syntax kinds

identifier 56

call_expression 18

arguments 18

member_expression 14

property_identifier 14

required_parameter 12

string 11

string_fragment 11

### Once only

program 1

readonly_type 1

unary_expression 1

import 1

export_statement 1

type_parameters 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.e5d9ea1c4fc4ecfa5f00a2fdb7cde91b7067014251d0aaf0891b851d7fff07e4.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [loaders](#folder-docs-core-loaders)

## quality.loader.ts

- Subject: quality
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 60

Blank lines 8

Bytes 2787

Definitions 17

Exported 9

Callable 6

Call edges 4

isolated flow 13

relay flow 2

entry flow 1

leaf flow 1

Findings no anomalies

loadConceptMap:54
**relay** · `in 1` · `out 1`
calls: [isRecord](38-Anatomy.GovLab-Docs#file-docs-core-predicates-record-predicate-ts)
called by: [loadConceptIds](38-Anatomy.GovLab-Docs#file-docs-core-loaders-quality-loader-ts)

loadConceptIds:66
**relay** · `in 1` · `out 1`
calls: [loadConceptMap](38-Anatomy.GovLab-Docs#file-docs-core-loaders-quality-loader-ts)
called by: [conceptIds](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-quality-plugin-ts)

conceptsOf:15
**leaf** · `in 1` · `out 0`
calls: none
called by: [buildByTool](38-Anatomy.GovLab-Docs#file-docs-core-loaders-quality-loader-ts)

buildByTool:28
**entry** · `in 0` · `out 2`
calls: [conceptsOf](38-Anatomy.GovLab-Docs#file-docs-core-loaders-quality-loader-ts), [isRecord](38-Anatomy.GovLab-Docs#file-docs-core-predicates-record-predicate-ts)
called by: none

GOVLAB_TOOL_PREFIX:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CONCEPTS_KEY:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TOOL_BY_SLUG:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ canonical }:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

toolOf:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ tool }:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

loadGovernanceDeriver:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parsed:42
**isolated** · `in 0` · `out 0`
calls: none
called by: none

byTool:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tool:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

data:55
**isolated** · `in 0` · `out 0`
calls: none
called by: none

concepts:56
**isolated** · `in 0` · `out 0`
calls: none
called by: none

map:57
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 255 steps

### Syntax kinds

identifier 112

arguments 28

predefined_type 24

string 23

string_fragment 23

call_expression 23

lexical_declaration 20

variable_declarator 20

### Once only

program 1

type_predicate_annotation 1

type_predicate 1

readonly_type 1

function_type 1

object 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.30423e5a98052fd14ce84572ca4259ecbbcfc53d22cbd9c1a344df2cf6782395.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [loaders](#folder-docs-core-loaders)

## registry.loader.ts

- Subject: registry
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 48

Blank lines 7

Bytes 2052

Definitions 13

Exported 5

Callable 5

Call edges 1

isolated flow 11

entry flow 1

leaf flow 1

Findings no anomalies

apply:32
**leaf** · `in 1` · `out 0`
calls: none
called by: [loadUserRegistries](38-Anatomy.GovLab-Docs#file-docs-core-loaders-registry-loader-ts)

loadUserRegistries:44
**entry** · `in 0` · `out 1`
calls: [apply](38-Anatomy.GovLab-Docs#file-docs-core-loaders-registry-loader-ts)
called by: none

DEFAULT_KEY:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FORMS_DIR:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CONCERNS_DIR:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

VERBS_DIR:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EXTENSION_DIR:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

isPresent:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

extensionDirs:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

loadExtension:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[forms, concerns, refVerbs]: 24

**isolated** · `in 0` · `out 0`
calls: none
called by: none

builder:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

extensions:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 188 steps

### Syntax kinds

identifier 90

arguments 20

call_expression 19

type_annotation 14

lexical_declaration 13

variable_declarator 13

property_identifier 12

string 11

### Once only

program 1

type_predicate_annotation 1

type_predicate 1

undefined 1

array_type 1

spread_element 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.75adfec21445cd32b6b1f124fd960ba71aa77b411d43b881d4657a3f361a20cb.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [loaders](#folder-docs-core-loaders)

## section.loader.ts

- Subject: section
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 29

Blank lines 5

Bytes 1390

Definitions 8

Exported 4

Callable 4

Call edges 1

isolated flow 7

entry flow 1

Findings no anomalies

isManifestPlugin:11
**entry** · `in 0` · `out 1`
calls: [isRecord](38-Anatomy.GovLab-Docs#file-docs-core-predicates-record-predicate-ts)
called by: none

EXPORT_KEY:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EXTENSION_PLUGINS_DIR:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

byName:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

loadPlugins:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

plugins:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

loadUserManifestPlugins:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

perExtension:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 114 steps

### Syntax kinds

identifier 48

call_expression 12

arguments 12

string 11

string_fragment 11

property_identifier 10

type_annotation 9

member_expression 9

### Once only

program 1

type_predicate_annotation 1

type_predicate 1

unary_expression 1

subscript_expression 1

object_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.1d7ce844ad567f980a7c1c1ce1b77d3e9bea73766e19cd31d30e2f73117e9461.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [loaders](#folder-docs-core-loaders)

## syntax.loader.ts

- Subject: syntax
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 12

Blank lines 3

Bytes 732

Definitions 4

Exported 2

Callable 2

Call edges 1

isolated flow 2

entry flow 1

leaf flow 1

Findings no anomalies

loadRecognizers:12
**leaf** · `in 1` · `out 0`
calls: none
called by: [deriveCodeGraph](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-code-coordinator-ts)

isRecognizer:8
**entry** · `in 0` · `out 1`
calls: [isRecord](38-Anatomy.GovLab-Docs#file-docs-core-predicates-record-predicate-ts)
called by: none

EXPORT_KEY:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

recognizers:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 57 steps

### Syntax kinds

identifier 25

string 10

string_fragment 10

call_expression 5

arguments 5

import_statement 4

import_clause 4

named_imports 4

### Once only

program 1

predefined_type 1

type_predicate_annotation 1

type_predicate 1

export_statement 1

generic_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.fe8941b02a755a60dba4de9a3dbe1d61b9f4bff149fc53fb16a7d3af66fa0b17.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [loaders](#folder-docs-core-loaders)

## system.loader.ts

- Subject: system
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 72

Blank lines 9

Bytes 3318

Definitions 23

Exported 2

Callable 8

Call edges 10

isolated flow 15

leaf flow 3

relay flow 3

entry flow 2

Findings no anomalies

recordField:21
**relay** · `in 2` · `out 1`
calls: [isPlainRecord](38-Anatomy.GovLab-Docs#file-docs-core-predicates-record-predicate-ts)
called by: [declaredTools](38-Anatomy.GovLab-Docs#file-docs-core-loaders-system-loader-ts), [declaredTools](38-Anatomy.GovLab-Docs#file-docs-core-loaders-system-loader-ts)

groupOf:26
**leaf** · `in 2` · `out 0`
calls: none
called by: [boundariesOf](38-Anatomy.GovLab-Docs#file-docs-core-loaders-system-loader-ts), [componentsOf](38-Anatomy.GovLab-Docs#file-docs-core-loaders-system-loader-ts)

componentsOf:31
**relay** · `in 1` · `out 3`
calls: [readJsonSafe](38-Anatomy.GovLab-Docs#file-docs-core-loaders-base-loader-ts), [groupOf](38-Anatomy.GovLab-Docs#file-docs-core-loaders-system-loader-ts), [stringField](38-Anatomy.GovLab-Docs#file-docs-core-loaders-system-loader-ts)
called by: [buildSystemModel](38-Anatomy.GovLab-Docs#file-docs-core-loaders-system-loader-ts)

boundariesOf:40
**relay** · `in 1` · `out 1`
calls: [groupOf](38-Anatomy.GovLab-Docs#file-docs-core-loaders-system-loader-ts)
called by: [buildSystemModel](38-Anatomy.GovLab-Docs#file-docs-core-loaders-system-loader-ts)

stringField:16
**leaf** · `in 1` · `out 0`
calls: none
called by: [componentsOf](38-Anatomy.GovLab-Docs#file-docs-core-loaders-system-loader-ts)

dispatchOf:57
**leaf** · `in 1` · `out 0`
calls: none
called by: [buildSystemModel](38-Anatomy.GovLab-Docs#file-docs-core-loaders-system-loader-ts)

buildSystemModel:72
**entry** · `in 0` · `out 3`
calls: [boundariesOf](38-Anatomy.GovLab-Docs#file-docs-core-loaders-system-loader-ts), [componentsOf](38-Anatomy.GovLab-Docs#file-docs-core-loaders-system-loader-ts), [dispatchOf](38-Anatomy.GovLab-Docs#file-docs-core-loaders-system-loader-ts)
called by: none

declaredTools:49
**entry** · `in 0` · `out 2`
calls: [recordField](38-Anatomy.GovLab-Docs#file-docs-core-loaders-system-loader-ts), [recordField](38-Anatomy.GovLab-Docs#file-docs-core-loaders-system-loader-ts)
called by: none

SYSTEM_NAME:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SERVICE_KIND:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GROUP_PREFIX:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

POSIX_SEPARATOR:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RECORDS_KEY:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

field:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[head]: 27

**isolated** · `in 0` · `out 0`
calls: none
called by: none

groups:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

manifest:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

registry:58
**isolated** · `in 0` · `out 0`
calls: none
called by: none

records:59
**isolated** · `in 0` · `out 0`
calls: none
called by: none

declared:60
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tool:63
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ecosystem:64
**isolated** · `in 0` · `out 0`
calls: none
called by: none

dirs:73
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 333 steps

### Syntax kinds

identifier 147

arguments 38

call_expression 36

property_identifier 35

lexical_declaration 24

variable_declarator 24

string 21

string_fragment 20

### Once only

program 1

array_pattern 1

template_string 1

export_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.e7f3ae4a85a5b5646f43b1edca67ab14d33568936271c2977d29180cf9b13d5f.generated.txt)

[root](#folder-docs) [core](#folder-docs-core)

## matchers

A **concern** on the **processing** layer holding **1** file, **25** lines of code, **8** definitions and **1** call edge.

### Stats

Files 1

Lines of code 25

Blank lines 3

Bytes 1024

Definitions 8

Exported 7

Callable 2

Call edges 1

isolated flow 7

relay flow 1

Findings no anomalies

the folder's walk 127 steps

### Files

[segment.matcher.ts](#file-docs-core-matchers-segment-matcher-ts)

- Subject: segment
- Concern: matcher
- Layer: processing
- 25 lines of code
- 8 definitions
- 1 call edges

[root](#folder-docs) [core](#folder-docs-core) [matchers](#folder-docs-core-matchers)

## segment.matcher.ts

- Subject: segment
- Concern: matcher
- Layer: processing

### Stats

Files 1

Lines of code 25

Blank lines 3

Bytes 1024

Definitions 8

Exported 7

Callable 2

Call edges 1

isolated flow 7

relay flow 1

Findings no anomalies

expandGlob:16
**relay** · `in 2` · `out 1`
calls: [isDirectory](38-Anatomy.GovLab-Docs#file-docs-core-loaders-base-loader-ts)
called by: [manifestBarrels](38-Anatomy.GovLab-Docs#file-docs-core-loaders-manifest-loader-ts), [unresolvedEntryPatterns](38-Anatomy.GovLab-Docs#file-docs-core-loaders-manifest-loader-ts)

WILDCARD:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

segmentMatches:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

star:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

head:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tail:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rest]:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

matched:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 127 steps

### Syntax kinds

identifier 57

call_expression 15

arguments 15

member_expression 14

property_identifier 14

binary_expression 9

lexical_declaration 8

variable_declarator 8

### Once only

program 1

readonly_type 1

array_pattern 1

rest_pattern 1

undefined 1

array 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.0aa45048b619ef39c9eef47a12b693e33812eb8c936f5f6c9bd0a8d948537a93.generated.txt)

[root](#folder-docs) [core](#folder-docs-core)

## normalizers

A **concern** on the **processing** layer holding **2** files, **129** lines of code, **47** definitions and **10** call edges.

### Stats

Files 2

Lines of code 129

Blank lines 17

Bytes 4520

Definitions 47

Exported 13

Callable 15

Call edges 10

isolated flow 33

leaf flow 7

relay flow 4

entry flow 3

Findings no anomalies

the folder's walk 491 steps

### Files

[diagram.normalizer.ts](#file-docs-core-normalizers-diagram-normalizer-ts)

- Subject: diagram
- Concern: normalizer
- Layer: processing
- 85 lines of code
- 27 definitions
- 6 call edges

[reference.normalizer.ts](#file-docs-core-normalizers-reference-normalizer-ts)

- Subject: reference
- Concern: normalizer
- Layer: processing
- 44 lines of code
- 20 definitions
- 4 call edges

[root](#folder-docs) [core](#folder-docs-core) [normalizers](#folder-docs-core-normalizers)

## diagram.normalizer.ts

- Subject: diagram
- Concern: normalizer
- Layer: processing

### Stats

Files 1

Lines of code 85

Blank lines 10

Bytes 2834

Definitions 27

Exported 6

Callable 9

Call edges 6

isolated flow 19

leaf flow 4

entry flow 2

relay flow 2

Findings no anomalies

idSanitize:52
**relay** · `in 15` · `out 2`
calls: [isIdStart](38-Anatomy.GovLab-Docs#file-docs-core-normalizers-diagram-normalizer-ts), [isAsciiAlnum](38-Anatomy.GovLab-Docs#file-docs-core-predicates-character-predicate-ts)
called by: [classDefLines](38-Anatomy.GovLab-Docs#file-docs-core-formatters-diagram-formatter-ts), [classMemberLines](38-Anatomy.GovLab-Docs#file-docs-core-formatters-diagram-formatter-ts), [classMemberLines](38-Anatomy.GovLab-Docs#file-docs-core-formatters-diagram-formatter-ts), [edgeLine](38-Anatomy.GovLab-Docs#file-docs-core-formatters-diagram-formatter-ts), [edgeLine](38-Anatomy.GovLab-Docs#file-docs-core-formatters-diagram-formatter-ts), [subgraphLines](38-Anatomy.GovLab-Docs#file-docs-core-formatters-diagram-formatter-ts), [emitStateDiagram](38-Anatomy.GovLab-Docs#file-docs-core-formatters-diagram-machine-formatter-ts), [emitStateDiagram](38-Anatomy.GovLab-Docs#file-docs-core-formatters-diagram-machine-formatter-ts), [transitionLine](38-Anatomy.GovLab-Docs#file-docs-core-formatters-diagram-machine-formatter-ts), [transitionLine](38-Anatomy.GovLab-Docs#file-docs-core-formatters-diagram-machine-formatter-ts), [emitSequence](38-Anatomy.GovLab-Docs#file-docs-core-formatters-diagram-sequence-formatter-ts), [stepLine](38-Anatomy.GovLab-Docs#file-docs-core-formatters-diagram-sequence-formatter-ts), [stepLine](38-Anatomy.GovLab-Docs#file-docs-core-formatters-diagram-sequence-formatter-ts), [relationLine](38-Anatomy.GovLab-Docs#file-docs-core-formatters-diagram-structure-formatter-ts), [relationLine](38-Anatomy.GovLab-Docs#file-docs-core-formatters-diagram-structure-formatter-ts)

nodeId:91
**relay** · `in 5` · `out 1`
calls: [hash6](38-Anatomy.GovLab-Docs#file-docs-core-normalizers-diagram-normalizer-ts)
called by: [funcId](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-code-go-analyzer-ts), [declId](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-definition-analyzer-ts), [declId](38-Anatomy.GovLab-Docs#file-docs-core-factories-code-typescript-factory-ts), [mkNodeId](38-Anatomy.GovLab-Docs#file-docs-core-factories-code-typescript-factory-ts), [#handlePropertyCall](38-Anatomy.GovLab-Docs#file-docs-core-visitors-code-typescript-visitor-ts)

isIdStart:16
**leaf** · `in 1` · `out 0`
calls: none
called by: [idSanitize](38-Anatomy.GovLab-Docs#file-docs-core-normalizers-diagram-normalizer-ts)

collapseWhitespace:20
**leaf** · `in 1` · `out 0`
calls: none
called by: [label](38-Anatomy.GovLab-Docs#file-docs-core-normalizers-diagram-normalizer-ts)

labelChar:34
**leaf** · `in 1` · `out 0`
calls: none
called by: [label](38-Anatomy.GovLab-Docs#file-docs-core-normalizers-diagram-normalizer-ts)

hash6:63
**leaf** · `in 1` · `out 0`
calls: none
called by: [nodeId](38-Anatomy.GovLab-Docs#file-docs-core-normalizers-diagram-normalizer-ts)

label:44
**entry** · `in 0` · `out 2`
calls: [collapseWhitespace](38-Anatomy.GovLab-Docs#file-docs-core-normalizers-diagram-normalizer-ts), [labelChar](38-Anatomy.GovLab-Docs#file-docs-core-normalizers-diagram-normalizer-ts)
called by: none

alnumOnly:81
**entry** · `in 0` · `out 1`
calls: [isAsciiAlnum](38-Anatomy.GovLab-Docs#file-docs-core-predicates-character-predicate-ts)
called by: none

FORBIDDEN_LABEL_CHARS:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SEGMENT_BREAKS:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MAX_ASCII:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HASH_SEED:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HASH_MULTIPLIER:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HASH_MODULUS:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HASH_RADIX:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HASH_ID_WIDTH:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FALLBACK_ID:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ID_PAD:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ID_FILL:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pendingSpace:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

hash:64
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lastSegment:71
**isolated** · `in 0` · `out 0`
calls: none
called by: none

cut:72
**isolated** · `in 0` · `out 0`
calls: none
called by: none

at:73
**isolated** · `in 0` · `out 0`
calls: none
called by: none

out:82
**isolated** · `in 0` · `out 0`
calls: none
called by: none

head:92
**isolated** · `in 0` · `out 0`
calls: none
called by: none

start:93
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 305 steps

### Syntax kinds

identifier 143

lexical_declaration 31

variable_declarator 31

string 30

string_fragment 26

arguments 23

statement_block 21

call_expression 21

### Once only

program 1

escape_sequence 1

continue_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.7960c2f864d172110cf9fd6e617ab93dce43f7237faa699b6e42dea37456c142.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [normalizers](#folder-docs-core-normalizers)

## reference.normalizer.ts

- Subject: reference
- Concern: normalizer
- Layer: processing

### Stats

Files 1

Lines of code 44

Blank lines 7

Bytes 1686

Definitions 20

Exported 7

Callable 6

Call edges 4

isolated flow 14

leaf flow 3

relay flow 2

entry flow 1

Findings no anomalies

unquote:11
**leaf** · `in 2` · `out 0`
calls: none
called by: [cleanTarget](38-Anatomy.GovLab-Docs#file-docs-core-normalizers-reference-normalizer-ts), [hostCouplingIn](38-Anatomy.GovLab-Docs#file-docs-core-validators-manifest-prose-validator-ts)

cleanTarget:22
**relay** · `in 1` · `out 2`
calls: [unquote](38-Anatomy.GovLab-Docs#file-docs-core-normalizers-reference-normalizer-ts), [withoutFragment](38-Anatomy.GovLab-Docs#file-docs-core-normalizers-reference-normalizer-ts)
called by: [brokenPathsIn](38-Anatomy.GovLab-Docs#file-docs-core-validators-manifest-prose-validator-ts)

stripLineSuffix:37
**relay** · `in 1` · `out 1`
calls: [isLineRef](38-Anatomy.GovLab-Docs#file-docs-core-normalizers-reference-normalizer-ts)
called by: [normalizeTarget](38-Anatomy.GovLab-Docs#file-docs-core-normalizers-reference-normalizer-ts)

withoutFragment:17
**leaf** · `in 1` · `out 0`
calls: none
called by: [cleanTarget](38-Anatomy.GovLab-Docs#file-docs-core-normalizers-reference-normalizer-ts)

isLineRef:26
**leaf** · `in 1` · `out 0`
calls: none
called by: [stripLineSuffix](38-Anatomy.GovLab-Docs#file-docs-core-normalizers-reference-normalizer-ts)

normalizeTarget:48
**entry** · `in 0` · `out 1`
calls: [stripLineSuffix](38-Anatomy.GovLab-Docs#file-docs-core-normalizers-reference-normalizer-ts)
called by: none

MIN_QUOTED_LEN:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

QUOTES:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FRAGMENT_MARK:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TRAILING_SLASH:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LINE_SEPARATOR:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RANGE_MARK:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MAX_LINE_SUFFIX_PASSES:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

quoted:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

hash:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sawDigit:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

out:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pass:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

colon:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

target:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 186 steps

### Syntax kinds

identifier 84

lexical_declaration 20

variable_declarator 20

call_expression 18

arguments 18

number 13

type_annotation 13

predefined_type 13

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

readonly_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.5a4bf171d5a4306265e3d40aaff172243ef6e4247222057a9d4e89b5fe726fbe.generated.txt)

[root](#folder-docs) [core](#folder-docs-core)

## parsers

A **concern** on the **processing** layer holding **10** files, **859** lines of code, **240** definitions and **68** call edges.

### Stats

Files 10

Lines of code 859

Blank lines 96

Bytes 32822

Definitions 240

Exported 53

Callable 83

Call edges 68

isolated flow 171

leaf flow 35

entry flow 17

relay flow 17

Findings no anomalies

the folder's walk 3576 steps

### Files

[binding.parser.ts](#file-docs-core-parsers-binding-parser-ts)

- Subject: binding
- Concern: parser
- Layer: processing
- 64 lines of code
- 20 definitions
- 10 call edges

[code.go.parser.ts](#file-docs-core-parsers-code-go-parser-ts)

- Subject: code
- Concern: parser
- Variant: go
- Layer: processing
- 121 lines of code
- 37 definitions
- 14 call edges

[diagram.parser.ts](#file-docs-core-parsers-diagram-parser-ts)

- Subject: diagram
- Concern: parser
- Layer: processing
- 58 lines of code
- 19 definitions
- 3 call edges

[export.parser.ts](#file-docs-core-parsers-export-parser-ts)

- Subject: export
- Concern: parser
- Layer: processing
- 83 lines of code
- 17 definitions
- 12 call edges

[layer.parser.ts](#file-docs-core-parsers-layer-parser-ts)

- Subject: layer
- Concern: parser
- Layer: processing
- 72 lines of code
- 18 definitions
- 1 call edges

[location.parser.ts](#file-docs-core-parsers-location-parser-ts)

- Subject: location
- Concern: parser
- Layer: processing
- 36 lines of code
- 13 definitions
- 4 call edges

[markdown.parser.ts](#file-docs-core-parsers-markdown-parser-ts)

- Subject: markdown
- Concern: parser
- Layer: processing
- 138 lines of code
- 38 definitions
- 7 call edges

[metadata.parser.ts](#file-docs-core-parsers-metadata-parser-ts)

- Subject: metadata
- Concern: parser
- Layer: processing
- 89 lines of code
- 22 definitions
- 1 call edges

[ontology.parser.ts](#file-docs-core-parsers-ontology-parser-ts)

- Subject: ontology
- Concern: parser
- Layer: processing
- 40 lines of code
- 13 definitions
- 3 call edges

[reference.parser.ts](#file-docs-core-parsers-reference-parser-ts)

- Subject: reference
- Concern: parser
- Layer: processing
- 158 lines of code
- 43 definitions
- 13 call edges

[root](#folder-docs) [core](#folder-docs-core) [parsers](#folder-docs-core-parsers)

## binding.parser.ts

- Subject: binding
- Concern: parser
- Layer: processing

### Stats

Files 1

Lines of code 64

Blank lines 10

Bytes 2551

Definitions 20

Exported 4

Callable 9

Call edges 10

isolated flow 11

leaf flow 5

relay flow 3

entry flow 1

Findings no anomalies

isSlotName:10
**leaf** · `in 2` · `out 0`
calls: none
called by: [declaredSlotsOf](38-Anatomy.GovLab-Docs#file-docs-core-parsers-binding-parser-ts), [isFamilySlot](38-Anatomy.GovLab-Docs#file-docs-core-parsers-binding-parser-ts)

bracesIn:27
**leaf** · `in 2` · `out 0`
calls: none
called by: [declaredSlotsOf](38-Anatomy.GovLab-Docs#file-docs-core-parsers-binding-parser-ts), [slotsInLine](38-Anatomy.GovLab-Docs#file-docs-core-parsers-binding-parser-ts)

isFamilySlot:62
**relay** · `in 1` · `out 2`
calls: [isSlotName](38-Anatomy.GovLab-Docs#file-docs-core-parsers-binding-parser-ts), [rootOf](38-Anatomy.GovLab-Docs#file-docs-core-parsers-binding-parser-ts)
called by: [slotsInLine](38-Anatomy.GovLab-Docs#file-docs-core-parsers-binding-parser-ts)

slotsInLine:66
**relay** · `in 1` · `out 2`
calls: [bracesIn](38-Anatomy.GovLab-Docs#file-docs-core-parsers-binding-parser-ts), [isFamilySlot](38-Anatomy.GovLab-Docs#file-docs-core-parsers-binding-parser-ts)
called by: [slotRefs](38-Anatomy.GovLab-Docs#file-docs-core-parsers-binding-parser-ts)

slotRefs:72
**relay** · `in 1` · `out 2`
calls: [slotsInLine](38-Anatomy.GovLab-Docs#file-docs-core-parsers-binding-parser-ts), [splitLines](38-Anatomy.GovLab-Docs#file-docs-core-parsers-markdown-parser-ts)
called by: [slotFindings](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-validation-coordinator-ts)

rootOf:22
**leaf** · `in 1` · `out 0`
calls: none
called by: [isFamilySlot](38-Anatomy.GovLab-Docs#file-docs-core-parsers-binding-parser-ts)

isTicked:42
**leaf** · `in 1` · `out 0`
calls: none
called by: [declaredSlotsOf](38-Anatomy.GovLab-Docs#file-docs-core-parsers-binding-parser-ts)

slotFamiliesOf:58
**leaf** · `in 1` · `out 0`
calls: none
called by: [slotTable](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-validation-coordinator-ts)

declaredSlotsOf:46
**entry** · `in 0` · `out 4`
calls: [bracesIn](38-Anatomy.GovLab-Docs#file-docs-core-parsers-binding-parser-ts), [isSlotName](38-Anatomy.GovLab-Docs#file-docs-core-parsers-binding-parser-ts), [isTicked](38-Anatomy.GovLab-Docs#file-docs-core-parsers-binding-parser-ts), [splitLines](38-Anatomy.GovLab-Docs#file-docs-core-parsers-markdown-parser-ts)
called by: none

OPEN:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CLOSE:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TICK:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SEGMENT:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SLOT_CHARS:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

dot:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

found:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

from:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

open:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

close:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

declared:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 288 steps

### Syntax kinds

identifier 124

property_identifier 30

arguments 27

type_annotation 25

member_expression 25

call_expression 24

predefined_type 21

lexical_declaration 20

### Once only

program 1

true 1

while_statement 1

assignment_expression 1

spread_element 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.abc88dfe7bd804215f5aa7726a405c771b49e79b5c2d84a082bff483d6f059eb.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [parsers](#folder-docs-core-parsers)

## code.go.parser.ts

- Subject: code
- Concern: parser
- Variant: go
- Layer: processing

### Stats

Files 1

Lines of code 121

Blank lines 12

Bytes 4547

Definitions 37

Exported 8

Callable 11

Call edges 14

isolated flow 26

entry flow 4

leaf flow 4

relay flow 3

Findings no anomalies

isFuncKeyword:39
**relay** · `in 1` · `out 2`
calls: [isIdentPart](38-Anatomy.GovLab-Docs#file-docs-core-lexers-code-go-lexer-ts), [isIdentPart](38-Anatomy.GovLab-Docs#file-docs-core-lexers-code-go-lexer-ts)
called by: [funcAt](38-Anatomy.GovLab-Docs#file-docs-core-parsers-code-go-parser-ts)

callAt:104
**relay** · `in 1` · `out 2`
calls: [isCallName](38-Anatomy.GovLab-Docs#file-docs-core-parsers-code-go-parser-ts), [qualifierBefore](38-Anatomy.GovLab-Docs#file-docs-core-parsers-code-go-parser-ts)
called by: [stepCalls](38-Anatomy.GovLab-Docs#file-docs-core-parsers-code-go-parser-ts)

isCallName:100
**relay** · `in 1` · `out 1`
calls: [skipSpaces](38-Anatomy.GovLab-Docs#file-docs-core-lexers-code-go-lexer-ts)
called by: [callAt](38-Anatomy.GovLab-Docs#file-docs-core-parsers-code-go-parser-ts)

funcFrom:43
**leaf** · `in 1` · `out 0`
calls: none
called by: [funcAt](38-Anatomy.GovLab-Docs#file-docs-core-parsers-code-go-parser-ts)

parseFuncs:74
**leaf** · `in 1` · `out 0`
calls: none
called by: [indexGoFiles](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-code-go-analyzer-ts)

qualifierBefore:89
**leaf** · `in 1` · `out 0`
calls: none
called by: [callAt](38-Anatomy.GovLab-Docs#file-docs-core-parsers-code-go-parser-ts)

callsIn:121
**leaf** · `in 1` · `out 0`
calls: none
called by: [#walk](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-code-go-analyzer-ts)

funcAt:66
**entry** · `in 0` · `out 3`
calls: [isIdentStart](38-Anatomy.GovLab-Docs#file-docs-core-lexers-code-go-lexer-ts), [funcFrom](38-Anatomy.GovLab-Docs#file-docs-core-parsers-code-go-parser-ts), [isFuncKeyword](38-Anatomy.GovLab-Docs#file-docs-core-parsers-code-go-parser-ts)
called by: none

stepCalls:114
**entry** · `in 0` · `out 3`
calls: [isIdentPart](38-Anatomy.GovLab-Docs#file-docs-core-lexers-code-go-lexer-ts), [isIdentStart](38-Anatomy.GovLab-Docs#file-docs-core-lexers-code-go-lexer-ts), [callAt](38-Anatomy.GovLab-Docs#file-docs-core-parsers-code-go-parser-ts)
called by: none

receiverAt:23
**entry** · `in 0` · `out 2`
calls: [lastIdent](38-Anatomy.GovLab-Docs#file-docs-core-lexers-code-go-lexer-ts), [skipSpaces](38-Anatomy.GovLab-Docs#file-docs-core-lexers-code-go-lexer-ts)
called by: none

signatureEnd:31
**entry** · `in 0` · `out 1`
calls: [skipBalanced](38-Anatomy.GovLab-Docs#file-docs-core-lexers-code-go-lexer-ts)
called by: none

PARENS:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BRACES:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

OPEN_PAREN:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

OPEN_BRACE:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CLOSE_BRACE:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DOT:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FUNC_HEAD:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

close:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

position:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

nameEnd:48
**isolated** · `in 0` · `out 0`
calls: none
called by: none

bodyStart:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

bodyEnd:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

receiver:70
**isolated** · `in 0` · `out 0`
calls: none
called by: none

funcs:75
**isolated** · `in 0` · `out 0`
calls: none
called by: none

hit:78
**isolated** · `in 0` · `out 0`
calls: none
called by: none

dot:90
**isolated** · `in 0` · `out 0`
calls: none
called by: none

qualifierEnd:94
**isolated** · `in 0` · `out 0`
calls: none
called by: none

identStart:95
**isolated** · `in 0` · `out 0`
calls: none
called by: none

qualifier:96
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ src, start, end }:105
**isolated** · `in 0` · `out 0`
calls: none
called by: none

next:106
**isolated** · `in 0` · `out 0`
calls: none
called by: none

name:107
**isolated** · `in 0` · `out 0`
calls: none
called by: none

scan:122
**isolated** · `in 0` · `out 0`
calls: none
called by: none

calls:123
**isolated** · `in 0` · `out 0`
calls: none
called by: none

at:124
**isolated** · `in 0` · `out 0`
calls: none
called by: none

step:126
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 545 steps

### Syntax kinds

identifier 276

type_annotation 44

property_identifier 42

lexical_declaration 38

variable_declarator 38

call_expression 37

arguments 37

binary_expression 36

### Once only

program 1

intersection_type 1

object_type 1

property_signature 1

spread_element 1

augmented_assignment_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.7c486dbfdbc14c543f605f87bddd88ec927394b68699673e6686a5ba1cfd07ff.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [parsers](#folder-docs-core-parsers)

## diagram.parser.ts

- Subject: diagram
- Concern: parser
- Layer: processing

### Stats

Files 1

Lines of code 58

Blank lines 7

Bytes 2085

Definitions 19

Exported 2

Callable 5

Call edges 3

isolated flow 15

entry flow 2

leaf flow 1

relay flow 1

Findings no anomalies

mermaidBlocks:59
**relay** · `in 3` · `out 1`
calls: [splitLines](38-Anatomy.GovLab-Docs#file-docs-core-parsers-markdown-parser-ts)
called by: [mermaidHardening](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-diagram-analyzer-ts), [check](38-Anatomy.GovLab-Docs#file-docs-core-validators-diagram-validator-ts), [parseBlocks](38-Anatomy.GovLab-Docs#file-docs-core-validators-diagram-validator-ts)

fenceInfoLang:9
**leaf** · `in 1` · `out 0`
calls: none
called by: [openFence](38-Anatomy.GovLab-Docs#file-docs-core-parsers-diagram-parser-ts)

feed:28
**entry** · `in 0` · `out 1`
calls: [stepFence](38-Anatomy.GovLab-Docs#file-docs-core-parsers-markdown-parser-ts)
called by: none

openFence:45
**entry** · `in 0` · `out 1`
calls: [fenceInfoLang](38-Anatomy.GovLab-Docs#file-docs-core-parsers-diagram-parser-ts)
called by: none

FENCE_BODY_OFFSET:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MERMAID_LANG:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

INLINE_SPACE:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

at:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

start:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MermaidBlockReader:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

blocks:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fence:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

inMermaid:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

buffer:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

startLine:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

trimmed:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

wasOpen:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

closeFence:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

reader:60
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 211 steps

### Syntax kinds

identifier 66

property_identifier 47

member_expression 37

arguments 19

this 18

call_expression 17

type_annotation 16

predefined_type 13

### Once only

program 1

generic_type 1

type_arguments 1

class_declaration 1

class_body 1

object 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.60385b63106ede74a66959da127b594a6fecadfb00cf086f28121007005b348b.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [parsers](#folder-docs-core-parsers)

## export.parser.ts

- Subject: export
- Concern: parser
- Layer: processing

### Stats

Files 1

Lines of code 83

Blank lines 12

Bytes 3991

Definitions 17

Exported 4

Callable 11

Call edges 12

isolated flow 7

leaf flow 5

relay flow 3

entry flow 2

Findings no anomalies

isExported:18
**relay** · `in 3` · `out 1`
calls: [hasModifier](38-Anatomy.GovLab-Docs#file-docs-core-parsers-export-parser-ts)
called by: [exportsFromNode](38-Anatomy.GovLab-Docs#file-docs-core-parsers-export-parser-ts), [valuePairs](38-Anatomy.GovLab-Docs#file-docs-core-parsers-export-parser-ts), [valuePairs](38-Anatomy.GovLab-Docs#file-docs-core-parsers-export-parser-ts)

hasModifier:14
**leaf** · `in 2` · `out 0`
calls: none
called by: [declarationPair](38-Anatomy.GovLab-Docs#file-docs-core-parsers-export-parser-ts), [isExported](38-Anatomy.GovLab-Docs#file-docs-core-parsers-export-parser-ts)

variableNames:29
**leaf** · `in 2` · `out 0`
calls: none
called by: [exportsFromNode](38-Anatomy.GovLab-Docs#file-docs-core-parsers-export-parser-ts), [valuePairs](38-Anatomy.GovLab-Docs#file-docs-core-parsers-export-parser-ts)

clauseNames:33
**leaf** · `in 2` · `out 0`
calls: none
called by: [exportsFromNode](38-Anatomy.GovLab-Docs#file-docs-core-parsers-export-parser-ts), [valuePairs](38-Anatomy.GovLab-Docs#file-docs-core-parsers-export-parser-ts)

exportedNames:59
**leaf** · `in 2` · `out 0`
calls: none
called by: [driftForRef](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-drift-analyzer-ts), [barrelCount](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-package-analyzer-ts)

valuePairs:69
**relay** · `in 1` · `out 5`
calls: [clauseNames](38-Anatomy.GovLab-Docs#file-docs-core-parsers-export-parser-ts), [declarationPair](38-Anatomy.GovLab-Docs#file-docs-core-parsers-export-parser-ts), [isExported](38-Anatomy.GovLab-Docs#file-docs-core-parsers-export-parser-ts), [isExported](38-Anatomy.GovLab-Docs#file-docs-core-parsers-export-parser-ts), [variableNames](38-Anatomy.GovLab-Docs#file-docs-core-parsers-export-parser-ts)
called by: [barrelExports](38-Anatomy.GovLab-Docs#file-docs-core-parsers-export-parser-ts)

declarationPair:64
**relay** · `in 1` · `out 1`
calls: [hasModifier](38-Anatomy.GovLab-Docs#file-docs-core-parsers-export-parser-ts)
called by: [valuePairs](38-Anatomy.GovLab-Docs#file-docs-core-parsers-export-parser-ts)

isNamedDeclaration:22
**leaf** · `in 1` · `out 0`
calls: none
called by: [exportsFromNode](38-Anatomy.GovLab-Docs#file-docs-core-parsers-export-parser-ts)

exportsFromNode:41
**entry** · `in 0` · `out 4`
calls: [clauseNames](38-Anatomy.GovLab-Docs#file-docs-core-parsers-export-parser-ts), [isExported](38-Anatomy.GovLab-Docs#file-docs-core-parsers-export-parser-ts), [isNamedDeclaration](38-Anatomy.GovLab-Docs#file-docs-core-parsers-export-parser-ts), [variableNames](38-Anatomy.GovLab-Docs#file-docs-core-parsers-export-parser-ts)
called by: none

barrelExports:86
**entry** · `in 0` · `out 1`
calls: [valuePairs](38-Anatomy.GovLab-Docs#file-docs-core-parsers-export-parser-ts)
called by: none

NamedDeclaration:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

clause:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sourceOf:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

text:55
**isolated** · `in 0` · `out 0`
calls: none
called by: none

label:80
**isolated** · `in 0` · `out 0`
calls: none
called by: none

source:87
**isolated** · `in 0` · `out 0`
calls: none
called by: none

byName:88
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 457 steps

### Syntax kinds

identifier 184

property_identifier 62

member_expression 58

arguments 45

call_expression 43

type_annotation 24

type_identifier 23

statement_block 22

### Once only

program 1

type_alias_declaration 1

type_predicate_annotation 1

type_predicate 1

false 1

undefined 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.995312df5d776459f3d425f0b34f16f211dadda4dffd78de16e66c38a0882214.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [parsers](#folder-docs-core-parsers)

## layer.parser.ts

- Subject: layer
- Concern: parser
- Layer: processing

### Stats

Files 1

Lines of code 72

Blank lines 8

Bytes 2562

Definitions 18

Exported 3

Callable 7

Call edges 1

isolated flow 16

entry flow 1

leaf flow 1

Findings no anomalies

splitConcernLayers:69
**leaf** · `in 1` · `out 0`
calls: none
called by: [layerOf](38-Anatomy.GovLab-Docs#file-docs-core-parsers-layer-parser-ts)

layerOf:78
**entry** · `in 0` · `out 1`
calls: [splitConcernLayers](38-Anatomy.GovLab-Docs#file-docs-core-parsers-layer-parser-ts)
called by: none

markerId:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

inner:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LayerParser:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

layers:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

defects:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

seen:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

openId:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

bodyLines:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

feed:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

trimmed:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

opened:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

closed:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

finish:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

open:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

close:58
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parser:70
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 245 steps

### Syntax kinds

identifier 68

property_identifier 66

member_expression 48

arguments 25

call_expression 23

this 21

type_annotation 19

predefined_type 17

### Once only

program 1

ternary_expression 1

number 1

class_declaration 1

class_body 1

type_arguments 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.bcfc78aeb2525fe6f398a0661f769a4b09c3408efd0baa35cfdc5918680270e8.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [parsers](#folder-docs-core-parsers)

## location.parser.ts

- Subject: location
- Concern: parser
- Layer: processing

### Stats

Files 1

Lines of code 36

Blank lines 4

Bytes 1551

Definitions 13

Exported 1

Callable 3

Call edges 4

isolated flow 10

relay flow 2

leaf flow 1

Findings no anomalies

pathReferences:35
**relay** · `in 4` · `out 3`
calls: [spansIn](38-Anatomy.GovLab-Docs#file-docs-core-parsers-location-parser-ts), [spansIn](38-Anatomy.GovLab-Docs#file-docs-core-parsers-location-parser-ts), [proseLines](38-Anatomy.GovLab-Docs#file-docs-core-parsers-markdown-parser-ts)
called by: [symbolDriftIn](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-drift-analyzer-ts), [brokenPaths](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-reference-analyzer-ts), [brokenPathsIn](38-Anatomy.GovLab-Docs#file-docs-core-validators-manifest-prose-validator-ts), [hostCouplingIn](38-Anatomy.GovLab-Docs#file-docs-core-validators-manifest-prose-validator-ts)

spansIn:17
**relay** · `in 2` · `out 1`
calls: [looksLikePath](38-Anatomy.GovLab-Docs#file-docs-core-parsers-location-parser-ts)
called by: [pathReferences](38-Anatomy.GovLab-Docs#file-docs-core-parsers-location-parser-ts), [pathReferences](38-Anatomy.GovLab-Docs#file-docs-core-parsers-location-parser-ts)

looksLikePath:10
**leaf** · `in 1` · `out 0`
calls: none
called by: [spansIn](38-Anatomy.GovLab-Docs#file-docs-core-parsers-location-parser-ts)

PATH_DISQUALIFIERS:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PACKAGE_MARK:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SEPARATOR:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BACKTICK_SPAN:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LINK_SPAN:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

refs:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

start:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

from:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

end:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

content:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 163 steps

### Syntax kinds

identifier 67

property_identifier 23

string 20

string_fragment 19

member_expression 16

call_expression 14

arguments 14

lexical_declaration 13

### Once only

program 1

readonly_type 1

escape_sequence 1

false 1

while_statement 1

assignment_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.71619cde1aa9a7febe3891a20f3daf1c55818cc4974131cad4e338f44ca95568.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [parsers](#folder-docs-core-parsers)

## markdown.parser.ts

- Subject: markdown
- Concern: parser
- Layer: processing

### Stats

Files 1

Lines of code 138

Blank lines 16

Bytes 5244

Definitions 38

Exported 12

Callable 14

Call edges 7

isolated flow 27

leaf flow 7

entry flow 2

relay flow 2

Findings no anomalies

splitLines:50
**leaf** · `in 4` · `out 0`
calls: none
called by: [declaredSlotsOf](38-Anatomy.GovLab-Docs#file-docs-core-parsers-binding-parser-ts), [slotRefs](38-Anatomy.GovLab-Docs#file-docs-core-parsers-binding-parser-ts), [mermaidBlocks](38-Anatomy.GovLab-Docs#file-docs-core-parsers-diagram-parser-ts), [headings](38-Anatomy.GovLab-Docs#file-docs-core-validators-section-validator-ts)

proseLines:149
**leaf** · `in 4` · `out 0`
calls: none
called by: [bannedLanguage](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-vocabulary-analyzer-ts), [pathReferences](38-Anatomy.GovLab-Docs#file-docs-core-parsers-location-parser-ts), [ontologyRefs](38-Anatomy.GovLab-Docs#file-docs-core-parsers-ontology-parser-ts), [parseReferences](38-Anatomy.GovLab-Docs#file-docs-core-parsers-reference-parser-ts)

stepFence:42
**relay** · `in 3` · `out 1`
calls: [isBareClose](38-Anatomy.GovLab-Docs#file-docs-core-parsers-markdown-parser-ts)
called by: [feed](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-markdown-analyzer-ts), [feed](38-Anatomy.GovLab-Docs#file-docs-core-parsers-diagram-parser-ts), [stepMask](38-Anatomy.GovLab-Docs#file-docs-core-parsers-markdown-parser-ts)

stepMask:127
**relay** · `in 1` · `out 4`
calls: [blankLine](38-Anatomy.GovLab-Docs#file-docs-core-parsers-markdown-parser-ts), [classifyContentLine](38-Anatomy.GovLab-Docs#file-docs-core-parsers-markdown-parser-ts), [fenced](38-Anatomy.GovLab-Docs#file-docs-core-parsers-markdown-parser-ts), [stepFence](38-Anatomy.GovLab-Docs#file-docs-core-parsers-markdown-parser-ts)
called by: [codeLineMask](38-Anatomy.GovLab-Docs#file-docs-core-parsers-markdown-parser-ts)

isBareClose:29
**leaf** · `in 1` · `out 0`
calls: none
called by: [stepFence](38-Anatomy.GovLab-Docs#file-docs-core-parsers-markdown-parser-ts)

isListMarker:77
**leaf** · `in 1` · `out 0`
calls: none
called by: [detectIndentedCode](38-Anatomy.GovLab-Docs#file-docs-core-parsers-markdown-parser-ts)

classifyContentLine:100
**leaf** · `in 1` · `out 0`
calls: none
called by: [stepMask](38-Anatomy.GovLab-Docs#file-docs-core-parsers-markdown-parser-ts)

fenced:115
**leaf** · `in 1` · `out 0`
calls: none
called by: [stepMask](38-Anatomy.GovLab-Docs#file-docs-core-parsers-markdown-parser-ts)

blankLine:121
**leaf** · `in 1` · `out 0`
calls: none
called by: [stepMask](38-Anatomy.GovLab-Docs#file-docs-core-parsers-markdown-parser-ts)

detectIndentedCode:88
**entry** · `in 0` · `out 1`
calls: [isListMarker](38-Anatomy.GovLab-Docs#file-docs-core-parsers-markdown-parser-ts)
called by: none

codeLineMask:140
**entry** · `in 0` · `out 1`
calls: [stepMask](38-Anatomy.GovLab-Docs#file-docs-core-parsers-markdown-parser-ts)
called by: none

NO_FENCE:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MIN_FENCE_LEN:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TAB_WIDTH:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

INDENT_CODE_WIDTH:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LIST_CONTENT_OFFSET:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FENCE_CHARS:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

INLINE_SPACE:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BULLET_MARKERS:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ORDINAL_MARKERS:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CARRIAGE_RETURN:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fenceRun:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

char:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

len:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

run:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

bodyStart:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

leadingWidth:66
**isolated** · `in 0` · `out 0`
calls: none
called by: none

width:67
**isolated** · `in 0` · `out 0`
calls: none
called by: none

indent:101
**isolated** · `in 0` · `out 0`
calls: none
called by: none

code:110
**isolated** · `in 0` · `out 0`
calls: none
called by: none

inCode:122
**isolated** · `in 0` · `out 0`
calls: none
called by: none

trimmed:128
**isolated** · `in 0` · `out 0`
calls: none
called by: none

wasOpen:129
**isolated** · `in 0` · `out 0`
calls: none
called by: none

state:142
**isolated** · `in 0` · `out 0`
calls: none
called by: none

at:143
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lines:150
**isolated** · `in 0` · `out 0`
calls: none
called by: none

start:151
**isolated** · `in 0` · `out 0`
calls: none
called by: none

mask:152
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 572 steps

### Syntax kinds

identifier 241

property_identifier 70

member_expression 56

type_annotation 44

lexical_declaration 43

variable_declarator 43

binary_expression 41

arguments 39

### Once only

program 1

union_type 1

literal_type 1

optional_chain 1

for_in_statement 1

object_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.4d8172c1624aeb1f05f29499e04684755c877e48f7a3cc894c369a251e2a1fdc.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [parsers](#folder-docs-core-parsers)

## metadata.parser.ts

- Subject: metadata
- Concern: parser
- Layer: processing

### Stats

Files 1

Lines of code 89

Blank lines 8

Bytes 2882

Definitions 22

Exported 14

Callable 6

Call edges 1

isolated flow 19

leaf flow 2

relay flow 1

Findings no anomalies

fileTokens:95
**relay** · `in 2` · `out 1`
calls: [splitOn](38-Anatomy.GovLab-Docs#file-docs-core-parsers-metadata-parser-ts)
called by: [lineFileRefs](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-reference-analyzer-ts), [edgeList](38-Anatomy.GovLab-Docs#file-docs-core-converters-document-converter-ts)

listValues:43
**leaf** · `in 1` · `out 0`
calls: none
called by: [declaredClaims](38-Anatomy.GovLab-Docs#file-docs-core-validators-reference-validator-ts)

splitOn:79
**leaf** · `in 1` · `out 0`
calls: none
called by: [fileTokens](38-Anatomy.GovLab-Docs#file-docs-core-parsers-metadata-parser-ts)

LIST_OPEN:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LIST_CLOSE:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LIST_SEPARATOR:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

KEY_SEPARATOR:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TOKEN_SEPARATORS:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ABSENT:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parseFields:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fields:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

value:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

inner:48
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parseFrontmatter:58
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ fields, end }:63
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fieldLine:67
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lines:68
**isolated** · `in 0` · `out 0`
calls: none
called by: none

at:69
**isolated** · `in 0` · `out 0`
calls: none
called by: none

line:70
**isolated** · `in 0` · `out 0`
calls: none
called by: none

colon:71
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tokens:80
**isolated** · `in 0` · `out 0`
calls: none
called by: none

current:81
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 291 steps

### Syntax kinds

identifier 117

property_identifier 32

string 26

lexical_declaration 26

variable_declarator 26

arguments 25

member_expression 25

call_expression 24

### Once only

program 1

new_expression 1

false 1

readonly_type 1

union_type 1

literal_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.a2ae4f4720324aaa6ff430019172ddcb54ead289b854d2102d1341454d905fec.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [parsers](#folder-docs-core-parsers)

## ontology.parser.ts

- Subject: ontology
- Concern: parser
- Layer: processing

### Stats

Files 1

Lines of code 40

Blank lines 5

Bytes 1606

Definitions 13

Exported 1

Callable 4

Call edges 3

isolated flow 9

entry flow 2

leaf flow 2

Findings no anomalies

isPlaceholder:8
**leaf** · `in 1` · `out 0`
calls: none
called by: [refOf](38-Anatomy.GovLab-Docs#file-docs-core-parsers-ontology-parser-ts)

refsInLine:25
**leaf** · `in 1` · `out 0`
calls: none
called by: [ontologyRefs](38-Anatomy.GovLab-Docs#file-docs-core-parsers-ontology-parser-ts)

ontologyRefs:43
**entry** · `in 0` · `out 2`
calls: [proseLines](38-Anatomy.GovLab-Docs#file-docs-core-parsers-markdown-parser-ts), [refsInLine](38-Anatomy.GovLab-Docs#file-docs-core-parsers-ontology-parser-ts)
called by: none

refOf:17
**entry** · `in 0` · `out 1`
calls: [isPlaceholder](38-Anatomy.GovLab-Docs#file-docs-core-parsers-ontology-parser-ts)
called by: none

TICK:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SEPARATOR:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PLACEHOLDER_CHARS:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

colon:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

found:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

from:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

open:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

close:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ref:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 167 steps

### Syntax kinds

identifier 72

type_annotation 14

arguments 14

lexical_declaration 13

variable_declarator 13

call_expression 13

property_identifier 13

binary_expression 13

### Once only

program 1

new_expression 1

for_in_statement 1

true 1

false 1

union_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.48612b78684543f5b8da7d36b8a0412c9c97cd37dde6b1ddabf8a11ffa5ae74c.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [parsers](#folder-docs-core-parsers)

## reference.parser.ts

- Subject: reference
- Concern: parser
- Layer: processing

### Stats

Files 1

Lines of code 158

Blank lines 14

Bytes 5803

Definitions 43

Exported 4

Callable 13

Call edges 13

isolated flow 31

leaf flow 7

entry flow 3

relay flow 2

Findings no anomalies

isWordChar:14
**leaf** · `in 3` · `out 0`
calls: none
called by: [isIdentifier](38-Anatomy.GovLab-Docs#file-docs-core-parsers-reference-parser-ts), [matchAt](38-Anatomy.GovLab-Docs#file-docs-core-parsers-reference-parser-ts), [wordStart](38-Anatomy.GovLab-Docs#file-docs-core-parsers-reference-parser-ts)

matchAt:50
**relay** · `in 1` · `out 5`
calls: [isIdentifier](38-Anatomy.GovLab-Docs#file-docs-core-parsers-reference-parser-ts), [isWordChar](38-Anatomy.GovLab-Docs#file-docs-core-parsers-reference-parser-ts), [opensBacktickedIdent](38-Anatomy.GovLab-Docs#file-docs-core-parsers-reference-parser-ts), [opensQuotedPath](38-Anatomy.GovLab-Docs#file-docs-core-parsers-reference-parser-ts), [unbacktick](38-Anatomy.GovLab-Docs#file-docs-core-parsers-reference-parser-ts)
called by: [unknownVerbAt](38-Anatomy.GovLab-Docs#file-docs-core-parsers-reference-parser-ts)

isIdentifier:18
**relay** · `in 1` · `out 1`
calls: [isWordChar](38-Anatomy.GovLab-Docs#file-docs-core-parsers-reference-parser-ts)
called by: [matchAt](38-Anatomy.GovLab-Docs#file-docs-core-parsers-reference-parser-ts)

unbacktick:30
**leaf** · `in 1` · `out 0`
calls: none
called by: [matchAt](38-Anatomy.GovLab-Docs#file-docs-core-parsers-reference-parser-ts)

opensBacktickedIdent:42
**leaf** · `in 1` · `out 0`
calls: none
called by: [matchAt](38-Anatomy.GovLab-Docs#file-docs-core-parsers-reference-parser-ts)

opensQuotedPath:46
**leaf** · `in 1` · `out 0`
calls: none
called by: [matchAt](38-Anatomy.GovLab-Docs#file-docs-core-parsers-reference-parser-ts)

scanVerb:72
**leaf** · `in 1` · `out 0`
calls: none
called by: [parseReferences](38-Anatomy.GovLab-Docs#file-docs-core-parsers-reference-parser-ts)

unknownVerbs:135
**leaf** · `in 1` · `out 0`
calls: none
called by: [parseReferences](38-Anatomy.GovLab-Docs#file-docs-core-parsers-reference-parser-ts)

dedupe:152
**leaf** · `in 1` · `out 0`
calls: none
called by: [parseReferences](38-Anatomy.GovLab-Docs#file-docs-core-parsers-reference-parser-ts)

parseReferences:163
**entry** · `in 0` · `out 4`
calls: [proseLines](38-Anatomy.GovLab-Docs#file-docs-core-parsers-markdown-parser-ts), [dedupe](38-Anatomy.GovLab-Docs#file-docs-core-parsers-reference-parser-ts), [scanVerb](38-Anatomy.GovLab-Docs#file-docs-core-parsers-reference-parser-ts), [unknownVerbs](38-Anatomy.GovLab-Docs#file-docs-core-parsers-reference-parser-ts)
called by: none

unknownVerbAt:117
**entry** · `in 0` · `out 2`
calls: [unknownVerb](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-reference-strings-ts), [matchAt](38-Anatomy.GovLab-Docs#file-docs-core-parsers-reference-parser-ts)
called by: none

wordStart:92
**entry** · `in 0` · `out 1`
calls: [isWordChar](38-Anatomy.GovLab-Docs#file-docs-core-parsers-reference-parser-ts)
called by: none

TICK:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

QUOTE:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SPACE:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

VERB_OPENER:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MAX_VERB_WORDS:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

IDENT_OFFSET:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PATH_OFFSET:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

end:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

afterColon:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

identStart:58
**isolated** · `in 0` · `out 0`
calls: none
called by: none

identEnd:59
**isolated** · `in 0` · `out 0`
calls: none
called by: none

identifier:63
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pathStart:67
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pathEnd:68
**isolated** · `in 0` · `out 0`
calls: none
called by: none

found:73
**isolated** · `in 0` · `out 0`
calls: none
called by: none

needle:74
**isolated** · `in 0` · `out 0`
calls: none
called by: none

from:75
**isolated** · `in 0` · `out 0`
calls: none
called by: none

match:81
**isolated** · `in 0` · `out 0`
calls: none
called by: none

verbCandidates:100
**isolated** · `in 0` · `out 0`
calls: none
called by: none

at:102
**isolated** · `in 0` · `out 0`
calls: none
called by: none

more:103
**isolated** · `in 0` · `out 0`
calls: none
called by: none

candidates:123
**isolated** · `in 0` · `out 0`
calls: none
called by: none

verb:127
**isolated** · `in 0` · `out 0`
calls: none
called by: none

start:128
**isolated** · `in 0` · `out 0`
calls: none
called by: none

colon:141
**isolated** · `in 0` · `out 0`
calls: none
called by: none

defect:143
**isolated** · `in 0` · `out 0`
calls: none
called by: none

byKey:153
**isolated** · `in 0` · `out 0`
calls: none
called by: none

key:155
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ordered:164
**isolated** · `in 0` · `out 0`
calls: none
called by: none

constructs:165
**isolated** · `in 0` · `out 0`
calls: none
called by: none

defects:166
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 637 steps

### Syntax kinds

identifier 294

property_identifier 60

binary_expression 57

arguments 56

call_expression 55

member_expression 50

lexical_declaration 49

variable_declarator 49

### Once only

program 1

else_clause 1

new_expression 1

type_arguments 1

export_statement 1

object_pattern 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.8aaa7c4ff279b52751d3672986cb021b1564e186420611f0febdf8aedf044a3d.generated.txt)

[root](#folder-docs) [core](#folder-docs-core)

## persistence

A **concern** on the **infrastructure** layer holding **2** files, **79** lines of code, **17** definitions and **6** call edges.

### Stats

Files 2

Lines of code 79

Blank lines 10

Bytes 3451

Definitions 17

Exported 13

Callable 9

Call edges 6

isolated flow 10

entry flow 3

leaf flow 2

relay flow 2

Findings no anomalies

the folder's walk 320 steps

### Files

[catalog.persistence.ts](#file-docs-core-persistence-catalog-persistence-ts)

- Subject: catalog
- Concern: persistence
- Layer: infrastructure
- 38 lines of code
- 9 definitions
- 1 call edges

[document.persistence.ts](#file-docs-core-persistence-document-persistence-ts)

- Subject: document
- Concern: persistence
- Layer: infrastructure
- 41 lines of code
- 8 definitions
- 5 call edges

[root](#folder-docs) [core](#folder-docs-core) [persistence](#folder-docs-core-persistence)

## catalog.persistence.ts

- Subject: catalog
- Concern: persistence
- Layer: infrastructure

### Stats

Files 1

Lines of code 38

Blank lines 4

Bytes 1655

Definitions 9

Exported 9

Callable 4

Call edges 1

isolated flow 7

entry flow 1

leaf flow 1

Findings no anomalies

indexDirectory:11
**leaf** · `in 1` · `out 0`
calls: none
called by: [run](38-Anatomy.GovLab-Docs#file-docs-runtime-entrypoints-document-entrypoint-ts)

writeCatalogJson:17
**entry** · `in 0` · `out 1`
calls: [healFile](38-Anatomy.GovLab-Docs#file-docs-core-persistence-document-persistence-ts)
called by: none

dir:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

target:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

base:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

formatted:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

barrelPath:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pruneStaleBarrels:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

stale:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 147 steps

### Syntax kinds

identifier 68

call_expression 16

arguments 16

property_identifier 14

member_expression 12

import_specifier 11

string 10

string_fragment 10

### Once only

program 1

true 1

spread_element 1

template_string 1

arrow_function 1

number 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.a09f26fee4051d1200a645434c1e846a70949acd64bf2c8e77f572a7d69a8761.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [persistence](#folder-docs-core-persistence)

## document.persistence.ts

- Subject: document
- Concern: persistence
- Layer: infrastructure

### Stats

Files 1

Lines of code 41

Blank lines 6

Bytes 1796

Definitions 8

Exported 4

Callable 5

Call edges 5

isolated flow 3

entry flow 2

relay flow 2

leaf flow 1

Findings no anomalies

healFile:31
**relay** · `in 2` · `out 1`
calls: [readTextSafe](38-Anatomy.GovLab-Docs#file-docs-core-loaders-base-loader-ts)
called by: [writeCatalogJson](38-Anatomy.GovLab-Docs#file-docs-core-persistence-catalog-persistence-ts), [healMarkdown](38-Anatomy.GovLab-Docs#file-docs-core-persistence-document-persistence-ts)

persistWorkspaceMap:44
**leaf** · `in 2` · `out 0`
calls: none
called by: [workspaceMapDrift](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-document-coordinator-ts), [writeWorkspaceMap](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-document-coordinator-ts)

writeHardened:11
**relay** · `in 1` · `out 1`
calls: [hardeningAbort](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-diagram-strings-ts)
called by: [persistSpec](38-Anatomy.GovLab-Docs#file-docs-core-persistence-document-persistence-ts)

healMarkdown:40
**entry** · `in 0` · `out 2`
calls: [readTextSafe](38-Anatomy.GovLab-Docs#file-docs-core-loaders-base-loader-ts), [healFile](38-Anatomy.GovLab-Docs#file-docs-core-persistence-document-persistence-ts)
called by: none

persistSpec:20
**entry** · `in 0` · `out 1`
calls: [writeHardened](38-Anatomy.GovLab-Docs#file-docs-core-persistence-document-persistence-ts)
called by: none

LINE_BREAK:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

hits:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

detail:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 173 steps

### Syntax kinds

identifier 82

arguments 22

call_expression 20

property_identifier 17

type_annotation 14

member_expression 14

predefined_type 12

import_specifier 10

### Once only

program 1

escape_sequence 1

number 1

arrow_function 1

throw_statement 1

false 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.c2d8cd31e04d4dfa82582172e492c2b3865d1d90b37df3751eb813c5923b56bc.generated.txt)

[root](#folder-docs) [core](#folder-docs-core)

## plugins

A **concern** on the **infrastructure** layer holding **29** files, **1355** lines of code, **300** definitions and **118** call edges.

### Stats

Files 29

Lines of code 1355

Blank lines 121

Bytes 54966

Definitions 300

Exported 140

Callable 113

Call edges 118

isolated flow 223

entry flow 39

relay flow 23

leaf flow 15

Findings no anomalies

the folder's walk 5074 steps

### Files

[code.go.plugin.ts](#file-docs-core-plugins-code-go-plugin-ts)

- Subject: code
- Concern: plugin
- Variant: go
- Layer: infrastructure
- 40 lines of code
- 12 definitions
- 1 call edges

[code.typescript.plugin.ts](#file-docs-core-plugins-code-typescript-plugin-ts)

- Subject: code
- Concern: plugin
- Variant: typescript
- Layer: infrastructure
- 58 lines of code
- 12 definitions
- 5 call edges

[diagram.definition.plugin.ts](#file-docs-core-plugins-diagram-definition-plugin-ts)

- Subject: diagram
- Concern: plugin
- Variant: definition
- Layer: infrastructure
- 71 lines of code
- 13 definitions
- 6 call edges

[diagram.dependency.plugin.ts](#file-docs-core-plugins-diagram-dependency-plugin-ts)

- Subject: diagram
- Concern: plugin
- Variant: dependency
- Layer: infrastructure
- 98 lines of code
- 22 definitions
- 10 call edges

[diagram.invocation.plugin.ts](#file-docs-core-plugins-diagram-invocation-plugin-ts)

- Subject: diagram
- Concern: plugin
- Variant: invocation
- Layer: infrastructure
- 128 lines of code
- 29 definitions
- 11 call edges

[diagram.machine.plugin.ts](#file-docs-core-plugins-diagram-machine-plugin-ts)

- Subject: diagram
- Concern: plugin
- Variant: machine
- Layer: infrastructure
- 37 lines of code
- 6 definitions
- 1 call edges

[diagram.package.plugin.ts](#file-docs-core-plugins-diagram-package-plugin-ts)

- Subject: diagram
- Concern: plugin
- Variant: package
- Layer: infrastructure
- 19 lines of code
- 4 definitions
- 1 call edges

[diagram.sequence.plugin.ts](#file-docs-core-plugins-diagram-sequence-plugin-ts)

- Subject: diagram
- Concern: plugin
- Variant: sequence
- Layer: infrastructure
- 48 lines of code
- 7 definitions
- 1 call edges

[diagram.shell.plugin.ts](#file-docs-core-plugins-diagram-shell-plugin-ts)

- Subject: diagram
- Concern: plugin
- Variant: shell
- Layer: infrastructure
- 61 lines of code
- 8 definitions
- 1 call edges

[diagram.structure.plugin.ts](#file-docs-core-plugins-diagram-structure-plugin-ts)

- Subject: diagram
- Concern: plugin
- Variant: structure
- Layer: infrastructure
- 60 lines of code
- 15 definitions
- 2 call edges

[manifest.agent.plugin.ts](#file-docs-core-plugins-manifest-agent-plugin-ts)

- Subject: manifest
- Concern: plugin
- Variant: agent
- Layer: infrastructure
- 9 lines of code
- 3 definitions
- 1 call edges

[manifest.catalog.plugin.ts](#file-docs-core-plugins-manifest-catalog-plugin-ts)

- Subject: manifest
- Concern: plugin
- Variant: catalog
- Layer: infrastructure
- 39 lines of code
- 5 definitions
- 7 call edges

[manifest.document.plugin.ts](#file-docs-core-plugins-manifest-document-plugin-ts)

- Subject: manifest
- Concern: plugin
- Variant: document
- Layer: infrastructure
- 121 lines of code
- 23 definitions
- 26 call edges

[manifest.domain.plugin.ts](#file-docs-core-plugins-manifest-domain-plugin-ts)

- Subject: manifest
- Concern: plugin
- Variant: domain
- Layer: infrastructure
- 55 lines of code
- 11 definitions
- 10 call edges

[manifest.governance.plugin.ts](#file-docs-core-plugins-manifest-governance-plugin-ts)

- Subject: manifest
- Concern: plugin
- Variant: governance
- Layer: infrastructure
- 31 lines of code
- 7 definitions
- 5 call edges

[manifest.grammar.plugin.ts](#file-docs-core-plugins-manifest-grammar-plugin-ts)

- Subject: manifest
- Concern: plugin
- Variant: grammar
- Layer: infrastructure
- 47 lines of code
- 12 definitions
- 3 call edges

[manifest.metric.plugin.ts](#file-docs-core-plugins-manifest-metric-plugin-ts)

- Subject: manifest
- Concern: plugin
- Variant: metric
- Layer: infrastructure
- 13 lines of code
- 4 definitions
- 0 call edges

[manifest.package.plugin.ts](#file-docs-core-plugins-manifest-package-plugin-ts)

- Subject: manifest
- Concern: plugin
- Variant: package
- Layer: infrastructure
- 21 lines of code
- 6 definitions
- 1 call edges

[manifest.principle.plugin.ts](#file-docs-core-plugins-manifest-principle-plugin-ts)

- Subject: manifest
- Concern: plugin
- Variant: principle
- Layer: infrastructure
- 47 lines of code
- 12 definitions
- 3 call edges

[manifest.quality.plugin.ts](#file-docs-core-plugins-manifest-quality-plugin-ts)

- Subject: manifest
- Concern: plugin
- Variant: quality
- Layer: infrastructure
- 36 lines of code
- 10 definitions
- 2 call edges

[manifest.readme.plugin.ts](#file-docs-core-plugins-manifest-readme-plugin-ts)

- Subject: manifest
- Concern: plugin
- Variant: readme
- Layer: infrastructure
- 84 lines of code
- 14 definitions
- 13 call edges

[manifest.scope.plugin.ts](#file-docs-core-plugins-manifest-scope-plugin-ts)

- Subject: manifest
- Concern: plugin
- Variant: scope
- Layer: infrastructure
- 14 lines of code
- 6 definitions
- 0 call edges

[manifest.surface.plugin.ts](#file-docs-core-plugins-manifest-surface-plugin-ts)

- Subject: manifest
- Concern: plugin
- Variant: surface
- Layer: infrastructure
- 43 lines of code
- 11 definitions
- 3 call edges

[syntax.branch.plugin.ts](#file-docs-core-plugins-syntax-branch-plugin-ts)

- Subject: syntax
- Concern: plugin
- Variant: branch
- Layer: infrastructure
- 26 lines of code
- 5 definitions
- 0 call edges

[syntax.event.plugin.ts](#file-docs-core-plugins-syntax-event-plugin-ts)

- Subject: syntax
- Concern: plugin
- Variant: event
- Layer: infrastructure
- 47 lines of code
- 13 definitions
- 3 call edges

[syntax.failure.plugin.ts](#file-docs-core-plugins-syntax-failure-plugin-ts)

- Subject: syntax
- Concern: plugin
- Variant: failure
- Layer: infrastructure
- 26 lines of code
- 6 definitions
- 0 call edges

[syntax.field.plugin.ts](#file-docs-core-plugins-syntax-field-plugin-ts)

- Subject: syntax
- Concern: plugin
- Variant: field
- Layer: infrastructure
- 20 lines of code
- 3 definitions
- 0 call edges

[syntax.registrar.plugin.ts](#file-docs-core-plugins-syntax-registrar-plugin-ts)

- Subject: syntax
- Concern: plugin
- Variant: registrar
- Layer: infrastructure
- 28 lines of code
- 11 definitions
- 1 call edges

[syntax.release.plugin.ts](#file-docs-core-plugins-syntax-release-plugin-ts)

- Subject: syntax
- Concern: plugin
- Variant: release
- Layer: infrastructure
- 28 lines of code
- 10 definitions
- 1 call edges

[root](#folder-docs) [core](#folder-docs-core) [plugins](#folder-docs-core-plugins)

## code.go.plugin.ts

- Subject: code
- Concern: plugin
- Variant: go
- Layer: infrastructure

### Stats

Files 1

Lines of code 40

Blank lines 4

Bytes 1789

Definitions 12

Exported 8

Callable 4

Call edges 1

isolated flow 11

entry flow 1

Findings no anomalies

analyze:25
**entry** · `in 0` · `out 1`
calls: [goSummary](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-code-strings-ts)
called by: none

isExcluded:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

isGoSource:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

makeRelPath:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

posix:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

analyzer:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

files:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

relPath:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

index:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

graph:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

module:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

canAnalyze:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 175 steps

### Syntax kinds

identifier 69

property_identifier 28

member_expression 25

call_expression 20

arguments 20

string 14

import_specifier 12

string_fragment 12

### Once only

program 1

await_expression 1

unary_expression 1

function_type 1

arrow_function 1

export_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.e9f94b099c1d52a171ca17b8bf239dc2068229e02646ccb37e1b454c93857e2a.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [plugins](#folder-docs-core-plugins)

## code.typescript.plugin.ts

- Subject: code
- Concern: plugin
- Variant: typescript
- Layer: infrastructure

### Stats

Files 1

Lines of code 58

Blank lines 3

Bytes 2547

Definitions 12

Exported 6

Callable 4

Call edges 5

isolated flow 9

entry flow 3

Findings no anomalies

buildGraph:24
**entry** · `in 0` · `out 2`
calls: [unresolvedCalls](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-code-strings-ts), [relFromModules](38-Anatomy.GovLab-Docs#file-docs-core-resolvers-source-resolver-ts)
called by: none

analyze:40
**entry** · `in 0` · `out 2`
calls: [detectState](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-machine-analyzer-ts), [detectProtocol](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-orchestration-analyzer-ts)
called by: none

canAnalyze:57
**entry** · `in 0` · `out 1`
calls: [resolveSourceBarrels](38-Anatomy.GovLab-Docs#file-docs-core-resolvers-barrel-resolver-ts)
called by: none

createAnalysis:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

program:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

store:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

visitor:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

builder:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

analyzer:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

seeds:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

analysis:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

graph:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 211 steps

### Syntax kinds

identifier 85

property_identifier 34

member_expression 22

arguments 22

call_expression 18

string 17

import_specifier 16

string_fragment 16

### Once only

program 1

predefined_type 1

array 1

arrow_function 1

escape_sequence 1

export_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.1f34a83d31a93284e7dc7bd23df1aa8bea3022bddc440d1cd43234d193d5a374.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [plugins](#folder-docs-core-plugins)

## diagram.definition.plugin.ts

- Subject: diagram
- Concern: plugin
- Variant: definition
- Layer: infrastructure

### Stats

Files 1

Lines of code 71

Blank lines 8

Bytes 2830

Definitions 13

Exported 5

Callable 7

Call edges 6

isolated flow 8

leaf flow 3

entry flow 1

relay flow 1

Findings no anomalies

buildModel:44
**relay** · `in 1` · `out 3`
calls: [typeRelationshipTitle](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-figure-strings-ts), [classBoxes](38-Anatomy.GovLab-Docs#file-docs-core-plugins-diagram-definition-plugin-ts), [classRelations](38-Anatomy.GovLab-Docs#file-docs-core-plugins-diagram-definition-plugin-ts)
called by: [render](38-Anatomy.GovLab-Docs#file-docs-core-plugins-diagram-definition-plugin-ts)

classBoxes:25
**leaf** · `in 1` · `out 0`
calls: none
called by: [buildModel](38-Anatomy.GovLab-Docs#file-docs-core-plugins-diagram-definition-plugin-ts)

classRelations:31
**leaf** · `in 1` · `out 0`
calls: none
called by: [buildModel](38-Anatomy.GovLab-Docs#file-docs-core-plugins-diagram-definition-plugin-ts)

sourcesOf:38
**leaf** · `in 1` · `out 0`
calls: none
called by: [render](38-Anatomy.GovLab-Docs#file-docs-core-plugins-diagram-definition-plugin-ts)

render:63
**entry** · `in 0` · `out 3`
calls: [emitClassDiagram](38-Anatomy.GovLab-Docs#file-docs-core-formatters-diagram-structure-formatter-ts), [buildModel](38-Anatomy.GovLab-Docs#file-docs-core-plugins-diagram-definition-plugin-ts), [sourcesOf](38-Anatomy.GovLab-Docs#file-docs-core-plugins-diagram-definition-plugin-ts)
called by: none

MIN_EDGES:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RELATION_KIND:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

connectedIds:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

kind:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

diagram:57
**isolated** · `in 0` · `out 0`
calls: none
called by: none

appliesTo:58
**isolated** · `in 0` · `out 0`
calls: none
called by: none

graph:64
**isolated** · `in 0` · `out 0`
calls: none
called by: none

keep:68
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 284 steps

### Syntax kinds

identifier 99

property_identifier 60

member_expression 40

type_identifier 20

arguments 19

required_parameter 18

pair 18

call_expression 17

### Once only

program 1

ternary_expression 1

undefined 1

export_statement 1

optional_chain 1

unary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.2c29bd6afaf4d4967c9061a066fa624a452737e421745240e073c9e97514bc0b.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [plugins](#folder-docs-core-plugins)

## diagram.dependency.plugin.ts

- Subject: diagram
- Concern: plugin
- Variant: dependency
- Layer: infrastructure

### Stats

Files 1

Lines of code 98

Blank lines 11

Bytes 4213

Definitions 22

Exported 5

Callable 11

Call edges 10

isolated flow 15

relay flow 3

entry flow 2

leaf flow 2

Findings no anomalies

buildModel:75
**relay** · `in 1` · `out 3`
calls: [dataFlowTitle](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-figure-strings-ts), [modelEdges](38-Anatomy.GovLab-Docs#file-docs-core-plugins-diagram-dependency-plugin-ts), [modelNodes](38-Anatomy.GovLab-Docs#file-docs-core-plugins-diagram-dependency-plugin-ts)
called by: [render](38-Anatomy.GovLab-Docs#file-docs-core-plugins-diagram-dependency-plugin-ts)

modelNodes:49
**relay** · `in 1` · `out 2`
calls: [classForKind](38-Anatomy.GovLab-Docs#file-docs-core-converters-diagram-converter-ts), [shapeForKind](38-Anatomy.GovLab-Docs#file-docs-core-converters-diagram-converter-ts)
called by: [buildModel](38-Anatomy.GovLab-Docs#file-docs-core-plugins-diagram-dependency-plugin-ts)

modelEdges:58
**relay** · `in 1` · `out 2`
calls: [dedupEdges](38-Anatomy.GovLab-Docs#file-docs-core-converters-diagram-converter-ts), [weightForKind](38-Anatomy.GovLab-Docs#file-docs-core-converters-diagram-converter-ts)
called by: [buildModel](38-Anatomy.GovLab-Docs#file-docs-core-plugins-diagram-dependency-plugin-ts)

dataEdges:24
**leaf** · `in 1` · `out 0`
calls: none
called by: [appliesTo](38-Anatomy.GovLab-Docs#file-docs-core-plugins-diagram-dependency-plugin-ts)

sourcesOf:64
**leaf** · `in 1` · `out 0`
calls: none
called by: [render](38-Anatomy.GovLab-Docs#file-docs-core-plugins-diagram-dependency-plugin-ts)

render:93
**entry** · `in 0` · `out 2`
calls: [buildModel](38-Anatomy.GovLab-Docs#file-docs-core-plugins-diagram-dependency-plugin-ts), [sourcesOf](38-Anatomy.GovLab-Docs#file-docs-core-plugins-diagram-dependency-plugin-ts)
called by: none

appliesTo:88
**entry** · `in 0` · `out 1`
calls: [dataEdges](38-Anatomy.GovLab-Docs#file-docs-core-plugins-diagram-dependency-plugin-ts)
called by: none

MIN_DATA_EDGES:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DATA_KINDS:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

edgeKey:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

capEdges:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sorted:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

involvedNodes:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ids:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

node:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

cappedDataNodes:68
**isolated** · `in 0` · `out 0`
calls: none
called by: none

allEdges:69
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ edges, truncated }:70
**isolated** · `in 0` · `out 0`
calls: none
called by: none

nodes:71
**isolated** · `in 0` · `out 0`
calls: none
called by: none

diagram:87
**isolated** · `in 0` · `out 0`
calls: none
called by: none

capped:97
**isolated** · `in 0` · `out 0`
calls: none
called by: none

note:101
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 454 steps

### Syntax kinds

identifier 168

property_identifier 90

member_expression 59

arguments 36

call_expression 33

pair 29

import_specifier 25

type_identifier 24

### Once only

program 1

template_string 1

false 1

true 1

object_pattern 1

export_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.1910cf51dbce910d0ee105ac41726b0ec4e6bc33e5b3b92aac280d82ce73fa20.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [plugins](#folder-docs-core-plugins)

## diagram.invocation.plugin.ts

- Subject: diagram
- Concern: plugin
- Variant: invocation
- Layer: infrastructure

### Stats

Files 1

Lines of code 128

Blank lines 11

Bytes 5096

Definitions 29

Exported 4

Callable 11

Call edges 11

isolated flow 20

entry flow 4

relay flow 3

leaf flow 2

Findings no anomalies

modelEdges:42
**relay** · `in 1` · `out 2`
calls: [dedupEdges](38-Anatomy.GovLab-Docs#file-docs-core-converters-diagram-converter-ts), [weightForKind](38-Anatomy.GovLab-Docs#file-docs-core-converters-diagram-converter-ts)
called by: [buildModel](38-Anatomy.GovLab-Docs#file-docs-core-plugins-diagram-invocation-plugin-ts)

modelNodes:32
**relay** · `in 1` · `out 1`
calls: [moreNodes](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-figure-strings-ts)
called by: [buildModel](38-Anatomy.GovLab-Docs#file-docs-core-plugins-diagram-invocation-plugin-ts)

scopeOf:121
**relay** · `in 1` · `out 1`
calls: [adjacencyOf](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-invocation-analyzer-ts)
called by: [render](38-Anatomy.GovLab-Docs#file-docs-core-plugins-diagram-invocation-plugin-ts)

partSources:62
**leaf** · `in 1` · `out 0`
calls: none
called by: [flowPart](38-Anatomy.GovLab-Docs#file-docs-core-plugins-diagram-invocation-plugin-ts)

renderFlow:104
**leaf** · `in 1` · `out 0`
calls: none
called by: [render](38-Anatomy.GovLab-Docs#file-docs-core-plugins-diagram-invocation-plugin-ts)

graphNodeOf:28
**entry** · `in 0` · `out 2`
calls: [classForKind](38-Anatomy.GovLab-Docs#file-docs-core-converters-diagram-converter-ts), [shapeForKind](38-Anatomy.GovLab-Docs#file-docs-core-converters-diagram-converter-ts)
called by: none

buildModel:50
**entry** · `in 0` · `out 2`
calls: [modelEdges](38-Anatomy.GovLab-Docs#file-docs-core-plugins-diagram-invocation-plugin-ts), [modelNodes](38-Anatomy.GovLab-Docs#file-docs-core-plugins-diagram-invocation-plugin-ts)
called by: none

render:131
**entry** · `in 0` · `out 2`
calls: [renderFlow](38-Anatomy.GovLab-Docs#file-docs-core-plugins-diagram-invocation-plugin-ts), [scopeOf](38-Anatomy.GovLab-Docs#file-docs-core-plugins-diagram-invocation-plugin-ts)
called by: none

flowPart:73
**entry** · `in 0` · `out 1`
calls: [partSources](38-Anatomy.GovLab-Docs#file-docs-core-plugins-diagram-invocation-plugin-ts)
called by: none

MORE_ID:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MIN_FLOW_NODES:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MIN_REACHABLE:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

nodes:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

node:68
**isolated** · `in 0` · `out 0`
calls: none
called by: none

order:74
**isolated** · `in 0` · `out 0`
calls: none
called by: none

kept:78
**isolated** · `in 0` · `out 0`
calls: none
called by: none

caption:79
**isolated** · `in 0` · `out 0`
calls: none
called by: none

model:80
**isolated** · `in 0` · `out 0`
calls: none
called by: none

dedupeSources:92
**isolated** · `in 0` · `out 0`
calls: none
called by: none

seen:93
**isolated** · `in 0` · `out 0`
calls: none
called by: none

out:94
**isolated** · `in 0` · `out 0`
calls: none
called by: none

flowParts:105
**isolated** · `in 0` · `out 0`
calls: none
called by: none

part:106
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sources:112
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parts:113
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[single]: 114

**isolated** · `in 0` · `out 0`
calls: none
called by: none

diagram:125
**isolated** · `in 0` · `out 0`
calls: none
called by: none

appliesTo:126
**isolated** · `in 0` · `out 0`
calls: none
called by: none

graph:135
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 566 steps

### Syntax kinds

identifier 213

property_identifier 123

member_expression 81

arguments 42

pair 40

call_expression 40

import_specifier 28

lexical_declaration 28

### Once only

program 1

optional_chain 1

for_in_statement 1

unary_expression 1

array_pattern 1

lookup_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.da7dbf3d1cadc24c7408c7304722396be6787c006ff5f711fb4443389658c093.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [plugins](#folder-docs-core-plugins)

## diagram.machine.plugin.ts

- Subject: diagram
- Concern: plugin
- Variant: machine
- Layer: infrastructure

### Stats

Files 1

Lines of code 37

Blank lines 2

Bytes 1429

Definitions 6

Exported 5

Callable 2

Call edges 1

isolated flow 5

entry flow 1

Findings no anomalies

render:20
**entry** · `in 0` · `out 1`
calls: [emitStateDiagram](38-Anatomy.GovLab-Docs#file-docs-core-formatters-diagram-machine-formatter-ts)
called by: none

MIN_STATES:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

diagram:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

appliesTo:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

state:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

model:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 119 steps

### Syntax kinds

property_identifier 41

identifier 40

member_expression 23

pair 16

binary_expression 11

import_specifier 7

object 7

null 6

### Once only

program 1

export_statement 1

if_statement 1

spread_element 1

ternary_expression 1

array 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.8c6fefe1c610b90a86fd25f8edfe7c6b6537e2b59f051f56efc17360fe24bcf3.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [plugins](#folder-docs-core-plugins)

## diagram.package.plugin.ts

- Subject: diagram
- Concern: plugin
- Variant: package
- Layer: infrastructure

### Stats

Files 1

Lines of code 19

Blank lines 1

Bytes 799

Definitions 4

Exported 4

Callable 2

Call edges 1

isolated flow 3

entry flow 1

Findings no anomalies

appliesTo:7
**entry** · `in 0` · `out 1`
calls: [depGraphOf](38-Anatomy.GovLab-Docs#file-docs-core-converters-graph-converter-ts)
called by: none

diagram:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

render:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

model:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 61 steps

### Syntax kinds

identifier 20

property_identifier 18

member_expression 10

pair 6

import_specifier 5

string 5

string_fragment 5

import_statement 4

### Once only

program 1

export_statement 1

type_annotation 1

type_identifier 1

if_statement 1

parenthesized_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.d82df5e98b31a616a8af2be08dcd5de3a91d77f7c8e2d3c28c94d32baf4d4c0f.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [plugins](#folder-docs-core-plugins)

## diagram.sequence.plugin.ts

- Subject: diagram
- Concern: plugin
- Variant: sequence
- Layer: infrastructure

### Stats

Files 1

Lines of code 48

Blank lines 2

Bytes 1776

Definitions 7

Exported 5

Callable 2

Call edges 1

isolated flow 6

entry flow 1

Findings no anomalies

render:25
**entry** · `in 0` · `out 1`
calls: [emitSequence](38-Anatomy.GovLab-Docs#file-docs-core-formatters-diagram-sequence-formatter-ts)
called by: none

MIN_PARTICIPANTS:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MIN_MESSAGES:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

diagram:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

appliesTo:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

protocol:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

model:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 130 steps

### Syntax kinds

property_identifier 46

identifier 44

member_expression 24

pair 20

binary_expression 10

import_specifier 7

string 7

string_fragment 7

### Once only

program 1

export_statement 1

if_statement 1

true 1

spread_element 1

ternary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.0ef965b83a2e21bba4657fff5d46168314f166d222a7bbcdad2ed271075850dd.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [plugins](#folder-docs-core-plugins)

## diagram.shell.plugin.ts

- Subject: diagram
- Concern: plugin
- Variant: shell
- Layer: infrastructure

### Stats

Files 1

Lines of code 61

Blank lines 4

Bytes 2246

Definitions 8

Exported 5

Callable 3

Call edges 1

isolated flow 7

entry flow 1

Findings no anomalies

render:41
**entry** · `in 0` · `out 1`
calls: [lifecycleTitle](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-figure-strings-ts)
called by: none

CLASS_BY_SCRIPT_KIND:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SHAPE_BY_SCRIPT_KIND:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lifecycleNode:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

diagram:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

appliesTo:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

graph:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

edges:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 165 steps

### Syntax kinds

identifier 52

property_identifier 47

member_expression 26

string 25

string_fragment 25

pair 19

import_specifier 13

type_identifier 12

### Once only

program 1

function_expression 1

export_statement 1

unary_expression 1

array_type 1

arrow_function 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.05a24c2662937ff7361bc7822b93ef22668dc32610437965eb0839dd8c0344fa.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [plugins](#folder-docs-core-plugins)

## diagram.structure.plugin.ts

- Subject: diagram
- Concern: plugin
- Variant: structure
- Layer: infrastructure

### Stats

Files 1

Lines of code 60

Blank lines 4

Bytes 2581

Definitions 15

Exported 8

Callable 4

Call edges 2

isolated flow 12

entry flow 2

leaf flow 1

Findings no anomalies

isStructEdge:17
**leaf** · `in 1` · `out 0`
calls: none
called by: [structRelations](38-Anatomy.GovLab-Docs#file-docs-core-plugins-diagram-structure-plugin-ts)

structRelations:21
**entry** · `in 0` · `out 1`
calls: [isStructEdge](38-Anatomy.GovLab-Docs#file-docs-core-plugins-diagram-structure-plugin-ts)
called by: none

render:43
**entry** · `in 0` · `out 1`
calls: [emitClassDiagram](38-Anatomy.GovLab-Docs#file-docs-core-formatters-diagram-structure-formatter-ts)
called by: none

STRUCT_KINDS:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

STRUCT_EDGE_KINDS:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MIN_STRUCT_NODES:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

byKey:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

key:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

diagram:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

appliesTo:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

graph:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

structNodes:48
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ids:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

classes:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

model:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 257 steps

### Syntax kinds

identifier 91

property_identifier 60

member_expression 40

arguments 22

call_expression 18

pair 18

string_fragment 17

string 16

### Once only

program 1

readonly_type 1

for_in_statement 1

template_string 1

unary_expression 1

expression_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.c95b7967f54aefc54d8327a48db021b30205cbc0d958498c8ab26279dad44526.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [plugins](#folder-docs-core-plugins)

## manifest.agent.plugin.ts

- Subject: manifest
- Concern: plugin
- Variant: agent
- Layer: infrastructure

### Stats

Files 1

Lines of code 9

Blank lines 1

Bytes 352

Definitions 3

Exported 3

Callable 1

Call edges 1

isolated flow 2

entry flow 1

Findings no anomalies

contribute:5
**entry** · `in 0` · `out 1`
calls: [isPlainRecord](38-Anatomy.GovLab-Docs#file-docs-core-predicates-record-predicate-ts)
called by: none

plugin:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ docs }:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 28 steps

### Syntax kinds

identifier 11

string 5

string_fragment 5

import_statement 2

import_clause 2

named_imports 2

import_specifier 2

lexical_declaration 2

### Once only

program 1

export_statement 1

type_annotation 1

type_identifier 1

object 1

method_definition 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.f4e4e37c47f375517de6db3d4a18247fa4317425b067468cab2a18998bd1c738.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [plugins](#folder-docs-core-plugins)

## manifest.catalog.plugin.ts

- Subject: manifest
- Concern: plugin
- Variant: catalog
- Layer: infrastructure

### Stats

Files 1

Lines of code 39

Blank lines 4

Bytes 1966

Definitions 5

Exported 2

Callable 4

Call edges 7

relay flow 2

entry flow 1

isolated flow 1

leaf flow 1

Findings no anomalies

mapRelationship:11
**relay** · `in 3` · `out 2`
calls: [shortName](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-catalog-plugin-ts), [isPlainRecord](38-Anatomy.GovLab-Docs#file-docs-core-predicates-record-predicate-ts)
called by: [assignCatalogFields](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-catalog-plugin-ts), [assignCatalogFields](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-catalog-plugin-ts), [assignCatalogFields](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-catalog-plugin-ts)

assignCatalogFields:20
**relay** · `in 1` · `out 4`
calls: [mapRelationship](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-catalog-plugin-ts), [mapRelationship](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-catalog-plugin-ts), [mapRelationship](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-catalog-plugin-ts), [arrayField](38-Anatomy.GovLab-Docs#file-docs-core-selectors-record-selector-ts)
called by: [contribute](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-catalog-plugin-ts)

shortName:7
**leaf** · `in 1` · `out 0`
calls: none
called by: [mapRelationship](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-catalog-plugin-ts)

contribute:37
**entry** · `in 0` · `out 1`
calls: [assignCatalogFields](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-catalog-plugin-ts)
called by: none

plugin:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 164 steps

### Syntax kinds

identifier 76

string 30

string_fragment 29

call_expression 16

property_identifier 16

arguments 16

subscript_expression 16

member_expression 12

### Once only

program 1

arrow_function 1

export_statement 1

method_definition 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.2b441960317e7896ef2922eb38efda8353b46a79ff65c23ba91eb042b042096f.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [plugins](#folder-docs-core-plugins)

## manifest.document.plugin.ts

- Subject: manifest
- Concern: plugin
- Variant: document
- Layer: infrastructure

### Stats

Files 1

Lines of code 121

Blank lines 9

Bytes 4930

Definitions 23

Exported 5

Callable 9

Call edges 26

isolated flow 15

relay flow 7

entry flow 1

Findings no anomalies

entryErrors:81
**relay** · `in 1` · `out 9`
calls: [documentName](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-manifest-strings-ts), [documentObject](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-manifest-strings-ts), [documentSummary](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-manifest-strings-ts), [bodyErrors](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-document-plugin-ts), [optionalErrors](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-document-plugin-ts), [typeErrors](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-document-plugin-ts), [isKebab](38-Anatomy.GovLab-Docs#file-docs-core-predicates-character-predicate-ts), [isNonEmptyString](38-Anatomy.GovLab-Docs#file-docs-core-predicates-readme-predicate-ts), [isPlainRecord](38-Anatomy.GovLab-Docs#file-docs-core-predicates-record-predicate-ts)
called by: [validate](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-document-plugin-ts)

sectionErrors:58
**relay** · `in 1` · `out 4`
calls: [sectionContent](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-manifest-strings-ts), [sectionHeading](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-manifest-strings-ts), [isNonEmptyString](38-Anatomy.GovLab-Docs#file-docs-core-predicates-readme-predicate-ts), [isRenderable](38-Anatomy.GovLab-Docs#file-docs-core-predicates-readme-predicate-ts)
called by: [bodyErrors](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-document-plugin-ts)

optionalErrors:74
**relay** · `in 1` · `out 4`
calls: [documentLead](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-manifest-strings-ts), [documentTitle](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-manifest-strings-ts), [isNonEmptyString](38-Anatomy.GovLab-Docs#file-docs-core-predicates-readme-predicate-ts), [isRenderable](38-Anatomy.GovLab-Docs#file-docs-core-predicates-readme-predicate-ts)
called by: [entryErrors](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-document-plugin-ts)

typeErrors:46
**relay** · `in 1` · `out 3`
calls: [documentConcern](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-manifest-strings-ts), [documentType](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-manifest-strings-ts), [memberErrors](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-document-plugin-ts)
called by: [entryErrors](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-document-plugin-ts)

bodyErrors:66
**relay** · `in 1` · `out 2`
calls: [documentBody](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-manifest-strings-ts), [sectionErrors](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-document-plugin-ts)
called by: [entryErrors](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-document-plugin-ts)

memberErrors:38
**relay** · `in 1` · `out 1`
calls: [documentMember](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-manifest-strings-ts)
called by: [typeErrors](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-document-plugin-ts)

duplicateErrors:94
**relay** · `in 1` · `out 1`
calls: [duplicateDocument](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-manifest-strings-ts)
called by: [validate](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-document-plugin-ts)

validate:116
**entry** · `in 0` · `out 2`
calls: [duplicateErrors](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-document-plugin-ts), [entryErrors](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-document-plugin-ts)
called by: none

SECTION:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

KNOWN_SEPARATOR:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REGISTRIES:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MEMBERS:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ member }:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ type, concern }:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

form:48
**isolated** · `in 0` · `out 0`
calls: none
called by: none

record:59
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ body }:67
**isolated** · `in 0` · `out 0`
calls: none
called by: none

name:95
**isolated** · `in 0` · `out 0`
calls: none
called by: none

first:99
**isolated** · `in 0` · `out 0`
calls: none
called by: none

plugin:103
**isolated** · `in 0` · `out 0`
calls: none
called by: none

contribute:104
**isolated** · `in 0` · `out 0`
calls: none
called by: none

names:106
**isolated** · `in 0` · `out 0`
calls: none
called by: none

documents:117
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 454 steps

### Syntax kinds

identifier 220

call_expression 46

arguments 46

string_fragment 36

string 34

array 31

property_identifier 29

import_specifier 27

### Once only

program 1

readonly_type 1

export_statement 1

expression_statement 1

assignment_expression 1

template_string 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.39f65ff94b4a4ea34b93ad76f42f49da1d5e22d289f426e55b9ff39ce73de803.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [plugins](#folder-docs-core-plugins)

## manifest.domain.plugin.ts

- Subject: manifest
- Concern: plugin
- Variant: domain
- Layer: infrastructure

### Stats

Files 1

Lines of code 55

Blank lines 5

Bytes 2092

Definitions 11

Exported 4

Callable 5

Call edges 10

isolated flow 7

entry flow 2

relay flow 2

Findings no anomalies

entryErrors:15
**relay** · `in 1` · `out 6`
calls: [domainObject](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-manifest-strings-ts), [unknownDomainMeta](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-manifest-strings-ts), [unknownDomainSub](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-manifest-strings-ts), [isPlainRecord](38-Anatomy.GovLab-Docs#file-docs-core-predicates-record-predicate-ts), [isDomainMeta](38-Anatomy.GovLab-Docs#file-docs-core-predicates-taxonomy-domain-predicate-ts), [isDomainSub](38-Anatomy.GovLab-Docs#file-docs-core-predicates-taxonomy-domain-predicate-ts)
called by: [validate](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-domain-plugin-ts)

duplicateErrors:30
**relay** · `in 1` · `out 1`
calls: [duplicateDomain](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-manifest-strings-ts)
called by: [validate](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-domain-plugin-ts)

validate:49
**entry** · `in 0` · `out 2`
calls: [duplicateErrors](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-domain-plugin-ts), [entryErrors](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-domain-plugin-ts)
called by: none

domainKey:26
**entry** · `in 0` · `out 1`
calls: [isPlainRecord](38-Anatomy.GovLab-Docs#file-docs-core-predicates-record-predicate-ts)
called by: none

SECTION:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

KEY_SEPARATOR:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ meta, sub }:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

keys:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

plugin:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

contribute:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

domains:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 205 steps

### Syntax kinds

identifier 94

call_expression 23

arguments 23

property_identifier 19

string_fragment 13

required_parameter 12

member_expression 12

string 11

### Once only

program 1

object_pattern 1

union_type 1

literal_type 1

readonly_type 1

export_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.7599420aa90e69d73d758b684011f105b0f8e12f1d4115c652bee706ca42028f.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [plugins](#folder-docs-core-plugins)

## manifest.governance.plugin.ts

- Subject: manifest
- Concern: plugin
- Variant: governance
- Layer: infrastructure

### Stats

Files 1

Lines of code 31

Blank lines 2

Bytes 1389

Definitions 7

Exported 5

Callable 2

Call edges 5

isolated flow 5

entry flow 2

Findings no anomalies

validate:19
**entry** · `in 0` · `out 4`
calls: [selfGovernedField](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-manifest-strings-ts), [selfGovernedShape](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-manifest-strings-ts), [isNonEmptyString](38-Anatomy.GovLab-Docs#file-docs-core-predicates-readme-predicate-ts), [isPlainRecord](38-Anatomy.GovLab-Docs#file-docs-core-predicates-record-predicate-ts)
called by: none

contribute:11
**entry** · `in 0` · `out 1`
calls: [isPlainRecord](38-Anatomy.GovLab-Docs#file-docs-core-predicates-record-predicate-ts)
called by: none

REQUIRED_FIELDS:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

OPTIONAL_FIELDS:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

plugin:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

declared:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

optional:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 97 steps

### Syntax kinds

identifier 42

string 10

string_fragment 10

property_identifier 9

call_expression 9

arguments 9

import_specifier 6

array 6

### Once only

program 1

export_statement 1

type_identifier 1

expression_statement 1

assignment_expression 1

true 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.6edabe62403f293d6c4a8b4b713193b387aa1c5e27ee2795ddc3d6dfe98f07c4.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [plugins](#folder-docs-core-plugins)

## manifest.grammar.plugin.ts

- Subject: manifest
- Concern: plugin
- Variant: grammar
- Layer: infrastructure

### Stats

Files 1

Lines of code 47

Blank lines 4

Bytes 1891

Definitions 12

Exported 6

Callable 4

Call edges 3

isolated flow 10

entry flow 1

relay flow 1

Findings no anomalies

contractErrors:16
**relay** · `in 1` · `out 1`
calls: [isNonEmptyStringArray](38-Anatomy.GovLab-Docs#file-docs-core-selectors-record-selector-ts)
called by: [validate](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-grammar-plugin-ts)

validate:37
**entry** · `in 0` · `out 2`
calls: [contractErrors](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-grammar-plugin-ts), [isPlainRecord](38-Anatomy.GovLab-Docs#file-docs-core-predicates-record-predicate-ts)
called by: none

SECTION:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CONTRACTS_KEY:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

known:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

contractIds:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ids:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

plugin:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

contribute:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

contracts:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

grammar:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

unknownKeys:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 167 steps

### Syntax kinds

identifier 68

property_identifier 19

arguments 16

call_expression 15

member_expression 13

lexical_declaration 10

variable_declarator 10

import_specifier 9

### Once only

program 1

object_type 1

property_signature 1

augmented_assignment_expression 1

new_expression 1

array_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.cd8a131003a770e8d557a33dd1acca107053b1fdf6a20f2370b5ca2e3fff2c9c.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [plugins](#folder-docs-core-plugins)

## manifest.metric.plugin.ts

- Subject: manifest
- Concern: plugin
- Variant: metric
- Layer: infrastructure

### Stats

Files 1

Lines of code 13

Blank lines 2

Bytes 477

Definitions 4

Exported 3

Callable 1

Call edges 0

isolated flow 4

Findings no anomalies

SECTION:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

plugin:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

validate:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

value:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 31 steps

### Syntax kinds

identifier 12

string 5

string_fragment 5

property_identifier 5

lexical_declaration 3

variable_declarator 3

pair 3

array 3

### Once only

program 1

export_statement 1

type_annotation 1

type_identifier 1

method_definition 1

formal_parameters 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.4233f929f5dd6d2585d4910e4def2791c118a00466b1ae9ce26e7867dfa74122.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [plugins](#folder-docs-core-plugins)

## manifest.package.plugin.ts

- Subject: manifest
- Concern: plugin
- Variant: package
- Layer: infrastructure

### Stats

Files 1

Lines of code 21

Blank lines 2

Bytes 823

Definitions 6

Exported 4

Callable 2

Call edges 1

isolated flow 5

entry flow 1

Findings no anomalies

validate:15
**entry** · `in 0` · `out 1`
calls: [deliverMode](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-manifest-strings-ts)
called by: none

SECTION:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MODE_SEPARATOR:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

plugin:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

contribute:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

deliverAs:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 60 steps

### Syntax kinds

identifier 26

string 7

string_fragment 7

property_identifier 7

binary_expression 5

import_specifier 4

lexical_declaration 4

variable_declarator 4

### Once only

program 1

export_statement 1

type_annotation 1

type_identifier 1

expression_statement 1

assignment_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.350b8c69553e7e10895112e45391dfbe836d42306cc58d883c02c68cb4f9990b.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [plugins](#folder-docs-core-plugins)

## manifest.principle.plugin.ts

- Subject: manifest
- Concern: plugin
- Variant: principle
- Layer: infrastructure

### Stats

Files 1

Lines of code 47

Blank lines 4

Bytes 1928

Definitions 12

Exported 6

Callable 4

Call edges 3

isolated flow 10

entry flow 1

relay flow 1

Findings no anomalies

principleErrors:16
**relay** · `in 1` · `out 1`
calls: [isNonEmptyStringArray](38-Anatomy.GovLab-Docs#file-docs-core-selectors-record-selector-ts)
called by: [validate](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-principle-plugin-ts)

validate:37
**entry** · `in 0` · `out 2`
calls: [principleErrors](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-principle-plugin-ts), [isPlainRecord](38-Anatomy.GovLab-Docs#file-docs-core-predicates-record-predicate-ts)
called by: none

SECTION:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PRINCIPLES_KEY:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

known:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ontologyIds:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ids:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

plugin:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

contribute:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

principles:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

governance:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

unknownKeys:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 167 steps

### Syntax kinds

identifier 68

property_identifier 19

arguments 16

call_expression 15

member_expression 13

lexical_declaration 10

variable_declarator 10

import_specifier 9

### Once only

program 1

object_type 1

property_signature 1

augmented_assignment_expression 1

new_expression 1

array_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.650c77896f161e3c75104b67731e9718fa20a6a0752d83d01f1f32fc2c1a9994.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [plugins](#folder-docs-core-plugins)

## manifest.quality.plugin.ts

- Subject: manifest
- Concern: plugin
- Variant: quality
- Layer: infrastructure

### Stats

Files 1

Lines of code 36

Blank lines 3

Bytes 1554

Definitions 10

Exported 6

Callable 3

Call edges 2

isolated flow 8

entry flow 2

Findings no anomalies

conceptIds:11
**entry** · `in 0` · `out 1`
calls: [loadConceptIds](38-Anatomy.GovLab-Docs#file-docs-core-loaders-quality-loader-ts)
called by: none

validate:27
**entry** · `in 0` · `out 1`
calls: [isNonEmptyStringArray](38-Anatomy.GovLab-Docs#file-docs-core-selectors-record-selector-ts)
called by: none

SECTION:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

deriveGovernedBy:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

known:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

plugin:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

contribute:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

declared:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

governedBy:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ids:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 128 steps

### Syntax kinds

identifier 52

property_identifier 15

call_expression 11

arguments 11

string 9

string_fragment 9

lexical_declaration 9

variable_declarator 9

### Once only

program 1

object_type 1

property_signature 1

function_expression 1

augmented_assignment_expression 1

export_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.1c4f1d44fcab79aa8e31cf06f26ed0784df86e55c0b78a86d54ebef493043452.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [plugins](#folder-docs-core-plugins)

## manifest.readme.plugin.ts

- Subject: manifest
- Concern: plugin
- Variant: readme
- Layer: infrastructure

### Stats

Files 1

Lines of code 84

Blank lines 10

Bytes 3021

Definitions 14

Exported 5

Callable 7

Call edges 13

isolated flow 7

entry flow 4

relay flow 2

leaf flow 1

Findings no anomalies

extraError:66
**relay** · `in 1` · `out 3`
calls: [customDocsField](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-manifest-strings-ts), [isKnownField](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-readme-plugin-ts), [isRenderable](38-Anatomy.GovLab-Docs#file-docs-core-predicates-readme-predicate-ts)
called by: [validate](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-readme-plugin-ts)

coreErrors:57
**relay** · `in 1` · `out 2`
calls: [missingDocsField](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-manifest-strings-ts), [check](38-Anatomy.GovLab-Docs#file-docs-core-validators-diagram-validator-ts)
called by: [validate](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-readme-plugin-ts)

isKnownField:50
**leaf** · `in 1` · `out 0`
calls: none
called by: [extraError](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-readme-plugin-ts)

isApiNotes:16
**entry** · `in 0` · `out 3`
calls: [isNonEmptyString](38-Anatomy.GovLab-Docs#file-docs-core-predicates-readme-predicate-ts), [isNonEmptyString](38-Anatomy.GovLab-Docs#file-docs-core-predicates-readme-predicate-ts), [isPlainRecord](38-Anatomy.GovLab-Docs#file-docs-core-predicates-record-predicate-ts)
called by: none

validate:82
**entry** · `in 0` · `out 3`
calls: [coreErrors](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-readme-plugin-ts), [extraError](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-readme-plugin-ts), [isPlainRecord](38-Anatomy.GovLab-Docs#file-docs-core-predicates-record-predicate-ts)
called by: none

isInstall:24
**entry** · `in 0` · `out 1`
calls: [isRenderable](38-Anatomy.GovLab-Docs#file-docs-core-predicates-readme-predicate-ts)
called by: none

contribute:74
**entry** · `in 0` · `out 1`
calls: [isPlainRecord](38-Anatomy.GovLab-Docs#file-docs-core-predicates-record-predicate-ts)
called by: none

FieldCheck:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SECTION:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CORE:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

OPTIONAL:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

plugin:73
**isolated** · `in 0` · `out 0`
calls: none
called by: none

docs:83
**isolated** · `in 0` · `out 0`
calls: none
called by: none

extras:90
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 263 steps

### Syntax kinds

identifier 125

arguments 26

array 25

call_expression 24

string 21

string_fragment 21

required_parameter 16

property_identifier 16

### Once only

program 1

type_alias_declaration 1

function_type 1

number 1

type_predicate_annotation 1

type_predicate 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.4ac4e6dad899ddb9ce795ea9696221912348549987a54ed350bc11e9a34771d4.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [plugins](#folder-docs-core-plugins)

## manifest.scope.plugin.ts

- Subject: manifest
- Concern: plugin
- Variant: scope
- Layer: infrastructure

### Stats

Files 1

Lines of code 14

Blank lines 2

Bytes 513

Definitions 6

Exported 3

Callable 2

Call edges 0

isolated flow 6

Findings no anomalies

SECTION:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HIDDEN_FLAG:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PRIVATE_FLAG:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

plugin:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

contribute:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

filter:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 44 steps

### Syntax kinds

identifier 19

string 6

string_fragment 6

lexical_declaration 4

variable_declarator 4

property_identifier 3

required_parameter 3

subscript_expression 3

### Once only

program 1

export_statement 1

type_annotation 1

type_identifier 1

object 1

expression_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.089586e72a192b835ae875158bb867f825618370865213e0c2b214dbd0262f9e.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [plugins](#folder-docs-core-plugins)

## manifest.surface.plugin.ts

- Subject: manifest
- Concern: plugin
- Variant: surface
- Layer: infrastructure

### Stats

Files 1

Lines of code 43

Blank lines 5

Bytes 1568

Definitions 11

Exported 6

Callable 5

Call edges 3

isolated flow 7

entry flow 2

leaf flow 1

relay flow 1

Findings no anomalies

coversErrors:23
**relay** · `in 1` · `out 1`
calls: [isNonEmptyStringArray](38-Anatomy.GovLab-Docs#file-docs-core-selectors-record-selector-ts)
called by: [validate](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-surface-plugin-ts)

surfaceIds:9
**leaf** · `in 1` · `out 0`
calls: none
called by: [coverageGap](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-surface-plugin-ts)

coverageGap:18
**entry** · `in 0` · `out 1`
calls: [surfaceIds](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-surface-plugin-ts)
called by: none

validate:44
**entry** · `in 0` · `out 1`
calls: [coversErrors](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-surface-plugin-ts)
called by: none

SECTION:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

known:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

declared:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ids:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

plugin:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

contribute:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

covers:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 161 steps

### Syntax kinds

identifier 62

property_identifier 21

arguments 18

call_expression 16

member_expression 15

required_parameter 10

lexical_declaration 9

variable_declarator 9

### Once only

program 1

object_type 1

property_signature 1

augmented_assignment_expression 1

spread_element 1

undefined 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.113c4d0206b6d1241ada3ebd4aba455e71209bd7e238141af8a03ac01a6dee0a.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [plugins](#folder-docs-core-plugins)

## syntax.branch.plugin.ts

- Subject: syntax
- Concern: plugin
- Variant: branch
- Layer: infrastructure

### Stats

Files 1

Lines of code 26

Blank lines 2

Bytes 858

Definitions 5

Exported 4

Callable 2

Call edges 0

isolated flow 5

Findings no anomalies

decisionLabel:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

recognizer:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

classify:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

kind:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

id:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 80 steps

### Syntax kinds

identifier 27

property_identifier 19

pair 12

string 10

string_fragment 10

call_expression 6

member_expression 6

arguments 6

### Once only

program 1

named_imports 1

import_specifier 1

function_expression 1

nested_type_identifier 1

union_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.a89e6f026e3d0220816ceff9d8cc9f1a97daa72c3cb9a41d57423197ba75ce54.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [plugins](#folder-docs-core-plugins)

## syntax.event.plugin.ts

- Subject: syntax
- Concern: plugin
- Variant: event
- Layer: infrastructure

### Stats

Files 1

Lines of code 47

Blank lines 6

Bytes 1993

Definitions 13

Exported 5

Callable 5

Call edges 3

isolated flow 9

entry flow 2

leaf flow 2

Findings no anomalies

ownerName:9
**leaf** · `in 1` · `out 0`
calls: none
called by: [calleeParts](38-Anatomy.GovLab-Docs#file-docs-core-plugins-syntax-event-plugin-ts)

isHookCall:23
**leaf** · `in 1` · `out 0`
calls: none
called by: [classify](38-Anatomy.GovLab-Docs#file-docs-core-plugins-syntax-event-plugin-ts)

classify:36
**entry** · `in 0` · `out 2`
calls: [hookLabel](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-graph-strings-ts), [isHookCall](38-Anatomy.GovLab-Docs#file-docs-core-plugins-syntax-event-plugin-ts)
called by: none

calleeParts:16
**entry** · `in 0` · `out 1`
calls: [ownerName](38-Anatomy.GovLab-Docs#file-docs-core-plugins-syntax-event-plugin-ts)
called by: none

LISTENER_METHOD:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SUBSCRIBE_METHODS:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EVENT_OWNERS:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

eventName:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[first]: 31

**isolated** · `in 0` · `out 0`
calls: none
called by: none

recognizer:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parts:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

event:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

id:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 205 steps

### Syntax kinds

identifier 75

property_identifier 43

member_expression 27

arguments 17

call_expression 16

string 15

pair 15

string_fragment 14

### Once only

program 1

generic_type 1

type_arguments 1

new_expression 1

readonly_type 1

array_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.63b6a12436d2b85631bf7fbcd7a86b6ab05ee52482dac9549419ecbdc8b11cdc.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [plugins](#folder-docs-core-plugins)

## syntax.failure.plugin.ts

- Subject: syntax
- Concern: plugin
- Variant: failure
- Layer: infrastructure

### Stats

Files 1

Lines of code 26

Blank lines 2

Bytes 1001

Definitions 6

Exported 5

Callable 1

Call edges 0

isolated flow 6

Findings no anomalies

SINK_SUFFIX:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

recognizer:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

classify:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

gateId:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sinkId:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

source:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 79 steps

### Syntax kinds

identifier 27

property_identifier 27

pair 19

string 12

string_fragment 12

object 7

member_expression 7

lexical_declaration 5

### Once only

program 1

export_statement 1

type_annotation 1

type_identifier 1

method_definition 1

formal_parameters 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.a197a9c45b2f895dce780f4c4335f436c6386560600ee53cf6a25496f7e1cb42.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [plugins](#folder-docs-core-plugins)

## syntax.field.plugin.ts

- Subject: syntax
- Concern: plugin
- Variant: field
- Layer: infrastructure

### Stats

Files 1

Lines of code 20

Blank lines 1

Bytes 814

Definitions 3

Exported 3

Callable 1

Call edges 0

isolated flow 3

Findings no anomalies

recognizer:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

classify:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

id:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 70 steps

### Syntax kinds

property_identifier 28

identifier 21

member_expression 14

pair 13

string 8

string_fragment 8

object 5

call_expression 4

### Once only

program 1

export_statement 1

type_annotation 1

type_identifier 1

method_definition 1

formal_parameters 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.7b2c5a32880ba180c390f8f3c7283401a21d89577452d1e5a5df800b22b5d3fc.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [plugins](#folder-docs-core-plugins)

## syntax.registrar.plugin.ts

- Subject: syntax
- Concern: plugin
- Variant: registrar
- Layer: infrastructure

### Stats

Files 1

Lines of code 28

Blank lines 4

Bytes 1210

Definitions 11

Exported 4

Callable 3

Call edges 1

isolated flow 9

entry flow 1

leaf flow 1

Findings no anomalies

isDefineName:9
**leaf** · `in 1` · `out 0`
calls: none
called by: [labelOf](38-Anatomy.GovLab-Docs#file-docs-core-plugins-syntax-registrar-plugin-ts)

labelOf:13
**entry** · `in 0` · `out 1`
calls: [isDefineName](38-Anatomy.GovLab-Docs#file-docs-core-plugins-syntax-registrar-plugin-ts)
called by: none

DEFINE:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SET_METHOD:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SET_SUFFIX:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DEFAULT_SET_LABEL:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

callee:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

recognizer:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

classify:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

registered:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

id:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 127 steps

### Syntax kinds

identifier 48

property_identifier 27

member_expression 17

lexical_declaration 10

variable_declarator 10

string 9

string_fragment 9

call_expression 9

### Once only

program 1

named_imports 1

import_specifier 1

nested_type_identifier 1

union_type 1

literal_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.c0f6a3dcf81f5ff874a2cc3bcee73fad8666a4c8a499fb494e5115089e601aa1.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [plugins](#folder-docs-core-plugins)

## syntax.release.plugin.ts

- Subject: syntax
- Concern: plugin
- Variant: release
- Layer: infrastructure

### Stats

Files 1

Lines of code 28

Blank lines 3

Bytes 1280

Definitions 10

Exported 6

Callable 2

Call edges 1

isolated flow 8

entry flow 1

leaf flow 1

Findings no anomalies

isTeardownMethod:7
**leaf** · `in 1` · `out 0`
calls: none
called by: [classify](38-Anatomy.GovLab-Docs#file-docs-core-plugins-syntax-release-plugin-ts)

classify:13
**entry** · `in 0` · `out 1`
calls: [isTeardownMethod](38-Anatomy.GovLab-Docs#file-docs-core-plugins-syntax-release-plugin-ts)
called by: none

TEARDOWN_NAMES:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TEARDOWN_PREFIXES:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lower:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

recognizer:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

method:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

target:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

owner:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

id:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 122 steps

### Syntax kinds

identifier 43

property_identifier 31

member_expression 17

string 14

string_fragment 14

pair 13

arguments 11

call_expression 10

### Once only

program 1

named_imports 1

import_specifier 1

generic_type 1

type_arguments 1

new_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.e082a251f3a089b1b8c9a62eb7e293deb080404dbee09df41e810b952178c856.generated.txt)

[root](#folder-docs) [core](#folder-docs-core)

## predicates

A **concern** on the **infrastructure** layer holding **9** files, **151** lines of code, **40** definitions and **9** call edges.

### Stats

Files 9

Lines of code 151

Blank lines 30

Bytes 6756

Definitions 40

Exported 26

Callable 28

Call edges 9

leaf flow 19

isolated flow 14

relay flow 5

entry flow 2

Findings no anomalies

the folder's walk 644 steps

### Files

[character.predicate.ts](#file-docs-core-predicates-character-predicate-ts)

- Subject: character
- Concern: predicate
- Layer: infrastructure
- 28 lines of code
- 8 definitions
- 1 call edges

[code.typescript.predicate.ts](#file-docs-core-predicates-code-typescript-predicate-ts)

- Subject: code
- Concern: predicate
- Variant: typescript
- Layer: infrastructure
- 22 lines of code
- 5 definitions
- 0 call edges

[document.predicate.ts](#file-docs-core-predicates-document-predicate-ts)

- Subject: document
- Concern: predicate
- Layer: infrastructure
- 37 lines of code
- 9 definitions
- 1 call edges

[program.predicate.ts](#file-docs-core-predicates-program-predicate-ts)

- Subject: program
- Concern: predicate
- Layer: infrastructure
- 4 lines of code
- 1 definitions
- 0 call edges

[readme.predicate.ts](#file-docs-core-predicates-readme-predicate-ts)

- Subject: readme
- Concern: predicate
- Layer: infrastructure
- 17 lines of code
- 5 definitions
- 4 call edges

[record.predicate.ts](#file-docs-core-predicates-record-predicate-ts)

- Subject: record
- Concern: predicate
- Layer: infrastructure
- 17 lines of code
- 4 definitions
- 2 call edges

[reference.predicate.ts](#file-docs-core-predicates-reference-predicate-ts)

- Subject: reference
- Concern: predicate
- Layer: infrastructure
- 12 lines of code
- 5 definitions
- 0 call edges

[source.predicate.ts](#file-docs-core-predicates-source-predicate-ts)

- Subject: source
- Concern: predicate
- Layer: infrastructure
- 4 lines of code
- 1 definitions
- 0 call edges

[taxonomy.domain.predicate.ts](#file-docs-core-predicates-taxonomy-domain-predicate-ts)

- Subject: taxonomy
- Concern: predicate
- Variant: domain
- Layer: infrastructure
- 10 lines of code
- 2 definitions
- 1 call edges

[root](#folder-docs) [core](#folder-docs-core) [predicates](#folder-docs-core-predicates)

## character.predicate.ts

- Subject: character
- Concern: predicate
- Layer: infrastructure

### Stats

Files 1

Lines of code 28

Blank lines 5

Bytes 1015

Definitions 8

Exported 3

Callable 4

Call edges 1

isolated flow 4

leaf flow 3

relay flow 1

Findings no anomalies

isAsciiAlnum:8
**leaf** · `in 4` · `out 0`
calls: none
called by: [isStandalone](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-vocabulary-analyzer-ts), [isStandalone](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-vocabulary-analyzer-ts), [alnumOnly](38-Anatomy.GovLab-Docs#file-docs-core-normalizers-diagram-normalizer-ts), [idSanitize](38-Anatomy.GovLab-Docs#file-docs-core-normalizers-diagram-normalizer-ts)

isKebab:20
**relay** · `in 1` · `out 1`
calls: [isKebabChar](38-Anatomy.GovLab-Docs#file-docs-core-predicates-character-predicate-ts)
called by: [entryErrors](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-document-plugin-ts)

isAsciiLower:12
**leaf** · `in 1` · `out 0`
calls: none
called by: [isKebabChar](38-Anatomy.GovLab-Docs#file-docs-core-validators-metadata-validator-ts)

isKebabChar:16
**leaf** · `in 1` · `out 0`
calls: none
called by: [isKebab](38-Anatomy.GovLab-Docs#file-docs-core-predicates-character-predicate-ts)

LOWER_SET:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HYPHEN:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DOUBLE_HYPHEN:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

KEBAB_CHARS:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 103 steps

### Syntax kinds

identifier 46

type_annotation 10

predefined_type 10

arguments 10

lexical_declaration 8

variable_declarator 8

statement_block 8

call_expression 8

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

array 1

number 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.4f46685ef734c20d759f7252395a9bc671b42416e82a2fe2da15206fe61f2ea6.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [predicates](#folder-docs-core-predicates)

## code.typescript.predicate.ts

- Subject: code
- Concern: predicate
- Variant: typescript
- Layer: infrastructure

### Stats

Files 1

Lines of code 22

Blank lines 4

Bytes 856

Definitions 5

Exported 4

Callable 3

Call edges 0

isolated flow 3

leaf flow 2

Findings no anomalies

isFunctionLike:5
**leaf** · `in 3` · `out 0`
calls: none
called by: [visit](38-Anatomy.GovLab-Docs#file-docs-core-factories-graph-typescript-factory-ts), [functionOf](38-Anatomy.GovLab-Docs#file-docs-core-selectors-code-typescript-selector-ts), [visit](38-Anatomy.GovLab-Docs#file-docs-core-selectors-surface-selector-ts)

inPackage:24
**leaf** · `in 3` · `out 0`
calls: none
called by: [#newClassIn](38-Anatomy.GovLab-Docs#file-docs-core-factories-graph-typescript-factory-ts), [#classifyCall](38-Anatomy.GovLab-Docs#file-docs-core-visitors-code-typescript-visitor-ts), [#classifyNew](38-Anatomy.GovLab-Docs#file-docs-core-visitors-code-typescript-visitor-ts)

CREATE:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

isFactoryName:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

char:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 96 steps

### Syntax kinds

identifier 38

member_expression 14

property_identifier 14

call_expression 10

arguments 10

binary_expression 8

string 6

type_annotation 6

### Once only

program 1

import_statement 1

import_clause 1

type_predicate_annotation 1

type_predicate 1

if_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.171d799c3ee5fa93923489bb79a2b3664c7577c3dcaa0ce721bc32f9e01a0520.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [predicates](#folder-docs-core-predicates)

## document.predicate.ts

- Subject: document
- Concern: predicate
- Layer: infrastructure

### Stats

Files 1

Lines of code 37

Blank lines 6

Bytes 1619

Definitions 9

Exported 5

Callable 6

Call edges 1

isolated flow 4

leaf flow 4

relay flow 1

Findings no anomalies

isGeneratedDoc:40
**relay** · `in 2` · `out 1`
calls: [scanLimit](38-Anatomy.GovLab-Docs#file-docs-core-predicates-document-predicate-ts)
called by: [fixDocument](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-markdown-coordinator-ts), [analyze](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-validation-coordinator-ts)

isBoundaryFilename:12
**leaf** · `in 2` · `out 0`
calls: none
called by: [locationEntryOf](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-document-analyzer-ts), [docLocation](38-Anatomy.GovLab-Docs#file-docs-core-validators-location-validator-ts)

isHarnessOwned:19
**leaf** · `in 1` · `out 0`
calls: none
called by: [docMeta](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-document-analyzer-ts)

isHostBoundary:23
**leaf** · `in 1` · `out 0`
calls: none
called by: [docMeta](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-document-analyzer-ts)

scanLimit:27
**leaf** · `in 1` · `out 0`
calls: none
called by: [isGeneratedDoc](38-Anatomy.GovLab-Docs#file-docs-core-predicates-document-predicate-ts)

close:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

hasGeneratedMark:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lower:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lines:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 149 steps

### Syntax kinds

identifier 65

call_expression 15

member_expression 15

property_identifier 15

arguments 15

type_annotation 14

predefined_type 14

lexical_declaration 9

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

string_fragment 1

true 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.b7ffce3e6b90255c9d232a4e8b9467c47b66bf8ffb622a9bd0068437099c0823.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [predicates](#folder-docs-core-predicates)

## program.predicate.ts

- Subject: program
- Concern: predicate
- Layer: infrastructure

### Stats

Files 1

Lines of code 4

Blank lines 1

Bytes 227

Definitions 1

Exported 1

Callable 1

Call edges 0

leaf flow 1

Findings no anomalies

hasSymbolFlag:3
**leaf** · `in 1` · `out 0`
calls: none
called by: [valueKind](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-surface-analyzer-ts)

the file's walk 18 steps

### Syntax kinds

identifier 9

type_annotation 3

predefined_type 3

binary_expression 3

required_parameter 2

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

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.c2d808bcafe1e0b193c62309879f96ef1494987f1923d5ba9497423679054647.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [predicates](#folder-docs-core-predicates)

## readme.predicate.ts

- Subject: readme
- Concern: predicate
- Layer: infrastructure

### Stats

Files 1

Lines of code 17

Blank lines 5

Bytes 953

Definitions 5

Exported 4

Callable 5

Call edges 4

leaf flow 3

entry flow 1

relay flow 1

Findings no anomalies

isNonEmptyString:4
**leaf** · `in 11` · `out 0`
calls: none
called by: [entryErrors](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-document-plugin-ts), [optionalErrors](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-document-plugin-ts), [sectionErrors](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-document-plugin-ts), [validate](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-governance-plugin-ts), [isApiNotes](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-readme-plugin-ts), [isApiNotes](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-readme-plugin-ts), [isRenderable](38-Anatomy.GovLab-Docs#file-docs-core-predicates-readme-predicate-ts), [coreFieldErrors](38-Anatomy.GovLab-Docs#file-docs-core-validators-manifest-validator-ts), [ecosystemErrors](38-Anatomy.GovLab-Docs#file-docs-core-validators-manifest-validator-ts), [isRelationshipArray](38-Anatomy.GovLab-Docs#file-docs-core-validators-manifest-validator-ts), [isRelationshipArray](38-Anatomy.GovLab-Docs#file-docs-core-validators-manifest-validator-ts)

isRenderable:16
**relay** · `in 4` · `out 3`
calls: [isFlatRecordArray](38-Anatomy.GovLab-Docs#file-docs-core-predicates-readme-predicate-ts), [isNonEmptyString](38-Anatomy.GovLab-Docs#file-docs-core-predicates-readme-predicate-ts), [isStringArray](38-Anatomy.GovLab-Docs#file-docs-core-predicates-readme-predicate-ts)
called by: [optionalErrors](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-document-plugin-ts), [sectionErrors](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-document-plugin-ts), [extraError](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-readme-plugin-ts), [isInstall](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-readme-plugin-ts)

isStringArray:8
**leaf** · `in 1` · `out 0`
calls: none
called by: [isRenderable](38-Anatomy.GovLab-Docs#file-docs-core-predicates-readme-predicate-ts)

isFlatRecordArray:12
**leaf** · `in 1` · `out 0`
calls: none
called by: [isRenderable](38-Anatomy.GovLab-Docs#file-docs-core-predicates-readme-predicate-ts)

isApiNote:20
**entry** · `in 0` · `out 1`
calls: [isPlainRecord](38-Anatomy.GovLab-Docs#file-docs-core-predicates-record-predicate-ts)
called by: none

the file's walk 87 steps

### Syntax kinds

identifier 41

binary_expression 13

predefined_type 9

call_expression 9

arguments 9

type_annotation 8

member_expression 8

property_identifier 8

### Once only

program 1

type_identifier 1

subscript_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.896b029c5413ae85b6b9bbfd7ae965cb41d852f2dd48b597231f707c8b82f115.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [predicates](#folder-docs-core-predicates)

## record.predicate.ts

- Subject: record
- Concern: predicate
- Layer: infrastructure

### Stats

Files 1

Lines of code 17

Blank lines 4

Bytes 804

Definitions 4

Exported 4

Callable 4

Call edges 2

leaf flow 2

entry flow 1

relay flow 1

Findings no anomalies

isPlainRecord:7
**relay** · `in 34` · `out 1`
calls: [isRecord](38-Anatomy.GovLab-Docs#file-docs-core-predicates-record-predicate-ts)
called by: [inspectPackage](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-package-analyzer-ts), [dependencyNamesOf](38-Anatomy.GovLab-Docs#file-docs-core-caches-readme-cache-ts), [hasDocsBlock](38-Anatomy.GovLab-Docs#file-docs-core-caches-readme-cache-ts), [hasDocsBlock](38-Anatomy.GovLab-Docs#file-docs-core-caches-readme-cache-ts), [packageAt](38-Anatomy.GovLab-Docs#file-docs-core-caches-readme-cache-ts), [keysOf](38-Anatomy.GovLab-Docs#file-docs-core-classifiers-package-classifier-ts), [scopedDepNames](38-Anatomy.GovLab-Docs#file-docs-core-converters-dependency-converter-ts), [writeOne](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-document-coordinator-ts), [loadPackage](38-Anatomy.GovLab-Docs#file-docs-core-factories-diagram-factory-ts), [delegatedRoots](38-Anatomy.GovLab-Docs#file-docs-core-factories-environment-factory-ts), [readPackageJson](38-Anatomy.GovLab-Docs#file-docs-core-loaders-manifest-loader-ts), [recordAt](38-Anatomy.GovLab-Docs#file-docs-core-loaders-manifest-loader-ts), [recordField](38-Anatomy.GovLab-Docs#file-docs-core-loaders-system-loader-ts), [contribute](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-agent-plugin-ts), [mapRelationship](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-catalog-plugin-ts), [entryErrors](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-document-plugin-ts), [domainKey](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-domain-plugin-ts), [entryErrors](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-domain-plugin-ts), [contribute](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-governance-plugin-ts), [validate](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-governance-plugin-ts), [validate](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-grammar-plugin-ts), [validate](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-principle-plugin-ts), [contribute](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-readme-plugin-ts), [isApiNotes](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-readme-plugin-ts), [validate](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-readme-plugin-ts), [isApiNote](38-Anatomy.GovLab-Docs#file-docs-core-predicates-readme-predicate-ts), [isFlatRecord](38-Anatomy.GovLab-Docs#file-docs-core-predicates-record-predicate-ts), [directDeps](38-Anatomy.GovLab-Docs#file-docs-core-registries-manifest-registry-ts), [hasDomain](38-Anatomy.GovLab-Docs#file-docs-core-registries-manifest-registry-ts), [recordField](38-Anatomy.GovLab-Docs#file-docs-core-selectors-record-selector-ts), [isRelationshipArray](38-Anatomy.GovLab-Docs#file-docs-core-validators-manifest-validator-ts), [validateManifest](38-Anatomy.GovLab-Docs#file-docs-core-validators-manifest-validator-ts), [visibilityErrors](38-Anatomy.GovLab-Docs#file-docs-core-validators-manifest-validator-ts), [deadScriptRefs](38-Anatomy.GovLab-Docs#file-docs-core-validators-package-validator-ts)

isRecord:3
**leaf** · `in 13` · `out 0`
calls: none
called by: [addConcern](38-Anatomy.GovLab-Docs#file-docs-core-factories-registry-factory-ts), [concernOf](38-Anatomy.GovLab-Docs#file-docs-core-factories-registry-factory-ts), [isValidForm](38-Anatomy.GovLab-Docs#file-docs-core-factories-registry-factory-ts), [isValidRefVerb](38-Anatomy.GovLab-Docs#file-docs-core-factories-registry-factory-ts), [isAnalyzer](38-Anatomy.GovLab-Docs#file-docs-core-loaders-code-loader-ts), [isDiagramKind](38-Anatomy.GovLab-Docs#file-docs-core-loaders-diagram-loader-ts), [isDocsManifest](38-Anatomy.GovLab-Docs#file-docs-core-loaders-manifest-loader-ts), [buildByTool](38-Anatomy.GovLab-Docs#file-docs-core-loaders-quality-loader-ts), [loadConceptMap](38-Anatomy.GovLab-Docs#file-docs-core-loaders-quality-loader-ts), [isManifestPlugin](38-Anatomy.GovLab-Docs#file-docs-core-loaders-section-loader-ts), [isRecognizer](38-Anatomy.GovLab-Docs#file-docs-core-loaders-syntax-loader-ts), [isPlainRecord](38-Anatomy.GovLab-Docs#file-docs-core-predicates-record-predicate-ts), [entryStrings](38-Anatomy.GovLab-Docs#file-docs-core-resolvers-barrel-resolver-ts)

isRecordArray:11
**leaf** · `in 3` · `out 0`
calls: none
called by: [renderConfiguration](38-Anatomy.GovLab-Docs#file-docs-core-formatters-markdown-formatter-ts), [renderQuickStart](38-Anatomy.GovLab-Docs#file-docs-core-formatters-markdown-formatter-ts), [renderRenderable](38-Anatomy.GovLab-Docs#file-docs-core-formatters-markdown-formatter-ts)

isFlatRecord:15
**entry** · `in 0` · `out 1`
calls: [isPlainRecord](38-Anatomy.GovLab-Docs#file-docs-core-predicates-record-predicate-ts)
called by: none

the file's walk 81 steps

### Syntax kinds

identifier 37

binary_expression 11

call_expression 8

arguments 8

member_expression 8

property_identifier 8

predefined_type 6

formal_parameters 5

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

generic_type 1

type_arguments 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.4430cc1167aa8c23502d0abd37d6b6a126fa6d187cf75f876b783ca1520fd809.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [predicates](#folder-docs-core-predicates)

## reference.predicate.ts

- Subject: reference
- Concern: predicate
- Layer: infrastructure

### Stats

Files 1

Lines of code 12

Blank lines 2

Bytes 563

Definitions 5

Exported 2

Callable 2

Call edges 0

isolated flow 3

leaf flow 2

Findings no anomalies

isRelativeTarget:12
**leaf** · `in 3` · `out 0`
calls: none
called by: [isCheckable](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-reference-analyzer-ts), [targetFound](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-reference-analyzer-ts), [resolveTargetFile](38-Anatomy.GovLab-Docs#file-docs-core-resolvers-source-resolver-ts)

isExternalTarget:5
**leaf** · `in 2` · `out 0`
calls: none
called by: [parseSymbolRef](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-drift-analyzer-ts), [brokenPathsIn](38-Anatomy.GovLab-Docs#file-docs-core-validators-manifest-prose-validator-ts)

EXTERNAL_PREFIXES:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SCHEME_MARKER:2
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RELATIVE_PREFIXES:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 52 steps

### Syntax kinds

identifier 20

string 7

type_annotation 6

predefined_type 6

string_fragment 6

lexical_declaration 5

variable_declarator 5

call_expression 5

### Once only

program 1

if_statement 1

parenthesized_expression 1

true 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.93de24f0c33e3d3f825dae94ce3f14e6322df638f2a4d43dff60de3de1401bda.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [predicates](#folder-docs-core-predicates)

## source.predicate.ts

- Subject: source
- Concern: predicate
- Layer: infrastructure

### Stats

Files 1

Lines of code 4

Blank lines 1

Bytes 235

Definitions 1

Exported 1

Callable 1

Call edges 0

leaf flow 1

Findings no anomalies

isCodeFile:3
**leaf** · `in 1` · `out 0`
calls: none
called by: [parseSymbolRef](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-drift-analyzer-ts)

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

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.842d2f78220733543bf8909d7e9d4145b7faa4459e8816d42bdb2c0e6006a577.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [predicates](#folder-docs-core-predicates)

## taxonomy.domain.predicate.ts

- Subject: taxonomy
- Concern: predicate
- Variant: domain
- Layer: infrastructure

### Stats

Files 1

Lines of code 10

Blank lines 2

Bytes 484

Definitions 2

Exported 2

Callable 2

Call edges 1

leaf flow 1

relay flow 1

Findings no anomalies

isDomainMeta:3
**leaf** · `in 2` · `out 0`
calls: none
called by: [entryErrors](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-domain-plugin-ts), [isDomainSub](38-Anatomy.GovLab-Docs#file-docs-core-predicates-taxonomy-domain-predicate-ts)

isDomainSub:7
**relay** · `in 1` · `out 1`
calls: [isDomainMeta](38-Anatomy.GovLab-Docs#file-docs-core-predicates-taxonomy-domain-predicate-ts)
called by: [entryErrors](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-domain-plugin-ts)

the file's walk 38 steps

### Syntax kinds

identifier 19

predefined_type 5

binary_expression 5

type_annotation 4

string 3

string_fragment 3

required_parameter 3

statement_block 3

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

type_predicate_annotation 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.78740a7fdffaf9c77428d797dcf8057f164f47558c7ca804e1c1716049e77815.generated.txt)

[root](#folder-docs) [core](#folder-docs-core)

## registries

A **concern** on the **infrastructure** layer holding **1** file, **100** lines of code, **30** definitions and **10** call edges.

### Stats

Files 1

Lines of code 100

Blank lines 17

Bytes 5400

Definitions 30

Exported 14

Callable 13

Call edges 10

isolated flow 21

entry flow 6

relay flow 2

leaf flow 1

Findings no anomalies

the folder's walk 561 steps

### Files

[manifest.registry.ts](#file-docs-core-registries-manifest-registry-ts)

- Subject: manifest
- Concern: registry
- Layer: infrastructure
- 100 lines of code
- 30 definitions
- 10 call edges

[root](#folder-docs) [core](#folder-docs-core) [registries](#folder-docs-core-registries)

## manifest.registry.ts

- Subject: manifest
- Concern: registry
- Layer: infrastructure

### Stats

Files 1

Lines of code 100

Blank lines 17

Bytes 5400

Definitions 30

Exported 14

Callable 13

Call edges 10

isolated flow 21

entry flow 6

relay flow 2

leaf flow 1

Findings no anomalies

directDeps:23
**relay** · `in 1` · `out 1`
calls: [isPlainRecord](38-Anatomy.GovLab-Docs#file-docs-core-predicates-record-predicate-ts)
called by: [constructor](38-Anatomy.GovLab-Docs#file-docs-core-registries-manifest-registry-ts)

matchesQuery:53
**relay** · `in 1` · `out 1`
calls: [check](38-Anatomy.GovLab-Docs#file-docs-core-validators-diagram-validator-ts)
called by: [query](38-Anatomy.GovLab-Docs#file-docs-core-registries-manifest-registry-ts)

transitiveRequires:57
**leaf** · `in 1` · `out 0`
calls: none
called by: [requires](38-Anatomy.GovLab-Docs#file-docs-core-registries-manifest-registry-ts)

hasDomain:34
**entry** · `in 0` · `out 2`
calls: [isPlainRecord](38-Anatomy.GovLab-Docs#file-docs-core-predicates-record-predicate-ts), [arrayField](38-Anatomy.GovLab-Docs#file-docs-core-selectors-record-selector-ts)
called by: none

validateAll:88
**entry** · `in 0` · `out 2`
calls: [moduleError](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-manifest-strings-ts), [validateManifest](38-Anatomy.GovLab-Docs#file-docs-core-validators-manifest-validator-ts)
called by: none

constructor:77
**entry** · `in 0` · `out 1`
calls: [directDeps](38-Anatomy.GovLab-Docs#file-docs-core-registries-manifest-registry-ts)
called by: none

create:83
**entry** · `in 0` · `out 1`
calls: [discoverModules](38-Anatomy.GovLab-Docs#file-docs-core-loaders-manifest-loader-ts)
called by: none

requires:94
**entry** · `in 0` · `out 1`
calls: [transitiveRequires](38-Anatomy.GovLab-Docs#file-docs-core-registries-manifest-registry-ts)
called by: none

query:98
**entry** · `in 0` · `out 1`
calls: [matchesQuery](38-Anatomy.GovLab-Docs#file-docs-core-registries-manifest-registry-ts)
called by: none

CriterionCheck:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

VISIBILITY_KEY:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PRIVATE_FLAG:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HIDDEN_FLAG:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PUBLIC_SCOPE:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

shortName:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

deps:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

visibilityFlag:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CRITERIA_CHECKS:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

found:61
**isolated** · `in 0` · `out 0`
calls: none
called by: none

stack:62
**isolated** · `in 0` · `out 0`
calls: none
called by: none

dep:63
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ManifestRegistry:72
**isolated** · `in 0` · `out 0`
calls: none
called by: none

directMap:73
**isolated** · `in 0` · `out 0`
calls: none
called by: none

modules:74
**isolated** · `in 0` · `out 0`
calls: none
called by: none

plugins:75
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[corePlugins, userPlugins]: 84

**isolated** · `in 0` · `out 0`
calls: none
called by: none

catalog:102
**isolated** · `in 0` · `out 0`
calls: none
called by: none

entryFor:109
**isolated** · `in 0` · `out 0`
calls: none
called by: none

entry:110
**isolated** · `in 0` · `out 0`
calls: none
called by: none

context:111
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 561 steps

### Syntax kinds

identifier 215

property_identifier 81

member_expression 68

required_parameter 54

arguments 54

call_expression 51

type_annotation 37

formal_parameters 34

### Once only

program 1

type_alias_declaration 1

function_type 1

lookup_type 1

literal_type 1

optional_chain 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.d6245661731d66d0a0ecf87db4ee06fd069abb4c120425e2dbae07ebdfb9ce22.generated.txt)

[root](#folder-docs) [core](#folder-docs-core)

## reporters

A **concern** on the **operations** layer holding **2** files, **16** lines of code, **4** definitions and **3** call edges.

### Stats

Files 2

Lines of code 16

Blank lines 4

Bytes 704

Definitions 4

Exported 3

Callable 3

Call edges 3

leaf flow 2

isolated flow 1

relay flow 1

Findings no anomalies

the folder's walk 59 steps

### Files

[base.reporter.ts](#file-docs-core-reporters-base-reporter-ts)

- Subject: base
- Concern: reporter
- Layer: operations
- 8 lines of code
- 3 definitions
- 0 call edges

[finding.reporter.ts](#file-docs-core-reporters-finding-reporter-ts)

- Subject: finding
- Concern: reporter
- Layer: operations
- 8 lines of code
- 1 definitions
- 3 call edges

[root](#folder-docs) [core](#folder-docs-core) [reporters](#folder-docs-core-reporters)

## base.reporter.ts

- Subject: base
- Concern: reporter
- Layer: operations

### Stats

Files 1

Lines of code 8

Blank lines 3

Bytes 298

Definitions 3

Exported 2

Callable 2

Call edges 0

leaf flow 2

isolated flow 1

Findings no anomalies

print:5
**leaf** · `in 18` · `out 0`
calls: none
called by: [runCatalog](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-catalog-coordinator-ts), [generateAll](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-document-coordinator-ts), [generateAll](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-document-coordinator-ts), [reportChecks](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-document-coordinator-ts), [reportChecks](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-document-coordinator-ts), [writeSpecs](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-document-coordinator-ts), [runIndex](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-index-coordinator-ts), [runIndex](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-index-coordinator-ts), [runIndex](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-index-coordinator-ts), [runIndex](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-index-coordinator-ts), [fixDocument](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-markdown-coordinator-ts), [runFix](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-markdown-coordinator-ts), [runSystem](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-system-coordinator-ts), [runSystem](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-system-coordinator-ts), [runNew](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-template-coordinator-ts), [report](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-validation-coordinator-ts), [check](38-Anatomy.GovLab-Docs#file-docs-core-validators-diagram-validator-ts), [checkScripts](38-Anatomy.GovLab-Docs#file-docs-runtime-entrypoints-document-entrypoint-ts)

printErr:9
**leaf** · `in 12` · `out 0`
calls: none
called by: [reportChecks](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-document-coordinator-ts), [emitCollisions](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-validation-coordinator-ts), [emitGoverns](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-validation-coordinator-ts), [emitGraph](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-validation-coordinator-ts), [emitGraph](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-validation-coordinator-ts), [emitGraph](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-validation-coordinator-ts), [emitNames](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-validation-coordinator-ts), [emitFindings](38-Anatomy.GovLab-Docs#file-docs-core-reporters-finding-reporter-ts), [checkScripts](38-Anatomy.GovLab-Docs#file-docs-runtime-entrypoints-document-entrypoint-ts), [run](38-Anatomy.GovLab-Docs#file-docs-runtime-entrypoints-document-entrypoint-ts), [runValidate](38-Anatomy.GovLab-Docs#file-docs-runtime-entrypoints-document-entrypoint-ts), [runValidate](38-Anatomy.GovLab-Docs#file-docs-runtime-entrypoints-document-entrypoint-ts)

LINE_BREAK:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 30 steps

### Syntax kinds

identifier 14

string 4

member_expression 4

property_identifier 4

template_substitution 4

lexical_declaration 3

variable_declarator 3

export_statement 2

### Once only

program 1

import_statement 1

import_clause 1

string_fragment 1

escape_sequence 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.1a35c023143998b67face58107d53306e9db2699dac5513a74476db9c09c9f59.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [reporters](#folder-docs-core-reporters)

## finding.reporter.ts

- Subject: finding
- Concern: reporter
- Layer: operations

### Stats

Files 1

Lines of code 8

Blank lines 1

Bytes 406

Definitions 1

Exported 1

Callable 1

Call edges 3

relay flow 1

Findings no anomalies

emitFindings:5
**relay** · `in 1` · `out 3`
calls: [describeFindings](38-Anatomy.GovLab-Docs#file-docs-core-formatters-finding-formatter-ts), [formatFinding](38-Anatomy.GovLab-Docs#file-docs-core-formatters-finding-formatter-ts), [printErr](38-Anatomy.GovLab-Docs#file-docs-core-reporters-base-reporter-ts)
called by: [report](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-validation-coordinator-ts)

the file's walk 29 steps

### Syntax kinds

identifier 15

import_specifier 4

import_statement 3

import_clause 3

named_imports 3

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

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.9d245b3b4fc70906b274feb5e62ab6ec4213872affb258604e3ab033e5cc6700.generated.txt)

[root](#folder-docs) [core](#folder-docs-core)

## resolvers

A **concern** on the **infrastructure** layer holding **4** files, **347** lines of code, **86** definitions and **26** call edges.

### Stats

Files 4

Lines of code 347

Blank lines 33

Bytes 13894

Definitions 86

Exported 22

Callable 30

Call edges 26

isolated flow 65

relay flow 9

entry flow 7

leaf flow 5

Findings no anomalies

the folder's walk 1380 steps

### Files

[barrel.resolver.ts](#file-docs-core-resolvers-barrel-resolver-ts)

- Subject: barrel
- Concern: resolver
- Layer: infrastructure
- 160 lines of code
- 52 definitions
- 6 call edges

[location.resolver.ts](#file-docs-core-resolvers-location-resolver-ts)

- Subject: location
- Concern: resolver
- Layer: infrastructure
- 141 lines of code
- 22 definitions
- 16 call edges

[program.resolver.ts](#file-docs-core-resolvers-program-resolver-ts)

- Subject: program
- Concern: resolver
- Layer: infrastructure
- 15 lines of code
- 4 definitions
- 0 call edges

[source.resolver.ts](#file-docs-core-resolvers-source-resolver-ts)

- Subject: source
- Concern: resolver
- Layer: infrastructure
- 31 lines of code
- 8 definitions
- 4 call edges

[root](#folder-docs) [core](#folder-docs-core) [resolvers](#folder-docs-core-resolvers)

## barrel.resolver.ts

- Subject: barrel
- Concern: resolver
- Layer: infrastructure

### Stats

Files 1

Lines of code 160

Blank lines 17

Bytes 6564

Definitions 52

Exported 3

Callable 16

Call edges 6

isolated flow 44

entry flow 4

leaf flow 2

relay flow 2

Findings no anomalies

resolveSourceBarrels:170
**relay** · `in 3` · `out 1`
calls: [mainBarrels](38-Anatomy.GovLab-Docs#file-docs-core-resolvers-barrel-resolver-ts)
called by: [entrySeeds](38-Anatomy.GovLab-Docs#file-docs-core-factories-seed-factory-ts), [canAnalyze](38-Anatomy.GovLab-Docs#file-docs-core-plugins-code-typescript-plugin-ts), [analyzabilityMessages](38-Anatomy.GovLab-Docs#file-docs-core-validators-barrel-validator-ts)

entryFilesIn:113
**relay** · `in 1` · `out 1`
calls: [sortedNames](38-Anatomy.GovLab-Docs#file-docs-core-loaders-base-loader-ts)
called by: [wildcardBarrels](38-Anatomy.GovLab-Docs#file-docs-core-resolvers-barrel-resolver-ts)

stemOf:103
**leaf** · `in 1` · `out 0`
calls: none
called by: [looksLikeEntryFile](38-Anatomy.GovLab-Docs#file-docs-core-resolvers-barrel-resolver-ts)

mainBarrels:152
**leaf** · `in 1` · `out 0`
calls: none
called by: [resolveSourceBarrels](38-Anatomy.GovLab-Docs#file-docs-core-resolvers-barrel-resolver-ts)

entryStrings:54
**entry** · `in 0` · `out 1`
calls: [isRecord](38-Anatomy.GovLab-Docs#file-docs-core-predicates-record-predicate-ts)
called by: none

looksLikeEntryFile:108
**entry** · `in 0` · `out 1`
calls: [stemOf](38-Anatomy.GovLab-Docs#file-docs-core-resolvers-barrel-resolver-ts)
called by: none

wildcardRoot:119
**entry** · `in 0` · `out 1`
calls: [isDirectory](38-Anatomy.GovLab-Docs#file-docs-core-loaders-base-loader-ts)
called by: none

wildcardBarrels:128
**entry** · `in 0` · `out 1`
calls: [entryFilesIn](38-Anatomy.GovLab-Docs#file-docs-core-resolvers-barrel-resolver-ts)
called by: none

REL_PREFIX:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DIST_PREFIX:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BUILD_PREFIX:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SOURCE_PREFIX:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WILDCARD:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MAIN_AXIS:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

AXIS_NAMES:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ENTRY_SUBKEYS:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

OUTPUT_PREFIXES:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MAIN_CANDIDATES:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EXT_TO_TS:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ENTRY_STEMS:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SOURCE_EXTENSIONS:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DECLARATION_SUFFIX:48
**isolated** · `in 0` · `out 0`
calls: none
called by: none

withoutRelPrefix:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

exportEntryPaths:64
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fields:66
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rootsFor:70
**isolated** · `in 0` · `out 0`
calls: none
called by: none

prefix:71
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rest:75
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sourceVariants:79
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sourceCandidates:88
**isolated** · `in 0` · `out 0`
calls: none
called by: none

candidates:89
**isolated** · `in 0` · `out 0`
calls: none
called by: none

firstExisting:93
**isolated** · `in 0` · `out 0`
calls: none
called by: none

path:95
**isolated** · `in 0` · `out 0`
calls: none
called by: none

dot:104
**isolated** · `in 0` · `out 0`
calls: none
called by: none

isSource:109
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rel:120
**isolated** · `in 0` · `out 0`
calls: none
called by: none

literal:121
**isolated** · `in 0` · `out 0`
calls: none
called by: none

cut:122
**isolated** · `in 0` · `out 0`
calls: none
called by: none

dirRel:123
**isolated** · `in 0` · `out 0`
calls: none
called by: none

dir:124
**isolated** · `in 0` · `out 0`
calls: none
called by: none

root:129
**isolated** · `in 0` · `out 0`
calls: none
called by: none

nested:133
**isolated** · `in 0` · `out 0`
calls: none
called by: none

declaredBarrels:140
**isolated** · `in 0` · `out 0`
calls: none
called by: none

targets:141
**isolated** · `in 0` · `out 0`
calls: none
called by: none

concrete:142
**isolated** · `in 0` · `out 0`
calls: none
called by: none

expanded:146
**isolated** · `in 0` · `out 0`
calls: none
called by: none

declared:153
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fallback:159
**isolated** · `in 0` · `out 0`
calls: none
called by: none

axisBarrels:163
**isolated** · `in 0` · `out 0`
calls: none
called by: none

barrel:165
**isolated** · `in 0` · `out 0`
calls: none
called by: none

exported:174
**isolated** · `in 0` · `out 0`
calls: none
called by: none

dual:175
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 680 steps

### Syntax kinds

identifier 293

arguments 78

call_expression 75

property_identifier 63

string 62

string_fragment 62

member_expression 60

lexical_declaration 53

### Once only

program 1

parenthesized_type 1

tuple_type 1

subscript_expression 1

undefined 1

for_in_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.d92e27436e6059d45b6a591a1405a53a6acb7f170d762d77cc3cad373399a569.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [resolvers](#folder-docs-core-resolvers)

## location.resolver.ts

- Subject: location
- Concern: resolver
- Layer: infrastructure

### Stats

Files 1

Lines of code 141

Blank lines 10

Bytes 5352

Definitions 22

Exported 9

Callable 9

Call edges 16

isolated flow 13

relay flow 4

entry flow 3

leaf flow 2

Findings no anomalies

declaredDocLocation:133
**relay** · `in 2` · `out 1`
calls: [declaredDocFailure](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-location-strings-ts)
called by: [createModuleDocs](38-Anatomy.GovLab-Docs#file-docs-core-factories-document-factory-ts), [safeDocLocation](38-Anatomy.GovLab-Docs#file-docs-core-validators-manifest-prose-validator-ts)

resolveForOwner:85
**relay** · `in 1` · `out 3`
calls: [noConcernForm](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-location-strings-ts), [concernOwned](38-Anatomy.GovLab-Docs#file-docs-core-resolvers-location-resolver-ts), [moduleOwned](38-Anatomy.GovLab-Docs#file-docs-core-resolvers-location-resolver-ts)
called by: [computeLocation](38-Anatomy.GovLab-Docs#file-docs-core-resolvers-location-resolver-ts)

concernOwned:64
**relay** · `in 1` · `out 2`
calls: [missingConcern](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-location-strings-ts), [unknownConcern](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-location-strings-ts)
called by: [resolveForOwner](38-Anatomy.GovLab-Docs#file-docs-core-resolvers-location-resolver-ts)

moduleOwned:74
**relay** · `in 1` · `out 2`
calls: [moduleConcern](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-location-strings-ts), [unresolvedOwner](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-location-strings-ts)
called by: [resolveForOwner](38-Anatomy.GovLab-Docs#file-docs-core-resolvers-location-resolver-ts)

isCleanName:29
**leaf** · `in 1` · `out 0`
calls: none
called by: [formDefect](38-Anatomy.GovLab-Docs#file-docs-core-resolvers-location-resolver-ts)

fileOf:58
**leaf** · `in 1` · `out 0`
calls: none
called by: [computeLocation](38-Anatomy.GovLab-Docs#file-docs-core-resolvers-location-resolver-ts)

formDefect:98
**entry** · `in 0` · `out 4`
calls: [badName](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-location-strings-ts), [boundaryForm](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-location-strings-ts), [notAuthored](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-location-strings-ts), [isCleanName](38-Anatomy.GovLab-Docs#file-docs-core-resolvers-location-resolver-ts)
called by: none

memberDefect:41
**entry** · `in 0` · `out 2`
calls: [unknownMember](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-location-strings-ts), [unmarkedMember](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-location-strings-ts)
called by: none

computeLocation:108
**entry** · `in 0` · `out 2`
calls: [fileOf](38-Anatomy.GovLab-Docs#file-docs-core-resolvers-location-resolver-ts), [resolveForOwner](38-Anatomy.GovLab-Docs#file-docs-core-resolvers-location-resolver-ts)
called by: none

NAME_STOP:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

OWNER_SEPARATOR:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

owners:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

stem:59
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tag:60
**isolated** · `in 0` · `out 0`
calls: none
called by: none

owner:78
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ form, concern, name, member, registries, options = {} }:109
**isolated** · `in 0` · `out 0`
calls: none
called by: none

generated:110
**isolated** · `in 0` · `out 0`
calls: none
called by: none

def:111
**isolated** · `in 0` · `out 0`
calls: none
called by: none

defect:115
**isolated** · `in 0` · `out 0`
calls: none
called by: none

folder:120
**isolated** · `in 0` · `out 0`
calls: none
called by: none

base:121
**isolated** · `in 0` · `out 0`
calls: none
called by: none

location:138
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 502 steps

### Syntax kinds

identifier 190

property_identifier 109

member_expression 64

pair 45

arguments 29

string 27

type_annotation 27

statement_block 27

### Once only

program 1

generic_type 1

type_arguments 1

for_in_statement 1

object_pattern 1

object_assignment_pattern 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.4dcb18beb2c2422b04b4d203f5345a4a3d31098e7a072d93dd201377c5f811bf.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [resolvers](#folder-docs-core-resolvers)

## program.resolver.ts

- Subject: program
- Concern: resolver
- Layer: infrastructure

### Stats

Files 1

Lines of code 15

Blank lines 1

Bytes 777

Definitions 4

Exported 4

Callable 1

Call edges 0

isolated flow 4

Findings no anomalies

moduleCompilerOptions:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

configPath:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

read:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parsed:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 75 steps

### Syntax kinds

identifier 34

member_expression 11

property_identifier 11

call_expression 6

arguments 6

lexical_declaration 4

variable_declarator 4

import_statement 3

### Once only

program 1

export_statement 1

function_expression 1

predefined_type 1

nested_type_identifier 1

type_identifier 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.c8e3a4973726b2c740a79fd1126679d6b4f6348986ab7207b533808f3d693923.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [resolvers](#folder-docs-core-resolvers)

## source.resolver.ts

- Subject: source
- Concern: resolver
- Layer: infrastructure

### Stats

Files 1

Lines of code 31

Blank lines 5

Bytes 1201

Definitions 8

Exported 6

Callable 4

Call edges 4

isolated flow 4

relay flow 3

leaf flow 1

Findings no anomalies

relFromModules:12
**relay** · `in 3` · `out 2`
calls: [posix](38-Anatomy.GovLab-Docs#file-docs-core-resolvers-source-resolver-ts), [posix](38-Anatomy.GovLab-Docs#file-docs-core-resolvers-source-resolver-ts)
called by: [nodeForDecl](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-definition-analyzer-ts), [sourceOf](38-Anatomy.GovLab-Docs#file-docs-core-factories-code-typescript-factory-ts), [buildGraph](38-Anatomy.GovLab-Docs#file-docs-core-plugins-code-typescript-plugin-ts)

posix:8
**leaf** · `in 2` · `out 0`
calls: none
called by: [relFromModules](38-Anatomy.GovLab-Docs#file-docs-core-resolvers-source-resolver-ts), [relFromModules](38-Anatomy.GovLab-Docs#file-docs-core-resolvers-source-resolver-ts)

resolveTargetFile:17
**relay** · `in 1` · `out 1`
calls: [isRelativeTarget](38-Anatomy.GovLab-Docs#file-docs-core-predicates-reference-predicate-ts)
called by: [targetExists](38-Anatomy.GovLab-Docs#file-docs-core-resolvers-source-resolver-ts)

targetExists:34
**relay** · `in 1` · `out 1`
calls: [resolveTargetFile](38-Anatomy.GovLab-Docs#file-docs-core-resolvers-source-resolver-ts)
called by: [brokenPathsIn](38-Anatomy.GovLab-Docs#file-docs-core-validators-manifest-prose-validator-ts)

PARENT_PREFIX:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rel:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fromRoot:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fromModule:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 123 steps

### Syntax kinds

identifier 60

call_expression 14

arguments 14

type_annotation 12

predefined_type 12

lexical_declaration 9

variable_declarator 9

required_parameter 8

### Once only

program 1

escape_sequence 1

union_type 1

literal_type 1

binary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.2e2dda7bcc70b728806f617d7e130f380ff725091f368d4d10433a971a964d4e.generated.txt)

[root](#folder-docs) [core](#folder-docs-core)

## sanitizers

A **concern** on the **processing** layer holding **1** file, **81** lines of code, **23** definitions and **2** call edges.

### Stats

Files 1

Lines of code 81

Blank lines 11

Bytes 2379

Definitions 23

Exported 1

Callable 10

Call edges 2

isolated flow 20

entry flow 2

leaf flow 1

Findings no anomalies

the folder's walk 224 steps

### Files

[code.go.sanitizer.ts](#file-docs-core-sanitizers-code-go-sanitizer-ts)

- Subject: code
- Concern: sanitizer
- Variant: go
- Layer: processing
- 81 lines of code
- 23 definitions
- 2 call edges

[root](#folder-docs) [core](#folder-docs-core) [sanitizers](#folder-docs-core-sanitizers)

## code.go.sanitizer.ts

- Subject: code
- Concern: sanitizer
- Variant: go
- Layer: processing

### Stats

Files 1

Lines of code 81

Blank lines 11

Bytes 2379

Definitions 23

Exported 1

Callable 10

Call edges 2

isolated flow 20

entry flow 2

leaf flow 1

Findings no anomalies

blank:8
**leaf** · `in 2` · `out 0`
calls: none
called by: [#scanBlockComment](38-Anatomy.GovLab-Docs#file-docs-core-sanitizers-code-go-sanitizer-ts), [#scanStringChar](38-Anatomy.GovLab-Docs#file-docs-core-sanitizers-code-go-sanitizer-ts)

#scanStringChar:57
**entry** · `in 0` · `out 1`
calls: [blank](38-Anatomy.GovLab-Docs#file-docs-core-sanitizers-code-go-sanitizer-ts)
called by: none

#scanBlockComment:76
**entry** · `in 0` · `out 1`
calls: [blank](38-Anatomy.GovLab-Docs#file-docs-core-sanitizers-code-go-sanitizer-ts)
called by: none

PAIR:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LINE_BREAK:2
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RAW_QUOTE:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ESCAPE:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

QUOTES:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BLANK_PAIR:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GoSanitizer:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

#src:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

#length:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

#at:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

#out:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

constructor:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

run:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

#char:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

#step:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

#scanString:48
**isolated** · `in 0` · `out 0`
calls: none
called by: none

open:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

char:58
**isolated** · `in 0` · `out 0`
calls: none
called by: none

#scanLineComment:69
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sanitizeGo:90
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 224 steps

### Syntax kinds

identifier 54

private_property_identifier 54

member_expression 48

this 44

binary_expression 24

expression_statement 23

arguments 20

statement_block 20

### Once only

program 1

generic_type 1

type_arguments 1

array 1

ternary_expression 1

class_declaration 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.1f9776a70361d69e22f17aa1179ab414484f61b2d5ebcf6bc3601f3275559ec1.generated.txt)

[root](#folder-docs) [core](#folder-docs-core)

## schedulers

A **concern** on the **runtime** layer holding **1** file, **28** lines of code, **9** definitions and **0** call edges.

### Stats

Files 1

Lines of code 28

Blank lines 3

Bytes 1079

Definitions 9

Exported 5

Callable 2

Call edges 0

isolated flow 9

Findings no anomalies

the folder's walk 121 steps

### Files

[base.scheduler.ts](#file-docs-core-schedulers-base-scheduler-ts)

- Subject: base
- Concern: scheduler
- Layer: runtime
- 28 lines of code
- 9 definitions
- 0 call edges

[root](#folder-docs) [core](#folder-docs-core) [schedulers](#folder-docs-core-schedulers)

## base.scheduler.ts

- Subject: base
- Concern: scheduler
- Layer: runtime

### Stats

Files 1

Lines of code 28

Blank lines 3

Bytes 1079

Definitions 9

Exported 5

Callable 2

Call edges 0

isolated flow 9

Findings no anomalies

MIN_BUCKETS:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

leastLoadedIndex:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

best:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

at:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

longestProcessingTimeBuckets:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

count:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

buckets:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

loads:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

target:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 121 steps

### Syntax kinds

identifier 54

property_identifier 17

member_expression 15

number 10

lexical_declaration 9

variable_declarator 9

binary_expression 9

call_expression 8

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

string 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.54a3e4b552df52d2ee47706726846bccdbf3f145784fea45996d4ad0acd0d2fa.generated.txt)

[root](#folder-docs) [core](#folder-docs-core)

## selectors

A **concern** on the **application** layer holding **7** files, **312** lines of code, **83** definitions and **17** call edges.

### Stats

Files 7

Lines of code 312

Blank lines 38

Bytes 13119

Definitions 83

Exported 41

Callable 35

Call edges 17

isolated flow 58

leaf flow 14

entry flow 6

relay flow 5

Findings no anomalies

the folder's walk 1470 steps

### Files

[base.selector.ts](#file-docs-core-selectors-base-selector-ts)

- Subject: base
- Concern: selector
- Layer: application
- 3 lines of code
- 1 definitions
- 0 call edges

[code.typescript.selector.ts](#file-docs-core-selectors-code-typescript-selector-ts)

- Subject: code
- Concern: selector
- Variant: typescript
- Layer: application
- 70 lines of code
- 17 definitions
- 2 call edges

[markdown.selector.ts](#file-docs-core-selectors-markdown-selector-ts)

- Subject: markdown
- Concern: selector
- Layer: application
- 73 lines of code
- 26 definitions
- 3 call edges

[metadata.selector.ts](#file-docs-core-selectors-metadata-selector-ts)

- Subject: metadata
- Concern: selector
- Layer: application
- 29 lines of code
- 13 definitions
- 0 call edges

[program.selector.ts](#file-docs-core-selectors-program-selector-ts)

- Subject: program
- Concern: selector
- Layer: application
- 13 lines of code
- 2 definitions
- 0 call edges

[record.selector.ts](#file-docs-core-selectors-record-selector-ts)

- Subject: record
- Concern: selector
- Layer: application
- 20 lines of code
- 6 definitions
- 1 call edges

[surface.selector.ts](#file-docs-core-selectors-surface-selector-ts)

- Subject: surface
- Concern: selector
- Layer: application
- 104 lines of code
- 18 definitions
- 11 call edges

[root](#folder-docs) [core](#folder-docs-core) [selectors](#folder-docs-core-selectors)

## base.selector.ts

- Subject: base
- Concern: selector
- Layer: application

### Stats

Files 1

Lines of code 3

Blank lines 0

Bytes 172

Definitions 1

Exported 1

Callable 1

Call edges 0

isolated flow 1

Findings no anomalies

byString:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 35 steps

### Syntax kinds

identifier 12

required_parameter 6

type_annotation 5

type_identifier 4

formal_parameters 4

call_expression 3

arguments 3

function_type 2

### Once only

program 1

export_statement 1

lexical_declaration 1

variable_declarator 1

function_expression 1

type_parameters 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.bb9b4266a00324d1d9219754d8f6549792d4cd472f6187f23457a419244b6f48.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [selectors](#folder-docs-core-selectors)

## code.typescript.selector.ts

- Subject: code
- Concern: selector
- Variant: typescript
- Layer: application

### Stats

Files 1

Lines of code 70

Blank lines 8

Bytes 2774

Definitions 17

Exported 11

Callable 7

Call edges 2

isolated flow 13

leaf flow 3

relay flow 1

Findings no anomalies

firstDeclaration:65
**leaf** · `in 4` · `out 0`
calls: none
called by: [#exportedDecl](38-Anatomy.GovLab-Docs#file-docs-core-factories-graph-typescript-factory-ts), [propTarget](38-Anatomy.GovLab-Docs#file-docs-core-selectors-surface-selector-ts), [resolveFn](38-Anatomy.GovLab-Docs#file-docs-core-selectors-surface-selector-ts), [#declarationOf](38-Anatomy.GovLab-Docs#file-docs-core-visitors-code-typescript-visitor-ts)

functionOf:43
**relay** · `in 2` · `out 2`
calls: [isFunctionLike](38-Anatomy.GovLab-Docs#file-docs-core-predicates-code-typescript-predicate-ts), [initializerFunction](38-Anatomy.GovLab-Docs#file-docs-core-selectors-code-typescript-selector-ts)
called by: [propTarget](38-Anatomy.GovLab-Docs#file-docs-core-selectors-surface-selector-ts), [resolveFn](38-Anatomy.GovLab-Docs#file-docs-core-selectors-surface-selector-ts)

memberName:73
**leaf** · `in 2` · `out 0`
calls: none
called by: [#seedMember](38-Anatomy.GovLab-Docs#file-docs-core-factories-graph-typescript-factory-ts), [seedableMember](38-Anatomy.GovLab-Docs#file-docs-core-factories-graph-typescript-factory-ts)

initializerFunction:35
**leaf** · `in 1` · `out 0`
calls: none
called by: [functionOf](38-Anatomy.GovLab-Docs#file-docs-core-selectors-code-typescript-selector-ts)

MIN_UNION_MEMBERS:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ANONYMOUS:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CONSTRUCTOR:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PRIVATE_MARK:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

communicationObjName:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ text }:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

unionStringLiterals:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

out:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

init:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

declName:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

name:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ parent }:55
**isolated** · `in 0` · `out 0`
calls: none
called by: none

target:69
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 296 steps

### Syntax kinds

identifier 116

member_expression 48

property_identifier 48

call_expression 23

arguments 23

statement_block 18

lexical_declaration 17

variable_declarator 17

### Once only

program 1

array 1

for_in_statement 1

expression_statement 1

undefined 1

subscript_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.61c975a79d3ca81f65eeafc487e53b611047ba50b181cc007fb09ebed201bc3e.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [selectors](#folder-docs-core-selectors)

## markdown.selector.ts

- Subject: markdown
- Concern: selector
- Layer: application

### Stats

Files 1

Lines of code 73

Blank lines 8

Bytes 2821

Definitions 26

Exported 9

Callable 7

Call edges 3

isolated flow 20

leaf flow 3

entry flow 2

relay flow 1

Findings no anomalies

isProsePath:37
**relay** · `in 2` · `out 1`
calls: [extensionOf](38-Anatomy.GovLab-Docs#file-docs-core-selectors-markdown-selector-ts)
called by: [barePathHits](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-markdown-analyzer-ts), [pathSpanAt](38-Anatomy.GovLab-Docs#file-docs-core-selectors-markdown-selector-ts)

isTrailingEdge:15
**leaf** · `in 1` · `out 0`
calls: none
called by: [trimEdges](38-Anatomy.GovLab-Docs#file-docs-core-selectors-markdown-selector-ts)

extensionOf:32
**leaf** · `in 1` · `out 0`
calls: none
called by: [isProsePath](38-Anatomy.GovLab-Docs#file-docs-core-selectors-markdown-selector-ts)

pathSpans:70
**leaf** · `in 1` · `out 0`
calls: none
called by: [wrapLinePaths](38-Anatomy.GovLab-Docs#file-docs-core-converters-markdown-converter-ts)

trimEdges:20
**entry** · `in 0` · `out 1`
calls: [isTrailingEdge](38-Anatomy.GovLab-Docs#file-docs-core-selectors-markdown-selector-ts)
called by: none

pathSpanAt:59
**entry** · `in 0` · `out 1`
calls: [isProsePath](38-Anatomy.GovLab-Docs#file-docs-core-selectors-markdown-selector-ts)
called by: none

PATH_EXTENSIONS:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EDGE_PUNCT:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

INLINE_SPACE:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RELATIVE_PREFIXES:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SCHEME_MARKER:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PACKAGE_MARK:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SEPARATOR:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DOT:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DOUBLE_DOT:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

char:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

end:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

dot:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

nextToken:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

token:60
**isolated** · `in 0` · `out 0`
calls: none
called by: none

raw:61
**isolated** · `in 0` · `out 0`
calls: none
called by: none

trimmed:62
**isolated** · `in 0` · `out 0`
calls: none
called by: none

start:66
**isolated** · `in 0` · `out 0`
calls: none
called by: none

spans:71
**isolated** · `in 0` · `out 0`
calls: none
called by: none

at:72
**isolated** · `in 0` · `out 0`
calls: none
called by: none

found:74
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 323 steps

### Syntax kinds

identifier 139

property_identifier 42

member_expression 37

arguments 32

lexical_declaration 29

variable_declarator 29

call_expression 29

string 25

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

escape_sequence 1

readonly_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.e1c1d42f2f8f8bbc792d58f9d229bf6699fe93c50b94401383a9323a6c169e60.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [selectors](#folder-docs-core-selectors)

## metadata.selector.ts

- Subject: metadata
- Concern: selector
- Layer: application

### Stats

Files 1

Lines of code 29

Blank lines 6

Bytes 1652

Definitions 13

Exported 10

Callable 4

Call edges 0

isolated flow 11

leaf flow 2

Findings no anomalies

docStem:24
**leaf** · `in 1` · `out 0`
calls: none
called by: [locationEntryOf](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-document-analyzer-ts)

stemParts:30
**leaf** · `in 1` · `out 0`
calls: none
called by: [locationEntryOf](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-document-analyzer-ts)

POSIX_SEPARATOR:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EXTENSION_DOT:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DEFAULT_PROFILE:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

spineProfileFor:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ harnessRoot }:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

profile:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

docBasename:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

filename:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

suffix:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

bare:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

dot:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 171 steps

### Syntax kinds

identifier 71

property_identifier 28

member_expression 19

lexical_declaration 14

variable_declarator 14

binary_expression 13

call_expression 13

arguments 13

### Once only

program 1

array 1

spread_element 1

object_pattern 1

shorthand_property_identifier_pattern 1

if_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.e4b8a8f1ce9d62f5f0a93a95dc9aade16ecaefdf12ce2b9fb2b47acbd1a8a81c.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [selectors](#folder-docs-core-selectors)

## program.selector.ts

- Subject: program
- Concern: selector
- Layer: application

### Stats

Files 1

Lines of code 13

Blank lines 2

Bytes 427

Definitions 2

Exported 1

Callable 1

Call edges 0

isolated flow 1

leaf flow 1

Findings no anomalies

inPackageSources:5
**leaf** · `in 1` · `out 0`
calls: none
called by: [detectProtocol](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-orchestration-analyzer-ts)

DECLARATION_SUFFIX:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 42 steps

### Syntax kinds

identifier 14

member_expression 8

property_identifier 8

call_expression 6

arguments 6

string 4

string_fragment 3

required_parameter 3

### Once only

program 1

import_statement 1

import_clause 1

export_statement 1

function_expression 1

predefined_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.d15517290e740344f8d97581a7cb1c3fdaecbebcb42319030ae5db0b316771fa.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [selectors](#folder-docs-core-selectors)

## record.selector.ts

- Subject: record
- Concern: selector
- Layer: application

### Stats

Files 1

Lines of code 20

Blank lines 5

Bytes 1062

Definitions 6

Exported 6

Callable 5

Call edges 1

isolated flow 3

leaf flow 2

entry flow 1

Findings no anomalies

isNonEmptyStringArray:23
**leaf** · `in 4` · `out 0`
calls: none
called by: [contractErrors](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-grammar-plugin-ts), [principleErrors](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-principle-plugin-ts), [validate](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-quality-plugin-ts), [coversErrors](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-surface-plugin-ts)

arrayField:14
**leaf** · `in 3` · `out 0`
calls: none
called by: [gapsOf](38-Anatomy.GovLab-Docs#file-docs-core-formatters-coverage-formatter-ts), [assignCatalogFields](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-catalog-plugin-ts), [hasDomain](38-Anatomy.GovLab-Docs#file-docs-core-registries-manifest-registry-ts)

recordField:4
**entry** · `in 0` · `out 1`
calls: [isPlainRecord](38-Anatomy.GovLab-Docs#file-docs-core-predicates-record-predicate-ts)
called by: none

stringField:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

value:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

stringsOf:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 112 steps

### Syntax kinds

identifier 50

type_annotation 12

required_parameter 10

predefined_type 10

lexical_declaration 8

variable_declarator 8

formal_parameters 7

call_expression 7

### Once only

program 1

number 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.7105272946690c97424755606486bf400ab72806291999547e10d2b335c2f33b.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [selectors](#folder-docs-core-selectors)

## surface.selector.ts

- Subject: surface
- Concern: selector
- Layer: application

### Stats

Files 1

Lines of code 104

Blank lines 9

Bytes 4211

Definitions 18

Exported 3

Callable 10

Call edges 11

isolated flow 9

entry flow 3

leaf flow 3

relay flow 3

Findings no anomalies

returnedApiFromObject:68
**leaf** · `in 2` · `out 0`
calls: none
called by: [collectReturnedApi](38-Anatomy.GovLab-Docs#file-docs-core-selectors-surface-selector-ts), [visit](38-Anatomy.GovLab-Docs#file-docs-core-selectors-surface-selector-ts)

resolveFn:39
**relay** · `in 1` · `out 2`
calls: [firstDeclaration](38-Anatomy.GovLab-Docs#file-docs-core-selectors-code-typescript-selector-ts), [functionOf](38-Anatomy.GovLab-Docs#file-docs-core-selectors-code-typescript-selector-ts)
called by: [assignmentTarget](38-Anatomy.GovLab-Docs#file-docs-core-selectors-surface-selector-ts)

collectReturnedApi:100
**relay** · `in 1` · `out 2`
calls: [returnedApiFromObject](38-Anatomy.GovLab-Docs#file-docs-core-selectors-surface-selector-ts), [returnsInBlock](38-Anatomy.GovLab-Docs#file-docs-core-selectors-surface-selector-ts)
called by: [#walkFunctionBody](38-Anatomy.GovLab-Docs#file-docs-core-factories-graph-typescript-factory-ts)

assignmentTarget:44
**relay** · `in 1` · `out 1`
calls: [resolveFn](38-Anatomy.GovLab-Docs#file-docs-core-selectors-surface-selector-ts)
called by: [propTarget](38-Anatomy.GovLab-Docs#file-docs-core-selectors-surface-selector-ts)

throughIdentifier:6
**leaf** · `in 1` · `out 0`
calls: none
called by: [unwrapToLiteral](38-Anatomy.GovLab-Docs#file-docs-core-selectors-surface-selector-ts)

returnsInBlock:84
**leaf** · `in 1` · `out 0`
calls: none
called by: [collectReturnedApi](38-Anatomy.GovLab-Docs#file-docs-core-selectors-surface-selector-ts)

propTarget:54
**entry** · `in 0` · `out 3`
calls: [firstDeclaration](38-Anatomy.GovLab-Docs#file-docs-core-selectors-code-typescript-selector-ts), [functionOf](38-Anatomy.GovLab-Docs#file-docs-core-selectors-code-typescript-selector-ts), [assignmentTarget](38-Anatomy.GovLab-Docs#file-docs-core-selectors-surface-selector-ts)
called by: none

visit:86
**entry** · `in 0` · `out 2`
calls: [isFunctionLike](38-Anatomy.GovLab-Docs#file-docs-core-predicates-code-typescript-predicate-ts), [returnedApiFromObject](38-Anatomy.GovLab-Docs#file-docs-core-selectors-surface-selector-ts)
called by: none

unwrapToLiteral:15
**entry** · `in 0` · `out 1`
calls: [throughIdentifier](38-Anatomy.GovLab-Docs#file-docs-core-selectors-surface-selector-ts)
called by: none

decl:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

objectLiteralOf:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

inner:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

symbol:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

value:62
**isolated** · `in 0` · `out 0`
calls: none
called by: none

target:75
**isolated** · `in 0` · `out 0`
calls: none
called by: none

out:85
**isolated** · `in 0` · `out 0`
calls: none
called by: none

seen:104
**isolated** · `in 0` · `out 0`
calls: none
called by: none

obj:111
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 491 steps

### Syntax kinds

identifier 210

property_identifier 61

member_expression 53

arguments 43

call_expression 42

type_annotation 33

type_identifier 32

nested_type_identifier 24

### Once only

program 1

subscript_expression 1

undefined 1

for_in_statement 1

arrow_function 1

spread_element 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.08fcd71f93a8b5486e347f1a23b5198ea7aed6f9ab1ddabfde82dfc41ebbad8b.generated.txt)

[root](#folder-docs) [core](#folder-docs-core)

## stores

A **concern** on the **application** layer holding **1** file, **30** lines of code, **12** definitions and **0** call edges.

### Stats

Files 1

Lines of code 30

Blank lines 8

Bytes 919

Definitions 12

Exported 12

Callable 7

Call edges 0

isolated flow 12

Findings no anomalies

the folder's walk 97 steps

### Files

[graph.store.ts](#file-docs-core-stores-graph-store-ts)

- Subject: graph
- Concern: store
- Layer: application
- 30 lines of code
- 12 definitions
- 0 call edges

[root](#folder-docs) [core](#folder-docs-core) [stores](#folder-docs-core-stores)

## graph.store.ts

- Subject: graph
- Concern: store
- Layer: application

### Stats

Files 1

Lines of code 30

Blank lines 8

Bytes 919

Definitions 12

Exported 12

Callable 7

Call edges 0

isolated flow 12

Findings no anomalies

GraphStore:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

#nodes:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

#edges:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

#visited:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

#unresolved:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

unresolved:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

bumpUnresolved:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

addNode:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pushEdge:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

hasVisited:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

markVisited:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

result:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 97 steps

### Syntax kinds

property_identifier 17

member_expression 17

identifier 15

private_property_identifier 13

type_annotation 12

predefined_type 10

this 9

arguments 8

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

string 1

string_fragment 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.5dc25b3bfd71aa1e7324c07cd3e6729dcd05f86133ae349e706b3b9af523cb00.generated.txt)

[root](#folder-docs) [core](#folder-docs-core)

## validators

A **concern** on the **processing** layer holding **14** files, **835** lines of code, **171** definitions and **109** call edges.

### Stats

Files 14

Lines of code 835

Blank lines 79

Bytes 36114

Definitions 171

Exported 53

Callable 73

Call edges 109

isolated flow 106

relay flow 38

entry flow 15

leaf flow 12

Findings no anomalies

the folder's walk 3426 steps

### Files

[barrel.validator.ts](#file-docs-core-validators-barrel-validator-ts)

- Subject: barrel
- Concern: validator
- Layer: processing
- 19 lines of code
- 3 definitions
- 3 call edges

[diagram.validator.ts](#file-docs-core-validators-diagram-validator-ts)

- Subject: diagram
- Concern: validator
- Layer: processing
- 44 lines of code
- 9 definitions
- 7 call edges

[document.validator.ts](#file-docs-core-validators-document-validator-ts)

- Subject: document
- Concern: validator
- Layer: processing
- 48 lines of code
- 14 definitions
- 1 call edges

[figure.validator.ts](#file-docs-core-validators-figure-validator-ts)

- Subject: figure
- Concern: validator
- Layer: processing
- 12 lines of code
- 2 definitions
- 1 call edges

[filename.validator.ts](#file-docs-core-validators-filename-validator-ts)

- Subject: filename
- Concern: validator
- Layer: processing
- 34 lines of code
- 9 definitions
- 2 call edges

[governance.validator.ts](#file-docs-core-validators-governance-validator-ts)

- Subject: governance
- Concern: validator
- Layer: processing
- 47 lines of code
- 8 definitions
- 5 call edges

[location.validator.ts](#file-docs-core-validators-location-validator-ts)

- Subject: location
- Concern: validator
- Layer: processing
- 37 lines of code
- 6 definitions
- 4 call edges

[manifest.prose.validator.ts](#file-docs-core-validators-manifest-prose-validator-ts)

- Subject: manifest
- Concern: validator
- Variant: prose
- Layer: processing
- 121 lines of code
- 17 definitions
- 22 call edges

[manifest.validator.ts](#file-docs-core-validators-manifest-validator-ts)

- Subject: manifest
- Concern: validator
- Layer: processing
- 101 lines of code
- 18 definitions
- 17 call edges

[metadata.validator.ts](#file-docs-core-validators-metadata-validator-ts)

- Subject: metadata
- Concern: validator
- Layer: processing
- 96 lines of code
- 23 definitions
- 9 call edges

[package.validator.ts](#file-docs-core-validators-package-validator-ts)

- Subject: package
- Concern: validator
- Layer: processing
- 51 lines of code
- 16 definitions
- 3 call edges

[readme.validator.ts](#file-docs-core-validators-readme-validator-ts)

- Subject: readme
- Concern: validator
- Layer: processing
- 49 lines of code
- 6 definitions
- 9 call edges

[reference.validator.ts](#file-docs-core-validators-reference-validator-ts)

- Subject: reference
- Concern: validator
- Layer: processing
- 118 lines of code
- 25 definitions
- 16 call edges

[section.validator.ts](#file-docs-core-validators-section-validator-ts)

- Subject: section
- Concern: validator
- Layer: processing
- 58 lines of code
- 15 definitions
- 10 call edges

[root](#folder-docs) [core](#folder-docs-core) [validators](#folder-docs-core-validators)

## barrel.validator.ts

- Subject: barrel
- Concern: validator
- Layer: processing

### Stats

Files 1

Lines of code 19

Blank lines 1

Bytes 1024

Definitions 3

Exported 3

Callable 1

Call edges 3

isolated flow 2

relay flow 1

Findings no anomalies

analyzabilityMessages:7
**relay** · `in 1` · `out 3`
calls: [entryUndeclared](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-package-strings-ts), [declaredEntries](38-Anatomy.GovLab-Docs#file-docs-core-loaders-manifest-loader-ts), [resolveSourceBarrels](38-Anatomy.GovLab-Docs#file-docs-core-resolvers-barrel-resolver-ts)
called by: [checkOneModule](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-document-coordinator-ts)

at:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

unresolved:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 78 steps

### Syntax kinds

identifier 35

member_expression 11

property_identifier 11

import_specifier 8

call_expression 7

arguments 7

string 6

string_fragment 6

### Once only

program 1

export_statement 1

function_expression 1

type_identifier 1

array_type 1

arrow_function 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.2fb9ecaf4229709039f404bafb2b1dcda7c4fe8a054c0745fc78abcfc72ef2c7.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [validators](#folder-docs-core-validators)

## diagram.validator.ts

- Subject: diagram
- Concern: validator
- Layer: processing

### Stats

Files 1

Lines of code 44

Blank lines 3

Bytes 2120

Definitions 9

Exported 6

Callable 4

Call edges 7

isolated flow 5

relay flow 2

entry flow 1

leaf flow 1

Findings no anomalies

check:31
**relay** · `in 2` · `out 5`
calls: [parserUnavailable](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-diagram-strings-ts), [createMermaidParser](38-Anatomy.GovLab-Docs#file-docs-core-adapters-diagram-adapter-ts), [mermaidBlocks](38-Anatomy.GovLab-Docs#file-docs-core-parsers-diagram-parser-ts), [print](38-Anatomy.GovLab-Docs#file-docs-core-reporters-base-reporter-ts), [parseBlocks](38-Anatomy.GovLab-Docs#file-docs-core-validators-diagram-validator-ts)
called by: [coreErrors](38-Anatomy.GovLab-Docs#file-docs-core-plugins-manifest-readme-plugin-ts), [matchesQuery](38-Anatomy.GovLab-Docs#file-docs-core-registries-manifest-registry-ts)

parseBlocks:8
**relay** · `in 2` · `out 1`
calls: [mermaidBlocks](38-Anatomy.GovLab-Docs#file-docs-core-parsers-diagram-parser-ts)
called by: [check](38-Anatomy.GovLab-Docs#file-docs-core-validators-diagram-validator-ts), [validateCharts](38-Anatomy.GovLab-Docs#file-docs-core-validators-diagram-validator-ts)

createMermaidChecker:28
**leaf** · `in 1` · `out 0`
calls: none
called by: [constructor](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-validation-coordinator-ts)

validateCharts:16
**entry** · `in 0` · `out 1`
calls: [parseBlocks](38-Anatomy.GovLab-Docs#file-docs-core-validators-diagram-validator-ts)
called by: none

findings:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

message:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

hardening:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

state:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parser:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 180 steps

### Syntax kinds

identifier 68

property_identifier 30

member_expression 18

call_expression 14

arguments 14

import_specifier 11

lexical_declaration 9

variable_declarator 9

### Once only

program 1

ternary_expression 1

null 1

shorthand_property_identifier 1

object_type 1

method_definition 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.24bd692075c7b33016aa524bd1f938907700d89936f570c96f39e033052c32cb.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [validators](#folder-docs-core-validators)

## document.validator.ts

- Subject: document
- Concern: validator
- Layer: processing

### Stats

Files 1

Lines of code 48

Blank lines 5

Bytes 2119

Definitions 14

Exported 5

Callable 4

Call edges 1

isolated flow 12

entry flow 1

leaf flow 1

Findings no anomalies

validateSpine:40
**leaf** · `in 1` · `out 0`
calls: none
called by: [spineFindings](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-document-analyzer-ts)

missingFields:31
**entry** · `in 0` · `out 1`
calls: [missingFrontmatterField](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-document-strings-ts)
called by: none

TITLE_PREFIX:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SETEXT_CHAR:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

isSetextUnderline:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

titleDefect:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lines:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

at:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

first:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

setext:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ requireFrontmatter = true, requireTitle = true }:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

frontmatter:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fieldDefects:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

title:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 191 steps

### Syntax kinds

identifier 80

property_identifier 24

binary_expression 17

string 15

member_expression 15

lexical_declaration 14

variable_declarator 14

type_annotation 13

### Once only

program 1

for_in_statement 1

false 1

union_type 1

literal_type 1

while_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.d0c4589b29478231f89aa988710a7e138bac002e0fe2f667a2d1b17fab674323.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [validators](#folder-docs-core-validators)

## figure.validator.ts

- Subject: figure
- Concern: validator
- Layer: processing

### Stats

Files 1

Lines of code 12

Blank lines 1

Bytes 578

Definitions 2

Exported 2

Callable 1

Call edges 1

isolated flow 1

relay flow 1

Findings no anomalies

staleChartsMessages:7
**relay** · `in 1` · `out 1`
calls: [chartsStale](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-package-strings-ts)
called by: [checkOneModule](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-document-coordinator-ts)

charts:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 43 steps

### Syntax kinds

identifier 19

string 7

string_fragment 7

import_statement 5

import_clause 5

named_imports 5

import_specifier 5

call_expression 5

### Once only

program 1

export_statement 1

function_expression 1

formal_parameters 1

type_identifier 1

array_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.21146b18c6b512b5963102f647784e47c21960da6d4e4186cf54aae00509c4e6.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [validators](#folder-docs-core-validators)

## filename.validator.ts

- Subject: filename
- Concern: validator
- Layer: processing

### Stats

Files 1

Lines of code 34

Blank lines 3

Bytes 1579

Definitions 9

Exported 3

Callable 2

Call edges 2

isolated flow 7

entry flow 2

Findings no anomalies

directiveCheck:7
**entry** · `in 0` · `out 1`
calls: [nonActivityConcern](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-document-strings-ts)
called by: none

docName:26
**entry** · `in 0` · `out 1`
calls: [missingSubject](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-document-strings-ts)
called by: none

VERB_JOIN:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ELLIPSIS:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

verb:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

verbSegment:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

detail:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ form }:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

checked:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 140 steps

### Syntax kinds

identifier 50

property_identifier 37

member_expression 23

pair 14

string 13

string_fragment 11

lexical_declaration 9

variable_declarator 9

### Once only

program 1

subscript_expression 1

shorthand_property_identifier 1

export_statement 1

array_type 1

object_pattern 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.56d76e0b83632436762a22ccbf8415cb11fb55051198f1ecb9f5fa6014993586.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [validators](#folder-docs-core-validators)

## governance.validator.ts

- Subject: governance
- Concern: validator
- Layer: processing

### Stats

Files 1

Lines of code 47

Blank lines 5

Bytes 1971

Definitions 8

Exported 6

Callable 5

Call edges 5

isolated flow 3

relay flow 3

leaf flow 2

Findings no anomalies

principleFindings:16
**relay** · `in 1` · `out 3`
calls: [conflictingPrinciples](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-governance-strings-ts), [unresolvedPrinciple](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-governance-strings-ts), [conflictIds](38-Anatomy.GovLab-Docs#file-docs-core-validators-governance-validator-ts)
called by: [governPrinciples](38-Anatomy.GovLab-Docs#file-docs-core-validators-governance-validator-ts)

governPrinciples:30
**relay** · `in 1` · `out 1`
calls: [principleFindings](38-Anatomy.GovLab-Docs#file-docs-core-validators-governance-validator-ts)
called by: [createModuleDocs](38-Anatomy.GovLab-Docs#file-docs-core-factories-document-factory-ts)

governConcepts:41
**relay** · `in 1` · `out 1`
calls: [unresolvedConcept](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-governance-strings-ts)
called by: [createModuleDocs](38-Anatomy.GovLab-Docs#file-docs-core-factories-document-factory-ts)

conflictIds:9
**leaf** · `in 1` · `out 0`
calls: none
called by: [principleFindings](38-Anatomy.GovLab-Docs#file-docs-core-validators-governance-validator-ts)

ontologyDuplicateFindings:37
**leaf** · `in 1` · `out 0`
calls: none
called by: [createModuleDocs](38-Anatomy.GovLab-Docs#file-docs-core-factories-document-factory-ts)

principles:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

declared:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ids:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 208 steps

### Syntax kinds

identifier 80

property_identifier 29

member_expression 23

arguments 20

call_expression 19

required_parameter 17

type_annotation 16

type_identifier 13

### Once only

program 1

optional_chain 1

new_expression 1

number 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.6256df59b44684a4af4dd08ec68e6887811f5dc3c335082876d76d6eaa026f49.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [validators](#folder-docs-core-validators)

## location.validator.ts

- Subject: location
- Concern: validator
- Layer: processing

### Stats

Files 1

Lines of code 37

Blank lines 2

Bytes 1725

Definitions 6

Exported 3

Callable 2

Call edges 4

isolated flow 4

entry flow 1

relay flow 1

Findings no anomalies

locationDefects:9
**relay** · `in 1` · `out 1`
calls: [offLocation](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-location-strings-ts)
called by: [docLocation](38-Anatomy.GovLab-Docs#file-docs-core-validators-location-validator-ts)

docLocation:27
**entry** · `in 0` · `out 3`
calls: [boundaryMisplaced](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-location-strings-ts), [isBoundaryFilename](38-Anatomy.GovLab-Docs#file-docs-core-predicates-document-predicate-ts), [locationDefects](38-Anatomy.GovLab-Docs#file-docs-core-validators-location-validator-ts)
called by: none

parts:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

expected:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

filename:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rootPrefix:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 141 steps

### Syntax kinds

identifier 56

property_identifier 35

member_expression 24

pair 11

string 10

string_fragment 10

import_specifier 9

call_expression 9

### Once only

program 1

predefined_type 1

subscript_expression 1

spread_element 1

export_statement 1

ternary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.917b7cbecd72e267f5e8bdb8da6136d55b9d75519838853ef85e32216e160938.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [validators](#folder-docs-core-validators)

## manifest.prose.validator.ts

- Subject: manifest
- Concern: validator
- Variant: prose
- Layer: processing

### Stats

Files 1

Lines of code 121

Blank lines 10

Bytes 5280

Definitions 17

Exported 8

Callable 10

Call edges 22

isolated flow 8

relay flow 7

entry flow 2

Findings no anomalies

pathFindings:46
**relay** · `in 2` · `out 4`
calls: [missingTarget](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-reference-strings-ts), [symbolDrift](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-reference-strings-ts), [symbolDriftIn](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-drift-analyzer-ts), [brokenPathsIn](38-Anatomy.GovLab-Docs#file-docs-core-validators-manifest-prose-validator-ts)
called by: [governManifest](38-Anatomy.GovLab-Docs#file-docs-core-validators-manifest-prose-validator-ts), [sectionFindings](38-Anatomy.GovLab-Docs#file-docs-core-validators-manifest-prose-validator-ts)

textFindings:39
**relay** · `in 2` · `out 3`
calls: [historySmell](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-governance-strings-ts), [conventionHits](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-markdown-analyzer-ts), [bannedLanguage](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-vocabulary-analyzer-ts)
called by: [governManifest](38-Anatomy.GovLab-Docs#file-docs-core-validators-manifest-prose-validator-ts), [sectionFindings](38-Anatomy.GovLab-Docs#file-docs-core-validators-manifest-prose-validator-ts)

brokenPathsIn:23
**relay** · `in 1` · `out 4`
calls: [cleanTarget](38-Anatomy.GovLab-Docs#file-docs-core-normalizers-reference-normalizer-ts), [pathReferences](38-Anatomy.GovLab-Docs#file-docs-core-parsers-location-parser-ts), [isExternalTarget](38-Anatomy.GovLab-Docs#file-docs-core-predicates-reference-predicate-ts), [targetExists](38-Anatomy.GovLab-Docs#file-docs-core-resolvers-source-resolver-ts)
called by: [pathFindings](38-Anatomy.GovLab-Docs#file-docs-core-validators-manifest-prose-validator-ts)

sectionFindings:80
**relay** · `in 1` · `out 4`
calls: [hardcodedCount](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-governance-strings-ts), [hardcodedCounts](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-text-analyzer-ts), [pathFindings](38-Anatomy.GovLab-Docs#file-docs-core-validators-manifest-prose-validator-ts), [textFindings](38-Anatomy.GovLab-Docs#file-docs-core-validators-manifest-prose-validator-ts)
called by: [docFindings](38-Anatomy.GovLab-Docs#file-docs-core-validators-manifest-prose-validator-ts)

governManifest:59
**relay** · `in 1` · `out 2`
calls: [pathFindings](38-Anatomy.GovLab-Docs#file-docs-core-validators-manifest-prose-validator-ts), [textFindings](38-Anatomy.GovLab-Docs#file-docs-core-validators-manifest-prose-validator-ts)
called by: [createModuleDocs](38-Anatomy.GovLab-Docs#file-docs-core-factories-document-factory-ts)

docFindings:109
**relay** · `in 1` · `out 1`
calls: [sectionFindings](38-Anatomy.GovLab-Docs#file-docs-core-validators-manifest-prose-validator-ts)
called by: [governDeclaredDocs](38-Anatomy.GovLab-Docs#file-docs-core-validators-manifest-prose-validator-ts)

governDeclaredDocs:125
**relay** · `in 1` · `out 1`
calls: [docFindings](38-Anatomy.GovLab-Docs#file-docs-core-validators-manifest-prose-validator-ts)
called by: [createModuleDocs](38-Anatomy.GovLab-Docs#file-docs-core-factories-document-factory-ts)

hostCouplingIn:33
**entry** · `in 0` · `out 2`
calls: [unquote](38-Anatomy.GovLab-Docs#file-docs-core-normalizers-reference-normalizer-ts), [pathReferences](38-Anatomy.GovLab-Docs#file-docs-core-parsers-location-parser-ts)
called by: none

safeDocLocation:93
**entry** · `in 0` · `out 1`
calls: [declaredDocLocation](38-Anatomy.GovLab-Docs#file-docs-core-resolvers-location-resolver-ts)
called by: none

{ docs }:64
**isolated** · `in 0` · `out 0`
calls: none
called by: none

coupled:70
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fragment:85
**isolated** · `in 0` · `out 0`
calls: none
called by: none

docDirOf:104
**isolated** · `in 0` · `out 0`
calls: none
called by: none

location:105
**isolated** · `in 0` · `out 0`
calls: none
called by: none

docDir:110
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lead:114
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ documents }:129
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 484 steps

### Syntax kinds

identifier 206

property_identifier 58

call_expression 51

arguments 51

member_expression 41

required_parameter 39

type_annotation 35

import_specifier 26

### Once only

program 1

array_pattern 1

try_statement 1

catch_clause 1

throw_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.21f7cd969b683f6d2e90e8e7b158c09ba30bf3bb6c6ca26ceb3a655a10a7084f.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [validators](#folder-docs-core-validators)

## manifest.validator.ts

- Subject: manifest
- Concern: validator
- Layer: processing

### Stats

Files 1

Lines of code 101

Blank lines 11

Bytes 4075

Definitions 18

Exported 1

Callable 10

Call edges 17

isolated flow 9

relay flow 7

leaf flow 2

Findings no anomalies

coreFieldErrors:79
**relay** · `in 1` · `out 5`
calls: [isNonEmptyString](38-Anatomy.GovLab-Docs#file-docs-core-predicates-readme-predicate-ts), [capabilitiesErrors](38-Anatomy.GovLab-Docs#file-docs-core-validators-manifest-validator-ts), [ecosystemErrors](38-Anatomy.GovLab-Docs#file-docs-core-validators-manifest-validator-ts), [maturityErrors](38-Anatomy.GovLab-Docs#file-docs-core-validators-manifest-validator-ts), [relationshipErrors](38-Anatomy.GovLab-Docs#file-docs-core-validators-manifest-validator-ts)
called by: [validateManifest](38-Anatomy.GovLab-Docs#file-docs-core-validators-manifest-validator-ts)

validateManifest:99
**relay** · `in 1` · `out 4`
calls: [isPlainRecord](38-Anatomy.GovLab-Docs#file-docs-core-predicates-record-predicate-ts), [coreFieldErrors](38-Anatomy.GovLab-Docs#file-docs-core-validators-manifest-validator-ts), [keyErrors](38-Anatomy.GovLab-Docs#file-docs-core-validators-manifest-validator-ts), [visibilityErrors](38-Anatomy.GovLab-Docs#file-docs-core-validators-manifest-validator-ts)
called by: [validateAll](38-Anatomy.GovLab-Docs#file-docs-core-registries-manifest-registry-ts)

isRelationshipArray:25
**relay** · `in 1` · `out 3`
calls: [isNonEmptyString](38-Anatomy.GovLab-Docs#file-docs-core-predicates-readme-predicate-ts), [isNonEmptyString](38-Anatomy.GovLab-Docs#file-docs-core-predicates-readme-predicate-ts), [isPlainRecord](38-Anatomy.GovLab-Docs#file-docs-core-predicates-record-predicate-ts)
called by: [relationshipErrors](38-Anatomy.GovLab-Docs#file-docs-core-validators-manifest-validator-ts)

keyErrors:89
**relay** · `in 1` · `out 2`
calls: [computedField](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-manifest-strings-ts), [unknownKey](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-manifest-strings-ts)
called by: [validateManifest](38-Anatomy.GovLab-Docs#file-docs-core-validators-manifest-validator-ts)

visibilityErrors:38
**relay** · `in 1` · `out 1`
calls: [isPlainRecord](38-Anatomy.GovLab-Docs#file-docs-core-predicates-record-predicate-ts)
called by: [validateManifest](38-Anatomy.GovLab-Docs#file-docs-core-validators-manifest-validator-ts)

ecosystemErrors:68
**relay** · `in 1` · `out 1`
calls: [isNonEmptyString](38-Anatomy.GovLab-Docs#file-docs-core-predicates-readme-predicate-ts)
called by: [coreFieldErrors](38-Anatomy.GovLab-Docs#file-docs-core-validators-manifest-validator-ts)

relationshipErrors:73
**relay** · `in 1` · `out 1`
calls: [isRelationshipArray](38-Anatomy.GovLab-Docs#file-docs-core-validators-manifest-validator-ts)
called by: [coreFieldErrors](38-Anatomy.GovLab-Docs#file-docs-core-validators-manifest-validator-ts)

capabilitiesErrors:55
**leaf** · `in 1` · `out 0`
calls: none
called by: [coreFieldErrors](38-Anatomy.GovLab-Docs#file-docs-core-validators-manifest-validator-ts)

maturityErrors:63
**leaf** · `in 1` · `out 0`
calls: none
called by: [coreFieldErrors](38-Anatomy.GovLab-Docs#file-docs-core-validators-manifest-validator-ts)

REQUIRED_TEXT_FIELDS:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

OPTIONAL_FLAG_TYPES:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

allowedKeys:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ visibility }:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

flagErrors:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ capabilities }:56
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ maturity }:64
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ ecosystem }:69
**isolated** · `in 0` · `out 0`
calls: none
called by: none

allowed:90
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 363 steps

### Syntax kinds

identifier 155

arguments 43

call_expression 41

member_expression 32

property_identifier 32

type_annotation 24

array 22

required_parameter 20

### Once only

program 1

export_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.2385dbd1cfd16dd4d1e258fef01da2bdd62a12a8cfa00c98a7b170097f33b432.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [validators](#folder-docs-core-validators)

## metadata.validator.ts

- Subject: metadata
- Concern: validator
- Layer: processing

### Stats

Files 1

Lines of code 96

Blank lines 7

Bytes 3828

Definitions 23

Exported 5

Callable 6

Call edges 9

isolated flow 17

entry flow 3

leaf flow 2

relay flow 1

Findings no anomalies

everyChar:20
**leaf** · `in 2` · `out 0`
calls: none
called by: [typeDefect](38-Anatomy.GovLab-Docs#file-docs-core-validators-metadata-validator-ts), [typeDefect](38-Anatomy.GovLab-Docs#file-docs-core-validators-metadata-validator-ts)

frontmatterSchema:85
**leaf** · `in 2` · `out 0`
calls: none
called by: [agentSchemaFindings](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-document-analyzer-ts), [structuralFindings](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-document-analyzer-ts)

itemsDefects:49
**relay** · `in 1` · `out 2`
calls: [invalidList](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-document-strings-ts), [invalidListEntry](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-document-strings-ts)
called by: [fieldDefects](38-Anatomy.GovLab-Docs#file-docs-core-validators-metadata-validator-ts)

typeDefect:36
**entry** · `in 0` · `out 5`
calls: [invalidBoolean](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-document-strings-ts), [invalidInteger](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-document-strings-ts), [invalidKebab](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-document-strings-ts), [everyChar](38-Anatomy.GovLab-Docs#file-docs-core-validators-metadata-validator-ts), [everyChar](38-Anatomy.GovLab-Docs#file-docs-core-validators-metadata-validator-ts)
called by: none

isKebabChar:32
**entry** · `in 0` · `out 1`
calls: [isAsciiLower](38-Anatomy.GovLab-Docs#file-docs-core-predicates-character-predicate-ts)
called by: none

fieldDefects:72
**entry** · `in 0` · `out 1`
calls: [itemsDefects](38-Anatomy.GovLab-Docs#file-docs-core-validators-metadata-validator-ts)
called by: none

LIST_SEPARATOR:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SAMPLE_SIZE:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

KEBAB_JOIN:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BOOLEAN_VALUES:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

allowed:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

entries:56
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sample:58
**isolated** · `in 0` · `out 0`
calls: none
called by: none

known:61
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ source, field, value, spec }:73
**isolated** · `in 0` · `out 0`
calls: none
called by: none

line:74
**isolated** · `in 0` · `out 0`
calls: none
called by: none

enumDefects:75
**isolated** · `in 0` · `out 0`
calls: none
called by: none

typeError:79
**isolated** · `in 0` · `out 0`
calls: none
called by: none

typeDefects:80
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ fields }:89
**isolated** · `in 0` · `out 0`
calls: none
called by: none

missing:90
**isolated** · `in 0` · `out 0`
calls: none
called by: none

invalid:98
**isolated** · `in 0` · `out 0`
calls: none
called by: none

spec:99
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 375 steps

### Syntax kinds

identifier 156

arguments 33

property_identifier 33

call_expression 32

lexical_declaration 25

variable_declarator 25

type_annotation 23

member_expression 21

### Once only

program 1

generic_type 1

type_arguments 1

new_expression 1

function_type 1

for_in_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.82eff30b97917560ba01ad3cb5af10238eda29a273fa7af015c033d03fe910d0.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [validators](#folder-docs-core-validators)

## package.validator.ts

- Subject: package
- Concern: validator
- Layer: processing

### Stats

Files 1

Lines of code 51

Blank lines 5

Bytes 2192

Definitions 16

Exported 4

Callable 4

Call edges 3

isolated flow 14

entry flow 1

relay flow 1

Findings no anomalies

scriptTokens:38
**relay** · `in 1` · `out 1`
calls: [tokenizeCommand](38-Anatomy.GovLab-Docs#file-docs-core-lexers-shell-lexer-ts)
called by: [deadScriptRefs](38-Anatomy.GovLab-Docs#file-docs-core-validators-package-validator-ts)

deadScriptRefs:44
**entry** · `in 0` · `out 2`
calls: [isPlainRecord](38-Anatomy.GovLab-Docs#file-docs-core-predicates-record-predicate-ts), [scriptTokens](38-Anatomy.GovLab-Docs#file-docs-core-validators-package-validator-ts)
called by: none

SCRIPT_PATH_EXTENSIONS:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TOKEN_EDGES:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PATH_BREAKERS:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PATH_SEPARATOR:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FLAG_PREFIX:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SCOPE_PREFIX:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

VENDOR_PREFIX:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

trimToken:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

start:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

end:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

isScriptPath:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pkg:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

scripts:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pkgDir:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 220 steps

### Syntax kinds

identifier 92

string 31

string_fragment 31

arguments 31

call_expression 28

member_expression 20

property_identifier 20

lexical_declaration 16

### Once only

program 1

readonly_type 1

spread_element 1

export_statement 1

subscript_expression 1

undefined 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.aa1cf024018ee65b49ef07455928bfd2ca338bf42544e1bfb2170f9fc0b44741.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [validators](#folder-docs-core-validators)

## readme.validator.ts

- Subject: readme
- Concern: validator
- Layer: processing

### Stats

Files 1

Lines of code 49

Blank lines 5

Bytes 2168

Definitions 6

Exported 1

Callable 5

Call edges 9

isolated flow 2

relay flow 2

entry flow 1

leaf flow 1

Findings no anomalies

asDiscovered:17
**leaf** · `in 2` · `out 0`
calls: none
called by: [docsMessages](38-Anatomy.GovLab-Docs#file-docs-core-validators-readme-validator-ts), [ontologyMessages](38-Anatomy.GovLab-Docs#file-docs-core-validators-readme-validator-ts)

ontologyMessages:21
**relay** · `in 1` · `out 4`
calls: [conceptFinding](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-package-strings-ts), [declaredDocFinding](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-package-strings-ts), [principleFinding](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-package-strings-ts), [asDiscovered](38-Anatomy.GovLab-Docs#file-docs-core-validators-readme-validator-ts)
called by: [governanceMessages](38-Anatomy.GovLab-Docs#file-docs-core-validators-readme-validator-ts)

docsMessages:34
**relay** · `in 1` · `out 3`
calls: [docsFieldFinding](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-package-strings-ts), [docsIncomplete](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-package-strings-ts), [asDiscovered](38-Anatomy.GovLab-Docs#file-docs-core-validators-readme-validator-ts)
called by: [governanceMessages](38-Anatomy.GovLab-Docs#file-docs-core-validators-readme-validator-ts)

governanceMessages:48
**entry** · `in 0` · `out 2`
calls: [docsMessages](38-Anatomy.GovLab-Docs#file-docs-core-validators-readme-validator-ts), [ontologyMessages](38-Anatomy.GovLab-Docs#file-docs-core-validators-readme-validator-ts)
called by: none

manifestAt:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

at:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 211 steps

### Syntax kinds

identifier 87

property_identifier 37

member_expression 33

call_expression 21

arguments 21

type_annotation 15

required_parameter 14

type_identifier 11

### Once only

program 1

object 1

if_statement 1

parenthesized_expression 1

binary_expression 1

undefined 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.9ff0f005747dcb514f4b07a7b7b8e41976b733fdb4851fbd14dc1b71f618fa3b.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [validators](#folder-docs-core-validators)

## reference.validator.ts

- Subject: reference
- Concern: validator
- Layer: processing

### Stats

Files 1

Lines of code 118

Blank lines 12

Bytes 4924

Definitions 25

Exported 3

Callable 11

Call edges 16

isolated flow 15

relay flow 7

entry flow 2

leaf flow 1

Findings no anomalies

namedIn:83
**leaf** · `in 2` · `out 0`
calls: none
called by: [identDetail](38-Anatomy.GovLab-Docs#file-docs-core-validators-reference-validator-ts), [identDetail](38-Anatomy.GovLab-Docs#file-docs-core-validators-reference-validator-ts)

identDetail:91
**relay** · `in 1` · `out 5`
calls: [notDeclared](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-reference-strings-ts), [notExported](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-reference-strings-ts), [notReferenced](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-reference-strings-ts), [namedIn](38-Anatomy.GovLab-Docs#file-docs-core-validators-reference-validator-ts), [namedIn](38-Anatomy.GovLab-Docs#file-docs-core-validators-reference-validator-ts)
called by: [detailFor](38-Anatomy.GovLab-Docs#file-docs-core-validators-reference-validator-ts)

emptyDefect:75
**relay** · `in 1` · `out 2`
calls: [emptyDirectory](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-reference-strings-ts), [emptyFile](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-reference-strings-ts)
called by: [detailFor](38-Anatomy.GovLab-Docs#file-docs-core-validators-reference-validator-ts)

declaredClaims:31
**relay** · `in 1` · `out 1`
calls: [listValues](38-Anatomy.GovLab-Docs#file-docs-core-parsers-metadata-parser-ts)
called by: [claimDefects](38-Anatomy.GovLab-Docs#file-docs-core-validators-reference-validator-ts)

claimDefects:51
**relay** · `in 1` · `out 1`
calls: [declaredClaims](38-Anatomy.GovLab-Docs#file-docs-core-validators-reference-validator-ts)
called by: [refConstructs](38-Anatomy.GovLab-Docs#file-docs-core-validators-reference-validator-ts)

refConstructs:63
**relay** · `in 1` · `out 1`
calls: [claimDefects](38-Anatomy.GovLab-Docs#file-docs-core-validators-reference-validator-ts)
called by: [refScanOf](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-document-analyzer-ts)

constructFindings:114
**relay** · `in 1` · `out 1`
calls: [unknownVerbResolved](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-reference-strings-ts)
called by: [resolveRefs](38-Anatomy.GovLab-Docs#file-docs-core-validators-reference-validator-ts)

resolveRefs:125
**relay** · `in 1` · `out 1`
calls: [constructFindings](38-Anatomy.GovLab-Docs#file-docs-core-validators-reference-validator-ts)
called by: [refFindings](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-validation-coordinator-ts)

detailFor:106
**entry** · `in 0` · `out 3`
calls: [missingPath](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-reference-strings-ts), [emptyDefect](38-Anatomy.GovLab-Docs#file-docs-core-validators-reference-validator-ts), [identDetail](38-Anatomy.GovLab-Docs#file-docs-core-validators-reference-validator-ts)
called by: none

claimDefect:36
**entry** · `in 0` · `out 1`
calls: [unsatisfiedClaim](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-reference-strings-ts)
called by: none

FIRST_COLUMN:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CLAIM_KEY:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LIST_SEPARATOR:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

raw:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

satisfied:56
**isolated** · `in 0` · `out 0`
calls: none
called by: none

defect:58
**isolated** · `in 0` · `out 0`
calls: none
called by: none

scan:64
**isolated** · `in 0` · `out 0`
calls: none
called by: none

resolveIn:71
**isolated** · `in 0` · `out 0`
calls: none
called by: none

stat:76
**isolated** · `in 0` · `out 0`
calls: none
called by: none

listed:87
**isolated** · `in 0` · `out 0`
calls: none
called by: none

text:95
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ identifier, path }:96
**isolated** · `in 0` · `out 0`
calls: none
called by: none

full:107
**isolated** · `in 0` · `out 0`
calls: none
called by: none

verb:115
**isolated** · `in 0` · `out 0`
calls: none
called by: none

detail:120
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 519 steps

### Syntax kinds

identifier 224

property_identifier 55

arguments 46

call_expression 45

member_expression 41

type_annotation 37

required_parameter 34

import_specifier 26

### Once only

program 1

generic_type 1

type_arguments 1

new_expression 1

optional_chain 1

true 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.5959d941a9d3e9f842cf029c0d69bdb31997481f6d70c7089235903169331a09.generated.txt)

[root](#folder-docs) [core](#folder-docs-core) [validators](#folder-docs-core-validators)

## section.validator.ts

- Subject: section
- Concern: validator
- Layer: processing

### Stats

Files 1

Lines of code 58

Blank lines 9

Bytes 2531

Definitions 15

Exported 3

Callable 8

Call edges 10

isolated flow 7

relay flow 5

leaf flow 2

entry flow 1

Findings no anomalies

unorderedDefects:35
**relay** · `in 1` · `out 3`
calls: [firstMatch](38-Anatomy.GovLab-Docs#file-docs-core-validators-section-validator-ts), [missingDefect](38-Anatomy.GovLab-Docs#file-docs-core-validators-section-validator-ts), [namesOf](38-Anatomy.GovLab-Docs#file-docs-core-validators-section-validator-ts)
called by: [offSchema](38-Anatomy.GovLab-Docs#file-docs-core-validators-section-validator-ts)

orderedDefect:26
**relay** · `in 1` · `out 2`
calls: [missingSection](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-document-strings-ts), [sectionOutOfOrder](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-document-strings-ts)
called by: [orderedDefects](38-Anatomy.GovLab-Docs#file-docs-core-validators-section-validator-ts)

offSchema:61
**relay** · `in 1` · `out 2`
calls: [orderedDefects](38-Anatomy.GovLab-Docs#file-docs-core-validators-section-validator-ts), [unorderedDefects](38-Anatomy.GovLab-Docs#file-docs-core-validators-section-validator-ts)
called by: [sectionFindings](38-Anatomy.GovLab-Docs#file-docs-core-analyzers-document-analyzer-ts)

missingDefect:22
**relay** · `in 1` · `out 1`
calls: [missingSection](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-document-strings-ts)
called by: [unorderedDefects](38-Anatomy.GovLab-Docs#file-docs-core-validators-section-validator-ts)

orderedDefects:44
**relay** · `in 1` · `out 1`
calls: [orderedDefect](38-Anatomy.GovLab-Docs#file-docs-core-validators-section-validator-ts)
called by: [offSchema](38-Anatomy.GovLab-Docs#file-docs-core-validators-section-validator-ts)

firstMatch:13
**leaf** · `in 1` · `out 0`
calls: none
called by: [unorderedDefects](38-Anatomy.GovLab-Docs#file-docs-core-validators-section-validator-ts)

namesOf:18
**leaf** · `in 1` · `out 0`
calls: none
called by: [unorderedDefects](38-Anatomy.GovLab-Docs#file-docs-core-validators-section-validator-ts)

headings:7
**entry** · `in 0` · `out 1`
calls: [splitLines](38-Anatomy.GovLab-Docs#file-docs-core-parsers-markdown-parser-ts)
called by: none

HEADING_PREFIX:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

outOfOrder:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

defects:48
**isolated** · `in 0` · `out 0`
calls: none
called by: none

cursor:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

at:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

present:62
**isolated** · `in 0` · `out 0`
calls: none
called by: none

required:63
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 273 steps

### Syntax kinds

identifier 114

property_identifier 30

call_expression 28

arguments 28

member_expression 25

type_annotation 23

required_parameter 22

lexical_declaration 16

### Once only

program 1

spread_element 1

shorthand_property_identifier 1

for_in_statement 1

if_statement 1

else_clause 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.eba17f0d405522aba0d267009114794cf73f2d6783fc265d23616a1616620a8f.generated.txt)

[root](#folder-docs) [core](#folder-docs-core)

## visitors

A **concern** on the **processing** layer holding **1** file, **135** lines of code, **30** definitions and **5** call edges.

### Stats

Files 1

Lines of code 135

Blank lines 12

Bytes 6123

Definitions 30

Exported 30

Callable 12

Call edges 5

isolated flow 25

entry flow 5

Findings no anomalies

the folder's walk 590 steps

### Files

[code.typescript.visitor.ts](#file-docs-core-visitors-code-typescript-visitor-ts)

- Subject: code
- Concern: visitor
- Variant: typescript
- Layer: processing
- 135 lines of code
- 30 definitions
- 5 call edges

[root](#folder-docs) [core](#folder-docs-core) [visitors](#folder-docs-core-visitors)

## code.typescript.visitor.ts

- Subject: code
- Concern: visitor
- Variant: typescript
- Layer: processing

### Stats

Files 1

Lines of code 135

Blank lines 12

Bytes 6123

Definitions 30

Exported 30

Callable 12

Call edges 5

isolated flow 25

entry flow 5

Findings no anomalies

#declarationOf:40
**entry** · `in 0` · `out 1`
calls: [firstDeclaration](38-Anatomy.GovLab-Docs#file-docs-core-selectors-code-typescript-selector-ts)
called by: none

#classifyNew:45
**entry** · `in 0` · `out 1`
calls: [inPackage](38-Anatomy.GovLab-Docs#file-docs-core-predicates-code-typescript-predicate-ts)
called by: none

#classifyCall:71
**entry** · `in 0` · `out 1`
calls: [inPackage](38-Anatomy.GovLab-Docs#file-docs-core-predicates-code-typescript-predicate-ts)
called by: none

#handleIdentifierCall:120
**entry** · `in 0` · `out 1`
calls: [mkNodeId](38-Anatomy.GovLab-Docs#file-docs-core-factories-code-typescript-factory-ts)
called by: none

#handlePropertyCall:131
**entry** · `in 0` · `out 1`
calls: [nodeId](38-Anatomy.GovLab-Docs#file-docs-core-normalizers-diagram-normalizer-ts)
called by: none

CallVisitor:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

#checker:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

#program:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

#dirPosix:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

#store:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

#recognizers:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

constructor:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

walk:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

visit:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

symbol:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

#runRecognizers:58
**isolated** · `in 0` · `out 0`
calls: none
called by: none

result:61
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sym:72
**isolated** · `in 0` · `out 0`
calls: none
called by: none

decl:73
**isolated** · `in 0` · `out 0`
calls: none
called by: none

context:74
**isolated** · `in 0` · `out 0`
calls: none
called by: none

#bumpUnresolved:90
**isolated** · `in 0` · `out 0`
calls: none
called by: none

#collaborator:96
**isolated** · `in 0` · `out 0`
calls: none
called by: none

#handleInPackageCall:106
**isolated** · `in 0` · `out 0`
calls: none
called by: none

cid:107
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ child, currentId, decl, sym }:121
**isolated** · `in 0` · `out 0`
calls: none
called by: none

isLibGlobal:122
**isolated** · `in 0` · `out 0`
calls: none
called by: none

isCollaborator:123
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ child, currentId, sym }:132
**isolated** · `in 0` · `out 0`
calls: none
called by: none

obj:133
**isolated** · `in 0` · `out 0`
calls: none
called by: none

method:134
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 590 steps

### Syntax kinds

identifier 198

member_expression 99

property_identifier 98

call_expression 58

arguments 58

private_property_identifier 51

this 38

type_annotation 37

### Once only

program 1

export_statement 1

class_declaration 1

class_body 1

readonly_type 1

array_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.bf6b7126539ac587dc8833c0cdc4a877e10b0f91f1524bbd72965850745e5ad9.generated.txt)

[root](#folder-docs)

## runtime

A **container** holding **8** files, **438** lines of code, **69** definitions and **25** call edges.

### Stats

Files 8

Lines of code 438

Blank lines 43

Bytes 19543

Definitions 69

Exported 0

Callable 11

Call edges 25

isolated flow 59

entry flow 6

leaf flow 2

relay flow 2

Findings no anomalies

the folder's walk 1692 steps

### Folders

[entrypoints](#folder-docs-runtime-entrypoints)

A **concern** on the **runtime** layer holding **8** files, **438** lines of code, **69** definitions and **25** call edges.

[root](#folder-docs) [runtime](#folder-docs-runtime)

## entrypoints

A **concern** on the **runtime** layer holding **8** files, **438** lines of code, **69** definitions and **25** call edges.

### Stats

Files 8

Lines of code 438

Blank lines 43

Bytes 19543

Definitions 69

Exported 0

Callable 11

Call edges 25

isolated flow 59

entry flow 6

leaf flow 2

relay flow 2

Findings no anomalies

### Files

[coverage.entrypoint.ts](#file-docs-runtime-entrypoints-coverage-entrypoint-ts)

- Subject: coverage
- Concern: entrypoint
- Layer: runtime
- 13 lines of code
- 2 definitions
- 0 call edges

[document.entrypoint.ts](#file-docs-runtime-entrypoints-document-entrypoint-ts)

- Subject: document
- Concern: entrypoint
- Layer: runtime
- 97 lines of code
- 11 definitions
- 21 call edges

[index.entrypoint.ts](#file-docs-runtime-entrypoints-index-entrypoint-ts)

- Subject: index
- Concern: entrypoint
- Layer: runtime
- 21 lines of code
- 2 definitions
- 0 call edges

[invocation.entrypoint.ts](#file-docs-runtime-entrypoints-invocation-entrypoint-ts)

- Subject: invocation
- Concern: entrypoint
- Layer: runtime
- 67 lines of code
- 10 definitions
- 1 call edges

[manifest.entrypoint.ts](#file-docs-runtime-entrypoints-manifest-entrypoint-ts)

- Subject: manifest
- Concern: entrypoint
- Layer: runtime
- 19 lines of code
- 2 definitions
- 0 call edges

[package.entrypoint.ts](#file-docs-runtime-entrypoints-package-entrypoint-ts)

- Subject: package
- Concern: entrypoint
- Layer: runtime
- 99 lines of code
- 21 definitions
- 1 call edges

[readme.entrypoint.ts](#file-docs-runtime-entrypoints-readme-entrypoint-ts)

- Subject: readme
- Concern: entrypoint
- Layer: runtime
- 105 lines of code
- 20 definitions
- 2 call edges

[system.entrypoint.ts](#file-docs-runtime-entrypoints-system-entrypoint-ts)

- Subject: system
- Concern: entrypoint
- Layer: runtime
- 17 lines of code
- 1 definitions
- 0 call edges

[root](#folder-docs) [runtime](#folder-docs-runtime) [entrypoints](#folder-docs-runtime-entrypoints)

## coverage.entrypoint.ts

- Subject: coverage
- Concern: entrypoint
- Layer: runtime

### Stats

Files 1

Lines of code 13

Blank lines 3

Bytes 723

Definitions 2

Exported 0

Callable 0

Call edges 0

isolated flow 2

Findings no anomalies

argv:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rows:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 56 steps

### Syntax kinds

identifier 29

import_specifier 10

import_statement 7

import_clause 7

string 7

string_fragment 7

call_expression 7

arguments 7

### Once only

program 1

for_in_statement 1

statement_block 1

assignment_expression 1

ternary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.9e8569256bfd9e6befccf6e74f44309f28eff1f5fb2b7f2772a6a50eadd39c97.generated.txt)

[root](#folder-docs) [runtime](#folder-docs-runtime) [entrypoints](#folder-docs-runtime-entrypoints)

## document.entrypoint.ts

- Subject: document
- Concern: entrypoint
- Layer: runtime

### Stats

Files 1

Lines of code 97

Blank lines 6

Bytes 4051

Definitions 11

Exported 0

Callable 5

Call edges 21

isolated flow 6

entry flow 2

relay flow 2

leaf flow 1

Findings no anomalies

flagText:25
**leaf** · `in 7` · `out 0`
calls: none
called by: [newDocument](38-Anatomy.GovLab-Docs#file-docs-runtime-entrypoints-document-entrypoint-ts), [newDocument](38-Anatomy.GovLab-Docs#file-docs-runtime-entrypoints-document-entrypoint-ts), [newDocument](38-Anatomy.GovLab-Docs#file-docs-runtime-entrypoints-document-entrypoint-ts), [newDocument](38-Anatomy.GovLab-Docs#file-docs-runtime-entrypoints-document-entrypoint-ts), [newDocument](38-Anatomy.GovLab-Docs#file-docs-runtime-entrypoints-document-entrypoint-ts), [newDocument](38-Anatomy.GovLab-Docs#file-docs-runtime-entrypoints-document-entrypoint-ts), [newDocument](38-Anatomy.GovLab-Docs#file-docs-runtime-entrypoints-document-entrypoint-ts)

newDocument:53
**relay** · `in 1` · `out 8`
calls: [runNew](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-template-coordinator-ts), [flagText](38-Anatomy.GovLab-Docs#file-docs-runtime-entrypoints-document-entrypoint-ts), [flagText](38-Anatomy.GovLab-Docs#file-docs-runtime-entrypoints-document-entrypoint-ts), [flagText](38-Anatomy.GovLab-Docs#file-docs-runtime-entrypoints-document-entrypoint-ts), [flagText](38-Anatomy.GovLab-Docs#file-docs-runtime-entrypoints-document-entrypoint-ts), [flagText](38-Anatomy.GovLab-Docs#file-docs-runtime-entrypoints-document-entrypoint-ts), [flagText](38-Anatomy.GovLab-Docs#file-docs-runtime-entrypoints-document-entrypoint-ts), [flagText](38-Anatomy.GovLab-Docs#file-docs-runtime-entrypoints-document-entrypoint-ts)
called by: [run](38-Anatomy.GovLab-Docs#file-docs-runtime-entrypoints-document-entrypoint-ts)

runValidate:41
**relay** · `in 1` · `out 4`
calls: [deadScriptsFailure](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-finding-strings-ts), [strictFailure](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-finding-strings-ts), [printErr](38-Anatomy.GovLab-Docs#file-docs-core-reporters-base-reporter-ts), [printErr](38-Anatomy.GovLab-Docs#file-docs-core-reporters-base-reporter-ts)
called by: [run](38-Anatomy.GovLab-Docs#file-docs-runtime-entrypoints-document-entrypoint-ts)

run:69
**entry** · `in 0` · `out 6`
calls: [runCatalog](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-catalog-coordinator-ts), [runFix](38-Anatomy.GovLab-Docs#file-docs-core-coordinators-markdown-coordinator-ts), [indexDirectory](38-Anatomy.GovLab-Docs#file-docs-core-persistence-catalog-persistence-ts), [printErr](38-Anatomy.GovLab-Docs#file-docs-core-reporters-base-reporter-ts), [newDocument](38-Anatomy.GovLab-Docs#file-docs-runtime-entrypoints-document-entrypoint-ts), [runValidate](38-Anatomy.GovLab-Docs#file-docs-runtime-entrypoints-document-entrypoint-ts)
called by: none

checkScripts:29
**entry** · `in 0` · `out 3`
calls: [scriptSummary](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-finding-strings-ts), [print](38-Anatomy.GovLab-Docs#file-docs-core-reporters-base-reporter-ts), [printErr](38-Anatomy.GovLab-Docs#file-docs-core-reporters-base-reporter-ts)
called by: none

manifests:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

dead:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

docFindings:42
**isolated** · `in 0` · `out 0`
calls: none
called by: none

deadScripts:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

type:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

host:70
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 366 steps

### Syntax kinds

identifier 173

property_identifier 55

arguments 44

call_expression 43

member_expression 40

import_specifier 25

string 19

import_statement 18

### Once only

program 1

for_in_statement 1

new_expression 1

unary_expression 1

false 1

try_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.cc28eca9059a920323be74f7d7ecce1ca792634e4b3cc57ea2435b7e9e5072f6.generated.txt)

[root](#folder-docs) [runtime](#folder-docs-runtime) [entrypoints](#folder-docs-runtime-entrypoints)

## index.entrypoint.ts

- Subject: index
- Concern: entrypoint
- Layer: runtime

### Stats

Files 1

Lines of code 21

Blank lines 3

Bytes 972

Definitions 2

Exported 0

Callable 1

Call edges 0

isolated flow 2

Findings no anomalies

targetOf:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

argv:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 74 steps

### Syntax kinds

identifier 36

import_specifier 10

string 10

string_fragment 10

call_expression 9

arguments 9

import_statement 8

import_clause 8

### Once only

program 1

function_expression 1

formal_parameters 1

required_parameter 1

predefined_type 1

type_identifier 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.d460217d3ef603cb0ed57d9a0b06e8dea02dc521713d783787afe135a4b452ed.generated.txt)

[root](#folder-docs) [runtime](#folder-docs-runtime) [entrypoints](#folder-docs-runtime-entrypoints)

## invocation.entrypoint.ts

- Subject: invocation
- Concern: entrypoint
- Layer: runtime

### Stats

Files 1

Lines of code 67

Blank lines 8

Bytes 3107

Definitions 10

Exported 0

Callable 2

Call edges 1

isolated flow 8

entry flow 1

leaf flow 1

Findings no anomalies

forwardedTemplate:29
**leaf** · `in 1` · `out 0`
calls: none
called by: [tasksFor](38-Anatomy.GovLab-Docs#file-docs-runtime-entrypoints-invocation-entrypoint-ts)

tasksFor:36
**entry** · `in 0` · `out 1`
calls: [forwardedTemplate](38-Anatomy.GovLab-Docs#file-docs-runtime-entrypoints-invocation-entrypoint-ts)
called by: none

Task:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Mode:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MODES:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

value:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

argv:62
**isolated** · `in 0` · `out 0`
calls: none
called by: none

mode:63
**isolated** · `in 0` · `out 0`
calls: none
called by: none

entrypoints:69
**isolated** · `in 0` · `out 0`
calls: none
called by: none

failed:70
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 251 steps

### Syntax kinds

identifier 98

property_identifier 71

string 35

string_fragment 35

pair 35

member_expression 33

array 20

import_specifier 16

### Once only

program 1

interface_declaration 1

interface_body 1

index_type_query 1

type_query 1

type_alias_declaration 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.262c556caa3cb9e5fb853d824fa618d3cab5b205c387241643611bad27576ce8.generated.txt)

[root](#folder-docs) [runtime](#folder-docs-runtime) [entrypoints](#folder-docs-runtime-entrypoints)

## manifest.entrypoint.ts

- Subject: manifest
- Concern: entrypoint
- Layer: runtime

### Stats

Files 1

Lines of code 19

Blank lines 3

Bytes 851

Definitions 2

Exported 0

Callable 0

Call edges 0

isolated flow 2

Findings no anomalies

registry:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

errors:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 62 steps

### Syntax kinds

identifier 30

import_specifier 9

call_expression 9

arguments 9

import_statement 7

import_clause 7

string 7

string_fragment 7

### Once only

program 1

await_expression 1

if_statement 1

parenthesized_expression 1

binary_expression 1

number 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.0db69c33ca25c8a66ac304729b511f22b4de594be86d50445c91f150c5b70c20.generated.txt)

[root](#folder-docs) [runtime](#folder-docs-runtime) [entrypoints](#folder-docs-runtime-entrypoints)

## package.entrypoint.ts

- Subject: package
- Concern: entrypoint
- Layer: runtime

### Stats

Files 1

Lines of code 99

Blank lines 8

Bytes 4969

Definitions 21

Exported 0

Callable 1

Call edges 1

isolated flow 20

entry flow 1

Findings no anomalies

discoverAll:37
**entry** · `in 0` · `out 1`
calls: [discoverManifests](38-Anatomy.GovLab-Docs#file-docs-core-loaders-manifest-loader-ts)
called by: none

TRAILING_SLASH:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FAILURE_EXIT:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

argv:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

config:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

docs:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

harnessRoot:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

harnessDot:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

discoverOptions:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

registries:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

relations:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

archRelations:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

engine:52
**isolated** · `in 0` · `out 0`
calls: none
called by: none

outputs:64
**isolated** · `in 0` · `out 0`
calls: none
called by: none

checks:65
**isolated** · `in 0` · `out 0`
calls: none
called by: none

onlyValue:80
**isolated** · `in 0` · `out 0`
calls: none
called by: none

only:81
**isolated** · `in 0` · `out 0`
calls: none
called by: none

workspaceMapOnly:82
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[target]: 83

**isolated** · `in 0` · `out 0`
calls: none
called by: none

findings:91
**isolated** · `in 0` · `out 0`
calls: none
called by: none

readme:101
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 408 steps

### Syntax kinds

identifier 179

property_identifier 64

arguments 46

call_expression 42

member_expression 39

import_specifier 34

string 29

string_fragment 29

### Once only

program 1

true 1

unary_expression 1

array_type 1

false 1

array_pattern 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.e3175b2c712bf53e16e5070ea80c3b7802d5daf4302559fc304c58e9150aaf6e.generated.txt)

[root](#folder-docs) [runtime](#folder-docs-runtime) [entrypoints](#folder-docs-runtime-entrypoints)

## readme.entrypoint.ts

- Subject: readme
- Concern: entrypoint
- Layer: runtime

### Stats

Files 1

Lines of code 105

Blank lines 10

Bytes 4114

Definitions 20

Exported 0

Callable 2

Call edges 2

isolated flow 18

entry flow 2

Findings no anomalies

runPackageJob:39
**entry** · `in 0` · `out 1`
calls: [superviseJob](38-Anatomy.GovLab-Docs#file-docs-core-adapters-shell-adapter-ts)
called by: none

listModules:49
**entry** · `in 0` · `out 1`
calls: [listFailed](38-Anatomy.GovLab-Docs#file-docs-configuration-strings-invocation-strings-ts)
called by: none

LINE_BREAK:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

argv:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

mode:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

packageScript:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

listing:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

concurrency:66
**isolated** · `in 0` · `out 0`
calls: none
called by: none

modules:67
**isolated** · `in 0` · `out 0`
calls: none
called by: none

selective:68
**isolated** · `in 0` · `out 0`
calls: none
called by: none

docIndex:69
**isolated** · `in 0` · `out 0`
calls: none
called by: none

keyByModule:70
**isolated** · `in 0` · `out 0`
calls: none
called by: none

workspaceKey:71
**isolated** · `in 0` · `out 0`
calls: none
called by: none

changed:72
**isolated** · `in 0` · `out 0`
calls: none
called by: none

doWorkspaceMap:73
**isolated** · `in 0` · `out 0`
calls: none
called by: none

chunks:74
**isolated** · `in 0` · `out 0`
calls: none
called by: none

mapSuffix:78
**isolated** · `in 0` · `out 0`
calls: none
called by: none

unchanged:79
**isolated** · `in 0` · `out 0`
calls: none
called by: none

results:92
**isolated** · `in 0` · `out 0`
calls: none
called by: none

failed:102
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 420 steps

### Syntax kinds

identifier 189

property_identifier 72

member_expression 55

arguments 47

call_expression 45

import_specifier 32

lexical_declaration 20

variable_declarator 20

### Once only

program 1

escape_sequence 1

readonly_type 1

throw_statement 1

template_string 1

assignment_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.61b5cb6208da9ba64fef228c26315cb94bfb9b08e417953e6ee74472593257f0.generated.txt)

[root](#folder-docs) [runtime](#folder-docs-runtime) [entrypoints](#folder-docs-runtime-entrypoints)

## system.entrypoint.ts

- Subject: system
- Concern: entrypoint
- Layer: runtime

### Stats

Files 1

Lines of code 17

Blank lines 2

Bytes 756

Definitions 1

Exported 0

Callable 0

Call edges 0

isolated flow 1

Findings no anomalies

argv:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 55 steps

### Syntax kinds

identifier 28

import_specifier 9

string 9

string_fragment 9

import_statement 7

import_clause 7

call_expression 7

arguments 7

### Once only

program 1

lexical_declaration 1

variable_declarator 1

try_statement 1

object 1

catch_clause 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.3227843abe28e316b4ba970af4e2c53d8bb3f5028e3d67b703129d467b2c4b5d.generated.txt)

[root](#folder-docs)

## types

A **container** holding **16** files, **1384** lines of code, **268** definitions and **0** call edges.

### Stats

Files 16

Lines of code 1384

Blank lines 256

Bytes 34627

Definitions 268

Exported 268

Callable 0

Call edges 0

isolated flow 268

Findings no anomalies

the folder's walk 1969 steps

### Files

[code.types.ts](#file-docs-types-code-types-ts)

- Subject: code
- Concern: types
- Layer: infrastructure
- 156 lines of code
- 32 definitions
- 0 call edges

[diagram.types.ts](#file-docs-types-diagram-types-ts)

- Subject: diagram
- Concern: types
- Layer: infrastructure
- 137 lines of code
- 33 definitions
- 0 call edges

[document.output.types.ts](#file-docs-types-document-output-types-ts)

- Subject: document
- Concern: types
- Variant: output
- Layer: infrastructure
- 87 lines of code
- 18 definitions
- 0 call edges

[document.types.ts](#file-docs-types-document-types-ts)

- Subject: document
- Concern: types
- Layer: infrastructure
- 131 lines of code
- 24 definitions
- 0 call edges

[environment.types.ts](#file-docs-types-environment-types-ts)

- Subject: environment
- Concern: types
- Layer: infrastructure
- 50 lines of code
- 5 definitions
- 0 call edges

[figure.types.ts](#file-docs-types-figure-types-ts)

- Subject: figure
- Concern: types
- Layer: infrastructure
- 70 lines of code
- 12 definitions
- 0 call edges

[finding.types.ts](#file-docs-types-finding-types-ts)

- Subject: finding
- Concern: types
- Layer: infrastructure
- 42 lines of code
- 8 definitions
- 0 call edges

[graph.types.ts](#file-docs-types-graph-types-ts)

- Subject: graph
- Concern: types
- Layer: infrastructure
- 100 lines of code
- 22 definitions
- 0 call edges

[index.types.ts](#file-docs-types-index-types-ts)

- Subject: index
- Concern: types
- Layer: infrastructure
- 77 lines of code
- 11 definitions
- 0 call edges

[location.types.ts](#file-docs-types-location-types-ts)

- Subject: location
- Concern: types
- Layer: infrastructure
- 76 lines of code
- 15 definitions
- 0 call edges

[manifest.types.ts](#file-docs-types-manifest-types-ts)

- Subject: manifest
- Concern: types
- Layer: infrastructure
- 59 lines of code
- 10 definitions
- 0 call edges

[markdown.types.ts](#file-docs-types-markdown-types-ts)

- Subject: markdown
- Concern: types
- Layer: infrastructure
- 52 lines of code
- 13 definitions
- 0 call edges

[metadata.types.ts](#file-docs-types-metadata-types-ts)

- Subject: metadata
- Concern: types
- Layer: infrastructure
- 31 lines of code
- 7 definitions
- 0 call edges

[readme.types.ts](#file-docs-types-readme-types-ts)

- Subject: readme
- Concern: types
- Layer: infrastructure
- 170 lines of code
- 28 definitions
- 0 call edges

[reference.types.ts](#file-docs-types-reference-types-ts)

- Subject: reference
- Concern: types
- Layer: infrastructure
- 81 lines of code
- 18 definitions
- 0 call edges

[system.types.ts](#file-docs-types-system-types-ts)

- Subject: system
- Concern: types
- Layer: infrastructure
- 65 lines of code
- 12 definitions
- 0 call edges

[root](#folder-docs) [types](#folder-docs-types)

## code.types.ts

- Subject: code
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 156

Blank lines 32

Bytes 3774

Definitions 32

Exported 32

Callable 0

Call edges 0

isolated flow 32

Findings no anomalies

RecognizerResult:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RecognizerContext:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Recognizer:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

AnalyzeRequest:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Analyzer:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EntrySeed:42
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BarrelExport:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

AxisBarrel:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PackageJsonLike:59
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ProgramAnalysis:66
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WalkerContext:72
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CallContext:77
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CollaboratorSpec:85
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CalleeParts:93
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ApiEntry:98
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PropTarget:103
**isolated** · `in 0` · `out 0`
calls: none
called by: none

StateCandidate:108
**isolated** · `in 0` · `out 0`
calls: none
called by: none

KeyedTransition:113
**isolated** · `in 0` · `out 0`
calls: none
called by: none

OrchestrationTarget:117
**isolated** · `in 0` · `out 0`
calls: none
called by: none

OrchestrationFold:122
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FunctionBody:128
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TypeDecl:133
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TypeEdgeContext:135
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ParsedFunc:141
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GoFunc:149
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GoCall:154
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GoReceiver:159
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GoCallScan:164
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GoFuncHit:170
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GoCallHit:175
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GoIndex:180
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GoGraphContext:185
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 268 steps

### Syntax kinds

type_annotation 94

property_signature 85

property_identifier 85

type_identifier 77

predefined_type 68

identifier 34

export_statement 32

interface_declaration 31

### Once only

program 1

object_type 1

optional_parameter 1

type_alias_declaration 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.b517f13751c2802f47f4c3afab9ccf0d59c367c5a1966879e934dee539b1243f.generated.txt)

[root](#folder-docs) [types](#folder-docs-types)

## diagram.types.ts

- Subject: diagram
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 137

Blank lines 31

Bytes 3465

Definitions 33

Exported 33

Callable 0

Call edges 0

isolated flow 33

Findings no anomalies

NodeShape:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EdgeWeight:2
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GraphNode:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GraphEdge:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GraphSubgraph:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ClassDef:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

AccessibleText:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GraphModel:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ModuleDep:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MessageKind:48
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SequenceParticipant:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SequenceMessage:55
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SequenceNote:62
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SequenceStep:67
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SequenceModel:72
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ClassRelationKind:78
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ClassMember:80
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ClassBox:84
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ClassRelation:90
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ClassModel:97
**isolated** · `in 0` · `out 0`
calls: none
called by: none

StateNode:102
**isolated** · `in 0` · `out 0`
calls: none
called by: none

StateTransition:107
**isolated** · `in 0` · `out 0`
calls: none
called by: none

StateModel:113
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MermaidBlock:119
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MermaidHardeningCode:124
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MermaidHardeningHit:132
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MermaidParser:139
**isolated** · `in 0` · `out 0`
calls: none
called by: none

AvailableParser:142
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ChartFinding:146
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ChartReport:151
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ChartChecker:157
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NodeEntry:161
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FlowchartSpec:163
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 183 steps

### Syntax kinds

type_annotation 78

property_signature 75

property_identifier 75

type_identifier 66

predefined_type 51

literal_type 37

export_statement 33

union_type 29

### Once only

program 1

false 1

true 1

tuple_type 1

lookup_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.efeda2e882300034ba5cfa1684b270ad9afe252d09cacfe815e1e4654255561c.generated.txt)

[root](#folder-docs) [types](#folder-docs-types)

## document.output.types.ts

- Subject: document
- Concern: types
- Variant: output
- Layer: infrastructure

### Stats

Files 1

Lines of code 87

Blank lines 18

Bytes 2617

Definitions 18

Exported 18

Callable 0

Call edges 0

isolated flow 18

Findings no anomalies

Spec:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SharedOutputs:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

OutputTarget:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WorkspaceMap:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

IndexTargets:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DocModule:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ModuleOutput:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ModuleSelection:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CheckOptions:55
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DocChecksDeps:59
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SpecEngine:68
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SpecOutputsDeps:70
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WorkspaceMapDeps:77
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HealOutcome:85
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HealState:87
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HealResult:92
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GovernanceEngine:97
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ReadmeContext:102
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 160 steps

### Syntax kinds

type_annotation 60

property_signature 50

property_identifier 50

type_identifier 49

predefined_type 41

export_statement 18

identifier 15

interface_declaration 15

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.1290fcd7b6027ea49c0dd673860d284ec28182dcb79558c1d10af15c02177d9b.generated.txt)

[root](#folder-docs) [types](#folder-docs-types)

## document.types.ts

- Subject: document
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 131

Blank lines 24

Bytes 3118

Definitions 24

Exported 24

Callable 0

Call edges 0

isolated flow 24

Findings no anomalies

DocNode:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DeadEdge:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DocGraph:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NodeEdgeKey:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NodeEdgeField:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NodeEdges:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MetaConcern:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DocTypeSchema:52
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SchemaDefect:58
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SpineDefectCode:64
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SpineDefect:66
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SpineOptions:72
**isolated** · `in 0` · `out 0`
calls: none
called by: none

StemParts:77
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SpineProfile:82
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HarnessProfile:88
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SpineContext:92
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DocNameCode:97
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DocNameDefect:99
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DocNameInput:105
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DirectiveSubject:112
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DocumentSection:117
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DocumentDecl:122
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DocMeta:135
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TemplateSpec:148
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 157 steps

### Syntax kinds

property_signature 84

property_identifier 84

type_annotation 84

predefined_type 69

type_identifier 45

export_statement 24

interface_declaration 21

interface_body 21

### Once only

program 1

lookup_type 1

extends_type_clause 1

null 1

readonly_type 1

undefined 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.a7dfde16efcd8353cb82087cd2bc4d74098348230f8ce702cd6edef48104f824.generated.txt)

[root](#folder-docs) [types](#folder-docs-types)

## environment.types.ts

- Subject: environment
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 50

Blank lines 5

Bytes 1548

Definitions 5

Exported 5

Callable 0

Call edges 0

isolated flow 5

Findings no anomalies

ValidateCtx:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DocsHost:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CatalogContext:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TemplateContext:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TemplateArguments:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 83 steps

### Syntax kinds

type_annotation 41

property_signature 36

property_identifier 36

predefined_type 29

type_identifier 18

identifier 10

import_specifier 5

export_statement 5

### Once only

program 1

generic_type 1

type_arguments 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.47bebbc0b95f9117b1f2dfc143305ac03d923c356b88e3952dd008513d2c7537.generated.txt)

[root](#folder-docs) [types](#folder-docs-types)

## figure.types.ts

- Subject: figure
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 70

Blank lines 12

Bytes 1769

Definitions 12

Exported 12

Callable 0

Call edges 0

isolated flow 12

Findings no anomalies

PackageShape:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LayoutPolicy:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DiagramSource:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RenderedPart:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RenderedDiagram:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DiagramContext:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DiagramKind:42
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Charts:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FlowScope:55
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FlowModelInput:62
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FlowPart:72
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WorkspaceRow:77
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 105 steps

### Syntax kinds

type_annotation 47

property_signature 45

property_identifier 45

type_identifier 34

predefined_type 32

export_statement 12

literal_type 11

interface_declaration 11

### Once only

program 1

type_alias_declaration 1

readonly_type 1

undefined 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.1a0f39ac06eef1a61f1bb70573354910c94a312e7b912a1c7239d0db52a7e7e2.generated.txt)

[root](#folder-docs) [types](#folder-docs-types)

## finding.types.ts

- Subject: finding
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 42

Blank lines 7

Bytes 883

Definitions 8

Exported 8

Callable 0

Call edges 0

isolated flow 8

Findings no anomalies

Finding:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Categories:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FindingSpec:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DescribedFinding:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PerDocEntry:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NameFinding:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CheckResult:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DeadScriptRef:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 59 steps

### Syntax kinds

type_annotation 30

property_signature 27

property_identifier 27

predefined_type 26

type_identifier 15

export_statement 8

interface_declaration 7

interface_body 7

### Once only

program 1

type_alias_declaration 1

generic_type 1

type_arguments 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.91ad580c71a2cd55e88837430a3700ff6b15786205760c72b8753a0f22ae7f9a.generated.txt)

[root](#folder-docs) [types](#folder-docs-types)

## graph.types.ts

- Subject: graph
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 100

Blank lines 21

Bytes 2270

Definitions 22

Exported 22

Callable 0

Call edges 0

isolated flow 22

Findings no anomalies

CodeNodeKind:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CodeEdgeKind:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CodeSource:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CodeNode:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CodeEdge:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DetectedTransition:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DetectedState:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DetectedMessage:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DetectedProtocol:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CodeGraph:59
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CanonicalNodes:66
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TypeNodeKind:71
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TypeEdgeKind:73
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TypeNode:75
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TypeEdge:83
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TypeGraph:90
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ScriptNodeKind:95
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ScriptNode:97
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ScriptEdge:103
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ScriptGraph:108
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CappedEdges:113
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CappedGraph:118
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 116 steps

### Syntax kinds

property_signature 50

property_identifier 50

type_annotation 50

type_identifier 44

literal_type 35

union_type 31

predefined_type 31

string 29

### Once only

program 1

generic_type 1

type_arguments 1

extends_type_clause 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.7ca6789e8224ac4e49ac3c62273103384414cbb0d4681da590335412a32b4800.generated.txt)

[root](#folder-docs) [types](#folder-docs-types)

## index.types.ts

- Subject: index
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 77

Blank lines 11

Bytes 1700

Definitions 11

Exported 11

Callable 0

Call edges 0

isolated flow 11

Findings no anomalies

PackageInfo:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

InspectContext:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SourceStats:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ByGroup:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RenderedIndex:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WeightedUnit:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

JobSpec:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

JobResult:52
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CatalogDocEntry:59
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CatalogPayload:73
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CoverageRow:84
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 86 steps

### Syntax kinds

predefined_type 57

property_signature 55

property_identifier 55

type_annotation 55

type_identifier 18

array_type 18

export_statement 11

interface_declaration 10

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

identifier 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.93bf94ef2b165f81dc8380220b459b39a86fdc3306b59d73dbe52b8415ad9d6f.generated.txt)

[root](#folder-docs) [types](#folder-docs-types)

## location.types.ts

- Subject: location
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 76

Blank lines 12

Bytes 2001

Definitions 15

Exported 15

Callable 0

Call edges 0

isolated flow 15

Findings no anomalies

OwnerAxis:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DocKind:2
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DocMood:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DocForm:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DocRegistries:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LocationOptions:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LocationFailure:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LocationResult:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DocEntry:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Collision:48
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LocationRequest:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

OwnerContext:63
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DocLocationCode:73
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DocLocationDefect:75
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DocLocationInput:81
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 97 steps

### Syntax kinds

type_annotation 48

property_signature 47

property_identifier 47

predefined_type 33

type_identifier 32

literal_type 27

union_type 23

string 20

### Once only

program 1

function_type 1

formal_parameters 1

required_parameter 1

identifier 1

false 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.5e1bb2b266adaabd42822b1f2c3a1996fd358954ef2717c528fe5487c350ef07.generated.txt)

[root](#folder-docs) [types](#folder-docs-types)

## manifest.types.ts

- Subject: manifest
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 59

Blank lines 10

Bytes 1657

Definitions 10

Exported 10

Callable 0

Call edges 0

isolated flow 10

Findings no anomalies

CatalogEntry:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ManifestModule:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PluginContext:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ManifestSection:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ManifestPlugin:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

QueryCriteria:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DiscoverOptions:48
**isolated** · `in 0` · `out 0`
calls: none
called by: none

UserRegistries:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RegistryExtensions:60
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Relationship:66
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 103 steps

### Syntax kinds

type_annotation 44

predefined_type 37

property_signature 35

property_identifier 35

type_identifier 30

identifier 12

export_statement 10

interface_declaration 10

### Once only

program 1

index_signature 1

union_type 1

literal_type 1

null 1

readonly_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.fca9cf5bfff6af90cf1c82865d7f5acd1a8c769f29826a09c7fcce3c9577b082.generated.txt)

[root](#folder-docs) [types](#folder-docs-types)

## markdown.types.ts

- Subject: markdown
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 52

Blank lines 12

Bytes 1117

Definitions 13

Exported 13

Callable 0

Call edges 0

isolated flow 13

Findings no anomalies

Fence:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FenceRun:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MaskState:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TextSpan:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TokenSpan:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PathSpan:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ConventionCode:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ConventionHit:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BannedHit:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ConcernLayer:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LayerDefectCode:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LayerDefect:56
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LayerSplit:61
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 59 steps

### Syntax kinds

property_signature 28

property_identifier 28

type_annotation 28

predefined_type 24

type_identifier 18

export_statement 13

interface_declaration 11

interface_body 11

### Once only

program 1

tuple_type 1

null 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.b4f45d27b3bef43e5d078838082c31426112ceb375b7b0458da67b1b3bd8406e.generated.txt)

[root](#folder-docs) [types](#folder-docs-types)

## metadata.types.ts

- Subject: metadata
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 31

Blank lines 6

Bytes 795

Definitions 7

Exported 7

Callable 0

Call edges 0

isolated flow 7

Findings no anomalies

Frontmatter:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FrontmatterFields:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FieldSpec:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FrontmatterSchema:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FrontmatterSchemaCode:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FrontmatterSchemaDefect:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FieldCheck:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 38 steps

### Syntax kinds

property_signature 18

property_identifier 18

type_annotation 18

predefined_type 17

type_identifier 13

export_statement 7

interface_declaration 6

interface_body 6

### Once only

program 1

type_alias_declaration 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.801596abef825a01fbeba141d1841977d1e647ed54526d8d08e00980743b809f.generated.txt)

[root](#folder-docs) [types](#folder-docs-types)

## readme.types.ts

- Subject: readme
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 170

Blank lines 27

Bytes 4598

Definitions 28

Exported 28

Callable 0

Call edges 0

isolated flow 28

Findings no anomalies

FlatRecord:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Renderable:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PublicMember:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SurfaceResult:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ResolvedMember:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PrincipleRecord:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ConceptRecord:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ApiNote:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RepoMetrics:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DocsBlock:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Governance:68
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Domain:72
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Manifest:77
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PackageJson:88
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RenderContext:96
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ReadmeLayer:112
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ManifestFinding:117
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DeclaredDocFinding:123
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ProseFinding:130
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DeclaredGovernContext:135
**isolated** · `in 0` · `out 0`
calls: none
called by: none

OntologyFinding:142
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DiscoveredModule:147
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ArchEdges:154
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ArchResolveResult:158
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ArchPort:163
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ContextDeps:169
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ModuleDocsOptions:176
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ModuleDocs:188
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 280 steps

### Syntax kinds

type_annotation 131

property_signature 114

property_identifier 114

predefined_type 93

type_identifier 82

array_type 31

export_statement 28

interface_declaration 26

### Once only

program 1

undefined 1

optional_parameter 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.a852796f30d5e6da5405814365e86169c8e121460dd60b2b473f8c9025937a08.generated.txt)

[root](#folder-docs) [types](#folder-docs-types)

## reference.types.ts

- Subject: reference
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 81

Blank lines 17

Bytes 1821

Definitions 18

Exported 18

Callable 0

Call edges 0

isolated flow 18

Findings no anomalies

RefCheck:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DocVerb:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RefConstructCode:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RefConstruct:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RefConstructDefect:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RefScan:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RefScanOptions:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RefMatch:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RefFinding:42
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RefResolveCtx:48
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PathRef:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SpanDelims:59
**isolated** · `in 0` · `out 0`
calls: none
called by: none

OntologyRef:64
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SlotRef:70
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BracedSpan:76
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PathsCtx:81
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BrokenRef:89
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SymbolRef:95
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 95 steps

### Syntax kinds

property_signature 46

property_identifier 46

type_annotation 46

predefined_type 43

type_identifier 31

export_statement 18

interface_declaration 16

interface_body 16

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.1117226b5b0e9c44ff39bc919618b78783dff0f8ba7ecaee42f54794c0910d0f.generated.txt)

[root](#folder-docs) [types](#folder-docs-types)

## system.types.ts

- Subject: system
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 65

Blank lines 11

Bytes 1494

Definitions 12

Exported 12

Callable 0

Call edges 0

isolated flow 12

Findings no anomalies

EntityRelationKind:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SystemComponent:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TrustBoundary:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EntityField:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Entity:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EntityRelation:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DeploymentService:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DispatchEdge:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MessageFlow:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SecurityPoint:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SystemModel:60
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SystemSection:73
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 80 steps

### Syntax kinds

type_annotation 43

property_signature 42

property_identifier 42

predefined_type 32

type_identifier 23

export_statement 12

array_type 12

interface_declaration 11

### Once only

program 1

type_alias_declaration 1

undefined 1

readonly_type 1

function_type 1

formal_parameters 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.e51d037efd4cecb666726d8c34e119e2054398c7935abf28ec206f79e3d4986d.generated.txt)

---

[GovLab Context](37-Anatomy.GovLab-Context) · [GovLab Patterns](39-Anatomy.GovLab-Patterns)

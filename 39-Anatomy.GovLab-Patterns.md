# GovLab Patterns — Anatomy — Bane's Lab

> A member holding 148 files, 7358 lines of code, 1678 definitions and 507 call edges.

Canonical: https://banes-lab.com/anatomy/patterns

# The Anatomy

Source trees, walks and definitions

# GovLab Patterns

[View on GitHub](https://github.com/Varietyz/Disciplined-AI-Software-Development/tree/main/infrastructure/govlab.patterns)

## Files

- [root](#folder-patterns)

- [configuration](#folder-patterns-configuration)

- [configs](#folder-patterns-configuration-configs)

- [invocation.config.ts](#file-patterns-configuration-configs-invocation-config-ts)
- [constants](#folder-patterns-configuration-constants)

- [graph.constants.ts](#file-patterns-configuration-constants-graph-constants-ts)
- [invocation.constants.ts](#file-patterns-configuration-constants-invocation-constants-ts)
- [math.constants.ts](#file-patterns-configuration-constants-math-constants-ts)
- [report.constants.ts](#file-patterns-configuration-constants-report-constants-ts)
- [walk.constants.ts](#file-patterns-configuration-constants-walk-constants-ts)
- [generated](#folder-patterns-configuration-generated)

- [axis.generated.ts](#file-patterns-configuration-generated-axis-generated-ts)
- [strings](#folder-patterns-configuration-strings)

- [axis.strings.ts](#file-patterns-configuration-strings-axis-strings-ts)
- [code.strings.ts](#file-patterns-configuration-strings-code-strings-ts)
- [graph.strings.ts](#file-patterns-configuration-strings-graph-strings-ts)
- [markup.strings.ts](#file-patterns-configuration-strings-markup-strings-ts)
- [operation.strings.ts](#file-patterns-configuration-strings-operation-strings-ts)
- [pattern.strings.ts](#file-patterns-configuration-strings-pattern-strings-ts)
- [report.strings.ts](#file-patterns-configuration-strings-report-strings-ts)
- [representation.strings.ts](#file-patterns-configuration-strings-representation-strings-ts)
- [schema.strings.ts](#file-patterns-configuration-strings-schema-strings-ts)
- [walk.strings.ts](#file-patterns-configuration-strings-walk-strings-ts)
- [styles](#folder-patterns-configuration-styles)

- [report.style.ts](#file-patterns-configuration-styles-report-style-ts)
- [tokens](#folder-patterns-configuration-tokens)

- [walk.tokens.ts](#file-patterns-configuration-tokens-walk-tokens-ts)
- [core](#folder-patterns-core)

- [aggregators](#folder-patterns-core-aggregators)

- [field.aggregator.ts](#file-patterns-core-aggregators-field-aggregator-ts)
- [representation.distribution.aggregator.ts](#file-patterns-core-aggregators-representation-distribution-aggregator-ts)
- [representation.graph.aggregator.ts](#file-patterns-core-aggregators-representation-graph-aggregator-ts)
- [representation.grid.aggregator.ts](#file-patterns-core-aggregators-representation-grid-aggregator-ts)
- [representation.sequence.aggregator.ts](#file-patterns-core-aggregators-representation-sequence-aggregator-ts)
- [representation.tree.aggregator.ts](#file-patterns-core-aggregators-representation-tree-aggregator-ts)
- [representation.vector.aggregator.ts](#file-patterns-core-aggregators-representation-vector-aggregator-ts)
- [analyzers](#folder-patterns-core-analyzers)

- [baseline.analyzer.ts](#file-patterns-core-analyzers-baseline-analyzer-ts)
- [code.analyzer.ts](#file-patterns-core-analyzers-code-analyzer-ts)
- [concern.analyzer.ts](#file-patterns-core-analyzers-concern-analyzer-ts)
- [definition.analyzer.ts](#file-patterns-core-analyzers-definition-analyzer-ts)
- [dependency.analyzer.ts](#file-patterns-core-analyzers-dependency-analyzer-ts)
- [field.analyzer.ts](#file-patterns-core-analyzers-field-analyzer-ts)
- [information.analyzer.ts](#file-patterns-core-analyzers-information-analyzer-ts)
- [representation.distribution.analyzer.ts](#file-patterns-core-analyzers-representation-distribution-analyzer-ts)
- [representation.graph.analyzer.ts](#file-patterns-core-analyzers-representation-graph-analyzer-ts)
- [schema.analyzer.ts](#file-patterns-core-analyzers-schema-analyzer-ts)
- [syntax.analyzer.ts](#file-patterns-core-analyzers-syntax-analyzer-ts)
- [caches](#folder-patterns-core-caches)

- [report.cache.ts](#file-patterns-core-caches-report-cache-ts)
- [classifiers](#folder-patterns-core-classifiers)

- [schema.classifier.ts](#file-patterns-core-classifiers-schema-classifier-ts)
- [syntax.classifier.ts](#file-patterns-core-classifiers-syntax-classifier-ts)
- [converters](#folder-patterns-core-converters)

- [code.converter.ts](#file-patterns-core-converters-code-converter-ts)
- [definition.converter.ts](#file-patterns-core-converters-definition-converter-ts)
- [field.converter.ts](#file-patterns-core-converters-field-converter-ts)
- [finding.converter.ts](#file-patterns-core-converters-finding-converter-ts)
- [finding.distribution.converter.ts](#file-patterns-core-converters-finding-distribution-converter-ts)
- [finding.graph.converter.ts](#file-patterns-core-converters-finding-graph-converter-ts)
- [finding.grid.converter.ts](#file-patterns-core-converters-finding-grid-converter-ts)
- [finding.sequence.converter.ts](#file-patterns-core-converters-finding-sequence-converter-ts)
- [finding.tree.converter.ts](#file-patterns-core-converters-finding-tree-converter-ts)
- [finding.vector.converter.ts](#file-patterns-core-converters-finding-vector-converter-ts)
- [folder.converter.ts](#file-patterns-core-converters-folder-converter-ts)
- [math.converter.ts](#file-patterns-core-converters-math-converter-ts)
- [page.converter.ts](#file-patterns-core-converters-page-converter-ts)
- [report.converter.ts](#file-patterns-core-converters-report-converter-ts)
- [walk.converter.ts](#file-patterns-core-converters-walk-converter-ts)
- [coordinators](#folder-patterns-core-coordinators)

- [code.coordinator.ts](#file-patterns-core-coordinators-code-coordinator-ts)
- [field.coordinator.ts](#file-patterns-core-coordinators-field-coordinator-ts)
- [package.coordinator.ts](#file-patterns-core-coordinators-package-coordinator-ts)
- [page.coordinator.ts](#file-patterns-core-coordinators-page-coordinator-ts)
- [report.coordinator.ts](#file-patterns-core-coordinators-report-coordinator-ts)
- [counters](#folder-patterns-core-counters)

- [base.counter.ts](#file-patterns-core-counters-base-counter-ts)
- [dependency.counter.ts](#file-patterns-core-counters-dependency-counter-ts)
- [report.counter.ts](#file-patterns-core-counters-report-counter-ts)
- [factories](#folder-patterns-core-factories)

- [axis.factory.ts](#file-patterns-core-factories-axis-factory-ts)
- [context.factory.ts](#file-patterns-core-factories-context-factory-ts)
- [field.factory.ts](#file-patterns-core-factories-field-factory-ts)
- [finding.factory.ts](#file-patterns-core-factories-finding-factory-ts)
- [graph.factory.ts](#file-patterns-core-factories-graph-factory-ts)
- [node.factory.ts](#file-patterns-core-factories-node-factory-ts)
- [operation.factory.ts](#file-patterns-core-factories-operation-factory-ts)
- [pattern.factory.ts](#file-patterns-core-factories-pattern-factory-ts)
- [record.factory.ts](#file-patterns-core-factories-record-factory-ts)
- [representation.factory.ts](#file-patterns-core-factories-representation-factory-ts)
- [seed.factory.ts](#file-patterns-core-factories-seed-factory-ts)
- [formatters](#folder-patterns-core-formatters)

- [definition.formatter.ts](#file-patterns-core-formatters-definition-formatter-ts)
- [markup.formatter.ts](#file-patterns-core-formatters-markup-formatter-ts)
- [report.formatter.ts](#file-patterns-core-formatters-report-formatter-ts)
- [loaders](#folder-patterns-core-loaders)

- [finding.loader.ts](#file-patterns-core-loaders-finding-loader-ts)
- [package.loader.ts](#file-patterns-core-loaders-package-loader-ts)
- [record.loader.ts](#file-patterns-core-loaders-record-loader-ts)
- [representation.loader.ts](#file-patterns-core-loaders-representation-loader-ts)
- [source.loader.ts](#file-patterns-core-loaders-source-loader-ts)
- [models](#folder-patterns-core-models)

- [graph.model.ts](#file-patterns-core-models-graph-model-ts)
- [normalizers](#folder-patterns-core-normalizers)

- [math.normalizer.ts](#file-patterns-core-normalizers-math-normalizer-ts)
- [parsers](#folder-patterns-core-parsers)

- [code.parser.ts](#file-patterns-core-parsers-code-parser-ts)
- [definition.parser.ts](#file-patterns-core-parsers-definition-parser-ts)
- [dependency.parser.ts](#file-patterns-core-parsers-dependency-parser-ts)
- [field.parser.ts](#file-patterns-core-parsers-field-parser-ts)
- [schema.parser.ts](#file-patterns-core-parsers-schema-parser-ts)
- [syntax.parser.ts](#file-patterns-core-parsers-syntax-parser-ts)
- [persistence](#folder-patterns-core-persistence)

- [report.persistence.ts](#file-patterns-core-persistence-report-persistence-ts)
- [pipelines](#folder-patterns-core-pipelines)

- [record.pipeline.ts](#file-patterns-core-pipelines-record-pipeline-ts)
- [snapshot.pipeline.ts](#file-patterns-core-pipelines-snapshot-pipeline-ts)
- [plugins](#folder-patterns-core-plugins)

- [representation.distribution.plugin.ts](#file-patterns-core-plugins-representation-distribution-plugin-ts)
- [representation.graph.plugin.ts](#file-patterns-core-plugins-representation-graph-plugin-ts)
- [representation.grid.plugin.ts](#file-patterns-core-plugins-representation-grid-plugin-ts)
- [representation.sequence.plugin.ts](#file-patterns-core-plugins-representation-sequence-plugin-ts)
- [representation.tree.plugin.ts](#file-patterns-core-plugins-representation-tree-plugin-ts)
- [representation.vector.plugin.ts](#file-patterns-core-plugins-representation-vector-plugin-ts)
- [predicates](#folder-patterns-core-predicates)

- [axis.predicate.ts](#file-patterns-core-predicates-axis-predicate-ts)
- [math.predicate.ts](#file-patterns-core-predicates-math-predicate-ts)
- [record.predicate.ts](#file-patterns-core-predicates-record-predicate-ts)
- [representation.predicate.ts](#file-patterns-core-predicates-representation-predicate-ts)
- [schema.predicate.ts](#file-patterns-core-predicates-schema-predicate-ts)
- [registries](#folder-patterns-core-registries)

- [pattern.registry.ts](#file-patterns-core-registries-pattern-registry-ts)
- [representation.registry.ts](#file-patterns-core-registries-representation-registry-ts)
- [renderers](#folder-patterns-core-renderers)

- [report.renderer.ts](#file-patterns-core-renderers-report-renderer-ts)
- [walk.renderer.ts](#file-patterns-core-renderers-walk-renderer-ts)
- [reporters](#folder-patterns-core-reporters)

- [pattern.reporter.ts](#file-patterns-core-reporters-pattern-reporter-ts)
- [resolvers](#folder-patterns-core-resolvers)

- [axis.resolver.ts](#file-patterns-core-resolvers-axis-resolver-ts)
- [math.resolver.ts](#file-patterns-core-resolvers-math-resolver-ts)
- [package.resolver.ts](#file-patterns-core-resolvers-package-resolver-ts)
- [representation.resolver.ts](#file-patterns-core-resolvers-representation-resolver-ts)
- [walk.resolver.ts](#file-patterns-core-resolvers-walk-resolver-ts)
- [selectors](#folder-patterns-core-selectors)

- [code.selector.ts](#file-patterns-core-selectors-code-selector-ts)
- [counter.selector.ts](#file-patterns-core-selectors-counter-selector-ts)
- [record.selector.ts](#file-patterns-core-selectors-record-selector-ts)
- [representation.selector.ts](#file-patterns-core-selectors-representation-selector-ts)
- [syntax.selector.ts](#file-patterns-core-selectors-syntax-selector-ts)
- [validators](#folder-patterns-core-validators)

- [graph.validator.ts](#file-patterns-core-validators-graph-validator-ts)
- [markup.validator.ts](#file-patterns-core-validators-markup-validator-ts)
- [report.validator.ts](#file-patterns-core-validators-report-validator-ts)
- [schema.validator.ts](#file-patterns-core-validators-schema-validator-ts)
- [runtime](#folder-patterns-runtime)

- [entrypoints](#folder-patterns-runtime-entrypoints)

- [axis.entrypoint.ts](#file-patterns-runtime-entrypoints-axis-entrypoint-ts)
- [pattern.entrypoint.ts](#file-patterns-runtime-entrypoints-pattern-entrypoint-ts)
- [report.entrypoint.ts](#file-patterns-runtime-entrypoints-report-entrypoint-ts)
- [types](#folder-patterns-types)

- [axis.types.ts](#file-patterns-types-axis-types-ts)
- [baseline.types.ts](#file-patterns-types-baseline-types-ts)
- [code.types.ts](#file-patterns-types-code-types-ts)
- [finding.types.ts](#file-patterns-types-finding-types-ts)
- [graph.types.ts](#file-patterns-types-graph-types-ts)
- [information.types.ts](#file-patterns-types-information-types-ts)
- [operation.types.ts](#file-patterns-types-operation-types-ts)
- [package.types.ts](#file-patterns-types-package-types-ts)
- [page.types.ts](#file-patterns-types-page-types-ts)
- [pattern.types.ts](#file-patterns-types-pattern-types-ts)
- [record.types.ts](#file-patterns-types-record-types-ts)
- [report.types.ts](#file-patterns-types-report-types-ts)
- [representation.types.ts](#file-patterns-types-representation-types-ts)
- [schema.types.ts](#file-patterns-types-schema-types-ts)
- [seed.types.ts](#file-patterns-types-seed-types-ts)
- [walk.types.ts](#file-patterns-types-walk-types-ts)
- [_manifest.json](#file-patterns-manifest-json)
- [index.ts](#file-patterns-index-ts)
- [package.json](#file-patterns-package-json)
- [README.md](#file-patterns-readme-md)
- [tsconfig.json](#file-patterns-tsconfig-json)
- [tsconfig.base.json](#file-patterns-tsconfig-base-json)

## root

A **member** holding **148** files, **7358** lines of code, **1678** definitions and **507** call edges.

### Stats

Files 148

Lines of code 7358

Blank lines 905

Bytes 315697

Definitions 1678

Exported 926

Callable 572

Call edges 507

isolated flow 1252

leaf flow 183

entry flow 132

relay flow 111

Findings no anomalies

the folder's walk 334 steps

### Folders

[configuration](#folder-patterns-configuration)

A **container** holding **19** files, **713** lines of code, **208** definitions and **0** call edges.

[core](#folder-patterns-core)

A **container** holding **104** files, **5077** lines of code, **1287** definitions and **468** call edges.

[runtime](#folder-patterns-runtime)

A **container** holding **3** files, **322** lines of code, **67** definitions and **39** call edges.

[types](#folder-patterns-types)

A **container** holding **16** files, **696** lines of code, **116** definitions and **0** call edges.

### Files

[_manifest.json](#file-patterns-manifest-json)

- outside the naming grammar
- 82 lines of code
- 0 definitions
- 0 call edges

[index.ts](#file-patterns-index-ts)

- outside the naming grammar
- 122 lines of code
- 0 definitions
- 0 call edges

[package.json](#file-patterns-package-json)

- outside the naming grammar
- 31 lines of code
- 0 definitions
- 0 call edges

[README.md](#file-patterns-readme-md)

- outside the naming grammar
- generated on build
- boundary document
- 268 lines of code
- 0 definitions
- 0 call edges

[tsconfig.json](#file-patterns-tsconfig-json)

- outside the naming grammar
- 11 lines of code
- 0 definitions
- 0 call edges

[tsconfig.base.json](#file-patterns-tsconfig-base-json)

- outside the naming grammar
- inherited from above the member
- 36 lines of code
- 0 definitions
- 0 call edges

[root](#folder-patterns)

## _manifest.json

- outside the naming grammar

### Stats

Files 1

Lines of code 82

Blank lines 0

Bytes 7184

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.193c32c399fb8fd8b9799abdd66d58d8c4c2e2da38a476dccac0e02a01425960.generated.txt)

[root](#folder-patterns)

## index.ts

- outside the naming grammar

### Stats

Files 1

Lines of code 122

Blank lines 11

Bytes 6704

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

the file's walk 334 steps

### Syntax kinds

export_specifier 167

identifier 167

export_statement 78

export_clause 78

string 78

string_fragment 78

program 1

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.f8545a6723938456ac4b46bb719ac7f68991ff884ef2ba29850d911b2a8e3f36.generated.txt)

[root](#folder-patterns)

## package.json

- outside the naming grammar

### Stats

Files 1

Lines of code 31

Blank lines 0

Bytes 904

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.23782a160e2504def94e8e72f4c5de0cd3bd627957fa37e3935c65efa71b3897.generated.txt)

[root](#folder-patterns)

## README.md

- outside the naming grammar
- generated on build
- boundary document

### Stats

Files 1

Lines of code 268

Blank lines 59

Bytes 17187

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

### Document

Headings 15

Mermaid blocks 0

Path references 14

Reference constructs 0

Frontmatter fields 0

spine:1
**spine** · document has no --- frontmatter header

bare-path:42
**conventions** · path in prose must be a code span — expected: `_code.info.generated/mermaid-charts.generated.md`

The source is served as text at [the document](https://banes-lab.com/static/source/generated/source.01dec5d76ae62714b8a134348dbed8430d5bc097cf0dfcb993efe2e52d8e4d7e.generated.txt)

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.01dec5d76ae62714b8a134348dbed8430d5bc097cf0dfcb993efe2e52d8e4d7e.generated.txt)

[root](#folder-patterns)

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

[root](#folder-patterns)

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

[root](#folder-patterns)

## configuration

A **container** holding **19** files, **713** lines of code, **208** definitions and **0** call edges.

### Stats

Files 19

Lines of code 713

Blank lines 146

Bytes 34067

Definitions 208

Exported 195

Callable 80

Call edges 0

isolated flow 167

leaf flow 41

Findings no anomalies

the folder's walk 1664 steps

### Folders

[configs](#folder-patterns-configuration-configs)

A **concern** on the **infrastructure** layer holding **1** file, **42** lines of code, **4** definitions and **0** call edges.

[constants](#folder-patterns-configuration-constants)

A **concern** on the **infrastructure** layer holding **5** files, **120** lines of code, **70** definitions and **0** call edges.

[generated](#folder-patterns-configuration-generated)

A **subject** holding **1** file, **78** lines of code, **5** definitions and **0** call edges.

[strings](#folder-patterns-configuration-strings)

A **concern** on the **product** layer holding **10** files, **376** lines of code, **117** definitions and **0** call edges.

[styles](#folder-patterns-configuration-styles)

A **concern** on the **product** layer holding **1** file, **66** lines of code, **5** definitions and **0** call edges.

[tokens](#folder-patterns-configuration-tokens)

A **concern** on the **product** layer holding **1** file, **31** lines of code, **7** definitions and **0** call edges.

[root](#folder-patterns) [configuration](#folder-patterns-configuration)

## configs

A **concern** on the **infrastructure** layer holding **1** file, **42** lines of code, **4** definitions and **0** call edges.

### Stats

Files 1

Lines of code 42

Blank lines 4

Bytes 2257

Definitions 4

Exported 3

Callable 1

Call edges 0

isolated flow 4

Findings no anomalies

### Files

[invocation.config.ts](#file-patterns-configuration-configs-invocation-config-ts)

- Subject: invocation
- Concern: config
- Layer: infrastructure
- 42 lines of code
- 4 definitions
- 0 call edges

[root](#folder-patterns) [configuration](#folder-patterns-configuration) [configs](#folder-patterns-configuration-configs)

## invocation.config.ts

- Subject: invocation
- Concern: config
- Layer: infrastructure

### Stats

Files 1

Lines of code 42

Blank lines 4

Bytes 2257

Definitions 4

Exported 3

Callable 1

Call edges 0

isolated flow 4

Findings no anomalies

commandOf:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PATTERN_ARGV:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REPORT_ARGV:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

AXIS_ARGV:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 155 steps

### Syntax kinds

property_identifier 71

identifier 53

pair 48

member_expression 23

object 16

import_specifier 13

string_fragment 12

string 10

### Once only

program 1

function_expression 1

formal_parameters 1

required_parameter 1

statement_block 1

return_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.c6c2079aa4af2ebc6848c81a24993a61e4204def245409e1b1f67ff9c1886405.generated.txt)

[root](#folder-patterns) [configuration](#folder-patterns-configuration)

## constants

A **concern** on the **infrastructure** layer holding **5** files, **120** lines of code, **70** definitions and **0** call edges.

### Stats

Files 5

Lines of code 120

Blank lines 46

Bytes 6485

Definitions 70

Exported 61

Callable 0

Call edges 0

isolated flow 70

Findings no anomalies

### Files

[graph.constants.ts](#file-patterns-configuration-constants-graph-constants-ts)

- Subject: graph
- Concern: constants
- Layer: infrastructure
- 3 lines of code
- 3 definitions
- 0 call edges

[invocation.constants.ts](#file-patterns-configuration-constants-invocation-constants-ts)

- Subject: invocation
- Concern: constants
- Layer: infrastructure
- 29 lines of code
- 12 definitions
- 0 call edges

[math.constants.ts](#file-patterns-configuration-constants-math-constants-ts)

- Subject: math
- Concern: constants
- Layer: infrastructure
- 34 lines of code
- 12 definitions
- 0 call edges

[report.constants.ts](#file-patterns-configuration-constants-report-constants-ts)

- Subject: report
- Concern: constants
- Layer: infrastructure
- 21 lines of code
- 20 definitions
- 0 call edges

[walk.constants.ts](#file-patterns-configuration-constants-walk-constants-ts)

- Subject: walk
- Concern: constants
- Layer: infrastructure
- 33 lines of code
- 23 definitions
- 0 call edges

[root](#folder-patterns) [configuration](#folder-patterns-configuration) [constants](#folder-patterns-configuration-constants)

## graph.constants.ts

- Subject: graph
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 3

Blank lines 2

Bytes 124

Definitions 3

Exported 3

Callable 0

Call edges 0

isolated flow 3

Findings no anomalies

SOURCE_ID:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ANALYSIS_RUNG:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SOURCE_RUNG:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 9 steps

### Syntax kinds

export_statement 3

lexical_declaration 3

variable_declarator 3

identifier 3

string 3

string_fragment 3

program 1

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.d2307ec7463a8fee46c6b7364238eb0bb1f3cf7c047a8a089d533091ef2c2ac3.generated.txt)

[root](#folder-patterns) [configuration](#folder-patterns-configuration) [constants](#folder-patterns-configuration-constants)

## invocation.constants.ts

- Subject: invocation
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 29

Blank lines 11

Bytes 945

Definitions 12

Exported 12

Callable 0

Call edges 0

isolated flow 12

Findings no anomalies

ENTRYPOINT_FILES:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PATTERN_FLAG_NAMES:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REPORT_FLAG_NAMES:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

COMMANDS:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NO_CACHE_ENV:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NO_CACHE_ON:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LIST_SEPARATOR:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

JSON_INDENT:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DEFAULT_SYNTH_COUNT:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SNAPSHOT_DIR:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DEFAULT_RESULTS:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FAILURE_EXIT:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 54 steps

### Syntax kinds

string 23

string_fragment 23

pair 18

property_identifier 18

export_statement 12

lexical_declaration 12

variable_declarator 12

identifier 12

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.09c9d69e73c324a27e5f08702f5d57d4266fed420a7b9234311e1c855b8d6692.generated.txt)

[root](#folder-patterns) [configuration](#folder-patterns-configuration) [constants](#folder-patterns-configuration-constants)

## math.constants.ts

- Subject: math
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 34

Blank lines 4

Bytes 1178

Definitions 12

Exported 3

Callable 0

Call edges 0

isolated flow 12

Findings no anomalies

LOGIC:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GRAPH:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ALGEBRA:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ANALYSIS:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

OPTIMIZATION:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TOPOLOGY:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PROBABILITY:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

INFORMATION_THEORY:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DYNAMICAL_SYSTEMS:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MATH_TYPES:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ANALYSIS_MATH_TYPE:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ROUNDING:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 91 steps

### Syntax kinds

identifier 36

pair 22

property_identifier 22

lexical_declaration 12

variable_declarator 12

string 11

string_fragment 11

type_identifier 5

### Once only

program 1

predefined_type 1

new_expression 1

arguments 1

as_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.442d92c33d3625b2825f1ca6cf98df8bc161e402b9f28d50b27e64e8d35c2cc8.generated.txt)

[root](#folder-patterns) [configuration](#folder-patterns-configuration) [constants](#folder-patterns-configuration-constants)

## report.constants.ts

- Subject: report
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 21

Blank lines 20

Bytes 2438

Definitions 20

Exported 20

Callable 0

Call edges 0

isolated flow 20

Findings no anomalies

WALK_MAIN:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WALK_NESTED:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CELLS_ID:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NESTED_SUFFIX:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HTML_SUFFIX:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GENERATED_PAGE_SUFFIX:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SVG_SUFFIX:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SLUG_JOIN:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ROOT_PAGE:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MODULE_SCOPE:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

INLINE_THRESHOLD:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FALLBACK_STATE:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HIGH_SEVERITY:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MEDIUM_SEVERITY:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ARTIFACT_SUFFIXES:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HEAL_ATTEMPTS:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CACHE_NAME:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BAR_MIN:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BAR_FULL:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REPORT_SCRIPT:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 67 steps

### Syntax kinds

identifier 25

string_fragment 23

export_statement 20

lexical_declaration 20

variable_declarator 20

string 17

number 4

template_substitution 3

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

type_annotation 1

readonly_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.e71b39a09ae4dff752e5c13b3fb72f41d47eac976db7285768126deeea96d131.generated.txt)

[root](#folder-patterns) [configuration](#folder-patterns-configuration) [constants](#folder-patterns-configuration-constants)

## walk.constants.ts

- Subject: walk
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 33

Blank lines 9

Bytes 1800

Definitions 23

Exported 23

Callable 0

Call edges 0

isolated flow 23

Findings no anomalies

HALF:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HEX_CLASS:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HEX_STATE_PREFIX:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HEX_FLAG_PREFIX:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HEX_PATH_CLASS:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HEX_ARROW_CLASS:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HEX_WARN_CLASS:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HEX_WARN_PREFIX:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HEX_WARN_TEXT_CLASS:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HEX_EMPTY_CLASS:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HEX_REF_ATTRIBUTE:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REF_RADIX:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CELL_COLUMNS:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

STATE_READ:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

STATE_CALL:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

STATE_WRITE:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

STATE_DECLARE:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

STATE_CONTROL:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

STATE_STRUCT:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

STATE_RULES:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MEANINGFUL_STATES:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HARDEN_TOKENS:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FORBIDDEN_MARKUP:42
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 95 steps

### Syntax kinds

string 59

string_fragment 59

identifier 35

export_statement 23

lexical_declaration 23

variable_declarator 23

array 10

pair 10

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

generic_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.38b5f022f92613c690f337cdecd7759fcf1136fa15289d7dff0ab9e6331a29fd.generated.txt)

[root](#folder-patterns) [configuration](#folder-patterns-configuration)

## generated

A **subject** holding **1** file, **78** lines of code, **5** definitions and **0** call edges.

### Stats

Files 1

Lines of code 78

Blank lines 4

Bytes 1243

Definitions 5

Exported 5

Callable 0

Call edges 0

isolated flow 5

Findings no anomalies

### Files

[axis.generated.ts](#file-patterns-configuration-generated-axis-generated-ts)

- outside the naming grammar
- generated on build
- 78 lines of code
- 5 definitions
- 0 call edges

[root](#folder-patterns) [configuration](#folder-patterns-configuration) [generated](#folder-patterns-configuration-generated)

## axis.generated.ts

- outside the naming grammar
- generated on build

### Stats

Files 1

Lines of code 78

Blank lines 4

Bytes 1243

Definitions 5

Exported 5

Callable 0

Call edges 0

isolated flow 5

Findings no anomalies

ONTOLOGY_AXIS:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ANALYSIS_AXIS:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REPRESENTATION_AXIS:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REASONING_AXIS:58
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MATH_TYPE_AXIS:70
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 15 steps

### Syntax kinds

string 68

string_fragment 68

export_statement 5

lexical_declaration 5

variable_declarator 5

identifier 5

as_expression 5

array 5

### Once only

program 1

[root](#folder-patterns) [configuration](#folder-patterns-configuration)

## strings

A **concern** on the **product** layer holding **10** files, **376** lines of code, **117** definitions and **0** call edges.

### Stats

Files 10

Lines of code 376

Blank lines 81

Bytes 18059

Definitions 117

Exported 117

Callable 77

Call edges 0

isolated flow 76

leaf flow 41

Findings no anomalies

### Files

[axis.strings.ts](#file-patterns-configuration-strings-axis-strings-ts)

- Subject: axis
- Concern: strings
- Layer: product
- 12 lines of code
- 5 definitions
- 0 call edges

[code.strings.ts](#file-patterns-configuration-strings-code-strings-ts)

- Subject: code
- Concern: strings
- Layer: product
- 34 lines of code
- 8 definitions
- 0 call edges

[graph.strings.ts](#file-patterns-configuration-strings-graph-strings-ts)

- Subject: graph
- Concern: strings
- Layer: product
- 21 lines of code
- 7 definitions
- 0 call edges

[markup.strings.ts](#file-patterns-configuration-strings-markup-strings-ts)

- Subject: markup
- Concern: strings
- Layer: product
- 8 lines of code
- 4 definitions
- 0 call edges

[operation.strings.ts](#file-patterns-configuration-strings-operation-strings-ts)

- Subject: operation
- Concern: strings
- Layer: product
- 1 lines of code
- 1 definitions
- 0 call edges

[pattern.strings.ts](#file-patterns-configuration-strings-pattern-strings-ts)

- Subject: pattern
- Concern: strings
- Layer: product
- 33 lines of code
- 11 definitions
- 0 call edges

[report.strings.ts](#file-patterns-configuration-strings-report-strings-ts)

- Subject: report
- Concern: strings
- Layer: product
- 73 lines of code
- 27 definitions
- 0 call edges

[representation.strings.ts](#file-patterns-configuration-strings-representation-strings-ts)

- Subject: representation
- Concern: strings
- Layer: product
- 135 lines of code
- 35 definitions
- 0 call edges

[schema.strings.ts](#file-patterns-configuration-strings-schema-strings-ts)

- Subject: schema
- Concern: strings
- Layer: product
- 36 lines of code
- 14 definitions
- 0 call edges

[walk.strings.ts](#file-patterns-configuration-strings-walk-strings-ts)

- Subject: walk
- Concern: strings
- Layer: product
- 23 lines of code
- 5 definitions
- 0 call edges

[root](#folder-patterns) [configuration](#folder-patterns-configuration) [strings](#folder-patterns-configuration-strings)

## axis.strings.ts

- Subject: axis
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 12

Blank lines 4

Bytes 662

Definitions 5

Exported 5

Callable 3

Call edges 0

isolated flow 3

leaf flow 2

Findings no anomalies

unknownTag:1
**leaf** · `in 3` · `out 0`
calls: none
called by: [coordinate](39-Anatomy.GovLab-Patterns#file-patterns-core-factories-axis-factory-ts), [coordinate](39-Anatomy.GovLab-Patterns#file-patterns-core-factories-axis-factory-ts), [coordinate](39-Anatomy.GovLab-Patterns#file-patterns-core-factories-axis-factory-ts)

unknownRung:5
**leaf** · `in 1` · `out 0`
calls: none
called by: [coordinate](39-Anatomy.GovLab-Patterns#file-patterns-core-factories-axis-factory-ts)

AXIS_NAMES:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

AXIS_ARGV_SUMMARY:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

axisGenerated:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 42 steps

### Syntax kinds

identifier 18

string_fragment 11

type_annotation 8

predefined_type 8

export_statement 5

lexical_declaration 5

variable_declarator 5

required_parameter 5

### Once only

program 1

as_expression 1

object 1

escape_sequence 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.ca173890cc76aa50258308de0bdbb5a5470108f6d29a62bde04fbced8bb5b3b4.generated.txt)

[root](#folder-patterns) [configuration](#folder-patterns-configuration) [strings](#folder-patterns-configuration-strings)

## code.strings.ts

- Subject: code
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 34

Blank lines 7

Bytes 1745

Definitions 8

Exported 8

Callable 4

Call edges 0

isolated flow 6

leaf flow 2

Findings no anomalies

duplicateDetail:33
**leaf** · `in 1` · `out 0`
calls: none
called by: [duplicateGroups](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-definition-analyzer-ts)

crossConcernDetail:37
**leaf** · `in 1` · `out 0`
calls: none
called by: [crossConcernFindings](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-concern-analyzer-ts)

FINDING_KINDS:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REMEDY:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DEAD_DETAIL:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

cycleDetail:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

importCycleDetail:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MEMBER_ARROW:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 75 steps

### Syntax kinds

identifier 32

string_fragment 20

predefined_type 13

string 12

type_annotation 12

property_identifier 10

export_statement 8

lexical_declaration 8

### Once only

program 1

as_expression 1

object 1

generic_type 1

type_identifier 1

type_arguments 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.152e0a699083cfb20b61f04de179849ba730c23f0cd20e4344ac53430e29ed76.generated.txt)

[root](#folder-patterns) [configuration](#folder-patterns-configuration) [strings](#folder-patterns-configuration-strings)

## graph.strings.ts

- Subject: graph
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 21

Blank lines 6

Bytes 972

Definitions 7

Exported 7

Callable 7

Call edges 0

leaf flow 7

Findings no anomalies

producedTwice:1
**leaf** · `in 1` · `out 0`
calls: none
called by: [indexNodes](39-Anatomy.GovLab-Patterns#file-patterns-core-validators-graph-validator-ts)

missingProducer:5
**leaf** · `in 1` · `out 0`
calls: none
called by: [checkEdges](39-Anatomy.GovLab-Patterns#file-patterns-core-validators-graph-validator-ts)

ownProducer:9
**leaf** · `in 1` · `out 0`
calls: none
called by: [checkEdges](39-Anatomy.GovLab-Patterns#file-patterns-core-validators-graph-validator-ts)

effectCycle:13
**leaf** · `in 1` · `out 0`
calls: none
called by: [walk](39-Anatomy.GovLab-Patterns#file-patterns-core-validators-graph-validator-ts)

stepsBack:17
**leaf** · `in 1` · `out 0`
calls: none
called by: [checkMonotone](39-Anatomy.GovLab-Patterns#file-patterns-core-validators-graph-validator-ts)

orphanNode:21
**leaf** · `in 1` · `out 0`
calls: none
called by: [checkReachable](39-Anatomy.GovLab-Patterns#file-patterns-core-validators-graph-validator-ts)

deadNode:25
**leaf** · `in 1` · `out 0`
calls: none
called by: [checkReachable](39-Anatomy.GovLab-Patterns#file-patterns-core-validators-graph-validator-ts)

the file's walk 69 steps

### Syntax kinds

identifier 32

type_annotation 16

predefined_type 16

string_fragment 16

required_parameter 9

template_substitution 9

export_statement 7

lexical_declaration 7

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.84e955b852b4a32570325a782c63554a627c1937df73273c21506614477848d6.generated.txt)

[root](#folder-patterns) [configuration](#folder-patterns-configuration) [strings](#folder-patterns-configuration-strings)

## markup.strings.ts

- Subject: markup
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 8

Blank lines 3

Bytes 383

Definitions 4

Exported 4

Callable 2

Call edges 0

isolated flow 3

leaf flow 1

Findings no anomalies

unsafeSvg:9
**leaf** · `in 1` · `out 0`
calls: none
called by: [assertHardened](39-Anatomy.GovLab-Patterns#file-patterns-core-validators-markup-validator-ts)

MISSING_VIEWBOX:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MALFORMED_ROOT:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

forbiddenToken:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 27 steps

### Syntax kinds

identifier 12

string_fragment 6

type_annotation 5

predefined_type 5

export_statement 4

lexical_declaration 4

variable_declarator 4

required_parameter 3

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.123d6a59c9195970d617736280b1ab45fad3c2f186b2cfc9baf4d3ff600b11ab.generated.txt)

[root](#folder-patterns) [configuration](#folder-patterns-configuration) [strings](#folder-patterns-configuration-strings)

## operation.strings.ts

- Subject: operation
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 1

Blank lines 0

Bytes 58

Definitions 1

Exported 1

Callable 0

Call edges 0

isolated flow 1

Findings no anomalies

NO_APPLY_HANDLER:1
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

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.99606388282ef4dbbd7473078ad9b1fc874bfaab3f46e4e443d39cb5dc3583af.generated.txt)

[root](#folder-patterns) [configuration](#folder-patterns-configuration) [strings](#folder-patterns-configuration-strings)

## pattern.strings.ts

- Subject: pattern
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 33

Blank lines 10

Bytes 2041

Definitions 11

Exported 11

Callable 7

Call edges 0

leaf flow 6

isolated flow 5

Findings no anomalies

faceRegistered:1
**leaf** · `in 1` · `out 0`
calls: none
called by: [definePatternFace](39-Anatomy.GovLab-Patterns#file-patterns-core-registries-pattern-registry-ts)

faceCycle:5
**leaf** · `in 1` · `out 0`
calls: none
called by: [buildFace](39-Anatomy.GovLab-Patterns#file-patterns-core-registries-pattern-registry-ts)

faceUnregistered:9
**leaf** · `in 1` · `out 0`
calls: none
called by: [buildFace](39-Anatomy.GovLab-Patterns#file-patterns-core-registries-pattern-registry-ts)

analyzeRefusal:33
**leaf** · `in 1` · `out 0`
calls: none
called by: [assertRepresentable](39-Anatomy.GovLab-Patterns#file-patterns-runtime-entrypoints-pattern-entrypoint-ts)

analyzeWrote:37
**leaf** · `in 1` · `out 0`
calls: none
called by: [analyzeCommand](39-Anatomy.GovLab-Patterns#file-patterns-runtime-entrypoints-pattern-entrypoint-ts)

windowWrote:41
**leaf** · `in 1` · `out 0`
calls: none
called by: [streamWindows](39-Anatomy.GovLab-Patterns#file-patterns-runtime-entrypoints-pattern-entrypoint-ts)

PATTERN_ARGV_SUMMARY:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

COMMAND_POSITIONAL:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SOURCE_POSITIONAL:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PATTERN_FLAGS:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

unknownCommand:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 90 steps

### Syntax kinds

identifier 38

string_fragment 24

type_annotation 17

predefined_type 17

export_statement 11

lexical_declaration 11

variable_declarator 11

required_parameter 10

### Once only

program 1

as_expression 1

object 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.a65bab8734454209b89d794be33815d3936f9c61daf4eed030adfd2dda593bd2.generated.txt)

[root](#folder-patterns) [configuration](#folder-patterns-configuration) [strings](#folder-patterns-configuration-strings)

## report.strings.ts

- Subject: report
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 73

Blank lines 26

Bytes 4057

Definitions 27

Exported 27

Callable 15

Call edges 0

isolated flow 16

leaf flow 11

Findings no anomalies

healNote:57
**leaf** · `in 1` · `out 0`
calls: none
called by: [runOne](39-Anatomy.GovLab-Patterns#file-patterns-runtime-entrypoints-report-entrypoint-ts)

moduleWritten:61
**leaf** · `in 1` · `out 0`
calls: none
called by: [writeModule](39-Anatomy.GovLab-Patterns#file-patterns-runtime-entrypoints-report-entrypoint-ts)

writeSummary:65
**leaf** · `in 1` · `out 0`
calls: none
called by: [writeAll](39-Anatomy.GovLab-Patterns#file-patterns-runtime-entrypoints-report-entrypoint-ts)

moduleDrift:69
**leaf** · `in 1` · `out 0`
calls: none
called by: [runOne](39-Anatomy.GovLab-Patterns#file-patterns-runtime-entrypoints-report-entrypoint-ts)

healedModules:73
**leaf** · `in 1` · `out 0`
calls: none
called by: [reportHeal](39-Anatomy.GovLab-Patterns#file-patterns-core-coordinators-report-coordinator-ts)

rewrittenModules:77
**leaf** · `in 1` · `out 0`
calls: none
called by: [reportHeal](39-Anatomy.GovLab-Patterns#file-patterns-core-coordinators-report-coordinator-ts)

driftModules:81
**leaf** · `in 1` · `out 0`
calls: none
called by: [reportHeal](39-Anatomy.GovLab-Patterns#file-patterns-core-coordinators-report-coordinator-ts)

modulesClean:85
**leaf** · `in 1` · `out 0`
calls: none
called by: [reportHeal](39-Anatomy.GovLab-Patterns#file-patterns-core-coordinators-report-coordinator-ts)

svgCollection:89
**leaf** · `in 1` · `out 0`
calls: none
called by: [writeSvgCollection](39-Anatomy.GovLab-Patterns#file-patterns-core-persistence-report-persistence-ts)

masterWritten:93
**leaf** · `in 1` · `out 0`
calls: none
called by: [writeHexMaster](39-Anatomy.GovLab-Patterns#file-patterns-core-persistence-report-persistence-ts)

unreadableManifest:97
**leaf** · `in 1` · `out 0`
calls: none
called by: [readJsonSafe](39-Anatomy.GovLab-Patterns#file-patterns-core-loaders-package-loader-ts)

REPORT_HEADINGS:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NESTED_COLUMNS:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SYMBOL_COLUMNS:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SYNTAX_COLUMNS:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NO_DEFINITIONS:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RARE_ROW:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DEPTH_PREFIX:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

INSPECT_HINT:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

nestedCount:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

summaryLine:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

nestedTip:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pageLabel:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REPORT_ARGV_SUMMARY:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REPORT_FLAGS:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MODULE_POSITIONAL:48
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HEAL_NOTES:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 233 steps

### Syntax kinds

identifier 100

string_fragment 70

type_annotation 44

predefined_type 44

string 32

template_substitution 30

export_statement 27

lexical_declaration 27

### Once only

program 1

binary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.0728cd55f25489a762e659b4d8a05a9759f116ca6454d569b21f1f347b005016.generated.txt)

[root](#folder-patterns) [configuration](#folder-patterns-configuration) [strings](#folder-patterns-configuration-strings)

## representation.strings.ts

- Subject: representation
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 135

Blank lines 7

Bytes 5535

Definitions 35

Exported 35

Callable 27

Call edges 0

isolated flow 35

Findings no anomalies

DISTRIBUTION_STRINGS:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

freqExplained:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

freqObserved:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

seasonalityObserved:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

uniformExplained:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

uniformObserved:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

VECTOR_STRINGS:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

anomalyExplained:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

autocorExplained:42
**isolated** · `in 0` · `out 0`
calls: none
called by: none

distributionExplained:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

distributionObserved:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SEQUENCE_STRINGS:55
**isolated** · `in 0` · `out 0`
calls: none
called by: none

predictionExplained:56
**isolated** · `in 0` · `out 0`
calls: none
called by: none

predictionObserved:59
**isolated** · `in 0` · `out 0`
calls: none
called by: none

runsObserved:63
**isolated** · `in 0` · `out 0`
calls: none
called by: none

transitionsExplained:66
**isolated** · `in 0` · `out 0`
calls: none
called by: none

transitionsObserved:71
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GRID_STRINGS:76
**isolated** · `in 0` · `out 0`
calls: none
called by: none

densityExplained:77
**isolated** · `in 0` · `out 0`
calls: none
called by: none

densityObserved:80
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TREE_STRINGS:85
**isolated** · `in 0` · `out 0`
calls: none
called by: none

structureExplained:90
**isolated** · `in 0` · `out 0`
calls: none
called by: none

structureObserved:93
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GRAPH_STRINGS:98
**isolated** · `in 0` · `out 0`
calls: none
called by: none

combinatoricsExplained:99
**isolated** · `in 0` · `out 0`
calls: none
called by: none

combinatoricsObserved:102
**isolated** · `in 0` · `out 0`
calls: none
called by: none

compositionExplained:105
**isolated** · `in 0` · `out 0`
calls: none
called by: none

compositionObserved:108
**isolated** · `in 0` · `out 0`
calls: none
called by: none

cooccurrenceObserved:112
**isolated** · `in 0` · `out 0`
calls: none
called by: none

orderedExplained:119
**isolated** · `in 0` · `out 0`
calls: none
called by: none

orderedObserved:122
**isolated** · `in 0` · `out 0`
calls: none
called by: none

uniformityExplained:127
**isolated** · `in 0` · `out 0`
calls: none
called by: none

uniformityObserved:130
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NULL_MODEL_LABELS:135
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PREDICTION_METHODS:142
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 317 steps

### Syntax kinds

identifier 102

string_fragment 84

type_annotation 77

predefined_type 77

property_identifier 62

required_parameter 47

template_substitution 47

pair 32

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.7ce6af2ebdb12968a676b40ed8fb5e28a1c37a07e169909ca2cc50997943463a.generated.txt)

[root](#folder-patterns) [configuration](#folder-patterns-configuration) [strings](#folder-patterns-configuration-strings)

## schema.strings.ts

- Subject: schema
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 36

Blank lines 13

Bytes 1812

Definitions 14

Exported 14

Callable 11

Call edges 0

leaf flow 11

isolated flow 3

Findings no anomalies

notAnObject:21
**leaf** · `in 2` · `out 0`
calls: none
called by: [detectSchema](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-schema-analyzer-ts), [validateRecord](39-Anatomy.GovLab-Patterns#file-patterns-core-validators-schema-validator-ts)

invalidSchemaField:41
**leaf** · `in 2` · `out 0`
calls: none
called by: [fieldFromDict](39-Anatomy.GovLab-Patterns#file-patterns-core-parsers-schema-parser-ts), [fieldFromDict](39-Anatomy.GovLab-Patterns#file-patterns-core-parsers-schema-parser-ts)

unsupportedValue:5
**leaf** · `in 1` · `out 0`
calls: none
called by: [kindOf](39-Anatomy.GovLab-Patterns#file-patterns-core-classifiers-schema-classifier-ts)

mixedPrimitives:9
**leaf** · `in 1` · `out 0`
calls: none
called by: [resolvePrimitive](39-Anatomy.GovLab-Patterns#file-patterns-core-classifiers-schema-classifier-ts)

heterogeneousKinds:13
**leaf** · `in 1` · `out 0`
calls: none
called by: [result](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-field-aggregator-ts)

unresolvedKind:17
**leaf** · `in 1` · `out 0`
calls: none
called by: [result](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-field-aggregator-ts)

requiredField:25
**leaf** · `in 1` · `out 0`
calls: none
called by: [validateField](39-Anatomy.GovLab-Patterns#file-patterns-core-validators-schema-validator-ts)

kindMismatch:29
**leaf** · `in 1` · `out 0`
calls: none
called by: [validateField](39-Anatomy.GovLab-Patterns#file-patterns-core-validators-schema-validator-ts)

primitiveMismatch:33
**leaf** · `in 1` · `out 0`
calls: none
called by: [validateField](39-Anatomy.GovLab-Patterns#file-patterns-core-validators-schema-validator-ts)

unknownRecordFields:37
**leaf** · `in 1` · `out 0`
calls: none
called by: [validateRecord](39-Anatomy.GovLab-Patterns#file-patterns-core-validators-schema-validator-ts)

unknownMappingFields:45
**leaf** · `in 1` · `out 0`
calls: none
called by: [validateMapping](39-Anatomy.GovLab-Patterns#file-patterns-core-validators-schema-validator-ts)

NO_RECORDS:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SCHEMA_NOT_ARRAY:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NULL_PRIMITIVE:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 123 steps

### Syntax kinds

identifier 57

type_annotation 27

predefined_type 27

string_fragment 21

required_parameter 16

template_substitution 16

export_statement 14

lexical_declaration 14

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.38524a3ea00c5956fb5e23bcb9ac379b269c632706f0e0710201dee5a364f02d.generated.txt)

[root](#folder-patterns) [configuration](#folder-patterns-configuration) [strings](#folder-patterns-configuration-strings)

## walk.strings.ts

- Subject: walk
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 23

Blank lines 5

Bytes 794

Definitions 5

Exported 5

Callable 1

Call edges 0

isolated flow 4

leaf flow 1

Findings no anomalies

walkSubtitle:17
**leaf** · `in 2` · `out 0`
calls: none
called by: [toPageRender](39-Anatomy.GovLab-Patterns#file-patterns-core-coordinators-page-coordinator-ts), [toPageRender](39-Anatomy.GovLab-Patterns#file-patterns-core-coordinators-page-coordinator-ts)

DEFAULT_WALK_TITLE:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EMPTY_WALK_NOTE:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WARN_MARK:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

STATE_LEGEND:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 54 steps

### Syntax kinds

identifier 21

string_fragment 12

pair 12

property_identifier 12

string 11

import_specifier 7

object 6

export_statement 5

### Once only

program 1

function_expression 1

formal_parameters 1

required_parameter 1

statement_block 1

return_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.a9370d69cc30e074244d20c8a3d4f2a12e93d7c30b0b5b247bcd4ea55bafd3c1.generated.txt)

[root](#folder-patterns) [configuration](#folder-patterns-configuration)

## styles

A **concern** on the **product** layer holding **1** file, **66** lines of code, **5** definitions and **0** call edges.

### Stats

Files 1

Lines of code 66

Blank lines 4

Bytes 5111

Definitions 5

Exported 2

Callable 2

Call edges 0

isolated flow 5

Findings no anomalies

### Files

[report.style.ts](#file-patterns-configuration-styles-report-style-ts)

- Subject: report
- Concern: style
- Layer: product
- 66 lines of code
- 5 definitions
- 0 call edges

[root](#folder-patterns) [configuration](#folder-patterns-configuration) [styles](#folder-patterns-configuration-styles)

## report.style.ts

- Subject: report
- Concern: style
- Layer: product

### Stats

Files 1

Lines of code 66

Blank lines 4

Bytes 5111

Definitions 5

Exported 2

Callable 2

Call edges 0

isolated flow 5

Findings no anomalies

stateRules:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

severityRules:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

color:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HEX_STYLES:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REPORT_STYLES:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 96 steps

### Syntax kinds

identifier 46

string_fragment 19

template_substitution 17

import_specifier 13

call_expression 9

member_expression 9

property_identifier 9

arguments 9

### Once only

program 1

array 1

spread_element 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.223be8df4a6907e4336db002d21c647b64f93c546655eb994352901c228fe7e3.generated.txt)

[root](#folder-patterns) [configuration](#folder-patterns-configuration)

## tokens

A **concern** on the **product** layer holding **1** file, **31** lines of code, **7** definitions and **0** call edges.

### Stats

Files 1

Lines of code 31

Blank lines 7

Bytes 912

Definitions 7

Exported 7

Callable 0

Call edges 0

isolated flow 7

Findings no anomalies

### Files

[walk.tokens.ts](#file-patterns-configuration-tokens-walk-tokens-ts)

- Subject: walk
- Concern: tokens
- Layer: product
- 31 lines of code
- 7 definitions
- 0 call edges

[root](#folder-patterns) [configuration](#folder-patterns-configuration) [tokens](#folder-patterns-configuration-tokens)

## walk.tokens.ts

- Subject: walk
- Concern: tokens
- Layer: product

### Stats

Files 1

Lines of code 31

Blank lines 7

Bytes 912

Definitions 7

Exported 7

Callable 0

Call edges 0

isolated flow 7

Findings no anomalies

COLOR_FALLBACK:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MUTED_COLOR:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FLAG_FALLBACK:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

STATE_COLOR:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SEVERITY_COLOR:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FLOW_COLOR:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DEPENDENTS_COLOR:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 49 steps

### Syntax kinds

string 24

string_fragment 24

identifier 23

array 16

export_statement 7

lexical_declaration 7

variable_declarator 7

import_specifier 6

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.48d0f83eb9d82031f917a3c0e38bfa4e154ee43a6ea3a9d9f171929f3ea20fe2.generated.txt)

[root](#folder-patterns)

## core

A **container** holding **104** files, **5077** lines of code, **1287** definitions and **468** call edges.

### Stats

Files 104

Lines of code 5077

Blank lines 551

Bytes 215334

Definitions 1287

Exported 615

Callable 470

Call edges 468

isolated flow 923

leaf flow 138

entry flow 123

relay flow 103

Findings no anomalies

### Folders

[aggregators](#folder-patterns-core-aggregators)

A **concern** on the **processing** layer holding **7** files, **713** lines of code, **195** definitions and **67** call edges.

[analyzers](#folder-patterns-core-analyzers)

A **concern** on the **processing** layer holding **11** files, **878** lines of code, **263** definitions and **36** call edges.

[caches](#folder-patterns-core-caches)

A **concern** on the **infrastructure** layer holding **1** file, **20** lines of code, **6** definitions and **1** call edge.

[classifiers](#folder-patterns-core-classifiers)

A **concern** on the **application** layer holding **2** files, **78** lines of code, **21** definitions and **9** call edges.

[converters](#folder-patterns-core-converters)

A **concern** on the **processing** layer holding **15** files, **785** lines of code, **122** definitions and **90** call edges.

[coordinators](#folder-patterns-core-coordinators)

A **concern** on the **application** layer holding **5** files, **358** lines of code, **68** definitions and **41** call edges.

[counters](#folder-patterns-core-counters)

A **concern** on the **operations** layer holding **3** files, **67** lines of code, **16** definitions and **7** call edges.

[factories](#folder-patterns-core-factories)

A **concern** on the **infrastructure** layer holding **11** files, **262** lines of code, **56** definitions and **15** call edges.

[formatters](#folder-patterns-core-formatters)

A **concern** on the **processing** layer holding **3** files, **73** lines of code, **20** definitions and **4** call edges.

[loaders](#folder-patterns-core-loaders)

A **concern** on the **infrastructure** layer holding **5** files, **306** lines of code, **79** definitions and **43** call edges.

[models](#folder-patterns-core-models)

A **concern** on the **domain** layer holding **1** file, **11** lines of code, **4** definitions and **1** call edge.

[normalizers](#folder-patterns-core-normalizers)

A **concern** on the **processing** layer holding **1** file, **8** lines of code, **4** definitions and **0** call edges.

[parsers](#folder-patterns-core-parsers)

A **concern** on the **processing** layer holding **6** files, **426** lines of code, **128** definitions and **35** call edges.

[persistence](#folder-patterns-core-persistence)

A **concern** on the **infrastructure** layer holding **1** file, **69** lines of code, **14** definitions and **5** call edges.

[pipelines](#folder-patterns-core-pipelines)

A **concern** on the **processing** layer holding **2** files, **94** lines of code, **23** definitions and **14** call edges.

[plugins](#folder-patterns-core-plugins)

A **concern** on the **infrastructure** layer holding **6** files, **66** lines of code, **6** definitions and **12** call edges.

[predicates](#folder-patterns-core-predicates)

A **concern** on the **infrastructure** layer holding **5** files, **39** lines of code, **13** definitions and **1** call edge.

[registries](#folder-patterns-core-registries)

A **concern** on the **infrastructure** layer holding **2** files, **68** lines of code, **15** definitions and **4** call edges.

[renderers](#folder-patterns-core-renderers)

A **concern** on the **product** layer holding **2** files, **292** lines of code, **113** definitions and **39** call edges.

[reporters](#folder-patterns-core-reporters)

A **concern** on the **operations** layer holding **1** file, **6** lines of code, **2** definitions and **0** call edges.

[resolvers](#folder-patterns-core-resolvers)

A **concern** on the **infrastructure** layer holding **5** files, **157** lines of code, **56** definitions and **9** call edges.

[selectors](#folder-patterns-core-selectors)

A **concern** on the **application** layer holding **5** files, **97** lines of code, **26** definitions and **5** call edges.

[validators](#folder-patterns-core-validators)

A **concern** on the **processing** layer holding **4** files, **204** lines of code, **37** definitions and **30** call edges.

[root](#folder-patterns) [core](#folder-patterns-core)

## aggregators

A **concern** on the **processing** layer holding **7** files, **713** lines of code, **195** definitions and **67** call edges.

### Stats

Files 7

Lines of code 713

Blank lines 73

Bytes 27444

Definitions 195

Exported 154

Callable 58

Call edges 67

isolated flow 155

entry flow 31

leaf flow 8

relay flow 1

Findings no anomalies

the folder's walk 2549 steps

### Files

[field.aggregator.ts](#file-patterns-core-aggregators-field-aggregator-ts)

- Subject: field
- Concern: aggregator
- Layer: processing
- 56 lines of code
- 13 definitions
- 5 call edges

[representation.distribution.aggregator.ts](#file-patterns-core-aggregators-representation-distribution-aggregator-ts)

- Subject: representation
- Concern: aggregator
- Variant: distribution
- Layer: processing
- 94 lines of code
- 24 definitions
- 11 call edges

[representation.graph.aggregator.ts](#file-patterns-core-aggregators-representation-graph-aggregator-ts)

- Subject: representation
- Concern: aggregator
- Variant: graph
- Layer: processing
- 111 lines of code
- 27 definitions
- 17 call edges

[representation.grid.aggregator.ts](#file-patterns-core-aggregators-representation-grid-aggregator-ts)

- Subject: representation
- Concern: aggregator
- Variant: grid
- Layer: processing
- 55 lines of code
- 19 definitions
- 3 call edges

[representation.sequence.aggregator.ts](#file-patterns-core-aggregators-representation-sequence-aggregator-ts)

- Subject: representation
- Concern: aggregator
- Variant: sequence
- Layer: processing
- 122 lines of code
- 35 definitions
- 10 call edges

[representation.tree.aggregator.ts](#file-patterns-core-aggregators-representation-tree-aggregator-ts)

- Subject: representation
- Concern: aggregator
- Variant: tree
- Layer: processing
- 132 lines of code
- 39 definitions
- 16 call edges

[representation.vector.aggregator.ts](#file-patterns-core-aggregators-representation-vector-aggregator-ts)

- Subject: representation
- Concern: aggregator
- Variant: vector
- Layer: processing
- 143 lines of code
- 38 definitions
- 5 call edges

[root](#folder-patterns) [core](#folder-patterns-core) [aggregators](#folder-patterns-core-aggregators)

## field.aggregator.ts

- Subject: field
- Concern: aggregator
- Layer: processing

### Stats

Files 1

Lines of code 56

Blank lines 4

Bytes 2252

Definitions 13

Exported 13

Callable 3

Call edges 5

isolated flow 11

entry flow 2

Findings no anomalies

result:28
**entry** · `in 0` · `out 3`
calls: [heterogeneousKinds](39-Anatomy.GovLab-Patterns#file-patterns-configuration-strings-schema-strings-ts), [unresolvedKind](39-Anatomy.GovLab-Patterns#file-patterns-configuration-strings-schema-strings-ts), [resolvePrimitive](39-Anatomy.GovLab-Patterns#file-patterns-core-classifiers-schema-classifier-ts)
called by: none

observe:13
**entry** · `in 0` · `out 2`
calls: [isBlank](39-Anatomy.GovLab-Patterns#file-patterns-core-classifiers-schema-classifier-ts), [primitiveOf](39-Anatomy.GovLab-Patterns#file-patterns-core-classifiers-schema-classifier-ts)
called by: none

FieldAccumulator:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

primitives:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lengths:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

present:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

elementNumeric:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sawElement:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

kind:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

kinds:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[kind]: 36

**isolated** · `in 0` · `out 0`
calls: none
called by: none

[firstLength]: 40

**isolated** · `in 0` · `out 0`
calls: none
called by: none

observeList:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 190 steps

### Syntax kinds

identifier 55

property_identifier 45

member_expression 27

arguments 19

this 17

call_expression 14

statement_block 11

import_specifier 10

### Once only

program 1

export_statement 1

class_declaration 1

class_body 1

augmented_assignment_expression 1

arrow_function 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.55662246926aaeb4254d0452ca879d7e6acc59f18912f08c7c7e3984027e4b77.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [aggregators](#folder-patterns-core-aggregators)

## representation.distribution.aggregator.ts

- Subject: representation
- Concern: aggregator
- Variant: distribution
- Layer: processing

### Stats

Files 1

Lines of code 94

Blank lines 10

Bytes 3791

Definitions 24

Exported 22

Callable 8

Call edges 11

isolated flow 20

entry flow 4

Findings no anomalies

result:51
**entry** · `in 0` · `out 6`
calls: [uniformity](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-baseline-analyzer-ts), [entropyBits](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-information-analyzer-ts), [driftOf](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-representation-distribution-analyzer-ts), [overdueOf](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-representation-distribution-analyzer-ts), [temporalOf](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-representation-distribution-analyzer-ts), [witnessesOf](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-representation-distribution-analyzer-ts)
called by: none

update:39
**entry** · `in 0` · `out 2`
calls: [asText](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-field-converter-ts), [foldRecords](39-Anatomy.GovLab-Patterns#file-patterns-core-selectors-record-selector-ts)
called by: none

observe:72
**entry** · `in 0` · `out 2`
calls: [increment](39-Anatomy.GovLab-Patterns#file-patterns-core-counters-base-counter-ts), [increment](39-Anatomy.GovLab-Patterns#file-patterns-core-counters-base-counter-ts)
called by: none

sample:47
**entry** · `in 0` · `out 1`
calls: [weightedChoice](39-Anatomy.GovLab-Patterns#file-patterns-core-selectors-counter-selector-ts)
called by: none

DEFAULT_WINDOW:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DEFAULT_TOP:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DistributionAccumulator:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

counts:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lastSeen:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

indexSum:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

window:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

compressor:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

field:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

windowSize:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

total:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

mode:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

hits:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

trials:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

constructor:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

temperatures:52
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pairs:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

trackMode:83
**isolated** · `in 0` · `out 0`
calls: none
called by: none

updateMode:92
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pushWindow:98
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 323 steps

### Syntax kinds

property_identifier 99

identifier 85

member_expression 63

this 49

arguments 33

call_expression 30

predefined_type 23

number 20

### Once only

program 1

export_statement 1

class_declaration 1

class_body 1

array 1

readonly_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.6afa3cb4eeff98eb13c7d19a7be7b695eb27ce7babf5ab72bba3fd9d4f6b51b2.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [aggregators](#folder-patterns-core-aggregators)

## representation.graph.aggregator.ts

- Subject: representation
- Concern: aggregator
- Variant: graph
- Layer: processing

### Stats

Files 1

Lines of code 111

Blank lines 10

Bytes 4479

Definitions 27

Exported 26

Callable 8

Call edges 17

isolated flow 21

entry flow 6

Findings no anomalies

result:53
**entry** · `in 0` · `out 8`
calls: [uniformity](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-baseline-analyzer-ts), [compositionOf](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-representation-graph-analyzer-ts), [liftOf](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-representation-graph-analyzer-ts), [orderedOf](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-representation-graph-analyzer-ts), [positionalOf](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-representation-graph-analyzer-ts), [slotPatternsOf](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-representation-graph-analyzer-ts), [topPairsOf](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-representation-graph-analyzer-ts), [topEntries](39-Anatomy.GovLab-Patterns#file-patterns-core-selectors-counter-selector-ts)
called by: none

recordMembers:88
**entry** · `in 0` · `out 3`
calls: [combinations2](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-representation-graph-analyzer-ts), [increment](39-Anatomy.GovLab-Patterns#file-patterns-core-counters-base-counter-ts), [increment](39-Anatomy.GovLab-Patterns#file-patterns-core-counters-base-counter-ts)
called by: none

recordPositions:98
**entry** · `in 0` · `out 2`
calls: [increment](39-Anatomy.GovLab-Patterns#file-patterns-core-counters-base-counter-ts), [increment](39-Anatomy.GovLab-Patterns#file-patterns-core-counters-base-counter-ts)
called by: none

observeNumeric:109
**entry** · `in 0` · `out 2`
calls: [countAdjacent](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-representation-graph-analyzer-ts), [increment](39-Anatomy.GovLab-Patterns#file-patterns-core-counters-base-counter-ts)
called by: none

update:40
**entry** · `in 0` · `out 1`
calls: [foldRecords](39-Anatomy.GovLab-Patterns#file-patterns-core-selectors-record-selector-ts)
called by: none

sample:46
**entry** · `in 0` · `out 1`
calls: [weightedSample](39-Anatomy.GovLab-Patterns#file-patterns-core-selectors-counter-selector-ts)
called by: none

DEFAULT_TOP:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GraphAccumulator:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

field:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pairs:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

numeric:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

positions:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sets:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

slots:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

records:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

listRecords:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

edges:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

maxDegree:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

adjacent:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

allNumeric:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

constructor:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

observe:74
**isolated** · `in 0` · `out 0`
calls: none
called by: none

members:82
**isolated** · `in 0` · `out 0`
calls: none
called by: none

counter:100
**isolated** · `in 0` · `out 0`
calls: none
called by: none

i:104
**isolated** · `in 0` · `out 0`
calls: none
called by: none

numbers:110
**isolated** · `in 0` · `out 0`
calls: none
called by: none

values:115
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 415 steps

### Syntax kinds

identifier 127

property_identifier 114

member_expression 75

this 51

arguments 45

call_expression 36

predefined_type 28

accessibility_modifier 21

### Once only

program 1

export_statement 1

class_declaration 1

class_body 1

true 1

array_pattern 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.3a0484cc473c7e9a0d932afa5752d5d9cdec9983211d37c8730a8dcf0b22edc9.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [aggregators](#folder-patterns-core-aggregators)

## representation.grid.aggregator.ts

- Subject: representation
- Concern: aggregator
- Variant: grid
- Layer: processing

### Stats

Files 1

Lines of code 55

Blank lines 8

Bytes 2133

Definitions 19

Exported 15

Callable 6

Call edges 3

isolated flow 16

entry flow 2

leaf flow 1

Findings no anomalies

isNumberPair:11
**leaf** · `in 1` · `out 0`
calls: none
called by: [observe](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-representation-grid-aggregator-ts)

observe:55
**entry** · `in 0` · `out 2`
calls: [isNumberPair](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-representation-grid-aggregator-ts), [increment](39-Anatomy.GovLab-Patterns#file-patterns-core-counters-base-counter-ts)
called by: none

update:28
**entry** · `in 0` · `out 1`
calls: [foldRecords](39-Anatomy.GovLab-Patterns#file-patterns-core-selectors-record-selector-ts)
called by: none

PAIR:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DEFAULT_CELL:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CELL_SEP:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GridAccumulator:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

field:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

cellSize:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

cells:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

points:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

constructor:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sample:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

key:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[cellX = 0, cellY = 0]: 39

**isolated** · `in 0` · `out 0`
calls: none
called by: none

result:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

densestCell:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

densestCount:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[x, y]: 60

**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 194 steps

### Syntax kinds

identifier 65

property_identifier 38

member_expression 26

this 16

binary_expression 15

predefined_type 14

arguments 13

call_expression 12

### Once only

program 1

function_expression 1

type_predicate_annotation 1

type_predicate 1

export_statement 1

class_declaration 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.0cad893ac58b10f50b39370b8c6435be1b3e2cd5c9304a33fb856151aae460c2.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [aggregators](#folder-patterns-core-aggregators)

## representation.sequence.aggregator.ts

- Subject: representation
- Concern: aggregator
- Variant: sequence
- Layer: processing

### Stats

Files 1

Lines of code 122

Blank lines 14

Bytes 4925

Definitions 35

Exported 30

Callable 12

Call edges 10

isolated flow 26

entry flow 7

leaf flow 2

Findings no anomalies

splitKey:17
**leaf** · `in 2` · `out 0`
calls: none
called by: [outgoing](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-representation-sequence-aggregator-ts), [result](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-representation-sequence-aggregator-ts)

transitionKey:13
**leaf** · `in 1` · `out 0`
calls: none
called by: [recordTransition](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-representation-sequence-aggregator-ts)

update:40
**entry** · `in 0` · `out 2`
calls: [asText](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-field-converter-ts), [foldRecords](39-Anatomy.GovLab-Patterns#file-patterns-core-selectors-record-selector-ts)
called by: none

result:54
**entry** · `in 0` · `out 2`
calls: [splitKey](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-representation-sequence-aggregator-ts), [transitionIndependence](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-baseline-analyzer-ts)
called by: none

recordTransition:93
**entry** · `in 0` · `out 2`
calls: [transitionKey](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-representation-sequence-aggregator-ts), [increment](39-Anatomy.GovLab-Patterns#file-patterns-core-counters-base-counter-ts)
called by: none

sample:46
**entry** · `in 0` · `out 1`
calls: [pickIndex](39-Anatomy.GovLab-Patterns#file-patterns-core-selectors-counter-selector-ts)
called by: none

trackRun:104
**entry** · `in 0` · `out 1`
calls: [increment](39-Anatomy.GovLab-Patterns#file-patterns-core-counters-base-counter-ts)
called by: none

outgoing:121
**entry** · `in 0` · `out 1`
calls: [splitKey](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-representation-sequence-aggregator-ts)
called by: none

finalRuns:129
**entry** · `in 0` · `out 1`
calls: [increment](39-Anatomy.GovLab-Patterns#file-patterns-core-counters-base-counter-ts)
called by: none

DEFAULT_TOP:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SEP:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[source = "", target = ""]: 18

**isolated** · `in 0` · `out 0`
calls: none
called by: none

SequenceAccumulator:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

field:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

distinctValues:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

transitions:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

runLengths:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

outgoingMode:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

count:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

prev:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

changes:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

run:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

longest:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

hits:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

trials:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

constructor:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sorted:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pairs:55
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[source, target]: 73

**isolated** · `in 0` · `out 0`
calls: none
called by: none

observe:80
**isolated** · `in 0` · `out 0`
calls: none
called by: none

key:95
**isolated** · `in 0` · `out 0`
calls: none
called by: none

next:97
**isolated** · `in 0` · `out 0`
calls: none
called by: none

best:98
**isolated** · `in 0` · `out 0`
calls: none
called by: none

score:114
**isolated** · `in 0` · `out 0`
calls: none
called by: none

runs:130
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 454 steps

### Syntax kinds

identifier 127

property_identifier 118

member_expression 84

this 55

arguments 49

call_expression 44

predefined_type 42

number 31

### Once only

program 1

template_string 1

export_statement 1

class_declaration 1

class_body 1

readonly_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.a3ffdaa2b85cece478c8192ded97bfe2fed33a11e41b03f783b4529690599c93.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [aggregators](#folder-patterns-core-aggregators)

## representation.tree.aggregator.ts

- Subject: representation
- Concern: aggregator
- Variant: tree
- Layer: processing

### Stats

Files 1

Lines of code 132

Blank lines 14

Bytes 4979

Definitions 39

Exported 22

Callable 10

Call edges 16

isolated flow 29

entry flow 6

leaf flow 3

relay flow 1

Findings no anomalies

synthLeaf:42
**relay** · `in 1` · `out 2`
calls: [synth](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-representation-tree-aggregator-ts), [pickIndex](39-Anatomy.GovLab-Patterns#file-patterns-core-selectors-counter-selector-ts)
called by: [sample](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-representation-tree-aggregator-ts)

typeName:29
**leaf** · `in 1` · `out 0`
calls: none
called by: [visit](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-representation-tree-aggregator-ts)

synth:43
**leaf** · `in 1` · `out 0`
calls: none
called by: [synthLeaf](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-representation-tree-aggregator-ts)

insertPath:47
**leaf** · `in 1` · `out 0`
calls: none
called by: [sample](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-representation-tree-aggregator-ts)

visit:136
**entry** · `in 0` · `out 4`
calls: [typeName](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-representation-tree-aggregator-ts), [increment](39-Anatomy.GovLab-Patterns#file-patterns-core-counters-base-counter-ts), [increment](39-Anatomy.GovLab-Patterns#file-patterns-core-counters-base-counter-ts), [isRecord](39-Anatomy.GovLab-Patterns#file-patterns-core-predicates-record-predicate-ts)
called by: none

sample:84
**entry** · `in 0` · `out 3`
calls: [insertPath](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-representation-tree-aggregator-ts), [synthLeaf](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-representation-tree-aggregator-ts), [weightedChoice](39-Anatomy.GovLab-Patterns#file-patterns-core-selectors-counter-selector-ts)
called by: none

result:100
**entry** · `in 0` · `out 3`
calls: [topEntries](39-Anatomy.GovLab-Patterns#file-patterns-core-selectors-counter-selector-ts), [topEntries](39-Anatomy.GovLab-Patterns#file-patterns-core-selectors-counter-selector-ts), [topEntries](39-Anatomy.GovLab-Patterns#file-patterns-core-selectors-counter-selector-ts)
called by: none

observe:115
**entry** · `in 0` · `out 2`
calls: [increment](39-Anatomy.GovLab-Patterns#file-patterns-core-counters-base-counter-ts), [isRecord](39-Anatomy.GovLab-Patterns#file-patterns-core-predicates-record-predicate-ts)
called by: none

update:78
**entry** · `in 0` · `out 1`
calls: [foldRecords](39-Anatomy.GovLab-Patterns#file-patterns-core-selectors-record-selector-ts)
called by: none

descend:125
**entry** · `in 0` · `out 1`
calls: [increment](39-Anatomy.GovLab-Patterns#file-patterns-core-counters-base-counter-ts)
called by: none

DEFAULT_TOP:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SHAPE_SEP:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PATH_SEP:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

INT_BOUND:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HALF:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

STRING_LEAF:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

STRING_PREFIX:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TYPE_NAMES:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SYNTH:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

cursor:48
**isolated** · `in 0` · `out 0`
calls: none
called by: none

existing:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

child:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

leaf:55
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TreeAccumulator:61
**isolated** · `in 0` · `out 0`
calls: none
called by: none

field:62
**isolated** · `in 0` · `out 0`
calls: none
called by: none

keys:63
**isolated** · `in 0` · `out 0`
calls: none
called by: none

leafTypes:65
**isolated** · `in 0` · `out 0`
calls: none
called by: none

shapes:66
**isolated** · `in 0` · `out 0`
calls: none
called by: none

currentShape:67
**isolated** · `in 0` · `out 0`
calls: none
called by: none

records:68
**isolated** · `in 0` · `out 0`
calls: none
called by: none

maxDepth:69
**isolated** · `in 0` · `out 0`
calls: none
called by: none

nodes:70
**isolated** · `in 0` · `out 0`
calls: none
called by: none

leaves:71
**isolated** · `in 0` · `out 0`
calls: none
called by: none

maxBranching:72
**isolated** · `in 0` · `out 0`
calls: none
called by: none

constructor:74
**isolated** · `in 0` · `out 0`
calls: none
called by: none

key:88
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tree:89
**isolated** · `in 0` · `out 0`
calls: none
called by: none

paths:90
**isolated** · `in 0` · `out 0`
calls: none
called by: none

deepest:128
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 506 steps

### Syntax kinds

identifier 181

property_identifier 87

member_expression 59

arguments 53

predefined_type 49

call_expression 45

type_annotation 36

this 33

### Once only

program 1

export_statement 1

class_declaration 1

class_body 1

union_type 1

literal_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.53dcbe478314f8410f15bcf7b0321fdf0d8af8f038a1ed15b04a14a87f0242b5.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [aggregators](#folder-patterns-core-aggregators)

## representation.vector.aggregator.ts

- Subject: representation
- Concern: aggregator
- Variant: vector
- Layer: processing

### Stats

Files 1

Lines of code 143

Blank lines 13

Bytes 4885

Definitions 38

Exported 26

Callable 11

Call edges 5

isolated flow 32

entry flow 4

leaf flow 2

Findings no anomalies

keepTop:19
**leaf** · `in 2` · `out 0`
calls: none
called by: [observe](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-representation-vector-aggregator-ts), [observe](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-representation-vector-aggregator-ts)

outliersOf:49
**leaf** · `in 1` · `out 0`
calls: none
called by: [result](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-representation-vector-aggregator-ts)

observe:127
**entry** · `in 0` · `out 2`
calls: [keepTop](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-representation-vector-aggregator-ts), [keepTop](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-representation-vector-aggregator-ts)
called by: none

update:84
**entry** · `in 0` · `out 1`
calls: [foldRecords](39-Anatomy.GovLab-Patterns#file-patterns-core-selectors-record-selector-ts)
called by: none

sample:90
**entry** · `in 0` · `out 1`
calls: [gaussian](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-math-converter-ts)
called by: none

result:98
**entry** · `in 0` · `out 1`
calls: [outliersOf](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-representation-vector-aggregator-ts)
called by: none

ANOMALY_K:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DEFAULT_LIMIT:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

asNumber:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

next:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

drop:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

current:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

collectIndices:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

indexOf:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ mean, stddev, limit }:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

scored:58
**isolated** · `in 0` · `out 0`
calls: none
called by: none

VectorAccumulator:66
**isolated** · `in 0` · `out 0`
calls: none
called by: none

field:67
**isolated** · `in 0` · `out 0`
calls: none
called by: none

low:68
**isolated** · `in 0` · `out 0`
calls: none
called by: none

high:69
**isolated** · `in 0` · `out 0`
calls: none
called by: none

count:70
**isolated** · `in 0` · `out 0`
calls: none
called by: none

seen:71
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sum:72
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sumsq:73
**isolated** · `in 0` · `out 0`
calls: none
called by: none

minimum:74
**isolated** · `in 0` · `out 0`
calls: none
called by: none

maximum:75
**isolated** · `in 0` · `out 0`
calls: none
called by: none

prev:76
**isolated** · `in 0` · `out 0`
calls: none
called by: none

cross:77
**isolated** · `in 0` · `out 0`
calls: none
called by: none

consecutive:78
**isolated** · `in 0` · `out 0`
calls: none
called by: none

constructor:80
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[mean, variance]: 111

**isolated** · `in 0` · `out 0`
calls: none
called by: none

stddev:112
**isolated** · `in 0` · `out 0`
calls: none
called by: none

autocorrelation:113
**isolated** · `in 0` · `out 0`
calls: none
called by: none

index:128
**isolated** · `in 0` · `out 0`
calls: none
called by: none

number:130
**isolated** · `in 0` · `out 0`
calls: none
called by: none

accumulate:139
**isolated** · `in 0` · `out 0`
calls: none
called by: none

meanVariance:152
**isolated** · `in 0` · `out 0`
calls: none
called by: none

mean:153
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 467 steps

### Syntax kinds

identifier 160

property_identifier 94

member_expression 62

predefined_type 44

this 40

number 34

binary_expression 34

arguments 32

### Once only

program 1

undefined 1

generic_type 1

new_expression 1

object_pattern 1

export_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.ee54f3af9ef4697799c1179c172d962c1bc49790161dd1421b4b5e6d14b5b9a3.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core)

## analyzers

A **concern** on the **processing** layer holding **11** files, **878** lines of code, **263** definitions and **36** call edges.

### Stats

Files 11

Lines of code 878

Blank lines 94

Bytes 35495

Definitions 263

Exported 116

Callable 81

Call edges 36

isolated flow 204

leaf flow 31

entry flow 18

relay flow 10

Findings no anomalies

the folder's walk 3713 steps

### Files

[baseline.analyzer.ts](#file-patterns-core-analyzers-baseline-analyzer-ts)

- Subject: baseline
- Concern: analyzer
- Layer: processing
- 98 lines of code
- 43 definitions
- 5 call edges

[code.analyzer.ts](#file-patterns-core-analyzers-code-analyzer-ts)

- Subject: code
- Concern: analyzer
- Layer: processing
- 104 lines of code
- 30 definitions
- 6 call edges

[concern.analyzer.ts](#file-patterns-core-analyzers-concern-analyzer-ts)

- Subject: concern
- Concern: analyzer
- Layer: processing
- 51 lines of code
- 15 definitions
- 2 call edges

[definition.analyzer.ts](#file-patterns-core-analyzers-definition-analyzer-ts)

- Subject: definition
- Concern: analyzer
- Layer: processing
- 130 lines of code
- 38 definitions
- 7 call edges

[dependency.analyzer.ts](#file-patterns-core-analyzers-dependency-analyzer-ts)

- Subject: dependency
- Concern: analyzer
- Layer: processing
- 122 lines of code
- 30 definitions
- 4 call edges

[field.analyzer.ts](#file-patterns-core-analyzers-field-analyzer-ts)

- Subject: field
- Concern: analyzer
- Layer: processing
- 43 lines of code
- 14 definitions
- 2 call edges

[information.analyzer.ts](#file-patterns-core-analyzers-information-analyzer-ts)

- Subject: information
- Concern: analyzer
- Layer: processing
- 58 lines of code
- 19 definitions
- 3 call edges

[representation.distribution.analyzer.ts](#file-patterns-core-analyzers-representation-distribution-analyzer-ts)

- Subject: representation
- Concern: analyzer
- Variant: distribution
- Layer: processing
- 98 lines of code
- 26 definitions
- 2 call edges

[representation.graph.analyzer.ts](#file-patterns-core-analyzers-representation-graph-analyzer-ts)

- Subject: representation
- Concern: analyzer
- Variant: graph
- Layer: processing
- 108 lines of code
- 31 definitions
- 1 call edges

[schema.analyzer.ts](#file-patterns-core-analyzers-schema-analyzer-ts)

- Subject: schema
- Concern: analyzer
- Layer: processing
- 31 lines of code
- 6 definitions
- 3 call edges

[syntax.analyzer.ts](#file-patterns-core-analyzers-syntax-analyzer-ts)

- Subject: syntax
- Concern: analyzer
- Layer: processing
- 35 lines of code
- 11 definitions
- 1 call edges

[root](#folder-patterns) [core](#folder-patterns-core) [analyzers](#folder-patterns-core-analyzers)

## baseline.analyzer.ts

- Subject: baseline
- Concern: analyzer
- Layer: processing

### Stats

Files 1

Lines of code 98

Blank lines 11

Bytes 3768

Definitions 43

Exported 22

Callable 9

Call edges 5

isolated flow 35

leaf flow 4

entry flow 3

relay flow 1

Findings no anomalies

uniformity:98
**leaf** · `in 2` · `out 0`
calls: none
called by: [result](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-representation-distribution-aggregator-ts), [result](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-representation-graph-aggregator-ts)

erfc:30
**relay** · `in 1` · `out 1`
calls: [erf](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-baseline-analyzer-ts)
called by: [chiSquareSf](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-baseline-analyzer-ts)

erf:22
**leaf** · `in 1` · `out 0`
calls: none
called by: [erfc](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-baseline-analyzer-ts)

normalSignificance:34
**leaf** · `in 1` · `out 0`
calls: none
called by: [autocorrelationSignificance](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-baseline-analyzer-ts)

transitionIndependence:81
**leaf** · `in 1` · `out 0`
calls: none
called by: [result](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-representation-sequence-aggregator-ts)

marginalsOf:56
**entry** · `in 0` · `out 2`
calls: [increment](39-Anatomy.GovLab-Patterns#file-patterns-core-counters-base-counter-ts), [increment](39-Anatomy.GovLab-Patterns#file-patterns-core-counters-base-counter-ts)
called by: none

chiSquareSf:39
**entry** · `in 0` · `out 1`
calls: [erfc](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-baseline-analyzer-ts)
called by: none

autocorrelationSignificance:49
**entry** · `in 0` · `out 1`
calls: [normalSignificance](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-baseline-analyzer-ts)
called by: none

A1:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

A2:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

A3:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

A4:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

A5:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

P:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ERFC_MAX:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ALPHA:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NINE:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

THREE:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

THIRD:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MIN_SERIES:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HALF:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TWO:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SQUARE:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

INSIGNIFICANT:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sign:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ax:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

t:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

y:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

cubeRoot:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

mean:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

stddev:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

row:57
**isolated** · `in 0` · `out 0`
calls: none
called by: none

col:58
**isolated** · `in 0` · `out 0`
calls: none
called by: none

chiFromTransitions:66
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sum:71
**isolated** · `in 0` · `out 0`
calls: none
called by: none

marginals:88
**isolated** · `in 0` · `out 0`
calls: none
called by: none

chi:93
**isolated** · `in 0` · `out 0`
calls: none
called by: none

categories:99
**isolated** · `in 0` · `out 0`
calls: none
called by: none

total:100
**isolated** · `in 0` · `out 0`
calls: none
called by: none

expected:104
**isolated** · `in 0` · `out 0`
calls: none
called by: none

statistic:105
**isolated** · `in 0` · `out 0`
calls: none
called by: none

dof:106
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pValue:107
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 439 steps

### Syntax kinds

identifier 201

binary_expression 60

lexical_declaration 48

variable_declarator 48

number 43

property_identifier 36

arguments 28

call_expression 26

### Once only

program 1

false 1

augmented_assignment_expression 1

generic_type 1

true 1

array 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.51de6e799cc1147cf778fb865300c520f40f8419ed46b81398f95b4af6e8bad2.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [analyzers](#folder-patterns-core-analyzers)

## code.analyzer.ts

- Subject: code
- Concern: analyzer
- Layer: processing

### Stats

Files 1

Lines of code 104

Blank lines 11

Bytes 4524

Definitions 30

Exported 15

Callable 10

Call edges 6

isolated flow 23

entry flow 5

leaf flow 2

Findings no anomalies

flowOf:13
**leaf** · `in 1` · `out 0`
calls: none
called by: [toStat](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-code-analyzer-ts)

byPosition:70
**leaf** · `in 1` · `out 0`
calls: none
called by: [byDegree](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-code-analyzer-ts)

codeInsight:94
**entry** · `in 0` · `out 2`
calls: [increment](39-Anatomy.GovLab-Patterns#file-patterns-core-counters-base-counter-ts), [increment](39-Anatomy.GovLab-Patterns#file-patterns-core-counters-base-counter-ts)
called by: none

definitionKeys:20
**entry** · `in 0` · `out 1`
calls: [keyOf](39-Anatomy.GovLab-Patterns#file-patterns-core-formatters-definition-formatter-ts)
called by: none

uniqueKeyByName:36
**entry** · `in 0` · `out 1`
calls: [keyOf](39-Anatomy.GovLab-Patterns#file-patterns-core-formatters-definition-formatter-ts)
called by: none

byDegree:74
**entry** · `in 0` · `out 1`
calls: [byPosition](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-code-analyzer-ts)
called by: none

toStat:78
**entry** · `in 0` · `out 1`
calls: [flowOf](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-code-analyzer-ts)
called by: none

FLOW_ENTRY:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FLOW_RELAY:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FLOW_LEAF:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FLOW_ISOLATED:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

definitionFiles:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

map:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

out:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[only]: 39

**isolated** · `in 0` · `out 0`
calls: none
called by: none

externalFrom:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

codeGraph:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

defFiles:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

unique:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

calls:55
**isolated** · `in 0` · `out 0`
calls: none
called by: none

edges:61
**isolated** · `in 0` · `out 0`
calls: none
called by: none

same:62
**isolated** · `in 0` · `out 0`
calls: none
called by: none

to:63
**isolated** · `in 0` · `out 0`
calls: none
called by: none

from:64
**isolated** · `in 0` · `out 0`
calls: none
called by: none

defKeys:98
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ edges }:99
**isolated** · `in 0` · `out 0`
calls: none
called by: none

inDeg:100
**isolated** · `in 0` · `out 0`
calls: none
called by: none

outDeg:101
**isolated** · `in 0` · `out 0`
calls: none
called by: none

stats:106
**isolated** · `in 0` · `out 0`
calls: none
called by: none

distribution:107
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 508 steps

### Syntax kinds

identifier 209

property_identifier 91

member_expression 70

arguments 43

call_expression 37

lexical_declaration 31

variable_declarator 31

type_annotation 27

### Once only

program 1

undefined 1

optional_chain 1

true 1

object_pattern 1

shorthand_property_identifier_pattern 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.13c0200a55caa467e00bf515be22c7d562c800fe2afd9f70d72c10f41862d889.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [analyzers](#folder-patterns-core-analyzers)

## concern.analyzer.ts

- Subject: concern
- Concern: analyzer
- Layer: processing

### Stats

Files 1

Lines of code 51

Blank lines 4

Bytes 2401

Definitions 15

Exported 5

Callable 3

Call edges 2

isolated flow 13

leaf flow 1

relay flow 1

Findings no anomalies

crossConcernFindings:24
**relay** · `in 1` · `out 2`
calls: [crossConcernDetail](39-Anatomy.GovLab-Patterns#file-patterns-configuration-strings-code-strings-ts), [isFactory](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-concern-analyzer-ts)
called by: [diagnose](39-Anatomy.GovLab-Patterns#file-patterns-core-coordinators-code-coordinator-ts)

isFactory:19
**leaf** · `in 1` · `out 0`
calls: none
called by: [crossConcernFindings](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-concern-analyzer-ts)

REL_CONCERN:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CONCERN_SPAN:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CONFIDENCE:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PATH_SEP:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WRAPPER_DIRS:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FACTORY_PREFIXES:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

concernOf:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[top = "", next = ""]: 15

**isolated** · `in 0` · `out 0`
calls: none
called by: none

lower:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

spans:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

concern:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

callable:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

span:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 241 steps

### Syntax kinds

identifier 98

property_identifier 43

member_expression 33

arguments 27

string 24

call_expression 23

string_fragment 21

lexical_declaration 15

### Once only

program 1

ternary_expression 1

export_statement 1

for_in_statement 1

expression_statement 1

unary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.5fff90e53773180d1dea8fbb7903b80d397b49a1f73114f77c70267f05c1d269.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [analyzers](#folder-patterns-core-analyzers)

## definition.analyzer.ts

- Subject: definition
- Concern: analyzer
- Layer: processing

### Stats

Files 1

Lines of code 130

Blank lines 14

Bytes 5666

Definitions 38

Exported 6

Callable 13

Call edges 7

isolated flow 29

leaf flow 4

entry flow 3

relay flow 2

Findings no anomalies

duplicateGroups:105
**relay** · `in 1` · `out 1`
calls: [duplicateDetail](39-Anatomy.GovLab-Patterns#file-patterns-configuration-strings-code-strings-ts)
called by: [duplicateFindings](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-definition-analyzer-ts)

duplicateFindings:135
**relay** · `in 1` · `out 1`
calls: [duplicateGroups](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-definition-analyzer-ts)
called by: [diagnose](39-Anatomy.GovLab-Patterns#file-patterns-core-coordinators-code-coordinator-ts)

startsUpper:24
**leaf** · `in 1` · `out 0`
calls: none
called by: [isExported](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-definition-analyzer-ts)

isCleanName:33
**leaf** · `in 1` · `out 0`
calls: none
called by: [isNamedDefinition](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-definition-analyzer-ts)

isModuleDefinition:42
**leaf** · `in 1` · `out 0`
calls: none
called by: [isNamedDefinition](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-definition-analyzer-ts)

deadFindings:93
**leaf** · `in 1` · `out 0`
calls: none
called by: [diagnose](39-Anatomy.GovLab-Patterns#file-patterns-core-coordinators-code-coordinator-ts)

isNamedDefinition:46
**entry** · `in 0` · `out 2`
calls: [isCleanName](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-definition-analyzer-ts), [isModuleDefinition](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-definition-analyzer-ts)
called by: none

usedNames:70
**entry** · `in 0` · `out 2`
calls: [identifierNames](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-syntax-analyzer-ts), [increment](39-Anatomy.GovLab-Patterns#file-patterns-core-counters-base-counter-ts)
called by: none

isExported:29
**entry** · `in 0` · `out 1`
calls: [startsUpper](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-definition-analyzer-ts)
called by: none

REL_DEAD:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REL_DUP:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REFERENCE_MIN:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MIN_DUP_FILES:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DUP_MAX_FILES:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MIN_DUP_SIZE:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CONFIDENCE:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GO_EXT:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SHELL_EXT:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

METHOD_KIND:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GENERATED_MARKER:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GO_ENTRY:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SCHEMA_EXTS:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TYPE_DECL_KINDS:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MALFORMED_CHARS:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

first:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

isUnreferenced:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

isHandWritten:58
**isolated** · `in 0` · `out 0`
calls: none
called by: none

isDiagnosableSource:62
**isolated** · `in 0` · `out 0`
calls: none
called by: none

counts:71
**isolated** · `in 0` · `out 0`
calls: none
called by: none

deadFinding:78
**isolated** · `in 0` · `out 0`
calls: none
called by: none

used:98
**isolated** · `in 0` · `out 0`
calls: none
called by: none

dead:99
**isolated** · `in 0` · `out 0`
calls: none
called by: none

byHash:106
**isolated** · `in 0` · `out 0`
calls: none
called by: none

files:111
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[first]: 112

**isolated** · `in 0` · `out 0`
calls: none
called by: none

qualifies:113
**isolated** · `in 0` · `out 0`
calls: none
called by: none

byName:136
**isolated** · `in 0` · `out 0`
calls: none
called by: none

exported:137
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 572 steps

### Syntax kinds

identifier 233

property_identifier 89

member_expression 70

arguments 59

call_expression 50

lexical_declaration 38

variable_declarator 38

type_annotation 36

### Once only

program 1

false 1

template_string 1

optional_chain 1

undefined 1

shorthand_property_identifier 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.20c18fee4f21f6983503efce432e6fc5af5ea138bd72ead25065dd1daf554bae.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [analyzers](#folder-patterns-core-analyzers)

## dependency.analyzer.ts

- Subject: dependency
- Concern: analyzer
- Layer: processing

### Stats

Files 1

Lines of code 122

Blank lines 13

Bytes 4495

Definitions 30

Exported 8

Callable 11

Call edges 4

isolated flow 25

relay flow 3

leaf flow 2

Findings no anomalies

cyclesOf:90
**relay** · `in 2` · `out 1`
calls: [findStronglyConnected](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-dependency-analyzer-ts)
called by: [callCycleFindings](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-dependency-analyzer-ts), [moduleImportCycleFindings](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-dependency-analyzer-ts)

callCycleFindings:111
**relay** · `in 1` · `out 2`
calls: [cycleFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-dependency-analyzer-ts), [cyclesOf](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-dependency-analyzer-ts)
called by: [diagnose](39-Anatomy.GovLab-Patterns#file-patterns-core-coordinators-code-coordinator-ts)

moduleImportCycleFindings:121
**relay** · `in 1` · `out 1`
calls: [cyclesOf](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-dependency-analyzer-ts)
called by: [buildContext](39-Anatomy.GovLab-Patterns#file-patterns-core-factories-context-factory-ts)

findStronglyConnected:75
**leaf** · `in 1` · `out 0`
calls: none
called by: [cyclesOf](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-dependency-analyzer-ts)

cycleFinding:96
**leaf** · `in 1` · `out 0`
calls: none
called by: [callCycleFindings](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-dependency-analyzer-ts)

REL_CYCLE:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MIN_CYCLE:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CONFIDENCE:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SccFinder:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

index:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

low:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

onStack:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

stack:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sccs:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

counter:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

constructor:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

run:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

visit:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

popScc:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

scc:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

popped:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

strongConnect:60
**isolated** · `in 0` · `out 0`
calls: none
called by: none

adjacencyOf:82
**isolated** · `in 0` · `out 0`
calls: none
called by: none

adj:91
**isolated** · `in 0` · `out 0`
calls: none
called by: none

nodes:92
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sorted:115
**isolated** · `in 0` · `out 0`
calls: none
called by: none

out:125
**isolated** · `in 0` · `out 0`
calls: none
called by: none

members:127
**isolated** · `in 0` · `out 0`
calls: none
called by: none

detail:128
**isolated** · `in 0` · `out 0`
calls: none
called by: none

finding:130
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 484 steps

### Syntax kinds

identifier 168

property_identifier 97

member_expression 79

arguments 63

call_expression 55

predefined_type 38

type_annotation 32

this 28

### Once only

program 1

class_declaration 1

class_body 1

while_statement 1

augmented_assignment_expression 1

object 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.a73dc5d9860b26d5ac748b183fc350ee7b7d717275286bb4da6183c856de688c.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [analyzers](#folder-patterns-core-analyzers)

## field.analyzer.ts

- Subject: field
- Concern: analyzer
- Layer: processing

### Stats

Files 1

Lines of code 43

Blank lines 7

Bytes 1862

Definitions 14

Exported 11

Callable 5

Call edges 2

isolated flow 11

entry flow 1

leaf flow 1

relay flow 1

Findings no anomalies

bind:11
**relay** · `in 1` · `out 1`
calls: [factory](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-field-analyzer-ts)
called by: [constructor](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-field-analyzer-ts)

factory:13
**leaf** · `in 1` · `out 0`
calls: none
called by: [bind](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-field-analyzer-ts)

constructor:22
**entry** · `in 0` · `out 1`
calls: [bind](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-field-analyzer-ts)
called by: none

BoundRuntime:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FieldAnalyzer:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

field:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

runtimes:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

update:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

produce:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fragments:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

emit:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

produced:42
**isolated** · `in 0` · `out 0`
calls: none
called by: none

analysis:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

findingNodes:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 173 steps

### Syntax kinds

identifier 52

property_identifier 36

member_expression 21

type_annotation 14

call_expression 13

arguments 13

required_parameter 11

formal_parameters 10

### Once only

program 1

interface_declaration 1

interface_body 1

function_expression 1

ternary_expression 1

shorthand_property_identifier 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.4fddff19d34bc9e17edcca47ce400a26def26934afbd1dc185b8aee814286bcb.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [analyzers](#folder-patterns-core-analyzers)

## information.analyzer.ts

- Subject: information
- Concern: analyzer
- Layer: processing

### Stats

Files 1

Lines of code 58

Blank lines 5

Bytes 1985

Definitions 19

Exported 11

Callable 7

Call edges 3

isolated flow 14

entry flow 2

leaf flow 2

relay flow 1

Findings no anomalies

entropyBits:6
**leaf** · `in 2` · `out 0`
calls: none
called by: [result](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-representation-distribution-aggregator-ts), [ratioOf](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-information-analyzer-ts)

ratioOf:18
**relay** · `in 1` · `out 1`
calls: [entropyBits](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-information-analyzer-ts)
called by: [ratio](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-information-analyzer-ts)

observe:43
**leaf** · `in 1` · `out 0`
calls: none
called by: [push](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-information-analyzer-ts)

push:52
**entry** · `in 0` · `out 1`
calls: [observe](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-information-analyzer-ts)
called by: none

ratio:59
**entry** · `in 0` · `out 1`
calls: [ratioOf](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-information-analyzer-ts)
called by: none

BITS_PER_BYTE:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

entropy:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

probability:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

weighted:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

total:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rowTotal:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rowFor:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

existing:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

created:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

createCompressibility:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

transitions:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

previous:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

started:42
**isolated** · `in 0` · `out 0`
calls: none
called by: none

row:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 193 steps

### Syntax kinds

identifier 86

predefined_type 23

lexical_declaration 17

variable_declarator 17

arguments 16

type_annotation 14

statement_block 14

call_expression 14

### Once only

program 1

ternary_expression 1

false 1

true 1

object 1

rest_pattern 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.b7fbfc23ef05f480f31509cf0e10bf98cbc6f495abbc2320409e39283cd915ee.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [analyzers](#folder-patterns-core-analyzers)

## representation.distribution.analyzer.ts

- Subject: representation
- Concern: analyzer
- Variant: distribution
- Layer: processing

### Stats

Files 1

Lines of code 98

Blank lines 10

Bytes 3617

Definitions 26

Exported 11

Callable 8

Call edges 2

isolated flow 20

leaf flow 4

entry flow 2

Findings no anomalies

temporalOf:48
**leaf** · `in 1` · `out 0`
calls: none
called by: [result](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-representation-distribution-aggregator-ts)

witnessesOf:61
**leaf** · `in 1` · `out 0`
calls: none
called by: [result](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-representation-distribution-aggregator-ts)

overdueOf:68
**leaf** · `in 1` · `out 0`
calls: none
called by: [result](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-representation-distribution-aggregator-ts)

driftOf:94
**leaf** · `in 1` · `out 0`
calls: none
called by: [result](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-representation-distribution-aggregator-ts)

bucketMonths:34
**entry** · `in 0` · `out 1`
calls: [increment](39-Anatomy.GovLab-Patterns#file-patterns-core-counters-base-counter-ts)
called by: none

temperaturesOf:79
**entry** · `in 0` · `out 1`
calls: [increment](39-Anatomy.GovLab-Patterns#file-patterns-core-counters-base-counter-ts)
called by: none

HALF:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

YEAR_END:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MONTH_START:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MONTH_END:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ISO_LENGTH:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DATE_SEPARATOR:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DIGITS:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MonthBuckets:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

byMagnitudeDesc:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

isoMonth:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

i:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

byMonth:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

moments:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

month:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

bucketed:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sorted:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

recent:84
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ indexSum, total, limit }:98
**isolated** · `in 0` · `out 0`
calls: none
called by: none

midpoint:102
**isolated** · `in 0` · `out 0`
calls: none
called by: none

scored:103
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 356 steps

### Syntax kinds

identifier 153

predefined_type 50

property_identifier 38

binary_expression 36

arguments 34

member_expression 33

type_annotation 31

call_expression 31

### Once only

program 1

interface_declaration 1

interface_body 1

for_statement 1

augmented_assignment_expression 1

object_pattern 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.38e67c667887a1520c1c3595bc0062570e952989e099410b705e5f72d4fb17b5.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [analyzers](#folder-patterns-core-analyzers)

## representation.graph.analyzer.ts

- Subject: representation
- Concern: analyzer
- Variant: graph
- Layer: processing

### Stats

Files 1

Lines of code 108

Blank lines 12

Bytes 4433

Definitions 31

Exported 20

Callable 10

Call edges 1

isolated flow 22

leaf flow 8

relay flow 1

Findings no anomalies

orderedOf:37
**relay** · `in 1` · `out 1`
calls: [fillBands](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-representation-graph-analyzer-ts)
called by: [result](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-representation-graph-aggregator-ts)

combinations2:10
**leaf** · `in 1` · `out 0`
calls: none
called by: [recordMembers](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-representation-graph-aggregator-ts)

fillBands:28
**leaf** · `in 1` · `out 0`
calls: none
called by: [orderedOf](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-representation-graph-analyzer-ts)

compositionOf:52
**leaf** · `in 1` · `out 0`
calls: none
called by: [result](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-representation-graph-aggregator-ts)

countAdjacent:67
**leaf** · `in 1` · `out 0`
calls: none
called by: [observeNumeric](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-representation-graph-aggregator-ts)

positionalOf:71
**leaf** · `in 1` · `out 0`
calls: none
called by: [result](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-representation-graph-aggregator-ts)

liftOf:84
**leaf** · `in 1` · `out 0`
calls: none
called by: [result](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-representation-graph-aggregator-ts)

topPairsOf:101
**leaf** · `in 1` · `out 0`
calls: none
called by: [result](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-representation-graph-aggregator-ts)

slotPatternsOf:108
**leaf** · `in 1` · `out 0`
calls: none
called by: [result](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-representation-graph-aggregator-ts)

PAIR:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BANDS:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MIN_PATTERN:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MEMBER_SEP:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

numericBounds:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

total:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

weighted:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

low:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

high:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

bands:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

band:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ low, high, total, weighted }:42
**isolated** · `in 0` · `out 0`
calls: none
called by: none

span:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

symmetry:48
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ low, high, total }:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

midpoint:57
**isolated** · `in 0` · `out 0`
calls: none
called by: none

odd:58
**isolated** · `in 0` · `out 0`
calls: none
called by: none

above:59
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[value, count]: 77

**isolated** · `in 0` · `out 0`
calls: none
called by: none

scored:92
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[a = "", b = ""]: 93

**isolated** · `in 0` · `out 0`
calls: none
called by: none

[index = "", left = "", right = ""]: 117

**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 495 steps

### Syntax kinds

identifier 220

predefined_type 54

property_identifier 46

binary_expression 44

arguments 43

call_expression 42

member_expression 42

number 38

### Once only

program 1

unary_expression 1

new_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.de41bf575c95c8240fd50ce4363422c1b6343e35da3fb763bfca07ac6a9ab330.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [analyzers](#folder-patterns-core-analyzers)

## schema.analyzer.ts

- Subject: schema
- Concern: analyzer
- Layer: processing

### Stats

Files 1

Lines of code 31

Blank lines 2

Bytes 1288

Definitions 6

Exported 3

Callable 2

Call edges 3

isolated flow 4

entry flow 1

leaf flow 1

Findings no anomalies

accumulatorFor:7
**leaf** · `in 1` · `out 0`
calls: none
called by: [detectSchema](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-schema-analyzer-ts)

detectSchema:17
**entry** · `in 0` · `out 3`
calls: [notAnObject](39-Anatomy.GovLab-Patterns#file-patterns-configuration-strings-schema-strings-ts), [accumulatorFor](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-schema-analyzer-ts), [isRecord](39-Anatomy.GovLab-Patterns#file-patterns-core-predicates-record-predicate-ts)
called by: none

existing:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

created:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fields:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

count:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 118 steps

### Syntax kinds

identifier 53

arguments 16

call_expression 12

member_expression 9

property_identifier 9

type_identifier 7

lexical_declaration 6

variable_declarator 6

### Once only

program 1

export_statement 1

array_type 1

unary_expression 1

throw_statement 1

augmented_assignment_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.76ec9e4a5c92684eae5b06caba57548df6e595f6fd99e5a1213dd98f515d0de3.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [analyzers](#folder-patterns-core-analyzers)

## syntax.analyzer.ts

- Subject: syntax
- Concern: analyzer
- Layer: processing

### Stats

Files 1

Lines of code 35

Blank lines 5

Bytes 1456

Definitions 11

Exported 4

Callable 3

Call edges 1

isolated flow 8

leaf flow 2

entry flow 1

Findings no anomalies

identifierNames:25
**leaf** · `in 2` · `out 0`
calls: none
called by: [usedNames](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-definition-analyzer-ts), [testUsesOf](39-Anatomy.GovLab-Patterns#file-patterns-core-loaders-source-loader-ts)

syntaxDistribution:32
**leaf** · `in 1` · `out 0`
calls: none
called by: [toPageRender](39-Anatomy.GovLab-Patterns#file-patterns-core-coordinators-page-coordinator-ts)

typeStats:16
**entry** · `in 0` · `out 1`
calls: [increment](39-Anatomy.GovLab-Patterns#file-patterns-core-counters-base-counter-ts)
called by: none

TOP_TYPES:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RARE_TYPES:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

UNKNOWN_TYPE:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

IDENTIFIER_TYPES:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

counts:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ nodeType }:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ nodeType, text }:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

types:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 134 steps

### Syntax kinds

identifier 51

property_identifier 13

arguments 12

string 11

string_fragment 11

lexical_declaration 11

variable_declarator 11

member_expression 11

### Once only

program 1

for_in_statement 1

expression_statement 1

spread_element 1

array_pattern 1

parenthesized_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.4d8388b8ccd18230b8489ab0ab868d0d27cf863bdce81d50ebc592e6a8f2ce41.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core)

## caches

A **concern** on the **infrastructure** layer holding **1** file, **20** lines of code, **6** definitions and **1** call edge.

### Stats

Files 1

Lines of code 20

Blank lines 4

Bytes 1120

Definitions 6

Exported 5

Callable 3

Call edges 1

isolated flow 5

relay flow 1

Findings no anomalies

the folder's walk 119 steps

### Files

[report.cache.ts](#file-patterns-core-caches-report-cache-ts)

- Subject: report
- Concern: cache
- Layer: infrastructure
- 20 lines of code
- 6 definitions
- 1 call edges

[root](#folder-patterns) [core](#folder-patterns-core) [caches](#folder-patterns-core-caches)

## report.cache.ts

- Subject: report
- Concern: cache
- Layer: infrastructure

### Stats

Files 1

Lines of code 20

Blank lines 4

Bytes 1120

Definitions 6

Exported 5

Callable 3

Call edges 1

isolated flow 5

relay flow 1

Findings no anomalies

hexArtifactsExist:22
**relay** · `in 1` · `out 1`
calls: [findingsPathOf](39-Anatomy.GovLab-Patterns#file-patterns-core-loaders-finding-loader-ts)
called by: [writeAll](39-Anatomy.GovLab-Patterns#file-patterns-runtime-entrypoints-report-entrypoint-ts)

PART_JOIN:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

openReportCache:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

moduleFingerprint:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fan:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

cyc:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 119 steps

### Syntax kinds

identifier 52

call_expression 15

arguments 15

required_parameter 11

property_identifier 10

member_expression 9

type_annotation 8

predefined_type 8

### Once only

program 1

generic_type 1

type_identifier 1

type_arguments 1

type_query 1

object 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.917eb87024229ab06cbaf6139ba9fdbc525ff621c14fec31e77351833fd14e02.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core)

## classifiers

A **concern** on the **application** layer holding **2** files, **78** lines of code, **21** definitions and **9** call edges.

### Stats

Files 2

Lines of code 78

Blank lines 13

Bytes 3130

Definitions 21

Exported 14

Callable 10

Call edges 9

isolated flow 12

leaf flow 4

relay flow 3

entry flow 2

Findings no anomalies

the folder's walk 290 steps

### Files

[schema.classifier.ts](#file-patterns-core-classifiers-schema-classifier-ts)

- Subject: schema
- Concern: classifier
- Layer: application
- 54 lines of code
- 11 definitions
- 6 call edges

[syntax.classifier.ts](#file-patterns-core-classifiers-syntax-classifier-ts)

- Subject: syntax
- Concern: classifier
- Layer: application
- 24 lines of code
- 10 definitions
- 3 call edges

[root](#folder-patterns) [core](#folder-patterns-core) [classifiers](#folder-patterns-core-classifiers)

## schema.classifier.ts

- Subject: schema
- Concern: classifier
- Layer: application

### Stats

Files 1

Lines of code 54

Blank lines 8

Bytes 2067

Definitions 11

Exported 8

Callable 7

Call edges 6

isolated flow 5

leaf flow 3

relay flow 2

entry flow 1

Findings no anomalies

isBlank:60
**leaf** · `in 2` · `out 0`
calls: none
called by: [observe](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-field-aggregator-ts), [validateField](39-Anatomy.GovLab-Patterns#file-patterns-core-validators-schema-validator-ts)

resolvePrimitive:49
**relay** · `in 1` · `out 2`
calls: [mixedPrimitives](39-Anatomy.GovLab-Patterns#file-patterns-configuration-strings-schema-strings-ts), [isFloatFamily](39-Anatomy.GovLab-Patterns#file-patterns-core-classifiers-schema-classifier-ts)
called by: [result](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-field-aggregator-ts)

listKind:14
**relay** · `in 1` · `out 1`
calls: [isRecord](39-Anatomy.GovLab-Patterns#file-patterns-core-predicates-record-predicate-ts)
called by: [kindOf](39-Anatomy.GovLab-Patterns#file-patterns-core-classifiers-schema-classifier-ts)

primitiveOf:32
**leaf** · `in 1` · `out 0`
calls: none
called by: [observe](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-field-aggregator-ts)

isFloatFamily:42
**leaf** · `in 1` · `out 0`
calls: none
called by: [resolvePrimitive](39-Anatomy.GovLab-Patterns#file-patterns-core-classifiers-schema-classifier-ts)

kindOf:18
**entry** · `in 0` · `out 3`
calls: [unsupportedValue](39-Anatomy.GovLab-Patterns#file-patterns-configuration-strings-schema-strings-ts), [listKind](39-Anatomy.GovLab-Patterns#file-patterns-core-classifiers-schema-classifier-ts), [isRecord](39-Anatomy.GovLab-Patterns#file-patterns-core-predicates-record-predicate-ts)
called by: none

SCALAR_TYPES:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DataLoadError:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

constructor:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

type:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[only]: 53

**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 186 steps

### Syntax kinds

identifier 74

string 22

string_fragment 22

arguments 19

type_annotation 16

call_expression 16

statement_block 14

binary_expression 14

### Once only

program 1

class_declaration 1

class_heritage 1

extends_clause 1

class_body 1

method_definition 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.6a0c5ef3460ca39409b64a4d2895d1f80a0d317f95d7e4859930e6e1b705b186.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [classifiers](#folder-patterns-core-classifiers)

## syntax.classifier.ts

- Subject: syntax
- Concern: classifier
- Layer: application

### Stats

Files 1

Lines of code 24

Blank lines 5

Bytes 1063

Definitions 10

Exported 6

Callable 3

Call edges 3

isolated flow 7

entry flow 1

leaf flow 1

relay flow 1

Findings no anomalies

stateOf:26
**relay** · `in 3` · `out 1`
calls: [matches](39-Anatomy.GovLab-Patterns#file-patterns-core-classifiers-syntax-classifier-ts)
called by: [dominantState](39-Anatomy.GovLab-Patterns#file-patterns-core-coordinators-page-coordinator-ts), [isMeaningful](39-Anatomy.GovLab-Patterns#file-patterns-core-loaders-source-loader-ts), [walkGrid](39-Anatomy.GovLab-Patterns#file-patterns-core-resolvers-walk-resolver-ts)

matches:11
**leaf** · `in 3` · `out 0`
calls: none
called by: [roleOf](39-Anatomy.GovLab-Patterns#file-patterns-core-classifiers-syntax-classifier-ts), [roleOf](39-Anatomy.GovLab-Patterns#file-patterns-core-classifiers-syntax-classifier-ts), [stateOf](39-Anatomy.GovLab-Patterns#file-patterns-core-classifiers-syntax-classifier-ts)

roleOf:15
**entry** · `in 0` · `out 2`
calls: [matches](39-Anatomy.GovLab-Patterns#file-patterns-core-classifiers-syntax-classifier-ts), [matches](39-Anatomy.GovLab-Patterns#file-patterns-core-classifiers-syntax-classifier-ts)
called by: none

CALL_TOKENS:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DEFINITION_TOKENS:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CONTAINER_SUFFIX:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ROLE_CALL:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ROLE_DEFINITION:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ROLE_NODE:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lower:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 104 steps

### Syntax kinds

identifier 44

lexical_declaration 11

variable_declarator 11

string 9

string_fragment 9

type_annotation 9

predefined_type 9

call_expression 9

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

ternary_expression 1

binary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.199a893dc403515e03843cd853b81665177f1d20a7391f074d9988ba1366017d.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core)

## converters

A **concern** on the **processing** layer holding **15** files, **785** lines of code, **122** definitions and **90** call edges.

### Stats

Files 15

Lines of code 785

Blank lines 59

Bytes 34147

Definitions 122

Exported 47

Callable 53

Call edges 90

isolated flow 77

relay flow 28

leaf flow 13

entry flow 4

Findings no anomalies

the folder's walk 2958 steps

### Files

[code.converter.ts](#file-patterns-core-converters-code-converter-ts)

- Subject: code
- Concern: converter
- Layer: processing
- 19 lines of code
- 6 definitions
- 1 call edges

[definition.converter.ts](#file-patterns-core-converters-definition-converter-ts)

- Subject: definition
- Concern: converter
- Layer: processing
- 41 lines of code
- 8 definitions
- 2 call edges

[field.converter.ts](#file-patterns-core-converters-field-converter-ts)

- Subject: field
- Concern: converter
- Layer: processing
- 3 lines of code
- 1 definitions
- 0 call edges

[finding.converter.ts](#file-patterns-core-converters-finding-converter-ts)

- Subject: finding
- Concern: converter
- Layer: processing
- 6 lines of code
- 1 definitions
- 0 call edges

[finding.distribution.converter.ts](#file-patterns-core-converters-finding-distribution-converter-ts)

- Subject: finding
- Concern: converter
- Variant: distribution
- Layer: processing
- 139 lines of code
- 14 definitions
- 18 call edges

[finding.graph.converter.ts](#file-patterns-core-converters-finding-graph-converter-ts)

- Subject: finding
- Concern: converter
- Variant: graph
- Layer: processing
- 150 lines of code
- 12 definitions
- 23 call edges

[finding.grid.converter.ts](#file-patterns-core-converters-finding-grid-converter-ts)

- Subject: finding
- Concern: converter
- Variant: grid
- Layer: processing
- 19 lines of code
- 3 definitions
- 1 call edges

[finding.sequence.converter.ts](#file-patterns-core-converters-finding-sequence-converter-ts)

- Subject: finding
- Concern: converter
- Variant: sequence
- Layer: processing
- 81 lines of code
- 10 definitions
- 14 call edges

[finding.tree.converter.ts](#file-patterns-core-converters-finding-tree-converter-ts)

- Subject: finding
- Concern: converter
- Variant: tree
- Layer: processing
- 36 lines of code
- 4 definitions
- 1 call edges

[finding.vector.converter.ts](#file-patterns-core-converters-finding-vector-converter-ts)

- Subject: finding
- Concern: converter
- Variant: vector
- Layer: processing
- 95 lines of code
- 10 definitions
- 18 call edges

[folder.converter.ts](#file-patterns-core-converters-folder-converter-ts)

- Subject: folder
- Concern: converter
- Layer: processing
- 32 lines of code
- 10 definitions
- 1 call edges

[math.converter.ts](#file-patterns-core-converters-math-converter-ts)

- Subject: math
- Concern: converter
- Layer: processing
- 8 lines of code
- 5 definitions
- 0 call edges

[page.converter.ts](#file-patterns-core-converters-page-converter-ts)

- Subject: page
- Concern: converter
- Layer: processing
- 19 lines of code
- 8 definitions
- 1 call edges

[report.converter.ts](#file-patterns-core-converters-report-converter-ts)

- Subject: report
- Concern: converter
- Layer: processing
- 24 lines of code
- 6 definitions
- 2 call edges

[walk.converter.ts](#file-patterns-core-converters-walk-converter-ts)

- Subject: walk
- Concern: converter
- Layer: processing
- 113 lines of code
- 24 definitions
- 8 call edges

[root](#folder-patterns) [core](#folder-patterns-core) [converters](#folder-patterns-core-converters)

## code.converter.ts

- Subject: code
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 19

Blank lines 3

Bytes 604

Definitions 6

Exported 1

Callable 2

Call edges 1

isolated flow 4

leaf flow 1

relay flow 1

Findings no anomalies

bodyHash:20
**relay** · `in 1` · `out 1`
calls: [normalize](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-code-converter-ts)
called by: [symbolAt](39-Anatomy.GovLab-Patterns#file-patterns-core-parsers-definition-parser-ts)

normalize:6
**leaf** · `in 1` · `out 0`
calls: none
called by: [bodyHash](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-code-converter-ts)

WHITESPACE:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GAP:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

out:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

gap:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 60 steps

### Syntax kinds

identifier 28

string 7

lexical_declaration 6

variable_declarator 6

type_annotation 5

predefined_type 5

statement_block 5

arguments 4

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

generic_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.48e26a0de21f24f05e4e636149e33b1abd17f432c4c119267999086cebd537e9.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [converters](#folder-patterns-core-converters)

## definition.converter.ts

- Subject: definition
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 41

Blank lines 3

Bytes 1569

Definitions 8

Exported 4

Callable 3

Call edges 2

isolated flow 6

leaf flow 1

relay flow 1

Findings no anomalies

sortedAt:17
**leaf** · `in 2` · `out 0`
calls: none
called by: [definitionRecords](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-definition-converter-ts), [definitionRecords](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-definition-converter-ts)

definitionRecords:21
**relay** · `in 1` · `out 2`
calls: [sortedAt](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-definition-converter-ts), [sortedAt](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-definition-converter-ts)
called by: [buildModule](39-Anatomy.GovLab-Patterns#file-patterns-core-coordinators-package-coordinator-ts)

adjacency:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

map:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[key, value]: 11

**isolated** · `in 0` · `out 0`
calls: none
called by: none

callees:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

callers:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

key:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 175 steps

### Syntax kinds

identifier 72

property_identifier 37

member_expression 25

arguments 13

required_parameter 12

call_expression 12

pair 12

type_annotation 10

### Once only

program 1

function_type 1

tuple_type 1

new_expression 1

for_in_statement 1

array_pattern 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.ab75dc30cb8aa876197f9c6c00071ea7c3abe2f54865b932025791a35ce65048.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [converters](#folder-patterns-core-converters)

## field.converter.ts

- Subject: field
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 3

Blank lines 0

Bytes 163

Definitions 1

Exported 1

Callable 1

Call edges 0

leaf flow 1

Findings no anomalies

asText:1
**leaf** · `in 2` · `out 0`
calls: none
called by: [update](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-representation-distribution-aggregator-ts), [update](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-representation-sequence-aggregator-ts)

the file's walk 18 steps

### Syntax kinds

identifier 9

binary_expression 3

type_annotation 2

predefined_type 2

call_expression 2

arguments 2

program 1

export_statement 1

### Once only

program 1

export_statement 1

lexical_declaration 1

variable_declarator 1

function_expression 1

formal_parameters 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.f52091333ec60102f5ab27161eb4625b238bd33d599117df41faa965fb7ee3a7.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [converters](#folder-patterns-core-converters)

## finding.converter.ts

- Subject: finding
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 6

Blank lines 1

Bytes 315

Definitions 1

Exported 1

Callable 1

Call edges 0

leaf flow 1

Findings no anomalies

withSupport:3
**leaf** · `in 6` · `out 0`
calls: none
called by: [distributionFindings](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-distribution-converter-ts), [graphFindings](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-graph-converter-ts), [gridFindings](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-grid-converter-ts), [sequenceFindings](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-sequence-converter-ts), [treeFindings](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-tree-converter-ts), [vectorFindings](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-vector-converter-ts)

the file's walk 30 steps

### Syntax kinds

identifier 11

required_parameter 4

formal_parameters 3

type_annotation 3

type_identifier 3

array_type 2

null 2

call_expression 2

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

string 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.c4af93fe3ac92c5ab14670643930b6430e8ae8fa80c476d2871cad1e03d739a2.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [converters](#folder-patterns-core-converters)

## finding.distribution.converter.ts

- Subject: finding
- Concern: converter
- Variant: distribution
- Layer: processing

### Stats

Files 1

Lines of code 139

Blank lines 6

Bytes 5658

Definitions 14

Exported 1

Callable 6

Call edges 18

isolated flow 8

relay flow 6

Findings no anomalies

distributionFindings:131
**relay** · `in 1` · `out 6`
calls: [withSupport](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-converter-ts), [frequencyFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-distribution-converter-ts), [plainFindings](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-distribution-converter-ts), [predictionFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-distribution-converter-ts), [seasonalityFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-distribution-converter-ts), [uniformityFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-distribution-converter-ts)
called by: [create](39-Anatomy.GovLab-Patterns#file-patterns-core-plugins-representation-distribution-plugin-ts)

plainFindings:47
**relay** · `in 1` · `out 4`
calls: [explanationFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-factories-finding-factory-ts), [explanationFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-factories-finding-factory-ts), [explanationFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-factories-finding-factory-ts), [explanationFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-factories-finding-factory-ts)
called by: [distributionFindings](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-distribution-converter-ts)

uniformityFinding:27
**relay** · `in 1` · `out 3`
calls: [coordinate](39-Anatomy.GovLab-Patterns#file-patterns-core-factories-axis-factory-ts), [makeFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-factories-finding-factory-ts), [reasonOf](39-Anatomy.GovLab-Patterns#file-patterns-core-factories-finding-factory-ts)
called by: [distributionFindings](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-distribution-converter-ts)

predictionFinding:109
**relay** · `in 1` · `out 3`
calls: [coordinate](39-Anatomy.GovLab-Patterns#file-patterns-core-factories-axis-factory-ts), [makeFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-factories-finding-factory-ts), [reasonOf](39-Anatomy.GovLab-Patterns#file-patterns-core-factories-finding-factory-ts)
called by: [distributionFindings](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-distribution-converter-ts)

frequencyFinding:13
**relay** · `in 1` · `out 1`
calls: [explanationFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-factories-finding-factory-ts)
called by: [distributionFindings](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-distribution-converter-ts)

seasonalityFinding:92
**relay** · `in 1` · `out 1`
calls: [explanationFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-factories-finding-factory-ts)
called by: [distributionFindings](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-distribution-converter-ts)

{ count, distinct, top, witnesses }:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ chiSquare, dof, pValue, uniform }:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

verdict:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

observed:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ temporal }:93
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[top]: 110

**isolated** · `in 0` · `out 0`
calls: none
called by: none

[mode]: 114

**isolated** · `in 0` · `out 0`
calls: none
called by: none

explained:115
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 383 steps

### Syntax kinds

identifier 128

property_identifier 113

pair 71

member_expression 42

string 41

string_fragment 41

call_expression 32

arguments 32

### Once only

program 1

ternary_expression 1

binary_expression 1

export_statement 1

spread_element 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.678324ed5a7a792ccbf26485638dacd0846b6c74be15485d2cdae6ffa215158f.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [converters](#folder-patterns-core-converters)

## finding.graph.converter.ts

- Subject: finding
- Concern: converter
- Variant: graph
- Layer: processing

### Stats

Files 1

Lines of code 150

Blank lines 7

Bytes 6299

Definitions 12

Exported 1

Callable 6

Call edges 23

isolated flow 6

relay flow 6

Findings no anomalies

pairRows:12
**relay** · `in 2` · `out 1`
calls: [fixedTo](39-Anatomy.GovLab-Patterns#file-patterns-core-normalizers-math-normalizer-ts)
called by: [structureFindings](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-graph-converter-ts), [structureFindings](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-graph-converter-ts)

structureFindings:19
**relay** · `in 1` · `out 8`
calls: [pairRows](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-graph-converter-ts), [pairRows](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-graph-converter-ts), [explanationFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-factories-finding-factory-ts), [explanationFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-factories-finding-factory-ts), [explanationFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-factories-finding-factory-ts), [explanationFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-factories-finding-factory-ts), [fixedTo](39-Anatomy.GovLab-Patterns#file-patterns-core-normalizers-math-normalizer-ts), [fixedTo](39-Anatomy.GovLab-Patterns#file-patterns-core-normalizers-math-normalizer-ts)
called by: [graphFindings](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-graph-converter-ts)

graphFindings:147
**relay** · `in 1` · `out 5`
calls: [withSupport](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-converter-ts), [compositionFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-graph-converter-ts), [orderedFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-graph-converter-ts), [structureFindings](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-graph-converter-ts), [uniformityFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-graph-converter-ts)
called by: [create](39-Anatomy.GovLab-Patterns#file-patterns-core-plugins-representation-graph-plugin-ts)

uniformityFinding:75
**relay** · `in 1` · `out 3`
calls: [coordinate](39-Anatomy.GovLab-Patterns#file-patterns-core-factories-axis-factory-ts), [makeFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-factories-finding-factory-ts), [reasonOf](39-Anatomy.GovLab-Patterns#file-patterns-core-factories-finding-factory-ts)
called by: [graphFindings](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-graph-converter-ts)

compositionFinding:102
**relay** · `in 1` · `out 3`
calls: [explanationFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-factories-finding-factory-ts), [fixedTo](39-Anatomy.GovLab-Patterns#file-patterns-core-normalizers-math-normalizer-ts), [fixedTo](39-Anatomy.GovLab-Patterns#file-patterns-core-normalizers-math-normalizer-ts)
called by: [graphFindings](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-graph-converter-ts)

orderedFinding:124
**relay** · `in 1` · `out 3`
calls: [explanationFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-factories-finding-factory-ts), [fixedTo](39-Anatomy.GovLab-Patterns#file-patterns-core-normalizers-math-normalizer-ts), [fixedTo](39-Anatomy.GovLab-Patterns#file-patterns-core-normalizers-math-normalizer-ts)
called by: [graphFindings](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-graph-converter-ts)

LIFT_KEY:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

member:76
**isolated** · `in 0` · `out 0`
calls: none
called by: none

verdict:77
**isolated** · `in 0` · `out 0`
calls: none
called by: none

observed:78
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ composition }:103
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ ordered }:125
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 457 steps

### Syntax kinds

identifier 161

property_identifier 146

pair 74

member_expression 73

call_expression 46

arguments 46

string 38

string_fragment 38

### Once only

program 1

readonly_type 1

tuple_type 1

computed_property_name 1

unary_expression 1

export_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.827a0064212cd33bdb83f6de5f5fce4024008d814cc620400b3879f71842afc4.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [converters](#folder-patterns-core-converters)

## finding.grid.converter.ts

- Subject: finding
- Concern: converter
- Variant: grid
- Layer: processing

### Stats

Files 1

Lines of code 19

Blank lines 1

Bytes 978

Definitions 3

Exported 3

Callable 1

Call edges 1

isolated flow 2

relay flow 1

Findings no anomalies

gridFindings:7
**relay** · `in 1` · `out 1`
calls: [withSupport](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-converter-ts)
called by: [create](39-Anatomy.GovLab-Patterns#file-patterns-core-plugins-representation-grid-plugin-ts)

{ densestCell, densestCount, distinctCells, points }:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

density:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 66 steps

### Syntax kinds

identifier 24

string 9

string_fragment 9

property_identifier 9

call_expression 7

arguments 7

pair 7

import_statement 5

### Once only

program 1

export_statement 1

function_expression 1

formal_parameters 1

predefined_type 1

array_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.e11db779cce24bd7f77251fbb2abfd596f352b8ab464568c70101beafd737fad.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [converters](#folder-patterns-core-converters)

## finding.sequence.converter.ts

- Subject: finding
- Concern: converter
- Variant: sequence
- Layer: processing

### Stats

Files 1

Lines of code 81

Blank lines 4

Bytes 3827

Definitions 10

Exported 1

Callable 4

Call edges 14

isolated flow 6

relay flow 4

Findings no anomalies

transitionsFinding:10
**relay** · `in 1` · `out 5`
calls: [coordinate](39-Anatomy.GovLab-Patterns#file-patterns-core-factories-axis-factory-ts), [makeFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-factories-finding-factory-ts), [reasonOf](39-Anatomy.GovLab-Patterns#file-patterns-core-factories-finding-factory-ts), [fixedTo](39-Anatomy.GovLab-Patterns#file-patterns-core-normalizers-math-normalizer-ts), [fixedTo](39-Anatomy.GovLab-Patterns#file-patterns-core-normalizers-math-normalizer-ts)
called by: [sequenceFindings](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-sequence-converter-ts)

sequenceFindings:80
**relay** · `in 1` · `out 4`
calls: [withSupport](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-converter-ts), [predictionFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-sequence-converter-ts), [runsFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-sequence-converter-ts), [transitionsFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-sequence-converter-ts)
called by: [create](39-Anatomy.GovLab-Patterns#file-patterns-core-plugins-representation-sequence-plugin-ts)

predictionFinding:57
**relay** · `in 1` · `out 3`
calls: [coordinate](39-Anatomy.GovLab-Patterns#file-patterns-core-factories-axis-factory-ts), [makeFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-factories-finding-factory-ts), [reasonOf](39-Anatomy.GovLab-Patterns#file-patterns-core-factories-finding-factory-ts)
called by: [sequenceFindings](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-sequence-converter-ts)

runsFinding:40
**relay** · `in 1` · `out 2`
calls: [explanationFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-factories-finding-factory-ts), [fixedTo](39-Anatomy.GovLab-Patterns#file-patterns-core-normalizers-math-normalizer-ts)
called by: [sequenceFindings](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-sequence-converter-ts)

memory:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

verdict:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[next]: 58

**isolated** · `in 0` · `out 0`
calls: none
called by: none

[value]: 62

**isolated** · `in 0` · `out 0`
calls: none
called by: none

observed:63
**isolated** · `in 0` · `out 0`
calls: none
called by: none

explained:64
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 298 steps

### Syntax kinds

identifier 111

property_identifier 86

member_expression 46

pair 40

call_expression 26

arguments 26

string 22

string_fragment 22

### Once only

program 1

ternary_expression 1

union_type 1

literal_type 1

if_statement 1

unary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.c8ddf4399370330c0481d8ec407acaf1541f65a037a8153f32190562d9b4350c.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [converters](#folder-patterns-core-converters)

## finding.tree.converter.ts

- Subject: finding
- Concern: converter
- Variant: tree
- Layer: processing

### Stats

Files 1

Lines of code 36

Blank lines 2

Bytes 1792

Definitions 4

Exported 3

Callable 2

Call edges 1

isolated flow 3

relay flow 1

Findings no anomalies

treeFindings:11
**relay** · `in 1` · `out 1`
calls: [withSupport](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-converter-ts)
called by: [create](39-Anatomy.GovLab-Patterns#file-patterns-core-plugins-representation-tree-plugin-ts)

labeled:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

composition:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

structure:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 136 steps

### Syntax kinds

identifier 51

property_identifier 39

pair 21

member_expression 19

string 16

string_fragment 16

call_expression 16

arguments 16

### Once only

program 1

readonly_type 1

tuple_type 1

arrow_function 1

array_pattern 1

parenthesized_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.885c81a6f1d28430c0c0ebb0251d8f22dc96e98c5abbe13befcdd88bd2fb700e.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [converters](#folder-patterns-core-converters)

## finding.vector.converter.ts

- Subject: finding
- Concern: converter
- Variant: vector
- Layer: processing

### Stats

Files 1

Lines of code 95

Blank lines 5

Bytes 4274

Definitions 10

Exported 1

Callable 5

Call edges 18

isolated flow 5

relay flow 4

entry flow 1

Findings no anomalies

distributionFinding:11
**relay** · `in 1` · `out 5`
calls: [explanationFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-factories-finding-factory-ts), [fixedTo](39-Anatomy.GovLab-Patterns#file-patterns-core-normalizers-math-normalizer-ts), [fixedTo](39-Anatomy.GovLab-Patterns#file-patterns-core-normalizers-math-normalizer-ts), [fixedTo](39-Anatomy.GovLab-Patterns#file-patterns-core-normalizers-math-normalizer-ts), [fixedTo](39-Anatomy.GovLab-Patterns#file-patterns-core-normalizers-math-normalizer-ts)
called by: [vectorFindings](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-vector-converter-ts)

autocorrelationFinding:36
**relay** · `in 1` · `out 5`
calls: [coordinate](39-Anatomy.GovLab-Patterns#file-patterns-core-factories-axis-factory-ts), [makeFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-factories-finding-factory-ts), [reasonOf](39-Anatomy.GovLab-Patterns#file-patterns-core-factories-finding-factory-ts), [fixedTo](39-Anatomy.GovLab-Patterns#file-patterns-core-normalizers-math-normalizer-ts), [fixedTo](39-Anatomy.GovLab-Patterns#file-patterns-core-normalizers-math-normalizer-ts)
called by: [vectorFindings](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-vector-converter-ts)

vectorFindings:95
**relay** · `in 1` · `out 4`
calls: [withSupport](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-converter-ts), [anomalyFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-vector-converter-ts), [autocorrelationFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-vector-converter-ts), [distributionFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-vector-converter-ts)
called by: [create](39-Anatomy.GovLab-Patterns#file-patterns-core-plugins-representation-vector-plugin-ts)

anomalyFinding:77
**relay** · `in 1` · `out 1`
calls: [explanationFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-factories-finding-factory-ts)
called by: [vectorFindings](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-vector-converter-ts)

anomalyRows:64
**entry** · `in 0` · `out 3`
calls: [fixedTo](39-Anatomy.GovLab-Patterns#file-patterns-core-normalizers-math-normalizer-ts), [fixedTo](39-Anatomy.GovLab-Patterns#file-patterns-core-normalizers-math-normalizer-ts), [fixedTo](39-Anatomy.GovLab-Patterns#file-patterns-core-normalizers-math-normalizer-ts)
called by: none

verdict:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

explained:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

significance:66
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rows:81
**isolated** · `in 0` · `out 0`
calls: none
called by: none

extreme:82
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 336 steps

### Syntax kinds

identifier 129

property_identifier 98

member_expression 56

pair 42

call_expression 33

arguments 33

string 23

string_fragment 23

### Once only

program 1

ternary_expression 1

array_pattern 1

union_type 1

literal_type 1

if_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.ea9a91ddb04695c3e7021101804ac0bc5716e748be11ce9070dab32569f8b287.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [converters](#folder-patterns-core-converters)

## folder.converter.ts

- Subject: folder
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 32

Blank lines 5

Bytes 1563

Definitions 10

Exported 7

Callable 4

Call edges 1

isolated flow 7

leaf flow 2

entry flow 1

Findings no anomalies

relParts:6
**leaf** · `in 1` · `out 0`
calls: none
called by: [leafOf](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-folder-converter-ts)

subtreeFiles:35
**leaf** · `in 1` · `out 0`
calls: none
called by: [planNode](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-page-converter-ts)

leafOf:10
**entry** · `in 0` · `out 1`
calls: [relParts](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-folder-converter-ts)
called by: none

PATH_SEP:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

buildGroup:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

leaves:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

deeper:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

dirNames:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

dirs:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

children:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 202 steps

### Syntax kinds

identifier 83

property_identifier 32

member_expression 26

arguments 18

call_expression 17

required_parameter 16

type_annotation 13

formal_parameters 11

### Once only

program 1

readonly_type 1

new_expression 1

template_string 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.607706440578fec6a8a4bffe619e71399a627a23524f69b56ec7904f4ce0dc5a.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [converters](#folder-patterns-core-converters)

## math.converter.ts

- Subject: math
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 8

Blank lines 2

Bytes 315

Definitions 5

Exported 4

Callable 1

Call edges 0

isolated flow 4

leaf flow 1

Findings no anomalies

gaussian:5
**leaf** · `in 1` · `out 0`
calls: none
called by: [sample](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-representation-vector-aggregator-ts)

TWO:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

u1:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

u2:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

z:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 51 steps

### Syntax kinds

identifier 23

binary_expression 7

member_expression 6

property_identifier 6

lexical_declaration 5

variable_declarator 5

call_expression 5

arguments 5

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

string 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.451d55f7c8cf55bcaa56b78fc586b35dc5638d0ed94890b8262c18951800810a.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [converters](#folder-patterns-core-converters)

## page.converter.ts

- Subject: page
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 19

Blank lines 3

Bytes 1284

Definitions 8

Exported 7

Callable 2

Call edges 1

isolated flow 7

entry flow 1

Findings no anomalies

planNode:12
**entry** · `in 0` · `out 1`
calls: [subtreeFiles](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-folder-converter-ts)
called by: none

PATH_SEP:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pageBaseName:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

base:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ownFiles:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

subDirs:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

childCrumbs:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

self:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 148 steps

### Syntax kinds

identifier 60

property_identifier 29

member_expression 19

pair 10

import_specifier 9

string 9

call_expression 9

arguments 9

### Once only

program 1

ternary_expression 1

readonly_type 1

if_statement 1

parenthesized_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.055960b3fa801524e6039079d89fc7a9205406cbb2ca8a754ba5c04cc859b21c.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [converters](#folder-patterns-core-converters)

## report.converter.ts

- Subject: report
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 24

Blank lines 4

Bytes 1273

Definitions 6

Exported 2

Callable 3

Call edges 2

isolated flow 3

leaf flow 2

relay flow 1

Findings no anomalies

toReport:20
**relay** · `in 2` · `out 2`
calls: [coverageOf](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-report-converter-ts), [graphToDict](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-report-converter-ts)
called by: [report](39-Anatomy.GovLab-Patterns#file-patterns-core-pipelines-record-pipeline-ts), [snapshotOf](39-Anatomy.GovLab-Patterns#file-patterns-core-pipelines-snapshot-pipeline-ts)

coverageOf:8
**leaf** · `in 1` · `out 0`
calls: none
called by: [toReport](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-report-converter-ts)

graphToDict:16
**leaf** · `in 1` · `out 0`
calls: none
called by: [toReport](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-report-converter-ts)

COVERAGE_SEP:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

cells:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

filled:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 140 steps

### Syntax kinds

identifier 49

property_identifier 36

member_expression 24

pair 12

required_parameter 10

arguments 9

call_expression 8

formal_parameters 7

### Once only

program 1

readonly_type 1

array_type 1

new_expression 1

template_string 1

binary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.ae911aa4f7e502659656a95a4b8ebcfc92de82f4771a21eaa9fa4cf63906c014.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [converters](#folder-patterns-core-converters)

## walk.converter.ts

- Subject: walk
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 113

Blank lines 13

Bytes 4233

Definitions 24

Exported 10

Callable 12

Call edges 8

isolated flow 16

leaf flow 4

relay flow 3

entry flow 1

Findings no anomalies

walkCells:46
**relay** · `in 2` · `out 5`
calls: [cellText](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-walk-converter-ts), [hardenText](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-walk-converter-ts), [refOf](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-walk-converter-ts), [severityOf](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-walk-converter-ts), [walkGrid](39-Anatomy.GovLab-Patterns#file-patterns-core-resolvers-walk-resolver-ts)
called by: [toPageRender](39-Anatomy.GovLab-Patterns#file-patterns-core-coordinators-page-coordinator-ts), [toPageRender](39-Anatomy.GovLab-Patterns#file-patterns-core-coordinators-page-coordinator-ts)

refOf:10
**leaf** · `in 2` · `out 0`
calls: none
called by: [unpackCells](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-walk-converter-ts), [walkCells](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-walk-converter-ts)

hardenText:23
**relay** · `in 1` · `out 1`
calls: [brokenToken](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-walk-converter-ts)
called by: [walkCells](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-walk-converter-ts)

severityOf:42
**relay** · `in 1` · `out 1`
calls: [keyOf](39-Anatomy.GovLab-Patterns#file-patterns-core-formatters-definition-formatter-ts)
called by: [walkCells](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-walk-converter-ts)

brokenToken:18
**leaf** · `in 1` · `out 0`
calls: none
called by: [hardenText](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-walk-converter-ts)

cellText:35
**leaf** · `in 1` · `out 0`
calls: none
called by: [walkCells](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-walk-converter-ts)

namedWalk:103
**leaf** · `in 1` · `out 0`
calls: none
called by: [entryFor](39-Anatomy.GovLab-Patterns#file-patterns-core-loaders-source-loader-ts)

unpackCells:79
**entry** · `in 0` · `out 1`
calls: [refOf](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-walk-converter-ts)
called by: none

NODE_ROLE:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TOKEN_BREAK:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tokenAt:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

last:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lower:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

out:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

index:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

token:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

packCells:63
**isolated** · `in 0` · `out 0`
calls: none
called by: none

textOf:93
**isolated** · `in 0` · `out 0`
calls: none
called by: none

numberOf:98
**isolated** · `in 0` · `out 0`
calls: none
called by: none

value:99
**isolated** · `in 0` · `out 0`
calls: none
called by: none

byKey:107
**isolated** · `in 0` · `out 0`
calls: none
called by: none

site:109
**isolated** · `in 0` · `out 0`
calls: none
called by: none

base:115
**isolated** · `in 0` · `out 0`
calls: none
called by: none

name:123
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 458 steps

### Syntax kinds

identifier 195

property_identifier 73

member_expression 55

type_annotation 35

arguments 32

predefined_type 30

call_expression 30

required_parameter 28

### Once only

program 1

while_statement 1

array 1

array_pattern 1

for_in_statement 1

spread_element 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.b01f306c4d8abb075fe23f9b9ad28b0933d289d902f005cb2f7097ad24d59297.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core)

## coordinators

A **concern** on the **application** layer holding **5** files, **358** lines of code, **68** definitions and **41** call edges.

### Stats

Files 5

Lines of code 358

Blank lines 21

Bytes 15865

Definitions 68

Exported 37

Callable 19

Call edges 41

isolated flow 52

entry flow 8

relay flow 5

leaf flow 3

Findings no anomalies

the folder's walk 1633 steps

### Files

[code.coordinator.ts](#file-patterns-core-coordinators-code-coordinator-ts)

- Subject: code
- Concern: coordinator
- Layer: application
- 12 lines of code
- 1 definitions
- 4 call edges

[field.coordinator.ts](#file-patterns-core-coordinators-field-coordinator-ts)

- Subject: field
- Concern: coordinator
- Layer: application
- 15 lines of code
- 3 definitions
- 1 call edges

[package.coordinator.ts](#file-patterns-core-coordinators-package-coordinator-ts)

- Subject: package
- Concern: coordinator
- Layer: application
- 111 lines of code
- 19 definitions
- 8 call edges

[page.coordinator.ts](#file-patterns-core-coordinators-page-coordinator-ts)

- Subject: page
- Concern: coordinator
- Layer: application
- 142 lines of code
- 28 definitions
- 13 call edges

[report.coordinator.ts](#file-patterns-core-coordinators-report-coordinator-ts)

- Subject: report
- Concern: coordinator
- Layer: application
- 78 lines of code
- 17 definitions
- 15 call edges

[root](#folder-patterns) [core](#folder-patterns-core) [coordinators](#folder-patterns-core-coordinators)

## code.coordinator.ts

- Subject: code
- Concern: coordinator
- Layer: application

### Stats

Files 1

Lines of code 12

Blank lines 1

Bytes 721

Definitions 1

Exported 1

Callable 1

Call edges 4

entry flow 1

Findings no anomalies

diagnose:6
**entry** · `in 0` · `out 4`
calls: [crossConcernFindings](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-concern-analyzer-ts), [deadFindings](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-definition-analyzer-ts), [duplicateFindings](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-definition-analyzer-ts), [callCycleFindings](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-dependency-analyzer-ts)
called by: none

the file's walk 59 steps

### Syntax kinds

identifier 26

member_expression 9

property_identifier 9

import_specifier 7

call_expression 5

arguments 5

import_statement 4

import_clause 4

### Once only

program 1

export_statement 1

lexical_declaration 1

variable_declarator 1

function_expression 1

readonly_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.f2d482db1f016d687ff8135279dcc0d29b983322394ab4aedc65c58fba35e118.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [coordinators](#folder-patterns-core-coordinators)

## field.coordinator.ts

- Subject: field
- Concern: coordinator
- Layer: application

### Stats

Files 1

Lines of code 15

Blank lines 2

Bytes 743

Definitions 3

Exported 3

Callable 2

Call edges 1

entry flow 1

isolated flow 1

leaf flow 1

Findings no anomalies

feed:5
**leaf** · `in 3` · `out 0`
calls: none
called by: [analyze](39-Anatomy.GovLab-Patterns#file-patterns-core-pipelines-record-pipeline-ts), [stepWindow](39-Anatomy.GovLab-Patterns#file-patterns-core-pipelines-snapshot-pipeline-ts), [windowedReports](39-Anatomy.GovLab-Patterns#file-patterns-core-pipelines-snapshot-pipeline-ts)

assemble:11
**entry** · `in 0` · `out 1`
calls: [sourceNode](39-Anatomy.GovLab-Patterns#file-patterns-core-factories-node-factory-ts)
called by: none

outputs:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 71 steps

### Syntax kinds

identifier 25

property_identifier 11

member_expression 9

call_expression 8

arguments 8

required_parameter 6

formal_parameters 5

type_annotation 5

### Once only

program 1

readonly_type 1

array_type 1

for_in_statement 1

expression_statement 1

return_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.3cee5ef3ddbc29de3f72ff2e3d8e8c4ce6c264f27c66c9b200afb795db029593.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [coordinators](#folder-patterns-core-coordinators)

## package.coordinator.ts

- Subject: package
- Concern: coordinator
- Layer: application

### Stats

Files 1

Lines of code 111

Blank lines 4

Bytes 4673

Definitions 19

Exported 16

Callable 3

Call edges 8

isolated flow 17

entry flow 1

leaf flow 1

Findings no anomalies

walkArtifacts:28
**leaf** · `in 2` · `out 0`
calls: none
called by: [buildModule](39-Anatomy.GovLab-Patterns#file-patterns-core-coordinators-package-coordinator-ts), [buildModule](39-Anatomy.GovLab-Patterns#file-patterns-core-coordinators-package-coordinator-ts)

buildModule:45
**entry** · `in 0` · `out 8`
calls: [definitionRecords](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-definition-converter-ts), [walkArtifacts](39-Anatomy.GovLab-Patterns#file-patterns-core-coordinators-package-coordinator-ts), [walkArtifacts](39-Anatomy.GovLab-Patterns#file-patterns-core-coordinators-package-coordinator-ts), [metricsOf](39-Anatomy.GovLab-Patterns#file-patterns-core-counters-report-counter-ts), [buildAnalysis](39-Anatomy.GovLab-Patterns#file-patterns-core-formatters-report-formatter-ts), [buildFindings](39-Anatomy.GovLab-Patterns#file-patterns-core-formatters-report-formatter-ts), [sortedEdges](39-Anatomy.GovLab-Patterns#file-patterns-core-selectors-code-selector-ts), [unresolvedNames](39-Anatomy.GovLab-Patterns#file-patterns-core-selectors-code-selector-ts)
called by: none

Rendered:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

out:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

symbols:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

records:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

insight:48
**isolated** · `in 0` · `out 0`
calls: none
called by: none

graph:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

diagnosed:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

findings:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

context:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rendered:55
**isolated** · `in 0` · `out 0`
calls: none
called by: none

buildModuleReport:91
**isolated** · `in 0` · `out 0`
calls: none
called by: none

entries:96
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fanIn:97
**isolated** · `in 0` · `out 0`
calls: none
called by: none

count:100
**isolated** · `in 0` · `out 0`
calls: none
called by: none

testUses:105
**isolated** · `in 0` · `out 0`
calls: none
called by: none

title:106
**isolated** · `in 0` · `out 0`
calls: none
called by: none

built:107
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 441 steps

### Syntax kinds

identifier 177

property_identifier 74

member_expression 51

arguments 42

call_expression 37

import_specifier 26

required_parameter 23

pair 23

### Once only

program 1

type_alias_declaration 1

type_parameters 1

type_parameter 1

for_in_statement 1

template_string 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.bcf1806eb47d583f14d16f06a6ca737e72acb06fd0af9825aaa9cce83eabcd80.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [coordinators](#folder-patterns-core-coordinators)

## page.coordinator.ts

- Subject: page
- Concern: coordinator
- Layer: application

### Stats

Files 1

Lines of code 142

Blank lines 7

Bytes 6346

Definitions 28

Exported 9

Callable 7

Call edges 13

isolated flow 23

entry flow 3

relay flow 2

Findings no anomalies

guarded:22
**relay** · `in 2` · `out 1`
calls: [assertHardened](39-Anatomy.GovLab-Patterns#file-patterns-core-validators-markup-validator-ts)
called by: [toPageRender](39-Anatomy.GovLab-Patterns#file-patterns-core-coordinators-page-coordinator-ts), [toPageRender](39-Anatomy.GovLab-Patterns#file-patterns-core-coordinators-page-coordinator-ts)

toReportPage:102
**relay** · `in 1` · `out 1`
calls: [metricsOf](39-Anatomy.GovLab-Patterns#file-patterns-core-counters-report-counter-ts)
called by: [renderOne](39-Anatomy.GovLab-Patterns#file-patterns-core-coordinators-page-coordinator-ts)

toPageRender:80
**entry** · `in 0` · `out 7`
calls: [walkSubtitle](39-Anatomy.GovLab-Patterns#file-patterns-configuration-strings-walk-strings-ts), [walkSubtitle](39-Anatomy.GovLab-Patterns#file-patterns-configuration-strings-walk-strings-ts), [syntaxDistribution](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-syntax-analyzer-ts), [walkCells](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-walk-converter-ts), [walkCells](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-walk-converter-ts), [guarded](39-Anatomy.GovLab-Patterns#file-patterns-core-coordinators-page-coordinator-ts), [guarded](39-Anatomy.GovLab-Patterns#file-patterns-core-coordinators-page-coordinator-ts)
called by: none

dominantState:35
**entry** · `in 0` · `out 2`
calls: [stateOf](39-Anatomy.GovLab-Patterns#file-patterns-core-classifiers-syntax-classifier-ts), [increment](39-Anatomy.GovLab-Patterns#file-patterns-core-counters-base-counter-ts)
called by: none

renderOne:128
**entry** · `in 0` · `out 2`
calls: [toReportPage](39-Anatomy.GovLab-Patterns#file-patterns-core-coordinators-page-coordinator-ts), [renderPage](39-Anatomy.GovLab-Patterns#file-patterns-core-renderers-report-renderer-ts)
called by: none

svg:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

counts:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

nestedFor:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fileSet:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

defs:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

subFindings:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

severity:48
**isolated** · `in 0` · `out 0`
calls: none
called by: none

node:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

page:60
**isolated** · `in 0` · `out 0`
calls: none
called by: none

flagMap:69
**isolated** · `in 0` · `out 0`
calls: none
called by: none

map:70
**isolated** · `in 0` · `out 0`
calls: none
called by: none

keys:72
**isolated** · `in 0` · `out 0`
calls: none
called by: none

walk:81
**isolated** · `in 0` · `out 0`
calls: none
called by: none

flagged:82
**isolated** · `in 0` · `out 0`
calls: none
called by: none

nestedNodes:83
**isolated** · `in 0` · `out 0`
calls: none
called by: none

label:129
**isolated** · `in 0` · `out 0`
calls: none
called by: none

files:130
**isolated** · `in 0` · `out 0`
calls: none
called by: none

symbols:131
**isolated** · `in 0` · `out 0`
calls: none
called by: none

isRoot:132
**isolated** · `in 0` · `out 0`
calls: none
called by: none

findings:133
**isolated** · `in 0` · `out 0`
calls: none
called by: none

nested:134
**isolated** · `in 0` · `out 0`
calls: none
called by: none

nestedFlags:135
**isolated** · `in 0` · `out 0`
calls: none
called by: none

render:140
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 695 steps

### Syntax kinds

identifier 270

property_identifier 170

member_expression 122

arguments 56

call_expression 51

pair 48

required_parameter 37

string 30

### Once only

program 1

if_statement 1

optional_chain 1

null 1

export_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.801c2e9df8ab7b496c8db5399181a2b8bf7bad29fd7b62c8e0ea76bac358486e.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [coordinators](#folder-patterns-core-coordinators)

## report.coordinator.ts

- Subject: report
- Concern: coordinator
- Layer: application

### Stats

Files 1

Lines of code 78

Blank lines 7

Bytes 3382

Definitions 17

Exported 8

Callable 6

Call edges 15

isolated flow 11

relay flow 3

entry flow 2

leaf flow 1

Findings no anomalies

settle:17
**leaf** · `in 6` · `out 0`
calls: none
called by: [healModule](39-Anatomy.GovLab-Patterns#file-patterns-core-coordinators-report-coordinator-ts), [healModule](39-Anatomy.GovLab-Patterns#file-patterns-core-coordinators-report-coordinator-ts), [healModule](39-Anatomy.GovLab-Patterns#file-patterns-core-coordinators-report-coordinator-ts), [reattempt](39-Anatomy.GovLab-Patterns#file-patterns-core-coordinators-report-coordinator-ts), [reattempt](39-Anatomy.GovLab-Patterns#file-patterns-core-coordinators-report-coordinator-ts), [reattempt](39-Anatomy.GovLab-Patterns#file-patterns-core-coordinators-report-coordinator-ts)

reattempt:21
**relay** · `in 1` · `out 5`
calls: [settle](39-Anatomy.GovLab-Patterns#file-patterns-core-coordinators-report-coordinator-ts), [settle](39-Anatomy.GovLab-Patterns#file-patterns-core-coordinators-report-coordinator-ts), [settle](39-Anatomy.GovLab-Patterns#file-patterns-core-coordinators-report-coordinator-ts), [persistArtifacts](39-Anatomy.GovLab-Patterns#file-patterns-core-persistence-report-persistence-ts), [artifactsEqual](39-Anatomy.GovLab-Patterns#file-patterns-core-validators-report-validator-ts)
called by: [healModule](39-Anatomy.GovLab-Patterns#file-patterns-core-coordinators-report-coordinator-ts)

reportHeal:55
**relay** · `in 1` · `out 4`
calls: [driftModules](39-Anatomy.GovLab-Patterns#file-patterns-configuration-strings-report-strings-ts), [healedModules](39-Anatomy.GovLab-Patterns#file-patterns-configuration-strings-report-strings-ts), [modulesClean](39-Anatomy.GovLab-Patterns#file-patterns-configuration-strings-report-strings-ts), [rewrittenModules](39-Anatomy.GovLab-Patterns#file-patterns-configuration-strings-report-strings-ts)
called by: [runHexCheck](39-Anatomy.GovLab-Patterns#file-patterns-core-coordinators-report-coordinator-ts)

runHexCheck:70
**relay** · `in 1` · `out 1`
calls: [reportHeal](39-Anatomy.GovLab-Patterns#file-patterns-core-coordinators-report-coordinator-ts)
called by: [runAll](39-Anatomy.GovLab-Patterns#file-patterns-runtime-entrypoints-report-entrypoint-ts)

healModule:42
**entry** · `in 0` · `out 4`
calls: [reattempt](39-Anatomy.GovLab-Patterns#file-patterns-core-coordinators-report-coordinator-ts), [settle](39-Anatomy.GovLab-Patterns#file-patterns-core-coordinators-report-coordinator-ts), [settle](39-Anatomy.GovLab-Patterns#file-patterns-core-coordinators-report-coordinator-ts), [settle](39-Anatomy.GovLab-Patterns#file-patterns-core-coordinators-report-coordinator-ts)
called by: none

probeModule:10
**entry** · `in 0` · `out 1`
calls: [artifactDrift](39-Anatomy.GovLab-Patterns#file-patterns-core-validators-report-validator-ts)
called by: none

FAILURE_EXIT:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

generated:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

hexDir:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

orphaned:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fresh:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

first:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

second:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

collected:71
**isolated** · `in 0` · `out 0`
calls: none
called by: none

buckets:72
**isolated** · `in 0` · `out 0`
calls: none
called by: none

svgs:73
**isolated** · `in 0` · `out 0`
calls: none
called by: none

result:75
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 367 steps

### Syntax kinds

identifier 156

property_identifier 56

member_expression 49

arguments 40

call_expression 38

type_identifier 22

type_annotation 21

lexical_declaration 17

### Once only

program 1

spread_element 1

shorthand_property_identifier 1

ternary_expression 1

assignment_expression 1

arrow_function 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.264885b90298dab59fb785c12aba48cab4ba577a52b70c4f4b2dabff20484c28.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core)

## counters

A **concern** on the **operations** layer holding **3** files, **67** lines of code, **16** definitions and **7** call edges.

### Stats

Files 3

Lines of code 67

Blank lines 9

Bytes 2993

Definitions 16

Exported 12

Callable 8

Call edges 7

isolated flow 9

leaf flow 4

relay flow 3

Findings no anomalies

the folder's walk 351 steps

### Files

[base.counter.ts](#file-patterns-core-counters-base-counter-ts)

- Subject: base
- Concern: counter
- Layer: operations
- 21 lines of code
- 7 definitions
- 0 call edges

[dependency.counter.ts](#file-patterns-core-counters-dependency-counter-ts)

- Subject: dependency
- Concern: counter
- Layer: operations
- 25 lines of code
- 5 definitions
- 2 call edges

[report.counter.ts](#file-patterns-core-counters-report-counter-ts)

- Subject: report
- Concern: counter
- Layer: operations
- 21 lines of code
- 4 definitions
- 5 call edges

[root](#folder-patterns) [core](#folder-patterns-core) [counters](#folder-patterns-core-counters)

## base.counter.ts

- Subject: base
- Concern: counter
- Layer: operations

### Stats

Files 1

Lines of code 21

Blank lines 3

Bytes 775

Definitions 7

Exported 7

Callable 4

Call edges 0

isolated flow 4

leaf flow 3

Findings no anomalies

increment:9
**leaf** · `in 24` · `out 0`
calls: none
called by: [observe](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-representation-distribution-aggregator-ts), [observe](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-representation-distribution-aggregator-ts), [observeNumeric](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-representation-graph-aggregator-ts), [recordMembers](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-representation-graph-aggregator-ts), [recordMembers](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-representation-graph-aggregator-ts), [recordPositions](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-representation-graph-aggregator-ts), [recordPositions](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-representation-graph-aggregator-ts), [observe](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-representation-grid-aggregator-ts), [finalRuns](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-representation-sequence-aggregator-ts), [recordTransition](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-representation-sequence-aggregator-ts), [trackRun](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-representation-sequence-aggregator-ts), [descend](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-representation-tree-aggregator-ts), [observe](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-representation-tree-aggregator-ts), [visit](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-representation-tree-aggregator-ts), [visit](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-representation-tree-aggregator-ts), [marginalsOf](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-baseline-analyzer-ts), [marginalsOf](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-baseline-analyzer-ts), [codeInsight](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-code-analyzer-ts), [codeInsight](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-code-analyzer-ts), [usedNames](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-definition-analyzer-ts), [bucketMonths](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-representation-distribution-analyzer-ts), [temperaturesOf](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-representation-distribution-analyzer-ts), [typeStats](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-syntax-analyzer-ts), [dominantState](39-Anatomy.GovLab-Patterns#file-patterns-core-coordinators-page-coordinator-ts)

tally:13
**leaf** · `in 3` · `out 0`
calls: none
called by: [metricsOf](39-Anatomy.GovLab-Patterns#file-patterns-core-counters-report-counter-ts), [metricsOf](39-Anatomy.GovLab-Patterns#file-patterns-core-counters-report-counter-ts), [byKind](39-Anatomy.GovLab-Patterns#file-patterns-core-formatters-report-formatter-ts)

maxOf:22
**leaf** · `in 2` · `out 0`
calls: none
called by: [metricsOf](39-Anatomy.GovLab-Patterns#file-patterns-core-counters-report-counter-ts), [metricsOf](39-Anatomy.GovLab-Patterns#file-patterns-core-counters-report-counter-ts)

sumOf:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

total:2
**isolated** · `in 0` · `out 0`
calls: none
called by: none

counts:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

key:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 104 steps

### Syntax kinds

identifier 44

type_annotation 12

predefined_type 11

required_parameter 10

type_identifier 10

lexical_declaration 7

variable_declarator 7

formal_parameters 6

### Once only

program 1

augmented_assignment_expression 1

function_type 1

object 1

assignment_expression 1

arrow_function 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.bb79566cf9c2c4d0c830f7a4b44e447ff194b475518dcb20ec8dbefbb9093ad7.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [counters](#folder-patterns-core-counters)

## dependency.counter.ts

- Subject: dependency
- Concern: counter
- Layer: operations

### Stats

Files 1

Lines of code 25

Blank lines 3

Bytes 1088

Definitions 5

Exported 2

Callable 2

Call edges 2

isolated flow 3

relay flow 2

Findings no anomalies

edgesOf:9
**relay** · `in 1` · `out 1`
calls: [keyOf](39-Anatomy.GovLab-Patterns#file-patterns-core-formatters-definition-formatter-ts)
called by: [crossModuleFanIn](39-Anatomy.GovLab-Patterns#file-patterns-core-counters-dependency-counter-ts)

crossModuleFanIn:19
**relay** · `in 1` · `out 1`
calls: [edgesOf](39-Anatomy.GovLab-Patterns#file-patterns-core-counters-dependency-counter-ts)
called by: [buildContext](39-Anatomy.GovLab-Patterns#file-patterns-core-factories-context-factory-ts)

ImportEdge:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

target:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

importers:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 117 steps

### Syntax kinds

identifier 44

property_identifier 21

member_expression 17

arguments 13

predefined_type 11

call_expression 10

type_identifier 8

type_annotation 8

### Once only

program 1

interface_declaration 1

interface_body 1

if_statement 1

undefined 1

object 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.34235f074f6ffae03d313d03bc09ff9ec2aba3eb5cb48268d1fb0476d82a1ead.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [counters](#folder-patterns-core-counters)

## report.counter.ts

- Subject: report
- Concern: counter
- Layer: operations

### Stats

Files 1

Lines of code 21

Blank lines 3

Bytes 1130

Definitions 4

Exported 3

Callable 2

Call edges 5

isolated flow 2

leaf flow 1

relay flow 1

Findings no anomalies

metricsOf:11
**relay** · `in 2` · `out 5`
calls: [maxOf](39-Anatomy.GovLab-Patterns#file-patterns-core-counters-base-counter-ts), [maxOf](39-Anatomy.GovLab-Patterns#file-patterns-core-counters-base-counter-ts), [tally](39-Anatomy.GovLab-Patterns#file-patterns-core-counters-base-counter-ts), [tally](39-Anatomy.GovLab-Patterns#file-patterns-core-counters-base-counter-ts), [resolutionRate](39-Anatomy.GovLab-Patterns#file-patterns-core-counters-report-counter-ts)
called by: [buildModule](39-Anatomy.GovLab-Patterns#file-patterns-core-coordinators-package-coordinator-ts), [toReportPage](39-Anatomy.GovLab-Patterns#file-patterns-core-coordinators-page-coordinator-ts)

resolutionRate:6
**leaf** · `in 1` · `out 0`
calls: none
called by: [metricsOf](39-Anatomy.GovLab-Patterns#file-patterns-core-counters-report-counter-ts)

RATE_SCALE:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

total:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 130 steps

### Syntax kinds

identifier 49

property_identifier 37

member_expression 27

call_expression 10

arguments 10

pair 10

required_parameter 9

formal_parameters 8

### Once only

program 1

ternary_expression 1

parenthesized_expression 1

object 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.938938fc63e79986f0902ae2e5613e94d4b0fab4fc8b052d254afbe6f7e31efc.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core)

## factories

A **concern** on the **infrastructure** layer holding **11** files, **262** lines of code, **56** definitions and **15** call edges.

### Stats

Files 11

Lines of code 262

Blank lines 28

Bytes 11205

Definitions 56

Exported 38

Callable 31

Call edges 15

isolated flow 44

leaf flow 8

entry flow 2

relay flow 2

Findings no anomalies

the folder's walk 981 steps

### Files

[axis.factory.ts](#file-patterns-core-factories-axis-factory-ts)

- Subject: axis
- Concern: factory
- Layer: infrastructure
- 25 lines of code
- 4 definitions
- 8 call edges

[context.factory.ts](#file-patterns-core-factories-context-factory-ts)

- Subject: context
- Concern: factory
- Layer: infrastructure
- 43 lines of code
- 11 definitions
- 3 call edges

[field.factory.ts](#file-patterns-core-factories-field-factory-ts)

- Subject: field
- Concern: factory
- Layer: infrastructure
- 6 lines of code
- 1 definitions
- 0 call edges

[finding.factory.ts](#file-patterns-core-factories-finding-factory-ts)

- Subject: finding
- Concern: factory
- Layer: infrastructure
- 34 lines of code
- 6 definitions
- 3 call edges

[graph.factory.ts](#file-patterns-core-factories-graph-factory-ts)

- Subject: graph
- Concern: factory
- Layer: infrastructure
- 7 lines of code
- 2 definitions
- 0 call edges

[node.factory.ts](#file-patterns-core-factories-node-factory-ts)

- Subject: node
- Concern: factory
- Layer: infrastructure
- 24 lines of code
- 3 definitions
- 0 call edges

[operation.factory.ts](#file-patterns-core-factories-operation-factory-ts)

- Subject: operation
- Concern: factory
- Layer: infrastructure
- 35 lines of code
- 7 definitions
- 0 call edges

[pattern.factory.ts](#file-patterns-core-factories-pattern-factory-ts)

- Subject: pattern
- Concern: factory
- Layer: infrastructure
- 7 lines of code
- 2 definitions
- 0 call edges

[record.factory.ts](#file-patterns-core-factories-record-factory-ts)

- Subject: record
- Concern: factory
- Layer: infrastructure
- 48 lines of code
- 11 definitions
- 1 call edges

[representation.factory.ts](#file-patterns-core-factories-representation-factory-ts)

- Subject: representation
- Concern: factory
- Layer: infrastructure
- 18 lines of code
- 4 definitions
- 0 call edges

[seed.factory.ts](#file-patterns-core-factories-seed-factory-ts)

- Subject: seed
- Concern: factory
- Layer: infrastructure
- 15 lines of code
- 5 definitions
- 0 call edges

[root](#folder-patterns) [core](#folder-patterns-core) [factories](#folder-patterns-core-factories)

## axis.factory.ts

- Subject: axis
- Concern: factory
- Layer: infrastructure

### Stats

Files 1

Lines of code 25

Blank lines 2

Bytes 1160

Definitions 4

Exported 4

Callable 2

Call edges 8

isolated flow 3

relay flow 1

Findings no anomalies

coordinate:12
**relay** · `in 7` · `out 8`
calls: [unknownRung](39-Anatomy.GovLab-Patterns#file-patterns-configuration-strings-axis-strings-ts), [unknownTag](39-Anatomy.GovLab-Patterns#file-patterns-configuration-strings-axis-strings-ts), [unknownTag](39-Anatomy.GovLab-Patterns#file-patterns-configuration-strings-axis-strings-ts), [unknownTag](39-Anatomy.GovLab-Patterns#file-patterns-configuration-strings-axis-strings-ts), [isAnalysisTag](39-Anatomy.GovLab-Patterns#file-patterns-core-predicates-axis-predicate-ts), [isOntologyTag](39-Anatomy.GovLab-Patterns#file-patterns-core-predicates-axis-predicate-ts), [isReasoningRung](39-Anatomy.GovLab-Patterns#file-patterns-core-predicates-axis-predicate-ts), [isRepresentationTag](39-Anatomy.GovLab-Patterns#file-patterns-core-predicates-axis-predicate-ts)
called by: [predictionFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-distribution-converter-ts), [uniformityFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-distribution-converter-ts), [uniformityFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-graph-converter-ts), [predictionFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-sequence-converter-ts), [transitionsFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-sequence-converter-ts), [autocorrelationFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-vector-converter-ts), [explanationFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-factories-finding-factory-ts)

CoordinateError:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

constructor:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ ontology, analysis, representation, reasoning }:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 97 steps

### Syntax kinds

identifier 40

arguments 14

call_expression 10

import_specifier 9

property_identifier 6

statement_block 6

member_expression 5

string 4

### Once only

program 1

class_declaration 1

class_heritage 1

extends_clause 1

class_body 1

method_definition 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.b65101b28df660ba8c4b79dbf0db9e0ae1c06ec0998c9cadbbe41040b4a1982b.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [factories](#folder-patterns-core-factories)

## context.factory.ts

- Subject: context
- Concern: factory
- Layer: infrastructure

### Stats

Files 1

Lines of code 43

Blank lines 5

Bytes 2060

Definitions 11

Exported 5

Callable 5

Call edges 3

isolated flow 9

entry flow 1

leaf flow 1

Findings no anomalies

importEdges:18
**leaf** · `in 1` · `out 0`
calls: none
called by: [buildContext](39-Anatomy.GovLab-Patterns#file-patterns-core-factories-context-factory-ts)

buildContext:30
**entry** · `in 0` · `out 3`
calls: [moduleImportCycleFindings](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-dependency-analyzer-ts), [crossModuleFanIn](39-Anatomy.GovLab-Patterns#file-patterns-core-counters-dependency-counter-ts), [importEdges](39-Anatomy.GovLab-Patterns#file-patterns-core-factories-context-factory-ts)
called by: none

PATH_SEP:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

importsOf:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

files:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

perFile:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

target:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

packageMap:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

units:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

repoRel:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

emptyContext:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 200 steps

### Syntax kinds

identifier 81

property_identifier 24

arguments 22

call_expression 19

member_expression 16

import_specifier 12

type_annotation 12

lexical_declaration 11

### Once only

program 1

ternary_expression 1

undefined 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.1c521895846dfd2d7e43d5ac96ca67940d62da5398df64980b589eda4ad3a82c.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [factories](#folder-patterns-core-factories)

## field.factory.ts

- Subject: field
- Concern: factory
- Layer: infrastructure

### Stats

Files 1

Lines of code 6

Blank lines 1

Bytes 328

Definitions 1

Exported 1

Callable 1

Call edges 0

leaf flow 1

Findings no anomalies

buildAnalyzers:3
**leaf** · `in 1` · `out 0`
calls: none
called by: [contextOf](39-Anatomy.GovLab-Patterns#file-patterns-core-pipelines-snapshot-pipeline-ts)

the file's walk 27 steps

### Syntax kinds

identifier 12

type_identifier 3

predefined_type 3

arguments 3

formal_parameters 2

required_parameter 2

type_annotation 2

generic_type 2

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

string 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.32cc0bd2a9d950ff1843246294df5f98d207d1abb7e82b73356dbe732aaa0e01.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [factories](#folder-patterns-core-factories)

## finding.factory.ts

- Subject: finding
- Concern: factory
- Layer: infrastructure

### Stats

Files 1

Lines of code 34

Blank lines 4

Bytes 1466

Definitions 6

Exported 5

Callable 3

Call edges 3

isolated flow 3

leaf flow 2

relay flow 1

Findings no anomalies

explanationFinding:25
**relay** · `in 15` · `out 3`
calls: [coordinate](39-Anatomy.GovLab-Patterns#file-patterns-core-factories-axis-factory-ts), [makeFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-factories-finding-factory-ts), [reasonOf](39-Anatomy.GovLab-Patterns#file-patterns-core-factories-finding-factory-ts)
called by: [frequencyFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-distribution-converter-ts), [plainFindings](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-distribution-converter-ts), [plainFindings](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-distribution-converter-ts), [plainFindings](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-distribution-converter-ts), [plainFindings](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-distribution-converter-ts), [seasonalityFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-distribution-converter-ts), [compositionFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-graph-converter-ts), [orderedFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-graph-converter-ts), [structureFindings](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-graph-converter-ts), [structureFindings](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-graph-converter-ts), [structureFindings](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-graph-converter-ts), [structureFindings](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-graph-converter-ts), [runsFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-sequence-converter-ts), [anomalyFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-vector-converter-ts), [distributionFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-vector-converter-ts)

reasonOf:7
**leaf** · `in 7` · `out 0`
calls: none
called by: [predictionFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-distribution-converter-ts), [uniformityFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-distribution-converter-ts), [uniformityFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-graph-converter-ts), [predictionFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-sequence-converter-ts), [transitionsFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-sequence-converter-ts), [autocorrelationFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-vector-converter-ts), [explanationFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-factories-finding-factory-ts)

makeFinding:11
**leaf** · `in 7` · `out 0`
calls: none
called by: [predictionFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-distribution-converter-ts), [uniformityFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-distribution-converter-ts), [uniformityFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-graph-converter-ts), [predictionFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-sequence-converter-ts), [transitionsFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-sequence-converter-ts), [autocorrelationFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-vector-converter-ts), [explanationFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-factories-finding-factory-ts)

EXPLANATION:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

base:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

withSignificance:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 125 steps

### Syntax kinds

identifier 46

property_identifier 37

member_expression 19

pair 18

type_annotation 8

import_specifier 6

lexical_declaration 6

variable_declarator 6

### Once only

program 1

number 1

binary_expression 1

undefined 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.70629d8f2688ade2147f4b1e7c7d3bd12e84645df8435a185d8ff37ae89a02ff.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [factories](#folder-patterns-core-factories)

## graph.factory.ts

- Subject: graph
- Concern: factory
- Layer: infrastructure

### Stats

Files 1

Lines of code 7

Blank lines 1

Bytes 275

Definitions 2

Exported 2

Callable 1

Call edges 0

isolated flow 1

leaf flow 1

Findings no anomalies

graphOf:4
**leaf** · `in 2` · `out 0`
calls: none
called by: [analyze](39-Anatomy.GovLab-Patterns#file-patterns-core-pipelines-record-pipeline-ts), [snapshotOf](39-Anatomy.GovLab-Patterns#file-patterns-core-pipelines-snapshot-pipeline-ts)

graph:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 24 steps

### Syntax kinds

identifier 10

import_statement 2

import_clause 2

named_imports 2

import_specifier 2

string 2

string_fragment 2

lexical_declaration 2

### Once only

program 1

export_statement 1

function_expression 1

formal_parameters 1

required_parameter 1

readonly_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.832b10950b0c040dbc701026a784b9619719e5a5011dcb2e96b42e8735c57524.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [factories](#folder-patterns-core-factories)

## node.factory.ts

- Subject: node
- Concern: factory
- Layer: infrastructure

### Stats

Files 1

Lines of code 24

Blank lines 3

Bytes 939

Definitions 3

Exported 3

Callable 3

Call edges 0

isolated flow 2

leaf flow 1

Findings no anomalies

sourceNode:5
**leaf** · `in 1` · `out 0`
calls: none
called by: [assemble](39-Anatomy.GovLab-Patterns#file-patterns-core-coordinators-field-coordinator-ts)

analysisNode:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

findingNode:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 75 steps

### Syntax kinds

identifier 30

property_identifier 19

pair 15

string_fragment 8

type_annotation 8

string 6

array 6

import_specifier 5

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.f151752dd7c39d61deccf3a221659ad922b62dbe92cc426b0856248b7ec32002.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [factories](#folder-patterns-core-factories)

## operation.factory.ts

- Subject: operation
- Concern: factory
- Layer: infrastructure

### Stats

Files 1

Lines of code 35

Blank lines 4

Bytes 1560

Definitions 7

Exported 5

Callable 6

Call edges 0

isolated flow 7

Findings no anomalies

noProposal:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

noApply:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

proposerFromRules:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

action:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

createInterventionBridge:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

apply:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

propose:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 137 steps

### Syntax kinds

identifier 45

property_identifier 20

type_identifier 16

type_annotation 14

member_expression 13

formal_parameters 9

statement_block 8

return_statement 8

### Once only

program 1

expression_statement 1

await_expression 1

false 1

function_type 1

if_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.f18a34dce8db5345b4826fd580cd4a88088efe781fa54fe23c36d051a9dfdf45.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [factories](#folder-patterns-core-factories)

## pattern.factory.ts

- Subject: pattern
- Concern: factory
- Layer: infrastructure

### Stats

Files 1

Lines of code 7

Blank lines 1

Bytes 514

Definitions 2

Exported 2

Callable 1

Call edges 0

isolated flow 2

Findings no anomalies

createGovlabPatterns:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

built:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 41 steps

### Syntax kinds

identifier 16

property_identifier 6

import_specifier 5

call_expression 5

arguments 5

member_expression 4

import_statement 3

import_clause 3

### Once only

program 1

export_statement 1

function_expression 1

formal_parameters 1

required_parameter 1

statement_block 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.464f9ba3895ec5fad1ce116d38b36bc7b8b36e4a023b46a682138379cf894ad5.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [factories](#folder-patterns-core-factories)

## record.factory.ts

- Subject: record
- Concern: factory
- Layer: infrastructure

### Stats

Files 1

Lines of code 48

Blank lines 4

Bytes 1906

Definitions 11

Exported 4

Callable 3

Call edges 1

isolated flow 9

entry flow 1

leaf flow 1

Findings no anomalies

drawRecord:27
**leaf** · `in 1` · `out 0`
calls: none
called by: [synthesize](39-Anatomy.GovLab-Patterns#file-patterns-core-factories-record-factory-ts)

synthesize:41
**entry** · `in 0` · `out 1`
calls: [drawRecord](39-Anatomy.GovLab-Patterns#file-patterns-core-factories-record-factory-ts)
called by: none

DEFAULT_COUNT:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

buildSamplers:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

factory:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

runtime:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

record:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

value:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

mapping:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

samplers:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rng:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 156 steps

### Syntax kinds

identifier 71

predefined_type 13

lexical_declaration 12

variable_declarator 12

arguments 12

type_identifier 11

call_expression 11

type_annotation 10

### Once only

program 1

new_expression 1

ternary_expression 1

null 1

assignment_expression 1

subscript_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.7e8dca6f1d4337a89cf336ef579cd031a7a6530dbd514205ffc8084966669de3.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [factories](#folder-patterns-core-factories)

## representation.factory.ts

- Subject: representation
- Concern: factory
- Layer: infrastructure

### Stats

Files 1

Lines of code 18

Blank lines 1

Bytes 577

Definitions 4

Exported 4

Callable 4

Call edges 0

isolated flow 3

leaf flow 1

Findings no anomalies

runtimeOf:4
**leaf** · `in 6` · `out 0`
calls: none
called by: [create](39-Anatomy.GovLab-Patterns#file-patterns-core-plugins-representation-distribution-plugin-ts), [create](39-Anatomy.GovLab-Patterns#file-patterns-core-plugins-representation-graph-plugin-ts), [create](39-Anatomy.GovLab-Patterns#file-patterns-core-plugins-representation-grid-plugin-ts), [create](39-Anatomy.GovLab-Patterns#file-patterns-core-plugins-representation-sequence-plugin-ts), [create](39-Anatomy.GovLab-Patterns#file-patterns-core-plugins-representation-tree-plugin-ts), [create](39-Anatomy.GovLab-Patterns#file-patterns-core-plugins-representation-vector-plugin-ts)

findings:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sample:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

update:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 56 steps

### Syntax kinds

identifier 16

type_identifier 7

type_annotation 7

property_identifier 6

formal_parameters 5

required_parameter 5

statement_block 4

call_expression 4

### Once only

program 1

export_statement 1

lexical_declaration 1

variable_declarator 1

function_expression 1

type_parameters 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.ba9369b6b69673670d9fccc0e965210ae5ad1b76366491a17a224b0706abae06.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [factories](#folder-patterns-core-factories)

## seed.factory.ts

- Subject: seed
- Concern: factory
- Layer: infrastructure

### Stats

Files 1

Lines of code 15

Blank lines 2

Bytes 420

Definitions 5

Exported 3

Callable 2

Call edges 0

isolated flow 5

Findings no anomalies

MODULUS:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MULTIPLIER:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

createRng:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

state:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

next:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 43 steps

### Syntax kinds

identifier 19

binary_expression 5

lexical_declaration 4

variable_declarator 4

number 4

type_annotation 3

statement_block 3

property_identifier 3

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

string 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.a8f06b6909b10e7b1aea99ebe529a9af1fa4ecd6a0d13c5f1a6798868315f4c4.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core)

## formatters

A **concern** on the **processing** layer holding **3** files, **73** lines of code, **20** definitions and **4** call edges.

### Stats

Files 3

Lines of code 73

Blank lines 10

Bytes 3523

Definitions 20

Exported 14

Callable 9

Call edges 4

isolated flow 13

leaf flow 4

relay flow 2

entry flow 1

Findings no anomalies

the folder's walk 362 steps

### Files

[definition.formatter.ts](#file-patterns-core-formatters-definition-formatter-ts)

- Subject: definition
- Concern: formatter
- Layer: processing
- 7 lines of code
- 3 definitions
- 0 call edges

[markup.formatter.ts](#file-patterns-core-formatters-markup-formatter-ts)

- Subject: markup
- Concern: formatter
- Layer: processing
- 14 lines of code
- 3 definitions
- 0 call edges

[report.formatter.ts](#file-patterns-core-formatters-report-formatter-ts)

- Subject: report
- Concern: formatter
- Layer: processing
- 52 lines of code
- 14 definitions
- 4 call edges

[root](#folder-patterns) [core](#folder-patterns-core) [formatters](#folder-patterns-core-formatters)

## definition.formatter.ts

- Subject: definition
- Concern: formatter
- Layer: processing

### Stats

Files 1

Lines of code 7

Blank lines 2

Bytes 255

Definitions 3

Exported 3

Callable 2

Call edges 0

isolated flow 2

leaf flow 1

Findings no anomalies

keyOf:3
**leaf** · `in 4` · `out 0`
calls: none
called by: [definitionKeys](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-code-analyzer-ts), [uniqueKeyByName](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-code-analyzer-ts), [severityOf](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-walk-converter-ts), [edgesOf](39-Anatomy.GovLab-Patterns#file-patterns-core-counters-dependency-counter-ts)

KEY_SEP:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

scopeOf:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 28 steps

### Syntax kinds

identifier 13

type_annotation 5

predefined_type 5

export_statement 3

lexical_declaration 3

variable_declarator 3

required_parameter 3

template_substitution 3

### Once only

program 1

string_fragment 1

template_string 1

binary_expression 1

subscript_expression 1

call_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.5cb83663e3badf96e15943839245d4ad0cf66d54abb24bab91b51700c9313c98.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [formatters](#folder-patterns-core-formatters)

## markup.formatter.ts

- Subject: markup
- Concern: formatter
- Layer: processing

### Stats

Files 1

Lines of code 14

Blank lines 1

Bytes 348

Definitions 3

Exported 2

Callable 1

Call edges 0

isolated flow 2

leaf flow 1

Findings no anomalies

escapeXml:9
**leaf** · `in 12` · `out 0`
calls: none
called by: [crumbNav](39-Anatomy.GovLab-Patterns#file-patterns-core-renderers-report-renderer-ts), [findingRow](39-Anatomy.GovLab-Patterns#file-patterns-core-renderers-report-renderer-ts), [findingRow](39-Anatomy.GovLab-Patterns#file-patterns-core-renderers-report-renderer-ts), [findingRow](39-Anatomy.GovLab-Patterns#file-patterns-core-renderers-report-renderer-ts), [findingRow](39-Anatomy.GovLab-Patterns#file-patterns-core-renderers-report-renderer-ts), [findingRow](39-Anatomy.GovLab-Patterns#file-patterns-core-renderers-report-renderer-ts), [hexFigure](39-Anatomy.GovLab-Patterns#file-patterns-core-renderers-report-renderer-ts), [hexFigure](39-Anatomy.GovLab-Patterns#file-patterns-core-renderers-report-renderer-ts), [pageLink](39-Anatomy.GovLab-Patterns#file-patterns-core-renderers-report-renderer-ts), [pageLink](39-Anatomy.GovLab-Patterns#file-patterns-core-renderers-report-renderer-ts), [symbolRow](39-Anatomy.GovLab-Patterns#file-patterns-core-renderers-report-renderer-ts), [typeRow](39-Anatomy.GovLab-Patterns#file-patterns-core-renderers-report-renderer-ts)

XML_ESCAPES:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

out:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 28 steps

### Syntax kinds

identifier 13

string 11

string_fragment 10

array 6

predefined_type 4

lexical_declaration 3

variable_declarator 3

type_annotation 3

### Once only

program 1

generic_type 1

type_identifier 1

type_arguments 1

new_expression 1

export_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.0cb732101ddbb55c45f3a13c871b14ef1eaf2e29f83495c2316ed03ca7aade28.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [formatters](#folder-patterns-core-formatters)

## report.formatter.ts

- Subject: report
- Concern: formatter
- Layer: processing

### Stats

Files 1

Lines of code 52

Blank lines 7

Bytes 2920

Definitions 14

Exported 9

Callable 6

Call edges 4

isolated flow 9

leaf flow 2

relay flow 2

entry flow 1

Findings no anomalies

section:10
**leaf** · `in 3` · `out 0`
calls: none
called by: [buildFindings](39-Anatomy.GovLab-Patterns#file-patterns-core-formatters-report-formatter-ts), [buildMasterFindings](39-Anatomy.GovLab-Patterns#file-patterns-core-formatters-report-formatter-ts), [buildMasterFindings](39-Anatomy.GovLab-Patterns#file-patterns-core-formatters-report-formatter-ts)

buildMasterFindings:28
**relay** · `in 2` · `out 2`
calls: [section](39-Anatomy.GovLab-Patterns#file-patterns-core-formatters-report-formatter-ts), [section](39-Anatomy.GovLab-Patterns#file-patterns-core-formatters-report-formatter-ts)
called by: [writeHexMaster](39-Anatomy.GovLab-Patterns#file-patterns-core-persistence-report-persistence-ts), [checkHexMaster](39-Anatomy.GovLab-Patterns#file-patterns-core-validators-report-validator-ts)

buildFindings:23
**relay** · `in 1` · `out 1`
calls: [section](39-Anatomy.GovLab-Patterns#file-patterns-core-formatters-report-formatter-ts)
called by: [buildModule](39-Anatomy.GovLab-Patterns#file-patterns-core-coordinators-package-coordinator-ts)

buildAnalysis:44
**leaf** · `in 1` · `out 0`
calls: none
called by: [buildModule](39-Anatomy.GovLab-Patterns#file-patterns-core-coordinators-package-coordinator-ts)

byKind:15
**entry** · `in 0` · `out 1`
calls: [tally](39-Anatomy.GovLab-Patterns#file-patterns-core-counters-base-counter-ts)
called by: none

ROW_JOIN:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rows:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

byModuleName:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sorted:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

all:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

perModule:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ insight, graph, findingsCount, title }:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

summary:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

body:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 306 steps

### Syntax kinds

identifier 124

property_identifier 60

member_expression 43

string_fragment 36

call_expression 32

arguments 32

escape_sequence 19

required_parameter 19

### Once only

program 1

ternary_expression 1

generic_type 1

type_arguments 1

spread_element 1

object_pattern 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.5fcdd8ed65014d158c0eef7f752b80ae3952a8de9b70d40169a8d836ac33fcf5.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core)

## loaders

A **concern** on the **infrastructure** layer holding **5** files, **306** lines of code, **79** definitions and **43** call edges.

### Stats

Files 5

Lines of code 306

Blank lines 43

Bytes 13453

Definitions 79

Exported 30

Callable 36

Call edges 43

isolated flow 47

leaf flow 13

entry flow 12

relay flow 7

Findings no anomalies

the folder's walk 1402 steps

### Files

[finding.loader.ts](#file-patterns-core-loaders-finding-loader-ts)

- Subject: finding
- Concern: loader
- Layer: infrastructure
- 53 lines of code
- 9 definitions
- 11 call edges

[package.loader.ts](#file-patterns-core-loaders-package-loader-ts)

- Subject: package
- Concern: loader
- Layer: infrastructure
- 106 lines of code
- 27 definitions
- 13 call edges

[record.loader.ts](#file-patterns-core-loaders-record-loader-ts)

- Subject: record
- Concern: loader
- Layer: infrastructure
- 86 lines of code
- 23 definitions
- 12 call edges

[representation.loader.ts](#file-patterns-core-loaders-representation-loader-ts)

- Subject: representation
- Concern: loader
- Layer: infrastructure
- 19 lines of code
- 5 definitions
- 1 call edges

[source.loader.ts](#file-patterns-core-loaders-source-loader-ts)

- Subject: source
- Concern: loader
- Layer: infrastructure
- 42 lines of code
- 15 definitions
- 6 call edges

[root](#folder-patterns) [core](#folder-patterns-core) [loaders](#folder-patterns-core-loaders)

## finding.loader.ts

- Subject: finding
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 53

Blank lines 6

Bytes 2135

Definitions 9

Exported 5

Callable 6

Call edges 11

isolated flow 4

leaf flow 4

entry flow 1

Findings no anomalies

stringOf:8
**leaf** · `in 7` · `out 0`
calls: none
called by: [asCodeFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-loaders-finding-loader-ts), [asCodeFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-loaders-finding-loader-ts), [asCodeFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-loaders-finding-loader-ts), [asCodeFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-loaders-finding-loader-ts), [asCodeFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-loaders-finding-loader-ts), [asCodeFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-loaders-finding-loader-ts), [asCodeFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-loaders-finding-loader-ts)

numberOf:12
**leaf** · `in 2` · `out 0`
calls: none
called by: [asCodeFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-loaders-finding-loader-ts), [asCodeFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-loaders-finding-loader-ts)

stringsOf:16
**leaf** · `in 1` · `out 0`
calls: none
called by: [asCodeFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-loaders-finding-loader-ts)

findingsPathOf:40
**leaf** · `in 1` · `out 0`
calls: none
called by: [hexArtifactsExist](39-Anatomy.GovLab-Patterns#file-patterns-core-caches-report-cache-ts)

asCodeFinding:20
**entry** · `in 0` · `out 11`
calls: [numberOf](39-Anatomy.GovLab-Patterns#file-patterns-core-loaders-finding-loader-ts), [numberOf](39-Anatomy.GovLab-Patterns#file-patterns-core-loaders-finding-loader-ts), [stringOf](39-Anatomy.GovLab-Patterns#file-patterns-core-loaders-finding-loader-ts), [stringOf](39-Anatomy.GovLab-Patterns#file-patterns-core-loaders-finding-loader-ts), [stringOf](39-Anatomy.GovLab-Patterns#file-patterns-core-loaders-finding-loader-ts), [stringOf](39-Anatomy.GovLab-Patterns#file-patterns-core-loaders-finding-loader-ts), [stringOf](39-Anatomy.GovLab-Patterns#file-patterns-core-loaders-finding-loader-ts), [stringOf](39-Anatomy.GovLab-Patterns#file-patterns-core-loaders-finding-loader-ts), [stringOf](39-Anatomy.GovLab-Patterns#file-patterns-core-loaders-finding-loader-ts), [stringsOf](39-Anatomy.GovLab-Patterns#file-patterns-core-loaders-finding-loader-ts), [isRecord](39-Anatomy.GovLab-Patterns#file-patterns-core-predicates-record-predicate-ts)
called by: none

loadModuleFindings:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

path:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parsed:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

raw:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 182 steps

### Syntax kinds

identifier 83

string 24

string_fragment 23

call_expression 22

arguments 22

property_identifier 17

type_annotation 15

predefined_type 14

### Once only

program 1

number 1

arrow_function 1

type_predicate_annotation 1

type_predicate 1

union_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.c6373f77657225b18437aa98a9b8494bc6e5b818d014c45abc4fe14a1bbd35c6.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [loaders](#folder-patterns-core-loaders)

## package.loader.ts

- Subject: package
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 106

Blank lines 13

Bytes 4528

Definitions 27

Exported 9

Callable 12

Call edges 13

isolated flow 15

relay flow 5

entry flow 4

leaf flow 3

Findings no anomalies

walk:100
**relay** · `in 2` · `out 1`
calls: [pick](39-Anatomy.GovLab-Patterns#file-patterns-core-selectors-counter-selector-ts)
called by: [sourceFiles](39-Anatomy.GovLab-Patterns#file-patterns-core-loaders-package-loader-ts), [testFilesOf](39-Anatomy.GovLab-Patterns#file-patterns-core-loaders-package-loader-ts)

bucketFor:81
**relay** · `in 1` · `out 3`
calls: [isCodeFile](39-Anatomy.GovLab-Patterns#file-patterns-core-loaders-package-loader-ts), [isDescendable](39-Anatomy.GovLab-Patterns#file-patterns-core-loaders-package-loader-ts), [isTestFile](39-Anatomy.GovLab-Patterns#file-patterns-core-loaders-package-loader-ts)
called by: [scanDir](39-Anatomy.GovLab-Patterns#file-patterns-core-loaders-package-loader-ts)

isShapedManifest:16
**relay** · `in 1` · `out 2`
calls: [isRecord](39-Anatomy.GovLab-Patterns#file-patterns-core-predicates-record-predicate-ts), [isRecord](39-Anatomy.GovLab-Patterns#file-patterns-core-predicates-record-predicate-ts)
called by: [discoverModules](39-Anatomy.GovLab-Patterns#file-patterns-core-loaders-package-loader-ts)

readJsonSafe:25
**relay** · `in 1` · `out 1`
calls: [unreadableManifest](39-Anatomy.GovLab-Patterns#file-patterns-configuration-strings-report-strings-ts)
called by: [discoverModules](39-Anatomy.GovLab-Patterns#file-patterns-core-loaders-package-loader-ts)

sourceFiles:113
**relay** · `in 1` · `out 1`
calls: [walk](39-Anatomy.GovLab-Patterns#file-patterns-core-loaders-package-loader-ts)
called by: [entriesFor](39-Anatomy.GovLab-Patterns#file-patterns-core-loaders-source-loader-ts)

isCodeFile:68
**leaf** · `in 1` · `out 0`
calls: none
called by: [bucketFor](39-Anatomy.GovLab-Patterns#file-patterns-core-loaders-package-loader-ts)

isTestFile:73
**leaf** · `in 1` · `out 0`
calls: none
called by: [bucketFor](39-Anatomy.GovLab-Patterns#file-patterns-core-loaders-package-loader-ts)

isDescendable:77
**leaf** · `in 1` · `out 0`
calls: none
called by: [bucketFor](39-Anatomy.GovLab-Patterns#file-patterns-core-loaders-package-loader-ts)

discoverModules:37
**entry** · `in 0` · `out 2`
calls: [isShapedManifest](39-Anatomy.GovLab-Patterns#file-patterns-core-loaders-package-loader-ts), [readJsonSafe](39-Anatomy.GovLab-Patterns#file-patterns-core-loaders-package-loader-ts)
called by: none

buildPackageMap:59
**entry** · `in 0` · `out 1`
calls: [isRecord](39-Anatomy.GovLab-Patterns#file-patterns-core-predicates-record-predicate-ts)
called by: none

scanDir:91
**entry** · `in 0` · `out 1`
calls: [bucketFor](39-Anatomy.GovLab-Patterns#file-patterns-core-loaders-package-loader-ts)
called by: none

testFilesOf:117
**entry** · `in 0` · `out 1`
calls: [walk](39-Anatomy.GovLab-Patterns#file-patterns-core-loaders-package-loader-ts)
called by: none

MANIFEST:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PACKAGE:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TEST_PREFIX:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NON_CODE:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TEST_DIRS:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TEST_MARKERS:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

found:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parent:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parsed:62
**isolated** · `in 0` · `out 0`
calls: none
called by: none

language:69
**isolated** · `in 0` · `out 0`
calls: none
called by: none

full:94
**isolated** · `in 0` · `out 0`
calls: none
called by: none

out:101
**isolated** · `in 0` · `out 0`
calls: none
called by: none

stack:102
**isolated** · `in 0` · `out 0`
calls: none
called by: none

dir:103
**isolated** · `in 0` · `out 0`
calls: none
called by: none

scan:105
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 511 steps

### Syntax kinds

identifier 222

arguments 63

call_expression 60

property_identifier 47

type_annotation 45

member_expression 42

required_parameter 37

predefined_type 34

### Once only

program 1

try_statement 1

catch_clause 1

tuple_type 1

union_type 1

literal_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.731735b558963422a34038123137d9bcf063ff8184703f6089720ed179471a0c.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [loaders](#folder-patterns-core-loaders)

## record.loader.ts

- Subject: record
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 86

Blank lines 12

Bytes 3418

Definitions 23

Exported 5

Callable 10

Call edges 12

isolated flow 14

leaf flow 5

entry flow 3

relay flow 1

Findings no anomalies

parseJson:22
**leaf** · `in 3` · `out 0`
calls: none
called by: [loadFile](39-Anatomy.GovLab-Patterns#file-patterns-core-loaders-record-loader-ts), [streamJsonlFile](39-Anatomy.GovLab-Patterns#file-patterns-core-loaders-record-loader-ts), [wholeDocument](39-Anatomy.GovLab-Patterns#file-patterns-core-loaders-record-loader-ts)

extractRecords:26
**leaf** · `in 2` · `out 0`
calls: none
called by: [loadFile](39-Anatomy.GovLab-Patterns#file-patterns-core-loaders-record-loader-ts), [loadFile](39-Anatomy.GovLab-Patterns#file-patterns-core-loaders-record-loader-ts)

loadFile:55
**relay** · `in 1` · `out 7`
calls: [extractRecords](39-Anatomy.GovLab-Patterns#file-patterns-core-loaders-record-loader-ts), [extractRecords](39-Anatomy.GovLab-Patterns#file-patterns-core-loaders-record-loader-ts), [parseJson](39-Anatomy.GovLab-Patterns#file-patterns-core-loaders-record-loader-ts), [parseJsonl](39-Anatomy.GovLab-Patterns#file-patterns-core-loaders-record-loader-ts), [scanFloatFields](39-Anatomy.GovLab-Patterns#file-patterns-core-parsers-field-parser-ts), [scanFloatFields](39-Anatomy.GovLab-Patterns#file-patterns-core-parsers-field-parser-ts), [scanFloatFields](39-Anatomy.GovLab-Patterns#file-patterns-core-parsers-field-parser-ts)
called by: [loadRecords](39-Anatomy.GovLab-Patterns#file-patterns-core-loaders-record-loader-ts)

parseJsonl:37
**leaf** · `in 1` · `out 0`
calls: none
called by: [loadFile](39-Anatomy.GovLab-Patterns#file-patterns-core-loaders-record-loader-ts)

discoverSources:71
**leaf** · `in 1` · `out 0`
calls: none
called by: [loadRecords](39-Anatomy.GovLab-Patterns#file-patterns-core-loaders-record-loader-ts)

mergeSources:78
**leaf** · `in 1` · `out 0`
calls: none
called by: [loadRecords](39-Anatomy.GovLab-Patterns#file-patterns-core-loaders-record-loader-ts)

loadRecords:86
**entry** · `in 0` · `out 3`
calls: [discoverSources](39-Anatomy.GovLab-Patterns#file-patterns-core-loaders-record-loader-ts), [loadFile](39-Anatomy.GovLab-Patterns#file-patterns-core-loaders-record-loader-ts), [mergeSources](39-Anatomy.GovLab-Patterns#file-patterns-core-loaders-record-loader-ts)
called by: none

wholeDocument:44
**entry** · `in 0` · `out 1`
calls: [parseJson](39-Anatomy.GovLab-Patterns#file-patterns-core-loaders-record-loader-ts)
called by: none

streamJsonlFile:90
**entry** · `in 0` · `out 1`
calls: [parseJson](39-Anatomy.GovLab-Patterns#file-patterns-core-loaders-record-loader-ts)
called by: none

DEPTH_JSONL:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DEPTH_ARRAY:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DEPTH_OBJECT:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ARRAY_OPEN:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LINE_BREAK:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SOURCE_SUFFIXES:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

JsonDocument:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

found:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

text:56
**isolated** · `in 0` · `out 0`
calls: none
called by: none

document:60
**isolated** · `in 0` · `out 0`
calls: none
called by: none

isSource:67
**isolated** · `in 0` · `out 0`
calls: none
called by: none

loaded:79
**isolated** · `in 0` · `out 0`
calls: none
called by: none

reader:91
**isolated** · `in 0` · `out 0`
calls: none
called by: none

trimmed:93
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 357 steps

### Syntax kinds

identifier 145

property_identifier 46

arguments 45

call_expression 43

member_expression 30

type_annotation 23

lexical_declaration 22

variable_declarator 22

### Once only

program 1

escape_sequence 1

interface_declaration 1

interface_body 1

undefined 1

try_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.ab0c4fd4a2c200a68aa6763416869147298be27f69ba808671b672d3f108c17d.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [loaders](#folder-patterns-core-loaders)

## representation.loader.ts

- Subject: representation
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 19

Blank lines 3

Bytes 980

Definitions 5

Exported 4

Callable 1

Call edges 1

isolated flow 4

entry flow 1

Findings no anomalies

loadPlugins:9
**entry** · `in 0` · `out 1`
calls: [definedRepresentations](39-Anatomy.GovLab-Patterns#file-patterns-core-registries-representation-registry-ts)
called by: none

PLUGIN_SUFFIXES:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

before:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

files:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BUILTIN_REPRESENTATIONS:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 97 steps

### Syntax kinds

identifier 38

arguments 18

call_expression 17

string 10

string_fragment 10

member_expression 10

property_identifier 10

required_parameter 7

### Once only

program 1

array 1

function_expression 1

new_expression 1

import 1

return_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.c473f8dcbfbddd462a776920dae195e655da1061eb0326e71871a09a19405f32.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [loaders](#folder-patterns-core-loaders)

## source.loader.ts

- Subject: source
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 42

Blank lines 9

Bytes 2392

Definitions 15

Exported 7

Callable 7

Call edges 6

isolated flow 10

entry flow 3

leaf flow 1

relay flow 1

Findings no anomalies

entryFor:35
**relay** · `in 1` · `out 1`
calls: [namedWalk](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-walk-converter-ts)
called by: [entriesFor](39-Anatomy.GovLab-Patterns#file-patterns-core-loaders-source-loader-ts)

parseFile:20
**leaf** · `in 1` · `out 0`
calls: none
called by: [entriesFor](39-Anatomy.GovLab-Patterns#file-patterns-core-loaders-source-loader-ts)

entriesFor:42
**entry** · `in 0` · `out 3`
calls: [sourceFiles](39-Anatomy.GovLab-Patterns#file-patterns-core-loaders-package-loader-ts), [entryFor](39-Anatomy.GovLab-Patterns#file-patterns-core-loaders-source-loader-ts), [parseFile](39-Anatomy.GovLab-Patterns#file-patterns-core-loaders-source-loader-ts)
called by: none

isMeaningful:30
**entry** · `in 0` · `out 1`
calls: [stateOf](39-Anatomy.GovLab-Patterns#file-patterns-core-classifiers-syntax-classifier-ts)
called by: none

testUsesOf:48
**entry** · `in 0` · `out 1`
calls: [identifierNames](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-syntax-analyzer-ts)
called by: none

PATH_SEP:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

queue:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

readSourceOrEmpty:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

run:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

settleParses:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ nodeType }:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rel:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

records:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

symbols:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parsed:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 255 steps

### Syntax kinds

identifier 104

arguments 28

call_expression 27

property_identifier 25

member_expression 20

type_annotation 19

string 15

lexical_declaration 15

### Once only

program 1

object_type 1

property_signature 1

assignment_expression 1

array 1

object_pattern 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.1671ab09ce17a81a4ead081501ad166e6ac71904e3f7d4682846d01742c0d7ec.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core)

## models

A **concern** on the **domain** layer holding **1** file, **11** lines of code, **4** definitions and **1** call edge.

### Stats

Files 1

Lines of code 11

Blank lines 3

Bytes 346

Definitions 4

Exported 4

Callable 2

Call edges 1

isolated flow 3

entry flow 1

Findings no anomalies

the folder's walk 27 steps

### Files

[graph.model.ts](#file-patterns-core-models-graph-model-ts)

- Subject: graph
- Concern: model
- Layer: domain
- 11 lines of code
- 4 definitions
- 1 call edges

[root](#folder-patterns) [core](#folder-patterns-core) [models](#folder-patterns-core-models)

## graph.model.ts

- Subject: graph
- Concern: model
- Layer: domain

### Stats

Files 1

Lines of code 11

Blank lines 3

Bytes 346

Definitions 4

Exported 4

Callable 2

Call edges 1

isolated flow 3

entry flow 1

Findings no anomalies

validate:11
**entry** · `in 0` · `out 1`
calls: [validateGraph](39-Anatomy.GovLab-Patterns#file-patterns-core-validators-graph-validator-ts)
called by: none

AnalysisGraph:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

nodes:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

constructor:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 27 steps

### Syntax kinds

identifier 5

property_identifier 5

type_identifier 3

accessibility_modifier 3

type_annotation 3

import_statement 2

import_clause 2

named_imports 2

### Once only

program 1

export_statement 1

class_declaration 1

class_body 1

public_field_definition 1

required_parameter 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.84241c75bb80537ef7fe350001f08fdd91558fa3ff9d7df37ebadb8b4a600ed2.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core)

## normalizers

A **concern** on the **processing** layer holding **1** file, **8** lines of code, **4** definitions and **0** call edges.

### Stats

Files 1

Lines of code 8

Blank lines 2

Bytes 325

Definitions 4

Exported 3

Callable 2

Call edges 0

isolated flow 2

leaf flow 2

Findings no anomalies

the folder's walk 40 steps

### Files

[math.normalizer.ts](#file-patterns-core-normalizers-math-normalizer-ts)

- Subject: math
- Concern: normalizer
- Layer: processing
- 8 lines of code
- 4 definitions
- 0 call edges

[root](#folder-patterns) [core](#folder-patterns-core) [normalizers](#folder-patterns-core-normalizers)

## math.normalizer.ts

- Subject: math
- Concern: normalizer
- Layer: processing

### Stats

Files 1

Lines of code 8

Blank lines 2

Bytes 325

Definitions 4

Exported 3

Callable 2

Call edges 0

isolated flow 2

leaf flow 2

Findings no anomalies

fixedTo:8
**leaf** · `in 19` · `out 0`
calls: none
called by: [compositionFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-graph-converter-ts), [compositionFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-graph-converter-ts), [orderedFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-graph-converter-ts), [orderedFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-graph-converter-ts), [pairRows](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-graph-converter-ts), [structureFindings](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-graph-converter-ts), [structureFindings](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-graph-converter-ts), [runsFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-sequence-converter-ts), [transitionsFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-sequence-converter-ts), [transitionsFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-sequence-converter-ts), [anomalyRows](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-vector-converter-ts), [anomalyRows](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-vector-converter-ts), [anomalyRows](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-vector-converter-ts), [autocorrelationFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-vector-converter-ts), [autocorrelationFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-vector-converter-ts), [distributionFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-vector-converter-ts), [distributionFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-vector-converter-ts), [distributionFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-vector-converter-ts), [distributionFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-vector-converter-ts)

roundTo:3
**leaf** · `in 1` · `out 0`
calls: none
called by: [round](39-Anatomy.GovLab-Patterns#file-patterns-core-renderers-walk-renderer-ts)

DECIMAL_BASE:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

scale:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 40 steps

### Syntax kinds

identifier 19

type_annotation 6

predefined_type 6

lexical_declaration 4

variable_declarator 4

required_parameter 4

binary_expression 3

call_expression 3

### Once only

program 1

number 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.d9697b2cd1a159978416f94c669bb3413612b4c6545154785ac0e5daa0460d5d.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core)

## parsers

A **concern** on the **processing** layer holding **6** files, **426** lines of code, **128** definitions and **35** call edges.

### Stats

Files 6

Lines of code 426

Blank lines 47

Bytes 17371

Definitions 128

Exported 24

Callable 36

Call edges 35

isolated flow 99

leaf flow 10

relay flow 10

entry flow 9

Findings no anomalies

the folder's walk 1752 steps

### Files

[code.parser.ts](#file-patterns-core-parsers-code-parser-ts)

- Subject: code
- Concern: parser
- Layer: processing
- 57 lines of code
- 10 definitions
- 6 call edges

[definition.parser.ts](#file-patterns-core-parsers-definition-parser-ts)

- Subject: definition
- Concern: parser
- Layer: processing
- 123 lines of code
- 43 definitions
- 12 call edges

[dependency.parser.ts](#file-patterns-core-parsers-dependency-parser-ts)

- Subject: dependency
- Concern: parser
- Layer: processing
- 28 lines of code
- 16 definitions
- 2 call edges

[field.parser.ts](#file-patterns-core-parsers-field-parser-ts)

- Subject: field
- Concern: parser
- Layer: processing
- 116 lines of code
- 31 definitions
- 6 call edges

[schema.parser.ts](#file-patterns-core-parsers-schema-parser-ts)

- Subject: schema
- Concern: parser
- Layer: processing
- 35 lines of code
- 7 definitions
- 5 call edges

[syntax.parser.ts](#file-patterns-core-parsers-syntax-parser-ts)

- Subject: syntax
- Concern: parser
- Layer: processing
- 67 lines of code
- 21 definitions
- 4 call edges

[root](#folder-patterns) [core](#folder-patterns-core) [parsers](#folder-patterns-core-parsers)

## code.parser.ts

- Subject: code
- Concern: parser
- Layer: processing

### Stats

Files 1

Lines of code 57

Blank lines 6

Bytes 2196

Definitions 10

Exported 6

Callable 5

Call edges 6

isolated flow 6

entry flow 4

Findings no anomalies

ingestFile:52
**entry** · `in 0` · `out 3`
calls: [codeSymbols](39-Anatomy.GovLab-Patterns#file-patterns-core-parsers-definition-parser-ts), [codeImports](39-Anatomy.GovLab-Patterns#file-patterns-core-parsers-dependency-parser-ts), [codeRecords](39-Anatomy.GovLab-Patterns#file-patterns-core-parsers-syntax-parser-ts)
called by: none

ingestCode:25
**entry** · `in 0` · `out 1`
calls: [codeRecords](39-Anatomy.GovLab-Patterns#file-patterns-core-parsers-syntax-parser-ts)
called by: none

ingestSymbols:34
**entry** · `in 0` · `out 1`
calls: [codeSymbols](39-Anatomy.GovLab-Patterns#file-patterns-core-parsers-definition-parser-ts)
called by: none

ingestImports:43
**entry** · `in 0` · `out 1`
calls: [codeImports](39-Anatomy.GovLab-Patterns#file-patterns-core-parsers-dependency-parser-ts)
called by: none

ParsedSource:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parsedSource:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

language:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

root:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parsed:57
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ language, root }:61
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 198 steps

### Syntax kinds

identifier 85

type_annotation 22

type_identifier 17

required_parameter 15

predefined_type 13

property_identifier 12

lexical_declaration 12

variable_declarator 12

### Once only

program 1

interface_declaration 1

interface_body 1

union_type 1

literal_type 1

object_pattern 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.a16322da761a4f4248c6a69bd4c2dcfebbf6e4dcc47eed96b7e7a03394f951fa.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [parsers](#folder-patterns-core-parsers)

## definition.parser.ts

- Subject: definition
- Concern: parser
- Layer: processing

### Stats

Files 1

Lines of code 123

Blank lines 13

Bytes 5263

Definitions 43

Exported 2

Callable 10

Call edges 12

isolated flow 34

relay flow 4

leaf flow 3

entry flow 2

Findings no anomalies

codeSymbols:131
**relay** · `in 2` · `out 2`
calls: [collectAliases](39-Anatomy.GovLab-Patterns#file-patterns-core-parsers-definition-parser-ts), [symbolWalk](39-Anatomy.GovLab-Patterns#file-patterns-core-parsers-definition-parser-ts)
called by: [ingestFile](39-Anatomy.GovLab-Patterns#file-patterns-core-parsers-code-parser-ts), [ingestSymbols](39-Anatomy.GovLab-Patterns#file-patterns-core-parsers-code-parser-ts)

descendName:42
**relay** · `in 1` · `out 2`
calls: [childNodes](39-Anatomy.GovLab-Patterns#file-patterns-core-selectors-syntax-selector-ts), [fieldText](39-Anatomy.GovLab-Patterns#file-patterns-core-selectors-syntax-selector-ts)
called by: [nameOf](39-Anatomy.GovLab-Patterns#file-patterns-core-parsers-definition-parser-ts)

collectAliases:64
**relay** · `in 1` · `out 1`
calls: [childNodes](39-Anatomy.GovLab-Patterns#file-patterns-core-selectors-syntax-selector-ts)
called by: [codeSymbols](39-Anatomy.GovLab-Patterns#file-patterns-core-parsers-definition-parser-ts)

symbolWalk:109
**relay** · `in 1` · `out 1`
calls: [childNodes](39-Anatomy.GovLab-Patterns#file-patterns-core-selectors-syntax-selector-ts)
called by: [codeSymbols](39-Anatomy.GovLab-Patterns#file-patterns-core-parsers-definition-parser-ts)

lastSegment:50
**leaf** · `in 1` · `out 0`
calls: none
called by: [nameOf](39-Anatomy.GovLab-Patterns#file-patterns-core-parsers-definition-parser-ts)

isMemberCall:79
**leaf** · `in 1` · `out 0`
calls: none
called by: [symbolAt](39-Anatomy.GovLab-Patterns#file-patterns-core-parsers-definition-parser-ts)

isCallableDef:84
**leaf** · `in 1` · `out 0`
calls: none
called by: [symbolAt](39-Anatomy.GovLab-Patterns#file-patterns-core-parsers-definition-parser-ts)

symbolAt:92
**entry** · `in 0` · `out 4`
calls: [bodyHash](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-code-converter-ts), [isCallableDef](39-Anatomy.GovLab-Patterns#file-patterns-core-parsers-definition-parser-ts), [isMemberCall](39-Anatomy.GovLab-Patterns#file-patterns-core-parsers-definition-parser-ts), [lineOf](39-Anatomy.GovLab-Patterns#file-patterns-core-selectors-syntax-selector-ts)
called by: none

nameOf:55
**entry** · `in 0` · `out 2`
calls: [descendName](39-Anatomy.GovLab-Patterns#file-patterns-core-parsers-definition-parser-ts), [lastSegment](39-Anatomy.GovLab-Patterns#file-patterns-core-parsers-definition-parser-ts)
called by: none

NAME_FIELD:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ALIAS_FIELD:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CALL_FUNCTION_FIELD:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

VALUE_FIELD:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

IMPORT_SPECIFIER:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EXPORT_TOKEN:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EXPORT_SPECIFIER:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SEGMENT:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NAME_FIELD_BY_ROLE:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MEMBER_CALL_TYPES:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FUNCTION_KIND_TOKENS:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FUNCTION_VALUE_TYPES:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SymbolSite:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

dot:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

field:56
**isolated** · `in 0` · `out 0`
calls: none
called by: none

direct:60
**isolated** · `in 0` · `out 0`
calls: none
called by: none

aliases:65
**isolated** · `in 0` · `out 0`
calls: none
called by: none

imported:66
**isolated** · `in 0` · `out 0`
calls: none
called by: none

local:67
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fn:80
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lower:85
**isolated** · `in 0` · `out 0`
calls: none
called by: none

hasFunctionValue:86
**isolated** · `in 0` · `out 0`
calls: none
called by: none

role:114
**isolated** · `in 0` · `out 0`
calls: none
called by: none

found:115
**isolated** · `in 0` · `out 0`
calls: none
called by: none

name:116
**isolated** · `in 0` · `out 0`
calls: none
called by: none

here:117
**isolated** · `in 0` · `out 0`
calls: none
called by: none

childEnclosing:118
**isolated** · `in 0` · `out 0`
calls: none
called by: none

exportNamesAt:122
**isolated** · `in 0` · `out 0`
calls: none
called by: none

active:123
**isolated** · `in 0` · `out 0`
calls: none
called by: none

isDefinition:124
**isolated** · `in 0` · `out 0`
calls: none
called by: none

defName:125
**isolated** · `in 0` · `out 0`
calls: none
called by: none

specName:126
**isolated** · `in 0` · `out 0`
calls: none
called by: none

nested:127
**isolated** · `in 0` · `out 0`
calls: none
called by: none

exported:132
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 558 steps

### Syntax kinds

identifier 252

property_identifier 62

arguments 54

call_expression 49

member_expression 47

lexical_declaration 43

variable_declarator 43

binary_expression 37

### Once only

program 1

readonly_type 1

interface_declaration 1

interface_body 1

unary_expression 1

array_pattern 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.698207b4ce46e142ae10a09bcf33f8116c70ef31d21cccd490700c5545ef7bae.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [parsers](#folder-patterns-core-parsers)

## dependency.parser.ts

- Subject: dependency
- Concern: parser
- Layer: processing

### Stats

Files 1

Lines of code 28

Blank lines 5

Bytes 1472

Definitions 16

Exported 3

Callable 4

Call edges 2

isolated flow 14

entry flow 1

relay flow 1

Findings no anomalies

codeImports:29
**relay** · `in 2` · `out 1`
calls: [childNodes](39-Anatomy.GovLab-Patterns#file-patterns-core-selectors-syntax-selector-ts)
called by: [ingestFile](39-Anatomy.GovLab-Patterns#file-patterns-core-parsers-code-parser-ts), [ingestImports](39-Anatomy.GovLab-Patterns#file-patterns-core-parsers-code-parser-ts)

specifierNames:17
**entry** · `in 0` · `out 1`
calls: [childNodes](39-Anatomy.GovLab-Patterns#file-patterns-core-selectors-syntax-selector-ts)
called by: none

IMPORT_STATEMENT:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

IMPORT_SPECIFIER:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SOURCE_FIELD:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NAME_FIELD:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MIN_QUOTED:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

QUOTES:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

stripQuotes:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

quoted:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

name:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

bindingOf:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

source:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

importedNames:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

binding:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

here:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 159 steps

### Syntax kinds

identifier 69

lexical_declaration 17

variable_declarator 17

call_expression 13

arguments 13

member_expression 12

property_identifier 12

string 10

### Once only

program 1

readonly_type 1

arrow_function 1

unary_expression 1

union_type 1

literal_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.0ed7911dc60809bc53fd6bc510e30f43d344b7788df2b006d1ebcb7f6c952ce6.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [parsers](#folder-patterns-core-parsers)

## field.parser.ts

- Subject: field
- Concern: parser
- Layer: processing

### Stats

Files 1

Lines of code 116

Blank lines 12

Bytes 4189

Definitions 31

Exported 5

Callable 9

Call edges 6

isolated flow 23

leaf flow 4

relay flow 3

entry flow 1

Findings no anomalies

scanFloatFields:120
**relay** · `in 3` · `out 1`
calls: [stepScan](39-Anatomy.GovLab-Patterns#file-patterns-core-parsers-field-parser-ts)
called by: [loadFile](39-Anatomy.GovLab-Patterns#file-patterns-core-loaders-record-loader-ts), [loadFile](39-Anatomy.GovLab-Patterns#file-patterns-core-loaders-record-loader-ts), [loadFile](39-Anatomy.GovLab-Patterns#file-patterns-core-loaders-record-loader-ts)

stepScan:109
**relay** · `in 1` · `out 3`
calls: [handleNumber](39-Anatomy.GovLab-Patterns#file-patterns-core-parsers-field-parser-ts), [handleString](39-Anatomy.GovLab-Patterns#file-patterns-core-parsers-field-parser-ts), [stepStructural](39-Anatomy.GovLab-Patterns#file-patterns-core-parsers-field-parser-ts)
called by: [scanFloatFields](39-Anatomy.GovLab-Patterns#file-patterns-core-parsers-field-parser-ts)

handleNumber:64
**relay** · `in 1` · `out 1`
calls: [numberTokenIsFloat](39-Anatomy.GovLab-Patterns#file-patterns-core-parsers-field-parser-ts)
called by: [stepScan](39-Anatomy.GovLab-Patterns#file-patterns-core-parsers-field-parser-ts)

numberTokenIsFloat:31
**leaf** · `in 1` · `out 0`
calls: none
called by: [handleNumber](39-Anatomy.GovLab-Patterns#file-patterns-core-parsers-field-parser-ts)

appendChar:40
**leaf** · `in 1` · `out 0`
calls: none
called by: [readString](39-Anatomy.GovLab-Patterns#file-patterns-core-parsers-field-parser-ts)

handleString:75
**leaf** · `in 1` · `out 0`
calls: none
called by: [stepScan](39-Anatomy.GovLab-Patterns#file-patterns-core-parsers-field-parser-ts)

stepStructural:86
**leaf** · `in 1` · `out 0`
calls: none
called by: [stepScan](39-Anatomy.GovLab-Patterns#file-patterns-core-parsers-field-parser-ts)

readString:47
**entry** · `in 0` · `out 1`
calls: [appendChar](39-Anatomy.GovLab-Patterns#file-patterns-core-parsers-field-parser-ts)
called by: none

FLOAT_MARKERS:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DIGITS:2
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NUMBER_START:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NUMBER_BODY:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WHITESPACE:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

STRUCTURE_OPEN:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

STRUCTURE_CLOSE:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

KEY_SEPARATOR:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ITEM_SEPARATOR:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

QUOTE:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ESCAPE:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ESCAPE_SKIP:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

StringSpan:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LineState:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ScanContext:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

value:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

readNumber:56
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ state, floats, recordDepth }:65
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ value, next }:76
**isolated** · `in 0` · `out 0`
calls: none
called by: none

symbol:110
**isolated** · `in 0` · `out 0`
calls: none
called by: none

floats:121
**isolated** · `in 0` · `out 0`
calls: none
called by: none

context:122
**isolated** · `in 0` · `out 0`
calls: none
called by: none

index:123
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 427 steps

### Syntax kinds

identifier 180

property_identifier 51

type_annotation 47

predefined_type 39

string 36

lexical_declaration 31

variable_declarator 31

member_expression 31

### Once only

program 1

readonly_type 1

array_type 1

union_type 1

literal_type 1

for_in_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.7483fd343801e4079db4d629ca5725f5e5b21728bb8fb3bba8a3d5dfd39e33f8.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [parsers](#folder-patterns-core-parsers)

## schema.parser.ts

- Subject: schema
- Concern: parser
- Layer: processing

### Stats

Files 1

Lines of code 35

Blank lines 5

Bytes 1661

Definitions 7

Exported 1

Callable 4

Call edges 5

isolated flow 4

leaf flow 2

entry flow 1

Findings no anomalies

isKind:9
**leaf** · `in 1` · `out 0`
calls: none
called by: [fieldFromDict](39-Anatomy.GovLab-Patterns#file-patterns-core-parsers-schema-parser-ts)

isPrimitive:13
**leaf** · `in 1` · `out 0`
calls: none
called by: [fieldFromDict](39-Anatomy.GovLab-Patterns#file-patterns-core-parsers-schema-parser-ts)

fieldFromDict:17
**entry** · `in 0` · `out 5`
calls: [invalidSchemaField](39-Anatomy.GovLab-Patterns#file-patterns-configuration-strings-schema-strings-ts), [invalidSchemaField](39-Anatomy.GovLab-Patterns#file-patterns-configuration-strings-schema-strings-ts), [isKind](39-Anatomy.GovLab-Patterns#file-patterns-core-parsers-schema-parser-ts), [isPrimitive](39-Anatomy.GovLab-Patterns#file-patterns-core-parsers-schema-parser-ts), [isRecord](39-Anatomy.GovLab-Patterns#file-patterns-core-predicates-record-predicate-ts)
called by: none

KIND_NAMES:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PRIMITIVE_NAMES:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ name, kind, primitive, fixedLength, elementNumeric, nullable }:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

schemaFromDict:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 136 steps

### Syntax kinds

identifier 58

string 16

string_fragment 16

arguments 16

call_expression 11

property_identifier 10

binary_expression 9

type_annotation 8

### Once only

program 1

object_pattern 1

object 1

export_statement 1

array_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.c5e0145e6a1993009bcc33132f6ee039f96a9a72c8d61deefd8d11bc2a63ca1c.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [parsers](#folder-patterns-core-parsers)

## syntax.parser.ts

- Subject: syntax
- Concern: parser
- Layer: processing

### Stats

Files 1

Lines of code 67

Blank lines 6

Bytes 2590

Definitions 21

Exported 7

Callable 4

Call edges 4

isolated flow 18

relay flow 2

leaf flow 1

Findings no anomalies

codeRecords:54
**relay** · `in 2` · `out 2`
calls: [recordFor](39-Anatomy.GovLab-Patterns#file-patterns-core-parsers-syntax-parser-ts), [childNodes](39-Anatomy.GovLab-Patterns#file-patterns-core-selectors-syntax-selector-ts)
called by: [ingestCode](39-Anatomy.GovLab-Patterns#file-patterns-core-parsers-code-parser-ts), [ingestFile](39-Anatomy.GovLab-Patterns#file-patterns-core-parsers-code-parser-ts)

recordFor:29
**relay** · `in 1` · `out 2`
calls: [snippetOf](39-Anatomy.GovLab-Patterns#file-patterns-core-parsers-syntax-parser-ts), [lineOf](39-Anatomy.GovLab-Patterns#file-patterns-core-selectors-syntax-selector-ts)
called by: [codeRecords](39-Anatomy.GovLab-Patterns#file-patterns-core-parsers-syntax-parser-ts)

snippetOf:21
**leaf** · `in 1` · `out 0`
calls: none
called by: [recordFor](39-Anatomy.GovLab-Patterns#file-patterns-core-parsers-syntax-parser-ts)

SNIPPET_MAX:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HIGH_SURROGATE_MIN:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HIGH_SURROGATE_MAX:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LINE_BREAK:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WalkContext:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WalkFrame:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

raw:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

firstLine:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

clipped:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lastCode:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

childTypes:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

contextBelow:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

out:55
**isolated** · `in 0` · `out 0`
calls: none
called by: none

stack:56
**isolated** · `in 0` · `out 0`
calls: none
called by: none

frame:57
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ context, node }:59
**isolated** · `in 0` · `out 0`
calls: none
called by: none

role:60
**isolated** · `in 0` · `out 0`
calls: none
called by: none

below:64
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 274 steps

### Syntax kinds

identifier 104

property_identifier 53

member_expression 32

type_annotation 20

call_expression 20

arguments 20

lexical_declaration 19

variable_declarator 19

### Once only

program 1

escape_sequence 1

subscript_expression 1

unary_expression 1

export_statement 1

while_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.584f87aa2478e4cd81df7d287213a6e71109691f440f46e606df75fe863ae8b7.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core)

## persistence

A **concern** on the **infrastructure** layer holding **1** file, **69** lines of code, **14** definitions and **5** call edges.

### Stats

Files 1

Lines of code 69

Blank lines 7

Bytes 3179

Definitions 14

Exported 12

Callable 6

Call edges 5

isolated flow 9

relay flow 4

leaf flow 1

Findings no anomalies

the folder's walk 336 steps

### Files

[report.persistence.ts](#file-patterns-core-persistence-report-persistence-ts)

- Subject: report
- Concern: persistence
- Layer: infrastructure
- 69 lines of code
- 14 definitions
- 5 call edges

[root](#folder-patterns) [core](#folder-patterns-core) [persistence](#folder-patterns-core-persistence)

## report.persistence.ts

- Subject: report
- Concern: persistence
- Layer: infrastructure

### Stats

Files 1

Lines of code 69

Blank lines 7

Bytes 3179

Definitions 14

Exported 12

Callable 6

Call edges 5

isolated flow 9

relay flow 4

leaf flow 1

Findings no anomalies

writeHexMaster:69
**relay** · `in 2` · `out 2`
calls: [masterWritten](39-Anatomy.GovLab-Patterns#file-patterns-configuration-strings-report-strings-ts), [buildMasterFindings](39-Anatomy.GovLab-Patterns#file-patterns-core-formatters-report-formatter-ts)
called by: [writeAll](39-Anatomy.GovLab-Patterns#file-patterns-runtime-entrypoints-report-entrypoint-ts), [writeMaster](39-Anatomy.GovLab-Patterns#file-patterns-runtime-entrypoints-report-entrypoint-ts)

persistArtifacts:22
**relay** · `in 2` · `out 1`
calls: [staleFiles](39-Anatomy.GovLab-Patterns#file-patterns-core-persistence-report-persistence-ts)
called by: [reattempt](39-Anatomy.GovLab-Patterns#file-patterns-core-coordinators-report-coordinator-ts), [writeModule](39-Anatomy.GovLab-Patterns#file-patterns-runtime-entrypoints-report-entrypoint-ts)

writeSvgCollection:40
**relay** · `in 2` · `out 1`
calls: [svgCollection](39-Anatomy.GovLab-Patterns#file-patterns-configuration-strings-report-strings-ts)
called by: [writeAll](39-Anatomy.GovLab-Patterns#file-patterns-runtime-entrypoints-report-entrypoint-ts), [writeSvgs](39-Anatomy.GovLab-Patterns#file-patterns-runtime-entrypoints-report-entrypoint-ts)

staleFiles:18
**relay** · `in 1` · `out 1`
calls: [isArtifact](39-Anatomy.GovLab-Patterns#file-patterns-core-persistence-report-persistence-ts)
called by: [persistArtifacts](39-Anatomy.GovLab-Patterns#file-patterns-core-persistence-report-persistence-ts)

isArtifact:14
**leaf** · `in 1` · `out 0`
calls: none
called by: [staleFiles](39-Anatomy.GovLab-Patterns#file-patterns-core-persistence-report-persistence-ts)

HEX_DIR:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

hexDir:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

slugOf:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

svgDir:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ran:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

written:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pruned:56
**isolated** · `in 0` · `out 0`
calls: none
called by: none

slug:57
**isolated** · `in 0` · `out 0`
calls: none
called by: none

found:70
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 336 steps

### Syntax kinds

identifier 160

arguments 50

call_expression 47

property_identifier 32

member_expression 29

required_parameter 19

import_specifier 18

type_annotation 18

### Once only

program 1

ternary_expression 1

spread_element 1

tuple_type 1

type_predicate_annotation 1

type_predicate 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.877f7db408355687c01184c484002ecde8315c88db580d69309fc5447b919d5e.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core)

## pipelines

A **concern** on the **processing** layer holding **2** files, **94** lines of code, **23** definitions and **14** call edges.

### Stats

Files 2

Lines of code 94

Blank lines 10

Bytes 4323

Definitions 23

Exported 14

Callable 8

Call edges 14

isolated flow 15

entry flow 4

relay flow 3

leaf flow 1

Findings no anomalies

the folder's walk 383 steps

### Files

[record.pipeline.ts](#file-patterns-core-pipelines-record-pipeline-ts)

- Subject: record
- Concern: pipeline
- Layer: processing
- 17 lines of code
- 5 definitions
- 4 call edges

[snapshot.pipeline.ts](#file-patterns-core-pipelines-snapshot-pipeline-ts)

- Subject: snapshot
- Concern: pipeline
- Layer: processing
- 77 lines of code
- 18 definitions
- 10 call edges

[root](#folder-patterns) [core](#folder-patterns-core) [pipelines](#folder-patterns-core-pipelines)

## record.pipeline.ts

- Subject: record
- Concern: pipeline
- Layer: processing

### Stats

Files 1

Lines of code 17

Blank lines 2

Bytes 1062

Definitions 5

Exported 5

Callable 2

Call edges 4

isolated flow 3

entry flow 1

relay flow 1

Findings no anomalies

analyze:9
**relay** · `in 1` · `out 2`
calls: [feed](39-Anatomy.GovLab-Patterns#file-patterns-core-coordinators-field-coordinator-ts), [graphOf](39-Anatomy.GovLab-Patterns#file-patterns-core-factories-graph-factory-ts)
called by: [report](39-Anatomy.GovLab-Patterns#file-patterns-core-pipelines-record-pipeline-ts)

report:17
**entry** · `in 0` · `out 2`
calls: [toReport](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-report-converter-ts), [analyze](39-Anatomy.GovLab-Patterns#file-patterns-core-pipelines-record-pipeline-ts)
called by: none

schema:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

analyzers:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ nodes, findings }:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 87 steps

### Syntax kinds

identifier 39

import_specifier 10

call_expression 8

arguments 8

import_statement 7

import_clause 7

named_imports 7

string 7

### Once only

program 1

binary_expression 1

expression_statement 1

object_pattern 1

pair 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.0c00ed15f6fc4fe6de96474a87a17c14d878094594e0919ee85f096ef2969276.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [pipelines](#folder-patterns-core-pipelines)

## snapshot.pipeline.ts

- Subject: snapshot
- Concern: pipeline
- Layer: processing

### Stats

Files 1

Lines of code 77

Blank lines 8

Bytes 3261

Definitions 18

Exported 9

Callable 6

Call edges 10

isolated flow 12

entry flow 3

relay flow 2

leaf flow 1

Findings no anomalies

snapshotOf:26
**relay** · `in 2` · `out 2`
calls: [toReport](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-report-converter-ts), [graphOf](39-Anatomy.GovLab-Patterns#file-patterns-core-factories-graph-factory-ts)
called by: [stepWindow](39-Anatomy.GovLab-Patterns#file-patterns-core-pipelines-snapshot-pipeline-ts), [windowedReports](39-Anatomy.GovLab-Patterns#file-patterns-core-pipelines-snapshot-pipeline-ts)

emitWindow:58
**leaf** · `in 2` · `out 0`
calls: none
called by: [streamReports](39-Anatomy.GovLab-Patterns#file-patterns-core-pipelines-snapshot-pipeline-ts), [streamReports](39-Anatomy.GovLab-Patterns#file-patterns-core-pipelines-snapshot-pipeline-ts)

windowedReports:42
**relay** · `in 1` · `out 2`
calls: [feed](39-Anatomy.GovLab-Patterns#file-patterns-core-coordinators-field-coordinator-ts), [snapshotOf](39-Anatomy.GovLab-Patterns#file-patterns-core-pipelines-snapshot-pipeline-ts)
called by: [streamWindows](39-Anatomy.GovLab-Patterns#file-patterns-runtime-entrypoints-pattern-entrypoint-ts)

contextOf:21
**entry** · `in 0` · `out 2`
calls: [buildAnalyzers](39-Anatomy.GovLab-Patterns#file-patterns-core-factories-field-factory-ts), [inferMapping](39-Anatomy.GovLab-Patterns#file-patterns-core-resolvers-representation-resolver-ts)
called by: none

stepWindow:31
**entry** · `in 0` · `out 2`
calls: [feed](39-Anatomy.GovLab-Patterns#file-patterns-core-coordinators-field-coordinator-ts), [snapshotOf](39-Anatomy.GovLab-Patterns#file-patterns-core-pipelines-snapshot-pipeline-ts)
called by: none

streamReports:68
**entry** · `in 0` · `out 2`
calls: [emitWindow](39-Anatomy.GovLab-Patterns#file-patterns-core-pipelines-snapshot-pipeline-ts), [emitWindow](39-Anatomy.GovLab-Patterns#file-patterns-core-pipelines-snapshot-pipeline-ts)
called by: none

StreamContext:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

StreamState:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

schema:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ nodes, findings }:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

context:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

size:48
**isolated** · `in 0` · `out 0`
calls: none
called by: none

processed:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

start:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

chunk:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

step:63
**isolated** · `in 0` · `out 0`
calls: none
called by: none

window:73
**isolated** · `in 0` · `out 0`
calls: none
called by: none

state:74
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 296 steps

### Syntax kinds

identifier 124

property_identifier 36

type_annotation 30

type_identifier 28

member_expression 19

lexical_declaration 18

variable_declarator 18

call_expression 17

### Once only

program 1

literal_type 1

object_pattern 1

object_type 1

ternary_expression 1

for_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.6c8dc0b9b6a01ed6982ba278bcdac175c3c146839c5b22b2937a424266cb8af2.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core)

## plugins

A **concern** on the **infrastructure** layer holding **6** files, **66** lines of code, **6** definitions and **12** call edges.

### Stats

Files 6

Lines of code 66

Blank lines 6

Bytes 3307

Definitions 6

Exported 0

Callable 6

Call edges 12

entry flow 6

Findings no anomalies

the folder's walk 180 steps

### Files

[representation.distribution.plugin.ts](#file-patterns-core-plugins-representation-distribution-plugin-ts)

- Subject: representation
- Concern: plugin
- Variant: distribution
- Layer: infrastructure
- 11 lines of code
- 1 definitions
- 2 call edges

[representation.graph.plugin.ts](#file-patterns-core-plugins-representation-graph-plugin-ts)

- Subject: representation
- Concern: plugin
- Variant: graph
- Layer: infrastructure
- 11 lines of code
- 1 definitions
- 2 call edges

[representation.grid.plugin.ts](#file-patterns-core-plugins-representation-grid-plugin-ts)

- Subject: representation
- Concern: plugin
- Variant: grid
- Layer: infrastructure
- 11 lines of code
- 1 definitions
- 2 call edges

[representation.sequence.plugin.ts](#file-patterns-core-plugins-representation-sequence-plugin-ts)

- Subject: representation
- Concern: plugin
- Variant: sequence
- Layer: infrastructure
- 11 lines of code
- 1 definitions
- 2 call edges

[representation.tree.plugin.ts](#file-patterns-core-plugins-representation-tree-plugin-ts)

- Subject: representation
- Concern: plugin
- Variant: tree
- Layer: infrastructure
- 11 lines of code
- 1 definitions
- 2 call edges

[representation.vector.plugin.ts](#file-patterns-core-plugins-representation-vector-plugin-ts)

- Subject: representation
- Concern: plugin
- Variant: vector
- Layer: infrastructure
- 11 lines of code
- 1 definitions
- 2 call edges

[root](#folder-patterns) [core](#folder-patterns-core) [plugins](#folder-patterns-core-plugins)

## representation.distribution.plugin.ts

- Subject: representation
- Concern: plugin
- Variant: distribution
- Layer: infrastructure

### Stats

Files 1

Lines of code 11

Blank lines 1

Bytes 592

Definitions 1

Exported 0

Callable 1

Call edges 2

entry flow 1

Findings no anomalies

create:8
**entry** · `in 0` · `out 2`
calls: [distributionFindings](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-distribution-converter-ts), [runtimeOf](39-Anatomy.GovLab-Patterns#file-patterns-core-factories-representation-factory-ts)
called by: none

the file's walk 30 steps

### Syntax kinds

identifier 13

string 8

string_fragment 8

import_statement 4

import_clause 4

named_imports 4

import_specifier 4

arguments 4

### Once only

program 1

expression_statement 1

object 1

array 1

method_definition 1

statement_block 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.cf4a51268f135d52822ffd24e5d6309b4c766350c2702f8b255e8e14bb25e4a1.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [plugins](#folder-patterns-core-plugins)

## representation.graph.plugin.ts

- Subject: representation
- Concern: plugin
- Variant: graph
- Layer: infrastructure

### Stats

Files 1

Lines of code 11

Blank lines 1

Bytes 540

Definitions 1

Exported 0

Callable 1

Call edges 2

entry flow 1

Findings no anomalies

create:8
**entry** · `in 0` · `out 2`
calls: [graphFindings](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-graph-converter-ts), [runtimeOf](39-Anatomy.GovLab-Patterns#file-patterns-core-factories-representation-factory-ts)
called by: none

the file's walk 30 steps

### Syntax kinds

identifier 13

string 8

string_fragment 8

import_statement 4

import_clause 4

named_imports 4

import_specifier 4

arguments 4

### Once only

program 1

expression_statement 1

object 1

array 1

method_definition 1

statement_block 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.622230b1119ad92421f9351bdbbd881044a21377ef9cec198ddd8149174de798.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [plugins](#folder-patterns-core-plugins)

## representation.grid.plugin.ts

- Subject: representation
- Concern: plugin
- Variant: grid
- Layer: infrastructure

### Stats

Files 1

Lines of code 11

Blank lines 1

Bytes 525

Definitions 1

Exported 0

Callable 1

Call edges 2

entry flow 1

Findings no anomalies

create:8
**entry** · `in 0` · `out 2`
calls: [gridFindings](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-grid-converter-ts), [runtimeOf](39-Anatomy.GovLab-Patterns#file-patterns-core-factories-representation-factory-ts)
called by: none

the file's walk 30 steps

### Syntax kinds

identifier 13

string 8

string_fragment 8

import_statement 4

import_clause 4

named_imports 4

import_specifier 4

arguments 4

### Once only

program 1

expression_statement 1

object 1

array 1

method_definition 1

statement_block 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.1d107c60f3de6bed0494aafd3c06336272c282ccf464e7f675fa09be41bffa89.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [plugins](#folder-patterns-core-plugins)

## representation.sequence.plugin.ts

- Subject: representation
- Concern: plugin
- Variant: sequence
- Layer: infrastructure

### Stats

Files 1

Lines of code 11

Blank lines 1

Bytes 571

Definitions 1

Exported 0

Callable 1

Call edges 2

entry flow 1

Findings no anomalies

create:8
**entry** · `in 0` · `out 2`
calls: [sequenceFindings](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-sequence-converter-ts), [runtimeOf](39-Anatomy.GovLab-Patterns#file-patterns-core-factories-representation-factory-ts)
called by: none

the file's walk 30 steps

### Syntax kinds

identifier 13

string 9

string_fragment 9

import_statement 4

import_clause 4

named_imports 4

import_specifier 4

arguments 4

### Once only

program 1

expression_statement 1

object 1

array 1

method_definition 1

statement_block 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.fae25cc95d875e941dff2176c40824f1e68e47cc741248ac197c59f0acb55ea3.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [plugins](#folder-patterns-core-plugins)

## representation.tree.plugin.ts

- Subject: representation
- Concern: plugin
- Variant: tree
- Layer: infrastructure

### Stats

Files 1

Lines of code 11

Blank lines 1

Bytes 533

Definitions 1

Exported 0

Callable 1

Call edges 2

entry flow 1

Findings no anomalies

create:8
**entry** · `in 0` · `out 2`
calls: [treeFindings](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-tree-converter-ts), [runtimeOf](39-Anatomy.GovLab-Patterns#file-patterns-core-factories-representation-factory-ts)
called by: none

the file's walk 30 steps

### Syntax kinds

identifier 13

string 8

string_fragment 8

import_statement 4

import_clause 4

named_imports 4

import_specifier 4

arguments 4

### Once only

program 1

expression_statement 1

object 1

array 1

method_definition 1

statement_block 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.0679a1eecda04b3833e2e63717674894cfa121ac3fcee4e32351d3ab86b06c30.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [plugins](#folder-patterns-core-plugins)

## representation.vector.plugin.ts

- Subject: representation
- Concern: plugin
- Variant: vector
- Layer: infrastructure

### Stats

Files 1

Lines of code 11

Blank lines 1

Bytes 546

Definitions 1

Exported 0

Callable 1

Call edges 2

entry flow 1

Findings no anomalies

create:8
**entry** · `in 0` · `out 2`
calls: [vectorFindings](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-finding-vector-converter-ts), [runtimeOf](39-Anatomy.GovLab-Patterns#file-patterns-core-factories-representation-factory-ts)
called by: none

the file's walk 30 steps

### Syntax kinds

identifier 13

string 8

string_fragment 8

import_statement 4

import_clause 4

named_imports 4

import_specifier 4

arguments 4

### Once only

program 1

expression_statement 1

object 1

array 1

method_definition 1

statement_block 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.646eeb2c3d39a2b07ac4a99ee4d31185d8159dd8fe2e64dda70132b979fb75bb.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core)

## predicates

A **concern** on the **infrastructure** layer holding **5** files, **39** lines of code, **13** definitions and **1** call edge.

### Stats

Files 5

Lines of code 39

Blank lines 9

Bytes 1951

Definitions 13

Exported 8

Callable 8

Call edges 1

isolated flow 6

leaf flow 6

entry flow 1

Findings no anomalies

the folder's walk 166 steps

### Files

[axis.predicate.ts](#file-patterns-core-predicates-axis-predicate-ts)

- Subject: axis
- Concern: predicate
- Layer: infrastructure
- 23 lines of code
- 8 definitions
- 0 call edges

[math.predicate.ts](#file-patterns-core-predicates-math-predicate-ts)

- Subject: math
- Concern: predicate
- Layer: infrastructure
- 4 lines of code
- 1 definitions
- 0 call edges

[record.predicate.ts](#file-patterns-core-predicates-record-predicate-ts)

- Subject: record
- Concern: predicate
- Layer: infrastructure
- 3 lines of code
- 1 definitions
- 0 call edges

[representation.predicate.ts](#file-patterns-core-predicates-representation-predicate-ts)

- Subject: representation
- Concern: predicate
- Layer: infrastructure
- 4 lines of code
- 1 definitions
- 1 call edges

[schema.predicate.ts](#file-patterns-core-predicates-schema-predicate-ts)

- Subject: schema
- Concern: predicate
- Layer: infrastructure
- 5 lines of code
- 2 definitions
- 0 call edges

[root](#folder-patterns) [core](#folder-patterns-core) [predicates](#folder-patterns-core-predicates)

## axis.predicate.ts

- Subject: axis
- Concern: predicate
- Layer: infrastructure

### Stats

Files 1

Lines of code 23

Blank lines 5

Bytes 1077

Definitions 8

Exported 4

Callable 4

Call edges 0

isolated flow 4

leaf flow 4

Findings no anomalies

isOntologyTag:14
**leaf** · `in 1` · `out 0`
calls: none
called by: [coordinate](39-Anatomy.GovLab-Patterns#file-patterns-core-factories-axis-factory-ts)

isAnalysisTag:18
**leaf** · `in 1` · `out 0`
calls: none
called by: [coordinate](39-Anatomy.GovLab-Patterns#file-patterns-core-factories-axis-factory-ts)

isRepresentationTag:22
**leaf** · `in 1` · `out 0`
calls: none
called by: [coordinate](39-Anatomy.GovLab-Patterns#file-patterns-core-factories-axis-factory-ts)

isReasoningRung:26
**leaf** · `in 1` · `out 0`
calls: none
called by: [coordinate](39-Anatomy.GovLab-Patterns#file-patterns-core-factories-axis-factory-ts)

ONTOLOGY_SET:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ANALYSIS_SET:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REPRESENTATION_SET:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REASONING_SET:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 100 steps

### Syntax kinds

identifier 44

import_specifier 8

lexical_declaration 8

variable_declarator 8

type_annotation 8

type_identifier 8

predefined_type 8

arguments 8

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.7688e17d3f098004d3e8b63d371aff0137f7a476fe9b2fb25a5334254cfd06ee.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [predicates](#folder-patterns-core-predicates)

## math.predicate.ts

- Subject: math
- Concern: predicate
- Layer: infrastructure

### Stats

Files 1

Lines of code 4

Blank lines 1

Bytes 180

Definitions 1

Exported 1

Callable 1

Call edges 0

isolated flow 1

Findings no anomalies

isMathType:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 14 steps

### Syntax kinds

identifier 6

type_annotation 2

predefined_type 2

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

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.0022a7a6dc515592ac5fb8a3c46d8da6854b48aedf13132b452eb4d431406290.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [predicates](#folder-patterns-core-predicates)

## record.predicate.ts

- Subject: record
- Concern: predicate
- Layer: infrastructure

### Stats

Files 1

Lines of code 3

Blank lines 0

Bytes 178

Definitions 1

Exported 1

Callable 1

Call edges 0

leaf flow 1

Findings no anomalies

isRecord:1
**leaf** · `in 13` · `out 0`
calls: none
called by: [observe](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-representation-tree-aggregator-ts), [visit](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-representation-tree-aggregator-ts), [detectSchema](39-Anatomy.GovLab-Patterns#file-patterns-core-analyzers-schema-analyzer-ts), [kindOf](39-Anatomy.GovLab-Patterns#file-patterns-core-classifiers-schema-classifier-ts), [listKind](39-Anatomy.GovLab-Patterns#file-patterns-core-classifiers-schema-classifier-ts), [asCodeFinding](39-Anatomy.GovLab-Patterns#file-patterns-core-loaders-finding-loader-ts), [buildPackageMap](39-Anatomy.GovLab-Patterns#file-patterns-core-loaders-package-loader-ts), [isShapedManifest](39-Anatomy.GovLab-Patterns#file-patterns-core-loaders-package-loader-ts), [isShapedManifest](39-Anatomy.GovLab-Patterns#file-patterns-core-loaders-package-loader-ts), [fieldFromDict](39-Anatomy.GovLab-Patterns#file-patterns-core-parsers-schema-parser-ts), [isSelfGoverned](39-Anatomy.GovLab-Patterns#file-patterns-core-resolvers-package-resolver-ts), [foldRecords](39-Anatomy.GovLab-Patterns#file-patterns-core-selectors-record-selector-ts), [validateRecord](39-Anatomy.GovLab-Patterns#file-patterns-core-validators-schema-validator-ts)

the file's walk 16 steps

### Syntax kinds

identifier 8

binary_expression 4

predefined_type 3

unary_expression 2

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

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.724ac61005ba1075ebd24f2e7e30849d2e922b180020834ffa293826a9945270.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [predicates](#folder-patterns-core-predicates)

## representation.predicate.ts

- Subject: representation
- Concern: predicate
- Layer: infrastructure

### Stats

Files 1

Lines of code 4

Blank lines 1

Bytes 240

Definitions 1

Exported 1

Callable 1

Call edges 1

entry flow 1

Findings no anomalies

isRepresentation:3
**entry** · `in 0` · `out 1`
calls: [runtimeFor](39-Anatomy.GovLab-Patterns#file-patterns-core-selectors-representation-selector-ts)
called by: none

the file's walk 15 steps

### Syntax kinds

identifier 8

binary_expression 3

string 2

string_fragment 2

predefined_type 2

program 1

import_statement 1

import_clause 1

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

export_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.ef3febfab727d703d609938b5a000a131dabc9af67a8402ca7ed75cc4254d308.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [predicates](#folder-patterns-core-predicates)

## schema.predicate.ts

- Subject: schema
- Concern: predicate
- Layer: infrastructure

### Stats

Files 1

Lines of code 5

Blank lines 2

Bytes 276

Definitions 2

Exported 1

Callable 1

Call edges 0

isolated flow 1

leaf flow 1

Findings no anomalies

isCoordinatePair:5
**leaf** · `in 1` · `out 0`
calls: none
called by: [inferField](39-Anatomy.GovLab-Patterns#file-patterns-core-resolvers-representation-resolver-ts)

COORDINATE_PAIR:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 21 steps

### Syntax kinds

identifier 9

binary_expression 4

member_expression 3

property_identifier 3

string 2

string_fragment 2

lexical_declaration 2

variable_declarator 2

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

number 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.f057d22c2d8b87a5618402bef80cfb916165c0399a338abc23654dcdf1218647.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core)

## registries

A **concern** on the **infrastructure** layer holding **2** files, **68** lines of code, **15** definitions and **4** call edges.

### Stats

Files 2

Lines of code 68

Blank lines 10

Bytes 2737

Definitions 15

Exported 8

Callable 7

Call edges 4

isolated flow 10

entry flow 2

leaf flow 2

relay flow 1

Findings no anomalies

the folder's walk 267 steps

### Files

[pattern.registry.ts](#file-patterns-core-registries-pattern-registry-ts)

- Subject: pattern
- Concern: registry
- Layer: infrastructure
- 57 lines of code
- 11 definitions
- 4 call edges

[representation.registry.ts](#file-patterns-core-registries-representation-registry-ts)

- Subject: representation
- Concern: registry
- Layer: infrastructure
- 11 lines of code
- 4 definitions
- 0 call edges

[root](#folder-patterns) [core](#folder-patterns-core) [registries](#folder-patterns-core-registries)

## pattern.registry.ts

- Subject: pattern
- Concern: registry
- Layer: infrastructure

### Stats

Files 1

Lines of code 57

Blank lines 6

Bytes 2149

Definitions 11

Exported 5

Callable 4

Call edges 4

isolated flow 8

entry flow 2

relay flow 1

Findings no anomalies

buildFace:28
**relay** · `in 1` · `out 2`
calls: [faceCycle](39-Anatomy.GovLab-Patterns#file-patterns-configuration-strings-pattern-strings-ts), [faceUnregistered](39-Anatomy.GovLab-Patterns#file-patterns-configuration-strings-pattern-strings-ts)
called by: [foldFaces](39-Anatomy.GovLab-Patterns#file-patterns-core-registries-pattern-registry-ts)

definePatternFace:13
**entry** · `in 0` · `out 1`
calls: [faceRegistered](39-Anatomy.GovLab-Patterns#file-patterns-configuration-strings-pattern-strings-ts)
called by: none

foldFaces:49
**entry** · `in 0` · `out 1`
calls: [buildFace](39-Anatomy.GovLab-Patterns#file-patterns-core-registries-pattern-registry-ts)
called by: none

FoldState:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REGISTRY:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

frozen:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

registeredFaces:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

definition:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

dependencies:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

port:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

state:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 223 steps

### Syntax kinds

identifier 85

property_identifier 40

member_expression 32

arguments 28

call_expression 21

type_identifier 18

type_annotation 14

predefined_type 12

### Once only

program 1

interface_declaration 1

interface_body 1

type_parameters 1

type_parameter 1

unary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.f3fa358750ec04d3e1095dddb79afeecfe416579c8244bbff6b0178a2ca75822.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [registries](#folder-patterns-core-registries)

## representation.registry.ts

- Subject: representation
- Concern: registry
- Layer: infrastructure

### Stats

Files 1

Lines of code 11

Blank lines 4

Bytes 588

Definitions 4

Exported 3

Callable 3

Call edges 0

isolated flow 2

leaf flow 2

Findings no anomalies

definitionOf:9
**leaf** · `in 2` · `out 0`
calls: none
called by: [applicableAnalyses](39-Anatomy.GovLab-Patterns#file-patterns-core-selectors-representation-selector-ts), [runtimeFor](39-Anatomy.GovLab-Patterns#file-patterns-core-selectors-representation-selector-ts)

definedRepresentations:13
**leaf** · `in 2` · `out 0`
calls: none
called by: [loadPlugins](39-Anatomy.GovLab-Patterns#file-patterns-core-loaders-representation-loader-ts), [registeredRepresentations](39-Anatomy.GovLab-Patterns#file-patterns-core-selectors-representation-selector-ts)

definitions:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

registerRepresentation:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 44 steps

### Syntax kinds

identifier 17

type_annotation 5

lexical_declaration 4

variable_declarator 4

predefined_type 4

arguments 4

member_expression 4

property_identifier 4

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

string 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.5721737cd3dbe29e6bb8ac9ca742c88dd999a780a376d4908089da8d5f553d7e.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core)

## renderers

A **concern** on the **product** layer holding **2** files, **292** lines of code, **113** definitions and **39** call edges.

### Stats

Files 2

Lines of code 292

Blank lines 38

Bytes 14764

Definitions 113

Exported 16

Callable 35

Call edges 39

isolated flow 84

entry flow 15

leaf flow 9

relay flow 5

Findings no anomalies

the folder's walk 1589 steps

### Files

[report.renderer.ts](#file-patterns-core-renderers-report-renderer-ts)

- Subject: report
- Concern: renderer
- Layer: product
- 155 lines of code
- 50 definitions
- 24 call edges

[walk.renderer.ts](#file-patterns-core-renderers-walk-renderer-ts)

- Subject: walk
- Concern: renderer
- Layer: product
- 137 lines of code
- 63 definitions
- 15 call edges

[root](#folder-patterns) [core](#folder-patterns-core) [renderers](#folder-patterns-core-renderers)

## report.renderer.ts

- Subject: report
- Concern: renderer
- Layer: product

### Stats

Files 1

Lines of code 155

Blank lines 24

Bytes 8602

Definitions 50

Exported 6

Callable 23

Call edges 24

isolated flow 30

entry flow 11

leaf flow 7

relay flow 2

Findings no anomalies

head:43
**leaf** · `in 3` · `out 0`
calls: none
called by: [distributionTable](39-Anatomy.GovLab-Patterns#file-patterns-core-renderers-report-renderer-ts), [renderNested](39-Anatomy.GovLab-Patterns#file-patterns-core-renderers-report-renderer-ts), [symbolsTable](39-Anatomy.GovLab-Patterns#file-patterns-core-renderers-report-renderer-ts)

artifactLink:47
**leaf** · `in 2` · `out 0`
calls: none
called by: [subLine](39-Anatomy.GovLab-Patterns#file-patterns-core-renderers-report-renderer-ts), [subLine](39-Anatomy.GovLab-Patterns#file-patterns-core-renderers-report-renderer-ts)

card:52
**leaf** · `in 2` · `out 0`
calls: none
called by: [findingsCard](39-Anatomy.GovLab-Patterns#file-patterns-core-renderers-report-renderer-ts), [renderNested](39-Anatomy.GovLab-Patterns#file-patterns-core-renderers-report-renderer-ts)

subLine:163
**relay** · `in 1` · `out 2`
calls: [artifactLink](39-Anatomy.GovLab-Patterns#file-patterns-core-renderers-report-renderer-ts), [artifactLink](39-Anatomy.GovLab-Patterns#file-patterns-core-renderers-report-renderer-ts)
called by: [renderPage](39-Anatomy.GovLab-Patterns#file-patterns-core-renderers-report-renderer-ts)

renderPage:170
**relay** · `in 1` · `out 2`
calls: [cellsScript](39-Anatomy.GovLab-Patterns#file-patterns-core-renderers-report-renderer-ts), [subLine](39-Anatomy.GovLab-Patterns#file-patterns-core-renderers-report-renderer-ts)
called by: [renderOne](39-Anatomy.GovLab-Patterns#file-patterns-core-coordinators-page-coordinator-ts)

flaggedCell:60
**leaf** · `in 1` · `out 0`
calls: none
called by: [nestedRow](39-Anatomy.GovLab-Patterns#file-patterns-core-renderers-report-renderer-ts)

dependentsCell:76
**leaf** · `in 1` · `out 0`
calls: none
called by: [symbolRow](39-Anatomy.GovLab-Patterns#file-patterns-core-renderers-report-renderer-ts)

legend:136
**leaf** · `in 1` · `out 0`
calls: none
called by: [hexFigure](39-Anatomy.GovLab-Patterns#file-patterns-core-renderers-report-renderer-ts)

cellsScript:148
**leaf** · `in 1` · `out 0`
calls: none
called by: [renderPage](39-Anatomy.GovLab-Patterns#file-patterns-core-renderers-report-renderer-ts)

findingRow:89
**entry** · `in 0` · `out 5`
calls: [escapeXml](39-Anatomy.GovLab-Patterns#file-patterns-core-formatters-markup-formatter-ts), [escapeXml](39-Anatomy.GovLab-Patterns#file-patterns-core-formatters-markup-formatter-ts), [escapeXml](39-Anatomy.GovLab-Patterns#file-patterns-core-formatters-markup-formatter-ts), [escapeXml](39-Anatomy.GovLab-Patterns#file-patterns-core-formatters-markup-formatter-ts), [escapeXml](39-Anatomy.GovLab-Patterns#file-patterns-core-formatters-markup-formatter-ts)
called by: none

hexFigure:144
**entry** · `in 0` · `out 3`
calls: [escapeXml](39-Anatomy.GovLab-Patterns#file-patterns-core-formatters-markup-formatter-ts), [escapeXml](39-Anatomy.GovLab-Patterns#file-patterns-core-formatters-markup-formatter-ts), [legend](39-Anatomy.GovLab-Patterns#file-patterns-core-renderers-report-renderer-ts)
called by: none

pageLink:56
**entry** · `in 0` · `out 2`
calls: [escapeXml](39-Anatomy.GovLab-Patterns#file-patterns-core-formatters-markup-formatter-ts), [escapeXml](39-Anatomy.GovLab-Patterns#file-patterns-core-formatters-markup-formatter-ts)
called by: none

renderNested:69
**entry** · `in 0` · `out 2`
calls: [card](39-Anatomy.GovLab-Patterns#file-patterns-core-renderers-report-renderer-ts), [head](39-Anatomy.GovLab-Patterns#file-patterns-core-renderers-report-renderer-ts)
called by: none

symbolRow:83
**entry** · `in 0` · `out 2`
calls: [escapeXml](39-Anatomy.GovLab-Patterns#file-patterns-core-formatters-markup-formatter-ts), [dependentsCell](39-Anatomy.GovLab-Patterns#file-patterns-core-renderers-report-renderer-ts)
called by: none

nestedRow:64
**entry** · `in 0` · `out 1`
calls: [flaggedCell](39-Anatomy.GovLab-Patterns#file-patterns-core-renderers-report-renderer-ts)
called by: none

typeRow:95
**entry** · `in 0` · `out 1`
calls: [escapeXml](39-Anatomy.GovLab-Patterns#file-patterns-core-formatters-markup-formatter-ts)
called by: none

symbolsTable:100
**entry** · `in 0` · `out 1`
calls: [head](39-Anatomy.GovLab-Patterns#file-patterns-core-renderers-report-renderer-ts)
called by: none

distributionTable:108
**entry** · `in 0` · `out 1`
calls: [head](39-Anatomy.GovLab-Patterns#file-patterns-core-renderers-report-renderer-ts)
called by: none

crumbNav:118
**entry** · `in 0` · `out 1`
calls: [escapeXml](39-Anatomy.GovLab-Patterns#file-patterns-core-formatters-markup-formatter-ts)
called by: none

findingsCard:126
**entry** · `in 0` · `out 1`
calls: [card](39-Anatomy.GovLab-Patterns#file-patterns-core-renderers-report-renderer-ts)
called by: none

BACKSLASH:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ESCAPED_LT:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SEPARATOR:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

baseName:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

headCell:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

name:48
**isolated** · `in 0` · `out 0`
calls: none
called by: none

label:65
**isolated** · `in 0` · `out 0`
calls: none
called by: none

count:77
**isolated** · `in 0` · `out 0`
calls: none
called by: none

flow:84
**isolated** · `in 0` · `out 0`
calls: none
called by: none

where:90
**isolated** · `in 0` · `out 0`
calls: none
called by: none

color:91
**isolated** · `in 0` · `out 0`
calls: none
called by: none

width:96
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rows:104
**isolated** · `in 0` · `out 0`
calls: none
called by: none

max:109
**isolated** · `in 0` · `out 0`
calls: none
called by: none

common:110
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rare:111
**isolated** · `in 0` · `out 0`
calls: none
called by: none

links:122
**isolated** · `in 0` · `out 0`
calls: none
called by: none

items:137
**isolated** · `in 0` · `out 0`
calls: none
called by: none

payload:149
**isolated** · `in 0` · `out 0`
calls: none
called by: none

codeGrid:156
**isolated** · `in 0` · `out 0`
calls: none
called by: none

walk:157
**isolated** · `in 0` · `out 0`
calls: none
called by: none

syntax:158
**isolated** · `in 0` · `out 0`
calls: none
called by: none

symbols:159
**isolated** · `in 0` · `out 0`
calls: none
called by: none

definitions:164
**isolated** · `in 0` · `out 0`
calls: none
called by: none

flagged:165
**isolated** · `in 0` · `out 0`
calls: none
called by: none

summary:166
**isolated** · `in 0` · `out 0`
calls: none
called by: none

nested:171
**isolated** · `in 0` · `out 0`
calls: none
called by: none

grid:175
**isolated** · `in 0` · `out 0`
calls: none
called by: none

findings:176
**isolated** · `in 0` · `out 0`
calls: none
called by: none

header:177
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 820 steps

### Syntax kinds

identifier 369

string_fragment 115

member_expression 106

property_identifier 106

call_expression 83

arguments 83

template_substitution 78

type_annotation 57

### Once only

program 1

subscript_expression 1

optional_chain 1

object 1

array 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.5148cb4edd5de07ca3a00aef06a4fb1a2a0f1302247b5c8ead073270aebd77e1.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [renderers](#folder-patterns-core-renderers)

## walk.renderer.ts

- Subject: walk
- Concern: renderer
- Layer: product

### Stats

Files 1

Lines of code 137

Blank lines 14

Bytes 6162

Definitions 63

Exported 10

Callable 12

Call edges 15

isolated flow 54

entry flow 4

relay flow 3

leaf flow 2

Findings no anomalies

round:49
**relay** · `in 9` · `out 1`
calls: [roundTo](39-Anatomy.GovLab-Patterns#file-patterns-core-normalizers-math-normalizer-ts)
called by: [flatTopPixel](39-Anatomy.GovLab-Patterns#file-patterns-core-renderers-walk-renderer-ts), [flatTopPixel](39-Anatomy.GovLab-Patterns#file-patterns-core-renderers-walk-renderer-ts), [pair](39-Anatomy.GovLab-Patterns#file-patterns-core-renderers-walk-renderer-ts), [pair](39-Anatomy.GovLab-Patterns#file-patterns-core-renderers-walk-renderer-ts), [renderHexGrid](39-Anatomy.GovLab-Patterns#file-patterns-core-renderers-walk-renderer-ts), [renderHexGrid](39-Anatomy.GovLab-Patterns#file-patterns-core-renderers-walk-renderer-ts), [warnMark](39-Anatomy.GovLab-Patterns#file-patterns-core-renderers-walk-renderer-ts), [warnMark](39-Anatomy.GovLab-Patterns#file-patterns-core-renderers-walk-renderer-ts), [warnMark](39-Anatomy.GovLab-Patterns#file-patterns-core-renderers-walk-renderer-ts)

svgDoc:129
**leaf** · `in 2` · `out 0`
calls: none
called by: [renderHexGrid](39-Anatomy.GovLab-Patterns#file-patterns-core-renderers-walk-renderer-ts), [renderHexGrid](39-Anatomy.GovLab-Patterns#file-patterns-core-renderers-walk-renderer-ts)

warnMark:80
**relay** · `in 1` · `out 3`
calls: [round](39-Anatomy.GovLab-Patterns#file-patterns-core-renderers-walk-renderer-ts), [round](39-Anatomy.GovLab-Patterns#file-patterns-core-renderers-walk-renderer-ts), [round](39-Anatomy.GovLab-Patterns#file-patterns-core-renderers-walk-renderer-ts)
called by: [renderCell](39-Anatomy.GovLab-Patterns#file-patterns-core-renderers-walk-renderer-ts)

pair:53
**relay** · `in 1` · `out 2`
calls: [round](39-Anatomy.GovLab-Patterns#file-patterns-core-renderers-walk-renderer-ts), [round](39-Anatomy.GovLab-Patterns#file-patterns-core-renderers-walk-renderer-ts)
called by: [hexCorners](39-Anatomy.GovLab-Patterns#file-patterns-core-renderers-walk-renderer-ts)

renderFlow:120
**leaf** · `in 1` · `out 0`
calls: none
called by: [renderHexGrid](39-Anatomy.GovLab-Patterns#file-patterns-core-renderers-walk-renderer-ts)

renderHexGrid:133
**entry** · `in 0` · `out 5`
calls: [renderFlow](39-Anatomy.GovLab-Patterns#file-patterns-core-renderers-walk-renderer-ts), [round](39-Anatomy.GovLab-Patterns#file-patterns-core-renderers-walk-renderer-ts), [round](39-Anatomy.GovLab-Patterns#file-patterns-core-renderers-walk-renderer-ts), [svgDoc](39-Anatomy.GovLab-Patterns#file-patterns-core-renderers-walk-renderer-ts), [svgDoc](39-Anatomy.GovLab-Patterns#file-patterns-core-renderers-walk-renderer-ts)
called by: none

flatTopPixel:57
**entry** · `in 0` · `out 2`
calls: [round](39-Anatomy.GovLab-Patterns#file-patterns-core-renderers-walk-renderer-ts), [round](39-Anatomy.GovLab-Patterns#file-patterns-core-renderers-walk-renderer-ts)
called by: none

hexCorners:61
**entry** · `in 0` · `out 1`
calls: [pair](39-Anatomy.GovLab-Patterns#file-patterns-core-renderers-walk-renderer-ts)
called by: none

renderCell:89
**entry** · `in 0` · `out 1`
calls: [warnMark](39-Anatomy.GovLab-Patterns#file-patterns-core-renderers-walk-renderer-ts)
called by: none

PRECISION:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HEX_SIZE:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HEX_SIDES:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HEX_ANGLE_STEP:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DOUBLE:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HALF_TURN:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DEG_TO_RAD:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

COL_RATIO:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SQRT3:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ARROW_EVERY:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ARROW_LEN:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ARROW_WIDE:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MARGIN:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WARN_SCALE:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WARN_WIDE:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EMPTY_W:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EMPTY_H:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EMPTY_CX:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EMPTY_CY:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SVG_NS:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Bounds:42
**isolated** · `in 0` · `out 0`
calls: none
called by: none

angle:63
**isolated** · `in 0` · `out 0`
calls: none
called by: none

boundsOf:68
**isolated** · `in 0` · `out 0`
calls: none
called by: none

xs:69
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ys:70
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pad:71
**isolated** · `in 0` · `out 0`
calls: none
called by: none

size:81
**isolated** · `in 0` · `out 0`
calls: none
called by: none

severity:95
**isolated** · `in 0` · `out 0`
calls: none
called by: none

classes:97
**isolated** · `in 0` · `out 0`
calls: none
called by: none

polygon:98
**isolated** · `in 0` · `out 0`
calls: none
called by: none

arrowAt:102
**isolated** · `in 0` · `out 0`
calls: none
called by: none

dx:103
**isolated** · `in 0` · `out 0`
calls: none
called by: none

dy:104
**isolated** · `in 0` · `out 0`
calls: none
called by: none

len:105
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[ux, uy]: 106

**isolated** · `in 0` · `out 0`
calls: none
called by: none

mid:107
**isolated** · `in 0` · `out 0`
calls: none
called by: none

reach:108
**isolated** · `in 0` · `out 0`
calls: none
called by: none

base:109
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tip:110
**isolated** · `in 0` · `out 0`
calls: none
called by: none

left:111
**isolated** · `in 0` · `out 0`
calls: none
called by: none

right:112
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pointText:116
**isolated** · `in 0` · `out 0`
calls: none
called by: none

line:121
**isolated** · `in 0` · `out 0`
calls: none
called by: none

arrows:122
**isolated** · `in 0` · `out 0`
calls: none
called by: none

from:123
**isolated** · `in 0` · `out 0`
calls: none
called by: none

title:134
**isolated** · `in 0` · `out 0`
calls: none
called by: none

cells:135
**isolated** · `in 0` · `out 0`
calls: none
called by: none

note:137
**isolated** · `in 0` · `out 0`
calls: none
called by: none

label:138
**isolated** · `in 0` · `out 0`
calls: none
called by: none

bounds:141
**isolated** · `in 0` · `out 0`
calls: none
called by: none

centers:142
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pixel:143
**isolated** · `in 0` · `out 0`
calls: none
called by: none

flagged:146
**isolated** · `in 0` · `out 0`
calls: none
called by: none

body:147
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 769 steps

### Syntax kinds

identifier 377

property_identifier 87

binary_expression 81

member_expression 68

lexical_declaration 67

variable_declarator 67

arguments 58

call_expression 57

### Once only

program 1

interface_declaration 1

interface_body 1

generic_type 1

array_pattern 1

export_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.27bcfae23c21ba884cc46525c682900ff4926e7ee4f8e6230705ee6092de9071.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core)

## reporters

A **concern** on the **operations** layer holding **1** file, **6** lines of code, **2** definitions and **0** call edges.

### Stats

Files 1

Lines of code 6

Blank lines 1

Bytes 160

Definitions 2

Exported 2

Callable 1

Call edges 0

isolated flow 2

Findings no anomalies

the folder's walk 13 steps

### Files

[pattern.reporter.ts](#file-patterns-core-reporters-pattern-reporter-ts)

- Subject: pattern
- Concern: reporter
- Layer: operations
- 6 lines of code
- 2 definitions
- 0 call edges

[root](#folder-patterns) [core](#folder-patterns-core) [reporters](#folder-patterns-core-reporters)

## pattern.reporter.ts

- Subject: pattern
- Concern: reporter
- Layer: operations

### Stats

Files 1

Lines of code 6

Blank lines 1

Bytes 160

Definitions 2

Exported 2

Callable 1

Call edges 0

isolated flow 2

Findings no anomalies

NOOP_LOGGER:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

warn:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 13 steps

### Syntax kinds

identifier 3

type_annotation 2

property_identifier 2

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

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.b3f19b7afefb0f4b904972c1fd8a7ab3d3e2ad14732b822e1538893fbdba529b.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core)

## resolvers

A **concern** on the **infrastructure** layer holding **5** files, **157** lines of code, **56** definitions and **9** call edges.

### Stats

Files 5

Lines of code 157

Blank lines 25

Bytes 6637

Definitions 56

Exported 19

Callable 16

Call edges 9

isolated flow 43

leaf flow 6

relay flow 5

entry flow 2

Findings no anomalies

the folder's walk 754 steps

### Files

[axis.resolver.ts](#file-patterns-core-resolvers-axis-resolver-ts)

- Subject: axis
- Concern: resolver
- Layer: infrastructure
- 6 lines of code
- 2 definitions
- 0 call edges

[math.resolver.ts](#file-patterns-core-resolvers-math-resolver-ts)

- Subject: math
- Concern: resolver
- Layer: infrastructure
- 5 lines of code
- 1 definitions
- 0 call edges

[package.resolver.ts](#file-patterns-core-resolvers-package-resolver-ts)

- Subject: package
- Concern: resolver
- Layer: infrastructure
- 21 lines of code
- 8 definitions
- 2 call edges

[representation.resolver.ts](#file-patterns-core-resolvers-representation-resolver-ts)

- Subject: representation
- Concern: resolver
- Layer: infrastructure
- 32 lines of code
- 8 definitions
- 3 call edges

[walk.resolver.ts](#file-patterns-core-resolvers-walk-resolver-ts)

- Subject: walk
- Concern: resolver
- Layer: infrastructure
- 93 lines of code
- 37 definitions
- 4 call edges

[root](#folder-patterns) [core](#folder-patterns-core) [resolvers](#folder-patterns-core-resolvers)

## axis.resolver.ts

- Subject: axis
- Concern: resolver
- Layer: infrastructure

### Stats

Files 1

Lines of code 6

Blank lines 2

Bytes 374

Definitions 2

Exported 1

Callable 1

Call edges 0

isolated flow 1

leaf flow 1

Findings no anomalies

reasoningRank:6
**leaf** · `in 2` · `out 0`
calls: none
called by: [checkMonotone](39-Anatomy.GovLab-Patterns#file-patterns-core-validators-graph-validator-ts), [checkMonotone](39-Anatomy.GovLab-Patterns#file-patterns-core-validators-graph-validator-ts)

REASONING_RANK:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 33 steps

### Syntax kinds

identifier 14

type_annotation 3

predefined_type 3

arguments 3

required_parameter 3

import_statement 2

import_clause 2

named_imports 2

### Once only

program 1

generic_type 1

type_arguments 1

new_expression 1

arrow_function 1

array 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.2b7ac5cf00c98f8a166ea38fce686e512b8f829bfbfd140fbd3ea4435798aeee.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [resolvers](#folder-patterns-core-resolvers)

## math.resolver.ts

- Subject: math
- Concern: resolver
- Layer: infrastructure

### Stats

Files 1

Lines of code 5

Blank lines 1

Bytes 256

Definitions 1

Exported 1

Callable 1

Call edges 0

isolated flow 1

Findings no anomalies

mathTypeOf:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 15 steps

### Syntax kinds

identifier 7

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

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.44903f5cb9d34ff02a36d7db1769a0796084e45c132e9bf620f0562a2acd4806.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [resolvers](#folder-patterns-core-resolvers)

## package.resolver.ts

- Subject: package
- Concern: resolver
- Layer: infrastructure

### Stats

Files 1

Lines of code 21

Blank lines 3

Bytes 908

Definitions 8

Exported 5

Callable 2

Call edges 2

isolated flow 6

relay flow 2

Findings no anomalies

isSelfGoverned:9
**relay** · `in 1` · `out 1`
calls: [isRecord](39-Anatomy.GovLab-Patterns#file-patterns-core-predicates-record-predicate-ts)
called by: [titleFor](39-Anatomy.GovLab-Patterns#file-patterns-core-resolvers-package-resolver-ts)

titleFor:18
**relay** · `in 1` · `out 1`
calls: [isSelfGoverned](39-Anatomy.GovLab-Patterns#file-patterns-core-resolvers-package-resolver-ts)
called by: [titleOf](39-Anatomy.GovLab-Patterns#file-patterns-runtime-entrypoints-report-entrypoint-ts)

MEMBER_MANIFEST:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SELF_GOVERNED_KEY:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PATH_SEP:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

manifest:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parsed:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rel:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 95 steps

### Syntax kinds

identifier 45

call_expression 11

arguments 11

lexical_declaration 8

variable_declarator 8

import_specifier 7

string 7

string_fragment 7

### Once only

program 1

unary_expression 1

false 1

ternary_expression 1

number 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.6bff17ddb7f643c8f61709c0fb80d45643f7f42691b7110a0086ff6b70ad49a7.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [resolvers](#folder-patterns-core-resolvers)

## representation.resolver.ts

- Subject: representation
- Concern: resolver
- Layer: infrastructure

### Stats

Files 1

Lines of code 32

Blank lines 7

Bytes 1587

Definitions 8

Exported 3

Callable 4

Call edges 3

isolated flow 4

leaf flow 2

relay flow 2

Findings no anomalies

inferMapping:28
**relay** · `in 2` · `out 1`
calls: [inferField](39-Anatomy.GovLab-Patterns#file-patterns-core-resolvers-representation-resolver-ts)
called by: [contextOf](39-Anatomy.GovLab-Patterns#file-patterns-core-pipelines-snapshot-pipeline-ts), [assertRepresentable](39-Anatomy.GovLab-Patterns#file-patterns-runtime-entrypoints-pattern-entrypoint-ts)

inferField:21
**relay** · `in 1` · `out 2`
calls: [isCoordinatePair](39-Anatomy.GovLab-Patterns#file-patterns-core-predicates-schema-predicate-ts), [inferKey](39-Anatomy.GovLab-Patterns#file-patterns-core-resolvers-representation-resolver-ts)
called by: [inferMapping](39-Anatomy.GovLab-Patterns#file-patterns-core-resolvers-representation-resolver-ts)

inferKey:17
**leaf** · `in 1` · `out 0`
calls: none
called by: [inferField](39-Anatomy.GovLab-Patterns#file-patterns-core-resolvers-representation-resolver-ts)

unrepresentable:36
**leaf** · `in 1` · `out 0`
calls: none
called by: [assertRepresentable](39-Anatomy.GovLab-Patterns#file-patterns-runtime-entrypoints-pattern-entrypoint-ts)

INFERENCE:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

COORDINATE_REPRESENTATIONS:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NUMERIC_LIST_REPRESENTATIONS:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

mapped:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 120 steps

### Syntax kinds

identifier 48

string 23

string_fragment 23

array 17

type_annotation 12

member_expression 12

property_identifier 12

arguments 11

### Once only

program 1

union_type 1

literal_type 1

null 1

template_string 1

if_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.ed5c37597c51df9e2801f20f92b83a6c29603d5da9dca3cba742fb6f48f10f6b.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [resolvers](#folder-patterns-core-resolvers)

## walk.resolver.ts

- Subject: walk
- Concern: resolver
- Layer: infrastructure

### Stats

Files 1

Lines of code 93

Blank lines 12

Bytes 3512

Definitions 37

Exported 9

Callable 8

Call edges 4

isolated flow 31

leaf flow 3

entry flow 2

relay flow 1

Findings no anomalies

walkGrid:86
**relay** · `in 1` · `out 2`
calls: [stateOf](39-Anatomy.GovLab-Patterns#file-patterns-core-classifiers-syntax-classifier-ts), [key](39-Anatomy.GovLab-Patterns#file-patterns-core-resolvers-walk-resolver-ts)
called by: [walkCells](39-Anatomy.GovLab-Patterns#file-patterns-core-converters-walk-converter-ts)

key:31
**leaf** · `in 1` · `out 0`
calls: none
called by: [walkGrid](39-Anatomy.GovLab-Patterns#file-patterns-core-resolvers-walk-resolver-ts)

add:35
**leaf** · `in 1` · `out 0`
calls: none
called by: [ringCells](39-Anatomy.GovLab-Patterns#file-patterns-core-resolvers-walk-resolver-ts)

spiralFree:62
**leaf** · `in 1` · `out 0`
calls: none
called by: [pickNext](39-Anatomy.GovLab-Patterns#file-patterns-core-resolvers-walk-resolver-ts)

ringCells:50
**entry** · `in 0` · `out 1`
calls: [add](39-Anatomy.GovLab-Patterns#file-patterns-core-resolvers-walk-resolver-ts)
called by: none

pickNext:72
**entry** · `in 0` · `out 1`
calls: [spiralFree](39-Anatomy.GovLab-Patterns#file-patterns-core-resolvers-walk-resolver-ts)
called by: none

CONTAIN_FACTOR:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

OVERFLOW_WEIGHT:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RADIUS_MIN:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SPIRAL_RINGS:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

N:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

S:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NE:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SE:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SW:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NW:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ALL_DIRS:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DOWN_PREF:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

UP_PREF:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SIDE_PREF:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Scored:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WalkBounds:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

hexDist:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

prefsFor:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

cell:52
**isolated** · `in 0` · `out 0`
calls: none
called by: none

step:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

free:73
**isolated** · `in 0` · `out 0`
calls: none
called by: none

at:75
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[head]: 79

**isolated** · `in 0` · `out 0`
calls: none
called by: none

[first]: 87

**isolated** · `in 0` · `out 0`
calls: none
called by: none

radius:91
**isolated** · `in 0` · `out 0`
calls: none
called by: none

origin:92
**isolated** · `in 0` · `out 0`
calls: none
called by: none

visited:93
**isolated** · `in 0` · `out 0`
calls: none
called by: none

cells:94
**isolated** · `in 0` · `out 0`
calls: none
called by: none

cursor:95
**isolated** · `in 0` · `out 0`
calls: none
called by: none

previous:96
**isolated** · `in 0` · `out 0`
calls: none
called by: none

next:98
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 491 steps

### Syntax kinds

identifier 205

property_identifier 74

member_expression 46

type_annotation 39

lexical_declaration 38

variable_declarator 38

type_identifier 35

arguments 31

### Once only

program 1

template_string 1

undefined 1

export_statement 1

new_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.0f3cce17967ac83bc68f8daf7baf7c2c492664e485b4efca070cc223fe81753b.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core)

## selectors

A **concern** on the **application** layer holding **5** files, **97** lines of code, **26** definitions and **5** call edges.

### Stats

Files 5

Lines of code 97

Blank lines 17

Bytes 4077

Definitions 26

Exported 22

Callable 16

Call edges 5

isolated flow 12

leaf flow 9

relay flow 3

entry flow 2

Findings no anomalies

the folder's walk 409 steps

### Files

[code.selector.ts](#file-patterns-core-selectors-code-selector-ts)

- Subject: code
- Concern: selector
- Layer: application
- 7 lines of code
- 2 definitions
- 0 call edges

[counter.selector.ts](#file-patterns-core-selectors-counter-selector-ts)

- Subject: counter
- Concern: selector
- Layer: application
- 44 lines of code
- 12 definitions
- 1 call edges

[record.selector.ts](#file-patterns-core-selectors-record-selector-ts)

- Subject: record
- Concern: selector
- Layer: application
- 12 lines of code
- 1 definitions
- 1 call edges

[representation.selector.ts](#file-patterns-core-selectors-representation-selector-ts)

- Subject: representation
- Concern: selector
- Layer: application
- 14 lines of code
- 4 definitions
- 3 call edges

[syntax.selector.ts](#file-patterns-core-selectors-syntax-selector-ts)

- Subject: syntax
- Concern: selector
- Layer: application
- 20 lines of code
- 7 definitions
- 0 call edges

[root](#folder-patterns) [core](#folder-patterns-core) [selectors](#folder-patterns-core-selectors)

## code.selector.ts

- Subject: code
- Concern: selector
- Layer: application

### Stats

Files 1

Lines of code 7

Blank lines 2

Bytes 433

Definitions 2

Exported 2

Callable 2

Call edges 0

leaf flow 2

Findings no anomalies

sortedEdges:3
**leaf** · `in 1` · `out 0`
calls: none
called by: [buildModule](39-Anatomy.GovLab-Patterns#file-patterns-core-coordinators-package-coordinator-ts)

unresolvedNames:7
**leaf** · `in 1` · `out 0`
calls: none
called by: [buildModule](39-Anatomy.GovLab-Patterns#file-patterns-core-coordinators-package-coordinator-ts)

the file's walk 64 steps

### Syntax kinds

identifier 23

member_expression 10

property_identifier 10

arguments 8

required_parameter 7

call_expression 7

formal_parameters 5

type_annotation 4

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

string 1

string_fragment 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.214b99c954768bce54f96539e69693fa00e8c06bde1d25489e1a510095a582e2.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [selectors](#folder-patterns-core-selectors)

## counter.selector.ts

- Subject: counter
- Concern: selector
- Layer: application

### Stats

Files 1

Lines of code 44

Blank lines 6

Bytes 1640

Definitions 12

Exported 9

Callable 6

Call edges 1

isolated flow 7

leaf flow 4

relay flow 1

Findings no anomalies

topEntries:8
**leaf** · `in 4` · `out 0`
calls: none
called by: [result](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-representation-graph-aggregator-ts), [result](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-representation-tree-aggregator-ts), [result](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-representation-tree-aggregator-ts), [result](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-representation-tree-aggregator-ts)

weightedChoice:29
**relay** · `in 2` · `out 1`
calls: [pick](39-Anatomy.GovLab-Patterns#file-patterns-core-selectors-counter-selector-ts)
called by: [sample](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-representation-distribution-aggregator-ts), [sample](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-representation-tree-aggregator-ts)

pickIndex:12
**leaf** · `in 2` · `out 0`
calls: none
called by: [sample](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-representation-sequence-aggregator-ts), [synthLeaf](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-representation-tree-aggregator-ts)

pick:16
**leaf** · `in 2` · `out 0`
calls: none
called by: [walk](39-Anatomy.GovLab-Patterns#file-patterns-core-loaders-package-loader-ts), [weightedChoice](39-Anatomy.GovLab-Patterns#file-patterns-core-selectors-counter-selector-ts)

weightedSample:34
**leaf** · `in 1` · `out 0`
calls: none
called by: [sample](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-representation-graph-aggregator-ts)

byCountDesc:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

remaining:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

last:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

total:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pool:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

drawn:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

picked:42
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 169 steps

### Syntax kinds

identifier 76

predefined_type 25

type_annotation 21

arguments 14

required_parameter 13

call_expression 13

lexical_declaration 12

variable_declarator 12

### Once only

program 1

spread_element 1

for_in_statement 1

array_pattern 1

assignment_expression 1

augmented_assignment_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.249113a288baae4303e39dfb77ee5ae550d6042bb84bb7095314bed78db1b6af.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [selectors](#folder-patterns-core-selectors)

## record.selector.ts

- Subject: record
- Concern: selector
- Layer: application

### Stats

Files 1

Lines of code 12

Blank lines 1

Bytes 351

Definitions 1

Exported 1

Callable 1

Call edges 1

relay flow 1

Findings no anomalies

foldRecords:3
**relay** · `in 6` · `out 1`
calls: [isRecord](39-Anatomy.GovLab-Patterns#file-patterns-core-predicates-record-predicate-ts)
called by: [update](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-representation-distribution-aggregator-ts), [update](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-representation-graph-aggregator-ts), [update](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-representation-grid-aggregator-ts), [update](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-representation-sequence-aggregator-ts), [update](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-representation-tree-aggregator-ts), [update](39-Anatomy.GovLab-Patterns#file-patterns-core-aggregators-representation-vector-aggregator-ts)

the file's walk 29 steps

### Syntax kinds

identifier 16

type_annotation 5

predefined_type 5

required_parameter 4

statement_block 3

formal_parameters 2

binary_expression 2

call_expression 2

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

string 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.e65398f63c87fac586a7166339d623ffd986f914959ea2891c38d99b725ec394.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [selectors](#folder-patterns-core-selectors)

## representation.selector.ts

- Subject: representation
- Concern: selector
- Layer: application

### Stats

Files 1

Lines of code 14

Blank lines 4

Bytes 890

Definitions 4

Exported 3

Callable 3

Call edges 3

entry flow 2

isolated flow 1

relay flow 1

Findings no anomalies

runtimeFor:12
**relay** · `in 1` · `out 1`
calls: [definitionOf](39-Anatomy.GovLab-Patterns#file-patterns-core-registries-representation-registry-ts)
called by: [isRepresentation](39-Anatomy.GovLab-Patterns#file-patterns-core-predicates-representation-predicate-ts)

registeredRepresentations:8
**entry** · `in 0` · `out 1`
calls: [definedRepresentations](39-Anatomy.GovLab-Patterns#file-patterns-core-registries-representation-registry-ts)
called by: none

applicableAnalyses:16
**entry** · `in 0` · `out 1`
calls: [definitionOf](39-Anatomy.GovLab-Patterns#file-patterns-core-registries-representation-registry-ts)
called by: none

RuntimeFactory:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 64 steps

### Syntax kinds

identifier 25

type_annotation 6

arguments 6

import_specifier 5

formal_parameters 5

required_parameter 5

call_expression 5

import_statement 4

### Once only

program 1

type_alias_declaration 1

function_type 1

new_expression 1

arrow_function 1

union_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.8965bcc504f43f2e1235cd9dc613a7b8066c3bd081760074aaf4c4c6544d0254.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [selectors](#folder-patterns-core-selectors)

## syntax.selector.ts

- Subject: syntax
- Concern: selector
- Layer: application

### Stats

Files 1

Lines of code 20

Blank lines 4

Bytes 763

Definitions 7

Exported 7

Callable 4

Call edges 0

isolated flow 4

leaf flow 3

Findings no anomalies

childNodes:3
**leaf** · `in 6` · `out 0`
calls: none
called by: [collectAliases](39-Anatomy.GovLab-Patterns#file-patterns-core-parsers-definition-parser-ts), [descendName](39-Anatomy.GovLab-Patterns#file-patterns-core-parsers-definition-parser-ts), [symbolWalk](39-Anatomy.GovLab-Patterns#file-patterns-core-parsers-definition-parser-ts), [codeImports](39-Anatomy.GovLab-Patterns#file-patterns-core-parsers-dependency-parser-ts), [specifierNames](39-Anatomy.GovLab-Patterns#file-patterns-core-parsers-dependency-parser-ts), [codeRecords](39-Anatomy.GovLab-Patterns#file-patterns-core-parsers-syntax-parser-ts)

lineOf:22
**leaf** · `in 2` · `out 0`
calls: none
called by: [symbolAt](39-Anatomy.GovLab-Patterns#file-patterns-core-parsers-definition-parser-ts), [recordFor](39-Anatomy.GovLab-Patterns#file-patterns-core-parsers-syntax-parser-ts)

fieldText:14
**leaf** · `in 1` · `out 0`
calls: none
called by: [descendName](39-Anatomy.GovLab-Patterns#file-patterns-core-parsers-definition-parser-ts)

out:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

index:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

child:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fieldType:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 83 steps

### Syntax kinds

identifier 32

type_annotation 11

member_expression 9

property_identifier 9

lexical_declaration 7

variable_declarator 7

required_parameter 6

type_identifier 6

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

string_fragment 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.51f49ab6d530bdc396b4da6692930f5036398ee33ded31faf31f1c938284c3ba.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core)

## validators

A **concern** on the **processing** layer holding **4** files, **204** lines of code, **37** definitions and **30** call edges.

### Stats

Files 4

Lines of code 204

Blank lines 22

Bytes 7782

Definitions 37

Exported 16

Callable 19

Call edges 30

isolated flow 20

relay flow 10

leaf flow 4

entry flow 3

Findings no anomalies

the folder's walk 807 steps

### Files

[graph.validator.ts](#file-patterns-core-validators-graph-validator-ts)

- Subject: graph
- Concern: validator
- Layer: processing
- 92 lines of code
- 14 definitions
- 14 call edges

[markup.validator.ts](#file-patterns-core-validators-markup-validator-ts)

- Subject: markup
- Concern: validator
- Layer: processing
- 23 lines of code
- 8 definitions
- 1 call edges

[report.validator.ts](#file-patterns-core-validators-report-validator-ts)

- Subject: report
- Concern: validator
- Layer: processing
- 22 lines of code
- 4 definitions
- 3 call edges

[schema.validator.ts](#file-patterns-core-validators-schema-validator-ts)

- Subject: schema
- Concern: validator
- Layer: processing
- 67 lines of code
- 11 definitions
- 12 call edges

[root](#folder-patterns) [core](#folder-patterns-core) [validators](#folder-patterns-core-validators)

## graph.validator.ts

- Subject: graph
- Concern: validator
- Layer: processing

### Stats

Files 1

Lines of code 92

Blank lines 9

Bytes 3149

Definitions 14

Exported 4

Callable 8

Call edges 14

isolated flow 7

relay flow 6

entry flow 1

Findings no anomalies

validateGraph:95
**relay** · `in 1` · `out 4`
calls: [checkAcyclic](39-Anatomy.GovLab-Patterns#file-patterns-core-validators-graph-validator-ts), [checkEdges](39-Anatomy.GovLab-Patterns#file-patterns-core-validators-graph-validator-ts), [checkMonotone](39-Anatomy.GovLab-Patterns#file-patterns-core-validators-graph-validator-ts), [checkReachable](39-Anatomy.GovLab-Patterns#file-patterns-core-validators-graph-validator-ts)
called by: [validate](39-Anatomy.GovLab-Patterns#file-patterns-core-models-graph-model-ts)

checkMonotone:72
**relay** · `in 1` · `out 3`
calls: [stepsBack](39-Anatomy.GovLab-Patterns#file-patterns-configuration-strings-graph-strings-ts), [reasoningRank](39-Anatomy.GovLab-Patterns#file-patterns-core-resolvers-axis-resolver-ts), [reasoningRank](39-Anatomy.GovLab-Patterns#file-patterns-core-resolvers-axis-resolver-ts)
called by: [validateGraph](39-Anatomy.GovLab-Patterns#file-patterns-core-validators-graph-validator-ts)

checkEdges:37
**relay** · `in 1` · `out 2`
calls: [missingProducer](39-Anatomy.GovLab-Patterns#file-patterns-configuration-strings-graph-strings-ts), [ownProducer](39-Anatomy.GovLab-Patterns#file-patterns-configuration-strings-graph-strings-ts)
called by: [validateGraph](39-Anatomy.GovLab-Patterns#file-patterns-core-validators-graph-validator-ts)

checkReachable:83
**relay** · `in 1` · `out 2`
calls: [deadNode](39-Anatomy.GovLab-Patterns#file-patterns-configuration-strings-graph-strings-ts), [orphanNode](39-Anatomy.GovLab-Patterns#file-patterns-configuration-strings-graph-strings-ts)
called by: [validateGraph](39-Anatomy.GovLab-Patterns#file-patterns-core-validators-graph-validator-ts)

walk:50
**relay** · `in 1` · `out 1`
calls: [effectCycle](39-Anatomy.GovLab-Patterns#file-patterns-configuration-strings-graph-strings-ts)
called by: [checkAcyclic](39-Anatomy.GovLab-Patterns#file-patterns-core-validators-graph-validator-ts)

checkAcyclic:65
**relay** · `in 1` · `out 1`
calls: [walk](39-Anatomy.GovLab-Patterns#file-patterns-core-validators-graph-validator-ts)
called by: [validateGraph](39-Anatomy.GovLab-Patterns#file-patterns-core-validators-graph-validator-ts)

indexNodes:26
**entry** · `in 0` · `out 1`
calls: [producedTwice](39-Anatomy.GovLab-Patterns#file-patterns-configuration-strings-graph-strings-ts)
called by: none

GraphError:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

constructor:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WalkState:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

state:66
**isolated** · `in 0` · `out 0`
calls: none
called by: none

upstream:75
**isolated** · `in 0` · `out 0`
calls: none
called by: none

consumed:84
**isolated** · `in 0` · `out 0`
calls: none
called by: none

index:96
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 328 steps

### Syntax kinds

identifier 140

property_identifier 46

arguments 40

member_expression 40

call_expression 29

statement_block 24

type_identifier 23

type_annotation 23

### Once only

program 1

class_declaration 1

class_heritage 1

extends_clause 1

class_body 1

method_definition 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.058c3c21fc6405af43ec1d3daf91040cdeffb0927c8b4e47cbe44d12ec061821.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [validators](#folder-patterns-core-validators)

## markup.validator.ts

- Subject: markup
- Concern: validator
- Layer: processing

### Stats

Files 1

Lines of code 23

Blank lines 3

Bytes 982

Definitions 8

Exported 4

Callable 2

Call edges 1

isolated flow 7

relay flow 1

Findings no anomalies

assertHardened:21
**relay** · `in 1` · `out 1`
calls: [unsafeSvg](39-Anatomy.GovLab-Patterns#file-patterns-configuration-strings-markup-strings-ts)
called by: [guarded](39-Anatomy.GovLab-Patterns#file-patterns-core-coordinators-page-coordinator-ts)

VIEWBOX_MARKER:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SVG_OPEN:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SVG_CLOSE:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ISSUE_JOIN:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

hardenIssues:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lower:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

issues:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 104 steps

### Syntax kinds

identifier 44

arguments 14

call_expression 13

member_expression 12

property_identifier 12

lexical_declaration 9

variable_declarator 9

string 6

### Once only

program 1

array_type 1

arrow_function 1

return_statement 1

number 1

throw_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.1b228f2b6ac7e47c74351713882a5555c05637ec75b51f85ce457bccd18fd670.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [validators](#folder-patterns-core-validators)

## report.validator.ts

- Subject: report
- Concern: validator
- Layer: processing

### Stats

Files 1

Lines of code 22

Blank lines 4

Bytes 1067

Definitions 4

Exported 3

Callable 4

Call edges 3

leaf flow 2

relay flow 2

Findings no anomalies

currentText:6
**leaf** · `in 2` · `out 0`
calls: none
called by: [artifactDrift](39-Anatomy.GovLab-Patterns#file-patterns-core-validators-report-validator-ts), [checkHexMaster](39-Anatomy.GovLab-Patterns#file-patterns-core-validators-report-validator-ts)

checkHexMaster:21
**relay** · `in 1` · `out 2`
calls: [buildMasterFindings](39-Anatomy.GovLab-Patterns#file-patterns-core-formatters-report-formatter-ts), [currentText](39-Anatomy.GovLab-Patterns#file-patterns-core-validators-report-validator-ts)
called by: [masterOk](39-Anatomy.GovLab-Patterns#file-patterns-runtime-entrypoints-report-entrypoint-ts)

artifactDrift:10
**relay** · `in 1` · `out 1`
calls: [currentText](39-Anatomy.GovLab-Patterns#file-patterns-core-validators-report-validator-ts)
called by: [probeModule](39-Anatomy.GovLab-Patterns#file-patterns-core-coordinators-report-coordinator-ts)

artifactsEqual:14
**leaf** · `in 1` · `out 0`
calls: none
called by: [reattempt](39-Anatomy.GovLab-Patterns#file-patterns-core-coordinators-report-coordinator-ts)

the file's walk 105 steps

### Syntax kinds

identifier 44

call_expression 14

arguments 14

predefined_type 13

type_annotation 11

member_expression 10

property_identifier 10

required_parameter 9

### Once only

program 1

ternary_expression 1

optional_chain 1

readonly_type 1

array_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.4c5afc243dc32b5b0c1d567466b14801e1c08c045f6b3afc66779c0a08d4dfa0.generated.txt)

[root](#folder-patterns) [core](#folder-patterns-core) [validators](#folder-patterns-core-validators)

## schema.validator.ts

- Subject: schema
- Concern: validator
- Layer: processing

### Stats

Files 1

Lines of code 67

Blank lines 6

Bytes 2584

Definitions 11

Exported 5

Callable 5

Call edges 12

isolated flow 6

entry flow 2

leaf flow 2

relay flow 1

Findings no anomalies

sortedList:25
**leaf** · `in 2` · `out 0`
calls: none
called by: [validateMapping](39-Anatomy.GovLab-Patterns#file-patterns-core-validators-schema-validator-ts), [validateRecord](39-Anatomy.GovLab-Patterns#file-patterns-core-validators-schema-validator-ts)

validateField:29
**relay** · `in 1` · `out 5`
calls: [kindMismatch](39-Anatomy.GovLab-Patterns#file-patterns-configuration-strings-schema-strings-ts), [primitiveMismatch](39-Anatomy.GovLab-Patterns#file-patterns-configuration-strings-schema-strings-ts), [requiredField](39-Anatomy.GovLab-Patterns#file-patterns-configuration-strings-schema-strings-ts), [isBlank](39-Anatomy.GovLab-Patterns#file-patterns-core-classifiers-schema-classifier-ts), [scalarMatches](39-Anatomy.GovLab-Patterns#file-patterns-core-validators-schema-validator-ts)
called by: [validateRecord](39-Anatomy.GovLab-Patterns#file-patterns-core-validators-schema-validator-ts)

scalarMatches:21
**leaf** · `in 1` · `out 0`
calls: none
called by: [validateField](39-Anatomy.GovLab-Patterns#file-patterns-core-validators-schema-validator-ts)

validateRecord:46
**entry** · `in 0` · `out 5`
calls: [notAnObject](39-Anatomy.GovLab-Patterns#file-patterns-configuration-strings-schema-strings-ts), [unknownRecordFields](39-Anatomy.GovLab-Patterns#file-patterns-configuration-strings-schema-strings-ts), [isRecord](39-Anatomy.GovLab-Patterns#file-patterns-core-predicates-record-predicate-ts), [sortedList](39-Anatomy.GovLab-Patterns#file-patterns-core-validators-schema-validator-ts), [validateField](39-Anatomy.GovLab-Patterns#file-patterns-core-validators-schema-validator-ts)
called by: none

validateMapping:64
**entry** · `in 0` · `out 2`
calls: [unknownMappingFields](39-Anatomy.GovLab-Patterns#file-patterns-configuration-strings-schema-strings-ts), [sortedList](39-Anatomy.GovLab-Patterns#file-patterns-core-validators-schema-validator-ts)
called by: none

ACCEPTED:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

value:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

kind:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

allowed:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fields:68
**isolated** · `in 0` · `out 0`
calls: none
called by: none

unknown:69
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 270 steps

### Syntax kinds

identifier 117

arguments 38

property_identifier 30

call_expression 26

member_expression 26

type_annotation 15

required_parameter 15

predefined_type 14

### Once only

program 1

object 1

union_type 1

literal_type 1

for_in_statement 1

expression_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.733a1deb06a5b55c1de32e62c908f572a9f2d327aad7e2561c3dfe52875c2bfc.generated.txt)

[root](#folder-patterns)

## runtime

A **container** holding **3** files, **322** lines of code, **67** definitions and **39** call edges.

### Stats

Files 3

Lines of code 322

Blank lines 29

Bytes 15134

Definitions 67

Exported 0

Callable 22

Call edges 39

isolated flow 46

entry flow 9

relay flow 8

leaf flow 4

Findings no anomalies

the folder's walk 1414 steps

### Folders

[entrypoints](#folder-patterns-runtime-entrypoints)

A **concern** on the **runtime** layer holding **3** files, **322** lines of code, **67** definitions and **39** call edges.

[root](#folder-patterns) [runtime](#folder-patterns-runtime)

## entrypoints

A **concern** on the **runtime** layer holding **3** files, **322** lines of code, **67** definitions and **39** call edges.

### Stats

Files 3

Lines of code 322

Blank lines 29

Bytes 15134

Definitions 67

Exported 0

Callable 22

Call edges 39

isolated flow 46

entry flow 9

relay flow 8

leaf flow 4

Findings no anomalies

### Files

[axis.entrypoint.ts](#file-patterns-runtime-entrypoints-axis-entrypoint-ts)

- Subject: axis
- Concern: entrypoint
- Layer: runtime
- 22 lines of code
- 5 definitions
- 0 call edges

[pattern.entrypoint.ts](#file-patterns-runtime-entrypoints-pattern-entrypoint-ts)

- Subject: pattern
- Concern: entrypoint
- Layer: runtime
- 161 lines of code
- 29 definitions
- 10 call edges

[report.entrypoint.ts](#file-patterns-runtime-entrypoints-report-entrypoint-ts)

- Subject: report
- Concern: entrypoint
- Layer: runtime
- 139 lines of code
- 33 definitions
- 29 call edges

[root](#folder-patterns) [runtime](#folder-patterns-runtime) [entrypoints](#folder-patterns-runtime-entrypoints)

## axis.entrypoint.ts

- Subject: axis
- Concern: entrypoint
- Layer: runtime

### Stats

Files 1

Lines of code 22

Blank lines 2

Bytes 1201

Definitions 5

Exported 0

Callable 0

Call edges 0

isolated flow 5

Findings no anomalies

vocabulary:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lists:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

text:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

target:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

counts:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 92 steps

### Syntax kinds

identifier 43

string_fragment 19

string 16

member_expression 14

property_identifier 14

call_expression 13

arguments 13

import_statement 8

### Once only

program 1

type_annotation 1

parenthesized_type 1

tuple_type 1

await_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.3f9abf97cd25c18f5fd16adc7581ca612f6882f1830a4c8dbe5b6d7cde86df57.generated.txt)

[root](#folder-patterns) [runtime](#folder-patterns-runtime) [entrypoints](#folder-patterns-runtime-entrypoints)

## pattern.entrypoint.ts

- Subject: pattern
- Concern: entrypoint
- Layer: runtime

### Stats

Files 1

Lines of code 161

Blank lines 12

Bytes 7080

Definitions 29

Exported 0

Callable 8

Call edges 10

isolated flow 22

entry flow 3

leaf flow 2

relay flow 2

Findings no anomalies

assertRepresentable:64
**relay** · `in 1` · `out 3`
calls: [analyzeRefusal](39-Anatomy.GovLab-Patterns#file-patterns-configuration-strings-pattern-strings-ts), [inferMapping](39-Anatomy.GovLab-Patterns#file-patterns-core-resolvers-representation-resolver-ts), [unrepresentable](39-Anatomy.GovLab-Patterns#file-patterns-core-resolvers-representation-resolver-ts)
called by: [analyzeCommand](39-Anatomy.GovLab-Patterns#file-patterns-runtime-entrypoints-pattern-entrypoint-ts)

streamWindows:80
**relay** · `in 1` · `out 2`
calls: [windowWrote](39-Anatomy.GovLab-Patterns#file-patterns-configuration-strings-pattern-strings-ts), [windowedReports](39-Anatomy.GovLab-Patterns#file-patterns-core-pipelines-snapshot-pipeline-ts)
called by: [analyzeCommand](39-Anatomy.GovLab-Patterns#file-patterns-runtime-entrypoints-pattern-entrypoint-ts)

jsonText:36
**leaf** · `in 1` · `out 0`
calls: none
called by: [writeOrEmit](39-Anatomy.GovLab-Patterns#file-patterns-runtime-entrypoints-pattern-entrypoint-ts)

loadMapping:48
**leaf** · `in 1` · `out 0`
calls: none
called by: [analyzeOptions](39-Anatomy.GovLab-Patterns#file-patterns-runtime-entrypoints-pattern-entrypoint-ts)

analyzeCommand:95
**entry** · `in 0` · `out 3`
calls: [analyzeWrote](39-Anatomy.GovLab-Patterns#file-patterns-configuration-strings-pattern-strings-ts), [assertRepresentable](39-Anatomy.GovLab-Patterns#file-patterns-runtime-entrypoints-pattern-entrypoint-ts), [streamWindows](39-Anatomy.GovLab-Patterns#file-patterns-runtime-entrypoints-pattern-entrypoint-ts)
called by: none

writeOrEmit:40
**entry** · `in 0` · `out 1`
calls: [jsonText](39-Anatomy.GovLab-Patterns#file-patterns-runtime-entrypoints-pattern-entrypoint-ts)
called by: none

analyzeOptions:59
**entry** · `in 0` · `out 1`
calls: [loadMapping](39-Anatomy.GovLab-Patterns#file-patterns-runtime-entrypoints-pattern-entrypoint-ts)
called by: none

Command:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

readJson:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parsed:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

entries:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

mappingPath:60
**isolated** · `in 0` · `out 0`
calls: none
called by: none

file:88
**isolated** · `in 0` · `out 0`
calls: none
called by: none

options:97
**isolated** · `in 0` · `out 0`
calls: none
called by: none

window:99
**isolated** · `in 0` · `out 0`
calls: none
called by: none

output:103
**isolated** · `in 0` · `out 0`
calls: none
called by: none

result:104
**isolated** · `in 0` · `out 0`
calls: none
called by: none

COMMAND_TABLE:109
**isolated** · `in 0` · `out 0`
calls: none
called by: none

mapping:121
**isolated** · `in 0` · `out 0`
calls: none
called by: none

count:134
**isolated** · `in 0` · `out 0`
calls: none
called by: none

seed:135
**isolated** · `in 0` · `out 0`
calls: none
called by: none

synthesized:136
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ records, floatFields }:143
**isolated** · `in 0` · `out 0`
calls: none
called by: none

schemaPath:144
**isolated** · `in 0` · `out 0`
calls: none
called by: none

schema:145
**isolated** · `in 0` · `out 0`
calls: none
called by: none

verdict:150
**isolated** · `in 0` · `out 0`
calls: none
called by: none

argv:156
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[operation = "", source = ""]: 157

**isolated** · `in 0` · `out 0`
calls: none
called by: none

command:158
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 634 steps

### Syntax kinds

identifier 296

arguments 77

call_expression 74

property_identifier 62

member_expression 57

import_specifier 33

lexical_declaration 33

variable_declarator 33

### Once only

program 1

type_alias_declaration 1

function_type 1

null 1

union_type 1

literal_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.589d8f3f4bde6ab84f4fbd574ff3df500a3c4bc3384438f1ea5f3d2ee9b05dac.generated.txt)

[root](#folder-patterns) [runtime](#folder-patterns-runtime) [entrypoints](#folder-patterns-runtime-entrypoints)

## report.entrypoint.ts

- Subject: report
- Concern: entrypoint
- Layer: runtime

### Stats

Files 1

Lines of code 139

Blank lines 15

Bytes 6853

Definitions 33

Exported 0

Callable 14

Call edges 29

isolated flow 19

entry flow 6

relay flow 6

leaf flow 2

Findings no anomalies

titleOf:42
**relay** · `in 4` · `out 1`
calls: [titleFor](39-Anatomy.GovLab-Patterns#file-patterns-core-resolvers-package-resolver-ts)
called by: [knownSlugs](39-Anatomy.GovLab-Patterns#file-patterns-runtime-entrypoints-report-entrypoint-ts), [svgUnits](39-Anatomy.GovLab-Patterns#file-patterns-runtime-entrypoints-report-entrypoint-ts), [titles](39-Anatomy.GovLab-Patterns#file-patterns-runtime-entrypoints-report-entrypoint-ts), [writeModule](39-Anatomy.GovLab-Patterns#file-patterns-runtime-entrypoints-report-entrypoint-ts)

writeModule:76
**relay** · `in 2` · `out 3`
calls: [moduleWritten](39-Anatomy.GovLab-Patterns#file-patterns-configuration-strings-report-strings-ts), [persistArtifacts](39-Anatomy.GovLab-Patterns#file-patterns-core-persistence-report-persistence-ts), [titleOf](39-Anatomy.GovLab-Patterns#file-patterns-runtime-entrypoints-report-entrypoint-ts)
called by: [runOne](39-Anatomy.GovLab-Patterns#file-patterns-runtime-entrypoints-report-entrypoint-ts), [writeAll](39-Anatomy.GovLab-Patterns#file-patterns-runtime-entrypoints-report-entrypoint-ts)

svgUnits:64
**relay** · `in 2` · `out 1`
calls: [titleOf](39-Anatomy.GovLab-Patterns#file-patterns-runtime-entrypoints-report-entrypoint-ts)
called by: [writeAll](39-Anatomy.GovLab-Patterns#file-patterns-runtime-entrypoints-report-entrypoint-ts), [writeSvgs](39-Anatomy.GovLab-Patterns#file-patterns-runtime-entrypoints-report-entrypoint-ts)

knownSlugs:68
**relay** · `in 2` · `out 1`
calls: [titleOf](39-Anatomy.GovLab-Patterns#file-patterns-runtime-entrypoints-report-entrypoint-ts)
called by: [writeAll](39-Anatomy.GovLab-Patterns#file-patterns-runtime-entrypoints-report-entrypoint-ts), [writeSvgs](39-Anatomy.GovLab-Patterns#file-patterns-runtime-entrypoints-report-entrypoint-ts)

titles:72
**relay** · `in 2` · `out 1`
calls: [titleOf](39-Anatomy.GovLab-Patterns#file-patterns-runtime-entrypoints-report-entrypoint-ts)
called by: [writeAll](39-Anatomy.GovLab-Patterns#file-patterns-runtime-entrypoints-report-entrypoint-ts), [writeMaster](39-Anatomy.GovLab-Patterns#file-patterns-runtime-entrypoints-report-entrypoint-ts)

artifactsFor:53
**leaf** · `in 2` · `out 0`
calls: none
called by: [generate](39-Anatomy.GovLab-Patterns#file-patterns-runtime-entrypoints-report-entrypoint-ts), [generate](39-Anatomy.GovLab-Patterns#file-patterns-runtime-entrypoints-report-entrypoint-ts)

writeAll:83
**relay** · `in 1` · `out 9`
calls: [writeSummary](39-Anatomy.GovLab-Patterns#file-patterns-configuration-strings-report-strings-ts), [hexArtifactsExist](39-Anatomy.GovLab-Patterns#file-patterns-core-caches-report-cache-ts), [writeHexMaster](39-Anatomy.GovLab-Patterns#file-patterns-core-persistence-report-persistence-ts), [writeSvgCollection](39-Anatomy.GovLab-Patterns#file-patterns-core-persistence-report-persistence-ts), [knownSlugs](39-Anatomy.GovLab-Patterns#file-patterns-runtime-entrypoints-report-entrypoint-ts), [pool](39-Anatomy.GovLab-Patterns#file-patterns-runtime-entrypoints-report-entrypoint-ts), [svgUnits](39-Anatomy.GovLab-Patterns#file-patterns-runtime-entrypoints-report-entrypoint-ts), [titles](39-Anatomy.GovLab-Patterns#file-patterns-runtime-entrypoints-report-entrypoint-ts), [writeModule](39-Anatomy.GovLab-Patterns#file-patterns-runtime-entrypoints-report-entrypoint-ts)
called by: [runAll](39-Anatomy.GovLab-Patterns#file-patterns-runtime-entrypoints-report-entrypoint-ts)

pool:46
**leaf** · `in 1` · `out 0`
calls: none
called by: [writeAll](39-Anatomy.GovLab-Patterns#file-patterns-runtime-entrypoints-report-entrypoint-ts)

writeSvgs:122
**entry** · `in 0` · `out 3`
calls: [writeSvgCollection](39-Anatomy.GovLab-Patterns#file-patterns-core-persistence-report-persistence-ts), [knownSlugs](39-Anatomy.GovLab-Patterns#file-patterns-runtime-entrypoints-report-entrypoint-ts), [svgUnits](39-Anatomy.GovLab-Patterns#file-patterns-runtime-entrypoints-report-entrypoint-ts)
called by: none

runOne:128
**entry** · `in 0` · `out 3`
calls: [healNote](39-Anatomy.GovLab-Patterns#file-patterns-configuration-strings-report-strings-ts), [moduleDrift](39-Anatomy.GovLab-Patterns#file-patterns-configuration-strings-report-strings-ts), [writeModule](39-Anatomy.GovLab-Patterns#file-patterns-runtime-entrypoints-report-entrypoint-ts)
called by: none

runAll:100
**entry** · `in 0` · `out 2`
calls: [runHexCheck](39-Anatomy.GovLab-Patterns#file-patterns-core-coordinators-report-coordinator-ts), [writeAll](39-Anatomy.GovLab-Patterns#file-patterns-runtime-entrypoints-report-entrypoint-ts)
called by: none

writeMaster:119
**entry** · `in 0` · `out 2`
calls: [writeHexMaster](39-Anatomy.GovLab-Patterns#file-patterns-core-persistence-report-persistence-ts), [titles](39-Anatomy.GovLab-Patterns#file-patterns-runtime-entrypoints-report-entrypoint-ts)
called by: none

generate:136
**entry** · `in 0` · `out 2`
calls: [artifactsFor](39-Anatomy.GovLab-Patterns#file-patterns-runtime-entrypoints-report-entrypoint-ts), [artifactsFor](39-Anatomy.GovLab-Patterns#file-patterns-runtime-entrypoints-report-entrypoint-ts)
called by: none

masterOk:112
**entry** · `in 0` · `out 1`
calls: [checkHexMaster](39-Anatomy.GovLab-Patterns#file-patterns-core-validators-report-validator-ts)
called by: none

argv:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ignored:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

markers:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pruned:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

masterPath:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

cache:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

scope:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ built, title }:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

artifacts:55
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ artifacts, svgs }:77
**isolated** · `in 0` · `out 0`
calls: none
called by: none

svgs:84
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fanIn:86
**isolated** · `in 0` · `out 0`
calls: none
called by: none

files:87
**isolated** · `in 0` · `out 0`
calls: none
called by: none

key:88
**isolated** · `in 0` · `out 0`
calls: none
called by: none

modules:101
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ctx:129
**isolated** · `in 0` · `out 0`
calls: none
called by: none

result:134
**isolated** · `in 0` · `out 0`
calls: none
called by: none

check:149
**isolated** · `in 0` · `out 0`
calls: none
called by: none

target:150
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 688 steps

### Syntax kinds

identifier 313

arguments 90

call_expression 87

property_identifier 70

member_expression 51

import_specifier 48

string_fragment 32

string 31

### Once only

program 1

function_type 1

tuple_type 1

assignment_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.412033f27381936c8f4aa4c271dea813ce6e44a619f047a0205eabd17a562185.generated.txt)

[root](#folder-patterns)

## types

A **container** holding **16** files, **696** lines of code, **116** definitions and **0** call edges.

### Stats

Files 16

Lines of code 696

Blank lines 109

Bytes 17709

Definitions 116

Exported 116

Callable 0

Call edges 0

isolated flow 116

Findings no anomalies

the folder's walk 1021 steps

### Files

[axis.types.ts](#file-patterns-types-axis-types-ts)

- Subject: axis
- Concern: types
- Layer: infrastructure
- 24 lines of code
- 7 definitions
- 0 call edges

[baseline.types.ts](#file-patterns-types-baseline-types-ts)

- Subject: baseline
- Concern: types
- Layer: infrastructure
- 20 lines of code
- 4 definitions
- 0 call edges

[code.types.ts](#file-patterns-types-code-types-ts)

- Subject: code
- Concern: types
- Layer: infrastructure
- 91 lines of code
- 14 definitions
- 0 call edges

[finding.types.ts](#file-patterns-types-finding-types-ts)

- Subject: finding
- Concern: types
- Layer: infrastructure
- 43 lines of code
- 6 definitions
- 0 call edges

[graph.types.ts](#file-patterns-types-graph-types-ts)

- Subject: graph
- Concern: types
- Layer: infrastructure
- 13 lines of code
- 3 definitions
- 0 call edges

[information.types.ts](#file-patterns-types-information-types-ts)

- Subject: information
- Concern: types
- Layer: infrastructure
- 4 lines of code
- 1 definitions
- 0 call edges

[operation.types.ts](#file-patterns-types-operation-types-ts)

- Subject: operation
- Concern: types
- Layer: infrastructure
- 20 lines of code
- 4 definitions
- 0 call edges

[package.types.ts](#file-patterns-types-package-types-ts)

- Subject: package
- Concern: types
- Layer: infrastructure
- 45 lines of code
- 8 definitions
- 0 call edges

[page.types.ts](#file-patterns-types-page-types-ts)

- Subject: page
- Concern: types
- Layer: infrastructure
- 55 lines of code
- 8 definitions
- 0 call edges

[pattern.types.ts](#file-patterns-types-pattern-types-ts)

- Subject: pattern
- Concern: types
- Layer: infrastructure
- 18 lines of code
- 5 definitions
- 0 call edges

[record.types.ts](#file-patterns-types-record-types-ts)

- Subject: record
- Concern: types
- Layer: infrastructure
- 40 lines of code
- 8 definitions
- 0 call edges

[report.types.ts](#file-patterns-types-report-types-ts)

- Subject: report
- Concern: types
- Layer: infrastructure
- 128 lines of code
- 18 definitions
- 0 call edges

[representation.types.ts](#file-patterns-types-representation-types-ts)

- Subject: representation
- Concern: types
- Layer: infrastructure
- 130 lines of code
- 16 definitions
- 0 call edges

[schema.types.ts](#file-patterns-types-schema-types-ts)

- Subject: schema
- Concern: types
- Layer: infrastructure
- 10 lines of code
- 3 definitions
- 0 call edges

[seed.types.ts](#file-patterns-types-seed-types-ts)

- Subject: seed
- Concern: types
- Layer: infrastructure
- 3 lines of code
- 1 definitions
- 0 call edges

[walk.types.ts](#file-patterns-types-walk-types-ts)

- Subject: walk
- Concern: types
- Layer: infrastructure
- 52 lines of code
- 10 definitions
- 0 call edges

[root](#folder-patterns) [types](#folder-patterns-types)

## axis.types.ts

- Subject: axis
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 24

Blank lines 7

Bytes 764

Definitions 7

Exported 7

Callable 0

Call edges 0

isolated flow 7

Findings no anomalies

OntologyTag:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

AnalysisTag:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RepresentationTag:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ReasoningRung:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MathType:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Coordinate:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CoordinateInput:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 41 steps

### Syntax kinds

type_identifier 11

identifier 10

predefined_type 9

property_signature 8

property_identifier 8

type_annotation 8

export_statement 7

import_specifier 5

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

string 1

string_fragment 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.ae6c8dea0c33930795be6b027fcd850828af4de5c9951f0dc0c2b49650148ee3.generated.txt)

[root](#folder-patterns) [types](#folder-patterns-types)

## baseline.types.ts

- Subject: baseline
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 20

Blank lines 3

Bytes 402

Definitions 4

Exported 4

Callable 0

Call edges 0

isolated flow 4

Findings no anomalies

Significance:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Transition:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Uniformity:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Marginals:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 22 steps

### Syntax kinds

predefined_type 14

property_signature 12

property_identifier 12

type_annotation 12

type_identifier 6

export_statement 4

interface_declaration 4

interface_body 4

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.c69aa0d5932601b52ec03a8320464e18a12fd9146c2f514d9a022e4d010ff87b.generated.txt)

[root](#folder-patterns) [types](#folder-patterns-types)

## code.types.ts

- Subject: code
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 91

Blank lines 13

Bytes 1868

Definitions 14

Exported 14

Callable 0

Call edges 0

isolated flow 14

Findings no anomalies

CodeSymbol:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ImportBinding:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

IngestFile:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ModuleUnit:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SymbolStat:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TypeStat:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CodeInsight:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Distribution:58
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CallEdge:63
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ExternalCall:70
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CodeGraph:77
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CodeFinding:82
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DiagnoseInput:95
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ModuleEdge:101
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 105 steps

### Syntax kinds

property_signature 63

property_identifier 63

type_annotation 63

predefined_type 54

type_identifier 28

export_statement 14

interface_declaration 14

interface_body 14

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.6a87a6ed54f42b554a4c886a791d74493a89d59f6f5fd7b11ae08eb20f6b4512.generated.txt)

[root](#folder-patterns) [types](#folder-patterns-types)

## finding.types.ts

- Subject: finding
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 43

Blank lines 6

Bytes 1131

Definitions 6

Exported 6

Callable 0

Call edges 0

isolated flow 6

Findings no anomalies

Narrative:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FindingSignificance:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Prediction:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Finding:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FindingInput:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ExplanationSpec:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 60 steps

### Syntax kinds

property_signature 29

property_identifier 29

type_annotation 29

predefined_type 24

type_identifier 21

export_statement 6

interface_declaration 6

interface_body 6

### Once only

program 1

extends_type_clause 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.fd073fc5c402a5aa3c459d9aa3cea1c4f8fe680b0eaa1b58d040225c5c037bf3.generated.txt)

[root](#folder-patterns) [types](#folder-patterns-types)

## graph.types.ts

- Subject: graph
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 13

Blank lines 3

Bytes 338

Definitions 3

Exported 3

Callable 0

Call edges 0

isolated flow 3

Findings no anomalies

NodeKind:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Node:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GraphDict:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 18 steps

### Syntax kinds

property_signature 7

property_identifier 7

type_annotation 7

type_identifier 6

string 4

string_fragment 4

predefined_type 4

export_statement 3

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

identifier 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.fddfcf2a5b3a3a7e85071ae9ea7ba253e1fa7300145eeda71e28c77369479263.generated.txt)

[root](#folder-patterns) [types](#folder-patterns-types)

## information.types.ts

- Subject: information
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 4

Blank lines 0

Bytes 112

Definitions 1

Exported 1

Callable 0

Call edges 0

isolated flow 1

Findings no anomalies

Compressibility:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 8 steps

### Syntax kinds

type_annotation 3

predefined_type 3

property_signature 2

property_identifier 2

function_type 2

formal_parameters 2

program 1

export_statement 1

### Once only

program 1

export_statement 1

interface_declaration 1

type_identifier 1

interface_body 1

required_parameter 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.6202df89fb62653ad5cb98db8586889f1b7bf071665ec4982fdc718df06fedde.generated.txt)

[root](#folder-patterns) [types](#folder-patterns-types)

## operation.types.ts

- Subject: operation
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 20

Blank lines 4

Bytes 641

Definitions 4

Exported 4

Callable 0

Call edges 0

isolated flow 4

Findings no anomalies

Intervention:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

InterventionResult:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BridgeConfig:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

InterventionBridge:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 44 steps

### Syntax kinds

type_identifier 15

type_annotation 15

property_signature 11

property_identifier 11

predefined_type 6

identifier 5

export_statement 4

interface_declaration 4

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

string 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.5ce19e66a2a5e5122b16118ecdeb1e84daccabcf48892ac79ce9ffa98ce5fa1c.generated.txt)

[root](#folder-patterns) [types](#folder-patterns-types)

## package.types.ts

- Subject: package
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 45

Blank lines 8

Bytes 1238

Definitions 8

Exported 8

Callable 0

Call edges 0

isolated flow 8

Findings no anomalies

Pruned:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FileEntry:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ModuleBuild:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BuiltModule:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RepoContext:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ModuleScope:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ModuleReportBuild:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DirScan:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 75 steps

### Syntax kinds

type_annotation 28

type_identifier 27

predefined_type 27

property_signature 27

property_identifier 27

array_type 11

generic_type 9

type_arguments 9

### Once only

program 1

type_alias_declaration 1

function_type 1

formal_parameters 1

required_parameter 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.970eff5d855740da4fa1dc4dbb4815de6bf5ea921d2f3bc3c4806c0624175e48.generated.txt)

[root](#folder-patterns) [types](#folder-patterns-types)

## page.types.ts

- Subject: page
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 55

Blank lines 8

Bytes 1385

Definitions 8

Exported 8

Callable 0

Call edges 0

isolated flow 8

Findings no anomalies

TreeLeaf:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TreeGroup:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TreeNode:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HexPage:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RenderContext:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Nested:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PageParts:48
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PageOutput:56
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 92 steps

### Syntax kinds

property_signature 36

property_identifier 36

type_annotation 36

type_identifier 28

predefined_type 20

import_specifier 10

identifier 10

array_type 10

### Once only

program 1

type_alias_declaration 1

union_type 1

readonly_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.208b22d03bc6da0ac0d7bcfe78c0bbb2a072240efb22ab9af2e64e97cb1457de.generated.txt)

[root](#folder-patterns) [types](#folder-patterns-types)

## pattern.types.ts

- Subject: pattern
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 18

Blank lines 4

Bytes 506

Definitions 5

Exported 5

Callable 0

Call edges 0

isolated flow 5

Findings no anomalies

Logger:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FaceContext:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PatternFaceDefinition:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GovlabPatternsOptions:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GovlabPatterns:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 39 steps

### Syntax kinds

type_annotation 13

type_identifier 11

predefined_type 11

property_signature 8

property_identifier 8

export_statement 5

interface_declaration 5

interface_body 5

### Once only

program 1

optional_parameter 1

type_parameters 1

type_parameter 1

default_type 1

generic_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.c39e2c1f4ccef0ac36ac65e8bde97b6fe3f8c4f6210a903d15a14221408acef5.generated.txt)

[root](#folder-patterns) [types](#folder-patterns-types)

## record.types.ts

- Subject: record
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 40

Blank lines 8

Bytes 1133

Definitions 8

Exported 8

Callable 0

Call edges 0

isolated flow 8

Findings no anomalies

LoadedData:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

AnalyzeOptions:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SynthesizeOptions:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

AnalyzeResult:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Coverage:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

AnalyzeReport:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FieldOutput:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WindowSnapshot:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 65 steps

### Syntax kinds

property_signature 25

property_identifier 25

type_annotation 25

type_identifier 22

predefined_type 14

array_type 10

export_statement 8

interface_declaration 8

### Once only

program 1

readonly_type 1

extends_type_clause 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.ab4cdff6861c6456f236c7c2222fd39089b922377fcf50121e38c7e2c12e726a.generated.txt)

[root](#folder-patterns) [types](#folder-patterns-types)

## report.types.ts

- Subject: report
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 128

Blank lines 18

Bytes 3385

Definitions 18

Exported 18

Callable 0

Call edges 0

isolated flow 18

Findings no anomalies

DefinitionRecord:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ReportMetrics:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Crumb:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NestedChild:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ReportPage:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ModuleReport:59
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PageRender:69
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MetricScope:86
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ModuleFindings:93
**isolated** · `in 0` · `out 0`
calls: none
called by: none

AnalysisModel:98
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HealState:105
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ModuleArtifacts:107
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DriftProbe:113
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HealResult:117
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HealOps:123
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CheckOps:129
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ModuleSvgs:138
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ModuleTitle:143
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 208 steps

### Syntax kinds

type_annotation 99

property_signature 91

property_identifier 91

predefined_type 80

type_identifier 61

array_type 24

export_statement 18

interface_declaration 17

### Once only

program 1

null 1

type_alias_declaration 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.e0f42411cf9f3a20af85c33b804177155d83ebe11c4c4c72491d0803d18a0d60.generated.txt)

[root](#folder-patterns) [types](#folder-patterns-types)

## representation.types.ts

- Subject: representation
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 130

Blank lines 16

Bytes 3378

Definitions 16

Exported 16

Callable 0

Call edges 0

isolated flow 16

Findings no anomalies

Accumulator:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RepresentationRuntime:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RepresentationDefinition:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DriftContext:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LiftContext:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NumericBounds:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

OutlierContext:42
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Temporal:48
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DistributionSummary:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

VectorSummary:71
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SequenceSummary:82
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GridSummary:97
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TreeSummary:105
**isolated** · `in 0` · `out 0`
calls: none
called by: none

OrderedStats:118
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Composition:124
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GraphSummary:129
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 169 steps

### Syntax kinds

predefined_type 112

type_annotation 99

property_signature 94

property_identifier 94

type_identifier 30

array_type 26

tuple_type 20

export_statement 16

### Once only

program 1

type_parameters 1

type_parameter 1

generic_type 1

type_arguments 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.28bc1ec5063c06783ff8eff8d21a462e294d835c2d879d8a5707d7e0e8f3ad33.generated.txt)

[root](#folder-patterns) [types](#folder-patterns-types)

## schema.types.ts

- Subject: schema
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 10

Blank lines 2

Bytes 323

Definitions 3

Exported 3

Callable 0

Call edges 0

isolated flow 3

Findings no anomalies

Kind:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Primitive:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FieldSchema:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 14 steps

### Syntax kinds

literal_type 10

union_type 8

string 8

string_fragment 8

property_signature 6

property_identifier 6

type_annotation 6

type_identifier 5

### Once only

program 1

interface_declaration 1

interface_body 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.f3580ceb2bafaef873a93f46a18e36a18c6e68add370d3e7dce00d1d062a1521.generated.txt)

[root](#folder-patterns) [types](#folder-patterns-types)

## seed.types.ts

- Subject: seed
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 3

Blank lines 0

Bytes 49

Definitions 1

Exported 1

Callable 0

Call edges 0

isolated flow 1

Findings no anomalies

Rng:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 4 steps

### Syntax kinds

program 1

export_statement 1

interface_declaration 1

type_identifier 1

interface_body 1

property_signature 1

property_identifier 1

type_annotation 1

### Once only

program 1

export_statement 1

interface_declaration 1

type_identifier 1

interface_body 1

property_signature 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.9a21d147721add68687a4186d4fc6b8c5b3981903d9e6bfddc491fbacaa7e594.generated.txt)

[root](#folder-patterns) [types](#folder-patterns-types)

## walk.types.ts

- Subject: walk
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 52

Blank lines 9

Bytes 1056

Definitions 10

Exported 10

Callable 0

Call edges 0

isolated flow 10

Findings no anomalies

WalkNode:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Axial:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Cell:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WalkCell:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PackedRow:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PackedCells:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Point:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HexGridOptions:48
**isolated** · `in 0` · `out 0`
calls: none
called by: none

StateRule:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LegendItem:58
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 57 steps

### Syntax kinds

predefined_type 39

property_signature 33

property_identifier 33

type_annotation 33

type_identifier 14

export_statement 10

interface_declaration 9

interface_body 9

### Once only

program 1

type_alias_declaration 1

tuple_type 1

generic_type 1

type_arguments 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.181c138389edacad50f71f43fe9b9fc43b54866e57d85a5457ae349b017af35e.generated.txt)

---

[GovLab Docs](38-Anatomy.GovLab-Docs) · [GovLab Pipeline](40-Anatomy.GovLab-Pipeline)

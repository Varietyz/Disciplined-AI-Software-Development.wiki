# GovLab Stats — Anatomy — Bane's Lab

> A member holding 72 files, 2899 lines of code, 496 definitions and 345 call edges.

Canonical: https://banes-lab.com/anatomy/stats

# The Anatomy

Source trees, walks and definitions

# GovLab Stats

[View on GitHub](https://github.com/Varietyz/Disciplined-AI-Software-Development/tree/main/infrastructure/govlab.stats)

## Files

- [root](#folder-stats)

- [configuration](#folder-stats-configuration)

- [constants](#folder-stats-configuration-constants)

- [agent.constants.ts](#file-stats-configuration-constants-agent-constants-ts)
- [code.constants.ts](#file-stats-configuration-constants-code-constants-ts)
- [config.constants.ts](#file-stats-configuration-constants-config-constants-ts)
- [document.constants.ts](#file-stats-configuration-constants-document-constants-ts)
- [metric.constants.ts](#file-stats-configuration-constants-metric-constants-ts)
- [package.constants.ts](#file-stats-configuration-constants-package-constants-ts)
- [pattern.constants.ts](#file-stats-configuration-constants-pattern-constants-ts)
- [rule.constants.ts](#file-stats-configuration-constants-rule-constants-ts)
- [site.constants.ts](#file-stats-configuration-constants-site-constants-ts)
- [source.constants.ts](#file-stats-configuration-constants-source-constants-ts)
- [taxonomy.constants.ts](#file-stats-configuration-constants-taxonomy-constants-ts)
- [vcs.constants.ts](#file-stats-configuration-constants-vcs-constants-ts)
- [strings](#folder-stats-configuration-strings)

- [metric.strings.ts](#file-stats-configuration-strings-metric-strings-ts)
- [rule.strings.ts](#file-stats-configuration-strings-rule-strings-ts)
- [core](#folder-stats-core)

- [adapters](#folder-stats-core-adapters)

- [vcs.adapter.ts](#file-stats-core-adapters-vcs-adapter-ts)
- [analyzers](#folder-stats-core-analyzers)

- [dependency.analyzer.ts](#file-stats-core-analyzers-dependency-analyzer-ts)
- [rule.analyzer.ts](#file-stats-core-analyzers-rule-analyzer-ts)
- [site.analyzer.ts](#file-stats-core-analyzers-site-analyzer-ts)
- [source.analyzer.ts](#file-stats-core-analyzers-source-analyzer-ts)
- [taxonomy.analyzer.ts](#file-stats-core-analyzers-taxonomy-analyzer-ts)
- [text.analyzer.ts](#file-stats-core-analyzers-text-analyzer-ts)
- [classifiers](#folder-stats-core-classifiers)

- [source.classifier.ts](#file-stats-core-classifiers-source-classifier-ts)
- [converters](#folder-stats-core-converters)

- [metric.converter.ts](#file-stats-core-converters-metric-converter-ts)
- [taxonomy.converter.ts](#file-stats-core-converters-taxonomy-converter-ts)
- [formatters](#folder-stats-core-formatters)

- [metric.formatter.ts](#file-stats-core-formatters-metric-formatter-ts)
- [loaders](#folder-stats-core-loaders)

- [agent.loader.ts](#file-stats-core-loaders-agent-loader-ts)
- [catalog.loader.ts](#file-stats-core-loaders-catalog-loader-ts)
- [code.loader.ts](#file-stats-core-loaders-code-loader-ts)
- [config.loader.ts](#file-stats-core-loaders-config-loader-ts)
- [data.loader.ts](#file-stats-core-loaders-data-loader-ts)
- [document.loader.ts](#file-stats-core-loaders-document-loader-ts)
- [folder.loader.ts](#file-stats-core-loaders-folder-loader-ts)
- [manifest.loader.ts](#file-stats-core-loaders-manifest-loader-ts)
- [pattern.loader.ts](#file-stats-core-loaders-pattern-loader-ts)
- [registry.loader.ts](#file-stats-core-loaders-registry-loader-ts)
- [report.loader.ts](#file-stats-core-loaders-report-loader-ts)
- [persistence](#folder-stats-core-persistence)

- [metric.persistence.ts](#file-stats-core-persistence-metric-persistence-ts)
- [predicates](#folder-stats-core-predicates)

- [record.predicate.ts](#file-stats-core-predicates-record-predicate-ts)
- [rule.predicate.ts](#file-stats-core-predicates-rule-predicate-ts)
- [source.predicate.ts](#file-stats-core-predicates-source-predicate-ts)
- [reporters](#folder-stats-core-reporters)

- [dependency.reporter.ts](#file-stats-core-reporters-dependency-reporter-ts)
- [metric.reporter.ts](#file-stats-core-reporters-metric-reporter-ts)
- [report.reporter.ts](#file-stats-core-reporters-report-reporter-ts)
- [site.reporter.ts](#file-stats-core-reporters-site-reporter-ts)
- [taxonomy.reporter.ts](#file-stats-core-reporters-taxonomy-reporter-ts)
- [validation.reporter.ts](#file-stats-core-reporters-validation-reporter-ts)
- [resolvers](#folder-stats-core-resolvers)

- [folder.resolver.ts](#file-stats-core-resolvers-folder-resolver-ts)
- [package.resolver.ts](#file-stats-core-resolvers-package-resolver-ts)
- [selectors](#folder-stats-core-selectors)

- [document.selector.ts](#file-stats-core-selectors-document-selector-ts)
- [field.selector.ts](#file-stats-core-selectors-field-selector-ts)
- [metric.selector.ts](#file-stats-core-selectors-metric-selector-ts)
- [source.selector.ts](#file-stats-core-selectors-source-selector-ts)
- [runtime](#folder-stats-runtime)

- [entrypoints](#folder-stats-runtime-entrypoints)

- [metric.entrypoint.ts](#file-stats-runtime-entrypoints-metric-entrypoint-ts)
- [types](#folder-stats-types)

- [agent.types.ts](#file-stats-types-agent-types-ts)
- [catalog.types.ts](#file-stats-types-catalog-types-ts)
- [code.types.ts](#file-stats-types-code-types-ts)
- [config.types.ts](#file-stats-types-config-types-ts)
- [dependency.types.ts](#file-stats-types-dependency-types-ts)
- [document.types.ts](#file-stats-types-document-types-ts)
- [manifest.types.ts](#file-stats-types-manifest-types-ts)
- [pattern.types.ts](#file-stats-types-pattern-types-ts)
- [report.types.ts](#file-stats-types-report-types-ts)
- [rule.types.ts](#file-stats-types-rule-types-ts)
- [site.types.ts](#file-stats-types-site-types-ts)
- [source.types.ts](#file-stats-types-source-types-ts)
- [taxonomy.types.ts](#file-stats-types-taxonomy-types-ts)
- [vcs.types.ts](#file-stats-types-vcs-types-ts)
- [_manifest.json](#file-stats-manifest-json)
- [package.json](#file-stats-package-json)
- [README.md](#file-stats-readme-md)
- [tsconfig.json](#file-stats-tsconfig-json)
- [tsconfig.base.json](#file-stats-tsconfig-base-json)

## root

A **member** holding **72** files, **2899** lines of code, **496** definitions and **345** call edges.

### Stats

Files 72

Lines of code 2899

Blank lines 324

Bytes 123340

Definitions 496

Exported 275

Callable 159

Call edges 345

isolated flow 360

relay flow 57

leaf flow 46

entry flow 33

Findings no anomalies

### Folders

[configuration](#folder-stats-configuration)

A **container** holding **14** files, **150** lines of code, **79** definitions and **0** call edges.

[core](#folder-stats-core)

A **container** holding **38** files, **2004** lines of code, **349** definitions and **345** call edges.

[runtime](#folder-stats-runtime)

A **container** holding **1** file, **71** lines of code, **10** definitions and **0** call edges.

[types](#folder-stats-types)

A **container** holding **14** files, **403** lines of code, **58** definitions and **0** call edges.

### Files

[_manifest.json](#file-stats-manifest-json)

- outside the naming grammar
- 104 lines of code
- 0 definitions
- 0 call edges

[package.json](#file-stats-package-json)

- outside the naming grammar
- 28 lines of code
- 0 definitions
- 0 call edges

[README.md](#file-stats-readme-md)

- outside the naming grammar
- generated on build
- boundary document
- 92 lines of code
- 0 definitions
- 0 call edges

[tsconfig.json](#file-stats-tsconfig-json)

- outside the naming grammar
- 11 lines of code
- 0 definitions
- 0 call edges

[tsconfig.base.json](#file-stats-tsconfig-base-json)

- outside the naming grammar
- inherited from above the member
- 36 lines of code
- 0 definitions
- 0 call edges

[root](#folder-stats)

## _manifest.json

- outside the naming grammar

### Stats

Files 1

Lines of code 104

Blank lines 0

Bytes 7841

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.6b9c23d16bc944b75ea2efe1bb8a9df04ead81dffdb47db57b221f3d89c37a86.generated.txt)

[root](#folder-stats)

## package.json

- outside the naming grammar

### Stats

Files 1

Lines of code 28

Blank lines 0

Bytes 749

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.214352c406fe6d63ba1cd13e8fa167a6b07089f2fe7f0638fc00116d10a41bb6.generated.txt)

[root](#folder-stats)

## README.md

- outside the naming grammar
- generated on build
- boundary document

### Stats

Files 1

Lines of code 92

Blank lines 55

Bytes 5894

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

### Document

Headings 14

Mermaid blocks 0

Path references 7

Reference constructs 0

Frontmatter fields 0

spine:1
**spine** · document has no --- frontmatter header

bare-path:40
**conventions** · path in prose must be a code span — expected: `_code.info.generated/mermaid-charts.generated.md`

The source is served as text at [the document](https://banes-lab.com/static/source/generated/source.9fd1fa8bfa4210df39293d7223eab747c6c997cb09515f2b00e5520d036119cb.generated.txt)

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.9fd1fa8bfa4210df39293d7223eab747c6c997cb09515f2b00e5520d036119cb.generated.txt)

[root](#folder-stats)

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

[root](#folder-stats)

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

[root](#folder-stats)

## configuration

A **container** holding **14** files, **150** lines of code, **79** definitions and **0** call edges.

### Stats

Files 14

Lines of code 150

Blank lines 67

Bytes 6281

Definitions 79

Exported 79

Callable 7

Call edges 0

isolated flow 79

Findings no anomalies

the folder's walk 370 steps

### Folders

[constants](#folder-stats-configuration-constants)

A **concern** on the **infrastructure** layer holding **12** files, **118** lines of code, **70** definitions and **0** call edges.

[strings](#folder-stats-configuration-strings)

A **concern** on the **product** layer holding **2** files, **32** lines of code, **9** definitions and **0** call edges.

[root](#folder-stats) [configuration](#folder-stats-configuration)

## constants

A **concern** on the **infrastructure** layer holding **12** files, **118** lines of code, **70** definitions and **0** call edges.

### Stats

Files 12

Lines of code 118

Blank lines 60

Bytes 4621

Definitions 70

Exported 70

Callable 0

Call edges 0

isolated flow 70

Findings no anomalies

### Files

[agent.constants.ts](#file-stats-configuration-constants-agent-constants-ts)

- Subject: agent
- Concern: constants
- Layer: infrastructure
- 11 lines of code
- 9 definitions
- 0 call edges

[code.constants.ts](#file-stats-configuration-constants-code-constants-ts)

- Subject: code
- Concern: constants
- Layer: infrastructure
- 1 lines of code
- 1 definitions
- 0 call edges

[config.constants.ts](#file-stats-configuration-constants-config-constants-ts)

- Subject: config
- Concern: constants
- Layer: infrastructure
- 14 lines of code
- 4 definitions
- 0 call edges

[document.constants.ts](#file-stats-configuration-constants-document-constants-ts)

- Subject: document
- Concern: constants
- Layer: infrastructure
- 7 lines of code
- 7 definitions
- 0 call edges

[metric.constants.ts](#file-stats-configuration-constants-metric-constants-ts)

- Subject: metric
- Concern: constants
- Layer: infrastructure
- 10 lines of code
- 10 definitions
- 0 call edges

[package.constants.ts](#file-stats-configuration-constants-package-constants-ts)

- Subject: package
- Concern: constants
- Layer: infrastructure
- 9 lines of code
- 4 definitions
- 0 call edges

[pattern.constants.ts](#file-stats-configuration-constants-pattern-constants-ts)

- Subject: pattern
- Concern: constants
- Layer: infrastructure
- 2 lines of code
- 1 definitions
- 0 call edges

[rule.constants.ts](#file-stats-configuration-constants-rule-constants-ts)

- Subject: rule
- Concern: constants
- Layer: infrastructure
- 9 lines of code
- 4 definitions
- 0 call edges

[site.constants.ts](#file-stats-configuration-constants-site-constants-ts)

- Subject: site
- Concern: constants
- Layer: infrastructure
- 2 lines of code
- 2 definitions
- 0 call edges

[source.constants.ts](#file-stats-configuration-constants-source-constants-ts)

- Subject: source
- Concern: constants
- Layer: infrastructure
- 38 lines of code
- 22 definitions
- 0 call edges

[taxonomy.constants.ts](#file-stats-configuration-constants-taxonomy-constants-ts)

- Subject: taxonomy
- Concern: constants
- Layer: infrastructure
- 1 lines of code
- 1 definitions
- 0 call edges

[vcs.constants.ts](#file-stats-configuration-constants-vcs-constants-ts)

- Subject: vcs
- Concern: constants
- Layer: infrastructure
- 14 lines of code
- 5 definitions
- 0 call edges

[root](#folder-stats) [configuration](#folder-stats-configuration) [constants](#folder-stats-configuration-constants)

## agent.constants.ts

- Subject: agent
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 11

Blank lines 8

Bytes 450

Definitions 9

Exported 9

Callable 0

Call edges 0

isolated flow 9

Findings no anomalies

SLUG_CHARS:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SLUG_FILL:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MEMORY_INDEX:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MEMORY_PROJECTS:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MEMORY_FOLDER:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

INDEX_ENTRY_MARK:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MARKDOWN_EXTENSION:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

UNSPECIFIED_TYPE:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TYPE_KEY:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 30 steps

### Syntax kinds

identifier 10

export_statement 9

lexical_declaration 9

variable_declarator 9

string 9

string_fragment 9

program 1

type_annotation 1

### Once only

program 1

type_annotation 1

generic_type 1

type_identifier 1

type_arguments 1

predefined_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.2c33b4de55dc0d9db53cdfdf7e8f55c49a7e964aaa376e84566d47a1c91378a8.generated.txt)

[root](#folder-stats) [configuration](#folder-stats-configuration) [constants](#folder-stats-configuration-constants)

## code.constants.ts

- Subject: code
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 1

Blank lines 0

Bytes 40

Definitions 1

Exported 1

Callable 0

Call edges 0

isolated flow 1

Findings no anomalies

ANALYSIS_SEARCH_DEPTH:1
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

number 1

### Once only

program 1

export_statement 1

lexical_declaration 1

variable_declarator 1

identifier 1

number 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.8188cee7588d0710283b138aec5c6b2914d929d615916e99e55474e6ac5b8a4b.generated.txt)

[root](#folder-stats) [configuration](#folder-stats-configuration) [constants](#folder-stats-configuration-constants)

## config.constants.ts

- Subject: config
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 14

Blank lines 3

Bytes 455

Definitions 4

Exported 4

Callable 0

Call edges 0

isolated flow 4

Findings no anomalies

BASE_CONFIG:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MEMBER_CONFIG:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

UNSPECIFIED_TARGET:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

STRICT_FLAGS:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 12 steps

### Syntax kinds

string 12

string_fragment 12

export_statement 4

lexical_declaration 4

variable_declarator 4

identifier 4

program 1

type_annotation 1

### Once only

program 1

type_annotation 1

readonly_type 1

array_type 1

predefined_type 1

array 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.3c1623dd522aa10208d9ccac55d82f7c38e9254ae64efcb5206f047ff5856862.generated.txt)

[root](#folder-stats) [configuration](#folder-stats-configuration) [constants](#folder-stats-configuration-constants)

## document.constants.ts

- Subject: document
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 7

Blank lines 6

Bytes 307

Definitions 7

Exported 7

Callable 0

Call edges 0

isolated flow 7

Findings no anomalies

FRONTMATTER_FENCE:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

STATUS_KEY:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NO_STATUS:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ROOT_FORM:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

README_NAME:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

UNSPECIFIED_MATURITY:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CENSUS_FILE:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 21 steps

### Syntax kinds

export_statement 7

lexical_declaration 7

variable_declarator 7

identifier 7

string 7

string_fragment 7

program 1

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.048ea92c7243167b6b95e4066bee70cfebad6d17ccd57649fc306f47d7122ac4.generated.txt)

[root](#folder-stats) [configuration](#folder-stats-configuration) [constants](#folder-stats-configuration-constants)

## metric.constants.ts

- Subject: metric
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 10

Blank lines 9

Bytes 362

Definitions 10

Exported 10

Callable 0

Call edges 0

isolated flow 10

Findings no anomalies

BYTE_UNITS:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BYTES_PER_UNIT:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PERCENT:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ONE_DECIMAL:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NUMBER_LOCALE:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TOP_LARGEST:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TOP_MODULES:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TOP_PACKAGES:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MEDIAN:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NINETIETH:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 30 steps

### Syntax kinds

export_statement 10

lexical_declaration 10

variable_declarator 10

identifier 10

number 8

string 5

string_fragment 5

program 1

### Once only

program 1

type_annotation 1

readonly_type 1

array_type 1

predefined_type 1

array 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.9ca27d63ff72969ac9b85ac968f2eb18988f2a66d33464fe190750484914b241.generated.txt)

[root](#folder-stats) [configuration](#folder-stats-configuration) [constants](#folder-stats-configuration-constants)

## package.constants.ts

- Subject: package
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 9

Blank lines 3

Bytes 276

Definitions 4

Exported 4

Callable 0

Call edges 0

isolated flow 4

Findings no anomalies

PACKAGE_MANIFEST:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WORKSPACES_KEY:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WILDCARD:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DEPENDENCY_FIELDS:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 12 steps

### Syntax kinds

string 7

string_fragment 7

export_statement 4

lexical_declaration 4

variable_declarator 4

identifier 4

program 1

type_annotation 1

### Once only

program 1

type_annotation 1

readonly_type 1

array_type 1

predefined_type 1

array 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.92c138879e2cdc8d02b8fd0b82cc63a5b17b460888fb7b29cb8e534f4c1df2cb.generated.txt)

[root](#folder-stats) [configuration](#folder-stats-configuration) [constants](#folder-stats-configuration-constants)

## pattern.constants.ts

- Subject: pattern
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 2

Blank lines 1

Bytes 112

Definitions 1

Exported 1

Callable 0

Call edges 0

isolated flow 1

Findings no anomalies

FINDINGS_FILE:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 7 steps

### Syntax kinds

identifier 3

string 2

string_fragment 2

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

export_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.c781253872e2baea2b6e2e9f066c71cae7f934d5abbc75078c93dda2a8efb51c.generated.txt)

[root](#folder-stats) [configuration](#folder-stats-configuration) [constants](#folder-stats-configuration-constants)

## rule.constants.ts

- Subject: rule
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 9

Blank lines 3

Bytes 306

Definitions 4

Exported 4

Callable 0

Call edges 0

isolated flow 4

Findings no anomalies

DISPOSITION:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LOCAL_PREFIX:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SAMPLE_SEGMENTS:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

OFF_SEVERITY:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 16 steps

### Syntax kinds

string 8

string_fragment 8

export_statement 4

lexical_declaration 4

variable_declarator 4

identifier 4

pair 4

property_identifier 4

### Once only

program 1

as_expression 1

object 1

type_annotation 1

readonly_type 1

array_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.2e48e3d096c1ce8771c641e32d2a736451e9ad5f02e0e2172c197000952d208c.generated.txt)

[root](#folder-stats) [configuration](#folder-stats-configuration) [constants](#folder-stats-configuration-constants)

## site.constants.ts

- Subject: site
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 2

Blank lines 1

Bytes 81

Definitions 2

Exported 2

Callable 0

Call edges 0

isolated flow 2

Findings no anomalies

PAGE_MARKER:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

STYLE_EXTENSION:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 6 steps

### Syntax kinds

export_statement 2

lexical_declaration 2

variable_declarator 2

identifier 2

string 2

string_fragment 2

program 1

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.500e7b0e584d88b9beac2a984cfa01781ce43e32533e86abba0066dc76e91d6d.generated.txt)

[root](#folder-stats) [configuration](#folder-stats-configuration) [constants](#folder-stats-configuration-constants)

## source.constants.ts

- Subject: source
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 38

Blank lines 22

Bytes 1580

Definitions 22

Exported 22

Callable 0

Call edges 0

isolated flow 22

Findings no anomalies

ROLE_BY_EXT:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

AUTHORED_ROLES:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EXCLUDED_ORDER:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EXTENSION_DOT:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NO_EXTENSION:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ROOT_AREA:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LINE_BREAK:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

INLINE_BLANKS:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

KIBIBYTE:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MAX_TEXT_BYTES:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SNIFF_BYTES:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LARGEST_KEEP:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TEST_NAME_MARKERS:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TEST_NAME_SUFFIX:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TEST_FOLDER:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MANIFEST_FILE:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GENERATED_NAME_MARKER:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GENERATED_SEGMENT_MARKER:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

README_FILE:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LOCKFILES:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HEAD_BYTES:58
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HEAD_MARKERS:60
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 85 steps

### Syntax kinds

string 47

string_fragment 44

identifier 29

export_statement 22

lexical_declaration 22

variable_declarator 22

array 16

type_annotation 7

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.c58b87d356a81a9665e8a4a5137c3760b80cad11481f6b21c5f9a118e66699ae.generated.txt)

[root](#folder-stats) [configuration](#folder-stats-configuration) [constants](#folder-stats-configuration-constants)

## taxonomy.constants.ts

- Subject: taxonomy
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 1

Blank lines 0

Bytes 62

Definitions 1

Exported 1

Callable 0

Call edges 0

isolated flow 1

Findings no anomalies

DEPTH_COLUMNS:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 3 steps

### Syntax kinds

number 4

program 1

export_statement 1

lexical_declaration 1

variable_declarator 1

identifier 1

type_annotation 1

readonly_type 1

### Once only

program 1

export_statement 1

lexical_declaration 1

variable_declarator 1

identifier 1

type_annotation 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.8a4d8060505c6ff8f7769164b78524f54bccfaf02a6ee62d5d9785df4a82d089.generated.txt)

[root](#folder-stats) [configuration](#folder-stats-configuration) [constants](#folder-stats-configuration-constants)

## vcs.constants.ts

- Subject: vcs
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 14

Blank lines 4

Bytes 590

Definitions 5

Exported 5

Callable 0

Call edges 0

isolated flow 5

Findings no anomalies

VCS_BINARY:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WORKSPACE_LABEL:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

INSIDE_WORK_TREE:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SHORTLOG_SEPARATOR:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

VCS_QUERIES:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 23 steps

### Syntax kinds

string 27

string_fragment 26

pair 8

property_identifier 8

array 8

export_statement 5

lexical_declaration 5

variable_declarator 5

### Once only

program 1

escape_sequence 1

as_expression 1

object 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.04de0291ccdcb2bf96220d09e01061549480cd3befcaf3e12e03e675dccd44b9.generated.txt)

[root](#folder-stats) [configuration](#folder-stats-configuration)

## strings

A **concern** on the **product** layer holding **2** files, **32** lines of code, **9** definitions and **0** call edges.

### Stats

Files 2

Lines of code 32

Blank lines 7

Bytes 1660

Definitions 9

Exported 9

Callable 7

Call edges 0

isolated flow 9

Findings no anomalies

### Files

[metric.strings.ts](#file-stats-configuration-strings-metric-strings-ts)

- Subject: metric
- Concern: strings
- Layer: product
- 12 lines of code
- 5 definitions
- 0 call edges

[rule.strings.ts](#file-stats-configuration-strings-rule-strings-ts)

- Subject: rule
- Concern: strings
- Layer: product
- 20 lines of code
- 4 definitions
- 0 call edges

[root](#folder-stats) [configuration](#folder-stats-configuration) [strings](#folder-stats-configuration-strings)

## metric.strings.ts

- Subject: metric
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 12

Blank lines 4

Bytes 772

Definitions 5

Exported 5

Callable 3

Call edges 0

isolated flow 5

Findings no anomalies

CENSUS_COMMAND:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CENSUS_SUMMARY:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

wroteCensus:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

authoredLine:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

taxonomyLine:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 48 steps

### Syntax kinds

identifier 24

string_fragment 12

type_annotation 11

predefined_type 11

required_parameter 8

template_substitution 8

export_statement 5

lexical_declaration 5

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.20e442e66051aef1fbc8f3d06a409100840dac38e6d8ae5081a81c7f651027a6.generated.txt)

[root](#folder-stats) [configuration](#folder-stats-configuration) [strings](#folder-stats-configuration-strings)

## rule.strings.ts

- Subject: rule
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 20

Blank lines 3

Bytes 888

Definitions 4

Exported 4

Callable 4

Call edges 0

isolated flow 4

Findings no anomalies

oxlintConfiguration:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

jscpdConfiguration:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

knipConfiguration:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

prettierConfiguration:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 74 steps

### Syntax kinds

identifier 38

type_annotation 14

predefined_type 14

required_parameter 10

template_substitution 10

call_expression 10

arguments 10

string_fragment 9

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.3fce46b540bf28eccdd775948766a86aea11cb44cb0c23b34a7a5959f7926b1b.generated.txt)

[root](#folder-stats)

## core

A **container** holding **38** files, **2004** lines of code, **349** definitions and **345** call edges.

### Stats

Files 38

Lines of code 2004

Blank lines 153

Bytes 87769

Definitions 349

Exported 138

Callable 152

Call edges 345

isolated flow 214

relay flow 57

leaf flow 45

entry flow 33

Findings no anomalies

### Folders

[adapters](#folder-stats-core-adapters)

A **concern** on the **infrastructure** layer holding **1** file, **48** lines of code, **10** definitions and **8** call edges.

[analyzers](#folder-stats-core-analyzers)

A **concern** on the **processing** layer holding **6** files, **640** lines of code, **128** definitions and **72** call edges.

[classifiers](#folder-stats-core-classifiers)

A **concern** on the **application** layer holding **1** file, **8** lines of code, **2** definitions and **0** call edges.

[converters](#folder-stats-core-converters)

A **concern** on the **processing** layer holding **2** files, **66** lines of code, **11** definitions and **10** call edges.

[formatters](#folder-stats-core-formatters)

A **concern** on the **processing** layer holding **1** file, **25** lines of code, **5** definitions and **0** call edges.

[loaders](#folder-stats-core-loaders)

A **concern** on the **infrastructure** layer holding **11** files, **419** lines of code, **78** definitions and **65** call edges.

[persistence](#folder-stats-core-persistence)

A **concern** on the **infrastructure** layer holding **1** file, **10** lines of code, **2** definitions and **0** call edges.

[predicates](#folder-stats-core-predicates)

A **concern** on the **infrastructure** layer holding **3** files, **51** lines of code, **12** definitions and **1** call edge.

[reporters](#folder-stats-core-reporters)

A **concern** on the **operations** layer holding **6** files, **625** lines of code, **66** definitions and **183** call edges.

[resolvers](#folder-stats-core-resolvers)

A **concern** on the **infrastructure** layer holding **2** files, **51** lines of code, **15** definitions and **5** call edges.

[selectors](#folder-stats-core-selectors)

A **concern** on the **application** layer holding **4** files, **61** lines of code, **20** definitions and **1** call edge.

[root](#folder-stats) [core](#folder-stats-core)

## adapters

A **concern** on the **infrastructure** layer holding **1** file, **48** lines of code, **10** definitions and **8** call edges.

### Stats

Files 1

Lines of code 48

Blank lines 4

Bytes 2101

Definitions 10

Exported 2

Callable 4

Call edges 8

isolated flow 6

entry flow 2

leaf flow 2

Findings no anomalies

the folder's walk 223 steps

### Files

[vcs.adapter.ts](#file-stats-core-adapters-vcs-adapter-ts)

- Subject: vcs
- Concern: adapter
- Layer: infrastructure
- 48 lines of code
- 10 definitions
- 8 call edges

[root](#folder-stats) [core](#folder-stats-core) [adapters](#folder-stats-core-adapters)

## vcs.adapter.ts

- Subject: vcs
- Concern: adapter
- Layer: infrastructure

### Stats

Files 1

Lines of code 48

Blank lines 4

Bytes 2101

Definitions 10

Exported 2

Callable 4

Call edges 8

isolated flow 6

entry flow 2

leaf flow 2

Findings no anomalies

vcsQuery:12
**leaf** · `in 7` · `out 0`
calls: none
called by: [repoStats](42-Anatomy.GovLab-Stats#file-stats-core-adapters-vcs-adapter-ts), [repoStats](42-Anatomy.GovLab-Stats#file-stats-core-adapters-vcs-adapter-ts), [repoStats](42-Anatomy.GovLab-Stats#file-stats-core-adapters-vcs-adapter-ts), [repoStats](42-Anatomy.GovLab-Stats#file-stats-core-adapters-vcs-adapter-ts), [repoStats](42-Anatomy.GovLab-Stats#file-stats-core-adapters-vcs-adapter-ts), [repoStats](42-Anatomy.GovLab-Stats#file-stats-core-adapters-vcs-adapter-ts), [repoStats](42-Anatomy.GovLab-Stats#file-stats-core-adapters-vcs-adapter-ts)

parseShortlog:17
**leaf** · `in 1` · `out 0`
calls: none
called by: [collectGit](42-Anatomy.GovLab-Stats#file-stats-core-adapters-vcs-adapter-ts)

repoStats:29
**entry** · `in 0` · `out 7`
calls: [vcsQuery](42-Anatomy.GovLab-Stats#file-stats-core-adapters-vcs-adapter-ts), [vcsQuery](42-Anatomy.GovLab-Stats#file-stats-core-adapters-vcs-adapter-ts), [vcsQuery](42-Anatomy.GovLab-Stats#file-stats-core-adapters-vcs-adapter-ts), [vcsQuery](42-Anatomy.GovLab-Stats#file-stats-core-adapters-vcs-adapter-ts), [vcsQuery](42-Anatomy.GovLab-Stats#file-stats-core-adapters-vcs-adapter-ts), [vcsQuery](42-Anatomy.GovLab-Stats#file-stats-core-adapters-vcs-adapter-ts), [vcsQuery](42-Anatomy.GovLab-Stats#file-stats-core-adapters-vcs-adapter-ts)
called by: none

collectGit:46
**entry** · `in 0` · `out 1`
calls: [parseShortlog](42-Anatomy.GovLab-Stats#file-stats-core-adapters-vcs-adapter-ts)
called by: none

result:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

trimmed:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tab:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

count:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tracked:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

repo:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 223 steps

### Syntax kinds

identifier 91

property_identifier 41

member_expression 28

call_expression 26

arguments 26

pair 13

import_specifier 10

string 10

### Once only

program 1

readonly_type 1

shorthand_property_identifier 1

unary_expression 1

export_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.dbcd1cb853e76a33bb0372acafc559eeee3612a3262f3452a166c985f3a44824.generated.txt)

[root](#folder-stats) [core](#folder-stats-core)

## analyzers

A **concern** on the **processing** layer holding **6** files, **640** lines of code, **128** definitions and **72** call edges.

### Stats

Files 6

Lines of code 640

Blank lines 43

Bytes 27296

Definitions 128

Exported 30

Callable 41

Call edges 72

isolated flow 92

relay flow 15

leaf flow 11

entry flow 10

Findings no anomalies

the folder's walk 3059 steps

### Files

[dependency.analyzer.ts](#file-stats-core-analyzers-dependency-analyzer-ts)

- Subject: dependency
- Concern: analyzer
- Layer: processing
- 77 lines of code
- 16 definitions
- 5 call edges

[rule.analyzer.ts](#file-stats-core-analyzers-rule-analyzer-ts)

- Subject: rule
- Concern: analyzer
- Layer: processing
- 159 lines of code
- 31 definitions
- 17 call edges

[site.analyzer.ts](#file-stats-core-analyzers-site-analyzer-ts)

- Subject: site
- Concern: analyzer
- Layer: processing
- 102 lines of code
- 21 definitions
- 13 call edges

[source.analyzer.ts](#file-stats-core-analyzers-source-analyzer-ts)

- Subject: source
- Concern: analyzer
- Layer: processing
- 119 lines of code
- 25 definitions
- 17 call edges

[taxonomy.analyzer.ts](#file-stats-core-analyzers-taxonomy-analyzer-ts)

- Subject: taxonomy
- Concern: analyzer
- Layer: processing
- 151 lines of code
- 28 definitions
- 19 call edges

[text.analyzer.ts](#file-stats-core-analyzers-text-analyzer-ts)

- Subject: text
- Concern: analyzer
- Layer: processing
- 32 lines of code
- 7 definitions
- 1 call edges

[root](#folder-stats) [core](#folder-stats-core) [analyzers](#folder-stats-core-analyzers)

## dependency.analyzer.ts

- Subject: dependency
- Concern: analyzer
- Layer: processing

### Stats

Files 1

Lines of code 77

Blank lines 6

Bytes 3472

Definitions 16

Exported 4

Callable 6

Call edges 5

isolated flow 12

entry flow 2

leaf flow 1

relay flow 1

Findings no anomalies

topRows:50
**leaf** · `in 2` · `out 0`
calls: none
called by: [collectDependencyGraph](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-dependency-analyzer-ts), [collectDependencyGraph](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-dependency-analyzer-ts)

declaredDependencies:11
**relay** · `in 1` · `out 1`
calls: [isRecord](42-Anatomy.GovLab-Stats#file-stats-core-predicates-record-predicate-ts)
called by: [buildNodes](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-dependency-analyzer-ts)

buildNodes:20
**entry** · `in 0` · `out 2`
calls: [declaredDependencies](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-dependency-analyzer-ts), [posixOf](42-Anatomy.GovLab-Stats#file-stats-core-selectors-source-selector-ts)
called by: none

collectDependencyGraph:70
**entry** · `in 0` · `out 2`
calls: [topRows](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-dependency-analyzer-ts), [topRows](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-dependency-analyzer-ts)
called by: none

block:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pkg:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

name:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

computeFans:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

nodeList:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

internal:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fanOut:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fanIn:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

linkedRows:58
**isolated** · `in 0` · `out 0`
calls: none
called by: none

nodes:71
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fans:72
**isolated** · `in 0` · `out 0`
calls: none
called by: none

links:73
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 412 steps

### Syntax kinds

identifier 158

property_identifier 80

member_expression 65

arguments 48

call_expression 43

required_parameter 26

formal_parameters 20

binary_expression 18

### Once only

program 1

ternary_expression 1

readonly_type 1

for_in_statement 1

if_statement 1

expression_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.838bcb289291645968828dc0fa2e555f941f66f89e46e222cbd72829087bb4dd.generated.txt)

[root](#folder-stats) [core](#folder-stats-core) [analyzers](#folder-stats-core-analyzers)

## rule.analyzer.ts

- Subject: rule
- Concern: analyzer
- Layer: processing

### Stats

Files 1

Lines of code 159

Blank lines 11

Bytes 6441

Definitions 31

Exported 1

Callable 11

Call edges 17

isolated flow 21

leaf flow 4

relay flow 4

entry flow 2

Findings no anomalies

ruleBased:67
**leaf** · `in 3` · `out 0`
calls: none
called by: [buildToolMetrics](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-rule-analyzer-ts), [buildToolMetrics](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-rule-analyzer-ts), [buildToolMetrics](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-rule-analyzer-ts)

settingsOnly:71
**leaf** · `in 3` · `out 0`
calls: none
called by: [buildToolMetrics](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-rule-analyzer-ts), [buildToolMetrics](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-rule-analyzer-ts), [buildToolMetrics](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-rule-analyzer-ts)

countOf:27
**leaf** · `in 2` · `out 0`
calls: none
called by: [buildToolMetrics](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-rule-analyzer-ts), [countLocal](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-rule-analyzer-ts)

buildToolMetrics:75
**relay** · `in 1` · `out 7`
calls: [countOf](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-rule-analyzer-ts), [ruleBased](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-rule-analyzer-ts), [ruleBased](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-rule-analyzer-ts), [ruleBased](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-rule-analyzer-ts), [settingsOnly](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-rule-analyzer-ts), [settingsOnly](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-rule-analyzer-ts), [settingsOnly](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-rule-analyzer-ts)
called by: [activeRulesOf](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-rule-analyzer-ts)

activeRulesOf:136
**relay** · `in 1` · `out 5`
calls: [buildToolMetrics](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-rule-analyzer-ts), [countLocal](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-rule-analyzer-ts), [arrayField](42-Anatomy.GovLab-Stats#file-stats-core-selectors-field-selector-ts), [field](42-Anatomy.GovLab-Stats#file-stats-core-selectors-field-selector-ts), [stringsIn](42-Anatomy.GovLab-Stats#file-stats-core-selectors-field-selector-ts)
called by: [collectActiveRules](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-rule-analyzer-ts)

rulesOf:32
**relay** · `in 1` · `out 1`
calls: [isRecord](42-Anatomy.GovLab-Stats#file-stats-core-predicates-record-predicate-ts)
called by: [resolveEslintRules](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-rule-analyzer-ts)

countLocal:43
**relay** · `in 1` · `out 1`
calls: [countOf](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-rule-analyzer-ts)
called by: [activeRulesOf](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-rule-analyzer-ts)

emptyActive:118
**leaf** · `in 1` · `out 0`
calls: none
called by: [collectActiveRules](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-rule-analyzer-ts)

collectActiveRules:164
**entry** · `in 0` · `out 2`
calls: [activeRulesOf](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-rule-analyzer-ts), [emptyActive](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-rule-analyzer-ts)
called by: none

resolveEslintRules:37
**entry** · `in 0` · `out 1`
calls: [rulesOf](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-rule-analyzer-ts)
called by: none

disabled:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rules:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sample:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

countOxlint:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

config:52
**isolated** · `in 0` · `out 0`
calls: none
called by: none

categories:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

enabled:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

count:59
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[htmlhint, jscpd, knip, prettier]: 79

**isolated** · `in 0` · `out 0`
calls: none
called by: none

prettierOptions:85
**isolated** · `in 0` · `out 0`
calls: none
called by: none

workspaces:86
**isolated** · `in 0` · `out 0`
calls: none
called by: none

htmlhintRules:87
**isolated** · `in 0` · `out 0`
calls: none
called by: none

jscpdText:88
**isolated** · `in 0` · `out 0`
calls: none
called by: none

knipText:93
**isolated** · `in 0` · `out 0`
calls: none
called by: none

prettierText:97
**isolated** · `in 0` · `out 0`
calls: none
called by: none

oxlint:102
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[resolved, stylelintConfig, oxlint, config]: 137

**isolated** · `in 0` · `out 0`
calls: none
called by: none

configured:143
**isolated** · `in 0` · `out 0`
calls: none
called by: none

registry:144
**isolated** · `in 0` · `out 0`
calls: none
called by: none

eslint:145
**isolated** · `in 0` · `out 0`
calls: none
called by: none

stylelint:146
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 614 steps

### Syntax kinds

identifier 253

property_identifier 97

arguments 83

call_expression 79

member_expression 51

pair 46

string 32

lexical_declaration 32

### Once only

program 1

readonly_type 1

array_type 1

spread_element 1

unary_expression 1

false 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.4954de4707d1fdbcee345a5c6f08d5fb4b152f6b4ce1b9c6e9dbf9be2e499d89.generated.txt)

[root](#folder-stats) [core](#folder-stats-core) [analyzers](#folder-stats-core-analyzers)

## site.analyzer.ts

- Subject: site
- Concern: analyzer
- Layer: processing

### Stats

Files 1

Lines of code 102

Blank lines 8

Bytes 4485

Definitions 21

Exported 5

Callable 7

Call edges 13

isolated flow 15

relay flow 5

entry flow 1

Findings no anomalies

tallyOne:75
**relay** · `in 1` · `out 3`
calls: [codeLinesOf](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-site-analyzer-ts), [isAuthoredSource](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-site-analyzer-ts), [extensionOf](42-Anatomy.GovLab-Stats#file-stats-core-selectors-source-selector-ts)
called by: [collectApp](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-site-analyzer-ts)

descendantDirs:24
**relay** · `in 1` · `out 2`
calls: [readdirSafe](42-Anatomy.GovLab-Stats#file-stats-core-loaders-folder-loader-ts), [ignore](42-Anatomy.GovLab-Stats#file-stats-runtime-entrypoints-metric-entrypoint-ts)
called by: [pagesUnder](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-site-analyzer-ts)

isAuthoredSource:36
**relay** · `in 1` · `out 2`
calls: [isAuthoredRole](42-Anatomy.GovLab-Stats#file-stats-core-classifiers-source-classifier-ts), [isGeneratedPath](42-Anatomy.GovLab-Stats#file-stats-core-predicates-source-predicate-ts)
called by: [tallyOne](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-site-analyzer-ts)

pagesUnder:50
**relay** · `in 1` · `out 2`
calls: [descendantDirs](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-site-analyzer-ts), [posixOf](42-Anatomy.GovLab-Stats#file-stats-core-selectors-source-selector-ts)
called by: [collectApp](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-site-analyzer-ts)

codeLinesOf:41
**relay** · `in 1` · `out 1`
calls: [countLines](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-text-analyzer-ts)
called by: [tallyOne](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-site-analyzer-ts)

collectApp:88
**entry** · `in 0` · `out 3`
calls: [pagesUnder](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-site-analyzer-ts), [tallyOne](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-site-analyzer-ts), [walkFiles](42-Anatomy.GovLab-Stats#file-stats-core-loaders-folder-loader-ts)
called by: none

EMPTY:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

role:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sourceLinesOf:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

markers:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

depths:52
**isolated** · `in 0` · `out 0`
calls: none
called by: none

shallowest:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pageDirs:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

dir:57
**isolated** · `in 0` · `out 0`
calls: none
called by: none

nested:58
**isolated** · `in 0` · `out 0`
calls: none
called by: none

own:59
**isolated** · `in 0` · `out 0`
calls: none
called by: none

counted:62
**isolated** · `in 0` · `out 0`
calls: none
called by: none

memberRel:93
**isolated** · `in 0` · `out 0`
calls: none
called by: none

memberAbs:94
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tally:98
**isolated** · `in 0` · `out 0`
calls: none
called by: none

subsystems:102
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 518 steps

### Syntax kinds

identifier 216

property_identifier 88

call_expression 64

arguments 64

member_expression 62

required_parameter 36

type_annotation 25

pair 24

### Once only

program 1

false 1

object_type 1

export_statement 1

for_in_statement 1

true 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.07fc9ecf45e89cd3f1e600a436aa6f79e537ea9da5dc4ddbe4583767e43cc60e.generated.txt)

[root](#folder-stats) [core](#folder-stats-core) [analyzers](#folder-stats-core-analyzers)

## source.analyzer.ts

- Subject: source
- Concern: analyzer
- Layer: processing

### Stats

Files 1

Lines of code 119

Blank lines 8

Bytes 5264

Definitions 25

Exported 5

Callable 7

Call edges 17

isolated flow 19

entry flow 2

leaf flow 2

relay flow 2

Findings no anomalies

bucketsBy:73
**leaf** · `in 5` · `out 0`
calls: none
called by: [runScan](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-source-analyzer-ts), [runScan](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-source-analyzer-ts), [runScan](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-source-analyzer-ts), [runScan](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-source-analyzer-ts), [runScan](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-source-analyzer-ts)

sumOf:91
**leaf** · `in 4` · `out 0`
calls: none
called by: [runScan](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-source-analyzer-ts), [runScan](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-source-analyzer-ts), [runScan](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-source-analyzer-ts), [runScan](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-source-analyzer-ts)

classOf:33
**relay** · `in 1` · `out 3`
calls: [isAuthoredRole](42-Anatomy.GovLab-Stats#file-stats-core-classifiers-source-classifier-ts), [isGeneratedHead](42-Anatomy.GovLab-Stats#file-stats-core-predicates-source-predicate-ts), [isGeneratedPath](42-Anatomy.GovLab-Stats#file-stats-core-predicates-source-predicate-ts)
called by: [observe](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-source-analyzer-ts)

areaOf:25
**relay** · `in 1` · `out 1`
calls: [ownerOf](42-Anatomy.GovLab-Stats#file-stats-core-resolvers-package-resolver-ts)
called by: [observe](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-source-analyzer-ts)

runScan:95
**entry** · `in 0` · `out 9`
calls: [bucketsBy](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-source-analyzer-ts), [bucketsBy](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-source-analyzer-ts), [bucketsBy](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-source-analyzer-ts), [bucketsBy](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-source-analyzer-ts), [bucketsBy](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-source-analyzer-ts), [sumOf](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-source-analyzer-ts), [sumOf](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-source-analyzer-ts), [sumOf](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-source-analyzer-ts), [sumOf](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-source-analyzer-ts)
called by: none

observe:40
**entry** · `in 0` · `out 4`
calls: [areaOf](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-source-analyzer-ts), [classOf](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-source-analyzer-ts), [countLines](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-text-analyzer-ts), [isTestFile](42-Anatomy.GovLab-Stats#file-stats-core-predicates-source-predicate-ts)
called by: none

EMPTY_LINES:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parts:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ size }:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rel:42
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ext:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

role:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

buffer:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

binary:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

text:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

walk:61
**isolated** · `in 0` · `out 0`
calls: none
called by: none

walks:62
**isolated** · `in 0` · `out 0`
calls: none
called by: none

abs:63
**isolated** · `in 0` · `out 0`
calls: none
called by: none

inner:65
**isolated** · `in 0` · `out 0`
calls: none
called by: none

buckets:77
**isolated** · `in 0` · `out 0`
calls: none
called by: none

bucket:79
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ dirs, files }:96
**isolated** · `in 0` · `out 0`
calls: none
called by: none

authored:97
**isolated** · `in 0` · `out 0`
calls: none
called by: none

excluded:98
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sources:99
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 659 steps

### Syntax kinds

identifier 261

property_identifier 128

member_expression 85

arguments 59

call_expression 58

required_parameter 46

pair 43

formal_parameters 33

### Once only

program 1

unary_expression 1

type_parameters 1

constraint 1

generic_type 1

new_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.09e52a7bbdb77e4b7700c234dae81db6ad73cd385367bf62c0e959fc6f8a9285.generated.txt)

[root](#folder-stats) [core](#folder-stats-core) [analyzers](#folder-stats-core-analyzers)

## taxonomy.analyzer.ts

- Subject: taxonomy
- Concern: analyzer
- Layer: processing

### Stats

Files 1

Lines of code 151

Blank lines 8

Bytes 6366

Definitions 28

Exported 9

Callable 8

Call edges 19

isolated flow 20

entry flow 3

leaf flow 3

relay flow 2

Findings no anomalies

bump:34
**leaf** · `in 4` · `out 0`
calls: none
called by: [collectUngoverned](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-taxonomy-analyzer-ts), [scanRoot](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-taxonomy-analyzer-ts), [scanRoot](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-taxonomy-analyzer-ts), [scanRoot](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-taxonomy-analyzer-ts)

sumOf:121
**leaf** · `in 4` · `out 0`
calls: none
called by: [collectTaxonomy](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-taxonomy-analyzer-ts), [collectTaxonomy](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-taxonomy-analyzer-ts), [collectTaxonomy](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-taxonomy-analyzer-ts), [collectTaxonomy](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-taxonomy-analyzer-ts)

isAssessable:28
**relay** · `in 2` · `out 2`
calls: [isAuthoredRole](42-Anatomy.GovLab-Stats#file-stats-core-classifiers-source-classifier-ts), [isGeneratedPath](42-Anatomy.GovLab-Stats#file-stats-core-predicates-source-predicate-ts)
called by: [assessedUnder](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-taxonomy-analyzer-ts), [collectUngoverned](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-taxonomy-analyzer-ts)

assessedUnder:38
**relay** · `in 1` · `out 3`
calls: [isAssessable](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-taxonomy-analyzer-ts), [walkFiles](42-Anatomy.GovLab-Stats#file-stats-core-loaders-folder-loader-ts), [posixOf](42-Anatomy.GovLab-Stats#file-stats-core-selectors-source-selector-ts)
called by: [scanRoot](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-taxonomy-analyzer-ts)

isClaimed:101
**leaf** · `in 1` · `out 0`
calls: none
called by: [collectUngoverned](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-taxonomy-analyzer-ts)

collectUngoverned:105
**entry** · `in 0` · `out 5`
calls: [bump](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-taxonomy-analyzer-ts), [isAssessable](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-taxonomy-analyzer-ts), [isClaimed](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-taxonomy-analyzer-ts), [walkFiles](42-Anatomy.GovLab-Stats#file-stats-core-loaders-folder-loader-ts), [ownerOf](42-Anatomy.GovLab-Stats#file-stats-core-resolvers-package-resolver-ts)
called by: none

collectTaxonomy:125
**entry** · `in 0` · `out 5`
calls: [sumOf](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-taxonomy-analyzer-ts), [sumOf](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-taxonomy-analyzer-ts), [sumOf](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-taxonomy-analyzer-ts), [sumOf](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-taxonomy-analyzer-ts), [vocabularyRows](42-Anatomy.GovLab-Stats#file-stats-core-converters-taxonomy-converter-ts)
called by: none

scanRoot:52
**entry** · `in 0` · `out 4`
calls: [assessedUnder](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-taxonomy-analyzer-ts), [bump](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-taxonomy-analyzer-ts), [bump](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-taxonomy-analyzer-ts), [bump](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-taxonomy-analyzer-ts)
called by: none

name:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

role:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

base:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

segments:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

vocabulary:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

scan:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

perContainer:70
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[container]: 75

**isolated** · `in 0` · `out 0`
calls: none
called by: none

parsed:79
**isolated** · `in 0` · `out 0`
calls: none
called by: none

members:110
**isolated** · `in 0` · `out 0`
calls: none
called by: none

counts:111
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rel:113
**isolated** · `in 0` · `out 0`
calls: none
called by: none

host:130
**isolated** · `in 0` · `out 0`
calls: none
called by: none

scans:131
**isolated** · `in 0` · `out 0`
calls: none
called by: none

roots:132
**isolated** · `in 0` · `out 0`
calls: none
called by: none

layerTotals:133
**isolated** · `in 0` · `out 0`
calls: none
called by: none

layers:137
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ungoverned:138
**isolated** · `in 0` · `out 0`
calls: none
called by: none

declared:139
**isolated** · `in 0` · `out 0`
calls: none
called by: none

present:140
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 730 steps

### Syntax kinds

identifier 305

property_identifier 119

member_expression 93

arguments 89

call_expression 80

required_parameter 48

formal_parameters 31

type_annotation 31

### Once only

program 1

optional_parameter 1

type_parameters 1

type_parameter 1

generic_type 1

null 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.02fd65d44595a24981acebc8437d7af0686db11398bff43358c9544dd0b2e554.generated.txt)

[root](#folder-stats) [core](#folder-stats-core) [analyzers](#folder-stats-core-analyzers)

## text.analyzer.ts

- Subject: text
- Concern: analyzer
- Layer: processing

### Stats

Files 1

Lines of code 32

Blank lines 2

Bytes 1268

Definitions 7

Exported 6

Callable 2

Call edges 1

isolated flow 5

leaf flow 1

relay flow 1

Findings no anomalies

countLines:21
**relay** · `in 2` · `out 1`
calls: [stepLine](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-text-analyzer-ts)
called by: [codeLinesOf](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-site-analyzer-ts), [observe](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-source-analyzer-ts)

stepLine:4
**leaf** · `in 1` · `out 0`
calls: none
called by: [countLines](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-text-analyzer-ts)

scan:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

trailingEmpty:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

total:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

blank:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

safeTotal:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 126 steps

### Syntax kinds

identifier 49

property_identifier 35

member_expression 18

pair 17

number 15

binary_expression 12

lexical_declaration 7

variable_declarator 7

### Once only

program 1

export_statement 1

for_in_statement 1

expression_statement 1

assignment_expression 1

shorthand_property_identifier 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.d05de2b4349e54d7e3fb7c5c87ab75c7868d3a6dc97fe5d5a66a884421d0a4e8.generated.txt)

[root](#folder-stats) [core](#folder-stats-core)

## classifiers

A **concern** on the **application** layer holding **1** file, **8** lines of code, **2** definitions and **0** call edges.

### Stats

Files 1

Lines of code 8

Blank lines 2

Bytes 380

Definitions 2

Exported 2

Callable 2

Call edges 0

isolated flow 1

leaf flow 1

Findings no anomalies

the folder's walk 32 steps

### Files

[source.classifier.ts](#file-stats-core-classifiers-source-classifier-ts)

- Subject: source
- Concern: classifier
- Layer: application
- 8 lines of code
- 2 definitions
- 0 call edges

[root](#folder-stats) [core](#folder-stats-core) [classifiers](#folder-stats-core-classifiers)

## source.classifier.ts

- Subject: source
- Concern: classifier
- Layer: application

### Stats

Files 1

Lines of code 8

Blank lines 2

Bytes 380

Definitions 2

Exported 2

Callable 2

Call edges 0

isolated flow 1

leaf flow 1

Findings no anomalies

isAuthoredRole:8
**leaf** · `in 3` · `out 0`
calls: none
called by: [isAuthoredSource](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-site-analyzer-ts), [classOf](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-source-analyzer-ts), [isAssessable](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-taxonomy-analyzer-ts)

roleOf:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 32 steps

### Syntax kinds

identifier 13

type_annotation 4

import_specifier 3

string 3

string_fragment 3

import_statement 2

import_clause 2

named_imports 2

### Once only

program 1

binary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.99f3b0fe9087f6a6bba7f3ccf3d8c1238d8c6f8fe0c261d776080f215a00422f.generated.txt)

[root](#folder-stats) [core](#folder-stats-core)

## converters

A **concern** on the **processing** layer holding **2** files, **66** lines of code, **11** definitions and **10** call edges.

### Stats

Files 2

Lines of code 66

Blank lines 6

Bytes 3098

Definitions 11

Exported 7

Callable 5

Call edges 10

isolated flow 7

leaf flow 2

entry flow 1

relay flow 1

Findings no anomalies

the folder's walk 353 steps

### Files

[metric.converter.ts](#file-stats-core-converters-metric-converter-ts)

- Subject: metric
- Concern: converter
- Layer: processing
- 27 lines of code
- 6 definitions
- 2 call edges

[taxonomy.converter.ts](#file-stats-core-converters-taxonomy-converter-ts)

- Subject: taxonomy
- Concern: converter
- Layer: processing
- 39 lines of code
- 5 definitions
- 8 call edges

[root](#folder-stats) [core](#folder-stats-core) [converters](#folder-stats-core-converters)

## metric.converter.ts

- Subject: metric
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 27

Blank lines 3

Bytes 1551

Definitions 6

Exported 5

Callable 2

Call edges 2

isolated flow 5

entry flow 1

Findings no anomalies

deriveMetrics:12
**entry** · `in 0` · `out 2`
calls: [percentile](42-Anatomy.GovLab-Stats#file-stats-core-selectors-metric-selector-ts), [percentile](42-Anatomy.GovLab-Stats#file-stats-core-selectors-metric-selector-ts)
called by: none

EMPTY_BUCKET:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

bucketOf:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sortedLines:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

source:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

authoredFiles:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 188 steps

### Syntax kinds

identifier 66

property_identifier 50

member_expression 34

pair 16

number 16

call_expression 16

arguments 16

required_parameter 14

### Once only

program 1

type_parameters 1

type_parameter 1

generic_type 1

type_arguments 1

shorthand_property_identifier 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.781eb538ff9425bd176c8fc38aeb1853209170813abd68bf61def4cf77013b96.generated.txt)

[root](#folder-stats) [core](#folder-stats-core) [converters](#folder-stats-core-converters)

## taxonomy.converter.ts

- Subject: taxonomy
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 39

Blank lines 3

Bytes 1547

Definitions 5

Exported 2

Callable 3

Call edges 8

isolated flow 2

leaf flow 2

relay flow 1

Findings no anomalies

row:13
**leaf** · `in 5` · `out 0`
calls: none
called by: [vocabularyRows](42-Anatomy.GovLab-Stats#file-stats-core-converters-taxonomy-converter-ts), [vocabularyRows](42-Anatomy.GovLab-Stats#file-stats-core-converters-taxonomy-converter-ts), [vocabularyRows](42-Anatomy.GovLab-Stats#file-stats-core-converters-taxonomy-converter-ts), [vocabularyRows](42-Anatomy.GovLab-Stats#file-stats-core-converters-taxonomy-converter-ts), [vocabularyRows](42-Anatomy.GovLab-Stats#file-stats-core-converters-taxonomy-converter-ts)

usedOf:4
**leaf** · `in 3` · `out 0`
calls: none
called by: [vocabularyRows](42-Anatomy.GovLab-Stats#file-stats-core-converters-taxonomy-converter-ts), [vocabularyRows](42-Anatomy.GovLab-Stats#file-stats-core-converters-taxonomy-converter-ts), [vocabularyRows](42-Anatomy.GovLab-Stats#file-stats-core-converters-taxonomy-converter-ts)

vocabularyRows:17
**relay** · `in 1` · `out 8`
calls: [row](42-Anatomy.GovLab-Stats#file-stats-core-converters-taxonomy-converter-ts), [row](42-Anatomy.GovLab-Stats#file-stats-core-converters-taxonomy-converter-ts), [row](42-Anatomy.GovLab-Stats#file-stats-core-converters-taxonomy-converter-ts), [row](42-Anatomy.GovLab-Stats#file-stats-core-converters-taxonomy-converter-ts), [row](42-Anatomy.GovLab-Stats#file-stats-core-converters-taxonomy-converter-ts), [usedOf](42-Anatomy.GovLab-Stats#file-stats-core-converters-taxonomy-converter-ts), [usedOf](42-Anatomy.GovLab-Stats#file-stats-core-converters-taxonomy-converter-ts), [usedOf](42-Anatomy.GovLab-Stats#file-stats-core-converters-taxonomy-converter-ts)
called by: [collectTaxonomy](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-taxonomy-analyzer-ts)

used:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tags:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 165 steps

### Syntax kinds

identifier 64

property_identifier 29

member_expression 24

arguments 18

type_annotation 17

required_parameter 16

call_expression 16

predefined_type 11

### Once only

program 1

function_type 1

object 1

pair 1

export_statement 1

object_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.b771b284b4e99f62c56640c77b8cd7b12012a39ca72a3a66e42881a30a3463d6.generated.txt)

[root](#folder-stats) [core](#folder-stats-core)

## formatters

A **concern** on the **processing** layer holding **1** file, **25** lines of code, **5** definitions and **0** call edges.

### Stats

Files 1

Lines of code 25

Blank lines 3

Bytes 805

Definitions 5

Exported 5

Callable 3

Call edges 0

leaf flow 3

isolated flow 2

Findings no anomalies

the folder's walk 80 steps

### Files

[metric.formatter.ts](#file-stats-core-formatters-metric-formatter-ts)

- Subject: metric
- Concern: formatter
- Layer: processing
- 25 lines of code
- 5 definitions
- 0 call edges

[root](#folder-stats) [core](#folder-stats-core) [formatters](#folder-stats-core-formatters)

## metric.formatter.ts

- Subject: metric
- Concern: formatter
- Layer: processing

### Stats

Files 1

Lines of code 25

Blank lines 3

Bytes 805

Definitions 5

Exported 5

Callable 3

Call edges 0

leaf flow 3

isolated flow 2

Findings no anomalies

num:19
**leaf** · `in 118` · `out 0`
calls: none
called by: [callGraphLines](42-Anatomy.GovLab-Stats#file-stats-core-reporters-dependency-reporter-ts), [callGraphLines](42-Anatomy.GovLab-Stats#file-stats-core-reporters-dependency-reporter-ts), [callGraphLines](42-Anatomy.GovLab-Stats#file-stats-core-reporters-dependency-reporter-ts), [callGraphLines](42-Anatomy.GovLab-Stats#file-stats-core-reporters-dependency-reporter-ts), [flowRows](42-Anatomy.GovLab-Stats#file-stats-core-reporters-dependency-reporter-ts), [interactionSection](42-Anatomy.GovLab-Stats#file-stats-core-reporters-dependency-reporter-ts), [interactionSection](42-Anatomy.GovLab-Stats#file-stats-core-reporters-dependency-reporter-ts), [interactionSection](42-Anatomy.GovLab-Stats#file-stats-core-reporters-dependency-reporter-ts), [interactionSection](42-Anatomy.GovLab-Stats#file-stats-core-reporters-dependency-reporter-ts), [interactionSection](42-Anatomy.GovLab-Stats#file-stats-core-reporters-dependency-reporter-ts), [fileTypeLines](42-Anatomy.GovLab-Stats#file-stats-core-reporters-metric-reporter-ts), [fileTypeLines](42-Anatomy.GovLab-Stats#file-stats-core-reporters-metric-reporter-ts), [fileTypeLines](42-Anatomy.GovLab-Stats#file-stats-core-reporters-metric-reporter-ts), [mapRows](42-Anatomy.GovLab-Stats#file-stats-core-reporters-metric-reporter-ts), [memorySection](42-Anatomy.GovLab-Stats#file-stats-core-reporters-metric-reporter-ts), [memorySection](42-Anatomy.GovLab-Stats#file-stats-core-reporters-metric-reporter-ts), [qualityCatalogLines](42-Anatomy.GovLab-Stats#file-stats-core-reporters-metric-reporter-ts), [qualityCatalogLines](42-Anatomy.GovLab-Stats#file-stats-core-reporters-metric-reporter-ts), [qualityCatalogLines](42-Anatomy.GovLab-Stats#file-stats-core-reporters-metric-reporter-ts), [qualityCatalogLines](42-Anatomy.GovLab-Stats#file-stats-core-reporters-metric-reporter-ts), [qualityCatalogLines](42-Anatomy.GovLab-Stats#file-stats-core-reporters-metric-reporter-ts), [ratioLines](42-Anatomy.GovLab-Stats#file-stats-core-reporters-metric-reporter-ts), [ratioLines](42-Anatomy.GovLab-Stats#file-stats-core-reporters-metric-reporter-ts), [ratioLines](42-Anatomy.GovLab-Stats#file-stats-core-reporters-metric-reporter-ts), [ratioLines](42-Anatomy.GovLab-Stats#file-stats-core-reporters-metric-reporter-ts), [ratioLines](42-Anatomy.GovLab-Stats#file-stats-core-reporters-metric-reporter-ts), [ratioLines](42-Anatomy.GovLab-Stats#file-stats-core-reporters-metric-reporter-ts), [ratioLines](42-Anatomy.GovLab-Stats#file-stats-core-reporters-metric-reporter-ts), [ratioLines](42-Anatomy.GovLab-Stats#file-stats-core-reporters-metric-reporter-ts), [ratioLines](42-Anatomy.GovLab-Stats#file-stats-core-reporters-metric-reporter-ts), [ratioLines](42-Anatomy.GovLab-Stats#file-stats-core-reporters-metric-reporter-ts), [ratioLines](42-Anatomy.GovLab-Stats#file-stats-core-reporters-metric-reporter-ts), [ratioLines](42-Anatomy.GovLab-Stats#file-stats-core-reporters-metric-reporter-ts), [ratioLines](42-Anatomy.GovLab-Stats#file-stats-core-reporters-metric-reporter-ts), [structuralLines](42-Anatomy.GovLab-Stats#file-stats-core-reporters-metric-reporter-ts), [arrangementSection](42-Anatomy.GovLab-Stats#file-stats-core-reporters-report-reporter-ts), [arrangementSection](42-Anatomy.GovLab-Stats#file-stats-core-reporters-report-reporter-ts), [arrangementSection](42-Anatomy.GovLab-Stats#file-stats-core-reporters-report-reporter-ts), [arrangementSection](42-Anatomy.GovLab-Stats#file-stats-core-reporters-report-reporter-ts), [arrangementSection](42-Anatomy.GovLab-Stats#file-stats-core-reporters-report-reporter-ts), [arrangementSection](42-Anatomy.GovLab-Stats#file-stats-core-reporters-report-reporter-ts), [arrangementSection](42-Anatomy.GovLab-Stats#file-stats-core-reporters-report-reporter-ts), [arrangementSection](42-Anatomy.GovLab-Stats#file-stats-core-reporters-report-reporter-ts), [authoredRows](42-Anatomy.GovLab-Stats#file-stats-core-reporters-report-reporter-ts), [authoredRows](42-Anatomy.GovLab-Stats#file-stats-core-reporters-report-reporter-ts), [authoredRows](42-Anatomy.GovLab-Stats#file-stats-core-reporters-report-reporter-ts), [dynamicsSection](42-Anatomy.GovLab-Stats#file-stats-core-reporters-report-reporter-ts), [dynamicsSection](42-Anatomy.GovLab-Stats#file-stats-core-reporters-report-reporter-ts), [dynamicsSection](42-Anatomy.GovLab-Stats#file-stats-core-reporters-report-reporter-ts), [excludedRows](42-Anatomy.GovLab-Stats#file-stats-core-reporters-report-reporter-ts), [existenceSection](42-Anatomy.GovLab-Stats#file-stats-core-reporters-report-reporter-ts), [existenceSection](42-Anatomy.GovLab-Stats#file-stats-core-reporters-report-reporter-ts), [existenceSection](42-Anatomy.GovLab-Stats#file-stats-core-reporters-report-reporter-ts), [existenceSection](42-Anatomy.GovLab-Stats#file-stats-core-reporters-report-reporter-ts), [existenceSection](42-Anatomy.GovLab-Stats#file-stats-core-reporters-report-reporter-ts), [existenceSection](42-Anatomy.GovLab-Stats#file-stats-core-reporters-report-reporter-ts), [existenceSection](42-Anatomy.GovLab-Stats#file-stats-core-reporters-report-reporter-ts), [existenceSection](42-Anatomy.GovLab-Stats#file-stats-core-reporters-report-reporter-ts), [existenceSection](42-Anatomy.GovLab-Stats#file-stats-core-reporters-report-reporter-ts), [existenceSection](42-Anatomy.GovLab-Stats#file-stats-core-reporters-report-reporter-ts), [existenceSection](42-Anatomy.GovLab-Stats#file-stats-core-reporters-report-reporter-ts), [existenceSection](42-Anatomy.GovLab-Stats#file-stats-core-reporters-report-reporter-ts), [existenceSection](42-Anatomy.GovLab-Stats#file-stats-core-reporters-report-reporter-ts), [existenceSection](42-Anatomy.GovLab-Stats#file-stats-core-reporters-report-reporter-ts), [existenceSection](42-Anatomy.GovLab-Stats#file-stats-core-reporters-report-reporter-ts), [unclassifiedRows](42-Anatomy.GovLab-Stats#file-stats-core-reporters-report-reporter-ts), [unclassifiedRows](42-Anatomy.GovLab-Stats#file-stats-core-reporters-report-reporter-ts), [appSection](42-Anatomy.GovLab-Stats#file-stats-core-reporters-site-reporter-ts), [appSection](42-Anatomy.GovLab-Stats#file-stats-core-reporters-site-reporter-ts), [appSection](42-Anatomy.GovLab-Stats#file-stats-core-reporters-site-reporter-ts), [appSection](42-Anatomy.GovLab-Stats#file-stats-core-reporters-site-reporter-ts), [appSection](42-Anatomy.GovLab-Stats#file-stats-core-reporters-site-reporter-ts), [appSection](42-Anatomy.GovLab-Stats#file-stats-core-reporters-site-reporter-ts), [appSection](42-Anatomy.GovLab-Stats#file-stats-core-reporters-site-reporter-ts), [appSection](42-Anatomy.GovLab-Stats#file-stats-core-reporters-site-reporter-ts), [appSection](42-Anatomy.GovLab-Stats#file-stats-core-reporters-site-reporter-ts), [conformanceRows](42-Anatomy.GovLab-Stats#file-stats-core-reporters-taxonomy-reporter-ts), [conformanceRows](42-Anatomy.GovLab-Stats#file-stats-core-reporters-taxonomy-reporter-ts), [conformanceRows](42-Anatomy.GovLab-Stats#file-stats-core-reporters-taxonomy-reporter-ts), [conformanceRows](42-Anatomy.GovLab-Stats#file-stats-core-reporters-taxonomy-reporter-ts), [conformanceRows](42-Anatomy.GovLab-Stats#file-stats-core-reporters-taxonomy-reporter-ts), [conformanceTable](42-Anatomy.GovLab-Stats#file-stats-core-reporters-taxonomy-reporter-ts), [conformanceTable](42-Anatomy.GovLab-Stats#file-stats-core-reporters-taxonomy-reporter-ts), [conformanceTable](42-Anatomy.GovLab-Stats#file-stats-core-reporters-taxonomy-reporter-ts), [conformanceTable](42-Anatomy.GovLab-Stats#file-stats-core-reporters-taxonomy-reporter-ts), [conformanceTable](42-Anatomy.GovLab-Stats#file-stats-core-reporters-taxonomy-reporter-ts), [containerRows](42-Anatomy.GovLab-Stats#file-stats-core-reporters-taxonomy-reporter-ts), [coverageTable](42-Anatomy.GovLab-Stats#file-stats-core-reporters-taxonomy-reporter-ts), [coverageTable](42-Anatomy.GovLab-Stats#file-stats-core-reporters-taxonomy-reporter-ts), [coverageTable](42-Anatomy.GovLab-Stats#file-stats-core-reporters-taxonomy-reporter-ts), [depthRows](42-Anatomy.GovLab-Stats#file-stats-core-reporters-taxonomy-reporter-ts), [layerTable](42-Anatomy.GovLab-Stats#file-stats-core-reporters-taxonomy-reporter-ts), [vocabularyTable](42-Anatomy.GovLab-Stats#file-stats-core-reporters-taxonomy-reporter-ts), [vocabularyTable](42-Anatomy.GovLab-Stats#file-stats-core-reporters-taxonomy-reporter-ts), [vocabularyTable](42-Anatomy.GovLab-Stats#file-stats-core-reporters-taxonomy-reporter-ts), [cell](42-Anatomy.GovLab-Stats#file-stats-core-reporters-validation-reporter-ts), [enforcementLines](42-Anatomy.GovLab-Stats#file-stats-core-reporters-validation-reporter-ts), [enforcementLines](42-Anatomy.GovLab-Stats#file-stats-core-reporters-validation-reporter-ts), [enforcementLines](42-Anatomy.GovLab-Stats#file-stats-core-reporters-validation-reporter-ts), [enforcementLines](42-Anatomy.GovLab-Stats#file-stats-core-reporters-validation-reporter-ts), [enforcementLines](42-Anatomy.GovLab-Stats#file-stats-core-reporters-validation-reporter-ts), [enforcementLines](42-Anatomy.GovLab-Stats#file-stats-core-reporters-validation-reporter-ts), [enforcementLines](42-Anatomy.GovLab-Stats#file-stats-core-reporters-validation-reporter-ts), [enforcementLines](42-Anatomy.GovLab-Stats#file-stats-core-reporters-validation-reporter-ts), [failingRows](42-Anatomy.GovLab-Stats#file-stats-core-reporters-validation-reporter-ts), [gateLines](42-Anatomy.GovLab-Stats#file-stats-core-reporters-validation-reporter-ts), [gateLines](42-Anatomy.GovLab-Stats#file-stats-core-reporters-validation-reporter-ts), [gateLines](42-Anatomy.GovLab-Stats#file-stats-core-reporters-validation-reporter-ts), [stageRows](42-Anatomy.GovLab-Stats#file-stats-core-reporters-validation-reporter-ts), [stageRows](42-Anatomy.GovLab-Stats#file-stats-core-reporters-validation-reporter-ts), [stageRows](42-Anatomy.GovLab-Stats#file-stats-core-reporters-validation-reporter-ts), [typecheckLines](42-Anatomy.GovLab-Stats#file-stats-core-reporters-validation-reporter-ts), [typecheckLines](42-Anatomy.GovLab-Stats#file-stats-core-reporters-validation-reporter-ts), [typecheckLines](42-Anatomy.GovLab-Stats#file-stats-core-reporters-validation-reporter-ts), [typecheckLines](42-Anatomy.GovLab-Stats#file-stats-core-reporters-validation-reporter-ts), [typecheckLines](42-Anatomy.GovLab-Stats#file-stats-core-reporters-validation-reporter-ts), [typecheckLines](42-Anatomy.GovLab-Stats#file-stats-core-reporters-validation-reporter-ts), [typecheckLines](42-Anatomy.GovLab-Stats#file-stats-core-reporters-validation-reporter-ts)

pct:23
**leaf** · `in 13` · `out 0`
calls: none
called by: [callGraphLines](42-Anatomy.GovLab-Stats#file-stats-core-reporters-dependency-reporter-ts), [flowRows](42-Anatomy.GovLab-Stats#file-stats-core-reporters-dependency-reporter-ts), [qualityCatalogLines](42-Anatomy.GovLab-Stats#file-stats-core-reporters-metric-reporter-ts), [ratioLines](42-Anatomy.GovLab-Stats#file-stats-core-reporters-metric-reporter-ts), [ratioLines](42-Anatomy.GovLab-Stats#file-stats-core-reporters-metric-reporter-ts), [ratioLines](42-Anatomy.GovLab-Stats#file-stats-core-reporters-metric-reporter-ts), [ratioLines](42-Anatomy.GovLab-Stats#file-stats-core-reporters-metric-reporter-ts), [ratioLines](42-Anatomy.GovLab-Stats#file-stats-core-reporters-metric-reporter-ts), [ratioLines](42-Anatomy.GovLab-Stats#file-stats-core-reporters-metric-reporter-ts), [conformanceRows](42-Anatomy.GovLab-Stats#file-stats-core-reporters-taxonomy-reporter-ts), [conformanceTable](42-Anatomy.GovLab-Stats#file-stats-core-reporters-taxonomy-reporter-ts), [coverageTable](42-Anatomy.GovLab-Stats#file-stats-core-reporters-taxonomy-reporter-ts), [coverageTable](42-Anatomy.GovLab-Stats#file-stats-core-reporters-taxonomy-reporter-ts)

humanBytes:9
**leaf** · `in 6` · `out 0`
calls: none
called by: [fileTypeLines](42-Anatomy.GovLab-Stats#file-stats-core-reporters-metric-reporter-ts), [memorySection](42-Anatomy.GovLab-Stats#file-stats-core-reporters-metric-reporter-ts), [arrangementSection](42-Anatomy.GovLab-Stats#file-stats-core-reporters-report-reporter-ts), [authoredRows](42-Anatomy.GovLab-Stats#file-stats-core-reporters-report-reporter-ts), [excludedRows](42-Anatomy.GovLab-Stats#file-stats-core-reporters-report-reporter-ts), [appSection](42-Anatomy.GovLab-Stats#file-stats-core-reporters-site-reporter-ts)

value:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

unit:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 80 steps

### Syntax kinds

identifier 38

binary_expression 9

type_annotation 7

predefined_type 7

number 7

member_expression 6

property_identifier 6

import_specifier 5

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

while_statement 1

ternary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.8adbe3b417f6d7292e0df5472bb80ab3505ceb337b570afce604295d88dd7656.generated.txt)

[root](#folder-stats) [core](#folder-stats-core)

## loaders

A **concern** on the **infrastructure** layer holding **11** files, **419** lines of code, **78** definitions and **65** call edges.

### Stats

Files 11

Lines of code 419

Blank lines 30

Bytes 19629

Definitions 78

Exported 42

Callable 31

Call edges 65

isolated flow 52

entry flow 15

leaf flow 8

relay flow 3

Findings no anomalies

the folder's walk 1914 steps

### Files

[agent.loader.ts](#file-stats-core-loaders-agent-loader-ts)

- Subject: agent
- Concern: loader
- Layer: infrastructure
- 61 lines of code
- 14 definitions
- 3 call edges

[catalog.loader.ts](#file-stats-core-loaders-catalog-loader-ts)

- Subject: catalog
- Concern: loader
- Layer: infrastructure
- 46 lines of code
- 9 definitions
- 4 call edges

[code.loader.ts](#file-stats-core-loaders-code-loader-ts)

- Subject: code
- Concern: loader
- Layer: infrastructure
- 72 lines of code
- 15 definitions
- 9 call edges

[config.loader.ts](#file-stats-core-loaders-config-loader-ts)

- Subject: config
- Concern: loader
- Layer: infrastructure
- 35 lines of code
- 6 definitions
- 5 call edges

[data.loader.ts](#file-stats-core-loaders-data-loader-ts)

- Subject: data
- Concern: loader
- Layer: infrastructure
- 4 lines of code
- 1 definitions
- 0 call edges

[document.loader.ts](#file-stats-core-loaders-document-loader-ts)

- Subject: document
- Concern: loader
- Layer: infrastructure
- 32 lines of code
- 5 definitions
- 3 call edges

[folder.loader.ts](#file-stats-core-loaders-folder-loader-ts)

- Subject: folder
- Concern: loader
- Layer: infrastructure
- 18 lines of code
- 4 definitions
- 2 call edges

[manifest.loader.ts](#file-stats-core-loaders-manifest-loader-ts)

- Subject: manifest
- Concern: loader
- Layer: infrastructure
- 47 lines of code
- 6 definitions
- 7 call edges

[pattern.loader.ts](#file-stats-core-loaders-pattern-loader-ts)

- Subject: pattern
- Concern: loader
- Layer: infrastructure
- 27 lines of code
- 6 definitions
- 8 call edges

[registry.loader.ts](#file-stats-core-loaders-registry-loader-ts)

- Subject: registry
- Concern: loader
- Layer: infrastructure
- 24 lines of code
- 5 definitions
- 7 call edges

[report.loader.ts](#file-stats-core-loaders-report-loader-ts)

- Subject: report
- Concern: loader
- Layer: infrastructure
- 53 lines of code
- 7 definitions
- 17 call edges

[root](#folder-stats) [core](#folder-stats-core) [loaders](#folder-stats-core-loaders)

## agent.loader.ts

- Subject: agent
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 61

Blank lines 5

Bytes 2578

Definitions 14

Exported 6

Callable 5

Call edges 3

isolated flow 10

entry flow 2

leaf flow 2

Findings no anomalies

projectSlug:22
**leaf** · `in 1` · `out 0`
calls: none
called by: [memoryDirOf](42-Anatomy.GovLab-Stats#file-stats-core-loaders-agent-loader-ts)

countIndexEntries:31
**leaf** · `in 1` · `out 0`
calls: none
called by: [readMemoryFile](42-Anatomy.GovLab-Stats#file-stats-core-loaders-agent-loader-ts)

readMemoryFile:35
**entry** · `in 0` · `out 2`
calls: [countIndexEntries](42-Anatomy.GovLab-Stats#file-stats-core-loaders-agent-loader-ts), [frontmatterValue](42-Anatomy.GovLab-Stats#file-stats-core-selectors-document-selector-ts)
called by: none

memoryDirOf:44
**entry** · `in 0` · `out 1`
calls: [projectSlug](42-Anatomy.GovLab-Stats#file-stats-core-loaders-agent-loader-ts)
called by: none

slug:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

at:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ch:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

abs:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

text:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

collectMemory:48
**isolated** · `in 0` · `out 0`
calls: none
called by: none

dir:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

entries:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parsed:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

typed:57
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 278 steps

### Syntax kinds

identifier 117

property_identifier 42

arguments 28

call_expression 27

member_expression 26

import_specifier 19

pair 16

required_parameter 15

### Once only

program 1

for_statement 1

expression_statement 1

ternary_expression 1

new_expression 1

false 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.0b72866995d9f732e86c1478ecddf87529902e5ea4591832c7bd9aa7f4061bf2.generated.txt)

[root](#folder-stats) [core](#folder-stats-core) [loaders](#folder-stats-core-loaders)

## catalog.loader.ts

- Subject: catalog
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 46

Blank lines 3

Bytes 1844

Definitions 9

Exported 6

Callable 3

Call edges 4

isolated flow 6

entry flow 2

leaf flow 1

Findings no anomalies

emptyQuality:15
**leaf** · `in 1` · `out 0`
calls: none
called by: [collectQuality](42-Anatomy.GovLab-Stats#file-stats-core-loaders-catalog-loader-ts)

collectQuality:29
**entry** · `in 0` · `out 3`
calls: [emptyQuality](42-Anatomy.GovLab-Stats#file-stats-core-loaders-catalog-loader-ts), [arrayField](42-Anatomy.GovLab-Stats#file-stats-core-selectors-field-selector-ts), [arrayField](42-Anatomy.GovLab-Stats#file-stats-core-selectors-field-selector-ts)
called by: none

tallyBy:7
**entry** · `in 0` · `out 1`
calls: [stringField](42-Anatomy.GovLab-Stats#file-stats-core-selectors-field-selector-ts)
called by: none

counts:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rawRules:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rules:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

byEcosystem:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

byTool:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

conceptIndex:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 167 steps

### Syntax kinds

identifier 65

property_identifier 32

arguments 23

call_expression 20

member_expression 16

pair 16

string 13

string_fragment 13

### Once only

program 1

readonly_type 1

generic_type 1

for_in_statement 1

expression_statement 1

false 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.ed017c36c398faebfbdd534105aa3403c3b90fe92732cef34f9a1137f86a896f.generated.txt)

[root](#folder-stats) [core](#folder-stats-core) [loaders](#folder-stats-core-loaders)

## code.loader.ts

- Subject: code
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 72

Blank lines 5

Bytes 3502

Definitions 15

Exported 4

Callable 5

Call edges 9

isolated flow 11

entry flow 2

leaf flow 2

Findings no anomalies

flowCounts:46
**leaf** · `in 1` · `out 0`
calls: none
called by: [collectAnalysis](42-Anatomy.GovLab-Stats#file-stats-core-loaders-code-loader-ts)

sumOf:54
**leaf** · `in 1` · `out 0`
calls: none
called by: [collectAnalysis](42-Anatomy.GovLab-Stats#file-stats-core-loaders-code-loader-ts)

readModuleAnalysis:29
**entry** · `in 0` · `out 7`
calls: [isRecord](42-Anatomy.GovLab-Stats#file-stats-core-predicates-record-predicate-ts), [arrayField](42-Anatomy.GovLab-Stats#file-stats-core-selectors-field-selector-ts), [numberField](42-Anatomy.GovLab-Stats#file-stats-core-selectors-field-selector-ts), [numberField](42-Anatomy.GovLab-Stats#file-stats-core-selectors-field-selector-ts), [numberField](42-Anatomy.GovLab-Stats#file-stats-core-selectors-field-selector-ts), [stringField](42-Anatomy.GovLab-Stats#file-stats-core-selectors-field-selector-ts), [stringField](42-Anatomy.GovLab-Stats#file-stats-core-selectors-field-selector-ts)
called by: none

collectAnalysis:58
**entry** · `in 0` · `out 2`
calls: [flowCounts](42-Anatomy.GovLab-Stats#file-stats-core-loaders-code-loader-ts), [sumOf](42-Anatomy.GovLab-Stats#file-stats-core-loaders-code-loader-ts)
called by: none

findAnalysisFiles:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

hexDir:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

entries:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

here:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

deeper:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

data:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

summary:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

counts:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

modules:59
**isolated** · `in 0` · `out 0`
calls: none
called by: none

edges:62
**isolated** · `in 0` · `out 0`
calls: none
called by: none

unresolvedCalls:63
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 357 steps

### Syntax kinds

identifier 152

property_identifier 46

arguments 43

call_expression 42

member_expression 33

required_parameter 28

formal_parameters 22

string 20

### Once only

program 1

union_type 1

literal_type 1

generic_type 1

new_expression 1

for_in_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.c26d5d76ea4e66633cd4318a2b3f3a5e2255d40eda82ab59735889a5abe59fc4.generated.txt)

[root](#folder-stats) [core](#folder-stats-core) [loaders](#folder-stats-core-loaders)

## config.loader.ts

- Subject: config
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 35

Blank lines 2

Bytes 1744

Definitions 6

Exported 3

Callable 2

Call edges 5

isolated flow 4

entry flow 2

Findings no anomalies

collectTypescript:25
**entry** · `in 0` · `out 3`
calls: [isRecord](42-Anatomy.GovLab-Stats#file-stats-core-predicates-record-predicate-ts), [field](42-Anatomy.GovLab-Stats#file-stats-core-selectors-field-selector-ts), [stringField](42-Anatomy.GovLab-Stats#file-stats-core-selectors-field-selector-ts)
called by: none

memberConfigOf:16
**entry** · `in 0` · `out 2`
calls: [readJson](42-Anatomy.GovLab-Stats#file-stats-core-loaders-data-loader-ts), [stringField](42-Anatomy.GovLab-Stats#file-stats-core-selectors-field-selector-ts)
called by: none

member:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

file:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

members:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

options:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 168 steps

### Syntax kinds

identifier 71

property_identifier 26

call_expression 21

arguments 21

member_expression 16

import_specifier 13

string 12

string_fragment 12

### Once only

program 1

if_statement 1

parenthesized_expression 1

export_statement 1

ternary_expression 1

number 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.9a80e96281277098274748c0619e1b23e96cd9734f993abd06f3b55df47f0277.generated.txt)

[root](#folder-stats) [core](#folder-stats-core) [loaders](#folder-stats-core-loaders)

## data.loader.ts

- Subject: data
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 4

Blank lines 1

Bytes 197

Definitions 1

Exported 1

Callable 1

Call edges 0

leaf flow 1

Findings no anomalies

readJson:3
**leaf** · `in 1` · `out 0`
calls: none
called by: [memberConfigOf](42-Anatomy.GovLab-Stats#file-stats-core-loaders-config-loader-ts)

the file's walk 22 steps

### Syntax kinds

identifier 10

call_expression 3

arguments 3

import_specifier 2

string 2

string_fragment 2

type_annotation 2

predefined_type 2

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

export_statement 1

lexical_declaration 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.db3412ac26cab10dc1da20c80487ede7a4355aa386bd9a5d64b700a9b7720cea.generated.txt)

[root](#folder-stats) [core](#folder-stats-core) [loaders](#folder-stats-core-loaders)

## document.loader.ts

- Subject: document
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 32

Blank lines 2

Bytes 1632

Definitions 5

Exported 3

Callable 2

Call edges 3

isolated flow 4

entry flow 1

Findings no anomalies

walkDocs:12
**entry** · `in 0` · `out 3`
calls: [readdirSafe](42-Anatomy.GovLab-Stats#file-stats-core-loaders-folder-loader-ts), [frontmatterValue](42-Anatomy.GovLab-Stats#file-stats-core-selectors-document-selector-ts), [ignore](42-Anatomy.GovLab-Stats#file-stats-runtime-entrypoints-metric-entrypoint-ts)
called by: none

abs:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

collectDocArch:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

base:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

docs:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 154 steps

### Syntax kinds

identifier 67

property_identifier 21

call_expression 19

arguments 19

member_expression 16

import_specifier 12

string 12

string_fragment 12

### Once only

program 1

number 1

export_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.00c9e9b4bb73f3ae91f55ddb0099ca7aebd775f509e5004fdc7d2432e3677ec0.generated.txt)

[root](#folder-stats) [core](#folder-stats-core) [loaders](#folder-stats-core-loaders)

## folder.loader.ts

- Subject: folder
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 18

Blank lines 3

Bytes 908

Definitions 4

Exported 4

Callable 3

Call edges 2

isolated flow 2

leaf flow 1

relay flow 1

Findings no anomalies

readdirSafe:5
**leaf** · `in 5` · `out 0`
calls: none
called by: [descendantDirs](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-site-analyzer-ts), [walkDocs](42-Anatomy.GovLab-Stats#file-stats-core-loaders-document-loader-ts), [walkFiles](42-Anatomy.GovLab-Stats#file-stats-core-loaders-folder-loader-ts), [expand](42-Anatomy.GovLab-Stats#file-stats-core-resolvers-package-resolver-ts), [holdsManifest](42-Anatomy.GovLab-Stats#file-stats-core-resolvers-package-resolver-ts)

walkFiles:13
**relay** · `in 3` · `out 2`
calls: [readdirSafe](42-Anatomy.GovLab-Stats#file-stats-core-loaders-folder-loader-ts), [ignore](42-Anatomy.GovLab-Stats#file-stats-runtime-entrypoints-metric-entrypoint-ts)
called by: [collectApp](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-site-analyzer-ts), [assessedUnder](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-taxonomy-analyzer-ts), [collectUngoverned](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-taxonomy-analyzer-ts)

readdirOrNull:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

abs:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 102 steps

### Syntax kinds

identifier 43

call_expression 15

arguments 15

property_identifier 8

type_annotation 7

import_specifier 6

member_expression 6

required_parameter 5

### Once only

program 1

union_type 1

literal_type 1

arrow_function 1

if_statement 1

parenthesized_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.c8de2c0e4e07884ee4b8f7fb48810208241f158f46554a6a4d2783c35070bf98.generated.txt)

[root](#folder-stats) [core](#folder-stats-core) [loaders](#folder-stats-core-loaders)

## manifest.loader.ts

- Subject: manifest
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 47

Blank lines 2

Bytes 2372

Definitions 6

Exported 2

Callable 2

Call edges 7

isolated flow 5

entry flow 1

Findings no anomalies

moduleAt:13
**entry** · `in 0` · `out 7`
calls: [isRecord](42-Anatomy.GovLab-Stats#file-stats-core-predicates-record-predicate-ts), [arrayField](42-Anatomy.GovLab-Stats#file-stats-core-selectors-field-selector-ts), [arrayField](42-Anatomy.GovLab-Stats#file-stats-core-selectors-field-selector-ts), [field](42-Anatomy.GovLab-Stats#file-stats-core-selectors-field-selector-ts), [field](42-Anatomy.GovLab-Stats#file-stats-core-selectors-field-selector-ts), [stringField](42-Anatomy.GovLab-Stats#file-stats-core-selectors-field-selector-ts), [posixOf](42-Anatomy.GovLab-Stats#file-stats-core-selectors-source-selector-ts)
called by: none

files:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rel:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

data:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

collectWorkspace:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

modules:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 244 steps

### Syntax kinds

identifier 98

property_identifier 49

member_expression 35

arguments 32

call_expression 31

string 16

string_fragment 16

required_parameter 16

### Once only

program 1

union_type 1

literal_type 1

new_expression 1

if_statement 1

parenthesized_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.fb045694cca52b73d0706043c65f33b8c82fb5d447f584fcf9a52dfc71e5da7e.generated.txt)

[root](#folder-stats) [core](#folder-stats-core) [loaders](#folder-stats-core-loaders)

## pattern.loader.ts

- Subject: pattern
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 27

Blank lines 2

Bytes 1482

Definitions 6

Exported 5

Callable 2

Call edges 8

isolated flow 4

entry flow 1

relay flow 1

Findings no anomalies

countMap:9
**relay** · `in 2` · `out 2`
calls: [isRecord](42-Anatomy.GovLab-Stats#file-stats-core-predicates-record-predicate-ts), [numberField](42-Anatomy.GovLab-Stats#file-stats-core-selectors-field-selector-ts)
called by: [collectFindings](42-Anatomy.GovLab-Stats#file-stats-core-loaders-pattern-loader-ts), [collectFindings](42-Anatomy.GovLab-Stats#file-stats-core-loaders-pattern-loader-ts)

collectFindings:13
**entry** · `in 0` · `out 6`
calls: [countMap](42-Anatomy.GovLab-Stats#file-stats-core-loaders-pattern-loader-ts), [countMap](42-Anatomy.GovLab-Stats#file-stats-core-loaders-pattern-loader-ts), [field](42-Anatomy.GovLab-Stats#file-stats-core-selectors-field-selector-ts), [field](42-Anatomy.GovLab-Stats#file-stats-core-selectors-field-selector-ts), [numberField](42-Anatomy.GovLab-Stats#file-stats-core-selectors-field-selector-ts), [numberField](42-Anatomy.GovLab-Stats#file-stats-core-selectors-field-selector-ts)
called by: none

data:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

summary:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

modules:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

withFindings:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 144 steps

### Syntax kinds

identifier 64

arguments 21

call_expression 20

property_identifier 20

string 15

string_fragment 15

member_expression 12

import_specifier 9

### Once only

program 1

generic_type 1

type_arguments 1

new_expression 1

ternary_expression 1

export_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.6d7c05029b4a98bebf5381edafd6b7724ef04ac7ae6f10bd1545cbc17efe4492.generated.txt)

[root](#folder-stats) [core](#folder-stats-core) [loaders](#folder-stats-core-loaders)

## registry.loader.ts

- Subject: registry
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 24

Blank lines 1

Bytes 1293

Definitions 5

Exported 5

Callable 2

Call edges 7

isolated flow 3

entry flow 1

relay flow 1

Findings no anomalies

withDisposition:12
**relay** · `in 4` · `out 1`
calls: [stringField](42-Anatomy.GovLab-Stats#file-stats-core-selectors-field-selector-ts)
called by: [readRegistry](42-Anatomy.GovLab-Stats#file-stats-core-loaders-registry-loader-ts), [readRegistry](42-Anatomy.GovLab-Stats#file-stats-core-loaders-registry-loader-ts), [readRegistry](42-Anatomy.GovLab-Stats#file-stats-core-loaders-registry-loader-ts), [readRegistry](42-Anatomy.GovLab-Stats#file-stats-core-loaders-registry-loader-ts)

readRegistry:8
**entry** · `in 0` · `out 6`
calls: [withDisposition](42-Anatomy.GovLab-Stats#file-stats-core-loaders-registry-loader-ts), [withDisposition](42-Anatomy.GovLab-Stats#file-stats-core-loaders-registry-loader-ts), [withDisposition](42-Anatomy.GovLab-Stats#file-stats-core-loaders-registry-loader-ts), [withDisposition](42-Anatomy.GovLab-Stats#file-stats-core-loaders-registry-loader-ts), [stringField](42-Anatomy.GovLab-Stats#file-stats-core-selectors-field-selector-ts), [stringField](42-Anatomy.GovLab-Stats#file-stats-core-selectors-field-selector-ts)
called by: none

registry:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

records:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

nonPlugin:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 112 steps

### Syntax kinds

identifier 47

property_identifier 20

call_expression 15

arguments 15

member_expression 13

string 12

string_fragment 12

import_specifier 7

### Once only

program 1

export_statement 1

type_identifier 1

true 1

array_type 1

parenthesized_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.e29d57424a9c6a105c33edde8c4eb20abdfa00d244ca674837afd353546e2227.generated.txt)

[root](#folder-stats) [core](#folder-stats-core) [loaders](#folder-stats-core-loaders)

## report.loader.ts

- Subject: report
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 53

Blank lines 4

Bytes 2077

Definitions 7

Exported 3

Callable 4

Call edges 17

entry flow 3

isolated flow 3

leaf flow 1

Findings no anomalies

emptyVerify:8
**leaf** · `in 1` · `out 0`
calls: none
called by: [collectVerifyReport](42-Anatomy.GovLab-Stats#file-stats-core-loaders-report-loader-ts)

collectVerifyReport:38
**entry** · `in 0` · `out 10`
calls: [emptyVerify](42-Anatomy.GovLab-Stats#file-stats-core-loaders-report-loader-ts), [isRecord](42-Anatomy.GovLab-Stats#file-stats-core-predicates-record-predicate-ts), [arrayField](42-Anatomy.GovLab-Stats#file-stats-core-selectors-field-selector-ts), [field](42-Anatomy.GovLab-Stats#file-stats-core-selectors-field-selector-ts), [numberField](42-Anatomy.GovLab-Stats#file-stats-core-selectors-field-selector-ts), [numberField](42-Anatomy.GovLab-Stats#file-stats-core-selectors-field-selector-ts), [numberField](42-Anatomy.GovLab-Stats#file-stats-core-selectors-field-selector-ts), [numberField](42-Anatomy.GovLab-Stats#file-stats-core-selectors-field-selector-ts), [stringField](42-Anatomy.GovLab-Stats#file-stats-core-selectors-field-selector-ts), [stringField](42-Anatomy.GovLab-Stats#file-stats-core-selectors-field-selector-ts)
called by: none

toStage:28
**entry** · `in 0` · `out 5`
calls: [arrayField](42-Anatomy.GovLab-Stats#file-stats-core-selectors-field-selector-ts), [numberField](42-Anatomy.GovLab-Stats#file-stats-core-selectors-field-selector-ts), [numberField](42-Anatomy.GovLab-Stats#file-stats-core-selectors-field-selector-ts), [numberField](42-Anatomy.GovLab-Stats#file-stats-core-selectors-field-selector-ts), [stringField](42-Anatomy.GovLab-Stats#file-stats-core-selectors-field-selector-ts)
called by: none

toStep:19
**entry** · `in 0` · `out 2`
calls: [field](42-Anatomy.GovLab-Stats#file-stats-core-selectors-field-selector-ts), [stringField](42-Anatomy.GovLab-Stats#file-stats-core-selectors-field-selector-ts)
called by: none

violations:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

raw:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

totals:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 166 steps

### Syntax kinds

identifier 70

property_identifier 31

pair 28

string 26

string_fragment 24

call_expression 23

arguments 23

number 11

### Once only

program 1

array 1

ternary_expression 1

null 1

export_statement 1

if_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.f8b19748ccd050139658e36d7c7d3013fea30f618b7a79bc01a4a5454ad25556.generated.txt)

[root](#folder-stats) [core](#folder-stats-core)

## persistence

A **concern** on the **infrastructure** layer holding **1** file, **10** lines of code, **2** definitions and **0** call edges.

### Stats

Files 1

Lines of code 10

Blank lines 1

Bytes 476

Definitions 2

Exported 2

Callable 1

Call edges 0

isolated flow 2

Findings no anomalies

the folder's walk 35 steps

### Files

[metric.persistence.ts](#file-stats-core-persistence-metric-persistence-ts)

- Subject: metric
- Concern: persistence
- Layer: infrastructure
- 10 lines of code
- 2 definitions
- 0 call edges

[root](#folder-stats) [core](#folder-stats-core) [persistence](#folder-stats-core-persistence)

## metric.persistence.ts

- Subject: metric
- Concern: persistence
- Layer: infrastructure

### Stats

Files 1

Lines of code 10

Blank lines 1

Bytes 476

Definitions 2

Exported 2

Callable 1

Call edges 0

isolated flow 2

Findings no anomalies

writeCensus:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

target:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 35 steps

### Syntax kinds

identifier 18

import_statement 4

import_clause 4

string 4

string_fragment 4

named_imports 3

import_specifier 3

type_annotation 3

### Once only

program 1

export_statement 1

function_expression 1

formal_parameters 1

generic_type 1

type_identifier 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.9f782f07d2f7473c68666f5fd44301475d95eac8c0dcf6a05306e4764d04168a.generated.txt)

[root](#folder-stats) [core](#folder-stats-core)

## predicates

A **concern** on the **infrastructure** layer holding **3** files, **51** lines of code, **12** definitions and **1** call edge.

### Stats

Files 3

Lines of code 51

Blank lines 6

Bytes 2197

Definitions 12

Exported 11

Callable 7

Call edges 1

isolated flow 7

leaf flow 4

relay flow 1

Findings no anomalies

the folder's walk 232 steps

### Files

[record.predicate.ts](#file-stats-core-predicates-record-predicate-ts)

- Subject: record
- Concern: predicate
- Layer: infrastructure
- 3 lines of code
- 1 definitions
- 0 call edges

[rule.predicate.ts](#file-stats-core-predicates-rule-predicate-ts)

- Subject: rule
- Concern: predicate
- Layer: infrastructure
- 5 lines of code
- 2 definitions
- 0 call edges

[source.predicate.ts](#file-stats-core-predicates-source-predicate-ts)

- Subject: source
- Concern: predicate
- Layer: infrastructure
- 43 lines of code
- 9 definitions
- 1 call edges

[root](#folder-stats) [core](#folder-stats-core) [predicates](#folder-stats-core-predicates)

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
**leaf** · `in 8` · `out 0`
calls: none
called by: [declaredDependencies](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-dependency-analyzer-ts), [rulesOf](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-rule-analyzer-ts), [readModuleAnalysis](42-Anatomy.GovLab-Stats#file-stats-core-loaders-code-loader-ts), [collectTypescript](42-Anatomy.GovLab-Stats#file-stats-core-loaders-config-loader-ts), [moduleAt](42-Anatomy.GovLab-Stats#file-stats-core-loaders-manifest-loader-ts), [countMap](42-Anatomy.GovLab-Stats#file-stats-core-loaders-pattern-loader-ts), [collectVerifyReport](42-Anatomy.GovLab-Stats#file-stats-core-loaders-report-loader-ts), [field](42-Anatomy.GovLab-Stats#file-stats-core-selectors-field-selector-ts)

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

[root](#folder-stats) [core](#folder-stats-core) [predicates](#folder-stats-core-predicates)

## rule.predicate.ts

- Subject: rule
- Concern: predicate
- Layer: infrastructure

### Stats

Files 1

Lines of code 5

Blank lines 1

Bytes 306

Definitions 2

Exported 2

Callable 1

Call edges 0

isolated flow 2

Findings no anomalies

isOff:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

severity:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 27 steps

### Syntax kinds

identifier 14

binary_expression 7

type_annotation 3

predefined_type 3

lexical_declaration 2

variable_declarator 2

call_expression 2

member_expression 2

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

string 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.b46c8b3a2222584750edf0160b9e7b89f2f6c8d9db0fb5d30df26d0e432c80bc.generated.txt)

[root](#folder-stats) [core](#folder-stats-core) [predicates](#folder-stats-core-predicates)

## source.predicate.ts

- Subject: source
- Concern: predicate
- Layer: infrastructure

### Stats

Files 1

Lines of code 43

Blank lines 5

Bytes 1713

Definitions 9

Exported 8

Callable 5

Call edges 1

isolated flow 5

leaf flow 3

relay flow 1

Findings no anomalies

isGeneratedPath:29
**relay** · `in 3` · `out 1`
calls: [hasGeneratedSegment](42-Anatomy.GovLab-Stats#file-stats-core-predicates-source-predicate-ts)
called by: [isAuthoredSource](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-site-analyzer-ts), [classOf](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-source-analyzer-ts), [isAssessable](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-taxonomy-analyzer-ts)

hasGeneratedSegment:17
**leaf** · `in 1` · `out 0`
calls: none
called by: [isGeneratedPath](42-Anatomy.GovLab-Stats#file-stats-core-predicates-source-predicate-ts)

isGeneratedHead:24
**leaf** · `in 1` · `out 0`
calls: none
called by: [classOf](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-source-analyzer-ts)

isTestFile:41
**leaf** · `in 1` · `out 0`
calls: none
called by: [observe](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-source-analyzer-ts)

head:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

base:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

isBinaryBuffer:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lower:42
**isolated** · `in 0` · `out 0`
calls: none
called by: none

segments:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 189 steps

### Syntax kinds

identifier 76

call_expression 27

member_expression 27

property_identifier 27

arguments 27

type_annotation 13

import_specifier 12

predefined_type 12

### Once only

program 1

unary_expression 1

type_identifier 1

template_string 1

template_substitution 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.c390cf57c7d905a4c0126bd0779d39a6992e1f8feaf1dd910a6fb82e6f267fed.generated.txt)

[root](#folder-stats) [core](#folder-stats-core)

## reporters

A **concern** on the **operations** layer holding **6** files, **625** lines of code, **66** definitions and **183** call edges.

### Stats

Files 6

Lines of code 625

Blank lines 42

Bytes 26344

Definitions 66

Exported 7

Callable 41

Call edges 183

relay flow 36

isolated flow 25

leaf flow 3

entry flow 2

Findings no anomalies

the folder's walk 2029 steps

### Files

[dependency.reporter.ts](#file-stats-core-reporters-dependency-reporter-ts)

- Subject: dependency
- Concern: reporter
- Layer: operations
- 54 lines of code
- 3 definitions
- 14 call edges

[metric.reporter.ts](#file-stats-core-reporters-metric-reporter-ts)

- Subject: metric
- Concern: reporter
- Layer: operations
- 149 lines of code
- 18 definitions
- 47 call edges

[report.reporter.ts](#file-stats-core-reporters-report-reporter-ts)

- Subject: report
- Concern: reporter
- Layer: operations
- 168 lines of code
- 15 definitions
- 47 call edges

[site.reporter.ts](#file-stats-core-reporters-site-reporter-ts)

- Subject: site
- Concern: reporter
- Layer: operations
- 31 lines of code
- 1 definitions
- 10 call edges

[taxonomy.reporter.ts](#file-stats-core-reporters-taxonomy-reporter-ts)

- Subject: taxonomy
- Concern: reporter
- Layer: operations
- 110 lines of code
- 16 definitions
- 35 call edges

[validation.reporter.ts](#file-stats-core-reporters-validation-reporter-ts)

- Subject: validation
- Concern: reporter
- Layer: operations
- 113 lines of code
- 13 definitions
- 30 call edges

[root](#folder-stats) [core](#folder-stats-core) [reporters](#folder-stats-core-reporters)

## dependency.reporter.ts

- Subject: dependency
- Concern: reporter
- Layer: operations

### Stats

Files 1

Lines of code 54

Blank lines 3

Bytes 2037

Definitions 3

Exported 1

Callable 3

Call edges 14

relay flow 3

Findings no anomalies

callGraphLines:11
**relay** · `in 1` · `out 6`
calls: [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [pct](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [flowRows](42-Anatomy.GovLab-Stats#file-stats-core-reporters-dependency-reporter-ts)
called by: [interactionSection](42-Anatomy.GovLab-Stats#file-stats-core-reporters-dependency-reporter-ts)

interactionSection:34
**relay** · `in 1` · `out 6`
calls: [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [callGraphLines](42-Anatomy.GovLab-Stats#file-stats-core-reporters-dependency-reporter-ts)
called by: [renderReport](42-Anatomy.GovLab-Stats#file-stats-core-reporters-report-reporter-ts)

flowRows:5
**relay** · `in 1` · `out 2`
calls: [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [pct](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts)
called by: [callGraphLines](42-Anatomy.GovLab-Stats#file-stats-core-reporters-dependency-reporter-ts)

the file's walk 133 steps

### Syntax kinds

identifier 59

string_fragment 41

member_expression 23

property_identifier 23

string 21

call_expression 18

arguments 18

template_substitution 16

### Once only

program 1

array_pattern 1

if_statement 1

parenthesized_expression 1

export_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.e3b107f4a73ca74ede7662c58feb2f7c6baf2b19303acd6a49c3bf98397c9418.generated.txt)

[root](#folder-stats) [core](#folder-stats-core) [reporters](#folder-stats-core-reporters)

## metric.reporter.ts

- Subject: metric
- Concern: reporter
- Layer: operations

### Stats

Files 1

Lines of code 149

Blank lines 11

Bytes 6468

Definitions 18

Exported 1

Callable 10

Call edges 47

relay flow 9

isolated flow 8

leaf flow 1

Findings no anomalies

mapRows:15
**relay** · `in 5` · `out 2`
calls: [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [sortedCounts](42-Anatomy.GovLab-Stats#file-stats-core-reporters-metric-reporter-ts)
called by: [docArchLines](42-Anatomy.GovLab-Stats#file-stats-core-reporters-metric-reporter-ts), [docArchLines](42-Anatomy.GovLab-Stats#file-stats-core-reporters-metric-reporter-ts), [structuralLines](42-Anatomy.GovLab-Stats#file-stats-core-reporters-metric-reporter-ts), [workspaceLines](42-Anatomy.GovLab-Stats#file-stats-core-reporters-metric-reporter-ts), [workspaceLines](42-Anatomy.GovLab-Stats#file-stats-core-reporters-metric-reporter-ts)

ratioLines:33
**relay** · `in 1` · `out 19`
calls: [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [pct](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [pct](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [pct](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [pct](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [pct](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [pct](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts)
called by: [abstractionSection](42-Anatomy.GovLab-Stats#file-stats-core-reporters-metric-reporter-ts)

abstractionSection:150
**relay** · `in 1` · `out 7`
calls: [docArchLines](42-Anatomy.GovLab-Stats#file-stats-core-reporters-metric-reporter-ts), [fileTypeLines](42-Anatomy.GovLab-Stats#file-stats-core-reporters-metric-reporter-ts), [memorySection](42-Anatomy.GovLab-Stats#file-stats-core-reporters-metric-reporter-ts), [qualityCatalogLines](42-Anatomy.GovLab-Stats#file-stats-core-reporters-metric-reporter-ts), [ratioLines](42-Anatomy.GovLab-Stats#file-stats-core-reporters-metric-reporter-ts), [structuralLines](42-Anatomy.GovLab-Stats#file-stats-core-reporters-metric-reporter-ts), [workspaceLines](42-Anatomy.GovLab-Stats#file-stats-core-reporters-metric-reporter-ts)
called by: [renderReport](42-Anatomy.GovLab-Stats#file-stats-core-reporters-report-reporter-ts)

qualityCatalogLines:132
**relay** · `in 1` · `out 6`
calls: [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [pct](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts)
called by: [abstractionSection](42-Anatomy.GovLab-Stats#file-stats-core-reporters-metric-reporter-ts)

fileTypeLines:19
**relay** · `in 1` · `out 4`
calls: [humanBytes](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts)
called by: [abstractionSection](42-Anatomy.GovLab-Stats#file-stats-core-reporters-metric-reporter-ts)

memorySection:59
**relay** · `in 1` · `out 3`
calls: [humanBytes](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts)
called by: [abstractionSection](42-Anatomy.GovLab-Stats#file-stats-core-reporters-metric-reporter-ts)

docArchLines:80
**relay** · `in 1` · `out 2`
calls: [mapRows](42-Anatomy.GovLab-Stats#file-stats-core-reporters-metric-reporter-ts), [mapRows](42-Anatomy.GovLab-Stats#file-stats-core-reporters-metric-reporter-ts)
called by: [abstractionSection](42-Anatomy.GovLab-Stats#file-stats-core-reporters-metric-reporter-ts)

workspaceLines:95
**relay** · `in 1` · `out 2`
calls: [mapRows](42-Anatomy.GovLab-Stats#file-stats-core-reporters-metric-reporter-ts), [mapRows](42-Anatomy.GovLab-Stats#file-stats-core-reporters-metric-reporter-ts)
called by: [abstractionSection](42-Anatomy.GovLab-Stats#file-stats-core-reporters-metric-reporter-ts)

structuralLines:110
**relay** · `in 1` · `out 2`
calls: [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [mapRows](42-Anatomy.GovLab-Stats#file-stats-core-reporters-metric-reporter-ts)
called by: [abstractionSection](42-Anatomy.GovLab-Stats#file-stats-core-reporters-metric-reporter-ts)

sortedCounts:11
**leaf** · `in 1` · `out 0`
calls: none
called by: [mapRows](42-Anatomy.GovLab-Stats#file-stats-core-reporters-metric-reporter-ts)

COUNT_TABLE_DIVIDER:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ workspace, memory, taxonomy }:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sourceTotal:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sourceFiles:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

taxonomyRows:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

types:63
**isolated** · `in 0` · `out 0`
calls: none
called by: none

head:111
**isolated** · `in 0` · `out 0`
calls: none
called by: none

base:112
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 521 steps

### Syntax kinds

identifier 232

string_fragment 110

member_expression 97

property_identifier 97

call_expression 70

arguments 70

template_substitution 56

string 51

### Once only

program 1

tuple_type 1

function_type 1

object_pattern 1

optional_chain 1

export_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.f905f066cb1b99fe5d4c5863881e45f9bfe58c239ce3292079f96bcce505e146.generated.txt)

[root](#folder-stats) [core](#folder-stats-core) [reporters](#folder-stats-core-reporters)

## report.reporter.ts

- Subject: report
- Concern: reporter
- Layer: operations

### Stats

Files 1

Lines of code 168

Blank lines 8

Bytes 7193

Definitions 15

Exported 2

Callable 8

Call edges 47

isolated flow 7

relay flow 6

entry flow 1

leaf flow 1

Findings no anomalies

existenceSection:63
**relay** · `in 1` · `out 18`
calls: [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [authoredRows](42-Anatomy.GovLab-Stats#file-stats-core-reporters-report-reporter-ts), [excludedRows](42-Anatomy.GovLab-Stats#file-stats-core-reporters-report-reporter-ts), [unclassifiedRows](42-Anatomy.GovLab-Stats#file-stats-core-reporters-report-reporter-ts)
called by: [renderReport](42-Anatomy.GovLab-Stats#file-stats-core-reporters-report-reporter-ts)

arrangementSection:107
**relay** · `in 1` · `out 10`
calls: [humanBytes](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [appSection](42-Anatomy.GovLab-Stats#file-stats-core-reporters-site-reporter-ts)
called by: [renderReport](42-Anatomy.GovLab-Stats#file-stats-core-reporters-report-reporter-ts)

authoredRows:35
**relay** · `in 1` · `out 4`
calls: [humanBytes](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts)
called by: [existenceSection](42-Anatomy.GovLab-Stats#file-stats-core-reporters-report-reporter-ts)

dynamicsSection:142
**relay** · `in 1` · `out 3`
calls: [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts)
called by: [renderReport](42-Anatomy.GovLab-Stats#file-stats-core-reporters-report-reporter-ts)

excludedRows:42
**relay** · `in 1` · `out 2`
calls: [humanBytes](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts)
called by: [existenceSection](42-Anatomy.GovLab-Stats#file-stats-core-reporters-report-reporter-ts)

unclassifiedRows:50
**relay** · `in 1` · `out 2`
calls: [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts)
called by: [existenceSection](42-Anatomy.GovLab-Stats#file-stats-core-reporters-report-reporter-ts)

headerSection:15
**leaf** · `in 1` · `out 0`
calls: none
called by: [renderReport](42-Anatomy.GovLab-Stats#file-stats-core-reporters-report-reporter-ts)

renderReport:162
**entry** · `in 0` · `out 8`
calls: [interactionSection](42-Anatomy.GovLab-Stats#file-stats-core-reporters-dependency-reporter-ts), [abstractionSection](42-Anatomy.GovLab-Stats#file-stats-core-reporters-metric-reporter-ts), [arrangementSection](42-Anatomy.GovLab-Stats#file-stats-core-reporters-report-reporter-ts), [dynamicsSection](42-Anatomy.GovLab-Stats#file-stats-core-reporters-report-reporter-ts), [existenceSection](42-Anatomy.GovLab-Stats#file-stats-core-reporters-report-reporter-ts), [headerSection](42-Anatomy.GovLab-Stats#file-stats-core-reporters-report-reporter-ts), [taxonomySection](42-Anatomy.GovLab-Stats#file-stats-core-reporters-taxonomy-reporter-ts), [verificationSubsections](42-Anatomy.GovLab-Stats#file-stats-core-reporters-validation-reporter-ts)
called by: none

gate:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

taxonomy:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

bucket:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lines:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rows:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ state, workspace, docs, git, memory, graph }:64
**isolated** · `in 0` · `out 0`
calls: none
called by: none

derived:163
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 499 steps

### Syntax kinds

identifier 214

string_fragment 156

member_expression 104

property_identifier 104

string 92

call_expression 64

arguments 64

template_substitution 58

### Once only

program 1

object_pattern 1

optional_chain 1

union_type 1

literal_type 1

export_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.ccef7cf9e979d90a6b3cd736a48df431c709db365ad8521490453b7b7857689b.generated.txt)

[root](#folder-stats) [core](#folder-stats-core) [reporters](#folder-stats-core-reporters)

## site.reporter.ts

- Subject: site
- Concern: reporter
- Layer: operations

### Stats

Files 1

Lines of code 31

Blank lines 1

Bytes 1208

Definitions 1

Exported 1

Callable 1

Call edges 10

relay flow 1

Findings no anomalies

appSection:4
**relay** · `in 1` · `out 10`
calls: [humanBytes](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts)
called by: [arrangementSection](42-Anatomy.GovLab-Stats#file-stats-core-reporters-report-reporter-ts)

the file's walk 88 steps

### Syntax kinds

identifier 36

string_fragment 32

member_expression 21

property_identifier 21

string 15

call_expression 13

arguments 13

template_substitution 13

### Once only

program 1

export_statement 1

lexical_declaration 1

variable_declarator 1

function_expression 1

type_identifier 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.0cb0037d7c9816e66ce7d4fe77d40dd81d40d388e6c9c0ef613629b1df344ef4.generated.txt)

[root](#folder-stats) [core](#folder-stats-core) [reporters](#folder-stats-core-reporters)

## taxonomy.reporter.ts

- Subject: taxonomy
- Concern: reporter
- Layer: operations

### Stats

Files 1

Lines of code 110

Blank lines 11

Bytes 4506

Definitions 16

Exported 1

Callable 11

Call edges 35

relay flow 10

isolated flow 5

leaf flow 1

Findings no anomalies

short:5
**leaf** · `in 3` · `out 0`
calls: none
called by: [conformanceRows](42-Anatomy.GovLab-Stats#file-stats-core-reporters-taxonomy-reporter-ts), [containerRows](42-Anatomy.GovLab-Stats#file-stats-core-reporters-taxonomy-reporter-ts), [depthRows](42-Anatomy.GovLab-Stats#file-stats-core-reporters-taxonomy-reporter-ts)

conformanceRows:10
**relay** · `in 1` · `out 7`
calls: [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [pct](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [short](42-Anatomy.GovLab-Stats#file-stats-core-reporters-taxonomy-reporter-ts)
called by: [conformanceTable](42-Anatomy.GovLab-Stats#file-stats-core-reporters-taxonomy-reporter-ts)

conformanceTable:36
**relay** · `in 1` · `out 7`
calls: [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [pct](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [conformanceRows](42-Anatomy.GovLab-Stats#file-stats-core-reporters-taxonomy-reporter-ts)
called by: [taxonomySection](42-Anatomy.GovLab-Stats#file-stats-core-reporters-taxonomy-reporter-ts)

taxonomySection:112
**relay** · `in 1` · `out 6`
calls: [conformanceTable](42-Anatomy.GovLab-Stats#file-stats-core-reporters-taxonomy-reporter-ts), [containerTable](42-Anatomy.GovLab-Stats#file-stats-core-reporters-taxonomy-reporter-ts), [coverageTable](42-Anatomy.GovLab-Stats#file-stats-core-reporters-taxonomy-reporter-ts), [depthTable](42-Anatomy.GovLab-Stats#file-stats-core-reporters-taxonomy-reporter-ts), [layerTable](42-Anatomy.GovLab-Stats#file-stats-core-reporters-taxonomy-reporter-ts), [vocabularyTable](42-Anatomy.GovLab-Stats#file-stats-core-reporters-taxonomy-reporter-ts)
called by: [renderReport](42-Anatomy.GovLab-Stats#file-stats-core-reporters-report-reporter-ts)

coverageTable:84
**relay** · `in 1` · `out 5`
calls: [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [pct](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [pct](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts)
called by: [taxonomySection](42-Anatomy.GovLab-Stats#file-stats-core-reporters-taxonomy-reporter-ts)

vocabularyTable:49
**relay** · `in 1` · `out 3`
calls: [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts)
called by: [taxonomySection](42-Anatomy.GovLab-Stats#file-stats-core-reporters-taxonomy-reporter-ts)

depthRows:17
**relay** · `in 1` · `out 2`
calls: [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [short](42-Anatomy.GovLab-Stats#file-stats-core-reporters-taxonomy-reporter-ts)
called by: [depthTable](42-Anatomy.GovLab-Stats#file-stats-core-reporters-taxonomy-reporter-ts)

containerRows:27
**relay** · `in 1` · `out 2`
calls: [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [short](42-Anatomy.GovLab-Stats#file-stats-core-reporters-taxonomy-reporter-ts)
called by: [containerTable](42-Anatomy.GovLab-Stats#file-stats-core-reporters-taxonomy-reporter-ts)

layerTable:62
**relay** · `in 1` · `out 1`
calls: [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts)
called by: [taxonomySection](42-Anatomy.GovLab-Stats#file-stats-core-reporters-taxonomy-reporter-ts)

depthTable:73
**relay** · `in 1` · `out 1`
calls: [depthRows](42-Anatomy.GovLab-Stats#file-stats-core-reporters-taxonomy-reporter-ts)
called by: [taxonomySection](42-Anatomy.GovLab-Stats#file-stats-core-reporters-taxonomy-reporter-ts)

containerTable:101
**relay** · `in 1` · `out 1`
calls: [containerRows](42-Anatomy.GovLab-Stats#file-stats-core-reporters-taxonomy-reporter-ts)
called by: [taxonomySection](42-Anatomy.GovLab-Stats#file-stats-core-reporters-taxonomy-reporter-ts)

parts:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

cells:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

beyond:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ totals }:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

total:85
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 390 steps

### Syntax kinds

identifier 161

string_fragment 73

member_expression 68

property_identifier 68

call_expression 55

arguments 55

string 40

template_substitution 35

### Once only

program 1

ternary_expression 1

unary_expression 1

object_pattern 1

shorthand_property_identifier_pattern 1

export_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.54d824c989d6a726c12076dec7a41d91bee70437f2c9d30dac021ea3b219351c.generated.txt)

[root](#folder-stats) [core](#folder-stats-core) [reporters](#folder-stats-core-reporters)

## validation.reporter.ts

- Subject: validation
- Concern: reporter
- Layer: operations

### Stats

Files 1

Lines of code 113

Blank lines 8

Bytes 4932

Definitions 13

Exported 1

Callable 8

Call edges 30

relay flow 7

isolated flow 5

entry flow 1

Findings no anomalies

cell:41
**relay** · `in 2` · `out 1`
calls: [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts)
called by: [fullGateRows](42-Anatomy.GovLab-Stats#file-stats-core-reporters-validation-reporter-ts), [fullGateRows](42-Anatomy.GovLab-Stats#file-stats-core-reporters-validation-reporter-ts)

enforcementLines:58
**relay** · `in 1` · `out 9`
calls: [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [fullGateRows](42-Anatomy.GovLab-Stats#file-stats-core-reporters-validation-reporter-ts)
called by: [verificationSubsections](42-Anatomy.GovLab-Stats#file-stats-core-reporters-validation-reporter-ts)

typecheckLines:95
**relay** · `in 1` · `out 7`
calls: [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts)
called by: [verificationSubsections](42-Anatomy.GovLab-Stats#file-stats-core-reporters-validation-reporter-ts)

gateLines:22
**relay** · `in 1` · `out 4`
calls: [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [stageRows](42-Anatomy.GovLab-Stats#file-stats-core-reporters-validation-reporter-ts)
called by: [verificationSubsections](42-Anatomy.GovLab-Stats#file-stats-core-reporters-validation-reporter-ts)

stageRows:6
**relay** · `in 1` · `out 3`
calls: [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts), [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts)
called by: [gateLines](42-Anatomy.GovLab-Stats#file-stats-core-reporters-validation-reporter-ts)

verificationSubsections:115
**relay** · `in 1` · `out 3`
calls: [enforcementLines](42-Anatomy.GovLab-Stats#file-stats-core-reporters-validation-reporter-ts), [gateLines](42-Anatomy.GovLab-Stats#file-stats-core-reporters-validation-reporter-ts), [typecheckLines](42-Anatomy.GovLab-Stats#file-stats-core-reporters-validation-reporter-ts)
called by: [renderReport](42-Anatomy.GovLab-Stats#file-stats-core-reporters-report-reporter-ts)

fullGateRows:45
**relay** · `in 1` · `out 2`
calls: [cell](42-Anatomy.GovLab-Stats#file-stats-core-reporters-validation-reporter-ts), [cell](42-Anatomy.GovLab-Stats#file-stats-core-reporters-validation-reporter-ts)
called by: [enforcementLines](42-Anatomy.GovLab-Stats#file-stats-core-reporters-validation-reporter-ts)

failingRows:12
**entry** · `in 0` · `out 1`
calls: [num](42-Anatomy.GovLab-Stats#file-stats-core-formatters-metric-formatter-ts)
called by: none

failing:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sorted:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

metrics:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

registered:70
**isolated** · `in 0` · `out 0`
calls: none
called by: none

on:96
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 398 steps

### Syntax kinds

identifier 156

property_identifier 93

string_fragment 92

member_expression 92

call_expression 46

arguments 46

string 45

template_substitution 36

### Once only

program 1

object 1

pair 1

shorthand_property_identifier 1

union_type 1

literal_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.6037550c2c6d779d116424bd7c326584aac007100bd2555e785f914fe189390b.generated.txt)

[root](#folder-stats) [core](#folder-stats-core)

## resolvers

A **concern** on the **infrastructure** layer holding **2** files, **51** lines of code, **15** definitions and **5** call edges.

### Stats

Files 2

Lines of code 51

Blank lines 7

Bytes 2716

Definitions 15

Exported 10

Callable 7

Call edges 5

isolated flow 9

entry flow 3

leaf flow 3

Findings no anomalies

the folder's walk 305 steps

### Files

[folder.resolver.ts](#file-stats-core-resolvers-folder-resolver-ts)

- Subject: folder
- Concern: resolver
- Layer: infrastructure
- 8 lines of code
- 3 definitions
- 0 call edges

[package.resolver.ts](#file-stats-core-resolvers-package-resolver-ts)

- Subject: package
- Concern: resolver
- Layer: infrastructure
- 43 lines of code
- 12 definitions
- 5 call edges

[root](#folder-stats) [core](#folder-stats-core) [resolvers](#folder-stats-core-resolvers)

## folder.resolver.ts

- Subject: folder
- Concern: resolver
- Layer: infrastructure

### Stats

Files 1

Lines of code 8

Blank lines 1

Bytes 495

Definitions 3

Exported 3

Callable 1

Call edges 0

isolated flow 3

Findings no anomalies

otherGateClaims:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

docs:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

boundary:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 40 steps

### Syntax kinds

identifier 19

string 7

string_fragment 7

call_expression 6

arguments 6

import_specifier 5

import_statement 3

import_clause 3

### Once only

program 1

export_statement 1

function_expression 1

formal_parameters 1

required_parameter 1

generic_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.fd6376c1145b593e5a817765456c96868eb08dd25a6853f66179b85dbae13db0.generated.txt)

[root](#folder-stats) [core](#folder-stats-core) [resolvers](#folder-stats-core-resolvers)

## package.resolver.ts

- Subject: package
- Concern: resolver
- Layer: infrastructure

### Stats

Files 1

Lines of code 43

Blank lines 6

Bytes 2221

Definitions 12

Exported 7

Callable 6

Call edges 5

isolated flow 6

entry flow 3

leaf flow 3

Findings no anomalies

ownerOf:46
**leaf** · `in 2` · `out 0`
calls: none
called by: [areaOf](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-source-analyzer-ts), [collectUngoverned](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-taxonomy-analyzer-ts)

matchesSegment:8
**leaf** · `in 1` · `out 0`
calls: none
called by: [expand](42-Anatomy.GovLab-Stats#file-stats-core-resolvers-package-resolver-ts)

workspaceMembers:33
**leaf** · `in 1` · `out 0`
calls: none
called by: [memberIndex](42-Anatomy.GovLab-Stats#file-stats-core-resolvers-package-resolver-ts)

expand:16
**entry** · `in 0` · `out 2`
calls: [readdirSafe](42-Anatomy.GovLab-Stats#file-stats-core-loaders-folder-loader-ts), [matchesSegment](42-Anatomy.GovLab-Stats#file-stats-core-resolvers-package-resolver-ts)
called by: none

memberIndex:40
**entry** · `in 0` · `out 2`
calls: [workspaceMembers](42-Anatomy.GovLab-Stats#file-stats-core-resolvers-package-resolver-ts), [posixOf](42-Anatomy.GovLab-Stats#file-stats-core-selectors-source-selector-ts)
called by: none

holdsManifest:29
**entry** · `in 0` · `out 1`
calls: [readdirSafe](42-Anatomy.GovLab-Stats#file-stats-core-loaders-folder-loader-ts)
called by: none

[head = "", tail = ""]: 12

**isolated** · `in 0` · `out 0`
calls: none
called by: none

rest]:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

manifest:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

patterns:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

candidates:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

norm:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 265 steps

### Syntax kinds

identifier 119

arguments 36

call_expression 35

member_expression 31

property_identifier 31

required_parameter 19

type_annotation 15

predefined_type 15

### Once only

program 1

rest_pattern 1

undefined 1

spread_element 1

new_expression 1

union_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.7cd04dbc795fb297faff947bbdda22f190cae360faf85bcf37ed0eedc239cf01.generated.txt)

[root](#folder-stats) [core](#folder-stats-core)

## selectors

A **concern** on the **application** layer holding **4** files, **61** lines of code, **20** definitions and **1** call edge.

### Stats

Files 4

Lines of code 61

Blank lines 9

Bytes 2727

Definitions 20

Exported 20

Callable 10

Call edges 1

isolated flow 11

leaf flow 8

relay flow 1

Findings no anomalies

the folder's walk 296 steps

### Files

[document.selector.ts](#file-stats-core-selectors-document-selector-ts)

- Subject: document
- Concern: selector
- Layer: application
- 17 lines of code
- 5 definitions
- 0 call edges

[field.selector.ts](#file-stats-core-selectors-field-selector-ts)

- Subject: field
- Concern: selector
- Layer: application
- 19 lines of code
- 6 definitions
- 1 call edges

[metric.selector.ts](#file-stats-core-selectors-metric-selector-ts)

- Subject: metric
- Concern: selector
- Layer: application
- 15 lines of code
- 5 definitions
- 0 call edges

[source.selector.ts](#file-stats-core-selectors-source-selector-ts)

- Subject: source
- Concern: selector
- Layer: application
- 10 lines of code
- 4 definitions
- 0 call edges

[root](#folder-stats) [core](#folder-stats-core) [selectors](#folder-stats-core-selectors)

## document.selector.ts

- Subject: document
- Concern: selector
- Layer: application

### Stats

Files 1

Lines of code 17

Blank lines 1

Bytes 732

Definitions 5

Exported 5

Callable 1

Call edges 0

isolated flow 4

leaf flow 1

Findings no anomalies

frontmatterValue:4
**leaf** · `in 2` · `out 0`
calls: none
called by: [readMemoryFile](42-Anatomy.GovLab-Stats#file-stats-core-loaders-agent-loader-ts), [walkDocs](42-Anatomy.GovLab-Stats#file-stats-core-loaders-document-loader-ts)

end:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

block:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

needle:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

trimmed:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 69 steps

### Syntax kinds

identifier 29

member_expression 10

property_identifier 10

call_expression 8

arguments 8

lexical_declaration 5

variable_declarator 5

statement_block 4

### Once only

program 1

export_statement 1

function_expression 1

formal_parameters 1

union_type 1

literal_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.b405ad95b14500308be6246e5c9259061a6fe56f9e2ab539b3633a398d92b35c.generated.txt)

[root](#folder-stats) [core](#folder-stats-core) [selectors](#folder-stats-core-selectors)

## field.selector.ts

- Subject: field
- Concern: selector
- Layer: application

### Stats

Files 1

Lines of code 19

Blank lines 5

Bytes 913

Definitions 6

Exported 6

Callable 5

Call edges 1

leaf flow 4

isolated flow 1

relay flow 1

Findings no anomalies

stringField:7
**leaf** · `in 13` · `out 0`
calls: none
called by: [tallyBy](42-Anatomy.GovLab-Stats#file-stats-core-loaders-catalog-loader-ts), [readModuleAnalysis](42-Anatomy.GovLab-Stats#file-stats-core-loaders-code-loader-ts), [readModuleAnalysis](42-Anatomy.GovLab-Stats#file-stats-core-loaders-code-loader-ts), [collectTypescript](42-Anatomy.GovLab-Stats#file-stats-core-loaders-config-loader-ts), [memberConfigOf](42-Anatomy.GovLab-Stats#file-stats-core-loaders-config-loader-ts), [moduleAt](42-Anatomy.GovLab-Stats#file-stats-core-loaders-manifest-loader-ts), [readRegistry](42-Anatomy.GovLab-Stats#file-stats-core-loaders-registry-loader-ts), [readRegistry](42-Anatomy.GovLab-Stats#file-stats-core-loaders-registry-loader-ts), [withDisposition](42-Anatomy.GovLab-Stats#file-stats-core-loaders-registry-loader-ts), [collectVerifyReport](42-Anatomy.GovLab-Stats#file-stats-core-loaders-report-loader-ts), [collectVerifyReport](42-Anatomy.GovLab-Stats#file-stats-core-loaders-report-loader-ts), [toStage](42-Anatomy.GovLab-Stats#file-stats-core-loaders-report-loader-ts), [toStep](42-Anatomy.GovLab-Stats#file-stats-core-loaders-report-loader-ts)

numberField:12
**leaf** · `in 13` · `out 0`
calls: none
called by: [readModuleAnalysis](42-Anatomy.GovLab-Stats#file-stats-core-loaders-code-loader-ts), [readModuleAnalysis](42-Anatomy.GovLab-Stats#file-stats-core-loaders-code-loader-ts), [readModuleAnalysis](42-Anatomy.GovLab-Stats#file-stats-core-loaders-code-loader-ts), [collectFindings](42-Anatomy.GovLab-Stats#file-stats-core-loaders-pattern-loader-ts), [collectFindings](42-Anatomy.GovLab-Stats#file-stats-core-loaders-pattern-loader-ts), [countMap](42-Anatomy.GovLab-Stats#file-stats-core-loaders-pattern-loader-ts), [collectVerifyReport](42-Anatomy.GovLab-Stats#file-stats-core-loaders-report-loader-ts), [collectVerifyReport](42-Anatomy.GovLab-Stats#file-stats-core-loaders-report-loader-ts), [collectVerifyReport](42-Anatomy.GovLab-Stats#file-stats-core-loaders-report-loader-ts), [collectVerifyReport](42-Anatomy.GovLab-Stats#file-stats-core-loaders-report-loader-ts), [toStage](42-Anatomy.GovLab-Stats#file-stats-core-loaders-report-loader-ts), [toStage](42-Anatomy.GovLab-Stats#file-stats-core-loaders-report-loader-ts), [toStage](42-Anatomy.GovLab-Stats#file-stats-core-loaders-report-loader-ts)

field:3
**relay** · `in 8` · `out 1`
calls: [isRecord](42-Anatomy.GovLab-Stats#file-stats-core-predicates-record-predicate-ts)
called by: [activeRulesOf](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-rule-analyzer-ts), [collectTypescript](42-Anatomy.GovLab-Stats#file-stats-core-loaders-config-loader-ts), [moduleAt](42-Anatomy.GovLab-Stats#file-stats-core-loaders-manifest-loader-ts), [moduleAt](42-Anatomy.GovLab-Stats#file-stats-core-loaders-manifest-loader-ts), [collectFindings](42-Anatomy.GovLab-Stats#file-stats-core-loaders-pattern-loader-ts), [collectFindings](42-Anatomy.GovLab-Stats#file-stats-core-loaders-pattern-loader-ts), [collectVerifyReport](42-Anatomy.GovLab-Stats#file-stats-core-loaders-report-loader-ts), [toStep](42-Anatomy.GovLab-Stats#file-stats-core-loaders-report-loader-ts)

arrayField:17
**leaf** · `in 8` · `out 0`
calls: none
called by: [activeRulesOf](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-rule-analyzer-ts), [collectQuality](42-Anatomy.GovLab-Stats#file-stats-core-loaders-catalog-loader-ts), [collectQuality](42-Anatomy.GovLab-Stats#file-stats-core-loaders-catalog-loader-ts), [readModuleAnalysis](42-Anatomy.GovLab-Stats#file-stats-core-loaders-code-loader-ts), [moduleAt](42-Anatomy.GovLab-Stats#file-stats-core-loaders-manifest-loader-ts), [moduleAt](42-Anatomy.GovLab-Stats#file-stats-core-loaders-manifest-loader-ts), [collectVerifyReport](42-Anatomy.GovLab-Stats#file-stats-core-loaders-report-loader-ts), [toStage](42-Anatomy.GovLab-Stats#file-stats-core-loaders-report-loader-ts)

stringsIn:22
**leaf** · `in 1` · `out 0`
calls: none
called by: [activeRulesOf](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-rule-analyzer-ts)

raw:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 105 steps

### Syntax kinds

identifier 51

predefined_type 16

type_annotation 15

required_parameter 11

lexical_declaration 8

variable_declarator 8

call_expression 7

arguments 7

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

subscript_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.8c6840f55cff7c670c8eb4ade7121ce497a6897c3bfe48dc94433d0bdbc1677e.generated.txt)

[root](#folder-stats) [core](#folder-stats-core) [selectors](#folder-stats-core-selectors)

## metric.selector.ts

- Subject: metric
- Concern: selector
- Layer: application

### Stats

Files 1

Lines of code 15

Blank lines 1

Bytes 625

Definitions 5

Exported 5

Callable 2

Call edges 0

isolated flow 4

leaf flow 1

Findings no anomalies

percentile:1
**leaf** · `in 2` · `out 0`
calls: none
called by: [deriveMetrics](42-Anatomy.GovLab-Stats#file-stats-core-converters-metric-converter-ts), [deriveMetrics](42-Anatomy.GovLab-Stats#file-stats-core-converters-metric-converter-ts)

index:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tally:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

counts:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

key:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 74 steps

### Syntax kinds

identifier 30

predefined_type 8

member_expression 8

property_identifier 8

type_annotation 7

arguments 7

binary_expression 6

number 6

### Once only

program 1

if_statement 1

type_parameters 1

type_parameter 1

function_type 1

generic_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.2434dfe457f1961a3b134403127f50f378302c8994b19a0be88d0a6cdf08fd1b.generated.txt)

[root](#folder-stats) [core](#folder-stats-core) [selectors](#folder-stats-core-selectors)

## source.selector.ts

- Subject: source
- Concern: selector
- Layer: application

### Stats

Files 1

Lines of code 10

Blank lines 2

Bytes 457

Definitions 4

Exported 4

Callable 2

Call edges 0

isolated flow 2

leaf flow 2

Findings no anomalies

posixOf:10
**leaf** · `in 5` · `out 0`
calls: none
called by: [buildNodes](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-dependency-analyzer-ts), [pagesUnder](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-site-analyzer-ts), [assessedUnder](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-taxonomy-analyzer-ts), [moduleAt](42-Anatomy.GovLab-Stats#file-stats-core-loaders-manifest-loader-ts), [memberIndex](42-Anatomy.GovLab-Stats#file-stats-core-resolvers-package-resolver-ts)

extensionOf:4
**leaf** · `in 1` · `out 0`
calls: none
called by: [tallyOne](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-site-analyzer-ts)

lower:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

dot:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 48 steps

### Syntax kinds

identifier 20

member_expression 6

property_identifier 6

call_expression 5

arguments 5

lexical_declaration 4

variable_declarator 4

type_annotation 4

### Once only

program 1

named_imports 1

ternary_expression 1

binary_expression 1

number 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.ba84540067225f79500550b3c022296b4ab0e7cfce08b6e53dd2d392b31760b4.generated.txt)

[root](#folder-stats)

## runtime

A **container** holding **1** file, **71** lines of code, **10** definitions and **0** call edges.

### Stats

Files 1

Lines of code 71

Blank lines 3

Bytes 3412

Definitions 10

Exported 0

Callable 0

Call edges 0

isolated flow 9

leaf flow 1

Findings no anomalies

the folder's walk 286 steps

### Folders

[entrypoints](#folder-stats-runtime-entrypoints)

A **concern** on the **runtime** layer holding **1** file, **71** lines of code, **10** definitions and **0** call edges.

[root](#folder-stats) [runtime](#folder-stats-runtime)

## entrypoints

A **concern** on the **runtime** layer holding **1** file, **71** lines of code, **10** definitions and **0** call edges.

### Stats

Files 1

Lines of code 71

Blank lines 3

Bytes 3412

Definitions 10

Exported 0

Callable 0

Call edges 0

isolated flow 9

leaf flow 1

Findings no anomalies

### Files

[metric.entrypoint.ts](#file-stats-runtime-entrypoints-metric-entrypoint-ts)

- Subject: metric
- Concern: entrypoint
- Layer: runtime
- 71 lines of code
- 10 definitions
- 0 call edges

[root](#folder-stats) [runtime](#folder-stats-runtime) [entrypoints](#folder-stats-runtime-entrypoints)

## metric.entrypoint.ts

- Subject: metric
- Concern: entrypoint
- Layer: runtime

### Stats

Files 1

Lines of code 71

Blank lines 3

Bytes 3412

Definitions 10

Exported 0

Callable 0

Call edges 0

isolated flow 9

leaf flow 1

Findings no anomalies

ignore:35
**leaf** · `in 3` · `out 0`
calls: none
called by: [descendantDirs](42-Anatomy.GovLab-Stats#file-stats-core-analyzers-site-analyzer-ts), [walkDocs](42-Anatomy.GovLab-Stats#file-stats-core-loaders-document-loader-ts), [walkFiles](42-Anatomy.GovLab-Stats#file-stats-core-loaders-folder-loader-ts)

state:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

workspace:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

taxonomy:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

appRoot:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

appContainers:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

target:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

authored:63
**isolated** · `in 0` · `out 0`
calls: none
called by: none

authoredFiles:64
**isolated** · `in 0` · `out 0`
calls: none
called by: none

authoredBytes:65
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 286 steps

### Syntax kinds

identifier 132

property_identifier 44

call_expression 43

arguments 43

import_specifier 31

string 29

string_fragment 29

member_expression 27

### Once only

program 1

spread_element 1

escape_sequence 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.152e68393a65a55bd9827181f3a02a403c57814a82041e52b8fb85e9826eb4c8.generated.txt)

[root](#folder-stats)

## types

A **container** holding **14** files, **403** lines of code, **58** definitions and **0** call edges.

### Stats

Files 14

Lines of code 403

Blank lines 46

Bytes 9920

Definitions 58

Exported 58

Callable 0

Call edges 0

isolated flow 58

Findings no anomalies

the folder's walk 517 steps

### Files

[agent.types.ts](#file-stats-types-agent-types-ts)

- Subject: agent
- Concern: types
- Layer: infrastructure
- 13 lines of code
- 2 definitions
- 0 call edges

[catalog.types.ts](#file-stats-types-catalog-types-ts)

- Subject: catalog
- Concern: types
- Layer: infrastructure
- 11 lines of code
- 1 definitions
- 0 call edges

[code.types.ts](#file-stats-types-code-types-ts)

- Subject: code
- Concern: types
- Layer: infrastructure
- 17 lines of code
- 2 definitions
- 0 call edges

[config.types.ts](#file-stats-types-config-types-ts)

- Subject: config
- Concern: types
- Layer: infrastructure
- 14 lines of code
- 2 definitions
- 0 call edges

[dependency.types.ts](#file-stats-types-dependency-types-ts)

- Subject: dependency
- Concern: types
- Layer: infrastructure
- 31 lines of code
- 5 definitions
- 0 call edges

[document.types.ts](#file-stats-types-document-types-ts)

- Subject: document
- Concern: types
- Layer: infrastructure
- 9 lines of code
- 2 definitions
- 0 call edges

[manifest.types.ts](#file-stats-types-manifest-types-ts)

- Subject: manifest
- Concern: types
- Layer: infrastructure
- 18 lines of code
- 2 definitions
- 0 call edges

[pattern.types.ts](#file-stats-types-pattern-types-ts)

- Subject: pattern
- Concern: types
- Layer: infrastructure
- 8 lines of code
- 1 definitions
- 0 call edges

[report.types.ts](#file-stats-types-report-types-ts)

- Subject: report
- Concern: types
- Layer: infrastructure
- 70 lines of code
- 6 definitions
- 0 call edges

[rule.types.ts](#file-stats-types-rule-types-ts)

- Subject: rule
- Concern: types
- Layer: infrastructure
- 45 lines of code
- 7 definitions
- 0 call edges

[site.types.ts](#file-stats-types-site-types-ts)

- Subject: site
- Concern: types
- Layer: infrastructure
- 29 lines of code
- 4 definitions
- 0 call edges

[source.types.ts](#file-stats-types-source-types-ts)

- Subject: source
- Concern: types
- Layer: infrastructure
- 66 lines of code
- 12 definitions
- 0 call edges

[taxonomy.types.ts](#file-stats-types-taxonomy-types-ts)

- Subject: taxonomy
- Concern: types
- Layer: infrastructure
- 55 lines of code
- 9 definitions
- 0 call edges

[vcs.types.ts](#file-stats-types-vcs-types-ts)

- Subject: vcs
- Concern: types
- Layer: infrastructure
- 17 lines of code
- 3 definitions
- 0 call edges

[root](#folder-stats) [types](#folder-stats-types)

## agent.types.ts

- Subject: agent
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 13

Blank lines 1

Bytes 265

Definitions 2

Exported 2

Callable 0

Call edges 0

isolated flow 2

Findings no anomalies

MemoryStats:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MemoryFile:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 14 steps

### Syntax kinds

predefined_type 10

property_signature 9

property_identifier 9

type_annotation 9

type_identifier 3

export_statement 2

interface_declaration 2

interface_body 2

### Once only

program 1

generic_type 1

type_arguments 1

union_type 1

literal_type 1

null 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.231a7293380d4da8fe5845dad0cb7bcb61dccd6d0de3405ffb59f9990de295f9.generated.txt)

[root](#folder-stats) [types](#folder-stats-types)

## catalog.types.ts

- Subject: catalog
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 11

Blank lines 0

Bytes 269

Definitions 1

Exported 1

Callable 0

Call edges 0

isolated flow 1

Findings no anomalies

QualityStats:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 13 steps

### Syntax kinds

predefined_type 11

property_signature 9

property_identifier 9

type_annotation 9

type_identifier 3

generic_type 2

type_arguments 2

program 1

### Once only

program 1

export_statement 1

interface_declaration 1

interface_body 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.1ffb4272576f7fb36551f7dc42dab0a9f589e583fc4fee0e8cba288c02ac907a.generated.txt)

[root](#folder-stats) [types](#folder-stats-types)

## code.types.ts

- Subject: code
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 17

Blank lines 1

Bytes 436

Definitions 2

Exported 2

Callable 0

Call edges 0

isolated flow 2

Findings no anomalies

AnalysisStats:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ModuleAnalysis:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 20 steps

### Syntax kinds

property_signature 15

property_identifier 15

type_annotation 15

predefined_type 15

type_identifier 3

export_statement 2

interface_declaration 2

interface_body 2

### Once only

program 1

generic_type 1

type_arguments 1

object_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.08553592bb5047d817adc3bb93fd7b4811c10951a011e06efba24ed59d15c77b.generated.txt)

[root](#folder-stats) [types](#folder-stats-types)

## config.types.ts

- Subject: config
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 14

Blank lines 1

Bytes 317

Definitions 2

Exported 2

Callable 0

Call edges 0

isolated flow 2

Findings no anomalies

MemberConfig:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TypescriptStats:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 15 steps

### Syntax kinds

property_signature 10

property_identifier 10

type_annotation 10

predefined_type 10

type_identifier 3

array_type 3

export_statement 2

interface_declaration 2

### Once only

program 1

tuple_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.739d02010edfdf79a5796e3304ad3a8681a5cffe9820aea848ae6860ead9633e.generated.txt)

[root](#folder-stats) [types](#folder-stats-types)

## dependency.types.ts

- Subject: dependency
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 31

Blank lines 4

Bytes 610

Definitions 5

Exported 5

Callable 0

Call edges 0

isolated flow 5

Findings no anomalies

GraphNode:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GraphRow:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GraphLink:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DependencyGraph:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Fans:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 37 steps

### Syntax kinds

property_signature 21

property_identifier 21

type_annotation 21

predefined_type 20

type_identifier 11

export_statement 5

interface_declaration 5

interface_body 5

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.3bf154ea18fd3e75a9231415e9f18caf3c46c20447fb58da415acef07399151a.generated.txt)

[root](#folder-stats) [types](#folder-stats-types)

## document.types.ts

- Subject: document
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 9

Blank lines 1

Bytes 189

Definitions 2

Exported 2

Callable 0

Call edges 0

isolated flow 2

Findings no anomalies

DocArchStats:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DocInfo:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 11 steps

### Syntax kinds

predefined_type 7

property_signature 5

property_identifier 5

type_annotation 5

type_identifier 4

export_statement 2

interface_declaration 2

interface_body 2

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.e7019cd24987dcfa09153f06090f065aa0d98dbd19aed6e3be3a6593069ab9e6.generated.txt)

[root](#folder-stats) [types](#folder-stats-types)

## manifest.types.ts

- Subject: manifest
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 18

Blank lines 1

Bytes 414

Definitions 2

Exported 2

Callable 0

Call edges 0

isolated flow 2

Findings no anomalies

WorkspaceStats:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ModuleInfo:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 20 steps

### Syntax kinds

predefined_type 16

property_signature 14

property_identifier 14

type_annotation 14

type_identifier 4

export_statement 2

interface_declaration 2

interface_body 2

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.9c6584788e04d5a2ec180ad603468fccc619cd36e6d3291cd92d990252b51a03.generated.txt)

[root](#folder-stats) [types](#folder-stats-types)

## pattern.types.ts

- Subject: pattern
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 8

Blank lines 0

Bytes 231

Definitions 1

Exported 1

Callable 0

Call edges 0

isolated flow 1

Findings no anomalies

FindingsStats:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 12 steps

### Syntax kinds

predefined_type 9

property_signature 8

property_identifier 8

type_annotation 8

type_identifier 3

generic_type 2

type_arguments 2

program 1

### Once only

program 1

export_statement 1

interface_declaration 1

interface_body 1

array_type 1

object_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.756b8568c388e44f301bc561c508fa18f3a5caeddc77f584975b7baa4ed3c04e.generated.txt)

[root](#folder-stats) [types](#folder-stats-types)

## report.types.ts

- Subject: report
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 70

Blank lines 6

Bytes 2110

Definitions 6

Exported 6

Callable 0

Call edges 0

isolated flow 6

Findings no anomalies

VerifyStepStat:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

VerifyStageStat:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

VerifyTotals:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

VerifyReportStats:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ReportInput:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Derived:63
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 107 steps

### Syntax kinds

property_signature 45

property_identifier 45

type_annotation 45

predefined_type 27

type_identifier 26

import_specifier 15

identifier 15

import_statement 13

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.9a114c734a47f02b0f48e81ca7f69c3c16ca91adfed29a704ce371cb7747feca.generated.txt)

[root](#folder-stats) [types](#folder-stats-types)

## rule.types.ts

- Subject: rule
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 45

Blank lines 6

Bytes 1021

Definitions 7

Exported 7

Callable 0

Call edges 0

isolated flow 7

Findings no anomalies

RuleCount:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

OxlintSummary:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ToolEntry:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ToolMetrics:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ActiveRuleStats:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RegistryCounts:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ToolCounts:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 56 steps

### Syntax kinds

property_signature 31

property_identifier 31

type_annotation 31

predefined_type 22

type_identifier 18

export_statement 7

interface_declaration 7

interface_body 7

### Once only

program 1

generic_type 1

type_arguments 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.5a5d1886cf3398208400676ac76901e53678612e44aa0672227e40a176b9959b.generated.txt)

[root](#folder-stats) [types](#folder-stats-types)

## site.types.ts

- Subject: site
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 29

Blank lines 3

Bytes 602

Definitions 4

Exported 4

Callable 0

Call edges 0

isolated flow 4

Findings no anomalies

PageStats:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SubsystemStats:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

AppStats:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Tally:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 31 steps

### Syntax kinds

property_signature 21

property_identifier 21

type_annotation 21

predefined_type 19

type_identifier 6

export_statement 4

interface_declaration 4

interface_body 4

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.26243e6c9eb9c4ddedaf6776f10c8327f0f4b745c3c96941a5e8d821c6731caa.generated.txt)

[root](#folder-stats) [types](#folder-stats-types)

## source.types.ts

- Subject: source
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 66

Blank lines 12

Bytes 1752

Definitions 12

Exported 12

Callable 0

Call edges 0

isolated flow 12

Findings no anomalies

FileRole:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ExcludedKind:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LineCount:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Bucket:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LargestEntry:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

State:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LineScan:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FileClass:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Observation:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ExcludedObservation:65
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Walk:69
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ScanScope:74
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 92 steps

### Syntax kinds

property_signature 44

property_identifier 44

type_annotation 44

type_identifier 34

predefined_type 34

export_statement 12

string 10

string_fragment 10

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

identifier 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.a336e27c1b825b334480213bf8bfe76955ab245ce5ca55f1a96dce6fdf01eff2.generated.txt)

[root](#folder-stats) [types](#folder-stats-types)

## taxonomy.types.ts

- Subject: taxonomy
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 55

Blank lines 8

Bytes 1320

Definitions 9

Exported 9

Callable 0

Call edges 0

isolated flow 9

Findings no anomalies

ContainerKind:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ContainerStat:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TaxonomyRootStats:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

VocabularyStat:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

UngovernedArea:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TaxonomyTotals:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TaxonomyStats:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RootScan:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

AssessedFile:59
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 70 steps

### Syntax kinds

property_signature 40

property_identifier 40

type_annotation 40

predefined_type 34

type_identifier 21

export_statement 9

interface_declaration 8

interface_body 8

### Once only

program 1

type_alias_declaration 1

union_type 1

object_type 1

readonly_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.301cb5aa14436fea6b416296f448594c14b835c157d140039733ae86d6b55ba5.generated.txt)

[root](#folder-stats) [types](#folder-stats-types)

## vcs.types.ts

- Subject: vcs
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 17

Blank lines 2

Bytes 384

Definitions 3

Exported 3

Callable 0

Call edges 0

isolated flow 3

Findings no anomalies

RepoStats:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Contributor:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GitStats:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 19 steps

### Syntax kinds

property_signature 11

property_identifier 11

type_annotation 11

predefined_type 10

type_identifier 5

union_type 5

literal_type 5

null 5

### Once only

program 1

extends_type_clause 1

array_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.b94ed19c0ae40c7b9f2e55615597f9f8e705db42e74d2418396add95425b19de.generated.txt)

---

[GovLab Quality](41-Anatomy.GovLab-Quality) · [Argv Contract](43-Anatomy.Argv-Contract)

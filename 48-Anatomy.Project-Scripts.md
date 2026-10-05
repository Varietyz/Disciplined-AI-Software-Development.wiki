# Project Scripts — Anatomy — Bane's Lab

> A member holding 96 files, 3257 lines of code, 696 definitions and 115 call edges.

Canonical: https://banes-lab.com/anatomy/scripts

# The Anatomy

Source trees, walks and definitions

# Project Scripts

[View on GitHub](https://github.com/Varietyz/Disciplined-AI-Software-Development/tree/main/infrastructure/project.scripts)

## Files

- [root](#folder-scripts)

- [configuration](#folder-scripts-configuration)

- [configs](#folder-scripts-configuration-configs)

- [rate.config.ts](#file-scripts-configuration-configs-rate-config-ts)
- [route.config.ts](#file-scripts-configuration-configs-route-config-ts)
- [snapshot.config.ts](#file-scripts-configuration-configs-snapshot-config-ts)
- [viewport.config.ts](#file-scripts-configuration-configs-viewport-config-ts)
- [constants](#folder-scripts-configuration-constants)

- [closure.constants.ts](#file-scripts-configuration-constants-closure-constants-ts)
- [coverage.constants.ts](#file-scripts-configuration-constants-coverage-constants-ts)
- [credential.constants.ts](#file-scripts-configuration-constants-credential-constants-ts)
- [nginx.constants.ts](#file-scripts-configuration-constants-nginx-constants-ts)
- [rate.constants.ts](#file-scripts-configuration-constants-rate-constants-ts)
- [source.constants.ts](#file-scripts-configuration-constants-source-constants-ts)
- [style.constants.ts](#file-scripts-configuration-constants-style-constants-ts)
- [viewport.constants.ts](#file-scripts-configuration-constants-viewport-constants-ts)
- [strings](#folder-scripts-configuration-strings)

- [closure.strings.ts](#file-scripts-configuration-strings-closure-strings-ts)
- [coverage.strings.ts](#file-scripts-configuration-strings-coverage-strings-ts)
- [credential.strings.ts](#file-scripts-configuration-strings-credential-strings-ts)
- [dependency.strings.ts](#file-scripts-configuration-strings-dependency-strings-ts)
- [nginx.strings.ts](#file-scripts-configuration-strings-nginx-strings-ts)
- [rate.strings.ts](#file-scripts-configuration-strings-rate-strings-ts)
- [route.strings.ts](#file-scripts-configuration-strings-route-strings-ts)
- [server.strings.ts](#file-scripts-configuration-strings-server-strings-ts)
- [snapshot.strings.ts](#file-scripts-configuration-strings-snapshot-strings-ts)
- [source.strings.ts](#file-scripts-configuration-strings-source-strings-ts)
- [style.strings.ts](#file-scripts-configuration-strings-style-strings-ts)
- [viewport.strings.ts](#file-scripts-configuration-strings-viewport-strings-ts)
- [core](#folder-scripts-core)

- [adapters](#folder-scripts-core-adapters)

- [dependency.adapter.ts](#file-scripts-core-adapters-dependency-adapter-ts)
- [server.adapter.ts](#file-scripts-core-adapters-server-adapter-ts)
- [style.adapter.ts](#file-scripts-core-adapters-style-adapter-ts)
- [viewport.adapter.ts](#file-scripts-core-adapters-viewport-adapter-ts)
- [analyzers](#folder-scripts-core-analyzers)

- [barrel.analyzer.ts](#file-scripts-core-analyzers-barrel-analyzer-ts)
- [closure.analyzer.ts](#file-scripts-core-analyzers-closure-analyzer-ts)
- [credential.analyzer.ts](#file-scripts-core-analyzers-credential-analyzer-ts)
- [dependency.analyzer.ts](#file-scripts-core-analyzers-dependency-analyzer-ts)
- [export.analyzer.ts](#file-scripts-core-analyzers-export-analyzer-ts)
- [rate.analyzer.ts](#file-scripts-core-analyzers-rate-analyzer-ts)
- [converters](#folder-scripts-core-converters)

- [closure.converter.ts](#file-scripts-core-converters-closure-converter-ts)
- [rate.converter.ts](#file-scripts-core-converters-rate-converter-ts)
- [route.converter.ts](#file-scripts-core-converters-route-converter-ts)
- [snapshot.converter.ts](#file-scripts-core-converters-snapshot-converter-ts)
- [viewport.converter.ts](#file-scripts-core-converters-viewport-converter-ts)
- [coordinators](#folder-scripts-core-coordinators)

- [closure.coordinator.ts](#file-scripts-core-coordinators-closure-coordinator-ts)
- [route.coordinator.ts](#file-scripts-core-coordinators-route-coordinator-ts)
- [snapshot.coordinator.ts](#file-scripts-core-coordinators-snapshot-coordinator-ts)
- [viewport.coordinator.ts](#file-scripts-core-coordinators-viewport-coordinator-ts)
- [formatters](#folder-scripts-core-formatters)

- [rate.formatter.ts](#file-scripts-core-formatters-rate-formatter-ts)
- [snapshot.formatter.ts](#file-scripts-core-formatters-snapshot-formatter-ts)
- [viewport.formatter.ts](#file-scripts-core-formatters-viewport-formatter-ts)
- [loaders](#folder-scripts-core-loaders)

- [manifest.loader.ts](#file-scripts-core-loaders-manifest-loader-ts)
- [nginx.loader.ts](#file-scripts-core-loaders-nginx-loader-ts)
- [report.loader.ts](#file-scripts-core-loaders-report-loader-ts)
- [server.loader.ts](#file-scripts-core-loaders-server-loader-ts)
- [source.loader.ts](#file-scripts-core-loaders-source-loader-ts)
- [viewport.loader.ts](#file-scripts-core-loaders-viewport-loader-ts)
- [persistence](#folder-scripts-core-persistence)

- [report.persistence.ts](#file-scripts-core-persistence-report-persistence-ts)
- [snapshot.persistence.ts](#file-scripts-core-persistence-snapshot-persistence-ts)
- [viewport.persistence.ts](#file-scripts-core-persistence-viewport-persistence-ts)
- [predicates](#folder-scripts-core-predicates)

- [closure.predicate.ts](#file-scripts-core-predicates-closure-predicate-ts)
- [probes](#folder-scripts-core-probes)

- [viewport.probe.ts](#file-scripts-core-probes-viewport-probe-ts)
- [resolvers](#folder-scripts-core-resolvers)

- [pattern.resolver.ts](#file-scripts-core-resolvers-pattern-resolver-ts)
- [specifier.resolver.ts](#file-scripts-core-resolvers-specifier-resolver-ts)
- [selectors](#folder-scripts-core-selectors)

- [manifest.selector.ts](#file-scripts-core-selectors-manifest-selector-ts)
- [rate.selector.ts](#file-scripts-core-selectors-rate-selector-ts)
- [validators](#folder-scripts-core-validators)

- [coverage.validator.ts](#file-scripts-core-validators-coverage-validator-ts)
- [credential.validator.ts](#file-scripts-core-validators-credential-validator-ts)
- [dependency.validator.ts](#file-scripts-core-validators-dependency-validator-ts)
- [nginx.validator.ts](#file-scripts-core-validators-nginx-validator-ts)
- [server.validator.ts](#file-scripts-core-validators-server-validator-ts)
- [source.validator.ts](#file-scripts-core-validators-source-validator-ts)
- [style.validator.ts](#file-scripts-core-validators-style-validator-ts)
- [runtime](#folder-scripts-runtime)

- [entrypoints](#folder-scripts-runtime-entrypoints)

- [closure.entrypoint.ts](#file-scripts-runtime-entrypoints-closure-entrypoint-ts)
- [coverage.entrypoint.ts](#file-scripts-runtime-entrypoints-coverage-entrypoint-ts)
- [credential.entrypoint.ts](#file-scripts-runtime-entrypoints-credential-entrypoint-ts)
- [dependency.entrypoint.ts](#file-scripts-runtime-entrypoints-dependency-entrypoint-ts)
- [nginx.entrypoint.ts](#file-scripts-runtime-entrypoints-nginx-entrypoint-ts)
- [rate.entrypoint.ts](#file-scripts-runtime-entrypoints-rate-entrypoint-ts)
- [route.entrypoint.ts](#file-scripts-runtime-entrypoints-route-entrypoint-ts)
- [server.entrypoint.ts](#file-scripts-runtime-entrypoints-server-entrypoint-ts)
- [snapshot.entrypoint.ts](#file-scripts-runtime-entrypoints-snapshot-entrypoint-ts)
- [source.entrypoint.ts](#file-scripts-runtime-entrypoints-source-entrypoint-ts)
- [style.entrypoint.ts](#file-scripts-runtime-entrypoints-style-entrypoint-ts)
- [viewport.entrypoint.ts](#file-scripts-runtime-entrypoints-viewport-entrypoint-ts)
- [types](#folder-scripts-types)

- [closure.types.ts](#file-scripts-types-closure-types-ts)
- [credential.types.ts](#file-scripts-types-credential-types-ts)
- [nginx.types.ts](#file-scripts-types-nginx-types-ts)
- [rate.types.ts](#file-scripts-types-rate-types-ts)
- [route.types.ts](#file-scripts-types-route-types-ts)
- [server.types.ts](#file-scripts-types-server-types-ts)
- [snapshot.types.ts](#file-scripts-types-snapshot-types-ts)
- [source.types.ts](#file-scripts-types-source-types-ts)
- [style.types.ts](#file-scripts-types-style-types-ts)
- [validation.types.ts](#file-scripts-types-validation-types-ts)
- [viewport.types.ts](#file-scripts-types-viewport-types-ts)
- [_manifest.json](#file-scripts-manifest-json)
- [package.json](#file-scripts-package-json)
- [README.md](#file-scripts-readme-md)
- [tsconfig.json](#file-scripts-tsconfig-json)
- [tsconfig.base.json](#file-scripts-tsconfig-base-json)

## root

A **member** holding **96** files, **3257** lines of code, **696** definitions and **115** call edges.

### Stats

Files 96

Lines of code 3257

Blank lines 433

Bytes 154884

Definitions 696

Exported 441

Callable 207

Call edges 115

isolated flow 558

leaf flow 73

entry flow 40

relay flow 25

Findings no anomalies

### Folders

[configuration](#folder-scripts-configuration)

A **container** holding **24** files, **458** lines of code, **166** definitions and **0** call edges.

[core](#folder-scripts-core)

A **container** holding **44** files, **2012** lines of code, **454** definitions and **115** call edges.

[runtime](#folder-scripts-runtime)

A **container** holding **12** files, **239** lines of code, **38** definitions and **0** call edges.

[types](#folder-scripts-types)

A **container** holding **11** files, **234** lines of code, **38** definitions and **0** call edges.

### Files

[_manifest.json](#file-scripts-manifest-json)

- outside the naming grammar
- 113 lines of code
- 0 definitions
- 0 call edges

[package.json](#file-scripts-package-json)

- outside the naming grammar
- 37 lines of code
- 0 definitions
- 0 call edges

[README.md](#file-scripts-readme-md)

- outside the naming grammar
- generated on build
- boundary document
- 108 lines of code
- 0 definitions
- 0 call edges

[tsconfig.json](#file-scripts-tsconfig-json)

- outside the naming grammar
- 20 lines of code
- 0 definitions
- 0 call edges

[tsconfig.base.json](#file-scripts-tsconfig-base-json)

- outside the naming grammar
- inherited from above the member
- 36 lines of code
- 0 definitions
- 0 call edges

[root](#folder-scripts)

## _manifest.json

- outside the naming grammar

### Stats

Files 1

Lines of code 113

Blank lines 0

Bytes 11245

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.6569addba10730e02e77ccf81e44a9d94080c56c5513dffb4e2cc031380b4d8f.generated.txt)

[root](#folder-scripts)

## package.json

- outside the naming grammar

### Stats

Files 1

Lines of code 37

Blank lines 0

Bytes 1077

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.a5e4aa99ae38ff8f6ac508d2038a99a9fb1581ece1109238198738bcd7722ceb.generated.txt)

[root](#folder-scripts)

## README.md

- outside the naming grammar
- generated on build
- boundary document

### Stats

Files 1

Lines of code 108

Blank lines 57

Bytes 9241

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

### Document

Headings 14

Mermaid blocks 0

Path references 12

Reference constructs 0

Frontmatter fields 0

spine:1
**spine** · document has no --- frontmatter header

bare-path:48
**conventions** · path in prose must be a code span — expected: `_code.info.generated/mermaid-charts.generated.md`

The source is served as text at [the document](https://banes-lab.com/static/source/generated/source.12018c549acf1cd90885076cafe1b1dc442dcd6061bb195e072845ff94cb4124.generated.txt)

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.12018c549acf1cd90885076cafe1b1dc442dcd6061bb195e072845ff94cb4124.generated.txt)

[root](#folder-scripts)

## tsconfig.json

- outside the naming grammar

### Stats

Files 1

Lines of code 20

Blank lines 0

Bytes 452

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.349bee2f815a7665a20224ce6e417a050ca57302959659c61a70aa1e27b8dace.generated.txt)

[root](#folder-scripts)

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

[root](#folder-scripts)

## configuration

A **container** holding **24** files, **458** lines of code, **166** definitions and **0** call edges.

### Stats

Files 24

Lines of code 458

Blank lines 148

Bytes 23804

Definitions 166

Exported 165

Callable 47

Call edges 0

isolated flow 130

leaf flow 36

Findings no anomalies

the folder's walk 1214 steps

### Folders

[configs](#folder-scripts-configuration-configs)

A **concern** on the **infrastructure** layer holding **4** files, **107** lines of code, **13** definitions and **0** call edges.

[constants](#folder-scripts-configuration-constants)

A **concern** on the **infrastructure** layer holding **8** files, **144** lines of code, **69** definitions and **0** call edges.

[strings](#folder-scripts-configuration-strings)

A **concern** on the **product** layer holding **12** files, **207** lines of code, **84** definitions and **0** call edges.

[root](#folder-scripts) [configuration](#folder-scripts-configuration)

## configs

A **concern** on the **infrastructure** layer holding **4** files, **107** lines of code, **13** definitions and **0** call edges.

### Stats

Files 4

Lines of code 107

Blank lines 13

Bytes 5795

Definitions 13

Exported 13

Callable 0

Call edges 0

isolated flow 13

Findings no anomalies

### Files

[rate.config.ts](#file-scripts-configuration-configs-rate-config-ts)

- Subject: rate
- Concern: config
- Layer: infrastructure
- 11 lines of code
- 1 definitions
- 0 call edges

[route.config.ts](#file-scripts-configuration-configs-route-config-ts)

- Subject: route
- Concern: config
- Layer: infrastructure
- 25 lines of code
- 4 definitions
- 0 call edges

[snapshot.config.ts](#file-scripts-configuration-configs-snapshot-config-ts)

- Subject: snapshot
- Concern: config
- Layer: infrastructure
- 26 lines of code
- 2 definitions
- 0 call edges

[viewport.config.ts](#file-scripts-configuration-configs-viewport-config-ts)

- Subject: viewport
- Concern: config
- Layer: infrastructure
- 45 lines of code
- 6 definitions
- 0 call edges

[root](#folder-scripts) [configuration](#folder-scripts-configuration) [configs](#folder-scripts-configuration-configs)

## rate.config.ts

- Subject: rate
- Concern: config
- Layer: infrastructure

### Stats

Files 1

Lines of code 11

Blank lines 1

Bytes 618

Definitions 1

Exported 1

Callable 0

Call edges 0

isolated flow 1

Findings no anomalies

RATES_ARGV:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 18 steps

### Syntax kinds

pair 12

property_identifier 12

string 9

string_fragment 9

object 4

true 3

identifier 2

program 1

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

export_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.f1673e42acfd79e36c549bb2c0da76d8495116c4fbfe5df02d6ff4e81d646046.generated.txt)

[root](#folder-scripts) [configuration](#folder-scripts-configuration) [configs](#folder-scripts-configuration-configs)

## route.config.ts

- Subject: route
- Concern: config
- Layer: infrastructure

### Stats

Files 1

Lines of code 25

Blank lines 4

Bytes 1224

Definitions 4

Exported 4

Callable 0

Call edges 0

isolated flow 4

Findings no anomalies

LISTEN_TIMEOUT_MS:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LISTEN_POLL_MS:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LOCAL_ORIGIN:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CAPTURE_ARGV:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 34 steps

### Syntax kinds

pair 19

property_identifier 19

string 14

string_fragment 14

object 6

identifier 5

true 5

export_statement 4

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

type_annotation 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.416008ffd12969737141dd469264ce4996a1aa03ed331ba4409aeec1f28e57fb.generated.txt)

[root](#folder-scripts) [configuration](#folder-scripts-configuration) [configs](#folder-scripts-configuration-configs)

## snapshot.config.ts

- Subject: snapshot
- Concern: config
- Layer: infrastructure

### Stats

Files 1

Lines of code 26

Blank lines 2

Bytes 1481

Definitions 2

Exported 2

Callable 0

Call edges 0

isolated flow 2

Findings no anomalies

SNAPSHOT_DEFAULTS:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SNAPSHOT_ARGV:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 50 steps

### Syntax kinds

pair 41

property_identifier 41

string 25

string_fragment 25

object 13

true 10

number 5

identifier 3

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

as_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.71ea0aa2bc040de1045bb4aa158b96099441bd27574563171048fef2fe4295ac.generated.txt)

[root](#folder-scripts) [configuration](#folder-scripts-configuration) [configs](#folder-scripts-configuration-configs)

## viewport.config.ts

- Subject: viewport
- Concern: config
- Layer: infrastructure

### Stats

Files 1

Lines of code 45

Blank lines 6

Bytes 2472

Definitions 6

Exported 6

Callable 0

Call edges 0

isolated flow 6

Findings no anomalies

VIEWPORT_DEFAULTS:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

VIEWPORT_RULES:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

VIEWPORT_USER_AGENT:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

VIEWPORT_PLATFORM:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

VIEWPORT_TOUCH_POINTS:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

VIEWPORT_ARGV:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 69 steps

### Syntax kinds

pair 45

property_identifier 45

string 30

string_fragment 30

object 11

number 11

identifier 8

true 8

### Once only

program 1

as_expression 1

false 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.1a890497f193247fbc7042f677b553f3dfd343be361595d08067806ab640384b.generated.txt)

[root](#folder-scripts) [configuration](#folder-scripts-configuration)

## constants

A **concern** on the **infrastructure** layer holding **8** files, **144** lines of code, **69** definitions and **0** call edges.

### Stats

Files 8

Lines of code 144

Blank lines 63

Bytes 5092

Definitions 69

Exported 68

Callable 0

Call edges 0

isolated flow 69

Findings no anomalies

### Files

[closure.constants.ts](#file-scripts-configuration-constants-closure-constants-ts)

- Subject: closure
- Concern: constants
- Layer: infrastructure
- 43 lines of code
- 24 definitions
- 0 call edges

[coverage.constants.ts](#file-scripts-configuration-constants-coverage-constants-ts)

- Subject: coverage
- Concern: constants
- Layer: infrastructure
- 1 lines of code
- 1 definitions
- 0 call edges

[credential.constants.ts](#file-scripts-configuration-constants-credential-constants-ts)

- Subject: credential
- Concern: constants
- Layer: infrastructure
- 32 lines of code
- 4 definitions
- 0 call edges

[nginx.constants.ts](#file-scripts-configuration-constants-nginx-constants-ts)

- Subject: nginx
- Concern: constants
- Layer: infrastructure
- 9 lines of code
- 9 definitions
- 0 call edges

[rate.constants.ts](#file-scripts-configuration-constants-rate-constants-ts)

- Subject: rate
- Concern: constants
- Layer: infrastructure
- 34 lines of code
- 16 definitions
- 0 call edges

[source.constants.ts](#file-scripts-configuration-constants-source-constants-ts)

- Subject: source
- Concern: constants
- Layer: infrastructure
- 1 lines of code
- 1 definitions
- 0 call edges

[style.constants.ts](#file-scripts-configuration-constants-style-constants-ts)

- Subject: style
- Concern: constants
- Layer: infrastructure
- 3 lines of code
- 3 definitions
- 0 call edges

[viewport.constants.ts](#file-scripts-configuration-constants-viewport-constants-ts)

- Subject: viewport
- Concern: constants
- Layer: infrastructure
- 21 lines of code
- 11 definitions
- 0 call edges

[root](#folder-scripts) [configuration](#folder-scripts-configuration) [constants](#folder-scripts-configuration-constants)

## closure.constants.ts

- Subject: closure
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 43

Blank lines 23

Bytes 1562

Definitions 24

Exported 24

Callable 0

Call edges 0

isolated flow 24

Findings no anomalies

GRAPH_VERSION:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

JSON_INDENT:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SOURCE_EXTENSION:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DECLARATION_EXTENSION:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TEST_MARK:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MANIFEST_NAME:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

IDS_SUFFIX:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ICONS_SUFFIX:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

STRINGS_SUFFIX:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SELF_IMPORT_MARK:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RELATIVE_MARK:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PARENT_SEGMENT:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WILDCARD:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DEEP_WILDCARD:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SINGLE_WILDCARD:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GLOB_CALLEE:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REGISTER_PREFIX:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CONSUMER_PREFIXES:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EMIT_EVENT:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SUBSCRIBE_EVENT:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REGISTER_EVENT_LISTENER:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EVENT_FUNCTIONS:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ID_PROPERTIES:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DOM_CONSUMER_BUILTINS:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 84 steps

### Syntax kinds

string 43

string_fragment 43

identifier 30

export_statement 24

lexical_declaration 24

variable_declarator 24

type_annotation 4

predefined_type 4

### Once only

program 1

readonly_type 1

array_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.20fdf60af4abcd03243a7f461888c7234225bcef2505134eff4152923e9470f6.generated.txt)

[root](#folder-scripts) [configuration](#folder-scripts-configuration) [constants](#folder-scripts-configuration-constants)

## coverage.constants.ts

- Subject: coverage
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 1

Blank lines 0

Bytes 39

Definitions 1

Exported 1

Callable 0

Call edges 0

isolated flow 1

Findings no anomalies

MIN_PASSING_TESTS:1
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

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.51ed3a4fe40d497cd9cfd268b1a6c477e7ea6fe5e87adef36e13fe157c78a132.generated.txt)

[root](#folder-scripts) [configuration](#folder-scripts-configuration) [constants](#folder-scripts-configuration-constants)

## credential.constants.ts

- Subject: credential
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 32

Blank lines 4

Bytes 648

Definitions 4

Exported 4

Callable 0

Call edges 0

isolated flow 4

Findings no anomalies

CREDENTIAL_EXTENSIONS:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TOKEN_BREAKS:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LINE_BREAK:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CREDENTIAL_EXCLUSIONS:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 25 steps

### Syntax kinds

string 27

string_fragment 24

identifier 7

type_annotation 5

export_statement 4

lexical_declaration 4

variable_declarator 4

property_identifier 4

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

readonly_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.70a2b7d95431d614e804726ad11869926ce65f6efc15fd0c2bf509ce7a23924c.generated.txt)

[root](#folder-scripts) [configuration](#folder-scripts-configuration) [constants](#folder-scripts-configuration-constants)

## nginx.constants.ts

- Subject: nginx
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 9

Blank lines 8

Bytes 460

Definitions 9

Exported 9

Callable 0

Call edges 0

isolated flow 9

Findings no anomalies

CONFIG_EXTENSIONS:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

COMMENT_MARK:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ESCAPE:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

QUOTES:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TOKEN_BOUNDARIES:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

IMPORT_DIRECTIVE:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ENGINE_DIRECTIVE:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REQUIRED_ENGINE:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TERMINATOR:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 36 steps

### Syntax kinds

string 15

identifier 12

string_fragment 12

export_statement 9

lexical_declaration 9

variable_declarator 9

type_annotation 3

generic_type 3

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.dbd7fe4b039cb304f3bc7ed3d8c2325032ada558807c5d475fb3e1439edff657.generated.txt)

[root](#folder-scripts) [configuration](#folder-scripts-configuration) [constants](#folder-scripts-configuration-constants)

## rate.constants.ts

- Subject: rate
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 34

Blank lines 16

Bytes 1376

Definitions 16

Exported 15

Callable 0

Call edges 0

isolated flow 16

Findings no anomalies

RATE_SOURCE:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RECORD_MARKER:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

COUNT_MARKER:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

UPDATE_MARKER:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SECONDS_PER_MONTH:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MS_PER_SECOND:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DATE_LENGTH:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PERCENT:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

QUARTER:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HALF:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

THREE_QUARTERS:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NINE_TENTHS:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DEFAULT_MONTHS:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REPORT_NAME:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SENIOR_LEVELS:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PEER_GROUPS:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 85 steps

### Syntax kinds

identifier 31

lexical_declaration 16

variable_declarator 16

string 15

string_fragment 15

export_statement 15

pair 15

property_identifier 15

### Once only

program 1

predefined_type 1

type_identifier 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.0ca238f6e66035d8b1862bb0c1cf5664ecdaea1381395a245e98469c644ffffe.generated.txt)

[root](#folder-scripts) [configuration](#folder-scripts-configuration) [constants](#folder-scripts-configuration-constants)

## source.constants.ts

- Subject: source
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 1

Blank lines 0

Bytes 83

Definitions 1

Exported 1

Callable 0

Call edges 0

isolated flow 1

Findings no anomalies

SURFACE_EXTENSIONS:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 6 steps

### Syntax kinds

identifier 2

string 2

string_fragment 2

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

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.d5d82ce17b7f6dee5cfe8b4c6a9bd0cf86edf7c4d3e47c49372f41dae7e60d94.generated.txt)

[root](#folder-scripts) [configuration](#folder-scripts-configuration) [constants](#folder-scripts-configuration-constants)

## style.constants.ts

- Subject: style
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 3

Blank lines 2

Bytes 156

Definitions 3

Exported 3

Callable 0

Call edges 0

isolated flow 3

Findings no anomalies

SAMPLE_LIMIT:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ALWAYS_REACHED:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

UNKNOWN_FILE:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 9 steps

### Syntax kinds

string 5

string_fragment 5

export_statement 3

lexical_declaration 3

variable_declarator 3

identifier 3

program 1

number 1

### Once only

program 1

number 1

type_annotation 1

readonly_type 1

array_type 1

predefined_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.0324a6c9ce745cc61e37511f53aba9614b25770b59204a64b2f92146f722a12c.generated.txt)

[root](#folder-scripts) [configuration](#folder-scripts-configuration) [constants](#folder-scripts-configuration-constants)

## viewport.constants.ts

- Subject: viewport
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 21

Blank lines 10

Bytes 768

Definitions 11

Exported 11

Callable 0

Call edges 0

isolated flow 11

Findings no anomalies

PAGE_EXTENSION:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MISSING_PAGE:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HOME_PAGE:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HOME_ROUTE:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HOME_SHOT:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SHOT_EXTENSION:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REPORT_FILE:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ROUTE_SEPARATOR:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SHOT_SEPARATOR:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MEDIA_TYPES:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FALLBACK_MEDIA_TYPE:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 36 steps

### Syntax kinds

string 28

string_fragment 28

identifier 12

export_statement 11

lexical_declaration 11

variable_declarator 11

array 10

predefined_type 2

### Once only

program 1

type_annotation 1

generic_type 1

type_identifier 1

type_arguments 1

new_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.e581631b4a4ac666ae45cc4b3890aa8e5a4c3726fae30137b1a0c8d7c2b6472a.generated.txt)

[root](#folder-scripts) [configuration](#folder-scripts-configuration)

## strings

A **concern** on the **product** layer holding **12** files, **207** lines of code, **84** definitions and **0** call edges.

### Stats

Files 12

Lines of code 207

Blank lines 72

Bytes 12917

Definitions 84

Exported 84

Callable 47

Call edges 0

isolated flow 48

leaf flow 36

Findings no anomalies

### Files

[closure.strings.ts](#file-scripts-configuration-strings-closure-strings-ts)

- Subject: closure
- Concern: strings
- Layer: product
- 13 lines of code
- 4 definitions
- 0 call edges

[coverage.strings.ts](#file-scripts-configuration-strings-coverage-strings-ts)

- Subject: coverage
- Concern: strings
- Layer: product
- 12 lines of code
- 4 definitions
- 0 call edges

[credential.strings.ts](#file-scripts-configuration-strings-credential-strings-ts)

- Subject: credential
- Concern: strings
- Layer: product
- 10 lines of code
- 2 definitions
- 0 call edges

[dependency.strings.ts](#file-scripts-configuration-strings-dependency-strings-ts)

- Subject: dependency
- Concern: strings
- Layer: product
- 19 lines of code
- 8 definitions
- 0 call edges

[nginx.strings.ts](#file-scripts-configuration-strings-nginx-strings-ts)

- Subject: nginx
- Concern: strings
- Layer: product
- 25 lines of code
- 8 definitions
- 0 call edges

[rate.strings.ts](#file-scripts-configuration-strings-rate-strings-ts)

- Subject: rate
- Concern: strings
- Layer: product
- 39 lines of code
- 20 definitions
- 0 call edges

[route.strings.ts](#file-scripts-configuration-strings-route-strings-ts)

- Subject: route
- Concern: strings
- Layer: product
- 15 lines of code
- 6 definitions
- 0 call edges

[server.strings.ts](#file-scripts-configuration-strings-server-strings-ts)

- Subject: server
- Concern: strings
- Layer: product
- 13 lines of code
- 5 definitions
- 0 call edges

[snapshot.strings.ts](#file-scripts-configuration-strings-snapshot-strings-ts)

- Subject: snapshot
- Concern: strings
- Layer: product
- 13 lines of code
- 7 definitions
- 0 call edges

[source.strings.ts](#file-scripts-configuration-strings-source-strings-ts)

- Subject: source
- Concern: strings
- Layer: product
- 6 lines of code
- 2 definitions
- 0 call edges

[style.strings.ts](#file-scripts-configuration-strings-style-strings-ts)

- Subject: style
- Concern: strings
- Layer: product
- 7 lines of code
- 3 definitions
- 0 call edges

[viewport.strings.ts](#file-scripts-configuration-strings-viewport-strings-ts)

- Subject: viewport
- Concern: strings
- Layer: product
- 35 lines of code
- 15 definitions
- 0 call edges

[root](#folder-scripts) [configuration](#folder-scripts-configuration) [strings](#folder-scripts-configuration-strings)

## closure.strings.ts

- Subject: closure
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 13

Blank lines 2

Bytes 758

Definitions 4

Exported 4

Callable 3

Call edges 0

isolated flow 2

leaf flow 2

Findings no anomalies

unmatchedBarrels:1
**leaf** · `in 1` · `out 0`
calls: none
called by: [collectGlobEdges](48-Anatomy.Project-Scripts#file-scripts-core-analyzers-barrel-analyzer-ts)

unmatchedPattern:8
**leaf** · `in 1` · `out 0`
calls: none
called by: [resolvePattern](48-Anatomy.Project-Scripts#file-scripts-core-analyzers-barrel-analyzer-ts)

graphLine:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parts:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 63 steps

### Syntax kinds

identifier 26

predefined_type 8

type_annotation 7

call_expression 7

string_fragment 7

template_substitution 7

arguments 7

required_parameter 6

### Once only

program 1

readonly_type 1

array_type 1

array 1

spread_element 1

array_pattern 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.8c6c3bef6c884bc3cb42a9908b0bf007e1a5c9bdd0629915fc1e434af0e3301e.generated.txt)

[root](#folder-scripts) [configuration](#folder-scripts-configuration) [strings](#folder-scripts-configuration-strings)

## coverage.strings.ts

- Subject: coverage
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 12

Blank lines 3

Bytes 878

Definitions 4

Exported 4

Callable 4

Call edges 0

leaf flow 3

isolated flow 1

Findings no anomalies

failuresFound:5
**leaf** · `in 1` · `out 0`
calls: none
called by: [floorVerdict](48-Anatomy.Project-Scripts#file-scripts-core-validators-coverage-validator-ts)

belowFloor:9
**leaf** · `in 1` · `out 0`
calls: none
called by: [floorVerdict](48-Anatomy.Project-Scripts#file-scripts-core-validators-coverage-validator-ts)

floorHeld:13
**leaf** · `in 1` · `out 0`
calls: none
called by: [floorVerdict](48-Anatomy.Project-Scripts#file-scripts-core-validators-coverage-validator-ts)

reportMissing:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 57 steps

### Syntax kinds

identifier 28

type_annotation 11

predefined_type 11

string_fragment 10

required_parameter 7

template_substitution 7

call_expression 6

arguments 6

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.bf8801e687ffa4d23aa2cd0d5ba168c14df8d0b1fc4d6b25a9bf26d48a0e9264.generated.txt)

[root](#folder-scripts) [configuration](#folder-scripts-configuration) [strings](#folder-scripts-configuration-strings)

## credential.strings.ts

- Subject: credential
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 10

Blank lines 1

Bytes 482

Definitions 2

Exported 2

Callable 2

Call edges 0

leaf flow 2

Findings no anomalies

credentialHeld:1
**leaf** · `in 1` · `out 0`
calls: none
called by: [credentialVerdict](48-Anatomy.Project-Scripts#file-scripts-core-validators-credential-validator-ts)

credentialBroken:5
**leaf** · `in 1` · `out 0`
calls: none
called by: [credentialVerdict](48-Anatomy.Project-Scripts#file-scripts-core-validators-credential-validator-ts)

the file's walk 26 steps

### Syntax kinds

identifier 11

type_annotation 4

predefined_type 4

string_fragment 4

call_expression 3

arguments 3

export_statement 2

lexical_declaration 2

### Once only

program 1

readonly_type 1

array_type 1

array 1

spread_element 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.c23bdd94015f33623f3d40da193bd248056eb255b19ad4b2e288f5fa88909154.generated.txt)

[root](#folder-scripts) [configuration](#folder-scripts-configuration) [strings](#folder-scripts-configuration-strings)

## dependency.strings.ts

- Subject: dependency
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 19

Blank lines 7

Bytes 1382

Definitions 8

Exported 8

Callable 4

Call edges 0

isolated flow 4

leaf flow 4

Findings no anomalies

missingAllowScripts:7
**leaf** · `in 1` · `out 0`
calls: none
called by: [pendingOf](48-Anatomy.Project-Scripts#file-scripts-core-validators-dependency-validator-ts)

listingFailed:11
**leaf** · `in 1` · `out 0`
calls: none
called by: [installScriptListing](48-Anatomy.Project-Scripts#file-scripts-core-adapters-dependency-adapter-ts)

hoistBreachHeading:20
**leaf** · `in 1` · `out 0`
calls: none
called by: [hoistVerdict](48-Anatomy.Project-Scripts#file-scripts-core-validators-dependency-validator-ts)

undecidedHeading:24
**leaf** · `in 1` · `out 0`
calls: none
called by: [installScriptVerdict](48-Anatomy.Project-Scripts#file-scripts-core-validators-dependency-validator-ts)

EVERY_SCRIPT_DECIDED:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REVIEW_REMEDY:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ONE_HOIST_HELD:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HOIST_REMEDY:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 57 steps

### Syntax kinds

identifier 25

string_fragment 11

type_annotation 9

predefined_type 9

export_statement 8

lexical_declaration 8

variable_declarator 8

required_parameter 5

### Once only

program 1

union_type 1

literal_type 1

null 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.952050cfd555d602d6e49e818ae8bda7631502895a15c27afc4badd6ed2281dc.generated.txt)

[root](#folder-scripts) [configuration](#folder-scripts-configuration) [strings](#folder-scripts-configuration-strings)

## nginx.strings.ts

- Subject: nginx
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 25

Blank lines 8

Bytes 1577

Definitions 8

Exported 8

Callable 5

Call edges 0

leaf flow 5

isolated flow 3

Findings no anomalies

commentsHeld:8
**leaf** · `in 1` · `out 0`
calls: none
called by: [commentVerdict](48-Anatomy.Project-Scripts#file-scripts-core-validators-nginx-validator-ts)

commentsHeading:12
**leaf** · `in 1` · `out 0`
calls: none
called by: [commentVerdict](48-Anatomy.Project-Scripts#file-scripts-core-validators-nginx-validator-ts)

engineHeld:19
**leaf** · `in 1` · `out 0`
calls: none
called by: [engineVerdict](48-Anatomy.Project-Scripts#file-scripts-core-validators-nginx-validator-ts)

engineHeading:23
**leaf** · `in 1` · `out 0`
calls: none
called by: [engineVerdict](48-Anatomy.Project-Scripts#file-scripts-core-validators-nginx-validator-ts)

otherEngine:29
**leaf** · `in 1` · `out 0`
calls: none
called by: [engineFinding](48-Anatomy.Project-Scripts#file-scripts-core-validators-nginx-validator-ts)

COMMENT_REMEDY:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ENGINE_MISSING:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ENGINE_REMEDY:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 77 steps

### Syntax kinds

identifier 38

string_fragment 17

template_substitution 12

type_annotation 10

predefined_type 10

export_statement 8

lexical_declaration 8

variable_declarator 8

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.676349f5a40a2583c55fe71438459f498077d3d7b5405164cc2b440dc4543852.generated.txt)

[root](#folder-scripts) [configuration](#folder-scripts-configuration) [strings](#folder-scripts-configuration-strings)

## rate.strings.ts

- Subject: rate
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 39

Blank lines 19

Bytes 2510

Definitions 20

Exported 20

Callable 8

Call edges 0

isolated flow 15

leaf flow 5

Findings no anomalies

unreadableRecord:28
**leaf** · `in 1` · `out 0`
calls: none
called by: [parsedAt](48-Anatomy.Project-Scripts#file-scripts-core-selectors-rate-selector-ts)

sourceLine:32
**leaf** · `in 1` · `out 0`
calls: none
called by: [sourceLines](48-Anatomy.Project-Scripts#file-scripts-core-formatters-rate-formatter-ts)

holdingLine:36
**leaf** · `in 1` · `out 0`
calls: none
called by: [sourceLines](48-Anatomy.Project-Scripts#file-scripts-core-formatters-rate-formatter-ts)

countedLine:40
**leaf** · `in 1` · `out 0`
calls: none
called by: [sourceLines](48-Anatomy.Project-Scripts#file-scripts-core-formatters-rate-formatter-ts)

rateColumnNote:44
**leaf** · `in 1` · `out 0`
calls: none
called by: [formatReport](48-Anatomy.Project-Scripts#file-scripts-core-formatters-rate-formatter-ts)

ARCHITECTS_GROUP:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TECH_LEADS_GROUP:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CONSULTANTS_GROUP:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ENGINEERS_GROUP:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EVERY_RECORD_GROUP:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REPORT_TITLE:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NO_RECORDS_CELLS:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SELF_REPORTED_NOTE:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TABLE_HEADER:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RATE_COLUMN:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

UNKNOWN_UPDATE:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NO_READABLE_RECORDS:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sourceAnswered:48
**isolated** · `in 0` · `out 0`
calls: none
called by: none

countMismatch:52
**isolated** · `in 0` · `out 0`
calls: none
called by: none

reportWritten:56
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 150 steps

### Syntax kinds

identifier 69

string_fragment 36

type_annotation 24

predefined_type 24

export_statement 20

lexical_declaration 20

variable_declarator 20

required_parameter 16

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.6e7ac6a0ada6da4265d6804b1d4a8376ec6f89de829d701a9bd5131ee0e943b5.generated.txt)

[root](#folder-scripts) [configuration](#folder-scripts-configuration) [strings](#folder-scripts-configuration-strings)

## route.strings.ts

- Subject: route
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 15

Blank lines 5

Bytes 1045

Definitions 6

Exported 6

Callable 4

Call edges 0

leaf flow 4

isolated flow 2

Findings no anomalies

neverListened:6
**leaf** · `in 1` · `out 0`
calls: none
called by: [captureWhenListening](48-Anatomy.Project-Scripts#file-scripts-core-coordinators-route-coordinator-ts)

listeningAfter:10
**leaf** · `in 1` · `out 0`
calls: none
called by: [captureWhenListening](48-Anatomy.Project-Scripts#file-scripts-core-coordinators-route-coordinator-ts)

portStillHeld:14
**leaf** · `in 1` · `out 0`
calls: none
called by: [stopServer](48-Anatomy.Project-Scripts#file-scripts-core-coordinators-route-coordinator-ts)

portHeld:18
**leaf** · `in 1` · `out 0`
calls: none
called by: [captureRoutes](48-Anatomy.Project-Scripts#file-scripts-core-coordinators-route-coordinator-ts)

REFUSED_ARGUMENTS:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NO_BROWSER:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 55 steps

### Syntax kinds

identifier 24

string_fragment 11

type_annotation 9

predefined_type 9

export_statement 6

lexical_declaration 6

variable_declarator 6

escape_sequence 6

### Once only

program 1

readonly_type 1

array_type 1

member_expression 1

property_identifier 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.90913fa9a7e0f1709d37b400d58e9a4014779d218ad0c3d88b2438bf1bfec36d.generated.txt)

[root](#folder-scripts) [configuration](#folder-scripts-configuration) [strings](#folder-scripts-configuration-strings)

## server.strings.ts

- Subject: server
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 13

Blank lines 4

Bytes 816

Definitions 5

Exported 5

Callable 4

Call edges 0

leaf flow 3

isolated flow 2

Findings no anomalies

notABuildConfig:3
**leaf** · `in 1` · `out 0`
calls: none
called by: [listenerSurfacesOf](48-Anatomy.Project-Scripts#file-scripts-core-adapters-server-adapter-ts)

transportHeld:7
**leaf** · `in 1` · `out 0`
calls: none
called by: [transportVerdict](48-Anatomy.Project-Scripts#file-scripts-core-validators-server-validator-ts)

plaintextHeading:15
**leaf** · `in 1` · `out 0`
calls: none
called by: [transportVerdict](48-Anatomy.Project-Scripts#file-scripts-core-validators-server-validator-ts)

NO_BUILD_CONFIG:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

plaintextListener:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 46 steps

### Syntax kinds

identifier 21

string_fragment 10

type_annotation 9

predefined_type 9

export_statement 5

lexical_declaration 5

variable_declarator 5

required_parameter 5

### Once only

program 1

string 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.4e8983181ae955ef729fb3c480a42947d7cb79b1adea82c7dbe322148f63a4ad.generated.txt)

[root](#folder-scripts) [configuration](#folder-scripts-configuration) [strings](#folder-scripts-configuration-strings)

## snapshot.strings.ts

- Subject: snapshot
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 13

Blank lines 6

Bytes 780

Definitions 7

Exported 7

Callable 3

Call edges 0

isolated flow 4

leaf flow 3

Findings no anomalies

clickedLine:9
**leaf** · `in 1` · `out 0`
calls: none
called by: [settleAndClick](48-Anatomy.Project-Scripts#file-scripts-core-coordinators-snapshot-coordinator-ts)

logWritten:13
**leaf** · `in 1` · `out 0`
calls: none
called by: [writeArtifacts](48-Anatomy.Project-Scripts#file-scripts-core-persistence-snapshot-persistence-ts)

shotWritten:17
**leaf** · `in 1` · `out 0`
calls: none
called by: [writeArtifacts](48-Anatomy.Project-Scripts#file-scripts-core-persistence-snapshot-persistence-ts)

REFUSED_ARGUMENTS:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NO_BROWSER:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NO_DEVTOOLS:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EMPTY_FRAME:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 51 steps

### Syntax kinds

identifier 23

string_fragment 10

type_annotation 8

predefined_type 8

export_statement 7

lexical_declaration 7

variable_declarator 7

escape_sequence 7

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.08a26c7c417f597323ec628a3fb165ecfc3788c05198c1191fd13141240ab477.generated.txt)

[root](#folder-scripts) [configuration](#folder-scripts-configuration) [strings](#folder-scripts-configuration-strings)

## source.strings.ts

- Subject: source
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 6

Blank lines 1

Bytes 415

Definitions 2

Exported 2

Callable 2

Call edges 0

leaf flow 2

Findings no anomalies

lengthHeld:1
**leaf** · `in 1` · `out 0`
calls: none
called by: [lengthVerdict](48-Anatomy.Project-Scripts#file-scripts-core-validators-source-validator-ts)

lengthBroken:5
**leaf** · `in 1` · `out 0`
calls: none
called by: [lengthVerdict](48-Anatomy.Project-Scripts#file-scripts-core-validators-source-validator-ts)

the file's walk 36 steps

### Syntax kinds

identifier 17

type_annotation 6

predefined_type 6

string_fragment 6

call_expression 5

arguments 5

required_parameter 4

template_substitution 4

### Once only

program 1

readonly_type 1

array_type 1

array 1

spread_element 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.a1200dce1bf67925d3a903f064c25494f620c6e5cc4b2fda4969d64b60a8e788.generated.txt)

[root](#folder-scripts) [configuration](#folder-scripts-configuration) [strings](#folder-scripts-configuration-strings)

## style.strings.ts

- Subject: style
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 7

Blank lines 2

Bytes 372

Definitions 3

Exported 3

Callable 2

Call edges 0

isolated flow 2

leaf flow 1

Findings no anomalies

unusedHeading:3
**leaf** · `in 1` · `out 0`
calls: none
called by: [styleVerdict](48-Anatomy.Project-Scripts#file-scripts-core-validators-style-validator-ts)

NO_UNUSED_SELECTORS:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

unusedOverflow:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 28 steps

### Syntax kinds

identifier 13

string_fragment 6

type_annotation 5

predefined_type 5

export_statement 3

lexical_declaration 3

variable_declarator 3

required_parameter 3

### Once only

program 1

string 1

escape_sequence 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.ad0407dcc8f421ce59a657c797bbaec35f52bb42c4ea7d5c5f0b6ab9e9a9f1ff.generated.txt)

[root](#folder-scripts) [configuration](#folder-scripts-configuration) [strings](#folder-scripts-configuration-strings)

## viewport.strings.ts

- Subject: viewport
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 35

Blank lines 14

Bytes 1902

Definitions 15

Exported 15

Callable 6

Call edges 0

isolated flow 13

leaf flow 2

Findings no anomalies

routeHeading:19
**leaf** · `in 1` · `out 0`
calls: none
called by: [resultLines](48-Anatomy.Project-Scripts#file-scripts-core-formatters-viewport-formatter-ts)

summaryLine:45
**leaf** · `in 1` · `out 0`
calls: none
called by: [auditRoutes](48-Anatomy.Project-Scripts#file-scripts-core-coordinators-viewport-coordinator-ts)

REFUSED_ARGUMENTS:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NO_BROWSER:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NO_DEVTOOLS:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NO_BUILD:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NO_SERVER_PORT:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EMPTY_FRAME:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CLEAN_LINE:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

unknownRoute:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sidewaysLine:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

findingHeading:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

findingLine:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FINDING_LABELS:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

reportWritten:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 113 steps

### Syntax kinds

identifier 49

string_fragment 28

type_annotation 16

predefined_type 16

export_statement 15

lexical_declaration 15

variable_declarator 15

escape_sequence 14

### Once only

program 1

as_expression 1

object 1

ternary_expression 1

binary_expression 1

number 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.2f30308a01ebf0f0cae8434d6b70d8e856754c85cf453fc28faca60005d621fa.generated.txt)

[root](#folder-scripts)

## core

A **container** holding **44** files, **2012** lines of code, **454** definitions and **115** call edges.

### Stats

Files 44

Lines of code 2012

Blank lines 177

Bytes 88199

Definitions 454

Exported 238

Callable 160

Call edges 115

isolated flow 352

entry flow 40

leaf flow 37

relay flow 25

Findings no anomalies

### Folders

[adapters](#folder-scripts-core-adapters)

A **concern** on the **infrastructure** layer holding **4** files, **105** lines of code, **23** definitions and **4** call edges.

[analyzers](#folder-scripts-core-analyzers)

A **concern** on the **processing** layer holding **6** files, **417** lines of code, **95** definitions and **30** call edges.

[converters](#folder-scripts-core-converters)

A **concern** on the **processing** layer holding **5** files, **213** lines of code, **46** definitions and **3** call edges.

[coordinators](#folder-scripts-core-coordinators)

A **concern** on the **application** layer holding **4** files, **293** lines of code, **60** definitions and **17** call edges.

[formatters](#folder-scripts-core-formatters)

A **concern** on the **processing** layer holding **3** files, **117** lines of code, **32** definitions and **7** call edges.

[loaders](#folder-scripts-core-loaders)

A **concern** on the **infrastructure** layer holding **6** files, **78** lines of code, **11** definitions and **2** call edges.

[persistence](#folder-scripts-core-persistence)

A **concern** on the **infrastructure** layer holding **3** files, **53** lines of code, **7** definitions and **4** call edges.

[predicates](#folder-scripts-core-predicates)

A **concern** on the **infrastructure** layer holding **1** file, **20** lines of code, **6** definitions and **3** call edges.

[probes](#folder-scripts-core-probes)

A **concern** on the **operations** layer holding **1** file, **191** lines of code, **49** definitions and **2** call edges.

[resolvers](#folder-scripts-core-resolvers)

A **concern** on the **infrastructure** layer holding **2** files, **176** lines of code, **40** definitions and **13** call edges.

[selectors](#folder-scripts-core-selectors)

A **concern** on the **application** layer holding **2** files, **123** lines of code, **41** definitions and **9** call edges.

[validators](#folder-scripts-core-validators)

A **concern** on the **processing** layer holding **7** files, **226** lines of code, **44** definitions and **21** call edges.

[root](#folder-scripts) [core](#folder-scripts-core)

## adapters

A **concern** on the **infrastructure** layer holding **4** files, **105** lines of code, **23** definitions and **4** call edges.

### Stats

Files 4

Lines of code 105

Blank lines 9

Bytes 4541

Definitions 23

Exported 12

Callable 7

Call edges 4

isolated flow 19

entry flow 3

leaf flow 1

Findings no anomalies

the folder's walk 380 steps

### Files

[dependency.adapter.ts](#file-scripts-core-adapters-dependency-adapter-ts)

- Subject: dependency
- Concern: adapter
- Layer: infrastructure
- 10 lines of code
- 3 definitions
- 1 call edges

[server.adapter.ts](#file-scripts-core-adapters-server-adapter-ts)

- Subject: server
- Concern: adapter
- Layer: infrastructure
- 11 lines of code
- 3 definitions
- 1 call edges

[style.adapter.ts](#file-scripts-core-adapters-style-adapter-ts)

- Subject: style
- Concern: adapter
- Layer: infrastructure
- 22 lines of code
- 3 definitions
- 0 call edges

[viewport.adapter.ts](#file-scripts-core-adapters-viewport-adapter-ts)

- Subject: viewport
- Concern: adapter
- Layer: infrastructure
- 62 lines of code
- 14 definitions
- 2 call edges

[root](#folder-scripts) [core](#folder-scripts-core) [adapters](#folder-scripts-core-adapters)

## dependency.adapter.ts

- Subject: dependency
- Concern: adapter
- Layer: infrastructure

### Stats

Files 1

Lines of code 10

Blank lines 2

Bytes 474

Definitions 3

Exported 2

Callable 1

Call edges 1

isolated flow 2

entry flow 1

Findings no anomalies

installScriptListing:6
**entry** · `in 0` · `out 1`
calls: [listingFailed](48-Anatomy.Project-Scripts#file-scripts-configuration-strings-dependency-strings-ts)
called by: none

LIST_ARGS:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

listed:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 33 steps

### Syntax kinds

identifier 14

string 7

string_fragment 7

property_identifier 6

member_expression 5

lexical_declaration 3

variable_declarator 3

arguments 3

### Once only

program 1

named_imports 1

import_specifier 1

readonly_type 1

array_type 1

export_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.99ab0d71f5ac46ae67e6779f3bfc8ee1ea78ec8ac7fdcba0f9ab99b7350f7ae0.generated.txt)

[root](#folder-scripts) [core](#folder-scripts-core) [adapters](#folder-scripts-core-adapters)

## server.adapter.ts

- Subject: server
- Concern: adapter
- Layer: infrastructure

### Stats

Files 1

Lines of code 11

Blank lines 1

Bytes 642

Definitions 3

Exported 3

Callable 1

Call edges 1

isolated flow 2

entry flow 1

Findings no anomalies

listenerSurfacesOf:5
**entry** · `in 0` · `out 1`
calls: [notABuildConfig](48-Anatomy.Project-Scripts#file-scripts-configuration-strings-server-strings-ts)
called by: none

loaded:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ preview, server }:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 43 steps

### Syntax kinds

identifier 16

string 6

string_fragment 6

object 6

import_statement 3

import_clause 3

named_imports 3

import_specifier 3

### Once only

program 1

export_statement 1

function_expression 1

formal_parameters 1

required_parameter 1

predefined_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.12e26932eb134ea457208e0d45f75494313ac946d80f93e5a43e876ad5cf1e56.generated.txt)

[root](#folder-scripts) [core](#folder-scripts-core) [adapters](#folder-scripts-core-adapters)

## style.adapter.ts

- Subject: style
- Concern: adapter
- Layer: infrastructure

### Stats

Files 1

Lines of code 22

Blank lines 1

Bytes 1025

Definitions 3

Exported 3

Callable 1

Call edges 0

isolated flow 3

Findings no anomalies

unusedSelectors:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

member:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

results:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 72 steps

### Syntax kinds

identifier 28

property_identifier 13

string_fragment 12

string 9

arguments 8

import_statement 7

import_clause 7

import_specifier 7

### Once only

program 1

export_statement 1

function_expression 1

type_annotation 1

generic_type 1

type_arguments 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.8e0c784eafb13346dad8b1ae456c69ebb580d1af052005f7c758fe06163ab30d.generated.txt)

[root](#folder-scripts) [core](#folder-scripts-core) [adapters](#folder-scripts-core-adapters)

## viewport.adapter.ts

- Subject: viewport
- Concern: adapter
- Layer: infrastructure

### Stats

Files 1

Lines of code 62

Blank lines 5

Bytes 2400

Definitions 14

Exported 4

Callable 4

Call edges 2

isolated flow 12

entry flow 1

leaf flow 1

Findings no anomalies

isFile:21
**leaf** · `in 2` · `out 0`
calls: none
called by: [fileFor](48-Anatomy.Project-Scripts#file-scripts-core-adapters-viewport-adapter-ts), [fileFor](48-Anatomy.Project-Scripts#file-scripts-core-adapters-viewport-adapter-ts)

fileFor:25
**entry** · `in 0` · `out 2`
calls: [isFile](48-Anatomy.Project-Scripts#file-scripts-core-adapters-viewport-adapter-ts), [isFile](48-Anatomy.Project-Scripts#file-scripts-core-adapters-viewport-adapter-ts)
called by: none

LOOPBACK:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NOT_FOUND:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

OK:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

path:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

direct:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

page:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

respondFrom:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

file:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

serveBuiltSite:52
**isolated** · `in 0` · `out 0`
calls: none
called by: none

server:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

bound:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

address:56
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 232 steps

### Syntax kinds

identifier 108

arguments 29

call_expression 27

import_specifier 18

property_identifier 17

string_fragment 16

member_expression 15

lexical_declaration 14

### Once only

program 1

union_type 1

literal_type 1

export_statement 1

generic_type 1

type_arguments 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.76fb40eabb04a89b09376b6ac0f89117c65cc241828a485285f9c6c024854887.generated.txt)

[root](#folder-scripts) [core](#folder-scripts-core)

## analyzers

A **concern** on the **processing** layer holding **6** files, **417** lines of code, **95** definitions and **30** call edges.

### Stats

Files 6

Lines of code 417

Blank lines 39

Bytes 18591

Definitions 95

Exported 23

Callable 38

Call edges 30

isolated flow 70

leaf flow 10

relay flow 9

entry flow 6

Findings no anomalies

the folder's walk 2026 steps

### Files

[barrel.analyzer.ts](#file-scripts-core-analyzers-barrel-analyzer-ts)

- Subject: barrel
- Concern: analyzer
- Layer: processing
- 71 lines of code
- 19 definitions
- 3 call edges

[closure.analyzer.ts](#file-scripts-core-analyzers-closure-analyzer-ts)

- Subject: closure
- Concern: analyzer
- Layer: processing
- 160 lines of code
- 33 definitions
- 14 call edges

[credential.analyzer.ts](#file-scripts-core-analyzers-credential-analyzer-ts)

- Subject: credential
- Concern: analyzer
- Layer: processing
- 26 lines of code
- 5 definitions
- 0 call edges

[dependency.analyzer.ts](#file-scripts-core-analyzers-dependency-analyzer-ts)

- Subject: dependency
- Concern: analyzer
- Layer: processing
- 28 lines of code
- 10 definitions
- 3 call edges

[export.analyzer.ts](#file-scripts-core-analyzers-export-analyzer-ts)

- Subject: export
- Concern: analyzer
- Layer: processing
- 86 lines of code
- 19 definitions
- 6 call edges

[rate.analyzer.ts](#file-scripts-core-analyzers-rate-analyzer-ts)

- Subject: rate
- Concern: analyzer
- Layer: processing
- 46 lines of code
- 9 definitions
- 4 call edges

[root](#folder-scripts) [core](#folder-scripts-core) [analyzers](#folder-scripts-core-analyzers)

## barrel.analyzer.ts

- Subject: barrel
- Concern: analyzer
- Layer: processing

### Stats

Files 1

Lines of code 71

Blank lines 6

Bytes 3148

Definitions 19

Exported 3

Callable 6

Call edges 3

isolated flow 15

entry flow 2

leaf flow 1

relay flow 1

Findings no anomalies

collectGlobEdges:70
**relay** · `in 1` · `out 1`
calls: [unmatchedBarrels](48-Anatomy.Project-Scripts#file-scripts-configuration-strings-closure-strings-ts)
called by: [buildClosureGraph](48-Anatomy.Project-Scripts#file-scripts-core-coordinators-closure-coordinator-ts)

visit:23
**leaf** · `in 1` · `out 0`
calls: none
called by: [globArgumentsOf](48-Anatomy.Project-Scripts#file-scripts-core-analyzers-barrel-analyzer-ts)

globArgumentsOf:21
**entry** · `in 0` · `out 1`
calls: [visit](48-Anatomy.Project-Scripts#file-scripts-core-analyzers-barrel-analyzer-ts)
called by: none

resolvePattern:34
**entry** · `in 0` · `out 1`
calls: [unmatchedPattern](48-Anatomy.Project-Scripts#file-scripts-configuration-strings-closure-strings-ts)
called by: none

SEPARATOR:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HERE:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

patternOf:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

argument:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

found:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

own:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

segments:42
**isolated** · `in 0` · `out 0`
calls: none
called by: none

matches:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

resolveFile:56
**isolated** · `in 0` · `out 0`
calls: none
called by: none

text:57
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sourceFile:61
**isolated** · `in 0` · `out 0`
calls: none
called by: none

barrelDir:62
**isolated** · `in 0` · `out 0`
calls: none
called by: none

barrelRel:63
**isolated** · `in 0` · `out 0`
calls: none
called by: none

resolved:71
**isolated** · `in 0` · `out 0`
calls: none
called by: none

unmatched:72
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 332 steps

### Syntax kinds

identifier 143

property_identifier 42

arguments 33

call_expression 32

member_expression 30

lexical_declaration 20

variable_declarator 20

required_parameter 20

### Once only

program 1

union_type 1

literal_type 1

ternary_expression 1

undefined 1

template_string 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.8064b1e1ff9b432de2bf20092831120e157312e08389cf578f3bf59ff365debc.generated.txt)

[root](#folder-scripts) [core](#folder-scripts-core) [analyzers](#folder-scripts-core-analyzers)

## closure.analyzer.ts

- Subject: closure
- Concern: analyzer
- Layer: processing

### Stats

Files 1

Lines of code 160

Blank lines 15

Bytes 7157

Definitions 33

Exported 7

Callable 15

Call edges 14

isolated flow 23

relay flow 5

leaf flow 4

entry flow 1

Findings no anomalies

importDelta:51
**leaf** · `in 2` · `out 0`
calls: none
called by: [dynamicImportDelta](48-Anatomy.Project-Scripts#file-scripts-core-analyzers-closure-analyzer-ts), [ownDelta](48-Anatomy.Project-Scripts#file-scripts-core-analyzers-closure-analyzer-ts)

isExported:82
**leaf** · `in 2` · `out 0`
calls: none
called by: [ownDelta](48-Anatomy.Project-Scripts#file-scripts-core-analyzers-closure-analyzer-ts), [variableDelta](48-Anatomy.Project-Scripts#file-scripts-core-analyzers-closure-analyzer-ts)

ownDelta:130
**relay** · `in 1` · `out 6`
calls: [callExpressionDelta](48-Anatomy.Project-Scripts#file-scripts-core-analyzers-closure-analyzer-ts), [exportDeclarationDelta](48-Anatomy.Project-Scripts#file-scripts-core-analyzers-closure-analyzer-ts), [importDelta](48-Anatomy.Project-Scripts#file-scripts-core-analyzers-closure-analyzer-ts), [importedNames](48-Anatomy.Project-Scripts#file-scripts-core-analyzers-closure-analyzer-ts), [isExported](48-Anatomy.Project-Scripts#file-scripts-core-analyzers-closure-analyzer-ts), [variableDelta](48-Anatomy.Project-Scripts#file-scripts-core-analyzers-closure-analyzer-ts)
called by: [visit](48-Anatomy.Project-Scripts#file-scripts-core-analyzers-closure-analyzer-ts)

dynamicImportDelta:55
**relay** · `in 1` · `out 2`
calls: [importDelta](48-Anatomy.Project-Scripts#file-scripts-core-analyzers-closure-analyzer-ts), [resolveSelfImport](48-Anatomy.Project-Scripts#file-scripts-core-resolvers-specifier-resolver-ts)
called by: [callExpressionDelta](48-Anatomy.Project-Scripts#file-scripts-core-analyzers-closure-analyzer-ts)

callExpressionDelta:65
**relay** · `in 1` · `out 2`
calls: [dynamicImportDelta](48-Anatomy.Project-Scripts#file-scripts-core-analyzers-closure-analyzer-ts), [callDelta](48-Anatomy.Project-Scripts#file-scripts-core-converters-closure-converter-ts)
called by: [ownDelta](48-Anatomy.Project-Scripts#file-scripts-core-analyzers-closure-analyzer-ts)

variableDelta:86
**relay** · `in 1` · `out 2`
calls: [isExported](48-Anatomy.Project-Scripts#file-scripts-core-analyzers-closure-analyzer-ts), [exportDelta](48-Anatomy.Project-Scripts#file-scripts-core-converters-closure-converter-ts)
called by: [ownDelta](48-Anatomy.Project-Scripts#file-scripts-core-analyzers-closure-analyzer-ts)

visit:169
**relay** · `in 1` · `out 1`
calls: [ownDelta](48-Anatomy.Project-Scripts#file-scripts-core-analyzers-closure-analyzer-ts)
called by: [fileDeltas](48-Anatomy.Project-Scripts#file-scripts-core-analyzers-closure-analyzer-ts)

importedNames:96
**leaf** · `in 1` · `out 0`
calls: none
called by: [ownDelta](48-Anatomy.Project-Scripts#file-scripts-core-analyzers-closure-analyzer-ts)

exportDeclarationDelta:108
**leaf** · `in 1` · `out 0`
calls: none
called by: [ownDelta](48-Anatomy.Project-Scripts#file-scripts-core-analyzers-closure-analyzer-ts)

fileDeltas:160
**entry** · `in 0` · `out 1`
calls: [visit](48-Anatomy.Project-Scripts#file-scripts-core-analyzers-closure-analyzer-ts)
called by: none

FileScope:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

atomOf:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

idArgOf:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

atom:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

found:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

consumerOf:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

current:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

specifier:56
**isolated** · `in 0` · `out 0`
calls: none
called by: none

consumer:60
**isolated** · `in 0` · `out 0`
calls: none
called by: none

idArg:72
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fieldOf:76
**isolated** · `in 0` · `out 0`
calls: none
called by: none

bindings:100
**isolated** · `in 0` · `out 0`
calls: none
called by: none

named:101
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ elements }:115
**isolated** · `in 0` · `out 0`
calls: none
called by: none

exported:116
**isolated** · `in 0` · `out 0`
calls: none
called by: none

spec:121
**isolated** · `in 0` · `out 0`
calls: none
called by: none

names:126
**isolated** · `in 0` · `out 0`
calls: none
called by: none

from:146
**isolated** · `in 0` · `out 0`
calls: none
called by: none

flagsOf:152
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sourceFile:165
**isolated** · `in 0` · `out 0`
calls: none
called by: none

relPath:166
**isolated** · `in 0` · `out 0`
calls: none
called by: none

scope:167
**isolated** · `in 0` · `out 0`
calls: none
called by: none

deltas:168
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 805 steps

### Syntax kinds

identifier 309

property_identifier 157

member_expression 128

call_expression 68

arguments 68

type_annotation 47

type_identifier 40

lexical_declaration 35

### Once only

program 1

interface_declaration 1

interface_body 1

type_predicate_annotation 1

type_predicate 1

while_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.562f54f0b428f3b45f718ebee808c03d48c7f6aa14feda873c313b686ed7fcad.generated.txt)

[root](#folder-scripts) [core](#folder-scripts-core) [analyzers](#folder-scripts-core-analyzers)

## credential.analyzer.ts

- Subject: credential
- Concern: analyzer
- Layer: processing

### Stats

Files 1

Lines of code 26

Blank lines 2

Bytes 1045

Definitions 5

Exported 2

Callable 2

Call edges 0

isolated flow 5

Findings no anomalies

tokensOf:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

found:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

current:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

credentialFindings:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

kinds:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 104 steps

### Syntax kinds

identifier 43

call_expression 10

property_identifier 10

arguments 10

required_parameter 9

member_expression 9

type_annotation 7

formal_parameters 6

### Once only

program 1

for_in_statement 1

if_statement 1

assignment_expression 1

else_clause 1

augmented_assignment_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.7f9ca81fc4acc3564238af178b2e1745099e21cce9d436737c11cc3e1bf9d013.generated.txt)

[root](#folder-scripts) [core](#folder-scripts-core) [analyzers](#folder-scripts-core-analyzers)

## dependency.analyzer.ts

- Subject: dependency
- Concern: analyzer
- Layer: processing

### Stats

Files 1

Lines of code 28

Blank lines 4

Bytes 1254

Definitions 10

Exported 4

Callable 4

Call edges 3

isolated flow 6

leaf flow 2

entry flow 1

relay flow 1

Findings no anomalies

walk:19
**relay** · `in 1` · `out 2`
calls: [descends](48-Anatomy.Project-Scripts#file-scripts-core-analyzers-dependency-analyzer-ts), [isBreach](48-Anatomy.Project-Scripts#file-scripts-core-analyzers-dependency-analyzer-ts)
called by: [hoistBreaches](48-Anatomy.Project-Scripts#file-scripts-core-analyzers-dependency-analyzer-ts)

isBreach:9
**leaf** · `in 1` · `out 0`
calls: none
called by: [walk](48-Anatomy.Project-Scripts#file-scripts-core-analyzers-dependency-analyzer-ts)

descends:13
**leaf** · `in 1` · `out 0`
calls: none
called by: [walk](48-Anatomy.Project-Scripts#file-scripts-core-analyzers-dependency-analyzer-ts)

hoistBreaches:17
**entry** · `in 0` · `out 1`
calls: [walk](48-Anatomy.Project-Scripts#file-scripts-core-analyzers-dependency-analyzer-ts)
called by: none

MODULES_FOLDER:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LOCKFILE:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HISTORY_FOLDER:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SKIPPED:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

found:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

path:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 145 steps

### Syntax kinds

identifier 64

arguments 18

call_expression 17

property_identifier 16

member_expression 15

lexical_declaration 10

variable_declarator 10

type_annotation 10

### Once only

program 1

generic_type 1

type_arguments 1

new_expression 1

unary_expression 1

export_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.c086a16756e4409a3f902f90c5316ef1776467f89716a5129010b5d3c8f5a3a4.generated.txt)

[root](#folder-scripts) [core](#folder-scripts-core) [analyzers](#folder-scripts-core-analyzers)

## export.analyzer.ts

- Subject: export
- Concern: analyzer
- Layer: processing

### Stats

Files 1

Lines of code 86

Blank lines 8

Bytes 4104

Definitions 19

Exported 2

Callable 7

Call edges 6

isolated flow 14

leaf flow 2

relay flow 2

entry flow 1

Findings no anomalies

collectExternalConsumers:85
**relay** · `in 1` · `out 3`
calls: [consumerFiles](48-Anatomy.Project-Scripts#file-scripts-core-analyzers-export-analyzer-ts), [importsIn](48-Anatomy.Project-Scripts#file-scripts-core-analyzers-export-analyzer-ts), [runnerImports](48-Anatomy.Project-Scripts#file-scripts-core-analyzers-export-analyzer-ts)
called by: [buildClosureGraph](48-Anatomy.Project-Scripts#file-scripts-core-coordinators-closure-coordinator-ts)

consumerFiles:61
**relay** · `in 1` · `out 1`
calls: [sourceFilesUnder](48-Anatomy.Project-Scripts#file-scripts-core-loaders-source-loader-ts)
called by: [collectExternalConsumers](48-Anatomy.Project-Scripts#file-scripts-core-analyzers-export-analyzer-ts)

importsIn:43
**leaf** · `in 1` · `out 0`
calls: none
called by: [collectExternalConsumers](48-Anatomy.Project-Scripts#file-scripts-core-analyzers-export-analyzer-ts)

runnerImports:70
**leaf** · `in 1` · `out 0`
calls: none
called by: [collectExternalConsumers](48-Anatomy.Project-Scripts#file-scripts-core-analyzers-export-analyzer-ts)

dependentMembers:51
**entry** · `in 0` · `out 2`
calls: [manifestOf](48-Anatomy.Project-Scripts#file-scripts-core-loaders-manifest-loader-ts), [stringRecordAt](48-Anatomy.Project-Scripts#file-scripts-core-selectors-manifest-selector-ts)
called by: none

PROJECT_ANCHOR:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

namedImportsOf:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

bindings:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

named:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

importOf:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sourceFile:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

entry:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

name:52
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tests:62
**isolated** · `in 0` · `out 0`
calls: none
called by: none

configs:63
**isolated** · `in 0` · `out 0`
calls: none
called by: none

siblings:64
**isolated** · `in 0` · `out 0`
calls: none
called by: none

from:76
**isolated** · `in 0` · `out 0`
calls: none
called by: none

names:77
**isolated** · `in 0` · `out 0`
calls: none
called by: none

manifest:89
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 413 steps

### Syntax kinds

identifier 183

property_identifier 43

call_expression 42

arguments 42

member_expression 41

required_parameter 29

type_annotation 24

lexical_declaration 21

### Once only

program 1

optional_chain 1

union_type 1

literal_type 1

number 1

true 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.11684200bb29e9c714e702475b2338f09378bf7a9ac30f7895602b4fa8b3d8df.generated.txt)

[root](#folder-scripts) [core](#folder-scripts-core) [analyzers](#folder-scripts-core-analyzers)

## rate.analyzer.ts

- Subject: rate
- Concern: analyzer
- Layer: processing

### Stats

Files 1

Lines of code 46

Blank lines 4

Bytes 1883

Definitions 9

Exported 5

Callable 4

Call edges 4

isolated flow 7

entry flow 1

leaf flow 1

Findings no anomalies

quantile:18
**leaf** · `in 4` · `out 0`
calls: none
called by: [summarize](48-Anatomy.Project-Scripts#file-scripts-core-analyzers-rate-analyzer-ts), [summarize](48-Anatomy.Project-Scripts#file-scripts-core-analyzers-rate-analyzer-ts), [summarize](48-Anatomy.Project-Scripts#file-scripts-core-analyzers-rate-analyzer-ts), [summarize](48-Anatomy.Project-Scripts#file-scripts-core-analyzers-rate-analyzer-ts)

summarize:22
**entry** · `in 0` · `out 4`
calls: [quantile](48-Anatomy.Project-Scripts#file-scripts-core-analyzers-rate-analyzer-ts), [quantile](48-Anatomy.Project-Scripts#file-scripts-core-analyzers-rate-analyzer-ts), [quantile](48-Anatomy.Project-Scripts#file-scripts-core-analyzers-rate-analyzer-ts), [quantile](48-Anatomy.Project-Scripts#file-scripts-core-analyzers-rate-analyzer-ts)
called by: none

inGroup:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

titled:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

senior:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sorted:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

below:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

withinMonths:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

newest:48
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 227 steps

### Syntax kinds

identifier 96

property_identifier 41

member_expression 33

binary_expression 21

call_expression 20

arguments 20

required_parameter 18

type_annotation 13

### Once only

program 1

subscript_expression 1

union_type 1

literal_type 1

object 1

unary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.fc066d53464522f99347ffde7d942ec0ef005ef17c11bb03407877254b02a055.generated.txt)

[root](#folder-scripts) [core](#folder-scripts-core)

## converters

A **concern** on the **processing** layer holding **5** files, **213** lines of code, **46** definitions and **3** call edges.

### Stats

Files 5

Lines of code 213

Blank lines 18

Bytes 9916

Definitions 46

Exported 35

Callable 15

Call edges 3

isolated flow 39

leaf flow 5

entry flow 1

relay flow 1

Findings no anomalies

the folder's walk 922 steps

### Files

[closure.converter.ts](#file-scripts-core-converters-closure-converter-ts)

- Subject: closure
- Concern: converter
- Layer: processing
- 39 lines of code
- 5 definitions
- 2 call edges

[rate.converter.ts](#file-scripts-core-converters-rate-converter-ts)

- Subject: rate
- Concern: converter
- Layer: processing
- 15 lines of code
- 3 definitions
- 0 call edges

[route.converter.ts](#file-scripts-core-converters-route-converter-ts)

- Subject: route
- Concern: converter
- Layer: processing
- 48 lines of code
- 13 definitions
- 0 call edges

[snapshot.converter.ts](#file-scripts-core-converters-snapshot-converter-ts)

- Subject: snapshot
- Concern: converter
- Layer: processing
- 30 lines of code
- 8 definitions
- 0 call edges

[viewport.converter.ts](#file-scripts-core-converters-viewport-converter-ts)

- Subject: viewport
- Concern: converter
- Layer: processing
- 81 lines of code
- 17 definitions
- 1 call edges

[root](#folder-scripts) [core](#folder-scripts-core) [converters](#folder-scripts-core-converters)

## closure.converter.ts

- Subject: closure
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 39

Blank lines 3

Bytes 2234

Definitions 5

Exported 5

Callable 3

Call edges 2

isolated flow 2

leaf flow 2

relay flow 1

Findings no anomalies

callDelta:23
**relay** · `in 1` · `out 2`
calls: [isConsumerCall](48-Anatomy.Project-Scripts#file-scripts-core-predicates-closure-predicate-ts), [isRegisterCall](48-Anatomy.Project-Scripts#file-scripts-core-predicates-closure-predicate-ts)
called by: [callExpressionDelta](48-Anatomy.Project-Scripts#file-scripts-core-analyzers-closure-analyzer-ts)

foldDeltas:5
**leaf** · `in 1` · `out 0`
calls: none
called by: [buildClosureGraph](48-Anatomy.Project-Scripts#file-scripts-core-coordinators-closure-coordinator-ts)

exportDelta:34
**leaf** · `in 1` · `out 0`
calls: none
called by: [variableDelta](48-Anatomy.Project-Scripts#file-scripts-core-analyzers-closure-analyzer-ts)

{ file, fn }:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

entries:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 243 steps

### Syntax kinds

identifier 88

property_identifier 55

member_expression 31

array 26

pair 24

required_parameter 20

formal_parameters 17

call_expression 17

### Once only

program 1

union_type 1

literal_type 1

null 1

object_pattern 1

parenthesized_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.a30e0d174016adaf40734426891f4633c79ef055e7f3b34db01f77d956c32901.generated.txt)

[root](#folder-scripts) [core](#folder-scripts-core) [converters](#folder-scripts-core-converters)

## rate.converter.ts

- Subject: rate
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 15

Blank lines 1

Bytes 750

Definitions 3

Exported 3

Callable 1

Call edges 0

isolated flow 3

Findings no anomalies

readRateOptions:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

asked:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

out:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 65 steps

### Syntax kinds

identifier 31

string 10

string_fragment 10

import_specifier 9

call_expression 7

arguments 7

import_statement 6

import_clause 6

### Once only

program 1

export_statement 1

function_expression 1

formal_parameters 1

required_parameter 1

statement_block 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.209472dd00c1845ca191f76a5e19f4186190ff33715b4b006d3141b8e462f566.generated.txt)

[root](#folder-scripts) [core](#folder-scripts-core) [converters](#folder-scripts-core-converters)

## route.converter.ts

- Subject: route
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 48

Blank lines 4

Bytes 2100

Definitions 13

Exported 8

Callable 3

Call edges 0

isolated flow 13

Findings no anomalies

PNG_SUFFIX:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LOG_SUFFIX:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HOME_STEM:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ROUTE_SEPARATOR:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

STEM_SEPARATOR:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

readCaptureOptions:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

routes:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

outDir:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rooted:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

artifactStem:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

words:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

snapshotFor:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

stem:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 186 steps

### Syntax kinds

identifier 79

property_identifier 32

string 19

string_fragment 19

member_expression 17

call_expression 15

arguments 15

pair 15

### Once only

program 1

union_type 1

literal_type 1

if_statement 1

parenthesized_expression 1

undefined 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.328375600555a98e8500c32ae5e1f26cea0c1637421c9e114a65579a0416b9a3.generated.txt)

[root](#folder-scripts) [core](#folder-scripts-core) [converters](#folder-scripts-core-converters)

## snapshot.converter.ts

- Subject: snapshot
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 30

Blank lines 2

Bytes 1544

Definitions 8

Exported 6

Callable 1

Call edges 0

isolated flow 8

Findings no anomalies

CLICK_PAIR:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CLICK_SEPARATOR:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

readOptions:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

address:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

out:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

log:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

click:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

spot:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 139 steps

### Syntax kinds

identifier 65

property_identifier 21

string 17

string_fragment 17

call_expression 17

arguments 17

binary_expression 11

pair 11

### Once only

program 1

number 1

export_statement 1

function_expression 1

union_type 1

literal_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.9a6b6fef5382e24ec51077f85bd8f56c26a747d892f81af1c8876425f961e60f.generated.txt)

[root](#folder-scripts) [core](#folder-scripts-core) [converters](#folder-scripts-core-converters)

## viewport.converter.ts

- Subject: viewport
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 81

Blank lines 8

Bytes 3288

Definitions 17

Exported 13

Callable 7

Call edges 1

isolated flow 13

leaf flow 3

entry flow 1

Findings no anomalies

isRecord:52
**leaf** · `in 3` · `out 0`
calls: none
called by: [auditOf](48-Anatomy.Project-Scripts#file-scripts-core-converters-viewport-converter-ts), [stringRecordAt](48-Anatomy.Project-Scripts#file-scripts-core-selectors-manifest-selector-ts), [recordOf](48-Anatomy.Project-Scripts#file-scripts-core-selectors-rate-selector-ts)

routeOfPage:34
**leaf** · `in 1` · `out 0`
calls: none
called by: [builtRoutes](48-Anatomy.Project-Scripts#file-scripts-core-loaders-viewport-loader-ts)

shotNameOf:42
**leaf** · `in 1` · `out 0`
calls: none
called by: [auditRoute](48-Anatomy.Project-Scripts#file-scripts-core-coordinators-viewport-coordinator-ts)

auditOf:61
**entry** · `in 0` · `out 1`
calls: [isRecord](48-Anatomy.Project-Scripts#file-scripts-core-converters-viewport-converter-ts)
called by: none

readOptions:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

outDir:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

path:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

name:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FAILING_LISTS:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

textsAt:56
**isolated** · `in 0` · `out 0`
calls: none
called by: none

value:57
**isolated** · `in 0` · `out 0`
calls: none
called by: none

clipped:65
**isolated** · `in 0` · `out 0`
calls: none
called by: none

inputs:66
**isolated** · `in 0` · `out 0`
calls: none
called by: none

overflow:67
**isolated** · `in 0` · `out 0`
calls: none
called by: none

targets:68
**isolated** · `in 0` · `out 0`
calls: none
called by: none

text:69
**isolated** · `in 0` · `out 0`
calls: none
called by: none

hasFinding:87
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 289 steps

### Syntax kinds

identifier 132

string 31

string_fragment 31

property_identifier 29

call_expression 26

arguments 26

binary_expression 26

member_expression 19

### Once only

program 1

undefined 1

as_expression 1

array 1

type_predicate_annotation 1

type_predicate 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.d771fa02b8b2ba3aa939cc5f2380d3a73c662c4db1c08bdb0d0b959b457767dc.generated.txt)

[root](#folder-scripts) [core](#folder-scripts-core)

## coordinators

A **concern** on the **application** layer holding **4** files, **293** lines of code, **60** definitions and **17** call edges.

### Stats

Files 4

Lines of code 293

Blank lines 18

Bytes 13528

Definitions 60

Exported 28

Callable 16

Call edges 17

isolated flow 48

entry flow 9

leaf flow 2

relay flow 1

Findings no anomalies

the folder's walk 1142 steps

### Files

[closure.coordinator.ts](#file-scripts-core-coordinators-closure-coordinator-ts)

- Subject: closure
- Concern: coordinator
- Layer: application
- 37 lines of code
- 6 definitions
- 3 call edges

[route.coordinator.ts](#file-scripts-core-coordinators-route-coordinator-ts)

- Subject: route
- Concern: coordinator
- Layer: application
- 90 lines of code
- 22 definitions
- 5 call edges

[snapshot.coordinator.ts](#file-scripts-core-coordinators-snapshot-coordinator-ts)

- Subject: snapshot
- Concern: coordinator
- Layer: application
- 61 lines of code
- 13 definitions
- 3 call edges

[viewport.coordinator.ts](#file-scripts-core-coordinators-viewport-coordinator-ts)

- Subject: viewport
- Concern: coordinator
- Layer: application
- 105 lines of code
- 19 definitions
- 6 call edges

[root](#folder-scripts) [core](#folder-scripts-core) [coordinators](#folder-scripts-core-coordinators)

## closure.coordinator.ts

- Subject: closure
- Concern: coordinator
- Layer: application

### Stats

Files 1

Lines of code 37

Blank lines 2

Bytes 1800

Definitions 6

Exported 6

Callable 2

Call edges 3

isolated flow 5

entry flow 1

Findings no anomalies

buildClosureGraph:11
**entry** · `in 0` · `out 3`
calls: [collectGlobEdges](48-Anatomy.Project-Scripts#file-scripts-core-analyzers-barrel-analyzer-ts), [collectExternalConsumers](48-Anatomy.Project-Scripts#file-scripts-core-analyzers-export-analyzer-ts), [foldDeltas](48-Anatomy.Project-Scripts#file-scripts-core-converters-closure-converter-ts)
called by: none

files:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

targets:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

deltas:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

exports:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

graphCounts:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 142 steps

### Syntax kinds

identifier 56

property_identifier 37

member_expression 25

pair 13

call_expression 11

arguments 11

import_specifier 10

string 10

### Once only

program 1

unary_expression 1

binary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.61188e0e26369eacdb8e5117cd020c95534a685e252396a3b94c1afabe0befbe.generated.txt)

[root](#folder-scripts) [core](#folder-scripts-core) [coordinators](#folder-scripts-core-coordinators)

## route.coordinator.ts

- Subject: route
- Concern: coordinator
- Layer: application

### Stats

Files 1

Lines of code 90

Blank lines 7

Bytes 3962

Definitions 22

Exported 7

Callable 7

Call edges 5

isolated flow 18

entry flow 3

leaf flow 1

Findings no anomalies

captureEach:46
**leaf** · `in 1` · `out 0`
calls: none
called by: [captureWhenListening](48-Anatomy.Project-Scripts#file-scripts-core-coordinators-route-coordinator-ts)

captureWhenListening:54
**entry** · `in 0` · `out 3`
calls: [listeningAfter](48-Anatomy.Project-Scripts#file-scripts-configuration-strings-route-strings-ts), [neverListened](48-Anatomy.Project-Scripts#file-scripts-configuration-strings-route-strings-ts), [captureEach](48-Anatomy.Project-Scripts#file-scripts-core-coordinators-route-coordinator-ts)
called by: none

stopServer:69
**entry** · `in 0` · `out 1`
calls: [portStillHeld](48-Anatomy.Project-Scripts#file-scripts-configuration-strings-route-strings-ts)
called by: none

captureRoutes:81
**entry** · `in 0` · `out 1`
calls: [portHeld](48-Anatomy.Project-Scripts#file-scripts-configuration-strings-route-strings-ts)
called by: none

WINDOWS:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

VITE_CONFIG:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SERVER_LOG:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

startServer:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

output:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

collect:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

awaitListening:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

elapsed:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

earlier:48
**isolated** · `in 0` · `out 0`
calls: none
called by: none

written:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ at, port }:59
**isolated** · `in 0` · `out 0`
calls: none
called by: none

listening:60
**isolated** · `in 0` · `out 0`
calls: none
called by: none

port:82
**isolated** · `in 0` · `out 0`
calls: none
called by: none

held:83
**isolated** · `in 0` · `out 0`
calls: none
called by: none

at:89
**isolated** · `in 0` · `out 0`
calls: none
called by: none

server:90
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[outcome]: 91

**isolated** · `in 0` · `out 0`
calls: none
called by: none

released:92
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 366 steps

### Syntax kinds

identifier 159

property_identifier 42

arguments 40

call_expression 39

member_expression 36

string 30

string_fragment 29

lexical_declaration 24

### Once only

program 1

array_type 1

union_type 1

literal_type 1

object_type 1

object_pattern 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.076fa8d56c993a40f4cad94c8e04a492ec489e0bc5d1cdc2ead9f3e3b4d45718.generated.txt)

[root](#folder-scripts) [core](#folder-scripts-core) [coordinators](#folder-scripts-core-coordinators)

## snapshot.coordinator.ts

- Subject: snapshot
- Concern: coordinator
- Layer: application

### Stats

Files 1

Lines of code 61

Blank lines 4

Bytes 2936

Definitions 13

Exported 7

Callable 3

Call edges 3

isolated flow 10

entry flow 2

relay flow 1

Findings no anomalies

settleAndClick:13
**relay** · `in 1` · `out 1`
calls: [clickedLine](48-Anatomy.Project-Scripts#file-scripts-configuration-strings-snapshot-strings-ts)
called by: [captureThrough](48-Anatomy.Project-Scripts#file-scripts-core-coordinators-snapshot-coordinator-ts)

captureThrough:27
**entry** · `in 0` · `out 1`
calls: [settleAndClick](48-Anatomy.Project-Scripts#file-scripts-core-coordinators-snapshot-coordinator-ts)
called by: none

capturePage:45
**entry** · `in 0` · `out 1`
calls: [writeArtifacts](48-Anatomy.Project-Scripts#file-scripts-core-persistence-snapshot-persistence-ts)
called by: none

HERE:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[x = 0, y = 0]: 19

**isolated** · `in 0` · `out 0`
calls: none
called by: none

spot:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ data }:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

profile:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

child:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

endpoint:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

session:59
**isolated** · `in 0` · `out 0`
calls: none
called by: none

data:60
**isolated** · `in 0` · `out 0`
calls: none
called by: none

records:61
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 246 steps

### Syntax kinds

identifier 101

property_identifier 46

member_expression 32

call_expression 27

arguments 27

string 24

string_fragment 22

await_expression 14

### Once only

program 1

array_pattern 1

object_pattern 1

shorthand_property_identifier_pattern 1

ternary_expression 1

unary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.05760117dbda88582ee6ea9c94b26df6ccca027db95cb99584358e70a3c33481.generated.txt)

[root](#folder-scripts) [core](#folder-scripts-core) [coordinators](#folder-scripts-core-coordinators)

## viewport.coordinator.ts

- Subject: viewport
- Concern: coordinator
- Layer: application

### Stats

Files 1

Lines of code 105

Blank lines 5

Bytes 4830

Definitions 19

Exported 8

Callable 4

Call edges 6

isolated flow 15

entry flow 3

leaf flow 1

Findings no anomalies

emulatePhone:24
**leaf** · `in 1` · `out 0`
calls: none
called by: [auditRoutes](48-Anatomy.Project-Scripts#file-scripts-core-coordinators-viewport-coordinator-ts)

auditRoutes:77
**entry** · `in 0` · `out 3`
calls: [summaryLine](48-Anatomy.Project-Scripts#file-scripts-configuration-strings-viewport-strings-ts), [emulatePhone](48-Anatomy.Project-Scripts#file-scripts-core-coordinators-viewport-coordinator-ts), [writeReport](48-Anatomy.Project-Scripts#file-scripts-core-persistence-viewport-persistence-ts)
called by: none

auditRoute:40
**entry** · `in 0` · `out 2`
calls: [shotNameOf](48-Anatomy.Project-Scripts#file-scripts-core-converters-viewport-converter-ts), [writeShot](48-Anatomy.Project-Scripts#file-scripts-core-persistence-viewport-persistence-ts)
called by: none

auditInSequence:63
**entry** · `in 0` · `out 1`
calls: [resultLines](48-Anatomy.Project-Scripts#file-scripts-core-formatters-viewport-formatter-ts)
called by: none

AUDIT_EXPRESSION:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SCROLL_EXPRESSION:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

reply:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ result }:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

audit:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ data }:55
**isolated** · `in 0` · `out 0`
calls: none
called by: none

done:70
**isolated** · `in 0` · `out 0`
calls: none
called by: none

result:71
**isolated** · `in 0` · `out 0`
calls: none
called by: none

site:83
**isolated** · `in 0` · `out 0`
calls: none
called by: none

profile:84
**isolated** · `in 0` · `out 0`
calls: none
called by: none

child:85
**isolated** · `in 0` · `out 0`
calls: none
called by: none

endpoint:93
**isolated** · `in 0` · `out 0`
calls: none
called by: none

session:98
**isolated** · `in 0` · `out 0`
calls: none
called by: none

results:100
**isolated** · `in 0` · `out 0`
calls: none
called by: none

failing:103
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 388 steps

### Syntax kinds

identifier 170

property_identifier 57

arguments 40

call_expression 38

member_expression 38

import_specifier 29

string 27

string_fragment 27

### Once only

program 1

ternary_expression 1

subscript_expression 1

spread_element 1

export_statement 1

try_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.f29b1bad6773bc32ced7d6ec3cb24f3fe0fdc160366dc7b8de63174d1b0d8f7f.generated.txt)

[root](#folder-scripts) [core](#folder-scripts-core)

## formatters

A **concern** on the **processing** layer holding **3** files, **117** lines of code, **32** definitions and **7** call edges.

### Stats

Files 3

Lines of code 117

Blank lines 13

Bytes 4904

Definitions 32

Exported 19

Callable 10

Call edges 7

isolated flow 26

leaf flow 3

relay flow 2

entry flow 1

Findings no anomalies

the folder's walk 513 steps

### Files

[rate.formatter.ts](#file-scripts-core-formatters-rate-formatter-ts)

- Subject: rate
- Concern: formatter
- Layer: processing
- 56 lines of code
- 14 definitions
- 6 call edges

[snapshot.formatter.ts](#file-scripts-core-formatters-snapshot-formatter-ts)

- Subject: snapshot
- Concern: formatter
- Layer: processing
- 23 lines of code
- 8 definitions
- 0 call edges

[viewport.formatter.ts](#file-scripts-core-formatters-viewport-formatter-ts)

- Subject: viewport
- Concern: formatter
- Layer: processing
- 38 lines of code
- 10 definitions
- 1 call edges

[root](#folder-scripts) [core](#folder-scripts-core) [formatters](#folder-scripts-core-formatters)

## rate.formatter.ts

- Subject: rate
- Concern: formatter
- Layer: processing

### Stats

Files 1

Lines of code 56

Blank lines 6

Bytes 2243

Definitions 14

Exported 3

Callable 5

Call edges 6

isolated flow 11

entry flow 1

leaf flow 1

relay flow 1

Findings no anomalies

sourceLines:37
**relay** · `in 1` · `out 3`
calls: [countedLine](48-Anatomy.Project-Scripts#file-scripts-configuration-strings-rate-strings-ts), [holdingLine](48-Anatomy.Project-Scripts#file-scripts-configuration-strings-rate-strings-ts), [sourceLine](48-Anatomy.Project-Scripts#file-scripts-configuration-strings-rate-strings-ts)
called by: [formatReport](48-Anatomy.Project-Scripts#file-scripts-core-formatters-rate-formatter-ts)

euro:24
**leaf** · `in 1` · `out 0`
calls: none
called by: [formatReport](48-Anatomy.Project-Scripts#file-scripts-core-formatters-rate-formatter-ts)

formatReport:49
**entry** · `in 0` · `out 3`
calls: [rateColumnNote](48-Anatomy.Project-Scripts#file-scripts-configuration-strings-rate-strings-ts), [euro](48-Anatomy.Project-Scripts#file-scripts-core-formatters-rate-formatter-ts), [sourceLines](48-Anatomy.Project-Scripts#file-scripts-core-formatters-rate-formatter-ts)
called by: none

RATE_DIVIDER:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TABLE_DIVIDER:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CELL:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

dayOf:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

groupRow:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

cells:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

position:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

dates:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

first:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

last:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rated:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 232 steps

### Syntax kinds

identifier 105

member_expression 34

property_identifier 34

arguments 22

call_expression 21

import_specifier 15

string 15

lexical_declaration 14

### Once only

program 1

new_expression 1

array_type 1

subscript_expression 1

unary_expression 1

parenthesized_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.251ed902e2461a164c443dd258b5dfe0460ababc979f35d8aca9e88f4e7beb47.generated.txt)

[root](#folder-scripts) [core](#folder-scripts-core) [formatters](#folder-scripts-core-formatters)

## snapshot.formatter.ts

- Subject: snapshot
- Concern: formatter
- Layer: processing

### Stats

Files 1

Lines of code 23

Blank lines 2

Bytes 931

Definitions 8

Exported 7

Callable 1

Call edges 0

isolated flow 7

leaf flow 1

Findings no anomalies

logLines:8
**leaf** · `in 1` · `out 0`
calls: none
called by: [writeArtifacts](48-Anatomy.Project-Scripts#file-scripts-core-persistence-snapshot-persistence-ts)

Tally:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tally:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

key:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

held:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rows:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

times:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

where:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 96 steps

### Syntax kinds

identifier 34

property_identifier 23

member_expression 20

template_substitution 10

string_fragment 8

lexical_declaration 7

variable_declarator 7

arguments 7

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

interface_declaration 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.d3367abc24f0175c81f4e7ceb6618df20d64754f0b774bdf4275cf8124f13b6c.generated.txt)

[root](#folder-scripts) [core](#folder-scripts-core) [formatters](#folder-scripts-core-formatters)

## viewport.formatter.ts

- Subject: viewport
- Concern: formatter
- Layer: processing

### Stats

Files 1

Lines of code 38

Blank lines 5

Bytes 1730

Definitions 10

Exported 9

Callable 4

Call edges 1

isolated flow 8

leaf flow 1

relay flow 1

Findings no anomalies

resultLines:13
**relay** · `in 1` · `out 1`
calls: [routeHeading](48-Anatomy.Project-Scripts#file-scripts-configuration-strings-viewport-strings-ts)
called by: [auditInSequence](48-Anatomy.Project-Scripts#file-scripts-core-coordinators-viewport-coordinator-ts)

reportJson:23
**leaf** · `in 1` · `out 0`
calls: none
called by: [writeReport](48-Anatomy.Project-Scripts#file-scripts-core-persistence-viewport-persistence-ts)

FINDING_KEYS:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ audit }:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sections:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sideways:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

body:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

scrollExpression:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

auditExpression:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

helpers:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 185 steps

### Syntax kinds

identifier 78

type_annotation 17

member_expression 17

property_identifier 17

string_fragment 16

call_expression 16

arguments 16

required_parameter 15

### Once only

program 1

as_expression 1

array 1

object_pattern 1

shorthand_property_identifier_pattern 1

parenthesized_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.9ecbfb926a94d69804dccd3cf7d0f2c5ba9366bb0611c23776e2c466faa033dd.generated.txt)

[root](#folder-scripts) [core](#folder-scripts-core)

## loaders

A **concern** on the **infrastructure** layer holding **6** files, **78** lines of code, **11** definitions and **2** call edges.

### Stats

Files 6

Lines of code 78

Blank lines 8

Bytes 3879

Definitions 11

Exported 9

Callable 8

Call edges 2

isolated flow 6

leaf flow 3

entry flow 2

Findings no anomalies

the folder's walk 378 steps

### Files

[manifest.loader.ts](#file-scripts-core-loaders-manifest-loader-ts)

- Subject: manifest
- Concern: loader
- Layer: infrastructure
- 6 lines of code
- 1 definitions
- 0 call edges

[nginx.loader.ts](#file-scripts-core-loaders-nginx-loader-ts)

- Subject: nginx
- Concern: loader
- Layer: infrastructure
- 17 lines of code
- 3 definitions
- 1 call edges

[report.loader.ts](#file-scripts-core-loaders-report-loader-ts)

- Subject: report
- Concern: loader
- Layer: infrastructure
- 4 lines of code
- 1 definitions
- 0 call edges

[server.loader.ts](#file-scripts-core-loaders-server-loader-ts)

- Subject: server
- Concern: loader
- Layer: infrastructure
- 11 lines of code
- 2 definitions
- 0 call edges

[source.loader.ts](#file-scripts-core-loaders-source-loader-ts)

- Subject: source
- Concern: loader
- Layer: infrastructure
- 29 lines of code
- 3 definitions
- 0 call edges

[viewport.loader.ts](#file-scripts-core-loaders-viewport-loader-ts)

- Subject: viewport
- Concern: loader
- Layer: infrastructure
- 11 lines of code
- 1 definitions
- 1 call edges

[root](#folder-scripts) [core](#folder-scripts-core) [loaders](#folder-scripts-core-loaders)

## manifest.loader.ts

- Subject: manifest
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 6

Blank lines 1

Bytes 297

Definitions 1

Exported 1

Callable 1

Call edges 0

leaf flow 1

Findings no anomalies

manifestOf:5
**leaf** · `in 1` · `out 0`
calls: none
called by: [dependentMembers](48-Anatomy.Project-Scripts#file-scripts-core-analyzers-export-analyzer-ts)

the file's walk 23 steps

### Syntax kinds

identifier 11

string 4

string_fragment 4

import_statement 3

import_clause 3

named_imports 3

import_specifier 3

call_expression 3

### Once only

program 1

export_statement 1

lexical_declaration 1

variable_declarator 1

function_expression 1

formal_parameters 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.44930a88ca3a50740782e2c884baeebc156e54cb74ee9ab838c5027e718356b0.generated.txt)

[root](#folder-scripts) [core](#folder-scripts-core) [loaders](#folder-scripts-core-loaders)

## nginx.loader.ts

- Subject: nginx
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 17

Blank lines 2

Bytes 939

Definitions 3

Exported 1

Callable 2

Call edges 1

entry flow 1

isolated flow 1

leaf flow 1

Findings no anomalies

filesUnder:8
**leaf** · `in 1` · `out 0`
calls: none
called by: [serverConfigFiles](48-Anatomy.Project-Scripts#file-scripts-core-loaders-nginx-loader-ts)

serverConfigFiles:15
**entry** · `in 0` · `out 1`
calls: [filesUnder](48-Anatomy.Project-Scripts#file-scripts-core-loaders-nginx-loader-ts)
called by: none

full:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 92 steps

### Syntax kinds

identifier 39

call_expression 14

arguments 14

import_specifier 10

property_identifier 9

string 8

string_fragment 8

import_statement 6

### Once only

program 1

true 1

ternary_expression 1

array 1

export_statement 1

type_identifier 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.4e14149268e0aa34afbcf5c841c81bdd9f11471c843b2a2116cbc9531774f26c.generated.txt)

[root](#folder-scripts) [core](#folder-scripts-core) [loaders](#folder-scripts-core-loaders)

## report.loader.ts

- Subject: report
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 4

Blank lines 1

Bytes 200

Definitions 1

Exported 1

Callable 1

Call edges 0

isolated flow 1

Findings no anomalies

reportAt:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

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

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.bb38d6e922d213f3e0026443b305d3c8ad8308ea5fdc02049925b72db777e692.generated.txt)

[root](#folder-scripts) [core](#folder-scripts-core) [loaders](#folder-scripts-core-loaders)

## server.loader.ts

- Subject: server
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 11

Blank lines 1

Bytes 574

Definitions 2

Exported 2

Callable 1

Call edges 0

isolated flow 2

Findings no anomalies

buildConfigFiles:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

root:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 58 steps

### Syntax kinds

identifier 23

call_expression 9

arguments 9

property_identifier 7

member_expression 6

import_specifier 5

string 5

string_fragment 5

### Once only

program 1

export_statement 1

function_expression 1

type_annotation 1

array_type 1

predefined_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.8887e24d461889797b404fb1ebbd9c432c3cb85bd9ca1ad5c1ef0ec0a1310433.generated.txt)

[root](#folder-scripts) [core](#folder-scripts-core) [loaders](#folder-scripts-core-loaders)

## source.loader.ts

- Subject: source
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 29

Blank lines 2

Bytes 1385

Definitions 3

Exported 3

Callable 2

Call edges 0

isolated flow 2

leaf flow 1

Findings no anomalies

sourceFilesUnder:7
**leaf** · `in 1` · `out 0`
calls: none
called by: [consumerFiles](48-Anatomy.Project-Scripts#file-scripts-core-analyzers-export-analyzer-ts)

includedFilesUnder:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

path:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 132 steps

### Syntax kinds

identifier 59

call_expression 20

arguments 20

property_identifier 13

member_expression 12

import_specifier 9

required_parameter 7

type_annotation 6

### Once only

program 1

generic_type 1

type_identifier 1

type_arguments 1

object 1

pair 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.b6f403548741b0ac324e79f6d6267c0f94b02bf0cdb195cbbb0f40106a8ee906.generated.txt)

[root](#folder-scripts) [core](#folder-scripts-core) [loaders](#folder-scripts-core-loaders)

## viewport.loader.ts

- Subject: viewport
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 11

Blank lines 1

Bytes 484

Definitions 1

Exported 1

Callable 1

Call edges 1

entry flow 1

Findings no anomalies

builtRoutes:4
**entry** · `in 0` · `out 1`
calls: [routeOfPage](48-Anatomy.Project-Scripts#file-scripts-core-converters-viewport-converter-ts)
called by: none

the file's walk 51 steps

### Syntax kinds

identifier 21

call_expression 8

arguments 8

required_parameter 5

property_identifier 5

formal_parameters 4

member_expression 4

import_specifier 3

### Once only

program 1

export_statement 1

lexical_declaration 1

variable_declarator 1

function_expression 1

readonly_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.481b3d0d81b2afbbc32ecc77cc6544110721699a0b3e8f04ed560f885a7e9566.generated.txt)

[root](#folder-scripts) [core](#folder-scripts-core)

## persistence

A **concern** on the **infrastructure** layer holding **3** files, **53** lines of code, **7** definitions and **4** call edges.

### Stats

Files 3

Lines of code 53

Blank lines 6

Bytes 2395

Definitions 7

Exported 5

Callable 4

Call edges 4

isolated flow 4

relay flow 2

leaf flow 1

Findings no anomalies

the folder's walk 189 steps

### Files

[report.persistence.ts](#file-scripts-core-persistence-report-persistence-ts)

- Subject: report
- Concern: persistence
- Layer: infrastructure
- 7 lines of code
- 1 definitions
- 0 call edges

[snapshot.persistence.ts](#file-scripts-core-persistence-snapshot-persistence-ts)

- Subject: snapshot
- Concern: persistence
- Layer: infrastructure
- 30 lines of code
- 2 definitions
- 3 call edges

[viewport.persistence.ts](#file-scripts-core-persistence-viewport-persistence-ts)

- Subject: viewport
- Concern: persistence
- Layer: infrastructure
- 16 lines of code
- 4 definitions
- 1 call edges

[root](#folder-scripts) [core](#folder-scripts-core) [persistence](#folder-scripts-core-persistence)

## report.persistence.ts

- Subject: report
- Concern: persistence
- Layer: infrastructure

### Stats

Files 1

Lines of code 7

Blank lines 1

Bytes 347

Definitions 1

Exported 1

Callable 1

Call edges 0

isolated flow 1

Findings no anomalies

persistReport:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 26 steps

### Syntax kinds

identifier 13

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

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.4c8a3a114fbebec08a642d17858b2d4cc1e2eb9cb57d40b9f8cb8bddf71b2729.generated.txt)

[root](#folder-scripts) [core](#folder-scripts-core) [persistence](#folder-scripts-core-persistence)

## snapshot.persistence.ts

- Subject: snapshot
- Concern: persistence
- Layer: infrastructure

### Stats

Files 1

Lines of code 30

Blank lines 2

Bytes 1181

Definitions 2

Exported 1

Callable 1

Call edges 3

isolated flow 1

relay flow 1

Findings no anomalies

writeArtifacts:12
**relay** · `in 1` · `out 3`
calls: [logWritten](48-Anatomy.Project-Scripts#file-scripts-configuration-strings-snapshot-strings-ts), [shotWritten](48-Anatomy.Project-Scripts#file-scripts-configuration-strings-snapshot-strings-ts), [logLines](48-Anatomy.Project-Scripts#file-scripts-core-formatters-snapshot-formatter-ts)
called by: [capturePage](48-Anatomy.Project-Scripts#file-scripts-core-coordinators-snapshot-coordinator-ts)

PNG_BASE64:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 93 steps

### Syntax kinds

identifier 40

property_identifier 17

member_expression 16

call_expression 11

arguments 11

import_specifier 9

string 9

string_fragment 9

### Once only

program 1

export_statement 1

function_expression 1

formal_parameters 1

readonly_type 1

array_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.d6b9782b7c08737f34a647acc966f0e99fe8a48fae48cee6758f89d8ac510884.generated.txt)

[root](#folder-scripts) [core](#folder-scripts-core) [persistence](#folder-scripts-core-persistence)

## viewport.persistence.ts

- Subject: viewport
- Concern: persistence
- Layer: infrastructure

### Stats

Files 1

Lines of code 16

Blank lines 3

Bytes 867

Definitions 4

Exported 3

Callable 2

Call edges 1

isolated flow 2

leaf flow 1

relay flow 1

Findings no anomalies

writeReport:15
**relay** · `in 1` · `out 1`
calls: [reportJson](48-Anatomy.Project-Scripts#file-scripts-core-formatters-viewport-formatter-ts)
called by: [auditRoutes](48-Anatomy.Project-Scripts#file-scripts-core-coordinators-viewport-coordinator-ts)

writeShot:11
**leaf** · `in 1` · `out 0`
calls: none
called by: [auditRoute](48-Anatomy.Project-Scripts#file-scripts-core-coordinators-viewport-coordinator-ts)

PNG_BASE64:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

path:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 70 steps

### Syntax kinds

identifier 36

string 8

string_fragment 8

call_expression 8

arguments 8

import_statement 7

import_clause 7

type_annotation 7

### Once only

program 1

readonly_type 1

array_type 1

type_identifier 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.1d000f07b2d67e4eec2ea0fadf5d4b9cac5e34c576975bf1999f45678f8dca2d.generated.txt)

[root](#folder-scripts) [core](#folder-scripts-core)

## predicates

A **concern** on the **infrastructure** layer holding **1** file, **20** lines of code, **6** definitions and **3** call edges.

### Stats

Files 1

Lines of code 20

Blank lines 4

Bytes 831

Definitions 6

Exported 2

Callable 3

Call edges 3

isolated flow 3

relay flow 2

leaf flow 1

Findings no anomalies

the folder's walk 81 steps

### Files

[closure.predicate.ts](#file-scripts-core-predicates-closure-predicate-ts)

- Subject: closure
- Concern: predicate
- Layer: infrastructure
- 20 lines of code
- 6 definitions
- 3 call edges

[root](#folder-scripts) [core](#folder-scripts-core) [predicates](#folder-scripts-core-predicates)

## closure.predicate.ts

- Subject: closure
- Concern: predicate
- Layer: infrastructure

### Stats

Files 1

Lines of code 20

Blank lines 4

Bytes 831

Definitions 6

Exported 2

Callable 3

Call edges 3

isolated flow 3

relay flow 2

leaf flow 1

Findings no anomalies

isRegisterCall:14
**relay** · `in 2` · `out 1`
calls: [opensVerb](48-Anatomy.Project-Scripts#file-scripts-core-predicates-closure-predicate-ts)
called by: [callDelta](48-Anatomy.Project-Scripts#file-scripts-core-converters-closure-converter-ts), [isConsumerCall](48-Anatomy.Project-Scripts#file-scripts-core-predicates-closure-predicate-ts)

opensVerb:6
**leaf** · `in 2` · `out 0`
calls: none
called by: [isConsumerCall](48-Anatomy.Project-Scripts#file-scripts-core-predicates-closure-predicate-ts), [isRegisterCall](48-Anatomy.Project-Scripts#file-scripts-core-predicates-closure-predicate-ts)

isConsumerCall:18
**relay** · `in 1` · `out 2`
calls: [isRegisterCall](48-Anatomy.Project-Scripts#file-scripts-core-predicates-closure-predicate-ts), [opensVerb](48-Anatomy.Project-Scripts#file-scripts-core-predicates-closure-predicate-ts)
called by: [callDelta](48-Anatomy.Project-Scripts#file-scripts-core-converters-closure-converter-ts)

UPPER_FIRST:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

UPPER_LAST:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

code:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 81 steps

### Syntax kinds

identifier 38

binary_expression 8

type_annotation 7

predefined_type 7

call_expression 7

member_expression 7

property_identifier 7

arguments 7

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

string 1

string_fragment 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.57917bb8ace11e0c7abc398a21adc96098396ab97652c8f4e4b26f53e4fc8caa.generated.txt)

[root](#folder-scripts) [core](#folder-scripts-core)

## probes

A **concern** on the **operations** layer holding **1** file, **191** lines of code, **49** definitions and **2** call edges.

### Stats

Files 1

Lines of code 191

Blank lines 13

Bytes 7985

Definitions 49

Exported 49

Callable 14

Call edges 2

isolated flow 46

entry flow 2

leaf flow 1

Findings no anomalies

the folder's walk 881 steps

### Files

[viewport.probe.ts](#file-scripts-core-probes-viewport-probe-ts)

- Subject: viewport
- Concern: probe
- Layer: operations
- 191 lines of code
- 49 definitions
- 2 call edges

[root](#folder-scripts) [core](#folder-scripts-core) [probes](#folder-scripts-core-probes)

## viewport.probe.ts

- Subject: viewport
- Concern: probe
- Layer: operations

### Stats

Files 1

Lines of code 191

Blank lines 13

Bytes 7985

Definitions 49

Exported 49

Callable 14

Call edges 2

isolated flow 46

entry flow 2

leaf flow 1

Findings no anomalies

pause:175
**leaf** · `in 2` · `out 0`
calls: none
called by: [scrollThrough](48-Anatomy.Project-Scripts#file-scripts-core-probes-viewport-probe-ts), [visit](48-Anatomy.Project-Scripts#file-scripts-core-probes-viewport-probe-ts)

scrollThrough:172
**entry** · `in 0` · `out 1`
calls: [pause](48-Anatomy.Project-Scripts#file-scripts-core-probes-viewport-probe-ts)
called by: none

visit:179
**entry** · `in 0` · `out 1`
calls: [pause](48-Anatomy.Project-Scripts#file-scripts-core-probes-viewport-probe-ts)
called by: none

pixelsOf:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

unit:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

describeElement:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

classes:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

id:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

countedEntries:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tally:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

isAuditable:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

escapesScreen:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

right:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parent:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

frame:48
**isolated** · `in 0` · `out 0`
calls: none
called by: none

scrolls:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

widestDescendant:57
**isolated** · `in 0` · `out 0`
calls: none
called by: none

widestRight:59
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ right }:61
**isolated** · `in 0` · `out 0`
calls: none
called by: none

clippedEntry:70
**isolated** · `in 0` · `out 0`
calls: none
called by: none

style:76
**isolated** · `in 0` · `out 0`
calls: none
called by: none

hidesExtra:77
**isolated** · `in 0` · `out 0`
calls: none
called by: none

widest:81
**isolated** · `in 0` · `out 0`
calls: none
called by: none

cause:82
**isolated** · `in 0` · `out 0`
calls: none
called by: none

smallTextEntry:86
**isolated** · `in 0` · `out 0`
calls: none
called by: none

size:92
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ownText:93
**isolated** · `in 0` · `out 0`
calls: none
called by: none

drawn:96
**isolated** · `in 0` · `out 0`
calls: none
called by: none

layoutFindings:100
**isolated** · `in 0` · `out 0`
calls: none
called by: none

escaping:105
**isolated** · `in 0` · `out 0`
calls: none
called by: none

clipped:106
**isolated** · `in 0` · `out 0`
calls: none
called by: none

text:107
**isolated** · `in 0` · `out 0`
calls: none
called by: none

shown:108
**isolated** · `in 0` · `out 0`
calls: none
called by: none

cut:115
**isolated** · `in 0` · `out 0`
calls: none
called by: none

overflow:120
**isolated** · `in 0` · `out 0`
calls: none
called by: none

controlFindings:127
**isolated** · `in 0` · `out 0`
calls: none
called by: none

inputs:132
**isolated** · `in 0` · `out 0`
calls: none
called by: none

targets:140
**isolated** · `in 0` · `out 0`
calls: none
called by: none

inline:142
**isolated** · `in 0` · `out 0`
calls: none
called by: none

box:144
**isolated** · `in 0` · `out 0`
calls: none
called by: none

small:145
**isolated** · `in 0` · `out 0`
calls: none
called by: none

auditPage:155
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rootScrolls:161
**isolated** · `in 0` · `out 0`
calls: none
called by: none

layout:162
**isolated** · `in 0` · `out 0`
calls: none
called by: none

controls:163
**isolated** · `in 0` · `out 0`
calls: none
called by: none

root:173
**isolated** · `in 0` · `out 0`
calls: none
called by: none

step:174
**isolated** · `in 0` · `out 0`
calls: none
called by: none

stops:188
**isolated** · `in 0` · `out 0`
calls: none
called by: none

VIEWPORT_PROBE:193
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 881 steps

### Syntax kinds

identifier 355

property_identifier 159

member_expression 153

arguments 87

call_expression 85

binary_expression 63

lexical_declaration 56

variable_declarator 56

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

array_pattern 1

for_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.1ebbb63f5c7d816e420c519cae638d9c19ef67fac2d5a727f796e949733bb1fd.generated.txt)

[root](#folder-scripts) [core](#folder-scripts-core)

## resolvers

A **concern** on the **infrastructure** layer holding **2** files, **176** lines of code, **40** definitions and **13** call edges.

### Stats

Files 2

Lines of code 176

Blank lines 14

Bytes 7002

Definitions 40

Exported 20

Callable 13

Call edges 13

isolated flow 29

relay flow 5

leaf flow 4

entry flow 2

Findings no anomalies

the folder's walk 741 steps

### Files

[pattern.resolver.ts](#file-scripts-core-resolvers-pattern-resolver-ts)

- Subject: pattern
- Concern: resolver
- Layer: infrastructure
- 66 lines of code
- 12 definitions
- 8 call edges

[specifier.resolver.ts](#file-scripts-core-resolvers-specifier-resolver-ts)

- Subject: specifier
- Concern: resolver
- Layer: infrastructure
- 110 lines of code
- 28 definitions
- 5 call edges

[root](#folder-scripts) [core](#folder-scripts-core) [resolvers](#folder-scripts-core-resolvers)

## pattern.resolver.ts

- Subject: pattern
- Concern: resolver
- Layer: infrastructure

### Stats

Files 1

Lines of code 66

Blank lines 6

Bytes 2770

Definitions 12

Exported 6

Callable 6

Call edges 8

isolated flow 7

relay flow 3

leaf flow 2

Findings no anomalies

expandPattern:58
**relay** · `in 3` · `out 4`
calls: [entriesIn](48-Anatomy.Project-Scripts#file-scripts-core-resolvers-pattern-resolver-ts), [expandDeep](48-Anatomy.Project-Scripts#file-scripts-core-resolvers-pattern-resolver-ts), [expandMatch](48-Anatomy.Project-Scripts#file-scripts-core-resolvers-pattern-resolver-ts), [segmentMatches](48-Anatomy.Project-Scripts#file-scripts-core-resolvers-pattern-resolver-ts)
called by: [expandDeep](48-Anatomy.Project-Scripts#file-scripts-core-resolvers-pattern-resolver-ts), [expandDeep](48-Anatomy.Project-Scripts#file-scripts-core-resolvers-pattern-resolver-ts), [expandMatch](48-Anatomy.Project-Scripts#file-scripts-core-resolvers-pattern-resolver-ts)

entriesIn:36
**leaf** · `in 2` · `out 0`
calls: none
called by: [expandDeep](48-Anatomy.Project-Scripts#file-scripts-core-resolvers-pattern-resolver-ts), [expandPattern](48-Anatomy.Project-Scripts#file-scripts-core-resolvers-pattern-resolver-ts)

expandDeep:48
**relay** · `in 1` · `out 3`
calls: [entriesIn](48-Anatomy.Project-Scripts#file-scripts-core-resolvers-pattern-resolver-ts), [expandPattern](48-Anatomy.Project-Scripts#file-scripts-core-resolvers-pattern-resolver-ts), [expandPattern](48-Anatomy.Project-Scripts#file-scripts-core-resolvers-pattern-resolver-ts)
called by: [expandPattern](48-Anatomy.Project-Scripts#file-scripts-core-resolvers-pattern-resolver-ts)

expandMatch:40
**relay** · `in 1` · `out 1`
calls: [expandPattern](48-Anatomy.Project-Scripts#file-scripts-core-resolvers-pattern-resolver-ts)
called by: [expandPattern](48-Anatomy.Project-Scripts#file-scripts-core-resolvers-pattern-resolver-ts)

segmentMatches:20
**leaf** · `in 1` · `out 0`
calls: none
called by: [expandPattern](48-Anatomy.Project-Scripts#file-scripts-core-resolvers-pattern-resolver-ts)

stepScan:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

patternChar:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

at:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

next:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tail:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

isDir:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rest]:62
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 309 steps

### Syntax kinds

identifier 140

property_identifier 43

member_expression 31

call_expression 29

arguments 29

binary_expression 23

type_annotation 20

required_parameter 18

### Once only

program 1

union_type 1

literal_type 1

undefined 1

false 1

assignment_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.c85cb61c6140472c38216552976cb3111c59f769017f4d389b0e252ae1a9770d.generated.txt)

[root](#folder-scripts) [core](#folder-scripts-core) [resolvers](#folder-scripts-core-resolvers)

## specifier.resolver.ts

- Subject: specifier
- Concern: resolver
- Layer: infrastructure

### Stats

Files 1

Lines of code 110

Blank lines 8

Bytes 4232

Definitions 28

Exported 14

Callable 7

Call edges 5

isolated flow 22

entry flow 2

leaf flow 2

relay flow 2

Findings no anomalies

anchorPackageSpecifier:70
**relay** · `in 1` · `out 2`
calls: [exportTargetOf](48-Anatomy.Project-Scripts#file-scripts-core-resolvers-specifier-resolver-ts), [exportPatternsOf](48-Anatomy.Project-Scripts#file-scripts-core-selectors-manifest-selector-ts)
called by: [anchorSpecifier](48-Anatomy.Project-Scripts#file-scripts-core-resolvers-specifier-resolver-ts)

resolveSelfImport:41
**relay** · `in 1` · `out 1`
calls: [relativeSpecifier](48-Anatomy.Project-Scripts#file-scripts-core-resolvers-specifier-resolver-ts)
called by: [dynamicImportDelta](48-Anatomy.Project-Scripts#file-scripts-core-analyzers-closure-analyzer-ts)

relativeSpecifier:27
**leaf** · `in 1` · `out 0`
calls: none
called by: [resolveSelfImport](48-Anatomy.Project-Scripts#file-scripts-core-resolvers-specifier-resolver-ts)

exportTargetOf:62
**leaf** · `in 1` · `out 0`
calls: none
called by: [anchorPackageSpecifier](48-Anatomy.Project-Scripts#file-scripts-core-resolvers-specifier-resolver-ts)

selfImportTargets:18
**entry** · `in 0` · `out 1`
calls: [stringRecordAt](48-Anatomy.Project-Scripts#file-scripts-core-selectors-manifest-selector-ts)
called by: none

anchorSpecifier:102
**entry** · `in 0` · `out 1`
calls: [anchorPackageSpecifier](48-Anatomy.Project-Scripts#file-scripts-core-resolvers-specifier-resolver-ts)
called by: none

SEPARATOR:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HERE:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

UP:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WILD_SEGMENT:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WILD_FILE:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

from:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

to:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

shared:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

up:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

slash:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tail:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

cut:55
**isolated** · `in 0` · `out 0`
calls: none
called by: none

match:66
**isolated** · `in 0` · `out 0`
calls: none
called by: none

name:71
**isolated** · `in 0` · `out 0`
calls: none
called by: none

main:72
**isolated** · `in 0` · `out 0`
calls: none
called by: none

scoped:82
**isolated** · `in 0` · `out 0`
calls: none
called by: none

anchorSelfImport:88
**isolated** · `in 0` · `out 0`
calls: none
called by: none

relPath:94
**isolated** · `in 0` · `out 0`
calls: none
called by: none

resolved:98
**isolated** · `in 0` · `out 0`
calls: none
called by: none

relativeTarget:109
**isolated** · `in 0` · `out 0`
calls: none
called by: none

absolute:115
**isolated** · `in 0` · `out 0`
calls: none
called by: none

target:116
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 432 steps

### Syntax kinds

identifier 215

arguments 46

call_expression 45

member_expression 33

property_identifier 33

lexical_declaration 29

variable_declarator 29

predefined_type 28

### Once only

program 1

new_expression 1

array 1

while_statement 1

expression_statement 1

augmented_assignment_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.d0d3ffa53c725095de15c38fac98e19be01ab1ef1824d57ea5f5be496de72fde.generated.txt)

[root](#folder-scripts) [core](#folder-scripts-core)

## selectors

A **concern** on the **application** layer holding **2** files, **123** lines of code, **41** definitions and **9** call edges.

### Stats

Files 2

Lines of code 123

Blank lines 14

Bytes 5041

Definitions 41

Exported 14

Callable 13

Call edges 9

isolated flow 33

leaf flow 3

relay flow 3

entry flow 2

Findings no anomalies

the folder's walk 522 steps

### Files

[manifest.selector.ts](#file-scripts-core-selectors-manifest-selector-ts)

- Subject: manifest
- Concern: selector
- Layer: application
- 22 lines of code
- 5 definitions
- 2 call edges

[rate.selector.ts](#file-scripts-core-selectors-rate-selector-ts)

- Subject: rate
- Concern: selector
- Layer: application
- 101 lines of code
- 36 definitions
- 7 call edges

[root](#folder-scripts) [core](#folder-scripts-core) [selectors](#folder-scripts-core-selectors)

## manifest.selector.ts

- Subject: manifest
- Concern: selector
- Layer: application

### Stats

Files 1

Lines of code 22

Blank lines 3

Bytes 1148

Definitions 5

Exported 5

Callable 3

Call edges 2

isolated flow 3

relay flow 2

Findings no anomalies

stringRecordAt:9
**relay** · `in 3` · `out 1`
calls: [isRecord](48-Anatomy.Project-Scripts#file-scripts-core-converters-viewport-converter-ts)
called by: [dependentMembers](48-Anatomy.Project-Scripts#file-scripts-core-analyzers-export-analyzer-ts), [selfImportTargets](48-Anatomy.Project-Scripts#file-scripts-core-resolvers-specifier-resolver-ts), [exportPatternsOf](48-Anatomy.Project-Scripts#file-scripts-core-selectors-manifest-selector-ts)

exportPatternsOf:19
**relay** · `in 1` · `out 1`
calls: [stringRecordAt](48-Anatomy.Project-Scripts#file-scripts-core-selectors-manifest-selector-ts)
called by: [anchorPackageSpecifier](48-Anatomy.Project-Scripts#file-scripts-core-resolvers-specifier-resolver-ts)

stringAt:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

found:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

nested:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 111 steps

### Syntax kinds

identifier 49

predefined_type 12

call_expression 12

arguments 12

member_expression 11

property_identifier 11

required_parameter 9

type_annotation 9

### Once only

program 1

if_statement 1

object 1

parenthesized_type 1

number 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.3deb3e5fb7147963b5697b3dd31bb9ad039a103ab2412d8402edc1f4e73b678e.generated.txt)

[root](#folder-scripts) [core](#folder-scripts-core) [selectors](#folder-scripts-core-selectors)

## rate.selector.ts

- Subject: rate
- Concern: selector
- Layer: application

### Stats

Files 1

Lines of code 101

Blank lines 11

Bytes 3893

Definitions 36

Exported 9

Callable 10

Call edges 7

isolated flow 30

leaf flow 3

entry flow 2

relay flow 1

Findings no anomalies

stringsOf:36
**leaf** · `in 2` · `out 0`
calls: none
called by: [recordOf](48-Anatomy.Project-Scripts#file-scripts-core-selectors-rate-selector-ts), [recordOf](48-Anatomy.Project-Scripts#file-scripts-core-selectors-rate-selector-ts)

recordOf:55
**relay** · `in 1` · `out 4`
calls: [isRecord](48-Anatomy.Project-Scripts#file-scripts-core-converters-viewport-converter-ts), [numberOf](48-Anatomy.Project-Scripts#file-scripts-core-selectors-rate-selector-ts), [stringsOf](48-Anatomy.Project-Scripts#file-scripts-core-selectors-rate-selector-ts), [stringsOf](48-Anatomy.Project-Scripts#file-scripts-core-selectors-rate-selector-ts)
called by: [parsedAt](48-Anatomy.Project-Scripts#file-scripts-core-selectors-rate-selector-ts)

numberOf:41
**leaf** · `in 1` · `out 0`
calls: none
called by: [recordOf](48-Anatomy.Project-Scripts#file-scripts-core-selectors-rate-selector-ts)

textAfter:97
**leaf** · `in 1` · `out 0`
calls: none
called by: [statedUpdate](48-Anatomy.Project-Scripts#file-scripts-core-selectors-rate-selector-ts)

parsedAt:74
**entry** · `in 0` · `out 2`
calls: [unreadableRecord](48-Anatomy.Project-Scripts#file-scripts-configuration-strings-rate-strings-ts), [recordOf](48-Anatomy.Project-Scripts#file-scripts-core-selectors-rate-selector-ts)
called by: none

statedUpdate:110
**entry** · `in 0` · `out 1`
calls: [textAfter](48-Anatomy.Project-Scripts#file-scripts-core-selectors-rate-selector-ts)
called by: none

OPEN:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CLOSE:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

QUOTE:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ESCAPE:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TAG_END:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TAG_START:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DEPTH_STEP:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

objectEnd:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

depth:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

inString:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

char:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

list:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rateOf:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

exact:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

low:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

high:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rate:59
**isolated** · `in 0` · `out 0`
calls: none
called by: none

id:60
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parsed:76
**isolated** · `in 0` · `out 0`
calls: none
called by: none

recordsIn:83
**isolated** · `in 0` · `out 0`
calls: none
called by: none

byId:84
**isolated** · `in 0` · `out 0`
calls: none
called by: none

start:85
**isolated** · `in 0` · `out 0`
calls: none
called by: none

end:87
**isolated** · `in 0` · `out 0`
calls: none
called by: none

record:88
**isolated** · `in 0` · `out 0`
calls: none
called by: none

at:98
**isolated** · `in 0` · `out 0`
calls: none
called by: none

open:99
**isolated** · `in 0` · `out 0`
calls: none
called by: none

close:100
**isolated** · `in 0` · `out 0`
calls: none
called by: none

statedCount:104
**isolated** · `in 0` · `out 0`
calls: none
called by: none

text:105
**isolated** · `in 0` · `out 0`
calls: none
called by: none

count:106
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 411 steps

### Syntax kinds

identifier 195

lexical_declaration 37

variable_declarator 37

arguments 35

binary_expression 35

call_expression 32

predefined_type 30

type_annotation 29

### Once only

program 1

escape_sequence 1

false 1

for_statement 1

else_clause 1

arrow_function 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.aeb9e15f95a5bb1f86bc3de208bb3bc6b8c5a1093997489baf2778d1134212da.generated.txt)

[root](#folder-scripts) [core](#folder-scripts-core)

## validators

A **concern** on the **processing** layer holding **7** files, **226** lines of code, **44** definitions and **21** call edges.

### Stats

Files 7

Lines of code 226

Blank lines 21

Bytes 9586

Definitions 44

Exported 22

Callable 19

Call edges 21

isolated flow 29

entry flow 12

leaf flow 3

Findings no anomalies

the folder's walk 917 steps

### Files

[coverage.validator.ts](#file-scripts-core-validators-coverage-validator-ts)

- Subject: coverage
- Concern: validator
- Layer: processing
- 18 lines of code
- 5 definitions
- 4 call edges

[credential.validator.ts](#file-scripts-core-validators-credential-validator-ts)

- Subject: credential
- Concern: validator
- Layer: processing
- 15 lines of code
- 1 definitions
- 2 call edges

[dependency.validator.ts](#file-scripts-core-validators-dependency-validator-ts)

- Subject: dependency
- Concern: validator
- Layer: processing
- 44 lines of code
- 10 definitions
- 3 call edges

[nginx.validator.ts](#file-scripts-core-validators-nginx-validator-ts)

- Subject: nginx
- Concern: validator
- Layer: processing
- 92 lines of code
- 17 definitions
- 7 call edges

[server.validator.ts](#file-scripts-core-validators-server-validator-ts)

- Subject: server
- Concern: validator
- Layer: processing
- 25 lines of code
- 4 definitions
- 2 call edges

[source.validator.ts](#file-scripts-core-validators-source-validator-ts)

- Subject: source
- Concern: validator
- Layer: processing
- 20 lines of code
- 4 definitions
- 2 call edges

[style.validator.ts](#file-scripts-core-validators-style-validator-ts)

- Subject: style
- Concern: validator
- Layer: processing
- 12 lines of code
- 3 definitions
- 1 call edges

[root](#folder-scripts) [core](#folder-scripts-core) [validators](#folder-scripts-core-validators)

## coverage.validator.ts

- Subject: coverage
- Concern: validator
- Layer: processing

### Stats

Files 1

Lines of code 18

Blank lines 2

Bytes 920

Definitions 5

Exported 3

Callable 2

Call edges 4

isolated flow 3

entry flow 1

leaf flow 1

Findings no anomalies

countAt:5
**leaf** · `in 1` · `out 0`
calls: none
called by: [floorVerdict](48-Anatomy.Project-Scripts#file-scripts-core-validators-coverage-validator-ts)

floorVerdict:10
**entry** · `in 0` · `out 4`
calls: [belowFloor](48-Anatomy.Project-Scripts#file-scripts-configuration-strings-coverage-strings-ts), [failuresFound](48-Anatomy.Project-Scripts#file-scripts-configuration-strings-coverage-strings-ts), [floorHeld](48-Anatomy.Project-Scripts#file-scripts-configuration-strings-coverage-strings-ts), [countAt](48-Anatomy.Project-Scripts#file-scripts-core-validators-coverage-validator-ts)
called by: none

found:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

passed:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

failed:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 82 steps

### Syntax kinds

identifier 39

string 7

string_fragment 7

call_expression 7

arguments 7

type_annotation 6

pair 6

property_identifier 6

### Once only

program 1

subscript_expression 1

undefined 1

unary_expression 1

export_statement 1

type_identifier 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.610246f62d7c761d79d0ea8dc39f6483540c58327dc4ad1b8956ba3c31dafa77.generated.txt)

[root](#folder-scripts) [core](#folder-scripts-core) [validators](#folder-scripts-core-validators)

## credential.validator.ts

- Subject: credential
- Concern: validator
- Layer: processing

### Stats

Files 1

Lines of code 15

Blank lines 1

Bytes 632

Definitions 1

Exported 1

Callable 1

Call edges 2

entry flow 1

Findings no anomalies

credentialVerdict:5
**entry** · `in 0` · `out 2`
calls: [credentialBroken](48-Anatomy.Project-Scripts#file-scripts-configuration-strings-credential-strings-ts), [credentialHeld](48-Anatomy.Project-Scripts#file-scripts-configuration-strings-credential-strings-ts)
called by: none

the file's walk 47 steps

### Syntax kinds

identifier 18

property_identifier 9

string_fragment 6

member_expression 5

import_specifier 4

pair 4

call_expression 4

arguments 4

### Once only

program 1

export_statement 1

lexical_declaration 1

variable_declarator 1

function_expression 1

readonly_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.08582b040e99eacdd46fafb74feb37e56358b2eeafc8495d59add6a9eea2e67e.generated.txt)

[root](#folder-scripts) [core](#folder-scripts-core) [validators](#folder-scripts-core-validators)

## dependency.validator.ts

- Subject: dependency
- Concern: validator
- Layer: processing

### Stats

Files 1

Lines of code 44

Blank lines 4

Bytes 1883

Definitions 10

Exported 4

Callable 4

Call edges 3

isolated flow 7

entry flow 3

Findings no anomalies

pendingOf:13
**entry** · `in 0` · `out 1`
calls: [missingAllowScripts](48-Anatomy.Project-Scripts#file-scripts-configuration-strings-dependency-strings-ts)
called by: none

hoistVerdict:33
**entry** · `in 0` · `out 1`
calls: [hoistBreachHeading](48-Anatomy.Project-Scripts#file-scripts-configuration-strings-dependency-strings-ts)
called by: none

installScriptVerdict:41
**entry** · `in 0` · `out 1`
calls: [undecidedHeading](48-Anatomy.Project-Scripts#file-scripts-configuration-strings-dependency-strings-ts)
called by: none

parsed:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

labelOf:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

changes:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

keys:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

key:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pending:42
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lines:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 184 steps

### Syntax kinds

identifier 77

property_identifier 23

arguments 19

call_expression 18

member_expression 15

string 12

lexical_declaration 12

variable_declarator 12

### Once only

program 1

throw_statement 1

new_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.3cf9f337fd1326f470a01b4af68028a762392ced4168f7b61129d509c11e3c8d.generated.txt)

[root](#folder-scripts) [core](#folder-scripts-core) [validators](#folder-scripts-core-validators)

## nginx.validator.ts

- Subject: nginx
- Concern: validator
- Layer: processing

### Stats

Files 1

Lines of code 92

Blank lines 8

Bytes 3284

Definitions 17

Exported 4

Callable 7

Call edges 7

isolated flow 11

entry flow 4

leaf flow 2

Findings no anomalies

opensComment:27
**leaf** · `in 1` · `out 0`
calls: none
called by: [hasComment](48-Anatomy.Project-Scripts#file-scripts-core-validators-nginx-validator-ts)

quoteAfter:31
**leaf** · `in 1` · `out 0`
calls: none
called by: [hasComment](48-Anatomy.Project-Scripts#file-scripts-core-validators-nginx-validator-ts)

hasComment:38
**entry** · `in 0` · `out 2`
calls: [opensComment](48-Anatomy.Project-Scripts#file-scripts-core-validators-nginx-validator-ts), [quoteAfter](48-Anatomy.Project-Scripts#file-scripts-core-validators-nginx-validator-ts)
called by: none

commentVerdict:53
**entry** · `in 0` · `out 2`
calls: [commentsHeading](48-Anatomy.Project-Scripts#file-scripts-configuration-strings-nginx-strings-ts), [commentsHeld](48-Anatomy.Project-Scripts#file-scripts-configuration-strings-nginx-strings-ts)
called by: none

engineVerdict:91
**entry** · `in 0` · `out 2`
calls: [engineHeading](48-Anatomy.Project-Scripts#file-scripts-configuration-strings-nginx-strings-ts), [engineHeld](48-Anatomy.Project-Scripts#file-scripts-configuration-strings-nginx-strings-ts)
called by: none

engineFinding:78
**entry** · `in 0` · `out 1`
calls: [otherEngine](48-Anatomy.Project-Scripts#file-scripts-configuration-strings-nginx-strings-ts)
called by: none

NEWLINE:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SPACE:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

quote:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

at:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

char:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

directivesOf:65
**isolated** · `in 0` · `out 0`
calls: none
called by: none

directives:79
**isolated** · `in 0` · `out 0`
calls: none
called by: none

engines:83
**isolated** · `in 0` · `out 0`
calls: none
called by: none

other:87
**isolated** · `in 0` · `out 0`
calls: none
called by: none

found:92
**isolated** · `in 0` · `out 0`
calls: none
called by: none

finding:93
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 355 steps

### Syntax kinds

identifier 149

property_identifier 45

member_expression 37

call_expression 34

arguments 34

binary_expression 22

required_parameter 21

import_specifier 18

### Once only

program 1

escape_sequence 1

for_statement 1

assignment_expression 1

parenthesized_type 1

union_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.13e6d5aa7826ac30d077d52912c1f53ba9f859287e3e18f2bcf49c75ee6dcc12.generated.txt)

[root](#folder-scripts) [core](#folder-scripts-core) [validators](#folder-scripts-core-validators)

## server.validator.ts

- Subject: server
- Concern: validator
- Layer: processing

### Stats

Files 1

Lines of code 25

Blank lines 2

Bytes 1152

Definitions 4

Exported 4

Callable 2

Call edges 2

isolated flow 3

entry flow 1

Findings no anomalies

transportVerdict:18
**entry** · `in 0` · `out 2`
calls: [plaintextHeading](48-Anatomy.Project-Scripts#file-scripts-configuration-strings-server-strings-ts), [transportHeld](48-Anatomy.Project-Scripts#file-scripts-configuration-strings-server-strings-ts)
called by: none

transportFindings:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ preview, server }:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

listed:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 88 steps

### Syntax kinds

identifier 32

property_identifier 15

binary_expression 9

member_expression 9

string 7

import_specifier 6

type_annotation 6

array 6

### Once only

program 1

object_pattern 1

readonly_type 1

if_statement 1

number 1

arrow_function 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.d2c72b8b8fdbfa375583a6bf820b49ed1ae7e795a093bef7f135744b8ada9180.generated.txt)

[root](#folder-scripts) [core](#folder-scripts-core) [validators](#folder-scripts-core-validators)

## source.validator.ts

- Subject: source
- Concern: validator
- Layer: processing

### Stats

Files 1

Lines of code 20

Blank lines 3

Bytes 879

Definitions 4

Exported 3

Callable 2

Call edges 2

isolated flow 3

entry flow 1

Findings no anomalies

lengthVerdict:11
**entry** · `in 0` · `out 2`
calls: [lengthBroken](48-Anatomy.Project-Scripts#file-scripts-configuration-strings-source-strings-ts), [lengthHeld](48-Anatomy.Project-Scripts#file-scripts-configuration-strings-source-strings-ts)
called by: none

COUNT_WIDTH:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

nonBlankLines:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rows:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 91 steps

### Syntax kinds

identifier 34

property_identifier 17

member_expression 13

call_expression 9

arguments 9

required_parameter 8

type_annotation 6

string_fragment 5

### Once only

program 1

escape_sequence 1

readonly_type 1

array_type 1

if_statement 1

parenthesized_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.e158b10381975877298505ccaf2f35fb3343736dd7713a2c793cc463b4710491.generated.txt)

[root](#folder-scripts) [core](#folder-scripts-core) [validators](#folder-scripts-core-validators)

## style.validator.ts

- Subject: style
- Concern: validator
- Layer: processing

### Stats

Files 1

Lines of code 12

Blank lines 1

Bytes 836

Definitions 3

Exported 3

Callable 1

Call edges 1

isolated flow 2

entry flow 1

Findings no anomalies

styleVerdict:6
**entry** · `in 0` · `out 1`
calls: [unusedHeading](48-Anatomy.Project-Scripts#file-scripts-configuration-strings-style-strings-ts)
called by: none

listed:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

overflow:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 70 steps

### Syntax kinds

identifier 29

property_identifier 13

member_expression 9

import_specifier 6

string 6

string_fragment 6

call_expression 5

arguments 5

### Once only

program 1

export_statement 1

function_expression 1

readonly_type 1

array_type 1

predefined_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.0fdd3f4c8de73278c2ad08931527a5b413699767a3de1c314dcc3c8318f73e07.generated.txt)

[root](#folder-scripts)

## runtime

A **container** holding **12** files, **239** lines of code, **38** definitions and **0** call edges.

### Stats

Files 12

Lines of code 239

Blank lines 23

Bytes 12293

Definitions 38

Exported 0

Callable 0

Call edges 0

isolated flow 38

Findings no anomalies

the folder's walk 981 steps

### Folders

[entrypoints](#folder-scripts-runtime-entrypoints)

A **concern** on the **runtime** layer holding **12** files, **239** lines of code, **38** definitions and **0** call edges.

[root](#folder-scripts) [runtime](#folder-scripts-runtime)

## entrypoints

A **concern** on the **runtime** layer holding **12** files, **239** lines of code, **38** definitions and **0** call edges.

### Stats

Files 12

Lines of code 239

Blank lines 23

Bytes 12293

Definitions 38

Exported 0

Callable 0

Call edges 0

isolated flow 38

Findings no anomalies

### Files

[closure.entrypoint.ts](#file-scripts-runtime-entrypoints-closure-entrypoint-ts)

- Subject: closure
- Concern: entrypoint
- Layer: runtime
- 8 lines of code
- 1 definitions
- 0 call edges

[coverage.entrypoint.ts](#file-scripts-runtime-entrypoints-coverage-entrypoint-ts)

- Subject: coverage
- Concern: entrypoint
- Layer: runtime
- 15 lines of code
- 2 definitions
- 0 call edges

[credential.entrypoint.ts](#file-scripts-runtime-entrypoints-credential-entrypoint-ts)

- Subject: credential
- Concern: entrypoint
- Layer: runtime
- 27 lines of code
- 5 definitions
- 0 call edges

[dependency.entrypoint.ts](#file-scripts-runtime-entrypoints-dependency-entrypoint-ts)

- Subject: dependency
- Concern: entrypoint
- Layer: runtime
- 12 lines of code
- 1 definitions
- 0 call edges

[nginx.entrypoint.ts](#file-scripts-runtime-entrypoints-nginx-entrypoint-ts)

- Subject: nginx
- Concern: entrypoint
- Layer: runtime
- 9 lines of code
- 2 definitions
- 0 call edges

[rate.entrypoint.ts](#file-scripts-runtime-entrypoints-rate-entrypoint-ts)

- Subject: rate
- Concern: entrypoint
- Layer: runtime
- 42 lines of code
- 7 definitions
- 0 call edges

[route.entrypoint.ts](#file-scripts-runtime-entrypoints-route-entrypoint-ts)

- Subject: route
- Concern: entrypoint
- Layer: runtime
- 18 lines of code
- 2 definitions
- 0 call edges

[server.entrypoint.ts](#file-scripts-runtime-entrypoints-server-entrypoint-ts)

- Subject: server
- Concern: entrypoint
- Layer: runtime
- 24 lines of code
- 4 definitions
- 0 call edges

[snapshot.entrypoint.ts](#file-scripts-runtime-entrypoints-snapshot-entrypoint-ts)

- Subject: snapshot
- Concern: entrypoint
- Layer: runtime
- 18 lines of code
- 2 definitions
- 0 call edges

[source.entrypoint.ts](#file-scripts-runtime-entrypoints-source-entrypoint-ts)

- Subject: source
- Concern: entrypoint
- Layer: runtime
- 24 lines of code
- 4 definitions
- 0 call edges

[style.entrypoint.ts](#file-scripts-runtime-entrypoints-style-entrypoint-ts)

- Subject: style
- Concern: entrypoint
- Layer: runtime
- 10 lines of code
- 2 definitions
- 0 call edges

[viewport.entrypoint.ts](#file-scripts-runtime-entrypoints-viewport-entrypoint-ts)

- Subject: viewport
- Concern: entrypoint
- Layer: runtime
- 32 lines of code
- 6 definitions
- 0 call edges

[root](#folder-scripts) [runtime](#folder-scripts-runtime) [entrypoints](#folder-scripts-runtime-entrypoints)

## closure.entrypoint.ts

- Subject: closure
- Concern: entrypoint
- Layer: runtime

### Stats

Files 1

Lines of code 8

Blank lines 1

Bytes 504

Definitions 1

Exported 0

Callable 0

Call edges 0

isolated flow 1

Findings no anomalies

graph:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 32 steps

### Syntax kinds

identifier 16

string 7

string_fragment 7

call_expression 7

arguments 7

import_statement 5

import_clause 5

import_specifier 5

### Once only

program 1

lexical_declaration 1

variable_declarator 1

await_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.73fece8d73aa6ac9b500413c46f63f6206ea2171475458ed5369f159549cc826.generated.txt)

[root](#folder-scripts) [runtime](#folder-scripts-runtime) [entrypoints](#folder-scripts-runtime-entrypoints)

## coverage.entrypoint.ts

- Subject: coverage
- Concern: entrypoint
- Layer: runtime

### Stats

Files 1

Lines of code 15

Blank lines 2

Bytes 772

Definitions 2

Exported 0

Callable 0

Call edges 0

isolated flow 2

Findings no anomalies

report:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

verdict:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 57 steps

### Syntax kinds

identifier 25

member_expression 10

property_identifier 10

string 8

string_fragment 8

call_expression 7

arguments 7

import_statement 6

### Once only

program 1

if_statement 1

binary_expression 1

null 1

else_clause 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.6679a1a711b5a2eaf2bb1b24a67f75451546b9031fbd24530a2c6aa8ddd32c19.generated.txt)

[root](#folder-scripts) [runtime](#folder-scripts-runtime) [entrypoints](#folder-scripts-runtime-entrypoints)

## credential.entrypoint.ts

- Subject: credential
- Concern: entrypoint
- Layer: runtime

### Stats

Files 1

Lines of code 27

Blank lines 2

Bytes 1465

Definitions 5

Exported 0

Callable 0

Call edges 0

isolated flow 5

Findings no anomalies

excluded:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

detectors:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

files:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

findings:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

verdict:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 115 steps

### Syntax kinds

identifier 52

call_expression 17

arguments 17

string 16

string_fragment 16

property_identifier 14

import_specifier 12

member_expression 12

### Once only

program 1

object 1

await_expression 1

unary_expression 1

assignment_expression 1

ternary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.8563a4a48b0097847f39715e4ae189e954b56897f967320b9b7eeabe0c08fdd7.generated.txt)

[root](#folder-scripts) [runtime](#folder-scripts-runtime) [entrypoints](#folder-scripts-runtime-entrypoints)

## dependency.entrypoint.ts

- Subject: dependency
- Concern: entrypoint
- Layer: runtime

### Stats

Files 1

Lines of code 12

Blank lines 2

Bytes 689

Definitions 1

Exported 0

Callable 0

Call edges 0

isolated flow 1

Findings no anomalies

verdicts:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 50 steps

### Syntax kinds

identifier 22

property_identifier 8

string 7

string_fragment 7

call_expression 7

arguments 7

import_statement 6

import_clause 6

### Once only

program 1

object 1

lexical_declaration 1

variable_declarator 1

for_in_statement 1

statement_block 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.6f8ef068caa11b54cb17138093201b9525d060fefdccda7fddb437930b61fad7.generated.txt)

[root](#folder-scripts) [runtime](#folder-scripts-runtime) [entrypoints](#folder-scripts-runtime-entrypoints)

## nginx.entrypoint.ts

- Subject: nginx
- Concern: entrypoint
- Layer: runtime

### Stats

Files 1

Lines of code 9

Blank lines 2

Bytes 557

Definitions 2

Exported 0

Callable 0

Call edges 0

isolated flow 2

Findings no anomalies

files:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

verdicts:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 53 steps

### Syntax kinds

identifier 21

property_identifier 10

call_expression 8

arguments 8

member_expression 8

string 6

string_fragment 5

import_statement 4

### Once only

program 1

object 1

assignment_expression 1

ternary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.80b7a413ce9a7cee77f4187139bd123394fead23079a2aa0b174fd1ad2f40760.generated.txt)

[root](#folder-scripts) [runtime](#folder-scripts-runtime) [entrypoints](#folder-scripts-runtime-entrypoints)

## rate.entrypoint.ts

- Subject: rate
- Concern: entrypoint
- Layer: runtime

### Stats

Files 1

Lines of code 42

Blank lines 2

Bytes 2009

Definitions 7

Exported 0

Callable 0

Call edges 0

isolated flow 7

Findings no anomalies

options:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

response:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

html:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

records:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

stated:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

counted:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

report:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 188 steps

### Syntax kinds

identifier 83

property_identifier 37

member_expression 30

arguments 24

call_expression 23

import_specifier 19

string 13

import_statement 12

### Once only

program 1

ternary_expression 1

unary_expression 1

null 1

new_expression 1

arrow_function 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.83d9b2356832839a51c7182b1b8d3c404b8b693ff73705890c83bed5f7355a8e.generated.txt)

[root](#folder-scripts) [runtime](#folder-scripts-runtime) [entrypoints](#folder-scripts-runtime-entrypoints)

## route.entrypoint.ts

- Subject: route
- Concern: entrypoint
- Layer: runtime

### Stats

Files 1

Lines of code 18

Blank lines 2

Bytes 873

Definitions 2

Exported 0

Callable 0

Call edges 0

isolated flow 2

Findings no anomalies

options:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

binary:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 60 steps

### Syntax kinds

identifier 28

member_expression 8

property_identifier 8

import_statement 7

import_clause 7

import_specifier 7

string 7

string_fragment 7

### Once only

program 1

await_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.41d7fbeae26ae7c69479596c2f5c4f66cdc46e868a962d9b7cb3fd4edbbd5ff1.generated.txt)

[root](#folder-scripts) [runtime](#folder-scripts-runtime) [entrypoints](#folder-scripts-runtime-entrypoints)

## server.entrypoint.ts

- Subject: server
- Concern: entrypoint
- Layer: runtime

### Stats

Files 1

Lines of code 24

Blank lines 3

Bytes 1124

Definitions 4

Exported 0

Callable 0

Call edges 0

isolated flow 4

Findings no anomalies

files:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

findings:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

shown:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

verdict:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 89 steps

### Syntax kinds

identifier 37

property_identifier 16

member_expression 14

call_expression 13

arguments 13

string 9

string_fragment 9

import_statement 8

### Once only

program 1

object 1

if_statement 1

parenthesized_expression 1

binary_expression 1

else_clause 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.b137bd1e4e925ed3e989ab559a22559c04101a0219f21f995205f830ebd16dc5.generated.txt)

[root](#folder-scripts) [runtime](#folder-scripts-runtime) [entrypoints](#folder-scripts-runtime-entrypoints)

## snapshot.entrypoint.ts

- Subject: snapshot
- Concern: entrypoint
- Layer: runtime

### Stats

Files 1

Lines of code 18

Blank lines 2

Bytes 869

Definitions 2

Exported 0

Callable 0

Call edges 0

isolated flow 2

Findings no anomalies

options:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

binary:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 60 steps

### Syntax kinds

identifier 28

member_expression 8

property_identifier 8

import_statement 7

import_clause 7

import_specifier 7

string 7

string_fragment 7

### Once only

program 1

await_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.e2fab417cdf4be79026eaf73d82d07d7b3665afa981b4b26d0dda4deefa5a68e.generated.txt)

[root](#folder-scripts) [runtime](#folder-scripts-runtime) [entrypoints](#folder-scripts-runtime-entrypoints)

## source.entrypoint.ts

- Subject: source
- Concern: entrypoint
- Layer: runtime

### Stats

Files 1

Lines of code 24

Blank lines 2

Bytes 1289

Definitions 4

Exported 0

Callable 0

Call edges 0

isolated flow 4

Findings no anomalies

files:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

findings:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

count:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

verdict:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 95 steps

### Syntax kinds

identifier 43

string 14

string_fragment 14

property_identifier 13

call_expression 12

arguments 12

import_statement 11

import_clause 11

### Once only

program 1

type_annotation 1

array_type 1

type_identifier 1

arrow_function 1

formal_parameters 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.f14f74b031d492c0ba562c33e999ff814ae44abafd76b047faa61c8da5014562.generated.txt)

[root](#folder-scripts) [runtime](#folder-scripts-runtime) [entrypoints](#folder-scripts-runtime-entrypoints)

## style.entrypoint.ts

- Subject: style
- Concern: entrypoint
- Layer: runtime

### Stats

Files 1

Lines of code 10

Blank lines 1

Bytes 582

Definitions 2

Exported 0

Callable 0

Call edges 0

isolated flow 2

Findings no anomalies

unused:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

verdict:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 41 steps

### Syntax kinds

identifier 18

string 7

string_fragment 7

call_expression 6

arguments 6

import_statement 5

import_clause 5

import_specifier 5

### Once only

program 1

object 1

shorthand_property_identifier 1

assignment_expression 1

ternary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.e2405767567040626d6c1431ab460bc18e32135fab757846ce356f928decdafe.generated.txt)

[root](#folder-scripts) [runtime](#folder-scripts-runtime) [entrypoints](#folder-scripts-runtime-entrypoints)

## viewport.entrypoint.ts

- Subject: viewport
- Concern: entrypoint
- Layer: runtime

### Stats

Files 1

Lines of code 32

Blank lines 2

Bytes 1560

Definitions 6

Exported 0

Callable 0

Call edges 0

isolated flow 6

Findings no anomalies

options:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

root:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

built:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

unknown:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

binary:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

routes:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 141 steps

### Syntax kinds

identifier 61

property_identifier 26

member_expression 25

call_expression 15

arguments 15

import_specifier 12

string 12

string_fragment 11

### Once only

program 1

array 1

arrow_function 1

formal_parameters 1

required_parameter 1

unary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.b2943aa3f44fe9be2f00afd51aa237450a2382978d4e12791264f2ab382dfc6c.generated.txt)

[root](#folder-scripts)

## types

A **container** holding **11** files, **234** lines of code, **38** definitions and **0** call edges.

### Stats

Files 11

Lines of code 234

Blank lines 28

Bytes 7355

Definitions 38

Exported 38

Callable 0

Call edges 0

isolated flow 38

Findings no anomalies

the folder's walk 341 steps

### Files

[closure.types.ts](#file-scripts-types-closure-types-ts)

- Subject: closure
- Concern: types
- Layer: infrastructure
- 69 lines of code
- 14 definitions
- 0 call edges

[credential.types.ts](#file-scripts-types-credential-types-ts)

- Subject: credential
- Concern: types
- Layer: infrastructure
- 5 lines of code
- 1 definitions
- 0 call edges

[nginx.types.ts](#file-scripts-types-nginx-types-ts)

- Subject: nginx
- Concern: types
- Layer: infrastructure
- 4 lines of code
- 1 definitions
- 0 call edges

[rate.types.ts](#file-scripts-types-rate-types-ts)

- Subject: rate
- Concern: types
- Layer: infrastructure
- 38 lines of code
- 5 definitions
- 0 call edges

[route.types.ts](#file-scripts-types-route-types-ts)

- Subject: route
- Concern: types
- Layer: infrastructure
- 12 lines of code
- 2 definitions
- 0 call edges

[server.types.ts](#file-scripts-types-server-types-ts)

- Subject: server
- Concern: types
- Layer: infrastructure
- 8 lines of code
- 2 definitions
- 0 call edges

[snapshot.types.ts](#file-scripts-types-snapshot-types-ts)

- Subject: snapshot
- Concern: types
- Layer: infrastructure
- 13 lines of code
- 1 definitions
- 0 call edges

[source.types.ts](#file-scripts-types-source-types-ts)

- Subject: source
- Concern: types
- Layer: infrastructure
- 4 lines of code
- 1 definitions
- 0 call edges

[style.types.ts](#file-scripts-types-style-types-ts)

- Subject: style
- Concern: types
- Layer: infrastructure
- 4 lines of code
- 1 definitions
- 0 call edges

[validation.types.ts](#file-scripts-types-validation-types-ts)

- Subject: validation
- Concern: types
- Layer: infrastructure
- 4 lines of code
- 1 definitions
- 0 call edges

[viewport.types.ts](#file-scripts-types-viewport-types-ts)

- Subject: viewport
- Concern: types
- Layer: infrastructure
- 73 lines of code
- 9 definitions
- 0 call edges

[root](#folder-scripts) [types](#folder-scripts-types)

## closure.types.ts

- Subject: closure
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 69

Blank lines 13

Bytes 2053

Definitions 14

Exported 14

Callable 0

Call edges 0

isolated flow 14

Findings no anomalies

Atom:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CallEntry:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EventEntry:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ExportEntry:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ImportEntry:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SideEffectEntry:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FieldEntry:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

InterfaceEntry:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FileFlags:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GraphEntries:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GraphDelta:66
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ClosureGraph:68
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PatternResolution:72
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ScanState:77
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 90 steps

### Syntax kinds

property_signature 42

property_identifier 42

type_annotation 42

type_identifier 34

predefined_type 25

readonly_type 17

array_type 17

export_statement 14

### Once only

program 1

type_alias_declaration 1

generic_type 1

type_arguments 1

extends_type_clause 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.6acf15a250d5d092afd9596bc2c28cebd2276d0e0dc8e1ed09e8e6ad09943fa6.generated.txt)

[root](#folder-scripts) [types](#folder-scripts-types)

## credential.types.ts

- Subject: credential
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 5

Blank lines 0

Bytes 120

Definitions 1

Exported 1

Callable 0

Call edges 0

isolated flow 1

Findings no anomalies

CredentialFinding:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 5 steps

### Syntax kinds

property_signature 3

property_identifier 3

type_annotation 3

predefined_type 3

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

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.a6638f4d2befb697a65320a5999eaf36d144db2bbd9077c3e4b4af9f055054fc.generated.txt)

[root](#folder-scripts) [types](#folder-scripts-types)

## nginx.types.ts

- Subject: nginx
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 4

Blank lines 0

Bytes 86

Definitions 1

Exported 1

Callable 0

Call edges 0

isolated flow 1

Findings no anomalies

ConfigFile:1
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

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.a28493589d3b3d5d52e57519e9aa6bd61870f4f564bd5f434d1cc285e8b08c66.generated.txt)

[root](#folder-scripts) [types](#folder-scripts-types)

## rate.types.ts

- Subject: rate
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 38

Blank lines 4

Bytes 1102

Definitions 5

Exported 5

Callable 0

Call edges 0

isolated flow 5

Findings no anomalies

RateRecord:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PeerGroup:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GroupSummary:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RateOptions:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RateReport:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 41 steps

### Syntax kinds

property_signature 28

property_identifier 28

type_annotation 28

predefined_type 25

type_identifier 8

readonly_type 7

array_type 7

export_statement 5

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.9fedb3c66e7cb2199e4d5841f2c46aaaea92c4a464975f82a7f85b5a609d1822.generated.txt)

[root](#folder-scripts) [types](#folder-scripts-types)

## route.types.ts

- Subject: route
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 12

Blank lines 2

Bytes 374

Definitions 2

Exported 2

Callable 0

Call edges 0

isolated flow 2

Findings no anomalies

CaptureOptions:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

StartedServer:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 14 steps

### Syntax kinds

property_signature 7

property_identifier 7

type_annotation 7

predefined_type 6

type_identifier 3

export_statement 2

interface_declaration 2

interface_body 2

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

identifier 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.5819d67e2161b623eac5363b54121874ce8c2291fda5e697fb816a68c28013a0.generated.txt)

[root](#folder-scripts) [types](#folder-scripts-types)

## server.types.ts

- Subject: server
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 8

Blank lines 1

Bytes 274

Definitions 2

Exported 2

Callable 0

Call edges 0

isolated flow 2

Findings no anomalies

ListenerSurfaces:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TransportFinding:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 11 steps

### Syntax kinds

property_signature 7

property_identifier 7

type_annotation 7

predefined_type 5

export_statement 2

interface_declaration 2

type_identifier 2

interface_body 2

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.6a268e39f168a673cebce59e29c6ab3ebd81a55e89c1049c95aea3c22357e6de.generated.txt)

[root](#folder-scripts) [types](#folder-scripts-types)

## snapshot.types.ts

- Subject: snapshot
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 13

Blank lines 0

Bytes 401

Definitions 1

Exported 1

Callable 0

Call edges 0

isolated flow 1

Findings no anomalies

SnapshotOptions:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 13 steps

### Syntax kinds

property_signature 11

property_identifier 11

type_annotation 11

predefined_type 11

union_type 4

literal_type 4

null 4

program 1

### Once only

program 1

export_statement 1

interface_declaration 1

type_identifier 1

interface_body 1

readonly_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.a128b5d907d46ae398d55b8f6caef80b9451a4713d4c1c1dd4b1f79ead71850c.generated.txt)

[root](#folder-scripts) [types](#folder-scripts-types)

## source.types.ts

- Subject: source
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 4

Blank lines 0

Bytes 90

Definitions 1

Exported 1

Callable 0

Call edges 0

isolated flow 1

Findings no anomalies

LengthFinding:1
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

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.3e8ee3c1404f9ea17700f928b3d8d75e247f6626f727b705536cb59e457fadd4.generated.txt)

[root](#folder-scripts) [types](#folder-scripts-types)

## style.types.ts

- Subject: style
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 4

Blank lines 0

Bytes 94

Definitions 1

Exported 1

Callable 0

Call edges 0

isolated flow 1

Findings no anomalies

UnusedSelector:1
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

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.6cc9b537332437f6cdd89709cb9b399cfc113012cf139d9e323e52fe03134cbd.generated.txt)

[root](#folder-scripts) [types](#folder-scripts-types)

## validation.types.ts

- Subject: validation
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

CheckVerdict:1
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

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.7bbda7bbff8a62e6a122a13ffb2da3c0de79fd1e4a1a55be8fb2ca9aa4c33b32.generated.txt)

[root](#folder-scripts) [types](#folder-scripts-types)

## viewport.types.ts

- Subject: viewport
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 73

Blank lines 8

Bytes 2672

Definitions 9

Exported 9

Callable 0

Call edges 0

isolated flow 9

Findings no anomalies

ViewportOptions:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ViewportRules:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ViewportAudit:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LayoutFindings:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ControlFindings:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ProbePage:48
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ViewportProbe:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BuiltSite:73
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ViewportResult:78
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 151 steps

### Syntax kinds

type_annotation 70

property_signature 46

property_identifier 46

predefined_type 44

type_identifier 37

required_parameter 24

identifier 24

readonly_type 14

### Once only

program 1

type_alias_declaration 1

generic_type 1

type_arguments 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.c6b0a80ea04ce383d72a897408a702bdd57d4e996f303977195ca7a4a915494c.generated.txt)

---

[GovLab Paths](47-Anatomy.GovLab-Paths) · [Secrets](49-Anatomy.Secrets)

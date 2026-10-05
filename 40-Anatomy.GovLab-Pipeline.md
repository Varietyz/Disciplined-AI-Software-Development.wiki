# GovLab Pipeline — Anatomy — Bane's Lab

> A member holding 37 files, 2015 lines of code, 348 definitions and 131 call edges.

Canonical: https://banes-lab.com/anatomy/pipeline

# The Anatomy

Source trees, walks and definitions

# GovLab Pipeline

[View on GitHub](https://github.com/Varietyz/Disciplined-AI-Software-Development/tree/main/infrastructure/govlab.pipeline)

## Files

- [root](#folder-pipeline)

- [configuration](#folder-pipeline-configuration)

- [configs](#folder-pipeline-configuration-configs)

- [invocation.config.ts](#file-pipeline-configuration-configs-invocation-config-ts)
- [package.config.ts](#file-pipeline-configuration-configs-package-config-ts)
- [constants](#folder-pipeline-configuration-constants)

- [report.constants.ts](#file-pipeline-configuration-constants-report-constants-ts)
- [shell.constants.ts](#file-pipeline-configuration-constants-shell-constants-ts)
- [stage.constants.ts](#file-pipeline-configuration-constants-stage-constants-ts)
- [violation.constants.ts](#file-pipeline-configuration-constants-violation-constants-ts)
- [strings](#folder-pipeline-configuration-strings)

- [invocation.strings.ts](#file-pipeline-configuration-strings-invocation-strings-ts)
- [stage.strings.ts](#file-pipeline-configuration-strings-stage-strings-ts)
- [step.strings.ts](#file-pipeline-configuration-strings-step-strings-ts)
- [core](#folder-pipeline-core)

- [adapters](#folder-pipeline-core-adapters)

- [shell.adapter.ts](#file-pipeline-core-adapters-shell-adapter-ts)
- [converters](#folder-pipeline-core-converters)

- [environment.converter.ts](#file-pipeline-core-converters-environment-converter-ts)
- [invocation.converter.ts](#file-pipeline-core-converters-invocation-converter-ts)
- [report.converter.ts](#file-pipeline-core-converters-report-converter-ts)
- [stage.converter.ts](#file-pipeline-core-converters-stage-converter-ts)
- [violation.converter.ts](#file-pipeline-core-converters-violation-converter-ts)
- [coordinators](#folder-pipeline-core-coordinators)

- [report.coordinator.ts](#file-pipeline-core-coordinators-report-coordinator-ts)
- [stage.coordinator.ts](#file-pipeline-core-coordinators-stage-coordinator-ts)
- [factories](#folder-pipeline-core-factories)

- [build.factory.ts](#file-pipeline-core-factories-build-factory-ts)
- [plan.factory.ts](#file-pipeline-core-factories-plan-factory-ts)
- [stage.factory.ts](#file-pipeline-core-factories-stage-factory-ts)
- [validation.factory.ts](#file-pipeline-core-factories-validation-factory-ts)
- [formatters](#folder-pipeline-core-formatters)

- [stage.formatter.ts](#file-pipeline-core-formatters-stage-formatter-ts)
- [loaders](#folder-pipeline-core-loaders)

- [package.loader.ts](#file-pipeline-core-loaders-package-loader-ts)
- [reporters](#folder-pipeline-core-reporters)

- [stage.reporter.ts](#file-pipeline-core-reporters-stage-reporter-ts)
- [resolvers](#folder-pipeline-core-resolvers)

- [shell.resolver.ts](#file-pipeline-core-resolvers-shell-resolver-ts)
- [selectors](#folder-pipeline-core-selectors)

- [stage.selector.ts](#file-pipeline-core-selectors-stage-selector-ts)
- [violation.selector.ts](#file-pipeline-core-selectors-violation-selector-ts)
- [stores](#folder-pipeline-core-stores)

- [step.store.ts](#file-pipeline-core-stores-step-store-ts)
- [runtime](#folder-pipeline-runtime)

- [entrypoints](#folder-pipeline-runtime-entrypoints)

- [validation.entrypoint.ts](#file-pipeline-runtime-entrypoints-validation-entrypoint-ts)
- [types](#folder-pipeline-types)

- [report.types.ts](#file-pipeline-types-report-types-ts)
- [shell.types.ts](#file-pipeline-types-shell-types-ts)
- [stage.types.ts](#file-pipeline-types-stage-types-ts)
- [_manifest.json](#file-pipeline-manifest-json)
- [package.json](#file-pipeline-package-json)
- [README.md](#file-pipeline-readme-md)
- [tsconfig.json](#file-pipeline-tsconfig-json)
- [tsconfig.base.json](#file-pipeline-tsconfig-base-json)

## root

A **member** holding **37** files, **2015** lines of code, **348** definitions and **131** call edges.

### Stats

Files 37

Lines of code 2015

Blank lines 292

Bytes 92241

Definitions 348

Exported 248

Callable 130

Call edges 131

isolated flow 260

leaf flow 50

relay flow 22

entry flow 16

Findings no anomalies

### Folders

[configuration](#folder-pipeline-configuration)

A **container** holding **9** files, **377** lines of code, **118** definitions and **0** call edges.

[core](#folder-pipeline-core)

A **container** holding **19** files, **1107** lines of code, **192** definitions and **131** call edges.

[runtime](#folder-pipeline-runtime)

A **container** holding **1** file, **67** lines of code, **10** definitions and **0** call edges.

[types](#folder-pipeline-types)

A **container** holding **3** files, **173** lines of code, **28** definitions and **0** call edges.

### Files

[_manifest.json](#file-pipeline-manifest-json)

- outside the naming grammar
- 111 lines of code
- 0 definitions
- 0 call edges

[package.json](#file-pipeline-package-json)

- outside the naming grammar
- 26 lines of code
- 0 definitions
- 0 call edges

[README.md](#file-pipeline-readme-md)

- outside the naming grammar
- generated on build
- boundary document
- 107 lines of code
- 0 definitions
- 0 call edges

[tsconfig.json](#file-pipeline-tsconfig-json)

- outside the naming grammar
- 11 lines of code
- 0 definitions
- 0 call edges

[tsconfig.base.json](#file-pipeline-tsconfig-base-json)

- outside the naming grammar
- inherited from above the member
- 36 lines of code
- 0 definitions
- 0 call edges

[root](#folder-pipeline)

## _manifest.json

- outside the naming grammar

### Stats

Files 1

Lines of code 111

Blank lines 0

Bytes 9713

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.8053964c746089081d999e5bc066ed151b3b095d8ac855adb53ee7075a373152.generated.txt)

[root](#folder-pipeline)

## package.json

- outside the naming grammar

### Stats

Files 1

Lines of code 26

Blank lines 0

Bytes 712

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.e3ec29161775c677d13da2a116eb21b7c6abc98ce6359eb7d2e33ef3057092f0.generated.txt)

[root](#folder-pipeline)

## README.md

- outside the naming grammar
- generated on build
- boundary document

### Stats

Files 1

Lines of code 107

Blank lines 53

Bytes 7762

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

### Document

Headings 14

Mermaid blocks 0

Path references 8

Reference constructs 0

Frontmatter fields 0

spine:1
**spine** · document has no --- frontmatter header

bare-path:32
**conventions** · path in prose must be a code span — expected: `_code.info.generated/mermaid-charts.generated.md`

The source is served as text at [the document](https://banes-lab.com/static/source/generated/source.8f93d147bf7a95f6d269bdf3ea71e66b7bba6319d8569133cf4605d0b3da6336.generated.txt)

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.8f93d147bf7a95f6d269bdf3ea71e66b7bba6319d8569133cf4605d0b3da6336.generated.txt)

[root](#folder-pipeline)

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

[root](#folder-pipeline)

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

[root](#folder-pipeline)

## configuration

A **container** holding **9** files, **377** lines of code, **118** definitions and **0** call edges.

### Stats

Files 9

Lines of code 377

Blank lines 112

Bytes 17928

Definitions 118

Exported 114

Callable 36

Call edges 0

isolated flow 89

leaf flow 29

Findings no anomalies

the folder's walk 1067 steps

### Folders

[configs](#folder-pipeline-configuration-configs)

A **concern** on the **infrastructure** layer holding **2** files, **78** lines of code, **5** definitions and **0** call edges.

[constants](#folder-pipeline-configuration-constants)

A **concern** on the **infrastructure** layer holding **4** files, **99** lines of code, **61** definitions and **0** call edges.

[strings](#folder-pipeline-configuration-strings)

A **concern** on the **product** layer holding **3** files, **200** lines of code, **52** definitions and **0** call edges.

[root](#folder-pipeline) [configuration](#folder-pipeline-configuration)

## configs

A **concern** on the **infrastructure** layer holding **2** files, **78** lines of code, **5** definitions and **0** call edges.

### Stats

Files 2

Lines of code 78

Blank lines 4

Bytes 3762

Definitions 5

Exported 2

Callable 1

Call edges 0

isolated flow 5

Findings no anomalies

### Files

[invocation.config.ts](#file-pipeline-configuration-configs-invocation-config-ts)

- Subject: invocation
- Concern: config
- Layer: infrastructure
- 26 lines of code
- 1 definitions
- 0 call edges

[package.config.ts](#file-pipeline-configuration-configs-package-config-ts)

- Subject: package
- Concern: config
- Layer: infrastructure
- 52 lines of code
- 4 definitions
- 0 call edges

[root](#folder-pipeline) [configuration](#folder-pipeline-configuration) [configs](#folder-pipeline-configuration-configs)

## invocation.config.ts

- Subject: invocation
- Concern: config
- Layer: infrastructure

### Stats

Files 1

Lines of code 26

Blank lines 1

Bytes 1102

Definitions 1

Exported 1

Callable 0

Call edges 0

isolated flow 1

Findings no anomalies

GATE_ARGV:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 80 steps

### Syntax kinds

property_identifier 38

pair 31

identifier 28

true 13

import_specifier 11

object 8

member_expression 7

import_statement 3

### Once only

program 1

export_statement 1

lexical_declaration 1

variable_declarator 1

type_annotation 1

type_identifier 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.cd429903a22921ca2b7d75719c2216ecd702c35be862707647b2362772b58866.generated.txt)

[root](#folder-pipeline) [configuration](#folder-pipeline-configuration) [configs](#folder-pipeline-configuration-configs)

## package.config.ts

- Subject: package
- Concern: config
- Layer: infrastructure

### Stats

Files 1

Lines of code 52

Blank lines 3

Bytes 2660

Definitions 4

Exported 1

Callable 1

Call edges 0

isolated flow 4

Findings no anomalies

GATED:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ON_DEMAND:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

suiteMember:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MEMBERS:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 166 steps

### Syntax kinds

string_fragment 72

string 71

identifier 61

pair 51

property_identifier 51

call_expression 36

arguments 36

object 13

### Once only

program 1

true 1

false 1

function_expression 1

formal_parameters 1

statement_block 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.8aefad3f5fa2da945ef22977811d2a642d33dae4f9514676d0020a8ed93e2c9b.generated.txt)

[root](#folder-pipeline) [configuration](#folder-pipeline-configuration)

## constants

A **concern** on the **infrastructure** layer holding **4** files, **99** lines of code, **61** definitions and **0** call edges.

### Stats

Files 4

Lines of code 99

Blank lines 59

Bytes 4412

Definitions 61

Exported 60

Callable 0

Call edges 0

isolated flow 61

Findings no anomalies

### Files

[report.constants.ts](#file-pipeline-configuration-constants-report-constants-ts)

- Subject: report
- Concern: constants
- Layer: infrastructure
- 3 lines of code
- 2 definitions
- 0 call edges

[shell.constants.ts](#file-pipeline-configuration-constants-shell-constants-ts)

- Subject: shell
- Concern: constants
- Layer: infrastructure
- 22 lines of code
- 14 definitions
- 0 call edges

[stage.constants.ts](#file-pipeline-configuration-constants-stage-constants-ts)

- Subject: stage
- Concern: constants
- Layer: infrastructure
- 50 lines of code
- 33 definitions
- 0 call edges

[violation.constants.ts](#file-pipeline-configuration-constants-violation-constants-ts)

- Subject: violation
- Concern: constants
- Layer: infrastructure
- 24 lines of code
- 12 definitions
- 0 call edges

[root](#folder-pipeline) [configuration](#folder-pipeline-configuration) [constants](#folder-pipeline-configuration-constants)

## report.constants.ts

- Subject: report
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 3

Blank lines 2

Bytes 208

Definitions 2

Exported 2

Callable 0

Call edges 0

isolated flow 2

Findings no anomalies

VERIFY_REPORT_FILE:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

VIOLATIONS_REPORT_FILE:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 12 steps

### Syntax kinds

identifier 5

string 3

string_fragment 3

export_statement 2

lexical_declaration 2

variable_declarator 2

call_expression 2

arguments 2

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.4b58341d0f5ec66f24640bfe58490e76cde40b41db79229fdadea7975ab20310.generated.txt)

[root](#folder-pipeline) [configuration](#folder-pipeline-configuration) [constants](#folder-pipeline-configuration-constants)

## shell.constants.ts

- Subject: shell
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 22

Blank lines 13

Bytes 738

Definitions 14

Exported 13

Callable 0

Call edges 0

isolated flow 14

Findings no anomalies

ESC:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

C:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WINDOWS:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WINDOWS_SHELL:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WINDOWS_FLAG:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

POSIX_SHELL:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

POSIX_FLAG:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FLAG_SEPARATOR:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

COMMAND_PROCESSOR_KEY:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PATH_KEY:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NODE_OPTIONS_KEY:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

STAGE_NODE_OPTION:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BIN_SEGMENTS:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FALLBACK_EXIT:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 56 steps

### Syntax kinds

identifier 21

string_fragment 20

lexical_declaration 14

variable_declarator 14

string 13

export_statement 13

pair 7

property_identifier 7

### Once only

program 1

escape_sequence 1

as_expression 1

object 1

type_annotation 1

readonly_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.8043d2f9187a1742b46ca2a8dacde91c4551e69904bc39bcbe2fe4870acd8bab.generated.txt)

[root](#folder-pipeline) [configuration](#folder-pipeline-configuration) [constants](#folder-pipeline-configuration-constants)

## stage.constants.ts

- Subject: stage
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 50

Blank lines 33

Bytes 2624

Definitions 33

Exported 33

Callable 0

Call edges 0

isolated flow 33

Findings no anomalies

QUALITY_ENTRYPOINTS:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DOCS_ENTRYPOINTS:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CONTEXT_ENTRYPOINTS:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PATTERNS_ENTRYPOINTS:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

STATS_ENTRYPOINTS:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SCRIPT_ENTRYPOINTS:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BUILD_ENTRYPOINTS:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CONTENT_ENTRYPOINTS:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SOCIAL_ENTRYPOINTS:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CODEMOD_ENTRYPOINTS:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CODEMOD_VALIDATORS:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RULE_ENTRYPOINTS:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

VITEST_COMMAND:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LOCKFILE_COMMAND:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MOCKS_MARKER:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GATE_LABEL:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ESLINT_GLOB:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SPELLING_EXTENSIONS:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DOCUMENT_SPELLING_ROOTS:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TSCONFIG:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

APP_ID:48
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MEMBER_MANIFEST:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SELF_GOVERNED_KEY:52
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PACKAGE_FILE:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SCRIPTS_KEY:56
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DELEGATED_SCRIPTS:58
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LIST_SEPARATOR:63
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MESSAGE_SEPARATOR:65
**isolated** · `in 0` · `out 0`
calls: none
called by: none

COMMAND_JOIN:67
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MS_PER_SECOND:69
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DURATION_DECIMALS:71
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NUMBER_LOCALE:73
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GATE_FLAGS:75
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 142 steps

### Syntax kinds

string_fragment 55

identifier 51

string 46

export_statement 33

lexical_declaration 33

variable_declarator 33

call_expression 17

arguments 17

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

parenthesized_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.efa3e6b750887a0da0011cfbe89cd7d5a7f010ff655a253ffb8e6d13ed91c9b5.generated.txt)

[root](#folder-pipeline) [configuration](#folder-pipeline-configuration) [constants](#folder-pipeline-configuration-constants)

## violation.constants.ts

- Subject: violation
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 24

Blank lines 11

Bytes 842

Definitions 12

Exported 12

Callable 0

Call edges 0

isolated flow 12

Findings no anomalies

COUNT_KEYWORDS:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DIGITS:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SOURCE_EXTENSIONS:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MIN_FINDING_PARTS:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SGR_OPEN:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SGR_END:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SGR_BODY:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GAP_CHARS:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MIN_GAP:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CARRIAGE_RETURN:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

POSITION_SEPARATOR:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MESSAGE_JOIN:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 45 steps

### Syntax kinds

string 47

string_fragment 42

identifier 15

export_statement 12

lexical_declaration 12

variable_declarator 12

escape_sequence 6

type_annotation 5

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.8b85eaf943ae7c19f85d5ea4031704fa4f429c4dc0e6120ae918b2840332cd1a.generated.txt)

[root](#folder-pipeline) [configuration](#folder-pipeline-configuration)

## strings

A **concern** on the **product** layer holding **3** files, **200** lines of code, **52** definitions and **0** call edges.

### Stats

Files 3

Lines of code 200

Blank lines 49

Bytes 9754

Definitions 52

Exported 52

Callable 35

Call edges 0

leaf flow 29

isolated flow 23

Findings no anomalies

### Files

[invocation.strings.ts](#file-pipeline-configuration-strings-invocation-strings-ts)

- Subject: invocation
- Concern: strings
- Layer: product
- 10 lines of code
- 9 definitions
- 0 call edges

[stage.strings.ts](#file-pipeline-configuration-strings-stage-strings-ts)

- Subject: stage
- Concern: strings
- Layer: product
- 98 lines of code
- 35 definitions
- 0 call edges

[step.strings.ts](#file-pipeline-configuration-strings-step-strings-ts)

- Subject: step
- Concern: strings
- Layer: product
- 92 lines of code
- 8 definitions
- 0 call edges

[root](#folder-pipeline) [configuration](#folder-pipeline-configuration) [strings](#folder-pipeline-configuration-strings)

## invocation.strings.ts

- Subject: invocation
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 10

Blank lines 8

Bytes 877

Definitions 9

Exported 9

Callable 0

Call edges 0

isolated flow 9

Findings no anomalies

GATE_COMMAND:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GATE_SUMMARY:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BYPASS_FLAG:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RUN_FLAG:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MEMBER_FLAG:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ONLY_FLAG:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TAG_FLAG:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SKIP_TAG_FLAG:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REPORT_FLAG:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 27 steps

### Syntax kinds

export_statement 9

lexical_declaration 9

variable_declarator 9

identifier 9

string 9

string_fragment 9

program 1

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.c85a4391c920342668a5d687d74eb14c8a2d00062767d8016c3b953dd2873331.generated.txt)

[root](#folder-pipeline) [configuration](#folder-pipeline-configuration) [strings](#folder-pipeline-configuration-strings)

## stage.strings.ts

- Subject: stage
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 98

Blank lines 34

Bytes 5022

Definitions 35

Exported 35

Callable 29

Call edges 0

leaf flow 23

isolated flow 12

Findings no anomalies

bypassNote:50
**leaf** · `in 2` · `out 0`
calls: none
called by: [runStages](40-Anatomy.GovLab-Pipeline#file-pipeline-core-coordinators-stage-coordinator-ts), [printHeader](40-Anatomy.GovLab-Pipeline#file-pipeline-core-reporters-stage-reporter-ts)

elapsedNote:98
**leaf** · `in 2` · `out 0`
calls: none
called by: [runSingleUnit](40-Anatomy.GovLab-Pipeline#file-pipeline-core-coordinators-stage-coordinator-ts), [runSub](40-Anatomy.GovLab-Pipeline#file-pipeline-core-coordinators-stage-coordinator-ts)

exitNote:102
**leaf** · `in 2` · `out 0`
calls: none
called by: [runSub](40-Anatomy.GovLab-Pipeline#file-pipeline-core-coordinators-stage-coordinator-ts), [abort](40-Anatomy.GovLab-Pipeline#file-pipeline-core-reporters-stage-reporter-ts)

unknownSlugs:22
**leaf** · `in 1` · `out 0`
calls: none
called by: [argErrorsOf](40-Anatomy.GovLab-Pipeline#file-pipeline-core-selectors-stage-selector-ts)

concurrentGroup:30
**leaf** · `in 1` · `out 0`
calls: none
called by: [runParallelUnit](40-Anatomy.GovLab-Pipeline#file-pipeline-core-coordinators-stage-coordinator-ts)

failedInGroup:34
**leaf** · `in 1` · `out 0`
calls: none
called by: [runParallelUnit](40-Anatomy.GovLab-Pipeline#file-pipeline-core-coordinators-stage-coordinator-ts)

failedTitle:38
**leaf** · `in 1` · `out 0`
calls: none
called by: [abort](40-Anatomy.GovLab-Pipeline#file-pipeline-core-reporters-stage-reporter-ts)

commandLine:42
**leaf** · `in 1` · `out 0`
calls: none
called by: [abort](40-Anatomy.GovLab-Pipeline#file-pipeline-core-reporters-stage-reporter-ts)

notRunLine:46
**leaf** · `in 1` · `out 0`
calls: none
called by: [abort](40-Anatomy.GovLab-Pipeline#file-pipeline-core-reporters-stage-reporter-ts)

scopeNote:54
**leaf** · `in 1` · `out 0`
calls: none
called by: [scopeNoteOf](40-Anatomy.GovLab-Pipeline#file-pipeline-core-reporters-stage-reporter-ts)

headerLine:58
**leaf** · `in 1` · `out 0`
calls: none
called by: [printHeader](40-Anatomy.GovLab-Pipeline#file-pipeline-core-reporters-stage-reporter-ts)

bypassedStage:62
**leaf** · `in 1` · `out 0`
calls: none
called by: [printHeader](40-Anatomy.GovLab-Pipeline#file-pipeline-core-reporters-stage-reporter-ts)

totalsLine:74
**leaf** · `in 1` · `out 0`
calls: none
called by: [printReportSummary](40-Anatomy.GovLab-Pipeline#file-pipeline-core-reporters-stage-reporter-ts)

passedLine:78
**leaf** · `in 1` · `out 0`
calls: none
called by: [runStages](40-Anatomy.GovLab-Pipeline#file-pipeline-core-coordinators-stage-coordinator-ts)

violationsWritten:82
**leaf** · `in 1` · `out 0`
calls: none
called by: [flushViolations](40-Anatomy.GovLab-Pipeline#file-pipeline-core-coordinators-report-coordinator-ts)

reportWritten:86
**leaf** · `in 1` · `out 0`
calls: none
called by: [runReport](40-Anatomy.GovLab-Pipeline#file-pipeline-core-coordinators-report-coordinator-ts)

stageHeading:90
**leaf** · `in 1` · `out 0`
calls: none
called by: [printStageHeading](40-Anatomy.GovLab-Pipeline#file-pipeline-core-reporters-stage-reporter-ts)

stepLine:94
**leaf** · `in 1` · `out 0`
calls: none
called by: [runSingleUnit](40-Anatomy.GovLab-Pipeline#file-pipeline-core-coordinators-stage-coordinator-ts)

countNote:110
**leaf** · `in 1` · `out 0`
calls: none
called by: [countTag](40-Anatomy.GovLab-Pipeline#file-pipeline-core-reporters-stage-reporter-ts)

outputDivider:114
**leaf** · `in 1` · `out 0`
calls: none
called by: [printFailures](40-Anatomy.GovLab-Pipeline#file-pipeline-core-coordinators-stage-coordinator-ts)

failedOutputDivider:118
**leaf** · `in 1` · `out 0`
calls: none
called by: [printReportSummary](40-Anatomy.GovLab-Pipeline#file-pipeline-core-reporters-stage-reporter-ts)

reportTitle:122
**leaf** · `in 1` · `out 0`
calls: none
called by: [printReportSummary](40-Anatomy.GovLab-Pipeline#file-pipeline-core-reporters-stage-reporter-ts)

tableRow:126
**leaf** · `in 1` · `out 0`
calls: none
called by: [printReportSummary](40-Anatomy.GovLab-Pipeline#file-pipeline-core-reporters-stage-reporter-ts)

PARALLEL_GROUP:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

INDEX_FAILED:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

noQualityRoot:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REPORT_TABLE_HEAD:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REPORT_TABLE_DIVIDER:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

unknownMembers:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

skippedWide:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

allPassed:66
**isolated** · `in 0` · `out 0`
calls: none
called by: none

someFailed:70
**isolated** · `in 0` · `out 0`
calls: none
called by: none

exitMark:106
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PASS_MARK:130
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FAIL_MARK:132
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 406 steps

### Syntax kinds

identifier 192

type_annotation 83

predefined_type 83

string_fragment 81

required_parameter 54

template_substitution 54

export_statement 35

lexical_declaration 35

### Once only

program 1

escape_sequence 1

ternary_expression 1

binary_expression 1

number 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.1557d8576f34d1be77be10b4e430e1fb29544cce28f9bfd8d75ba33cea84caee.generated.txt)

[root](#folder-pipeline) [configuration](#folder-pipeline-configuration) [strings](#folder-pipeline-configuration-strings)

## step.strings.ts

- Subject: step
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 92

Blank lines 7

Bytes 3855

Definitions 8

Exported 8

Callable 6

Call edges 0

leaf flow 6

isolated flow 2

Findings no anomalies

typecheckLabel:77
**leaf** · `in 1` · `out 0`
calls: none
called by: [prepareStage](40-Anatomy.GovLab-Pipeline#file-pipeline-core-factories-stage-factory-ts)

removeCommentsLabel:81
**leaf** · `in 1` · `out 0`
calls: none
called by: [autoFixStage](40-Anatomy.GovLab-Pipeline#file-pipeline-core-factories-stage-factory-ts)

lintLabel:85
**leaf** · `in 1` · `out 0`
calls: none
called by: [lintingStage](40-Anatomy.GovLab-Pipeline#file-pipeline-core-factories-stage-factory-ts)

htmlhintLabel:89
**leaf** · `in 1` · `out 0`
calls: none
called by: [surfaceSteps](40-Anatomy.GovLab-Pipeline#file-pipeline-core-factories-stage-factory-ts)

stylelintLabel:93
**leaf** · `in 1` · `out 0`
calls: none
called by: [surfaceSteps](40-Anatomy.GovLab-Pipeline#file-pipeline-core-factories-stage-factory-ts)

delegatedLabel:97
**leaf** · `in 1` · `out 0`
calls: none
called by: [delegatedSteps](40-Anatomy.GovLab-Pipeline#file-pipeline-core-loaders-package-loader-ts)

STAGE_LABELS:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

STEP_LABELS:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 133 steps

### Syntax kinds

string_fragment 76

pair 70

property_identifier 70

string 70

identifier 28

type_annotation 13

predefined_type 13

export_statement 8

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.1785378f323fe396524843f47744d3ff96160f37ac8304900ee9754b0b18a815.generated.txt)

[root](#folder-pipeline)

## core

A **container** holding **19** files, **1107** lines of code, **192** definitions and **131** call edges.

### Stats

Files 19

Lines of code 1107

Blank lines 92

Bytes 47497

Definitions 192

Exported 106

Callable 94

Call edges 131

isolated flow 133

relay flow 22

leaf flow 21

entry flow 16

Findings no anomalies

### Folders

[adapters](#folder-pipeline-core-adapters)

A **concern** on the **infrastructure** layer holding **1** file, **77** lines of code, **9** definitions and **2** call edges.

[converters](#folder-pipeline-core-converters)

A **concern** on the **processing** layer holding **5** files, **244** lines of code, **55** definitions and **10** call edges.

[coordinators](#folder-pipeline-core-coordinators)

A **concern** on the **application** layer holding **2** files, **191** lines of code, **40** definitions and **43** call edges.

[factories](#folder-pipeline-core-factories)

A **concern** on the **infrastructure** layer holding **4** files, **348** lines of code, **36** definitions and **39** call edges.

[formatters](#folder-pipeline-core-formatters)

A **concern** on the **processing** layer holding **1** file, **4** lines of code, **1** definition and **0** call edges.

[loaders](#folder-pipeline-core-loaders)

A **concern** on the **infrastructure** layer holding **1** file, **39** lines of code, **11** definitions and **1** call edge.

[reporters](#folder-pipeline-core-reporters)

A **concern** on the **operations** layer holding **1** file, **94** lines of code, **13** definitions and **33** call edges.

[resolvers](#folder-pipeline-core-resolvers)

A **concern** on the **infrastructure** layer holding **1** file, **14** lines of code, **1** definition and **0** call edges.

[selectors](#folder-pipeline-core-selectors)

A **concern** on the **application** layer holding **2** files, **85** lines of code, **24** definitions and **3** call edges.

[stores](#folder-pipeline-core-stores)

A **concern** on the **application** layer holding **1** file, **11** lines of code, **2** definitions and **0** call edges.

[root](#folder-pipeline) [core](#folder-pipeline-core)

## adapters

A **concern** on the **infrastructure** layer holding **1** file, **77** lines of code, **9** definitions and **2** call edges.

### Stats

Files 1

Lines of code 77

Blank lines 4

Bytes 2805

Definitions 9

Exported 8

Callable 6

Call edges 2

isolated flow 7

entry flow 1

leaf flow 1

Findings no anomalies

the folder's walk 282 steps

### Files

[shell.adapter.ts](#file-pipeline-core-adapters-shell-adapter-ts)

- Subject: shell
- Concern: adapter
- Layer: infrastructure
- 77 lines of code
- 9 definitions
- 2 call edges

[root](#folder-pipeline) [core](#folder-pipeline-core) [adapters](#folder-pipeline-core-adapters)

## shell.adapter.ts

- Subject: shell
- Concern: adapter
- Layer: infrastructure

### Stats

Files 1

Lines of code 77

Blank lines 4

Bytes 2805

Definitions 9

Exported 8

Callable 6

Call edges 2

isolated flow 7

entry flow 1

leaf flow 1

Findings no anomalies

relay:63
**leaf** · `in 2` · `out 0`
calls: none
called by: [runTee](40-Anatomy.GovLab-Pipeline#file-pipeline-core-adapters-shell-adapter-ts), [runTee](40-Anatomy.GovLab-Pipeline#file-pipeline-core-adapters-shell-adapter-ts)

runTee:55
**entry** · `in 0` · `out 2`
calls: [relay](40-Anatomy.GovLab-Pipeline#file-pipeline-core-adapters-shell-adapter-ts), [relay](40-Anatomy.GovLab-Pipeline#file-pipeline-core-adapters-shell-adapter-ts)
called by: none

spawnCommand:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

runCaptured:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

collect:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

runLive:42
**isolated** · `in 0` · `out 0`
calls: none
called by: none

child:61
**isolated** · `in 0` · `out 0`
calls: none
called by: none

chunks:62
**isolated** · `in 0` · `out 0`
calls: none
called by: none

text:64
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 282 steps

### Syntax kinds

identifier 113

property_identifier 38

arguments 34

member_expression 33

type_annotation 31

call_expression 31

string 24

required_parameter 23

### Once only

program 1

type_query 1

spread_element 1

true 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.8aa5b4d5b4298fe281596ad643d6380f81e43daa3ce4d080030caf8cbbd34a39.generated.txt)

[root](#folder-pipeline) [core](#folder-pipeline-core)

## converters

A **concern** on the **processing** layer holding **5** files, **244** lines of code, **55** definitions and **10** call edges.

### Stats

Files 5

Lines of code 244

Blank lines 26

Bytes 10360

Definitions 55

Exported 38

Callable 25

Call edges 10

isolated flow 45

leaf flow 5

entry flow 3

relay flow 2

Findings no anomalies

the folder's walk 1203 steps

### Files

[environment.converter.ts](#file-pipeline-core-converters-environment-converter-ts)

- Subject: environment
- Concern: converter
- Layer: processing
- 13 lines of code
- 5 definitions
- 0 call edges

[invocation.converter.ts](#file-pipeline-core-converters-invocation-converter-ts)

- Subject: invocation
- Concern: converter
- Layer: processing
- 22 lines of code
- 2 definitions
- 6 call edges

[report.converter.ts](#file-pipeline-core-converters-report-converter-ts)

- Subject: report
- Concern: converter
- Layer: processing
- 56 lines of code
- 11 definitions
- 3 call edges

[stage.converter.ts](#file-pipeline-core-converters-stage-converter-ts)

- Subject: stage
- Concern: converter
- Layer: processing
- 26 lines of code
- 6 definitions
- 0 call edges

[violation.converter.ts](#file-pipeline-core-converters-violation-converter-ts)

- Subject: violation
- Concern: converter
- Layer: processing
- 127 lines of code
- 31 definitions
- 1 call edges

[root](#folder-pipeline) [core](#folder-pipeline-core) [converters](#folder-pipeline-core-converters)

## environment.converter.ts

- Subject: environment
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 13

Blank lines 3

Bytes 794

Definitions 5

Exported 5

Callable 3

Call edges 0

isolated flow 5

Findings no anomalies

withPathEntry:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

segments:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

withNodeOption:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

base:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

stageBinDir:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 80 steps

### Syntax kinds

identifier 36

member_expression 11

property_identifier 11

type_annotation 8

predefined_type 8

call_expression 7

arguments 7

string 5

### Once only

program 1

named_imports 1

import_specifier 1

number 1

template_string 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.39b214b3e4160095ebb1bb675b743e298cdd16496aae95767e7178a75d8ae034.generated.txt)

[root](#folder-pipeline) [core](#folder-pipeline-core) [converters](#folder-pipeline-core-converters)

## invocation.converter.ts

- Subject: invocation
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 22

Blank lines 2

Bytes 938

Definitions 2

Exported 1

Callable 2

Call edges 6

entry flow 1

leaf flow 1

Findings no anomalies

listOf:5
**leaf** · `in 6` · `out 0`
calls: none
called by: [stageArgsOf](40-Anatomy.GovLab-Pipeline#file-pipeline-core-converters-invocation-converter-ts), [stageArgsOf](40-Anatomy.GovLab-Pipeline#file-pipeline-core-converters-invocation-converter-ts), [stageArgsOf](40-Anatomy.GovLab-Pipeline#file-pipeline-core-converters-invocation-converter-ts), [stageArgsOf](40-Anatomy.GovLab-Pipeline#file-pipeline-core-converters-invocation-converter-ts), [stageArgsOf](40-Anatomy.GovLab-Pipeline#file-pipeline-core-converters-invocation-converter-ts), [stageArgsOf](40-Anatomy.GovLab-Pipeline#file-pipeline-core-converters-invocation-converter-ts)

stageArgsOf:14
**entry** · `in 0` · `out 6`
calls: [listOf](40-Anatomy.GovLab-Pipeline#file-pipeline-core-converters-invocation-converter-ts), [listOf](40-Anatomy.GovLab-Pipeline#file-pipeline-core-converters-invocation-converter-ts), [listOf](40-Anatomy.GovLab-Pipeline#file-pipeline-core-converters-invocation-converter-ts), [listOf](40-Anatomy.GovLab-Pipeline#file-pipeline-core-converters-invocation-converter-ts), [listOf](40-Anatomy.GovLab-Pipeline#file-pipeline-core-converters-invocation-converter-ts), [listOf](40-Anatomy.GovLab-Pipeline#file-pipeline-core-converters-invocation-converter-ts)
called by: none

the file's walk 106 steps

### Syntax kinds

identifier 45

property_identifier 20

arguments 14

call_expression 13

member_expression 13

pair 7

import_specifier 6

required_parameter 6

### Once only

program 1

generic_type 1

type_arguments 1

new_expression 1

binary_expression 1

number 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.60de719e111caaf65d2dc0865a6ab9c6a60b1939fd5b44920afcabceaeaed73c.generated.txt)

[root](#folder-pipeline) [core](#folder-pipeline-core) [converters](#folder-pipeline-core-converters)

## report.converter.ts

- Subject: report
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 56

Blank lines 6

Bytes 2655

Definitions 11

Exported 8

Callable 6

Call edges 3

isolated flow 5

leaf flow 3

relay flow 2

entry flow 1

Findings no anomalies

rowOf:7
**relay** · `in 3` · `out 1`
calls: [lastCount](40-Anatomy.GovLab-Pipeline#file-pipeline-core-selectors-violation-selector-ts)
called by: [rowsOf](40-Anatomy.GovLab-Pipeline#file-pipeline-core-converters-report-converter-ts), [runSingleUnit](40-Anatomy.GovLab-Pipeline#file-pipeline-core-coordinators-stage-coordinator-ts), [runSub](40-Anatomy.GovLab-Pipeline#file-pipeline-core-coordinators-stage-coordinator-ts)

buildArtifact:48
**relay** · `in 2` · `out 1`
calls: [stageArtifacts](40-Anatomy.GovLab-Pipeline#file-pipeline-core-converters-report-converter-ts)
called by: [flushReports](40-Anatomy.GovLab-Pipeline#file-pipeline-core-coordinators-report-coordinator-ts), [runReport](40-Anatomy.GovLab-Pipeline#file-pipeline-core-coordinators-report-coordinator-ts)

outputOf:11
**leaf** · `in 1` · `out 0`
calls: none
called by: [recordRow](40-Anatomy.GovLab-Pipeline#file-pipeline-core-coordinators-report-coordinator-ts)

tallyByStage:21
**leaf** · `in 1` · `out 0`
calls: none
called by: [printReportSummary](40-Anatomy.GovLab-Pipeline#file-pipeline-core-reporters-stage-reporter-ts)

stageArtifacts:34
**leaf** · `in 1` · `out 0`
calls: none
called by: [buildArtifact](40-Anatomy.GovLab-Pipeline#file-pipeline-core-converters-report-converter-ts)

rowsOf:15
**entry** · `in 0` · `out 1`
calls: [rowOf](40-Anatomy.GovLab-Pipeline#file-pipeline-core-converters-report-converter-ts)
called by: none

tallies:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

entry:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

order:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

stageRows:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

failed:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 297 steps

### Syntax kinds

identifier 105

property_identifier 76

member_expression 47

pair 29

required_parameter 21

number 21

arguments 19

binary_expression 19

### Once only

program 1

generic_type 1

for_in_statement 1

expression_statement 1

array 1

spread_element 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.0923bb7aaf0e8ac4215c46460c331679cdf6b37d699355090e7485b73ff75ead.generated.txt)

[root](#folder-pipeline) [core](#folder-pipeline-core) [converters](#folder-pipeline-core-converters)

## stage.converter.ts

- Subject: stage
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 26

Blank lines 4

Bytes 1162

Definitions 6

Exported 6

Callable 4

Call edges 0

isolated flow 6

Findings no anomalies

stepCount:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

labelsOf:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

planUnits:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

flat:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

to:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

stageLabels:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 147 steps

### Syntax kinds

identifier 50

property_identifier 33

member_expression 25

required_parameter 12

type_annotation 11

formal_parameters 10

call_expression 8

arguments 8

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

string_fragment 1

readonly_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.3aa454a57dc0e2db6e3cafcf05661c8d920c26c12c8c1d8395014cb90434e6ca.generated.txt)

[root](#folder-pipeline) [core](#folder-pipeline-core) [converters](#folder-pipeline-core-converters)

## violation.converter.ts

- Subject: violation
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 127

Blank lines 11

Bytes 4811

Definitions 31

Exported 18

Callable 10

Call edges 1

isolated flow 29

entry flow 1

leaf flow 1

Findings no anomalies

numberOr:76
**leaf** · `in 1` · `out 0`
calls: none
called by: [findingOf](40-Anatomy.GovLab-Pipeline#file-pipeline-core-converters-violation-converter-ts)

findingOf:81
**entry** · `in 0` · `out 1`
calls: [numberOr](40-Anatomy.GovLab-Pipeline#file-pipeline-core-converters-violation-converter-ts)
called by: none

ROOT_POSIX:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sgrEnd:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

stripAnsi:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

out:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

withoutTrailingReturn:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

gapEnd:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

scan:42
**isolated** · `in 0` · `out 0`
calls: none
called by: none

splitOnGaps:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

start:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

at:52
**isolated** · `in 0` · `out 0`
calls: none
called by: none

end:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fileHeaderOf:65
**isolated** · `in 0` · `out 0`
calls: none
called by: none

posix:69
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parts:82
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rest]:86
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[lineText, columnText]: 87

**isolated** · `in 0` · `out 0`
calls: none
called by: none

lineNumber:88
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rule:92
**isolated** · `in 0` · `out 0`
calls: none
called by: none

message:93
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parseViolations:97
**isolated** · `in 0` · `out 0`
calls: none
called by: none

current:99
**isolated** · `in 0` · `out 0`
calls: none
called by: none

line:101
**isolated** · `in 0` · `out 0`
calls: none
called by: none

header:102
**isolated** · `in 0` · `out 0`
calls: none
called by: none

finding:103
**isolated** · `in 0` · `out 0`
calls: none
called by: none

buildViolations:112
**isolated** · `in 0` · `out 0`
calls: none
called by: none

files:118
**isolated** · `in 0` · `out 0`
calls: none
called by: none

unparsed:119
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parsed:121
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sorted:129
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 573 steps

### Syntax kinds

identifier 246

property_identifier 74

member_expression 67

arguments 59

call_expression 57

lexical_declaration 37

variable_declarator 37

binary_expression 36

### Once only

program 1

template_string 1

template_substitution 1

undefined 1

rest_pattern 1

readonly_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.d7f873c65d925dc37fe46a17ac928971d02e4d29f1465d07da1ef77ebf840ebc.generated.txt)

[root](#folder-pipeline) [core](#folder-pipeline-core)

## coordinators

A **concern** on the **application** layer holding **2** files, **191** lines of code, **40** definitions and **43** call edges.

### Stats

Files 2

Lines of code 191

Blank lines 13

Bytes 8914

Definitions 40

Exported 17

Callable 13

Call edges 43

isolated flow 27

relay flow 10

entry flow 3

Findings no anomalies

the folder's walk 1028 steps

### Files

[report.coordinator.ts](#file-pipeline-core-coordinators-report-coordinator-ts)

- Subject: report
- Concern: coordinator
- Layer: application
- 65 lines of code
- 13 definitions
- 14 call edges

[stage.coordinator.ts](#file-pipeline-core-coordinators-stage-coordinator-ts)

- Subject: stage
- Concern: coordinator
- Layer: application
- 126 lines of code
- 27 definitions
- 29 call edges

[root](#folder-pipeline) [core](#folder-pipeline-core) [coordinators](#folder-pipeline-core-coordinators)

## report.coordinator.ts

- Subject: report
- Concern: coordinator
- Layer: application

### Stats

Files 1

Lines of code 65

Blank lines 6

Bytes 3322

Definitions 13

Exported 9

Callable 6

Call edges 14

isolated flow 7

relay flow 5

entry flow 1

Findings no anomalies

recordRow:10
**relay** · `in 4` · `out 1`
calls: [outputOf](40-Anatomy.GovLab-Pipeline#file-pipeline-core-converters-report-converter-ts)
called by: [reportSub](40-Anatomy.GovLab-Pipeline#file-pipeline-core-coordinators-report-coordinator-ts), [reportUnit](40-Anatomy.GovLab-Pipeline#file-pipeline-core-coordinators-report-coordinator-ts), [runSingleUnit](40-Anatomy.GovLab-Pipeline#file-pipeline-core-coordinators-stage-coordinator-ts), [runSub](40-Anatomy.GovLab-Pipeline#file-pipeline-core-coordinators-stage-coordinator-ts)

flushReports:24
**relay** · `in 3` · `out 2`
calls: [buildArtifact](40-Anatomy.GovLab-Pipeline#file-pipeline-core-converters-report-converter-ts), [flushViolations](40-Anatomy.GovLab-Pipeline#file-pipeline-core-coordinators-report-coordinator-ts)
called by: [runParallelUnit](40-Anatomy.GovLab-Pipeline#file-pipeline-core-coordinators-stage-coordinator-ts), [runSingleUnit](40-Anatomy.GovLab-Pipeline#file-pipeline-core-coordinators-stage-coordinator-ts), [runStages](40-Anatomy.GovLab-Pipeline#file-pipeline-core-coordinators-stage-coordinator-ts)

flushViolations:14
**relay** · `in 2` · `out 1`
calls: [violationsWritten](40-Anatomy.GovLab-Pipeline#file-pipeline-configuration-strings-stage-strings-ts)
called by: [flushReports](40-Anatomy.GovLab-Pipeline#file-pipeline-core-coordinators-report-coordinator-ts), [runReport](40-Anatomy.GovLab-Pipeline#file-pipeline-core-coordinators-report-coordinator-ts)

runReport:52
**relay** · `in 1` · `out 4`
calls: [reportWritten](40-Anatomy.GovLab-Pipeline#file-pipeline-configuration-strings-stage-strings-ts), [buildArtifact](40-Anatomy.GovLab-Pipeline#file-pipeline-core-converters-report-converter-ts), [flushViolations](40-Anatomy.GovLab-Pipeline#file-pipeline-core-coordinators-report-coordinator-ts), [printReportSummary](40-Anatomy.GovLab-Pipeline#file-pipeline-core-reporters-stage-reporter-ts)
called by: [runStages](40-Anatomy.GovLab-Pipeline#file-pipeline-core-coordinators-stage-coordinator-ts)

reportSub:33
**relay** · `in 1` · `out 2`
calls: [recordRow](40-Anatomy.GovLab-Pipeline#file-pipeline-core-coordinators-report-coordinator-ts), [reportLine](40-Anatomy.GovLab-Pipeline#file-pipeline-core-reporters-stage-reporter-ts)
called by: [reportUnit](40-Anatomy.GovLab-Pipeline#file-pipeline-core-coordinators-report-coordinator-ts)

reportUnit:40
**entry** · `in 0` · `out 4`
calls: [recordRow](40-Anatomy.GovLab-Pipeline#file-pipeline-core-coordinators-report-coordinator-ts), [reportSub](40-Anatomy.GovLab-Pipeline#file-pipeline-core-coordinators-report-coordinator-ts), [printStageHeading](40-Anatomy.GovLab-Pipeline#file-pipeline-core-reporters-stage-reporter-ts), [reportLine](40-Anatomy.GovLab-Pipeline#file-pipeline-core-reporters-stage-reporter-ts)
called by: none

{ violationsPath, writeReport }:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

artifact:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

outcome:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

row:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rows:57
**isolated** · `in 0` · `out 0`
calls: none
called by: none

acc:58
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ reportPath, writeReport }:62
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 358 steps

### Syntax kinds

identifier 156

member_expression 53

property_identifier 53

arguments 36

call_expression 35

type_annotation 20

type_identifier 19

import_specifier 18

### Once only

program 1

new_expression 1

readonly_type 1

number 1

assignment_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.0013cd26f431f453270668be5cbe51dbcd69a65d53e624beedf47a9218843b69.generated.txt)

[root](#folder-pipeline) [core](#folder-pipeline-core) [coordinators](#folder-pipeline-core-coordinators)

## stage.coordinator.ts

- Subject: stage
- Concern: coordinator
- Layer: application

### Stats

Files 1

Lines of code 126

Blank lines 7

Bytes 5592

Definitions 27

Exported 8

Callable 7

Call edges 29

isolated flow 20

relay flow 5

entry flow 2

Findings no anomalies

runParallelUnit:47
**relay** · `in 1` · `out 6`
calls: [concurrentGroup](40-Anatomy.GovLab-Pipeline#file-pipeline-configuration-strings-stage-strings-ts), [failedInGroup](40-Anatomy.GovLab-Pipeline#file-pipeline-configuration-strings-stage-strings-ts), [flushReports](40-Anatomy.GovLab-Pipeline#file-pipeline-core-coordinators-report-coordinator-ts), [printFailures](40-Anatomy.GovLab-Pipeline#file-pipeline-core-coordinators-stage-coordinator-ts), [seconds](40-Anatomy.GovLab-Pipeline#file-pipeline-core-formatters-stage-formatter-ts), [abort](40-Anatomy.GovLab-Pipeline#file-pipeline-core-reporters-stage-reporter-ts)
called by: [runUnit](40-Anatomy.GovLab-Pipeline#file-pipeline-core-coordinators-stage-coordinator-ts)

runSingleUnit:71
**relay** · `in 1` · `out 6`
calls: [elapsedNote](40-Anatomy.GovLab-Pipeline#file-pipeline-configuration-strings-stage-strings-ts), [stepLine](40-Anatomy.GovLab-Pipeline#file-pipeline-configuration-strings-stage-strings-ts), [rowOf](40-Anatomy.GovLab-Pipeline#file-pipeline-core-converters-report-converter-ts), [flushReports](40-Anatomy.GovLab-Pipeline#file-pipeline-core-coordinators-report-coordinator-ts), [recordRow](40-Anatomy.GovLab-Pipeline#file-pipeline-core-coordinators-report-coordinator-ts), [abort](40-Anatomy.GovLab-Pipeline#file-pipeline-core-reporters-stage-reporter-ts)
called by: [runUnit](40-Anatomy.GovLab-Pipeline#file-pipeline-core-coordinators-stage-coordinator-ts)

runUnit:95
**relay** · `in 1` · `out 3`
calls: [runParallelUnit](40-Anatomy.GovLab-Pipeline#file-pipeline-core-coordinators-stage-coordinator-ts), [runSingleUnit](40-Anatomy.GovLab-Pipeline#file-pipeline-core-coordinators-stage-coordinator-ts), [printStageHeading](40-Anatomy.GovLab-Pipeline#file-pipeline-core-reporters-stage-reporter-ts)
called by: [runPlan](40-Anatomy.GovLab-Pipeline#file-pipeline-core-coordinators-stage-coordinator-ts)

printFailures:39
**relay** · `in 1` · `out 2`
calls: [outputDivider](40-Anatomy.GovLab-Pipeline#file-pipeline-configuration-strings-stage-strings-ts), [printOutput](40-Anatomy.GovLab-Pipeline#file-pipeline-core-reporters-stage-reporter-ts)
called by: [runParallelUnit](40-Anatomy.GovLab-Pipeline#file-pipeline-core-coordinators-stage-coordinator-ts)

runPlan:100
**relay** · `in 1` · `out 1`
calls: [runUnit](40-Anatomy.GovLab-Pipeline#file-pipeline-core-coordinators-stage-coordinator-ts)
called by: [runStages](40-Anatomy.GovLab-Pipeline#file-pipeline-core-coordinators-stage-coordinator-ts)

runStages:107
**entry** · `in 0` · `out 7`
calls: [bypassNote](40-Anatomy.GovLab-Pipeline#file-pipeline-configuration-strings-stage-strings-ts), [passedLine](40-Anatomy.GovLab-Pipeline#file-pipeline-configuration-strings-stage-strings-ts), [flushReports](40-Anatomy.GovLab-Pipeline#file-pipeline-core-coordinators-report-coordinator-ts), [runReport](40-Anatomy.GovLab-Pipeline#file-pipeline-core-coordinators-report-coordinator-ts), [runPlan](40-Anatomy.GovLab-Pipeline#file-pipeline-core-coordinators-stage-coordinator-ts), [seconds](40-Anatomy.GovLab-Pipeline#file-pipeline-core-formatters-stage-formatter-ts), [printHeader](40-Anatomy.GovLab-Pipeline#file-pipeline-core-reporters-stage-reporter-ts)
called by: none

runSub:26
**entry** · `in 0` · `out 4`
calls: [elapsedNote](40-Anatomy.GovLab-Pipeline#file-pipeline-configuration-strings-stage-strings-ts), [exitNote](40-Anatomy.GovLab-Pipeline#file-pipeline-configuration-strings-stage-strings-ts), [rowOf](40-Anatomy.GovLab-Pipeline#file-pipeline-core-converters-report-converter-ts), [recordRow](40-Anatomy.GovLab-Pipeline#file-pipeline-core-coordinators-report-coordinator-ts)
called by: none

startedSub:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parallel:48
**isolated** · `in 0` · `out 0`
calls: none
called by: none

groupStart:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

groupLabel:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

range:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

results:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

failed:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tag:72
**isolated** · `in 0` · `out 0`
calls: none
called by: none

stepLabel:73
**isolated** · `in 0` · `out 0`
calls: none
called by: none

command:74
**isolated** · `in 0` · `out 0`
calls: none
called by: none

startedStep:76
**isolated** · `in 0` · `out 0`
calls: none
called by: none

outcome:77
**isolated** · `in 0` · `out 0`
calls: none
called by: none

elapsed:79
**isolated** · `in 0` · `out 0`
calls: none
called by: none

errors:112
**isolated** · `in 0` · `out 0`
calls: none
called by: none

active:116
**isolated** · `in 0` · `out 0`
calls: none
called by: none

bypassed:120
**isolated** · `in 0` · `out 0`
calls: none
called by: none

units:121
**isolated** · `in 0` · `out 0`
calls: none
called by: none

total:122
**isolated** · `in 0` · `out 0`
calls: none
called by: none

run:123
**isolated** · `in 0` · `out 0`
calls: none
called by: none

startedAll:124
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 670 steps

### Syntax kinds

identifier 302

property_identifier 116

member_expression 103

arguments 71

call_expression 70

template_substitution 40

import_specifier 39

lexical_declaration 29

### Once only

program 1

for_in_statement 1

subscript_expression 1

optional_chain 1

escape_sequence 1

export_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.253def28af39039c17b1156cf6846e503f5dbc9271cc34fccdb8adb56b8f0266.generated.txt)

[root](#folder-pipeline) [core](#folder-pipeline-core)

## factories

A **concern** on the **infrastructure** layer holding **4** files, **348** lines of code, **36** definitions and **39** call edges.

### Stats

Files 4

Lines of code 348

Blank lines 22

Bytes 15306

Definitions 36

Exported 18

Callable 23

Call edges 39

isolated flow 20

leaf flow 8

entry flow 5

relay flow 3

Findings no anomalies

the folder's walk 1076 steps

### Files

[build.factory.ts](#file-pipeline-core-factories-build-factory-ts)

- Subject: build
- Concern: factory
- Layer: infrastructure
- 46 lines of code
- 3 definitions
- 6 call edges

[plan.factory.ts](#file-pipeline-core-factories-plan-factory-ts)

- Subject: plan
- Concern: factory
- Layer: infrastructure
- 60 lines of code
- 13 definitions
- 0 call edges

[stage.factory.ts](#file-pipeline-core-factories-stage-factory-ts)

- Subject: stage
- Concern: factory
- Layer: infrastructure
- 147 lines of code
- 12 definitions
- 22 call edges

[validation.factory.ts](#file-pipeline-core-factories-validation-factory-ts)

- Subject: validation
- Concern: factory
- Layer: infrastructure
- 95 lines of code
- 8 definitions
- 11 call edges

[root](#folder-pipeline) [core](#folder-pipeline-core) [factories](#folder-pipeline-core-factories)

## build.factory.ts

- Subject: build
- Concern: factory
- Layer: infrastructure

### Stats

Files 1

Lines of code 46

Blank lines 3

Bytes 1977

Definitions 3

Exported 1

Callable 3

Call edges 6

leaf flow 2

entry flow 1

Findings no anomalies

derive:11
**leaf** · `in 4` · `out 0`
calls: none
called by: [buildStage](40-Anatomy.GovLab-Pipeline#file-pipeline-core-factories-build-factory-ts), [buildStage](40-Anatomy.GovLab-Pipeline#file-pipeline-core-factories-build-factory-ts), [buildStage](40-Anatomy.GovLab-Pipeline#file-pipeline-core-factories-build-factory-ts), [buildStage](40-Anatomy.GovLab-Pipeline#file-pipeline-core-factories-build-factory-ts)

generate:15
**leaf** · `in 2` · `out 0`
calls: none
called by: [buildStage](40-Anatomy.GovLab-Pipeline#file-pipeline-core-factories-build-factory-ts), [buildStage](40-Anatomy.GovLab-Pipeline#file-pipeline-core-factories-build-factory-ts)

buildStage:19
**entry** · `in 0` · `out 6`
calls: [derive](40-Anatomy.GovLab-Pipeline#file-pipeline-core-factories-build-factory-ts), [derive](40-Anatomy.GovLab-Pipeline#file-pipeline-core-factories-build-factory-ts), [derive](40-Anatomy.GovLab-Pipeline#file-pipeline-core-factories-build-factory-ts), [derive](40-Anatomy.GovLab-Pipeline#file-pipeline-core-factories-build-factory-ts), [generate](40-Anatomy.GovLab-Pipeline#file-pipeline-core-factories-build-factory-ts), [generate](40-Anatomy.GovLab-Pipeline#file-pipeline-core-factories-build-factory-ts)
called by: none

the file's walk 114 steps

### Syntax kinds

identifier 45

string_fragment 25

property_identifier 25

string 15

pair 13

member_expression 12

import_specifier 10

call_expression 10

### Once only

program 1

export_statement 1

false 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.dcbeb61a6662344bcbdc7fe880600085fccec3132b75b21e86e4bc7069e0c660.generated.txt)

[root](#folder-pipeline) [core](#folder-pipeline-core) [factories](#folder-pipeline-core-factories)

## plan.factory.ts

- Subject: plan
- Concern: factory
- Layer: infrastructure

### Stats

Files 1

Lines of code 60

Blank lines 4

Bytes 2156

Definitions 13

Exported 7

Callable 4

Call edges 0

isolated flow 13

Findings no anomalies

STAGES:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

isDir:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

scopeOf:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

scopedDirs:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

hasApp:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tsconfigs:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

stagesFor:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

full:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

scoped:52
**isolated** · `in 0` · `out 0`
calls: none
called by: none

skippedWide:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

wide:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

scope:61
**isolated** · `in 0` · `out 0`
calls: none
called by: none

stages:62
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 228 steps

### Syntax kinds

identifier 93

property_identifier 25

member_expression 22

import_specifier 18

required_parameter 15

call_expression 14

arguments 14

lexical_declaration 13

### Once only

program 1

parenthesized_type 1

function_type 1

union_type 1

null 1

type_predicate_annotation 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.10e2807db8623ca7ab185425617710d75759cff0d51a35782d8e8454504be3e1.generated.txt)

[root](#folder-pipeline) [core](#folder-pipeline-core) [factories](#folder-pipeline-core-factories)

## stage.factory.ts

- Subject: stage
- Concern: factory
- Layer: infrastructure

### Stats

Files 1

Lines of code 147

Blank lines 9

Bytes 5996

Definitions 12

Exported 9

Callable 10

Call edges 22

isolated flow 5

entry flow 3

leaf flow 3

relay flow 1

Findings no anomalies

codemod:69
**leaf** · `in 7` · `out 0`
calls: none
called by: [autoFixStage](40-Anatomy.GovLab-Pipeline#file-pipeline-core-factories-stage-factory-ts), [autoFixStage](40-Anatomy.GovLab-Pipeline#file-pipeline-core-factories-stage-factory-ts), [autoFixStage](40-Anatomy.GovLab-Pipeline#file-pipeline-core-factories-stage-factory-ts), [autoFixStage](40-Anatomy.GovLab-Pipeline#file-pipeline-core-factories-stage-factory-ts), [autoFixStage](40-Anatomy.GovLab-Pipeline#file-pipeline-core-factories-stage-factory-ts), [autoFixStage](40-Anatomy.GovLab-Pipeline#file-pipeline-core-factories-stage-factory-ts), [autoFixStage](40-Anatomy.GovLab-Pipeline#file-pipeline-core-factories-stage-factory-ts)

shortName:23
**leaf** · `in 5` · `out 0`
calls: none
called by: [autoFixStage](40-Anatomy.GovLab-Pipeline#file-pipeline-core-factories-stage-factory-ts), [lintingStage](40-Anatomy.GovLab-Pipeline#file-pipeline-core-factories-stage-factory-ts), [prepareStage](40-Anatomy.GovLab-Pipeline#file-pipeline-core-factories-stage-factory-ts), [surfaceSteps](40-Anatomy.GovLab-Pipeline#file-pipeline-core-factories-stage-factory-ts), [surfaceSteps](40-Anatomy.GovLab-Pipeline#file-pipeline-core-factories-stage-factory-ts)

group:27
**leaf** · `in 4` · `out 0`
calls: none
called by: [autoFixStage](40-Anatomy.GovLab-Pipeline#file-pipeline-core-factories-stage-factory-ts), [lintingStage](40-Anatomy.GovLab-Pipeline#file-pipeline-core-factories-stage-factory-ts), [lintingStage](40-Anatomy.GovLab-Pipeline#file-pipeline-core-factories-stage-factory-ts), [prepareStage](40-Anatomy.GovLab-Pipeline#file-pipeline-core-factories-stage-factory-ts)

surfaceSteps:106
**relay** · `in 1` · `out 4`
calls: [htmlhintLabel](40-Anatomy.GovLab-Pipeline#file-pipeline-configuration-strings-step-strings-ts), [stylelintLabel](40-Anatomy.GovLab-Pipeline#file-pipeline-configuration-strings-step-strings-ts), [shortName](40-Anatomy.GovLab-Pipeline#file-pipeline-core-factories-stage-factory-ts), [shortName](40-Anatomy.GovLab-Pipeline#file-pipeline-core-factories-stage-factory-ts)
called by: [lintingStage](40-Anatomy.GovLab-Pipeline#file-pipeline-core-factories-stage-factory-ts)

autoFixStage:68
**entry** · `in 0` · `out 10`
calls: [removeCommentsLabel](40-Anatomy.GovLab-Pipeline#file-pipeline-configuration-strings-step-strings-ts), [codemod](40-Anatomy.GovLab-Pipeline#file-pipeline-core-factories-stage-factory-ts), [codemod](40-Anatomy.GovLab-Pipeline#file-pipeline-core-factories-stage-factory-ts), [codemod](40-Anatomy.GovLab-Pipeline#file-pipeline-core-factories-stage-factory-ts), [codemod](40-Anatomy.GovLab-Pipeline#file-pipeline-core-factories-stage-factory-ts), [codemod](40-Anatomy.GovLab-Pipeline#file-pipeline-core-factories-stage-factory-ts), [codemod](40-Anatomy.GovLab-Pipeline#file-pipeline-core-factories-stage-factory-ts), [codemod](40-Anatomy.GovLab-Pipeline#file-pipeline-core-factories-stage-factory-ts), [group](40-Anatomy.GovLab-Pipeline#file-pipeline-core-factories-stage-factory-ts), [shortName](40-Anatomy.GovLab-Pipeline#file-pipeline-core-factories-stage-factory-ts)
called by: none

lintingStage:124
**entry** · `in 0` · `out 5`
calls: [lintLabel](40-Anatomy.GovLab-Pipeline#file-pipeline-configuration-strings-step-strings-ts), [group](40-Anatomy.GovLab-Pipeline#file-pipeline-core-factories-stage-factory-ts), [group](40-Anatomy.GovLab-Pipeline#file-pipeline-core-factories-stage-factory-ts), [shortName](40-Anatomy.GovLab-Pipeline#file-pipeline-core-factories-stage-factory-ts), [surfaceSteps](40-Anatomy.GovLab-Pipeline#file-pipeline-core-factories-stage-factory-ts)
called by: none

prepareStage:31
**entry** · `in 0` · `out 3`
calls: [typecheckLabel](40-Anatomy.GovLab-Pipeline#file-pipeline-configuration-strings-step-strings-ts), [group](40-Anatomy.GovLab-Pipeline#file-pipeline-core-factories-stage-factory-ts), [shortName](40-Anatomy.GovLab-Pipeline#file-pipeline-core-factories-stage-factory-ts)
called by: none

unusedStage:56
**isolated** · `in 0` · `out 0`
calls: none
called by: none

formatStage:97
**isolated** · `in 0` · `out 0`
calls: none
called by: none

testingStage:143
**isolated** · `in 0` · `out 0`
calls: none
called by: none

targets:144
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tests:145
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 433 steps

### Syntax kinds

identifier 158

property_identifier 132

member_expression 69

pair 63

string_fragment 57

call_expression 37

arguments 37

object 27

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.d0fc3dad97a9f47672e9cd1e71c0a1c2338c2af83cb11dcb53baf5c7c41b2708.generated.txt)

[root](#folder-pipeline) [core](#folder-pipeline-core) [factories](#folder-pipeline-core-factories)

## validation.factory.ts

- Subject: validation
- Concern: factory
- Layer: infrastructure

### Stats

Files 1

Lines of code 95

Blank lines 6

Bytes 5177

Definitions 8

Exported 1

Callable 6

Call edges 11

leaf flow 3

isolated flow 2

relay flow 2

entry flow 1

Findings no anomalies

built:20
**leaf** · `in 5` · `out 0`
calls: none
called by: [appSteps](40-Anatomy.GovLab-Pipeline#file-pipeline-core-factories-validation-factory-ts), [appSteps](40-Anatomy.GovLab-Pipeline#file-pipeline-core-factories-validation-factory-ts), [appSteps](40-Anatomy.GovLab-Pipeline#file-pipeline-core-factories-validation-factory-ts), [appSteps](40-Anatomy.GovLab-Pipeline#file-pipeline-core-factories-validation-factory-ts), [appSteps](40-Anatomy.GovLab-Pipeline#file-pipeline-core-factories-validation-factory-ts)

spellingStep:69
**leaf** · `in 2` · `out 0`
calls: none
called by: [spellingSteps](40-Anatomy.GovLab-Pipeline#file-pipeline-core-factories-validation-factory-ts), [validationStage](40-Anatomy.GovLab-Pipeline#file-pipeline-core-factories-validation-factory-ts)

appSteps:24
**relay** · `in 1` · `out 6`
calls: [built](40-Anatomy.GovLab-Pipeline#file-pipeline-core-factories-validation-factory-ts), [built](40-Anatomy.GovLab-Pipeline#file-pipeline-core-factories-validation-factory-ts), [built](40-Anatomy.GovLab-Pipeline#file-pipeline-core-factories-validation-factory-ts), [built](40-Anatomy.GovLab-Pipeline#file-pipeline-core-factories-validation-factory-ts), [built](40-Anatomy.GovLab-Pipeline#file-pipeline-core-factories-validation-factory-ts), [selfGovernedSteps](40-Anatomy.GovLab-Pipeline#file-pipeline-core-loaders-package-loader-ts)
called by: [validationStage](40-Anatomy.GovLab-Pipeline#file-pipeline-core-factories-validation-factory-ts)

spellingSteps:78
**relay** · `in 1` · `out 1`
calls: [spellingStep](40-Anatomy.GovLab-Pipeline#file-pipeline-core-factories-validation-factory-ts)
called by: [validationStage](40-Anatomy.GovLab-Pipeline#file-pipeline-core-factories-validation-factory-ts)

validatorSteps:42
**leaf** · `in 1` · `out 0`
calls: none
called by: [validationStage](40-Anatomy.GovLab-Pipeline#file-pipeline-core-factories-validation-factory-ts)

validationStage:82
**entry** · `in 0` · `out 4`
calls: [appSteps](40-Anatomy.GovLab-Pipeline#file-pipeline-core-factories-validation-factory-ts), [spellingStep](40-Anatomy.GovLab-Pipeline#file-pipeline-core-factories-validation-factory-ts), [spellingSteps](40-Anatomy.GovLab-Pipeline#file-pipeline-core-factories-validation-factory-ts), [validatorSteps](40-Anatomy.GovLab-Pipeline#file-pipeline-core-factories-validation-factory-ts)
called by: none

roots:70
**isolated** · `in 0` · `out 0`
calls: none
called by: none

extensions:71
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 301 steps

### Syntax kinds

identifier 125

property_identifier 90

string_fragment 64

pair 51

member_expression 39

template_substitution 30

template_string 29

object 25

### Once only

program 1

ternary_expression 1

binary_expression 1

number 1

export_statement 1

false 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.06529a47044d7571bd3bdf598b1c54d6f7e90d5941fd3b38d8cef368ca69b564.generated.txt)

[root](#folder-pipeline) [core](#folder-pipeline-core)

## formatters

A **concern** on the **processing** layer holding **1** file, **4** lines of code, **1** definition and **0** call edges.

### Stats

Files 1

Lines of code 4

Blank lines 1

Bytes 248

Definitions 1

Exported 1

Callable 1

Call edges 0

leaf flow 1

Findings no anomalies

the folder's walk 20 steps

### Files

[stage.formatter.ts](#file-pipeline-core-formatters-stage-formatter-ts)

- Subject: stage
- Concern: formatter
- Layer: processing
- 4 lines of code
- 1 definitions
- 0 call edges

[root](#folder-pipeline) [core](#folder-pipeline-core) [formatters](#folder-pipeline-core-formatters)

## stage.formatter.ts

- Subject: stage
- Concern: formatter
- Layer: processing

### Stats

Files 1

Lines of code 4

Blank lines 1

Bytes 248

Definitions 1

Exported 1

Callable 1

Call edges 0

leaf flow 1

Findings no anomalies

seconds:3
**leaf** · `in 3` · `out 0`
calls: none
called by: [runParallelUnit](40-Anatomy.GovLab-Pipeline#file-pipeline-core-coordinators-stage-coordinator-ts), [runStages](40-Anatomy.GovLab-Pipeline#file-pipeline-core-coordinators-stage-coordinator-ts), [printReportSummary](40-Anatomy.GovLab-Pipeline#file-pipeline-core-reporters-stage-reporter-ts)

the file's walk 20 steps

### Syntax kinds

identifier 9

import_specifier 2

type_annotation 2

predefined_type 2

call_expression 2

member_expression 2

parenthesized_expression 2

binary_expression 2

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

string 1

string_fragment 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.1e9129a2d0ba6fb452b3f4eceab6c57c93473efc00a62132a679d326570640bf.generated.txt)

[root](#folder-pipeline) [core](#folder-pipeline-core)

## loaders

A **concern** on the **infrastructure** layer holding **1** file, **39** lines of code, **11** definitions and **1** call edge.

### Stats

Files 1

Lines of code 39

Blank lines 4

Bytes 1778

Definitions 11

Exported 1

Callable 4

Call edges 1

isolated flow 9

entry flow 1

leaf flow 1

Findings no anomalies

the folder's walk 177 steps

### Files

[package.loader.ts](#file-pipeline-core-loaders-package-loader-ts)

- Subject: package
- Concern: loader
- Layer: infrastructure
- 39 lines of code
- 11 definitions
- 1 call edges

[root](#folder-pipeline) [core](#folder-pipeline-core) [loaders](#folder-pipeline-core-loaders)

## package.loader.ts

- Subject: package
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 39

Blank lines 4

Bytes 1778

Definitions 11

Exported 1

Callable 4

Call edges 1

isolated flow 9

entry flow 1

leaf flow 1

Findings no anomalies

selfGovernedSteps:41
**leaf** · `in 1` · `out 0`
calls: none
called by: [appSteps](40-Anatomy.GovLab-Pipeline#file-pipeline-core-factories-validation-factory-ts)

delegatedSteps:30
**entry** · `in 0` · `out 1`
calls: [delegatedLabel](40-Anatomy.GovLab-Pipeline#file-pipeline-configuration-strings-step-strings-ts)
called by: none

fieldOf:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

declared:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

value:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

readJson:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

dir:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

manifest:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

scripts:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

script:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

command:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 177 steps

### Syntax kinds

identifier 85

arguments 22

call_expression 20

import_specifier 12

string 12

string_fragment 12

lexical_declaration 11

variable_declarator 11

### Once only

program 1

union_type 1

literal_type 1

arrow_function 1

array_pattern 1

object 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.ee3ce942229924715e7428750ad22702610cd14d5b8de492c737eeb706a2bed0.generated.txt)

[root](#folder-pipeline) [core](#folder-pipeline-core)

## reporters

A **concern** on the **operations** layer holding **1** file, **94** lines of code, **13** definitions and **33** call edges.

### Stats

Files 1

Lines of code 94

Blank lines 9

Bytes 3708

Definitions 13

Exported 11

Callable 9

Call edges 33

relay flow 7

isolated flow 4

leaf flow 2

Findings no anomalies

the folder's walk 437 steps

### Files

[stage.reporter.ts](#file-pipeline-core-reporters-stage-reporter-ts)

- Subject: stage
- Concern: reporter
- Layer: operations
- 94 lines of code
- 13 definitions
- 33 call edges

[root](#folder-pipeline) [core](#folder-pipeline-core) [reporters](#folder-pipeline-core-reporters)

## stage.reporter.ts

- Subject: stage
- Concern: reporter
- Layer: operations

### Stats

Files 1

Lines of code 94

Blank lines 9

Bytes 3708

Definitions 13

Exported 11

Callable 9

Call edges 33

relay flow 7

isolated flow 4

leaf flow 2

Findings no anomalies

line:31
**leaf** · `in 14` · `out 0`
calls: none
called by: [abort](40-Anatomy.GovLab-Pipeline#file-pipeline-core-reporters-stage-reporter-ts), [abort](40-Anatomy.GovLab-Pipeline#file-pipeline-core-reporters-stage-reporter-ts), [abort](40-Anatomy.GovLab-Pipeline#file-pipeline-core-reporters-stage-reporter-ts), [printHeader](40-Anatomy.GovLab-Pipeline#file-pipeline-core-reporters-stage-reporter-ts), [printHeader](40-Anatomy.GovLab-Pipeline#file-pipeline-core-reporters-stage-reporter-ts), [printHeader](40-Anatomy.GovLab-Pipeline#file-pipeline-core-reporters-stage-reporter-ts), [printReportSummary](40-Anatomy.GovLab-Pipeline#file-pipeline-core-reporters-stage-reporter-ts), [printReportSummary](40-Anatomy.GovLab-Pipeline#file-pipeline-core-reporters-stage-reporter-ts), [printReportSummary](40-Anatomy.GovLab-Pipeline#file-pipeline-core-reporters-stage-reporter-ts), [printReportSummary](40-Anatomy.GovLab-Pipeline#file-pipeline-core-reporters-stage-reporter-ts), [printReportSummary](40-Anatomy.GovLab-Pipeline#file-pipeline-core-reporters-stage-reporter-ts), [printReportSummary](40-Anatomy.GovLab-Pipeline#file-pipeline-core-reporters-stage-reporter-ts), [printStageHeading](40-Anatomy.GovLab-Pipeline#file-pipeline-core-reporters-stage-reporter-ts), [reportLine](40-Anatomy.GovLab-Pipeline#file-pipeline-core-reporters-stage-reporter-ts)

abort:45
**relay** · `in 2` · `out 7`
calls: [commandLine](40-Anatomy.GovLab-Pipeline#file-pipeline-configuration-strings-stage-strings-ts), [exitNote](40-Anatomy.GovLab-Pipeline#file-pipeline-configuration-strings-stage-strings-ts), [failedTitle](40-Anatomy.GovLab-Pipeline#file-pipeline-configuration-strings-stage-strings-ts), [notRunLine](40-Anatomy.GovLab-Pipeline#file-pipeline-configuration-strings-stage-strings-ts), [line](40-Anatomy.GovLab-Pipeline#file-pipeline-core-reporters-stage-reporter-ts), [line](40-Anatomy.GovLab-Pipeline#file-pipeline-core-reporters-stage-reporter-ts), [line](40-Anatomy.GovLab-Pipeline#file-pipeline-core-reporters-stage-reporter-ts)
called by: [runParallelUnit](40-Anatomy.GovLab-Pipeline#file-pipeline-core-coordinators-stage-coordinator-ts), [runSingleUnit](40-Anatomy.GovLab-Pipeline#file-pipeline-core-coordinators-stage-coordinator-ts)

printStageHeading:39
**relay** · `in 2` · `out 2`
calls: [stageHeading](40-Anatomy.GovLab-Pipeline#file-pipeline-configuration-strings-stage-strings-ts), [line](40-Anatomy.GovLab-Pipeline#file-pipeline-core-reporters-stage-reporter-ts)
called by: [reportUnit](40-Anatomy.GovLab-Pipeline#file-pipeline-core-coordinators-report-coordinator-ts), [runUnit](40-Anatomy.GovLab-Pipeline#file-pipeline-core-coordinators-stage-coordinator-ts)

reportLine:74
**relay** · `in 2` · `out 2`
calls: [countTag](40-Anatomy.GovLab-Pipeline#file-pipeline-core-reporters-stage-reporter-ts), [line](40-Anatomy.GovLab-Pipeline#file-pipeline-core-reporters-stage-reporter-ts)
called by: [reportSub](40-Anatomy.GovLab-Pipeline#file-pipeline-core-coordinators-report-coordinator-ts), [reportUnit](40-Anatomy.GovLab-Pipeline#file-pipeline-core-coordinators-report-coordinator-ts)

printOutput:35
**leaf** · `in 2` · `out 0`
calls: none
called by: [printFailures](40-Anatomy.GovLab-Pipeline#file-pipeline-core-coordinators-stage-coordinator-ts), [printReportSummary](40-Anatomy.GovLab-Pipeline#file-pipeline-core-reporters-stage-reporter-ts)

printReportSummary:79
**relay** · `in 1` · `out 13`
calls: [failedOutputDivider](40-Anatomy.GovLab-Pipeline#file-pipeline-configuration-strings-stage-strings-ts), [reportTitle](40-Anatomy.GovLab-Pipeline#file-pipeline-configuration-strings-stage-strings-ts), [tableRow](40-Anatomy.GovLab-Pipeline#file-pipeline-configuration-strings-stage-strings-ts), [totalsLine](40-Anatomy.GovLab-Pipeline#file-pipeline-configuration-strings-stage-strings-ts), [tallyByStage](40-Anatomy.GovLab-Pipeline#file-pipeline-core-converters-report-converter-ts), [seconds](40-Anatomy.GovLab-Pipeline#file-pipeline-core-formatters-stage-formatter-ts), [line](40-Anatomy.GovLab-Pipeline#file-pipeline-core-reporters-stage-reporter-ts), [line](40-Anatomy.GovLab-Pipeline#file-pipeline-core-reporters-stage-reporter-ts), [line](40-Anatomy.GovLab-Pipeline#file-pipeline-core-reporters-stage-reporter-ts), [line](40-Anatomy.GovLab-Pipeline#file-pipeline-core-reporters-stage-reporter-ts), [line](40-Anatomy.GovLab-Pipeline#file-pipeline-core-reporters-stage-reporter-ts), [line](40-Anatomy.GovLab-Pipeline#file-pipeline-core-reporters-stage-reporter-ts), [printOutput](40-Anatomy.GovLab-Pipeline#file-pipeline-core-reporters-stage-reporter-ts)
called by: [runReport](40-Anatomy.GovLab-Pipeline#file-pipeline-core-coordinators-report-coordinator-ts)

printHeader:58
**relay** · `in 1` · `out 7`
calls: [bypassedStage](40-Anatomy.GovLab-Pipeline#file-pipeline-configuration-strings-stage-strings-ts), [bypassNote](40-Anatomy.GovLab-Pipeline#file-pipeline-configuration-strings-stage-strings-ts), [headerLine](40-Anatomy.GovLab-Pipeline#file-pipeline-configuration-strings-stage-strings-ts), [line](40-Anatomy.GovLab-Pipeline#file-pipeline-core-reporters-stage-reporter-ts), [line](40-Anatomy.GovLab-Pipeline#file-pipeline-core-reporters-stage-reporter-ts), [line](40-Anatomy.GovLab-Pipeline#file-pipeline-core-reporters-stage-reporter-ts), [scopeNoteOf](40-Anatomy.GovLab-Pipeline#file-pipeline-core-reporters-stage-reporter-ts)
called by: [runStages](40-Anatomy.GovLab-Pipeline#file-pipeline-core-coordinators-stage-coordinator-ts)

scopeNoteOf:54
**relay** · `in 1` · `out 1`
calls: [scopeNote](40-Anatomy.GovLab-Pipeline#file-pipeline-configuration-strings-stage-strings-ts)
called by: [printHeader](40-Anatomy.GovLab-Pipeline#file-pipeline-core-reporters-stage-reporter-ts)

countTag:70
**relay** · `in 1` · `out 1`
calls: [countNote](40-Anatomy.GovLab-Pipeline#file-pipeline-configuration-strings-stage-strings-ts)
called by: [reportLine](40-Anatomy.GovLab-Pipeline#file-pipeline-core-reporters-stage-reporter-ts)

mark:75
**isolated** · `in 0` · `out 0`
calls: none
called by: none

totalViolations:90
**isolated** · `in 0` · `out 0`
calls: none
called by: none

failed:91
**isolated** · `in 0` · `out 0`
calls: none
called by: none

verdict:92
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 437 steps

### Syntax kinds

identifier 207

member_expression 87

property_identifier 87

template_substitution 62

call_expression 44

arguments 44

import_specifier 29

type_annotation 20

### Once only

program 1

null 1

array_pattern 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.dd3c569810cd8fe4035b68b1f9ee66873f55ed1768621967cfbd808a9e89e37c.generated.txt)

[root](#folder-pipeline) [core](#folder-pipeline-core)

## resolvers

A **concern** on the **infrastructure** layer holding **1** file, **14** lines of code, **1** definition and **0** call edges.

### Stats

Files 1

Lines of code 14

Blank lines 1

Bytes 484

Definitions 1

Exported 1

Callable 1

Call edges 0

isolated flow 1

Findings no anomalies

the folder's walk 36 steps

### Files

[shell.resolver.ts](#file-pipeline-core-resolvers-shell-resolver-ts)

- Subject: shell
- Concern: resolver
- Layer: infrastructure
- 14 lines of code
- 1 definitions
- 0 call edges

[root](#folder-pipeline) [core](#folder-pipeline-core) [resolvers](#folder-pipeline-core-resolvers)

## shell.resolver.ts

- Subject: shell
- Concern: resolver
- Layer: infrastructure

### Stats

Files 1

Lines of code 14

Blank lines 1

Bytes 484

Definitions 1

Exported 1

Callable 1

Call edges 0

isolated flow 1

Findings no anomalies

shellFor:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 36 steps

### Syntax kinds

identifier 17

import_specifier 6

pair 4

property_identifier 4

type_annotation 3

import_statement 2

import_clause 2

named_imports 2

### Once only

program 1

export_statement 1

lexical_declaration 1

variable_declarator 1

function_expression 1

formal_parameters 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.2e57a600a048cf4e6e68764f0c7cda4c3ed71be121ca42e9f42b113299df6c48.generated.txt)

[root](#folder-pipeline) [core](#folder-pipeline-core)

## selectors

A **concern** on the **application** layer holding **2** files, **85** lines of code, **24** definitions and **3** call edges.

### Stats

Files 2

Lines of code 85

Blank lines 11

Bytes 3534

Definitions 24

Exported 9

Callable 11

Call edges 3

isolated flow 18

entry flow 3

leaf flow 3

Findings no anomalies

the folder's walk 442 steps

### Files

[stage.selector.ts](#file-pipeline-core-selectors-stage-selector-ts)

- Subject: stage
- Concern: selector
- Layer: application
- 50 lines of code
- 15 definitions
- 2 call edges

[violation.selector.ts](#file-pipeline-core-selectors-violation-selector-ts)

- Subject: violation
- Concern: selector
- Layer: application
- 35 lines of code
- 9 definitions
- 1 call edges

[root](#folder-pipeline) [core](#folder-pipeline-core) [selectors](#folder-pipeline-core-selectors)

## stage.selector.ts

- Subject: stage
- Concern: selector
- Layer: application

### Stats

Files 1

Lines of code 50

Blank lines 8

Bytes 2335

Definitions 15

Exported 6

Callable 8

Call edges 2

isolated flow 12

entry flow 2

leaf flow 1

Findings no anomalies

hits:24
**leaf** · `in 1` · `out 0`
calls: none
called by: [matchesOnly](40-Anatomy.GovLab-Pipeline#file-pipeline-core-selectors-stage-selector-ts)

argErrorsOf:14
**entry** · `in 0` · `out 1`
calls: [unknownSlugs](40-Anatomy.GovLab-Pipeline#file-pipeline-configuration-strings-stage-strings-ts)
called by: none

matchesOnly:29
**entry** · `in 0` · `out 1`
calls: [hits](40-Anatomy.GovLab-Pipeline#file-pipeline-core-selectors-stage-selector-ts)
called by: none

isActive:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

known:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

unknown:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tagsOf:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lower:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

labels:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

matchesTags:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tags:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

narrowParallel:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parallel:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

selectSteps:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

steps:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 314 steps

### Syntax kinds

identifier 117

member_expression 48

property_identifier 48

required_parameter 27

type_annotation 27

arguments 27

call_expression 26

formal_parameters 19

### Once only

program 1

readonly_type 1

new_expression 1

undefined 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.0b48c8b55518034e4f62214ab01a1acd880ebebdc33d8ff03845d370188fab7c.generated.txt)

[root](#folder-pipeline) [core](#folder-pipeline-core) [selectors](#folder-pipeline-core-selectors)

## violation.selector.ts

- Subject: violation
- Concern: selector
- Layer: application

### Stats

Files 1

Lines of code 35

Blank lines 3

Bytes 1199

Definitions 9

Exported 3

Callable 3

Call edges 1

isolated flow 6

leaf flow 2

entry flow 1

Findings no anomalies

countBefore:3
**leaf** · `in 1` · `out 0`
calls: none
called by: [lastCountOf](40-Anatomy.GovLab-Pipeline#file-pipeline-core-selectors-violation-selector-ts)

lastCount:29
**leaf** · `in 1` · `out 0`
calls: none
called by: [rowOf](40-Anatomy.GovLab-Pipeline#file-pipeline-core-converters-report-converter-ts)

lastCountOf:19
**entry** · `in 0` · `out 1`
calls: [countBefore](40-Anatomy.GovLab-Pipeline#file-pipeline-core-selectors-violation-selector-ts)
called by: none

cursor:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

end:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

value:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

from:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lower:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

result:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 128 steps

### Syntax kinds

identifier 62

binary_expression 13

call_expression 11

arguments 11

lexical_declaration 10

variable_declarator 10

type_annotation 9

predefined_type 9

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

ternary_expression 1

unary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.64554a957f9b54d929369096d2a47e083792351686d1aec38b25d4e3512d4a09.generated.txt)

[root](#folder-pipeline) [core](#folder-pipeline-core)

## stores

A **concern** on the **application** layer holding **1** file, **11** lines of code, **2** definitions and **0** call edges.

### Stats

Files 1

Lines of code 11

Blank lines 1

Bytes 360

Definitions 2

Exported 2

Callable 1

Call edges 0

isolated flow 2

Findings no anomalies

the folder's walk 26 steps

### Files

[step.store.ts](#file-pipeline-core-stores-step-store-ts)

- Subject: step
- Concern: store
- Layer: application
- 11 lines of code
- 2 definitions
- 0 call edges

[root](#folder-pipeline) [core](#folder-pipeline-core) [stores](#folder-pipeline-core-stores)

## step.store.ts

- Subject: step
- Concern: store
- Layer: application

### Stats

Files 1

Lines of code 11

Blank lines 1

Bytes 360

Definitions 2

Exported 2

Callable 1

Call edges 0

isolated flow 2

Findings no anomalies

createStepStore:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

collected:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 26 steps

### Syntax kinds

identifier 9

formal_parameters 3

property_identifier 3

import_statement 2

import_clause 2

named_imports 2

import_specifier 2

string 2

### Once only

program 1

export_statement 1

function_expression 1

array_type 1

return_statement 1

object 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.ecbb68bb79c1054c12e4284a9bee6a27eaab9d49876f3f4cb59987d87b6703e5.generated.txt)

[root](#folder-pipeline)

## runtime

A **container** holding **1** file, **67** lines of code, **10** definitions and **0** call edges.

### Stats

Files 1

Lines of code 67

Blank lines 9

Bytes 3069

Definitions 10

Exported 0

Callable 0

Call edges 0

isolated flow 10

Findings no anomalies

the folder's walk 256 steps

### Folders

[entrypoints](#folder-pipeline-runtime-entrypoints)

A **concern** on the **runtime** layer holding **1** file, **67** lines of code, **10** definitions and **0** call edges.

[root](#folder-pipeline) [runtime](#folder-pipeline-runtime)

## entrypoints

A **concern** on the **runtime** layer holding **1** file, **67** lines of code, **10** definitions and **0** call edges.

### Stats

Files 1

Lines of code 67

Blank lines 9

Bytes 3069

Definitions 10

Exported 0

Callable 0

Call edges 0

isolated flow 10

Findings no anomalies

### Files

[validation.entrypoint.ts](#file-pipeline-runtime-entrypoints-validation-entrypoint-ts)

- Subject: validation
- Concern: entrypoint
- Layer: runtime
- 67 lines of code
- 10 definitions
- 0 call edges

[root](#folder-pipeline) [runtime](#folder-pipeline-runtime) [entrypoints](#folder-pipeline-runtime-entrypoints)

## validation.entrypoint.ts

- Subject: validation
- Concern: entrypoint
- Layer: runtime

### Stats

Files 1

Lines of code 67

Blank lines 9

Bytes 3069

Definitions 10

Exported 0

Callable 0

Call edges 0

isolated flow 10

Findings no anomalies

args:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

shell:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

indexStatus:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

config:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ root: qualityRoot }:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

known:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

unknown:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

masterIgnore:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

plan:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

reportPath:65
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 256 steps

### Syntax kinds

identifier 119

property_identifier 38

call_expression 33

arguments 33

import_specifier 32

member_expression 30

string_fragment 25

string 24

### Once only

program 1

object_pattern 1

pair_pattern 1

true 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.ebc0b111e4c5d47c4874cfd257de1723146eafff7c706d94e7e3dbce0936785e.generated.txt)

[root](#folder-pipeline)

## types

A **container** holding **3** files, **173** lines of code, **28** definitions and **0** call edges.

### Stats

Files 3

Lines of code 173

Blank lines 26

Bytes 4086

Definitions 28

Exported 28

Callable 0

Call edges 0

isolated flow 28

Findings no anomalies

the folder's walk 236 steps

### Files

[report.types.ts](#file-pipeline-types-report-types-ts)

- Subject: report
- Concern: types
- Layer: infrastructure
- 31 lines of code
- 5 definitions
- 0 call edges

[shell.types.ts](#file-pipeline-types-shell-types-ts)

- Subject: shell
- Concern: types
- Layer: infrastructure
- 8 lines of code
- 2 definitions
- 0 call edges

[stage.types.ts](#file-pipeline-types-stage-types-ts)

- Subject: stage
- Concern: types
- Layer: infrastructure
- 134 lines of code
- 21 definitions
- 0 call edges

[root](#folder-pipeline) [types](#folder-pipeline-types)

## report.types.ts

- Subject: report
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 31

Blank lines 4

Bytes 702

Definitions 5

Exported 5

Callable 0

Call edges 0

isolated flow 5

Findings no anomalies

Violation:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ViolationsArtifact:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ParsedOutput:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

StepOutput:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

StageTally:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 38 steps

### Syntax kinds

property_signature 23

property_identifier 23

type_annotation 23

predefined_type 23

type_identifier 10

export_statement 5

interface_declaration 5

interface_body 5

### Once only

program 1

object_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.c7d79e9f2f6cef07856be61c5c42e496e31aada96d754b4a2a4cc2338a2be112.generated.txt)

[root](#folder-pipeline) [types](#folder-pipeline-types)

## shell.types.ts

- Subject: shell
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 8

Blank lines 1

Bytes 183

Definitions 2

Exported 2

Callable 0

Call edges 0

isolated flow 2

Findings no anomalies

ShellDescriptor:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CapturedOutcome:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 8 steps

### Syntax kinds

property_signature 4

property_identifier 4

type_annotation 4

predefined_type 4

export_statement 2

interface_declaration 2

type_identifier 2

interface_body 2

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.379e99d3633466645ad6d14a7ac338c4fb3c6073061897ae6ce1e410e5be7376.generated.txt)

[root](#folder-pipeline) [types](#folder-pipeline-types)

## stage.types.ts

- Subject: stage
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 134

Blank lines 21

Bytes 3201

Definitions 21

Exported 21

Callable 0

Call edges 0

isolated flow 21

Findings no anomalies

ParallelStep:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Step:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Stage:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Member:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

StageOptions:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

StagePlan:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

StageScope:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

StageArgs:55
**isolated** · `in 0` · `out 0`
calls: none
called by: none

AbortInfo:65
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HeaderInfo:75
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SubResult:83
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PlannedStep:89
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Unit:95
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ReportRow:103
**isolated** · `in 0` · `out 0`
calls: none
called by: none

StepArtifact:111
**isolated** · `in 0` · `out 0`
calls: none
called by: none

StageArtifact:117
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ReportArtifact:125
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RunOptions:133
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RunContext:139
**isolated** · `in 0` · `out 0`
calls: none
called by: none

StepStore:145
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ActiveRun:150
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 190 steps

### Syntax kinds

type_annotation 99

property_signature 94

property_identifier 94

predefined_type 74

type_identifier 54

export_statement 21

interface_declaration 21

interface_body 21

### Once only

program 1

type_parameters 1

type_parameter 1

object_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.49d18215bf09b9a8fcf9305f0fd043ba396e1ba1bf00bba2a93fd06d3ee2fcf3.generated.txt)

---

[GovLab Patterns](39-Anatomy.GovLab-Patterns) · [GovLab Quality](41-Anatomy.GovLab-Quality)

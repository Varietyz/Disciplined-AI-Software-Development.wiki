# Bane's Lab Content — Anatomy — Bane's Lab

> A member holding 97 files, 5519 lines of code, 1175 definitions and 241 call edges.

Canonical: https://banes-lab.com/anatomy/content

# The Anatomy

Source trees, walks and definitions

# Bane's Lab Content

## Files

- [root](#folder-content)

- [configuration](#folder-content-configuration)

- [constants](#folder-content-configuration-constants)

- [chapter.constants.ts](#file-content-configuration-constants-chapter-constants-ts)
- [contract.constants.ts](#file-content-configuration-constants-contract-constants-ts)
- [coordination.constants.ts](#file-content-configuration-constants-coordination-constants-ts)
- [coverage.constants.ts](#file-content-configuration-constants-coverage-constants-ts)
- [evidence.architecture.constants.ts](#file-content-configuration-constants-evidence-architecture-constants-ts)
- [evidence.chapter.constants.ts](#file-content-configuration-constants-evidence-chapter-constants-ts)
- [evidence.constants.ts](#file-content-configuration-constants-evidence-constants-ts)
- [evidence.ontology.constants.ts](#file-content-configuration-constants-evidence-ontology-constants-ts)
- [evidence.pattern.constants.ts](#file-content-configuration-constants-evidence-pattern-constants-ts)
- [inventory.constants.ts](#file-content-configuration-constants-inventory-constants-ts)
- [leak.constants.ts](#file-content-configuration-constants-leak-constants-ts)
- [panel.constants.ts](#file-content-configuration-constants-panel-constants-ts)
- [readme.constants.ts](#file-content-configuration-constants-readme-constants-ts)
- [seed.constants.ts](#file-content-configuration-constants-seed-constants-ts)
- [source.constants.ts](#file-content-configuration-constants-source-constants-ts)
- [template.constants.ts](#file-content-configuration-constants-template-constants-ts)
- [tone.constants.ts](#file-content-configuration-constants-tone-constants-ts)
- [writing.constants.ts](#file-content-configuration-constants-writing-constants-ts)
- [records](#folder-content-configuration-records)

- [coordination.record.ts](#file-content-configuration-records-coordination-record-ts)
- [writing.record.ts](#file-content-configuration-records-writing-record-ts)
- [strings](#folder-content-configuration-strings)

- [baseline.strings.ts](#file-content-configuration-strings-baseline-strings-ts)
- [chapter.strings.ts](#file-content-configuration-strings-chapter-strings-ts)
- [contract.strings.ts](#file-content-configuration-strings-contract-strings-ts)
- [coordination.strings.ts](#file-content-configuration-strings-coordination-strings-ts)
- [coverage.strings.ts](#file-content-configuration-strings-coverage-strings-ts)
- [derivation.strings.ts](#file-content-configuration-strings-derivation-strings-ts)
- [panel.strings.ts](#file-content-configuration-strings-panel-strings-ts)
- [readme.strings.ts](#file-content-configuration-strings-readme-strings-ts)
- [template.strings.ts](#file-content-configuration-strings-template-strings-ts)
- [core](#folder-content-core)

- [analyzers](#folder-content-core-analyzers)

- [tone.analyzer.ts](#file-content-core-analyzers-tone-analyzer-ts)
- [converters](#folder-content-core-converters)

- [invariant.converter.ts](#file-content-core-converters-invariant-converter-ts)
- [inventory.converter.ts](#file-content-core-converters-inventory-converter-ts)
- [lesson.converter.ts](#file-content-core-converters-lesson-converter-ts)
- [principle.converter.ts](#file-content-core-converters-principle-converter-ts)
- [section.converter.ts](#file-content-core-converters-section-converter-ts)
- [coordinators](#folder-content-core-coordinators)

- [chapter.coordinator.ts](#file-content-core-coordinators-chapter-coordinator-ts)
- [loaders](#folder-content-core-loaders)

- [chapter.loader.ts](#file-content-core-loaders-chapter-loader-ts)
- [coordination.loader.ts](#file-content-core-loaders-coordination-loader-ts)
- [coverage.loader.ts](#file-content-core-loaders-coverage-loader-ts)
- [inventory.loader.ts](#file-content-core-loaders-inventory-loader-ts)
- [leak.loader.ts](#file-content-core-loaders-leak-loader-ts)
- [leak.output.loader.ts](#file-content-core-loaders-leak-output-loader-ts)
- [link.loader.ts](#file-content-core-loaders-link-loader-ts)
- [panel.loader.ts](#file-content-core-loaders-panel-loader-ts)
- [payload.loader.ts](#file-content-core-loaders-payload-loader-ts)
- [readme.loader.ts](#file-content-core-loaders-readme-loader-ts)
- [section.loader.ts](#file-content-core-loaders-section-loader-ts)
- [seed.loader.ts](#file-content-core-loaders-seed-loader-ts)
- [strings.loader.ts](#file-content-core-loaders-strings-loader-ts)
- [matchers](#folder-content-core-matchers)

- [leak.matcher.ts](#file-content-core-matchers-leak-matcher-ts)
- [normalizers](#folder-content-core-normalizers)

- [link.normalizer.ts](#file-content-core-normalizers-link-normalizer-ts)
- [readme.normalizer.ts](#file-content-core-normalizers-readme-normalizer-ts)
- [sentence.normalizer.ts](#file-content-core-normalizers-sentence-normalizer-ts)
- [word.normalizer.ts](#file-content-core-normalizers-word-normalizer-ts)
- [persistence](#folder-content-core-persistence)

- [chapter.persistence.ts](#file-content-core-persistence-chapter-persistence-ts)
- [report.persistence.ts](#file-content-core-persistence-report-persistence-ts)
- [renderers](#folder-content-core-renderers)

- [baseline.renderer.ts](#file-content-core-renderers-baseline-renderer-ts)
- [chapter.renderer.ts](#file-content-core-renderers-chapter-renderer-ts)
- [faq.renderer.ts](#file-content-core-renderers-faq-renderer-ts)
- [markdown.renderer.ts](#file-content-core-renderers-markdown-renderer-ts)
- [readme.renderer.ts](#file-content-core-renderers-readme-renderer-ts)
- [wiki.renderer.ts](#file-content-core-renderers-wiki-renderer-ts)
- [reporters](#folder-content-core-reporters)

- [derivation.reporter.ts](#file-content-core-reporters-derivation-reporter-ts)
- [selectors](#folder-content-core-selectors)

- [payload.selector.ts](#file-content-core-selectors-payload-selector-ts)
- [validators](#folder-content-core-validators)

- [chapter.validator.ts](#file-content-core-validators-chapter-validator-ts)
- [coordination.validator.ts](#file-content-core-validators-coordination-validator-ts)
- [coverage.validator.ts](#file-content-core-validators-coverage-validator-ts)
- [evidence.validator.ts](#file-content-core-validators-evidence-validator-ts)
- [leak.validator.ts](#file-content-core-validators-leak-validator-ts)
- [link.validator.ts](#file-content-core-validators-link-validator-ts)
- [panel.validator.ts](#file-content-core-validators-panel-validator-ts)
- [writing.validator.ts](#file-content-core-validators-writing-validator-ts)
- [runtime](#folder-content-runtime)

- [entrypoints](#folder-content-runtime-entrypoints)

- [chapter.entrypoint.ts](#file-content-runtime-entrypoints-chapter-entrypoint-ts)
- [coordination.entrypoint.ts](#file-content-runtime-entrypoints-coordination-entrypoint-ts)
- [coverage.entrypoint.ts](#file-content-runtime-entrypoints-coverage-entrypoint-ts)
- [inventory.entrypoint.ts](#file-content-runtime-entrypoints-inventory-entrypoint-ts)
- [leak.entrypoint.ts](#file-content-runtime-entrypoints-leak-entrypoint-ts)
- [link.entrypoint.ts](#file-content-runtime-entrypoints-link-entrypoint-ts)
- [seed.entrypoint.ts](#file-content-runtime-entrypoints-seed-entrypoint-ts)
- [template.entrypoint.ts](#file-content-runtime-entrypoints-template-entrypoint-ts)
- [tone.entrypoint.ts](#file-content-runtime-entrypoints-tone-entrypoint-ts)
- [writing.entrypoint.ts](#file-content-runtime-entrypoints-writing-entrypoint-ts)
- [types](#folder-content-types)

- [chapter.types.ts](#file-content-types-chapter-types-ts)
- [coverage.types.ts](#file-content-types-coverage-types-ts)
- [derivation.types.ts](#file-content-types-derivation-types-ts)
- [inventory.types.ts](#file-content-types-inventory-types-ts)
- [leak.types.ts](#file-content-types-leak-types-ts)
- [lesson.types.ts](#file-content-types-lesson-types-ts)
- [panel.types.ts](#file-content-types-panel-types-ts)
- [readme.types.ts](#file-content-types-readme-types-ts)
- [tone.types.ts](#file-content-types-tone-types-ts)
- [writing.types.ts](#file-content-types-writing-types-ts)
- [_manifest.json](#file-content-manifest-json)
- [package.json](#file-content-package-json)
- [README.md](#file-content-readme-md)
- [tsconfig.json](#file-content-tsconfig-json)
- [tsconfig.base.json](#file-content-tsconfig-base-json)

## root

A **member** holding **97** files, **5519** lines of code, **1175** definitions and **241** call edges.

### Stats

Files 97

Lines of code 5519

Blank lines 841

Bytes 255372

Definitions 1175

Exported 725

Callable 308

Call edges 241

isolated flow 954

leaf flow 87

entry flow 81

relay flow 53

Findings no anomalies

### Folders

[configuration](#folder-content-configuration)

A **container** holding **29** files, **1445** lines of code, **377** definitions and **0** call edges.

[core](#folder-content-core)

A **container** holding **43** files, **2998** lines of code, **659** definitions and **217** call edges.

[runtime](#folder-content-runtime)

A **container** holding **10** files, **482** lines of code, **80** definitions and **24** call edges.

[types](#folder-content-types)

A **container** holding **10** files, **285** lines of code, **59** definitions and **0** call edges.

### Files

[_manifest.json](#file-content-manifest-json)

- outside the naming grammar
- 107 lines of code
- 0 definitions
- 0 call edges

[package.json](#file-content-package-json)

- outside the naming grammar
- 45 lines of code
- 0 definitions
- 0 call edges

[README.md](#file-content-readme-md)

- outside the naming grammar
- generated on build
- boundary document
- 104 lines of code
- 0 definitions
- 0 call edges

[tsconfig.json](#file-content-tsconfig-json)

- outside the naming grammar
- 17 lines of code
- 0 definitions
- 0 call edges

[tsconfig.base.json](#file-content-tsconfig-base-json)

- outside the naming grammar
- inherited from above the member
- 36 lines of code
- 0 definitions
- 0 call edges

[root](#folder-content)

## _manifest.json

- outside the naming grammar

### Stats

Files 1

Lines of code 107

Blank lines 0

Bytes 9476

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.b47fa661bf9bd6416026b747388f4e152da42e8cc1ad5310e443c7ffd569e4d7.generated.txt)

[root](#folder-content)

## package.json

- outside the naming grammar

### Stats

Files 1

Lines of code 45

Blank lines 0

Bytes 1934

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.51d1e246aa0a10bbb0859019d4a996a5352ecb6d706c3782e20518d1359ad3b5.generated.txt)

[root](#folder-content)

## README.md

- outside the naming grammar
- generated on build
- boundary document

### Stats

Files 1

Lines of code 104

Blank lines 60

Bytes 7971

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

bare-path:47
**conventions** · path in prose must be a code span — expected: `_code.info.generated/mermaid-charts.generated.md`

The source is served as text at [the document](https://banes-lab.com/static/source/generated/source.87c35b6735b16e6b674a4c74027184013a74683aec4a8723a7b45bbf1d05d735.generated.txt)

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.87c35b6735b16e6b674a4c74027184013a74683aec4a8723a7b45bbf1d05d735.generated.txt)

[root](#folder-content)

## tsconfig.json

- outside the naming grammar

### Stats

Files 1

Lines of code 17

Blank lines 0

Bytes 387

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.b7a369d8465cf5acb3f0f9b3db224cf169ad2c8020aea17dd81e667fdd360036.generated.txt)

[root](#folder-content)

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

[root](#folder-content)

## configuration

A **container** holding **29** files, **1445** lines of code, **377** definitions and **0** call edges.

### Stats

Files 29

Lines of code 1445

Blank lines 353

Bytes 78191

Definitions 377

Exported 361

Callable 5

Call edges 0

isolated flow 376

leaf flow 1

Findings no anomalies

the folder's walk 1881 steps

### Folders

[constants](#folder-content-configuration-constants)

A **concern** on the **infrastructure** layer holding **18** files, **844** lines of code, **204** definitions and **0** call edges.

[records](#folder-content-configuration-records)

A **concern** on the **domain** layer holding **2** files, **277** lines of code, **7** definitions and **0** call edges.

[strings](#folder-content-configuration-strings)

A **concern** on the **product** layer holding **9** files, **324** lines of code, **166** definitions and **0** call edges.

[root](#folder-content) [configuration](#folder-content-configuration)

## constants

A **concern** on the **infrastructure** layer holding **18** files, **844** lines of code, **204** definitions and **0** call edges.

### Stats

Files 18

Lines of code 844

Blank lines 190

Bytes 29718

Definitions 204

Exported 194

Callable 1

Call edges 0

isolated flow 204

Findings no anomalies

### Files

[chapter.constants.ts](#file-content-configuration-constants-chapter-constants-ts)

- Subject: chapter
- Concern: constants
- Layer: infrastructure
- 26 lines of code
- 26 definitions
- 0 call edges

[contract.constants.ts](#file-content-configuration-constants-contract-constants-ts)

- Subject: contract
- Concern: constants
- Layer: infrastructure
- 10 lines of code
- 10 definitions
- 0 call edges

[coordination.constants.ts](#file-content-configuration-constants-coordination-constants-ts)

- Subject: coordination
- Concern: constants
- Layer: infrastructure
- 23 lines of code
- 14 definitions
- 0 call edges

[coverage.constants.ts](#file-content-configuration-constants-coverage-constants-ts)

- Subject: coverage
- Concern: constants
- Layer: infrastructure
- 3 lines of code
- 3 definitions
- 0 call edges

[evidence.architecture.constants.ts](#file-content-configuration-constants-evidence-architecture-constants-ts)

- Subject: evidence
- Concern: constants
- Variant: architecture
- Layer: infrastructure
- 99 lines of code
- 3 definitions
- 0 call edges

[evidence.chapter.constants.ts](#file-content-configuration-constants-evidence-chapter-constants-ts)

- Subject: evidence
- Concern: constants
- Variant: chapter
- Layer: infrastructure
- 163 lines of code
- 4 definitions
- 0 call edges

[evidence.constants.ts](#file-content-configuration-constants-evidence-constants-ts)

- Subject: evidence
- Concern: constants
- Layer: infrastructure
- 29 lines of code
- 3 definitions
- 0 call edges

[evidence.ontology.constants.ts](#file-content-configuration-constants-evidence-ontology-constants-ts)

- Subject: evidence
- Concern: constants
- Variant: ontology
- Layer: infrastructure
- 141 lines of code
- 3 definitions
- 0 call edges

[evidence.pattern.constants.ts](#file-content-configuration-constants-evidence-pattern-constants-ts)

- Subject: evidence
- Concern: constants
- Variant: pattern
- Layer: infrastructure
- 100 lines of code
- 2 definitions
- 0 call edges

[inventory.constants.ts](#file-content-configuration-constants-inventory-constants-ts)

- Subject: inventory
- Concern: constants
- Layer: infrastructure
- 15 lines of code
- 15 definitions
- 0 call edges

[leak.constants.ts](#file-content-configuration-constants-leak-constants-ts)

- Subject: leak
- Concern: constants
- Layer: infrastructure
- 89 lines of code
- 35 definitions
- 0 call edges

[panel.constants.ts](#file-content-configuration-constants-panel-constants-ts)

- Subject: panel
- Concern: constants
- Layer: infrastructure
- 27 lines of code
- 11 definitions
- 0 call edges

[readme.constants.ts](#file-content-configuration-constants-readme-constants-ts)

- Subject: readme
- Concern: constants
- Layer: infrastructure
- 56 lines of code
- 39 definitions
- 0 call edges

[seed.constants.ts](#file-content-configuration-constants-seed-constants-ts)

- Subject: seed
- Concern: constants
- Layer: infrastructure
- 20 lines of code
- 11 definitions
- 0 call edges

[source.constants.ts](#file-content-configuration-constants-source-constants-ts)

- Subject: source
- Concern: constants
- Layer: infrastructure
- 5 lines of code
- 5 definitions
- 0 call edges

[template.constants.ts](#file-content-configuration-constants-template-constants-ts)

- Subject: template
- Concern: constants
- Layer: infrastructure
- 1 lines of code
- 1 definitions
- 0 call edges

[tone.constants.ts](#file-content-configuration-constants-tone-constants-ts)

- Subject: tone
- Concern: constants
- Layer: infrastructure
- 32 lines of code
- 14 definitions
- 0 call edges

[writing.constants.ts](#file-content-configuration-constants-writing-constants-ts)

- Subject: writing
- Concern: constants
- Layer: infrastructure
- 5 lines of code
- 5 definitions
- 0 call edges

[root](#folder-content) [configuration](#folder-content-configuration) [constants](#folder-content-configuration-constants)

## chapter.constants.ts

- Subject: chapter
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 26

Blank lines 25

Bytes 1035

Definitions 26

Exported 26

Callable 0

Call edges 0

isolated flow 26

Findings no anomalies

MARKDOWN_EXTENSION:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

README_FILE:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HOME_FILE:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SIDEBAR_FILE:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FOOTER_FILE:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

OUT_FLAG:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SHAPE_FLAG:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REPOSITORY_SHAPE:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WIKI_SHAPE:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CHAPTER_SHAPES:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CHAPTER_SEPARATOR:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PARAGRAPH_BREAK:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LINK_OPEN:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LINK_MIDDLE:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LINK_CLOSE:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LIST_ITEM:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NESTED_ITEM:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FOLDER_SEPARATOR:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PARENT_FOLDER:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WORD_SEPARATOR:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GROUP_SEPARATOR:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAGE_NUMBER_WIDTH:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAGE_NUMBER_PAD:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FENCE_MARK:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DISCUSSIONS_PATH:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RELEASES_PATH:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 80 steps

### Syntax kinds

identifier 28

export_statement 26

lexical_declaration 26

variable_declarator 26

string 24

string_fragment 23

escape_sequence 6

program 1

### Once only

program 1

as_expression 1

array 1

number 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.975ca1f9b79b4dc9bda5f6bec1cb1d4933e57b1280af72831672087c9f2503aa.generated.txt)

[root](#folder-content) [configuration](#folder-content-configuration) [constants](#folder-content-configuration-constants)

## contract.constants.ts

- Subject: contract
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 10

Blank lines 9

Bytes 423

Definitions 10

Exported 10

Callable 0

Call edges 0

isolated flow 10

Findings no anomalies

INVENTORY_COMMAND:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SEED_COMMAND:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TONE_COMMAND:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LEAK_COMMAND:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

COVERAGE_COMMAND:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CHAPTER_COMMAND:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LINK_COMMAND:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WRITING_COMMAND:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

COORDINATION_COMMAND:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TEMPLATE_COMMAND:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 30 steps

### Syntax kinds

export_statement 10

lexical_declaration 10

variable_declarator 10

identifier 10

string 10

string_fragment 10

program 1

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.5bb3903b49b1ee1bf65090b46e074c02e27f7ee2853837d6f00002065c16aa7c.generated.txt)

[root](#folder-content) [configuration](#folder-content-configuration) [constants](#folder-content-configuration-constants)

## coordination.constants.ts

- Subject: coordination
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 23

Blank lines 13

Bytes 904

Definitions 14

Exported 14

Callable 0

Call edges 0

isolated flow 14

Findings no anomalies

HOST_TERMS:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HOST_LOCATION_KEYS:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BORN_EMPTY_FOLDERS:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

KEEP_FILE:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SHIP_MANIFEST:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SHIP_LIST_KEY:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TEXT_EXTENSIONS:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

INDEX_FILE:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

INDEX_ROW:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

INVOKED_PREFIX:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ACCUMULATOR_FILE:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ENTRIES_BANNER:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ENTRY_HEADING:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SCHEDULE_ROW_FIELD:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 42 steps

### Syntax kinds

string 27

string_fragment 27

export_statement 14

lexical_declaration 14

variable_declarator 14

identifier 14

type_annotation 4

readonly_type 4

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.958d7999b732d3f6fd2b5394c3c3080fa7f4ba0f3cc505f90e93be7ceaa11a97.generated.txt)

[root](#folder-content) [configuration](#folder-content-configuration) [constants](#folder-content-configuration-constants)

## coverage.constants.ts

- Subject: coverage
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 3

Blank lines 2

Bytes 149

Definitions 3

Exported 3

Callable 0

Call edges 0

isolated flow 3

Findings no anomalies

GRAPH_EXPORT_SUFFIX:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CONSTANTS_CONCERN:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CONFIGURATION_CONTAINER:5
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

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.b463a25bf49604dee6394558265a353f50da7ece932ece175d87841538066212.generated.txt)

[root](#folder-content) [configuration](#folder-content-configuration) [constants](#folder-content-configuration-constants)

## evidence.architecture.constants.ts

- Subject: evidence
- Concern: constants
- Variant: architecture
- Layer: infrastructure

### Stats

Files 1

Lines of code 99

Blank lines 2

Bytes 3068

Definitions 3

Exported 1

Callable 0

Call edges 0

isolated flow 3

Findings no anomalies

PRACTICE:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

OUTSIDE:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ARCHITECTURE_ABSENT:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 26 steps

### Syntax kinds

string 100

string_fragment 100

identifier 12

import_statement 3

import_clause 3

named_imports 3

import_specifier 3

lexical_declaration 3

### Once only

program 1

export_statement 1

readonly_type 1

array_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.8878f1326bff8c2c4b78d8f736c4463f594c952c41d59b46fa7ef1e8a4738324.generated.txt)

[root](#folder-content) [configuration](#folder-content-configuration) [constants](#folder-content-configuration-constants)

## evidence.chapter.constants.ts

- Subject: evidence
- Concern: constants
- Variant: chapter
- Layer: infrastructure

### Stats

Files 1

Lines of code 163

Blank lines 2

Bytes 6411

Definitions 4

Exported 1

Callable 0

Call edges 0

isolated flow 4

Findings no anomalies

PRACTICE:87
**isolated** · `in 0` · `out 0`
calls: none
called by: none

OUTSIDE:88
**isolated** · `in 0` · `out 0`
calls: none
called by: none

UNBUILT:89
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CHAPTER_ABSENT:91
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 356 steps

### Syntax kinds

identifier 240

import_specifier 82

array 23

string 22

string_fragment 22

spread_element 22

call_expression 22

arguments 22

### Once only

program 1

export_statement 1

readonly_type 1

array_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.c06afecd15798aac27ca0cbfc7696f8b681a3e1b5d935181fa5bc04be086b344.generated.txt)

[root](#folder-content) [configuration](#folder-content-configuration) [constants](#folder-content-configuration-constants)

## evidence.constants.ts

- Subject: evidence
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 29

Blank lines 3

Bytes 1476

Definitions 3

Exported 1

Callable 1

Call edges 0

isolated flow 3

Findings no anomalies

OUTSIDE_THE_WEB_MEMBER:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

absent:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EVIDENCE_ABSENT:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 76 steps

### Syntax kinds

identifier 39

import_specifier 12

string 12

string_fragment 12

import_statement 8

import_clause 8

named_imports 8

type_annotation 5

### Once only

program 1

function_expression 1

formal_parameters 1

predefined_type 1

statement_block 1

return_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.9ae69b4beba3a81ee7cf988322215e9d6c46fd2eec9c7dd1b753a02f75c3fe8f.generated.txt)

[root](#folder-content) [configuration](#folder-content-configuration) [constants](#folder-content-configuration-constants)

## evidence.ontology.constants.ts

- Subject: evidence
- Concern: constants
- Variant: ontology
- Layer: infrastructure

### Stats

Files 1

Lines of code 141

Blank lines 2

Bytes 4670

Definitions 3

Exported 1

Callable 0

Call edges 0

isolated flow 3

Findings no anomalies

PRACTICE:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

OUTSIDE:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ONTOLOGY_ABSENT:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 66 steps

### Syntax kinds

string 128

string_fragment 128

identifier 39

array 10

import_specifier 9

spread_element 9

call_expression 9

arguments 9

### Once only

program 1

export_statement 1

readonly_type 1

array_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.8016abacf11c2111e770e55e152af3f736b11aea902d29fc60daea917a1008d9.generated.txt)

[root](#folder-content) [configuration](#folder-content-configuration) [constants](#folder-content-configuration-constants)

## evidence.pattern.constants.ts

- Subject: evidence
- Concern: constants
- Variant: pattern
- Layer: infrastructure

### Stats

Files 1

Lines of code 100

Blank lines 2

Bytes 2804

Definitions 2

Exported 1

Callable 0

Call edges 0

isolated flow 2

Findings no anomalies

UNBUILT:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PATTERN_ABSENT:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 18 steps

### Syntax kinds

string 99

string_fragment 99

identifier 8

import_statement 3

import_clause 3

named_imports 3

import_specifier 3

lexical_declaration 2

### Once only

program 1

lookup_type 1

literal_type 1

export_statement 1

readonly_type 1

array_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.5f2f96bf77230eaa85ec03a967e748af8984cabfcf4e3492be1d09d9680f3b22.generated.txt)

[root](#folder-content) [configuration](#folder-content-configuration) [constants](#folder-content-configuration-constants)

## inventory.constants.ts

- Subject: inventory
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 15

Blank lines 14

Bytes 560

Definitions 15

Exported 15

Callable 0

Call edges 0

isolated flow 15

Findings no anomalies

LINE_END:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BACKTICK:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

COLON:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LIST_MARKER:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BOLD_MARK:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LEAD_IN_SEPARATOR:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HEADING_MARK:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GATE_TAIL:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LOCKED_MARKERS:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RULE_PREFIX:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NEVER_WORD:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ALWAYS_WORD:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ARROW:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAREN_OPEN:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAREN_CLOSE:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 45 steps

### Syntax kinds

string 16

export_statement 15

lexical_declaration 15

variable_declarator 15

identifier 15

string_fragment 15

program 1

escape_sequence 1

### Once only

program 1

escape_sequence 1

type_annotation 1

readonly_type 1

array_type 1

predefined_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.fca5e41efbe54d4664dc85f466544923b648d50cc3ac089def4ba6aaa681dd70.generated.txt)

[root](#folder-content) [configuration](#folder-content-configuration) [constants](#folder-content-configuration-constants)

## leak.constants.ts

- Subject: leak
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 89

Blank lines 35

Bytes 2798

Definitions 35

Exported 35

Callable 0

Call edges 0

isolated flow 35

Findings no anomalies

RULE_TAG:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SURFACE_RULE_TAG:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PATH_SEPARATOR:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WORD_SEPARATOR:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PACKAGE_FILE:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

JSON_EXTENSION:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

JSON_FOLDER:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAYLOAD_TABS_KEY:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAYLOAD_SECTIONS_KEY:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAYLOAD_CONTENT_KEY:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAYLOAD_ID_KEY:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAYLOAD_LABEL_KEY:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAYLOAD_TITLE_KEY:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAYLOAD_KIND_KEY:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CODE_KIND:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CODE_FIELD:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MIN_TOKEN_LENGTH:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TOKEN_STOPS:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PRIVATE_TERMS:61
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PRIVATE_ALLOWANCES:82
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PUBLISHED_TEXT_EXTENSIONS:84
**isolated** · `in 0` · `out 0`
calls: none
called by: none

VCS_FOLDER:98
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PUBLISHED_ROOT_KEYS:100
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ESCAPED_SEPARATOR:102
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DERIVE_FLAG:104
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SOURCE_INVENTORY:106
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SOURCE_SEEDS:108
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SOURCE_SURFACE_RULES:110
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SOURCE_PATHS:112
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SOURCE_SCRIPTS:114
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SOURCE_MEMBERS:116
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SOURCE_STAGES:118
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SOURCE_LOCAL_RULES:120
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SOURCE_TAXONOMY:122
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SOURCE_HARNESS:124
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 129 steps

### Syntax kinds

string 69

string_fragment 67

identifier 39

export_statement 35

lexical_declaration 35

variable_declarator 35

property_identifier 13

pair 12

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

call_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.b032b20bfac4a1967d881a4639b7ba834727b26db0b7ddbe11b17c80246a232c.generated.txt)

[root](#folder-content) [configuration](#folder-content-configuration) [constants](#folder-content-configuration-constants)

## panel.constants.ts

- Subject: panel
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 27

Blank lines 10

Bytes 777

Definitions 11

Exported 11

Callable 0

Call edges 0

isolated flow 11

Findings no anomalies

PANEL_KINDS:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TAG_FIELD_BY_KIND:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TAG_WORD_LIMIT:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TAG_SEPARATOR:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CITE_OPEN:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CITE_CLOSE:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LINK_OPEN:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAYLOAD_BLOCKS_KEY:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAYLOAD_SUBSECTIONS_KEY:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAYLOAD_LAYOUT_KEY:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CHAPTER_LAYOUT:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 39 steps

### Syntax kinds

string 29

string_fragment 29

identifier 13

export_statement 11

lexical_declaration 11

variable_declarator 11

array 9

predefined_type 3

### Once only

program 1

number 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.07c39ef06a5fa916df791ef0fb1a7c21a16f452797cc3abd64fc8bcd0d2961a8.generated.txt)

[root](#folder-content) [configuration](#folder-content-configuration) [constants](#folder-content-configuration-constants)

## readme.constants.ts

- Subject: readme
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 56

Blank lines 39

Bytes 2290

Definitions 39

Exported 39

Callable 0

Call edges 0

isolated flow 39

Findings no anomalies

TEACHING_PAGES:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SITE_ONLY_TABS:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REPOSITORY_PAGES:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EXHIBIT_PAGES:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

README_PAGES:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAYLOAD_DESCRIPTION_KEY:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAYLOAD_META_KEY:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAYLOAD_SUBTITLE_KEY:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAYLOAD_INTRO_KEY:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAYLOAD_SUBSECTIONS_KEY:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAYLOAD_BLOCKS_KEY:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAYLOAD_TEXT_KEY:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAYLOAD_PROBLEM_KEY:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAYLOAD_PRINCIPLE_KEY:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LESSON_KIND:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DIAGRAM_KIND:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAYLOAD_DIAGRAM_KEY:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FENCE_LANGUAGE:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ORDERED_ITEM:55
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CENTER_OPEN:57
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CENTER_CLOSE:59
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DETAILS_OPEN:61
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DETAILS_CLOSE:63
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SUMMARY_OPEN:65
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SUMMARY_CLOSE:67
**isolated** · `in 0` · `out 0`
calls: none
called by: none

QUOTE_MARK:69
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HEADING_ONE:71
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HEADING_TWO:73
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HEADING_THREE:75
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BOLD:77
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LOGO_WIDTH:79
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ICON_SIZE:81
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SENTENCE_END:83
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LLMS_ROUTE:85
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ANCHOR_MARK:87
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ANCHOR_SPACE:89
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SPACE:91
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SENTENCE_STOP:93
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LETTERS_AND_DIGITS:95
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 155 steps

### Syntax kinds

identifier 66

export_statement 39

lexical_declaration 39

variable_declarator 39

string 37

string_fragment 37

import_specifier 8

type_annotation 5

### Once only

program 1

type_identifier 1

object 1

spread_element 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.ce4c86f00e5c24fee403abf13ad153315e8ea6e620b566b385947b3f1f853f19.generated.txt)

[root](#folder-content) [configuration](#folder-content-configuration) [constants](#folder-content-configuration-constants)

## seed.constants.ts

- Subject: seed
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 20

Blank lines 11

Bytes 857

Definitions 11

Exported 11

Callable 0

Call edges 0

isolated flow 11

Findings no anomalies

VERIFY_STAGE:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SEED_LEVELS:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SEED_FIELDS:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SLOT_SENTENCE_LEAD:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GATE_HEADING:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

OBJECTOR_WORD:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ITS_PREFIX:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PROFILE_SECTION_HEADING:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PROFILE_PRINCIPLE_MARK:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MODEL_EXTENSION:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SEED_ID_SEPARATOR:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 53 steps

### Syntax kinds

string 20

string_fragment 20

identifier 14

export_statement 11

lexical_declaration 11

variable_declarator 11

type_identifier 8

pair 6

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

readonly_type 1

array_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.bbf6c3942b993a2f406382babec33b1c2b7d8d0fcfb517b3053a46eef877ff77.generated.txt)

[root](#folder-content) [configuration](#folder-content-configuration) [constants](#folder-content-configuration-constants)

## source.constants.ts

- Subject: source
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 5

Blank lines 4

Bytes 263

Definitions 5

Exported 5

Callable 0

Call edges 0

isolated flow 5

Findings no anomalies

SURFACE_POLICY:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

AVOIDANCE_REFERENCE:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

OPERATOR_PROFILE:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MODELS_FOLDER:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

UTF8:9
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

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.df73e0507c8f3b163b612a2a4e7ab9532487ed45b9463d44750ba8d6055a63f3.generated.txt)

[root](#folder-content) [configuration](#folder-content-configuration) [constants](#folder-content-configuration-constants)

## template.constants.ts

- Subject: template
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 1

Blank lines 0

Bytes 47

Definitions 1

Exported 1

Callable 0

Call edges 0

isolated flow 1

Findings no anomalies

TEMPLATE_SUFFIX:1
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

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.700a7c6f3c714f9c6d10fa61e53fb477f089d4ffa92023180ca3046c70e63796.generated.txt)

[root](#folder-content) [configuration](#folder-content-configuration) [constants](#folder-content-configuration-constants)

## tone.constants.ts

- Subject: tone
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 32

Blank lines 13

Bytes 976

Definitions 14

Exported 14

Callable 0

Call edges 0

isolated flow 14

Findings no anomalies

STRINGS_SUFFIX:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TYPESCRIPT_LANGUAGE:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LITERAL_NODE_TYPE:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FIRST_PERSON:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SECOND_PERSON:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

COLLECTIVE_PERSON:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LABEL_MARK:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LABEL_SEPARATORS:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WORD_STOPS:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BASELINE_NAME:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BASELINE_CONCERN:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BASELINE_FILE:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DOC_TYPE:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DOC_STATUS:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 54 steps

### Syntax kinds

string 40

string_fragment 38

identifier 18

export_statement 14

lexical_declaration 14

variable_declarator 14

type_annotation 5

predefined_type 5

### Once only

program 1

readonly_type 1

array_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.80d97305eef10d8a8cd03ba6897236b3b5d758d1e55901354c123aef249c8205.generated.txt)

[root](#folder-content) [configuration](#folder-content-configuration) [constants](#folder-content-configuration-constants)

## writing.constants.ts

- Subject: writing
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 5

Blank lines 4

Bytes 210

Definitions 5

Exported 5

Callable 0

Call edges 0

isolated flow 5

Findings no anomalies

SECTION_MARK:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SIGNOFF_SEPARATOR:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

COORDINATION_PAGE:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

README_FILE:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SECTION_HEADING:9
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

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.8cc4a6f371205c86834f70c528fd8bf2a968cd472f1c66dd0ad6b762d4ca288d.generated.txt)

[root](#folder-content) [configuration](#folder-content-configuration)

## records

A **concern** on the **domain** layer holding **2** files, **277** lines of code, **7** definitions and **0** call edges.

### Stats

Files 2

Lines of code 277

Blank lines 6

Bytes 22806

Definitions 7

Exported 4

Callable 0

Call edges 0

isolated flow 7

Findings no anomalies

### Files

[coordination.record.ts](#file-content-configuration-records-coordination-record-ts)

- Subject: coordination
- Concern: record
- Layer: domain
- 102 lines of code
- 2 definitions
- 0 call edges

[writing.record.ts](#file-content-configuration-records-writing-record-ts)

- Subject: writing
- Concern: record
- Layer: domain
- 175 lines of code
- 5 definitions
- 0 call edges

[root](#folder-content) [configuration](#folder-content-configuration) [records](#folder-content-configuration-records)

## coordination.record.ts

- Subject: coordination
- Concern: record
- Layer: domain

### Stats

Files 1

Lines of code 102

Blank lines 1

Bytes 8300

Definitions 2

Exported 2

Callable 0

Call edges 0

isolated flow 2

Findings no anomalies

PACKAGE_FINGERPRINTS:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REVISED_PACKAGE_FINGERPRINTS:88
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 10 steps

### Syntax kinds

string 126

string_fragment 126

pair 63

generic_type 4

type_identifier 4

type_arguments 4

predefined_type 4

export_statement 2

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.bf492a6d09aa8eb2e4c9a7d2a735da19ea29af8869b22c7bfd87b023b9084152.generated.txt)

[root](#folder-content) [configuration](#folder-content-configuration) [records](#folder-content-configuration-records)

## writing.record.ts

- Subject: writing
- Concern: record
- Layer: domain

### Stats

Files 1

Lines of code 175

Blank lines 5

Bytes 14506

Definitions 5

Exported 2

Callable 0

Call edges 0

isolated flow 5

Findings no anomalies

READING_SCOPE:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SIGNED_FINGERPRINTS:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REVISED_FINGERPRINTS:124
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SIGNED_GROUPS:173
**isolated** · `in 0` · `out 0`
calls: none
called by: none

READING_SIGNOFFS:178
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 59 steps

### Syntax kinds

string 245

string_fragment 245

pair 119

identifier 21

predefined_type 8

type_identifier 7

property_identifier 7

generic_type 6

### Once only

program 1

parenthesized_type 1

tuple_type 1

parenthesized_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.45a029b58ae815b91d148e2803f99813cc3dbfc6fa46c6a6d65a3c58033ed81f.generated.txt)

[root](#folder-content) [configuration](#folder-content-configuration)

## strings

A **concern** on the **product** layer holding **9** files, **324** lines of code, **166** definitions and **0** call edges.

### Stats

Files 9

Lines of code 324

Blank lines 157

Bytes 25667

Definitions 166

Exported 163

Callable 4

Call edges 0

isolated flow 165

leaf flow 1

Findings no anomalies

### Files

[baseline.strings.ts](#file-content-configuration-strings-baseline-strings-ts)

- Subject: baseline
- Concern: strings
- Layer: product
- 22 lines of code
- 4 definitions
- 0 call edges

[chapter.strings.ts](#file-content-configuration-strings-chapter-strings-ts)

- Subject: chapter
- Concern: strings
- Layer: product
- 14 lines of code
- 14 definitions
- 0 call edges

[contract.strings.ts](#file-content-configuration-strings-contract-strings-ts)

- Subject: contract
- Concern: strings
- Layer: product
- 27 lines of code
- 14 definitions
- 0 call edges

[coordination.strings.ts](#file-content-configuration-strings-coordination-strings-ts)

- Subject: coordination
- Concern: strings
- Layer: product
- 7 lines of code
- 7 definitions
- 0 call edges

[coverage.strings.ts](#file-content-configuration-strings-coverage-strings-ts)

- Subject: coverage
- Concern: strings
- Layer: product
- 41 lines of code
- 27 definitions
- 0 call edges

[derivation.strings.ts](#file-content-configuration-strings-derivation-strings-ts)

- Subject: derivation
- Concern: strings
- Layer: product
- 44 lines of code
- 41 definitions
- 0 call edges

[panel.strings.ts](#file-content-configuration-strings-panel-strings-ts)

- Subject: panel
- Concern: strings
- Layer: product
- 9 lines of code
- 7 definitions
- 0 call edges

[readme.strings.ts](#file-content-configuration-strings-readme-strings-ts)

- Subject: readme
- Concern: strings
- Layer: product
- 154 lines of code
- 49 definitions
- 0 call edges

[template.strings.ts](#file-content-configuration-strings-template-strings-ts)

- Subject: template
- Concern: strings
- Layer: product
- 6 lines of code
- 3 definitions
- 0 call edges

[root](#folder-content) [configuration](#folder-content-configuration) [strings](#folder-content-configuration-strings)

## baseline.strings.ts

- Subject: baseline
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 22

Blank lines 3

Bytes 1075

Definitions 4

Exported 4

Callable 0

Call edges 0

isolated flow 4

Findings no anomalies

BASELINE_TITLE:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BASELINE_SUMMARY:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BASELINE_INTRO:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BASELINE_HEADERS:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 12 steps

### Syntax kinds

string 18

string_fragment 18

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

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.1a3f23e27fa32a150ec4f4260510f9b3065f365f62daa67f652429be1c98a4d1.generated.txt)

[root](#folder-content) [configuration](#folder-content-configuration) [strings](#folder-content-configuration-strings)

## chapter.strings.ts

- Subject: chapter
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 14

Blank lines 13

Bytes 704

Definitions 14

Exported 14

Callable 0

Call edges 0

isolated flow 14

Findings no anomalies

CHAPTER_FOOTER_LEAD:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CHAPTER_README_LEAD:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ATTRIBUTION_SEPARATOR:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ATTRIBUTION_COPYRIGHT:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ATTRIBUTION_WORK:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

README_LABEL:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HOME_LABEL:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WIKI_READING_LEAD:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SIDEBAR_NAVIGATION:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SIDEBAR_READING:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SIDEBAR_LINKS:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REPOSITORY_LABEL:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DISCUSSIONS_LABEL:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RELEASES_LABEL:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 42 steps

### Syntax kinds

export_statement 14

lexical_declaration 14

variable_declarator 14

identifier 14

string 14

string_fragment 14

program 1

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.d7c5010704a502312c906554ad1db4e7b721b5ea1f46a51be390f0b3cba10303.generated.txt)

[root](#folder-content) [configuration](#folder-content-configuration) [strings](#folder-content-configuration-strings)

## contract.strings.ts

- Subject: contract
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 27

Blank lines 13

Bytes 2869

Definitions 14

Exported 14

Callable 0

Call edges 0

isolated flow 14

Findings no anomalies

INVENTORY_SUMMARY:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SEED_SUMMARY:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TONE_SUMMARY:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LEAK_SUMMARY:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DERIVE_DESCRIBE:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LINK_SUMMARY:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LINK_DERIVE_DESCRIBE:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WRITING_SUMMARY:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

COORDINATION_SUMMARY:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TEMPLATE_SUMMARY:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

COVERAGE_SUMMARY:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CHAPTER_SUMMARY:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

OUT_DESCRIBE:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SHAPE_DESCRIBE:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 42 steps

### Syntax kinds

export_statement 14

lexical_declaration 14

variable_declarator 14

identifier 14

string 14

string_fragment 14

program 1

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.96da17bda4313e248586dbd8b20f61f72a3cdbd1941ac84ab0e20ab0ef4f584f.generated.txt)

[root](#folder-content) [configuration](#folder-content-configuration) [strings](#folder-content-configuration-strings)

## coordination.strings.ts

- Subject: coordination
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 7

Blank lines 6

Bytes 607

Definitions 7

Exported 7

Callable 0

Call edges 0

isolated flow 7

Findings no anomalies

CLEAN_COORDINATION:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HOST_TERM_LEAD:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

POPULATED_FOLDER_LEAD:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BOUND_SEAT_LEAD:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FILED_ENTRY_LEAD:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SCHEDULED_AGENDA:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NO_PACKAGE:13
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

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.3d1cceaf6859beea43f05864ec79882cf274374823b5ecb0d951008c4dfe5538.generated.txt)

[root](#folder-content) [configuration](#folder-content-configuration) [strings](#folder-content-configuration-strings)

## coverage.strings.ts

- Subject: coverage
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 41

Blank lines 25

Bytes 3177

Definitions 27

Exported 24

Callable 3

Call edges 0

isolated flow 26

leaf flow 1

Findings no anomalies

citeUnresolved:35
**leaf** · `in 1` · `out 0`
calls: none
called by: [citeFinding](30-Anatomy.Bane's-Lab-Content#file-content-core-validators-evidence-validator-ts)

DIGEST_SHOWN:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SECTION_UNDECLARED:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SECTION_UNTAUGHT:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TRACE_UNKNOWN:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CONCEPT_TAUGHT_TWICE:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REQUIRES_UNKNOWN:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REQUIRES_FORWARD:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CYCLE_FOUND:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GRAPHS_VALIDATED:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GROUNDING_CONTRADICTED:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GROUNDING_UNDECLARED:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CITE_NODE:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LIST_SEPARATOR:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LIST_LAST:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

named:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CITE_TREE_ONLY:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CITE_UNQUALIFIED:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GROUNDING_SUMMARY:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GROUNDING_UNASSESSED:48
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAGES_SUFFIX:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LEAK_INLINE:52
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LEAK_IDENTIFIER:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LEAK_PATH:56
**isolated** · `in 0` · `out 0`
calls: none
called by: none

privateTermLine:58
**isolated** · `in 0` · `out 0`
calls: none
called by: none

machinePathLine:62
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAYLOAD_MISSING:66
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 127 steps

### Syntax kinds

identifier 48

string_fragment 29

lexical_declaration 27

variable_declarator 27

export_statement 23

string 23

call_expression 8

arguments 8

### Once only

program 1

readonly_type 1

array_type 1

ternary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.f35331a48e93da3296ddb9d92f48b5b61719f7ee0daa22610a98eac8dda223b1.generated.txt)

[root](#folder-content) [configuration](#folder-content-configuration) [strings](#folder-content-configuration-strings)

## derivation.strings.ts

- Subject: derivation
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 44

Blank lines 40

Bytes 3152

Definitions 41

Exported 41

Callable 0

Call edges 0

isolated flow 41

Findings no anomalies

READ_SOURCE:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LINES_SUFFIX:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RECORDS_SUFFIX:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WROTE:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SEEDS_SUFFIX:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

INCOMPLETE_SUFFIX:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

INCOMPLETE_SEED:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MISSING_FIELDS:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MODULES_MEASURED:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TOKENS_SUFFIX:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SOURCES_SUFFIX:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CHAPTER_WRITTEN:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CHAPTER_REMOVED:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CHAPTERS_DONE:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NO_TWINS:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NO_README_INPUTS:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SHAPE_UNKNOWN:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FINDINGS_HEAD:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CLEAN_GRAPH:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CLEAN_LEAKS:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

UNTAUGHT_HEAD:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RENDER_UNSTABLE:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RENDER_STABLE:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NO_GRAPHS:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NO_INVENTORY:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NO_SEEDS:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NO_LEAK_SET:55
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NO_LINK_SET:57
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NO_PAYLOAD:59
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LINKS_SUFFIX:61
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SECTIONS_SUFFIX:63
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CLEAN_LINKS:65
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LINK_LOST:67
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LINK_MOVED:69
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SIGNOFF_MISSING:71
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SIGNOFF_CHANGED:73
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CLEAN_WRITING:75
**isolated** · `in 0` · `out 0`
calls: none
called by: none

UNREAD_SUFFIX:77
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FINDING_INDENT:79
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SLOT_WORDS_MISSING:81
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DUPLICATE_SEED_IDS:84
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 123 steps

### Syntax kinds

export_statement 41

lexical_declaration 41

variable_declarator 41

identifier 41

string 41

string_fragment 41

program 1

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.cc10b16e5226bf33457b33428b41f8c65785f821ba2afab0b5b02ac7f3ad50d8.generated.txt)

[root](#folder-content) [configuration](#folder-content-configuration) [strings](#folder-content-configuration-strings)

## panel.strings.ts

- Subject: panel
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 9

Blank lines 6

Bytes 817

Definitions 7

Exported 7

Callable 0

Call edges 0

isolated flow 7

Findings no anomalies

PANEL_UNTAGGED:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PANEL_TAG_TOO_LONG:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PANEL_TAG_SEPARATED:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PANEL_TAG_TWICE:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PANEL_UNCITED:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PANEL_CITE_UNKNOWN:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PANELS_VALIDATED:15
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

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.7f2ea4ea93ad4353680b4285d245710a196f9280062b55c301c820b4eba5fbf0.generated.txt)

[root](#folder-content) [configuration](#folder-content-configuration) [strings](#folder-content-configuration-strings)

## readme.strings.ts

- Subject: readme
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 154

Blank lines 49

Bytes 12803

Definitions 49

Exported 49

Callable 0

Call edges 0

isolated flow 49

Findings no anomalies

LICENSED_UNDER:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BY_AUTHOR:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CALLOUT_LEAD:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CALLOUT_BODY:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CALLOUT_GRAMMAR:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CALLOUT_TAIL:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MACHINE_LEAD:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MACHINE_BODY:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MACHINE_INDEX:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MACHINE_TAIL:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

INTRO_TEXT:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PROBLEM_TITLE:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PROBLEM_LEAD:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PROBLEM_ITEMS:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WORKS_TITLE:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WORKS_LEAD:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WORKS_NOTE:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CHAPTER_SUMMARIES:57
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FORMAT_TITLE:90
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FORMAT_TEXT:92
**isolated** · `in 0` · `out 0`
calls: none
called by: none

STANCE_TITLE:95
**isolated** · `in 0` · `out 0`
calls: none
called by: none

STANCE_LEAD:97
**isolated** · `in 0` · `out 0`
calls: none
called by: none

STANCE_ITEMS:100
**isolated** · `in 0` · `out 0`
calls: none
called by: none

STANCE_TAIL:107
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WHY_TITLE:109
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WHY_LEAD:111
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WHY_ITEMS:114
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EXHIBIT_TITLE:122
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EXHIBIT_LEAD:124
**isolated** · `in 0` · `out 0`
calls: none
called by: none

START_TITLE:127
**isolated** · `in 0` · `out 0`
calls: none
called by: none

START_LEAD:129
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SETUP_STEPS:131
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CONTEXT_TITLE:161
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CONTEXT_TEXT:163
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CONTEXT_NOTE:166
**isolated** · `in 0` · `out 0`
calls: none
called by: none

QUESTIONS_TITLE:168
**isolated** · `in 0` · `out 0`
calls: none
called by: none

QUESTIONS_NOTE:170
**isolated** · `in 0` · `out 0`
calls: none
called by: none

QUESTIONS_LEAD:172
**isolated** · `in 0` · `out 0`
calls: none
called by: none

QUESTION_ITEMS:174
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ADAPT_TITLE:182
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ADAPT_TEXT:184
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EXPECT_TITLE:187
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EXPECT_TEXT:189
**isolated** · `in 0` · `out 0`
calls: none
called by: none

READING_TITLE:192
**isolated** · `in 0` · `out 0`
calls: none
called by: none

READING_LEAD:194
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LOOP_TITLE:196
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LOOP_LEAD:198
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FAQ_TITLE:201
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SITE_LABEL:203
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 189 steps

### Syntax kinds

string 86

string_fragment 86

identifier 63

export_statement 49

lexical_declaration 49

variable_declarator 49

pair 18

property_identifier 18

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.c58c008c9d698d6df4144d3a3e48ec31158db0fca04c3647b1cb5bc0c13a3c6b.generated.txt)

[root](#folder-content) [configuration](#folder-content-configuration) [strings](#folder-content-configuration-strings)

## template.strings.ts

- Subject: template
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 6

Blank lines 2

Bytes 463

Definitions 3

Exported 3

Callable 1

Call edges 0

isolated flow 3

Findings no anomalies

CLEAN_TEMPLATES:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NO_TEMPLATES:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

unresolvedTemplateRef:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 24 steps

### Syntax kinds

identifier 12

string_fragment 7

type_annotation 4

predefined_type 4

template_substitution 4

export_statement 3

lexical_declaration 3

variable_declarator 3

### Once only

program 1

function_expression 1

formal_parameters 1

statement_block 1

return_statement 1

template_string 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.f21d9a1e6f4905900d2b986b17825bad119aab3f63e74fefc312ba29b603588f.generated.txt)

[root](#folder-content)

## core

A **container** holding **43** files, **2998** lines of code, **659** definitions and **217** call edges.

### Stats

Files 43

Lines of code 2998

Blank lines 316

Bytes 125269

Definitions 659

Exported 305

Callable 294

Call edges 217

isolated flow 447

leaf flow 85

entry flow 74

relay flow 53

Findings no anomalies

### Folders

[analyzers](#folder-content-core-analyzers)

A **concern** on the **processing** layer holding **1** file, **43** lines of code, **9** definitions and **7** call edges.

[converters](#folder-content-core-converters)

A **concern** on the **processing** layer holding **5** files, **603** lines of code, **148** definitions and **31** call edges.

[coordinators](#folder-content-core-coordinators)

A **concern** on the **application** layer holding **1** file, **29** lines of code, **9** definitions and **1** call edge.

[loaders](#folder-content-core-loaders)

A **concern** on the **infrastructure** layer holding **13** files, **834** lines of code, **175** definitions and **73** call edges.

[matchers](#folder-content-core-matchers)

A **concern** on the **processing** layer holding **1** file, **153** lines of code, **42** definitions and **10** call edges.

[normalizers](#folder-content-core-normalizers)

A **concern** on the **processing** layer holding **4** files, **145** lines of code, **42** definitions and **10** call edges.

[persistence](#folder-content-core-persistence)

A **concern** on the **infrastructure** layer holding **2** files, **62** lines of code, **14** definitions and **5** call edges.

[renderers](#folder-content-core-renderers)

A **concern** on the **product** layer holding **6** files, **590** lines of code, **108** definitions and **39** call edges.

[reporters](#folder-content-core-reporters)

A **concern** on the **operations** layer holding **1** file, **24** lines of code, **5** definitions and **3** call edges.

[selectors](#folder-content-core-selectors)

A **concern** on the **application** layer holding **1** file, **19** lines of code, **8** definitions and **2** call edges.

[validators](#folder-content-core-validators)

A **concern** on the **processing** layer holding **8** files, **496** lines of code, **99** definitions and **36** call edges.

[root](#folder-content) [core](#folder-content-core)

## analyzers

A **concern** on the **processing** layer holding **1** file, **43** lines of code, **9** definitions and **7** call edges.

### Stats

Files 1

Lines of code 43

Blank lines 3

Bytes 2216

Definitions 9

Exported 5

Callable 3

Call edges 7

isolated flow 6

leaf flow 2

entry flow 1

Findings no anomalies

the folder's walk 198 steps

### Files

[tone.analyzer.ts](#file-content-core-analyzers-tone-analyzer-ts)

- Subject: tone
- Concern: analyzer
- Layer: processing
- 43 lines of code
- 9 definitions
- 7 call edges

[root](#folder-content) [core](#folder-content-core) [analyzers](#folder-content-core-analyzers)

## tone.analyzer.ts

- Subject: tone
- Concern: analyzer
- Layer: processing

### Stats

Files 1

Lines of code 43

Blank lines 3

Bytes 2216

Definitions 9

Exported 5

Callable 3

Call edges 7

isolated flow 6

leaf flow 2

entry flow 1

Findings no anomalies

countPersons:10
**leaf** · `in 3` · `out 0`
calls: none
called by: [measureLiterals](30-Anatomy.Bane's-Lab-Content#file-content-core-analyzers-tone-analyzer-ts), [measureLiterals](30-Anatomy.Bane's-Lab-Content#file-content-core-analyzers-tone-analyzer-ts), [measureLiterals](30-Anatomy.Bane's-Lab-Content#file-content-core-analyzers-tone-analyzer-ts)

occurrences:14
**leaf** · `in 2` · `out 0`
calls: none
called by: [measureLiterals](30-Anatomy.Bane's-Lab-Content#file-content-core-analyzers-tone-analyzer-ts), [measureLiterals](30-Anatomy.Bane's-Lab-Content#file-content-core-analyzers-tone-analyzer-ts)

measureLiterals:24
**entry** · `in 0` · `out 7`
calls: [countPersons](30-Anatomy.Bane's-Lab-Content#file-content-core-analyzers-tone-analyzer-ts), [countPersons](30-Anatomy.Bane's-Lab-Content#file-content-core-analyzers-tone-analyzer-ts), [countPersons](30-Anatomy.Bane's-Lab-Content#file-content-core-analyzers-tone-analyzer-ts), [occurrences](30-Anatomy.Bane's-Lab-Content#file-content-core-analyzers-tone-analyzer-ts), [occurrences](30-Anatomy.Bane's-Lab-Content#file-content-core-analyzers-tone-analyzer-ts), [countAny](30-Anatomy.Bane's-Lab-Content#file-content-core-normalizers-word-normalizer-ts), [digitMetricsOf](30-Anatomy.Bane's-Lab-Content#file-content-core-normalizers-word-normalizer-ts)
called by: none

count:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

from:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

joined:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lower:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

words:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

shapes:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 198 steps

### Syntax kinds

identifier 88

property_identifier 34

member_expression 20

call_expression 19

arguments 19

import_specifier 15

pair 14

string 9

### Once only

program 1

generic_type 1

type_arguments 1

while_statement 1

parenthesized_expression 1

unary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.53e5c5c096dcd3c47bb1a0786a855e7f838c7e781d8bbf9ec62896b0d2573555.generated.txt)

[root](#folder-content) [core](#folder-content-core)

## converters

A **concern** on the **processing** layer holding **5** files, **603** lines of code, **148** definitions and **31** call edges.

### Stats

Files 5

Lines of code 603

Blank lines 66

Bytes 24138

Definitions 148

Exported 40

Callable 54

Call edges 31

isolated flow 115

leaf flow 15

entry flow 10

relay flow 8

Findings no anomalies

the folder's walk 2592 steps

### Files

[invariant.converter.ts](#file-content-core-converters-invariant-converter-ts)

- Subject: invariant
- Concern: converter
- Layer: processing
- 173 lines of code
- 45 definitions
- 5 call edges

[inventory.converter.ts](#file-content-core-converters-inventory-converter-ts)

- Subject: inventory
- Concern: converter
- Layer: processing
- 143 lines of code
- 35 definitions
- 1 call edges

[lesson.converter.ts](#file-content-core-converters-lesson-converter-ts)

- Subject: lesson
- Concern: converter
- Layer: processing
- 99 lines of code
- 27 definitions
- 12 call edges

[principle.converter.ts](#file-content-core-converters-principle-converter-ts)

- Subject: principle
- Concern: converter
- Layer: processing
- 54 lines of code
- 11 definitions
- 1 call edges

[section.converter.ts](#file-content-core-converters-section-converter-ts)

- Subject: section
- Concern: converter
- Layer: processing
- 134 lines of code
- 30 definitions
- 12 call edges

[root](#folder-content) [core](#folder-content-core) [converters](#folder-content-core-converters)

## invariant.converter.ts

- Subject: invariant
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 173

Blank lines 14

Bytes 6551

Definitions 45

Exported 8

Callable 13

Call edges 5

isolated flow 39

leaf flow 3

entry flow 2

relay flow 1

Findings no anomalies

modelStem:165
**leaf** · `in 2` · `out 0`
calls: none
called by: [modelSeeds](30-Anatomy.Bane's-Lab-Content#file-content-core-converters-invariant-converter-ts), [modelSeeds](30-Anatomy.Bane's-Lab-Content#file-content-core-converters-invariant-converter-ts)

invariantsOf:153
**relay** · `in 1` · `out 1`
calls: [blocksOf](30-Anatomy.Bane's-Lab-Content#file-content-core-converters-invariant-converter-ts)
called by: [modelSeeds](30-Anatomy.Bane's-Lab-Content#file-content-core-converters-invariant-converter-ts)

unitsOf:105
**leaf** · `in 1` · `out 0`
calls: none
called by: [statementsOf](30-Anatomy.Bane's-Lab-Content#file-content-core-converters-invariant-converter-ts)

blocksOf:134
**leaf** · `in 1` · `out 0`
calls: none
called by: [invariantsOf](30-Anatomy.Bane's-Lab-Content#file-content-core-converters-invariant-converter-ts)

modelSeeds:170
**entry** · `in 0` · `out 3`
calls: [invariantsOf](30-Anatomy.Bane's-Lab-Content#file-content-core-converters-invariant-converter-ts), [modelStem](30-Anatomy.Bane's-Lab-Content#file-content-core-converters-invariant-converter-ts), [modelStem](30-Anatomy.Bane's-Lab-Content#file-content-core-converters-invariant-converter-ts)
called by: none

statementsOf:119
**entry** · `in 0` · `out 1`
calls: [unitsOf](30-Anatomy.Bane's-Lab-Content#file-content-core-converters-invariant-converter-ts)
called by: none

SOURCE:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NO_LEAD:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

STATEMENT_LEADS:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LABEL_STOPS:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MIN_WORD:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

isUpperWord:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

upperWordsAfterLead:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lead:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

close:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

paragraphEnd:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

body:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

objectorWord:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

gate:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rest:55
**isolated** · `in 0` · `out 0`
calls: none
called by: none

slotWordsOf:60
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[property, set, parties]: 61

**isolated** · `in 0` · `out 0`
calls: none
called by: none

objector:62
**isolated** · `in 0` · `out 0`
calls: none
called by: none

firstWordOf:69
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lower:70
**isolated** · `in 0` · `out 0`
calls: none
called by: none

bare:71
**isolated** · `in 0` · `out 0`
calls: none
called by: none

end:72
**isolated** · `in 0` · `out 0`
calls: none
called by: none

stripLeads:79
**isolated** · `in 0` · `out 0`
calls: none
called by: none

changed:81
**isolated** · `in 0` · `out 0`
calls: none
called by: none

slotOf:94
**isolated** · `in 0` · `out 0`
calls: none
called by: none

word:95
**isolated** · `in 0` · `out 0`
calls: none
called by: none

entries:96
**isolated** · `in 0` · `out 0`
calls: none
called by: none

units:106
**isolated** · `in 0` · `out 0`
calls: none
called by: none

previous:109
**isolated** · `in 0` · `out 0`
calls: none
called by: none

segments:122
**isolated** · `in 0` · `out 0`
calls: none
called by: none

index:123
**isolated** · `in 0` · `out 0`
calls: none
called by: none

slot:124
**isolated** · `in 0` · `out 0`
calls: none
called by: none

statement:125
**isolated** · `in 0` · `out 0`
calls: none
called by: none

blocks:135
**isolated** · `in 0` · `out 0`
calls: none
called by: none

at:138
**isolated** · `in 0` · `out 0`
calls: none
called by: none

last:145
**isolated** · `in 0` · `out 0`
calls: none
called by: none

out:154
**isolated** · `in 0` · `out 0`
calls: none
called by: none

found:156
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ objector, parties, property, set }:157
**isolated** · `in 0` · `out 0`
calls: none
called by: none

base:166
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 672 steps

### Syntax kinds

identifier 285

property_identifier 91

member_expression 72

arguments 58

call_expression 57

binary_expression 51

lexical_declaration 50

variable_declarator 50

### Once only

program 1

new_expression 1

tuple_type 1

optional_chain 1

template_string 1

for_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.3f211ca461b2b97f6dd2d81f733185c5f747aeeac8bcbbf0191c5ef4d990a8fb.generated.txt)

[root](#folder-content) [core](#folder-content-core) [converters](#folder-content-core-converters)

## inventory.converter.ts

- Subject: inventory
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 143

Blank lines 15

Bytes 4842

Definitions 35

Exported 7

Callable 11

Call edges 1

isolated flow 33

entry flow 1

leaf flow 1

Findings no anomalies

slugPrefixAccepted:33
**leaf** · `in 1` · `out 0`
calls: none
called by: [slugOf](30-Anatomy.Bane's-Lab-Content#file-content-core-converters-inventory-converter-ts)

slugOf:45
**entry** · `in 0` · `out 1`
calls: [slugPrefixAccepted](30-Anatomy.Bane's-Lab-Content#file-content-core-converters-inventory-converter-ts)
called by: none

NOT_FOUND:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

headingText:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SlugSpan:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

open:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

close:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LockedSpan:57
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lockedOf:62
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GateSpan:72
**isolated** · `in 0` · `out 0`
calls: none
called by: none

gateOf:77
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ruleOf:85
**isolated** · `in 0` · `out 0`
calls: none
called by: none

span:86
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ locked, rest }:90
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ directive, gate }:94
**isolated** · `in 0` · `out 0`
calls: none
called by: none

arrowOutsideParens:98
**isolated** · `in 0` · `out 0`
calls: none
called by: none

depth:99
**isolated** · `in 0` · `out 0`
calls: none
called by: none

at:100
**isolated** · `in 0` · `out 0`
calls: none
called by: none

char:101
**isolated** · `in 0` · `out 0`
calls: none
called by: none

stripLead:111
**isolated** · `in 0` · `out 0`
calls: none
called by: none

trimmed:112
**isolated** · `in 0` · `out 0`
calls: none
called by: none

avoidanceOf:116
**isolated** · `in 0` · `out 0`
calls: none
called by: none

colon:120
**isolated** · `in 0` · `out 0`
calls: none
called by: none

slug:124
**isolated** · `in 0` · `out 0`
calls: none
called by: none

directive:125
**isolated** · `in 0` · `out 0`
calls: none
called by: none

arrow:126
**isolated** · `in 0` · `out 0`
calls: none
called by: none

never:130
**isolated** · `in 0` · `out 0`
calls: none
called by: none

always:131
**isolated** · `in 0` · `out 0`
calls: none
called by: none

scanRules:138
**isolated** · `in 0` · `out 0`
calls: none
called by: none

records:139
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tier:140
**isolated** · `in 0` · `out 0`
calls: none
called by: none

line:142
**isolated** · `in 0` · `out 0`
calls: none
called by: none

heading:143
**isolated** · `in 0` · `out 0`
calls: none
called by: none

record:148
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lineCount:156
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 533 steps

### Syntax kinds

identifier 214

property_identifier 76

member_expression 53

call_expression 50

arguments 50

binary_expression 36

lexical_declaration 35

variable_declarator 35

### Once only

program 1

while_statement 1

for_statement 1

array 1

assignment_expression 1

continue_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.fb152c9c60262a9689291f7b29d7be85367dbc4cd8732063013966395a8c33a9.generated.txt)

[root](#folder-content) [core](#folder-content-core) [converters](#folder-content-core-converters)

## lesson.converter.ts

- Subject: lesson
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 99

Blank lines 17

Bytes 4877

Definitions 27

Exported 6

Callable 13

Call edges 12

isolated flow 16

leaf flow 6

relay flow 4

entry flow 1

Findings no anomalies

textOrNull:36
**leaf** · `in 3` · `out 0`
calls: none
called by: [clusterSeedOf](30-Anatomy.Bane's-Lab-Content#file-content-core-converters-lesson-converter-ts), [clusterSeedOf](30-Anatomy.Bane's-Lab-Content#file-content-core-converters-lesson-converter-ts), [clusterSeedOf](30-Anatomy.Bane's-Lab-Content#file-content-core-converters-lesson-converter-ts)

clusterSeedOf:62
**relay** · `in 1` · `out 4`
calls: [formationOf](30-Anatomy.Bane's-Lab-Content#file-content-core-converters-lesson-converter-ts), [textOrNull](30-Anatomy.Bane's-Lab-Content#file-content-core-converters-lesson-converter-ts), [textOrNull](30-Anatomy.Bane's-Lab-Content#file-content-core-converters-lesson-converter-ts), [textOrNull](30-Anatomy.Bane's-Lab-Content#file-content-core-converters-lesson-converter-ts)
called by: [seedOf](30-Anatomy.Bane's-Lab-Content#file-content-core-converters-lesson-converter-ts)

seedOf:73
**relay** · `in 1` · `out 4`
calls: [causesOf](30-Anatomy.Bane's-Lab-Content#file-content-core-converters-lesson-converter-ts), [clusterSeedOf](30-Anatomy.Bane's-Lab-Content#file-content-core-converters-lesson-converter-ts), [governingOf](30-Anatomy.Bane's-Lab-Content#file-content-core-converters-lesson-converter-ts), [kernelSeedOf](30-Anatomy.Bane's-Lab-Content#file-content-core-converters-lesson-converter-ts)
called by: [algoSeeds](30-Anatomy.Bane's-Lab-Content#file-content-core-converters-lesson-converter-ts)

formationOf:50
**relay** · `in 1` · `out 1`
calls: [violationTextOf](30-Anatomy.Bane's-Lab-Content#file-content-core-converters-lesson-converter-ts)
called by: [clusterSeedOf](30-Anatomy.Bane's-Lab-Content#file-content-core-converters-lesson-converter-ts)

kernelSeedOf:57
**relay** · `in 1` · `out 1`
calls: [validationOf](30-Anatomy.Bane's-Lab-Content#file-content-core-converters-lesson-converter-ts)
called by: [seedOf](30-Anatomy.Bane's-Lab-Content#file-content-core-converters-lesson-converter-ts)

kernelOf:11
**leaf** · `in 1` · `out 0`
calls: none
called by: [algoSeeds](30-Anatomy.Bane's-Lab-Content#file-content-core-converters-lesson-converter-ts)

validationOf:15
**leaf** · `in 1` · `out 0`
calls: none
called by: [kernelSeedOf](30-Anatomy.Bane's-Lab-Content#file-content-core-converters-lesson-converter-ts)

causesOf:24
**leaf** · `in 1` · `out 0`
calls: none
called by: [seedOf](30-Anatomy.Bane's-Lab-Content#file-content-core-converters-lesson-converter-ts)

governingOf:32
**leaf** · `in 1` · `out 0`
calls: none
called by: [seedOf](30-Anatomy.Bane's-Lab-Content#file-content-core-converters-lesson-converter-ts)

violationTextOf:43
**leaf** · `in 1` · `out 0`
calls: none
called by: [formationOf](30-Anatomy.Bane's-Lab-Content#file-content-core-converters-lesson-converter-ts)

algoSeeds:110
**entry** · `in 0` · `out 2`
calls: [kernelOf](30-Anatomy.Bane's-Lab-Content#file-content-core-converters-lesson-converter-ts), [seedOf](30-Anatomy.Bane's-Lab-Content#file-content-core-converters-lesson-converter-ts)
called by: none

SOURCE:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LABEL_JOINER:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SourcedField:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

entry:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

record:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

refs:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

names:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ARCH_PREFIX:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LEX_PREFIX:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

before:58
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FIELD_ABSENT:88
**isolated** · `in 0` · `out 0`
calls: none
called by: none

missingFieldsOf:95
**isolated** · `in 0` · `out 0`
calls: none
called by: none

reportOf:99
**isolated** · `in 0` · `out 0`
calls: none
called by: none

incomplete:100
**isolated** · `in 0` · `out 0`
calls: none
called by: none

missing:102
**isolated** · `in 0` · `out 0`
calls: none
called by: none

contracts:111
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 566 steps

### Syntax kinds

identifier 214

property_identifier 101

member_expression 80

arguments 44

required_parameter 43

call_expression 43

type_annotation 40

type_identifier 38

### Once only

program 1

type_alias_declaration 1

type_predicate_annotation 1

type_predicate 1

new_expression 1

function_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.84b745a47950b85b977eba4ef41ddf6e1894129014c1049150a92923f811e681.generated.txt)

[root](#folder-content) [core](#folder-content-core) [converters](#folder-content-core-converters)

## principle.converter.ts

- Subject: principle
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 54

Blank lines 4

Bytes 2077

Definitions 11

Exported 5

Callable 3

Call edges 1

isolated flow 9

entry flow 1

leaf flow 1

Findings no anomalies

profilePrinciples:24
**leaf** · `in 1` · `out 0`
calls: none
called by: [profileSeeds](30-Anatomy.Bane's-Lab-Content#file-content-core-converters-principle-converter-ts)

profileSeeds:43
**entry** · `in 0` · `out 1`
calls: [profilePrinciples](30-Anatomy.Bane's-Lab-Content#file-content-core-converters-principle-converter-ts)
called by: none

SOURCE:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SECTION_MARK:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sectionBody:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

start:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

afterHeading:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

next:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

body:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

collected:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

last:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 189 steps

### Syntax kinds

identifier 74

property_identifier 43

member_expression 25

call_expression 18

arguments 18

pair 16

lexical_declaration 11

variable_declarator 11

### Once only

program 1

template_string 1

template_substitution 1

union_type 1

literal_type 1

ternary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.14ed487ae8f254cc711184443f2e5b60df73f29896be9173fa49e3e40d56e99a.generated.txt)

[root](#folder-content) [core](#folder-content-core) [converters](#folder-content-core-converters)

## section.converter.ts

- Subject: section
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 134

Blank lines 16

Bytes 5791

Definitions 30

Exported 14

Callable 14

Call edges 12

isolated flow 18

entry flow 5

leaf flow 4

relay flow 3

Findings no anomalies

nodeOf:11
**leaf** · `in 8` · `out 0`
calls: none
called by: [conceptTeachers](30-Anatomy.Bane's-Lab-Content#file-content-core-converters-section-converter-ts), [markdownSectionsOf](30-Anatomy.Bane's-Lab-Content#file-content-core-converters-section-converter-ts), [moduleSectionOf](30-Anatomy.Bane's-Lab-Content#file-content-core-converters-section-converter-ts), [sectionsOf](30-Anatomy.Bane's-Lab-Content#file-content-core-converters-section-converter-ts), [teachingNodes](30-Anatomy.Bane's-Lab-Content#file-content-core-converters-section-converter-ts), [validateUnion](30-Anatomy.Bane's-Lab-Content#file-content-core-validators-coverage-validator-ts), [chapterNodes](30-Anatomy.Bane's-Lab-Content#file-content-core-validators-evidence-validator-ts), [asFinding](30-Anatomy.Bane's-Lab-Content#file-content-runtime-entrypoints-coverage-entrypoint-ts)

sectionOf:122
**leaf** · `in 4` · `out 0`
calls: none
called by: [markdownSectionsOf](30-Anatomy.Bane's-Lab-Content#file-content-core-converters-section-converter-ts), [moduleSectionOf](30-Anatomy.Bane's-Lab-Content#file-content-core-converters-section-converter-ts), [sectionsOf](30-Anatomy.Bane's-Lab-Content#file-content-core-converters-section-converter-ts), [sectionsOf](30-Anatomy.Bane's-Lab-Content#file-content-core-converters-section-converter-ts)

stringsOf:42
**relay** · `in 2` · `out 1`
calls: [isRecord](30-Anatomy.Bane's-Lab-Content#file-content-core-selectors-payload-selector-ts)
called by: [ontologyVocabulary](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-leak-loader-ts), [sectionOf](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-panel-loader-ts)

nodePartsOf:23
**leaf** · `in 2` · `out 0`
calls: none
called by: [teachersOf](30-Anatomy.Bane's-Lab-Content#file-content-core-validators-coverage-validator-ts), [finding](30-Anatomy.Bane's-Lab-Content#file-content-core-validators-evidence-validator-ts)

markdownSectionsOf:133
**relay** · `in 1` · `out 2`
calls: [nodeOf](30-Anatomy.Bane's-Lab-Content#file-content-core-converters-section-converter-ts), [sectionOf](30-Anatomy.Bane's-Lab-Content#file-content-core-converters-section-converter-ts)
called by: [packageSections](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-section-loader-ts)

conceptTeachers:28
**relay** · `in 1` · `out 1`
calls: [nodeOf](30-Anatomy.Bane's-Lab-Content#file-content-core-converters-section-converter-ts)
called by: [teachersOf](30-Anatomy.Bane's-Lab-Content#file-content-core-validators-coverage-validator-ts)

lineTargetsOf:58
**leaf** · `in 1` · `out 0`
calls: none
called by: [linkTargetsOf](30-Anatomy.Bane's-Lab-Content#file-content-core-converters-section-converter-ts)

sectionsOf:128
**entry** · `in 0` · `out 3`
calls: [nodeOf](30-Anatomy.Bane's-Lab-Content#file-content-core-converters-section-converter-ts), [sectionOf](30-Anatomy.Bane's-Lab-Content#file-content-core-converters-section-converter-ts), [sectionOf](30-Anatomy.Bane's-Lab-Content#file-content-core-converters-section-converter-ts)
called by: none

moduleSectionOf:144
**entry** · `in 0` · `out 2`
calls: [nodeOf](30-Anatomy.Bane's-Lab-Content#file-content-core-converters-section-converter-ts), [sectionOf](30-Anatomy.Bane's-Lab-Content#file-content-core-converters-section-converter-ts)
called by: none

teachingNodes:15
**entry** · `in 0` · `out 1`
calls: [nodeOf](30-Anatomy.Bane's-Lab-Content#file-content-core-converters-section-converter-ts)
called by: none

linkTargetsOf:73
**entry** · `in 0` · `out 1`
calls: [lineTargetsOf](30-Anatomy.Bane's-Lab-Content#file-content-core-converters-section-converter-ts)
called by: none

splitSections:101
**entry** · `in 0` · `out 1`
calls: [isRecord](30-Anatomy.Bane's-Lab-Content#file-content-core-selectors-payload-selector-ts)
called by: none

LINE_END:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

cut:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

teachers:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

targets:59
**isolated** · `in 0` · `out 0`
calls: none
called by: none

at:60
**isolated** · `in 0` · `out 0`
calls: none
called by: none

start:62
**isolated** · `in 0` · `out 0`
calls: none
called by: none

close:63
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fenced:74
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sectionIdOf:84
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Split:89
**isolated** · `in 0` · `out 0`
calls: none
called by: none

keyedSections:94
**isolated** · `in 0` · `out 0`
calls: none
called by: none

id:96
**isolated** · `in 0` · `out 0`
calls: none
called by: none

entries:109
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rest:113
**isolated** · `in 0` · `out 0`
calls: none
called by: none

strings:123
**isolated** · `in 0` · `out 0`
calls: none
called by: none

links:124
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ body, found }:129
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parts:134
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 632 steps

### Syntax kinds

identifier 270

property_identifier 85

arguments 70

call_expression 68

member_expression 64

type_annotation 48

predefined_type 45

required_parameter 39

### Once only

program 1

escape_sequence 1

optional_parameter 1

function_type 1

true 1

while_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.2b3ddbcd0770e5a532498fb5b88f0922e119f84408fbc236a89f765f0135d365.generated.txt)

[root](#folder-content) [core](#folder-content-core)

## coordinators

A **concern** on the **application** layer holding **1** file, **29** lines of code, **9** definitions and **1** call edge.

### Stats

Files 1

Lines of code 29

Blank lines 2

Bytes 1446

Definitions 9

Exported 8

Callable 1

Call edges 1

isolated flow 8

entry flow 1

Findings no anomalies

the folder's walk 125 steps

### Files

[chapter.coordinator.ts](#file-content-core-coordinators-chapter-coordinator-ts)

- Subject: chapter
- Concern: coordinator
- Layer: application
- 29 lines of code
- 9 definitions
- 1 call edges

[root](#folder-content) [core](#folder-content-core) [coordinators](#folder-content-core-coordinators)

## chapter.coordinator.ts

- Subject: chapter
- Concern: coordinator
- Layer: application

### Stats

Files 1

Lines of code 29

Blank lines 2

Bytes 1446

Definitions 9

Exported 8

Callable 1

Call edges 1

isolated flow 8

entry flow 1

Findings no anomalies

renderSurface:10
**entry** · `in 0` · `out 1`
calls: [pagesFor](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-chapter-loader-ts)
called by: none

LIST_JOIN:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

input:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

render:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

attribution:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

unstable:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

target:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

chapters:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

removed:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 125 steps

### Syntax kinds

identifier 57

import_specifier 13

property_identifier 12

call_expression 10

arguments 10

lexical_declaration 9

variable_declarator 9

binary_expression 8

### Once only

program 1

export_statement 1

function_expression 1

formal_parameters 1

union_type 1

predefined_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.67e74014c617ffd97f64a990894ca5fa5bd65bc85e0394dfa8eaf900c60360fc.generated.txt)

[root](#folder-content) [core](#folder-content-core)

## loaders

A **concern** on the **infrastructure** layer holding **13** files, **834** lines of code, **175** definitions and **73** call edges.

### Stats

Files 13

Lines of code 834

Blank lines 100

Bytes 37092

Definitions 175

Exported 96

Callable 97

Call edges 73

isolated flow 108

entry flow 26

leaf flow 23

relay flow 18

Findings no anomalies

the folder's walk 3488 steps

### Files

[chapter.loader.ts](#file-content-core-loaders-chapter-loader-ts)

- Subject: chapter
- Concern: loader
- Layer: infrastructure
- 104 lines of code
- 19 definitions
- 3 call edges

[coordination.loader.ts](#file-content-core-loaders-coordination-loader-ts)

- Subject: coordination
- Concern: loader
- Layer: infrastructure
- 48 lines of code
- 10 definitions
- 4 call edges

[coverage.loader.ts](#file-content-core-loaders-coverage-loader-ts)

- Subject: coverage
- Concern: loader
- Layer: infrastructure
- 38 lines of code
- 10 definitions
- 5 call edges

[inventory.loader.ts](#file-content-core-loaders-inventory-loader-ts)

- Subject: inventory
- Concern: loader
- Layer: infrastructure
- 34 lines of code
- 9 definitions
- 3 call edges

[leak.loader.ts](#file-content-core-loaders-leak-loader-ts)

- Subject: leak
- Concern: loader
- Layer: infrastructure
- 173 lines of code
- 40 definitions
- 17 call edges

[leak.output.loader.ts](#file-content-core-loaders-leak-output-loader-ts)

- Subject: leak
- Concern: loader
- Variant: output
- Layer: infrastructure
- 34 lines of code
- 7 definitions
- 0 call edges

[link.loader.ts](#file-content-core-loaders-link-loader-ts)

- Subject: link
- Concern: loader
- Layer: infrastructure
- 22 lines of code
- 5 definitions
- 1 call edges

[panel.loader.ts](#file-content-core-loaders-panel-loader-ts)

- Subject: panel
- Concern: loader
- Layer: infrastructure
- 57 lines of code
- 10 definitions
- 7 call edges

[payload.loader.ts](#file-content-core-loaders-payload-loader-ts)

- Subject: payload
- Concern: loader
- Layer: infrastructure
- 80 lines of code
- 15 definitions
- 8 call edges

[readme.loader.ts](#file-content-core-loaders-readme-loader-ts)

- Subject: readme
- Concern: loader
- Layer: infrastructure
- 113 lines of code
- 22 definitions
- 20 call edges

[section.loader.ts](#file-content-core-loaders-section-loader-ts)

- Subject: section
- Concern: loader
- Layer: infrastructure
- 38 lines of code
- 8 definitions
- 1 call edges

[seed.loader.ts](#file-content-core-loaders-seed-loader-ts)

- Subject: seed
- Concern: loader
- Layer: infrastructure
- 41 lines of code
- 9 definitions
- 1 call edges

[strings.loader.ts](#file-content-core-loaders-strings-loader-ts)

- Subject: strings
- Concern: loader
- Layer: infrastructure
- 52 lines of code
- 11 definitions
- 3 call edges

[root](#folder-content) [core](#folder-content-core) [loaders](#folder-content-core-loaders)

## chapter.loader.ts

- Subject: chapter
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 104

Blank lines 11

Bytes 4537

Definitions 19

Exported 18

Callable 11

Call edges 3

isolated flow 15

entry flow 2

leaf flow 2

Findings no anomalies

twinFilesOf:45
**leaf** · `in 1` · `out 0`
calls: none
called by: [surfaceInputFiles](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-chapter-loader-ts)

pagesFor:81
**leaf** · `in 1` · `out 0`
calls: none
called by: [renderSurface](30-Anatomy.Bane's-Lab-Content#file-content-core-coordinators-chapter-coordinator-ts)

surfaceInputFiles:109
**entry** · `in 0` · `out 2`
calls: [twinFilesOf](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-chapter-loader-ts), [payloadFileOf](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-payload-loader-ts)
called by: none

shapeInputOf:85
**entry** · `in 0` · `out 1`
calls: [readmeInputsOf](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-readme-loader-ts)
called by: none

shapeOf:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rendererFor:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

readTwin:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pageTwin:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

chapterSourcesOf:57
**isolated** · `in 0` · `out 0`
calls: none
called by: none

files:58
**isolated** · `in 0` · `out 0`
calls: none
called by: none

markdown:61
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tab:65
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pageSourcesOf:75
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sources:77
**isolated** · `in 0` · `out 0`
calls: none
called by: none

present:87
**isolated** · `in 0` · `out 0`
calls: none
called by: none

attributionOf:94
**isolated** · `in 0` · `out 0`
calls: none
called by: none

surfaceFolder:105
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pages:110
**isolated** · `in 0` · `out 0`
calls: none
called by: none

payload:112
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 385 steps

### Syntax kinds

identifier 171

property_identifier 38

import_specifier 27

binary_expression 25

arguments 24

call_expression 23

member_expression 23

lexical_declaration 22

### Once only

program 1

for_in_statement 1

array_pattern 1

subscript_expression 1

expression_statement 1

undefined 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.87786243d59a3cca3821ec9285e61c530b114a85b1aa6d086b9bb832dd921cd1.generated.txt)

[root](#folder-content) [core](#folder-content-core) [loaders](#folder-content-core-loaders)

## coordination.loader.ts

- Subject: coordination
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 48

Blank lines 7

Bytes 2028

Definitions 10

Exported 6

Callable 7

Call edges 4

isolated flow 5

leaf flow 2

relay flow 2

entry flow 1

Findings no anomalies

shippedEntries:23
**relay** · `in 1` · `out 1`
calls: [listedFiles](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-coordination-loader-ts)
called by: [packageFiles](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-coordination-loader-ts)

filesUnder:28
**relay** · `in 1` · `out 1`
calls: [isText](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-coordination-loader-ts)
called by: [packageFiles](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-coordination-loader-ts)

isText:11
**leaf** · `in 1` · `out 0`
calls: none
called by: [filesUnder](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-coordination-loader-ts)

listedFiles:15
**leaf** · `in 1` · `out 0`
calls: none
called by: [shippedEntries](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-coordination-loader-ts)

packageFiles:35
**entry** · `in 0` · `out 2`
calls: [filesUnder](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-coordination-loader-ts), [shippedEntries](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-coordination-loader-ts)
called by: none

listed:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parsed:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

populatedFolders:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

path:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

packagePath:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 239 steps

### Syntax kinds

identifier 108

call_expression 33

arguments 33

required_parameter 18

predefined_type 18

type_annotation 17

formal_parameters 16

member_expression 16

### Once only

program 1

null 1

subscript_expression 1

type_predicate_annotation 1

type_predicate 1

spread_element 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.b7f1df364f88c561792a3452c522440701cab574719083caf2855a888486600e.generated.txt)

[root](#folder-content) [core](#folder-content-core) [loaders](#folder-content-core-loaders)

## coverage.loader.ts

- Subject: coverage
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 38

Blank lines 5

Bytes 1891

Definitions 10

Exported 5

Callable 5

Call edges 5

isolated flow 7

relay flow 2

entry flow 1

Findings no anomalies

isGraph:14
**relay** · `in 1` · `out 2`
calls: [isRecord](30-Anatomy.Bane's-Lab-Content#file-content-core-selectors-payload-selector-ts), [isRecord](30-Anatomy.Bane's-Lab-Content#file-content-core-selectors-payload-selector-ts)
called by: [graphsOf](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-coverage-loader-ts)

graphsOf:18
**relay** · `in 1` · `out 1`
calls: [isGraph](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-coverage-loader-ts)
called by: [loadModule](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-coverage-loader-ts)

loadModule:29
**entry** · `in 0` · `out 2`
calls: [graphsOf](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-coverage-loader-ts), [isRecord](30-Anatomy.Bane's-Lab-Content#file-content-core-selectors-payload-selector-ts)
called by: none

constantsFolder:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

container:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

loadContentGraphs:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

folder:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

suffix:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

files:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

loaded:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 180 steps

### Syntax kinds

identifier 78

call_expression 25

arguments 25

string 14

string_fragment 14

import_specifier 12

member_expression 12

property_identifier 12

### Once only

program 1

type_predicate_annotation 1

type_predicate 1

unary_expression 1

array_pattern 1

import 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.edf109e4951f8f674ee7920656f92f1e7c83d7b1560edd8c6a8700927a62c2fe.generated.txt)

[root](#folder-content) [core](#folder-content-core) [loaders](#folder-content-core-loaders)

## inventory.loader.ts

- Subject: inventory
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 34

Blank lines 7

Bytes 1801

Definitions 9

Exported 5

Callable 7

Call edges 3

isolated flow 3

leaf flow 3

entry flow 2

relay flow 1

Findings no anomalies

inventorySourcePaths:18
**relay** · `in 1` · `out 1`
calls: [boundaryDocsPresent](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-inventory-loader-ts)
called by: [readInventorySources](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-inventory-loader-ts)

boundaryDocsPresent:13
**leaf** · `in 1` · `out 0`
calls: none
called by: [inventorySourcePaths](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-inventory-loader-ts)

inventoryTarget:30
**leaf** · `in 1` · `out 0`
calls: none
called by: [derive](30-Anatomy.Bane's-Lab-Content#file-content-runtime-entrypoints-leak-entrypoint-ts)

isInventory:34
**leaf** · `in 1` · `out 0`
calls: none
called by: [readInventory](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-inventory-loader-ts)

readInventorySources:26
**entry** · `in 0` · `out 1`
calls: [inventorySourcePaths](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-inventory-loader-ts)
called by: none

readInventory:38
**entry** · `in 0` · `out 1`
calls: [isInventory](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-inventory-loader-ts)
called by: none

readSource:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

config:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parsed:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 152 steps

### Syntax kinds

identifier 64

call_expression 21

arguments 21

import_specifier 13

string 12

string_fragment 12

lexical_declaration 9

variable_declarator 9

### Once only

program 1

object 1

shorthand_property_identifier 1

pair 1

arrow_function 1

array 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.8fe224ef89b98329c7ef38facb1861cce06f68d3146d577dcf5e160acbda548e.generated.txt)

[root](#folder-content) [core](#folder-content-core) [loaders](#folder-content-core-loaders)

## leak.loader.ts

- Subject: leak
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 173

Blank lines 21

Bytes 7872

Definitions 40

Exported 12

Callable 21

Call edges 17

isolated flow 24

entry flow 7

relay flow 5

leaf flow 4

Findings no anomalies

segmentsOf:50
**leaf** · `in 2` · `out 0`
calls: none
called by: [memberTokens](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-leak-loader-ts), [relativeSegments](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-leak-loader-ts)

firstSegments:184
**leaf** · `in 2` · `out 0`
calls: none
called by: [workspaceRoots](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-leak-loader-ts), [workspaceRoots](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-leak-loader-ts)

ontologyVocabulary:116
**relay** · `in 1` · `out 2`
calls: [stringsOf](30-Anatomy.Bane's-Lab-Content#file-content-core-converters-section-converter-ts), [idsOf](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-leak-loader-ts)
called by: [publishedVocabulary](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-leak-loader-ts)

anatomyVocabulary:130
**relay** · `in 1` · `out 2`
calls: [treeVocabulary](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-leak-loader-ts), [identifierTokens](30-Anatomy.Bane's-Lab-Content#file-content-core-matchers-leak-matcher-ts)
called by: [publishedVocabulary](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-leak-loader-ts)

relativeSegments:54
**relay** · `in 1` · `out 1`
calls: [segmentsOf](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-leak-loader-ts)
called by: [pathTokens](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-leak-loader-ts)

idsOf:105
**relay** · `in 1` · `out 1`
calls: [isRecord](30-Anatomy.Bane's-Lab-Content#file-content-core-selectors-payload-selector-ts)
called by: [ontologyVocabulary](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-leak-loader-ts)

isLeakSet:175
**relay** · `in 1` · `out 1`
calls: [isRecord](30-Anatomy.Bane's-Lab-Content#file-content-core-selectors-payload-selector-ts)
called by: [readLeakSet](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-leak-loader-ts)

treeVocabulary:120
**leaf** · `in 1` · `out 0`
calls: none
called by: [anatomyVocabulary](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-leak-loader-ts)

leakTarget:171
**leaf** · `in 1` · `out 0`
calls: none
called by: [validate](30-Anatomy.Bane's-Lab-Content#file-content-runtime-entrypoints-leak-entrypoint-ts)

pathTokens:58
**entry** · `in 0` · `out 2`
calls: [relativeSegments](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-leak-loader-ts), [isRecord](30-Anatomy.Bane's-Lab-Content#file-content-core-selectors-payload-selector-ts)
called by: none

publishedVocabulary:136
**entry** · `in 0` · `out 2`
calls: [anatomyVocabulary](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-leak-loader-ts), [ontologyVocabulary](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-leak-loader-ts)
called by: none

workspaceRoots:191
**entry** · `in 0` · `out 2`
calls: [firstSegments](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-leak-loader-ts), [firstSegments](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-leak-loader-ts)
called by: none

readPackage:68
**entry** · `in 0` · `out 1`
calls: [isRecord](30-Anatomy.Bane's-Lab-Content#file-content-core-selectors-payload-selector-ts)
called by: none

scriptNames:74
**entry** · `in 0` · `out 1`
calls: [isRecord](30-Anatomy.Bane's-Lab-Content#file-content-core-selectors-payload-selector-ts)
called by: none

memberTokens:79
**entry** · `in 0` · `out 1`
calls: [segmentsOf](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-leak-loader-ts)
called by: none

readLeakSet:179
**entry** · `in 0` · `out 1`
calls: [isLeakSet](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-leak-loader-ts)
called by: none

stemsOf:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

file:69
**isolated** · `in 0` · `out 0`
calls: none
called by: none

scripts:75
**isolated** · `in 0` · `out 0`
calls: none
called by: none

name:81
**isolated** · `in 0` · `out 0`
calls: none
called by: none

named:82
**isolated** · `in 0` · `out 0`
calls: none
called by: none

taxonomyTokens:87
**isolated** · `in 0` · `out 0`
calls: none
called by: none

roots:88
**isolated** · `in 0` · `out 0`
calls: none
called by: none

folders:89
**isolated** · `in 0` · `out 0`
calls: none
called by: none

folder:90
**isolated** · `in 0` · `out 0`
calls: none
called by: none

stageTokens:96
**isolated** · `in 0` · `out 0`
calls: none
called by: none

headOf:100
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[head]: 101

**isolated** · `in 0` · `out 0`
calls: none
called by: none

own:121
**isolated** · `in 0` · `out 0`
calls: none
called by: none

files:122
**isolated** · `in 0` · `out 0`
calls: none
called by: none

avoidance:137
**isolated** · `in 0` · `out 0`
calls: none
called by: none

deriveLeakSet:143
**isolated** · `in 0` · `out 0`
calls: none
called by: none

groups:144
**isolated** · `in 0` · `out 0`
calls: none
called by: none

published:156
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tokens:157
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sources:158
**isolated** · `in 0` · `out 0`
calls: none
called by: none

unique:160
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parsed:180
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[first]: 186

**isolated** · `in 0` · `out 0`
calls: none
called by: none

declared:192
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 794 steps

### Syntax kinds

identifier 346

arguments 107

call_expression 102

property_identifier 79

member_expression 73

import_specifier 44

array 43

lexical_declaration 42

### Once only

program 1

tuple_type 1

type_predicate_annotation 1

type_predicate 1

readonly_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.0d258a72aedaec9ae13f274d84e0ddd31d43eadc854b87691e2809a7336d5c8c.generated.txt)

[root](#folder-content) [core](#folder-content-core) [loaders](#folder-content-core-loaders)

## leak.output.loader.ts

- Subject: leak
- Concern: loader
- Variant: output
- Layer: infrastructure

### Stats

Files 1

Lines of code 34

Blank lines 5

Bytes 1604

Definitions 7

Exported 4

Callable 4

Call edges 0

isolated flow 5

leaf flow 2

Findings no anomalies

publishedPaths:26
**leaf** · `in 1` · `out 0`
calls: none
called by: [validate](30-Anatomy.Bane's-Lab-Content#file-content-runtime-entrypoints-leak-entrypoint-ts)

readPublished:32
**leaf** · `in 1` · `out 0`
calls: none
called by: [validate](30-Anatomy.Bane's-Lab-Content#file-content-runtime-entrypoints-leak-entrypoint-ts)

WINDOWS_SEPARATOR:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

textFilesUnder:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

full:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

machinePaths:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

segments:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 168 steps

### Syntax kinds

identifier 71

arguments 24

call_expression 23

property_identifier 21

member_expression 18

import_specifier 16

string 7

lexical_declaration 7

### Once only

program 1

escape_sequence 1

true 1

if_statement 1

parenthesized_expression 1

type_identifier 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.5f8ee8a655936adff467670b60651553881d1574d05594de68da9b53b61a6755.generated.txt)

[root](#folder-content) [core](#folder-content-core) [loaders](#folder-content-core-loaders)

## link.loader.ts

- Subject: link
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 22

Blank lines 4

Bytes 974

Definitions 5

Exported 4

Callable 4

Call edges 1

leaf flow 3

entry flow 1

isolated flow 1

Findings no anomalies

isLinkSet:5
**leaf** · `in 1` · `out 0`
calls: none
called by: [readLinkSet](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-link-loader-ts)

linkTarget:15
**leaf** · `in 1` · `out 0`
calls: none
called by: [validate](30-Anatomy.Bane's-Lab-Content#file-content-runtime-entrypoints-link-entrypoint-ts)

linkSetOf:24
**leaf** · `in 1` · `out 0`
calls: none
called by: [derive](30-Anatomy.Bane's-Lab-Content#file-content-runtime-entrypoints-link-entrypoint-ts)

readLinkSet:19
**entry** · `in 0` · `out 1`
calls: [isLinkSet](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-link-loader-ts)
called by: none

parsed:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 90 steps

### Syntax kinds

identifier 37

call_expression 10

arguments 10

member_expression 8

property_identifier 8

formal_parameters 7

type_annotation 7

string 6

### Once only

program 1

type_predicate_annotation 1

type_predicate 1

parenthesized_expression 1

union_type 1

literal_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.5a89d28e63bfd07f57c2f20750537b5d0ca67ae8b03e8e5519962598876920c4.generated.txt)

[root](#folder-content) [core](#folder-content-core) [loaders](#folder-content-core-loaders)

## panel.loader.ts

- Subject: panel
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 57

Blank lines 6

Bytes 2422

Definitions 10

Exported 2

Callable 6

Call edges 7

isolated flow 7

entry flow 2

relay flow 1

Findings no anomalies

blocksOf:31
**relay** · `in 1` · `out 3`
calls: [listAt](30-Anatomy.Bane's-Lab-Content#file-content-core-selectors-payload-selector-ts), [listAt](30-Anatomy.Bane's-Lab-Content#file-content-core-selectors-payload-selector-ts), [listAt](30-Anatomy.Bane's-Lab-Content#file-content-core-selectors-payload-selector-ts)
called by: [sectionOf](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-panel-loader-ts)

sectionOf:38
**entry** · `in 0` · `out 2`
calls: [stringsOf](30-Anatomy.Bane's-Lab-Content#file-content-core-converters-section-converter-ts), [blocksOf](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-panel-loader-ts)
called by: none

readPanelSections:51
**entry** · `in 0` · `out 2`
calls: [listAt](30-Anatomy.Bane's-Lab-Content#file-content-core-selectors-payload-selector-ts), [tabsIn](30-Anatomy.Bane's-Lab-Content#file-content-core-selectors-payload-selector-ts)
called by: none

isPanel:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

panelOf:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

kind:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tag:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

id:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

isChapterTab:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

content:52
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 208 steps

### Syntax kinds

identifier 98

call_expression 19

arguments 19

import_specifier 18

predefined_type 15

string 14

property_identifier 14

binary_expression 13

### Once only

program 1

shorthand_property_identifier 1

number 1

undefined 1

export_statement 1

union_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.494a345aeebd07e0e04b36538d6e95317ad76f32b378345bc19ae0956dbf8612.generated.txt)

[root](#folder-content) [core](#folder-content-core) [loaders](#folder-content-core-loaders)

## payload.loader.ts

- Subject: payload
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 80

Blank lines 7

Bytes 2933

Definitions 15

Exported 10

Callable 7

Call edges 8

isolated flow 8

entry flow 3

leaf flow 2

relay flow 2

Findings no anomalies

collectStrings:22
**relay** · `in 1` · `out 2`
calls: [isCodeSample](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-payload-loader-ts), [isRecord](30-Anatomy.Bane's-Lab-Content#file-content-core-selectors-payload-selector-ts)
called by: [readPagePayload](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-payload-loader-ts)

tabsOf:44
**relay** · `in 1` · `out 1`
calls: [isRecord](30-Anatomy.Bane's-Lab-Content#file-content-core-selectors-payload-selector-ts)
called by: [readPagePayload](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-payload-loader-ts)

isCodeSample:18
**leaf** · `in 1` · `out 0`
calls: none
called by: [collectStrings](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-payload-loader-ts)

payloadFileOf:58
**leaf** · `in 1` · `out 0`
calls: none
called by: [surfaceInputFiles](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-chapter-loader-ts)

readPagePayload:67
**entry** · `in 0` · `out 3`
calls: [collectStrings](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-payload-loader-ts), [tabsOf](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-payload-loader-ts), [isRecord](30-Anatomy.Bane's-Lab-Content#file-content-core-selectors-payload-selector-ts)
called by: none

idsOf:35
**entry** · `in 0` · `out 1`
calls: [isRecord](30-Anatomy.Bane's-Lab-Content#file-content-core-selectors-payload-selector-ts)
called by: none

readPageContent:62
**entry** · `in 0` · `out 1`
calls: [isRecord](30-Anatomy.Bane's-Lab-Content#file-content-core-selectors-payload-selector-ts)
called by: none

id:52
**isolated** · `in 0` · `out 0`
calls: none
called by: none

file:68
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parsed:69
**isolated** · `in 0` · `out 0`
calls: none
called by: none

content:70
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tabs:74
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sections:75
**isolated** · `in 0` · `out 0`
calls: none
called by: none

title:76
**isolated** · `in 0` · `out 0`
calls: none
called by: none

label:77
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 286 steps

### Syntax kinds

identifier 134

call_expression 27

arguments 27

type_annotation 18

import_specifier 17

lexical_declaration 17

variable_declarator 17

predefined_type 17

### Once only

program 1

generic_type 1

type_arguments 1

array_pattern 1

union_type 1

literal_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.afa19e9e78912c529b3df67f645bb9f0d2ca32248af15b2aa397ee0e3b7eb75b.generated.txt)

[root](#folder-content) [core](#folder-content-core) [loaders](#folder-content-core-loaders)

## readme.loader.ts

- Subject: readme
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 113

Blank lines 9

Bytes 4481

Definitions 22

Exported 8

Callable 9

Call edges 20

isolated flow 13

entry flow 4

relay flow 4

leaf flow 1

Findings no anomalies

metaOf:101
**relay** · `in 2` · `out 2`
calls: [isRecord](30-Anatomy.Bane's-Lab-Content#file-content-core-selectors-payload-selector-ts), [textAt](30-Anatomy.Bane's-Lab-Content#file-content-core-selectors-payload-selector-ts)
called by: [readmeInputsOf](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-readme-loader-ts), [readmeInputsOf](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-readme-loader-ts)

readmeInputsOf:107
**relay** · `in 1` · `out 2`
calls: [metaOf](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-readme-loader-ts), [metaOf](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-readme-loader-ts)
called by: [shapeInputOf](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-chapter-loader-ts)

diagramOf:50
**relay** · `in 1` · `out 1`
calls: [textAt](30-Anatomy.Bane's-Lab-Content#file-content-core-selectors-payload-selector-ts)
called by: [sectionOf](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-readme-loader-ts)

tabsOf:79
**relay** · `in 1` · `out 1`
calls: [listAt](30-Anatomy.Bane's-Lab-Content#file-content-core-selectors-payload-selector-ts)
called by: [readStructuredPage](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-readme-loader-ts)

lessonsOf:36
**leaf** · `in 1` · `out 0`
calls: none
called by: [sectionOf](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-readme-loader-ts)

sectionOf:55
**entry** · `in 0` · `out 5`
calls: [diagramOf](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-readme-loader-ts), [lessonsOf](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-readme-loader-ts), [textAt](30-Anatomy.Bane's-Lab-Content#file-content-core-selectors-payload-selector-ts), [textAt](30-Anatomy.Bane's-Lab-Content#file-content-core-selectors-payload-selector-ts), [textAt](30-Anatomy.Bane's-Lab-Content#file-content-core-selectors-payload-selector-ts)
called by: none

readStructuredPage:87
**entry** · `in 0` · `out 4`
calls: [tabsOf](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-readme-loader-ts), [isRecord](30-Anatomy.Bane's-Lab-Content#file-content-core-selectors-payload-selector-ts), [textAt](30-Anatomy.Bane's-Lab-Content#file-content-core-selectors-payload-selector-ts), [textAt](30-Anatomy.Bane's-Lab-Content#file-content-core-selectors-payload-selector-ts)
called by: none

tabOf:71
**entry** · `in 0` · `out 3`
calls: [listAt](30-Anatomy.Bane's-Lab-Content#file-content-core-selectors-payload-selector-ts), [textAt](30-Anatomy.Bane's-Lab-Content#file-content-core-selectors-payload-selector-ts), [textAt](30-Anatomy.Bane's-Lab-Content#file-content-core-selectors-payload-selector-ts)
called by: none

subsectionOf:46
**entry** · `in 0` · `out 2`
calls: [textAt](30-Anatomy.Bane's-Lab-Content#file-content-core-selectors-payload-selector-ts), [textAt](30-Anatomy.Bane's-Lab-Content#file-content-core-selectors-payload-selector-ts)
called by: none

problem:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

principle:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

block:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

subsections:56
**isolated** · `in 0` · `out 0`
calls: none
called by: none

blocks:57
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tabs:80
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parsed:88
**isolated** · `in 0` · `out 0`
calls: none
called by: none

content:102
**isolated** · `in 0` · `out 0`
calls: none
called by: none

meta:103
**isolated** · `in 0` · `out 0`
calls: none
called by: none

methodology:108
**isolated** · `in 0` · `out 0`
calls: none
called by: none

faq:109
**isolated** · `in 0` · `out 0`
calls: none
called by: none

exhibits:110
**isolated** · `in 0` · `out 0`
calls: none
called by: none

present:111
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 420 steps

### Syntax kinds

identifier 200

call_expression 43

arguments 43

import_specifier 33

property_identifier 32

binary_expression 25

lexical_declaration 23

variable_declarator 23

### Once only

program 1

undefined 1

number 1

unary_expression 1

type_predicate_annotation 1

type_predicate 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.f96bc194055eb84464513fa88e686553477ff3f10687284b79ce4de11d366b13.generated.txt)

[root](#folder-content) [core](#folder-content-core) [loaders](#folder-content-core-loaders)

## section.loader.ts

- Subject: section
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 38

Blank lines 4

Bytes 2086

Definitions 8

Exported 7

Callable 3

Call edges 1

isolated flow 7

entry flow 1

Findings no anomalies

packageSections:32
**entry** · `in 0` · `out 1`
calls: [markdownSectionsOf](30-Anatomy.Bane's-Lab-Content#file-content-core-converters-section-converter-ts)
called by: none

PAGE_IDS_MODULE:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sitePages:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ids:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

readSections:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

found:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

modules:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

readme:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 176 steps

### Syntax kinds

identifier 76

call_expression 21

arguments 21

property_identifier 20

member_expression 15

import_specifier 14

string 13

string_fragment 13

### Once only

program 1

import 1

type_predicate_annotation 1

type_predicate 1

object_type 1

shorthand_property_identifier 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.e10225f6e8718f867c2abb31989739366ce9cca325a95ff9b313accd4bc677d6.generated.txt)

[root](#folder-content) [core](#folder-content-core) [loaders](#folder-content-core-loaders)

## seed.loader.ts

- Subject: seed
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 41

Blank lines 7

Bytes 2105

Definitions 9

Exported 8

Callable 7

Call edges 1

isolated flow 6

leaf flow 2

entry flow 1

Findings no anomalies

seedsTarget:37
**leaf** · `in 1` · `out 0`
calls: none
called by: [derive](30-Anatomy.Bane's-Lab-Content#file-content-runtime-entrypoints-leak-entrypoint-ts)

isSeedReport:41
**leaf** · `in 1` · `out 0`
calls: none
called by: [readSeeds](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-seed-loader-ts)

readSeeds:45
**entry** · `in 0` · `out 1`
calls: [isSeedReport](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-seed-loader-ts)
called by: none

loadFaces:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

readModelTemplate:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

readModels:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

folder:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

readOperatorProfile:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parsed:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 177 steps

### Syntax kinds

identifier 77

call_expression 24

arguments 24

string 18

string_fragment 18

import_specifier 16

property_identifier 14

formal_parameters 10

### Once only

program 1

array_type 1

parenthesized_expression 1

type_predicate_annotation 1

type_predicate 1

unary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.91b32bbecae0e7d4fd2f772b1ae1433c0258f8504c0750f51d7ffd360a714115.generated.txt)

[root](#folder-content) [core](#folder-content-core) [loaders](#folder-content-core-loaders)

## strings.loader.ts

- Subject: strings
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 52

Blank lines 7

Bytes 2358

Definitions 11

Exported 7

Callable 6

Call edges 3

isolated flow 7

leaf flow 2

entry flow 1

relay flow 1

Findings no anomalies

moduleFiles:35
**relay** · `in 1` · `out 1`
calls: [stringsFolders](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-strings-loader-ts)
called by: [readStringsModules](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-strings-loader-ts)

literalsOf:15
**leaf** · `in 1` · `out 0`
calls: none
called by: [readStringsModules](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-strings-loader-ts)

stringsFolders:29
**leaf** · `in 1` · `out 0`
calls: none
called by: [moduleFiles](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-strings-loader-ts)

readStringsModules:44
**entry** · `in 0` · `out 2`
calls: [literalsOf](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-strings-loader-ts), [moduleFiles](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-strings-loader-ts)
called by: none

STRINGS_CONCERN:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MEMBER:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MEMBER_BELOW_ROOT:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

root:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

literals:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

toneTarget:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

baselineTarget:57
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 213 steps

### Syntax kinds

identifier 85

call_expression 28

arguments 28

property_identifier 26

member_expression 21

string_fragment 16

string 15

import_specifier 14

### Once only

program 1

template_string 1

template_substitution 1

null 1

undefined 1

object_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.a93bb0cd51e47189d04453e274f7957f61a6c622c7695498739dd99388e1de56.generated.txt)

[root](#folder-content) [core](#folder-content-core)

## matchers

A **concern** on the **processing** layer holding **1** file, **153** lines of code, **42** definitions and **10** call edges.

### Stats

Files 1

Lines of code 153

Blank lines 14

Bytes 5925

Definitions 42

Exported 18

Callable 15

Call edges 10

isolated flow 29

leaf flow 6

entry flow 4

relay flow 3

Findings no anomalies

the folder's walk 646 steps

### Files

[leak.matcher.ts](#file-content-core-matchers-leak-matcher-ts)

- Subject: leak
- Concern: matcher
- Layer: processing
- 153 lines of code
- 42 definitions
- 10 call edges

[root](#folder-content) [core](#folder-content-core) [matchers](#folder-content-core-matchers)

## leak.matcher.ts

- Subject: leak
- Concern: matcher
- Layer: processing

### Stats

Files 1

Lines of code 153

Blank lines 14

Bytes 5925

Definitions 42

Exported 18

Callable 15

Call edges 10

isolated flow 29

leaf flow 6

entry flow 4

relay flow 3

Findings no anomalies

within:105
**leaf** · `in 3` · `out 0`
calls: none
called by: [isWordCode](30-Anatomy.Bane's-Lab-Content#file-content-core-matchers-leak-matcher-ts), [isWordCode](30-Anatomy.Bane's-Lab-Content#file-content-core-matchers-leak-matcher-ts), [isWordCode](30-Anatomy.Bane's-Lab-Content#file-content-core-matchers-leak-matcher-ts)

isWorkspacePath:67
**leaf** · `in 2` · `out 0`
calls: none
called by: [spanReason](30-Anatomy.Bane's-Lab-Content#file-content-core-matchers-leak-matcher-ts), [tokenReason](30-Anatomy.Bane's-Lab-Content#file-content-core-matchers-leak-matcher-ts)

isWordCode:109
**relay** · `in 1` · `out 3`
calls: [within](30-Anatomy.Bane's-Lab-Content#file-content-core-matchers-leak-matcher-ts), [within](30-Anatomy.Bane's-Lab-Content#file-content-core-matchers-leak-matcher-ts), [within](30-Anatomy.Bane's-Lab-Content#file-content-core-matchers-leak-matcher-ts)
called by: [wordsOf](30-Anatomy.Bane's-Lab-Content#file-content-core-matchers-leak-matcher-ts)

identifierTokens:63
**relay** · `in 1` · `out 1`
calls: [plainTokens](30-Anatomy.Bane's-Lab-Content#file-content-core-matchers-leak-matcher-ts)
called by: [anatomyVocabulary](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-leak-loader-ts)

matchAt:148
**relay** · `in 1` · `out 1`
calls: [digestOf](30-Anatomy.Bane's-Lab-Content#file-content-core-matchers-leak-matcher-ts)
called by: [privateTermScanner](30-Anatomy.Bane's-Lab-Content#file-content-core-matchers-leak-matcher-ts)

plainTokens:35
**leaf** · `in 1` · `out 0`
calls: none
called by: [identifierTokens](30-Anatomy.Bane's-Lab-Content#file-content-core-matchers-leak-matcher-ts)

hasIdentifierShape:54
**leaf** · `in 1` · `out 0`
calls: none
called by: [tokenReason](30-Anatomy.Bane's-Lab-Content#file-content-core-matchers-leak-matcher-ts)

leaksIn:72
**leaf** · `in 1` · `out 0`
calls: none
called by: [validatePayload](30-Anatomy.Bane's-Lab-Content#file-content-core-validators-leak-validator-ts)

digestOf:141
**leaf** · `in 1` · `out 0`
calls: none
called by: [matchAt](30-Anatomy.Bane's-Lab-Content#file-content-core-matchers-leak-matcher-ts)

tokenReason:83
**entry** · `in 0` · `out 2`
calls: [hasIdentifierShape](30-Anatomy.Bane's-Lab-Content#file-content-core-matchers-leak-matcher-ts), [isWorkspacePath](30-Anatomy.Bane's-Lab-Content#file-content-core-matchers-leak-matcher-ts)
called by: none

spanReason:77
**entry** · `in 0` · `out 1`
calls: [isWorkspacePath](30-Anatomy.Bane's-Lab-Content#file-content-core-matchers-leak-matcher-ts)
called by: none

wordsOf:113
**entry** · `in 0` · `out 1`
calls: [isWordCode](30-Anatomy.Bane's-Lab-Content#file-content-core-matchers-leak-matcher-ts)
called by: none

privateTermScanner:136
**entry** · `in 0` · `out 1`
calls: [matchAt](30-Anatomy.Bane's-Lab-Content#file-content-core-matchers-leak-matcher-ts)
called by: none

Word:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NEWLINE_CODE:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DIGIT_CODES:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

UPPER_CODES:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LOWER_CODES:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

IDENTIFIER_MARKS:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

inlineCodeSpans:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

open:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

close:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

span:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tokens:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

current:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

cut:68
**isolated** · `in 0` · `out 0`
calls: none
called by: none

spans:89
**isolated** · `in 0` · `out 0`
calls: none
called by: none

reason:94
**isolated** · `in 0` · `out 0`
calls: none
called by: none

seen:97
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fresh:99
**isolated** · `in 0` · `out 0`
calls: none
called by: none

line:115
**isolated** · `in 0` · `out 0`
calls: none
called by: none

start:116
**isolated** · `in 0` · `out 0`
calls: none
called by: none

at:117
**isolated** · `in 0` · `out 0`
calls: none
called by: none

code:118
**isolated** · `in 0` · `out 0`
calls: none
called by: none

blanked:132
**isolated** · `in 0` · `out 0`
calls: none
called by: none

cache:140
**isolated** · `in 0` · `out 0`
calls: none
called by: none

known:142
**isolated** · `in 0` · `out 0`
calls: none
called by: none

firsts:146
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lengths:147
**isolated** · `in 0` · `out 0`
calls: none
called by: none

run:149
**isolated** · `in 0` · `out 0`
calls: none
called by: none

words:153
**isolated** · `in 0` · `out 0`
calls: none
called by: none

first:158
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 646 steps

### Syntax kinds

identifier 276

property_identifier 68

arguments 64

member_expression 62

call_expression 59

type_annotation 50

predefined_type 47

lexical_declaration 45

### Once only

program 1

interface_declaration 1

interface_body 1

while_statement 1

break_statement 1

else_clause 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.a1a6104c1facbc3dc75bbcc287928cd0d4d07a5e1a6e399efc48bd5db0f7008c.generated.txt)

[root](#folder-content) [core](#folder-content-core)

## normalizers

A **concern** on the **processing** layer holding **4** files, **145** lines of code, **42** definitions and **10** call edges.

### Stats

Files 4

Lines of code 145

Blank lines 18

Bytes 5845

Definitions 42

Exported 26

Callable 17

Call edges 10

isolated flow 28

relay flow 8

leaf flow 6

Findings no anomalies

the folder's walk 619 steps

### Files

[link.normalizer.ts](#file-content-core-normalizers-link-normalizer-ts)

- Subject: link
- Concern: normalizer
- Layer: processing
- 42 lines of code
- 15 definitions
- 2 call edges

[readme.normalizer.ts](#file-content-core-normalizers-readme-normalizer-ts)

- Subject: readme
- Concern: normalizer
- Layer: processing
- 28 lines of code
- 7 definitions
- 0 call edges

[sentence.normalizer.ts](#file-content-core-normalizers-sentence-normalizer-ts)

- Subject: sentence
- Concern: normalizer
- Layer: processing
- 13 lines of code
- 4 definitions
- 0 call edges

[word.normalizer.ts](#file-content-core-normalizers-word-normalizer-ts)

- Subject: word
- Concern: normalizer
- Layer: processing
- 62 lines of code
- 16 definitions
- 8 call edges

[root](#folder-content) [core](#folder-content-core) [normalizers](#folder-content-core-normalizers)

## link.normalizer.ts

- Subject: link
- Concern: normalizer
- Layer: processing

### Stats

Files 1

Lines of code 42

Blank lines 4

Bytes 1868

Definitions 15

Exported 2

Callable 3

Call edges 2

isolated flow 12

relay flow 2

leaf flow 1

Findings no anomalies

relinked:34
**relay** · `in 2` · `out 1`
calls: [relinkLine](30-Anatomy.Bane's-Lab-Content#file-content-core-normalizers-link-normalizer-ts)
called by: [renderChapters](30-Anatomy.Bane's-Lab-Content#file-content-core-renderers-chapter-renderer-ts), [renderWiki](30-Anatomy.Bane's-Lab-Content#file-content-core-renderers-wiki-renderer-ts)

relinkLine:18
**relay** · `in 1` · `out 1`
calls: [targetOf](30-Anatomy.Bane's-Lab-Content#file-content-core-normalizers-link-normalizer-ts)
called by: [relinked](30-Anatomy.Bane's-Lab-Content#file-content-core-normalizers-link-normalizer-ts)

targetOf:9
**leaf** · `in 1` · `out 0`
calls: none
called by: [relinkLine](30-Anatomy.Bane's-Lab-Content#file-content-core-normalizers-link-normalizer-ts)

ROOT_LINK:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

hash:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

path:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fragment:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[page = "", tab = null]: 13

**isolated** · `in 0` · `out 0`
calls: none
called by: none

file:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

out:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

index:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

open:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

close:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

start:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fenced:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 204 steps

### Syntax kinds

identifier 97

call_expression 17

member_expression 17

property_identifier 17

arguments 17

lexical_declaration 15

variable_declarator 15

binary_expression 13

### Once only

program 1

array_pattern 1

while_statement 1

augmented_assignment_expression 1

export_statement 1

false 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.aa99ce530267d676f99eb32fe1db8d4bb8d317b1f41c5abdf41450d499b7eb8f.generated.txt)

[root](#folder-content) [core](#folder-content-core) [normalizers](#folder-content-core-normalizers)

## readme.normalizer.ts

- Subject: readme
- Concern: normalizer
- Layer: processing

### Stats

Files 1

Lines of code 28

Blank lines 4

Bytes 1179

Definitions 7

Exported 7

Callable 4

Call edges 0

isolated flow 5

leaf flow 2

Findings no anomalies

isRepositoryPage:12
**leaf** · `in 1` · `out 0`
calls: none
called by: [exhibitChapters](30-Anatomy.Bane's-Lab-Content#file-content-core-renderers-readme-renderer-ts)

pageFolderOf:16
**leaf** · `in 1` · `out 0`
calls: none
called by: [folderOf](30-Anatomy.Bane's-Lab-Content#file-content-core-renderers-chapter-renderer-ts)

anchorOf:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

out:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

kept:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

firstSentenceOf:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

stop:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 112 steps

### Syntax kinds

identifier 52

member_expression 10

property_identifier 10

type_annotation 9

predefined_type 9

call_expression 9

arguments 9

import_specifier 8

### Once only

program 1

for_in_statement 1

expression_statement 1

augmented_assignment_expression 1

parenthesized_expression 1

unary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.dc8b137927cb13457b12b5a5afc27740c06f4ba0c36bf6a5219bbb0eb4e250ea.generated.txt)

[root](#folder-content) [core](#folder-content-core) [normalizers](#folder-content-core-normalizers)

## sentence.normalizer.ts

- Subject: sentence
- Concern: normalizer
- Layer: processing

### Stats

Files 1

Lines of code 13

Blank lines 1

Bytes 529

Definitions 4

Exported 4

Callable 1

Call edges 0

isolated flow 4

Findings no anomalies

isLabeledItem:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

trimmed:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

close:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

after:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 55 steps

### Syntax kinds

identifier 22

member_expression 8

property_identifier 8

call_expression 6

arguments 6

lexical_declaration 4

variable_declarator 4

statement_block 3

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

string 1

string_fragment 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.d13639a4daaad45a5f17e03b8cfa164a0cccfb83774d94ef02cd3cc1e78d2f95.generated.txt)

[root](#folder-content) [core](#folder-content-core) [normalizers](#folder-content-core-normalizers)

## word.normalizer.ts

- Subject: word
- Concern: normalizer
- Layer: processing

### Stats

Files 1

Lines of code 62

Blank lines 9

Bytes 2269

Definitions 16

Exported 13

Callable 9

Call edges 8

isolated flow 7

relay flow 6

leaf flow 3

Findings no anomalies

isBoundary:26
**leaf** · `in 2` · `out 0`
calls: none
called by: [countTerm](30-Anatomy.Bane's-Lab-Content#file-content-core-normalizers-word-normalizer-ts), [countTerm](30-Anatomy.Bane's-Lab-Content#file-content-core-normalizers-word-normalizer-ts)

countTerm:30
**relay** · `in 1` · `out 2`
calls: [isBoundary](30-Anatomy.Bane's-Lab-Content#file-content-core-normalizers-word-normalizer-ts), [isBoundary](30-Anatomy.Bane's-Lab-Content#file-content-core-normalizers-word-normalizer-ts)
called by: [countAny](30-Anatomy.Bane's-Lab-Content#file-content-core-normalizers-word-normalizer-ts)

digitMetricsOf:69
**relay** · `in 1` · `out 2`
calls: [isDigitMetric](30-Anatomy.Bane's-Lab-Content#file-content-core-normalizers-word-normalizer-ts), [lowerWordsOf](30-Anatomy.Bane's-Lab-Content#file-content-core-normalizers-word-normalizer-ts)
called by: [measureLiterals](30-Anatomy.Bane's-Lab-Content#file-content-core-analyzers-tone-analyzer-ts)

lowerWordsOf:22
**relay** · `in 1` · `out 1`
calls: [wordsOf](30-Anatomy.Bane's-Lab-Content#file-content-core-normalizers-word-normalizer-ts)
called by: [digitMetricsOf](30-Anatomy.Bane's-Lab-Content#file-content-core-normalizers-word-normalizer-ts)

countAny:44
**relay** · `in 1` · `out 1`
calls: [countTerm](30-Anatomy.Bane's-Lab-Content#file-content-core-normalizers-word-normalizer-ts)
called by: [measureLiterals](30-Anatomy.Bane's-Lab-Content#file-content-core-analyzers-tone-analyzer-ts)

isNumeric:52
**relay** · `in 1` · `out 1`
calls: [isDigit](30-Anatomy.Bane's-Lab-Content#file-content-core-normalizers-word-normalizer-ts)
called by: [isDigitMetric](30-Anatomy.Bane's-Lab-Content#file-content-core-normalizers-word-normalizer-ts)

isDigitMetric:64
**relay** · `in 1` · `out 1`
calls: [isNumeric](30-Anatomy.Bane's-Lab-Content#file-content-core-normalizers-word-normalizer-ts)
called by: [digitMetricsOf](30-Anatomy.Bane's-Lab-Content#file-content-core-normalizers-word-normalizer-ts)

wordsOf:3
**leaf** · `in 1` · `out 0`
calls: none
called by: [lowerWordsOf](30-Anatomy.Bane's-Lab-Content#file-content-core-normalizers-word-normalizer-ts)

isDigit:48
**leaf** · `in 1` · `out 0`
calls: none
called by: [isNumeric](30-Anatomy.Bane's-Lab-Content#file-content-core-normalizers-word-normalizer-ts)

words:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

current:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

count:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

from:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

before:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

after:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

unit:65
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 248 steps

### Syntax kinds

identifier 111

member_expression 25

property_identifier 25

type_annotation 23

predefined_type 23

call_expression 23

arguments 23

binary_expression 21

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

array 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.ea73d92e84f694f1d8167c80ffa8e3ea5954b0d9227dfea9621198085533dcae.generated.txt)

[root](#folder-content) [core](#folder-content-core)

## persistence

A **concern** on the **infrastructure** layer holding **2** files, **62** lines of code, **14** definitions and **5** call edges.

### Stats

Files 2

Lines of code 62

Blank lines 9

Bytes 2824

Definitions 14

Exported 9

Callable 9

Call edges 5

isolated flow 7

entry flow 3

leaf flow 2

relay flow 2

Findings no anomalies

the folder's walk 295 steps

### Files

[chapter.persistence.ts](#file-content-core-persistence-chapter-persistence-ts)

- Subject: chapter
- Concern: persistence
- Layer: infrastructure
- 34 lines of code
- 9 definitions
- 2 call edges

[report.persistence.ts](#file-content-core-persistence-report-persistence-ts)

- Subject: report
- Concern: persistence
- Layer: infrastructure
- 28 lines of code
- 5 definitions
- 3 call edges

[root](#folder-content) [core](#folder-content-core) [persistence](#folder-content-core-persistence)

## chapter.persistence.ts

- Subject: chapter
- Concern: persistence
- Layer: infrastructure

### Stats

Files 1

Lines of code 34

Blank lines 4

Bytes 1667

Definitions 9

Exported 5

Callable 4

Call edges 2

isolated flow 6

entry flow 2

leaf flow 1

Findings no anomalies

markdownIn:12
**leaf** · `in 1` · `out 0`
calls: none
called by: [staleChaptersOf](30-Anatomy.Bane's-Lab-Content#file-content-core-persistence-chapter-persistence-ts)

staleChaptersOf:22
**entry** · `in 0` · `out 1`
calls: [markdownIn](30-Anatomy.Bane's-Lab-Content#file-content-core-persistence-chapter-persistence-ts)
called by: none

persistChapters:28
**entry** · `in 0` · `out 1`
calls: [persistText](30-Anatomy.Bane's-Lab-Content#file-content-core-persistence-report-persistence-ts)
called by: none

folderOf:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

slash:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

target:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rendered:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

folders:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

stale:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 195 steps

### Syntax kinds

identifier 85

arguments 25

call_expression 23

property_identifier 22

member_expression 21

required_parameter 14

formal_parameters 11

type_annotation 11

### Once only

program 1

if_statement 1

object 1

pair 1

true 1

spread_element 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.97b3106c98ce24b594c86c34e54d23aec61b3f6188c0b3529d966506d024ce48.generated.txt)

[root](#folder-content) [core](#folder-content-core) [persistence](#folder-content-core-persistence)

## report.persistence.ts

- Subject: report
- Concern: persistence
- Layer: infrastructure

### Stats

Files 1

Lines of code 28

Blank lines 5

Bytes 1157

Definitions 5

Exported 4

Callable 5

Call edges 3

relay flow 2

entry flow 1

isolated flow 1

leaf flow 1

Findings no anomalies

ensureFolder:6
**leaf** · `in 3` · `out 0`
calls: none
called by: [persistGeneratedMarkdown](30-Anatomy.Bane's-Lab-Content#file-content-core-persistence-report-persistence-ts), [persistJson](30-Anatomy.Bane's-Lab-Content#file-content-core-persistence-report-persistence-ts), [persistText](30-Anatomy.Bane's-Lab-Content#file-content-core-persistence-report-persistence-ts)

persistJson:10
**relay** · `in 2` · `out 1`
calls: [ensureFolder](30-Anatomy.Bane's-Lab-Content#file-content-core-persistence-report-persistence-ts)
called by: [derive](30-Anatomy.Bane's-Lab-Content#file-content-runtime-entrypoints-leak-entrypoint-ts), [derive](30-Anatomy.Bane's-Lab-Content#file-content-runtime-entrypoints-link-entrypoint-ts)

persistText:15
**relay** · `in 1` · `out 1`
calls: [ensureFolder](30-Anatomy.Bane's-Lab-Content#file-content-core-persistence-report-persistence-ts)
called by: [persistChapters](30-Anatomy.Bane's-Lab-Content#file-content-core-persistence-chapter-persistence-ts)

persistGeneratedMarkdown:20
**entry** · `in 0` · `out 1`
calls: [ensureFolder](30-Anatomy.Bane's-Lab-Content#file-content-core-persistence-report-persistence-ts)
called by: none

readJsonOrNull:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 100 steps

### Syntax kinds

identifier 50

type_annotation 13

predefined_type 13

call_expression 11

arguments 11

import_specifier 8

required_parameter 8

expression_statement 7

### Once only

program 1

object 1

pair 1

true 1

if_statement 1

parenthesized_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.46ea4aecdec7c21d467b5668fab1a120c84e31a07ac3652c4da2f68c8ecdb23d.generated.txt)

[root](#folder-content) [core](#folder-content-core)

## renderers

A **concern** on the **product** layer holding **6** files, **590** lines of code, **108** definitions and **39** call edges.

### Stats

Files 6

Lines of code 590

Blank lines 49

Bytes 23042

Definitions 108

Exported 38

Callable 45

Call edges 39

isolated flow 73

entry flow 17

leaf flow 15

relay flow 3

Findings no anomalies

the folder's walk 2324 steps

### Files

[baseline.renderer.ts](#file-content-core-renderers-baseline-renderer-ts)

- Subject: baseline
- Concern: renderer
- Layer: product
- 62 lines of code
- 11 definitions
- 2 call edges

[chapter.renderer.ts](#file-content-core-renderers-chapter-renderer-ts)

- Subject: chapter
- Concern: renderer
- Layer: product
- 97 lines of code
- 24 definitions
- 9 call edges

[faq.renderer.ts](#file-content-core-renderers-faq-renderer-ts)

- Subject: faq
- Concern: renderer
- Layer: product
- 37 lines of code
- 4 definitions
- 1 call edges

[markdown.renderer.ts](#file-content-core-renderers-markdown-renderer-ts)

- Subject: markdown
- Concern: renderer
- Layer: product
- 39 lines of code
- 11 definitions
- 1 call edges

[readme.renderer.ts](#file-content-core-renderers-readme-renderer-ts)

- Subject: readme
- Concern: renderer
- Layer: product
- 184 lines of code
- 27 definitions
- 16 call edges

[wiki.renderer.ts](#file-content-core-renderers-wiki-renderer-ts)

- Subject: wiki
- Concern: renderer
- Layer: product
- 171 lines of code
- 31 definitions
- 10 call edges

[root](#folder-content) [core](#folder-content-core) [renderers](#folder-content-core-renderers)

## baseline.renderer.ts

- Subject: baseline
- Concern: renderer
- Layer: product

### Stats

Files 1

Lines of code 62

Blank lines 4

Bytes 2198

Definitions 11

Exported 2

Callable 3

Call edges 2

isolated flow 8

leaf flow 2

entry flow 1

Findings no anomalies

row:19
**leaf** · `in 1` · `out 0`
calls: none
called by: [renderBaseline](30-Anatomy.Bane's-Lab-Content#file-content-core-renderers-baseline-renderer-ts)

wordsPerSentence:23
**leaf** · `in 1` · `out 0`
calls: none
called by: [renderBaseline](30-Anatomy.Bane's-Lab-Content#file-content-core-renderers-baseline-renderer-ts)

renderBaseline:27
**entry** · `in 0` · `out 2`
calls: [row](30-Anatomy.Bane's-Lab-Content#file-content-core-renderers-baseline-renderer-ts), [wordsPerSentence](30-Anatomy.Bane's-Lab-Content#file-content-core-renderers-baseline-renderer-ts)
called by: none

FRONTMATTER:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CELL:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EDGE:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EDGE_END:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RULE:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HEADING:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DECIMALS:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lines:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 180 steps

### Syntax kinds

identifier 89

call_expression 23

arguments 23

member_expression 22

property_identifier 22

string_fragment 15

string 13

lexical_declaration 11

### Once only

program 1

readonly_type 1

array_type 1

ternary_expression 1

parenthesized_expression 1

export_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.4f6ce1fbd988174fc7ec6979a9d1ca596eae68f04d93ed5b1fee71cb22d36c2b.generated.txt)

[root](#folder-content) [core](#folder-content-core) [renderers](#folder-content-core-renderers)

## chapter.renderer.ts

- Subject: chapter
- Concern: renderer
- Layer: product

### Stats

Files 1

Lines of code 97

Blank lines 9

Bytes 4204

Definitions 24

Exported 9

Callable 9

Call edges 9

isolated flow 16

leaf flow 4

entry flow 3

relay flow 1

Findings no anomalies

chapterPathOf:26
**leaf** · `in 2` · `out 0`
calls: none
called by: [chapterOf](30-Anatomy.Bane's-Lab-Content#file-content-core-renderers-chapter-renderer-ts), [repositoryResolver](30-Anatomy.Bane's-Lab-Content#file-content-core-renderers-chapter-renderer-ts)

repositoryResolver:44
**relay** · `in 1` · `out 2`
calls: [chapterPathOf](30-Anatomy.Bane's-Lab-Content#file-content-core-renderers-chapter-renderer-ts), [relativeTo](30-Anatomy.Bane's-Lab-Content#file-content-core-renderers-chapter-renderer-ts)
called by: [renderChapters](30-Anatomy.Bane's-Lab-Content#file-content-core-renderers-chapter-renderer-ts)

relativeTo:36
**leaf** · `in 1` · `out 0`
calls: none
called by: [repositoryResolver](30-Anatomy.Bane's-Lab-Content#file-content-core-renderers-chapter-renderer-ts)

chapterList:67
**leaf** · `in 1` · `out 0`
calls: none
called by: [chapterOf](30-Anatomy.Bane's-Lab-Content#file-content-core-renderers-chapter-renderer-ts)

folderOfFile:89
**leaf** · `in 1` · `out 0`
calls: none
called by: [renderChapters](30-Anatomy.Bane's-Lab-Content#file-content-core-renderers-chapter-renderer-ts)

renderChapters:94
**entry** · `in 0` · `out 4`
calls: [relinked](30-Anatomy.Bane's-Lab-Content#file-content-core-normalizers-link-normalizer-ts), [folderOfFile](30-Anatomy.Bane's-Lab-Content#file-content-core-renderers-chapter-renderer-ts), [repositoryResolver](30-Anatomy.Bane's-Lab-Content#file-content-core-renderers-chapter-renderer-ts), [renderReadme](30-Anatomy.Bane's-Lab-Content#file-content-core-renderers-readme-renderer-ts)
called by: none

chapterOf:74
**entry** · `in 0` · `out 2`
calls: [chapterList](30-Anatomy.Bane's-Lab-Content#file-content-core-renderers-chapter-renderer-ts), [chapterPathOf](30-Anatomy.Bane's-Lab-Content#file-content-core-renderers-chapter-renderer-ts)
called by: none

folderOf:22
**entry** · `in 0` · `out 1`
calls: [pageFolderOf](30-Anatomy.Bane's-Lab-Content#file-content-core-normalizers-readme-normalizer-ts)
called by: none

folder:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

file:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

prefix:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

found:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

source:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

footerOf:58
**isolated** · `in 0` · `out 0`
calls: none
called by: none

root:59
**isolated** · `in 0` · `out 0`
calls: none
called by: none

links:60
**isolated** · `in 0` · `out 0`
calls: none
called by: none

label:61
**isolated** · `in 0` · `out 0`
calls: none
called by: none

items:68
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parts:80
**isolated** · `in 0` · `out 0`
calls: none
called by: none

leads:81
**isolated** · `in 0` · `out 0`
calls: none
called by: none

body:85
**isolated** · `in 0` · `out 0`
calls: none
called by: none

slash:90
**isolated** · `in 0` · `out 0`
calls: none
called by: none

composed:95
**isolated** · `in 0` · `out 0`
calls: none
called by: none

chapters:96
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 460 steps

### Syntax kinds

identifier 209

property_identifier 56

member_expression 50

call_expression 40

arguments 40

required_parameter 29

binary_expression 29

type_annotation 28

### Once only

program 1

readonly_type 1

optional_chain 1

shorthand_property_identifier 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.9bf73960ef72abd2647bbc8d93407da6d572d105b29cfebcd867d67f42459d41.generated.txt)

[root](#folder-content) [core](#folder-content-core) [renderers](#folder-content-core-renderers)

## faq.renderer.ts

- Subject: faq
- Concern: renderer
- Layer: product

### Stats

Files 1

Lines of code 37

Blank lines 2

Bytes 1247

Definitions 4

Exported 2

Callable 2

Call edges 1

isolated flow 3

entry flow 1

Findings no anomalies

renderFaq:30
**entry** · `in 0` · `out 1`
calls: [section](30-Anatomy.Bane's-Lab-Content#file-content-core-renderers-markdown-renderer-ts)
called by: none

question:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rule:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

groups:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 98 steps

### Syntax kinds

identifier 45

member_expression 12

property_identifier 12

import_specifier 11

string 11

call_expression 8

arguments 8

import_statement 6

### Once only

program 1

union_type 1

literal_type 1

null 1

export_statement 1

type_identifier 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.49723c59dfabde54c4bbd57c2e4645238fc2d8d1dca3caaf89a590b7886d65a1.generated.txt)

[root](#folder-content) [core](#folder-content-core) [renderers](#folder-content-core-renderers)

## markdown.renderer.ts

- Subject: markdown
- Concern: renderer
- Layer: product

### Stats

Files 1

Lines of code 39

Blank lines 9

Bytes 1812

Definitions 11

Exported 10

Callable 8

Call edges 1

isolated flow 5

leaf flow 5

entry flow 1

Findings no anomalies

link:16
**leaf** · `in 6` · `out 0`
calls: none
called by: [note](30-Anatomy.Bane's-Lab-Content#file-content-core-renderers-markdown-renderer-ts), [chapterEntry](30-Anatomy.Bane's-Lab-Content#file-content-core-renderers-readme-renderer-ts), [exhibitChapters](30-Anatomy.Bane's-Lab-Content#file-content-core-renderers-readme-renderer-ts), [reading](30-Anatomy.Bane's-Lab-Content#file-content-core-renderers-readme-renderer-ts), [pageLink](30-Anatomy.Bane's-Lab-Content#file-content-core-renderers-wiki-renderer-ts), [pageLink](30-Anatomy.Bane's-Lab-Content#file-content-core-renderers-wiki-renderer-ts)

section:38
**leaf** · `in 6` · `out 0`
calls: none
called by: [renderFaq](30-Anatomy.Bane's-Lab-Content#file-content-core-renderers-faq-renderer-ts), [exhibits](30-Anatomy.Bane's-Lab-Content#file-content-core-renderers-readme-renderer-ts), [loop](30-Anatomy.Bane's-Lab-Content#file-content-core-renderers-readme-renderer-ts), [reading](30-Anatomy.Bane's-Lab-Content#file-content-core-renderers-readme-renderer-ts), [stance](30-Anatomy.Bane's-Lab-Content#file-content-core-renderers-readme-renderer-ts), [works](30-Anatomy.Bane's-Lab-Content#file-content-core-renderers-readme-renderer-ts)

tabFileOf:20
**leaf** · `in 3` · `out 0`
calls: none
called by: [chapterEntry](30-Anatomy.Bane's-Lab-Content#file-content-core-renderers-readme-renderer-ts), [exhibitChapters](30-Anatomy.Bane's-Lab-Content#file-content-core-renderers-readme-renderer-ts), [reading](30-Anatomy.Bane's-Lab-Content#file-content-core-renderers-readme-renderer-ts)

numbered:46
**leaf** · `in 3` · `out 0`
calls: none
called by: [reading](30-Anatomy.Bane's-Lab-Content#file-content-core-renderers-readme-renderer-ts), [stance](30-Anatomy.Bane's-Lab-Content#file-content-core-renderers-readme-renderer-ts), [stepGroup](30-Anatomy.Bane's-Lab-Content#file-content-core-renderers-readme-renderer-ts)

attributionLine:24
**leaf** · `in 2` · `out 0`
calls: none
called by: [renderReadme](30-Anatomy.Bane's-Lab-Content#file-content-core-renderers-readme-renderer-ts), [renderWiki](30-Anatomy.Bane's-Lab-Content#file-content-core-renderers-wiki-renderer-ts)

note:34
**entry** · `in 0` · `out 1`
calls: [link](30-Anatomy.Bane's-Lab-Content#file-content-core-renderers-markdown-renderer-ts)
called by: none

ITALIC:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

owner:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

license:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

image:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

bullets:42
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 175 steps

### Syntax kinds

identifier 86

type_annotation 21

predefined_type 20

binary_expression 17

required_parameter 16

member_expression 12

property_identifier 12

import_specifier 11

### Once only

program 1

type_identifier 1

template_string 1

rest_pattern 1

array 1

spread_element 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.cffa34a69d0815e2bf25c212fa09de08e00fb54f3d2a8dab4eec08b3195a6e36.generated.txt)

[root](#folder-content) [core](#folder-content-core) [renderers](#folder-content-core-renderers)

## readme.renderer.ts

- Subject: readme
- Concern: renderer
- Layer: product

### Stats

Files 1

Lines of code 184

Blank lines 13

Bytes 7068

Definitions 27

Exported 2

Callable 12

Call edges 16

isolated flow 18

entry flow 8

relay flow 1

Findings no anomalies

renderReadme:176
**relay** · `in 1` · `out 1`
calls: [attributionLine](30-Anatomy.Bane's-Lab-Content#file-content-core-renderers-markdown-renderer-ts)
called by: [renderChapters](30-Anatomy.Bane's-Lab-Content#file-content-core-renderers-chapter-renderer-ts)

reading:164
**entry** · `in 0` · `out 4`
calls: [link](30-Anatomy.Bane's-Lab-Content#file-content-core-renderers-markdown-renderer-ts), [numbered](30-Anatomy.Bane's-Lab-Content#file-content-core-renderers-markdown-renderer-ts), [section](30-Anatomy.Bane's-Lab-Content#file-content-core-renderers-markdown-renderer-ts), [tabFileOf](30-Anatomy.Bane's-Lab-Content#file-content-core-renderers-markdown-renderer-ts)
called by: none

exhibitChapters:144
**entry** · `in 0` · `out 3`
calls: [isRepositoryPage](30-Anatomy.Bane's-Lab-Content#file-content-core-normalizers-readme-normalizer-ts), [link](30-Anatomy.Bane's-Lab-Content#file-content-core-renderers-markdown-renderer-ts), [tabFileOf](30-Anatomy.Bane's-Lab-Content#file-content-core-renderers-markdown-renderer-ts)
called by: none

chapterEntry:129
**entry** · `in 0` · `out 2`
calls: [link](30-Anatomy.Bane's-Lab-Content#file-content-core-renderers-markdown-renderer-ts), [tabFileOf](30-Anatomy.Bane's-Lab-Content#file-content-core-renderers-markdown-renderer-ts)
called by: none

stance:138
**entry** · `in 0` · `out 2`
calls: [numbered](30-Anatomy.Bane's-Lab-Content#file-content-core-renderers-markdown-renderer-ts), [section](30-Anatomy.Bane's-Lab-Content#file-content-core-renderers-markdown-renderer-ts)
called by: none

works:134
**entry** · `in 0` · `out 1`
calls: [section](30-Anatomy.Bane's-Lab-Content#file-content-core-renderers-markdown-renderer-ts)
called by: none

exhibits:152
**entry** · `in 0` · `out 1`
calls: [section](30-Anatomy.Bane's-Lab-Content#file-content-core-renderers-markdown-renderer-ts)
called by: none

stepGroup:160
**entry** · `in 0` · `out 1`
calls: [numbered](30-Anatomy.Bane's-Lab-Content#file-content-core-renderers-markdown-renderer-ts)
called by: none

loop:168
**entry** · `in 0` · `out 1`
calls: [section](30-Anatomy.Bane's-Lab-Content#file-content-core-renderers-markdown-renderer-ts)
called by: none

ATTRIBUTION_SPACE:93
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ITEM_INDENT:94
**isolated** · `in 0` · `out 0`
calls: none
called by: none

header:96
**isolated** · `in 0` · `out 0`
calls: none
called by: none

owner:97
**isolated** · `in 0` · `out 0`
calls: none
called by: none

license:103
**isolated** · `in 0` · `out 0`
calls: none
called by: none

icons:104
**isolated** · `in 0` · `out 0`
calls: none
called by: none

logo:105
**isolated** · `in 0` · `out 0`
calls: none
called by: none

callout:109
**isolated** · `in 0` · `out 0`
calls: none
called by: none

grammar:110
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lines:111
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sectionsOf:125
**isolated** · `in 0` · `out 0`
calls: none
called by: none

summary:130
**isolated** · `in 0` · `out 0`
calls: none
called by: none

target:139
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tail:140
**isolated** · `in 0` · `out 0`
calls: none
called by: none

folder:148
**isolated** · `in 0` · `out 0`
calls: none
called by: none

items:153
**isolated** · `in 0` · `out 0`
calls: none
called by: none

diagram:169
**isolated** · `in 0` · `out 0`
calls: none
called by: none

body:177
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 743 steps

### Syntax kinds

identifier 378

import_specifier 96

call_expression 75

arguments 75

member_expression 64

property_identifier 64

binary_expression 50

string 28

### Once only

program 1

ternary_expression 1

readonly_type 1

unary_expression 1

null 1

undefined 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.d85d28dbe2daf974e5e3fcb1221e8ce96a3c3d7cf86f90ac70617f473e7a9283.generated.txt)

[root](#folder-content) [core](#folder-content-core) [renderers](#folder-content-core-renderers)

## wiki.renderer.ts

- Subject: wiki
- Concern: renderer
- Layer: product

### Stats

Files 1

Lines of code 171

Blank lines 12

Bytes 6513

Definitions 31

Exported 13

Callable 11

Call edges 10

isolated flow 23

leaf flow 4

entry flow 3

relay flow 1

Findings no anomalies

pageLink:112
**relay** · `in 2` · `out 2`
calls: [link](30-Anatomy.Bane's-Lab-Content#file-content-core-renderers-markdown-renderer-ts), [link](30-Anatomy.Bane's-Lab-Content#file-content-core-renderers-markdown-renderer-ts)
called by: [readingList](30-Anatomy.Bane's-Lab-Content#file-content-core-renderers-wiki-renderer-ts), [readingList](30-Anatomy.Bane's-Lab-Content#file-content-core-renderers-wiki-renderer-ts)

pageStemOf:54
**leaf** · `in 1` · `out 0`
calls: none
called by: [pagesOf](30-Anatomy.Bane's-Lab-Content#file-content-core-renderers-wiki-renderer-ts)

isSiteOnly:67
**leaf** · `in 1` · `out 0`
calls: none
called by: [pagesOf](30-Anatomy.Bane's-Lab-Content#file-content-core-renderers-wiki-renderer-ts)

sidebarOf:131
**leaf** · `in 1` · `out 0`
calls: none
called by: [renderWiki](30-Anatomy.Bane's-Lab-Content#file-content-core-renderers-wiki-renderer-ts)

homeOf:155
**leaf** · `in 1` · `out 0`
calls: none
called by: [renderWiki](30-Anatomy.Bane's-Lab-Content#file-content-core-renderers-wiki-renderer-ts)

renderWiki:164
**entry** · `in 0` · `out 4`
calls: [relinked](30-Anatomy.Bane's-Lab-Content#file-content-core-normalizers-link-normalizer-ts), [attributionLine](30-Anatomy.Bane's-Lab-Content#file-content-core-renderers-markdown-renderer-ts), [homeOf](30-Anatomy.Bane's-Lab-Content#file-content-core-renderers-wiki-renderer-ts), [sidebarOf](30-Anatomy.Bane's-Lab-Content#file-content-core-renderers-wiki-renderer-ts)
called by: none

pagesOf:71
**entry** · `in 0` · `out 2`
calls: [isSiteOnly](30-Anatomy.Bane's-Lab-Content#file-content-core-renderers-wiki-renderer-ts), [pageStemOf](30-Anatomy.Bane's-Lab-Content#file-content-core-renderers-wiki-renderer-ts)
called by: none

readingList:116
**entry** · `in 0` · `out 2`
calls: [pageLink](30-Anatomy.Bane's-Lab-Content#file-content-core-renderers-wiki-renderer-ts), [pageLink](30-Anatomy.Bane's-Lab-Content#file-content-core-renderers-wiki-renderer-ts)
called by: none

HOME_STEM:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RULE:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GROUP_MARK:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

wordsOf:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

number:59
**isolated** · `in 0` · `out 0`
calls: none
called by: none

words:60
**isolated** · `in 0` · `out 0`
calls: none
called by: none

grouped:72
**isolated** · `in 0` · `out 0`
calls: none
called by: none

index:73
**isolated** · `in 0` · `out 0`
calls: none
called by: none

wikiResolver:99
**isolated** · `in 0` · `out 0`
calls: none
called by: none

found:101
**isolated** · `in 0` · `out 0`
calls: none
called by: none

groups:117
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lines:132
**isolated** · `in 0` · `out 0`
calls: none
called by: none

neighbors:148
**isolated** · `in 0` · `out 0`
calls: none
called by: none

previous:149
**isolated** · `in 0` · `out 0`
calls: none
called by: none

next:150
**isolated** · `in 0` · `out 0`
calls: none
called by: none

links:151
**isolated** · `in 0` · `out 0`
calls: none
called by: none

reading:156
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pages:165
**isolated** · `in 0` · `out 0`
calls: none
called by: none

front:166
**isolated** · `in 0` · `out 0`
calls: none
called by: none

home:167
**isolated** · `in 0` · `out 0`
calls: none
called by: none

resolve:168
**isolated** · `in 0` · `out 0`
calls: none
called by: none

hosted:169
**isolated** · `in 0` · `out 0`
calls: none
called by: none

chapters:170
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 668 steps

### Syntax kinds

identifier 298

property_identifier 100

member_expression 79

arguments 60

call_expression 59

binary_expression 46

import_specifier 38

required_parameter 36

### Once only

program 1

false 1

augmented_assignment_expression 1

true 1

optional_parameter 1

new_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.c6126deea40378d78c5925acf87bad80a5274f7297d3383815ee27b90e5de031.generated.txt)

[root](#folder-content) [core](#folder-content-core)

## reporters

A **concern** on the **operations** layer holding **1** file, **24** lines of code, **5** definitions and **3** call edges.

### Stats

Files 1

Lines of code 24

Blank lines 4

Bytes 998

Definitions 5

Exported 3

Callable 3

Call edges 3

isolated flow 2

leaf flow 2

relay flow 1

Findings no anomalies

the folder's walk 92 steps

### Files

[derivation.reporter.ts](#file-content-core-reporters-derivation-reporter-ts)

- Subject: derivation
- Concern: reporter
- Layer: operations
- 24 lines of code
- 5 definitions
- 3 call edges

[root](#folder-content) [core](#folder-content-core) [reporters](#folder-content-core-reporters)

## derivation.reporter.ts

- Subject: derivation
- Concern: reporter
- Layer: operations

### Stats

Files 1

Lines of code 24

Blank lines 4

Bytes 998

Definitions 5

Exported 3

Callable 3

Call edges 3

isolated flow 2

leaf flow 2

relay flow 1

Findings no anomalies

say:9
**leaf** · `in 7` · `out 0`
calls: none
called by: [conclude](30-Anatomy.Bane's-Lab-Content#file-content-core-reporters-derivation-reporter-ts), [conclude](30-Anatomy.Bane's-Lab-Content#file-content-core-reporters-derivation-reporter-ts), [conclude](30-Anatomy.Bane's-Lab-Content#file-content-core-reporters-derivation-reporter-ts), [derive](30-Anatomy.Bane's-Lab-Content#file-content-runtime-entrypoints-leak-entrypoint-ts), [validate](30-Anatomy.Bane's-Lab-Content#file-content-runtime-entrypoints-leak-entrypoint-ts), [derive](30-Anatomy.Bane's-Lab-Content#file-content-runtime-entrypoints-link-entrypoint-ts), [validate](30-Anatomy.Bane's-Lab-Content#file-content-runtime-entrypoints-link-entrypoint-ts)

refuse:13
**leaf** · `in 5` · `out 0`
calls: none
called by: [derive](30-Anatomy.Bane's-Lab-Content#file-content-runtime-entrypoints-leak-entrypoint-ts), [derive](30-Anatomy.Bane's-Lab-Content#file-content-runtime-entrypoints-leak-entrypoint-ts), [validate](30-Anatomy.Bane's-Lab-Content#file-content-runtime-entrypoints-leak-entrypoint-ts), [builtSections](30-Anatomy.Bane's-Lab-Content#file-content-runtime-entrypoints-link-entrypoint-ts), [validate](30-Anatomy.Bane's-Lab-Content#file-content-runtime-entrypoints-link-entrypoint-ts)

conclude:18
**relay** · `in 2` · `out 3`
calls: [say](30-Anatomy.Bane's-Lab-Content#file-content-core-reporters-derivation-reporter-ts), [say](30-Anatomy.Bane's-Lab-Content#file-content-core-reporters-derivation-reporter-ts), [say](30-Anatomy.Bane's-Lab-Content#file-content-core-reporters-derivation-reporter-ts)
called by: [validate](30-Anatomy.Bane's-Lab-Content#file-content-runtime-entrypoints-leak-entrypoint-ts), [validate](30-Anatomy.Bane's-Lab-Content#file-content-runtime-entrypoints-link-entrypoint-ts)

EXIT_CLEAN:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EXIT_FAILED:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 92 steps

### Syntax kinds

identifier 45

member_expression 11

property_identifier 11

type_annotation 10

predefined_type 9

call_expression 9

arguments 9

expression_statement 8

### Once only

program 1

function_type 1

readonly_type 1

array_type 1

type_identifier 1

if_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.29a0bdbaf83f7612454f06b64d0294f8a15de6109e4c9ea0541621980bda7d3e.generated.txt)

[root](#folder-content) [core](#folder-content-core)

## selectors

A **concern** on the **application** layer holding **1** file, **19** lines of code, **8** definitions and **2** call edges.

### Stats

Files 1

Lines of code 19

Blank lines 5

Bytes 1024

Definitions 8

Exported 8

Callable 5

Call edges 2

isolated flow 3

leaf flow 3

entry flow 1

relay flow 1

Findings no anomalies

the folder's walk 100 steps

### Files

[payload.selector.ts](#file-content-core-selectors-payload-selector-ts)

- Subject: payload
- Concern: selector
- Layer: application
- 19 lines of code
- 8 definitions
- 2 call edges

[root](#folder-content) [core](#folder-content-core) [selectors](#folder-content-core-selectors)

## payload.selector.ts

- Subject: payload
- Concern: selector
- Layer: application

### Stats

Files 1

Lines of code 19

Blank lines 5

Bytes 1024

Definitions 8

Exported 8

Callable 5

Call edges 2

isolated flow 3

leaf flow 3

entry flow 1

relay flow 1

Findings no anomalies

isRecord:3
**leaf** · `in 18` · `out 0`
calls: none
called by: [splitSections](30-Anatomy.Bane's-Lab-Content#file-content-core-converters-section-converter-ts), [stringsOf](30-Anatomy.Bane's-Lab-Content#file-content-core-converters-section-converter-ts), [isGraph](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-coverage-loader-ts), [isGraph](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-coverage-loader-ts), [loadModule](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-coverage-loader-ts), [idsOf](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-leak-loader-ts), [isLeakSet](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-leak-loader-ts), [pathTokens](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-leak-loader-ts), [readPackage](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-leak-loader-ts), [scriptNames](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-leak-loader-ts), [collectStrings](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-payload-loader-ts), [idsOf](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-payload-loader-ts), [readPageContent](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-payload-loader-ts), [readPagePayload](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-payload-loader-ts), [tabsOf](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-payload-loader-ts), [metaOf](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-readme-loader-ts), [readStructuredPage](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-readme-loader-ts), [contentOf](30-Anatomy.Bane's-Lab-Content#file-content-core-selectors-payload-selector-ts)

textAt:7
**leaf** · `in 11` · `out 0`
calls: none
called by: [diagramOf](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-readme-loader-ts), [metaOf](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-readme-loader-ts), [readStructuredPage](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-readme-loader-ts), [readStructuredPage](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-readme-loader-ts), [sectionOf](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-readme-loader-ts), [sectionOf](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-readme-loader-ts), [sectionOf](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-readme-loader-ts), [subsectionOf](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-readme-loader-ts), [subsectionOf](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-readme-loader-ts), [tabOf](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-readme-loader-ts), [tabOf](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-readme-loader-ts)

listAt:12
**leaf** · `in 7` · `out 0`
calls: none
called by: [blocksOf](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-panel-loader-ts), [blocksOf](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-panel-loader-ts), [blocksOf](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-panel-loader-ts), [readPanelSections](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-panel-loader-ts), [tabOf](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-readme-loader-ts), [tabsOf](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-readme-loader-ts), [tabsIn](30-Anatomy.Bane's-Lab-Content#file-content-core-selectors-payload-selector-ts)

tabsIn:22
**relay** · `in 1` · `out 1`
calls: [listAt](30-Anatomy.Bane's-Lab-Content#file-content-core-selectors-payload-selector-ts)
called by: [readPanelSections](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-panel-loader-ts)

contentOf:17
**entry** · `in 0` · `out 1`
calls: [isRecord](30-Anatomy.Bane's-Lab-Content#file-content-core-selectors-payload-selector-ts)
called by: none

value:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

held:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

content:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 100 steps

### Syntax kinds

identifier 47

predefined_type 17

type_annotation 11

lexical_declaration 8

variable_declarator 8

required_parameter 7

call_expression 6

arguments 6

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

type_predicate_annotation 1

type_predicate 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.dc77ce1edc0c391dc02162c9bdd2816dcf974ce5851d57d3c87fa9fa812470d4.generated.txt)

[root](#folder-content) [core](#folder-content-core)

## validators

A **concern** on the **processing** layer holding **8** files, **496** lines of code, **99** definitions and **36** call edges.

### Stats

Files 8

Lines of code 496

Blank lines 46

Bytes 20719

Definitions 99

Exported 54

Callable 45

Call edges 36

isolated flow 68

entry flow 11

leaf flow 11

relay flow 9

Findings no anomalies

the folder's walk 2225 steps

### Files

[chapter.validator.ts](#file-content-core-validators-chapter-validator-ts)

- Subject: chapter
- Concern: validator
- Layer: processing
- 13 lines of code
- 4 definitions
- 1 call edges

[coordination.validator.ts](#file-content-core-validators-coordination-validator-ts)

- Subject: coordination
- Concern: validator
- Layer: processing
- 39 lines of code
- 9 definitions
- 1 call edges

[coverage.validator.ts](#file-content-core-validators-coverage-validator-ts)

- Subject: coverage
- Concern: validator
- Layer: processing
- 159 lines of code
- 29 definitions
- 19 call edges

[evidence.validator.ts](#file-content-core-validators-evidence-validator-ts)

- Subject: evidence
- Concern: validator
- Layer: processing
- 94 lines of code
- 16 definitions
- 8 call edges

[leak.validator.ts](#file-content-core-validators-leak-validator-ts)

- Subject: leak
- Concern: validator
- Layer: processing
- 53 lines of code
- 12 definitions
- 1 call edges

[link.validator.ts](#file-content-core-validators-link-validator-ts)

- Subject: link
- Concern: validator
- Layer: processing
- 30 lines of code
- 9 definitions
- 0 call edges

[panel.validator.ts](#file-content-core-validators-panel-validator-ts)

- Subject: panel
- Concern: validator
- Layer: processing
- 81 lines of code
- 14 definitions
- 5 call edges

[writing.validator.ts](#file-content-core-validators-writing-validator-ts)

- Subject: writing
- Concern: validator
- Layer: processing
- 27 lines of code
- 6 definitions
- 1 call edges

[root](#folder-content) [core](#folder-content-core) [validators](#folder-content-core-validators)

## chapter.validator.ts

- Subject: chapter
- Concern: validator
- Layer: processing

### Stats

Files 1

Lines of code 13

Blank lines 2

Bytes 615

Definitions 4

Exported 3

Callable 2

Call edges 1

isolated flow 2

entry flow 1

leaf flow 1

Findings no anomalies

differs:3
**leaf** · `in 1` · `out 0`
calls: none
called by: [unstableChapters](30-Anatomy.Bane's-Lab-Content#file-content-core-validators-chapter-validator-ts)

unstableChapters:7
**entry** · `in 0` · `out 1`
calls: [differs](30-Anatomy.Bane's-Lab-Content#file-content-core-validators-chapter-validator-ts)
called by: none

first:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

second:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 77 steps

### Syntax kinds

identifier 34

required_parameter 8

type_annotation 7

member_expression 7

property_identifier 7

type_identifier 5

call_expression 5

arguments 5

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

string 1

string_fragment 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.1313bd74290cc296131b327778fb2697241196471ac455d61135a3b3d79f272a.generated.txt)

[root](#folder-content) [core](#folder-content-core) [validators](#folder-content-core-validators)

## coordination.validator.ts

- Subject: coordination
- Concern: validator
- Layer: processing

### Stats

Files 1

Lines of code 39

Blank lines 6

Bytes 1418

Definitions 9

Exported 5

Callable 6

Call edges 1

isolated flow 7

entry flow 1

leaf flow 1

Findings no anomalies

isSeatLetter:18
**leaf** · `in 1` · `out 0`
calls: none
called by: [boundSeats](30-Anatomy.Bane's-Lab-Content#file-content-core-validators-coordination-validator-ts)

boundSeats:23
**entry** · `in 0` · `out 1`
calls: [isSeatLetter](30-Anatomy.Bane's-Lab-Content#file-content-core-validators-coordination-validator-ts)
called by: none

hostTermsIn:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rowLetter:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[, cell]: 14

**isolated** · `in 0` · `out 0`
calls: none
called by: none

first:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

filedEntries:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

at:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

schedulesRows:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 156 steps

### Syntax kinds

identifier 60

call_expression 21

member_expression 21

property_identifier 21

arguments 21

type_annotation 13

predefined_type 13

required_parameter 12

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

readonly_type 1

array_pattern 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.170edc2a8adee7914bb80c76290d63e501a506ee855a793f4700457bd1ce4191.generated.txt)

[root](#folder-content) [core](#folder-content-core) [validators](#folder-content-core-validators)

## coverage.validator.ts

- Subject: coverage
- Concern: validator
- Layer: processing

### Stats

Files 1

Lines of code 159

Blank lines 14

Bytes 6703

Definitions 29

Exported 12

Callable 15

Call edges 19

isolated flow 18

relay flow 5

entry flow 3

leaf flow 3

Findings no anomalies

finding:29
**leaf** · `in 8` · `out 0`
calls: none
called by: [conceptsTaughtAcross](30-Anatomy.Bane's-Lab-Content#file-content-core-validators-coverage-validator-ts), [cycleFindings](30-Anatomy.Bane's-Lab-Content#file-content-core-validators-coverage-validator-ts), [requirementFindings](30-Anatomy.Bane's-Lab-Content#file-content-core-validators-coverage-validator-ts), [requirementFindings](30-Anatomy.Bane's-Lab-Content#file-content-core-validators-coverage-validator-ts), [shapeFindings](30-Anatomy.Bane's-Lab-Content#file-content-core-validators-coverage-validator-ts), [shapeFindings](30-Anatomy.Bane's-Lab-Content#file-content-core-validators-coverage-validator-ts), [shapeFindings](30-Anatomy.Bane's-Lab-Content#file-content-core-validators-coverage-validator-ts), [validateUnion](30-Anatomy.Bane's-Lab-Content#file-content-core-validators-coverage-validator-ts)

cyclesIn:93
**relay** · `in 2` · `out 1`
calls: [visit](30-Anatomy.Bane's-Lab-Content#file-content-core-validators-coverage-validator-ts)
called by: [cycleFindings](30-Anatomy.Bane's-Lab-Content#file-content-core-validators-coverage-validator-ts), [validateUnion](30-Anatomy.Bane's-Lab-Content#file-content-core-validators-coverage-validator-ts)

shapeFindings:33
**relay** · `in 1` · `out 3`
calls: [finding](30-Anatomy.Bane's-Lab-Content#file-content-core-validators-coverage-validator-ts), [finding](30-Anatomy.Bane's-Lab-Content#file-content-core-validators-coverage-validator-ts), [finding](30-Anatomy.Bane's-Lab-Content#file-content-core-validators-coverage-validator-ts)
called by: [validateGraph](30-Anatomy.Bane's-Lab-Content#file-content-core-validators-coverage-validator-ts)

requirementFindings:73
**relay** · `in 1` · `out 3`
calls: [finding](30-Anatomy.Bane's-Lab-Content#file-content-core-validators-coverage-validator-ts), [finding](30-Anatomy.Bane's-Lab-Content#file-content-core-validators-coverage-validator-ts), [localRequirements](30-Anatomy.Bane's-Lab-Content#file-content-core-validators-coverage-validator-ts)
called by: [validateGraph](30-Anatomy.Bane's-Lab-Content#file-content-core-validators-coverage-validator-ts)

teachersOf:20
**relay** · `in 1` · `out 2`
calls: [conceptTeachers](30-Anatomy.Bane's-Lab-Content#file-content-core-converters-section-converter-ts), [nodePartsOf](30-Anatomy.Bane's-Lab-Content#file-content-core-converters-section-converter-ts)
called by: [conceptsTaughtAcross](30-Anatomy.Bane's-Lab-Content#file-content-core-validators-coverage-validator-ts)

cycleFindings:118
**relay** · `in 1` · `out 2`
calls: [cyclesIn](30-Anatomy.Bane's-Lab-Content#file-content-core-validators-coverage-validator-ts), [finding](30-Anatomy.Bane's-Lab-Content#file-content-core-validators-coverage-validator-ts)
called by: [validateGraph](30-Anatomy.Bane's-Lab-Content#file-content-core-validators-coverage-validator-ts)

localRequirements:65
**leaf** · `in 1` · `out 0`
calls: none
called by: [requirementFindings](30-Anatomy.Bane's-Lab-Content#file-content-core-validators-coverage-validator-ts)

visit:97
**leaf** · `in 1` · `out 0`
calls: none
called by: [cyclesIn](30-Anatomy.Bane's-Lab-Content#file-content-core-validators-coverage-validator-ts)

validateUnion:134
**entry** · `in 0` · `out 3`
calls: [nodeOf](30-Anatomy.Bane's-Lab-Content#file-content-core-converters-section-converter-ts), [cyclesIn](30-Anatomy.Bane's-Lab-Content#file-content-core-validators-coverage-validator-ts), [finding](30-Anatomy.Bane's-Lab-Content#file-content-core-validators-coverage-validator-ts)
called by: none

validateGraph:151
**entry** · `in 0` · `out 3`
calls: [cycleFindings](30-Anatomy.Bane's-Lab-Content#file-content-core-validators-coverage-validator-ts), [requirementFindings](30-Anatomy.Bane's-Lab-Content#file-content-core-validators-coverage-validator-ts), [shapeFindings](30-Anatomy.Bane's-Lab-Content#file-content-core-validators-coverage-validator-ts)
called by: none

conceptsTaughtAcross:160
**entry** · `in 0` · `out 2`
calls: [finding](30-Anatomy.Bane's-Lab-Content#file-content-core-validators-coverage-validator-ts), [teachersOf](30-Anatomy.Bane's-Lab-Content#file-content-core-validators-coverage-validator-ts)
called by: none

orderedSections:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

declared:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

built:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

requirementMessage:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

order:81
**isolated** · `in 0` · `out 0`
calls: none
called by: none

message:84
**isolated** · `in 0` · `out 0`
calls: none
called by: none

visiting:94
**isolated** · `in 0` · `out 0`
calls: none
called by: none

done:95
**isolated** · `in 0` · `out 0`
calls: none
called by: none

cycles:96
**isolated** · `in 0` · `out 0`
calls: none
called by: none

taughtAcross:130
**isolated** · `in 0` · `out 0`
calls: none
called by: none

teachers:135
**isolated** · `in 0` · `out 0`
calls: none
called by: none

edges:136
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ page, section }:146
**isolated** · `in 0` · `out 0`
calls: none
called by: none

untaughtOf:155
**isolated** · `in 0` · `out 0`
calls: none
called by: none

traced:156
**isolated** · `in 0` · `out 0`
calls: none
called by: none

seen:161
**isolated** · `in 0` · `out 0`
calls: none
called by: none

findings:162
**isolated** · `in 0` · `out 0`
calls: none
called by: none

other:165
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 720 steps

### Syntax kinds

identifier 314

member_expression 88

property_identifier 88

arguments 88

call_expression 79

type_annotation 46

required_parameter 41

statement_block 38

### Once only

program 1

object 1

true 1

ternary_expression 1

object_pattern 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.9b0df0cbefb1419e4caee5bcc516bc9248b9ed28b034b14fc7e67d4a3912c7e7.generated.txt)

[root](#folder-content) [core](#folder-content-core) [validators](#folder-content-core-validators)

## evidence.validator.ts

- Subject: evidence
- Concern: validator
- Layer: processing

### Stats

Files 1

Lines of code 94

Blank lines 7

Bytes 4115

Definitions 16

Exported 10

Callable 7

Call edges 8

isolated flow 10

entry flow 4

leaf flow 1

relay flow 1

Findings no anomalies

labelOf:69
**relay** · `in 3` · `out 1`
calls: [writtenOf](30-Anatomy.Bane's-Lab-Content#file-content-core-validators-evidence-validator-ts)
called by: [citeFinding](30-Anatomy.Bane's-Lab-Content#file-content-core-validators-evidence-validator-ts), [citeFinding](30-Anatomy.Bane's-Lab-Content#file-content-core-validators-evidence-validator-ts), [citeFindings](30-Anatomy.Bane's-Lab-Content#file-content-core-validators-evidence-validator-ts)

writtenOf:62
**leaf** · `in 2` · `out 0`
calls: none
called by: [citeFinding](30-Anatomy.Bane's-Lab-Content#file-content-core-validators-evidence-validator-ts), [labelOf](30-Anatomy.Bane's-Lab-Content#file-content-core-validators-evidence-validator-ts)

citeFinding:73
**entry** · `in 0` · `out 4`
calls: [citeUnresolved](30-Anatomy.Bane's-Lab-Content#file-content-configuration-strings-coverage-strings-ts), [labelOf](30-Anatomy.Bane's-Lab-Content#file-content-core-validators-evidence-validator-ts), [labelOf](30-Anatomy.Bane's-Lab-Content#file-content-core-validators-evidence-validator-ts), [writtenOf](30-Anatomy.Bane's-Lab-Content#file-content-core-validators-evidence-validator-ts)
called by: none

finding:19
**entry** · `in 0` · `out 1`
calls: [nodePartsOf](30-Anatomy.Bane's-Lab-Content#file-content-core-converters-section-converter-ts)
called by: none

chapterNodes:23
**entry** · `in 0` · `out 1`
calls: [nodeOf](30-Anatomy.Bane's-Lab-Content#file-content-core-converters-section-converter-ts)
called by: none

citeFindings:83
**entry** · `in 0` · `out 1`
calls: [labelOf](30-Anatomy.Bane's-Lab-Content#file-content-core-validators-evidence-validator-ts)
called by: none

groundingOf:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

teaching:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

declared:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

grounded:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

absent:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

unassessed:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

findings:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tree:77
**isolated** · `in 0` · `out 0`
calls: none
called by: none

message:89
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ subject }:93
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 420 steps

### Syntax kinds

identifier 172

property_identifier 58

member_expression 52

arguments 46

call_expression 43

required_parameter 28

formal_parameters 23

import_specifier 22

### Once only

program 1

generic_type 1

type_arguments 1

template_string 1

function_type 1

object_pattern 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.72502ffa9bba7e9c3472df3d26245d645882c3588e017af45a73dc30c2341982.generated.txt)

[root](#folder-content) [core](#folder-content-core) [validators](#folder-content-core-validators)

## leak.validator.ts

- Subject: leak
- Concern: validator
- Layer: processing

### Stats

Files 1

Lines of code 53

Blank lines 5

Bytes 1907

Definitions 12

Exported 9

Callable 3

Call edges 1

isolated flow 10

leaf flow 1

relay flow 1

Findings no anomalies

validatePayload:40
**relay** · `in 1` · `out 1`
calls: [leaksIn](30-Anatomy.Bane's-Lab-Content#file-content-core-matchers-leak-matcher-ts)
called by: [validate](30-Anatomy.Bane's-Lab-Content#file-content-runtime-entrypoints-leak-entrypoint-ts)

validatePublished:18
**leaf** · `in 1` · `out 0`
calls: none
called by: [validate](30-Anatomy.Bane's-Lab-Content#file-content-runtime-entrypoints-leak-entrypoint-ts)

NEWLINE:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lineAt:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

terms:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

paths:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

at:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REASON_LEADS:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tokens:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

findings:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

seen:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

key:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 201 steps

### Syntax kinds

identifier 83

property_identifier 31

member_expression 23

arguments 15

type_annotation 14

call_expression 13

import_specifier 12

lexical_declaration 12

### Once only

program 1

escape_sequence 1

function_type 1

readonly_type 1

ternary_expression 1

if_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.9e49433a2dfae77b7f2efb62d239b7ee8f951af3cb325cd21f8fb380f7f737ae.generated.txt)

[root](#folder-content) [core](#folder-content-core) [validators](#folder-content-core-validators)

## link.validator.ts

- Subject: link
- Concern: validator
- Layer: processing

### Stats

Files 1

Lines of code 30

Blank lines 2

Bytes 1340

Definitions 9

Exported 8

Callable 2

Call edges 0

isolated flow 9

Findings no anomalies

pageLinks:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

linkChanges:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

bySection:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pageOf:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

byPage:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lost:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

moved:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

held:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

onPage:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 158 steps

### Syntax kinds

identifier 65

member_expression 19

property_identifier 19

arguments 18

call_expression 13

lexical_declaration 11

variable_declarator 11

type_identifier 9

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

string 1

string_fragment 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.673798623c9fd131e469b3402049f4deb250eb263f2330f103f7666f7056117d.generated.txt)

[root](#folder-content) [core](#folder-content-core) [validators](#folder-content-core-validators)

## panel.validator.ts

- Subject: panel
- Concern: validator
- Layer: processing

### Stats

Files 1

Lines of code 81

Blank lines 7

Bytes 3201

Definitions 14

Exported 2

Callable 7

Call edges 5

isolated flow 8

leaf flow 3

relay flow 2

entry flow 1

Findings no anomalies

tagFindings:24
**relay** · `in 1` · `out 1`
calls: [wordCount](30-Anatomy.Bane's-Lab-Content#file-content-core-validators-panel-validator-ts)
called by: [validatePanels](30-Anatomy.Bane's-Lab-Content#file-content-core-validators-panel-validator-ts)

unknownCites:71
**relay** · `in 1` · `out 1`
calls: [citesIn](30-Anatomy.Bane's-Lab-Content#file-content-core-validators-panel-validator-ts)
called by: [validatePanels](30-Anatomy.Bane's-Lab-Content#file-content-core-validators-panel-validator-ts)

wordCount:20
**leaf** · `in 1` · `out 0`
calls: none
called by: [tagFindings](30-Anatomy.Bane's-Lab-Content#file-content-core-validators-panel-validator-ts)

duplicateTags:41
**leaf** · `in 1` · `out 0`
calls: none
called by: [validatePanels](30-Anatomy.Bane's-Lab-Content#file-content-core-validators-panel-validator-ts)

citesIn:55
**leaf** · `in 1` · `out 0`
calls: none
called by: [unknownCites](30-Anatomy.Bane's-Lab-Content#file-content-core-validators-panel-validator-ts)

validatePanels:76
**entry** · `in 0` · `out 3`
calls: [duplicateTags](30-Anatomy.Bane's-Lab-Content#file-content-core-validators-panel-validator-ts), [tagFindings](30-Anatomy.Bane's-Lab-Content#file-content-core-validators-panel-validator-ts), [unknownCites](30-Anatomy.Bane's-Lab-Content#file-content-core-validators-panel-validator-ts)
called by: none

messages:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

seen:42
**isolated** · `in 0` · `out 0`
calls: none
called by: none

twice:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

cites:56
**isolated** · `in 0` · `out 0`
calls: none
called by: none

open:57
**isolated** · `in 0` · `out 0`
calls: none
called by: none

close:59
**isolated** · `in 0` · `out 0`
calls: none
called by: none

tags:72
**isolated** · `in 0` · `out 0`
calls: none
called by: none

panelCount:86
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 344 steps

### Syntax kinds

identifier 142

property_identifier 60

member_expression 55

arguments 33

call_expression 30

binary_expression 22

required_parameter 19

type_annotation 19

### Once only

program 1

type_arguments 1

for_in_statement 1

while_statement 1

break_statement 1

assignment_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.1e1ab5a646d3f6e2768cbf8aa61806d0ba7b2788cbc8f85c4a540a9ca4eccb1b.generated.txt)

[root](#folder-content) [core](#folder-content-core) [validators](#folder-content-core-validators)

## writing.validator.ts

- Subject: writing
- Concern: validator
- Layer: processing

### Stats

Files 1

Lines of code 27

Blank lines 3

Bytes 1420

Definitions 6

Exported 5

Callable 3

Call edges 1

isolated flow 4

entry flow 1

leaf flow 1

Findings no anomalies

signoffKey:6
**leaf** · `in 1` · `out 0`
calls: none
called by: [unsignedSections](30-Anatomy.Bane's-Lab-Content#file-content-core-validators-writing-validator-ts)

unsignedSections:10
**entry** · `in 0` · `out 1`
calls: [signoffKey](30-Anatomy.Bane's-Lab-Content#file-content-core-validators-writing-validator-ts)
called by: none

signed:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

everSigned:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

unreadCount:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

inScope:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 149 steps

### Syntax kinds

identifier 60

property_identifier 23

member_expression 21

arguments 16

required_parameter 13

call_expression 12

type_annotation 10

formal_parameters 9

### Once only

program 1

parenthesized_expression 1

object 1

template_string 1

ternary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.fa94fe5a9e573c005604e352041138128a6e364f8dec76d6c83e7ac61b36d3fa.generated.txt)

[root](#folder-content)

## runtime

A **container** holding **10** files, **482** lines of code, **80** definitions and **24** call edges.

### Stats

Files 10

Lines of code 482

Blank lines 60

Bytes 22513

Definitions 80

Exported 0

Callable 9

Call edges 24

isolated flow 72

entry flow 7

leaf flow 1

Findings no anomalies

the folder's walk 1914 steps

### Folders

[entrypoints](#folder-content-runtime-entrypoints)

A **concern** on the **runtime** layer holding **10** files, **482** lines of code, **80** definitions and **24** call edges.

[root](#folder-content) [runtime](#folder-content-runtime)

## entrypoints

A **concern** on the **runtime** layer holding **10** files, **482** lines of code, **80** definitions and **24** call edges.

### Stats

Files 10

Lines of code 482

Blank lines 60

Bytes 22513

Definitions 80

Exported 0

Callable 9

Call edges 24

isolated flow 72

entry flow 7

leaf flow 1

Findings no anomalies

### Files

[chapter.entrypoint.ts](#file-content-runtime-entrypoints-chapter-entrypoint-ts)

- Subject: chapter
- Concern: entrypoint
- Layer: runtime
- 39 lines of code
- 4 definitions
- 0 call edges

[coordination.entrypoint.ts](#file-content-runtime-entrypoints-coordination-entrypoint-ts)

- Subject: coordination
- Concern: entrypoint
- Layer: runtime
- 59 lines of code
- 6 definitions
- 1 call edges

[coverage.entrypoint.ts](#file-content-runtime-entrypoints-coverage-entrypoint-ts)

- Subject: coverage
- Concern: entrypoint
- Layer: runtime
- 106 lines of code
- 16 definitions
- 1 call edges

[inventory.entrypoint.ts](#file-content-runtime-entrypoints-inventory-entrypoint-ts)

- Subject: inventory
- Concern: entrypoint
- Layer: runtime
- 23 lines of code
- 7 definitions
- 0 call edges

[leak.entrypoint.ts](#file-content-runtime-entrypoints-leak-entrypoint-ts)

- Subject: leak
- Concern: entrypoint
- Layer: runtime
- 76 lines of code
- 13 definitions
- 14 call edges

[link.entrypoint.ts](#file-content-runtime-entrypoints-link-entrypoint-ts)

- Subject: link
- Concern: entrypoint
- Layer: runtime
- 56 lines of code
- 11 definitions
- 8 call edges

[seed.entrypoint.ts](#file-content-runtime-entrypoints-seed-entrypoint-ts)

- Subject: seed
- Concern: entrypoint
- Layer: runtime
- 40 lines of code
- 7 definitions
- 0 call edges

[template.entrypoint.ts](#file-content-runtime-entrypoints-template-entrypoint-ts)

- Subject: template
- Concern: entrypoint
- Layer: runtime
- 43 lines of code
- 8 definitions
- 0 call edges

[tone.entrypoint.ts](#file-content-runtime-entrypoints-tone-entrypoint-ts)

- Subject: tone
- Concern: entrypoint
- Layer: runtime
- 20 lines of code
- 4 definitions
- 0 call edges

[writing.entrypoint.ts](#file-content-runtime-entrypoints-writing-entrypoint-ts)

- Subject: writing
- Concern: entrypoint
- Layer: runtime
- 20 lines of code
- 4 definitions
- 0 call edges

[root](#folder-content) [runtime](#folder-content-runtime) [entrypoints](#folder-content-runtime-entrypoints)

## chapter.entrypoint.ts

- Subject: chapter
- Concern: entrypoint
- Layer: runtime

### Stats

Files 1

Lines of code 39

Blank lines 3

Bytes 1480

Definitions 4

Exported 0

Callable 0

Call edges 0

isolated flow 4

Findings no anomalies

argv:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

requested:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

shape:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

result:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 120 steps

### Syntax kinds

identifier 62

import_specifier 17

property_identifier 17

call_expression 12

arguments 12

string 9

pair 9

template_substitution 9

### Once only

program 1

array 1

await_expression 1

unary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.b8364b6a2f1650e37abb8c6131becbad29c0a92fdb9d617d64f8b5c20e609435.generated.txt)

[root](#folder-content) [runtime](#folder-content-runtime) [entrypoints](#folder-content-runtime-entrypoints)

## coordination.entrypoint.ts

- Subject: coordination
- Concern: entrypoint
- Layer: runtime

### Stats

Files 1

Lines of code 59

Blank lines 14

Bytes 2642

Definitions 6

Exported 0

Callable 2

Call edges 1

isolated flow 4

entry flow 1

leaf flow 1

Findings no anomalies

readAt:37
**leaf** · `in 1` · `out 0`
calls: none
called by: [read](30-Anatomy.Bane's-Lab-Content#file-content-runtime-entrypoints-coordination-entrypoint-ts)

read:41
**entry** · `in 0` · `out 1`
calls: [readAt](30-Anatomy.Bane's-Lab-Content#file-content-runtime-entrypoints-coordination-entrypoint-ts)
called by: none

root:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

agendaConfig:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

findings:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

terms:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 225 steps

### Syntax kinds

identifier 114

import_specifier 31

call_expression 30

arguments 30

string 20

property_identifier 20

string_fragment 19

pair 14

### Once only

program 1

unary_expression 1

ternary_expression 1

array_type 1

type_identifier 1

arrow_function 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.c7163507c68bab819bf9e2ebd23488ea2391271414b3d78b656c8942239f7717.generated.txt)

[root](#folder-content) [runtime](#folder-content-runtime) [entrypoints](#folder-content-runtime-entrypoints)

## coverage.entrypoint.ts

- Subject: coverage
- Concern: entrypoint
- Layer: runtime

### Stats

Files 1

Lines of code 106

Blank lines 9

Bytes 4461

Definitions 16

Exported 0

Callable 1

Call edges 1

isolated flow 15

entry flow 1

Findings no anomalies

asFinding:60
**entry** · `in 0` · `out 1`
calls: [nodeOf](30-Anatomy.Bane's-Lab-Content#file-content-core-converters-section-converter-ts)
called by: none

inventory:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

seeds:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

graphs:55
**isolated** · `in 0` · `out 0`
calls: none
called by: none

known:64
**isolated** · `in 0` · `out 0`
calls: none
called by: none

payloadSections:65
**isolated** · `in 0` · `out 0`
calls: none
called by: none

findings:66
**isolated** · `in 0` · `out 0`
calls: none
called by: none

payload:68
**isolated** · `in 0` · `out 0`
calls: none
called by: none

context:75
**isolated** · `in 0` · `out 0`
calls: none
called by: none

graphFindings:76
**isolated** · `in 0` · `out 0`
calls: none
called by: none

reported:81
**isolated** · `in 0` · `out 0`
calls: none
called by: none

key:83
**isolated** · `in 0` · `out 0`
calls: none
called by: none

grounding:90
**isolated** · `in 0` · `out 0`
calls: none
called by: none

panels:96
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sections:98
**isolated** · `in 0` · `out 0`
calls: none
called by: none

untaught:104
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 399 steps

### Syntax kinds

identifier 188

property_identifier 55

arguments 54

call_expression 51

member_expression 45

import_specifier 41

string_fragment 26

string 24

### Once only

program 1

await_expression 1

function_expression 1

return_statement 1

readonly_type 1

continue_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.857029a40e617d01a82ccaf855dbf395ab2340f54741c8e171f2374d06bdabe6.generated.txt)

[root](#folder-content) [runtime](#folder-content-runtime) [entrypoints](#folder-content-runtime-entrypoints)

## inventory.entrypoint.ts

- Subject: inventory
- Concern: entrypoint
- Layer: runtime

### Stats

Files 1

Lines of code 23

Blank lines 3

Bytes 1385

Definitions 7

Exported 0

Callable 0

Call edges 0

isolated flow 7

Findings no anomalies

sources:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

inventorySources:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

records:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

found:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lines:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

inventory:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

target:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 117 steps

### Syntax kinds

identifier 54

import_specifier 15

property_identifier 15

call_expression 12

arguments 12

string_fragment 10

import_statement 9

import_clause 9

### Once only

program 1

array_type 1

arrow_function 1

formal_parameters 1

required_parameter 1

statement_block 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.929a553ef51c39a9dde7982bc6f27785d175ed0b2272c25078aa7ae87b9fed8d.generated.txt)

[root](#folder-content) [runtime](#folder-content-runtime) [entrypoints](#folder-content-runtime-entrypoints)

## leak.entrypoint.ts

- Subject: leak
- Concern: entrypoint
- Layer: runtime

### Stats

Files 1

Lines of code 76

Blank lines 5

Bytes 3344

Definitions 13

Exported 0

Callable 2

Call edges 14

isolated flow 11

entry flow 2

Findings no anomalies

validate:54
**entry** · `in 0` · `out 8`
calls: [leakTarget](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-leak-loader-ts), [publishedPaths](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-leak-output-loader-ts), [readPublished](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-leak-output-loader-ts), [conclude](30-Anatomy.Bane's-Lab-Content#file-content-core-reporters-derivation-reporter-ts), [refuse](30-Anatomy.Bane's-Lab-Content#file-content-core-reporters-derivation-reporter-ts), [say](30-Anatomy.Bane's-Lab-Content#file-content-core-reporters-derivation-reporter-ts), [validatePayload](30-Anatomy.Bane's-Lab-Content#file-content-core-validators-leak-validator-ts), [validatePublished](30-Anatomy.Bane's-Lab-Content#file-content-core-validators-leak-validator-ts)
called by: none

derive:37
**entry** · `in 0` · `out 6`
calls: [inventoryTarget](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-inventory-loader-ts), [seedsTarget](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-seed-loader-ts), [persistJson](30-Anatomy.Bane's-Lab-Content#file-content-core-persistence-report-persistence-ts), [refuse](30-Anatomy.Bane's-Lab-Content#file-content-core-reporters-derivation-reporter-ts), [refuse](30-Anatomy.Bane's-Lab-Content#file-content-core-reporters-derivation-reporter-ts), [say](30-Anatomy.Bane's-Lab-Content#file-content-core-reporters-derivation-reporter-ts)
called by: none

argv:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

inventory:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

seeds:42
**isolated** · `in 0` · `out 0`
calls: none
called by: none

target:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

leaks:55
**isolated** · `in 0` · `out 0`
calls: none
called by: none

graphs:59
**isolated** · `in 0` · `out 0`
calls: none
called by: none

roots:63
**isolated** · `in 0` · `out 0`
calls: none
called by: none

findings:64
**isolated** · `in 0` · `out 0`
calls: none
called by: none

payload:66
**isolated** · `in 0` · `out 0`
calls: none
called by: none

scan:73
**isolated** · `in 0` · `out 0`
calls: none
called by: none

machine:74
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 267 steps

### Syntax kinds

identifier 132

import_specifier 39

call_expression 34

arguments 34

string_fragment 21

property_identifier 21

string 20

import_statement 18

### Once only

program 1

false 1

number 1

array_type 1

continue_statement 1

ternary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.fac19dca23e6180f0ab9c89e6bb9160675e4a2ed3b69d32c3ebe8a40b9576aef.generated.txt)

[root](#folder-content) [runtime](#folder-content-runtime) [entrypoints](#folder-content-runtime-entrypoints)

## link.entrypoint.ts

- Subject: link
- Concern: entrypoint
- Layer: runtime

### Stats

Files 1

Lines of code 56

Blank lines 5

Bytes 2325

Definitions 11

Exported 0

Callable 3

Call edges 8

isolated flow 8

entry flow 3

Findings no anomalies

validate:45
**entry** · `in 0` · `out 4`
calls: [linkTarget](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-link-loader-ts), [conclude](30-Anatomy.Bane's-Lab-Content#file-content-core-reporters-derivation-reporter-ts), [refuse](30-Anatomy.Bane's-Lab-Content#file-content-core-reporters-derivation-reporter-ts), [say](30-Anatomy.Bane's-Lab-Content#file-content-core-reporters-derivation-reporter-ts)
called by: none

derive:37
**entry** · `in 0` · `out 3`
calls: [linkSetOf](30-Anatomy.Bane's-Lab-Content#file-content-core-loaders-link-loader-ts), [persistJson](30-Anatomy.Bane's-Lab-Content#file-content-core-persistence-report-persistence-ts), [say](30-Anatomy.Bane's-Lab-Content#file-content-core-reporters-derivation-reporter-ts)
called by: none

builtSections:28
**entry** · `in 0` · `out 1`
calls: [refuse](30-Anatomy.Bane's-Lab-Content#file-content-core-reporters-derivation-reporter-ts)
called by: none

argv:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ missing, sections }:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[first]: 30

**isolated** · `in 0` · `out 0`
calls: none
called by: none

sections:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

target:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

links:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

baseline:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ lost, moved }:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 205 steps

### Syntax kinds

identifier 97

import_specifier 25

call_expression 23

arguments 23

property_identifier 17

template_substitution 15

string_fragment 13

import_statement 11

### Once only

program 1

array 1

false 1

readonly_type 1

array_type 1

array_pattern 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.1672c22b86e31f9265217b351bff3e3d7f9fdb8c51d31c4693c6ee0f62737c02.generated.txt)

[root](#folder-content) [runtime](#folder-content-runtime) [entrypoints](#folder-content-runtime-entrypoints)

## seed.entrypoint.ts

- Subject: seed
- Concern: entrypoint
- Layer: runtime

### Stats

Files 1

Lines of code 40

Blank lines 4

Bytes 1846

Definitions 7

Exported 0

Callable 0

Call edges 0

isolated flow 7

Findings no anomalies

words:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

faces:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

seeds:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

duplicates:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

report:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

target:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

summary:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 176 steps

### Syntax kinds

identifier 85

call_expression 24

arguments 24

import_specifier 23

property_identifier 20

member_expression 17

string_fragment 13

string 12

### Once only

program 1

object 1

null 1

for_in_statement 1

await_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.71b4f26d0d21deb73449ac2b2df34c722bec9e3230b487dbd8464967d46dc154.generated.txt)

[root](#folder-content) [runtime](#folder-content-runtime) [entrypoints](#folder-content-runtime-entrypoints)

## template.entrypoint.ts

- Subject: template
- Concern: entrypoint
- Layer: runtime

### Stats

Files 1

Lines of code 43

Blank lines 11

Bytes 2337

Definitions 8

Exported 0

Callable 1

Call edges 0

isolated flow 8

Findings no anomalies

hostTemplates:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

coordination:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

filesUnder:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

templates:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

stringsModules:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

files:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

members:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

findings:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 204 steps

### Syntax kinds

identifier 90

call_expression 30

arguments 30

property_identifier 25

import_specifier 24

string 21

string_fragment 21

member_expression 16

### Once only

program 1

function_expression 1

return_statement 1

true 1

if_statement 1

binary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.b90e61f14787efd556af8e123975fa283c8dff55c233a7d800604b5212d8bd91.generated.txt)

[root](#folder-content) [runtime](#folder-content-runtime) [entrypoints](#folder-content-runtime-entrypoints)

## tone.entrypoint.ts

- Subject: tone
- Concern: entrypoint
- Layer: runtime

### Stats

Files 1

Lines of code 20

Blank lines 3

Bytes 1304

Definitions 4

Exported 0

Callable 0

Call edges 0

isolated flow 4

Findings no anomalies

modules:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

baseline:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

json:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

document:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 94 steps

### Syntax kinds

identifier 47

import_specifier 15

string_fragment 12

call_expression 12

arguments 12

import_statement 11

import_clause 11

named_imports 11

### Once only

program 1

array 1

type_annotation 1

type_identifier 1

arrow_function 1

formal_parameters 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.26d74d7f1f4bfae998b22591b16c4f48e645bc66e219c3a33d4b607d19f5e761.generated.txt)

[root](#folder-content) [runtime](#folder-content-runtime) [entrypoints](#folder-content-runtime-entrypoints)

## writing.entrypoint.ts

- Subject: writing
- Concern: entrypoint
- Layer: runtime

### Stats

Files 1

Lines of code 20

Blank lines 3

Bytes 1389

Definitions 4

Exported 0

Callable 0

Call edges 0

isolated flow 4

Findings no anomalies

site:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ missing }:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sections:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

absent:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 107 steps

### Syntax kinds

identifier 52

import_specifier 17

call_expression 14

arguments 14

string 12

string_fragment 12

property_identifier 11

import_statement 10

### Once only

program 1

object_pattern 1

shorthand_property_identifier_pattern 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.21bfb7d60826db97d53e6779dffb1a33cb3e88a2bf1b325a62710b85223dab17.generated.txt)

[root](#folder-content)

## types

A **container** holding **10** files, **285** lines of code, **59** definitions and **0** call edges.

### Stats

Files 10

Lines of code 285

Blank lines 52

Bytes 8413

Definitions 59

Exported 59

Callable 0

Call edges 0

isolated flow 59

Findings no anomalies

the folder's walk 357 steps

### Files

[chapter.types.ts](#file-content-types-chapter-types-ts)

- Subject: chapter
- Concern: types
- Layer: infrastructure
- 54 lines of code
- 13 definitions
- 0 call edges

[coverage.types.ts](#file-content-types-coverage-types-ts)

- Subject: coverage
- Concern: types
- Layer: infrastructure
- 18 lines of code
- 3 definitions
- 0 call edges

[derivation.types.ts](#file-content-types-derivation-types-ts)

- Subject: derivation
- Concern: types
- Layer: infrastructure
- 4 lines of code
- 1 definitions
- 0 call edges

[inventory.types.ts](#file-content-types-inventory-types-ts)

- Subject: inventory
- Concern: types
- Layer: infrastructure
- 25 lines of code
- 5 definitions
- 0 call edges

[leak.types.ts](#file-content-types-leak-types-ts)

- Subject: leak
- Concern: types
- Layer: infrastructure
- 40 lines of code
- 9 definitions
- 0 call edges

[lesson.types.ts](#file-content-types-lesson-types-ts)

- Subject: lesson
- Concern: types
- Layer: infrastructure
- 49 lines of code
- 10 definitions
- 0 call edges

[panel.types.ts](#file-content-types-panel-types-ts)

- Subject: panel
- Concern: types
- Layer: infrastructure
- 9 lines of code
- 2 definitions
- 0 call edges

[readme.types.ts](#file-content-types-readme-types-ts)

- Subject: readme
- Concern: types
- Layer: infrastructure
- 42 lines of code
- 8 definitions
- 0 call edges

[tone.types.ts](#file-content-types-tone-types-ts)

- Subject: tone
- Concern: types
- Layer: infrastructure
- 24 lines of code
- 3 definitions
- 0 call edges

[writing.types.ts](#file-content-types-writing-types-ts)

- Subject: writing
- Concern: types
- Layer: infrastructure
- 20 lines of code
- 5 definitions
- 0 call edges

[root](#folder-content) [types](#folder-content-types)

## chapter.types.ts

- Subject: chapter
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 54

Blank lines 13

Bytes 1607

Definitions 13

Exported 13

Callable 0

Call edges 0

isolated flow 13

Findings no anomalies

Chapter:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ChapterSource:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LinkResolver:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SiteOnlyTab:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Attribution:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ChapterShape:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WikiPage:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PageSources:42
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ShapeInput:48
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ShapeRenderer:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SurfaceRendered:55
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SurfaceRefused:62
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SurfaceResult:67
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 79 steps

### Syntax kinds

type_annotation 35

property_signature 31

property_identifier 31

predefined_type 27

type_identifier 23

export_statement 13

interface_declaration 9

interface_body 9

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

true 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.804c448a2d4f2d88af47def7f8d5bc1179e6af3609900a09501d0102cb7315b0.generated.txt)

[root](#folder-content) [types](#folder-content-types)

## coverage.types.ts

- Subject: coverage
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 18

Blank lines 3

Bytes 704

Definitions 3

Exported 3

Callable 0

Call edges 0

isolated flow 3

Findings no anomalies

GroundingReport:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GraphFinding:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GraphContext:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 28 steps

### Syntax kinds

property_signature 10

property_identifier 10

type_annotation 10

predefined_type 10

type_identifier 7

export_statement 5

readonly_type 5

array_type 5

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.2ff1ada9dee7c2862fc0d4cfcf7103b129fe023c078d035e889aa4a0e1a404d0.generated.txt)

[root](#folder-content) [types](#folder-content-types)

## derivation.types.ts

- Subject: derivation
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

Finding:1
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

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.dcb23a4f152b9163c354df1cbe0ae0e20d711e8e26db42e281d05151e7774808.generated.txt)

[root](#folder-content) [types](#folder-content-types)

## inventory.types.ts

- Subject: inventory
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 25

Blank lines 4

Bytes 704

Definitions 5

Exported 5

Callable 0

Call edges 0

isolated flow 5

Findings no anomalies

RuleKind:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

InventoryRecord:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

InventorySource:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Inventory:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SourceText:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 29 steps

### Syntax kinds

property_signature 16

property_identifier 16

type_annotation 16

predefined_type 13

type_identifier 8

export_statement 5

literal_type 5

union_type 4

### Once only

program 1

type_alias_declaration 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.1308f14a5e55037f46980bff1e08ab67d8181afb54c4d746381736a4ffdc29cb.generated.txt)

[root](#folder-content) [types](#folder-content-types)

## leak.types.ts

- Subject: leak
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 40

Blank lines 8

Bytes 1043

Definitions 9

Exported 9

Callable 0

Call edges 0

isolated flow 9

Findings no anomalies

LeakSource:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LeakSet:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LeakReason:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LeakMatch:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PrivateTerm:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PrivateHit:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PublishedFile:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PayloadTab:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PagePayload:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 44 steps

### Syntax kinds

property_signature 23

property_identifier 23

type_annotation 23

predefined_type 20

type_identifier 12

export_statement 9

interface_declaration 8

interface_body 8

### Once only

program 1

type_alias_declaration 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.aa3f92148f6f1b69b80018e8f4f05049f0cd853b9abd47faabea44dad1ba06b9.generated.txt)

[root](#folder-content) [types](#folder-content-types)

## lesson.types.ts

- Subject: lesson
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 49

Blank lines 10

Bytes 1573

Definitions 10

Exported 10

Callable 0

Call edges 0

isolated flow 10

Findings no anomalies

SeedSource:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SeedField:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Faces:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SeedLevel:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LessonSeed:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

IncompleteSeed:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SeedReport:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

InvariantStatement:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SlotWords:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ProfilePrinciple:56
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 63 steps

### Syntax kinds

property_signature 30

property_identifier 30

type_annotation 30

predefined_type 22

type_identifier 17

literal_type 17

string 14

string_fragment 14

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.2da73c9d9472b83ef58ceb84c12a6bbb484db1ff7479106352ca047ee1c5d074.generated.txt)

[root](#folder-content) [types](#folder-content-types)

## panel.types.ts

- Subject: panel
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 9

Blank lines 1

Bytes 228

Definitions 2

Exported 2

Callable 0

Call edges 0

isolated flow 2

Findings no anomalies

PayloadPanel:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PanelSection:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 10 steps

### Syntax kinds

property_signature 5

property_identifier 5

type_annotation 5

predefined_type 4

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

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.2ddd5a31edba50618b44da0f2245f21ca3996113489da30988919df523814a88.generated.txt)

[root](#folder-content) [types](#folder-content-types)

## readme.types.ts

- Subject: readme
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 42

Blank lines 7

Bytes 1163

Definitions 8

Exported 8

Callable 0

Call edges 0

isolated flow 8

Findings no anomalies

ReadmeLesson:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ReadmeSubsection:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ChapterSummary:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ReadmeStep:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ReadmeSection:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ReadmeTab:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ReadmePage:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ReadmeInputs:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 49 steps

### Syntax kinds

property_signature 26

property_identifier 26

type_annotation 26

predefined_type 19

type_identifier 15

export_statement 8

interface_declaration 8

interface_body 8

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.422db9e4563f3ec5d271f3414580fa452b72a67ff684accd12249115dfdbbc6b.generated.txt)

[root](#folder-content) [types](#folder-content-types)

## tone.types.ts

- Subject: tone
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 24

Blank lines 2

Bytes 736

Definitions 3

Exported 3

Callable 0

Call edges 0

isolated flow 3

Findings no anomalies

ToneMetrics:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ToneBaseline:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

StringsModule:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 25 steps

### Syntax kinds

property_signature 18

property_identifier 18

type_annotation 18

predefined_type 17

type_identifier 4

export_statement 3

interface_declaration 3

interface_body 3

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.8c8c2c739c350ccad944e5486d745fb0a9d540ec0f7b0e8fc97657928d3fd9eb.generated.txt)

[root](#folder-content) [types](#folder-content-types)

## writing.types.ts

- Subject: writing
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 20

Blank lines 4

Bytes 569

Definitions 5

Exported 5

Callable 0

Call edges 0

isolated flow 5

Findings no anomalies

PageSection:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ReadingSignoff:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LinkSet:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LinkChanges:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LinkChange:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 26 steps

### Syntax kinds

property_signature 11

property_identifier 11

type_annotation 11

predefined_type 11

type_identifier 10

export_statement 5

interface_declaration 4

interface_body 4

### Once only

program 1

type_alias_declaration 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.de6a010482896429aaa5ea81be4aabd87cde5c4d0c44dc895c013bbcb8db3581.generated.txt)

---

[Bane's Lab Build Scripts](29-Anatomy.Bane's-Lab-Build-Scripts) · [Coordination Surface](31-Anatomy.Coordination-Surface)

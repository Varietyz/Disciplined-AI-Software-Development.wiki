# Code Parse — Anatomy — Bane's Lab

> A member holding 69 files, 1006 lines of code, 173 definitions and 52 call edges.

Canonical: https://banes-lab.com/anatomy/code-parse

# The Anatomy

Source trees, walks and definitions

# Code Parse

[View on GitHub](https://github.com/Varietyz/Disciplined-AI-Software-Development/tree/main/infrastructure/govlab.code-parse)

## Files

- [root](#folder-code-parse)

- [configuration](#folder-code-parse-configuration)

- [configs](#folder-code-parse-configuration-configs)

- [grammar.config.ts](#file-code-parse-configuration-configs-grammar-config-ts)
- [constants](#folder-code-parse-configuration-constants)

- [grammar.constants.ts](#file-code-parse-configuration-constants-grammar-constants-ts)
- [shell.constants.ts](#file-code-parse-configuration-constants-shell-constants-ts)
- [source.constants.ts](#file-code-parse-configuration-constants-source-constants-ts)
- [syntax.constants.ts](#file-code-parse-configuration-constants-syntax-constants-ts)
- [strings](#folder-code-parse-configuration-strings)

- [grammar.strings.ts](#file-code-parse-configuration-strings-grammar-strings-ts)
- [syntax.strings.ts](#file-code-parse-configuration-strings-syntax-strings-ts)
- [core](#folder-code-parse-core)

- [adapters](#folder-code-parse-core-adapters)

- [remote.adapter.ts](#file-code-parse-core-adapters-remote-adapter-ts)
- [shell.adapter.ts](#file-code-parse-core-adapters-shell-adapter-ts)
- [syntax.adapter.ts](#file-code-parse-core-adapters-syntax-adapter-ts)
- [classifiers](#folder-code-parse-core-classifiers)

- [source.classifier.ts](#file-code-parse-core-classifiers-source-classifier-ts)
- [converters](#folder-code-parse-core-converters)

- [grammar.converter.ts](#file-code-parse-core-converters-grammar-converter-ts)
- [syntax.converter.ts](#file-code-parse-core-converters-syntax-converter-ts)
- [coordinators](#folder-code-parse-core-coordinators)

- [grammar.coordinator.ts](#file-code-parse-core-coordinators-grammar-coordinator-ts)
- [generated](#folder-code-parse-core-generated)

- [bash.generated.wasm](#file-code-parse-core-generated-bash-generated-wasm)
- [c_sharp.generated.wasm](#file-code-parse-core-generated-c-sharp-generated-wasm)
- [c.generated.wasm](#file-code-parse-core-generated-c-generated-wasm)
- [clojure.generated.wasm](#file-code-parse-core-generated-clojure-generated-wasm)
- [cpp.generated.wasm](#file-code-parse-core-generated-cpp-generated-wasm)
- [css.generated.wasm](#file-code-parse-core-generated-css-generated-wasm)
- [dart.generated.wasm](#file-code-parse-core-generated-dart-generated-wasm)
- [elisp.generated.wasm](#file-code-parse-core-generated-elisp-generated-wasm)
- [elixir.generated.wasm](#file-code-parse-core-generated-elixir-generated-wasm)
- [elm.generated.wasm](#file-code-parse-core-generated-elm-generated-wasm)
- [go.generated.wasm](#file-code-parse-core-generated-go-generated-wasm)
- [html.generated.wasm](#file-code-parse-core-generated-html-generated-wasm)
- [java.generated.wasm](#file-code-parse-core-generated-java-generated-wasm)
- [javascript.generated.wasm](#file-code-parse-core-generated-javascript-generated-wasm)
- [json.generated.wasm](#file-code-parse-core-generated-json-generated-wasm)
- [kotlin.generated.wasm](#file-code-parse-core-generated-kotlin-generated-wasm)
- [language-extensions.generated.json](#file-code-parse-core-generated-language-extensions-generated-json)
- [lua.generated.wasm](#file-code-parse-core-generated-lua-generated-wasm)
- [objc.generated.wasm](#file-code-parse-core-generated-objc-generated-wasm)
- [ocaml.generated.wasm](#file-code-parse-core-generated-ocaml-generated-wasm)
- [php.generated.wasm](#file-code-parse-core-generated-php-generated-wasm)
- [python.generated.wasm](#file-code-parse-core-generated-python-generated-wasm)
- [r.generated.wasm](#file-code-parse-core-generated-r-generated-wasm)
- [rescript.generated.wasm](#file-code-parse-core-generated-rescript-generated-wasm)
- [ruby.generated.wasm](#file-code-parse-core-generated-ruby-generated-wasm)
- [rust.generated.wasm](#file-code-parse-core-generated-rust-generated-wasm)
- [scala.generated.wasm](#file-code-parse-core-generated-scala-generated-wasm)
- [solidity.generated.wasm](#file-code-parse-core-generated-solidity-generated-wasm)
- [sql.generated.wasm](#file-code-parse-core-generated-sql-generated-wasm)
- [swift.generated.wasm](#file-code-parse-core-generated-swift-generated-wasm)
- [toml.generated.wasm](#file-code-parse-core-generated-toml-generated-wasm)
- [tsx.generated.wasm](#file-code-parse-core-generated-tsx-generated-wasm)
- [typescript.generated.wasm](#file-code-parse-core-generated-typescript-generated-wasm)
- [yaml.generated.wasm](#file-code-parse-core-generated-yaml-generated-wasm)
- [zig.generated.wasm](#file-code-parse-core-generated-zig-generated-wasm)
- [loaders](#folder-code-parse-core-loaders)

- [grammar.loader.ts](#file-code-parse-core-loaders-grammar-loader-ts)
- [manifest.loader.ts](#file-code-parse-core-loaders-manifest-loader-ts)
- [source.loader.ts](#file-code-parse-core-loaders-source-loader-ts)
- [persistence](#folder-code-parse-core-persistence)

- [source.persistence.ts](#file-code-parse-core-persistence-source-persistence-ts)
- [predicates](#folder-code-parse-core-predicates)

- [record.predicate.ts](#file-code-parse-core-predicates-record-predicate-ts)
- [syntax.predicate.ts](#file-code-parse-core-predicates-syntax-predicate-ts)
- [reporters](#folder-code-parse-core-reporters)

- [grammar.reporter.ts](#file-code-parse-core-reporters-grammar-reporter-ts)
- [resolvers](#folder-code-parse-core-resolvers)

- [grammar.resolver.ts](#file-code-parse-core-resolvers-grammar-resolver-ts)
- [shell.resolver.ts](#file-code-parse-core-resolvers-shell-resolver-ts)
- [selectors](#folder-code-parse-core-selectors)

- [syntax.selector.ts](#file-code-parse-core-selectors-syntax-selector-ts)
- [runtime](#folder-code-parse-runtime)

- [entrypoints](#folder-code-parse-runtime-entrypoints)

- [grammar.entrypoint.ts](#file-code-parse-runtime-entrypoints-grammar-entrypoint-ts)
- [types](#folder-code-parse-types)

- [grammar.types.ts](#file-code-parse-types-grammar-types-ts)
- [shell.types.ts](#file-code-parse-types-shell-types-ts)
- [syntax.types.ts](#file-code-parse-types-syntax-types-ts)
- [_manifest.json](#file-code-parse-manifest-json)
- [index.ts](#file-code-parse-index-ts)
- [package.json](#file-code-parse-package-json)
- [README.md](#file-code-parse-readme-md)
- [tsconfig.json](#file-code-parse-tsconfig-json)
- [tsconfig.base.json](#file-code-parse-tsconfig-base-json)

## root

A **member** holding **69** files, **1006** lines of code, **173** definitions and **52** call edges.

### Stats

Files 69

Lines of code 1006

Blank lines 162

Bytes 49461010

Definitions 173

Exported 109

Callable 65

Call edges 52

isolated flow 119

leaf flow 30

entry flow 13

relay flow 11

Findings no anomalies

the folder's walk 26 steps

### Folders

[configuration](#folder-code-parse-configuration)

A **container** holding **7** files, **134** lines of code, **47** definitions and **0** call edges.

[core](#folder-code-parse-core)

A **container** holding **52** files, **525** lines of code, **113** definitions and **52** call edges.

[runtime](#folder-code-parse-runtime)

A **container** holding **1** file, **16** lines of code, **1** definition and **0** call edges.

[types](#folder-code-parse-types)

A **container** holding **3** files, **59** lines of code, **12** definitions and **0** call edges.

### Files

[_manifest.json](#file-code-parse-manifest-json)

- outside the naming grammar
- 92 lines of code
- 0 definitions
- 0 call edges

[index.ts](#file-code-parse-index-ts)

- outside the naming grammar
- 7 lines of code
- 0 definitions
- 0 call edges

[package.json](#file-code-parse-package-json)

- outside the naming grammar
- 29 lines of code
- 0 definitions
- 0 call edges

[README.md](#file-code-parse-readme-md)

- outside the naming grammar
- generated on build
- boundary document
- 97 lines of code
- 0 definitions
- 0 call edges

[tsconfig.json](#file-code-parse-tsconfig-json)

- outside the naming grammar
- 11 lines of code
- 0 definitions
- 0 call edges

[tsconfig.base.json](#file-code-parse-tsconfig-base-json)

- outside the naming grammar
- inherited from above the member
- 36 lines of code
- 0 definitions
- 0 call edges

[root](#folder-code-parse)

## _manifest.json

- outside the naming grammar

### Stats

Files 1

Lines of code 92

Blank lines 0

Bytes 7516

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.435dbbc3fa645657728b7b5dc19f314638b7544fcdd9dcd397fd28f32ea62e98.generated.txt)

[root](#folder-code-parse)

## index.ts

- outside the naming grammar

### Stats

Files 1

Lines of code 7

Blank lines 0

Bytes 572

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

the file's walk 26 steps

### Syntax kinds

export_specifier 13

identifier 13

export_statement 7

export_clause 7

string 7

string_fragment 7

program 1

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.3d59222af80430f5b06e5a62112046b81267cc6d9ffbece011f57460cb4a9ca3.generated.txt)

[root](#folder-code-parse)

## package.json

- outside the naming grammar

### Stats

Files 1

Lines of code 29

Blank lines 0

Bytes 898

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.384c23740fe85ce047a8c5c9c8b5b1a635131d2ec303f0363fb2ec00587cb2dc.generated.txt)

[root](#folder-code-parse)

## README.md

- outside the naming grammar
- generated on build
- boundary document

### Stats

Files 1

Lines of code 97

Blank lines 54

Bytes 8020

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

The source is served as text at [the document](https://banes-lab.com/static/source/generated/source.995fc484074d69db2c13fd31407398c5ff383a67b9b8115d62d7d3b724b87648.generated.txt)

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.995fc484074d69db2c13fd31407398c5ff383a67b9b8115d62d7d3b724b87648.generated.txt)

[root](#folder-code-parse)

## tsconfig.json

- outside the naming grammar

### Stats

Files 1

Lines of code 11

Blank lines 0

Bytes 259

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.6cd1d2822a114a3848f3eb7a256f941be9bd0861dc4ed0c261be70398f5bf605.generated.txt)

[root](#folder-code-parse)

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

[root](#folder-code-parse)

## configuration

A **container** holding **7** files, **134** lines of code, **47** definitions and **0** call edges.

### Stats

Files 7

Lines of code 134

Blank lines 41

Bytes 6380

Definitions 47

Exported 47

Callable 12

Call edges 0

isolated flow 36

leaf flow 11

Findings no anomalies

the folder's walk 325 steps

### Folders

[configs](#folder-code-parse-configuration-configs)

A **concern** on the **infrastructure** layer holding **1** file, **37** lines of code, **1** definition and **0** call edges.

[constants](#folder-code-parse-configuration-constants)

A **concern** on the **infrastructure** layer holding **4** files, **51** lines of code, **25** definitions and **0** call edges.

[strings](#folder-code-parse-configuration-strings)

A **concern** on the **product** layer holding **2** files, **46** lines of code, **21** definitions and **0** call edges.

[root](#folder-code-parse) [configuration](#folder-code-parse-configuration)

## configs

A **concern** on the **infrastructure** layer holding **1** file, **37** lines of code, **1** definition and **0** call edges.

### Stats

Files 1

Lines of code 37

Blank lines 1

Bytes 2127

Definitions 1

Exported 1

Callable 0

Call edges 0

isolated flow 1

Findings no anomalies

### Files

[grammar.config.ts](#file-code-parse-configuration-configs-grammar-config-ts)

- Subject: grammar
- Concern: config
- Layer: infrastructure
- 37 lines of code
- 1 definitions
- 0 call edges

[root](#folder-code-parse) [configuration](#folder-code-parse-configuration) [configs](#folder-code-parse-configuration-configs)

## grammar.config.ts

- Subject: grammar
- Concern: config
- Layer: infrastructure

### Stats

Files 1

Lines of code 37

Blank lines 1

Bytes 2127

Definitions 1

Exported 1

Callable 0

Call edges 0

isolated flow 1

Findings no anomalies

GRAMMAR_SOURCES:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 78 steps

### Syntax kinds

string 73

string_fragment 73

pair 72

property_identifier 72

object 34

identifier 2

program 1

import_statement 1

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

export_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.e68beb7fc71b6a546401fffa28b0e580315e4b764f4ace00f4aa406209e0f186.generated.txt)

[root](#folder-code-parse) [configuration](#folder-code-parse-configuration)

## constants

A **concern** on the **infrastructure** layer holding **4** files, **51** lines of code, **25** definitions and **0** call edges.

### Stats

Files 4

Lines of code 51

Blank lines 21

Bytes 1812

Definitions 25

Exported 25

Callable 0

Call edges 0

isolated flow 25

Findings no anomalies

### Files

[grammar.constants.ts](#file-code-parse-configuration-constants-grammar-constants-ts)

- Subject: grammar
- Concern: constants
- Layer: infrastructure
- 16 lines of code
- 16 definitions
- 0 call edges

[shell.constants.ts](#file-code-parse-configuration-constants-shell-constants-ts)

- Subject: shell
- Concern: constants
- Layer: infrastructure
- 3 lines of code
- 3 definitions
- 0 call edges

[source.constants.ts](#file-code-parse-configuration-constants-source-constants-ts)

- Subject: source
- Concern: constants
- Layer: infrastructure
- 24 lines of code
- 4 definitions
- 0 call edges

[syntax.constants.ts](#file-code-parse-configuration-constants-syntax-constants-ts)

- Subject: syntax
- Concern: constants
- Layer: infrastructure
- 8 lines of code
- 2 definitions
- 0 call edges

[root](#folder-code-parse) [configuration](#folder-code-parse-configuration) [constants](#folder-code-parse-configuration-constants)

## grammar.constants.ts

- Subject: grammar
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 16

Blank lines 15

Bytes 804

Definitions 16

Exported 16

Callable 0

Call edges 0

isolated flow 16

Findings no anomalies

GRAMMAR_SUFFIX:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RUNTIME_SPECIFIER:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EXTENSION_MAP_FILE:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EXTENSION_MAP_INDENT:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GRAMMAR_CONFIG_FILE:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PACKAGE_MANIFEST_FILE:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PACKAGE_GRAMMAR_KEY:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GRAMMARS_KEY:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FILE_TYPES_KEY:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NAME_KEY:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PARSER_SOURCE:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TARBALL_SUFFIX:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PACKED_FOLDER:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CLONED_FOLDER:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WORK_PREFIX:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BUILD_CLI:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 48 steps

### Syntax kinds

export_statement 16

lexical_declaration 16

variable_declarator 16

identifier 16

string 16

string_fragment 16

program 1

number 1

### Once only

program 1

number 1

type_annotation 1

readonly_type 1

array_type 1

predefined_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.d9d0e3253ed2a8ff41eba1bd2cfda96ee6dc31602a06df36c69ca58040982bca.generated.txt)

[root](#folder-code-parse) [configuration](#folder-code-parse-configuration) [constants](#folder-code-parse-configuration-constants)

## shell.constants.ts

- Subject: shell
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 3

Blank lines 2

Bytes 148

Definitions 3

Exported 3

Callable 0

Call edges 0

isolated flow 3

Findings no anomalies

WINDOWS:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WINDOWS_SHELL:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WINDOWS_SHELL_FLAGS:5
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

type_annotation 1

### Once only

program 1

type_annotation 1

readonly_type 1

array_type 1

predefined_type 1

array 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.8190392651b513b97cc66a84dae12ffca1dec8cf02d7391ad1305bdc28883dfd.generated.txt)

[root](#folder-code-parse) [configuration](#folder-code-parse-configuration) [constants](#folder-code-parse-configuration-constants)

## source.constants.ts

- Subject: source
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 24

Blank lines 3

Bytes 653

Definitions 4

Exported 4

Callable 0

Call edges 0

isolated flow 4

Findings no anomalies

UNDECLARED_EXTENSIONS:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SHEBANG_TOKENS:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SHEBANG_PREFIX:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EXTENSION_DOT:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 18 steps

### Syntax kinds

string 38

string_fragment 38

array 20

identifier 6

export_statement 4

lexical_declaration 4

variable_declarator 4

predefined_type 4

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.265893c96146ccef099e13929f2df3c79f28e412bed85ee278bb851b15f574aa.generated.txt)

[root](#folder-code-parse) [configuration](#folder-code-parse-configuration) [constants](#folder-code-parse-configuration-constants)

## syntax.constants.ts

- Subject: syntax
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 8

Blank lines 1

Bytes 207

Definitions 2

Exported 2

Callable 0

Call edges 0

isolated flow 2

Findings no anomalies

COMMENT_NODE_TYPES:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PARSE_ATTEMPTS:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 9 steps

### Syntax kinds

string 5

string_fragment 5

identifier 3

export_statement 2

lexical_declaration 2

variable_declarator 2

program 1

type_annotation 1

### Once only

program 1

type_annotation 1

generic_type 1

type_identifier 1

type_arguments 1

predefined_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.45c7164290edf1885a32c5cc49df1b6d81bcf88f140c15aee05d3a52abe02147.generated.txt)

[root](#folder-code-parse) [configuration](#folder-code-parse-configuration)

## strings

A **concern** on the **product** layer holding **2** files, **46** lines of code, **21** definitions and **0** call edges.

### Stats

Files 2

Lines of code 46

Blank lines 19

Bytes 2441

Definitions 21

Exported 21

Callable 12

Call edges 0

leaf flow 11

isolated flow 10

Findings no anomalies

### Files

[grammar.strings.ts](#file-code-parse-configuration-strings-grammar-strings-ts)

- Subject: grammar
- Concern: strings
- Layer: product
- 37 lines of code
- 16 definitions
- 0 call edges

[syntax.strings.ts](#file-code-parse-configuration-strings-syntax-strings-ts)

- Subject: syntax
- Concern: strings
- Layer: product
- 9 lines of code
- 5 definitions
- 0 call edges

[root](#folder-code-parse) [configuration](#folder-code-parse-configuration) [strings](#folder-code-parse-configuration-strings)

## grammar.strings.ts

- Subject: grammar
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 37

Blank lines 15

Bytes 1868

Definitions 16

Exported 16

Callable 10

Call edges 0

leaf flow 9

isolated flow 7

Findings no anomalies

noteOf:18
**leaf** · `in 3` · `out 0`
calls: none
called by: [attemptWasm](45-Anatomy.Code-Parse#file-code-parse-core-coordinators-grammar-coordinator-ts), [buildSource](45-Anatomy.Code-Parse#file-code-parse-core-coordinators-grammar-coordinator-ts), [buildSource](45-Anatomy.Code-Parse#file-code-parse-core-coordinators-grammar-coordinator-ts)

noParserSource:14
**leaf** · `in 1` · `out 0`
calls: none
called by: [buildWasm](45-Anatomy.Code-Parse#file-code-parse-core-coordinators-grammar-coordinator-ts)

builtLine:22
**leaf** · `in 1` · `out 0`
calls: none
called by: [attemptWasm](45-Anatomy.Code-Parse#file-code-parse-core-coordinators-grammar-coordinator-ts)

wasmFailedLine:26
**leaf** · `in 1` · `out 0`
calls: none
called by: [attemptWasm](45-Anatomy.Code-Parse#file-code-parse-core-coordinators-grammar-coordinator-ts)

fetchFailedLine:30
**leaf** · `in 1` · `out 0`
calls: none
called by: [buildSource](45-Anatomy.Code-Parse#file-code-parse-core-coordinators-grammar-coordinator-ts)

wroteLine:34
**leaf** · `in 1` · `out 0`
calls: none
called by: [buildGrammars](45-Anatomy.Code-Parse#file-code-parse-core-coordinators-grammar-coordinator-ts)

builtSummary:38
**leaf** · `in 1` · `out 0`
calls: none
called by: [reportBuild](45-Anatomy.Code-Parse#file-code-parse-core-reporters-grammar-reporter-ts)

noteLine:42
**leaf** · `in 1` · `out 0`
calls: none
called by: [printNotes](45-Anatomy.Code-Parse#file-code-parse-core-reporters-grammar-reporter-ts)

fetchFailedNote:46
**leaf** · `in 1` · `out 0`
calls: none
called by: [reportBuild](45-Anatomy.Code-Parse#file-code-parse-core-reporters-grammar-reporter-ts)

BUILD_COMMAND:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BUILD_SUMMARY:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NO_TARBALL:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

UNKNOWN_FAILURE:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WASM_UNBUILT_PREFIX:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SKIPPED_PREFIX:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

buildFailed:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 136 steps

### Syntax kinds

identifier 61

type_annotation 26

predefined_type 26

string_fragment 25

template_substitution 17

export_statement 16

lexical_declaration 16

variable_declarator 16

### Once only

program 1

optional_parameter 1

binary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.d3b12a4cf47ba4e3113b86e0ddb7ecb367660682017250a89efcde4bba86a563.generated.txt)

[root](#folder-code-parse) [configuration](#folder-code-parse-configuration) [strings](#folder-code-parse-configuration-strings)

## syntax.strings.ts

- Subject: syntax
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 9

Blank lines 4

Bytes 573

Definitions 5

Exported 5

Callable 2

Call edges 0

isolated flow 3

leaf flow 2

Findings no anomalies

notPreloaded:7
**leaf** · `in 1` · `out 0`
calls: none
called by: [parseCodeSync](45-Anatomy.Code-Parse#file-code-parse-core-converters-syntax-converter-ts)

noGrammar:11
**leaf** · `in 1` · `out 0`
calls: none
called by: [parseCode](45-Anatomy.Code-Parse#file-code-parse-core-converters-syntax-converter-ts)

NO_TREE:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PARSE_FAILED:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PARSE_INCOMPLETE:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 27 steps

### Syntax kinds

identifier 11

string_fragment 7

export_statement 5

lexical_declaration 5

variable_declarator 5

type_annotation 4

predefined_type 4

string 3

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.166e90a6cb215d497902c0dec94069506dc4807fdd4a498bce34b2c58f9ac1fc.generated.txt)

[root](#folder-code-parse)

## core

A **container** holding **52** files, **525** lines of code, **113** definitions and **52** call edges.

### Stats

Files 52

Lines of code 525

Blank lines 55

Bytes 49433673

Definitions 113

Exported 50

Callable 53

Call edges 52

isolated flow 70

leaf flow 19

entry flow 13

relay flow 11

Findings no anomalies

the folder's walk 2120 steps

### Folders

[adapters](#folder-code-parse-core-adapters)

A **concern** on the **infrastructure** layer holding **3** files, **71** lines of code, **17** definitions and **9** call edges.

[classifiers](#folder-code-parse-core-classifiers)

A **concern** on the **application** layer holding **1** file, **42** lines of code, **12** definitions and **1** call edge.

[converters](#folder-code-parse-core-converters)

A **concern** on the **processing** layer holding **2** files, **118** lines of code, **29** definitions and **10** call edges.

[coordinators](#folder-code-parse-core-coordinators)

A **concern** on the **application** layer holding **1** file, **73** lines of code, **12** definitions and **17** call edges.

[generated](#folder-code-parse-core-generated)

A **subject** holding **35** files, **35** lines of code, **0** definitions and **0** call edges.

[loaders](#folder-code-parse-core-loaders)

A **concern** on the **infrastructure** layer holding **3** files, **90** lines of code, **22** definitions and **7** call edges.

[persistence](#folder-code-parse-core-persistence)

A **concern** on the **infrastructure** layer holding **1** file, **8** lines of code, **2** definitions and **0** call edges.

[predicates](#folder-code-parse-core-predicates)

A **concern** on the **infrastructure** layer holding **2** files, **7** lines of code, **2** definitions and **0** call edges.

[reporters](#folder-code-parse-core-reporters)

A **concern** on the **operations** layer holding **1** file, **25** lines of code, **4** definitions and **5** call edges.

[resolvers](#folder-code-parse-core-resolvers)

A **concern** on the **infrastructure** layer holding **2** files, **25** lines of code, **4** definitions and **0** call edges.

[selectors](#folder-code-parse-core-selectors)

A **concern** on the **application** layer holding **1** file, **31** lines of code, **9** definitions and **3** call edges.

[root](#folder-code-parse) [core](#folder-code-parse-core)

## adapters

A **concern** on the **infrastructure** layer holding **3** files, **71** lines of code, **17** definitions and **9** call edges.

### Stats

Files 3

Lines of code 71

Blank lines 9

Bytes 3343

Definitions 17

Exported 10

Callable 9

Call edges 9

isolated flow 8

leaf flow 4

relay flow 3

entry flow 2

Findings no anomalies

### Files

[remote.adapter.ts](#file-code-parse-core-adapters-remote-adapter-ts)

- Subject: remote
- Concern: adapter
- Layer: infrastructure
- 33 lines of code
- 6 definitions
- 7 call edges

[shell.adapter.ts](#file-code-parse-core-adapters-shell-adapter-ts)

- Subject: shell
- Concern: adapter
- Layer: infrastructure
- 7 lines of code
- 2 definitions
- 0 call edges

[syntax.adapter.ts](#file-code-parse-core-adapters-syntax-adapter-ts)

- Subject: syntax
- Concern: adapter
- Layer: infrastructure
- 31 lines of code
- 9 definitions
- 2 call edges

[root](#folder-code-parse) [core](#folder-code-parse-core) [adapters](#folder-code-parse-core-adapters)

## remote.adapter.ts

- Subject: remote
- Concern: adapter
- Layer: infrastructure

### Stats

Files 1

Lines of code 33

Blank lines 5

Bytes 1595

Definitions 6

Exported 1

Callable 5

Call edges 7

relay flow 3

entry flow 1

isolated flow 1

leaf flow 1

Findings no anomalies

fetchNpm:16
**relay** · `in 1` · `out 3`
calls: [firstTarball](45-Anatomy.Code-Parse#file-code-parse-core-adapters-remote-adapter-ts), [runCommand](45-Anatomy.Code-Parse#file-code-parse-core-adapters-shell-adapter-ts), [runCommand](45-Anatomy.Code-Parse#file-code-parse-core-adapters-shell-adapter-ts)
called by: [fetchPackageRoot](45-Anatomy.Code-Parse#file-code-parse-core-adapters-remote-adapter-ts)

fetchPackageRoot:27
**relay** · `in 1` · `out 2`
calls: [fetchGit](45-Anatomy.Code-Parse#file-code-parse-core-adapters-remote-adapter-ts), [fetchNpm](45-Anatomy.Code-Parse#file-code-parse-core-adapters-remote-adapter-ts)
called by: [fetchGrammarPackage](45-Anatomy.Code-Parse#file-code-parse-core-adapters-remote-adapter-ts)

fetchGit:22
**relay** · `in 1` · `out 1`
calls: [runCommand](45-Anatomy.Code-Parse#file-code-parse-core-adapters-shell-adapter-ts)
called by: [fetchPackageRoot](45-Anatomy.Code-Parse#file-code-parse-core-adapters-remote-adapter-ts)

firstTarball:8
**leaf** · `in 1` · `out 0`
calls: none
called by: [fetchNpm](45-Anatomy.Code-Parse#file-code-parse-core-adapters-remote-adapter-ts)

fetchGrammarPackage:32
**entry** · `in 0` · `out 1`
calls: [fetchPackageRoot](45-Anatomy.Code-Parse#file-code-parse-core-adapters-remote-adapter-ts)
called by: none

tarball:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 150 steps

### Syntax kinds

identifier 74

string 17

string_fragment 16

arguments 15

type_annotation 14

call_expression 14

predefined_type 11

import_specifier 10

### Once only

program 1

arrow_function 1

if_statement 1

parenthesized_expression 1

throw_statement 1

new_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.af1eca523b3aa47770afa3266190dd30f6bfdda6f6aeab6b34c4673eddeb1d0e.generated.txt)

[root](#folder-code-parse) [core](#folder-code-parse-core) [adapters](#folder-code-parse-core-adapters)

## shell.adapter.ts

- Subject: shell
- Concern: adapter
- Layer: infrastructure

### Stats

Files 1

Lines of code 7

Blank lines 1

Bytes 410

Definitions 2

Exported 2

Callable 1

Call edges 0

isolated flow 1

leaf flow 1

Findings no anomalies

runCommand:5
**leaf** · `in 4` · `out 0`
calls: none
called by: [fetchGit](45-Anatomy.Code-Parse#file-code-parse-core-adapters-remote-adapter-ts), [fetchNpm](45-Anatomy.Code-Parse#file-code-parse-core-adapters-remote-adapter-ts), [fetchNpm](45-Anatomy.Code-Parse#file-code-parse-core-adapters-remote-adapter-ts), [buildWasm](45-Anatomy.Code-Parse#file-code-parse-core-coordinators-grammar-coordinator-ts)

invocation:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 33 steps

### Syntax kinds

identifier 16

string 4

string_fragment 4

type_annotation 4

predefined_type 4

property_identifier 4

import_statement 3

import_clause 3

### Once only

program 1

export_statement 1

function_expression 1

formal_parameters 1

readonly_type 1

array_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.cdc4d99cae9b1baf61bde1fa0135dcfdaa2059712a3e4296ee941a6fc15898f4.generated.txt)

[root](#folder-code-parse) [core](#folder-code-parse-core) [adapters](#folder-code-parse-core-adapters)

## syntax.adapter.ts

- Subject: syntax
- Concern: adapter
- Layer: infrastructure

### Stats

Files 1

Lines of code 31

Blank lines 3

Bytes 1338

Definitions 9

Exported 7

Callable 3

Call edges 2

isolated flow 6

leaf flow 2

entry flow 1

Findings no anomalies

isNamedOf:3
**leaf** · `in 1` · `out 0`
calls: none
called by: [adaptNode](45-Anatomy.Code-Parse#file-code-parse-core-adapters-syntax-adapter-ts)

setField:7
**leaf** · `in 1` · `out 0`
calls: none
called by: [adaptNode](45-Anatomy.Code-Parse#file-code-parse-core-adapters-syntax-adapter-ts)

adaptNode:13
**entry** · `in 0` · `out 2`
calls: [isNamedOf](45-Anatomy.Code-Parse#file-code-parse-core-adapters-syntax-adapter-ts), [setField](45-Anatomy.Code-Parse#file-code-parse-core-adapters-syntax-adapter-ts)
called by: none

kids:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fields:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

count:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

index:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

raw:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

adapted:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 146 steps

### Syntax kinds

identifier 59

property_identifier 27

member_expression 16

type_annotation 13

binary_expression 13

null 12

arguments 11

pair 11

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

unary_expression 1

generic_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.ecb743b13426ee3ce90ea5e7d930b0668995032d05e5a19c5df42cc3ba0f75f4.generated.txt)

[root](#folder-code-parse) [core](#folder-code-parse-core)

## classifiers

A **concern** on the **application** layer holding **1** file, **42** lines of code, **12** definitions and **1** call edge.

### Stats

Files 1

Lines of code 42

Blank lines 7

Bytes 1652

Definitions 12

Exported 3

Callable 5

Call edges 1

isolated flow 10

entry flow 1

leaf flow 1

Findings no anomalies

### Files

[source.classifier.ts](#file-code-parse-core-classifiers-source-classifier-ts)

- Subject: source
- Concern: classifier
- Layer: application
- 42 lines of code
- 12 definitions
- 1 call edges

[root](#folder-code-parse) [core](#folder-code-parse-core) [classifiers](#folder-code-parse-core-classifiers)

## source.classifier.ts

- Subject: source
- Concern: classifier
- Layer: application

### Stats

Files 1

Lines of code 42

Blank lines 7

Bytes 1652

Definitions 12

Exported 3

Callable 5

Call edges 1

isolated flow 10

entry flow 1

leaf flow 1

Findings no anomalies

fromShebang:31
**leaf** · `in 1` · `out 0`
calls: none
called by: [detectLanguage](45-Anatomy.Code-Parse#file-code-parse-core-classifiers-source-classifier-ts)

detectLanguage:44
**entry** · `in 0` · `out 1`
calls: [fromShebang](45-Anatomy.Code-Parse#file-code-parse-core-classifiers-source-classifier-ts)
called by: none

buildExtensions:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

map:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EXTENSIONS:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

extensionOf:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

dot:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

firstLine:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

newline:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

line:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

byExtension:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DETECTABLE_LANGUAGES:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 156 steps

### Syntax kinds

identifier 68

arguments 19

call_expression 18

member_expression 13

property_identifier 13

lexical_declaration 12

variable_declarator 12

predefined_type 11

### Once only

program 1

expression_statement 1

escape_sequence 1

new_expression 1

array 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.bb85fdd97ec46c9be1df3314e8a700987f7b06862bc3f2ab4f66a0873e01c2e8.generated.txt)

[root](#folder-code-parse) [core](#folder-code-parse-core)

## converters

A **concern** on the **processing** layer holding **2** files, **118** lines of code, **29** definitions and **10** call edges.

### Stats

Files 2

Lines of code 118

Blank lines 12

Bytes 4546

Definitions 29

Exported 7

Callable 11

Call edges 10

isolated flow 20

leaf flow 4

entry flow 3

relay flow 2

Findings no anomalies

### Files

[grammar.converter.ts](#file-code-parse-core-converters-grammar-converter-ts)

- Subject: grammar
- Concern: converter
- Layer: processing
- 10 lines of code
- 2 definitions
- 0 call edges

[syntax.converter.ts](#file-code-parse-core-converters-syntax-converter-ts)

- Subject: syntax
- Concern: converter
- Layer: processing
- 108 lines of code
- 27 definitions
- 10 call edges

[root](#folder-code-parse) [core](#folder-code-parse-core) [converters](#folder-code-parse-core-converters)

## grammar.converter.ts

- Subject: grammar
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 10

Blank lines 1

Bytes 511

Definitions 2

Exported 2

Callable 1

Call edges 0

isolated flow 2

Findings no anomalies

extensionMapOf:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

entries:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 61 steps

### Syntax kinds

identifier 22

member_expression 11

property_identifier 11

arguments 8

required_parameter 7

call_expression 7

formal_parameters 5

predefined_type 4

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

string 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.75d229ed5e07b3ec1d6574d934b26003d36c87ada34be43368a473e53d4e68c8.generated.txt)

[root](#folder-code-parse) [core](#folder-code-parse-core) [converters](#folder-code-parse-core-converters)

## syntax.converter.ts

- Subject: syntax
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 108

Blank lines 11

Bytes 4035

Definitions 27

Exported 5

Callable 10

Call edges 10

isolated flow 18

leaf flow 4

entry flow 3

relay flow 2

Findings no anomalies

ensureLanguages:51
**relay** · `in 1` · `out 2`
calls: [ensureInit](45-Anatomy.Code-Parse#file-code-parse-core-converters-syntax-converter-ts), [loadMissing](45-Anatomy.Code-Parse#file-code-parse-core-converters-syntax-converter-ts)
called by: [parseCode](45-Anatomy.Code-Parse#file-code-parse-core-converters-syntax-converter-ts)

parseCodeSync:95
**relay** · `in 1` · `out 2`
calls: [notPreloaded](45-Anatomy.Code-Parse#file-code-parse-configuration-strings-syntax-strings-ts), [runParser](45-Anatomy.Code-Parse#file-code-parse-core-converters-syntax-converter-ts)
called by: [parseCode](45-Anatomy.Code-Parse#file-code-parse-core-converters-syntax-converter-ts)

ensureInit:20
**leaf** · `in 1` · `out 0`
calls: none
called by: [ensureLanguages](45-Anatomy.Code-Parse#file-code-parse-core-converters-syntax-converter-ts)

loadMissing:40
**leaf** · `in 1` · `out 0`
calls: none
called by: [ensureLanguages](45-Anatomy.Code-Parse#file-code-parse-core-converters-syntax-converter-ts)

adaptTree:56
**leaf** · `in 1` · `out 0`
calls: none
called by: [parseOnce](45-Anatomy.Code-Parse#file-code-parse-core-converters-syntax-converter-ts)

runParser:78
**leaf** · `in 1` · `out 0`
calls: none
called by: [parseCodeSync](45-Anatomy.Code-Parse#file-code-parse-core-converters-syntax-converter-ts)

parseCode:107
**entry** · `in 0` · `out 3`
calls: [noGrammar](45-Anatomy.Code-Parse#file-code-parse-configuration-strings-syntax-strings-ts), [ensureLanguages](45-Anatomy.Code-Parse#file-code-parse-core-converters-syntax-converter-ts), [parseCodeSync](45-Anatomy.Code-Parse#file-code-parse-core-converters-syntax-converter-ts)
called by: none

wasmFor:25
**entry** · `in 0` · `out 2`
calls: [grammarPath](45-Anatomy.Code-Parse#file-code-parse-core-resolvers-grammar-resolver-ts), [resolveGrammarDir](45-Anatomy.Code-Parse#file-code-parse-core-resolvers-grammar-resolver-ts)
called by: none

parseOnce:68
**entry** · `in 0` · `out 1`
calls: [adaptTree](45-Anatomy.Code-Parse#file-code-parse-core-converters-syntax-converter-ts)
called by: none

languageCache:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

inFlight:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

initPromise:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

loadChain:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

loadLanguage:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

held:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

next:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pending:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

language:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

node:61
**isolated** · `in 0` · `out 0`
calls: none
called by: none

complete:62
**isolated** · `in 0` · `out 0`
calls: none
called by: none

root:63
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parser:69
**isolated** · `in 0` · `out 0`
calls: none
called by: none

last:79
**isolated** · `in 0` · `out 0`
calls: none
called by: none

attempt:80
**isolated** · `in 0` · `out 0`
calls: none
called by: none

result:82
**isolated** · `in 0` · `out 0`
calls: none
called by: none

loaded:100
**isolated** · `in 0` · `out 0`
calls: none
called by: none

wasm:112
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 428 steps

### Syntax kinds

identifier 184

arguments 45

call_expression 40

property_identifier 36

member_expression 33

type_annotation 32

lexical_declaration 28

variable_declarator 28

### Once only

program 1

undefined 1

array_type 1

spread_element 1

false 1

finally_clause 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.36c22565d9ff2cc04a331a586811405728088f1a95e0a32b44ab35709443ef83.generated.txt)

[root](#folder-code-parse) [core](#folder-code-parse-core)

## coordinators

A **concern** on the **application** layer holding **1** file, **73** lines of code, **12** definitions and **17** call edges.

### Stats

Files 1

Lines of code 73

Blank lines 5

Bytes 3592

Definitions 12

Exported 5

Callable 5

Call edges 17

isolated flow 7

entry flow 2

relay flow 2

leaf flow 1

Findings no anomalies

### Files

[grammar.coordinator.ts](#file-code-parse-core-coordinators-grammar-coordinator-ts)

- Subject: grammar
- Concern: coordinator
- Layer: application
- 73 lines of code
- 12 definitions
- 17 call edges

[root](#folder-code-parse) [core](#folder-code-parse-core) [coordinators](#folder-code-parse-core-coordinators)

## grammar.coordinator.ts

- Subject: grammar
- Concern: coordinator
- Layer: application

### Stats

Files 1

Lines of code 73

Blank lines 5

Bytes 3592

Definitions 12

Exported 5

Callable 5

Call edges 17

isolated flow 7

entry flow 2

relay flow 2

leaf flow 1

Findings no anomalies

messageOf:24
**leaf** · `in 2` · `out 0`
calls: none
called by: [attemptWasm](45-Anatomy.Code-Parse#file-code-parse-core-coordinators-grammar-coordinator-ts), [attemptWasm](45-Anatomy.Code-Parse#file-code-parse-core-coordinators-grammar-coordinator-ts)

attemptWasm:39
**relay** · `in 1` · `out 6`
calls: [builtLine](45-Anatomy.Code-Parse#file-code-parse-configuration-strings-grammar-strings-ts), [noteOf](45-Anatomy.Code-Parse#file-code-parse-configuration-strings-grammar-strings-ts), [wasmFailedLine](45-Anatomy.Code-Parse#file-code-parse-configuration-strings-grammar-strings-ts), [buildWasm](45-Anatomy.Code-Parse#file-code-parse-core-coordinators-grammar-coordinator-ts), [messageOf](45-Anatomy.Code-Parse#file-code-parse-core-coordinators-grammar-coordinator-ts), [messageOf](45-Anatomy.Code-Parse#file-code-parse-core-coordinators-grammar-coordinator-ts)
called by: [buildSource](45-Anatomy.Code-Parse#file-code-parse-core-coordinators-grammar-coordinator-ts)

buildWasm:28
**relay** · `in 1` · `out 2`
calls: [noParserSource](45-Anatomy.Code-Parse#file-code-parse-configuration-strings-grammar-strings-ts), [runCommand](45-Anatomy.Code-Parse#file-code-parse-core-adapters-shell-adapter-ts)
called by: [attemptWasm](45-Anatomy.Code-Parse#file-code-parse-core-coordinators-grammar-coordinator-ts)

buildSource:50
**entry** · `in 0` · `out 6`
calls: [fetchFailedLine](45-Anatomy.Code-Parse#file-code-parse-configuration-strings-grammar-strings-ts), [noteOf](45-Anatomy.Code-Parse#file-code-parse-configuration-strings-grammar-strings-ts), [noteOf](45-Anatomy.Code-Parse#file-code-parse-configuration-strings-grammar-strings-ts), [attemptWasm](45-Anatomy.Code-Parse#file-code-parse-core-coordinators-grammar-coordinator-ts), [fileTypesForSource](45-Anatomy.Code-Parse#file-code-parse-core-loaders-manifest-loader-ts), [readGrammarMeta](45-Anatomy.Code-Parse#file-code-parse-core-loaders-manifest-loader-ts)
called by: none

buildGrammars:63
**entry** · `in 0` · `out 3`
calls: [wroteLine](45-Anatomy.Code-Parse#file-code-parse-configuration-strings-grammar-strings-ts), [reportBuild](45-Anatomy.Code-Parse#file-code-parse-core-reporters-grammar-reporter-ts), [resolveGrammarDir](45-Anatomy.Code-Parse#file-code-parse-core-resolvers-grammar-resolver-ts)
called by: none

out:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fetched:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

grammarDir:59
**isolated** · `in 0` · `out 0`
calls: none
called by: none

work:67
**isolated** · `in 0` · `out 0`
calls: none
called by: none

results:70
**isolated** · `in 0` · `out 0`
calls: none
called by: none

map:71
**isolated** · `in 0` · `out 0`
calls: none
called by: none

target:72
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 351 steps

### Syntax kinds

identifier 157

property_identifier 52

arguments 42

call_expression 41

member_expression 35

import_specifier 29

string 26

string_fragment 26

### Once only

program 1

spread_element 1

throw_statement 1

new_expression 1

catch_clause 1

export_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.babea58d27abc56f72ccfdd02f18081250210423162685d14918f723e4f17894.generated.txt)

[root](#folder-code-parse) [core](#folder-code-parse-core)

## generated

A **subject** holding **35** files, **35** lines of code, **0** definitions and **0** call edges.

### Stats

Files 35

Lines of code 35

Blank lines 0

Bytes 49412128

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

### Files

[bash.generated.wasm](#file-code-parse-core-generated-bash-generated-wasm)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[c_sharp.generated.wasm](#file-code-parse-core-generated-c-sharp-generated-wasm)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[c.generated.wasm](#file-code-parse-core-generated-c-generated-wasm)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[clojure.generated.wasm](#file-code-parse-core-generated-clojure-generated-wasm)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[cpp.generated.wasm](#file-code-parse-core-generated-cpp-generated-wasm)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[css.generated.wasm](#file-code-parse-core-generated-css-generated-wasm)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[dart.generated.wasm](#file-code-parse-core-generated-dart-generated-wasm)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[elisp.generated.wasm](#file-code-parse-core-generated-elisp-generated-wasm)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[elixir.generated.wasm](#file-code-parse-core-generated-elixir-generated-wasm)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[elm.generated.wasm](#file-code-parse-core-generated-elm-generated-wasm)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[go.generated.wasm](#file-code-parse-core-generated-go-generated-wasm)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[html.generated.wasm](#file-code-parse-core-generated-html-generated-wasm)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[java.generated.wasm](#file-code-parse-core-generated-java-generated-wasm)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[javascript.generated.wasm](#file-code-parse-core-generated-javascript-generated-wasm)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[json.generated.wasm](#file-code-parse-core-generated-json-generated-wasm)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[kotlin.generated.wasm](#file-code-parse-core-generated-kotlin-generated-wasm)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[language-extensions.generated.json](#file-code-parse-core-generated-language-extensions-generated-json)

- outside the naming grammar
- generated on build
- 35 lines of code
- 0 definitions
- 0 call edges

[lua.generated.wasm](#file-code-parse-core-generated-lua-generated-wasm)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[objc.generated.wasm](#file-code-parse-core-generated-objc-generated-wasm)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[ocaml.generated.wasm](#file-code-parse-core-generated-ocaml-generated-wasm)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[php.generated.wasm](#file-code-parse-core-generated-php-generated-wasm)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[python.generated.wasm](#file-code-parse-core-generated-python-generated-wasm)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[r.generated.wasm](#file-code-parse-core-generated-r-generated-wasm)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[rescript.generated.wasm](#file-code-parse-core-generated-rescript-generated-wasm)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[ruby.generated.wasm](#file-code-parse-core-generated-ruby-generated-wasm)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[rust.generated.wasm](#file-code-parse-core-generated-rust-generated-wasm)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[scala.generated.wasm](#file-code-parse-core-generated-scala-generated-wasm)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[solidity.generated.wasm](#file-code-parse-core-generated-solidity-generated-wasm)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[sql.generated.wasm](#file-code-parse-core-generated-sql-generated-wasm)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[swift.generated.wasm](#file-code-parse-core-generated-swift-generated-wasm)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[toml.generated.wasm](#file-code-parse-core-generated-toml-generated-wasm)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[tsx.generated.wasm](#file-code-parse-core-generated-tsx-generated-wasm)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[typescript.generated.wasm](#file-code-parse-core-generated-typescript-generated-wasm)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[yaml.generated.wasm](#file-code-parse-core-generated-yaml-generated-wasm)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[zig.generated.wasm](#file-code-parse-core-generated-zig-generated-wasm)

- outside the naming grammar
- 0 lines of code
- 0 definitions
- 0 call edges

[root](#folder-code-parse) [core](#folder-code-parse-core) [generated](#folder-code-parse-core-generated)

## bash.generated.wasm

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 1405122

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-code-parse) [core](#folder-code-parse-core) [generated](#folder-code-parse-core-generated)

## c_sharp.generated.wasm

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 5350572

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-code-parse) [core](#folder-code-parse-core) [generated](#folder-code-parse-core-generated)

## c.generated.wasm

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 645148

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-code-parse) [core](#folder-code-parse-core) [generated](#folder-code-parse-core-generated)

## clojure.generated.wasm

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 101197

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-code-parse) [core](#folder-code-parse-core) [generated](#folder-code-parse-core-generated)

## cpp.generated.wasm

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 3470630

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-code-parse) [core](#folder-code-parse-core) [generated](#folder-code-parse-core-generated)

## css.generated.wasm

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 149690

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-code-parse) [core](#folder-code-parse-core) [generated](#folder-code-parse-core-generated)

## dart.generated.wasm

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 765051

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-code-parse) [core](#folder-code-parse-core) [generated](#folder-code-parse-core-generated)

## elisp.generated.wasm

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 62431

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-code-parse) [core](#folder-code-parse-core) [generated](#folder-code-parse-core-generated)

## elixir.generated.wasm

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 1436975

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-code-parse) [core](#folder-code-parse-core) [generated](#folder-code-parse-core-generated)

## elm.generated.wasm

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 185077

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-code-parse) [core](#folder-code-parse-core) [generated](#folder-code-parse-core-generated)

## go.generated.wasm

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 218892

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-code-parse) [core](#folder-code-parse-core) [generated](#folder-code-parse-core-generated)

## html.generated.wasm

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 20396

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-code-parse) [core](#folder-code-parse-core) [generated](#folder-code-parse-core-generated)

## java.generated.wasm

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 416772

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-code-parse) [core](#folder-code-parse-core) [generated](#folder-code-parse-core-generated)

## javascript.generated.wasm

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 416490

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-code-parse) [core](#folder-code-parse-core) [generated](#folder-code-parse-core-generated)

## json.generated.wasm

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 6263

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-code-parse) [core](#folder-code-parse-core) [generated](#folder-code-parse-core-generated)

## kotlin.generated.wasm

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 3486590

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-code-parse) [core](#folder-code-parse-core) [generated](#folder-code-parse-core-generated)

## language-extensions.generated.json

- outside the naming grammar
- generated on build

### Stats

Files 1

Lines of code 35

Blank lines 0

Bytes 909

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-code-parse) [core](#folder-code-parse-core) [generated](#folder-code-parse-core-generated)

## lua.generated.wasm

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 50892

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-code-parse) [core](#folder-code-parse-core) [generated](#folder-code-parse-core-generated)

## objc.generated.wasm

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 5360353

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-code-parse) [core](#folder-code-parse-core) [generated](#folder-code-parse-core-generated)

## ocaml.generated.wasm

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 5598405

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-code-parse) [core](#folder-code-parse-core) [generated](#folder-code-parse-core-generated)

## php.generated.wasm

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 1065829

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-code-parse) [core](#folder-code-parse-core) [generated](#folder-code-parse-core-generated)

## python.generated.wasm

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 460110

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-code-parse) [core](#folder-code-parse-core) [generated](#folder-code-parse-core-generated)

## r.generated.wasm

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 487030

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-code-parse) [core](#folder-code-parse-core) [generated](#folder-code-parse-core-generated)

## rescript.generated.wasm

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 1054340

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-code-parse) [core](#folder-code-parse-core) [generated](#folder-code-parse-core-generated)

## ruby.generated.wasm

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 2126191

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-code-parse) [core](#folder-code-parse-core) [generated](#folder-code-parse-core-generated)

## rust.generated.wasm

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 1116068

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-code-parse) [core](#folder-code-parse-core) [generated](#folder-code-parse-core-generated)

## scala.generated.wasm

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 3793812

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-code-parse) [core](#folder-code-parse-core) [generated](#folder-code-parse-core-generated)

## solidity.generated.wasm

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 513121

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-code-parse) [core](#folder-code-parse-core) [generated](#folder-code-parse-core-generated)

## sql.generated.wasm

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 2440491

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-code-parse) [core](#folder-code-parse-core) [generated](#folder-code-parse-core-generated)

## swift.generated.wasm

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 3424604

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-code-parse) [core](#folder-code-parse-core) [generated](#folder-code-parse-core-generated)

## toml.generated.wasm

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 26152

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-code-parse) [core](#folder-code-parse-core) [generated](#folder-code-parse-core-generated)

## tsx.generated.wasm

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 1450760

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-code-parse) [core](#folder-code-parse-core) [generated](#folder-code-parse-core-generated)

## typescript.generated.wasm

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 1418212

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-code-parse) [core](#folder-code-parse-core) [generated](#folder-code-parse-core-generated)

## yaml.generated.wasm

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 194466

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-code-parse) [core](#folder-code-parse-core) [generated](#folder-code-parse-core-generated)

## zig.generated.wasm

- outside the naming grammar

### Stats

Files 1

Lines of code 0

Blank lines 0

Bytes 693087

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

[root](#folder-code-parse) [core](#folder-code-parse-core)

## loaders

A **concern** on the **infrastructure** layer holding **3** files, **90** lines of code, **22** definitions and **7** call edges.

### Stats

Files 3

Lines of code 90

Blank lines 11

Bytes 4287

Definitions 22

Exported 9

Callable 11

Call edges 7

isolated flow 13

entry flow 4

leaf flow 4

relay flow 1

Findings no anomalies

### Files

[grammar.loader.ts](#file-code-parse-core-loaders-grammar-loader-ts)

- Subject: grammar
- Concern: loader
- Layer: infrastructure
- 9 lines of code
- 1 definitions
- 1 call edges

[manifest.loader.ts](#file-code-parse-core-loaders-manifest-loader-ts)

- Subject: manifest
- Concern: loader
- Layer: infrastructure
- 44 lines of code
- 13 definitions
- 2 call edges

[source.loader.ts](#file-code-parse-core-loaders-source-loader-ts)

- Subject: source
- Concern: loader
- Layer: infrastructure
- 37 lines of code
- 8 definitions
- 4 call edges

[root](#folder-code-parse) [core](#folder-code-parse-core) [loaders](#folder-code-parse-core-loaders)

## grammar.loader.ts

- Subject: grammar
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 9

Blank lines 1

Bytes 487

Definitions 1

Exported 1

Callable 1

Call edges 1

entry flow 1

Findings no anomalies

availableLanguages:5
**entry** · `in 0` · `out 1`
calls: [resolveGrammarDir](45-Anatomy.Code-Parse#file-code-parse-core-resolvers-grammar-resolver-ts)
called by: none

the file's walk 48 steps

### Syntax kinds

identifier 18

call_expression 8

member_expression 8

arguments 8

property_identifier 8

formal_parameters 4

required_parameter 4

import_statement 3

### Once only

program 1

export_statement 1

lexical_declaration 1

variable_declarator 1

function_expression 1

type_annotation 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.c6cd81c9417f1e8f631454dec8d8ae5ffbb1a86ca6b74e40997c667bdfdc126e.generated.txt)

[root](#folder-code-parse) [core](#folder-code-parse-core) [loaders](#folder-code-parse-core-loaders)

## manifest.loader.ts

- Subject: manifest
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 44

Blank lines 6

Bytes 2250

Definitions 13

Exported 5

Callable 6

Call edges 2

isolated flow 8

leaf flow 3

entry flow 2

Findings no anomalies

asStringArray:14
**leaf** · `in 2` · `out 0`
calls: none
called by: [configEntries](45-Anatomy.Code-Parse#file-code-parse-core-loaders-manifest-loader-ts), [packageFileTypes](45-Anatomy.Code-Parse#file-code-parse-core-loaders-manifest-loader-ts)

readGrammarMeta:41
**leaf** · `in 1` · `out 0`
calls: none
called by: [buildSource](45-Anatomy.Code-Parse#file-code-parse-core-coordinators-grammar-coordinator-ts)

fileTypesForSource:47
**leaf** · `in 1` · `out 0`
calls: none
called by: [buildSource](45-Anatomy.Code-Parse#file-code-parse-core-coordinators-grammar-coordinator-ts)

configEntries:22
**entry** · `in 0` · `out 1`
calls: [asStringArray](45-Anatomy.Code-Parse#file-code-parse-core-loaders-manifest-loader-ts)
called by: none

packageFileTypes:34
**entry** · `in 0` · `out 1`
calls: [asStringArray](45-Anatomy.Code-Parse#file-code-parse-core-loaders-manifest-loader-ts)
called by: none

readJson:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

grammars:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parsed:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

meta:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

list:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

entries:42
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pool:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

matched:48
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 241 steps

### Syntax kinds

identifier 107

arguments 25

call_expression 24

property_identifier 24

member_expression 22

lexical_declaration 14

variable_declarator 14

type_annotation 14

### Once only

program 1

type_predicate_annotation 1

type_predicate 1

parenthesized_expression 1

new_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.586bb4a70a0a6d01e385dd3614be6349bed84a86e52df0cca31259ded432f838.generated.txt)

[root](#folder-code-parse) [core](#folder-code-parse-core) [loaders](#folder-code-parse-core-loaders)

## source.loader.ts

- Subject: source
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 37

Blank lines 4

Bytes 1550

Definitions 8

Exported 3

Callable 4

Call edges 4

isolated flow 5

entry flow 1

leaf flow 1

relay flow 1

Findings no anomalies

dotted:7
**leaf** · `in 2` · `out 0`
calls: none
called by: [addLanguageExtensions](45-Anatomy.Code-Parse#file-code-parse-core-loaders-source-loader-ts), [addLanguageExtensions](45-Anatomy.Code-Parse#file-code-parse-core-loaders-source-loader-ts)

addLanguageExtensions:17
**relay** · `in 1` · `out 2`
calls: [dotted](45-Anatomy.Code-Parse#file-code-parse-core-loaders-source-loader-ts), [dotted](45-Anatomy.Code-Parse#file-code-parse-core-loaders-source-loader-ts)
called by: [loadDerivedExtensions](45-Anatomy.Code-Parse#file-code-parse-core-loaders-source-loader-ts)

loadDerivedExtensions:32
**entry** · `in 0` · `out 2`
calls: [addLanguageExtensions](45-Anatomy.Code-Parse#file-code-parse-core-loaders-source-loader-ts), [isRecord](45-Anatomy.Code-Parse#file-code-parse-core-predicates-record-predicate-ts)
called by: none

bare:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

readExtensionMap:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

file:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

map:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parsed:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 141 steps

### Syntax kinds

identifier 65

arguments 19

call_expression 18

predefined_type 12

member_expression 11

property_identifier 11

statement_block 9

string 8

### Once only

program 1

template_string 1

null 1

export_statement 1

new_expression 1

arrow_function 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.8e2004520648aae2ef2baaa2c25208359c6200d0f8669a15c94fffa80f6757da.generated.txt)

[root](#folder-code-parse) [core](#folder-code-parse-core)

## persistence

A **concern** on the **infrastructure** layer holding **1** file, **8** lines of code, **2** definitions and **0** call edges.

### Stats

Files 1

Lines of code 8

Blank lines 1

Bytes 516

Definitions 2

Exported 2

Callable 1

Call edges 0

isolated flow 2

Findings no anomalies

### Files

[source.persistence.ts](#file-code-parse-core-persistence-source-persistence-ts)

- Subject: source
- Concern: persistence
- Layer: infrastructure
- 8 lines of code
- 2 definitions
- 0 call edges

[root](#folder-code-parse) [core](#folder-code-parse-core) [persistence](#folder-code-parse-core-persistence)

## source.persistence.ts

- Subject: source
- Concern: persistence
- Layer: infrastructure

### Stats

Files 1

Lines of code 8

Blank lines 1

Bytes 516

Definitions 2

Exported 2

Callable 1

Call edges 0

isolated flow 2

Findings no anomalies

writeExtensionMap:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

target:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 31 steps

### Syntax kinds

identifier 15

import_specifier 4

string 4

string_fragment 4

import_statement 3

import_clause 3

named_imports 3

predefined_type 3

### Once only

program 1

export_statement 1

function_expression 1

formal_parameters 1

required_parameter 1

array_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.868b4a7ba39a744f356a1856eb6fb24b222e9658e9d842db687434a0dc572f1f.generated.txt)

[root](#folder-code-parse) [core](#folder-code-parse-core)

## predicates

A **concern** on the **infrastructure** layer holding **2** files, **7** lines of code, **2** definitions and **0** call edges.

### Stats

Files 2

Lines of code 7

Blank lines 1

Bytes 380

Definitions 2

Exported 2

Callable 2

Call edges 0

leaf flow 2

Findings no anomalies

### Files

[record.predicate.ts](#file-code-parse-core-predicates-record-predicate-ts)

- Subject: record
- Concern: predicate
- Layer: infrastructure
- 3 lines of code
- 1 definitions
- 0 call edges

[syntax.predicate.ts](#file-code-parse-core-predicates-syntax-predicate-ts)

- Subject: syntax
- Concern: predicate
- Layer: infrastructure
- 4 lines of code
- 1 definitions
- 0 call edges

[root](#folder-code-parse) [core](#folder-code-parse-core) [predicates](#folder-code-parse-core-predicates)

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
**leaf** · `in 1` · `out 0`
calls: none
called by: [loadDerivedExtensions](45-Anatomy.Code-Parse#file-code-parse-core-loaders-source-loader-ts)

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

[root](#folder-code-parse) [core](#folder-code-parse-core) [predicates](#folder-code-parse-core-predicates)

## syntax.predicate.ts

- Subject: syntax
- Concern: predicate
- Layer: infrastructure

### Stats

Files 1

Lines of code 4

Blank lines 1

Bytes 202

Definitions 1

Exported 1

Callable 1

Call edges 0

leaf flow 1

Findings no anomalies

isCommentType:3
**leaf** · `in 1` · `out 0`
calls: none
called by: [commentNodes](45-Anatomy.Code-Parse#file-code-parse-core-selectors-syntax-selector-ts)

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

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.887d2eaac2f846e71bb934ccd4c051ab5fbefa9717bc2cc65da8cf7e5b4493cb.generated.txt)

[root](#folder-code-parse) [core](#folder-code-parse-core)

## reporters

A **concern** on the **operations** layer holding **1** file, **25** lines of code, **4** definitions and **5** call edges.

### Stats

Files 1

Lines of code 25

Blank lines 2

Bytes 1102

Definitions 4

Exported 3

Callable 2

Call edges 5

isolated flow 2

relay flow 2

Findings no anomalies

### Files

[grammar.reporter.ts](#file-code-parse-core-reporters-grammar-reporter-ts)

- Subject: grammar
- Concern: reporter
- Layer: operations
- 25 lines of code
- 4 definitions
- 5 call edges

[root](#folder-code-parse) [core](#folder-code-parse-core) [reporters](#folder-code-parse-core-reporters)

## grammar.reporter.ts

- Subject: grammar
- Concern: reporter
- Layer: operations

### Stats

Files 1

Lines of code 25

Blank lines 2

Bytes 1102

Definitions 4

Exported 3

Callable 2

Call edges 5

isolated flow 2

relay flow 2

Findings no anomalies

printNotes:11
**relay** · `in 2` · `out 1`
calls: [noteLine](45-Anatomy.Code-Parse#file-code-parse-configuration-strings-grammar-strings-ts)
called by: [reportBuild](45-Anatomy.Code-Parse#file-code-parse-core-reporters-grammar-reporter-ts), [reportBuild](45-Anatomy.Code-Parse#file-code-parse-core-reporters-grammar-reporter-ts)

reportBuild:17
**relay** · `in 1` · `out 4`
calls: [builtSummary](45-Anatomy.Code-Parse#file-code-parse-configuration-strings-grammar-strings-ts), [fetchFailedNote](45-Anatomy.Code-Parse#file-code-parse-configuration-strings-grammar-strings-ts), [printNotes](45-Anatomy.Code-Parse#file-code-parse-core-reporters-grammar-reporter-ts), [printNotes](45-Anatomy.Code-Parse#file-code-parse-core-reporters-grammar-reporter-ts)
called by: [buildGrammars](45-Anatomy.Code-Parse#file-code-parse-core-coordinators-grammar-coordinator-ts)

built:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fetchFailed:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 114 steps

### Syntax kinds

identifier 50

member_expression 17

property_identifier 17

call_expression 12

arguments 12

required_parameter 8

import_specifier 7

string 7

### Once only

program 1

export_statement 1

return_statement 1

number 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.3fa77580d58a0ea441bf3af0a5b8b0b819f489a0068f1189a8ecca25c90f3227.generated.txt)

[root](#folder-code-parse) [core](#folder-code-parse-core)

## resolvers

A **concern** on the **infrastructure** layer holding **2** files, **25** lines of code, **4** definitions and **0** call edges.

### Stats

Files 2

Lines of code 25

Blank lines 4

Bytes 1142

Definitions 4

Exported 4

Callable 4

Call edges 0

isolated flow 2

leaf flow 2

Findings no anomalies

### Files

[grammar.resolver.ts](#file-code-parse-core-resolvers-grammar-resolver-ts)

- Subject: grammar
- Concern: resolver
- Layer: infrastructure
- 13 lines of code
- 3 definitions
- 0 call edges

[shell.resolver.ts](#file-code-parse-core-resolvers-shell-resolver-ts)

- Subject: shell
- Concern: resolver
- Layer: infrastructure
- 12 lines of code
- 1 definitions
- 0 call edges

[root](#folder-code-parse) [core](#folder-code-parse-core) [resolvers](#folder-code-parse-core-resolvers)

## grammar.resolver.ts

- Subject: grammar
- Concern: resolver
- Layer: infrastructure

### Stats

Files 1

Lines of code 13

Blank lines 3

Bytes 684

Definitions 3

Exported 3

Callable 3

Call edges 0

leaf flow 2

isolated flow 1

Findings no anomalies

resolveGrammarDir:10
**leaf** · `in 3` · `out 0`
calls: none
called by: [wasmFor](45-Anatomy.Code-Parse#file-code-parse-core-converters-syntax-converter-ts), [buildGrammars](45-Anatomy.Code-Parse#file-code-parse-core-coordinators-grammar-coordinator-ts), [availableLanguages](45-Anatomy.Code-Parse#file-code-parse-core-loaders-grammar-loader-ts)

grammarPath:14
**leaf** · `in 1` · `out 0`
calls: none
called by: [wasmFor](45-Anatomy.Code-Parse#file-code-parse-core-converters-syntax-converter-ts)

runtimeWasm:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 46 steps

### Syntax kinds

identifier 21

string 6

string_fragment 6

import_specifier 5

type_annotation 5

predefined_type 5

call_expression 5

arguments 5

### Once only

program 1

member_expression 1

property_identifier 1

template_string 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.e8228c34a820f5d51a1f5e5fcf969fc6209a3fa8dacb619743d6a94e3fe62547.generated.txt)

[root](#folder-code-parse) [core](#folder-code-parse-core) [resolvers](#folder-code-parse-core-resolvers)

## shell.resolver.ts

- Subject: shell
- Concern: resolver
- Layer: infrastructure

### Stats

Files 1

Lines of code 12

Blank lines 1

Bytes 458

Definitions 1

Exported 1

Callable 1

Call edges 0

isolated flow 1

Findings no anomalies

invocationFor:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 34 steps

### Syntax kinds

identifier 16

import_specifier 4

type_annotation 4

required_parameter 3

predefined_type 3

pair 3

property_identifier 3

import_statement 2

### Once only

program 1

export_statement 1

lexical_declaration 1

variable_declarator 1

function_expression 1

formal_parameters 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.c60f7f76225d298f4b6f84339e11d1757b64582a49223d8a537099b0333cfeff.generated.txt)

[root](#folder-code-parse) [core](#folder-code-parse-core)

## selectors

A **concern** on the **application** layer holding **1** file, **31** lines of code, **9** definitions and **3** call edges.

### Stats

Files 1

Lines of code 31

Blank lines 3

Bytes 985

Definitions 9

Exported 5

Callable 3

Call edges 3

isolated flow 6

entry flow 1

leaf flow 1

relay flow 1

Findings no anomalies

### Files

[syntax.selector.ts](#file-code-parse-core-selectors-syntax-selector-ts)

- Subject: syntax
- Concern: selector
- Layer: application
- 31 lines of code
- 9 definitions
- 3 call edges

[root](#folder-code-parse) [core](#folder-code-parse-core) [selectors](#folder-code-parse-core-selectors)

## syntax.selector.ts

- Subject: syntax
- Concern: selector
- Layer: application

### Stats

Files 1

Lines of code 31

Blank lines 3

Bytes 985

Definitions 9

Exported 5

Callable 3

Call edges 3

isolated flow 6

entry flow 1

leaf flow 1

relay flow 1

Findings no anomalies

walk:15
**relay** · `in 1` · `out 1`
calls: [childrenOf](45-Anatomy.Code-Parse#file-code-parse-core-selectors-syntax-selector-ts)
called by: [commentNodes](45-Anatomy.Code-Parse#file-code-parse-core-selectors-syntax-selector-ts)

childrenOf:4
**leaf** · `in 1` · `out 0`
calls: none
called by: [walk](45-Anatomy.Code-Parse#file-code-parse-core-selectors-syntax-selector-ts)

commentNodes:26
**entry** · `in 0` · `out 2`
calls: [isCommentType](45-Anatomy.Code-Parse#file-code-parse-core-predicates-syntax-predicate-ts), [walk](45-Anatomy.Code-Parse#file-code-parse-core-selectors-syntax-selector-ts)
called by: none

children:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

index:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

child:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

stack:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

node:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

found:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 110 steps

### Syntax kinds

identifier 45

type_annotation 11

lexical_declaration 9

variable_declarator 9

type_identifier 9

statement_block 9

call_expression 9

arguments 9

### Once only

program 1

for_statement 1

augmented_assignment_expression 1

null 1

function_type 1

while_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.348cc3913beaec8c58dad5a0d0f3f53df78636be81d34c80a8d9fac4694734f1.generated.txt)

[root](#folder-code-parse)

## runtime

A **container** holding **1** file, **16** lines of code, **1** definition and **0** call edges.

### Stats

Files 1

Lines of code 16

Blank lines 3

Bytes 774

Definitions 1

Exported 0

Callable 0

Call edges 0

isolated flow 1

Findings no anomalies

the folder's walk 55 steps

### Folders

[entrypoints](#folder-code-parse-runtime-entrypoints)

A **concern** on the **runtime** layer holding **1** file, **16** lines of code, **1** definition and **0** call edges.

[root](#folder-code-parse) [runtime](#folder-code-parse-runtime)

## entrypoints

A **concern** on the **runtime** layer holding **1** file, **16** lines of code, **1** definition and **0** call edges.

### Stats

Files 1

Lines of code 16

Blank lines 3

Bytes 774

Definitions 1

Exported 0

Callable 0

Call edges 0

isolated flow 1

Findings no anomalies

### Files

[grammar.entrypoint.ts](#file-code-parse-runtime-entrypoints-grammar-entrypoint-ts)

- Subject: grammar
- Concern: entrypoint
- Layer: runtime
- 16 lines of code
- 1 definitions
- 0 call edges

[root](#folder-code-parse) [runtime](#folder-code-parse-runtime) [entrypoints](#folder-code-parse-runtime-entrypoints)

## grammar.entrypoint.ts

- Subject: grammar
- Concern: entrypoint
- Layer: runtime

### Stats

Files 1

Lines of code 16

Blank lines 3

Bytes 774

Definitions 1

Exported 0

Callable 0

Call edges 0

isolated flow 1

Findings no anomalies

EXIT_FAILED:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 55 steps

### Syntax kinds

identifier 27

property_identifier 8

import_specifier 7

import_statement 6

import_clause 6

string 6

string_fragment 6

named_imports 5

### Once only

program 1

lexical_declaration 1

variable_declarator 1

number 1

object 1

array 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.efa06d074097cf9f788c010546add1c7c8f5d8e7276015d86f75dff542e53f15.generated.txt)

[root](#folder-code-parse)

## types

A **container** holding **3** files, **59** lines of code, **12** definitions and **0** call edges.

### Stats

Files 3

Lines of code 59

Blank lines 9

Bytes 1700

Definitions 12

Exported 12

Callable 0

Call edges 0

isolated flow 12

Findings no anomalies

the folder's walk 92 steps

### Files

[grammar.types.ts](#file-code-parse-types-grammar-types-ts)

- Subject: grammar
- Concern: types
- Layer: infrastructure
- 23 lines of code
- 6 definitions
- 0 call edges

[shell.types.ts](#file-code-parse-types-shell-types-ts)

- Subject: shell
- Concern: types
- Layer: infrastructure
- 4 lines of code
- 1 definitions
- 0 call edges

[syntax.types.ts](#file-code-parse-types-syntax-types-ts)

- Subject: syntax
- Concern: types
- Layer: infrastructure
- 32 lines of code
- 5 definitions
- 0 call edges

[root](#folder-code-parse) [types](#folder-code-parse-types)

## grammar.types.ts

- Subject: grammar
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 23

Blank lines 5

Bytes 695

Definitions 6

Exported 6

Callable 0

Call edges 0

isolated flow 6

Findings no anomalies

GrammarSource:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FileTypeEntry:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GrammarMeta:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BuildKind:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BuildResult:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FetchOutcome:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 29 steps

### Syntax kinds

property_signature 15

property_identifier 15

type_annotation 15

predefined_type 13

type_identifier 8

export_statement 6

interface_declaration 4

interface_body 4

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.1af5304c0b9c808929a52b4062fd178520e9db8e23568720c7247cd23c7186c0.generated.txt)

[root](#folder-code-parse) [types](#folder-code-parse-types)

## shell.types.ts

- Subject: shell
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 4

Blank lines 0

Bytes 97

Definitions 1

Exported 1

Callable 0

Call edges 0

isolated flow 1

Findings no anomalies

Invocation:1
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

readonly_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.6f7cc0b068fde260fc9dae6df017879183b958602250b0c7a1e253505725d05c.generated.txt)

[root](#folder-code-parse) [types](#folder-code-parse-types)

## syntax.types.ts

- Subject: syntax
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 32

Blank lines 4

Bytes 908

Definitions 5

Exported 5

Callable 0

Call edges 0

isolated flow 5

Findings no anomalies

CstNode:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RawNode:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ParseLogger:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CodeParseOptions:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ParseAttempt:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 59 steps

### Syntax kinds

type_annotation 32

property_signature 26

property_identifier 26

predefined_type 26

type_identifier 10

function_type 6

formal_parameters 6

identifier 6

### Once only

program 1

parenthesized_type 1

optional_parameter 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.c8f7c195ae272112974f6ed3dee2307ef2f37a6eba9eb7d788bb8e07ae239cea.generated.txt)

---

[Canonical Write](44-Anatomy.Canonical-Write) · [Content Fingerprint](46-Anatomy.Content-Fingerprint)

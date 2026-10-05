# Bane's Lab Deploy — Anatomy — Bane's Lab

> A member holding 46 files, 3122 lines of code, 780 definitions and 205 call edges.

Canonical: https://banes-lab.com/anatomy/deploy

# The Anatomy

Source trees, walks and definitions

# Bane's Lab Deploy

[View on GitHub](https://github.com/Varietyz/Disciplined-AI-Software-Development/tree/main/infrastructure/banes-lab.deploy)

## Files

- [root](#folder-deploy)

- [configuration](#folder-deploy-configuration)

- [constants](#folder-deploy-configuration-constants)

- [deployment.constants.ts](#file-deploy-configuration-constants-deployment-constants-ts)
- [discord.constants.ts](#file-deploy-configuration-constants-discord-constants-ts)
- [nginx.constants.ts](#file-deploy-configuration-constants-nginx-constants-ts)
- [ssh.constants.ts](#file-deploy-configuration-constants-ssh-constants-ts)
- [strings](#folder-deploy-configuration-strings)

- [deployment.strings.ts](#file-deploy-configuration-strings-deployment-strings-ts)
- [nginx.strings.ts](#file-deploy-configuration-strings-nginx-strings-ts)
- [notification.strings.ts](#file-deploy-configuration-strings-notification-strings-ts)
- [core](#folder-deploy-core)

- [adapters](#folder-deploy-core-adapters)

- [package.adapter.ts](#file-deploy-core-adapters-package-adapter-ts)
- [release.adapter.ts](#file-deploy-core-adapters-release-adapter-ts)
- [server.adapter.ts](#file-deploy-core-adapters-server-adapter-ts)
- [shell.adapter.ts](#file-deploy-core-adapters-shell-adapter-ts)
- [site.adapter.ts](#file-deploy-core-adapters-site-adapter-ts)
- [webhook.adapter.ts](#file-deploy-core-adapters-webhook-adapter-ts)
- [converters](#folder-deploy-core-converters)

- [catalog.converter.ts](#file-deploy-core-converters-catalog-converter-ts)
- [failure.converter.ts](#file-deploy-core-converters-failure-converter-ts)
- [index.converter.ts](#file-deploy-core-converters-index-converter-ts)
- [markdown.converter.ts](#file-deploy-core-converters-markdown-converter-ts)
- [nginx.converter.ts](#file-deploy-core-converters-nginx-converter-ts)
- [text.converter.ts](#file-deploy-core-converters-text-converter-ts)
- [formatters](#folder-deploy-core-formatters)

- [journal.formatter.ts](#file-deploy-core-formatters-journal-formatter-ts)
- [loaders](#folder-deploy-core-loaders)

- [environment.loader.ts](#file-deploy-core-loaders-environment-loader-ts)
- [pipelines](#folder-deploy-core-pipelines)

- [setup.pipeline.ts](#file-deploy-core-pipelines-setup-pipeline-ts)
- [probes](#folder-deploy-core-probes)

- [system.probe.ts](#file-deploy-core-probes-system-probe-ts)
- [vcs.probe.ts](#file-deploy-core-probes-vcs-probe-ts)
- [reporters](#folder-deploy-core-reporters)

- [deployment.reporter.ts](#file-deploy-core-reporters-deployment-reporter-ts)
- [journal.reporter.ts](#file-deploy-core-reporters-journal-reporter-ts)
- [nginx.reporter.ts](#file-deploy-core-reporters-nginx-reporter-ts)
- [notification.reporter.ts](#file-deploy-core-reporters-notification-reporter-ts)
- [steps](#folder-deploy-core-steps)

- [backup.step.ts](#file-deploy-core-steps-backup-step-ts)
- [build.step.ts](#file-deploy-core-steps-build-step-ts)
- [nginx.step.ts](#file-deploy-core-steps-nginx-step-ts)
- [probe.step.ts](#file-deploy-core-steps-probe-step-ts)
- [recovery.step.ts](#file-deploy-core-steps-recovery-step-ts)
- [release.step.ts](#file-deploy-core-steps-release-step-ts)
- [remote.step.ts](#file-deploy-core-steps-remote-step-ts)
- [setup.step.ts](#file-deploy-core-steps-setup-step-ts)
- [site.step.ts](#file-deploy-core-steps-site-step-ts)
- [runtime](#folder-deploy-runtime)

- [entrypoints](#folder-deploy-runtime-entrypoints)

- [deployment.entrypoint.ts](#file-deploy-runtime-entrypoints-deployment-entrypoint-ts)
- [nginx.entrypoint.ts](#file-deploy-runtime-entrypoints-nginx-entrypoint-ts)
- [types](#folder-deploy-types)

- [deployment.types.ts](#file-deploy-types-deployment-types-ts)
- [discord.types.ts](#file-deploy-types-discord-types-ts)
- [_manifest.json](#file-deploy-manifest-json)
- [package.json](#file-deploy-package-json)
- [README.md](#file-deploy-readme-md)
- [tsconfig.json](#file-deploy-tsconfig-json)
- [tsconfig.base.json](#file-deploy-tsconfig-base-json)

## root

A **member** holding **46** files, **3122** lines of code, **780** definitions and **205** call edges.

### Stats

Files 46

Lines of code 3122

Blank lines 556

Bytes 129298

Definitions 780

Exported 540

Callable 191

Call edges 205

isolated flow 638

leaf flow 60

entry flow 46

relay flow 36

Findings no anomalies

### Folders

[configuration](#folder-deploy-configuration)

A **container** holding **7** files, **314** lines of code, **272** definitions and **0** call edges.

[core](#folder-deploy-core)

A **container** holding **30** files, **2159** lines of code, **441** definitions and **171** call edges.

[runtime](#folder-deploy-runtime)

A **container** holding **2** files, **221** lines of code, **30** definitions and **34** call edges.

[types](#folder-deploy-types)

A **container** holding **2** files, **185** lines of code, **37** definitions and **0** call edges.

### Files

[_manifest.json](#file-deploy-manifest-json)

- outside the naming grammar
- 82 lines of code
- 0 definitions
- 0 call edges

[package.json](#file-deploy-package-json)

- outside the naming grammar
- 31 lines of code
- 0 definitions
- 0 call edges

[README.md](#file-deploy-readme-md)

- outside the naming grammar
- generated on build
- boundary document
- 77 lines of code
- 0 definitions
- 0 call edges

[tsconfig.json](#file-deploy-tsconfig-json)

- outside the naming grammar
- 17 lines of code
- 0 definitions
- 0 call edges

[tsconfig.base.json](#file-deploy-tsconfig-base-json)

- outside the naming grammar
- inherited from above the member
- 36 lines of code
- 0 definitions
- 0 call edges

[root](#folder-deploy)

## _manifest.json

- outside the naming grammar

### Stats

Files 1

Lines of code 82

Blank lines 0

Bytes 5015

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.2c7a0f7b4851d286134ba39f7628d25281124ca5aa8d5bfc7f064d608712c643.generated.txt)

[root](#folder-deploy)

## package.json

- outside the naming grammar

### Stats

Files 1

Lines of code 31

Blank lines 0

Bytes 1059

Definitions 0

Exported 0

Callable 0

Call edges 0

Flow classes none found

Findings no anomalies

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.9aa3a628e419919556f7e310c7f21fab3f01511cc3d76e6df06fb69820a5cabe.generated.txt)

[root](#folder-deploy)

## README.md

- outside the naming grammar
- generated on build
- boundary document

### Stats

Files 1

Lines of code 77

Blank lines 52

Bytes 4782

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

bare-path:31
**conventions** · path in prose must be a code span — expected: `_code.info.generated/mermaid-charts.generated.md`

The source is served as text at [the document](https://banes-lab.com/static/source/generated/source.566f97bccbc6b9835cdba367f4c8d6ff858f02431370fda36da5e1c391ec45ee.generated.txt)

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.566f97bccbc6b9835cdba367f4c8d6ff858f02431370fda36da5e1c391ec45ee.generated.txt)

[root](#folder-deploy)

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

[root](#folder-deploy)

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

[root](#folder-deploy)

## configuration

A **container** holding **7** files, **314** lines of code, **272** definitions and **0** call edges.

### Stats

Files 7

Lines of code 314

Blank lines 268

Bytes 17521

Definitions 272

Exported 267

Callable 3

Call edges 0

isolated flow 269

leaf flow 3

Findings no anomalies

the folder's walk 929 steps

### Folders

[constants](#folder-deploy-configuration-constants)

A **concern** on the **infrastructure** layer holding **4** files, **144** lines of code, **112** definitions and **0** call edges.

[strings](#folder-deploy-configuration-strings)

A **concern** on the **product** layer holding **3** files, **170** lines of code, **160** definitions and **0** call edges.

[root](#folder-deploy) [configuration](#folder-deploy-configuration)

## constants

A **concern** on the **infrastructure** layer holding **4** files, **144** lines of code, **112** definitions and **0** call edges.

### Stats

Files 4

Lines of code 144

Blank lines 110

Bytes 7420

Definitions 112

Exported 107

Callable 0

Call edges 0

isolated flow 112

Findings no anomalies

### Files

[deployment.constants.ts](#file-deploy-configuration-constants-deployment-constants-ts)

- Subject: deployment
- Concern: constants
- Layer: infrastructure
- 48 lines of code
- 40 definitions
- 0 call edges

[discord.constants.ts](#file-deploy-configuration-constants-discord-constants-ts)

- Subject: discord
- Concern: constants
- Layer: infrastructure
- 11 lines of code
- 11 definitions
- 0 call edges

[nginx.constants.ts](#file-deploy-configuration-constants-nginx-constants-ts)

- Subject: nginx
- Concern: constants
- Layer: infrastructure
- 84 lines of code
- 60 definitions
- 0 call edges

[ssh.constants.ts](#file-deploy-configuration-constants-ssh-constants-ts)

- Subject: ssh
- Concern: constants
- Layer: infrastructure
- 1 lines of code
- 1 definitions
- 0 call edges

[root](#folder-deploy) [configuration](#folder-deploy-configuration) [constants](#folder-deploy-configuration-constants)

## deployment.constants.ts

- Subject: deployment
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 48

Blank lines 40

Bytes 2121

Definitions 40

Exported 40

Callable 0

Call edges 0

isolated flow 40

Findings no anomalies

REMOTE_ROOT:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REMOTE_SITE:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REMOTE_STAGING:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BACKUP_RETENTION:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SITE_ARCHIVE:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ARCHIVE_BINARY:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BUILD_BINARY:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BUILD_ARGUMENTS:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ARCHIVE_TEMPORARY_PREFIX:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PROBE_TIMEOUT_MS:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BACKUP_PREFIX:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ARCHIVE_SUFFIX:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

THUMBNAIL_URL:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MONITORING:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MS_PER_SECOND:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BYTES_PER_MB:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BYTES_PER_GB:42
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SECONDS_PER_HOUR:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SECONDS_PER_DAY:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

STEP_SUMMARY_LIMIT:48
**isolated** · `in 0` · `out 0`
calls: none
called by: none

COMMIT_MESSAGE_LIMIT:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ELLIPSIS:52
**isolated** · `in 0` · `out 0`
calls: none
called by: none

STAMP_SEPARATOR:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

STAMP_LENGTH:56
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PATH_SEPARATOR:58
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LINE_BREAK:60
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DECIMALS:62
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PROGRESS_BAR_WIDTH:64
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PROGRESS_REDRAW_MS:66
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PROGRESS_LOG_STEP:68
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PROGRESS_JOURNAL_STEP:70
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PERCENT:72
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BAR_FILLED:74
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BAR_EMPTY:76
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CARRIAGE_RETURN:78
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CLEAR_LINE:80
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SECONDS_PER_MINUTE:82
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CLOCK_SEPARATOR:84
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CLOCK_PAD:86
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CLOCK_FILL:88
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 128 steps

### Syntax kinds

identifier 46

export_statement 40

lexical_declaration 40

variable_declarator 40

string 33

string_fragment 33

number 18

array 7

### Once only

program 1

binary_expression 1

parenthesized_type 1

tuple_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.ff68bcb3b8c297873dbf676fde62cb0fcf85d36a69c9730dcee9151a68ef6a5a.generated.txt)

[root](#folder-deploy) [configuration](#folder-deploy-configuration) [constants](#folder-deploy-configuration-constants)

## discord.constants.ts

- Subject: discord
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 11

Blank lines 10

Bytes 500

Definitions 11

Exported 11

Callable 0

Call edges 0

isolated flow 11

Findings no anomalies

SUCCESS_COLOR:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ERROR_COLOR:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

INFO_COLOR:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NGINX_COLOR:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

UPDATES_ROLE:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PAYLOAD_FIELD:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ATTACHMENT_FIELD:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ATTACHMENT_TYPE:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FIELD_VALUE_LIMIT:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FAILURE_ATTACHMENT:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

JSON_TYPE:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 33 steps

### Syntax kinds

export_statement 11

lexical_declaration 11

variable_declarator 11

identifier 11

string 6

string_fragment 6

number 5

program 1

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.3348cc1b9a1aa050eaaec7723f629410b6aa0ab0d21363313b29706ecae2202e.generated.txt)

[root](#folder-deploy) [configuration](#folder-deploy-configuration) [constants](#folder-deploy-configuration-constants)

## nginx.constants.ts

- Subject: nginx
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 84

Blank lines 60

Bytes 4765

Definitions 60

Exported 55

Callable 0

Call edges 0

isolated flow 60

Findings no anomalies

NGINX_PARENT:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NGINX_FOLDER:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NGINX_ROOT:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MAIN_CONFIG:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SITES_FOLDER:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SITE_NAME:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SCRIPTS_FOLDER:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REMOTE_SCRIPTS:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SCRIPT_SOURCE_EXTENSION:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NAME_SEPARATOR:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SCRIPT_TARGET_EXTENSION:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NODE_PROTOCOL:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SCRIPT_STAGING_PREFIX:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REMOTE_SITE_CONFIG:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SITE_LINK:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FULL_ARCHIVE:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REMOTE_FULL_ARCHIVE:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SETUP_STAGING:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FULL_BACKUP_PREFIX:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CONFIG_BACKUP_SUFFIX:42
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BACKUP_MARKER:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FILE_TEST_COMMAND:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REMOVE_FILE_COMMAND:48
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PREVIEW_LENGTH:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TEST_COMMAND:52
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ERROR_LOG_DIRECTIVE:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LOG_SIZE_COMMAND:56
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LOG_TAIL_COMMAND:58
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RELOAD_COMMAND:60
**isolated** · `in 0` · `out 0`
calls: none
called by: none

STATUS_COMMAND:62
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SERVICE_ENABLE_COMMAND:64
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ACTIVE_STATUS:66
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CONFIG_MODE:68
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CONFIG_OWNER:70
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NGINX_SOURCE:72
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NGINX_PACKAGE:79
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MODULE_PACKAGES:81
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PACKAGE_SOURCES:83
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SOURCE_MODULES:88
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BUILD_PACKAGES:98
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MODULES_FOLDER:100
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BUILD_MARKER_SUFFIX:102
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PREVIOUS_SUFFIX:104
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MODULE_LOADERS:106
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CODENAME_COMMAND:114
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ARCHITECTURE_COMMAND:116
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PACKAGE_STATUS_COMMAND:118
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PACKAGE_VERSION_FIELD:120
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PACKAGE_STATUS_FIELD:122
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CONFIGURED_STATUS:124
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PACKAGE_LOCK_SECONDS:126
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PACKAGE_LOCK_WAIT:128
**isolated** · `in 0` · `out 0`
calls: none
called by: none

APT:130
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PACKAGE_INDEX_COMMAND:132
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PACKAGE_INSTALL_COMMAND:134
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PACKAGE_REVERT_COMMAND:136
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PACKAGE_REMOVE_COMMAND:138
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PULL_COMMANDS:140
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PULL_FULL_COMMANDS:142
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PUSH_COMMANDS:144
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 236 steps

### Syntax kinds

identifier 87

string_fragment 85

string 68

lexical_declaration 60

variable_declarator 60

export_statement 55

template_substitution 20

property_identifier 18

### Once only

program 1

intersection_type 1

object_type 1

property_signature 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.00f67f4ee0087804cf8a0416cf32a581ee5facc1cfae013bfac9d1323cb5e51a.generated.txt)

[root](#folder-deploy) [configuration](#folder-deploy-configuration) [constants](#folder-deploy-configuration-constants)

## ssh.constants.ts

- Subject: ssh
- Concern: constants
- Layer: infrastructure

### Stats

Files 1

Lines of code 1

Blank lines 0

Bytes 34

Definitions 1

Exported 1

Callable 0

Call edges 0

isolated flow 1

Findings no anomalies

SSH_FOLDER:1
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

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.8ba965098c83fffd910abc415cab8828fad86970270e4ad747a45245a06f85bd.generated.txt)

[root](#folder-deploy) [configuration](#folder-deploy-configuration)

## strings

A **concern** on the **product** layer holding **3** files, **170** lines of code, **160** definitions and **0** call edges.

### Stats

Files 3

Lines of code 170

Blank lines 158

Bytes 10101

Definitions 160

Exported 160

Callable 3

Call edges 0

isolated flow 157

leaf flow 3

Findings no anomalies

### Files

[deployment.strings.ts](#file-deploy-configuration-strings-deployment-strings-ts)

- Subject: deployment
- Concern: strings
- Layer: product
- 79 lines of code
- 70 definitions
- 0 call edges

[nginx.strings.ts](#file-deploy-configuration-strings-nginx-strings-ts)

- Subject: nginx
- Concern: strings
- Layer: product
- 41 lines of code
- 40 definitions
- 0 call edges

[notification.strings.ts](#file-deploy-configuration-strings-notification-strings-ts)

- Subject: notification
- Concern: strings
- Layer: product
- 50 lines of code
- 50 definitions
- 0 call edges

[root](#folder-deploy) [configuration](#folder-deploy-configuration) [strings](#folder-deploy-configuration-strings)

## deployment.strings.ts

- Subject: deployment
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 79

Blank lines 70

Bytes 4696

Definitions 70

Exported 70

Callable 3

Call edges 0

isolated flow 67

leaf flow 3

Findings no anomalies

unpackFailed:47
**leaf** · `in 1` · `out 0`
calls: none
called by: [uploadSite](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-release-step-ts)

transferLine:61
**leaf** · `in 1` · `out 0`
calls: none
called by: [transferLineOf](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-formatters-journal-formatter-ts)

buildEnded:103
**leaf** · `in 1` · `out 0`
calls: none
called by: [buildSite](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-site-step-ts)

DEPLOY_START:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CONNECTING:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CONNECTED:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BUILDING:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BUILT:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BACKING_UP:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BACKED_UP:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DOWNLOADING_BACKUP:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BACKUP_SAVED:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REMOTE_BACKUP_REMOVED:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PRUNING:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BACKUP_REMOVED:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PRUNED:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ROOT_PRUNING:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ROOT_CLEAN:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

STALE_REMOVED:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ROOT_PRUNED:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

UPLOADING:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FILES_FOUND:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PACKING:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PACKED:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

UNPACKING:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

UPLOAD_LABEL:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DOWNLOAD_LABEL:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REUPLOAD_LABEL:55
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ARCHIVE_UNIT:57
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TIME_UNKNOWN:59
**isolated** · `in 0` · `out 0`
calls: none
called by: none

UPLOAD_DONE:65
**isolated** · `in 0` · `out 0`
calls: none
called by: none

UPLOAD_INCOMPLETE:67
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ROLLING_BACK:69
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REUPLOADING:71
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EXTRACTING:73
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ROLLED_BACK:75
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ROLLBACK_FAILED:77
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SUMMARY_TITLE:79
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SUMMARY_FILES:81
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SUMMARY_SIZE:83
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SUMMARY_DURATION:85
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SUMMARY_BACKUP:87
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DEPLOY_DONE:89
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DEPLOY_FAILED:91
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FATAL:93
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NOTIFYING:95
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NOTIFIED:97
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NOTIFY_FAILED:99
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BUILD_FAILED:101
**isolated** · `in 0` · `out 0`
calls: none
called by: none

VALIDATING_SITE:107
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SITE_VALID:109
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SITE_INVALID:111
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PROBING_SITE:113
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PROBE_PASSED:115
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PROBE_FAILED:117
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PROBE_ANSWERED:119
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PROBE_INSTEAD:121
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PROBE_STALE:123
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PROBE_LOGGED:125
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PROBE_LOG_UNREADABLE:127
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PROBE_NO_RECORD:129
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ERROR_LOG_MISSING:131
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SECONDS_SUFFIX:134
**isolated** · `in 0` · `out 0`
calls: none
called by: none

UPLOAD_OF:136
**isolated** · `in 0` · `out 0`
calls: none
called by: none

UPLOADED_SUFFIX:138
**isolated** · `in 0` · `out 0`
calls: none
called by: none

UPLOAD_FAILURES:140
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NO_STATS:142
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NOT_AVAILABLE:144
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NOT_CONNECTED:146
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ARCHIVE_FAILED:148
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 259 steps

### Syntax kinds

identifier 94

string_fragment 84

export_statement 70

lexical_declaration 70

variable_declarator 70

string 68

template_substitution 14

member_expression 11

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

type_identifier 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.72189c20561fa18cf0d3c1c7828faa4993c48d34c7345337e9390a64ef44adc2.generated.txt)

[root](#folder-deploy) [configuration](#folder-deploy-configuration) [strings](#folder-deploy-configuration-strings)

## nginx.strings.ts

- Subject: nginx
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 41

Blank lines 39

Bytes 3065

Definitions 40

Exported 40

Callable 0

Call edges 0

isolated flow 40

Findings no anomalies

PULL_START:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PULL_FULL_START:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PUSH_START:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RESTORING:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RESTORED:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RESTORE_TEST_FAILED:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CONFIG_DOWNLOADING:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CONFIG_SAVED:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FULL_ARCHIVE_CREATED:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FULL_ARCHIVE_SAVED:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FULL_ARCHIVE_CLEANED:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

UPLOADING_CONFIGS:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CONFIG_UPLOADED:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LOCAL_NGINX_MISSING:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TESTING:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TEST_PASSED:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TEST_FAILED:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RELOADING:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RELOADED:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RELOAD_FAILED:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

VERIFYING:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RUNNING:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NOT_RUNNING:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SYNC_DONE:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SYNC_FAILED:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LOCAL_BACKUP_LABEL:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SERVER_CHECKING:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SERVER_CURRENT:55
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SERVER_READY:57
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PACKAGES_INSTALLING:59
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PACKAGE_UNAVAILABLE:61
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PACKAGE_INSTALL_FAILED:63
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PACKAGE_REVERT_UNAVAILABLE:65
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PACKAGES_REVERTING:68
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PACKAGES_REVERTED:70
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PACKAGE_REVERT_FAILED:72
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MODULE_BUILDING:74
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MODULE_BUILD_FAILED:76
**isolated** · `in 0` · `out 0`
calls: none
called by: none

INDEX_FETCH_FAILED:78
**isolated** · `in 0` · `out 0`
calls: none
called by: none

USAGE:80
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 120 steps

### Syntax kinds

export_statement 40

lexical_declaration 40

variable_declarator 40

identifier 40

string 40

string_fragment 40

program 1

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.5b74d194510b8984d0c8362bd8df83f3f22e99cc41e6914ae2abba46ac2efb4a.generated.txt)

[root](#folder-deploy) [configuration](#folder-deploy-configuration) [strings](#folder-deploy-configuration-strings)

## notification.strings.ts

- Subject: notification
- Concern: strings
- Layer: product

### Stats

Files 1

Lines of code 50

Blank lines 49

Bytes 2340

Definitions 50

Exported 50

Callable 0

Call edges 0

isolated flow 50

Findings no anomalies

DEPLOY_SUCCESS_TITLE:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DEPLOY_FAILURE_TITLE:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PULL_SUCCESS_TITLE:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PULL_FAILURE_TITLE:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PUSH_SUCCESS_TITLE:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PUSH_FAILURE_TITLE:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BACKUP_FIELD:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DURATION_FIELD:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FINISHED_FIELD:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FAILED_AT_FIELD:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SITE_FIELD:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SUMMARY_FIELD:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

STEPS_FIELD:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

VCS_FIELD:27
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SYSTEM_FIELD:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MONITORING_FIELD:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ERROR_FIELD:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FAILURE_ATTACHED:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

OPERATION_FIELD:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LOCAL_FILE_FIELD:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SOURCE_FIELD:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

VALIDATION_FIELD:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RELOAD_FIELD:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PREVIEW_FIELD:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ROLLBACK_FIELD:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ROLLBACK_ATTEMPTED:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TEST_PASSED_VALUE:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

RELOADED_VALUE:55
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FILES_LABEL:57
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SIZE_LABEL:59
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BRANCH_LABEL:61
**isolated** · `in 0` · `out 0`
calls: none
called by: none

COMMIT_LABEL:63
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MESSAGE_LABEL:65
**isolated** · `in 0` · `out 0`
calls: none
called by: none

AUTHOR_LABEL:67
**isolated** · `in 0` · `out 0`
calls: none
called by: none

STATUS_LABEL:69
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DIRTY_VALUE:71
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NO_VCS:73
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REASON_SEPARATOR:75
**isolated** · `in 0` · `out 0`
calls: none
called by: none

OS_LABEL:77
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NODE_LABEL:79
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CPU_LABEL:81
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MEMORY_LABEL:83
**isolated** · `in 0` · `out 0`
calls: none
called by: none

UPTIME_LABEL:85
**isolated** · `in 0` · `out 0`
calls: none
called by: none

UNKNOWN:87
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GIGABYTE:89
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MEGABYTE:91
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DAY_SUFFIX:93
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HOUR_SUFFIX:95
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CORES_SUFFIX:97
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NGINX_ATTACHMENT:99
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 150 steps

### Syntax kinds

export_statement 50

lexical_declaration 50

variable_declarator 50

identifier 50

string 50

string_fragment 50

program 1

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.af29b6b77f09f5ec6922494072f141b3bf946394efd7b4285e23260480c8d48b.generated.txt)

[root](#folder-deploy)

## core

A **container** holding **30** files, **2159** lines of code, **441** definitions and **171** call edges.

### Stats

Files 30

Lines of code 2159

Blank lines 190

Bytes 84816

Definitions 441

Exported 236

Callable 181

Call edges 171

isolated flow 309

leaf flow 56

entry flow 44

relay flow 32

Findings no anomalies

### Folders

[adapters](#folder-deploy-core-adapters)

A **concern** on the **infrastructure** layer holding **6** files, **152** lines of code, **33** definitions and **8** call edges.

[converters](#folder-deploy-core-converters)

A **concern** on the **processing** layer holding **6** files, **335** lines of code, **103** definitions and **13** call edges.

[formatters](#folder-deploy-core-formatters)

A **concern** on the **processing** layer holding **1** file, **37** lines of code, **9** definitions and **6** call edges.

[loaders](#folder-deploy-core-loaders)

A **concern** on the **infrastructure** layer holding **1** file, **12** lines of code, **1** definition and **5** call edges.

[pipelines](#folder-deploy-core-pipelines)

A **concern** on the **processing** layer holding **1** file, **151** lines of code, **36** definitions and **14** call edges.

[probes](#folder-deploy-core-probes)

A **concern** on the **operations** layer holding **2** files, **91** lines of code, **18** definitions and **8** call edges.

[reporters](#folder-deploy-core-reporters)

A **concern** on the **operations** layer holding **4** files, **378** lines of code, **56** definitions and **69** call edges.

[steps](#folder-deploy-core-steps)

A **concern** on the **application** layer holding **9** files, **1003** lines of code, **185** definitions and **48** call edges.

[root](#folder-deploy) [core](#folder-deploy-core)

## adapters

A **concern** on the **infrastructure** layer holding **6** files, **152** lines of code, **33** definitions and **8** call edges.

### Stats

Files 6

Lines of code 152

Blank lines 15

Bytes 6626

Definitions 33

Exported 23

Callable 15

Call edges 8

isolated flow 23

leaf flow 6

entry flow 4

Findings no anomalies

the folder's walk 617 steps

### Files

[package.adapter.ts](#file-deploy-core-adapters-package-adapter-ts)

- Subject: package
- Concern: adapter
- Layer: infrastructure
- 8 lines of code
- 2 definitions
- 0 call edges

[release.adapter.ts](#file-deploy-core-adapters-release-adapter-ts)

- Subject: release
- Concern: adapter
- Layer: infrastructure
- 25 lines of code
- 4 definitions
- 0 call edges

[server.adapter.ts](#file-deploy-core-adapters-server-adapter-ts)

- Subject: server
- Concern: adapter
- Layer: infrastructure
- 23 lines of code
- 5 definitions
- 0 call edges

[shell.adapter.ts](#file-deploy-core-adapters-shell-adapter-ts)

- Subject: shell
- Concern: adapter
- Layer: infrastructure
- 59 lines of code
- 8 definitions
- 6 call edges

[site.adapter.ts](#file-deploy-core-adapters-site-adapter-ts)

- Subject: site
- Concern: adapter
- Layer: infrastructure
- 9 lines of code
- 5 definitions
- 0 call edges

[webhook.adapter.ts](#file-deploy-core-adapters-webhook-adapter-ts)

- Subject: webhook
- Concern: adapter
- Layer: infrastructure
- 28 lines of code
- 9 definitions
- 2 call edges

[root](#folder-deploy) [core](#folder-deploy-core) [adapters](#folder-deploy-core-adapters)

## package.adapter.ts

- Subject: package
- Concern: adapter
- Layer: infrastructure

### Stats

Files 1

Lines of code 8

Blank lines 1

Bytes 343

Definitions 2

Exported 2

Callable 1

Call edges 0

isolated flow 2

Findings no anomalies

fetchIndex:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

response:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 31 steps

### Syntax kinds

identifier 14

arguments 4

call_expression 3

member_expression 3

property_identifier 3

template_substitution 3

string_fragment 2

lexical_declaration 2

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

string 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.9311d2890eaa9464c04c0f3b95bddfddcd209c1cc97d1b6ffe1a2db5c266007d.generated.txt)

[root](#folder-deploy) [core](#folder-deploy-core) [adapters](#folder-deploy-core-adapters)

## release.adapter.ts

- Subject: release
- Concern: adapter
- Layer: infrastructure

### Stats

Files 1

Lines of code 25

Blank lines 2

Bytes 1114

Definitions 4

Exported 4

Callable 2

Call edges 0

isolated flow 3

leaf flow 1

Findings no anomalies

packFolder:6
**leaf** · `in 1` · `out 0`
calls: none
called by: [uploadSite](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-release-step-ts)

args:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

buildRelease:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

child:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 103 steps

### Syntax kinds

identifier 47

arguments 11

string 10

string_fragment 10

required_parameter 10

call_expression 9

import_specifier 8

statement_block 7

### Once only

program 1

await_expression 1

if_statement 1

parenthesized_expression 1

binary_expression 1

spread_element 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.88bee91c3babc0ae47abbe0dffd3c3b4a5a2ab29b9e72614a723d2a1b6c7d670.generated.txt)

[root](#folder-deploy) [core](#folder-deploy-core) [adapters](#folder-deploy-core-adapters)

## server.adapter.ts

- Subject: server
- Concern: adapter
- Layer: infrastructure

### Stats

Files 1

Lines of code 23

Blank lines 2

Bytes 1037

Definitions 5

Exported 5

Callable 2

Call edges 0

isolated flow 5

Findings no anomalies

logSize:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

loggedSince:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

size:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

from:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

result:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 103 steps

### Syntax kinds

identifier 48

arguments 10

member_expression 9

property_identifier 9

call_expression 8

binary_expression 8

lexical_declaration 7

variable_declarator 7

### Once only

program 1

unary_expression 1

ternary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.5a13604469c8915219527a0f7a82e7da40566939d4a3a373fc1735d77e2ea3fe.generated.txt)

[root](#folder-deploy) [core](#folder-deploy-core) [adapters](#folder-deploy-core-adapters)

## shell.adapter.ts

- Subject: shell
- Concern: adapter
- Layer: infrastructure

### Stats

Files 1

Lines of code 59

Blank lines 3

Bytes 2166

Definitions 8

Exported 6

Callable 5

Call edges 6

isolated flow 3

leaf flow 3

entry flow 2

Findings no anomalies

guard:26
**leaf** · `in 3` · `out 0`
calls: none
called by: [createShell](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-adapters-shell-adapter-ts), [createShell](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-adapters-shell-adapter-ts), [createShell](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-adapters-shell-adapter-ts)

transferOf:9
**leaf** · `in 2` · `out 0`
calls: none
called by: [createShell](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-adapters-shell-adapter-ts), [createShell](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-adapters-shell-adapter-ts)

privateKey:19
**leaf** · `in 1` · `out 0`
calls: none
called by: [connect](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-adapters-shell-adapter-ts)

createShell:23
**entry** · `in 0` · `out 5`
calls: [guard](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-adapters-shell-adapter-ts), [guard](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-adapters-shell-adapter-ts), [guard](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-adapters-shell-adapter-ts), [transferOf](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-adapters-shell-adapter-ts), [transferOf](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-adapters-shell-adapter-ts)
called by: none

connect:31
**entry** · `in 0` · `out 1`
calls: [privateKey](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-adapters-shell-adapter-ts)
called by: none

ssh:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

connected:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

result:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 185 steps

### Syntax kinds

identifier 78

property_identifier 25

arguments 17

call_expression 15

required_parameter 13

member_expression 13

statement_block 12

pair 12

### Once only

program 1

export_statement 1

unary_expression 1

throw_statement 1

generic_type 1

type_arguments 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.bb4beae046a7c65106d69314578bbd72ee3ee9e4e7f2bfbfb0eb87539983903b.generated.txt)

[root](#folder-deploy) [core](#folder-deploy-core) [adapters](#folder-deploy-core-adapters)

## site.adapter.ts

- Subject: site
- Concern: adapter
- Layer: infrastructure

### Stats

Files 1

Lines of code 9

Blank lines 2

Bytes 600

Definitions 5

Exported 3

Callable 1

Call edges 0

isolated flow 5

Findings no anomalies

BODY_METHOD:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TYPE_HEADER:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fetchProbe:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

response:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

body:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 54 steps

### Syntax kinds

identifier 20

property_identifier 9

string 7

string_fragment 5

lexical_declaration 5

variable_declarator 5

member_expression 5

call_expression 4

### Once only

program 1

export_statement 1

function_expression 1

formal_parameters 1

generic_type 1

type_arguments 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.e1845e5d64f48d2805b35b9c3f2865b05b083cc55880fe16ec1d0cde0fa260e6.generated.txt)

[root](#folder-deploy) [core](#folder-deploy-core) [adapters](#folder-deploy-core-adapters)

## webhook.adapter.ts

- Subject: webhook
- Concern: adapter
- Layer: infrastructure

### Stats

Files 1

Lines of code 28

Blank lines 5

Bytes 1366

Definitions 9

Exported 3

Callable 4

Call edges 2

isolated flow 5

entry flow 2

leaf flow 2

Findings no anomalies

payloadOf:12
**leaf** · `in 2` · `out 0`
calls: none
called by: [formRequest](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-adapters-webhook-adapter-ts), [jsonRequest](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-adapters-webhook-adapter-ts)

postWebhook:27
**leaf** · `in 1` · `out 0`
calls: none
called by: [notify](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-notification-reporter-ts)

jsonRequest:16
**entry** · `in 0` · `out 1`
calls: [payloadOf](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-adapters-webhook-adapter-ts)
called by: none

formRequest:20
**entry** · `in 0` · `out 1`
calls: [payloadOf](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-adapters-webhook-adapter-ts)
called by: none

CONTENT_TYPE:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

METHOD:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

form:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

request:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

response:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 141 steps

### Syntax kinds

identifier 61

property_identifier 20

member_expression 12

arguments 12

type_annotation 10

lexical_declaration 9

variable_declarator 9

call_expression 9

### Once only

program 1

computed_property_name 1

export_statement 1

generic_type 1

type_arguments 1

ternary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.6105415db69909b4b99048d718c5d3d0d7f4dab2682f093bce233424096125d8.generated.txt)

[root](#folder-deploy) [core](#folder-deploy-core)

## converters

A **concern** on the **processing** layer holding **6** files, **335** lines of code, **103** definitions and **13** call edges.

### Stats

Files 6

Lines of code 335

Blank lines 46

Bytes 13574

Definitions 103

Exported 53

Callable 43

Call edges 13

isolated flow 74

leaf flow 22

entry flow 5

relay flow 2

Findings no anomalies

the folder's walk 1421 steps

### Files

[catalog.converter.ts](#file-deploy-core-converters-catalog-converter-ts)

- Subject: catalog
- Concern: converter
- Layer: processing
- 51 lines of code
- 22 definitions
- 7 call edges

[failure.converter.ts](#file-deploy-core-converters-failure-converter-ts)

- Subject: failure
- Concern: converter
- Layer: processing
- 3 lines of code
- 1 definitions
- 0 call edges

[index.converter.ts](#file-deploy-core-converters-index-converter-ts)

- Subject: index
- Concern: converter
- Layer: processing
- 155 lines of code
- 45 definitions
- 6 call edges

[markdown.converter.ts](#file-deploy-core-converters-markdown-converter-ts)

- Subject: markdown
- Concern: converter
- Layer: processing
- 26 lines of code
- 11 definitions
- 0 call edges

[nginx.converter.ts](#file-deploy-core-converters-nginx-converter-ts)

- Subject: nginx
- Concern: converter
- Layer: processing
- 56 lines of code
- 12 definitions
- 0 call edges

[text.converter.ts](#file-deploy-core-converters-text-converter-ts)

- Subject: text
- Concern: converter
- Layer: processing
- 44 lines of code
- 12 definitions
- 0 call edges

[root](#folder-deploy) [core](#folder-deploy-core) [converters](#folder-deploy-core-converters)

## catalog.converter.ts

- Subject: catalog
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 51

Blank lines 8

Bytes 2148

Definitions 22

Exported 8

Callable 7

Call edges 7

isolated flow 16

leaf flow 3

entry flow 2

relay flow 1

Findings no anomalies

textOf:15
**leaf** · `in 8` · `out 0`
calls: none
called by: [rowFrom](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-converters-catalog-converter-ts), [rowFrom](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-converters-catalog-converter-ts), [rowFrom](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-converters-catalog-converter-ts), [loadSecrets](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-loaders-environment-loader-ts), [loadSecrets](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-loaders-environment-loader-ts), [loadSecrets](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-loaders-environment-loader-ts), [loadSecrets](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-loaders-environment-loader-ts), [loadSecrets](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-loaders-environment-loader-ts)

listOf:19
**leaf** · `in 2` · `out 0`
calls: none
called by: [shardAddresses](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-converters-catalog-converter-ts), [shardRow](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-converters-catalog-converter-ts)

rowFrom:23
**relay** · `in 1` · `out 3`
calls: [textOf](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-converters-catalog-converter-ts), [textOf](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-converters-catalog-converter-ts), [textOf](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-converters-catalog-converter-ts)
called by: [shardRow](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-converters-catalog-converter-ts)

fieldOf:11
**leaf** · `in 1` · `out 0`
calls: none
called by: [shardAddresses](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-converters-catalog-converter-ts)

shardAddresses:48
**entry** · `in 0` · `out 2`
calls: [fieldOf](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-converters-catalog-converter-ts), [listOf](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-converters-catalog-converter-ts)
called by: none

shardRow:55
**entry** · `in 0` · `out 2`
calls: [listOf](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-converters-catalog-converter-ts), [rowFrom](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-converters-catalog-converter-ts)
called by: none

ROOT_LISTS:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

JSON_COLUMN:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MARKDOWN_COLUMN:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BYTES_COLUMN:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FINGERPRINT_COLUMN:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REF_COLUMN:8
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TITLE_COLUMN:9
**isolated** · `in 0` · `out 0`
calls: none
called by: none

json:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

bytes:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fingerprint:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rootRows:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[first]: 42

**isolated** · `in 0` · `out 0`
calls: none
called by: none

row:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

address:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

columns:56
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[cells]: 57

**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 236 steps

### Syntax kinds

identifier 106

call_expression 30

arguments 30

lexical_declaration 22

variable_declarator 22

string 18

string_fragment 18

type_annotation 17

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

undefined 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.61924bf26d2022a4073f2ea285d75ae2275ba44efabdc2d9d2ff68127aef5c3d.generated.txt)

[root](#folder-deploy) [core](#folder-deploy-core) [converters](#folder-deploy-core-converters)

## failure.converter.ts

- Subject: failure
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 3

Blank lines 0

Bytes 140

Definitions 1

Exported 1

Callable 1

Call edges 0

leaf flow 1

Findings no anomalies

messageOf:1
**leaf** · `in 11` · `out 0`
calls: none
called by: [branchOf](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-probes-vcs-probe-ts), [notify](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-notification-reporter-ts), [changeServer](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-setup-step-ts), [changeServer](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-setup-step-ts), [ship](32-Anatomy.Bane's-Lab-Deploy#file-deploy-runtime-entrypoints-deployment-entrypoint-ts), [ship](32-Anatomy.Bane's-Lab-Deploy#file-deploy-runtime-entrypoints-deployment-entrypoint-ts), [pull](32-Anatomy.Bane's-Lab-Deploy#file-deploy-runtime-entrypoints-nginx-entrypoint-ts), [pull](32-Anatomy.Bane's-Lab-Deploy#file-deploy-runtime-entrypoints-nginx-entrypoint-ts), [push](32-Anatomy.Bane's-Lab-Deploy#file-deploy-runtime-entrypoints-nginx-entrypoint-ts), [push](32-Anatomy.Bane's-Lab-Deploy#file-deploy-runtime-entrypoints-nginx-entrypoint-ts), [push](32-Anatomy.Bane's-Lab-Deploy#file-deploy-runtime-entrypoints-nginx-entrypoint-ts)

the file's walk 16 steps

### Syntax kinds

identifier 8

type_annotation 2

predefined_type 2

program 1

export_statement 1

lexical_declaration 1

variable_declarator 1

function_expression 1

### Once only

program 1

export_statement 1

lexical_declaration 1

variable_declarator 1

function_expression 1

formal_parameters 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.bd5ce3b8cca6887e956def12dfcbeb93bd826e0ecd4716edc120390adb519704.generated.txt)

[root](#folder-deploy) [core](#folder-deploy-core) [converters](#folder-deploy-core-converters)

## index.converter.ts

- Subject: index
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 155

Blank lines 18

Bytes 6366

Definitions 45

Exported 21

Callable 17

Call edges 6

isolated flow 34

leaf flow 7

entry flow 3

relay flow 1

Findings no anomalies

newest:113
**relay** · `in 2` · `out 1`
calls: [compareVersions](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-converters-index-converter-ts)
called by: [companionOf](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-converters-index-converter-ts), [serverTarget](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-converters-index-converter-ts)

relationsOf:53
**leaf** · `in 1` · `out 0`
calls: none
called by: [stanzasOf](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-converters-index-converter-ts)

compareVersions:102
**leaf** · `in 1` · `out 0`
calls: none
called by: [newest](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-converters-index-converter-ts)

upstreamOf:117
**leaf** · `in 1` · `out 0`
calls: none
called by: [serverTarget](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-converters-index-converter-ts)

fileOf:127
**leaf** · `in 1` · `out 0`
calls: none
called by: [stagedOf](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-pipelines-setup-pipeline-ts)

dependsOn:138
**leaf** · `in 1` · `out 0`
calls: none
called by: [companionOf](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-converters-index-converter-ts)

stanzaAt:154
**leaf** · `in 1` · `out 0`
calls: none
called by: [revertStanzas](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-setup-step-ts)

installedOf:162
**leaf** · `in 1` · `out 0`
calls: none
called by: [installedAll](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-setup-step-ts)

serverTarget:131
**entry** · `in 0` · `out 2`
calls: [newest](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-converters-index-converter-ts), [upstreamOf](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-converters-index-converter-ts)
called by: none

companionOf:146
**entry** · `in 0` · `out 2`
calls: [dependsOn](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-converters-index-converter-ts), [newest](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-converters-index-converter-ts)
called by: none

stanzasOf:61
**entry** · `in 0` · `out 1`
calls: [relationsOf](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-converters-index-converter-ts)
called by: none

FIELD_MARK:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CONTINUATION:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CARRIAGE:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LIST_MARK:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CHOICE_MARK:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CONSTRAINT_OPEN:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CONSTRAINT_CLOSE:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

EXACT_MARK:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REVISION_MARK:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CODENAME_MARK:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PATH_MARK:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DIGITS:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BLOCK_MARK:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

indexUrl:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fieldsOf:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

relationOf:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

trimmed:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

open:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

close:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

constraint:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

name:68
**isolated** · `in 0` · `out 0`
calls: none
called by: none

version:69
**isolated** · `in 0` · `out 0`
calls: none
called by: none

filename:70
**isolated** · `in 0` · `out 0`
calls: none
called by: none

sha256:71
**isolated** · `in 0` · `out 0`
calls: none
called by: none

provides:75
**isolated** · `in 0` · `out 0`
calls: none
called by: none

numbersOf:89
**isolated** · `in 0` · `out 0`
calls: none
called by: none

runs:90
**isolated** · `in 0` · `out 0`
calls: none
called by: none

last:92
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[leftNumbers, rightNumbers]: 103

**isolated** · `in 0` · `out 0`
calls: none
called by: none

difference:105
**isolated** · `in 0` · `out 0`
calls: none
called by: none

codenameOf:122
**isolated** · `in 0` · `out 0`
calls: none
called by: none

at:123
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fields:163
**isolated** · `in 0` · `out 0`
calls: none
called by: none

isCurrent:171
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 669 steps

### Syntax kinds

identifier 270

property_identifier 98

member_expression 90

arguments 65

call_expression 64

binary_expression 50

lexical_declaration 49

variable_declarator 49

### Once only

program 1

escape_sequence 1

template_string 1

generic_type 1

new_expression 1

assignment_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.dc78d3203f8ae0d1fe36bbb9baefcb4b3c213964432fb4858d6d3c532c58bfca.generated.txt)

[root](#folder-deploy) [core](#folder-deploy-core) [converters](#folder-deploy-core-converters)

## markdown.converter.ts

- Subject: markdown
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 26

Blank lines 8

Bytes 1002

Definitions 11

Exported 7

Callable 7

Call edges 0

leaf flow 6

isolated flow 5

Findings no anomalies

code:12
**leaf** · `in 6` · `out 0`
calls: none
called by: [entry](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-probes-system-probe-ts), [sharedFields](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-deployment-reporter-ts), [summaryOf](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-deployment-reporter-ts), [summaryOf](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-deployment-reporter-ts), [backupField](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-nginx-reporter-ts), [timing](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-notification-reporter-ts)

lines:32
**leaf** · `in 5` · `out 0`
calls: none
called by: [describeSystem](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-probes-system-probe-ts), [describeCheckout](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-probes-vcs-probe-ts), [monitoringLinks](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-deployment-reporter-ts), [summaryOf](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-deployment-reporter-ts), [failureField](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-notification-reporter-ts)

bullet:8
**leaf** · `in 4` · `out 0`
calls: none
called by: [entry](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-probes-system-probe-ts), [describeCheckout](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-probes-vcs-probe-ts), [summaryOf](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-deployment-reporter-ts), [summaryOf](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-deployment-reporter-ts)

fenced:16
**leaf** · `in 3` · `out 0`
calls: none
called by: [sharedFields](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-deployment-reporter-ts), [failureField](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-notification-reporter-ts), [fitsField](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-notification-reporter-ts)

link:24
**leaf** · `in 1` · `out 0`
calls: none
called by: [monitoringLinks](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-deployment-reporter-ts)

relative:28
**leaf** · `in 1` · `out 0`
calls: none
called by: [timing](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-notification-reporter-ts)

BULLET:3
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LABEL_END:4
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CODE:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

FENCE:6
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fencedBlock:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 101 steps

### Syntax kinds

identifier 51

type_annotation 17

predefined_type 17

binary_expression 12

lexical_declaration 11

variable_declarator 11

string_fragment 10

required_parameter 10

### Once only

program 1

import_statement 1

import_clause 1

named_imports 1

import_specifier 1

readonly_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.8ffe1cf9ec8835eeb4cbfb8571dde5be2e639b9e19c99735d6054f596ebbb421.generated.txt)

[root](#folder-deploy) [core](#folder-deploy-core) [converters](#folder-deploy-core-converters)

## nginx.converter.ts

- Subject: nginx
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 56

Blank lines 5

Bytes 2193

Definitions 12

Exported 6

Callable 5

Call edges 0

isolated flow 11

leaf flow 1

Findings no anomalies

scriptNameOf:29
**leaf** · `in 1` · `out 0`
calls: none
called by: [scriptTargets](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-recovery-step-ts)

LINE_END:11
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SPACE:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

DIRECTIVE_END:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

errorLogOf:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

words:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[directive, path]: 21

**isolated** · `in 0` · `out 0`
calls: none
called by: none

subjectEnd:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

bareModules:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

visit:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

bare:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

scriptTextOf:52
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 217 steps

### Syntax kinds

identifier 89

property_identifier 42

member_expression 36

arguments 19

call_expression 18

lexical_declaration 12

variable_declarator 12

type_annotation 10

### Once only

program 1

escape_sequence 1

for_in_statement 1

array_pattern 1

undefined 1

ternary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.652e54936d4ff024592561cb1fbd1d598fde95009996dbd7f37b2d194208542d.generated.txt)

[root](#folder-deploy) [core](#folder-deploy-core) [converters](#folder-deploy-core-converters)

## text.converter.ts

- Subject: text
- Concern: converter
- Layer: processing

### Stats

Files 1

Lines of code 44

Blank lines 7

Bytes 1725

Definitions 12

Exported 10

Callable 6

Call edges 0

isolated flow 8

leaf flow 4

Findings no anomalies

formatBytes:18
**leaf** · `in 4` · `out 0`
calls: none
called by: [transferLineOf](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-formatters-journal-formatter-ts), [transferLineOf](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-formatters-journal-formatter-ts), [transferLineOf](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-formatters-journal-formatter-ts), [summarize](32-Anatomy.Bane's-Lab-Deploy#file-deploy-runtime-entrypoints-deployment-entrypoint-ts)

formatDuration:25
**leaf** · `in 2` · `out 0`
calls: none
called by: [timing](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-notification-reporter-ts), [summarize](32-Anatomy.Bane's-Lab-Deploy#file-deploy-runtime-entrypoints-deployment-entrypoint-ts)

formatClock:33
**leaf** · `in 1` · `out 0`
calls: none
called by: [transferLineOf](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-formatters-journal-formatter-ts)

stamp:40
**leaf** · `in 1` · `out 0`
calls: none
called by: [pullManaged](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-recovery-step-ts)

STAMP_PUNCTUATION:16
**isolated** · `in 0` · `out 0`
calls: none
called by: none

padded:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

whole:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

hours:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

minutes:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

iso:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

out:42
**isolated** · `in 0` · `out 0`
calls: none
called by: none

truncate:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 182 steps

### Syntax kinds

identifier 88

arguments 17

call_expression 15

member_expression 15

property_identifier 15

import_specifier 13

type_annotation 13

predefined_type 13

### Once only

program 1

if_statement 1

for_in_statement 1

expression_statement 1

augmented_assignment_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.62db5f2318fcf944962a236bae21b90aaededecce57868bfc90a34c61ef25029.generated.txt)

[root](#folder-deploy) [core](#folder-deploy-core)

## formatters

A **concern** on the **processing** layer holding **1** file, **37** lines of code, **9** definitions and **6** call edges.

### Stats

Files 1

Lines of code 37

Blank lines 3

Bytes 1656

Definitions 9

Exported 7

Callable 3

Call edges 6

isolated flow 7

leaf flow 1

relay flow 1

Findings no anomalies

the folder's walk 179 steps

### Files

[journal.formatter.ts](#file-deploy-core-formatters-journal-formatter-ts)

- Subject: journal
- Concern: formatter
- Layer: processing
- 37 lines of code
- 9 definitions
- 6 call edges

[root](#folder-deploy) [core](#folder-deploy-core) [formatters](#folder-deploy-core-formatters)

## journal.formatter.ts

- Subject: journal
- Concern: formatter
- Layer: processing

### Stats

Files 1

Lines of code 37

Blank lines 3

Bytes 1656

Definitions 9

Exported 7

Callable 3

Call edges 6

isolated flow 7

leaf flow 1

relay flow 1

Findings no anomalies

transferLineOf:22
**relay** · `in 3` · `out 6`
calls: [transferLine](32-Anatomy.Bane's-Lab-Deploy#file-deploy-configuration-strings-deployment-strings-ts), [formatBytes](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-converters-text-converter-ts), [formatBytes](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-converters-text-converter-ts), [formatBytes](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-converters-text-converter-ts), [formatClock](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-converters-text-converter-ts), [barOf](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-formatters-journal-formatter-ts)
called by: [draw](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-journal-reporter-ts), [report](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-journal-reporter-ts), [report](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-journal-reporter-ts)

barOf:17
**leaf** · `in 1` · `out 0`
calls: none
called by: [transferLineOf](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-formatters-journal-formatter-ts)

percentOf:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ratio:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

filled:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

percent:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

seconds:24
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rate:25
**isolated** · `in 0` · `out 0`
calls: none
called by: none

remaining:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 179 steps

### Syntax kinds

identifier 80

property_identifier 37

member_expression 26

call_expression 19

arguments 19

binary_expression 15

pair 11

import_specifier 10

### Once only

program 1

object 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.aaaefb676366bfe3eef26bd2e98c0ab87031979aaabc4862a9c01801373ca89d.generated.txt)

[root](#folder-deploy) [core](#folder-deploy-core)

## loaders

A **concern** on the **infrastructure** layer holding **1** file, **12** lines of code, **1** definition and **5** call edges.

### Stats

Files 1

Lines of code 12

Blank lines 1

Bytes 489

Definitions 1

Exported 1

Callable 1

Call edges 5

entry flow 1

Findings no anomalies

the folder's walk 31 steps

### Files

[environment.loader.ts](#file-deploy-core-loaders-environment-loader-ts)

- Subject: environment
- Concern: loader
- Layer: infrastructure
- 12 lines of code
- 1 definitions
- 5 call edges

[root](#folder-deploy) [core](#folder-deploy-core) [loaders](#folder-deploy-core-loaders)

## environment.loader.ts

- Subject: environment
- Concern: loader
- Layer: infrastructure

### Stats

Files 1

Lines of code 12

Blank lines 1

Bytes 489

Definitions 1

Exported 1

Callable 1

Call edges 5

entry flow 1

Findings no anomalies

loadSecrets:4
**entry** · `in 0` · `out 5`
calls: [textOf](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-converters-catalog-converter-ts), [textOf](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-converters-catalog-converter-ts), [textOf](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-converters-catalog-converter-ts), [textOf](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-converters-catalog-converter-ts), [textOf](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-converters-catalog-converter-ts)
called by: none

the file's walk 31 steps

### Syntax kinds

identifier 11

string 8

string_fragment 8

pair 6

property_identifier 6

call_expression 6

arguments 6

import_specifier 3

### Once only

program 1

export_statement 1

lexical_declaration 1

variable_declarator 1

function_expression 1

formal_parameters 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.05377c2684749aa1b2e72f89b89a74fa8b862175a1c18522b44da3a8e7f2693b.generated.txt)

[root](#folder-deploy) [core](#folder-deploy-core)

## pipelines

A **concern** on the **processing** layer holding **1** file, **151** lines of code, **36** definitions and **14** call edges.

### Stats

Files 1

Lines of code 151

Blank lines 28

Bytes 6704

Definitions 36

Exported 10

Callable 21

Call edges 14

isolated flow 20

entry flow 14

leaf flow 2

Findings no anomalies

the folder's walk 617 steps

### Files

[setup.pipeline.ts](#file-deploy-core-pipelines-setup-pipeline-ts)

- Subject: setup
- Concern: pipeline
- Layer: processing
- 151 lines of code
- 36 definitions
- 14 call edges

[root](#folder-deploy) [core](#folder-deploy-core) [pipelines](#folder-deploy-core-pipelines)

## setup.pipeline.ts

- Subject: setup
- Concern: pipeline
- Layer: processing

### Stats

Files 1

Lines of code 151

Blank lines 28

Bytes 6704

Definitions 36

Exported 10

Callable 21

Call edges 14

isolated flow 20

entry flow 14

leaf flow 2

Findings no anomalies

checked:46
**leaf** · `in 8` · `out 0`
calls: none
called by: [enableService](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-pipelines-setup-pipeline-ts), [installPackages](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-pipelines-setup-pipeline-ts), [linkSite](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-pipelines-setup-pipeline-ts), [returnPackages](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-pipelines-setup-pipeline-ts), [stagePackages](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-pipelines-setup-pipeline-ts), [testConfig](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-pipelines-setup-pipeline-ts), [testRestored](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-pipelines-setup-pipeline-ts), [writeLoaders](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-pipelines-setup-pipeline-ts)

runEffects:58
**leaf** · `in 5` · `out 0`
calls: none
called by: [changeServer](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-setup-step-ts), [changeServer](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-setup-step-ts), [changeServer](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-setup-step-ts), [ensureServer](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-setup-step-ts), [prepareServer](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-setup-step-ts)

stagedOf:54
**entry** · `in 0` · `out 1`
calls: [fileOf](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-converters-index-converter-ts)
called by: none

writeLoaders:72
**entry** · `in 0` · `out 1`
calls: [checked](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-pipelines-setup-pipeline-ts)
called by: none

enableService:80
**entry** · `in 0` · `out 1`
calls: [checked](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-pipelines-setup-pipeline-ts)
called by: none

testConfig:84
**entry** · `in 0` · `out 1`
calls: [checked](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-pipelines-setup-pipeline-ts)
called by: none

testRestored:88
**entry** · `in 0` · `out 1`
calls: [checked](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-pipelines-setup-pipeline-ts)
called by: none

stagePackages:92
**entry** · `in 0` · `out 1`
calls: [checked](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-pipelines-setup-pipeline-ts)
called by: none

buildModules:99
**entry** · `in 0` · `out 1`
calls: [compileModules](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-build-step-ts)
called by: none

placeModules:103
**entry** · `in 0` · `out 1`
calls: [swapModules](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-build-step-ts)
called by: none

installPackages:107
**entry** · `in 0` · `out 1`
calls: [checked](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-pipelines-setup-pipeline-ts)
called by: none

keepModules:117
**entry** · `in 0` · `out 1`
calls: [settleModules](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-build-step-ts)
called by: none

returnModules:121
**entry** · `in 0` · `out 1`
calls: [restoreModules](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-build-step-ts)
called by: none

returnPackages:126
**entry** · `in 0` · `out 1`
calls: [checked](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-pipelines-setup-pipeline-ts)
called by: none

pushSite:141
**entry** · `in 0` · `out 1`
calls: [pushConfigs](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-nginx-step-ts)
called by: none

linkSite:145
**entry** · `in 0` · `out 1`
calls: [checked](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-pipelines-setup-pipeline-ts)
called by: none

COMMAND_JOIN:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

always:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

buildsModules:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

installsPackages:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

restoresPackages:42
**isolated** · `in 0` · `out 0`
calls: none
called by: none

result:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rest]:62
**isolated** · `in 0` · `out 0`
calls: none
called by: none

stanzas:93
**isolated** · `in 0` · `out 0`
calls: none
called by: none

staged:94
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fetches:95
**isolated** · `in 0` · `out 0`
calls: none
called by: none

install:109
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ plan }:127
**isolated** · `in 0` · `out 0`
calls: none
called by: none

commands:128
**isolated** · `in 0` · `out 0`
calls: none
called by: none

reportRestored:136
**isolated** · `in 0` · `out 0`
calls: none
called by: none

UPKEEP_EFFECTS:149
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SERVICE_EFFECTS:154
**isolated** · `in 0` · `out 0`
calls: none
called by: none

STAGE_EFFECTS:156
**isolated** · `in 0` · `out 0`
calls: none
called by: none

APPLY_EFFECTS:161
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REVERT_EFFECTS:168
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PUBLISH_EFFECTS:176
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 617 steps

### Syntax kinds

identifier 263

property_identifier 105

member_expression 75

type_annotation 50

type_identifier 43

arguments 39

call_expression 38

lexical_declaration 37

### Once only

program 1

true 1

throw_statement 1

new_expression 1

array_pattern 1

rest_pattern 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.4ff8f09ff21934bcf904e5bee36db78a201fedf790066e699ac5e24c76169ab8.generated.txt)

[root](#folder-deploy) [core](#folder-deploy-core)

## probes

A **concern** on the **operations** layer holding **2** files, **91** lines of code, **18** definitions and **8** call edges.

### Stats

Files 2

Lines of code 91

Blank lines 8

Bytes 3299

Definitions 18

Exported 7

Callable 7

Call edges 8

isolated flow 13

entry flow 2

relay flow 2

leaf flow 1

Findings no anomalies

the folder's walk 315 steps

### Files

[system.probe.ts](#file-deploy-core-probes-system-probe-ts)

- Subject: system
- Concern: probe
- Layer: operations
- 46 lines of code
- 12 definitions
- 3 call edges

[vcs.probe.ts](#file-deploy-core-probes-vcs-probe-ts)

- Subject: vcs
- Concern: probe
- Layer: operations
- 45 lines of code
- 6 definitions
- 5 call edges

[root](#folder-deploy) [core](#folder-deploy-core) [probes](#folder-deploy-core-probes)

## system.probe.ts

- Subject: system
- Concern: probe
- Layer: operations

### Stats

Files 1

Lines of code 46

Blank lines 4

Bytes 1572

Definitions 12

Exported 4

Callable 4

Call edges 3

isolated flow 10

entry flow 1

relay flow 1

Findings no anomalies

describeSystem:39
**relay** · `in 2` · `out 1`
calls: [lines](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-converters-markdown-converter-ts)
called by: [sharedFields](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-deployment-reporter-ts), [tail](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-nginx-reporter-ts)

entry:35
**entry** · `in 0` · `out 2`
calls: [bullet](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-converters-markdown-converter-ts), [code](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-converters-markdown-converter-ts)
called by: none

processor:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

cores:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[first]: 24

**isolated** · `in 0` · `out 0`
calls: none
called by: none

runningFor:28
**isolated** · `in 0` · `out 0`
calls: none
called by: none

seconds:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

days:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

hours:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

platform:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

memory:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

entries:42
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 177 steps

### Syntax kinds

identifier 91

import_specifier 23

call_expression 22

arguments 22

lexical_declaration 12

variable_declarator 12

binary_expression 9

string_fragment 7

### Once only

program 1

array_pattern 1

ternary_expression 1

undefined 1

export_statement 1

array 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.5dc7a38e1ffa94f1fdb392e008ab97c473496f55d2db52d3876943eadbcbcac4.generated.txt)

[root](#folder-deploy) [core](#folder-deploy-core) [probes](#folder-deploy-core-probes)

## vcs.probe.ts

- Subject: vcs
- Concern: probe
- Layer: operations

### Stats

Files 1

Lines of code 45

Blank lines 4

Bytes 1727

Definitions 6

Exported 3

Callable 3

Call edges 5

isolated flow 3

entry flow 1

leaf flow 1

relay flow 1

Findings no anomalies

query:20
**leaf** · `in 2` · `out 0`
calls: none
called by: [branchOf](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-probes-vcs-probe-ts), [describeCheckout](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-probes-vcs-probe-ts)

describeCheckout:34
**relay** · `in 1` · `out 3`
calls: [bullet](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-converters-markdown-converter-ts), [lines](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-converters-markdown-converter-ts), [query](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-probes-vcs-probe-ts)
called by: [sharedFields](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-deployment-reporter-ts)

branchOf:26
**entry** · `in 0` · `out 2`
calls: [messageOf](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-converters-failure-converter-ts), [query](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-probes-vcs-probe-ts)
called by: none

VCS_BINARY:18
**isolated** · `in 0` · `out 0`
calls: none
called by: none

head:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

entries:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 138 steps

### Syntax kinds

identifier 64

string 26

string_fragment 26

call_expression 20

arguments 20

import_specifier 17

property_identifier 12

array 8

### Once only

program 1

required_parameter 1

readonly_type 1

array_type 1

spread_element 1

union_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.d3821f7dcdb854caf6fa5a1e693065e8e5e486bfc6d35b1fbeff8b2777733a16.generated.txt)

[root](#folder-deploy) [core](#folder-deploy-core)

## reporters

A **concern** on the **operations** layer holding **4** files, **378** lines of code, **56** definitions and **69** call edges.

### Stats

Files 4

Lines of code 378

Blank lines 23

Bytes 14545

Definitions 56

Exported 44

Callable 28

Call edges 69

isolated flow 29

relay flow 13

entry flow 9

leaf flow 5

Findings no anomalies

the folder's walk 1386 steps

### Files

[deployment.reporter.ts](#file-deploy-core-reporters-deployment-reporter-ts)

- Subject: deployment
- Concern: reporter
- Layer: operations
- 79 lines of code
- 7 definitions
- 23 call edges

[journal.reporter.ts](#file-deploy-core-reporters-journal-reporter-ts)

- Subject: journal
- Concern: reporter
- Layer: operations
- 129 lines of code
- 25 definitions
- 21 call edges

[nginx.reporter.ts](#file-deploy-core-reporters-nginx-reporter-ts)

- Subject: nginx
- Concern: reporter
- Layer: operations
- 109 lines of code
- 13 definitions
- 11 call edges

[notification.reporter.ts](#file-deploy-core-reporters-notification-reporter-ts)

- Subject: notification
- Concern: reporter
- Layer: operations
- 61 lines of code
- 11 definitions
- 14 call edges

[root](#folder-deploy) [core](#folder-deploy-core) [reporters](#folder-deploy-core-reporters)

## deployment.reporter.ts

- Subject: deployment
- Concern: reporter
- Layer: operations

### Stats

Files 1

Lines of code 79

Blank lines 4

Bytes 3059

Definitions 7

Exported 2

Callable 4

Call edges 23

isolated flow 3

entry flow 2

relay flow 2

Findings no anomalies

summaryOf:32
**relay** · `in 1` · `out 5`
calls: [bullet](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-converters-markdown-converter-ts), [bullet](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-converters-markdown-converter-ts), [code](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-converters-markdown-converter-ts), [code](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-converters-markdown-converter-ts), [lines](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-converters-markdown-converter-ts)
called by: [sharedFields](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-deployment-reporter-ts)

reportDeployment:62
**relay** · `in 1` · `out 5`
calls: [embed](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-notification-reporter-ts), [embed](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-notification-reporter-ts), [failureAttachment](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-notification-reporter-ts), [notify](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-notification-reporter-ts), [notify](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-notification-reporter-ts)
called by: [run](32-Anatomy.Bane's-Lab-Deploy#file-deploy-runtime-entrypoints-deployment-entrypoint-ts)

sharedFields:47
**entry** · `in 0` · `out 11`
calls: [code](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-converters-markdown-converter-ts), [fenced](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-converters-markdown-converter-ts), [describeSystem](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-probes-system-probe-ts), [describeCheckout](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-probes-vcs-probe-ts), [summaryOf](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-deployment-reporter-ts), [field](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-notification-reporter-ts), [field](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-notification-reporter-ts), [field](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-notification-reporter-ts), [field](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-notification-reporter-ts), [field](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-notification-reporter-ts), [timing](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-notification-reporter-ts)
called by: none

monitoringLinks:58
**entry** · `in 0` · `out 2`
calls: [lines](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-converters-markdown-converter-ts), [link](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-converters-markdown-converter-ts)
called by: none

files:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

size:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fields:75
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 279 steps

### Syntax kinds

identifier 143

import_specifier 39

call_expression 36

arguments 36

member_expression 17

property_identifier 17

string 13

import_statement 12

### Once only

program 1

union_type 1

literal_type 1

readonly_type 1

array_type 1

ternary_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.22a41174b23d0504f567b53211c279cdc2cb49ada580de0ee6013e61b3f9c497.generated.txt)

[root](#folder-deploy) [core](#folder-deploy-core) [reporters](#folder-deploy-core-reporters)

## journal.reporter.ts

- Subject: journal
- Concern: reporter
- Layer: operations

### Stats

Files 1

Lines of code 129

Blank lines 5

Bytes 4367

Definitions 25

Exported 23

Callable 11

Call edges 21

isolated flow 15

relay flow 5

leaf flow 3

entry flow 2

Findings no anomalies

now:28
**leaf** · `in 5` · `out 0`
calls: none
called by: [draw](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-journal-reporter-ts), [draw](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-journal-reporter-ts), [report](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-journal-reporter-ts), [report](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-journal-reporter-ts), [report](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-journal-reporter-ts)

stepOf:69
**leaf** · `in 5` · `out 0`
calls: none
called by: [report](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-journal-reporter-ts), [report](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-journal-reporter-ts), [report](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-journal-reporter-ts), [report](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-journal-reporter-ts), [report](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-journal-reporter-ts)

draw:84
**relay** · `in 3` · `out 3`
calls: [transferLineOf](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-formatters-journal-formatter-ts), [now](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-journal-reporter-ts), [now](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-journal-reporter-ts)
called by: [createProgress](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-journal-reporter-ts), [note](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-journal-reporter-ts), [report](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-journal-reporter-ts)

report:97
**relay** · `in 1` · `out 12`
calls: [transferLineOf](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-formatters-journal-formatter-ts), [transferLineOf](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-formatters-journal-formatter-ts), [draw](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-journal-reporter-ts), [note](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-journal-reporter-ts), [now](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-journal-reporter-ts), [now](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-journal-reporter-ts), [now](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-journal-reporter-ts), [stepOf](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-journal-reporter-ts), [stepOf](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-journal-reporter-ts), [stepOf](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-journal-reporter-ts), [stepOf](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-journal-reporter-ts), [stepOf](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-journal-reporter-ts)
called by: [createProgress](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-journal-reporter-ts)

createProgress:73
**relay** · `in 1` · `out 2`
calls: [draw](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-journal-reporter-ts), [report](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-journal-reporter-ts)
called by: [createByteProgress](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-journal-reporter-ts)

log:23
**relay** · `in 1` · `out 1`
calls: [write](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-journal-reporter-ts)
called by: [mark](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-journal-reporter-ts)

note:88
**relay** · `in 1` · `out 1`
calls: [draw](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-journal-reporter-ts)
called by: [report](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-journal-reporter-ts)

write:16
**leaf** · `in 1` · `out 0`
calls: none
called by: [log](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-journal-reporter-ts)

mark:27
**entry** · `in 0` · `out 1`
calls: [log](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-journal-reporter-ts)
called by: none

createByteProgress:47
**entry** · `in 0` · `out 1`
calls: [createProgress](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-journal-reporter-ts)
called by: none

createJournal:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

steps:21
**isolated** · `in 0` · `out 0`
calls: none
called by: none

lastStepAt:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

duration:29
**isolated** · `in 0` · `out 0`
calls: none
called by: none

summary:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

joined:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

progress:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

reached:55
**isolated** · `in 0` · `out 0`
calls: none
called by: none

crossed:62
**isolated** · `in 0` · `out 0`
calls: none
called by: none

live:79
**isolated** · `in 0` · `out 0`
calls: none
called by: none

state:80
**isolated** · `in 0` · `out 0`
calls: none
called by: none

drawnAt:81
**isolated** · `in 0` · `out 0`
calls: none
called by: none

logged:82
**isolated** · `in 0` · `out 0`
calls: none
called by: none

journaled:83
**isolated** · `in 0` · `out 0`
calls: none
called by: none

percent:98
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 430 steps

### Syntax kinds

identifier 197

property_identifier 41

arguments 41

call_expression 40

type_annotation 31

member_expression 26

lexical_declaration 25

variable_declarator 25

### Once only

program 1

array_type 1

array 1

new_expression 1

object_type 1

union_type 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.400f493583f4fcc0643fa257cbdd2fb89d34ab6704f670c7e9989961cb9cd723.generated.txt)

[root](#folder-deploy) [core](#folder-deploy-core) [reporters](#folder-deploy-core-reporters)

## nginx.reporter.ts

- Subject: nginx
- Concern: reporter
- Layer: operations

### Stats

Files 1

Lines of code 109

Blank lines 7

Bytes 4257

Definitions 13

Exported 9

Callable 6

Call edges 11

isolated flow 7

entry flow 4

relay flow 2

Findings no anomalies

reportPullFailure:63
**relay** · `in 1` · `out 2`
calls: [failureAttachment](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-notification-reporter-ts), [notify](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-notification-reporter-ts)
called by: [pull](32-Anatomy.Bane's-Lab-Deploy#file-deploy-runtime-entrypoints-nginx-entrypoint-ts)

reportPushFailure:99
**relay** · `in 1` · `out 2`
calls: [failureAttachment](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-notification-reporter-ts), [notify](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-notification-reporter-ts)
called by: [push](32-Anatomy.Bane's-Lab-Deploy#file-deploy-runtime-entrypoints-nginx-entrypoint-ts)

tail:39
**entry** · `in 0` · `out 2`
calls: [describeSystem](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-probes-system-probe-ts), [field](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-notification-reporter-ts)
called by: none

backupField:43
**entry** · `in 0` · `out 2`
calls: [code](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-converters-markdown-converter-ts), [field](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-notification-reporter-ts)
called by: none

reportPull:47
**entry** · `in 0` · `out 2`
calls: [embed](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-notification-reporter-ts), [notify](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-notification-reporter-ts)
called by: none

reportPush:74
**entry** · `in 0` · `out 1`
calls: [notify](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-notification-reporter-ts)
called by: none

PULL:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PUSH:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

content:81
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[security]: 82

**isolated** · `in 0` · `out 0`
calls: none
called by: none

preview:83
**isolated** · `in 0` · `out 0`
calls: none
called by: none

fields:106
**isolated** · `in 0` · `out 0`
calls: none
called by: none

message:114
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 406 steps

### Syntax kinds

identifier 220

call_expression 53

arguments 53

import_specifier 45

type_annotation 25

required_parameter 19

lexical_declaration 18

variable_declarator 18

### Once only

program 1

array_pattern 1

undefined 1

object 1

shorthand_property_identifier 1

pair 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.1a01114d4a687a8ed1d7dcf3b13336f984ba3ead0b445bc19d20f0b571740d35.generated.txt)

[root](#folder-deploy) [core](#folder-deploy-core) [reporters](#folder-deploy-core-reporters)

## notification.reporter.ts

- Subject: notification
- Concern: reporter
- Layer: operations

### Stats

Files 1

Lines of code 61

Blank lines 7

Bytes 2862

Definitions 11

Exported 10

Callable 7

Call edges 14

isolated flow 4

relay flow 4

leaf flow 2

entry flow 1

Findings no anomalies

field:18
**leaf** · `in 11` · `out 0`
calls: none
called by: [sharedFields](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-deployment-reporter-ts), [sharedFields](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-deployment-reporter-ts), [sharedFields](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-deployment-reporter-ts), [sharedFields](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-deployment-reporter-ts), [sharedFields](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-deployment-reporter-ts), [backupField](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-nginx-reporter-ts), [tail](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-nginx-reporter-ts), [failureField](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-notification-reporter-ts), [failureField](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-notification-reporter-ts), [timing](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-notification-reporter-ts), [timing](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-notification-reporter-ts)

notify:52
**relay** · `in 6` · `out 2`
calls: [postWebhook](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-adapters-webhook-adapter-ts), [messageOf](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-converters-failure-converter-ts)
called by: [reportDeployment](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-deployment-reporter-ts), [reportDeployment](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-deployment-reporter-ts), [reportPull](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-nginx-reporter-ts), [reportPullFailure](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-nginx-reporter-ts), [reportPush](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-nginx-reporter-ts), [reportPushFailure](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-nginx-reporter-ts)

failureAttachment:44
**relay** · `in 3` · `out 1`
calls: [fitsField](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-notification-reporter-ts)
called by: [reportDeployment](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-deployment-reporter-ts), [reportPullFailure](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-nginx-reporter-ts), [reportPushFailure](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-nginx-reporter-ts)

embed:48
**leaf** · `in 3` · `out 0`
calls: none
called by: [reportDeployment](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-deployment-reporter-ts), [reportDeployment](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-deployment-reporter-ts), [reportPull](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-nginx-reporter-ts)

fitsField:29
**relay** · `in 2` · `out 1`
calls: [fenced](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-converters-markdown-converter-ts)
called by: [failureAttachment](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-notification-reporter-ts), [failureField](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-notification-reporter-ts)

timing:22
**relay** · `in 1` · `out 5`
calls: [code](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-converters-markdown-converter-ts), [relative](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-converters-markdown-converter-ts), [formatDuration](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-converters-text-converter-ts), [field](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-notification-reporter-ts), [field](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-notification-reporter-ts)
called by: [sharedFields](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-deployment-reporter-ts)

failureField:33
**entry** · `in 0` · `out 5`
calls: [fenced](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-converters-markdown-converter-ts), [lines](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-converters-markdown-converter-ts), [field](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-notification-reporter-ts), [field](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-notification-reporter-ts), [fitsField](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-notification-reporter-ts)
called by: none

room:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

head:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

cut:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

shown:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 271 steps

### Syntax kinds

identifier 120

import_specifier 26

arguments 25

call_expression 24

type_annotation 23

property_identifier 21

required_parameter 16

member_expression 15

### Once only

program 1

if_statement 1

parenthesized_expression 1

new_expression 1

generic_type 1

type_arguments 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.10c24f01ec776f3a064139063a0f765547c6ab5435a50d888349360b3c6f0dd4.generated.txt)

[root](#folder-deploy) [core](#folder-deploy-core)

## steps

A **concern** on the **application** layer holding **9** files, **1003** lines of code, **185** definitions and **48** call edges.

### Stats

Files 9

Lines of code 1003

Blank lines 66

Bytes 37923

Definitions 185

Exported 91

Callable 63

Call edges 48

isolated flow 143

leaf flow 19

relay flow 14

entry flow 9

Findings no anomalies

the folder's walk 3723 steps

### Files

[backup.step.ts](#file-deploy-core-steps-backup-step-ts)

- Subject: backup
- Concern: step
- Layer: application
- 91 lines of code
- 14 definitions
- 1 call edges

[build.step.ts](#file-deploy-core-steps-build-step-ts)

- Subject: build
- Concern: step
- Layer: application
- 104 lines of code
- 19 definitions
- 2 call edges

[nginx.step.ts](#file-deploy-core-steps-nginx-step-ts)

- Subject: nginx
- Concern: step
- Layer: application
- 165 lines of code
- 24 definitions
- 5 call edges

[probe.step.ts](#file-deploy-core-steps-probe-step-ts)

- Subject: probe
- Concern: step
- Layer: application
- 197 lines of code
- 57 definitions
- 15 call edges

[recovery.step.ts](#file-deploy-core-steps-recovery-step-ts)

- Subject: recovery
- Concern: step
- Layer: application
- 116 lines of code
- 20 definitions
- 7 call edges

[release.step.ts](#file-deploy-core-steps-release-step-ts)

- Subject: release
- Concern: step
- Layer: application
- 88 lines of code
- 17 definitions
- 4 call edges

[remote.step.ts](#file-deploy-core-steps-remote-step-ts)

- Subject: remote
- Concern: step
- Layer: application
- 31 lines of code
- 6 definitions
- 0 call edges

[setup.step.ts](#file-deploy-core-steps-setup-step-ts)

- Subject: setup
- Concern: step
- Layer: application
- 172 lines of code
- 24 definitions
- 13 call edges

[site.step.ts](#file-deploy-core-steps-site-step-ts)

- Subject: site
- Concern: step
- Layer: application
- 39 lines of code
- 4 definitions
- 1 call edges

[root](#folder-deploy) [core](#folder-deploy-core) [steps](#folder-deploy-core-steps)

## backup.step.ts

- Subject: backup
- Concern: step
- Layer: application

### Stats

Files 1

Lines of code 91

Blank lines 6

Bytes 3413

Definitions 14

Exported 11

Callable 6

Call edges 1

isolated flow 11

leaf flow 2

relay flow 1

Findings no anomalies

restoreSite:86
**relay** · `in 1` · `out 1`
calls: [backupDirectory](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-backup-step-ts)
called by: [ship](32-Anatomy.Bane's-Lab-Deploy#file-deploy-runtime-entrypoints-deployment-entrypoint-ts)

backupDirectory:34
**leaf** · `in 1` · `out 0`
calls: none
called by: [restoreSite](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-backup-step-ts)

pruneArchives:73
**leaf** · `in 1` · `out 0`
calls: none
called by: [ship](32-Anatomy.Bane's-Lab-Deploy#file-deploy-runtime-entrypoints-deployment-entrypoint-ts)

staged:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

archiveSite:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

name:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

result:48
**isolated** · `in 0` · `out 0`
calls: none
called by: none

local:59
**isolated** · `in 0` · `out 0`
calls: none
called by: none

download:60
**isolated** · `in 0` · `out 0`
calls: none
called by: none

isArchive:69
**isolated** · `in 0` · `out 0`
calls: none
called by: none

directory:75
**isolated** · `in 0` · `out 0`
calls: none
called by: none

archives:76
**isolated** · `in 0` · `out 0`
calls: none
called by: none

remote:88
**isolated** · `in 0` · `out 0`
calls: none
called by: none

upload:91
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 353 steps

### Syntax kinds

identifier 175

arguments 47

call_expression 46

property_identifier 36

member_expression 35

import_specifier 32

expression_statement 22

string_fragment 20

### Once only

program 1

object 1

pair 1

true 1

throw_statement 1

new_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.c2d42ca74285fef0fe0c2458b17a8c85b3cd204228631b5d1044bc2ac11030cc.generated.txt)

[root](#folder-deploy) [core](#folder-deploy-core) [steps](#folder-deploy-core-steps)

## build.step.ts

- Subject: build
- Concern: step
- Layer: application

### Stats

Files 1

Lines of code 104

Blank lines 12

Bytes 4627

Definitions 19

Exported 14

Callable 11

Call edges 2

isolated flow 10

leaf flow 7

entry flow 2

Findings no anomalies

objectPath:23
**leaf** · `in 1` · `out 0`
calls: none
called by: [markerPath](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-build-step-ts)

verifiedFetch:31
**leaf** · `in 1` · `out 0`
calls: none
called by: [unpacked](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-build-step-ts)

staleModules:35
**leaf** · `in 1` · `out 0`
calls: none
called by: [contextOf](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-setup-step-ts)

compileModules:56
**leaf** · `in 1` · `out 0`
calls: none
called by: [buildModules](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-pipelines-setup-pipeline-ts)

swapModules:81
**leaf** · `in 1` · `out 0`
calls: none
called by: [placeModules](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-pipelines-setup-pipeline-ts)

restoreModules:97
**leaf** · `in 1` · `out 0`
calls: none
called by: [returnModules](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-pipelines-setup-pipeline-ts)

settleModules:110
**leaf** · `in 1` · `out 0`
calls: none
called by: [keepModules](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-pipelines-setup-pipeline-ts)

markerPath:27
**entry** · `in 0` · `out 1`
calls: [objectPath](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-build-step-ts)
called by: none

unpacked:45
**entry** · `in 0` · `out 1`
calls: [verifiedFetch](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-build-step-ts)
called by: none

COMMAND_JOIN:17
**isolated** · `in 0` · `out 0`
calls: none
called by: none

markerOf:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

checked:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

archive:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

builtPath:52
**isolated** · `in 0` · `out 0`
calls: none
called by: none

dynamic:62
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[object, marker]: 83

**isolated** · `in 0` · `out 0`
calls: none
called by: none

result:91
**isolated** · `in 0` · `out 0`
calls: none
called by: none

commands:101
**isolated** · `in 0` · `out 0`
calls: none
called by: none

paths:114
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 419 steps

### Syntax kinds

identifier 190

string_fragment 51

member_expression 44

property_identifier 44

arguments 43

template_substitution 41

call_expression 41

type_annotation 29

### Once only

program 1

ternary_expression 1

type_predicate_annotation 1

type_predicate 1

spread_element 1

array_pattern 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.b5e90738482b1d387277818c11e41421de90fc5a19d0ed81e3bbb82cfb0ca341.generated.txt)

[root](#folder-deploy) [core](#folder-deploy-core) [steps](#folder-deploy-core-steps)

## nginx.step.ts

- Subject: nginx
- Concern: step
- Layer: application

### Stats

Files 1

Lines of code 165

Blank lines 9

Bytes 5715

Definitions 24

Exported 13

Callable 9

Call edges 5

isolated flow 19

relay flow 3

leaf flow 2

Findings no anomalies

installConfig:91
**leaf** · `in 4` · `out 0`
calls: none
called by: [installEach](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-nginx-step-ts), [pushConfigs](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-nginx-step-ts), [pushConfigs](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-nginx-step-ts), [restoreEach](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-recovery-step-ts)

verifyNginx:155
**leaf** · `in 2` · `out 0`
calls: none
called by: [ship](32-Anatomy.Bane's-Lab-Deploy#file-deploy-runtime-entrypoints-deployment-entrypoint-ts), [push](32-Anatomy.Bane's-Lab-Deploy#file-deploy-runtime-entrypoints-nginx-entrypoint-ts)

pushConfigs:138
**relay** · `in 1` · `out 3`
calls: [installConfig](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-nginx-step-ts), [installConfig](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-nginx-step-ts), [pushScripts](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-nginx-step-ts)
called by: [pushSite](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-pipelines-setup-pipeline-ts)

installEach:106
**relay** · `in 1` · `out 1`
calls: [installConfig](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-nginx-step-ts)
called by: [pushScripts](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-nginx-step-ts)

pushScripts:119
**relay** · `in 1` · `out 1`
calls: [installEach](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-nginx-step-ts)
called by: [pushConfigs](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-nginx-step-ts)

nginxBackups:62
**isolated** · `in 0` · `out 0`
calls: none
called by: none

directory:63
**isolated** · `in 0` · `out 0`
calls: none
called by: none

localSiteConfig:68
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pullConfig:72
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pullEverything:80
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rest]:111
**isolated** · `in 0` · `out 0`
calls: none
called by: none

scripts:120
**isolated** · `in 0` · `out 0`
calls: none
called by: none

names:124
**isolated** · `in 0` · `out 0`
calls: none
called by: none

staged:125
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pairs:126
**isolated** · `in 0` · `out 0`
calls: none
called by: none

target:127
**isolated** · `in 0` · `out 0`
calls: none
called by: none

output:128
**isolated** · `in 0` · `out 0`
calls: none
called by: none

source:129
**isolated** · `in 0` · `out 0`
calls: none
called by: none

local:140
**isolated** · `in 0` · `out 0`
calls: none
called by: none

main:144
**isolated** · `in 0` · `out 0`
calls: none
called by: none

site:149
**isolated** · `in 0` · `out 0`
calls: none
called by: none

test:157
**isolated** · `in 0` · `out 0`
calls: none
called by: none

reload:163
**isolated** · `in 0` · `out 0`
calls: none
called by: none

status:169
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 564 steps

### Syntax kinds

identifier 282

arguments 70

call_expression 66

import_specifier 54

property_identifier 38

member_expression 35

expression_statement 30

string_fragment 29

### Once only

program 1

array_type 1

parenthesized_type 1

array_pattern 1

rest_pattern 1

undefined 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.08b7db810ec2cb70cf92a883b066881d486c65611dd924d516113fd10497f940.generated.txt)

[root](#folder-deploy) [core](#folder-deploy-core) [steps](#folder-deploy-core-steps)

## probe.step.ts

- Subject: probe
- Concern: step
- Layer: application

### Stats

Files 1

Lines of code 197

Blank lines 13

Bytes 8163

Definitions 57

Exported 14

Callable 12

Call edges 15

isolated flow 50

entry flow 3

leaf flow 3

relay flow 1

Findings no anomalies

expectation:74
**leaf** · `in 13` · `out 0`
calls: none
called by: [behaviors](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-probe-step-ts), [behaviors](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-probe-step-ts), [behaviors](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-probe-step-ts), [behaviors](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-probe-step-ts), [behaviors](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-probe-step-ts), [behaviors](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-probe-step-ts), [behaviors](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-probe-step-ts), [behaviors](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-probe-step-ts), [behaviors](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-probe-step-ts), [behaviors](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-probe-step-ts), [behaviors](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-probe-step-ts), [behaviors](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-probe-step-ts), [queryProbes](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-probe-step-ts)

probeSite:170
**leaf** · `in 2` · `out 0`
calls: none
called by: [ship](32-Anatomy.Bane's-Lab-Deploy#file-deploy-runtime-entrypoints-deployment-entrypoint-ts), [push](32-Anatomy.Bane's-Lab-Deploy#file-deploy-runtime-entrypoints-nginx-entrypoint-ts)

mismatch:66
**relay** · `in 1` · `out 1`
calls: [answer](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-probe-step-ts)
called by: [behaviorProblem](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-probe-step-ts)

answer:62
**leaf** · `in 1` · `out 0`
calls: none
called by: [mismatch](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-probe-step-ts)

behaviors:83
**entry** · `in 0` · `out 12`
calls: [expectation](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-probe-step-ts), [expectation](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-probe-step-ts), [expectation](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-probe-step-ts), [expectation](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-probe-step-ts), [expectation](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-probe-step-ts), [expectation](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-probe-step-ts), [expectation](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-probe-step-ts), [expectation](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-probe-step-ts), [expectation](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-probe-step-ts), [expectation](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-probe-step-ts), [expectation](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-probe-step-ts), [expectation](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-probe-step-ts)
called by: none

queryProbes:117
**entry** · `in 0` · `out 1`
calls: [expectation](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-probe-step-ts)
called by: none

behaviorProblem:163
**entry** · `in 0` · `out 1`
calls: [mismatch](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-probe-step-ts)
called by: none

JSON_TYPE:37
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MARKDOWN_TYPE:38
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TEXT_TYPE:39
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ANY_TYPE:40
**isolated** · `in 0` · `out 0`
calls: none
called by: none

GET:41
**isolated** · `in 0` · `out 0`
calls: none
called by: none

HEAD:42
**isolated** · `in 0` · `out 0`
calls: none
called by: none

OPTIONS:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

OK:44
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NO_CONTENT:45
**isolated** · `in 0` · `out 0`
calls: none
called by: none

NOT_FOUND:46
**isolated** · `in 0` · `out 0`
calls: none
called by: none

BAD_REQUEST:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

QUERY_PROBE:48
**isolated** · `in 0` · `out 0`
calls: none
called by: none

STATIC_QUERY_PROBE:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MISSING_SEGMENT:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

MARKDOWN_SUFFIX:51
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TEXT_SUFFIX:52
**isolated** · `in 0` · `out 0`
calls: none
called by: none

JSON_SUFFIX:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SPACE:54
**isolated** · `in 0` · `out 0`
calls: none
called by: none

STOP:55
**isolated** · `in 0` · `out 0`
calls: none
called by: none

QUERY_MARK:56
**isolated** · `in 0` · `out 0`
calls: none
called by: none

REF_SEPARATOR:57
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WILDCARD:58
**isolated** · `in 0` · `out 0`
calls: none
called by: none

LETTERS:59
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ENCODING:60
**isolated** · `in 0` · `out 0`
calls: none
called by: none

root:84
**isolated** · `in 0` · `out 0`
calls: none
called by: none

route:85
**isolated** · `in 0` · `out 0`
calls: none
called by: none

groupOf:102
**isolated** · `in 0` · `out 0`
calls: none
called by: none

firstWord:106
**isolated** · `in 0` · `out 0`
calls: none
called by: none

word:107
**isolated** · `in 0` · `out 0`
calls: none
called by: none

record:121
**isolated** · `in 0` · `out 0`
calls: none
called by: none

group:125
**isolated** · `in 0` · `out 0`
calls: none
called by: none

parsed:139
**isolated** · `in 0` · `out 0`
calls: none
called by: none

isStale:143
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rowProblems:150
**isolated** · `in 0` · `out 0`
calls: none
called by: none

json:151
**isolated** · `in 0` · `out 0`
calls: none
called by: none

markdown:152
**isolated** · `in 0` · `out 0`
calls: none
called by: none

found:153
**isolated** · `in 0` · `out 0`
calls: none
called by: none

log:177
**isolated** · `in 0` · `out 0`
calls: none
called by: none

offset:178
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rootAddress:179
**isolated** · `in 0` · `out 0`
calls: none
called by: none

idsAddress:180
**isolated** · `in 0` · `out 0`
calls: none
called by: none

[root, ids]: 181

**isolated** · `in 0` · `out 0`
calls: none
called by: none

shards:182
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rows:183
**isolated** · `in 0` · `out 0`
calls: none
called by: none

row:186
**isolated** · `in 0` · `out 0`
calls: none
called by: none

queries:190
**isolated** · `in 0` · `out 0`
calls: none
called by: none

heads:191
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rowFindings:199
**isolated** · `in 0` · `out 0`
calls: none
called by: none

logged:200
**isolated** · `in 0` · `out 0`
calls: none
called by: none

problems:201
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 837 steps

### Syntax kinds

identifier 420

arguments 83

call_expression 81

property_identifier 78

member_expression 72

binary_expression 69

lexical_declaration 59

variable_declarator 59

### Once only

program 1

for_in_statement 1

break_statement 1

augmented_assignment_expression 1

undefined 1

false 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.d0791893351d2a2d162c84fe366c52cbcb7301177b3e0ddec75a089317753c13.generated.txt)

[root](#folder-deploy) [core](#folder-deploy-core) [steps](#folder-deploy-core-steps)

## recovery.step.ts

- Subject: recovery
- Concern: step
- Layer: application

### Stats

Files 1

Lines of code 116

Blank lines 8

Bytes 4199

Definitions 20

Exported 10

Callable 8

Call edges 7

isolated flow 14

relay flow 5

leaf flow 1

Findings no anomalies

pullManaged:88
**relay** · `in 2` · `out 3`
calls: [stamp](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-converters-text-converter-ts), [managedTargets](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-recovery-step-ts), [pullEach](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-recovery-step-ts)
called by: [ship](32-Anatomy.Bane's-Lab-Deploy#file-deploy-runtime-entrypoints-deployment-entrypoint-ts), [push](32-Anatomy.Bane's-Lab-Deploy#file-deploy-runtime-entrypoints-nginx-entrypoint-ts)

restoreManaged:108
**relay** · `in 2` · `out 1`
calls: [restoreEach](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-recovery-step-ts)
called by: [ship](32-Anatomy.Bane's-Lab-Deploy#file-deploy-runtime-entrypoints-deployment-entrypoint-ts), [push](32-Anatomy.Bane's-Lab-Deploy#file-deploy-runtime-entrypoints-nginx-entrypoint-ts)

scriptTargets:31
**relay** · `in 1` · `out 1`
calls: [scriptNameOf](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-converters-nginx-converter-ts)
called by: [managedTargets](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-recovery-step-ts)

managedTargets:41
**relay** · `in 1` · `out 1`
calls: [scriptTargets](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-recovery-step-ts)
called by: [pullManaged](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-recovery-step-ts)

restoreEach:93
**relay** · `in 1` · `out 1`
calls: [installConfig](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-nginx-step-ts)
called by: [restoreManaged](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-recovery-step-ts)

pullEach:74
**leaf** · `in 1` · `out 0`
calls: none
called by: [pullManaged](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-recovery-step-ts)

scripts:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

main:42
**isolated** · `in 0` · `out 0`
calls: none
called by: none

site:43
**isolated** · `in 0` · `out 0`
calls: none
called by: none

backupNameOf:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

base:48
**isolated** · `in 0` · `out 0`
calls: none
called by: none

dot:49
**isolated** · `in 0` · `out 0`
calls: none
called by: none

pullOne:56
**isolated** · `in 0` · `out 0`
calls: none
called by: none

present:62
**isolated** · `in 0` · `out 0`
calls: none
called by: none

folder:66
**isolated** · `in 0` · `out 0`
calls: none
called by: none

local:68
**isolated** · `in 0` · `out 0`
calls: none
called by: none

backup:84
**isolated** · `in 0` · `out 0`
calls: none
called by: none

rest]:98
**isolated** · `in 0` · `out 0`
calls: none
called by: none

test:115
**isolated** · `in 0` · `out 0`
calls: none
called by: none

reload:119
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 413 steps

### Syntax kinds

identifier 196

arguments 42

call_expression 40

import_specifier 31

property_identifier 28

type_annotation 26

member_expression 26

binary_expression 22

### Once only

program 1

true 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.88a1d783e25551affef467d2e8fde0abad133304d72186fe3a909136760abe5f.generated.txt)

[root](#folder-deploy) [core](#folder-deploy-core) [steps](#folder-deploy-core-steps)

## release.step.ts

- Subject: release
- Concern: step
- Layer: application

### Stats

Files 1

Lines of code 88

Blank lines 4

Bytes 3372

Definitions 17

Exported 9

Callable 4

Call edges 4

isolated flow 15

entry flow 1

leaf flow 1

Findings no anomalies

outcomeLine:43
**leaf** · `in 2` · `out 0`
calls: none
called by: [uploadSite](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-release-step-ts), [uploadSite](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-release-step-ts)

uploadSite:60
**entry** · `in 0` · `out 4`
calls: [unpackFailed](32-Anatomy.Bane's-Lab-Deploy#file-deploy-configuration-strings-deployment-strings-ts), [packFolder](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-adapters-release-adapter-ts), [outcomeLine](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-release-step-ts), [outcomeLine](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-release-step-ts)
called by: none

tally:31
**isolated** · `in 0` · `out 0`
calls: none
called by: none

files:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

bytes:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

path:35
**isolated** · `in 0` · `out 0`
calls: none
called by: none

inner:36
**isolated** · `in 0` · `out 0`
calls: none
called by: none

remoteFileCount:55
**isolated** · `in 0` · `out 0`
calls: none
called by: none

counted:56
**isolated** · `in 0` · `out 0`
calls: none
called by: none

source:62
**isolated** · `in 0` · `out 0`
calls: none
called by: none

planned:63
**isolated** · `in 0` · `out 0`
calls: none
called by: none

folder:66
**isolated** · `in 0` · `out 0`
calls: none
called by: none

archive:67
**isolated** · `in 0` · `out 0`
calls: none
called by: none

remote:68
**isolated** · `in 0` · `out 0`
calls: none
called by: none

upload:73
**isolated** · `in 0` · `out 0`
calls: none
called by: none

unpacked:80
**isolated** · `in 0` · `out 0`
calls: none
called by: none

uploadedCount:86
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 327 steps

### Syntax kinds

identifier 156

property_identifier 38

arguments 38

call_expression 36

import_specifier 30

member_expression 28

string_fragment 18

lexical_declaration 17

### Once only

program 1

object_type 1

for_in_statement 1

ternary_expression 1

export_statement 1

try_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.55cf4cb7dc2ca593c2652bd3a8682935074e8a6c09eeab0e4a8f09a683137cbc.generated.txt)

[root](#folder-deploy) [core](#folder-deploy-core) [steps](#folder-deploy-core-steps)

## remote.step.ts

- Subject: remote
- Concern: step
- Layer: application

### Stats

Files 1

Lines of code 31

Blank lines 3

Bytes 1260

Definitions 6

Exported 2

Callable 2

Call edges 0

isolated flow 5

leaf flow 1

Findings no anomalies

pruneRemoteRoot:21
**leaf** · `in 1` · `out 0`
calls: none
called by: [ship](32-Anatomy.Bane's-Lab-Deploy#file-deploy-runtime-entrypoints-deployment-entrypoint-ts)

OWNED:10
**isolated** · `in 0` · `out 0`
calls: none
called by: none

listStale:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

guards:13
**isolated** · `in 0` · `out 0`
calls: none
called by: none

result:14
**isolated** · `in 0` · `out 0`
calls: none
called by: none

stale:23
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 137 steps

### Syntax kinds

identifier 56

member_expression 19

property_identifier 19

call_expression 17

arguments 17

import_specifier 10

string_fragment 9

required_parameter 7

### Once only

program 1

array 1

escape_sequence 1

export_statement 1

if_statement 1

parenthesized_expression 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.bf448443e34f40cee77ecf65156a4e283a3d382bc95615a238148a62ec89f1ce.generated.txt)

[root](#folder-deploy) [core](#folder-deploy-core) [steps](#folder-deploy-core-steps)

## setup.step.ts

- Subject: setup
- Concern: step
- Layer: application

### Stats

Files 1

Lines of code 172

Blank lines 9

Bytes 5716

Definitions 24

Exported 14

Callable 9

Call edges 13

isolated flow 17

entry flow 3

relay flow 3

leaf flow 1

Findings no anomalies

prepareServer:175
**relay** · `in 2` · `out 2`
calls: [runEffects](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-pipelines-setup-pipeline-ts), [ensureServer](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-setup-step-ts)
called by: [ship](32-Anatomy.Bane's-Lab-Deploy#file-deploy-runtime-entrypoints-deployment-entrypoint-ts), [push](32-Anatomy.Bane's-Lab-Deploy#file-deploy-runtime-entrypoints-nginx-entrypoint-ts)

changeServer:124
**relay** · `in 1` · `out 5`
calls: [messageOf](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-converters-failure-converter-ts), [messageOf](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-converters-failure-converter-ts), [runEffects](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-pipelines-setup-pipeline-ts), [runEffects](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-pipelines-setup-pipeline-ts), [runEffects](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-pipelines-setup-pipeline-ts)
called by: [ensureServer](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-setup-step-ts)

ensureServer:153
**relay** · `in 1` · `out 2`
calls: [runEffects](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-pipelines-setup-pipeline-ts), [changeServer](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-setup-step-ts)
called by: [prepareServer](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-setup-step-ts)

required:50
**leaf** · `in 1` · `out 0`
calls: none
called by: [revertStanzas](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-setup-step-ts)

revertStanzas:79
**entry** · `in 0` · `out 2`
calls: [stanzaAt](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-converters-index-converter-ts), [required](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-setup-step-ts)
called by: none

installedAll:70
**entry** · `in 0` · `out 1`
calls: [installedOf](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-converters-index-converter-ts)
called by: none

contextOf:140
**entry** · `in 0` · `out 1`
calls: [staleModules](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-build-step-ts)
called by: none

loadIndexes:57
**isolated** · `in 0` · `out 0`
calls: none
called by: none

indexes:62
**isolated** · `in 0` · `out 0`
calls: none
called by: none

version:86
**isolated** · `in 0` · `out 0`
calls: none
called by: none

planPackages:96
**isolated** · `in 0` · `out 0`
calls: none
called by: none

stanzas:101
**isolated** · `in 0` · `out 0`
calls: none
called by: none

target:102
**isolated** · `in 0` · `out 0`
calls: none
called by: none

wanted:106
**isolated** · `in 0` · `out 0`
calls: none
called by: none

installed:112
**isolated** · `in 0` · `out 0`
calls: none
called by: none

install:116
**isolated** · `in 0` · `out 0`
calls: none
called by: none

changing:117
**isolated** · `in 0` · `out 0`
calls: none
called by: none

kept:118
**isolated** · `in 0` · `out 0`
calls: none
called by: none

revert:119
**isolated** · `in 0` · `out 0`
calls: none
called by: none

added:120
**isolated** · `in 0` · `out 0`
calls: none
called by: none

platform:145
**isolated** · `in 0` · `out 0`
calls: none
called by: none

plan:149
**isolated** · `in 0` · `out 0`
calls: none
called by: none

context:159
**isolated** · `in 0` · `out 0`
calls: none
called by: none

current:160
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 556 steps

### Syntax kinds

identifier 247

arguments 54

property_identifier 53

call_expression 52

member_expression 49

import_specifier 38

type_identifier 35

required_parameter 35

### Once only

program 1

type_parameters 1

type_parameter 1

union_type 1

literal_type 1

array 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.2c9ad2950abf57fb9eed1880847918aed3f6e15be62ddd5bf953c20047d93fc9.generated.txt)

[root](#folder-deploy) [core](#folder-deploy-core) [steps](#folder-deploy-core-steps)

## site.step.ts

- Subject: site
- Concern: step
- Layer: application

### Stats

Files 1

Lines of code 39

Blank lines 2

Bytes 1458

Definitions 4

Exported 4

Callable 2

Call edges 1

isolated flow 2

leaf flow 1

relay flow 1

Findings no anomalies

buildSite:29
**relay** · `in 1` · `out 1`
calls: [buildEnded](32-Anatomy.Bane's-Lab-Deploy#file-deploy-configuration-strings-deployment-strings-ts)
called by: [ship](32-Anatomy.Bane's-Lab-Deploy#file-deploy-runtime-entrypoints-deployment-entrypoint-ts)

validateSite:17
**leaf** · `in 1` · `out 0`
calls: none
called by: [ship](32-Anatomy.Bane's-Lab-Deploy#file-deploy-runtime-entrypoints-deployment-entrypoint-ts)

findings:22
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ended:34
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 117 steps

### Syntax kinds

identifier 56

import_specifier 14

arguments 14

call_expression 11

property_identifier 10

member_expression 9

string 8

string_fragment 8

### Once only

program 1

arrow_function 1

object 1

pair 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.df9ba27e5eea23f47e10f11e18d22f5ba2525e2a87c920675ebe7bf50986947e.generated.txt)

[root](#folder-deploy)

## runtime

A **container** holding **2** files, **221** lines of code, **30** definitions and **34** call edges.

### Stats

Files 2

Lines of code 221

Blank lines 11

Bytes 9018

Definitions 30

Exported 0

Callable 7

Call edges 34

isolated flow 23

relay flow 4

entry flow 2

leaf flow 1

Findings no anomalies

the folder's walk 830 steps

### Folders

[entrypoints](#folder-deploy-runtime-entrypoints)

A **concern** on the **runtime** layer holding **2** files, **221** lines of code, **30** definitions and **34** call edges.

[root](#folder-deploy) [runtime](#folder-deploy-runtime)

## entrypoints

A **concern** on the **runtime** layer holding **2** files, **221** lines of code, **30** definitions and **34** call edges.

### Stats

Files 2

Lines of code 221

Blank lines 11

Bytes 9018

Definitions 30

Exported 0

Callable 7

Call edges 34

isolated flow 23

relay flow 4

entry flow 2

leaf flow 1

Findings no anomalies

### Files

[deployment.entrypoint.ts](#file-deploy-runtime-entrypoints-deployment-entrypoint-ts)

- Subject: deployment
- Concern: entrypoint
- Layer: runtime
- 106 lines of code
- 14 definitions
- 17 call edges

[nginx.entrypoint.ts](#file-deploy-runtime-entrypoints-nginx-entrypoint-ts)

- Subject: nginx
- Concern: entrypoint
- Layer: runtime
- 115 lines of code
- 16 definitions
- 17 call edges

[root](#folder-deploy) [runtime](#folder-deploy-runtime) [entrypoints](#folder-deploy-runtime-entrypoints)

## deployment.entrypoint.ts

- Subject: deployment
- Concern: entrypoint
- Layer: runtime

### Stats

Files 1

Lines of code 106

Blank lines 4

Bytes 4283

Definitions 14

Exported 0

Callable 3

Call edges 17

isolated flow 11

relay flow 2

entry flow 1

Findings no anomalies

ship:45
**relay** · `in 1` · `out 13`
calls: [messageOf](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-converters-failure-converter-ts), [messageOf](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-converters-failure-converter-ts), [pruneArchives](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-backup-step-ts), [restoreSite](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-backup-step-ts), [verifyNginx](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-nginx-step-ts), [probeSite](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-probe-step-ts), [pullManaged](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-recovery-step-ts), [restoreManaged](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-recovery-step-ts), [pruneRemoteRoot](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-remote-step-ts), [prepareServer](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-setup-step-ts), [buildSite](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-site-step-ts), [validateSite](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-site-step-ts), [summarize](32-Anatomy.Bane's-Lab-Deploy#file-deploy-runtime-entrypoints-deployment-entrypoint-ts)
called by: [run](32-Anatomy.Bane's-Lab-Deploy#file-deploy-runtime-entrypoints-deployment-entrypoint-ts)

summarize:35
**relay** · `in 1` · `out 2`
calls: [formatBytes](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-converters-text-converter-ts), [formatDuration](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-converters-text-converter-ts)
called by: [ship](32-Anatomy.Bane's-Lab-Deploy#file-deploy-runtime-entrypoints-deployment-entrypoint-ts)

run:85
**entry** · `in 0` · `out 2`
calls: [reportDeployment](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-deployment-reporter-ts), [ship](32-Anatomy.Bane's-Lab-Deploy#file-deploy-runtime-entrypoints-deployment-entrypoint-ts)
called by: none

backup:57
**isolated** · `in 0` · `out 0`
calls: none
called by: none

managed:58
**isolated** · `in 0` · `out 0`
calls: none
called by: none

stats:61
**isolated** · `in 0` · `out 0`
calls: none
called by: none

outcome:67
**isolated** · `in 0` · `out 0`
calls: none
called by: none

reported:68
**isolated** · `in 0` · `out 0`
calls: none
called by: none

secrets:86
**isolated** · `in 0` · `out 0`
calls: none
called by: none

journal:87
**isolated** · `in 0` · `out 0`
calls: none
called by: none

shell:88
**isolated** · `in 0` · `out 0`
calls: none
called by: none

startedAt:89
**isolated** · `in 0` · `out 0`
calls: none
called by: none

failure:93
**isolated** · `in 0` · `out 0`
calls: none
called by: none

span:95
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 391 steps

### Syntax kinds

identifier 189

call_expression 49

arguments 49

import_specifier 41

property_identifier 40

member_expression 34

expression_statement 31

string 20

### Once only

program 1

readonly_type 1

array_type 1

array 1

if_statement 1

throw_statement 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.50e1a56e23dfd2252104df2a07aac7a56a4ab3036a196501da6eb8191831f61f.generated.txt)

[root](#folder-deploy) [runtime](#folder-deploy-runtime) [entrypoints](#folder-deploy-runtime-entrypoints)

## nginx.entrypoint.ts

- Subject: nginx
- Concern: entrypoint
- Layer: runtime

### Stats

Files 1

Lines of code 115

Blank lines 7

Bytes 4735

Definitions 16

Exported 0

Callable 4

Call edges 17

isolated flow 12

relay flow 2

entry flow 1

leaf flow 1

Findings no anomalies

pull:44
**relay** · `in 2` · `out 4`
calls: [messageOf](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-converters-failure-converter-ts), [messageOf](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-converters-failure-converter-ts), [reportPullFailure](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-nginx-reporter-ts), [open](32-Anatomy.Bane's-Lab-Deploy#file-deploy-runtime-entrypoints-nginx-entrypoint-ts)
called by: [run](32-Anatomy.Bane's-Lab-Deploy#file-deploy-runtime-entrypoints-nginx-entrypoint-ts), [run](32-Anatomy.Bane's-Lab-Deploy#file-deploy-runtime-entrypoints-nginx-entrypoint-ts)

open:38
**leaf** · `in 2` · `out 0`
calls: none
called by: [pull](32-Anatomy.Bane's-Lab-Deploy#file-deploy-runtime-entrypoints-nginx-entrypoint-ts), [push](32-Anatomy.Bane's-Lab-Deploy#file-deploy-runtime-entrypoints-nginx-entrypoint-ts)

push:61
**relay** · `in 1` · `out 10`
calls: [messageOf](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-converters-failure-converter-ts), [messageOf](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-converters-failure-converter-ts), [messageOf](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-converters-failure-converter-ts), [reportPushFailure](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-reporters-nginx-reporter-ts), [verifyNginx](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-nginx-step-ts), [probeSite](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-probe-step-ts), [pullManaged](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-recovery-step-ts), [restoreManaged](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-recovery-step-ts), [prepareServer](32-Anatomy.Bane's-Lab-Deploy#file-deploy-core-steps-setup-step-ts), [open](32-Anatomy.Bane's-Lab-Deploy#file-deploy-runtime-entrypoints-nginx-entrypoint-ts)
called by: [run](32-Anatomy.Bane's-Lab-Deploy#file-deploy-runtime-entrypoints-nginx-entrypoint-ts)

run:94
**entry** · `in 0` · `out 3`
calls: [pull](32-Anatomy.Bane's-Lab-Deploy#file-deploy-runtime-entrypoints-nginx-entrypoint-ts), [pull](32-Anatomy.Bane's-Lab-Deploy#file-deploy-runtime-entrypoints-nginx-entrypoint-ts), [push](32-Anatomy.Bane's-Lab-Deploy#file-deploy-runtime-entrypoints-nginx-entrypoint-ts)
called by: none

ARGUMENT_OFFSET:30
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Session:32
**isolated** · `in 0` · `out 0`
calls: none
called by: none

local:50
**isolated** · `in 0` · `out 0`
calls: none
called by: none

{ journal, secrets, shell }:62
**isolated** · `in 0` · `out 0`
calls: none
called by: none

startedAt:63
**isolated** · `in 0` · `out 0`
calls: none
called by: none

backups:64
**isolated** · `in 0` · `out 0`
calls: none
called by: none

localBackup:65
**isolated** · `in 0` · `out 0`
calls: none
called by: none

reported:77
**isolated** · `in 0` · `out 0`
calls: none
called by: none

span:88
**isolated** · `in 0` · `out 0`
calls: none
called by: none

secrets:95
**isolated** · `in 0` · `out 0`
calls: none
called by: none

session:96
**isolated** · `in 0` · `out 0`
calls: none
called by: none

command:97
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 439 steps

### Syntax kinds

identifier 195

call_expression 53

arguments 53

property_identifier 50

member_expression 41

import_specifier 37

expression_statement 27

lexical_declaration 19

### Once only

program 1

interface_declaration 1

interface_body 1

readonly_type 1

array_type 1

array 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.579b9ac968c90c769d8bcfabb9f61bf27a61fa3d338d232c2ff8cf5a9d596de6.generated.txt)

[root](#folder-deploy)

## types

A **container** holding **2** files, **185** lines of code, **37** definitions and **0** call edges.

### Stats

Files 2

Lines of code 185

Blank lines 35

Bytes 5482

Definitions 37

Exported 37

Callable 0

Call edges 0

isolated flow 37

Findings no anomalies

the folder's walk 290 steps

### Files

[deployment.types.ts](#file-deploy-types-deployment-types-ts)

- Subject: deployment
- Concern: types
- Layer: infrastructure
- 163 lines of code
- 32 definitions
- 0 call edges

[discord.types.ts](#file-deploy-types-discord-types-ts)

- Subject: discord
- Concern: types
- Layer: infrastructure
- 22 lines of code
- 5 definitions
- 0 call edges

[root](#folder-deploy) [types](#folder-deploy-types)

## deployment.types.ts

- Subject: deployment
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 163

Blank lines 31

Bytes 4855

Definitions 32

Exported 32

Callable 0

Call edges 0

isolated flow 32

Findings no anomalies

TransferOptions:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

UploadStats:5
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Journal:12
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TransferPlan:19
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TransferState:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

TransferView:33
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Progress:47
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ProgressSink:53
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ByteStep:58
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CommandResult:60
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ChildExit:66
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ManagedBackup:71
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Shell:76
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Span:84
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Secrets:89
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PackageSource:98
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Relation:103
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PackageStanza:108
**isolated** · `in 0` · `out 0`
calls: none
called by: none

InstalledPackage:117
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SourceArchive:123
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SourceModule:129
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ModuleLoader:134
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Platform:139
**isolated** · `in 0` · `out 0`
calls: none
called by: none

PackagePlan:144
**isolated** · `in 0` · `out 0`
calls: none
called by: none

IndexFetcher:150
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ProbeResponse:152
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ProbeFetcher:158
**isolated** · `in 0` · `out 0`
calls: none
called by: none

ProbeExpectation:160
**isolated** · `in 0` · `out 0`
calls: none
called by: none

CatalogRow:167
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SetupContext:176
**isolated** · `in 0` · `out 0`
calls: none
called by: none

SetupEffect:184
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Outcome:189
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 260 steps

### Syntax kinds

type_annotation 127

predefined_type 114

property_signature 102

property_identifier 102

type_identifier 57

export_statement 32

interface_declaration 29

interface_body 29

### Once only

program 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.674959aab70495a185112dca49523133e8f41591c679132912f643ff692ff891.generated.txt)

[root](#folder-deploy) [types](#folder-deploy-types)

## discord.types.ts

- Subject: discord
- Concern: types
- Layer: infrastructure

### Stats

Files 1

Lines of code 22

Blank lines 4

Bytes 627

Definitions 5

Exported 5

Callable 0

Call edges 0

isolated flow 5

Findings no anomalies

EmbedField:1
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Embed:7
**isolated** · `in 0` · `out 0`
calls: none
called by: none

Attachment:15
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WebhookMessage:20
**isolated** · `in 0` · `out 0`
calls: none
called by: none

WebhookRequest:26
**isolated** · `in 0` · `out 0`
calls: none
called by: none

the file's walk 30 steps

### Syntax kinds

property_signature 14

property_identifier 14

type_annotation 14

type_identifier 10

predefined_type 10

export_statement 5

interface_declaration 4

interface_body 4

### Once only

program 1

readonly_type 1

array_type 1

object_type 1

union_type 1

null 1

The source is served as text at [the source](https://banes-lab.com/static/source/generated/source.66e4dc7bf0b1527318315cb8266c6adcbf5b4ae672aaa551808f391f4f4c0ad7.generated.txt)

---

[Coordination Surface](31-Anatomy.Coordination-Surface) · [Bane's Lab Server](33-Anatomy.Bane's-Lab-Server)
